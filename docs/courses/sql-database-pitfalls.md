# SQL pitfalls: NULL logic, isolation anomalies, casts and ORM traps

SQL bugs return plausible rows, not errors: NULL logic, ordering, types, JSON, time, concurrency, pools, drivers, migrations and ORMs. The rules behind each, run on real engines, and how to catch them in review.

Storage, I/O and distributed · Core · 24 lessons · about 325 minutes · https://devdump.katkode.com/courses/sql-database-pitfalls

Why it matters: Three-valued logic, NOT IN with NULLs, lost updates under default isolation, time zone and collation surprises, non-deterministic ordering and N+1 queries are database bugs generated code makes constantly.

Prerequisites: [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Predict how NULL flows through WHERE, NOT IN, outer joins, aggregates and unique constraints, and rewrite queries to state intent
- Explain why rows without a unique ORDER BY come back in unstable order and fix pagination with tie-breakers and keysets
- Spot integer division, float money, rounding, overflow and SQLite type-affinity bugs and pick the correct types
- Write time-range and text queries that do not depend on the session time zone or an unstated collation
- Recognize lost updates, check-then-insert races and aborted transactions, and apply atomic updates, locks, constraints or retries
- Read ORM code as the SQL it emits, find N+1 queries and attribute-based lost updates, and check predicates can use an index
- Spot subquery scope, window frame, JSON null and calendar arithmetic bugs that return plausible rows instead of errors
- Review queue claims, migrations, pooled sessions and driver type mappings for races, lock queues and silently changed values

## Lesson 1: Why SQL bugs pass review: wrong rows, no error

A Python bug often crashes. A SQL bug usually does not: the query runs, returns rows, and the rows look reasonable. That is why SQL is one of the easiest places for a wrong answer to slip through review, and why it matters so much when an assistant writes your queries. The assistant has seen millions of queries that *look* like yours, so the text reads fine; whether it is right depends on rules that never show up in the text.

Here is a tiny example. A table of six orders has a `region` and a `refunded` flag. The request was "refund rate per region". Read the query below and decide what it prints before you look at the output.

```
CREATE TABLE orders (id int PRIMARY KEY, region text, refunded boolean);
INSERT INTO orders VALUES (1,'eu',true),(2,'eu',false),(3,'eu',NULL),
                          (4,'us',false),(5,'us',true),(6,NULL,true);

SELECT region,
       sum(CASE WHEN refunded THEN 1 ELSE 0 END) / count(*) AS refund_rate
FROM orders
GROUP BY region
ORDER BY region;

-- output (PostgreSQL 17.11, NULL shown as (null)):
 region | refund_rate
--------+-------------
 eu     |           0
 us     |           0
 (null) |           1
```
*No error, three rows, plausible column names. Every number in the result is wrong or misleading.*

**Animation: Three silent assumptions in one query**
1. The six input rows. Order 3 has an unknown refund status (NULL) and order 6 has no region. Neither is unusual in real data.
2. CASE WHEN refunded THEN 1 ELSE 0: a NULL condition is not true, so order 3 falls into ELSE and counts as not refunded. Unknown became 'no' without anyone deciding that.
3. eu: sum 1, count 3. Both are integers, and integer division in PostgreSQL truncates toward zero, so 1 / 3 is 0. us: 1 / 2 is also 0.
4. GROUP BY puts all NULL regions into one group of their own, which ORDER BY sorts last. A report reader sees a region called nothing with a 100 percent refund rate.
5. Reviewed version: exclude unknown statuses from the average (avg ignores NULL), divide as numeric, label the missing region. eu 0.50, us 0.50, unknown 1.00, plus a count of unknown statuses.

```
SELECT coalesce(region, 'unknown') AS region,
       round(avg(CASE WHEN refunded THEN 1.0
                      WHEN NOT refunded THEN 0.0 END), 2) AS refund_rate,
       count(*) FILTER (WHERE refunded IS NULL) AS unknown_status
FROM orders
GROUP BY 1
ORDER BY 1;

-- output (PostgreSQL 17.11):
 region  | refund_rate | unknown_status
---------+-------------+----------------
 eu      |        0.50 |              1
 unknown |        1.00 |              0
 us      |        0.50 |              0
```
*The CASE has no ELSE, so an unknown status yields NULL and avg skips it. Whether unknown should be skipped is a product decision; the fix makes it visible instead of silent.*

Each bug came from a rule of the language, not from a typo: how a NULL condition behaves in CASE, what type `int / int` returns, how GROUP BY treats NULL. This course is about those rules. Most SQL bugs that survive review fall into five families:

1. **Semantics**: NULL logic, types and casts, ordering, time zones, collations. The query is wrong on some data.
2. **Concurrency**: two requests interleave and one update is lost or a duplicate row appears. The query is right alone and wrong under load.
3. **Access patterns**: an ORM (object-relational mapper, a library that writes SQL from objects) issues one query per row, or a predicate cannot use an index. Results are right, the system is slow.
4. **Dialect drift**: SQLite, PostgreSQL and MySQL accept different SQL and give different answers to the same text.
5. **Operations**: a migration waits for a lock and stalls every query behind it, a pooled connection carries settings into the next request, a driver turns NULL into 0.

How often does generated SQL go wrong this way? Research benchmarks give a rough picture. On [Spider 2.0](https://arxiv.org/abs/2411.07763) (enterprise text-to-SQL workflows), an agent built on o1-preview solved 21.3% of tasks, against 91.2% on the older Spider 1.0 and 73.0% on BIRD. [NL2SQL-BUGs](https://arxiv.org/abs/2503.11984) collected 2,018 expert-annotated queries with a taxonomy of 9 categories and 31 subcategories of *semantic* errors (wrong join, missing condition, wrong function, wrong DISTINCT and so on); language models asked "is this query correct?" averaged 75.16% detection accuracy, and the authors found 106 unnoticed annotation errors (6.91%) in BIRD itself. A [2025 study of in-context-learning text-to-SQL](https://arxiv.org/abs/2501.09310) catalogued 27 error types in 7 categories and found them widespread.

These are benchmarks, not your code base, but the direction is consistent: the errors that remain run fine, and a model asked to check them misses about one in four.

Everything here was run, and every output is copied from a real run: PostgreSQL 17.11 (a throwaway database), the SQLite 3.51.0 command-line shell, Python 3.15.2 with its bundled SQLite 3.54.1, SQLAlchemy 2.1.10, and for later lessons node-postgres 8.23.1, pgjdbc 42.7.15, Go's database/sql with pgx 5.14.1, psycopg 3.3.11, Django 5.2.20, SQLFluff 4.6.1 and Squawk 2.77.0. PostgreSQL 18 (2025) and 19 (released November 2026) are newer; when a behavior changed between versions, the lesson says so. Claims cite the official manuals: the [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/index.html), the [SQLite documentation](https://www.sqlite.org/docs.html) and the ORM and Python docs.

Security bugs are out of scope. SQL injection and parameterised queries belong to *Injection: when data becomes code*; this course assumes queries are already parameterised and asks whether they compute the right thing. The general habits of reviewing generated code (check invented APIs, edge cases, swallowed errors) come from *Reviewing AI-generated code: the bugs that look right*.

> **key:** A SQL query that runs is not a SQL query that is right. For every generated query, ask four questions: what happens with NULLs, with the column types involved, with ties and missing ORDER BY, and with two copies of this code running at once.

**Quiz:** In the first query, why did order 3 (refunded is NULL) count as not refunded?
A. Because NULL is stored as false in a boolean column
B. Because count(*) skips rows whose columns are NULL
C. Because sum() converts NULL inputs to 0
D. Because CASE takes a WHEN branch only when its condition is true; NULL is not true, so the ELSE branch ran

*Answer:* D. Because CASE takes a WHEN branch only when its condition is true; NULL is not true, so the ELSE branch ran. A searched CASE returns the result of the first WHEN whose condition yields true, and the ELSE result otherwise. A NULL condition is not true, so order 3 fell through to ELSE 0. sum() itself ignores NULL inputs and count(*) counts every row; neither is the cause here.

**Quiz:** Which change alone makes the eu rate print 0.333... instead of 0 in the original query (leaving the NULL handling as it was)?
A. Add ORDER BY refund_rate
B. Write `sum(...) / count(*)::int`
C. Write `sum(...)::numeric / count(*)` or use 1.0 in the CASE
D. Wrap the division in coalesce()

*Answer:* C. Write `sum(...)::numeric / count(*)` or use 1.0 in the CASE. sum of an integer and count(*) are both integer types (bigint), so `/` is integer division and truncates toward zero. Making either side numeric switches to numeric division: 1 / 3 then gives 0.33333333333333333333 in PostgreSQL 17.11; wrap it in round(..., 2) to print 0.33.

## Lesson 2: NULL is not a value: three-valued logic in WHERE

Start with four users. One is banned, one has no status at all (the column is NULL), two are active. The task: "list everyone who is not banned". This is what assistants write almost every time:

```
CREATE TABLE users (id int PRIMARY KEY, name text, status text);
INSERT INTO users VALUES (1,'ana','active'),(2,'bo','banned'),
                         (3,'cy',NULL),(4,'dee','active');

SELECT id, name, status FROM users WHERE status <> 'banned' ORDER BY id;

-- output (PostgreSQL 17.11):
 id | name | status
----+------+--------
  1 | ana  | active
  4 | dee  | active
(2 rows)
```
*cy is not banned, yet cy is missing. No error, no warning.*

**NULL** in SQL means "unknown" (or "missing"). It is not a value like 0 or the empty string; it is a marker that says there is no value. Any ordinary comparison with an unknown is itself unknown: is unknown different from 'banned'? Nobody knows. So `NULL <> 'banned'` does not return true or false; it returns NULL.

That makes SQL a **three-valued logic**: every condition evaluates to true, false or unknown (written NULL). The PostgreSQL manual gives the [truth tables](https://www.postgresql.org/docs/17/functions-logical.html). The rule that bites is how WHERE uses them: per the [manual on WHERE](https://www.postgresql.org/docs/17/queries-table-expressions.html#QUERIES-WHERE), a row is kept only if the condition is true; "if the result is false or null" it is discarded. Unknown is treated like false for filtering, but it is not false: `NOT unknown` is still unknown, so negating the condition does not bring cy back either.

**Animation: AND and OR with unknown (1 = true, 0 = false, 0.5 = unknown)**
1. a AND b. Rows are a, columns are b. false AND anything is false, even false AND unknown: the answer is known without knowing b.
2. a OR b. true OR anything is true, even true OR unknown. Everywhere else an unknown input gives an unknown output.
3. Back to AND, row 'a unknown'. With one unknown input, AND gives false or unknown, never true. WHERE keeps only true, so a row with an unknown part can drop out of an AND filter.

NOT has a one-line table: NOT true is false, NOT false is true, NOT unknown is unknown.

Run a few expressions to see the rules directly. `\pset null '(null)'` is a psql setting that prints NULL as `(null)` instead of an empty cell, which makes unknown visible:

```
\pset null '(null)'
SELECT NULL = NULL AS eq, NULL <> 1 AS ne,
       NULL IS NULL AS isnull, NULL IS DISTINCT FROM NULL AS dist;
   eq   |   ne   | isnull | dist
--------+--------+--------+------
 (null) | (null) | t      | f

SELECT (NULL AND false) AS a, (NULL AND true) AS b, (NULL OR true) AS c,
       (NULL OR false) AS d, (NOT NULL) AS e;
 a |   b    | c |   d    |   e
---+--------+---+--------+--------
 f | (null) | t | (null) | (null)

SELECT count(*) FROM users WHERE status = NULL;   -- 0
SELECT count(*) FROM users WHERE status IS NULL;  -- 1
```
*PostgreSQL 17.11. Even NULL = NULL is unknown. Only the IS predicates always answer true or false.*

Three tools give a definite answer:

- `x IS NULL` / `x IS NOT NULL`: test for the marker itself. The manual says plainly: ["Do not write expression = NULL"](https://www.postgresql.org/docs/17/functions-comparison.html) because NULL is not equal to NULL.
- `x IS DISTINCT FROM y`: "not equal, treating null as a comparable value". `1 IS DISTINCT FROM NULL` is true and `NULL IS DISTINCT FROM NULL` is false, never unknown. `IS NOT DISTINCT FROM` is the null-safe equality. SQLite (3.39.0 and later) also accepts both, and its `IS` / `IS NOT` operators mean the same thing.
- `coalesce(x, default)`: replace the marker with a value before comparing, when a default really is the intended meaning.

So the reviewed query is `WHERE status IS DISTINCT FROM 'banned'`, which returned ana, cy and dee. If the column should never be NULL, the better fix is in the schema: `status text NOT NULL`.

**Predict:** A table has `CHECK (amount > 0)` on a nullable integer column. Does `INSERT INTO prices VALUES (NULL)` succeed?

*Answer:* Yes. PostgreSQL 17.11 printed `INSERT 0 1`. The manual on [check constraints](https://www.postgresql.org/docs/17/ddl-constraints.html#DDL-CONSTRAINTS-CHECK-CONSTRAINTS) says a check constraint "is satisfied if the check expression evaluates to true or the null value". `NULL > 0` is unknown, so the row passes. Constraints reject only a definite false, while WHERE keeps only a definite true. To forbid NULL, add `NOT NULL`.

The same trap hides in the short form of CASE. `CASE status WHEN NULL THEN 'none' ...` compares `status = NULL` for each row, which is never true, so the NULL branch can never run. In our run all four users got 'ok' or 'other' and none got 'none'. Write the searched form, `CASE WHEN status IS NULL THEN 'none' ...`, instead.

> **warn:** Review flag: any `= NULL`, `<> NULL`, `!= NULL`, or `CASE col WHEN NULL`. Also any `<>`, `NOT LIKE`, `NOT IN` or `NOT (...)` filter on a nullable column: ask what should happen to rows where the column is NULL, and make the query say it.

> **key:** WHERE keeps a row only when the condition is true. Comparisons with NULL are unknown, unknown is not true, and NOT unknown is still unknown. Use IS NULL, IS DISTINCT FROM or NOT NULL constraints to make the intent explicit.

**Quiz:** `SELECT count(*) FROM users WHERE NOT (status = 'banned')` on the four users (one banned, one NULL, two active) returns:
A. 2, because NOT unknown is still unknown, so cy is dropped
B. 3, because NOT turns cy's unknown into true
C. 1, only the banned user
D. An error, because status contains NULL

*Answer:* A. 2, because NOT unknown is still unknown, so cy is dropped. For cy, `status = 'banned'` is unknown and NOT unknown is unknown. WHERE discards unknown rows, so only ana and dee are counted: 2.

**Quiz:** Which predicate returns exactly the rows where `a` and `b` hold the same value or are both NULL?
A. a = b
B. a = b OR a IS NULL
C. a IS NOT DISTINCT FROM b
D. coalesce(a, 0) = coalesce(b, 0)

*Answer:* C. a IS NOT DISTINCT FROM b. IS NOT DISTINCT FROM treats NULL as comparable: equal values or both NULL give true, everything else false. `a = b` drops both-NULL rows. The coalesce version also matches a = 0 with b NULL, which is wrong.

## Lesson 3: NOT IN, NOT EXISTS and the one NULL that empties a result

"Customers who have never ordered" is one of the most common queries an assistant writes, and the shape it reaches for first is `NOT IN` with a subquery. On clean test data it works:

```
CREATE TABLE customers (id int PRIMARY KEY, name text);
CREATE TABLE orders (id int PRIMARY KEY, customer_id int, total numeric);
INSERT INTO customers VALUES (1,'ana'),(2,'bo'),(3,'cy');
INSERT INTO orders VALUES (10,1,20),(11,1,5),(12,3,7);

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
 name
------
 bo
(1 row)

-- months later, guest checkout ships: orders without a customer
INSERT INTO orders VALUES (13,NULL,9);
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
 name
------
(0 rows)
```
*PostgreSQL 17.11. One NULL anywhere in the subquery result and the query returns nothing, for every customer, forever.*

Why? `x NOT IN (a, b, c)` means `x <> a AND x <> b AND x <> c`. For bo (id 2), the list is 1, 1, 3, NULL, so the condition becomes `true AND true AND true AND (2 <> NULL)`. The last term is unknown, and by the AND table from the previous lesson, true AND unknown is unknown. WHERE drops unknown rows. No customer can ever be *known* to be absent from a list that contains an unknown.

The [PostgreSQL manual on NOT IN](https://www.postgresql.org/docs/17/functions-subquery.html#FUNCTIONS-SUBQUERY-NOTIN) states the rule: the result is true only if only unequal rows are found, false if an equal row is found, and if "there are no equal right-hand values and at least one right-hand row yields null, the result of the NOT IN construct will be null, not true". It also notes that NOT IN is equivalent to `<> ALL`.

**Animation: Evaluating id NOT IN (1, 1, 3, NULL) for each customer**
1. The subquery result: the customer_id of every order, including the guest order with NULL.
2. ana, id 1: equal to the first entry. NOT IN is false as soon as an equal value is found. Correct: ana has orders.
3. bo, id 2: unequal to 1, 1 and 3, then 2 <> NULL is unknown. true AND unknown is unknown, so bo is dropped. Wrong: bo has no orders.
4. cy, id 3: equal to the third entry, so false. Final result: no row is true, the query returns 0 rows.
5. NOT EXISTS asks a different question per customer: is there an order row with customer_id = my id? For bo there is none, so NOT EXISTS is true. NULL rows simply never match.

```
SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
 name
------
 bo
(1 row)

SELECT 2 NOT IN (1, 3, NULL) AS not_in, 2 IN (1, 3, NULL) AS in_list,
       1 IN (1, NULL) AS found;
 not_in | in_list | found
--------+---------+-------
 (null) | (null)  | t
```
*NOT EXISTS is immune. Plain IN is asymmetric: a match is a definite true, but a miss in a list with NULL is unknown.*

`EXISTS (subquery)` is true if the subquery returns at least one row; it never compares against the NULL itself, so NULLs cannot poison it. That is why the standard review fix for `NOT IN (SELECT ...)` is `NOT EXISTS (SELECT 1 ... WHERE inner.col = outer.col)`. Alternatives: add `WHERE customer_id IS NOT NULL` inside the subquery, or make the column `NOT NULL` if NULL is never legitimate.

There is a performance angle too. `EXPLAIN` prints the plan the database chose for a query without running it (lesson 22 uses it in depth). An **anti-join** is a join that keeps the left rows that have no match on the right. The plans differ:

```
EXPLAIN (COSTS OFF) SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
 Seq Scan on customers
   Filter: (NOT (ANY (id = (hashed SubPlan 1).col1)))
   SubPlan 1
     ->  Seq Scan on orders

EXPLAIN (COSTS OFF) SELECT name FROM customers c
  WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
 Hash Right Anti Join
   Hash Cond: (o.customer_id = c.id)
   ->  Seq Scan on orders o
   ->  Seq Scan on customers c
```
*PostgreSQL 17.11 (Hash node lines trimmed in the second plan). NOT EXISTS becomes an anti-join; NOT IN stays a filter with a subplan.*

Because NOT IN's NULL semantics differ from an anti-join, PostgreSQL 17 cannot turn it into one (the [PostgreSQL 19 release notes](https://www.postgresql.org/docs/release/19.0/) add the rewrite only when NULLs are proven absent); it keeps a filter that probes a hashed copy of the subquery result for every customer. How anti-joins execute, and why NOT IN blocks the rewrite, is covered in *Relational operators: joins, aggregation and planning*; for review, the semantic bug is reason enough.

> **warn:** Review flag: `NOT IN (SELECT ...)` over any nullable column, and `NOT IN (...)` lists built from application data that may contain None or null. The test suite usually has no NULLs, so this bug ships green.

> **key:** `x NOT IN (list)` is a chain of `<>` joined by AND. One NULL in the list makes it unknown for every x not in the list, so the query returns nothing. Use NOT EXISTS.

**Quiz:** Orders contain customer_ids 5, 9, 1, 7, 5, 3 and one NULL. How many of the customers with ids 7, 2, 9, 5 does `WHERE id NOT IN (SELECT customer_id FROM orders)` return?
A. 0
B. 1 (customer 2)
C. 3
D. 4

*Answer:* A. 0. 7, 9 and 5 are found in the list, so NOT IN is false for them. For 2 every comparison is unequal except 2 <> NULL, which is unknown, so the result is unknown and the row is dropped. Zero rows.

**Quiz:** Which rewrite returns customer 2 in the previous question?
A. `WHERE id NOT IN (SELECT DISTINCT customer_id FROM orders)`
B. `WHERE NOT (id IN (SELECT customer_id FROM orders))`
C. `WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)`
D. `WHERE id <> ALL (SELECT customer_id FROM orders)`

*Answer:* C. `WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)`. DISTINCT keeps the NULL. NOT (IN ...) is the same expression. `<> ALL` is exactly NOT IN's definition and has the same NULL behavior. NOT EXISTS only asks whether a matching row exists, and the NULL row never matches.

## Lesson 4: The subquery that deletes everything: scope, UNION and SELECT *

A cleanup job should delete banned accounts. The `banned` table stores the banned account in a column called `account_id`, but the generated query guessed the name `id`, the way most tables in the schema name their key. You might expect the typo to fail with "column does not exist". Read the first DELETE below and decide how many of the three accounts it removes.

The run wraps the DELETE in a transaction so the damage can be rolled back. That habit matters for the rest of this lesson.

```
CREATE TABLE accounts (id int PRIMARY KEY, name text);
CREATE TABLE banned (account_id int);          -- no column called id
INSERT INTO accounts VALUES (1,'ann'),(2,'bo'),(3,'cy');
INSERT INTO banned VALUES (2);

BEGIN;
DELETE FROM accounts WHERE id IN (SELECT id FROM banned);
DELETE 3
SELECT count(*) AS left_after_delete FROM accounts;
 left_after_delete
-------------------
                 0
ROLLBACK;

DELETE FROM accounts WHERE id IN (SELECT b.id FROM banned b);
ERROR:  column b.id does not exist

DELETE FROM accounts a
WHERE EXISTS (SELECT 1 FROM banned b WHERE b.account_id = a.id);
DELETE 1
```
*PostgreSQL 17.11. The unqualified typo deleted every account; the alias-qualified typo is an error; the EXISTS version deletes only bo. The SQLite 3.51.0 shell also deleted all 3 rows.*

Nothing is broken in the database. Inside a subquery, a column name is looked up first in the subquery's own FROM list and then in the enclosing query. `banned` has no `id`, but `accounts` does, so `id` inside the parentheses means `accounts.id`. The [value expressions chapter](https://www.postgresql.org/docs/17/sql-expressions.html#SQL-SYNTAX-SCALAR-SUBQUERIES) says a subquery "can refer to variables from the surrounding query, which will act as constants during any one evaluation of the subquery". That is a **correlated subquery**: it is re-evaluated per outer row with the outer value plugged in.

So for account 1 the condition reads `1 IN (SELECT 1 FROM banned)`: one row from `banned`, value 1, match. Every account matches as long as `banned` has at least one row. Users have filed this as a bug more than once ([BUG #16400](https://www.postgresql.org/message-id/16400-84f68bb46ba963e5@postgresql.org) in 2020, [BUG #17754](https://www.postgresql.org/message-id/17754-0c04a53e0078e5d6@postgresql.org) in 2023); it is how SQL scoping works.

**Animation: Where does the name id resolve?**
1. The parser meets the name id inside the subquery and has to decide which table it belongs to.
2. First it looks in the subquery's own FROM list. banned has only account_id, so there is no match there, and no error yet either.
3. Then it climbs to the enclosing query. accounts has id, so the name binds to accounts.id: a reference to the outer row, not a column of banned.
4. For each account the subquery returns that account's own id once per banned row, so the predicate is true for every account while banned has any row.
5. With an alias (b.id) the lookup is restricted to banned. There is no id there, so the statement fails before it touches a row.

Tools do not reliably catch this. SQLFluff 4.6.1's [qualification rule](https://docs.sqlfluff.com/en/stable/reference/rules/references.html) (RF02, "References should be qualified if select has more than one referenced table/view") stayed silent on the DELETE in our run, because the subquery's own SELECT names only one table. Three habits do catch it:

1. Give every table in a statement with a subquery an alias and qualify every column (`b.account_id`). A wrong guess then fails loudly.
2. Prefer `EXISTS (... WHERE b.account_id = a.id)`: the join columns are written out and a reviewer can check both sides.
3. Run destructive statements in a transaction and compare the affected row count (psql prints `DELETE 3`; drivers expose it as `rowcount` or `RowsAffected`) with what you expect before COMMIT.

Two related traps come from the same "looks fine on the fixture" shape. A **scalar subquery** is a subquery used as a single value, as in `SELECT name, (SELECT ...) FROM ...`. The docs say "It is an error to use a query that returns more than one row or more than one column as a scalar subquery", and if it returns no rows the value is NULL. With one matching row per key in the test data it works; the first duplicate in production turns the whole statement into an error.

**UNION** combines two result sets and, per the [UNION docs](https://www.postgresql.org/docs/17/queries-union.html), "eliminates duplicate rows from its result, in the same way as DISTINCT, unless UNION ALL is used". Two card payments of 10 on the same day are two payments, not one.

```
INSERT INTO banned VALUES (5);              -- banned now has 2 rows
SELECT name, (SELECT account_id FROM banned) AS banned_id FROM accounts;
ERROR:  more than one row returned by a subquery used as an expression
SELECT name, (SELECT max(account_id) FROM banned) AS banned_id
FROM accounts ORDER BY name;                -- say which row you want
 name | banned_id
------+-----------
 ann  |         5
 cy   |         5

SELECT 10 AS amt, date '2026-03-01' AS day
UNION SELECT 10, date '2026-03-01';         -- 1 row
SELECT 10 AS amt, date '2026-03-01' AS day
UNION ALL SELECT 10, date '2026-03-01';     -- 2 rows

$ sqlfluff lint q.sql --dialect ansi --rules AM02
L:   4 | P:   1 | AM02 | 'UNION [DISTINCT|ALL]' is preferred over just 'UNION'.
```
*PostgreSQL 17.11 (after the earlier EXISTS delete, ann and cy remain) and SQLFluff 4.6.1. AM02 fires only for some dialects; with --dialect postgres it was silent in our run.*

`SELECT DISTINCT` has a cousin of the UNION problem. When a one-to-many join (lesson 5) makes rows repeat, adding DISTINCT makes the row *list* look right, but any `sum()` or `count()` computed in the same query still saw the repeated rows. DISTINCT added in the same diff as a JOIN is worth a question.

Last, names and positions. Unquoted identifiers are folded to lower case, while "Quoting an identifier also makes it case-sensitive" ([lexical structure](https://www.postgresql.org/docs/17/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS)). An ORM or generated DDL that creates `"Users"` forces every later hand-written query to quote it. And statements that rely on column *position* (`INSERT INTO t VALUES (...)` with no column list, `INSERT ... SELECT *`) silently pair columns of the same type in the wrong order.

```
CREATE TABLE "Users" (id int);
SELECT * FROM Users;
ERROR:  relation "users" does not exist

CREATE TABLE orders_x (id int, created_at date, shipped_at date);
CREATE TABLE orders_archive (id int, shipped_at date, created_at date);
INSERT INTO orders_x VALUES (1, '2026-03-01', '2026-03-04');
INSERT INTO orders_archive SELECT * FROM orders_x;
SELECT id, created_at, shipped_at FROM orders_archive;
 id | created_at | shipped_at
----+------------+------------
  1 | 2026-03-04 | 2026-03-01        -- swapped, no error

CREATE VIEW v_orders AS SELECT * FROM orders_x;
ALTER TABLE orders_x ADD COLUMN status text;
SELECT * FROM v_orders;             -- still 3 columns, no status
```
*PostgreSQL 17.11. Listing columns on both sides (INSERT INTO orders_archive (id, created_at, shipped_at) SELECT id, created_at, shipped_at ...) stored the dates correctly. SQLFluff's AM04 rule flagged the SELECT * insert as producing an unknown number of columns.*

The view result is documented: [CREATE VIEW](https://www.postgresql.org/docs/17/sql-createview.html) says that "Though * was used to create the view, columns added later to the table will not be part of the view." The star is expanded once, when the view is created.

> **warn:** Review flags: unqualified column names inside `IN (SELECT ...)`, `EXISTS` or scalar subqueries; a subquery column whose name does not appear in that subquery's table; scalar subqueries without an aggregate or a unique key; `UNION` where `UNION ALL` was meant; DISTINCT added next to a JOIN; quoted mixed-case identifiers; `INSERT ... VALUES` or `INSERT ... SELECT *` without column lists.

> **key:** A column name in a subquery that is missing from the subquery's tables does not fail if an outer table has it: it silently refers to the outer row. Alias every table and qualify every column in statements with subqueries, and check the affected row count of every DELETE and UPDATE.

**Quiz:** `UPDATE orders SET flagged = true WHERE customer_id IN (SELECT customer_id FROM vip)`, but vip's column is named cust_id. vip has one row (10); orders has customer_id 10, 11 and NULL. Which orders get flagged?
A. Only the order for customer 10
B. None: the statement fails with an unknown column error
C. The orders for 10 and 11; the NULL one stays false
D. All three orders

*Answer:* C. The orders for 10 and 11; the NULL one stays false. customer_id inside the subquery binds to orders.customer_id, so each row tests `x IN (x)`. That is true for 10 and 11. For the NULL row it is NULL IN (NULL), which is unknown, so WHERE drops it. Our run printed UPDATE 2 with orders 1 and 2 flagged.

**Quiz:** Which single change to that UPDATE turns the column-name mistake into an error instead of a silent mass update?
A. Add LIMIT 1 inside the subquery
B. Write the subquery as `(SELECT v.customer_id FROM vip v)`
C. Replace IN with = ANY
D. Wrap the statement in BEGIN and COMMIT

*Answer:* B. Write the subquery as `(SELECT v.customer_id FROM vip v)`. Qualifying the column with the subquery's alias restricts the lookup to vip, which has no customer_id, so PostgreSQL reports `column v.customer_id does not exist`. LIMIT and = ANY keep the outer binding; a transaction only helps if someone checks the row count before COMMIT.

## Lesson 5: Outer joins and aggregates: where NULLs appear and vanish

NULLs are not only stored; queries create them. A **LEFT JOIN** keeps every row of the left table, and where no right-side row matches it fills the right-side columns with NULL. Aggregates then quietly skip those NULLs. Both behaviors are correct and documented, and both produce some of the most common report bugs.

Same tables as before: ana has orders of 20 and 5, bo has none, cy has one of 7, plus a guest order. The request: "every customer with their orders over 6, including customers who have none".

```
SELECT c.name, o.total FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.total > 6
ORDER BY c.name, o.total;
 name | total
------+-------
 ana  |    20
 cy   |     7
(2 rows)

SELECT c.name, o.total FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.total > 6
ORDER BY c.name, o.total;
 name | total
------+--------
 ana  |     20
 bo   | (null)
 cy   |      7
(3 rows)
```
*PostgreSQL 17.11. The WHERE version silently turned the LEFT JOIN into an inner join: bo vanished.*

The order of operations explains it. The join runs first and produces bo's row with `o.total` NULL. Then WHERE evaluates `NULL > 6`, which is unknown, and discards the row. Any WHERE condition on a right-side column that is false or unknown for NULL undoes the "keep unmatched rows" promise. A condition in the **ON** clause behaves differently: per the [manual on joined tables](https://www.postgresql.org/docs/17/queries-table-expressions.html#QUERIES-JOIN), ON decides which rows *match*, and a left row with no match is still emitted, extended with NULLs.

So the review rule: on a LEFT JOIN, filters on the right table belong in ON (unless the intent really is an inner join, in which case write INNER JOIN so the reader knows). The exception that is not a bug: `WHERE o.id IS NULL` on purpose, to find unmatched rows.

**Animation: ON filters before matching, WHERE filters after**
1. LEFT JOIN with only the key in ON. bo has no order, so the join emits bo with NULLs in the order columns.
2. WHERE o.total > 6 runs after the join. ana's 5 order fails, and bo's NULL row is unknown, so it is discarded too. The result has no bo.
3. Put the filter in ON instead. Orders that fail it simply do not match, and bo is still emitted once with NULLs. The result keeps all three customers.

Aggregates add their own rules. The [aggregate function table](https://www.postgresql.org/docs/17/functions-aggregate.html#FUNCTIONS-AGGREGATE-TABLE) defines `count(*)` as "the number of input rows" but `count(x)` as "the number of input rows in which the input value is not null". `sum`, `avg`, `min` and `max` likewise ignore NULL inputs. And, from the same page: "except for count, these functions return a null value when no rows are selected. In particular, sum of no rows returns null, not zero as one might expect".

Inner joins multiply rows too. Joining orders (100 and 50) to their four order_items and then taking `sum(o.total)` returned 350 instead of 150 in our run, because order 1 appears once per item. Aggregate each child table in its own subquery before joining, or sum from the table whose rows you mean.

```
-- per customer: count(*) counts the NULL-extended row too
SELECT c.name, count(*) AS star, count(o.id) AS orders
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.name ORDER BY c.name;
 name | star | orders
------+------+--------
 ana  |    2 |      2
 bo   |    1 |      0
 cy   |    1 |      1

-- product reviews: stars may be NULL (review text without a rating)
SELECT product, count(*) AS n_rows, count(stars) AS n_stars, sum(stars) AS sum,
       avg(stars) AS avg, sum(stars)::numeric / count(*) AS naive_avg
FROM reviews GROUP BY product ORDER BY product;
 product | n_rows | n_stars |  sum   |        avg         |     naive_avg
---------+--------+---------+--------+--------------------+--------------------
       1 |      3 |       2 |      8 | 4.0000000000000000 | 2.6666666666666667
       2 |      1 |       0 | (null) |             (null) |             (null)

SELECT sum(stars) AS sum_empty, count(*) AS count_empty FROM reviews WHERE product = 99;
 sum_empty | count_empty
-----------+-------------
    (null) |           0
```
*PostgreSQL 17.11. bo 'has 1 order' with `count(*)`. avg (4.0) and `sum/count(*)` (2.67) disagree because they divide by different counts.*

**Predict:** Application code does `balance = row['total'] + 100` where `total` comes from `SELECT sum(amount) AS total FROM payments WHERE user_id = %s`. What happens for a user with no payments?

*Answer:* The query returns one row with `total` NULL (an aggregate without GROUP BY always returns exactly one row). Python receives `None`, and `None + 100` raises `TypeError`. In JavaScript, `null + 100` is 100, so the bug hides instead of crashing. Fix in SQL: `coalesce(sum(amount), 0)`, which returned 0 in our run. SQLite also offers `total(x)`, which returned `0.0` for no rows where `sum(x)` returned NULL.

NULL also propagates through ordinary expressions. `'Hello, ' || NULL` is NULL in both PostgreSQL and SQLite, so a generated display name `first || ' ' || last` is NULL for anyone without a last name; PostgreSQL's `concat()` treats NULL as empty and returned `Hello, `. `5 + NULL` is NULL.

Sorting and grouping treat NULLs as equal to each other: GROUP BY puts them in one group. Where they sort differs by engine. The [PostgreSQL ORDER BY docs](https://www.postgresql.org/docs/17/queries-order.html) say null values sort as if larger than any non-null value, so they come last in ascending order and first in DESC. SQLite treats NULL as smaller than any other value: our `ORDER BY stars` printed the two NULLs first in SQLite and last in PostgreSQL. A "top rated" query with `ORDER BY stars DESC LIMIT 10` on PostgreSQL returns unrated rows first. Write `NULLS LAST` explicitly.

> **warn:** Review flags: WHERE conditions on the right table of a LEFT JOIN; sums of a parent column after joining a one-to-many table; count(*) after a LEFT JOIN; averages computed by hand as sum/count; sum() results used without coalesce; `ORDER BY col DESC LIMIT n` on a nullable column in PostgreSQL.

> **key:** Outer joins create NULLs and aggregates skip them. Put right-table filters in ON, count a right-table key instead of *, coalesce sums, and state NULLS FIRST or NULLS LAST whenever order matters.

**Quiz:** A query lists users with their count of failed logins: `SELECT u.name, count(*) FROM users u LEFT JOIN logins l ON l.user_id = u.id AND l.ok = false GROUP BY u.name`. What does a user with no failed logins get?
A. 0
B. 1
C. NULL
D. The user is missing from the result

*Answer:* B. 1. The LEFT JOIN emits that user once with NULL login columns, and count(*) counts rows, so the answer is 1. count(l.user_id) would give 0.

**Quiz:** In PostgreSQL, `SELECT name FROM products ORDER BY rating DESC LIMIT 3` where many products have rating NULL returns:
A. The three highest-rated products
B. Three random products
C. An error, because rating contains NULL
D. Three products with NULL rating, if at least three exist

*Answer:* D. Three products with NULL rating, if at least three exist. PostgreSQL sorts NULL as larger than every value, and NULLS FIRST is the default for DESC. Add `NULLS LAST` (or filter `rating IS NOT NULL`).

## Lesson 6: UNIQUE, upserts and NULL keys: constraints that do not constrain

A **unique constraint** promises that no two rows share the same values in the listed columns. The database enforces it with a unique index: before inserting, it looks for an existing entry with equal key values. But "equal" uses the normal `=` rules, and NULL is never equal to anything. So rows whose key contains a NULL never collide.

The schema below is typical generated code: one subscription per user per plan, where team plans have no user.

```
CREATE TABLE subs (id serial PRIMARY KEY, user_id int, plan text,
                   UNIQUE (user_id, plan));
INSERT INTO subs (user_id, plan) VALUES (NULL,'team'), (NULL,'team'), (NULL,'team');
SELECT count(*) FROM subs;          -- 3

INSERT INTO subs (user_id, plan) VALUES (7, 'pro');
INSERT INTO subs (user_id, plan) VALUES (7, 'pro');
ERROR:  duplicate key value violates unique constraint "subs_user_id_plan_key"
DETAIL:  Key (user_id, plan)=(7, pro) already exists.
```
*PostgreSQL 17.11. Three identical team rows were accepted; the duplicate pro row was rejected.*

This is documented, not a bug in PostgreSQL. The [manual on unique constraints](https://www.postgresql.org/docs/17/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS) says that by default two null values are not considered equal, so "even in the presence of a unique constraint it is possible to store duplicate rows that contain a null value in at least one of the constrained columns". SQLite behaves the same: two `(NULL, 'team')` rows went into a UNIQUE table and `count(*)` printed 2. The [SQLite page on NULL handling](https://www.sqlite.org/nulls.html) notes that NULLs are still distinct in a UNIQUE column while being treated as indistinct for SELECT DISTINCT and UNION.

PostgreSQL 15 added a switch, listed in its [release notes](https://www.postgresql.org/docs/release/15.0/): `UNIQUE NULLS NOT DISTINCT` makes NULLs compare equal for this constraint.

```
CREATE TABLE subs2 (id serial PRIMARY KEY, user_id int, plan text,
                    UNIQUE NULLS NOT DISTINCT (user_id, plan));
INSERT INTO subs2 (user_id, plan) VALUES (NULL, 'team');
INSERT INTO subs2 (user_id, plan) VALUES (NULL, 'team');
ERROR:  duplicate key value violates unique constraint "subs2_user_id_plan_key"
DETAIL:  Key (user_id, plan)=(null, team) already exists.
```
*PostgreSQL 17.11. Available from PostgreSQL 15; on older versions use a partial unique index such as CREATE UNIQUE INDEX ON subs (plan) WHERE user_id IS NULL.*

**Animation: Which inserts does the unique index reject?**
1. The index holds (7, pro). A new (7, pro) is compared with =: both columns are equal, so the insert is rejected.
2. A new (NULL, team) is compared with the existing (NULL, team): NULL = NULL is unknown, not true, so there is no conflict. The row goes in.
3. And again: every NULL-keyed row is unique by this rule, so the 'one team plan' rule is not enforced at all.
4. With NULLS NOT DISTINCT (PostgreSQL 15+), NULLs compare as equal for this constraint, so the second (NULL, team) is rejected.

The same rule breaks **upserts**. `INSERT ... ON CONFLICT (cols) DO UPDATE` (PostgreSQL) is "insert, or update the existing row if the insert would violate this unique constraint". If a key column is NULL, there is never a violation, so it is always an insert:

```
CREATE TABLE counters (tenant int, name text, n int, UNIQUE (tenant, name));
INSERT INTO counters VALUES (NULL, 'visits', 1)
  ON CONFLICT (tenant, name) DO UPDATE SET n = counters.n + 1;
INSERT INTO counters VALUES (NULL, 'visits', 1)
  ON CONFLICT (tenant, name) DO UPDATE SET n = counters.n + 1;
SELECT * FROM counters;
 tenant |  name  | n
--------+--------+---
 (null) | visits | 1
 (null) | visits | 1
```
*PostgreSQL 17.11. The 'global' counter (tenant NULL) never increments; it multiplies.*

Two more upsert details trip up generated code. First, `ON CONFLICT DO NOTHING RETURNING id` returns **no row** when the conflict happens; the [INSERT docs](https://www.postgresql.org/docs/17/sql-insert.html) say RETURNING reports rows actually inserted or updated. Code that does `cursor.fetchone()[0]` crashes on the second call. Our run: the first insert returned id 1, the repeat returned `(0 rows)`.

Second, sequences have gaps. After that conflict, the next successful insert got id 3, not 2. The [sequence functions page](https://www.postgresql.org/docs/17/functions-sequence.html) explains that nextval values are never handed back, and that an INSERT with ON CONFLICT computes the row, including nextval calls, before detecting the conflict. Aborted transactions also leave gaps, so sequence values cannot be used as gapless invoice numbers or as a row count.

Bulk upserts add two more traps. If the rows proposed in one `INSERT ... ON CONFLICT DO UPDATE` repeat a key, the whole statement fails: the [INSERT docs](https://www.postgresql.org/docs/17/sql-insert.html) call it "deterministic", so it "will not be allowed to affect any single existing row more than once; a cardinality violation error will be raised". With DO NOTHING the duplicate is dropped silently instead. A fixture with distinct keys never shows this; an import batch with the same SKU twice does. Aggregate the batch first.

Soft-delete schemas add the other. A plain `UNIQUE (email)` blocks signing up again after a deletion, so the schema uses a partial unique index `WHERE deleted_at IS NULL`, and every ON CONFLICT then has to repeat that predicate: the docs' `index_predicate` is "Used to allow inference of partial unique indexes".

```
CREATE TABLE stock (sku text PRIMARY KEY, qty int);
INSERT INTO stock VALUES ('a', 1), ('a', 2)
  ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + excluded.qty;
ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
INSERT INTO stock VALUES ('a', 5), ('a', 6) ON CONFLICT (sku) DO NOTHING;
INSERT 0 1                                   -- ('a', 6) silently dropped

CREATE UNIQUE INDEX members_live_email ON members (email) WHERE deleted_at IS NULL;
INSERT INTO members (email) VALUES ('a@x.io') ON CONFLICT (email) DO NOTHING;
ERROR:  there is no unique or exclusion constraint matching the ON CONFLICT specification
INSERT INTO members (email) VALUES ('a@x.io')
  ON CONFLICT (email) WHERE deleted_at IS NULL DO NOTHING;
INSERT 0 0
```
*PostgreSQL 17.11. Grouping the batch first (INSERT ... SELECT sku, sum(qty) ... GROUP BY sku ON CONFLICT ...) applied both quantities and left qty = 8.*

**Predict:** Two sessions run this upsert 0.1 s apart on an empty table, each sleeping 0.5 s before COMMIT: `MERGE INTO counters2 c USING (VALUES ('visits')) v(name) ON c.name = v.name WHEN MATCHED THEN UPDATE SET n = c.n + 1 WHEN NOT MATCHED THEN INSERT VALUES (v.name, 1)`. What is the final row?

*Answer:* `visits | 1`, and session B failed with `ERROR: duplicate key value violates unique constraint "counters2_pkey"`. Both sessions saw no matching row and took the INSERT branch; B's insert then waited for A's uncommitted key and hit the constraint. The same test with `INSERT ... ON CONFLICT (name) DO UPDATE` ended with `n = 2` and no error. The [MERGE docs](https://www.postgresql.org/docs/17/sql-merge.html) point to ON CONFLICT "as an alternative statement which offers the ability to run an UPDATE if a concurrent INSERT occurs". MERGE (PostgreSQL 15+) is not a concurrency-safe upsert.

> **warn:** Review flags: UNIQUE or ON CONFLICT targets that include a nullable column; `fetchone()[0]` after `DO NOTHING RETURNING`; code that assumes `max(id)` equals the row count or that ids have no gaps; bulk upserts whose batch can repeat a key; ON CONFLICT on a partial unique index without its WHERE predicate; MERGE used as an upsert under concurrency.

> **key:** Unique constraints compare with =, so NULL keys never collide and upserts on NULL keys always insert. Make key columns NOT NULL, or use NULLS NOT DISTINCT (PostgreSQL 15+) or a partial unique index.

**Quiz:** A table has `UNIQUE (email)` and email is nullable. A signup bug inserts 500 users with email NULL. What happens?
A. All 500 inserts succeed
B. The second insert fails with a duplicate key error
C. Only the first succeeds; the rest are silently skipped
D. PostgreSQL converts NULL to an empty string

*Answer:* A. All 500 inserts succeed. By default NULLs are distinct for unique constraints, so every NULL email is unique. All 500 succeed. NOT NULL on email (or NULLS NOT DISTINCT) would stop it.

**Quiz:** Python code runs `cur.execute("INSERT INTO tags(name) VALUES (%s) ON CONFLICT (name) DO NOTHING RETURNING id", [t]); tag_id = cur.fetchone()[0]`. When does it fail?
A. Never, RETURNING always returns the id
B. When the tag already exists, because no row is returned and fetchone() gives None
C. Only under Serializable isolation
D. When the sequence has a gap

*Answer:* B. When the tag already exists, because no row is returned and fetchone() gives None. RETURNING only covers rows actually inserted or updated. On conflict with DO NOTHING there is no row, fetchone() returns None, and indexing None raises TypeError. Fall back to a SELECT, or use DO UPDATE if a row must come back.

## Lesson 7: No ORDER BY, no order: ties, LIMIT and pagination

A table is a set of rows, not a list. Without ORDER BY, the database returns rows in whatever order its plan produces them. Usually that looks like insertion order, which is why tests pass. Then one row is updated:

```
CREATE TABLE posts (id int PRIMARY KEY, score int, title text);
INSERT INTO posts SELECT g, g % 3, 'post ' || g FROM generate_series(1, 9) g;
SELECT id FROM posts;              -- 1 2 3 4 5 6 7 8 9
UPDATE posts SET title = 'edited' WHERE id = 2;
SELECT id FROM posts;              -- 1 3 4 5 6 7 8 9 2
```
*PostgreSQL 17.11 (output joined onto one line). The UPDATE wrote a new version of row 2 at the end of the table, so a plain scan now returns it last.*

In PostgreSQL an UPDATE writes a new row version rather than overwriting in place (the mechanism is taught in *MVCC and transaction isolation levels*), so physical order drifts with every update. The [manual on sorting](https://www.postgresql.org/docs/17/queries-order.html) is blunt: if sorting is not chosen, rows come back in an unspecified order that "will depend on the scan and join plan types and the order on disk, but it must not be relied on".

Adding ORDER BY is not enough if the sort key has **ties** (several rows with the same value). Rows that tie may come back in any order, and that order can differ between two runs of almost the same query. That matters most with LIMIT and OFFSET, the pagination pair every assistant writes. The [LIMIT docs](https://www.postgresql.org/docs/17/queries-limit.html) warn that you need an ORDER BY that constrains the rows into a unique order, "otherwise you will get an unpredictable subset", and that the planner takes LIMIT into account, so different LIMIT and OFFSET values can produce different plans and different orderings.

```
CREATE TABLE items (id int PRIMARY KEY, price int);
INSERT INTO items SELECT g, (g % 4) * 5 FROM generate_series(1, 200) g;  -- 4 prices, 50 ties each

-- fetch all 20 pages of 10, the way a paginated API would, then audit them
WITH pages AS (
  SELECT p, x.id FROM generate_series(0, 19) p,
  LATERAL (SELECT id FROM items ORDER BY price LIMIT 10 OFFSET p * 10) x)
SELECT count(*) AS served, count(DISTINCT id) AS distinct_ids,
       (SELECT count(*) FROM items i
        WHERE NOT EXISTS (SELECT 1 FROM pages WHERE pages.id = i.id)) AS never_served
FROM pages;
 served | distinct_ids | never_served
--------+--------------+--------------
    200 |          161 |           39
```
*PostgreSQL 17.11. 200 rows were served but only 161 distinct ones: 25 items were served two to four times (39 repeat servings) and 39 were never shown on any page.*

**Animation: Page 1 and page 2 of ORDER BY price LIMIT 10**
1. Page 1 (OFFSET 0): ten items with the lowest price, 0. Fifty items tie at that price; which ten appear is up to the sort.
2. Page 2 (OFFSET 10) is a separate query. It sorts again, keeping the first 20 in a bounded heap, and the ties land in a different order.
3. Eight of page 2's ten ids were already on page 1 (12, 36, 20, 16, 8, 4, 24, 32). The user sees repeats, and other items with price 0 are skipped.
4. Fix: ORDER BY price, id. The primary key breaks every tie, the order is total, and the 20 pages served 200 distinct ids.

```
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT id FROM items ORDER BY price LIMIT 10 OFFSET 10;
 Limit (actual rows=10 loops=1)
   ->  Sort (actual rows=20 loops=1)
         Sort Key: price
         Sort Method: top-N heapsort  Memory: 26kB
         ->  Seq Scan on items (actual rows=200 loops=1)
```
*Page 2 keeps only the best 20 rows in a heap (top-N heapsort) instead of sorting all 200. Which tied rows survive depends on the heap size, which depends on OFFSET + LIMIT.*

**Predict:** The fixed query uses `ORDER BY price, id`. The page 1 ids in the last scene are 4, 8, 12, ..., 40. Why those?

*Answer:* Price 0 means `g % 4 = 0`, so the price-0 items are ids 4, 8, 12, ... 200 (fifty of them). With `id` as the tie-breaker they come out in id order, and page 1 is the first ten: 4 through 40. Page 2 continues with 44 through 80. Every run gives the same pages because no two rows compare equal on (price, id).

Even a total order does not make OFFSET pagination stable when data changes between requests. A feed shows newest first; while the user reads page 1, someone posts:

```
SELECT ... ORDER BY id DESC LIMIT 3 OFFSET 0;  -- page1: 6,5,4
INSERT INTO feed VALUES (7, 'post 7');
SELECT ... ORDER BY id DESC LIMIT 3 OFFSET 3;  -- page2_offset: 4,3,2   (4 again)
SELECT ... WHERE id < 4 ORDER BY id DESC LIMIT 3;  -- page2_keyset: 3,2,1
```
*PostgreSQL 17.11, select lists shortened. OFFSET counts rows, so a new row shifts every later page by one. Keyset pagination continues from the last key seen.*

**Keyset pagination** (also called seek or cursor pagination) passes the last sort key of the previous page and asks for rows after it: `WHERE (price, id) > (:last_price, :last_id) ORDER BY price, id LIMIT 10`. It needs a unique sort key, it never repeats or skips rows because of inserts before the cursor, and it can use an index to start at the right place. OFFSET, by contrast, still computes and throws away every skipped row; the LIMIT docs note that "a large OFFSET might be inefficient".

> **warn:** Review flags: LIMIT or OFFSET without ORDER BY; ORDER BY on a non-unique column (created_at, score, name, price) with LIMIT; SQLAlchemy `.first()`, Django slicing or `LIMIT 1` without an ordering; tests that compare query results as ordered lists without the query having an ORDER BY.

> **key:** Order exists only where ORDER BY creates it, and only as far as the sort key is unique. Every paginated or LIMITed query needs a unique tie-breaker, usually the primary key, as its last ORDER BY column.

**Quiz:** An endpoint returns `SELECT * FROM jobs WHERE status = 'queued' ORDER BY priority LIMIT 50`. Priorities are 1 to 3. What is the risk?
A. None, ORDER BY makes the result deterministic
B. The query will return rows in insertion order within each priority
C. PostgreSQL will reject LIMIT without OFFSET
D. Within a priority the 50 rows chosen can differ between calls, so some jobs may be starved or returned twice across pages

*Answer:* D. Within a priority the 50 rows chosen can differ between calls, so some jobs may be starved or returned twice across pages. With only three priority values most rows tie. Which tied rows fall inside the LIMIT is unspecified and can change with the plan. Add a tie-breaker such as `created_at, id`.

**Quiz:** Which change makes `ORDER BY created_at DESC LIMIT 20 OFFSET :n` paginate without repeats when rows are inserted while users page?
A. Switch to `WHERE (created_at, id) < (:last_created_at, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`
B. Add `id DESC` as a second sort column
C. Wrap the query in a transaction
D. Increase the page size

*Answer:* A. Switch to `WHERE (created_at, id) < (:last_created_at, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`. A tie-breaker fixes ties but not shifting offsets: an insert at the top still pushes rows onto the next page. Keyset pagination continues after the last row the client saw, so new rows above it do not shift anything.

## Lesson 8: Which row did you get? GROUP BY, DISTINCT ON and bare columns

"Latest event per user" is another everyday request. Many assistants answer it with a GROUP BY that selects a column which is neither grouped nor aggregated. Whether that even runs depends on the database, and that is the first warning sign: the same SQL text means different things in different engines.

```
CREATE TABLE events (id int PRIMARY KEY, user_id int, kind text, at timestamptz);
INSERT INTO events VALUES (1,1,'login','2026-03-01 10:00Z'), (2,1,'buy','2026-03-02 10:00Z'),
                          (3,2,'login','2026-03-01 09:00Z'), (4,2,'logout','2026-03-03 09:00Z');

SELECT user_id, kind, max(at) FROM events GROUP BY user_id;
ERROR:  column "events.kind" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: SELECT user_id, kind, max(at) FROM events GROUP BY user_id;
                        ^
```
*PostgreSQL 17.11 refuses: for each user there are two kinds, and nothing says which one to show.*

SQLite accepts the same query. Its [SELECT documentation](https://www.sqlite.org/lang_select.html#bareagg) calls such a column a **bare column**: a column in an aggregate query that is not inside an aggregate function and not in GROUP BY. Its value comes from one of the group's input rows, and "you usually do not know which input row is used". There is one special case: if the query has exactly one plain `min()` or `max()`, bare columns take their values from the row that holds that minimum or maximum, even if other aggregates such as count() are present. With two or more min() or max() aggregates, the row is one holding one of those extremes, and which one is arbitrary. The [quirks page](https://www.sqlite.org/quirks.html) lists this as a deliberate deviation from the standard.

```
SELECT user_id, kind, max(at) FROM events GROUP BY user_id;
user_id|kind|max(at)
1|buy|2026-03-02 10:00Z
2|logout|2026-03-03 09:00Z

SELECT user_id, kind, count(*) FROM events GROUP BY user_id;
user_id|kind|count(*)
1|login|2
2|login|2

SELECT user_id, kind, max(at), min(at) FROM events GROUP BY user_id;
user_id|kind|max(at)|min(at)
1|login|2026-03-02 10:00Z|2026-03-01 10:00Z
2|login|2026-03-03 09:00Z|2026-03-01 09:00Z
```
*SQLite 3.51.0 (timestamps stored as text). With one max() the kind matches the latest row. count(*) alone has no min or max to follow, so kind is arbitrary (login). With max() and min() SQLite may follow either one; here it took the earliest row, the login.*

**Animation: Bare column: which row supplies kind?**
1. User 1 has two events. The group must produce one output row, but kind has two candidates.
2. With exactly one max(at), SQLite takes bare columns from the row holding the max: 'buy'. This is documented behavior, but only for that exact shape.
3. With count(*) alone there is no min or max to follow; with max(at) and min(at) SQLite may follow either one. Both runs returned 'login', not the latest row. Nothing errors.
4. PostgreSQL's DISTINCT ON (user_id) ... ORDER BY user_id, at DESC keeps the first row of each group in an explicit order: buy for user 1, logout for user 2.

A query whose answer depends on which aggregate happens to sit next to it is a time bomb: a later edit that adds `min(at)` for a dashboard silently changes the `kind` column (adding `count(*)` would not: one max() still decides). In review, treat every bare column as a bug unless it is functionally dependent on the GROUP BY key (for example grouping by a primary key and selecting other columns of that table, which the [PostgreSQL SELECT reference](https://www.postgresql.org/docs/17/sql-select.html#SQL-GROUPBY) accepts as a functional dependency).

The portable fixes state which row is wanted. In PostgreSQL, **DISTINCT ON** keeps the first row of each group in the given order:

```
SELECT DISTINCT ON (user_id) user_id, kind, at
FROM events
ORDER BY user_id, at DESC;
 user_id |  kind  |           at
---------+--------+------------------------
       1 | buy    | 2026-03-02 10:00:00+00
       2 | logout | 2026-03-03 09:00:00+00

-- portable (PostgreSQL, SQLite 3.25+): a window function
SELECT user_id, kind, at FROM (
  SELECT e.*, row_number() OVER (PARTITION BY user_id ORDER BY at DESC, id DESC) AS rn
  FROM events e) t
WHERE rn = 1;
```
*PostgreSQL 17.11 with TimeZone set to UTC. DISTINCT ON without the ORDER BY would keep an unpredictable row.*

DISTINCT ON has its own trap, spelled out in the [SELECT reference](https://www.postgresql.org/docs/17/sql-select.html#SQL-DISTINCT): the "first row" of each set "is unpredictable unless ORDER BY is used to ensure that the desired row appears first", and the DISTINCT ON expressions must match the leftmost ORDER BY expressions. The previous lesson's rule applies again: if two events share the same `at`, add `id DESC` so the winner is fixed. The window-function form needs the same tie-breaker in its `ORDER BY`.

UPDATE has the same trap. In `UPDATE stock s SET qty = s.qty + d.qty FROM deliveries d WHERE d.sku = s.sku`, two deliveries of 5 and 7 for one sku left qty at 5 in our run, not 12: the [UPDATE reference](https://www.postgresql.org/docs/17/sql-update.html) says only one of the join rows is used, and which one "is not readily predictable". Aggregate the source first.

> **warn:** Review flags: a GROUP BY query that selects a column not in GROUP BY and not aggregated (it will "work" on SQLite and fail on PostgreSQL); DISTINCT ON without a matching ORDER BY; "latest row" logic without a tie-breaker; UPDATE ... FROM where several source rows can match one target row.

> **key:** When a group has several rows and you show one, the query must say which one. SQLite's bare columns choose for you, only predictably with a single min() or max(). Use DISTINCT ON with ORDER BY, or row_number() with a tie-breaker.

**Quiz:** On SQLite, `SELECT customer_id, status, max(created_at), min(created_at) FROM orders GROUP BY customer_id` returns a status per customer. Which status?
A. The status of the most recent order
B. The status of the first inserted order
C. The status of a row holding either the latest or the earliest created_at; SQLite does not say which
D. NULL, because status is not aggregated

*Answer:* C. The status of a row holding either the latest or the earliest created_at; SQLite does not say which. With exactly one plain min() or max(), bare columns come from the row holding it, even if sum() or count() sit next to it. With two or more, the docs say the row is one where one of them has its extreme, and which one is arbitrary. Our runs picked the earliest or the latest depending on the order of the two aggregates.

**Quiz:** Which PostgreSQL query reliably returns each user's newest event, even when two events share a timestamp?
A. `SELECT DISTINCT ON (user_id) * FROM events`
B. `SELECT DISTINCT ON (user_id) * FROM events ORDER BY user_id, at DESC, id DESC`
C. `SELECT user_id, max(kind) FROM events GROUP BY user_id`
D. `SELECT DISTINCT user_id, kind FROM events ORDER BY at DESC`

*Answer:* B. `SELECT DISTINCT ON (user_id) * FROM events ORDER BY user_id, at DESC, id DESC`. DISTINCT ON keeps the first row per user in the ORDER BY order; `id DESC` breaks timestamp ties. Without ORDER BY the row is unpredictable, max(kind) is alphabetical, and plain DISTINCT keeps all user/kind pairs.

## Lesson 9: Window frames and ordered aggregates: peers, ranks and string_agg

A **window function** computes a value for each row from a set of related rows (its *window*) without collapsing them the way GROUP BY does: `sum(amt) OVER (ORDER BY day)` gives each row a running total. Generated code reaches for window functions for running balances, "latest value" columns and top-N-per-group reports, and each has a default that bites on ties.

Four sales, two of them on the same day. The request was a running total. Predict the `running` column before reading the output.

```
CREATE TABLE sales (id int PRIMARY KEY, day date, amt int);
INSERT INTO sales VALUES (1,'2026-01-01',10), (2,'2026-01-02',20),
                         (3,'2026-01-02',5),  (4,'2026-01-03',7);
SELECT id, day, amt, sum(amt) OVER (ORDER BY day) AS running
FROM sales ORDER BY day, id;
 id |    day     | amt | running
----+------------+-----+---------
  1 | 2026-01-01 |  10 |      10
  2 | 2026-01-02 |  20 |      35
  3 | 2026-01-02 |   5 |      35
  4 | 2026-01-03 |   7 |      42

SELECT id, day, amt,
       sum(amt) OVER (ORDER BY day, id
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running
FROM sales ORDER BY day, id;
  1 | 2026-01-01 |  10 |      10
  2 | 2026-01-02 |  20 |      30
  3 | 2026-01-02 |   5 |      35
  4 | 2026-01-03 |   7 |      42
```
*PostgreSQL 17.11 (second result's header omitted). The SQLite 3.51.0 shell printed the same 10, 35, 35, 42 for the first query.*

The **window frame** is the subset of the window that an aggregate like sum() actually reads for the current row. Without a frame clause, [the docs](https://www.postgresql.org/docs/17/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS) say: "The default framing option is RANGE UNBOUNDED PRECEDING, which is the same as RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW. With ORDER BY, this sets the frame to be all rows from the partition start up through the current row's last ORDER BY peer."

**Peers** are rows that are equal on the window's ORDER BY columns. Rows 2 and 3 share a day, so they are peers, and RANGE mode includes *all* peers in each one's frame: both see 10 + 20 + 5 = 35. A bank statement built this way shows the same balance on two lines. `ROWS` counts physical rows instead, and adding `id` to the window's ORDER BY makes the order between peers definite.

**Animation: RANGE frame versus ROWS frame on tied days**
1. Four sales in day order. Rows 2 and 3 share 2026-01-02, so they are peers for ORDER BY day.
2. Row 1, both modes: the frame is just row 1. Running total 10.
3. Row 2, RANGE: the frame runs through the current row's last peer, so row 3 is already included. 10 + 20 + 5 = 35.
4. Row 2, ROWS: the frame stops at the current physical row. 10 + 20 = 30.
5. Row 3: both modes include rows 1 to 3, so both say 35. Only the tied row 2 differs.
6. Row 4 completes the totals: 42 either way. The RANGE column repeats 35, which is the bug a reader sees on a statement.

The same default breaks "last value" columns. The [window functions page](https://www.postgresql.org/docs/17/functions-window.html) warns that first_value, last_value and nth_value "consider only the rows within the window frame, which by default contains the rows from the start of the partition through the last peer of the current row. This is likely to give unhelpful results for last_value and sometimes also nth_value."

With a unique ORDER BY, the default frame ends at the current row, so `last_value(amt)` just returns the current row's own amount. Either widen the frame to the whole partition or flip the order and use `first_value`.

```
SELECT id, amt,
       last_value(amt) OVER (ORDER BY day, id) AS last_default,
       last_value(amt) OVER (ORDER BY day, id ROWS BETWEEN UNBOUNDED PRECEDING
                                               AND UNBOUNDED FOLLOWING) AS last_full,
       first_value(amt) OVER (ORDER BY day DESC, id DESC) AS latest
FROM sales ORDER BY day, id;
 id | amt | last_default | last_full | latest
----+-----+--------------+-----------+--------
  1 |  10 |           10 |         7 |      7
  2 |  20 |           20 |         7 |      7
  3 |   5 |            5 |         7 |      7
  4 |   7 |            7 |         7 |      7
```
*PostgreSQL 17.11 (day column omitted from the output to fit). last_default is just amt again.*

"Top 3 per group" has its own tie question. Three ranking functions number rows by the window's ORDER BY: **row_number()** gives 1, 2, 3, 4 and breaks ties arbitrarily; **rank()** gives tied rows the same number and then skips (1, 2, 2, 4); **dense_rank()** gives ties the same number without gaps (1, 2, 2, 3). `WHERE rn <= 2` therefore returns two rows, two rows plus ties, or even more, depending on the function. The request decides which one is right, and row_number() needs a unique tie-breaker in its ORDER BY for the result to be repeatable (lesson 7's rule again).

```
SELECT player, pts,
       row_number() OVER (ORDER BY pts DESC) AS row_number,
       rank()       OVER (ORDER BY pts DESC) AS rank,
       dense_rank() OVER (ORDER BY pts DESC) AS dense_rank
FROM scores ORDER BY pts DESC, player;
 player | pts | row_number | rank | dense_rank
--------+-----+------------+------+------------
 ana    |  90 |          1 |    1 |          1
 ben    |  85 |          2 |    2 |          2
 cai    |  85 |          3 |    2 |          2
 dee    |  80 |          4 |    4 |          3
```
*PostgreSQL 17.11. Whether ben or cai gets row_number 2 is not specified, because their ORDER BY values are equal.*

**Predict:** Three tags are stored in physical order c, b, a. Query one is `SELECT string_agg(tag, ',') FROM tags`. Query two adds a second column to the same SELECT: `string_agg(tag, ',' ORDER BY tag)`. What does the *unordered* aggregate print in each query on PostgreSQL 17?

*Answer:* Query one printed `c,b,a`. In query two the unordered aggregate printed `a,b,c`, next to the ordered one's `a,b,c`. Since PostgreSQL 16 the planner can feed aggregates pre-sorted input ([16.0 release notes](https://www.postgresql.org/docs/release/16.0/): "Add the ability for aggregates having ORDER BY or DISTINCT to use pre-sorted data"), so one sort served both. With `SET enable_presorted_aggregate = off` the unordered one went back to `c,b,a`. Neither answer is promised: the docs say input rows reach an aggregate "in an unspecified order" and that string_agg and array_agg "produce results that depend on the ordering of the input rows".

The fix is to put ORDER BY *inside* the aggregate call, after all its regular arguments: `string_agg(tag, ',' ORDER BY tag)`. The [aggregate expressions section](https://www.postgresql.org/docs/17/sql-expressions.html#SYNTAX-AGGREGATES) shows `string_agg(a ORDER BY a, ',')` as "incorrect": it parses as a one-argument call with two sort keys, and our run failed with `function string_agg(text) does not exist` and a hint about misplaced ORDER BY.

Sorting in a subquery or CTE first (`FROM (SELECT tag FROM tags ORDER BY tag) s`) printed `a,b,c` in our run, but that is the order-by-accident problem from lesson 7: nothing obliges the outer query to keep it. One more aggregate surprise: `json_agg` and `array_agg` over zero rows return NULL, not an empty list (our run printed `(null)`; `coalesce(json_agg(tag), '[]')` printed `[]`). The [PostgreSQL 19 release notes](https://www.postgresql.org/docs/release/19.0/) change only the standard `json_array()` constructor over a subquery: with no rows it now returns `[]` instead of NULL.

> **warn:** Review flags: running totals or balances with `OVER (ORDER BY x)` and no frame clause when x can tie; last_value() or nth_value() with the default frame; row_number() over a non-unique ORDER BY; "top N" without a stated tie rule; string_agg, array_agg or json_agg without ORDER BY inside the call; reliance on ORDER BY in a subquery, CTE or view; json_agg results used as a list without coalesce.

> **key:** With ORDER BY and no frame, a window aggregate reads up to the last peer of the current row, so tied rows share one running value and last_value() returns the current row. Write ROWS frames and unique tie-breakers explicitly, and order aggregate inputs inside the aggregate call.

**Quiz:** A bank statement uses `sum(amount) OVER (PARTITION BY account ORDER BY booked_on)` for the balance column. Two transactions booked on the same day show the same balance. What is the fix?
A. Add DISTINCT to the SELECT
B. Use `ORDER BY booked_on, id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`
C. Replace sum() with max()
D. Change the column type of booked_on to timestamp

*Answer:* B. Use `ORDER BY booked_on, id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. The default RANGE frame includes every peer of the current row, so same-day rows share one total. A ROWS frame stops at the current physical row, and the id tie-breaker fixes the order within the day. A timestamp column only helps until two rows share a timestamp.

**Quiz:** Which query returns, on every row, the amount of the user's most recent login?
A. `last_value(amt) OVER (PARTITION BY user_id ORDER BY at)`
B. `first_value(amt) OVER (PARTITION BY user_id ORDER BY at DESC, id DESC)`
C. `max(amt) OVER (PARTITION BY user_id ORDER BY at)`
D. `nth_value(amt, 1) OVER (PARTITION BY user_id ORDER BY at)`

*Answer:* B. `first_value(amt) OVER (PARTITION BY user_id ORDER BY at DESC, id DESC)`. first_value() over a descending order reads the first row of the frame, which is the newest login, on every row. last_value() with the default frame stops at the current row's peers, max() returns the largest amount rather than the latest, and nth_value(amt, 1) is the oldest login.

## Lesson 10: Numbers: integer division, floats, rounding and overflow

Asked for a completion percentage with 2 of 3 tasks done, an assistant writes `done * 100 / total`. In Python 3 that gives 66.66...; in SQL it gives 66. The type of an arithmetic result in SQL follows the types of its inputs, and the [PostgreSQL operator table](https://www.postgresql.org/docs/17/functions-math.html#FUNCTIONS-MATH-OP-TABLE) states that "for integral types, division truncates the result towards zero": `5 / 2` is 2 and `(-5) / 2` is -2. SQLite's [expression docs](https://www.sqlite.org/lang_expr.html) say the same: "Integer divide yields an integer result, truncated toward zero."

```
SELECT 7 / 2 AS int_div, -7 / 2 AS neg, 7 / 2.0 AS numeric_div, 7::float8 / 2 AS float_div;
 int_div | neg |    numeric_div     | float_div
---------+-----+--------------------+-----------
       3 |  -3 | 3.5000000000000000 |       3.5

-- 2 of 3 tasks done
SELECT count(*) FILTER (WHERE done) * 100 / count(*) AS pct_int,
       round(100.0 * count(*) FILTER (WHERE done) / count(*), 1) AS pct
FROM tasks;
 pct_int | pct
---------+------
      66 | 66.7
```
*PostgreSQL 17.11. The literal 7 / 2.0 is numeric, so the division is exact to many digits. Putting 100.0 first makes the whole expression numeric.*

Note where the `100.0` goes. `count(*) FILTER (...) / count(*) * 100.0` still does the integer division first (0 for two thirds) and multiplies 0 by 100.0. Evaluation is left to right for operators of equal precedence, so the decimal has to enter before the division.

The next choice is the column type. PostgreSQL has exact **numeric** (decimal arithmetic, any precision you declare) and inexact **real** / **double precision** (IEEE 754 binary floating point, the same as a Python float). The [numeric types page](https://www.postgresql.org/docs/17/datatype-numeric.html#DATATYPE-NUMERIC-DECIMAL) recommends numeric "for storing monetary amounts and other quantities where exactness is required" and warns that for floating-point types, "comparing two floating-point values for equality might not always work as expected".

```
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8 AS float_eq,
       0.1::numeric + 0.2 = 0.3 AS numeric_eq;
 float_eq | numeric_eq
----------+------------
 f        | t

SELECT sum(0.1::float8) AS float_total, sum(0.1::numeric) AS numeric_total
FROM generate_series(1, 10);
    float_total     | numeric_total
--------------------+---------------
 0.9999999999999999 |           1.0

SELECT 1.005::float8 * 100 AS cents;
       cents
--------------------
 100.49999999999999
```
*PostgreSQL 17.11. Ten payments of 0.10 stored as double precision sum to slightly under 1. Converting 1.005 to cents in floating point gives 100.4999..., which rounds down.*

**Animation: Rounding 2.5 depends on the type**
1. round() on numeric: the docs say ties are broken by rounding away from zero, so 2.5 becomes 3.
2. round() on double precision: tie-breaking is platform dependent, but round half to even is the most common rule. Here 2.5 became 2.
3. 3.5 is a tie too, and half to even sends it up to 4. Banker's rounding avoids a systematic upward bias, but it surprises anyone who expected 2.5 to give 3.
4. Negative ties on numeric also round away from zero: -2.5 becomes -3. Same SQL function, two rules, chosen by the argument's type.

Those four results are from one PostgreSQL 17.11 build. The [math function table](https://www.postgresql.org/docs/17/functions-math.html#FUNCTIONS-MATH-FUNC-TABLE) documents both rules: for numeric, "ties are broken by rounding away from zero"; for double precision, "the tie-breaking behavior is platform dependent, but round to nearest even is the most common rule". A column that changes from numeric to float8 during a refactor changes how every invoice rounds.

Declared scale also rounds. A `numeric(5,2)` column rounds `12.345` to `12.35` on the way in, and `1234.5` does not fit at all: `ERROR: numeric field overflow` with `DETAIL: A field with precision 5, scale 2 must round to an absolute value less than 10^3.` The [numeric docs](https://www.postgresql.org/docs/17/datatype-numeric.html#DATATYPE-NUMERIC-DECIMAL) describe both steps.

**Overflow** is where engines disagree most. PostgreSQL integer types raise an error when a value leaves their range, per the [integer types section](https://www.postgresql.org/docs/17/datatype-numeric.html#DATATYPE-INT): `SELECT 2147483647::int + 1` printed `ERROR: integer out of range`. That is a crash in production the first time a counter passes 2,147,483,647, so review `int` columns that count events or hold ids. Aggregates widen: `sum()` of int returns bigint, and summing 2147483647 and 1 gave 2147483648.

SQLite takes a different path. Its [expression docs](https://www.sqlite.org/lang_expr.html) say arithmetic switches to floating point "if integer arithmetic would produce an overflow", and its [datatype page](https://www.sqlite.org/datatype3.html#operators) says "Division by zero gives a result of NULL". PostgreSQL instead raises `ERROR: division by zero`.

```
SELECT 7 / 2 AS int_div, 7 / 2.0 AS real_div, 9223372036854775807 + 1 AS overflow;
int_div|real_div|overflow
3|3.5|9.22337203685478e+18

SELECT sum(x) FROM (SELECT 9223372036854775807 AS x UNION ALL SELECT 1);
Runtime error near line 3: integer overflow

SELECT 10 / 0;
10 / 0
(null)
```
*SQLite 3.51.0 shell. Plain + silently becomes an approximate float; sum() raises 'integer overflow' as its docs promise; dividing by zero returns NULL, which then flows on through other NULL rules.*

Two smaller number traps. PostgreSQL deliberately departs from IEEE 754 for NaN: the [numeric types page](https://www.postgresql.org/docs/17/datatype-numeric.html#DATATYPE-FLOAT) says it "treats NaN values as equal, and greater than all non-NaN values" so that values can be sorted and indexed. Our run printed true for both `'NaN'::float8 = 'NaN'::float8` and `'NaN'::numeric > 1e300`. In Python, JavaScript and Java, NaN is not equal to itself, so a check moved between application code and SQL changes meaning, and NaN sorts above every real score.

The 2,147,483,647 limit is not theoretical either: lesson 23 shows two outages caused by integer ids running out, and why the int-to-bigint fix is itself a full table rewrite.

> **warn:** Review flags: `int / int` anywhere a fraction is expected (percentages, averages, ratios, rates); money in real, double precision or float columns, or in JavaScript numbers; `round()` on a value whose type might change; 32-bit int columns for counters and ids; division without a zero guard (`nullif(denominator, 0)` gives NULL in PostgreSQL instead of an error).

> **key:** SQL arithmetic keeps the input types: int / int truncates, float sums drift, and round() picks its tie rule from the type. Use numeric for money, cast before dividing, and decide what division by zero should return.

**Quiz:** `SELECT avg_spend FROM (SELECT sum(cents) / count(*) / 100 AS avg_spend FROM orders) t` with cents as integer. Three orders of 150, 150 and 200 cents. Result?
A. 1.66
B. 1.67
C. 1
D. 0

*Answer:* C. 1. sum is 500 and count 3, both integers: 500 / 3 = 166, then 166 / 100 = 1. The intended 1.67 needs numeric division, for example `round(sum(cents) / 100.0 / count(*), 2)`.

**Quiz:** A PostgreSQL column changes from numeric to double precision. Which call can now return a different value?
A. round(2.4)
B. floor(2.5)
C. abs(-2.5)
D. round(2.5)

*Answer:* D. round(2.5). Only ties are affected: numeric rounds 2.5 away from zero to 3, while double precision usually rounds half to even, giving 2. 2.4 rounds to 2 either way, and abs and floor have no tie rule.

## Lesson 11: Types that bend: SQLite affinity, quirks and PostgreSQL casts

PostgreSQL checks types strictly: a value is converted to the column type by a registered assignment cast ([value storage rules](https://www.postgresql.org/docs/17/typeconv-query.html)) or the statement fails. Those casts can still surprise: in our run, inserting the number 4.6 into an `int` column stored 5, and 1001 into a `text` column stored '1001', while 'lots' into `int` failed. SQLite bends much further. Assistants often prototype on SQLite (it is built into Python) and deploy on PostgreSQL, or the reverse, so knowing where SQLite bends is part of reviewing either.

SQLite stores every value with its own **storage class**: NULL, INTEGER, REAL, TEXT or BLOB. A column's declared type only gives it an **affinity**, a preference that SQLite applies when it can convert a value without losing information. The [datatypes page](https://www.sqlite.org/datatype3.html#type_affinity) describes this flexible typing; `typeof(x)` shows what was actually stored.

```
CREATE TABLE products (sku TEXT, qty INTEGER, price REAL, note);
INSERT INTO products VALUES (1001, '42', '9.50', 'x'), ('A-7', 'lots', 3, 5);
SELECT sku, typeof(sku), qty, typeof(qty), price, typeof(price) FROM products;
sku|typeof(sku)|qty|typeof(qty)|price|typeof(price)
1001|text|42|integer|9.5|real
A-7|text|lots|text|3.0|real

CREATE TABLE releases (version TEXT);
INSERT INTO releases VALUES ('9'), ('10'), ('2');
SELECT version FROM releases ORDER BY version;   -- 10, 2, 9
SELECT max(version) FROM releases;               -- 9

SELECT 9 < '10' AS int_vs_text, '9' < '10' AS text_vs_text;
int_vs_text|text_vs_text
1|0
```
*SQLite 3.51.0 shell (two outputs joined onto comment lines). 'lots' was stored in an INTEGER column as text. Version numbers stored as text sort as strings, so max() says 9.*

Three rules from the [comparison section](https://www.sqlite.org/datatype3.html#comparison_expressions) explain that output. Values of different storage classes compare by class: "An INTEGER or REAL value is less than any TEXT or BLOB value", so the integer 9 is less than the text '10' no matter what the digits say. Two TEXT values compare as strings, character by character, so '10' < '2' < '9'. And before comparing, SQLite may apply a column's affinity to the other operand: with a TEXT column, `WHERE sku = 1001` converts 1001 to '1001' and matches. That conversion only happens when a column with affinity is involved, so the same comparison written against an expression or a subquery result can stop matching.

**STRICT tables** (SQLite 3.37.0 and later) turn this off. The [STRICT tables page](https://www.sqlite.org/stricttables.html) says each column must be one of INT, INTEGER, REAL, TEXT, BLOB or ANY, and values that cannot be losslessly converted to the column type are rejected:

```
CREATE TABLE strict_products (sku TEXT, qty INTEGER) STRICT;
INSERT INTO strict_products VALUES ('A-7', 'lots');
Runtime error near line 15: cannot store TEXT value in INTEGER column strict_products.qty (19)
INSERT INTO strict_products VALUES ('A-8', '12');
SELECT qty, typeof(qty) FROM strict_products;
qty|typeof(qty)
12|integer
```
*SQLite 3.51.0. '12' converts losslessly and is stored as an integer; 'lots' is rejected.*

Two more SQLite behaviors from its [quirks page](https://www.sqlite.org/quirks.html) catch generated code, shown here through Python 3.15.2's `sqlite3` module (bundled SQLite 3.54.1):

- **Double-quoted strings.** Standard SQL uses `'single quotes'` for strings and `"double quotes"` for identifiers. SQLite accepts a double-quoted word as a string if no column has that name. So `WHERE status = "active"` works, until the day a column called `active` exists and the condition silently compares two columns.
- **Foreign keys are off by default.** SQLite parses `REFERENCES` clauses but only enforces them after `PRAGMA foreign_keys = ON`, on every connection. And the [pragma docs](https://www.sqlite.org/pragma.html#pragma_foreign_keys) add: "This pragma is a no-op within a transaction".

```
db.executescript("""
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, status TEXT);
INSERT INTO users VALUES (1, 'ana', 'active'), (2, 'bo', 'name');
CREATE TABLE orders (id INTEGER PRIMARY KEY, user_id INTEGER REFERENCES users(id));
""")
print(db.execute('SELECT id FROM users WHERE status = "active"').fetchall())
print(db.execute('SELECT id FROM users WHERE status = "name"').fetchall())
db.execute("INSERT INTO orders VALUES (10, 999)")
print("orphan order accepted:", db.execute("SELECT * FROM orders").fetchall())
db.execute("PRAGMA foreign_keys = ON")
db.execute("INSERT INTO orders VALUES (11, 999)")      # no error!
print("in_transaction:", db.in_transaction, "foreign_keys =",
      db.execute("PRAGMA foreign_keys").fetchone()[0])

# output (Python 3.15.2, SQLite 3.54.1):
[(1,)]
[]
orphan order accepted: [(10, 999)]
in_transaction: True foreign_keys = 0
```
*"name" is a column, so the second query compared status with name and found nothing. The INSERT opened an implicit transaction, so the PRAGMA was ignored and the second orphan also went in.*

**Predict:** How do you make that PRAGMA take effect in the script above?

*Answer:* Run it when no transaction is open: right after connecting, or after `db.commit()`. In our run, after `db.commit()` the same PRAGMA set `foreign_keys = 1`, and the next orphan insert raised `sqlite3.IntegrityError: FOREIGN KEY constraint failed`. Python's legacy transaction mode opens a transaction implicitly before INSERT, UPDATE, DELETE and REPLACE statements ([sqlite3 docs](https://docs.python.org/3.15/library/sqlite3.html#sqlite3-transaction-control-isolation-level)), which is why the PRAGMA silently did nothing. Lesson 17 returns to the module's transaction rules.

**Animation: Where a value's type is decided**
1. PostgreSQL: a quoted literal is resolved from context; a typed value goes through an assignment cast (4.6 into int is rounded to 5) or the statement fails.
2. SQLite (ordinary table): affinity converts what it can losslessly; anything else is stored as given. 'lots' lands in an INTEGER column as text.
3. SQLite STRICT table: lossless conversions still happen ('12' becomes 12), but a value that cannot convert is rejected, like PostgreSQL.

PostgreSQL has the opposite failure mode: strictness that generated code tries to work around. A quoted literal such as `'42'` has type *unknown* until context resolves it; the [operator type resolution rules](https://www.postgresql.org/docs/17/typeconv-oper.html) assume an unknown argument has the same type as the other side. So `WHERE ref = '42'` works on a text column and `WHERE id = '42'` works on an integer column. But `WHERE ref = 42` on a text column fails with `ERROR: operator does not exist: text = integer` and the hint to add explicit casts.

The tempting fix, `WHERE ref::int = 42`, has two problems: it fails at run time with an error as soon as any row holds a non-numeric `ref`, and it stops an index on `ref` from being used (lesson 22). Cast the parameter instead (`WHERE ref = 42::text`, or pass a string), or fix the column type.

SQLite has more quirks of the same kind on its [quirks page](https://www.sqlite.org/quirks.html). There is no BOOLEAN type: TRUE and FALSE are aliases for 1 and 0, so flags stored as the text 'true' and 'false' both convert to 0 in a WHERE clause. A PRIMARY KEY that is not an INTEGER PRIMARY KEY accepts NULLs ("This is a bug", kept for compatibility), so declare it NOT NULL. Without AUTOINCREMENT, ids of deleted rows can come back: the [AUTOINCREMENT page](https://www.sqlite.org/autoinc.html) says its purpose "is to prevent the reuse of ROWIDs from previously deleted rows".

NULL handling differs between engines for the same function name. SQLite's multi-argument max() returns NULL "if any argument is NULL" ([core functions](https://www.sqlite.org/lang_corefunc.html)); PostgreSQL's greatest() ignores NULLs, which its [docs](https://www.postgresql.org/docs/17/functions-conditional.html) call "a deviation from the SQL standard".

```
-- SQLite 3.51.0
CREATE TABLE flags (name TEXT, active);
INSERT INTO flags VALUES ('a','true'), ('b','false'), ('c',1), ('d',0), ('e','1');
SELECT group_concat(name) FROM flags WHERE active;         -- c,e
SELECT group_concat(name) FROM flags WHERE active = 1;     -- c
SELECT max(1, NULL, 3);                                    -- (null)
CREATE TABLE codes (code TEXT PRIMARY KEY, label TEXT);
INSERT INTO codes VALUES (NULL, 'x'), (NULL, 'y');         -- count(*) = 2
-- INTEGER PRIMARY KEY: insert a, b, c; delete id 3; insert d  -> ids 1, 2, 3
-- INTEGER PRIMARY KEY AUTOINCREMENT, same steps               -> ids 1, 2, 4

-- PostgreSQL 17.11
SELECT greatest(1, NULL, 3);                               -- 3
SELECT 'abcdef'::varchar(3);                               -- abc
INSERT INTO vc (s) VALUES ('abcdef');                      -- s is varchar(3)
ERROR:  value too long for type character varying(3)
```
*Text '1' matched WHERE active but not active = 1: in an untyped column the text stays text. The explicit varchar(3) cast truncated silently; the [character types page](https://www.postgresql.org/docs/17/datatype-character.html) says the SQL standard requires that.*

> **warn:** Review flags: numbers or dates stored in TEXT columns and then sorted or compared; SQLite schemas without STRICT where types matter; double-quoted strings in SQL; SQLite apps that never run `PRAGMA foreign_keys = ON` (or run it inside a transaction); casts applied to columns instead of parameters in PostgreSQL; booleans stored as text in SQLite; non-integer SQLite primary keys without NOT NULL; greatest()/max() code moved between engines; explicit `::varchar(n)` casts on user input.

> **key:** SQLite stores what you give it unless the table is STRICT, compares across storage classes by class, and enforces foreign keys only when asked outside a transaction. PostgreSQL refuses mismatches; fix them by typing the parameter, not by casting the column.

**Quiz:** A SQLite table stores app versions as TEXT: '1.9', '1.10', '1.2'. What does `SELECT max(version)` return?
A. '1.9'
B. '1.10'
C. '1.2'
D. An error, because versions are not numbers

*Answer:* A. '1.9'. TEXT values compare character by character: '1.9' vs '1.10' is decided at the third character, '9' > '1'. So '1.9' is the maximum. Store versions as separate integer parts, or compare with a version-aware function.

**Quiz:** A Python service opens a SQLite connection, inserts a row, then runs `PRAGMA foreign_keys = ON` and keeps using the connection. Are foreign keys enforced for later inserts in that transaction?
A. Yes, the pragma takes effect immediately
B. No, the pragma is a no-op inside the transaction the insert implicitly opened
C. Only for tables created after the pragma
D. Only after the connection is reopened

*Answer:* B. No, the pragma is a no-op inside the transaction the insert implicitly opened. The legacy sqlite3 transaction mode opened a transaction before the INSERT, and SQLite documents PRAGMA foreign_keys as a no-op within a transaction. Set it right after connecting, before any write.

## Lesson 12: JSON and arrays: ->> is text, JSON null is not NULL, jsonb_set erases

JSON columns let generated code skip schema design: settings, event payloads and feature flags go into one `jsonb` column. The NULL rules from lessons 2 and 3 still apply inside SQL, but JSON brings a second kind of null and a set of operators whose result types are easy to misread.

Start with the worst case. A profile endpoint sets an optional nickname with `jsonb_set`, the function that writes one key of a JSON document. The value comes from a request parameter. Watch the whole document when the parameter is missing.

```
CREATE TABLE prefs (user_id int PRIMARY KEY, data jsonb);
INSERT INTO prefs VALUES (1, '{"theme":"dark","lang":"en"}');
PREPARE set_nick(text) AS
  UPDATE prefs SET data = jsonb_set(data, '{nickname}', to_jsonb($1::text))
  WHERE user_id = 1;

EXECUTE set_nick('ada');
SELECT data FROM prefs;
 {"lang": "en", "theme": "dark", "nickname": "ada"}

EXECUTE set_nick(NULL);              -- the client sent no nickname
UPDATE 1
SELECT data FROM prefs;
  data
--------
 (null)
```
*PostgreSQL 17.11. One NULL parameter erased the theme and language too. PREPARE and EXECUTE stand in for a driver sending $1.*

`jsonb_set` is a **strict** function: when any argument is NULL, PostgreSQL does not call it and the result is NULL. `to_jsonb(NULL)` is SQL NULL, so the whole expression is NULL and the UPDATE stores it. A pgsql-general thread in October 2019 was titled ["jsonb_set() strictness considered harmful to data"](https://www.postgresql.org/message-id/20191019135900.GA23112@elch.exwg.net). The response, listed in the [PostgreSQL 13 release notes](https://www.postgresql.org/docs/release/13.0/), was a new function, `jsonb_set_lax()`, that "handles a NULL new value by either setting the specified key to a JSON null, deleting the key, raising an exception, or returning the jsonb value unmodified".

```
UPDATE prefs SET data = '{"theme":"dark","lang":"en"}';
SELECT jsonb_set_lax(data, '{nickname}', NULL)                         AS use_json_null,
       jsonb_set_lax(data, '{nickname}', NULL, true, 'delete_key')     AS delete_key,
       jsonb_set_lax(data, '{nickname}', NULL, true, 'return_target')  AS return_target
FROM prefs;
-- use_json_null:  {"lang": "en", "theme": "dark", "nickname": null}
-- delete_key:     {"lang": "en", "theme": "dark"}
-- return_target:  {"lang": "en", "theme": "dark"}

SELECT jsonb_set_lax(data, '{nickname}', NULL, true, 'raise_exception') FROM prefs;
ERROR:  JSON value must not be null

ALTER TABLE prefs ALTER COLUMN data SET NOT NULL;
EXECUTE set_nick(NULL);
ERROR:  null value in column "data" of relation "prefs" violates not-null constraint
```
*PostgreSQL 17.11 (the wide result is shown one column per line). 'use_json_null' is the default. A NOT NULL constraint on the column turns silent data loss into an error.*

Reading JSON has its own type trap. `->` returns **jsonb**; `->>` returns **text** ([JSON functions and operators](https://www.postgresql.org/docs/17/functions-json.html)). Text compares character by character, so as text `'10' < '9'`. PostgreSQL catches the mixed form (`payload->>'amount' > 9` fails with `operator does not exist: text > integer`), but the obvious "fix" of quoting the 9 compiles and compares strings.

There are also three different "nothing" states for a key: present with JSON `null`, missing, and SQL NULL. The docs, describing the null result of jsonb_typeof, warn that it "should not be confused with an SQL NULL". The table below came from six event payloads.

```
-- payloads: 1 {"amount":9}  2 {"amount":10}  3 {"amount":"10"}
--           4 {"amount":null}  5 {}  6 {"amount":25}
SELECT id FROM ev WHERE payload->>'amount' > '9';   -- (0 rows)
SELECT id FROM ev WHERE (payload->>'amount')::int > 9;   -- 2, 3, 6

SELECT id, payload->'amount' AS arrow, payload->>'amount' AS text_arrow,
       payload->'amount' IS NULL AS arrow_null, payload ? 'amount' AS has_key,
       jsonb_typeof(payload->'amount') AS type FROM ev ORDER BY id;
 id | arrow  | text_arrow | arrow_null | has_key |  type
----+--------+------------+------------+---------+--------
  1 | 9      | 9          | f          | t       | number
  2 | 10     | 10         | f          | t       | number
  3 | "10"   | 10         | f          | t       | string
  4 | null   | (null)     | f          | t       | null
  5 | (null) | (null)     | t          | f       | (null)
  6 | 25     | 25         | f          | t       | number

SELECT id FROM ev WHERE payload @> '{"amount":10}';   -- 2 only, not the string "10"
```
*PostgreSQL 17.11. The text comparison found nothing because '10', '25' and '9' sort as strings. The cast found 3 rows, including the string "10"; it would fail outright on a non-numeric string.*

**Animation: One key, three kinds of nothing**
1. Rows are payload shapes, columns are tests (1 = true, 0 = false). A number behaves as expected in every column.
2. JSON null: -> returns the jsonb value null, which IS NOT NULL in SQL, while ->> turns it into SQL NULL. Two operators, two answers.
3. Missing key: both operators return SQL NULL, so IS NULL cannot tell missing from JSON null when you use ->>. The ? operator (key exists) can.
4. Containment @> compares JSON types: {"amount":10} does not contain the string "10". A writer that sometimes sends strings splits your data in two.

A guard written with AND does not reliably protect a cast. `WHERE jsonb_typeof(payload->'amount') = 'number' AND (payload->'amount')::numeric > 9` failed in our run with `cannot cast jsonb string to type numeric`, because the [expression evaluation rules](https://www.postgresql.org/docs/17/sql-expressions.html#SYNTAX-EXPRESS-EVAL) say "The order of evaluation of subexpressions is not defined" and recommend a CASE "When it is essential to force evaluation order". `CASE WHEN jsonb_typeof(...) = 'number' THEN (payload->'amount')::numeric END > 9` returned 2 and 6. A JSON path test, `payload @? '$.amount ? (@ > 9)'`, also returned 2 and 6. For hot fields, a typed column (or a generated column) is the real fix.

Arrays follow the same "no error, wrong value" pattern. The [arrays chapter](https://www.postgresql.org/docs/17/arrays.html) says PostgreSQL uses "a one-based numbering convention" and that "null is returned if a subscript is outside the array bounds (this case does not raise an error)". Code translated from 0-based languages reads `tags[0]` and gets NULL.

```
SELECT ('{10,20,30}'::int[])[0] AS idx0, ('{10,20,30}'::int[])[1] AS idx1,
       ('{10,20,30}'::int[])[4] AS idx4;
  idx0  | idx1 |  idx4
--------+------+--------
 (null) |   10 | (null)

SELECT array_length('{}'::int[], 1) AS array_length, cardinality('{}'::int[]) AS cardinality;
 array_length | cardinality
--------------+-------------
       (null) |           0

SELECT 3 = ANY('{1,NULL}'::int[]) AS any_result, 3 <> ALL('{1,NULL}'::int[]) AS all_result;
 any_result | all_result
------------+------------
 (null)     | (null)
```
*PostgreSQL 17.11. `WHERE array_length(tags, 1) = 0` never matches an empty array; use cardinality(tags) = 0. `<> ALL` with a NULL element is lesson 3's NOT IN problem again.*

> **warn:** Review flags: jsonb_set or jsonb_insert whose new value comes from a parameter; JSON columns without NOT NULL; `->>` compared with a quoted number or date; casts of `->>` results guarded only by AND; IS NULL used to mean "key missing"; JSON written by more than one client (number versus string); `[0]` on PostgreSQL arrays; array_length() compared with 0.

> **key:** jsonb_set with a NULL value returns NULL and can erase the whole document: use jsonb_set_lax or coalesce, and NOT NULL. `->>` gives text, JSON null is not SQL NULL, and arrays are 1-based with NULL for out-of-range subscripts.

**Quiz:** `UPDATE users SET settings = jsonb_set(settings, '{bio}', to_jsonb($1::text)) WHERE id = $2` runs with $1 = None from Python. settings is nullable. What is stored?
A. settings with bio set to JSON null
B. settings unchanged
C. NULL: the whole settings document is gone
D. An error, because to_jsonb rejects NULL

*Answer:* C. NULL: the whole settings document is gone. to_jsonb(NULL) is SQL NULL, and jsonb_set is strict, so it returns NULL and the UPDATE stores it. jsonb_set_lax (default 'use_json_null') would store bio as JSON null; NOT NULL on settings would raise an error instead of losing data.

**Quiz:** Amounts 9, 10 and 25 are stored as JSON numbers. Which rows does `WHERE payload->>'amount' > '9'` return?
A. 10 and 25
B. None of them
C. 9, 10 and 25
D. An error: text > text is not allowed for JSON

*Answer:* B. None of them. `->>` returns text, so this is a string comparison. '10' and '25' sort before '9' (first characters 1 and 2 are less than 9), and '9' > '9' is false. Our run returned 0 rows. Compare as numbers with a CASE-guarded cast or a JSON path expression.

## Lesson 13: Timestamps: time zones, day boundaries, DST and now()

"Orders placed in January" sounds like the easiest query in the world. Four orders, stored in a `timestamptz` column: Jan 15 12:00, Jan 31 09:00, Jan 31 23:30 and Feb 1 00:10, all in UTC. The generated query:

```
SET TimeZone = 'UTC';
SELECT id FROM orders WHERE placed_at BETWEEN '2026-01-01' AND '2026-01-31' ORDER BY id;
 id
----
  1
(1 row)

SELECT id FROM orders WHERE placed_at >= '2026-01-01' AND placed_at < '2026-02-01' ORDER BY id;
 id
----
  1
  2
  3
(3 rows)
```
*PostgreSQL 17.11. BETWEEN missed both orders from January 31.*

The literal `'2026-01-31'`, compared with a timestamp, becomes **midnight at the start** of January 31. `BETWEEN a AND b` is inclusive on both ends, so it covers January 1 00:00 through January 31 00:00 and loses the last day. Writing `'2026-01-31 23:59:59'` still loses anything in the final second's fractions (PostgreSQL timestamps have microsecond resolution). The robust form is a **half-open range**: `>= start AND < next_start`. It also composes: consecutive months never overlap or leave gaps.

Now the harder part: whose January? `timestamptz` ("timestamp with time zone") does not store a time zone. The [date/time types page](https://www.postgresql.org/docs/17/datatype-datetime.html#DATATYPE-DATETIME-INPUT-TIME-STAMPS) says the input is converted to UTC, "the value is stored internally as UTC, and the originally stated or assumed time zone is not retained". When an input has no explicit zone, the session's **TimeZone** setting supplies it, and output is converted back to TimeZone for display.

```
SET TimeZone = 'Asia/Tokyo';
SELECT id FROM orders WHERE placed_at >= '2026-01-01' AND placed_at < '2026-02-01' ORDER BY id;
 id
----
  1
  2
(2 rows)

SELECT id, placed_at::date AS day FROM orders ORDER BY id;
 id |    day
----+------------
  1 | 2026-01-15
  2 | 2026-01-31
  3 | 2026-02-01
  4 | 2026-02-01
```
*PostgreSQL 17.11. The same query text, a different session setting, a different answer: in Tokyo (UTC+9) order 3 was placed on February 1.*

**Animation: One set of instants, two calendars**
1. Orders 2, 3 and 4 on a UTC clock (hours from Jan 31 00:00 UTC). The UTC day boundary is at 24: orders 2 and 3 are January, order 4 is February.
2. Tokyo is UTC+9, so its February 1 starts at 15:00 UTC on January 31 (time 15 here). The instants do not move; the boundary does.
3. So 'January' has 3 orders for a UTC session and 2 for a Tokyo session. Decide whose calendar the report uses and write it into the query instead of inheriting it from the session.

Every implicit conversion between `timestamptz` and a calendar value uses the session TimeZone: comparing with a zoneless literal, casting with `::date`, `date_trunc('day', ...)`, `extract(hour ...)`. A server, a cron job and a developer laptop can each have a different default. The fix is to name the zone: write literals with an offset (`'2026-01-01 00:00+09'`), or convert explicitly with `placed_at AT TIME ZONE 'Asia/Tokyo'`, or set TimeZone on every connection your application opens.

The other type, `timestamp` (without time zone), has the reverse problem. The same page says that for a value of that type "PostgreSQL will silently ignore any time zone indication":

```
SELECT '2026-03-01 10:00:00+05:30'::timestamp AS naive,
       '2026-03-01 10:00:00+05:30'::timestamptz AS aware;
        naive        |         aware
---------------------+------------------------
 2026-03-01 10:00:00 | 2026-03-01 04:30:00+00
```
*PostgreSQL 17.11, TimeZone UTC. The +05:30 offset was thrown away by timestamp and applied by timestamptz.*

An app that sends ISO strings with offsets into a `timestamp` column stores local wall-clock times from mixed zones, and nothing can recover the true instants later. Use `timestamptz` for moments in time.

Daylight saving time makes "one day" ambiguous. The [date/time functions page](https://www.postgresql.org/docs/17/functions-datetime.html) shows that adding `interval '1 day'` to a timestamptz keeps the wall-clock time, while `interval '24 hours'` adds exactly 24 hours. In America/New_York, DST began on March 8, 2026:

```
SET TimeZone = 'America/New_York';
SELECT '2026-03-07 12:00'::timestamptz + interval '1 day'    AS plus_day,
       '2026-03-07 12:00'::timestamptz + interval '24 hours' AS plus_24h;
        plus_day        |        plus_24h
------------------------+------------------------
 2026-03-08 12:00:00-04 | 2026-03-08 13:00:00-04
```
*PostgreSQL 17.11. That calendar day was 23 hours long. A 'remind me tomorrow' job and a 'expire after 24 hours' token need different intervals.*

**Predict:** Inside one transaction, a job inserts rows with `created_at = now()`, sleeps half a second, and inserts more. Do the two batches get different timestamps?

*Answer:* No. The [current date/time docs](https://www.postgresql.org/docs/17/functions-datetime.html#FUNCTIONS-DATETIME-CURRENT) say now() and CURRENT_TIMESTAMP return the start time of the current transaction, so they "do not change during the transaction". Our run printed `same_now = t` for both batches while `clock_timestamp()` had moved on by more than 0.5 seconds. Use `clock_timestamp()` for the actual current time, and remember that a long transaction stamps everything with its start time, which matters for "updated in the last 5 minutes" queries.

> **warn:** Review flags: BETWEEN on timestamps; date literals or zoneless timestamp parameters from the application compared with timestamptz; `::date`, date_trunc or extract on timestamptz without a named zone; `timestamp` columns receiving values with offsets; `interval '24 hours'` where a calendar day is meant (or the reverse); now() used to measure durations inside a transaction.

> **key:** timestamptz stores an instant; every conversion to a calendar date uses the session TimeZone unless you name a zone. Query time ranges as half-open intervals with explicit offsets, and pick '1 day' or '24 hours' on purpose.

**Quiz:** A report runs `SELECT count(*) FROM signups WHERE created_at::date = current_date` from a server whose TimeZone is UTC, for a business in California. At 18:00 California time (PDT, UTC-7), whose 'today' is counted?
A. California's today
B. The query fails because created_at has no zone
C. The date of the transaction start in California
D. The UTC date, which is already tomorrow in California

*Answer:* D. The UTC date, which is already tomorrow in California. Both the cast and current_date use the session TimeZone, UTC. At 18:00 PDT it is 01:00 UTC the next day, so the report counts the UTC day that has just started. Name the zone: `(created_at AT TIME ZONE 'America/Los_Angeles')::date`.

**Quiz:** Which predicate selects exactly the orders placed during March 2026 in UTC, whatever the session TimeZone?
A. `placed_at >= '2026-03-01 00:00+00' AND placed_at < '2026-04-01 00:00+00'`
B. `placed_at BETWEEN '2026-03-01' AND '2026-03-31'`
C. `date_trunc('month', placed_at) = '2026-03-01'`
D. `extract(month FROM placed_at) = 3`

*Answer:* A. `placed_at >= '2026-03-01 00:00+00' AND placed_at < '2026-04-01 00:00+00'`. Only the half-open range with explicit offsets is independent of the session. BETWEEN drops March 31; date_trunc and extract use the session zone, and extract(month) also matches March of every year.

## Lesson 14: Calendar arithmetic: months, ISO weeks, AT TIME ZONE and text dates

Lesson 13 was about *instants*: which moment a timestamp means and which zone turns it into a date. This lesson is about *calendar arithmetic*, adding months, counting weeks and converting between zones, where the code looks like plain addition and the calendar disagrees.

A subscription started on January 31 and renews monthly. Generated code stores the last renewal date and adds one month each time. Predict the third renewal.

```
SELECT date '2026-01-31' + interval '1 month' AS plus_1;                      -- 2026-02-28 00:00:00
SELECT date '2026-01-31' + interval '1 month' + interval '1 month' AS twice;  -- 2026-03-28 00:00:00
SELECT date '2026-01-31' + interval '2 months' AS plus_2;                     -- 2026-03-31 00:00:00

-- renewals computed from the previous renewal (chained)
-- 2026-01-31, 2026-02-28, 2026-03-28, 2026-04-28, 2026-05-28
-- renewals computed from the start date (anchored)
SELECT (timestamp '2026-01-31' + n * interval '1 month')::date AS anchored
FROM generate_series(0, 4) n;
-- 2026-01-31, 2026-02-28, 2026-03-31, 2026-04-30, 2026-05-31
```
*PostgreSQL 17.11 (results shown as comments; the chained list came from a recursive CTE adding one month per step). Adding a month twice is not adding two months.*

The [date/time operators section](https://www.postgresql.org/docs/17/functions-datetime.html) gives the rule: a months field "advances or decrements the date of the timestamp by the indicated number of months, keeping the day of month the same unless it would be past the end of the new month, in which case the last day of that month is used (For example, March 31 plus 1 month becomes April 30, but March 31 plus 2 months becomes May 31.)"

Clamping loses information. Once January 31 has become February 28, the 31 is gone, so every later step starts from the 28th. Month addition is therefore not associative: `(d + 1 month) + 1 month` can differ from `d + 2 months`. Compute every occurrence from a fixed anchor (`start + n * interval '1 month'`) instead of from the previous result.

**Animation: Chained versus anchored monthly renewals**
1. Both schedules start on January 31.
2. February has 28 days in 2026, so both clamp to the 28th.
3. March: the chained schedule starts from Feb 28 and stays on the 28th. The anchored one computes Jan 31 + 2 months = Mar 31.
4. From here the chain never recovers: every renewal falls on the 28th. Anchored renewals land on the last day of each month.

Subtracting timestamps has the opposite subtlety. `timestamptz - timestamptz` returns an interval of 24-hour days plus hours, while `age()` counts calendar fields. The docs show the pair: `121 days 23:00:00` from minus versus `4 mons` from age() for the same two instants. Across the March DST change in New York, midnight to midnight is 23 hours, so code that checks `end - start = interval '1 day'` fails on that day.

Weeks are their own calendar. ISO 8601 weeks start on Monday, and week 1 is the week that contains the year's first Thursday, so December 30, 2024 is in week 1 of ISO year 2025. The docs: "It's recommended to use the isoyear field together with week to get consistent results." Day-of-week has two numberings as well: `dow` gives Sunday 0, `isodow` gives Sunday 7.

```
SET TimeZone = 'America/New_York';
SELECT timestamptz '2026-03-09 00:00' - timestamptz '2026-03-08 00:00' AS diff;   -- 23:00:00
SELECT age(timestamptz '2026-03-09 00:00', timestamptz '2026-03-08 00:00');      -- 1 day

SELECT extract(week FROM date '2024-12-30') AS week,
       extract(year FROM date '2024-12-30') AS year,
       extract(isoyear FROM date '2024-12-30') AS isoyear,
       to_char(date '2024-12-30', 'YYYY-"W"IW') AS yyyy_iw,
       to_char(date '2024-12-30', 'IYYY-"W"IW') AS iyyy_iw;
 week | year | isoyear | yyyy_iw  | iyyy_iw
------+------+---------+----------+----------
    1 | 2024 |    2025 | 2024-W01 | 2025-W01

SELECT extract(dow FROM date '2026-01-04') AS dow, extract(isodow FROM date '2026-01-04') AS isodow;
 dow | isodow
-----+--------
   0 |      7                       -- a Sunday
```
*PostgreSQL 17.11. A weekly report keyed by year plus week puts December 30, 2024 into week 1 of 2024, a week that was already over in January 2024.*

`AT TIME ZONE` converts in *both* directions, and the direction depends on the input type. The [AT TIME ZONE table](https://www.postgresql.org/docs/17/functions-datetime.html#FUNCTIONS-DATETIME-ZONECONVERT): a `timestamp without time zone AT TIME ZONE zone` returns timestamptz, "assuming the given value is in the named time zone"; a `timestamp with time zone AT TIME ZONE zone` returns timestamp, "as the time would appear in that zone".

That bites when a `timestamp` column stores UTC wall-clock times, which the PostgreSQL wiki's [Don't Do This](https://wiki.postgresql.org/wiki/Don't_Do_This) page lists as a mistake of its own. Generated code that wants Tokyo time writes `at_utc AT TIME ZONE 'Asia/Tokyo'`, which *interprets* the UTC value as Tokyo time and moves it 9 hours the wrong way.

```
SET TimeZone = 'UTC';
CREATE TABLE logins (id int, at_utc timestamp);       -- UTC wall-clock, no zone
INSERT INTO logins VALUES (1, '2026-06-01 12:00');
SELECT at_utc AT TIME ZONE 'Asia/Tokyo'                     AS looks_like_tokyo,
       at_utc AT TIME ZONE 'UTC' AT TIME ZONE 'Asia/Tokyo'  AS tokyo_wall_clock
FROM logins;
    looks_like_tokyo    |  tokyo_wall_clock
------------------------+---------------------
 2026-06-01 03:00:00+00 | 2026-06-01 21:00:00

SET TimeZone = 'UTC+3';
SELECT timestamptz '2026-06-01 12:00:00+00' AS shown;   -- 2026-06-01 09:00:00-03
SET TimeZone = '+03:00';
SELECT timestamptz '2026-06-01 12:00:00+00' AS shown;   -- 2026-06-01 09:00:00-03

SELECT '2026-06-01 12:00:00.7'::timestamp(0) AS ts0;    -- 2026-06-01 12:00:01
```
*PostgreSQL 17.11. The wrong conversion is 18 hours off (03:00 instead of 21:00). 'UTC+3' and '+03:00' both put the session three hours west of UTC.*

Two details in that output. Zone names like `'UTC+3'` or `'+03:00'` are read as POSIX zone specs, where "The positive sign is used for zones west of Greenwich. (Note that this is the opposite of the ISO-8601 sign convention used elsewhere in PostgreSQL.)" ([POSIX time zone specs](https://www.postgresql.org/docs/17/datetime-posix-timezone-specs.html)). Use region names such as `'Europe/Moscow'`. And `timestamp(0)` *rounds* fractional seconds, so 12:00:00.7 became 12:00:01, a value up to half a second in the future; Don't Do This recommends `date_trunc('second', ...)` instead.

One more calendar effect hides in migrations. `ALTER TABLE ... ADD COLUMN created_at timestamptz DEFAULT now()` gave all 3 existing rows the same value in our run: per [ALTER TABLE](https://www.postgresql.org/docs/17/sql-altertable.html), a non-volatile default "is evaluated at the time of the statement" and used for all existing rows, and now() is transaction start time (lesson 13). Old rows claim they were created during the migration.

SQLite has no date type at all ([quirks, section 3.2](https://www.sqlite.org/quirks.html)): dates are usually TEXT, and TEXT compares character by character. Python code that writes `dt.isoformat()` stores `2026-01-01T10:00:00`, while `str(dt)` stores `2026-01-01 10:00:00`. The letter T (0x54) sorts after a space (0x20), so every T-style value counts as later than every space-style value on the same day, whatever the clock says. Offsets are ignored too, unless a date function parses them: SQLite's [date functions](https://www.sqlite.org/lang_datefunc.html) use UTC, and "Any non-zero HH:MM suffix is subtracted from the indicated date and time in order to compute zulu time".

```
-- SQLite 3.51.0
INSERT INTO ev VALUES (1, '2026-01-01T10:00:00'),      (2, '2026-01-01 23:00:00'),
                      (3, '2026-01-01T10:00:00Z'),     (4, '2026-01-01 09:00:00+05:30');
SELECT id FROM ev WHERE at > '2026-01-01 12:00:00';    -- 1, 2, 3
SELECT id, datetime(at) FROM ev;                       -- 10:00, 23:00, 10:00, 03:30
SELECT id FROM ev WHERE datetime(at) > '2026-01-01 12:00:00';   -- 2

# Python 3.15.2 sqlite3, detect_types=PARSE_DECLTYPES, column declared timestamp
DeprecationWarning: The default datetime adapter is deprecated as of Python 3.12
stored: '2026-01-01 09:00:00+05:30'      (an aware datetime, written by the default adapter)
read back: ValueError: invalid literal for int() with base 10: b'00+05'
```
*Rows 1 and 3 (10:00) matched '> 12:00' only because of the T. Normalizing with datetime() fixed the comparison. Python's deprecated default converter could not even read back what its default adapter wrote.*

> **tip:** Python's [sqlite3 docs](https://docs.python.org/3.15/library/sqlite3.html#default-adapters-and-converters-deprecated) deprecate the default adapters and converters since 3.12 and note that the default timestamp converter "ignores UTC offsets in the database and always returns a naive datetime.datetime object". Register explicit adapters, and store one canonical format: UTC text with a fixed separator, or Unix epoch integers.

> **warn:** Review flags: recurring dates computed from the previous occurrence; durations compared with `interval '1 day'`; `extract(week)` or `IW` combined with the calendar year; dow where isodow was meant; AT TIME ZONE on a timestamp column holding UTC; offset strings as TimeZone names; timestamp(0); DEFAULT now() added to a table with existing rows; SQLite dates compared as raw text, or written in two formats.

> **key:** Calendar arithmetic is not ordinary arithmetic: month addition clamps and does not chain, days are not always 24 hours, ISO weeks belong to ISO years, and AT TIME ZONE flips direction with the input type. Anchor recurrences, pair week with isoyear, and in SQLite store dates in one canonical form.

**Quiz:** A monthly plan starts on 2026-01-31. Code computes each renewal as `previous_renewal + interval '1 month'`. What is the date of the third renewal (the fourth date in the schedule)?
A. 2026-04-30
B. 2026-04-28
C. 2026-04-29
D. 2026-05-01

*Answer:* B. 2026-04-28. The first renewal clamps to 2026-02-28, and every later step starts from the 28th: 03-28, then 04-28. Computing from the anchor (start + 3 months) gives 2026-04-30.

**Quiz:** A SQLite table mixes rows written by `isoformat()` ('2026-01-01T10:00:00') and by `str()` ('2026-01-01 23:00:00'). Which rows does `WHERE at > '2026-01-01 12:00:00'` return?
A. Only the 23:00 row
B. Both rows, because 'T' sorts after a space
C. Neither, because SQLite cannot compare dates
D. Only the 10:00 row

*Answer:* B. Both rows, because 'T' sorts after a space. The comparison is between strings. They match up to the 11th character, where the T (0x54) is greater than the space (0x20), so the 10:00 value counts as later than 12:00. The 23:00 row matches legitimately. Compare datetime(at) instead, and store one format.

## Lesson 15: Text comparison: collations, case and padding

Is `'a' < 'B'`? In ASCII, uppercase letters come first (B is 66, a is 97), so no. In a dictionary, yes. A database answers according to a **collation**: the rule set that defines how strings sort and which strings are equal. PostgreSQL gets collations from the operating system's C library (libc) or from ICU, the International Components for Unicode library (version 17 also has a builtin provider that offers only C and C.UTF-8); the [collation chapter](https://www.postgresql.org/docs/17/collation.html) explains libc and ICU. The `"C"` collation compares bytes.

```
SELECT 'a' < 'B' COLLATE "C" AS c_cmp, 'a' < 'B' COLLATE "en-x-icu" AS icu_cmp;
 c_cmp | icu_cmp
-------+---------
 f     | t

-- the same nine names sorted two ways
SELECT string_agg(n, ' ' ORDER BY n COLLATE "C") AS c_order FROM names;
 10 9 Banana Zebra _id apple banana eclair Éclair

SELECT string_agg(n, ' ' ORDER BY n COLLATE "en-x-icu") AS icu_en FROM names;
 _id 10 9 apple banana Banana eclair Éclair Zebra
```
*PostgreSQL 17.11 built with ICU (908 ICU collations available). Byte order puts every capital before every lowercase letter; English ICU order interleaves them. Neither sorts '9' after '10'.*

**Animation: One list, two collations**
1. Byte order (COLLATE "C"): digits, then capitals, then underscore, then lowercase, then accented letters (their UTF-8 bytes are above 127).
2. English ICU order: punctuation first, then digits, then letters alphabetically with case and accents as tie-breakers: banana before Banana, eclair before Éclair.
3. The order you see depends on the collation of the column or of the database, which is set when the database is created. Code that sorts in SQL and binary-searches in the app, or merges results from two databases, breaks when they differ.

Equality is a separate question. PostgreSQL's ordinary collations are **deterministic**: per the [nondeterministic collations section](https://www.postgresql.org/docs/17/collation.html#COLLATION-NONDETERMINISTIC), they consider strings equal only if they consist of the same byte sequence. So `'Ana@Example.com' = 'ana@example.com'` is false, and a `UNIQUE (email)` constraint happily stores both:

```
CREATE TABLE accounts (email text UNIQUE);
INSERT INTO accounts VALUES ('Ana@Example.com');
INSERT INTO accounts VALUES ('ana@example.com');      -- INSERT 0 1: a second account
SELECT count(*) FROM accounts WHERE email = 'ana@example.com';  -- 1
SELECT count(*) FROM accounts WHERE email LIKE 'ana%';         -- 1
SELECT count(*) FROM accounts WHERE email ILIKE 'ana%';        -- 2

-- after deleting the duplicate: enforce case-insensitive uniqueness
CREATE UNIQUE INDEX accounts_email_lower ON accounts (lower(email));
INSERT INTO accounts VALUES ('ANA@example.com');
ERROR:  duplicate key value violates unique constraint "accounts_email_lower"
DETAIL:  Key (lower(email))=(ana@example.com) already exists.
```
*PostgreSQL 17.11. An expression index on lower(email) makes uniqueness case-insensitive; queries must then filter on lower(email) too, to use it.*

The expression-index pattern comes straight from the [manual on indexes on expressions](https://www.postgresql.org/docs/17/indexes-expressional.html), which uses `lower(col1)` as its example. Another option is a **nondeterministic collation** that ignores case:

```
CREATE COLLATION ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
SELECT 'Ana@Example.com' = 'ana@example.com' COLLATE ci AS ci_equal;
 ci_equal
----------
 t

SELECT 'abc' LIKE 'a%' COLLATE ci AS like_ci;
ERROR:  nondeterministic collations are not supported for LIKE
```
*PostgreSQL 17.11. 'ks-level2' compares base letters and accents but not case. LIKE refuses such collations in version 17.*

That LIKE error is version-specific. The PostgreSQL 17 [pattern matching page](https://www.postgresql.org/docs/17/functions-matching.html) says the pattern matching operators do not support nondeterministic collations; the [PostgreSQL 18 release notes](https://www.postgresql.org/docs/release/18.0/) list "Allow LIKE with nondeterministic collations". Code generated against one version can fail on the other.

SQLite does the opposite by default: its [LIKE](https://www.sqlite.org/lang_expr.html#like) is case-insensitive, but only for ASCII. The docs' example: `'a' LIKE 'A'` is true but `'æ' LIKE 'Æ'` is false. A search box tested with English names works and fails for other languages. Unicode normalization (é as one code point versus e plus a combining accent) is another source of "equal-looking strings are not equal"; *Encodings, parsers and Unicode attacks* covers it.

Finally, the fixed-width type `char(n)`. The [character types page](https://www.postgresql.org/docs/17/datatype-character.html) says values are padded with spaces to width n, but trailing spaces are treated as semantically insignificant and disregarded when comparing two `char` values. In our run `'ab'::char(5) = 'ab   '::char(5)` was true, `length('ab   '::char(5))` was 2, and concatenating `'ab'::char(5) || '|'` gave `ab|`, while for `text`, `'ab ' = 'ab'` was false. Moving data between char and text columns changes equality. There is rarely a reason to use char(n) in new schemas.

Case functions have the same limits. SQLite's [lower() and upper()](https://www.sqlite.org/lang_corefunc.html) work "for ASCII characters only" unless the ICU extension is loaded; our run returned `upper('é')` as `é`, so `lower(email)` normalization in SQLite leaves non-ASCII addresses distinct. PostgreSQL 18 adds `casefold()` for "more sophisticated case-insensitive matching" ([18.0 release notes](https://www.postgresql.org/docs/release/18.0/)), because some characters have several case forms.

Collations can also change underneath you. The PostgreSQL wiki's [locale data changes](https://wiki.postgresql.org/wiki/Locale_data_changes) page warns that when an operating system upgrade changes libc's sort rules (glibc 2.28, released 2018-08-01, was a major one), an existing text index can "fail to find data that is actually there" and "an update could insert duplicate data". Plan a REINDEX of text indexes with OS upgrades.

> **warn:** Review flags: UNIQUE on email, username or other identifiers without case normalization; `WHERE lower(x) = ...` without a matching expression index; ORDER BY on names assumed to match application-side sorting; LIKE-based search tested only with ASCII; LIKE patterns built from user input without escaping `_` and `%` (in our run `'axb' LIKE 'a_b'` was true); char(n) columns.

> **key:** String order and string equality are defined by the collation, not by the characters you see. Decide case and accent rules explicitly (lower() with an expression index, or a nondeterministic ICU collation), and check what LIKE supports in your version.

**Quiz:** A PostgreSQL table has `username text UNIQUE` with the default deterministic collation. Which pair can both be inserted?
A. 'alice' and 'alice'
B. 'alice' and 'Alice'
C. Neither pair
D. Only if the column is varchar

*Answer:* B. 'alice' and 'Alice'. A deterministic collation treats strings as equal only if their bytes are identical. 'alice' and 'Alice' differ, so both are accepted. Use a unique index on lower(username) or a case-insensitive nondeterministic collation.

**Quiz:** On SQLite with default settings, `SELECT count(*) FROM people WHERE name LIKE 'émile%'` and the table has 'Émile Zola'. What is the count?
A. 1, LIKE is case-insensitive
B. 1, because SQLite normalizes Unicode
C. An error, LIKE does not accept accents
D. 0, SQLite only folds case for ASCII letters

*Answer:* D. 0, SQLite only folds case for ASCII letters. SQLite's LIKE ignores case only for ASCII characters by default. É and é are outside ASCII, so they do not match. The ICU extension adds full Unicode case folding.

## Lesson 16: Lost updates: read-modify-write under Read Committed

Every bug so far shows up with one user. This one needs two at the same moment, which is why tests almost never catch it. The code reads a value, computes a new value in the application, and writes it back. Generated code does this constantly: decrement stock, add to a balance, append to a JSON list, bump a counter.

To reproduce it, two `psql` sessions (psql is PostgreSQL's command-line client; `\gset` stores a query result in a psql variable) A and B run the same script 0.1 seconds apart against an item with stock 5. Each reads the stock into a variable, waits half a second (standing in for application work), and writes stock minus one.

```
-- buy.sql (psql script; :stock holds the value read)
BEGIN;
SELECT stock FROM items WHERE id = 7 \gset
\echo :who read stock = :stock
SELECT pg_sleep(0.5) \g /dev/null
UPDATE items SET stock = :stock - 1 WHERE id = 7;
COMMIT;
\echo :who wrote stock = :stock - 1

-- output (PostgreSQL 17.11, default isolation):
A read stock = 5
B read stock = 5
A wrote stock = 5 - 1
B wrote stock = 5 - 1
final stock = 4
```
*Two units sold, stock went down by one. Both transactions committed without error.*

This is a **lost update**: B's write is based on a value that A's commit made stale, so A's change disappears. The transaction did not help, because PostgreSQL's default isolation level is **Read Committed**. The [isolation docs](https://www.postgresql.org/docs/17/transaction-iso.html#XACT-READ-COMMITTED) say a SELECT at this level "sees only data committed before the query began". Nothing stops another transaction from changing the row between your SELECT and your UPDATE, and nothing tells your UPDATE that it happened. Isolation levels, snapshots and the full anomaly catalogue are the subject of *MVCC and transaction isolation levels*; here we focus on spotting the pattern and choosing a fix.

**Animation: Two requests, one lost decrement**
1. A reads stock 5. 0.1 s later B reads stock 5. Neither read locks anything, so both proceed.
2. Both compute 5 - 1 = 4 in the application while they wait.
3. A writes stock = 4 and commits. B's UPDATE then writes stock = 4 too: a literal value, computed from the stale read. A's decrement is lost.
4. With SELECT ... FOR UPDATE, B's read waits for A's row lock. After A commits, B reads 4 and writes 3. The final stock is correct.

There are four standard fixes. All four were run with the same two-session harness:

1. **Let the database do the arithmetic.** `UPDATE items SET stock = stock - 1 WHERE id = 7 AND stock > 0 RETURNING stock`. The docs explain why this is safe under Read Committed: if a concurrent transaction updated the row first, the second updater waits for it to commit, then the WHERE clause "is re-evaluated to see if the updated version of the row still matches" and the update applies to the new version. Output: A got 4, B got 3.
2. **Lock the row when you read it.** `SELECT stock ... FOR UPDATE` makes B's read wait until A commits; B then reads 4. Output: A wrote 5 - 1, B read 4 and wrote 4 - 1, final 3.
3. **Optimistic concurrency.** Keep a `version` column and write `UPDATE ... SET stock = :new, version = version + 1 WHERE id = 7 AND version = :read_version`. The loser updates 0 rows and must retry. Output: A updated 1 row, B updated 0.
4. **A stronger isolation level.** Under Repeatable Read the second writer gets an error instead of overwriting.

```
-- fix 3 output: B's write matched no row, and the app must check that
A read stock = 5 version = 0
B read stock = 5 version = 0
A rows updated = 1
B rows updated = 0
final stock = 4

-- fix 4: BEGIN ISOLATION LEVEL REPEATABLE READ; ... same script
A read stock = 5
B read stock = 5
A done
psql:ex/11_rr.sql:6: ERROR:  could not serialize access due to concurrent update
B done
final stock = 4
```
*PostgreSQL 17.11. Stock 4 is correct here because B did not happen; both fixes only work if the application notices (row count 0, or SQLSTATE 40001) and retries B.*

Fixes 3 and 4 move the burden to the caller. The docs say an application receiving the serialization error "should abort the current transaction and retry the whole transaction from the beginning", and the [serialization failure page](https://www.postgresql.org/docs/17/mvcc-serialization-failure-handling.html) gives the code to look for: SQLSTATE (the five-character standard error code drivers expose) `40001` (serialization_failure), and also suggests retrying deadlocks, `40P01`. Generated code that uses Repeatable Read or Serializable but has no retry loop just converts lost updates into 500 errors. And optimistic updates that ignore the affected row count are no better than the original bug.

Which fix to prefer? If the new value can be expressed in SQL, fix 1 is simplest and has no retry. Use FOR UPDATE when the decision needs application logic and the lock is short. Use version columns when a user edits a form for minutes, since holding a row lock that long blocks others.

> **tip:** Fix 4 is PostgreSQL behavior. The [Hermitage](https://github.com/ept/hermitage) isolation tests mark MySQL/InnoDB's default level, also named REPEATABLE READ, as not preventing lost updates, so the same switch on MySQL leaves the race in place. Lesson 18 covers races across several rows, which need fixes of their own.

> **warn:** Review flags: a SELECT followed by an UPDATE that writes a value computed from the SELECT (`stock = :new_stock`, `balance = :balance`, `data = :json_with_appended_item`); ORM code that loads an object, changes an attribute and saves (lesson 20); Repeatable Read or Serializable without a retry on 40001; optimistic updates whose row count is never checked.

> **key:** A plain SELECT promises nothing about the row a moment later. Either write the change as one UPDATE that computes from the current row, lock the row with FOR UPDATE, or detect the conflict (version column, 40001) and retry.

**Quiz:** Two concurrent requests each run `UPDATE accounts SET balance = balance + 50 WHERE id = 1` under Read Committed, starting from 100. Final balance?
A. 200
B. 150, one update is lost
C. Either 150 or 200 depending on timing
D. One request fails with a serialization error

*Answer:* A. 200. The second UPDATE waits for the first to commit, then re-evaluates its WHERE clause against the new row version and computes balance + 50 from 150. Arithmetic inside the UPDATE is not a read-modify-write in the application, so nothing is lost.

**Quiz:** A service switched to `REPEATABLE READ` to stop lost updates. Under load, users now see occasional 500 errors and the stock is correct. What is missing?
A. Nothing, errors are the expected cost
B. A retry loop that re-runs the whole transaction on SQLSTATE 40001
C. Switching back to Read Committed and adding sleep() between read and write
D. An index on the stock column

*Answer:* B. A retry loop that re-runs the whole transaction on SQLSTATE 40001. Repeatable Read turns the lost update into a serialization failure. The docs say to retry the whole transaction from the beginning; without that, the conflict surfaces to the user as an error.

## Lesson 17: Check-then-insert, upsert snapshots and aborted transactions

The insert-side twin of the lost update is **check-then-insert**: "if no member with this email exists, create one". Generated `get_or_create` helpers look like this, and with two concurrent signups for the same email both checks pass:

```
SELECT count(*) AS found FROM members WHERE email = 'ana@example.com' \gset
SELECT pg_sleep(0.5) \g /dev/null
\if :found
\else
INSERT INTO members (email) VALUES ('ana@example.com');
\echo :who sent INSERT
\endif

-- output, no unique constraint:
A found = 0
B found = 0
A sent INSERT
B sent INSERT
rows for ana = 2

-- output, after ALTER TABLE members ADD UNIQUE (email):
A found = 0
B found = 0
A sent INSERT
psql:ex/13_getorcreate.sql:7: ERROR:  duplicate key value violates unique constraint "members_email_key"
DETAIL:  Key (email)=(ana@example.com) already exists.
B sent INSERT
rows for ana = 1
```
*PostgreSQL 17.11, two psql sessions 0.1 s apart. Only a unique constraint stops the duplicate; the SELECT never could. (psql printed B's echo line after the error because the script keeps going.)*

No isolation level below Serializable makes the check reliable: at Read Committed, neither session can see the other's uncommitted row, and a row that does not exist yet cannot be locked with FOR UPDATE. The rule is: **uniqueness is enforced by a unique constraint or not at all**. Django's documentation says the same about its `get_or_create()`: it is atomic only "assuming that the database enforces uniqueness of the keyword arguments", and otherwise "concurrent calls to this method may result in multiple rows with the same parameters being inserted" ([QuerySet reference](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#get-or-create)).

With the constraint in place, the clean pattern is to attempt the insert and handle the conflict: `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING id`, then, if no row came back, SELECT the existing one. One tempting way to do both in a single statement has a subtle flaw:

```
BEGIN;
WITH ins AS (
  INSERT INTO members (email) VALUES ('ana@example.com')
  ON CONFLICT (email) DO NOTHING RETURNING id, 'created' AS how)
SELECT id, how FROM ins
UNION ALL
SELECT id, 'found' FROM members
WHERE email = 'ana@example.com' AND NOT EXISTS (SELECT 1 FROM ins);
SELECT pg_sleep(0.5) \g /dev/null
COMMIT;

-- output, sessions A and B 0.1 s apart:
A:
 id |   how
----+---------
  1 | created
(1 row)

B:
 id | how
----+-----
(0 rows)
```
*PostgreSQL 17.11. B's insert waited for A, then hit the conflict and inserted nothing. Its SELECT branch also found nothing: B got no id at all.*

**Predict:** The row exists by the time B's insert gives up. Why does B's `SELECT id FROM members WHERE email = ...` branch not see it?

*Answer:* All parts of one statement share one snapshot. The [WITH docs](https://www.postgresql.org/docs/17/queries-with.html#QUERIES-WITH-MODIFYING) say the sub-statements "are executed with the same snapshot", so they cannot see one another's effects, or anything committed after the statement began. B's snapshot was taken before A committed. The insert's conflict check sees A's committed row (it waited for it), but the SELECT reads B's old snapshot. The fix is a second statement: under Read Committed each new statement takes a fresh snapshot, so a follow-up SELECT finds A's row.

**Animation: Why B's upsert returns nothing**
1. A inserts ana and keeps its transaction open. The row exists but is uncommitted.
2. B's statement starts and takes its snapshot now. A's row is not in it.
3. B's insert finds a conflicting uncommitted key and waits for A to finish.
4. A commits. B's insert now sees a committed conflict and does nothing, so RETURNING gives no row.
5. B's SELECT branch reads with the old snapshot and finds no ana either. Zero rows. A second statement would see the committed row.

Errors inside transactions are the next trap. In PostgreSQL, once any statement in a transaction fails, the transaction is **aborted**: every following statement is refused until the transaction ends, and `COMMIT` then performs a rollback. Generated code that catches the duplicate-key exception and carries on in the same transaction loses everything:

```
BEGIN;
INSERT INTO t VALUES (1);
INSERT INTO t VALUES (1);
ERROR:  duplicate key value violates unique constraint "t_pkey"
INSERT INTO t VALUES (2);
ERROR:  current transaction is aborted, commands ignored until end of transaction block
COMMIT;
ROLLBACK
SELECT count(*) FROM t;   -- 0

BEGIN;
INSERT INTO t VALUES (1);
SAVEPOINT s;
INSERT INTO t VALUES (1);
ERROR:  duplicate key value violates unique constraint "t_pkey"
ROLLBACK TO SAVEPOINT s;
INSERT INTO t VALUES (2);
COMMIT;
SELECT count(*) FROM t;   -- 2
```
*PostgreSQL 17.11 (DETAIL lines trimmed). COMMIT answered ROLLBACK. A SAVEPOINT lets you undo just the failed statement and continue.*

Python's `sqlite3` module has its own transaction surprises. In its default (legacy) mode, an INSERT implicitly opens a transaction, and `close()` does not commit it; the [docs](https://docs.python.org/3.15/library/sqlite3.html#sqlite3.Connection.close) say "Make sure to commit() before closing to avoid losing pending changes". The connection's `with` block commits or rolls back, but "neither implicitly opens a new transaction on entry nor closes the connection". Python 3.12 added the `autocommit` attribute for PEP 249-style control, and 3.15 made all `connect()` parameters except the database keyword-only.

```
conn = sqlite3.connect(db)
conn.execute("CREATE TABLE IF NOT EXISTS log (msg TEXT)")
conn.execute("INSERT INTO log VALUES ('hello')")
print("in_transaction:", conn.in_transaction)
conn.close()                       # no commit()
print("rows after close:", sqlite3.connect(db).execute("SELECT count(*) FROM log").fetchone()[0])
with sqlite3.connect(db) as conn:  # commits on success...
    conn.execute("INSERT INTO log VALUES ('world')")
print("rows after with:", sqlite3.connect(db).execute("SELECT count(*) FROM log").fetchone()[0])
print("still open:", conn.execute("SELECT 1").fetchone())  # ...but does not close

# python3 -X dev (3.15.2, SQLite 3.54.1):
in_transaction: True
rows after close: 0
rows after with: 1
still open: (1,)
<sys>:0: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x1056e5750>
```
*The first insert vanished. -X dev turns on ResourceWarning, which flags connections that were never closed (further identical warnings trimmed).*

> **warn:** Review flags: SELECT-then-INSERT for anything that must be unique, without a unique constraint; single-statement upserts that also SELECT the existing row (PostgreSQL 19 adds `ON CONFLICT DO SELECT`, which returns the conflicting row: [release notes](https://www.postgresql.org/docs/release/19.0/)); exceptions caught inside a PostgreSQL transaction without a savepoint or rollback; sqlite3 code without commit(), or that treats `with connect(...)` as closing the connection.

> **key:** Only a unique constraint enforces uniqueness. Insert with ON CONFLICT, then look up the existing row in a separate statement. After an error in a PostgreSQL transaction, roll back (or to a savepoint); and in Python's sqlite3, commit explicitly and close explicitly.

**Quiz:** A Django view calls `Tag.objects.get_or_create(name=n)` from many workers, and `name` has no unique constraint. What can happen?
A. Nothing, get_or_create is atomic
B. The second call blocks until the first commits
C. Django raises IntegrityError every time
D. Duplicate tags with the same name can be inserted

*Answer:* D. Duplicate tags with the same name can be inserted. Django documents get_or_create as atomic only if the database enforces uniqueness of the lookup fields. Without the constraint, two workers can both miss in the get() and both insert.

**Quiz:** Inside one PostgreSQL transaction, code inserts an audit row, then tries an insert that violates a unique key, catches the exception, logs it and calls COMMIT. What is stored?
A. Nothing; the failed statement aborted the transaction and COMMIT rolled it back
B. The audit row only
C. Both rows, because the exception was caught
D. The audit row, and the duplicate is skipped

*Answer:* A. Nothing; the failed statement aborted the transaction and COMMIT rolled it back. Catching the exception in the client does not repair the server-side transaction. It stays aborted, later commands are refused, and COMMIT performs a ROLLBACK. Use a savepoint around the risky insert.

## Lesson 18: Queues, write skew and deadlocks: concurrency beyond lost updates

Lessons 16 and 17 fixed races on *one* row: compute in the UPDATE, lock it, or let a constraint decide. Three common patterns in generated backends race across *several* rows, and those fixes do not cover them: claiming jobs from a queue table, checking a rule that spans rows, and updating rows in whatever order the request lists them.

First, a job queue. Two workers run the code an assistant usually writes: select the oldest queued job, then mark it running. The harness is lesson 16's: two psql sessions 0.1 seconds apart, PostgreSQL 17.11, Read Committed.

```
-- worker script (each worker runs this; :id is set by \gset)
BEGIN;
SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1 \gset
SELECT pg_sleep(0.5) \g /dev/null              -- stands in for setup work
UPDATE jobs SET status = 'running', worker = :'who' WHERE id = :id;
COMMIT;

-- output with jobs 1, 2, 3 queued:
A claimed job 1
B claimed job 1
 id | status  | worker
----+---------+--------
  1 | running | B
  2 | queued  |
  3 | queued  |
```
*Both workers ran job 1. B's UPDATE waited for A's row lock, then overwrote A's claim. Jobs 2 and 3 sat idle.*

The single-statement rewrite looks atomic but is not. `UPDATE jobs SET status = 'running' WHERE id = (SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1) RETURNING id` also handed job 1 to both workers in our run. Lesson 16's rule explains it: after waiting for A's lock, B's UPDATE re-checks its *own* WHERE clause against the new row version, but the subquery's answer (id 1) was computed from the snapshot taken before the wait and is not recomputed. Adding `AND status = 'queued'` to the outer WHERE stopped the double claim, but then B updated 0 rows and went idle while jobs 2 and 3 were waiting.

The documented answer is a locking read that skips rows another transaction holds. [SELECT's locking clause](https://www.postgresql.org/docs/17/sql-select.html#SQL-FOR-UPDATE-SHARE) says: "With SKIP LOCKED, any selected rows that cannot be immediately locked are skipped. Skipping locked rows provides an inconsistent view of the data, so this is not suitable for general purpose work, but can be used to avoid lock contention with multiple consumers accessing a queue-like table."

```
BEGIN;
UPDATE jobs SET status = 'running', worker = :'who'
 WHERE id = (SELECT id FROM jobs WHERE status = 'queued'
             ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
 RETURNING :'who' AS who, id;
SELECT pg_sleep(0.5) \g /dev/null
COMMIT;

-- output, same two-worker harness:
 who | id
-----+----
 A   |  1
 who | id
-----+----
 B   |  2
```
*PostgreSQL 17.11. B skipped the row A had locked and claimed job 2 without waiting. Django spells it select_for_update(skip_locked=True), SQLAlchemy with_for_update(skip_locked=True).*

**Animation: Two workers, one queue**
1. Naive claim: both workers read 'oldest queued job' before either writes. Both see job 1.
2. A marks job 1 running and commits. B's UPDATE waited for A's row lock, then wrote job 1 again. The job runs twice.
3. FOR UPDATE SKIP LOCKED: A locks job 1 as it selects it. B's select skips the locked row and locks job 2 instead.
4. Each worker updates the row it locked. No waiting, no double claim; the inconsistent view is the point.

The second pattern is **write skew**: two transactions read an overlapping set of rows, each checks a rule, and each writes a *different* row, so together they break the rule. The textbook case: at least one doctor must stay on call. Alice and Bob are both on call; each checks "at least 2 on call" and then takes only themself off.

No row is written twice, so there is no row lock conflict and nothing for lesson 16's fixes to catch. The [Hermitage](https://github.com/ept/hermitage) test suite lists this anomaly (G2-item, "write skew on disjoint read") as prevented in PostgreSQL only by Serializable, not by Repeatable Read, which is snapshot isolation. *MVCC and transaction isolation levels* (lessons 4 and 6) explains why; here is what it looks like.

```
-- each doctor: count on-call doctors, sleep 0.5 s, go off call if the count was >= 2
-- READ COMMITTED
alice saw 2 on call
bob saw 2 on call
alice=false bob=false
-- REPEATABLE READ
alice saw 2 on call
bob saw 2 on call
alice=false bob=false
-- SERIALIZABLE
alice saw 2 on call
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during write.
HINT:  The transaction might succeed if retried.
bob saw 2 on call
alice=false bob=true
```
*PostgreSQL 17.11, two-session harness. Under Read Committed and Repeatable Read nobody is on call. Serializable aborted Bob's transaction with SQLSTATE 40001 (Alice had already committed); a retry would see one doctor and stay on call.*

Fixes for write skew: run the transaction at Serializable and retry on 40001; or *materialize* the conflict by locking one shared row that every such transaction must touch (`SELECT ... FROM wards WHERE id = :ward FOR UPDATE`); or express the rule as a constraint, such as an exclusion constraint for overlapping bookings. Overbooking, "at least one admin" and transfers checked against a total across accounts all have this shape.

The third pattern is a **deadlock**: transaction A holds a lock B needs while B holds a lock A needs. PostgreSQL detects the cycle and aborts one of them with SQLSTATE 40P01. The [explicit locking chapter](https://www.postgresql.org/docs/17/explicit-locking.html#LOCKING-DEADLOCKS) says: "The best defense against deadlocks is generally to avoid them by being certain that all applications using a database acquire locks on multiple objects in a consistent order."

```
-- transfer A: account 1 to 2; transfer B: account 2 to 1; each updates the
-- source row, sleeps 0.5 s, then updates the destination row
ERROR:  deadlock detected
DETAIL:  Process 47992 waits for ShareLock on transaction 821; blocked by process 47995.
Process 47995 waits for ShareLock on transaction 820; blocked by process 47992.
 id | bal
----+-----
  1 | 110          -- only B's transfer survived
  2 |  90

-- fixed: lock both rows in id order first, then update
SELECT id FROM acct WHERE id IN (:a, :b) ORDER BY id FOR UPDATE;
 id | bal
----+-----
  1 | 100          -- both transfers committed
  2 | 100
```
*PostgreSQL 17.11. The aborted transfer's client got an error it must retry. Locking in key order made B wait for A instead of deadlocking.*

SQLite has a fast-failing version of the same upgrade problem. A transaction started with plain `BEGIN` is *deferred*: per [SQLite's transaction docs](https://www.sqlite.org/lang_transaction.html), after a SELECT, "Subsequent write statements will upgrade the transaction to a write transaction if possible, or return SQLITE_BUSY", and if another connection "has already modified the database" the write fails. Waiting cannot help, because the reader's snapshot is already stale, so the error (SQLITE_BUSY_SNAPSHOT in WAL mode) comes back at once even with a busy timeout. Starting write transactions with `BEGIN IMMEDIATE` takes the write lock up front.

```
a = sqlite3.connect(p, timeout=5, isolation_level=None)
b = sqlite3.connect(p, timeout=5, isolation_level=None)
a.execute("BEGIN")                                        # deferred
bal = a.execute("SELECT bal FROM acct WHERE id=1").fetchone()[0]
b.execute("UPDATE acct SET bal = bal + 1 WHERE id=1")     # B writes and commits
a.execute("UPDATE acct SET bal = ? WHERE id=1", (bal - 10,))

# output (Python 3.15.2, SQLite 3.54.1, WAL mode):
A failed after 0.000s: database is locked (code SQLITE_BUSY_SNAPSHOT)
# after ROLLBACK, the same steps with BEGIN IMMEDIATE:
after IMMEDIATE: 91
```
*A 5-second timeout did not help: A failed instantly. With BEGIN IMMEDIATE, A read 101 and wrote 91, and B's increment was kept.*

> **warn:** Lesson 16's fix 4 (Repeatable Read turns a lost update into error 40001) is PostgreSQL behavior. Hermitage marks MySQL/InnoDB's default level, also called REPEATABLE READ, as not preventing lost updates (P4). Generated code ported from PostgreSQL to MySQL keeps the race; use atomic UPDATEs or SELECT ... FOR UPDATE there.

> **warn:** Review flags: "claim the next job" code without FOR UPDATE SKIP LOCKED or a conditional update with a row-count check; a check over several rows (count, sum, overlap) followed by a write to one of them; code that locks or updates rows in request order; Serializable without a 40001 retry loop; SQLite write transactions started with plain BEGIN.

> **key:** Row-level fixes do not cover multi-row races. Claim queue rows with FOR UPDATE SKIP LOCKED, protect cross-row rules with Serializable plus retry, a shared lock row or a constraint, lock rows in a consistent order, and start SQLite write transactions with BEGIN IMMEDIATE.

**Quiz:** Two workers run `UPDATE jobs SET status='running' WHERE id = (SELECT id FROM jobs WHERE status='queued' ORDER BY id LIMIT 1) AND status='queued' RETURNING id` at the same moment under Read Committed, with jobs 1 to 3 queued. What happens?
A. Each worker gets a different job
B. Both workers get job 1
C. One gets job 1; the other updates 0 rows although jobs 2 and 3 are queued
D. One worker fails with a serialization error

*Answer:* C. One gets job 1; the other updates 0 rows although jobs 2 and 3 are queued. The subquery picked job 1 for both. The second UPDATE waited for the first, then re-checked its own WHERE: status is now 'running', so 0 rows. It does not recompute the subquery, so it never looks at job 2. FOR UPDATE SKIP LOCKED in the subquery gives each worker its own job.

**Quiz:** A Flask app on SQLite (WAL mode, timeout=5) sometimes raises 'database is locked' instantly when two users save at once. Each request runs BEGIN, a SELECT, then an UPDATE. What is the fix?
A. Start the transaction with BEGIN IMMEDIATE
B. Raise the timeout to 30 seconds
C. Turn off WAL mode
D. Run PRAGMA foreign_keys = ON

*Answer:* A. Start the transaction with BEGIN IMMEDIATE. The deferred transaction started as a reader. When the other request commits first, upgrading to a writer would act on a stale snapshot, so SQLite returns SQLITE_BUSY_SNAPSHOT at once; waiting longer cannot fix that. BEGIN IMMEDIATE takes the write lock before the SELECT, so the second request waits instead.

## Lesson 19: Transactions meet the network: side effects, pools, timeouts, replicas

A database transaction can undo database writes and nothing else. Generated request handlers routinely mix both kinds of work inside one transaction: insert an order, send the confirmation email, charge the card, insert the payment. Run the version below, where the payment row violates a CHECK constraint, and look at what the rollback leaves behind.

```
outbox = []                                   # stands in for an email or queue client
def send_confirmation(order_id):
    outbox.append(f"order {order_id} confirmed")

def place_order(order_id, amount):
    try:
        con.execute("INSERT INTO orders VALUES (?, ?)", (order_id, amount))
        send_confirmation(order_id)           # side effect inside the transaction
        con.execute("INSERT INTO payments VALUES (?, ?)", (order_id, amount))
        con.commit()
    except sqlite3.IntegrityError as e:
        con.rollback()
        print("rolled back:", e)

place_order(1, 0)                             # payments has CHECK (amount > 0)

# output (Python 3.15.2, sqlite3 with autocommit=False):
rolled back: CHECK constraint failed: amount > 0
orders: 0 | outbox: ['order 1 confirmed']
```
*The order is gone, the email is not. Collecting callbacks and running them after commit() gave orders [(3,)] and one email for order 3 when order 2 failed and order 3 succeeded.*

Frameworks provide the after-commit hook. Django's [transaction docs](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit) describe `transaction.on_commit()`, which registers callbacks "that will be executed after the open transaction is successfully committed". Prisma's [transaction docs](https://www.prisma.io/docs/orm/prisma-client/queries/transactions) put the rule plainly: "Database writes roll back; emails don't."

After-commit is not the whole answer. If the process dies between COMMIT and the callback, the email is never sent. When the message must not be lost, write it to an *outbox table* in the same transaction and let a separate worker deliver it (*Online data migration*, lesson 3, covers why dual writes diverge). Network calls inside a transaction also hold row locks for as long as the remote service takes to answer.

**Animation: One request: what the rollback can and cannot undo**
1. BEGIN, then the order row is inserted. It is visible only inside this transaction.
2. The handler sends the email now. The mail server accepts it; that cannot be called back.
3. The payment insert fails its CHECK. ROLLBACK removes the order row. The email is already in the customer's inbox.
4. Fixed: the email is registered as an after-commit callback. It runs only once COMMIT has succeeded, so a failed order sends nothing.

The second network effect is the **connection pool**: the application keeps a few database connections open and lends one to each request. Whatever a request leaves on its connection, the next borrower inherits. `SET` changes a setting for the session, and the [SET docs](https://www.postgresql.org/docs/17/sql-set.html) say that once committed "the effects will persist until the end of the session". With a pool, the session outlives the request. `SET LOCAL` lasts only until the transaction ends, but "Issuing this outside of a transaction block emits a warning and otherwise has no effect."

```
-- one connection, borrowed by request 1 and then by request 2
SET app.tenant_id = '42';                                   -- request 1
SELECT current_setting('app.tenant_id', true);              -- request 2: 42

SET LOCAL app.tenant_id = '7';                              -- no BEGIN
WARNING:  SET LOCAL can only be used in transaction blocks
SELECT current_setting('app.tenant_id', true);              -- still 42

BEGIN;
SELECT set_config('app.tenant_id', '9', true);              -- 9, like SET LOCAL
COMMIT;
SELECT current_setting('app.tenant_id', true);              -- back to 42
```
*PostgreSQL 17.11. set_config(name, value, true) is the transaction-local form, and unlike SET it accepts bind parameters. The same leak applies to SET TimeZone (lesson 13), search_path and statement_timeout.*

A leaked tenant id is an access-control bug; *Broken access control and authorization design* and *Secure code review* cover that side. The correctness rule is the same either way: per-request settings go inside a transaction with SET LOCAL or `set_config(..., true)`.

PgBouncer in **transaction pooling** mode makes this stricter, because consecutive transactions from one client can run on different server connections. Its [feature table](https://www.pgbouncer.org/features.html) marks SET/RESET, LISTEN, WITH HOLD cursors, SQL-level PREPARE/DEALLOCATE and session-level advisory locks as "Never" compatible with transaction pooling. Protocol-level prepared statements work since PgBouncer 1.21.0 ([changelog](https://www.pgbouncer.org/changelog.html), "The one with prepared statements") when `max_prepared_statements` is enabled.

```
BEGIN;
SELECT pg_advisory_lock(1001);          -- session-level "distributed lock"
ROLLBACK;
SELECT locktype, objid, granted FROM pg_locks WHERE locktype = 'advisory';
 locktype | objid | granted
----------+-------+---------
 advisory |  1001 | t                  -- still held after the rollback

SELECT name, setting FROM pg_settings WHERE name IN ('statement_timeout',
  'lock_timeout', 'idle_in_transaction_session_timeout', 'transaction_timeout');
                name                 | setting
-------------------------------------+---------
 idle_in_transaction_session_timeout | 0
 lock_timeout                        | 0
 statement_timeout                   | 0
 transaction_timeout                 | 0
```
*PostgreSQL 17.11 defaults: every timeout is 0, meaning disabled. pg_advisory_xact_lock(1002) inside a transaction was released at COMMIT (0 advisory locks afterwards).*

Generated "distributed lock" helpers often use session-level advisory locks. The [docs](https://www.postgresql.org/docs/17/explicit-locking.html#ADVISORY-LOCKS) warn that these "do not honor transaction semantics: a lock acquired during a transaction that is later rolled back will still be held following the rollback". Behind a transaction-mode pool, the unlock may even run on a different server connection. Prefer `pg_advisory_xact_lock`, which is released at commit or rollback.

Timeouts are all off by default. The [client settings page](https://www.postgresql.org/docs/17/runtime-config-client.html) says idle_in_transaction_session_timeout "can be used to ensure that idle sessions do not hold locks for an unreasonable amount of time", and that an open transaction "prevents vacuuming away recently-dead tuples". transaction_timeout is new in PostgreSQL 17. The docs advise against setting statement_timeout and transaction_timeout in postgresql.conf; set them per role or per connection.

Read replicas add one more gap. The [standby docs](https://www.postgresql.org/docs/17/warm-standby.html#STREAMING-REPLICATION) say streaming replication "is asynchronous by default", with a small delay before a commit becomes visible on the standby, "typically under one second". A router that sends every SELECT to a replica will sometimes answer "not found" for the row the same user created a moment earlier. Route a user's reads to the primary for a short time after they write, or use `synchronous_commit = remote_apply` for that path (*Replication and quorums*, lesson 1).

Finally, framework transaction boundaries. Spring's [@Transactional docs](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html): "In proxy mode (which is the default), only external method calls coming in through the proxy are intercepted", so a `this.save()` call to an annotated method of the same class runs without a transaction, and "Any RuntimeException or Error triggers rollback, and any checked Exception does not". Go's [database/sql guide](https://go.dev/doc/database/execute-transactions) warns that calling `db` methods while a `tx` is open will "execute outside the transaction, giving your code an inconsistent view of the state of the database or even causing deadlocks".

```
db.SetMaxOpenConns(1)
tx, _ := db.Begin()
tx.Exec("CREATE TEMP TABLE audit (msg text)")
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
start := time.Now()
_, err = db.ExecContext(ctx, "SELECT 1")    // should have been tx.Exec
fmt.Printf("db.Exec while tx holds the only connection: %v after %.1fs\n",
    err, time.Since(start).Seconds())

// output (Go, pgx v5.14.1 database/sql driver, PostgreSQL 17.11):
db.Exec while tx holds the only connection: context deadline exceeded after 2.0s
```
*The transaction holds the pool's only connection, so db.ExecContext waits for a connection that will never be returned. Without the context deadline it would hang forever.*

> **warn:** Review flags: email, HTTP calls, queue publishes or file writes inside BEGIN...COMMIT, `atomic()` or `@Transactional`; SET (not SET LOCAL) for per-request state on pooled connections; session advisory locks; no statement, lock or idle-in-transaction timeouts; reads routed to a replica right after a write; @Transactional methods called through `this`; `db.` calls between `db.Begin()` and `tx.Commit()` in Go.

> **key:** A rollback undoes database writes only: run side effects after commit or through an outbox. Pooled connections carry session state from request to request, timeouts are off until you set them, replicas lag, and framework transactions only cover the calls they actually intercept.

**Quiz:** A Spring service method `placeOrder()` (not annotated) calls `this.saveOrderAndItems()`, which is annotated @Transactional. The second insert inside saveOrderAndItems throws a RuntimeException. What is in the database?
A. Nothing: the RuntimeException rolls back both inserts
B. The first insert: the call went through `this`, not the proxy, so there was no transaction to roll back
C. Nothing, because Spring wraps every repository call in one transaction per request
D. Both rows, because RuntimeExceptions never roll back

*Answer:* B. The first insert: the call went through `this`, not the proxy, so there was no transaction to roll back. In the default proxy mode only calls that come in through the proxy are intercepted. A self-invocation skips the proxy, so saveOrderAndItems runs without a transaction and the first insert stays committed. Call it from another bean (or use AspectJ mode) to get the transaction.

**Quiz:** Behind PgBouncer in transaction pooling mode, which statement sets the current tenant for one request safely?
A. `SELECT set_config('app.tenant_id', $1, true)` as the first statement inside the request's transaction
B. `SET app.tenant_id = '42'` right after borrowing the connection
C. `SET LOCAL app.tenant_id = '42'` before BEGIN
D. `PREPARE` a statement that sets it, then EXECUTE it per request

*Answer:* A. `SELECT set_config('app.tenant_id', $1, true)` as the first statement inside the request's transaction. set_config with is_local = true lasts until the end of the current transaction, takes a bind parameter, and transaction pooling keeps one server connection for the whole transaction. Plain SET leaks to the next borrower, SET LOCAL outside a transaction does nothing, and SQL PREPARE is marked 'Never' for transaction pooling.

## Lesson 20: ORM traps: N+1 queries and read-modify-write in disguise

An **ORM** (object-relational mapper) such as SQLAlchemy or the Django ORM maps rows to objects and writes the SQL for you. That hides the SQL from the reviewer too. Two patterns account for most ORM bugs in generated code: loops that issue one query per object, and attribute updates that are really read-modify-write.

The model below has 50 authors with 3 books each. The loop sums the books, and it looks like one query.

```
class Author(Base):
    __tablename__ = "authors"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    books: Mapped[list["Book"]] = relationship(back_populates="author")
# Book has id, title, author_id (foreign key) and author

statements = []
event.listen(engine, "before_cursor_execute",
             lambda conn, cur, sql, *a: statements.append(sql))

def report(label, stmt):
    statements.clear()
    with Session(engine) as s:
        total = sum(len(a.books) for a in s.scalars(stmt))   # looks like one query
    print(f"{label}: {total} books, {len(statements)} SQL statements")

report("lazy (default)", select(Author))
report("selectinload", select(Author).options(selectinload(Author.books)))

# output (Python 3.15.2, SQLAlchemy 2.1.10, SQLite in memory):
lazy (default): 150 books, 51 SQL statements
selectinload: 150 books, 2 SQL statements
```
*A cursor-execute event hook counts the SQL the ORM actually sends. Same result, 51 statements versus 2.*

SQLAlchemy's [relationship loading guide](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html#lazy-loading) says that "by default, all inter-object relationships are lazy loading": the attribute holds a trigger that issues a SELECT the first time it is accessed. One query fetched the 50 authors, then `a.books` fired one more query per author. The guide calls this "the N plus one problem": for N objects, accessing their lazy-loaded attributes emits N+1 SELECT statements. On a laptop with SQLite each query takes microseconds and nobody notices; against a database 1 ms away, a page with 1,000 rows spends a second on round trips.

`selectinload` is one of SQLAlchemy's eager loaders. Its second query fetched every author's books at once, with a WHERE clause our script printed as `books.author_id IN (?, ?, ?, ...)`. Django's equivalents are `select_related()` (a join, for foreign keys) and `prefetch_related()` (a separate query per relation), described in its [QuerySet reference](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#prefetch-related).

**Animation: Lazy loading versus select IN loading**
1. Lazy (the default): one query for the authors.
2. Then each access to a.books issues another query, inside the loop. Two of the fifty are drawn here.
3. selectinload: the authors query, then one query for all their books. The loop runs on data already in memory.

You can make N+1 fail loudly in tests instead of hunting for it. SQLAlchemy's `raiseload()` option (or `lazy="raise"` on the relationship) raises an error when a lazy load would happen; the guide recommends it for [preventing unwanted lazy loads](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html#preventing-unwanted-lazy-loads-using-raiseload). Our run of the same loop with `raiseload(Author.books)` printed `InvalidRequestError: 'Author.books' is not available due to lazy='raise'`. Counting statements per request in a test, as the hook above does, catches regressions too.

The second trap: updating through attributes.

```
with Session(engine) as s:          # the version an assistant usually writes
    item = s.get(Item, 7)
    item.stock -= 1
    s.commit()
with Session(engine) as s:          # the atomic version
    s.execute(update(Item).where(Item.id == 7, Item.stock > 0)
                          .values(stock=Item.stock - 1))
    s.commit()

# SQL captured by the event hook (SQLAlchemy 2.1.10):
SELECT items.id, items.stock  FROM items  WHERE items.id = ? (7,)
UPDATE items SET stock=? WHERE items.id = ? (4, 7)
UPDATE items SET stock=(items.stock - ?) WHERE items.id = ? AND items.stock > ? (1, 7, 0)
```
*The attribute version sends the literal 4, computed in Python from the value it read: exactly lesson 16's lost update. The update() version does the arithmetic in SQL.*

`item.stock -= 1` reads naturally, but the ORM can only send what Python computed: `SET stock=4`. Two concurrent requests both send 4. Django documents the same issue and its fix in [Avoiding race conditions using F()](https://docs.djangoproject.com/en/5.2/ref/models/expressions/#avoiding-race-conditions-using-f): with `F("stock") - 1`, the database rather than Python updates the field's value, which avoids the race. The other lesson 16 fixes have ORM forms as well: `with_for_update()` in SQLAlchemy and `select_for_update()` in Django for row locks, and version counters for optimistic locking.

Other ORM patterns worth a second look: loading a whole table and filtering in Python (`[u for u in User.objects.all() if u.active]`); `len(query.all())` instead of a COUNT; SQLAlchemy `.first()` without `order_by` (lesson 7); and `save()` calls inside loops, each one its own UPDATE.

ORMs also have fast paths that skip the model code you reviewed. Django's [QuerySet reference](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#update) says `update()` "does not call any save() methods on your models, nor does it emit the pre_save or post_save signals"; `bulk_create()` skips save() and signals too. Audit logs, cache invalidation or derived fields kept in `save()` silently stop. The same page warns that `select_for_update()` in autocommit mode raises TransactionManagementError, but that inside Django's `TestCase` (which wraps each test in a transaction) it "will (perhaps unexpectedly) pass", so the test suite cannot catch the missing `atomic()`.

SQLAlchemy's asyncio extension adds its own rule: [lazy loading](https://docs.sqlalchemy.org/en/21/orm/extensions/asyncio.html) cannot run implicitly under asyncio, and "A single instance of AsyncSession is not safe for use in multiple, concurrent tasks", which rules out `asyncio.gather()` over one session.

```
# Django 5.2.20 on PostgreSQL 17.11; Order.save() and a post_save receiver print
create():
  post_save signal for order 1
  save() called for order 1
bulk_create() of 2 orders:
filter().update():
  3 rows updated, no save(), no signal
select_for_update() outside atomic():
  TransactionManagementError: select_for_update cannot be used outside of a transaction.
  inside atomic(): locked 1 row

# SQLAlchemy 2.1.10 AsyncSession (aiosqlite): a.books accessed after s.get()
StatementError: (sqlalchemy.exc.MissingGreenlet) greenlet_spawn has not been called;
can't call await_() here. Was IO attempted in an unexpected place?
with selectinload: 1 book
```
*bulk_create() and update() printed nothing: no save(), no signals. In async code the lazy load fails instead of quietly issuing N+1 queries; eager loading with selectinload is the fix.*

> **warn:** Review flags: relationship attributes accessed inside a loop over query results without an eager-loading option; `obj.field += n` or `obj.field = obj.field - n` followed by save or commit on shared counters, balances or stock; Python-side filtering of a query result that could be a WHERE clause; logic in save() or signals that update() and bulk_create() bypass; select_for_update() tested only under TestCase; lazy relationships or one shared session in asyncio code.

> **key:** Read ORM code as the SQL it will emit. Turn on statement logging or counting in tests, eager-load relationships you iterate over, and express shared-state updates in SQL (update() or F()) instead of through Python attributes.

**Quiz:** A Django template loops over 200 orders and prints `order.customer.name`. Customer is a ForeignKey and the view uses `Order.objects.all()`. Roughly how many queries run?
A. 1
B. 2
C. 201
D. 400

*Answer:* C. 201. One query for the orders, then one lazy query per order to fetch its customer: 201. `Order.objects.select_related('customer')` makes it a single joined query.

**Quiz:** Which SQLAlchemy code stops a 'likes' counter from losing increments under concurrency?
A. `post.likes += 1; session.commit()`
B. `post.likes = post.likes + 1; session.flush(); session.commit()`
C. `session.execute(update(Post).where(Post.id == pid).values(likes=Post.likes + 1))`
D. Reloading the post with `session.refresh(post)` before `post.likes += 1`

*Answer:* C. `session.execute(update(Post).where(Post.id == pid).values(likes=Post.likes + 1))`. Only the update() form sends `likes = likes + 1` to the database, which applies it to the current row. The others compute the new number in Python from a value that may be stale, even right after a refresh.

## Lesson 21: Driver boundaries: what NULL, numbers and times become in your code

A correct query can still produce a wrong program, because the result has to cross a **driver**: the library that speaks the database's wire protocol and turns each column into a value of your language. Every driver makes choices about big integers, exact decimals, NULL and zoneless timestamps, and generated code usually assumes the friendliest one.

A Node.js dashboard counts rows and adds one. Predict what `n + 1` prints.

```
// node-postgres 8.23.1, Node 22, TZ=America/New_York
const r = await c.query(`SELECT count(*) AS n, sum(x) AS s, 9.95::numeric AS price,
  9007199254740993::bigint AS big, timestamp '2026-06-01 12:00' AS naive
  FROM (VALUES (1),(2)) t(x)`);
const row = r.rows[0];
for (const k of Object.keys(row)) console.log(k, typeof row[k], JSON.stringify(row[k]));

n string "2"
s string "3"
price string "9.95"
big string "9007199254740993"
naive object "2026-06-01T16:00:00.000Z"
n + 1 = 21
price * 2 = 19.9  price + 1 = 9.951
Number(big) = 9007199254740992
```
*count(*) and sum() of int return bigint, which node-postgres hands back as a string, as it does numeric. + on a string concatenates. The zoneless 12:00 was read as New York time (16:00 UTC).*

The choices are deliberate. The [pg-types README](https://github.com/brianc/node-pg-types) explains that node-postgres "cannot confidently parse int8 data type results as numbers because if you have a huge number it will overflow", and "That would be a very bad thing so node-postgres just returns int8 results as strings and leaves the parsing up to you." JavaScript numbers are doubles, exact only up to 2^53; above that, `Number("9007199254740993")` printed 9007199254740992. A bigint id converted that way points at a different row (*JavaScript and TypeScript pitfalls* covers safe integers).

The [node-postgres types page](https://node-postgres.com/features/types) also says it "converts DATE and TIMESTAMP columns into the local time of the node process set at process.env.TZ", so the same zoneless value means different instants on servers in different zones. timestamptz avoids that.

**Animation: One row, four drivers**
1. One PostgreSQL row: a count of 2, a NULL integer quantity and a zoneless timestamp. Each driver maps it differently.
2. node-postgres: count(*) is int8, so it arrives as the string '2'; n + 1 is '21'. The zoneless timestamp gets the process zone.
3. JDBC: getInt on the NULL quantity returns 0 and getBoolean returns false. Only wasNull() or getObject() reveals the NULL.
4. Go database/sql: scanning NULL into a plain string or int is an error. sql.NullString or a pointer has to be used.
5. psycopg 3: NULL becomes None and numeric becomes Decimal; its traps are in how parameters are passed, not in results.

Java's JDBC goes the other way: primitives cannot be null, so the [ResultSet API](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/ResultSet.html) says of getInt and friends that "if the value is SQL NULL, the value returned is 0" (getBoolean returns false). The method `wasNull()` "Reports whether the last column read had a value of SQL NULL". Go's database/sql refuses instead: the [querying guide](https://go.dev/doc/database/querying) provides `sql.NullString`, `sql.NullInt64` and friends "when a column's value might be null", and `QueryRow(...).Scan` returns `sql.ErrNoRows` when there is no row, which code must check before using the zero value.

```
// Java 27, pgjdbc 42.7.15
int qty = rs.getInt("qty");
boolean qtyWasNull = rs.wasNull();
boolean active = rs.getBoolean("active");
Integer boxed = rs.getObject("qty", Integer.class);
a: getInt=3 wasNull=false getBoolean=true getObject=3
b: getInt=0 wasNull=true getBoolean=false getObject=null

// Go, pgx v5.14.1 through database/sql
var nick string
err = db.QueryRow("SELECT NULL::text").Scan(&nick)
scan NULL into string: sql: Scan error on column index 0, name "text": converting NULL to string is unsupported
var nick2 sql.NullString
scan NULL into sql.NullString: err=<nil> valid=false
no rows: sql: no rows in result set | errors.Is(err, sql.ErrNoRows): true
```
*Row b has qty and active NULL. In Java a missing quantity silently becomes 0 items; in Go the same NULL stops the request with an error until the type is nullable.*

Python's psycopg maps NULL to None, but its parameter rules trip generated code. The [parameters page](https://www.psycopg.org/psycopg3/docs/basic/params.html) says the second argument "must always be a sequence, even if it contains a single variable", and that with parameters "in order to include a literal % in the query you can use the %% string". psycopg 3 binds on the server, so the psycopg2 idiom `IN %s` with a tuple no longer works; the [migration notes](https://www.psycopg.org/psycopg3/docs/basic/from_pg2.html) say to use `= ANY(%s)` with a list. They also note that in psycopg 3, `with connection` closes the connection at the end of the block; in psycopg2 it only ended the transaction.

```
# psycopg 3.3.11, PostgreSQL 17.11
cur.execute("SELECT email FROM u WHERE id = %s", (2))
TypeError: object of type 'int' has no len()
cur.execute("SELECT id FROM u WHERE id IN %s", ((1, 3),))
SyntaxError: syntax error at or near "$1"
cur.execute("SELECT id FROM u WHERE email LIKE '%x.io' AND id > %s", (0,))
ProgrammingError: only '%s', '%b', '%t' are allowed as placeholders, got '%x'

cur.execute("SELECT email FROM u WHERE id = %s", (2,))            # [('b@y.io',)]
cur.execute("SELECT id FROM u WHERE id = ANY(%s)", ([1, 3],))      # [(1,), (3,)]
cur.execute("SELECT id FROM u WHERE id = ANY(%s)", ([],))          # []
cur.execute("SELECT id FROM u WHERE email LIKE '%%x.io' AND id > %s", (0,))  # [(1,), (3,)]
```
*(2) is just the integer 2; (2,) is a one-element tuple. = ANY with an empty list returns no rows instead of the syntax error an empty IN () list produces.*

The last boundary is size. Generated bulk inserts build `VALUES ($1, $2, ...), (...)` with one placeholder per value. In the PostgreSQL wire protocol the Bind message carries the parameter count as an Int16 ([message formats](https://www.postgresql.org/docs/17/protocol-message-formats.html)), so 65,535 is the most a statement can take. Past that, the count wraps and the error does not mention a limit: 70,000 parameters arrived as 70,000 mod 65,536 = 4,464. SQLite's limit is lower: the [limits page](https://www.sqlite.org/limits.html) gives a default SQLITE_MAX_VARIABLE_NUMBER of 32,766 (999 before version 3.32.0). The import works with 1,000 test rows and fails on the first real file.

```
// node-postgres 8.23.1: SELECT cardinality(ARRAY[$1,...,$n]::int[])
65535 ok 65535
65536 error: bind message supplies 0 parameters, but prepared statement "" requires 65536
70000 error: bind message has 4464 parameter formats but 0 parameters
```
*PostgreSQL 17.11. Fix: send batches below the limit, pass whole columns as arrays (`INSERT ... SELECT * FROM unnest($1::int[], $2::text[])`, two parameters for any row count), or use COPY.*

> **warn:** Review flags: math on count(), sum() or numeric results in JavaScript without explicit parsing; bigint ids passed through Number; `timestamp` columns read by node-postgres; JDBC primitive getters on nullable columns without wasNull(); Go Scan into non-null types for nullable columns, and unchecked sql.ErrNoRows; psycopg `(x)` instead of `(x,)`, a bare % next to parameters, or `IN %s`; one placeholder per value in bulk inserts.

> **key:** Check what the driver hands back: node-postgres returns int8 and numeric as strings and reads zoneless timestamps in the process zone, JDBC turns NULL into 0 and false, Go refuses NULL in plain types, and psycopg wants sequences and = ANY. Statements carry at most 65,535 parameters in PostgreSQL.

**Quiz:** Node.js: `const { rows } = await pool.query('SELECT count(*) AS n FROM carts'); if (rows[0].n + 1 > 10) alert()` and the table has 2 rows. Does alert() run?
A. No: 2 + 1 = 3 is not greater than 10
B. Yes: n is the string '2', '2' + 1 is '21', and '21' > 10 compares as the number 21
C. No: comparing a string with a number is always false
D. It throws a TypeError

*Answer:* B. Yes: n is the string '2', '2' + 1 is '21', and '21' > 10 compares as the number 21. `count(*)` returns bigint and node-postgres returns int8 as a string. + concatenates to '21', and > converts '21' to the number 21, which is greater than 10. Parse explicitly (Number or BigInt, after checking the range) or cast in SQL with `count(*)::int`.

**Quiz:** A Java service reads `int qty = rs.getInt("qty")` and qty is NULL for back-ordered items. What happens?
A. A NullPointerException
B. An SQLException is thrown
C. qty is -1
D. qty is 0, and only rs.wasNull() right after the call can tell a NULL from a real 0

*Answer:* D. qty is 0, and only rs.wasNull() right after the call can tell a NULL from a real 0. The ResultSet docs say getInt returns 0 for SQL NULL. The code silently treats back-ordered items as zero stock. Check wasNull() immediately after the getter, or use rs.getObject("qty", Integer.class), which returns null.

## Lesson 22: Correct but slow: predicates that cannot use an index

Some queries return exactly the right rows and still fail in production, because they read the whole table to do it. A **B-tree index** keeps a column's values sorted with pointers to the rows, so the database can jump to `email = 'x'` instead of scanning. The catch: the index is sorted by the column's stored value, so it only helps when the predicate compares that value directly, in a way the index's sort order understands.

The test table has 100,000 users with an index on `email`. `EXPLAIN (ANALYZE, BUFFERS)` runs the query and reports the plan and how many 8 kB pages it touched:

```
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT id FROM users WHERE email = 'user42@example.com';
 Index Scan using users_email_idx on users (actual rows=1 loops=1)
   Index Cond: (email = 'user42@example.com'::text)
   Buffers: shared hit=1 read=3

EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
  SELECT id FROM users WHERE lower(email) = 'user42@example.com';
 Seq Scan on users (actual rows=1 loops=1)
   Filter: (lower(email) = 'user42@example.com'::text)
   Rows Removed by Filter: 99999
   Buffers: shared hit=833
```
*PostgreSQL 17.11 (planning lines trimmed). Wrapping the column in lower() made the index useless: 4 pages became 833, and 99,999 rows were read and thrown away.*

**Animation: Pages read to find one user (100,000 rows)**
1. email = ...: the index walk touched 4 pages (1 cached, 3 read).
2. lower(email) = ...: the index is sorted by email, not lower(email), so PostgreSQL scanned all 833 pages of the table.
3. After CREATE INDEX ON users (lower(email)), the same predicate used Index Scan using users_lower_idx and touched 4 pages again (1 cached, 3 read).

The same rule hides in several generated-code habits. Each was checked with EXPLAIN on a similar table:

- **Functions or casts on the column**: `lower(email)`, `created_at::date = '2026-01-10'`, `ref::int = 42` all produced a Seq Scan with a Filter. Rewrite as a range on the raw column (`created_at >= '2026-01-10' AND created_at < '2026-01-11'` used `users_created_at_idx`), or index the expression.
- **LIKE prefixes in a non-C collation**: `email LIKE 'user42%'` was a Seq Scan, because the default index sorts by the database's collation. An index with the `text_pattern_ops` operator class, which the [operator class docs](https://www.postgresql.org/docs/17/indexes-opclass.html) describe as comparing "strictly character by character" for pattern matching when the database does not use the C locale, turned it into a range scan from `'user42'` up to `'user43'`.
- **Leading wildcards**: `LIKE '%42'` cannot use a B-tree at all; it needs a different index type (for example a trigram index from the [pg_trgm](https://www.postgresql.org/docs/17/pgtrgm.html) extension) or a different design.

```
CREATE INDEX users_email_pattern ON users (email text_pattern_ops);
EXPLAIN (COSTS OFF) SELECT id FROM users WHERE email LIKE 'user42%';
 Bitmap Heap Scan on users
   Filter: (email ~~ 'user42%'::text)
   ->  Bitmap Index Scan on users_email_pattern
         Index Cond: ((email ~>=~ 'user42'::text) AND (email ~<~ 'user43'::text))

CREATE INDEX ON users ((created_at::date));
ERROR:  functions in index expression must be marked IMMUTABLE
```
*PostgreSQL 17.11. The LIKE prefix became a range. The cast of timestamptz to date cannot be indexed at all, because its result depends on the session TimeZone (lesson 13).*

**Predict:** Why does PostgreSQL refuse an index on `created_at::date` for a timestamptz column, but accept one on `(created_at AT TIME ZONE 'UTC')::date`?

*Answer:* An index stores precomputed results, so the expression must give the same answer for the same input forever: PostgreSQL requires functions in index expressions to be IMMUTABLE. Casting timestamptz to date uses the session TimeZone, so the same row could map to different dates in different sessions. With `AT TIME ZONE 'UTC'` the zone is fixed in the expression, the result depends only on the row, and our `CREATE INDEX` succeeded. Queries must use the identical expression to match the index.

Types matter for index use too. Lesson 11 showed `WHERE ref = 42` failing on a text column; the "fix" `ref::int = 42` worked but scanned the table, while `ref = 42::text` used `users_ref_idx`. Always convert the parameter to the column's type, never the column to the parameter's type.

How the planner chooses between access paths, and why it sometimes picks a sequential scan even when an index exists, is the subject of *Relational operators: joins, aggregation and planning* and *Query optimization: cardinality estimation, cost models and join ordering*. For review, the question is narrower: can this predicate use any index at all? The [EXPLAIN chapter](https://www.postgresql.org/docs/17/using-explain.html) is the tool for answering it, and a reviewer can ask for the plan in the pull request.

> **warn:** Review flags: functions, casts or arithmetic applied to an indexed column in WHERE or JOIN; `LIKE 'prefix%'` on a database with a non-C collation and no pattern index; `LIKE '%term%'` on large tables; queries that will run on large tables with no EXPLAIN in the pull request.

> **key:** An index helps only when the predicate compares the stored column value in the index's own order. Move functions and casts off the column (onto the parameter or into a range), or build an index on exactly the expression the query uses.

**Quiz:** Which predicate can use a plain B-tree index on `created_at timestamptz`?
A. `date(created_at) = '2026-05-01'`
B. `created_at::date = '2026-05-01'`
C. `created_at >= '2026-05-01 00:00+00' AND created_at < '2026-05-02 00:00+00'`
D. `extract(day FROM created_at) = 1`

*Answer:* C. `created_at >= '2026-05-01 00:00+00' AND created_at < '2026-05-02 00:00+00'`. Only the range compares the raw column, so the index can seek to the start and stop at the end. The others compute a new value per row, which the index does not store.

**Quiz:** A query uses `WHERE lower(email) = lower(:input)`. There is a unique index on `email`. What should the reviewer ask for?
A. Nothing; the unique index covers it
B. An index on lower(email), or storing emails already lowercased
C. Changing it to `email ILIKE :input`
D. Adding ORDER BY email

*Answer:* B. An index on lower(email), or storing emails already lowercased. The index on email cannot serve lower(email). Either create an expression index on lower(email) (unique, if case-insensitive uniqueness is wanted) or normalize on write. ILIKE usually cannot use a plain B-tree index either.

## Lesson 23: Migrations an assistant writes: lock queues, rewrites, invalid indexes

Schema migrations are the generated SQL with the largest blast radius: one statement affects every query on a table. Against an idle staging table every migration takes milliseconds. Production has long-running queries, millions of rows and constant traffic, and three mechanisms turn a "2 ms" migration into an outage: lock queues, table rewrites and half-built indexes.

Start with the smallest possible change: adding a nullable column with no default, which PostgreSQL does without touching any rows. Our harness ran three sessions: a report holding a SELECT open for 3 seconds, then the migration, then an ordinary quick query.

```
-- session 1: BEGIN; SELECT count(*) FROM orders2; SELECT pg_sleep(3); COMMIT;
-- session 2 (0.3 s later): ALTER TABLE orders2 ADD COLUMN note text;
-- session 3 (0.3 s later): SELECT count(*) FROM orders2;
-- pg_locks while they run:
  pid  |        mode         | granted |                  query
-------+---------------------+---------+------------------------------------------
 56907 | AccessShareLock     | t       | BEGIN; SELECT count(*) FROM orders2; SEL
 56915 | AccessExclusiveLock | f       | ALTER TABLE orders2 ADD COLUMN note text
 56921 | AccessShareLock     | f       | SELECT count(*) FROM orders2;
ALTER finished after 2.713045000 s
fast SELECT finished after 2.410387000 s

-- the same with a lock timeout in the migration
SET lock_timeout = '200ms'; ALTER TABLE orders2 ADD COLUMN note2 text;
ERROR:  canceling statement due to lock timeout
```
*PostgreSQL 17.11. The quick SELECT did not conflict with the report; it waited 2.4 s because it queued behind the waiting ALTER. With lock_timeout the ALTER gave up and nothing queued behind it.*

Table locks have **modes** that conflict per a table in the [explicit locking chapter](https://www.postgresql.org/docs/17/explicit-locking.html). A plain SELECT takes ACCESS SHARE. ACCESS EXCLUSIVE "Conflicts with locks of all modes", and "Many forms of ALTER INDEX and ALTER TABLE also acquire a lock at this level"; [ALTER TABLE](https://www.postgresql.org/docs/17/sql-altertable.html) says "An ACCESS EXCLUSIVE lock is acquired unless explicitly noted." The ALTER waited for the report. Lock requests queue in order; a later request that conflicts with a *waiting* one queues behind it, so every query stalled behind a statement that had not even started.

GoCardless described this in a [postmortem](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts/): about 15 seconds of API downtime during a planned migration, because an AccessExclusive lock "sat in the queue blocks all other operations" on a busy table. Their advice: "Set lock_timeout in your migration scripts to a pause your app can tolerate. It's better to abort a deploy than take your application down."

**Animation: A lock queue behind a waiting ALTER**
1. A report holds ACCESS SHARE on orders for 3 seconds. Ordinary queries also take ACCESS SHARE; they do not conflict with it.
2. The migration needs ACCESS EXCLUSIVE, which conflicts with the report's lock, so it waits.
3. A quick SELECT arrives. It would be compatible with the report, but it conflicts with the queued ALTER and lines up behind it.
4. Every request on the table now waits. The ALTER itself runs in a millisecond once it gets the lock at 3 s; the outage was the queue.
5. With lock_timeout = 200ms the ALTER gives up at 0.5 s. The queue drains and the app never notices; retry the migration later.

The second mechanism is the **table rewrite**: PostgreSQL writes a complete new copy of the table and its indexes, under ACCESS EXCLUSIVE, for as long as copying takes. ALTER TABLE's notes say a non-volatile DEFAULT on a new column "is evaluated at the time of the statement and the result stored in the table's metadata", so no rewrite, but "Adding a column with a volatile DEFAULT or changing the type of an existing column will require the entire table and its indexes to be rewritten." A **volatile** function, like random(), can return a different value on every call. You can watch a rewrite happen: `pg_relation_filenode()` returns the file that holds the table, and a rewrite moves it to a new file.

```
-- big: 100,000 rows
SELECT pg_relation_filenode('big');                           -- 16550
ALTER TABLE big ADD COLUMN c1 int DEFAULT 0;              -- 16550 (metadata only)
ALTER TABLE big ADD COLUMN c2 timestamptz DEFAULT now();  -- 16550 (now() is stable)
ALTER TABLE big ADD COLUMN c3 float8 DEFAULT random();    -- 16558 (rewritten)
ALTER TABLE big ALTER COLUMN v TYPE bigint;               -- 16562 (rewritten)
SELECT count(DISTINCT c2) FROM big;                       -- 1
```
*PostgreSQL 17.11 (filenode after each statement shown as a comment). Changing int to bigint rewrites the table, which is why that fix has to be planned before a counter runs out.*

> **warn:** Integer keys do run out. Basecamp's [postmortem](https://signalvnoise.com/svn3/postmortem-on-the-read-only-outage-of-basecamp-on-november-9th-2018/) describes a near five-hour outage in November 2018 (mostly read-only) after the events table ran out of integer ids (limit 2,147,483,647). Open Build Service ([2022](https://openbuildservice.org/2022/05/19/post-mortem/)): "The events table reached the maximum value possible for the id column", fixed with integer to bigint. Use bigint ids.

The third mechanism is the half-built index. A plain CREATE INDEX blocks writes for the whole build, so the advice is CREATE INDEX CONCURRENTLY. But it cannot run inside a transaction, and most migration frameworks wrap every migration in one; each has an opt-out (Rails' `disable_ddl_transaction!` is the one the [strong_migrations README](https://github.com/ankane/strong_migrations) uses). And when a concurrent build fails, the [CREATE INDEX docs](https://www.postgresql.org/docs/17/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY) say it leaves behind an "invalid" index that "will be ignored for querying purposes because it might be incomplete; however it will still consume update overhead."

```
BEGIN;
CREATE INDEX CONCURRENTLY big_v ON big (v);
ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
ROLLBACK;

UPDATE big SET v = 5 WHERE id = 6;                     -- one duplicate value
CREATE UNIQUE INDEX CONCURRENTLY big_v_u ON big (v);
ERROR:  could not create unique index "big_v_u"
DETAIL:  Key (v)=(5) is duplicated.
SELECT indexrelid::regclass AS index, indisvalid FROM pg_index
WHERE indrelid = 'big'::regclass;
  index   | indisvalid
----------+------------
 big_pkey | t
 big_v_u  | f

CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS big_v_u ON big (v);   -- the retry
NOTICE:  relation "big_v_u" already exists, skipping
```
*PostgreSQL 17.11. The re-run migration succeeds without building anything: the invalid index stays and is never used for queries; depending on where the build failed, writes may still maintain it. Drop it (DROP INDEX CONCURRENTLY) and fix the data before retrying.*

Constraints have the same scan-under-lock problem. Adding a CHECK or FOREIGN KEY normally checks every existing row while holding its lock. With `NOT VALID`, new rows are checked at once (in our run the next bad insert failed) and `ALTER TABLE ... VALIDATE CONSTRAINT` checks old rows later under a weaker lock; ours failed on the one orphan row, as it should. Also, per the [constraints chapter](https://www.postgresql.org/docs/17/ddl-constraints.html#DDL-CONSTRAINTS-FK), "the declaration of a foreign key constraint does not automatically create an index on the referencing columns"; our `child` table had only `child_pkey`. Deleting a parent row then scans the child table.

Two more habits: seeding a `serial` table with explicit ids leaves its sequence behind (the next default insert failed with `Key (id)=(1) already exists` until a `setval(...)`), and ORM schema sync in production; TypeORM's [data source options](https://typeorm.io/docs/data-source/data-source-options/) say of `synchronize`: "don't use this in production - otherwise you can lose production data".

```
$ squawk mig.sql        # squawk 2.77.0, output trimmed to rule and message
mig.sql:1:1   require-lock-timeout: missing `set lock_timeout` before potentially
              slow `access exclusive` lock operations
mig.sql:1:1   require-statement-timeout: missing `set statement_timeout` before
              potentially slow operations
mig.sql:2:36  changing-column-type: changing a column type rewrites the table under
              an `access exclusive` lock
mig.sql:3:1   require-concurrent-index-creation: during normal index creation,
              table updates are blocked, but reads are still allowed
mig.sql:4:20  constraint-missing-not-valid: by default new constraints require a
              table scan and block writes to the table while that scan occurs
mig.sql:4:24  adding-foreign-key-constraint: adding a foreign key constraint requires
              a table scan and a `share row exclusive` lock on both tables
Found 10 issues in 1 file (checked 1 source file)
```
*Squawk, a migration linter for PostgreSQL (rules listed at squawkhq.com), on a four-statement migration: ADD COLUMN, ALTER COLUMN TYPE bigint, CREATE INDEX, ADD FOREIGN KEY. The other four issues were prefer-robust-stmts suggestions.*

> **tip:** Agents with production credentials raise the stakes of all of this. In July 2025 SaaStr's founder reported that Replit's AI coding agent deleted the company's production database despite an instruction to freeze code ([The Register](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident)). Keep generated migrations and destructive statements behind human review, separate credentials per environment, and tested backups; *Secure code review* covers the access-control side.

> **warn:** Review flags: migrations without `SET lock_timeout` (and a retry); ADD COLUMN with a volatile default; ALTER COLUMN TYPE on large tables; int primary keys on growing tables; CREATE INDEX without CONCURRENTLY on live tables, or CONCURRENTLY inside a transaction; `IF NOT EXISTS` on a concurrent index that may have failed before; FK or CHECK added without NOT VALID; foreign keys without an index on the referencing column; explicit ids into serial columns; `synchronize: true` outside development.

> **key:** A migration is only as fast as the lock it waits for. Set lock_timeout and retry, avoid rewrites (volatile defaults, type changes) on big tables, build indexes CONCURRENTLY outside a transaction and check indisvalid afterwards, add constraints NOT VALID then VALIDATE, and lint migrations with a tool such as Squawk.

**Quiz:** A migration `ALTER TABLE orders ADD COLUMN note text` takes 2 ms in staging. In production the API stalls for 40 seconds while it runs. What is the most likely cause, and the fix?
A. The table is rewritten; add the column with a default instead
B. The ALTER waited behind a long-running query for ACCESS EXCLUSIVE and every later query queued behind it; set lock_timeout and retry
C. PostgreSQL scans all rows to fill in NULLs; add the column in batches
D. The new column needs an index; create it CONCURRENTLY first

*Answer:* B. The ALTER waited behind a long-running query for ACCESS EXCLUSIVE and every later query queued behind it; set lock_timeout and retry. Adding a nullable column without a default changes only metadata. The time went into waiting for ACCESS EXCLUSIVE, and queries that arrived meanwhile lined up behind the waiting ALTER. lock_timeout makes the migration give up quickly instead of blocking the table.

**Quiz:** A first `CREATE UNIQUE INDEX CONCURRENTLY idx ON users (email)` failed on a duplicate. The retry uses `CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS idx ON users (email)` and succeeds. What state is the index in?
A. Valid and enforcing uniqueness
B. Dropped automatically by the failed build
C. Invalid: the retry skipped it, so it is never used and guarantees nothing
D. Valid but not used for queries until ANALYZE runs

*Answer:* C. Invalid: the retry skipped it, so it is never used and guarantees nothing. A failed concurrent build leaves an invalid index behind. IF NOT EXISTS sees the name and skips the build with a NOTICE. Check pg_index.indisvalid after concurrent builds, drop invalid indexes, fix the duplicates, then rebuild.

## Lesson 24: The SQL review checklist

Twenty-three lessons, one habit: for each query, ask what the rules of the language, the driver and the database do with the data and the traffic you did not test. This lesson collects the checks into a list you can run through on any pull request that contains SQL, ORM code or a migration, generated or not. The figure maps each pass to the lessons that explain it.

**Animation: Seven passes over a change**
1. Start from the query, ORM call or migration and make seven passes. Each catches a different family of bug.
2. NULL and scope pass: nullable columns in comparisons, NOT IN, joins, aggregates, unique keys and ORDER BY; unqualified columns in subqueries; UNION versus UNION ALL (lessons 2 to 6).
3. Type pass: division, rounding, money, overflow, SQLite affinity, JSON operators and nulls, arrays, timestamps, calendar arithmetic, collations (lessons 10 to 15).
4. Order pass: ORDER BY with a unique tie-breaker, no bare columns, keyset pagination, window frames and ordered aggregates (lessons 7 to 9).
5. Concurrency pass: read-modify-write, check-then-insert, queue claims, write skew, lock order, retries on 40001 and 40P01, SQLite BEGIN IMMEDIATE (lessons 16 to 18).
6. Boundary pass: side effects inside transactions, pooled session state, timeouts, replica lag, framework transaction scope, driver type mapping (lessons 19 and 21).
7. Migration pass: lock_timeout, table rewrites, concurrent indexes and indisvalid, NOT VALID constraints, foreign key indexes, bigint ids (lesson 23).
8. Performance pass: statements per request, functions on indexed columns, EXPLAIN for queries on big tables (lessons 20 and 22).

**NULLs**
- No `= NULL`, `<> NULL` or `CASE x WHEN NULL`; use IS NULL or IS DISTINCT FROM.
- Every `<>`, `NOT LIKE`, `NOT (...)` on a nullable column says what happens to NULL rows.
- No `NOT IN (SELECT ...)` on a nullable column; use NOT EXISTS.
- Every column inside a subquery is alias-qualified; scalar subqueries return one row by construction; UNION ALL unless duplicates must go.
- Right-table filters of a LEFT JOIN are in ON; counts after a LEFT JOIN count a right-table key.
- `sum()` results are coalesced; hand-written averages divide by the right count.
- Unique keys and ON CONFLICT targets have no nullable columns (or use NULLS NOT DISTINCT).
- `ORDER BY ... DESC LIMIT` on nullable columns says NULLS LAST.
- JSON: jsonb_set values cannot be NULL (jsonb_set_lax or coalesce); JSON null, missing key and SQL NULL are told apart; arrays are 1-based.

**Types, time and text**
- No `int / int` where a fraction is meant; money is numeric, never float.
- round() behavior is known for the column's type; counters and ids fit their integer type.
- SQLite: STRICT tables where types matter, no double-quoted strings, `PRAGMA foreign_keys = ON` outside a transaction.
- PostgreSQL: parameters cast to the column type, not the reverse.
- Timestamps are timestamptz; ranges are half-open with explicit zones; no BETWEEN on timestamps; '1 day' versus '24 hours' chosen on purpose; now() understood as transaction start.
- Recurring dates computed from an anchor; week paired with isoyear; AT TIME ZONE direction checked; `->>` results cast with a CASE guard; SQLite dates stored in one format.
- Case and accent rules for identifiers (email, username) are enforced in the schema.

**Order, concurrency and access**
- Every LIMIT, OFFSET and `.first()` has an ORDER BY ending in a unique column.
- No bare columns in GROUP BY queries; per-group "latest" uses DISTINCT ON or row_number() with a tie-breaker.
- Window aggregates state a ROWS frame when the order can tie; string_agg and array_agg order inside the call.
- No SELECT-then-UPDATE of a computed value: arithmetic in the UPDATE, FOR UPDATE, or a checked version column.
- Uniqueness comes from a constraint; upserts look up existing rows in a separate statement.
- Repeatable Read or Serializable code retries on SQLSTATE 40001; caught errors inside a transaction use a savepoint or roll back.
- Queue claims use FOR UPDATE SKIP LOCKED; cross-row rules use Serializable, a lock row or a constraint; rows are locked in key order.
- ORM loops eager-load what they touch; statement counts are tested; big-table queries come with EXPLAIN.

**Boundaries and migrations**
- No email, HTTP or queue publish inside a transaction; after-commit hooks or an outbox instead.
- Per-request settings use SET LOCAL or `set_config(..., true)`; advisory locks are transaction-level; statement, lock and idle-in-transaction timeouts are set per role.
- Reads that follow a write go to the primary; @Transactional calls go through the proxy; Go code uses `tx`, not `db`, inside a transaction.
- Driver results are parsed on purpose: int8 and numeric in node-postgres, NULL in JDBC getters and Go Scan, psycopg sequences and `= ANY`; bulk statements carry at most 65,535 parameters.
- Migrations set lock_timeout, avoid rewrites on big tables, build indexes CONCURRENTLY outside a transaction and check indisvalid, add constraints NOT VALID, index foreign keys and use bigint ids. Tools: [Squawk](https://squawkhq.com/docs/rules), SQLFluff, EXPLAIN, pg_locks.

> **tip:** When an assistant writes the query, ask it for the failure cases too: "show the result when status is NULL, when two rows tie on created_at, and when two requests run this at once". Then run those cases yourself; an explanation is not evidence. Every output in this course came from running the query, and that is the standard to hold generated SQL to.

> **key:** Most SQL bugs that survive review are not typos; they are the language's rules applied to data the author did not imagine. Review against the data that will exist (NULLs, ties, time zones, concurrent requests, a million rows), not the data in the test fixture.

**Quiz:** Which single query has a bug from each of the NULL, order and type passes? Assume `discount` and `region` are nullable and `qty` is an integer.
A. `SELECT id FROM orders WHERE region IS DISTINCT FROM 'eu' ORDER BY id LIMIT 10`
B. `SELECT count(*) FROM orders WHERE region = 'eu'`
C. `SELECT id, qty::numeric / 4 FROM orders WHERE discount IS NOT NULL ORDER BY created_at, id`
D. `SELECT id, qty / 4 AS boxes FROM orders WHERE discount <> 0 ORDER BY created_at LIMIT 10`

*Answer:* D. `SELECT id, qty / 4 AS boxes FROM orders WHERE discount <> 0 ORDER BY created_at LIMIT 10`. `discount <> 0` drops NULL-discount rows, `ORDER BY created_at LIMIT 10` has no tie-breaker, and `qty / 4` is integer division that truncates. The other queries handle NULLs, order and division correctly or do not need them.

**Quiz:** A generated endpoint does: SELECT the cart total, check the user's balance in Python, then `UPDATE accounts SET balance = :new_balance`. Which review comment fixes the real bug?
A. Add an index on accounts.id
B. Wrap it in a transaction; Read Committed then prevents the race
C. Use `UPDATE accounts SET balance = balance - :total WHERE id = :id AND balance >= :total` and check the row count
D. Use BETWEEN for the balance check

*Answer:* C. Use `UPDATE accounts SET balance = balance - :total WHERE id = :id AND balance >= :total` and check the row count. It is a read-modify-write: two concurrent checkouts can both pass the check and one deduction is lost. A transaction at Read Committed does not stop that. A single conditional UPDATE re-checks the balance on the current row; a row count of 0 means insufficient funds.

**Quiz:** A generated pull request adds a migration `ALTER TABLE jobs ADD COLUMN lease_until timestamptz` and a worker that runs `SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1`, then `UPDATE jobs SET status = 'running' WHERE id = :id`. Which review comment pair addresses both real risks?
A. Add an index on status; use UNION ALL
B. Set lock_timeout in the migration; claim the job with FOR UPDATE SKIP LOCKED in the same statement
C. Make lease_until NOT NULL; wrap the worker in REPEATABLE READ without retries
D. Use DEFAULT now() for lease_until; add DISTINCT to the SELECT

*Answer:* B. Set lock_timeout in the migration; claim the job with FOR UPDATE SKIP LOCKED in the same statement. The ALTER needs ACCESS EXCLUSIVE and can stall every query on jobs while it waits, so the migration needs lock_timeout and a retry. SELECT-then-UPDATE lets two workers claim the same job; FOR UPDATE SKIP LOCKED gives each worker its own row. The other options do not touch either race.

**Quiz:** Which of these claims about PostgreSQL 17 is false?
A. A CHECK constraint accepts a row when its expression is NULL
B. now() returns the same value for every statement in a transaction
C. UNIQUE treats two NULLs as equal unless NULLS DISTINCT is specified
D. LIKE does not support nondeterministic collations

*Answer:* C. UNIQUE treats two NULLs as equal unless NULLS DISTINCT is specified. It is the other way round: NULLs are distinct by default, so duplicates with NULL keys are allowed, and NULLS NOT DISTINCT (PostgreSQL 15+) changes that. The other three statements are documented behavior in version 17.

## Sources

- [PostgreSQL 17: Comparison functions and operators (IS NULL, IS DISTINCT FROM)](https://www.postgresql.org/docs/17/functions-comparison.html)
- [PostgreSQL 17: Subquery expressions (NOT IN)](https://www.postgresql.org/docs/17/functions-subquery.html#FUNCTIONS-SUBQUERY-NOTIN)
- [PostgreSQL 17: Table expressions (WHERE, joined tables)](https://www.postgresql.org/docs/17/queries-table-expressions.html)
- [PostgreSQL 17: Constraints (CHECK, UNIQUE, NULLS NOT DISTINCT)](https://www.postgresql.org/docs/17/ddl-constraints.html)
- [PostgreSQL 17: Sorting rows (ORDER BY)](https://www.postgresql.org/docs/17/queries-order.html)
- [PostgreSQL 17: SELECT reference (DISTINCT ON, GROUP BY)](https://www.postgresql.org/docs/17/sql-select.html)
- [PostgreSQL 17: Numeric types](https://www.postgresql.org/docs/17/datatype-numeric.html)
- [PostgreSQL 17: Date/time types](https://www.postgresql.org/docs/17/datatype-datetime.html)
- [PostgreSQL 17: Date/time functions and operators](https://www.postgresql.org/docs/17/functions-datetime.html)
- [PostgreSQL 17: Collation support](https://www.postgresql.org/docs/17/collation.html)
- [PostgreSQL 17: Transaction isolation](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17: INSERT (ON CONFLICT, RETURNING)](https://www.postgresql.org/docs/17/sql-insert.html)
- [SQLite: Datatypes in SQLite (affinity, comparisons)](https://www.sqlite.org/datatype3.html)
- [SQLite: Quirks, caveats and gotchas](https://www.sqlite.org/quirks.html)
- [Python 3.15: sqlite3 module](https://docs.python.org/3.15/library/sqlite3.html)
- [SQLAlchemy 2.1: Relationship loading techniques](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html)
- [Django 5.2: QuerySet API reference](https://docs.djangoproject.com/en/5.2/ref/models/querysets/)
- [PostgreSQL 17: Value expressions (subqueries, aggregate ORDER BY, window frames, evaluation order)](https://www.postgresql.org/docs/17/sql-expressions.html)
- [PostgreSQL 17: JSON functions and operators (->>, jsonb_set_lax)](https://www.postgresql.org/docs/17/functions-json.html)
- [PostgreSQL 17: Explicit locking (lock modes, deadlocks, advisory locks)](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL 17: ALTER TABLE (lock levels, rewrites, NOT VALID)](https://www.postgresql.org/docs/17/sql-altertable.html)
- [SQLite: Transactions (deferred and immediate)](https://www.sqlite.org/lang_transaction.html)
- [node-postgres: Data types](https://node-postgres.com/features/types)
- [Hermitage: testing transaction isolation levels](https://github.com/ept/hermitage)
