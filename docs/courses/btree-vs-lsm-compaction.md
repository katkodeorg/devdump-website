# B-trees vs LSM-trees and compaction

Why B+trees update pages in place and LSM-trees flush and merge sorted runs; inside pages and SSTables, concurrency, deletes, large values, compaction policies and the designs between them.

Storage, I/O and distributed · Core · 11 lessons · about 170 minutes · https://devdump.katkode.com/courses/btree-vs-lsm-compaction

Why it matters: LSM-trees are built around a write-ahead log and sequential writes.

Prerequisites: [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md)

## What you will learn

- Explain why a random small update to a B+tree rewrites a whole page and estimate the write amplification
- Compute a B+tree's real fanout and height from key size, page layout and fill factor
- Explain latch crabbing, B-link right-links and copy-on-write B-trees, and what each costs
- Trace an LSM write through WAL, memtable and flush, and a Get through filter, index and data block
- Simulate a compaction merge, including when point and range tombstones can be dropped
- Compute write, read and space amplification for leveled vs tiered compaction and measure it in a toy LSM
- Evaluate key-value separation, Monkey filters, lazy leveling and B-epsilon trees for a workload
- Choose between a B+tree and an LSM-tree for a workload and diagnose compaction debt and write stalls

## Lesson 1: B+trees update in place, and random writes pay for it

Every storage engine answers the same two questions: where does a new key-value pair go on disk, and how do I find it again? The **B+tree** answers "in its sorted position, right now". The **LSM-tree** (log-structured merge-tree) answers "anywhere cheap for now, sort it out later". The name says how: *log-structured* because, like a log, it only appends new data and never overwrites old data on disk, and *merge* because the sorted pieces it appends are merged together later. This course is about what each answer costs.

From the previous course you know that durability comes from appending to a **write-ahead log** (WAL) and calling `fsync`. Both engines keep a WAL. They differ in what happens to the data *after* it is logged.

A **B+tree** is a balanced search tree stored in fixed-size **pages** (PostgreSQL uses 8 kB pages by default). Inner nodes hold guide keys (separator keys that tell a search which child covers its key) and child pointers; leaves hold the keys and values (or row ids), and neighbouring leaves are linked by **sibling pointers**. Every leaf is at the same depth, and lookups, inserts and deletes are $O(\log n)$.

The name comes from the **B-tree** (Bayer and McCreight, 1972), whose inner nodes store values too. The "+" variant keeps values only in the leaves, so inner nodes hold more keys per page and a range scan is a walk along the leaves. When database docs say B-tree, they usually mean this variant.

The important word for this course is **in place**: an insert or update finds the one leaf page where the key belongs and modifies that page.

**Animation: A tiny B+tree: lookup, insert, split, range scan**
1. Each box is one fixed-size page. Lookup(7) reads the root, follows the guide keys to the 5 to 8 child, then searches that leaf: one page per level.
2. Insert(10): find the leaf for 10, add the key in sorted order inside the page. The leaf now holds 3 keys, the maximum in this toy tree. One page is modified in place.
3. Insert(11): the leaf would need 4 keys, so it splits into two half-full leaves and the middle key 11 is copied up into the parent. One logical insert dirtied 3 pages.
4. Range scan 6 to 13: descend once to the first leaf, then walk the sibling pointers. Keys come out already sorted, which is why B+trees are good at ranges.

How deep is a real tree? Assume 8 KiB pages and 16-byte entries (8-byte key, 8-byte pointer): $8192 / 16 = 512$ slots, so call it about **500 children per node** after headers. For 1 billion keys:

- 2,000,000 leaves, 4,000 nodes above them, 8 above those, and 1 root: **4 levels**.
- The top three levels are 4,009 pages, about 33 MB. That fits easily in RAM, so a point lookup typically costs **one disk read** (the leaf).
- This assumes full nodes. Trees built by random inserts are about two-thirds full (lesson 2), so the fanout is nearer 333: still 4 levels for 1 billion keys, but about 3 million leaves instead of 2 million.

This is why B+trees are the default for read-heavy, order-preserving indexes.

$$
\text{height} = \left\lceil \log_{F} N \right\rceil = \left\lceil \frac{\ln 10^9}{\ln 500} \right\rceil = \lceil 3.33 \rceil = 4
$$
*F is the fanout (children per node), N the number of keys. Each level multiplies the reachable keys by F, so the height is log base F of N, rounded up: the natural log of 1 billion over the natural log of 500 is 3.33, so 4 levels. Simplified: real nodes are not always full.*

**Predict:** Rows are 100 bytes, pages are 8 KiB, and updates hit random keys in a table far larger than RAM. Roughly how many bytes reach the disk per updated row, ignoring the WAL?

*Answer:* About **8,192 bytes**, the whole page. A random update rarely shares a page with another pending update, so each one dirties a separate page and each page is written back in full: $8192 / 100 \approx 82$x **write amplification** (bytes written to storage divided by bytes written by the user). Each of those writes also lands at a random location on the device.

**Animation: Updating one small row rewrites a whole page**
1. An 8 KiB page, drawn as 8 cells of about 1 KiB each (roughly 10 rows of 100 bytes per cell). The cached copy matches the copy on disk.
2. UPDATE changes one 100-byte row. Only a tiny part of one cell differs, but the cached page is now dirty.
3. Write-back works in pages, so all 8192 bytes go to the device to persist 100 changed bytes: about 82x write amplification in this simplified model (the WAL record is extra).

> **key:** A B+tree's write cost is set by the **page**, not the row: a random small update rewrites a whole page at a random location. Reads are cheap because each key lives in exactly one place.

> **warn:** Misconception: "B+trees always have 80x write amplification." If updates cluster (sequential keys, hot pages), many changes share one page write and the amplification drops. The 82x figure is the typical case for random updates to a cold, large table; splits and full-page images in the WAL can make it worse.

The LSM-tree paper (O'Neil, Cheng, Gawlick and O'Neil, 1996) started from exactly this problem: keeping a B-tree index on a fast-growing history table would "effectively double the I/O cost of the transaction". Their fix was to defer and batch index changes so that disk writes become large and sequential. Lesson 4 builds that idea, after two lessons that look closer at real B+tree pages and at many threads sharing one tree.

**Quiz:** A leaf split in this course's toy tree turned one insert into 3 page writes. Which statement best explains why that is still acceptable for a B+tree?
A. Splits happen only when a leaf overflows, which is rare relative to inserts that fit, so the average cost stays near one page per insert
B. Splits are free because the new page is written sequentially at the end of the file
C. The parent node is never written to disk, only kept in memory
D. B+trees avoid splits entirely by keeping pages half empty forever

*Answer:* A. Splits happen only when a leaf overflows, which is rare relative to inserts that fit, so the average cost stays near one page per insert. A leaf with room for hundreds of entries splits once per hundreds of inserts. The amortized cost is dominated by rewriting the one leaf page, not by splits. Parents are persisted too (they are pages like any other), and the new page can land anywhere in the file.

**Quiz:** A B+tree index has 4 levels and the top 3 are cached. A workload switches from point lookups to random 100-byte updates on a table 50x larger than RAM. What dominates the new cost?
A. Extra disk reads to traverse the inner nodes
B. CPU time spent on binary search within pages
C. Rewriting a full page at a random location for each small update
D. Rebalancing the tree after every update

*Answer:* C. Rewriting a full page at a random location for each small update. Inner nodes are cached, so traversal stays cheap. Each update still needs its leaf read (one random read) and eventually a full-page random write. Updates in place do not change the tree shape, so no rebalancing happens.

## Lesson 2: Inside a B+tree page: slotted layout, splits, deletes and fill factor

Lesson 1 drew each page as a box holding three keys. A real page is 8 KiB of bytes, and how those bytes are arranged decides how many keys fit, which sets the fanout, the height and the 82x figure. This lesson opens one page, inserts three keys of different lengths (`ant`, `beetle`, `cicada`), deletes one, and then asks what fill level real trees end up with.

PostgreSQL's page layout, used by its tables and its B-tree indexes alike, has five parts:

- a 24-byte **page header**;
- an array of 4-byte **line pointers** (item identifiers), each an (offset, length) pair pointing at one item;
- **free space**;
- the **items** themselves (rows in a table, index entries in an index);
- a **special space** at the end for index-method data, empty in ordinary tables.

New line pointers are taken from the start of the free space and new items from its end, so the two grow toward each other. Header fields `pd_lower` and `pd_upper` hold the byte offsets of the start and end of the free space. This design is called a **slotted page**.

**Animation: A slotted page: line pointers grow forward, items backward**
1. An empty page: header first, special space last, free space between. pd_lower marks where free space starts, pd_upper where it ends. Not to scale: one cell is not a fixed byte count.
2. Insert ant: the item is copied to the end of free space and a 4-byte line pointer lp1 at the front records its offset and length. pd_lower moves right, pd_upper moves left.
3. Insert beetle and cicada, longer items that take two cells each. Each still costs one fixed-size line pointer, so items of any length get a slot number: lp1, lp2, lp3.
4. Delete beetle: its line pointer is marked dead and its bytes become a hole in the middle of the items. The free space between pd_lower and pd_upper did not grow.
5. Defragmenting the page slides cicada right and rewrites lp3's offset. In a table page slot numbers never change, so (page, slot 3) still finds cicada. A B-tree index page instead removes the dead line pointer, since entries are found by key.

Why the indirection? Keys and rows vary in length, so items cannot sit at fixed offsets, yet the rest of the system needs a stable way to name one. A PostgreSQL row reference (a CTID) is a page number plus a line pointer index, and the docs note that a line pointer is never moved until it is freed, so items can move inside the page to compact free space without changing that name. CMU's 15-445 notes call this the key map, or indirection, approach to variable-length keys and say nearly every system uses it.

Now redo lesson 1's fanout with real keys. Lesson 1 divided the whole page into 16-byte entries ($8192 / 16 = 512$) and called it about 500 after headers; subtracting the 24-byte page header gives $(8192 - 24) / 16 = 510$. Suppose instead the key is a 30-byte string. An inner entry is then the key, an 8-byte child pointer and a 4-byte line pointer: 42 bytes, so $(8192 - 24) / 42 = 194$ fit. (Simplified: PostgreSQL also adds a small header and alignment padding to each index entry.)

Nodes are rarely full. If they are about two-thirds full, the typical result for random inserts shown later in this lesson, the effective fanout is about 129, and for 1 billion keys $\log_{129} 10^9 = 4.26$: **5 levels**, one more than lesson 1 estimated.

Two tricks win the level back.

- **Suffix truncation**: an inner key only has to separate its left child from its right child, so it can be cut to the shortest prefix that still does. The idea is Bayer and Unterauer's prefix B-tree (1977). PostgreSQL's B-tree code, called nbtree, truncates key attributes it does not need when a leaf splits (whole columns, not bytes), and its [README](https://raw.githubusercontent.com/postgres/postgres/master/src/backend/access/nbtree/README) states the goal: better fanout.
- **Prefix compression**: neighbouring keys in a sorted page share prefixes (`robbed`, `robbing`, `robot` share `rob`), so a page can store the prefix once.

If truncation shortens inner keys (also called **pivots** or separator keys) to about 10 bytes (say a two-column key where the first column already separates the halves), an entry is 22 bytes, 371 fit, about 247 at two-thirds fill, and $\log_{247} 10^9 = 3.76$ puts the height back at 4.

**Animation: Fanout and height for 1 billion keys, 8 KiB pages**
1. Effective fanout: entries per inner page times the fraction of the page in use. Long keys cut it from 510 to 194; two-thirds fill cuts it again to 129; truncated pivots raise it to 247.
2. Log base F of 1 billion for each case: 3.32, 3.93, 4.26, 3.76. Rounded up, the heights are 4, 4, 5 and 4 levels. One extra level is one extra page read for every uncached lookup.

Deletes mirror inserts. The textbook rule (CMU 15-445): remove the entry; if the leaf is still at least half full, stop. Otherwise **borrow** an entry from a sibling (redistribute), and if no sibling can spare one, **merge** the leaf into a sibling and remove the separator from the parent, which may underflow in turn.

Real engines often skip this. The CMU notes point out that eager merging can thrash, splitting and merging the same pages under alternating inserts and deletes. PostgreSQL's nbtree deletes a page only once it is completely empty and never merges partly full pages, because moving items left or right could make a concurrent scan running in the opposite direction miss them.

**Animation: One delete, three policies: borrow, merge, or leave it**
1. Toy rule: a leaf holds at most 4 keys and, by the textbook invariant, at least 2. The parent's separators 10 and 20 route each search; dashed arrows are sibling links.
2. Delete 15. Leaf B drops to one key, below the minimum of 2: an underflow.
3. Borrow: C has 3 keys and can spare one, so its smallest key 21 moves into B and the parent's separator becomes 25. Three pages rewritten; the tree's shape is unchanged.
4. Merge (if no sibling could spare a key): B's last key joins A, B's page is freed, and the parent loses separator 10. A parent can underflow in turn, so merges can climb the tree.
5. PostgreSQL's nbtree does neither: B keeps its single key. Only when a page becomes completely empty does VACUUM (PostgreSQL's background cleanup) delete it, in two stages (marked half-dead, then unlinked). Partly empty pages stay partly empty.

Building a tree by inserting keys one at a time is the slow way: every leaf fills, splits and fills again. A **bulk load** sorts the keys first, writes the leaves left to right, then builds each level above from the first key of each page below (CMU 15-445). The builder chooses how full to pack each page: the **fill factor**.

PostgreSQL fills B-tree leaves to the index's `fillfactor`, **90 percent** by default, during an initial index build and also when extending the index at the right (adding new largest keys). Its [CREATE INDEX docs](https://www.postgresql.org/docs/current/sql-createindex.html) explain the spare 10 percent: once a page becomes completely full it splits, fragmenting the index.

What fill do ordinary inserts give? The split rule decides. A textbook split moves half the entries to a new page. With random keys, each page is caught somewhere between half full and full, and the simulation below (1 million random keys, leaves of 400 entries) ends at **66.4 percent** average fill, about two-thirds, close to the textbook ln 2, about 69 percent (Yao, 1978). Mark Callaghan, a database performance engineer, [reports on his Small Datum blog](https://smalldatum.blogspot.com/2015/11/read-write-space-amplification-b-tree.html) that B-tree leaves are between 50 and 70 percent full under random updates.

Sequential keys are worse with a naive half split: each split leaves a half-empty page behind that no later, larger key will ever reach, so fill is exactly 50 percent. That is why engines special-case the right edge: PostgreSQL splits there at its fill factor, and SQLite's `balance_quick` starts a new right-most page holding the new entry. SQLite also rebalances an overfull page with up to two siblings, so its random-insert pages stay fuller than a half split leaves them.

**Animation: Leaf fill after loading keys (percent of page used)**
1. Simulated textbook B+tree (leaves of 400 keys, 1 million keys): random inserts end 66.4% full, sequential inserts with a naive half split exactly 50%. A bulk load at fill factor 90 gives 90% by construction.
2. Measured with the sqlite3 CLI (200,000 rows, 4 KiB pages): 89.2% for shuffled keys, because SQLite rebalances across up to 3 pages, and 99.8% for ascending keys, because appends at the right edge start a fresh page.

```
# Leaf level of a B+tree with textbook half splits (run with python3)
import bisect, random
def load(keys, cap):
    firsts, leaves = [], []          # firsts[i]: smallest key in leaf i
    for k in keys:
        if not leaves:
            leaves.append([k]); firsts.append(k); continue
        i = max(0, bisect.bisect_right(firsts, k) - 1)
        leaf = leaves[i]; bisect.insort(leaf, k)
        if i == 0: firsts[0] = leaf[0]
        if len(leaf) > cap:          # split in half, copy middle key up
            mid = len(leaf) // 2
            right = leaf[mid:]; del leaf[mid:]
            leaves.insert(i + 1, right); firsts.insert(i + 1, right[0])
    return leaves
cap, n = 400, 1_000_000
random.seed(1)
keys = list(range(n)); random.shuffle(keys)
for name, order in [("random", keys), ("sequential", sorted(keys))]:
    lv = load(order, cap)
    print(f"{name:10s} leaves={len(lv):6d} avg fill={n/len(lv)/cap:.3f}")

# output:
# random     leaves=  3765 avg fill=0.664
# sequential leaves=  4999 avg fill=0.500
```
*Real output from one seeded run (python3, under a second).*

```
-- sqlite3 3.51 CLI, page_size 4096; both tables get keys 1..200000 with a
-- 100-byte blob each: seq in ascending order, rnd in shuffled order
CREATE TABLE seq(k INTEGER PRIMARY KEY, v BLOB);
CREATE TABLE rnd(k INTEGER PRIMARY KEY, v BLOB);
CREATE TABLE keys(id INTEGER PRIMARY KEY, k INTEGER);
WITH RECURSIVE c(i) AS (SELECT 1 UNION ALL SELECT i+1 FROM c WHERE i<200000)
INSERT INTO seq SELECT i, zeroblob(100) FROM c;
WITH RECURSIVE c(i) AS (SELECT 1 UNION ALL SELECT i+1 FROM c WHERE i<200000)
INSERT INTO keys(k) SELECT i FROM c ORDER BY random();
INSERT INTO rnd SELECT k, zeroblob(100) FROM keys ORDER BY id;
SELECT name, pagetype, count(*) AS pages,
       round(1.0*sum(pgsize-unused)/sum(pgsize), 3) AS fill
FROM dbstat WHERE name IN ('seq','rnd') GROUP BY name, pagetype;

-- output:
-- rnd|internal|17|0.78
-- rnd|leaf|6048|0.892
-- seq|internal|15|0.79
-- seq|leaf|5406|0.998
```
*The dbstat virtual table reports each page's unused bytes. Rowid tables are B+trees (rows only in leaves), so leaf fill is the number to compare. ORDER BY random() is unseeded: reruns give 88.9 to 89.2% for rnd.*

> **warn:** Misconception: "fill factor 100 is always best because it saves space." A completely full page splits on the next insert into its key range, and the split leaves two half-full pages. PostgreSQL's docs suggest lower settings (50 to 90) for indexes that expect many inserts or updates, to smooth out page splits, and 100 for indexes that will not change.

> **key:** A page's real capacity depends on key length, per-entry overhead (line pointers, headers) and how full splits leave it. Random inserts settle near two-thirds full; bulk loads and right-edge appends can pack pages to the fill factor. Correct lesson 1's estimates for both before trusting them.

**Quiz:** Leaves hold 400 keys when full and you index 1 million keys. About how many leaves does a bulk load at PostgreSQL's default B-tree fill factor give, and about how many do random inserts with half splits give (use this lesson's simulation)?
A. 2,500 and 5,000
B. 2,778 and 2,778, because the fill factor applies either way
C. 2,778 and about 3,765
D. 3,765 and about 2,778

*Answer:* C. 2,778 and about 3,765. Bulk load: 90% of 400 is 360 keys per leaf, and 1,000,000 / 360 = 2,778 leaves. Random inserts leave leaves about two-thirds full (66.4% in the run), giving 3,765 leaves: 36% more pages to cache and scan. PostgreSQL applies fillfactor to initial builds and right-end appends, not to splits caused by random inserts.

**Quiz:** PostgreSQL's nbtree leaves a leaf that is 10% full in place instead of merging it with its neighbour. Why, according to its README?
A. Moving items left or right could make a concurrent scan going in the opposite direction miss them, so only completely empty pages are deleted
B. B+trees cannot merge leaves; only B-trees can
C. Merged pages would need a larger page size
D. VACUUM rebuilds every index from scratch each night, so merging is unnecessary

*Answer:* A. Moving items left or right could make a concurrent scan going in the opposite direction miss them, so only completely empty pages are deleted. The README says merging partly full pages would reuse space better but is impractical because a scan moving the other way might miss items. The cost is space: partly empty pages stay that way until they empty completely or the index is rebuilt.

## Lesson 3: B+trees under concurrency, and copy-on-write B-trees

Lesson 1's tree had one user. A real index serves many threads at once: two may insert 10 and 12 into the same leaf while a third is reading it. If the leaf splits while the reader is halfway down, the reader can follow a pointer into a page that no longer holds its key.

Engines protect pages with **latches**: short reader-writer locks on in-memory pages, held for microseconds, unlike the transaction locks that protect rows for a whole transaction. A **shared** (read) latch can be held by many threads at once; an **exclusive** (write) latch by one.

**Latch crabbing** (or latch coupling), as the CMU 15-445 notes describe it: latch the parent, latch the child, and release the parent once the child is **safe**, meaning this operation cannot make the child split or merge. For an insert a node is safe if it is not full; for a delete, if it is more than half full.

Readers crab down with shared latches and release each parent as soon as they hold the child. A writer that meets an unsafe child keeps the parent latched, since a split will write into the parent too. Every thread latches top-down, so no thread can wait for a latch held by a thread that waits for it: no deadlocks on the way down.

The basic protocol takes an exclusive latch on the root for every insert, so all writers queue there. The **optimistic** variant bets that splits are rare: descend with shared latches like a reader, take an exclusive latch only on the leaf, and if the leaf turns out to be unsafe, release everything and redo the insert with the pessimistic protocol. Watch two inserts race for one leaf.

**Animation: Two inserts race for one leaf (leaf holds at most 3 keys)**
1. T1 inserts 10 and T2 inserts 12 at the same moment, into a leaf holding 9 and 13. Both take a shared latch on the root: shared latches do not conflict, so both proceed.
2. T1 reaches the leaf first and takes its exclusive latch, then releases the root. T2 also wants the leaf exclusively, so it waits, still holding its shared root latch.
3. The leaf has 2 of 3 slots used, so it is safe: T1 adds 10 and releases the leaf. Nothing above the leaf was locked for writing.
4. T2 gets the leaf latch and releases the root. Now the leaf is full, so adding 12 would split it and write the parent, which T2 no longer latches. It releases the leaf and restarts.
5. Pessimistic retry: exclusive latch on the root, then the leaf; the leaf is unsafe, so the root stays latched. T2 splits the leaf and adds the separator to the root, then releases both.

Lehman and Yao (1981) cut the latching further with two additions to every node: a **right-link** to its right sibling at the same level, and a **high key**, an upper bound on the keys the node may hold. A split moves the upper half of a node into a new node on its right and links it in before the parent learns about it. So a reader that reaches a node and finds its search key above the high key knows the node split under it, and simply follows the right-link.

In their algorithm searches take no read locks, and an insert holds at most three node locks at once, which happens only when it must move right while posting a split. PostgreSQL's nbtree implements it; because PostgreSQL's backends (one server process per client connection) share buffers, it still takes a page-level read lock while examining a page, as its README explains. This design is called a **B-link tree**.

**Animation: B-link tree: a reader recovers from a concurrent split**
1. Reader R searches for 40. It reads the parent, learns that leaf A covers 20 to 49, and is paused before reading A. A's high key, its upper bound, is 49.
2. Meanwhile a writer inserts 45 into the full leaf A and splits it: 40 and 45 move to a new leaf on the right, A's high key drops to 39, and A's right-link now points at the new leaf. The parent is not updated yet.
3. R resumes and reads A. Its key 40 is above A's high key 39, so the page must have split: R follows the right-link, finds 40 in the new leaf, and never restarts from the root.
4. Later the writer adds separator 40 to the parent, so new searches go straight to the new leaf. Until then, the right-link alone kept every search correct.

**Predict:** A Lehman and Yao reader reads the parent, gets a pointer to leaf A, and is paused. While it waits, A splits twice. When the reader resumes and reads A, what does it do?

*Answer:* It compares its key with A's high key. If the key is larger, it follows the right-link, and repeats as often as needed: PostgreSQL's README notes this "might need to be repeated, if the page has been split more than once". It never needs to restart from the root, because a split only ever moves keys to the **right**, where right-links reach them.

A third answer to lesson 1's question: never modify a page at all. A **copy-on-write B-tree** writes each changed page to a new location. That changes the page's address, so its parent must be rewritten to point at the copy, and so on up to the root.

LMDB works this way: its header says data pages use a copy-on-write strategy so no active data pages are ever overwritten. A commit writes the new pages, syncs them, and only then writes one of two **meta pages** (transaction N writes meta page N mod 2) to point at the new root. A crash before the meta page is written leaves the previous root, and with it the whole previous tree, intact. Why that write order makes the commit durable is the fsync course's topic.

**Animation: Copy-on-write: one update copies the path to the root**
1. The committed tree. The meta page names the root; every reader starts from the root it finds there and keeps using it.
2. Update key 7: the leaf is not overwritten. Its new version is written to a free page, so the old leaf is still there for anyone reading it.
3. The leaf's page number changed, so its parent must change too: a copy of the inner page points at the new leaf and still shares the unchanged sibling leaf (9).
4. The same holds at the top: a new root. One small update has written three tree pages, and not one existing page was modified.
5. Commit: sync the new pages, then write the other meta page to name the new root. New readers see the new tree; old pages are reused once no reader still needs them.

The consequences, from LMDB's own documentation: readers need no locks, since no page reachable from the root they started with is ever overwritten; writes are serialized, one write transaction at a time, so writers can never deadlock; there is no write-ahead log and no special recovery procedure after a crash; and freed pages are tracked and reused, so the file does not grow without bound as long as no read transaction stays open for long.

Copying is per transaction: LMDB's `mdb_page_touch` copies a page only if it is not already dirty in the current transaction, so many updates in one transaction share their path copies. WiredTiger (MongoDB's default storage engine) is also a no-overwrite B-tree ([its block manager](https://source.wiredtiger.com/develop/arch-block.html) always writes rewritten blocks to new locations), but it still keeps a log: it recovers by starting from the last checkpoint and replaying the log.

$$
W_{\text{in place}} \approx \frac{8192}{100} \approx 82, \qquad W_{\text{cow}} \approx \frac{4 \times 8192}{100} \approx 328
$$
*One isolated random 100-byte update in lesson 1's 4-level tree with 8 KiB pages: in place it rewrites one page, copy-on-write rewrites the whole root-to-leaf path, 4 pages, plus a meta page. Simplified: batching updates in one transaction shares the copies.*

> **warn:** Misconception: "no write-ahead log means fewer bytes written." Copy-on-write trades the log for path copies: an isolated small update rewrites every page from leaf to root. It pays off when transactions batch many updates and for readers, which never wait for writers.

> **key:** Three ways to update a B+tree: in place under latches with a WAL; in place with B-link right-links so readers almost never block (PostgreSQL's nbtree); or copy-on-write, where a new root makes a whole new version visible at once and readers need no latches at all (LMDB).

**Quiz:** Under optimistic latch crabbing, an insert reaches its leaf, holds the leaf's exclusive latch, and finds the leaf full. What does it do?
A. Splits the leaf right away, since it already holds the leaf's latch
B. Takes the parent's exclusive latch, climbing up from the leaf, then splits
C. Waits until some delete makes room in the leaf
D. Releases its latch and redoes the insert from the root with exclusive latches, keeping each parent until the child is safe

*Answer:* D. Releases its latch and redoes the insert from the root with exclusive latches, keeping each parent until the child is safe. A split also writes the parent, which it released on the way down. Latching upward would break the top-down order that rules out deadlock, and waiting could block forever. Restarting pessimistically is the textbook answer, and it is rare because most inserts land in leaves with room.

**Quiz:** An LMDB database holds a 4-level tree. One transaction updates a single random 100-byte value and commits. Roughly what does the commit write?
A. 4 tree pages (a new leaf, two inner pages and a root) plus a meta page
B. 1 leaf page in place plus a write-ahead log record
C. 2 copies of the leaf: one in a log and one in place
D. Nothing until the next checkpoint

*Answer:* A. 4 tree pages (a new leaf, two inner pages and a root) plus a meta page. Copy-on-write never overwrites a page, so the changed leaf moves, which forces new copies of each ancestor up to the root, then a meta-page write to publish the root. LMDB has no write-ahead log and no checkpoints; that is the point of the design.

## Lesson 4: The LSM write path: memtable, flush and immutable SSTables

The LSM-tree's core move: **never modify data on disk in place**. Writes go to memory first, and memory is written out in large sorted batches. The 1996 paper called the in-memory part $C_0$ and the disk part $C_1$; LevelDB (Google's open-source LSM key-value library, written by Jeff Dean and Sanjay Ghemawat) and RocksDB (Facebook's fork of LevelDB, started in 2012) call them the **memtable** and **SSTables** (sorted string tables). The SSTable name comes from Google's Bigtable, where it means a persistent, ordered, immutable map from keys to values, both arbitrary byte strings: hence "string".

If the machine crashes, the memtable is lost, so every write is also appended to a write-ahead log first. A **flush** writes the memtable out to disk as one new SSTable file. After a flush makes the data durable in an SSTable, that log segment is no longer needed. Freshly flushed files form **level 0 (L0)**; compaction, coming in lesson 6, later moves their data down into deeper levels L1, L2 and so on, which hold older data.

**Animation: The LSM write path and read path**
1. A Put appends the record to the WAL (your prereq: this is what makes it durable) and inserts it into the memtable, a sorted in-memory structure. No data page on disk is touched.
2. When the memtable reaches its size limit (RocksDB write_buffer_size, 64 MB by default) it is frozen and a fresh memtable takes new writes, so writers usually do not wait for the disk (they stall only if flushes fall behind).
3. A background thread writes the frozen memtable, already sorted, as one new immutable file: an SSTable (sorted string table). One large sequential write. The matching old WAL segment can now be deleted.
4. Flushes keep adding files whose key ranges overlap. Compaction (lessons 6 and 8) merges them into larger non-overlapping files in lower levels.
5. A Get checks the newest data first: memtable, then the immutable memtable, then every L0 file newest to oldest, then at most one file per lower level (below L0 a level's files never overlap, lesson 6). The first hit wins.

Two consequences fall straight out of immutability:

- **Overwrites** do not replace the old value. The new version is simply written later, into a newer memtable or file, and newer always wins on read.
- **Deletes** are writes too. A delete inserts a **tombstone** (LevelDB calls it a deletion marker) that hides older versions of the key.

So the same key can exist in several files at once. Watch it happen.

**Animation: Five puts, a flush, an overwrite and a delete**
1. Puts arrive in the order 3, 7, 1. The memtable keeps them sorted by key regardless of arrival order. (Toy limit: 5 entries per memtable.)
2. Puts 9 and 5 arrive. The memtable is full and sorted: 1, 3, 5, 7, 9.
3. Flush: the memtable is written out unchanged as SST-1, a sorted, immutable file. The memtable starts empty.
4. New writes: put 3=b (an overwrite), delete 5, put 8 and 2. The delete cannot touch SST-1, which is immutable, so it is written as a tombstone: a marker that says "5 is deleted".
5. Flush again: SST-2 holds the newer entries. Key 3 and key 5 now each exist twice on disk. Old versions still take space until compaction removes them.
6. Get(3): memtable miss, SST-2 hit, return b. SST-1's older 3:a is never read because newer sources are checked first.
7. Get(5): SST-2 has a tombstone, so the answer is "not found" and the search stops, even though SST-1 still holds 5:a.
8. Get(7): SST-2 covers keys 2 to 8, so its min/max range cannot rule 7 out and a naive engine searches it for nothing. Then SST-1 hits. Each extra file is extra read work.

> **key:** LSM reads search from newest to oldest and stop at the first entry for the key, whether that is a value or a tombstone. Correctness depends only on this ordering, never on old versions being gone.

**Predict:** Without any further mechanism, the workload keeps writing: one new SSTable per 64 MB of writes. What happens to a Get for a key that does not exist, after 1,000 flushes?

*Answer:* It must check **all 1,000 files**: none can prove the key is absent except by searching it. Read cost grows without bound, and so does disk space, because overwritten values and tombstoned keys are never removed. LSM-trees fix both with **compaction** (merging files) and fix most wasted lookups with per-file **Bloom filters** (a small bit array per file that can prove a key is absent without reading the file; lesson 5 shows how). Both come in the next two lessons.

> **warn:** Misconception: "a delete in an LSM-tree frees space immediately." It adds data: a tombstone. Space comes back only when compaction merges the tombstone with every older version of that key and can finally drop both.

**Quiz:** A Get(5) checks the memtable (miss), then finds 5:del in SST-2. SST-1 contains 5:a. What does the Get return?
A. 5:a, because SST-1 holds an actual value
B. Not found, because the newer tombstone hides every older version
C. An error, because the key exists in two files
D. It depends on which file has the larger key range

*Answer:* B. Not found, because the newer tombstone hides every older version. The search runs newest to oldest and stops at the first entry for the key. The tombstone in SST-2 is newer than 5:a in SST-1, so the key is deleted. Multiple versions are normal in an LSM-tree, not an error.

**Quiz:** Why can an LSM-tree accept writes faster than a B+tree on the same disk for random keys?
A. Its memtable is persisted with no fsync
B. It stores less data per key
C. It turns many random small writes into a few large sequential file writes, after logging them
D. It skips the write-ahead log for inserts

*Answer:* C. It turns many random small writes into a few large sequential file writes, after logging them. Both engines log to a WAL. The difference is what follows: a B+tree dirties a random page per update, while an LSM-tree sorts writes in memory (a put or delete needs no read first) and flushes them as one large sequential SSTable. It stores the same data, often more temporarily, because old versions linger.

## Lesson 5: Inside an SSTable and a memtable: blocks, indexes, filters, caching

Lesson 4 said a lookup costs at most one file per lower level. But an SSTable can be 64 MB, and nobody reads 64 MB to find one key. This lesson opens the two structures on the LSM read path, the memtable and the SSTable file, and follows a `Get("bake")` through them down to a few bytes.

The **memtable** must accept inserts in any key order, keep them sorted for the flush, and serve reads at the same time. RocksDB's default is a **skiplist**: a sorted linked list in which each node also gets a random number of extra forward pointers, express lanes that let a search skip ahead in expected $O(\log n)$ steps. LevelDB's skiplist promotes a node to the next lane with probability 1 in 4, so a node carries $1/(1 - 1/4) \approx 1.33$ pointers on average, the figure RocksDB's MemTable wiki lists.

In LevelDB's skiplist, nodes are never removed and are linked in with atomic stores that make a node's contents visible before the pointer to it (release stores), so readers need no lock. In RocksDB only the skiplist memtable supports concurrent inserts from many writer threads; hash-based memtables exist, but make a full ordered scan a copy and sort.

When a memtable reaches `write_buffer_size` (64 MB by default) it becomes **immutable** and a fresh one takes writes; a background job flushes the immutable one to an SSTable. Writes stop when the memtables waiting to flush reach `max_write_buffer_number` (2 by default; lesson 10 covers this and the other stall conditions). A flush can also come early: when all column families' memtables together exceed `db_write_buffer_size` (a column family is a separate key space with its own memtables and SSTs, sharing one WAL), or when the WAL files exceed `max_total_wal_size` and the memtable holding the oldest data is flushed so its log can be deleted.

RocksDB's default file format, the **block-based table** (forked from LevelDB's table format), is a sequence of blocks:

- **data blocks**: the sorted key-value pairs, each block optionally compressed;
- **meta blocks**: the filter, the index, an optional compression dictionary, range deletions and table properties;
- a **metaindex** block mapping each meta block's name to its location;
- a fixed-size **footer** at the very end, holding the locations of the metaindex and index blocks and a magic number.

A location is a **block handle**: an (offset, size) pair. Opening a file means reading the footer, then the index and filter it points to.

**Animation: One SSTable and a point Get through it**
1. File layout, left to right as on disk: data blocks, then the filter and index meta blocks, the metaindex, and a fixed-size footer at the end, so a reader can find it from the file size alone.
2. Opening the file: read the footer, follow its handles to the metaindex and index, and through the metaindex find the filter. These are usually kept in memory while the file is open.
3. Get(bake), step 1: ask the filter. A no ends the search in this file with no I/O at all. Here the filter says maybe.
4. Step 2: binary search the index. Each entry is a key at least as large as one data block's last key, plus that block's handle; bake falls in block 1.
5. Step 3: read that one data block, from the block cache if it is there, else from disk (then decompress it). One block read per file, if index and filter are in memory.

Inside a data block (about `block_size` = 4 KiB of uncompressed data by default), keys are **prefix-compressed**: each entry stores how many bytes it shares with the previous key, then the rest. In LevelDB's `block_builder.cc` (which RocksDB's format keeps) an entry is `shared`, `unshared` and `value_length` as varints (variable-length integers: 7 bits per byte, so small numbers take one byte), then the key bytes after the shared prefix, then the value.

A pure chain of deltas could only be decoded from the start of the block, so every K entries a **restart point** stores the full key, and the block ends with the restart points' offsets (4 bytes each) and their count (4 bytes). A Get binary searches the restart points, then scans forward. RocksDB's `block_restart_interval` is 16 for data blocks and 1 for index blocks.

**Animation: A data block with 5 keys, restart interval 2**
1. Five sorted keys, each with a 1-byte value. Raw, they are 24 bytes of keys plus 5 bytes of values. Simplified: real keys also carry an 8-byte trailer, a sequence number that orders writes (lesson 7) plus a type.
2. No restarts after the first (interval 16): every key stores only what differs from the previous one. Entries take 34 bytes; with one restart offset and the count the block is 42 bytes.
3. Restart interval 2: entries 0, 2 and 4 store their full key. Entries grow to 40 bytes and the trailer holds offsets 0, 14 and 31 plus a count: 56 bytes. Interval 1 would make it 68.
4. Get(bake): binary search the restart keys apple, apron, baker. bake sorts after apron and before baker, so decoding starts at offset 14: apron, then bake, found.

Two kinds of memory decide whether that one-block read stays one block. The **block cache** keeps recently used blocks uncompressed; if you configure none, RocksDB creates a 32 MB LRU (least recently used) cache. Index and filter blocks are by default held outside it, by each open file's reader, unless `cache_index_and_filter_blocks` is set.

They are not small. RocksDB's [partitioned index and filter wiki](https://github.com/facebook/rocksdb/wiki/Partitioned-Index-Filters) calls a 0.5 MB index and a 5 MB filter typical for a 256 MB SST. **Partitioned** indexes and filters split each into blocks of about `metadata_block_size` (4 KiB) under a small top-level index, so only the partitions a lookup needs are loaded into the cache.

$$
\frac{1\ \text{TiB}}{256\ \text{MiB}} = 4096\ \text{files}, \qquad 4096 \times (0.5 + 5)\ \text{MiB} \approx 2\ \text{GiB of index} + 20\ \text{GiB of filters}
$$
*With the wiki's typical per-file sizes, a 1 TiB database carries about 22 GiB of index and filter data, which must be cached, pinned or partitioned for point reads to cost one block.*

A Get that checks several files would still be slow without one more trick. Each SSTable stores a **Bloom filter** (named after Burton Bloom, who described it in 1970): a bit array that answers "definitely not in this file" or "maybe in this file". To add a key, hash it with $k$ different hash functions and set those $k$ bits to 1. To check a key, look at the same $k$ bits: if any is 0, the key was never added. If all are 1, the key is probably there, but other keys may have set those bits. That wrong "maybe" is a **false positive**, and it costs one wasted file read.

Where the false positive rate comes from, the best number of hash functions and how to size a filter for a target error are worked out in *Probabilistic data structures: Bloom, cuckoo, HyperLogLog, Count-Min*. This course needs only the result: with $b$ bits per key and $k$ hash functions, a missing key gets past the filter with probability about $(1 - e^{-k/b})^k$.

$$
p \approx \left(1 - e^{-k/b}\right)^{k}, \qquad k_{\text{best}} = b \ln 2, \qquad p(b{=}10,\ k{=}7) \approx 0.0082
$$
*False positive rate p for b bits per key and k hash functions, recalled here rather than derived. The best k is about b times ln 2, roughly 7 for 10 bits, giving about 0.82 percent.*

For an LSM, bits per key is the tuning knob. With the best $k$ the rate is about $0.6185^b$, so each extra 4.8 or so bits per key cuts false positives, and the wasted file reads they cause, about 10x, while the filter itself costs $b/8$ bytes of memory for every key in each file.

RocksDB has no filter unless you configure one; the usual setting, 10 bits per key, gives roughly a 1% false positive rate. Its filter keeps all of a key's probes inside one CPU cache line, which costs a little accuracy: the wiki computes 0.95% instead of 0.84% for a standard filter at 10 bits per key, both with the 6 probes RocksDB picks at that size. Cache-line (blocked) layouts and newer filter types are covered in the probabilistic data structures course.

**Animation: Bloom filter false positive rate vs bits per key**
1. False positive rate in percent for a standard Bloom filter with the best number of hash functions (k = 1, 3, 7, 11). Each extra 4.8 or so bits per key buys roughly 10x fewer false positives.

> **key:** An SSTable point read is: footer and index once at open, then filter, index search, one data block, restart-point search, a short scan. Keeping filters and indexes in memory is what makes "one block per file" true, and that memory is part of the LSM's bill.

**Quiz:** A data block uses the default restart interval of 16. After the binary search over restart points picks a starting point, at most how many entries does a Get decode in that block?
A. 1, because the restart key is the answer
B. 16, the entries from that restart point up to the next one
C. Every entry in the block
D. About log2 of the number of entries

*Answer:* B. 16, the entries from that restart point up to the next one. The binary search finds the last restart point whose key is not larger than the target. The target, if present, lies between it and the next restart point, so the scan decodes at most one interval: 16 entries. A smaller interval shortens the scan but stores more full keys.

**Quiz:** A 1 TiB RocksDB database with 256 MB files and typical index and filter sizes sets `cache_index_and_filter_blocks` with a 1 GB block cache. Point-read latency gets worse. What is the most likely cause?
A. Filters stop working once they are stored in the block cache
B. The block cache keeps blocks compressed, so every hit pays for decompression
C. The footer must be re-read for every Get
D. About 22 GiB of index and filter blocks now compete with data blocks for 1 GB of cache and are re-read from disk on misses; partitioning or more cache would help

*Answer:* D. About 22 GiB of index and filter blocks now compete with data blocks for 1 GB of cache and are re-read from disk on misses; partitioning or more cache would help. Moving index and filter blocks into a cache far smaller than their total turns them into frequent misses, each a multi-megabyte read before the data block. The partitioned index wiki describes exactly this and the fix: partitions loaded on demand, with only the small top-level index pinned.

## Lesson 6: Compaction: merging sorted runs and organizing levels

A **sorted run** is a set of entries sorted by key with at most one entry per key, stored as one or more files. Every flushed SSTable is a sorted run. **Compaction** takes several sorted runs, merges them into one, and deletes the inputs. While merging it keeps only the newest version of each key (plus any older version that a still-open snapshot can see), which is what reclaims space from overwrites and deletes.

Because the inputs are already sorted, the merge is a single streaming pass, the same as the merge step of merge sort. The engine reads and writes whole files sequentially.

**Animation: Compacting SST-2 (newer) with SST-1 (older)**
1. Inputs: newer = [2:b, 3:b, 5:del, 8:b], older = [1:a, 3:a, 5:a, 7:a, 9:a]. Both are sorted, so one forward pass over each is enough, like the merge step of merge sort.
2. Key 1 exists only in the older run, so it is copied as is.
3. Key 2 is smaller than older's 3, so it comes from the newer run.
4. Key 3 is in both runs. The newer version wins and the older 3:a is skipped: this is how overwritten values finally disappear.
5. Key 5: the tombstone shadows 5:a. Because this output is the bottommost level, no older 5 can exist anywhere below, so the tombstone is dropped too. Both entries vanish.
6. Keys 7 and 8 interleave from the two runs.
7. Key 9 finishes the older run. Result: 6 live entries from 9 inputs, one sorted run with exactly one version per key.

> **warn:** A tombstone can only be dropped when no older version of the key can exist below the output. LevelDB states the rule directly: deletion markers are dropped only if no higher-numbered level has a file whose range overlaps the key. Drop it too early and the old value comes back to life.

**Leveled compaction** (LevelDB, and RocksDB's default) organizes runs into levels:

- **L0** holds flushed files, which may overlap each other. When L0 reaches `level0_file_num_compaction_trigger` files (4 by default in both LevelDB and RocksDB), they are merged into L1.
- **L1 and below** are each a single sorted run, range-partitioned into files (RocksDB `target_file_size_base` is 64 MB by default).
- Each level has a size target about 10x the previous one (`max_bytes_for_level_multiplier` = 10). When a level is over target, one of its files is merged with the overlapping files of the next level.

**Animation: Leveled compaction picks one file and its overlaps**
1. Below L0, each level is one sorted run split into files with non-overlapping key ranges. A Get needs at most one file per level: binary search on file boundaries, then inside the file.
2. L1 is over its size target. Compaction picks one L1 file, here keys 40 to 59.
3. It also takes every L2 file whose range overlaps 40 to 59: three here. Simplified: LevelDB's notes give about 12 as the worst case, 10 because the next level is 10x larger plus 2 at the edges, where L1 and L2 boundaries do not line up.
4. Merge the 4 inputs (the same merge as before) and write new L2 files covering 38 to 67, then delete the inputs. The rest of the tree is untouched, so other compactions can run in parallel.

Since RocksDB 8.4 the default is `level_compaction_dynamic_level_bytes` = true: the last level's target is its actual size and each level above is 10x smaller. Levels whose target would be too small stay empty, and L0 compactions skip straight to the first level with a valid target.

Why do it this way? It keeps **space amplification** low: bytes on disk divided by bytes of live data. If the last level holds the live data and each level above is 10x smaller, the upper levels add at most one tenth plus one hundredth and so on of the last level. So even if every upper-level byte were a stale duplicate, the disk would hold only about 1.11 times the live data.

**Animation: RocksDB level targets for a 276 GB database (GB)**
1. RocksDB's documented example: max_bytes_for_level_base 1 GB, multiplier 10, last level holding 276 GB. Targets are set from the last level upward, each 10x smaller; L1 and L2 fall below the minimum and stay empty.
2. About 90% of the data sits in the last level and 9% in the one above. Even if every upper-level byte were a stale duplicate, space amplification would be about 1.11 (simplified: L0 adds a little).

**Predict:** Leveled compaction keeps each level as one sorted run. A byte that arrives in L1 will later be merged into L2, which is 10x larger. How many bytes of L2 are rewritten alongside it, in the worst case?

*Answer:* About **10**. To insert a slice of L1 into L2, the compaction must rewrite the overlapping slice of L2, which holds about 10x as much data for the same key range. That repeats at every level, so leveled compaction's write amplification is roughly the size ratio times the number of levels. Lesson 8 counts it exactly.

> **key:** Compaction converts a growing pile of overlapping files into a few large sorted runs. It is what keeps LSM reads and space bounded, and it is paid for with extra writes: every byte is rewritten each time it moves down a level.

**Quiz:** A compaction merges L1 into L2 and finds a tombstone for key 42. L3 has a file covering keys 30 to 60. What must the compaction do with the tombstone?
A. Drop it, since the newer data has already been merged
B. Keep it in the output, because an older version of 42 may still exist in L3
C. Delete the L3 file covering key 42
D. Convert it into a regular value with an empty string

*Answer:* B. Keep it in the output, because an older version of 42 may still exist in L3. L3 is older data. If the tombstone were dropped, a later Get(42) would miss in L1 and L2, reach L3 and return the old, deleted value. The marker must travel down until no lower level can hold the key.

**Quiz:** Why does L0 behave differently from L1 and below in leveled compaction?
A. L0 files are compressed and others are not
B. L0 lives in memory
C. L0 files are direct memtable flushes, so their key ranges overlap and a read must check each one
D. L0 is always larger than L1

*Answer:* C. L0 files are direct memtable flushes, so their key ranges overlap and a read must check each one. Each flush writes whatever keys the memtable held, typically spanning the whole key space. So L0 files overlap, a Get checks every L0 file, and an L0 to L1 compaction usually takes all L0 files. Below L0, files in a level never overlap.

## Lesson 7: Deletes and large values: range tombstones and key-value separation

A **queue** stored in an LSM-tree is common enough that RocksDB's wiki has [a page on it](https://github.com/facebook/rocksdb/wiki/Implement-Queue-Service-Using-RocksDB). Keys are `<queue_id, sequence_id>`; producers add items with ever higher sequence ids, and consumers delete from the smallest. Every delete is a tombstone (lesson 4), and a tombstone leaves only when compaction carries it to a level with nothing older below (usually the bottom level, lesson 6). Until then it sits exactly where the consumer looks next: at the front of the queue.

The wiki names the two iterator calls that get slow (`Seek` positions an iterator at the first key at or after a target, `Next` steps to the following key): `Seek(<queue_id, 0>)`, and `Next()` past a queue's last item. Both must step over every tombstone before reaching a live key or the queue's end.

Worked cost, simplified: 1 million tombstones for 16-byte user keys, each with the 8-byte trailer every key carries (a sequence number, defined below, plus a type), are about 24 MB of entries, roughly 5,900 data blocks of 4 KiB (ignoring prefix compression), read and decoded to return one item. The wiki's fixes: remember each queue's first live sequence id and seek straight to it; set `iterate_upper_bound` so a scan stops at the queue's end; and use `CompactOnDeletionCollector`, which prioritizes key ranges with more deletes when scheduling compactions.

**Animation: A queue's front fills with tombstones**
1. Queue q1 after a consumer took items 1 to 4. Each take wrote a tombstone into a newer run; the original items still sit in an older run below. Cells show sequence id and value.
2. Seek(<q1, 0>) merges both runs and must skip every tombstone, and the value it hides, before reaching item 5, the first live one. Here that is 4 skips; a backlog can make it millions.
3. Fix 1: remember the first live sequence id and seek to <q1, 5> directly. Fix 2: iterate_upper_bound stops a scan at the queue's end instead of wading on through deleted keys.
4. Only a compaction into the bottommost level, merging each tombstone with the value it hides, can drop both. Until it runs, the tombstones cost space and scan time.

Deleting a range one key at a time is a scan plus one tombstone per key, and it is not atomic. RocksDB's `DeleteRange(start, end)` instead writes a single **range tombstone** covering `[start, end)`. It gets a sequence number (RocksDB stamps every write with an increasing sequence number, and a higher one means newer) like any write and travels through flush and compaction like point data, but it is kept in a separate range deletion meta block of each SST, not inline with point keys. Because user ranges can overlap, readers first split them into non-overlapping fragments, which can then be binary searched.

A read treats a key as deleted when a range tombstone covering it has a higher sequence number than the key's newest version. Like a point tombstone, a range tombstone can go only when no older data it covers can remain below, which in practice means a compaction into the bottommost level.

**Animation: One range tombstone hides a span of keys**
1. Six puts; each version is tagged with its sequence number (k3@3 is key k3 written at sequence 3).
2. DeleteRange(k2, k5) gets sequence 7 and is stored as one entry: begin key k2, end key k5, sequence 7. It covers k2, k3 and k4; k5 is outside because the end is exclusive.
3. Get(k3): the newest point version is k3@3, but a covering range tombstone has sequence 7, which is newer. Answer: not found. Get(k5) is not covered, so it returns k5@5.
4. Put(k3) again at sequence 8. Now the point version is newer than the tombstone (8 above 7), so Get(k3) returns it. Ordering by sequence number, not by position, decides.

Two more tools for deletes.

- `SingleDelete` removes a key that was written exactly once since its last `SingleDelete`. Its marker vanishes together with the value as soon as the two meet in a compaction, instead of travelling to the bottom level. If the key was overwritten, the result is undefined, and mixing it with `Delete` or `Merge` (RocksDB's operation that records an update, such as an increment, to be combined with the existing value later) on the same key is not allowed.
- A **compaction filter** is a callback that compaction (not flush) calls on each key's newest version. It can keep the entry, drop it or change its value, which is how applications implement TTLs (time to live: entries that expire after a set age) and custom garbage collection without issuing deletes at all.

**Quiz:** A service runs Put(k, v1), then Put(k, v2), then SingleDelete(k). What does RocksDB's documentation say about the result?
A. k is deleted, exactly as with Delete
B. The call fails immediately with an error status
C. The result is undefined: SingleDelete requires a single Put since the last delete, so an older version may come back
D. Both versions are removed at the next flush

*Answer:* C. The result is undefined: SingleDelete requires a single Put since the last delete, so an older version may come back. SingleDelete's marker is dropped as soon as it meets one value in a compaction. With two versions it can cancel v2 and leave v1 alive below, so the wiki calls the outcome undefined. Use Delete whenever a key may have been overwritten.

Now the values. Every compaction rewrites whole entries, keys and values alike. WiscKey (Lu, Pillai, Arpaci-Dusseau and Arpaci-Dusseau, FAST 2016) measured LevelDB loading 16-byte keys with 1 KB values: write amplification 3.1 for a 1 GB database and 14 for 100 GB.

Their observation: compaction only needs to sort keys. So WiscKey writes each value once, appended to a **value log** (vLog), and puts only the key and the value's address, `<vLog-offset, value-size>`, into the LSM-tree. With 16-byte keys and 1 KB values, a 100 GB dataset needs an LSM-tree of only about 2 GB, small enough to cache, so a lookup costs about one random read for the value.

$$
W_{\text{sep}} = \frac{W_{\text{lsm}}\,(k + a) + v}{k + v} = \frac{33 \times (16 + 12) + 1024}{16 + 1024} \approx 1.87
$$
*k is the key size, a the 12-byte address, v a 1 KiB value. If compaction rewrites each LSM byte 33 times (RocksDB's leveled example, counted in lesson 8), separation cuts write amplification from 33 to about 1.87, before value-log garbage collection.*

**Animation: Write amplification with and without key-value separation**
1. 16-byte keys, 1 KiB values, LSM factor 33: keeping values in the tree rewrites them 33 times; logging them once and compacting only key plus address gives about 1.87.
2. WiscKey's own example uses an LSM factor of 10: (10 x 16 + 1024) / (16 + 1024) = 1.14. Both figures leave out garbage collection, the next cost.

The price is garbage collection. An overwrite or delete changes only the LSM-tree, so the old value stays in the vLog as garbage. WiscKey keeps valid values between a **tail** and a **head**: new values are appended at the head; the collector reads a chunk at the tail, looks each key up in the LSM-tree to see which values are still current, appends those at the head, fsyncs the vLog, records the new addresses and the new tail in the LSM-tree, and only then frees the chunk.

Reads pay too: a Get needs a second read for the value, and a range scan becomes random reads into the log, which WiscKey hides by prefetching values in parallel to use the SSD's internal parallelism.

**Animation: WiscKey's value log: append at the head, collect at the tail**
1. Three puts appended to the vLog; the LSM-tree holds only each key with its value's offset and size. Valid data lies between tail and head.
2. Put k1:b appends a new value at the head and repoints k1 in the LSM-tree; k1:a is now garbage. Delete k2 touches only the LSM-tree, so k2:a is garbage too.
3. GC reads a chunk at the tail (slots 0 to 2) and checks each key in the LSM-tree: k1:a and k2:a are stale, k3:a is still current, so k3:a is appended at the head.
4. After an fsync of the vLog, the new address of k3 and the new tail are written into the LSM-tree; then slots 0 to 2 are freed. GC copied one live value to reclaim three slots.

RocksDB's production form is **BlobDB**, integrated into the normal DB API. With `enable_blob_files` set, values of at least `min_blob_size` bytes are written to blob files during flush and compaction, and the SST keeps a small reference; smaller values stay in the tree as usual. Garbage collection runs inside compaction: with `enable_blob_garbage_collection`, live blobs found in the oldest `blob_garbage_collection_age_cutoff` fraction of blob files (25% by default) are relocated as compaction passes them, trading write amplification for space.

The wiki recommends leveled compaction with BlobDB: with separation, leveled already gives very low write amplification and good reads, so universal compaction (RocksDB's tiered policy, next lesson, which accepts slower reads for fewer writes) buys nothing. Blobs are cached at lower priority than data blocks, and unreferenced blobs add space amplification until they are collected.

```
// RocksDB column family options for key-value separation.
// Option names and defaults from the BlobDB wiki and advanced_options.h.
// Example settings; tune them for your workload.
rocksdb::Options options;
options.compaction_style = rocksdb::kCompactionStyleLevel;  // wiki: use leveled
options.enable_blob_files = true;          // default false
options.min_blob_size = 1024;              // default 0: every value is separated
options.blob_file_size = 256 << 20;        // space is reclaimed per blob file
options.enable_blob_garbage_collection = true;      // default false
options.blob_garbage_collection_age_cutoff = 0.25;  // default 0.25
```
*A configuration sketch, not a measured setup: the values for min_blob_size and blob_file_size are examples to tune, not recommendations.*

> **warn:** Misconception: "key-value separation removes write amplification." It moves it. Compaction stops copying values, but garbage collection copies live values out of old log segments, and space amplification rises until it does. It is aimed at large values (the BlobDB wiki calls BlobDB RocksDB for large-value use cases); values below `min_blob_size` stay in the tree.

> **key:** Deletes and big values are where a plain LSM hurts: tombstones linger until they reach the bottom, and values are recopied at every level. Range tombstones, SingleDelete, compaction filters and key-value separation each attack one of those costs, and each comes with a catch.

**Quiz:** A workload stores 16-byte keys with 4 KiB values, overwrites each key about once a day, and is limited by SSD write bandwidth. Which change most directly cuts bytes written per user byte?
A. Turn on BlobDB with a min_blob_size below 4 KiB and keep leveled compaction
B. Raise Bloom filter bits per key from 10 to 16
C. Replace Delete with SingleDelete everywhere
D. Lower block_restart_interval to 1

*Answer:* A. Turn on BlobDB with a min_blob_size below 4 KiB and keep leveled compaction. With values 256x larger than keys, compaction bytes are almost all values. Separating them means each value is written once to a blob file (plus GC relocation), while compaction rewrites only keys and references. Bloom bits and restart intervals affect reads and block size; this workload overwrites keys, so SingleDelete would even be unsafe.

## Lesson 8: Leveled vs tiered compaction: counting write, read and space cost

Three ratios describe every storage engine (definitions from the RocksDB tuning guide):

- **Write amplification**: bytes written to storage divided by bytes written by the user.
- **Read amplification**: disk reads per query.
- **Space amplification**: bytes on disk divided by bytes of live data.

RocksDB's guide works an example with leveled compaction: L1 = 512 MB, multiplier 10, 500 GB of data, so levels of 0.5 GB, 5 GB, 51 GB, 512 GB. Every byte is written to L0 (1), compacted into L1 (2: an L0 to L1 compaction includes every L1 file, and the guide sizes L1 like L0, so each byte arriving rewrites about one byte of L1 alongside itself), then into each of three lower levels alongside 10x more data (10 each).

$$
W_{\text{leveled}} \approx 1 + 2 + 10 + 10 + 10 = 33 \qquad S = \frac{0.5 + 0.5 + 5 + 51 + 512}{500} = 1.14
$$
*RocksDB tuning guide's 500 GB leveled example. Write: 1 for the L0 write, 2 for L0 to L1, 10 for each lower level, 33 in all. Space: every level's size (L0 about 0.5 GB) over 500 GB of live data, 1.14. The RocksDB compaction wiki calls the per-level 10 a worst case.*

**Tiered compaction** (Apache Cassandra, a distributed database built on an LSM-tree, calls it size-tiered; RocksDB calls its version **universal**) makes the opposite trade. Instead of merging a small run into a big one immediately, it waits until several runs of similar size exist and merges them together. A byte is rewritten about once per level instead of about T times (T is the size ratio between levels, 10 in the leveled example), but more runs sit side by side, and reads must check them all. RocksDB's universal compaction also has an option named `size_ratio`, but it is not T: it is a percentage of slack in the rule for picking which runs to merge, and the example below sets it to 0, meaning no slack.

**Animation: Tiered (RocksDB universal) compaction, run sizes**
1. Every flush adds a run of size 1 at the front. With a trigger of 5 runs, the 5th flush starts a compaction. Simplified as in the RocksDB wiki: only the size-ratio rule, size_ratio = 0.
2. Starting from the newest, add the next run while it is no larger than the total so far: 1 against 1, then 2, 3 and 4 all qualify. Result: one run of 5. Bytes written so far: 5 flushed + 5 compacted = 10.
3. Four more flushes give 1 1 1 1 5. The four 1s merge, but 5 is larger than 4, so the old run is left alone: 4 5. Total written after 9 flushes: 18. Merging similar-sized runs means old data is not rewritten every time.
4. The pattern continues: 1 1 1 4 5 becomes 3 4 5 (flush 12), then 1 1 3 4 5 becomes 2 3 4 5 (flush 14). Runs accumulate, so a read may have to check 5 or 6 of them.
5. Flush 16 gives 1 1 2 3 4 5, and every run qualifies (2 against 2, 3 against 4, 4 against 7, 5 against 11): a major compaction, merging all 6 runs into one run of 16. While it runs, inputs and output coexist: about 2x the space, briefly.
6. After the major compaction: one run of 16. Total bytes written for 16 units of user data: 46, a write amplification of 2.875 on this tiny tree. It grows slowly (about 1 per level) as data grows.

A simple model makes the trade explicit. Let $T$ be the size ratio between levels and $R$ the data size divided by the memtable size. In this model the first level holds about one memtable's worth and each level is $T$ times larger than the one above, so $L$ levels hold the memtable size times $T$ to the power $L$. Setting that equal to the data size gives $T$ to the power $L$ equals $R$, so there are about $L = \log_T R$ levels, the logarithm base $T$ of $R$. Why tiering keeps at most $T - 1$ runs per level: a level collects runs of equal size from the level above, and when the $T$-th arrives all $T$ merge into one run of the next level, so at most $T - 1$ ever wait. In summary:

$$
W_{\text{lev}} \le T \cdot L, \quad W_{\text{tier}} \approx L, \quad \text{runs}_{\text{lev}} = L, \quad \text{runs}_{\text{tier}} \le (T-1) \cdot L
$$
*In words: leveled write amplification is at most T times L and tiered about L; a leveled lookup checks L runs, a tiered one up to T minus 1 runs per level. Upper-bound model following the RocksDB wiki taxonomy.*

**Animation: Size ratio T: write cost vs runs to check (model)**
1. R = 7812 is 500 GB of data over 64 MB memtables, giving 3.9 levels at T = 10. Leveled pays up to about T per level: 38.9. Tiered pays about 1 per level: 3.9. Simplified upper-bound model.
2. Leveled keeps one run per level, so a lookup checks about 3.9 runs (the same value as the tiered write curve). Tiered keeps up to T minus 1 runs per level: about 35 runs to check at T = 10.
3. Raising T shrinks the number of levels, which helps tiered writes but makes leveled writes worse: each level now rewrites more. The gap is 2x at T = 2 and 20x at T = 20.
4. A 13x larger dataset (R = 100,000) adds only about 1 level at T = 10, because levels grow geometrically. Costs scale with log of data size.

More runs would be fatal for point lookups without the per-file Bloom filters from lesson 5. Each run's filter answers "definitely not here" for most missing keys; at 10 bits per key a false positive, one wasted file read, happens about 0.82% of the time. A missing-key lookup therefore wastes about (number of runs) x 0.0082 reads, which is why even layouts with many runs serve point lookups well, as long as the filters stay in memory.

**Animation: Expected wasted file reads for a missing key**
1. Expected wasted file reads for a lookup of a missing key across 8 runs (4 L0 files + 4 levels): 3.15, 0.73, 0.066, 0.004. Without filters it would be 8 reads.
2. The same filters on the tiered tree from the plot, about 35 runs at T = 10: 13.8, 3.2, 0.29 and 0.016 expected wasted reads. Filters are what make many runs affordable for point reads.

> **warn:** Bloom filters only help point lookups. A range scan must open every run that overlaps the range and merge them, so the RocksDB guide counts scan read amplification as (L0 files) + (non-empty levels). Tiered layouts with many runs pay most for scans.

> **key:** Leveled: low space and read amplification, high write amplification. Tiered: low write amplification, more runs to read and up to about 2x temporary space during a full merge, plus more stale copies at rest. The size ratio T slides each policy along its curve.

**Quiz:** An ingest-heavy logging pipeline is limited by SSD write bandwidth and rarely reads old data. Which change most directly raises its sustainable write rate?
A. Switch from leveled to tiered (universal) compaction
B. Raise Bloom filter bits per key from 10 to 16
C. Lower the size ratio from 10 to 4 with leveled compaction
D. Use smaller memtables so flushes happen more often

*Answer:* A. Switch from leveled to tiered (universal) compaction. If compaction writes are the bottleneck, cutting write amplification from tens to a few multiplies the user write rate the disk can sustain. Bloom bits affect reads. In the model, lowering T for leveled only trims write cost slightly (38.9 to 25.9) while adding levels. Smaller memtables create more, smaller runs and more work.

**Quiz:** A database uses 10 bits per key Bloom filters and has 8 sorted runs. A lookup for a key that exists only in the last run is issued. About how many file reads does it take, assuming filters and indexes are cached?
A. 8
B. 1.06
C. 0.07
D. 2

*Answer:* B. 1.06. The true hit costs 1 read. The 7 other runs each pass a false positive with about 0.82% probability: 7 x 0.0082 = 0.057 extra reads. Total about 1.06. 8 is the no-filter case; 0.07 is the expected cost for a missing key.

## Lesson 9: Between the extremes: Monkey, lazy leveling and B-epsilon trees

Lesson 8 modeled two endpoints, leveled and tiered, and lesson 10 will say that no engine minimizes read, write and space cost at once. Between the endpoints lies a design space, and three published ideas show how to move through it: spend filter memory where it saves the most I/O (Monkey), merge eagerly only where merging pays (lazy leveling), and give a B-tree an LSM's batching (the B-epsilon tree).

Start with filters. A lookup for a missing key probes each level's filter and pays one read per false positive, so its expected wasted reads are the **sum** of the levels' false positive rates. Dayan, Athanassoulis and Idreos call this the zero-result lookup cost; the paper writes it $R$, but this course writes $Z$, because $R$ already names lesson 8's data-to-memtable ratio, which this lesson's plot reuses.

Giving every level 10 bits per key gives every level the same rate. But the last level holds about 90% of the keys, and therefore about 90% of the filter memory, while a false positive costs one read whatever level it happens at. **Monkey** solves for the allocation that minimizes the sum for a fixed memory budget. The answer: make each level's false positive rate proportional to its size, so the rate falls by a factor of $T$ at each smaller level.

$$
p \approx e^{-b\,(\ln 2)^2} \approx 0.6185^{\,b}, \qquad Z = \sum_{i=1}^{L} p_i, \qquad \text{Monkey: } p_i = \frac{p_L}{T^{\,L-i}}
$$
*p is the false positive rate at b bits per key with the best number of hashes (the same rule as lesson 5); Z sums the levels for a leveled tree. Monkey keeps the total bits fixed and makes each level's rate T times smaller than the next larger level's.*

**Animation: Filter bits and false positives per level (T = 10)**
1. Bits per key, uniform allocation: 10 everywhere. Levels hold 1, 10, 100 and 1,000 units of keys, so L4's filter alone uses about 90% of the memory.
2. Bits per key under Monkey with the same total memory (computed by script): 23.8, 19.1, 14.3 and 9.5. The small levels get many more bits; L4 gives up only half a bit per key to pay for them.
3. False positive rate in percent, uniform: 0.82% at every level, summing to 3.28% (0.0328 wasted reads per missing-key lookup).
4. Under Monkey: 0.001%, 0.011%, 0.106% and 1.06%. L4's rate rose a little, the others collapsed, and the sum fell to 1.17%: 2.8x fewer wasted reads for the same memory.

Because Monkey's rates form a geometric series, their sum approaches a constant as levels are added, and the paper shows this removes a factor of $L$ from the worst-case lookup cost. The same reasoning says filters on the largest levels are the first to drop when memory is tight: with a high enough target $Z$, Monkey's equations give the deepest levels a rate of 1, meaning no filter.

Dostoevsky (Dayan and Idreos, SIGMOD 2018) asks the same question about merging. Point lookups (with Monkey's filters), long range scans and space amplification are all dominated by the **largest** level, yet leveling merges just as eagerly at every smaller level. **Lazy leveling** keeps leveling only at the largest level and tiering everywhere else: up to $T - 1$ runs at each smaller level, a single run at the last.

An entry then takes part in $O(1)$ merges at each of the first $L - 1$ levels and $O(T)$ at the last, $O(L + T)$ in all instead of leveling's $O(L \cdot T)$, while point lookups, long range scans and space amplification keep leveling's bounds. The price is short range scans (scans that return only a few entries, so they cost about one block per run, while long scans are dominated by the largest level), which must open every run. The paper's Fluid LSM-tree generalizes this with separate run limits for the largest level and for the rest.

**Animation: Lazy leveling on lesson 8's model**
1. Write cost in lesson 8's model (R = 7812, 3.9 levels at T = 10): one rewrite per upper level plus up to T at the last gives 12.9 for lazy leveling, between tiered's 3.9 and leveled's 38.9.
2. Runs to probe: lazy leveling keeps up to 9 runs at each of the 2.9 upper levels plus 1 at the last, about 27 at T = 10, against about 35 for tiered. With Monkey's filters most probes are nearly free.
3. At T = 2 real leveling and tiering behave the same, as Dostoevsky notes: each level merges when its second run arrives. This bound model still charges leveled a full T per level, so its curve sits 2x higher there. Raising T spreads the policies apart.

Production engines already sit between the poles. RocksDB's compaction wiki points out that its "leveled" compaction is really **tiered+leveled**: L0 holds several overlapping runs, each flush adds one without rewriting the others, and only L1 and below are leveled. Its universal compaction is tiered. Lesson 10 shows how a design-space study splits every compaction policy into independent choices.

The same idea works from the B-tree side. A **B-epsilon tree** (proposed by Brodal and Fagerberg; explained for practitioners by Bender et al. in ;login: 2015) gives every internal node a **buffer** of pending messages next to its pivots. An insert, or a delete written as a tombstone message, goes into the root's buffer. When a buffer fills, a batch of messages is flushed to the child with the most pending messages, and eventually each message reaches its leaf and is applied. A query walks root to leaf as in a B-tree, checking each buffer on the way for a newer message.

The parameter $\varepsilon$, between 0 and 1, splits each node of size $B$ into about $B^{\varepsilon}$ pivots and $B - B^{\varepsilon}$ of buffer. At $\varepsilon = 1$ it is a plain B-tree.

**Animation: B-epsilon tree: messages ride down in batches**
1. An insert does not go to its leaf. It becomes a message in the root's buffer, written with the root, which is usually cached.
2. The root's buffer fills. Most pending messages are addressed to keys under child B.
3. Flush: the batch for B moves down in one write of B. Bender et al. require each flush to move enough messages to pay for rewriting parent and child, at least about B to the power 1 minus epsilon.
4. When B's buffer fills, its messages go on to the leaves and are applied there: an insert adds the item, a tombstone removes the item and itself.
5. A query for k reads the root-to-leaf path as in a B-tree and checks each buffer: a newer message for k (say a tombstone in B's buffer) wins over the leaf's value.

$$
\text{insert: } O\!\left(\frac{\log_B N}{\varepsilon\, B^{1-\varepsilon}}\right), \qquad \text{query: } O\!\left(\frac{\log_B N}{\varepsilon}\right), \qquad \frac{\text{B-tree insert}}{\text{B}^{\varepsilon}\text{-tree insert}} = \varepsilon\, B^{1-\varepsilon} = 16
$$
*I/O costs from Bender et al.'s Table 1, items of unit size, nodes of B items. With epsilon 1/2 a query costs at most twice a B-tree's I/Os, while at B = 1024 inserts get 16x cheaper, more as nodes grow.*

Worked with lesson 1's 1 billion keys and nodes of $B = 1024$ items at $\varepsilon = 1/2$: the fanout is $B^{1/2} = 32$, so the tree has $\log_{32} 10^9 \approx 6$ levels instead of a B-tree's 3. Each flush moves at least $B^{1/2} = 32$ messages, so a message's share of node writes is at most 1/32 per level: about $6/32 \approx 0.19$ node writes per insert, against at least one leaf write per random insert in a B-tree. (Simplified: it ignores caching and assumes every flush moves exactly 32 messages.) The article reports that TokuDB (a MySQL storage engine, since discontinued) and BetrFS (a research file system) use nodes of about 4 MB with fanout 4 to 16, so every flush moves at least 256 KB.

Athanassoulis et al. gave the pattern a name, the [RUM conjecture](https://openproceedings.org/2016/conf/edbt/paper-12.pdf): an access method that sets an upper bound on two of read overhead, update overhead and memory (or space) overhead must give up the third. Mark Callaghan's small-datum posts state the same thing for engines as [read, write and space amplification: pick 2](https://smalldatum.blogspot.com/2015/11/read-write-space-amplification-pick-2_23.html). Monkey, lazy leveling and B-epsilon trees do not escape it; they find better points along the boundary.

> **key:** B-trees and LSM-trees are endpoints of one design space. Filter memory per level, merge policy per level and buffered inner nodes are dials that move cost between reads, writes, memory and space. Choose the dial settings for the workload, not just the product.

**Quiz:** A leveled LSM with 4 levels (T = 10) has a fixed filter budget of 10 bits per key on average. Which reallocation lowers the expected wasted reads for missing keys the most?
A. Give every level exactly 10 bits per key
B. Give the largest level more bits, since it holds most keys
C. Remove the filter from the smallest level, since it holds the fewest keys
D. Take a little from the largest level and give many more bits per key to the smaller levels

*Answer:* D. Take a little from the largest level and give many more bits per key to the smaller levels. Every false positive costs one read whatever its level, but bits are cheap on small levels: L4 gives up about half a bit per key, which pays for 4 to 14 extra bits per key on the three smaller levels. Monkey's optimum sets rates proportional to level size, cutting the sum from 0.0328 to 0.0117 here.

**Quiz:** Compared with leveling at the same size ratio, which cost does lazy leveling make worse?
A. Point lookups for missing keys, even with Monkey's filters
B. Short range scans, which must open every run, including the extra runs at the smaller levels
C. Space amplification, because the largest level holds stale data
D. Write amplification at the largest level

*Answer:* B. Short range scans, which must open every run, including the extra runs at the smaller levels. Dostoevsky shows that lazy leveling keeps leveling's bounds for point lookups, long scans and space, and improves update cost. A short scan reads about one block per run whatever the run's size, so the up to T - 1 runs per smaller level make it more expensive.

## Lesson 10: Choosing an engine: tradeoffs, write stalls and failure modes

Lesson by lesson we have three designs with different costs. A useful way to compare them is to put them on the same workload with the same assumptions: 1 billion keys, 100-byte rows, 8 KiB B+tree pages with the top levels cached, a leveled LSM with write amplification 33, and Bloom filters at 10 bits per key.

**Animation: B+tree vs leveled LSM under this course's models**
1. Bytes written per random 100-byte update: a full 8 KiB page plus a 100-byte WAL record (8292), versus 33x write amplification plus the WAL record (3400). Both simplified.
2. Disk reads for a key that exists, with upper B+tree levels and all Bloom filters cached: 1 for the B+tree, about 1.06 for the LSM with 8 runs at 10 bits per key.
3. Disk reads for a missing key: the B+tree must read the leaf to learn the key is absent (1). LSM Bloom filters usually say no without any I/O: about 0.066 expected reads.
4. Sorted structures a range scan must merge: one B+tree versus 4 L0 files plus 4 levels = 8 runs. Scans are where LSM read amplification shows most.

Memory is part of the bill. The B+tree example needed about 33 MB to cache its inner levels. Bloom filters at 10 bits per key for 1 billion keys need $10^9 \times 10 / 8$ bytes = **1.25 GB**, plus SSTable index blocks (lesson 5: at the wiki's typical sizes about a tenth as large as the filters). The RocksDB Bloom filter docs note that filters commonly use about 10% of system RAM. An LSM that cannot keep its filters cached loses most of its point-read advantage.

The biggest operational risk of an LSM-tree is **compaction debt**. Flushes are cheap and fast; compaction is the deferred bill. If compaction cannot keep up, L0 files pile up, every read checks more of them, and RocksDB eventually protects itself by slowing and then stopping writes.

The next figure uses a simple model. Each flush adds one 64 MB L0 file, and draining one L0 file into L1 costs about 128 MB of compaction writes (the 2 from lesson 8: it rewrites about as much L1 data as it brings). At 16 MB/s of writes, files arrive at $16 / 64 = 0.25$ per second; 24 MB/s of compaction drains $24 / 128 = 0.1875$ per second. The difference, 0.0625 files per second, is the debt growing: going from the 4-file trigger to 20 files takes $16 / 0.0625 = 256$ seconds.

**Animation: When compaction falls behind: L0 files over time**
1. Model: each flush adds a 64 MB L0 file; draining one costs about 128 MB of compaction writes (L0 to L1 has write amp about 2). At 16 MB/s in and 24 MB/s of compaction, L0 grows 0.0625 files/s.
2. L0 hits RocksDB's default level0_slowdown_writes_trigger (20) at 256 s, and writes are throttled. At 36 files (level0_stop_writes_trigger) writes stop entirely, at 512 s.
3. Double the write rate to 32 MB/s: the slowdown arrives at 51 s and the stop at 102 s. Ingest bursts are absorbed only as long as compaction debt stays bounded.
4. Give compaction 40 MB/s and it keeps up: L0 stays at the 4-file trigger. Simplified: real engines also need bandwidth for deeper levels, and reads compete for the same disk.

The L0 file count is only one of three stall conditions in RocksDB's write stall wiki:

- **Too many memtables**: when the memtables waiting to flush reach `max_write_buffer_number` (default 2), writes stop until a flush finishes; if more than 3 are allowed, writes slow down one memtable earlier.
- **Too many L0 files**: `level0_slowdown_writes_trigger` (20) slows writes and `level0_stop_writes_trigger` (36) stops them, as in the plot.
- **Too many pending compaction bytes**: when the estimate of bytes compaction still owes reaches `soft_pending_compaction_bytes_limit` (64 GB) writes slow down, and at `hard_pending_compaction_bytes_limit` (256 GB) they stop.

A slowdown cuts the write rate to `delayed_write_rate`. The triggers are per column family but the stall applies to the whole database, so one column family can stall every write.

The levers, from the same wiki and RocksDB's options header: more background threads for flushes and compactions (`max_background_jobs`, default 2); bigger memtables, which cut write amplification; **subcompactions** (`max_subcompactions`, default 1, meaning none), which split one compaction across threads, notably L0 to L1, which otherwise cannot run in parallel with another; and a **rate limiter** that caps flush and compaction write bandwidth so background I/O does not starve reads.

Two neighbours change the budget. Inside the SSD, garbage collection multiplies the LSM's write amplification again (covered in the separate NVMe SSD internals course). And running an LSM on object storage changes what flushes and compactions cost (covered in the later object storage databases course, which builds on this one).

**Quiz:** RocksDB's LOG says "Stopping writes because we have 2 immutable memtables (waiting for flush), max_write_buffer_number is set to 2". L0 holds 3 files and pending compaction bytes are low. Which change addresses this stall?
A. Raise level0_stop_writes_trigger from 36 to 100
B. Raise hard_pending_compaction_bytes_limit
C. Give flushes more threads (max_background_jobs) or allow more memtables (max_write_buffer_number)
D. Switch to universal compaction

*Answer:* C. Give flushes more threads (max_background_jobs) or allow more memtables (max_write_buffer_number). This is the memtable stall: flushes are not keeping up, while L0 and pending compaction bytes are fine, so their triggers are irrelevant. The wiki's remedies for flush-bound stalls are more background jobs for flushing and a higher max_write_buffer_number.

> **warn:** Misconception: "LSM-trees have no write amplification because they only write sequentially." They write sequentially, but every byte is rewritten as it moves down levels: about 33x in RocksDB's leveled example. The win is in I/O pattern and batching, not in writing less, and on some workloads a B+tree writes fewer bytes.

How the choice usually falls out:

- **Read-mostly, range-heavy, latency-sensitive** (classic OLTP indexes: online transaction processing, many small reads and writes of individual rows, such as orders and payments): B+tree. One copy per key (in pages about two-thirds full), one sorted structure to scan.
- **Write-heavy, many random inserts, high churn** (ingest, time series, logs, key-value caches backed by disk): LSM-tree, leveled if reads and space matter, tiered if write bandwidth is the limit.
- **Lots of lookups for absent keys** (deduplication checks, "insert if not exists"): LSM-trees with Bloom filters can answer without I/O.

Sarkar et al.'s compaction design-space study breaks every compaction policy into four choices (trigger, data layout, granularity, data movement) and benchmarks 10 strategies: each choice moves cost between writes, reads, space and deletes.

> **key:** No engine minimizes read, write and space amplification at once. B+trees pay on random writes. Leveled LSMs pay in rewrites. Tiered LSMs pay in reads and space, temporary during merges and stale copies at rest. Pick the cost your workload can afford, then tune T, Bloom bits and compaction bandwidth.

**Quiz:** A team moves a write-heavy service to an LSM engine. After a week, p99 read latency (the 99th percentile: 99% of reads are faster than it) climbs steadily while the write rate is constant, and disk utilization is at 100%. What is the most likely cause?
A. Bloom filters have too many bits per key
B. Compaction is not keeping up, so L0 files and sorted runs accumulate and each read checks more of them
C. The memtable is too small to hold recent writes
D. The WAL is being fsynced too rarely

*Answer:* B. Compaction is not keeping up, so L0 files and sorted runs accumulate and each read checks more of them. Rising read latency at a constant write rate with a saturated disk is the signature of compaction debt: more L0 files and runs per lookup, and compaction I/O competing with reads. More Bloom bits would help reads, not hurt them; WAL fsync policy affects durability and write latency.

**Quiz:** Which workload most favors a B+tree over an LSM-tree?
A. Inserting billions of sensor readings per day with random keys
B. Checking whether each of millions of incoming ids already exists, where most do not
C. Frequent range scans over recent and old data with few updates
D. A cache layer that overwrites the same keys constantly

*Answer:* C. Frequent range scans over recent and old data with few updates. Range scans with rare updates suit a single sorted structure: the B+tree walks sibling leaves, while an LSM must merge every overlapping run and Bloom filters cannot help. High-rate random inserts, absent-key checks and overwrite-heavy workloads all play to LSM strengths.

**Quiz:** RocksDB universal compaction is configured on a 400 GB database on a 500 GB disk. What is the main risk?
A. Writes will stall because L0 has too many files
B. Bloom filters stop working above 100 GB
C. Read amplification drops to zero, wasting memory
D. A full compaction can temporarily need about 2x the data size in disk space

*Answer:* D. A full compaction can temporarily need about 2x the data size in disk space. In a major universal compaction the input runs and the output run coexist until it finishes, so space briefly approaches double the live data. The RocksDB docs warn to keep enough free space and, at large sizes, to shard into multiple instances.

## Lesson 11: Lab: build a toy LSM and measure its amplification

Time to test the models against bytes you count yourself. The lab is a toy LSM in about 150 lines of standard-library Python:

- a dict memtable of 2,000 entries, sorted on flush;
- SST files written as sorted text lines, with a sparse index (one entry per 16 lines) and a 10-bits-per-key Bloom filter;
- a k-way merge built on `heapq.merge` that keeps the newest version of each key and drops tombstones only when nothing older can lie below;
- two policies with $T = 4$, leveled and tiered.

Write amplification is measured as bytes of SST files actually written to disk divided by user bytes (key, value and two separator bytes per put). There is no WAL, so the WAL's extra 1 is left out.

Leveled: L0 compacts into L1 when it holds 4 files; L1's target is one L0 trigger's worth (4 memtables, as the RocksDB tuning guide recommends), and each deeper level's target is 4x larger. An over-target level merges one randomly picked file with the overlapping files of the next level. Tiered: when a level holds 4 runs, all 4 merge into one run of the next level, the classic tiering of the Monkey and Dostoevsky papers rather than RocksDB's universal rules.

Workload: 100,000 puts of random 16-character hex keys with 100-byte values, then 5,000 Gets for missing keys and 5,000 for present ones. A second run loads 400,000 keys.

```
def merge(runs, bottom):            # newest version wins
    heap = []
    for r in runs:
        files = r if isinstance(r, list) else [r]
        newest = max(s.id for s in files)  # higher id = newer
        it = (kv for s in files for kv in s.items())
        heap.append(((k, -newest, v) for k, v in it))
    last = None
    for k, _, v in heapq.merge(*heap):
        if k == last: continue          # older version: shadowed
        last = k
        if v == TOMB and bottom: continue   # nothing older below
        yield k, v

def compact(self):                  # leveled, T = 4
    if len(self.levels[0]) >= T:    # L0 trigger: T files
        self.merge_into(1, self.levels[0]); self.levels[0] = []
    for lvl in range(1, len(self.levels) - 1):
        target = T * MEM * T ** (lvl - 1)   # L1 = one L0 trigger
        while sum(s.n for s in self.levels[lvl]) > target:
            pick = self.levels[lvl].pop(random.randrange(len(self.levels[lvl])))
            self.merge_into(lvl + 1, [pick])

def merge_into(self, lvl, inputs):  # inputs plus overlapping files below
    lo, hi = min(s.lo for s in inputs), max(s.hi for s in inputs)
    over = [s for s in self.levels[lvl] if s.hi >= lo and s.lo <= hi]
    keep = [s for s in self.levels[lvl] if s not in over]
    new = self.write_files(merge(inputs + over, lvl >= self.deepest()))
    for s in inputs + over: s.drop()
    self.levels[lvl] = sorted(keep + new, key=lambda s: s.lo)
```
*Excerpt of lsm_lab.py, lightly condensed: the merge, the leveled trigger loop and the per-file compaction. The SST class, Bloom filter, tiered policy and Get are in the full script.*

**Predict:** Before the results: with T = 4 and 100,000 keys (50 memtable flushes), the model from lesson 8 gives a leveled bound of 1 + 2 + 4 + 4 = 11 and a tiered cost of about 3. Will the measured leveled figure be near 11, well below it, or above it?

*Answer:* **Well below.** The run measured **6.34x** for leveled (74.8 MB written for 11.8 MB of user data) and **2.92x** for tiered (34.5 MB). The bound charges every level a full T, but a randomly picked file overlaps fewer than T files below on average, and the last level held 28 files against a target of 64. RocksDB's wiki calls 10 per level a worst case, and Mark Callaghan reports about 7 in practice at a ratio of 10.

**Animation: Toy LSM: measured write amplification vs the model**
1. 100,000 keys (11.8 MB of user data): leveled wrote 6.34x against a bound of 11 for its three levels below L0; tiered wrote 2.92x, about one write per level crossed. Real output from one run.
2. 400,000 keys (47.2 MB): one more level each. Leveled rose to 10.30x (bound 15), tiered to 3.92x (model 4). Tiered grew by about one rewrite, leveled by about four.

**Animation: Toy LSM: files read per Get (100,000 keys)**
1. Missing keys: without filters, 3.76 file reads (L0's 2 files plus one candidate per level, fewer when a file's key range rules the key out) for leveled, 5.00 for tiered's 5 runs. Filters cut both to about 0.03.
2. Present keys: without filters a Get reads every newer candidate file before the hit (3.50 and 3.90); with filters it reads about 1.02, the hit plus an occasional false positive.

```
$ python3 lsm_lab.py
leveled bloom=False user=11.8 MB written=74.8 MB WA=6.34 shape=[2, 4, 16, 28] reads/miss=3.762 reads/hit=3.504
leveled bloom=True  user=11.8 MB written=74.8 MB WA=6.34 shape=[2, 4, 16, 28] reads/miss=0.029 reads/hit=1.020
tiered  bloom=False user=11.8 MB written=34.5 MB WA=2.92 shape=[2, 3] reads/miss=4.997 reads/hit=3.899
tiered  bloom=True  user=11.8 MB written=34.5 MB WA=2.92 shape=[2, 3] reads/miss=0.037 reads/hit=1.021
# n=400,000
leveled bloom=True  user=47.2 MB written=486.2 MB WA=10.30 shape=[4, 16, 64, 116] reads/miss=0.025 reads/hit=1.014
tiered  bloom=True  user=47.2 MB written=185.0 MB WA=3.92 shape=[2, 3] reads/miss=0.043 reads/hit=1.025
```
*Real output (file counts trimmed from each line). shape lists files per non-empty level for leveled, runs per non-empty level for tiered. Each run wrote under 0.5 GB and its files were deleted afterwards.*

With a real engine the same experiment is a pair of `db_bench` runs, RocksDB's benchmark tool. The flags below are defined in its `db_bench_tool.cc` (`--compaction_style=1` selects universal, the value of `kCompactionStyleUniversal`). They were **not run** for this course: no RocksDB build was available, so no numbers are shown for them.

```
# Example commands. Flags from tools/db_bench_tool.cc; see the Benchmarking tools wiki.
./db_bench --benchmarks="fillrandom,stats" --num=10000000 \
  --key_size=16 --value_size=100 --bloom_bits=10 --statistics
./db_bench --benchmarks="readrandom,stats" --use_existing_db --num=10000000 \
  --key_size=16 --bloom_bits=10

# The same load with universal (tiered) compaction:
./db_bench --benchmarks="fillrandom,stats" --num=10000000 \
  --key_size=16 --value_size=100 --bloom_bits=10 --statistics \
  --compaction_style=1
./db_bench --benchmarks="readrandom,stats" --use_existing_db --num=10000000 \
  --key_size=16 --bloom_bits=10 --compaction_style=1
```

The `stats` step prints the compaction stats that RocksDB also writes to its LOG every `stats_dump_period_sec` (600 s by default), described on the [compaction stats wiki](https://github.com/facebook/rocksdb/wiki/Compaction-Stats-and-DB-Status). Per level it reports Read(GB) with its parts Rn(GB) and Rnp1(GB) (bytes read from levels N and N+1), Write(GB), Wnew(GB), Moved(GB) (files moved down without rewriting) and **W-Amp**, defined as bytes written to level N+1 divided by bytes read from level N. The DB Stats section that follows reports user ingest, the denominator for the whole engine's write amplification, and stall time.

> **warn:** Toy caveats: text files instead of blocks, no compression, no WAL, random file picking instead of RocksDB's priorities, and classic tiering instead of universal compaction's rules. The trends carry over (leveled pays more writes, and both need filters for point reads); the exact factors do not.

> **key:** Counting bytes beats trusting a formula. Amplification depends on how full the last level is, how files overlap and how keys are distributed, so measure with your own data shape, and read W-Amp per level to see where the writes go.

**Quiz:** In the lab, leveled write amplification at 100,000 keys was 6.34 while the model's bound was 11. Which explanation fits?
A. Python buffered some writes, so they were never counted
B. Bloom filters reduce the bytes compaction writes
C. Tombstones were dropped before the bottom level
D. The bound charges every level a full T, but a picked file overlaps fewer than T files below on average and the last level was far from full

*Answer:* D. The bound charges every level a full T, but a picked file overlaps fewer than T files below on average and the last level was far from full. The workload has no deletes, and filters only affect reads. Bytes were measured from file sizes on disk. The T x L bound assumes worst-case overlap at every level and a full last level; here the last level held 28 of a possible 64 files.

## Sources

- [O'Neil, Cheng, Gawlick, O'Neil: The Log-Structured Merge-Tree (LSM-Tree), 1996](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [LevelDB implementation notes (files, levels, compactions)](https://github.com/google/leveldb/blob/main/doc/impl.md)
- [RocksDB wiki: Leveled Compaction](https://github.com/facebook/rocksdb/wiki/Leveled-Compaction)
- [RocksDB wiki: Universal Compaction](https://github.com/facebook/rocksdb/wiki/Universal-Compaction)
- [RocksDB wiki: Compaction (taxonomy of algorithms)](https://github.com/facebook/rocksdb/wiki/Compaction)
- [RocksDB Tuning Guide (amplification factors, worked example)](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide)
- [RocksDB wiki: Bloom Filter](https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter)
- [RocksDB source: options.h and advanced_options.h defaults](https://github.com/facebook/rocksdb/blob/main/include/rocksdb/advanced_options.h)
- [CMU 15-445 Fall 2024 notes: Indexes and Filters I (B+trees)](https://15445.courses.cs.cmu.edu/fall2024/notes/08-indexes1.pdf)
- [CMU 15-445 Fall 2024 notes: Storage II (log-structured storage)](https://15445.courses.cs.cmu.edu/fall2024/notes/04-storage2.pdf)
- [PostgreSQL docs: Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [Sarkar et al.: Constructing and Analyzing the LSM Compaction Design Space](https://arxiv.org/abs/2202.04522)
- [RocksDB wiki: MemTable](https://github.com/facebook/rocksdb/wiki/MemTable)
- [RocksDB wiki: BlockBasedTable format](https://github.com/facebook/rocksdb/wiki/Rocksdb-BlockBasedTable-Format)
- [RocksDB wiki: DeleteRange](https://github.com/facebook/rocksdb/wiki/DeleteRange)
- [RocksDB wiki: BlobDB (integrated key-value separation)](https://github.com/facebook/rocksdb/wiki/BlobDB)
- [RocksDB wiki: Write Stalls](https://github.com/facebook/rocksdb/wiki/Write-Stalls)
- [CMU 15-445 Fall 2024 notes: Index Concurrency Control](https://15445.courses.cs.cmu.edu/fall2024/notes/10-indexconcurrency.pdf)
- [Lehman and Yao: Efficient Locking for Concurrent Operations on B-Trees, 1981](https://www.csd.uoc.gr/~hy460/pdf/p650-lehman.pdf)
- [LMDB source: lmdb.h (copy-on-write design notes)](https://raw.githubusercontent.com/LMDB/lmdb/mdb.master/libraries/liblmdb/lmdb.h)
- [Lu et al.: WiscKey, Separating Keys from Values in SSD-conscious Storage, FAST 2016](https://www.usenix.org/conference/fast16/technical-sessions/presentation/lu)
- [Dayan, Athanassoulis, Idreos: Optimal Bloom Filters and Adaptive Merging for LSM-Trees (Monkey)](https://nivdayan.github.io/monkey-journal.pdf)
- [Dayan, Idreos: Dostoevsky, Better Space-Time Trade-Offs for LSM-Tree Key-Value Stores, 2018](https://nivdayan.github.io/dostoevsky.pdf)
- [Bender et al.: An Introduction to B-epsilon trees and Write-Optimization, ;login: 2015](https://www.usenix.org/publications/login/oct15/bender)
