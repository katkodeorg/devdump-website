# Lakehouse table formats: Parquet, Iceberg, Delta Lake and Hudi

How Iceberg, Delta Lake and Hudi turn folders of Parquet files into tables: metadata trees and logs, scan planning, partition and schema evolution, row-level deletes, upserts, conflicts and maintenance.

Storage, I/O and distributed · Advanced · 18 lessons · about 205 minutes · https://devdump.katkode.com/courses/lakehouse-table-formats

Why it matters: Analytics data now lives as files on object storage; table formats add transactions, schema evolution and time travel on top.

Prerequisites: [Columnar storage and vectorized execution](https://devdump.katkode.com/courses/columnar-vectorized-execution.md), [Object storage-backed databases: S3-native and tiered storage](https://devdump.katkode.com/courses/object-storage-databases.md)

## What you will learn

- Explain how Iceberg manifests, Delta log actions and Hudi timelines define exactly which files form each table version
- Trace Iceberg scan planning from a column filter through manifest summaries and file bounds to a short file list
- Compute bucket and truncate partition values and explain why partition and schema changes need no data rewrite
- Choose copy-on-write or merge-on-read for a workload and predict which delete files apply using sequence numbers
- Predict which concurrent commits conflict in Delta and Iceberg, and how isolation levels change the outcome
- Plan compaction, snapshot expiry, vacuum and orphan cleanup without breaking readers or in-flight writes
- Compare catalogs, protocol versions, table features and interop tools when several engines share one table

## Lesson 1: Why a folder of Parquet files is not yet a table

Start with something tiny. A folder `sales/` holds three Parquet files, `a`, `b` and `c`, and every engine treats "whatever files are in the folder" as the table. Each night a job recomputes yesterday's numbers: it writes two new files, `d` and `e`, then deletes the old `c`.

Now let things go wrong. A dashboard query that lists the folder between the two steps sees `a` to `e`, so it counts yesterday twice. If the job crashes after writing `d`, the folder keeps both the old and half of the new data for good. If an analyst renames a column, old files still carry the old name, and a reader that matches columns by name sees nulls.

The course **Object storage-backed databases: S3-native and tiered storage** showed why this "a table is a directory" convention (inherited from Apache Hive) breaks on object stores: a change to many files cannot be atomic, and planning a query needs a LIST per partition. It also showed the fix in outline: write files under fresh names, then publish them all with one atomic step on a commit point. This course goes inside the three open formats that do this, **Apache Iceberg**, **Delta Lake** and **Apache Hudi**, far enough that you can read their metadata, predict their behaviour and choose between them.

**Animation: The nightly rewrite, as a folder listing sees it**
1. Before the job: three files make up the table. A query that lists the folder reads exactly a, b and c.
2. The job has written d and e but not yet deleted c. A query listing now reads all five files: yesterday's rows are counted twice.
3. Worse: the job crashed after writing d. Nothing will ever delete c or write e, so the folder now holds a mix of old and new data that no single run produced.
4. With a table format, readers ask the metadata which files form the current version, not the folder. Until the job commits, that answer is still a, b and c; d is an unreferenced orphan.

A **file format** such as Parquet says how bytes are laid out inside one file: row groups, column chunks, pages and a footer with statistics, as the course **Columnar storage and vectorized execution** showed. A **table format** is a specification one level up. It says, in files of its own:

- which data files make up each version of the table (a **snapshot**), so a reader never has to list a folder;
- the **schema**, with stable ids for columns, and how the table is **partitioned**;
- per-file **statistics** (row counts, minimum and maximum per column) so planners can skip files without opening them;
- the rules readers and writers follow to commit a new version safely while others read and write.

The data files themselves stay ordinary Parquet (Iceberg also allows ORC and Avro). Any engine that implements the spec, such as Spark, Trino, Flink or DuckDB, can read and write the same table.

**Animation: Where the table format sits**
1. Without a table format, every engine lists the folder on object storage and trusts whatever files it finds.
2. With one, engines first ask a catalog for the table's current metadata location, then read small metadata files that name exactly which data files belong to this version.
3. A writer adds data files first. They are invisible: no metadata names them yet. Then it writes new metadata and moves the commit point in one atomic step.
4. Every engine reads the same copy of the data. That shared, open copy is the point of the lakehouse design described below.

Why bother, instead of loading data into a warehouse? The Lakehouse paper (Armbrust, Ghodsi, Xin and Zaharia, CIDR 2021) describes the common two-tier setup: raw data lands in a data lake on cheap object storage, then a subset is loaded again into a separate warehouse. Each copy step adds delay (the paper calls it **staleness**), failure modes and cost. Its proposal is a **transactional metadata layer** directly over open files on the lake, so one copy serves SQL, streaming and machine learning.

The paper also gives the origins. Databricks began developing Delta Lake in 2016, storing the list of files in a transaction log next to the data; Apache Iceberg started at Netflix with a similar design; Apache Hudi started at Uber, focused on streaming ingest of updates.

The formats state their own goals. Iceberg's spec lists serializable isolation with readers that take no locks, planning a scan with O(1) remote calls instead of O(n) in the number of partitions or files, full schema and partition evolution, and partitioning as table configuration rather than something queries must know. The Delta protocol lists serializable writes, snapshot isolation for reads, scaling to billions of files, a self-describing table with no separate metastore, and tailing the log for incremental processing. Hudi's docs centre on record keys, upserts and a **timeline** of actions that supports incremental queries.

**Predict:** With a table format, the nightly job crashes after writing `d` but before its commit. What does a query started a minute later return, and what happens to `d`?

*Answer:* It returns exactly the previous version: `a`, `b` and `c`. The commit never happened, so no metadata names `d`, and readers never list the folder. `d` is an **orphan**: a file that sits in storage but belongs to no version. It wastes space until a cleanup job that removes old unreferenced files deletes it (lesson 16). Nothing is half-visible, which is the whole point.

> **warn:** A table format does not replace Parquet. Iceberg, Delta and Hudi tables are still made of ordinary Parquet data files; the formats add metadata files next to them. Converting a Parquet dataset to a table format can often be done by writing metadata that references the existing files, with no data copied.

> **key:** A table is not a folder. A table format defines, in its own metadata files, exactly which immutable data files form each version, plus schema, partitioning and statistics, and a commit protocol that moves from one version to the next in a single atomic step.

**Quiz:** Which of these problems does a table format solve that Parquet alone cannot?
A. Making a change that adds and removes many files visible all at once
B. Skipping row groups inside one file using min and max statistics
C. Compressing a column with dictionary encoding
D. Reading only the columns a query needs

*Answer:* A. Making a change that adds and removes many files visible all at once. Row-group statistics, dictionary encoding and column projection are all inside one Parquet file. Atomically replacing a set of files is a property of the whole table, which only a metadata layer with a commit protocol can give.

**Quiz:** An engineer says: "We moved to Iceberg, so our data is no longer stored as Parquet." What is wrong with this?
A. Nothing; Iceberg stores data in its own binary format
B. Iceberg stores data only in Avro
C. Iceberg data files are still Parquet (or ORC or Avro); Iceberg adds metadata files that track them
D. Iceberg keeps data inside the catalog database

*Answer:* C. Iceberg data files are still Parquet (or ORC or Avro); Iceberg adds metadata files that track them. The table format is a metadata layer. Data files remain in an open file format, and the metadata lists them with their statistics.

## Lesson 2: One table, three layouts: Iceberg, Delta and Hudi on disk

Take one small table, `orders`, partitioned by day, and store it three ways. The Parquet data files look much the same in every format. What differs is the metadata that sits beside them and the single place where a commit happens. Seeing the three directory trees side by side gives every later lesson a place to land.

```
orders/                              # Apache Iceberg (format v2/v3)
  data/day=2024-06-01/00000-...parquet
  metadata/00007-<uuid>.metadata.json   # schema, specs, snapshots, refs
  metadata/<manifest-list>.avro         # one per snapshot
  metadata/<manifest>.avro              # rows = data or delete files + stats
  (commit point: the catalog's pointer to the current metadata.json)

orders/                              # Delta Lake
  day=2024-06-01/part-00000-...parquet
  _delta_log/00000000000000000041.json  # one atomic set of actions
  _delta_log/00000000000000000040.checkpoint.parquet
  _delta_log/_last_checkpoint
  deletion_vector_<uuid>.bin
  (commit point: creating the next numbered .json file)

orders/                              # Apache Hudi (1.x)
  day=2024-06-01/<base file>.parquet    # file group fg1, slice at instant t5
  day=2024-06-01/<log file>             # merge-on-read updates for fg1
  .hoodie/timeline/<req>_<done>.deltacommit
  .hoodie/metadata/                     # internal metadata table
  (commit point: the completed instant on the timeline)
```
*Simplified directory trees. Data file names and paths are chosen by the writer; readers learn them from metadata, never from listing.*

**Iceberg** keeps a tree of immutable metadata. A **catalog** stores one pointer per table to the current **table metadata** JSON file. That file holds the schemas, partition specs, sort orders, properties and the list of snapshots. Each snapshot points to a **manifest list**, which lists **manifests**; each manifest is an Avro file (a row-oriented binary format that stores its schema in the file) whose rows describe data files (or delete files) with their partition values and column statistics. Draft format version 4, not yet adopted, replaces the manifest list with a single root manifest; this course describes the adopted versions 1 to 3.

**Delta Lake** keeps a log. `_delta_log/` holds JSON files named by contiguous version numbers, zero-padded to 20 digits. Each holds newline-delimited **actions** (add this file, remove that one, change the schema), and the table at version v is the replay of versions 0 to v. Parquet **checkpoints** summarise the replay so readers start near the end.

**Hudi** organises data by **file groups**: all versions of a set of records, identified by a file id. Each group has **file slices**, each a base file plus, in merge-on-read tables, log files of later changes. A **timeline** under `.hoodie/` records every action (commit, delta commit, compaction, clean) with a requested and a completed instant. File listings and indexes live in an internal **metadata table**, itself a Hudi table.

**Animation: The commit point in each format**
1. Iceberg: the catalog holds the only mutable thing, a pointer. A commit swaps it from the metadata file the writer started from to a new one, only if it has not moved.
2. Delta: no external pointer. A commit is creating _delta_log/N+1.json if no one else has; the log itself is the source of truth.
3. Hudi: an action is planned (requested), runs (inflight) and becomes visible when its completed instant file appears on the timeline. When several writers share a table, they coordinate with a lock provider.
4. All three: data first under fresh names, then one atomic step that makes a whole set of file changes visible. Everything else is detail about how the metadata is shaped and read.

The same ideas appear under different names, and a small dictionary saves confusion later:

- **Version of the table**: Iceberg *snapshot* (with a snapshot id and a sequence number), Delta *version* (the log file number), Hudi *instant* (a timestamp on the timeline).
- **File tracking**: Iceberg *manifest entries*, Delta *add* and *remove* actions, Hudi *file slices* in the metadata table's file listing.
- **Row-level change without rewriting**: Iceberg *delete files* and *deletion vectors*, Delta *deletion vectors*, Hudi *log files* in merge-on-read tables.
- **Old versions kept for readers**: Iceberg snapshot expiry, Delta VACUUM and log retention, Hudi cleaning and archiving.

Word clash warning: an Iceberg *manifest* (a list of data files) is unrelated to the SlateDB manifest from the object storage course, and a Delta *checkpoint* (a summary of the log) is unrelated to a Spark or Flink streaming checkpoint (saved job progress).

**Predict:** Which of the three formats can a reader open with nothing but the table's storage path, without asking any catalog service?

*Answer:* **Delta Lake** (classic, not catalog-managed): the protocol calls the table self-describing, since the log in `_delta_log/` is the source of truth. A reader lists the log from `_last_checkpoint` onward. **Hudi** likewise keeps its timeline under `.hoodie/` in the table path. An **Iceberg** table's current state is whatever the catalog pointer says: the metadata folder may hold many metadata files, including ones from failed commits, and only the catalog knows which is current (unless a reader is handed one metadata file's path directly, which pins that version). (Delta's newer catalog-managed tables, covered in lesson 17, also make the catalog the source of truth.)

> **key:** Same data files, different metadata shapes. Iceberg: a catalog pointer to a tree of immutable metadata. Delta: a numbered log of actions with periodic checkpoints. Hudi: a timeline of actions over file groups of base and log files. Each has exactly one atomic commit point.

**Quiz:** In which file does a Delta Lake writer record that it removed `part-00007.parquet` from the table?
A. It deletes the file from storage; deletion is the record
B. In the Parquet footer of the file
C. In the catalog's table pointer
D. In a `remove` action inside the new numbered JSON file in `_delta_log/`

*Answer:* D. In a `remove` action inside the new numbered JSON file in `_delta_log/`. A removal is logical: a `remove` action in the next log version. The physical file stays until VACUUM deletes it after the retention period, so older versions stay readable.

**Quiz:** An Iceberg table's `metadata/` folder holds 40 `*.metadata.json` files. How does a reader know which one is current?
A. The one the catalog's pointer names
B. The newest by modification time
C. The one with the highest number in its name
D. Any of them; they are identical

*Answer:* A. The one the catalog's pointer names. Iceberg commits by swapping the catalog pointer. Files from failed or concurrent commit attempts may sit in the folder, so names and timestamps do not decide; the pointer does.

## Lesson 3: Inside Iceberg metadata: manifests, entries and sequence numbers

The object storage course drew Iceberg's tree and showed a commit swapping the catalog pointer. Here we open the files. Follow three commits on an empty table:

1. Snapshot S1 appends files `f1` and `f2`.
2. Snapshot S2 appends `f3`.
3. Snapshot S3 deletes every row of `f1`, so the whole file leaves the table.

Each commit writes a new table metadata file and a new manifest list. The interesting question is which **manifests** get written and which are reused.

**Animation: Three snapshots sharing manifests**
1. S1: one manifest m1 with two ADDED entries, f1 and f2. The manifest list for S1 names just m1.
2. S2 is a fast append: it writes a new manifest m2 for f3 and a manifest list [m1, m2]. m1 is reused untouched, so the commit writes only small new files.
3. S3 removes f1. It cannot edit m1 (files are immutable), so it writes m1b: f1 marked DELETED, f2 copied as EXISTING. Its list is [m1b, m2].
4. f1 is still reachable from S1 and S2 through m1, so time travel to S2 works. It may be physically deleted only once no retained snapshot holds it live.

Each row in a manifest is a **manifest entry**: a small tracking struct plus a `data_file` struct.

- `status`: 0 EXISTING, 1 ADDED, 2 DELETED. Per the spec, deleted entries are informational and not used in scans; they let tools see what a snapshot changed.
- `snapshot_id`: the snapshot that added (or deleted) the file.
- `sequence_number` and `file_sequence_number`: explained below.
- `data_file`: `content` (0 data, 1 position deletes, 2 equality deletes), `file_path`, `file_format`, the `partition` tuple, `record_count`, `file_size_in_bytes`, and statistics maps keyed by **column id**: `column_sizes`, `value_counts`, `null_value_counts`, `nan_value_counts`, `lower_bounds`, `upper_bounds`. `split_offsets` lists, for Parquet, the row group offsets, so readers can split work without opening the footer.

The statistics are copied from what the writer saw while writing the file, so a planner gets per-file minimum and maximum without reading a single Parquet footer.

How much is collected is configurable. The Java implementation's default metrics mode is `truncate(16)`: counts plus lower and upper bounds cut to 16 characters for strings, and it collects metrics for at most 100 columns by default (`write.metadata.metrics.max-inferred-column-defaults`). Modes per column are `none`, `counts`, `truncate(length)` or `full`. A truncated upper bound must still be greater than or equal to every value, so a writer rounds it up rather than just chopping it.

The **manifest list** has one row per manifest: its path and length, the partition spec id it was written with, `content` (data or deletes), counts of ADDED, EXISTING and DELETED files and rows, the manifest's `sequence_number`, and a `partitions` summary with, for each partition field, `contains_null` and a lower and upper bound. That summary lets a planner skip a whole manifest without opening it.

**Sequence numbers** order changes. Every successful commit gets the next number, stored in the snapshot. A data or delete file added by that commit carries it as its **data sequence number**, and lesson 12 uses these numbers to decide which deletes apply to which data files.

There is a catch: a writer does not know its number until the commit succeeds, because a concurrent commit may take the number it guessed. So new entries are written with `sequence_number` set to null, meaning "inherit". At read time a null is replaced with the manifest's sequence number from the manifest list. If the commit loses the race, the writer reuses its manifest and writes only a new manifest list with the new number. Once inherited, the number is written explicitly whenever the entry is copied into a new manifest as EXISTING, so it never changes.

```
# Manifest entries: status 0 EXISTING, 1 ADDED, 2 DELETED; seq None means "inherit"
m2 = [{"status": 1, "file": "f3", "seq": None}]          # written once by the appender
def read(manifest, manifest_seq):
    out = []
    for e in manifest:
        seq = e["seq"] if e["seq"] is not None else manifest_seq
        if e["status"] != 2:                              # DELETED entries are not scanned
            out.append((e["file"], seq))
    return out
print("first attempt, list says m2 has seq 2:", read(m2, 2))
# the commit lost the race; on retry only a new manifest list is written
print("retry, new list says m2 has seq 3:   ", read(m2, 3))
m1b = [{"status": 2, "file": "f1", "seq": 1},             # rewritten by a delete commit
       {"status": 0, "file": "f2", "seq": 1}]             # EXISTING keeps its original seq
print("m1b read with manifest seq 3:        ", read(m1b, 3))
```
*Sequence number inheritance, simplified (inherit.py).*

```
first attempt, list says m2 has seq 2: [('f3', 2)]
retry, new list says m2 has seq 3:    [('f3', 3)]
m1b read with manifest seq 3:         [('f2', 1)]
```
*Real output. The same m2 file yields a different sequence number depending only on the manifest list that points to it. m1b keeps f2's original number 1, and the DELETED f1 is not scanned.*

Manifests accumulate: every fast append adds one. The Java library can merge small manifests during later commits (`commit.manifest-merge.enabled`, default true; it waits for at least 100 manifests and targets 8 MB merged files), and the `rewrite_manifests` maintenance action regroups them so that files a query wants together sit in the same manifests (lesson 16). The table metadata file also keeps a `metadata-log` of previous metadata files and the list of snapshots, which is why metadata grows with every commit until snapshots are expired.

**Predict:** S3 also had to record that `f1` left the table. Why did it rewrite m1 as m1b instead of writing a tiny new manifest containing only "f1 DELETED" and keeping m1?

*Answer:* Because the scan uses only live entries, and m1 still lists `f1` as ADDED. If S3's list kept m1, `f1` would still be live in S3. A file's liveness comes from the manifests the snapshot lists, so removing a file means listing a manifest in which its entry is DELETED (or absent) instead of one in which it is live. Writers therefore rewrite the manifests that hold the removed files, which is one reason deletes and compactions cost more metadata work than appends.

> **warn:** Statistics live in metadata only if the writer collected them. Columns beyond the default limit of 100, or set to mode `none`, have no bounds, so filters on them cannot skip files at planning time. Wide tables often need the metrics mode tuned for the columns people filter on.

> **key:** A manifest entry is a file plus its status, snapshot id, sequence numbers, partition tuple and per-column stats keyed by column id. Appends add manifests and reuse the old ones; removals rewrite the manifests that hold the removed files. Sequence numbers are inherited from the manifest list so a lost commit race costs only a new manifest list.

**Quiz:** A writer's commit fails because another snapshot was committed first. Its data files and its new manifest are already written. What must it rewrite to retry an append?
A. The data files, because their sequence number is stored inside each Parquet file
B. Nothing; the catalog fixes the sequence number
C. The new manifest, to change the sequence number in every entry
D. Only a new manifest list and a new table metadata file

*Answer:* D. Only a new manifest list and a new table metadata file. New entries carry a null sequence number and inherit it from the manifest list, so the same manifest is valid at any number. The retry writes a manifest list with the new number and a new metadata file, then tries the pointer swap again.

**Quiz:** A query filters on `region = 'EU'`. The table metadata collects stats with mode `none` for `region`, and the table is not partitioned by it. What can planning skip?
A. Every file whose region bounds exclude EU
B. Only manifests, using the manifest list partition summaries
C. Nothing based on region: there are no bounds for it in the manifests
D. Row groups, using Iceberg's manifest stats

*Answer:* C. Nothing based on region: there are no bounds for it in the manifests. With mode `none` the manifests carry no bounds for `region`, and the manifest list summaries describe only partition fields. Engines can still skip Parquet row groups using footer statistics after opening each file, but that is not planning-time pruning.

## Lesson 4: Planning a scan: from a filter to a short list of files

A query arrives: `SELECT ... FROM events WHERE ts >= '2024-06-18 10:00' AND ts < '2024-06-18 12:00'`. The table is partitioned by `day(ts)` and holds 30 days of data (June 2024), written one file per hour as data arrived, so 720 files of 1,000,000 rows each, tracked by 6 manifests of 5 days each. (Simplified model: real tables have uneven files and manifests.) Planning turns the filter into the shortest correct list of files, using only metadata.

Iceberg plans in stages, each pruning with a different piece of metadata:

1. **Manifest list.** For each manifest, compare the filter with the manifest's partition summary (lower and upper bound per partition field). Skip manifests that cannot match.
2. **Manifests.** For each entry, test the partition tuple, then the per-column `lower_bounds` and `upper_bounds` and null counts. Skip files that cannot match.
3. **Delete files.** Delete files are filtered the same way, because their stats describe the deleted rows, then attached to the data files they apply to (lesson 12).
4. **Inside each file.** The engine still uses Parquet row-group and page statistics, as in the columnar course.

The filter is on `ts`, but the partition values are days. The spec converts it with an **inclusive projection**: a partition predicate that is true for every partition that could hold a matching row. `ts >= X` becomes `day >= day(X)`. It may include rows that do not match, so the original filter is still applied to the rows read.

**Animation: Files left after each planning stage (model, computed by script)**
1. The table: 720 files in 6 manifests. Without metadata a reader would open every file.
2. Stage 1: only one manifest's partition summary covers 2024-06-18 (it holds June 16 to 20). The other 5 manifests are never opened, leaving 120 candidate files.
3. Stage 2a: the projected predicate day = 2024-06-18 keeps the 24 files of that day.
4. Stage 2b: each hourly file's ts bounds span one hour, so only the 10:00 and 11:00 files overlap the two-hour window. 2 files and 2,000,000 of 720,000,000 rows are read.

The counts above come from a short script that builds the 720 files, the 6 manifests and their bounds, then applies the three tests. Notice what did the work in the last stage: the column bounds, not the partition. Bounds are tight here only because each file holds one hour of `ts`. If each hour's file had received rows from the whole day, every file's bounds would span the full day and stage 2b would keep all 24.

Two details from the spec matter in practice. First, each manifest is planned with the **partition spec it was written with**, not the current one, so files from old layouts are pruned correctly (lesson 6). Second, a **strict projection** (true only if every row in the partition matches) lets an engine drop the filter entirely for files fully inside the range; what remains is the **residual** predicate it must still evaluate per row.

**Animation: Remote calls for this plan**
1. The engine asks the catalog for the table. The reply carries the location of the current metadata file.
2. One GET for the metadata JSON gives the current snapshot and its manifest list; one GET for the manifest list gives 6 manifests with partition summaries.
3. Only one manifest can match, so one more GET. Its entries give 2 files after the bounds test. Planning used 4 requests here; the count depends on how many manifests the filter matches, not on the number of partitions.
4. Workers read only those 2 Parquet files: footer first, then the needed column chunks.

**Predict:** Same table and query, but the writer buffered a whole day and wrote 24 files with rows in random order, so every file's `ts` bounds cover the whole day. How many files are read now?

*Answer:* **24.** The manifest list still prunes to one manifest and the partition test still keeps 2024-06-18, but every file's bounds now overlap 10:00 to 12:00, so none can be skipped. The data read rises twelvefold for the same query. Partitioning gives coarse pruning; fine pruning depends on how rows are clustered inside the partition, which is why tables declare a **sort order** and why compaction jobs often sort (lesson 16).

Planning is done by the client: the spec's goal is that job planning should not bottleneck on a central metadata store, and engines such as Spark split large plans across workers by reading manifests in parallel. Catalogs that implement the REST protocol (lesson 17) can also offer server-side planning (`planTableScan`), so a lightweight client can ask the catalog for the list of file scan tasks instead of reading manifests itself.

> **warn:** Filters on a raw column prune only if the partition transform or the column bounds relate to it. `WHERE date_format(ts, 'yyyy-MM-dd') = '2024-06-18'` hides `ts` inside a function the planner may not be able to invert; writing the predicate directly on `ts` lets the inclusive projection and the bounds do their job.

> **key:** Iceberg plans with three layers of metadata: manifest list partition summaries skip manifests, manifest partition tuples and column bounds skip files, and Parquet statistics skip row groups. The partition predicate is derived from the column filter by inclusive projection, so users filter on real columns.

**Quiz:** A table is partitioned by `month(ts)`. Which partition predicate does Iceberg derive for `ts >= '2024-06-18 10:00'`?
A. month = June 2024 only
B. month >= June 2024 (as months since 1970)
C. month > June 2024
D. No partition predicate; month cannot be derived from ts

*Answer:* B. month >= June 2024 (as months since 1970). Inclusive projection keeps every partition that could hold a matching row: June 2024 and every later month. Rows in June before the 18th are read and then filtered out by the original predicate.

**Quiz:** Why does a planner evaluate each manifest with the partition spec that wrote it rather than the table's current spec?
A. A manifest's partition tuples follow the spec it was written with; testing them against another spec's fields would be wrong
B. Older manifests are always unpartitioned
C. The current spec is only known to the catalog
D. It does not; all manifests are rewritten when the spec changes

*Answer:* A. A manifest's partition tuples follow the spec it was written with; testing them against another spec's fields would be wrong. Each manifest (in versions 1 to 3) holds files from one spec, and its partition tuples have that spec's fields. After partition evolution, old manifests keep their old spec, so predicates must be projected through it.

## Lesson 5: Hidden partitioning: transforms instead of partition columns

In a Hive-style table, a partition is a real column. A `logs` table partitioned by day needs an `event_date` column that writers fill in themselves, for example with `format_time(event_time, 'YYYY-MM-dd')`, and readers must filter on it as well as on `event_time`, or the engine scans everything. Iceberg's partitioning docs list what goes wrong: nothing checks that `event_date` really matches `event_time`, a wrong format or time zone gives silently wrong results rather than errors, and every query is tied to the layout, so the layout can never change.

Iceberg's **partition spec** instead lists fields, each made of a **source column id**, a **transform**, a partition field id and a name. The writer computes partition values by applying the transform to the row, and the planner derives partition filters from ordinary column filters (lesson 4). Producers and consumers never see a partition column, which is why the docs call it **hidden partitioning**.

The transforms in the spec:

- `identity`: the value itself (good for low-cardinality columns such as `level`).
- `year`, `month`, `day`, `hour`: time since 1970 in that unit. `day` of 2024-06-01 is 19,875 and `month` is 653 (54 years times 12 plus 5); `hour` of 2024-06-01 10:30 is 477,010.
- `bucket[N]`: a hash of the value modulo N.
- `truncate[W]`: integers rounded down to a multiple of W, strings cut to W code points.
- `void`: always null, used to drop a field in old version 1 tables.

**Bucket** is fully specified so that every engine in every language puts a row in the same bucket. The hash is 32-bit Murmur3, x86 variant, seed 0; the sign bit is cleared so the remainder is never negative: `bucket_N(x) = (murmur3_x86_32_hash(x) & Integer.MAX_VALUE) % N`. Integers and longs are hashed as the same 8 little-endian bytes, so `34` and `34L` land in the same bucket, but the string `"34"` hashes its UTF-8 bytes and lands elsewhere. That is why the spec allows promoting a bucketed `int` column to `long` but not to `string`.

**Truncate** must round toward negative infinity: the spec's example maps 1 to 0 but -1 to -10, and warns that in languages where `%` can be negative the correct form is `v - (((v % W) + W) % W)`.

```
import struct
def murmur3_32(data, seed=0):                 # 32-bit Murmur3, x86 variant
    c1, c2, h, M = 0xcc9e2d51, 0x1b873593, seed, 0xffffffff
    rotl = lambda x, r: ((x << r) | (x >> (32 - r))) & M
    n = len(data) // 4
    for i in range(n):
        k = struct.unpack_from("<I", data, 4 * i)[0]
        h ^= rotl(k * c1 & M, 15) * c2 & M
        h = (rotl(h, 13) * 5 + 0xe6546b64) & M
    k = int.from_bytes(data[4 * n:], "little")
    if len(data) % 4:
        h ^= rotl(k * c1 & M, 15) * c2 & M
    h ^= len(data)
    for s, m in ((16, 0x85ebca6b), (13, 0xc2b2ae35)):
        h = (h ^ (h >> s)) * m & M
    h ^= h >> 16
    return h - (1 << 32) if h >> 31 else h    # signed, as Java prints it

def iceberg_hash(v):                           # int and long hash identically
    if isinstance(v, int): return murmur3_32(struct.pack("<q", v))
    return murmur3_32(v.encode("utf-8"))

def bucket(v, n): return (iceberg_hash(v) & 0x7fffffff) % n
def truncate(v, w): return v - (((v % w) + w) % w)

print(iceberg_hash(34), iceberg_hash("34"), iceberg_hash("iceberg"))
print("bucket[16]:", {v: bucket(v, 16) for v in [34, "34", "iceberg"]})
print("bucket[4] of ids 1..8:", [bucket(i, 4) for i in range(1, 9)])
print("truncate[10]:", truncate(1, 10), truncate(-1, 10), truncate(17, 10))
```
*The spec's bucket and truncate transforms in plain Python. The first line checks three of the spec's published hash test values.*

```
2017239379 -427558391 1210000089
bucket[16]: {34: 3, '34': 9, 'iceberg': 9}
bucket[4] of ids 1..8: [0, 0, 3, 2, 3, 1, 3, 3]
truncate[10]: 0 -10 10
```
*Real output. The hashes match the values the spec publishes for 34 and "iceberg" (its test table) and for "34" (its type promotion rules). 34 and "34" fall in different buckets, as the spec warns.*

**Animation: Eight rows into bucket[4](id), values from the script**
1. Eight rows with ids 1 to 8 arrive. The spec is bucket[4](id): hash each id, clear the sign bit, take the remainder mod 4.
2. Partition values computed by the script above: 0, 0, 3, 2, 3, 1, 3, 3. A hash spreads keys but not evenly at this tiny scale: bucket 3 got half the rows.
3. WHERE id = 5: the planner hashes 5 the same way, gets bucket 3, and reads only files in bucket 3, a quarter of the table on average.
4. WHERE id BETWEEN 3 AND 5: buckets do not preserve order, so no bucket can be ruled out from the partition alone. Only column bounds in the manifests can help.

Choosing transforms is about query shapes and file counts. Time transforms suit range filters on time and keep partitions roughly equal in size if data arrives steadily. Bucket suits equality filters and joins on high-cardinality keys such as `user_id`, and caps the number of partitions at N. Truncate groups nearby values or prefixes. Each partition gets at least one file per write, so too fine a spec, such as `hour(ts)` on a table that receives a few megabytes an hour, produces many small files (lesson 16).

Since format version 3 the spec also allows multi-argument transforms, whose fields take a list of source column ids; the transforms above all take one.

**Predict:** A table is partitioned by `bucket[16](user_id)`. A data engineer promotes `user_id` from `int` to `long`. Do any existing files need to move to other buckets?

*Answer:* **No.** The spec hashes `int` and `long` values identically (`hashLong(long(v))` for ints), so every value keeps its bucket. This is deliberate: type promotion must not change partition values. Promoting to `string` would change them (34 goes to bucket 3, "34" to bucket 9 with N = 16), which is one reason int to string is never a valid promotion.

> **warn:** Bucket partitions help equality and IN filters, not ranges. A query for `user_id BETWEEN 1000 AND 2000` on a bucketed table reads every bucket unless file-level column bounds, which depend on sorting, rule files out.

> **key:** A partition spec is a list of transforms on source column ids. Writers compute partition values, planners derive partition filters from column filters, and users never handle partition columns. Bucket and truncate are specified to the bit so every engine agrees.

**Quiz:** Using the script's output, which bucket does Iceberg read for `WHERE id = 3` on `bucket[4](id)`?
A. Bucket 0
B. Bucket 1
C. Bucket 2
D. Bucket 3

*Answer:* D. Bucket 3. The script printed buckets [0, 0, 3, 2, 3, 1, 3, 3] for ids 1 to 8, so id 3 is in bucket 3. The planner computes the same hash for the literal and reads only that bucket's files.

**Quiz:** A Java writer implements `truncate[10]` as `v - (v % 10)`. What goes wrong for `v = -1`?
A. Nothing; it returns -10
B. It throws an exception
C. It returns 0, because Java's % gives -1, so -1 lands in the same partition as 0 to 9
D. It returns -1

*Answer:* C. It returns 0, because Java's % gives -1, so -1 lands in the same partition as 0 to 9. In Java, -1 % 10 is -1, so -1 - (-1) = 0. The spec requires a positive remainder, giving -10. Engines that disagree would write the same row to different partitions and prune wrongly.

## Lesson 6: Changing the partition layout without rewriting data

Tables outgrow their layout. Iceberg's evolution docs use this example: a table partitioned by `month(ts)` through 2008 gets so much data that from 2009 it should be partitioned by `day(ts)`. In Hive this needs a new table and rewritten queries, because queries name partition columns. In Iceberg it is a metadata change:

`ALTER TABLE events REPLACE PARTITION FIELD ts_month WITH day(ts)`

No file moves. Old files keep their month partition values; new writes use the new spec. The table metadata now lists two **partition specs**, each with a spec id, and records which one is the default for new writes.

How can one table hold two layouts? Because, in versions 1 to 3, every manifest holds files from a single spec and records that spec's id in the manifest list. At planning time each manifest's partition tuples are tested against the filter projected through **its own** spec. The docs call this **split planning**: each layout plans its files with the filter it derives for itself, and the results are combined.

Take `WHERE ts BETWEEN '2008-12-20' AND '2009-01-10'`. Through the old spec it becomes `month BETWEEN Dec 2008 AND Jan 2009`, which among the old files matches only December 2008. Through the new spec it becomes `day BETWEEN 2008-12-20 AND 2009-01-10`, which among the new files matches January 1 to 10.

**Animation: Split planning across two specs**
1. Data through 2008 was written with spec 0, month(ts); data from 2009 with spec 1, day(ts). Both sets of files live in one table. (Only some partitions shown.)
2. Query ts from 2008-12-20 to 2009-01-10. Spec 0 manifests are tested with month between Dec 2008 and Jan 2009: only the Dec08 partition matches, and its file bounds may prune further.
3. Spec 1 manifests are tested with day between 2008-12-20 and 2009-01-10: days Jan01 to Jan10 match, Jan11 and later are skipped.
4. The query never mentioned either layout. Because filters are written on ts and projected per spec, one query reads both layouts correctly, and a later layout change cannot break it.

```
-- Spark SQL on an Iceberg table (from the Iceberg Spark DDL docs)
ALTER TABLE prod.db.sample ADD PARTITION FIELD bucket(16, id);
ALTER TABLE prod.db.sample DROP PARTITION FIELD catalog;
ALTER TABLE prod.db.sample REPLACE PARTITION FIELD ts_day WITH day(ts);
ALTER TABLE prod.db.sample WRITE ORDERED BY category, id;

// Java API (from the Iceberg evolution docs)
sampleTable.updateSpec()
    .addField(bucket("id", 8))
    .removeField("category")
    .commit();
```
*Each statement is a metadata-only commit. Existing data keeps its old layout.*

Partition fields have ids, and the spec is careful about them. The partition tuple in each manifest is a struct whose field ids are the partition field ids, so ids must never be reused for a different meaning. Version 2 tracks the last assigned partition id in table metadata and assigns new ids from it. Version 1 did not track them (the reference implementation numbered fields from 1000), which caused clashes in metadata tables when specs changed, so the spec recommends for v1 tables: never reorder or drop partition fields; replace a dropped field's transform with `void`; add new fields only at the end.

Two practical warnings come from the [Iceberg Spark DDL docs](https://iceberg.apache.org/docs/latest/spark-ddl/). **Dynamic partition overwrite** replaces whole partitions implicitly, so after moving from daily to hourly partitions an overwrite replaces hours, not days. And dropping a partition field changes the schema of metadata tables such as `files`, which can break queries over them.

The other formats approach layout differently. A **Delta Lake** table records `partitionColumns` in its `metaData` action, and partition columns are real columns. Delta can derive partition filters when a partition column is a **generated column** ([Delta batch docs](https://docs.delta.io/latest/delta-batch.html)) defined from a base column by expressions such as `CAST(col AS DATE)`, `YEAR(col)` or `DATE_TRUNC(format, col)`, which gets some of the benefit of hidden partitioning. Changing the partition columns themselves means rewriting the table. Delta's **clustered tables** feature instead records clustering columns in domain metadata and relies on per-file statistics for skipping; clustering columns can be changed later, but only on a table without partition columns.

**Predict:** After switching from `month(ts)` to `day(ts)`, a team runs compaction on the 2008 data with the default spec. What layout do the rewritten 2008 files get, and does any query need to change?

*Answer:* The rewritten files are written with the **current default spec**, so 2008 data moves to daily partitions as a side effect of compaction: Iceberg's `rewrite_data_files` procedure has an `output-spec-id` option whose default is the current spec. No query changes, because queries filter on `ts` and each manifest is planned with its own spec. Rewriting is optional: the old layout stays valid indefinitely; you rewrite only if the old layout makes reads too slow.

> **warn:** Partition evolution is cheap to run, not free in effect. Data written before the change keeps the old layout, so queries over old data prune only as well as the old spec allows. Evolve when the data volume changes, and compact old partitions only if their queries matter.

> **key:** Iceberg can change a table's partitioning with a metadata commit. Old and new files coexist, each manifest is planned with the spec that wrote it, and queries never notice because they filter on source columns, not partition values.

**Quiz:** Why must Iceberg never reuse a partition field id for a different transform after evolution?
A. Because ids are hashed into bucket values
B. It may; ids are only cosmetic
C. Because the catalog indexes partitions by id
D. Because manifests store partition tuples by field id, so a reused id would make old tuples be read as the new field

*Answer:* D. Because manifests store partition tuples by field id, so a reused id would make old tuples be read as the new field. The partition tuple in a manifest is a struct keyed by partition field ids. If an id were reused for another field, old manifests' values would be misread, for example a month number treated as a day number.

**Quiz:** A Delta table is partitioned by a generated column `event_date` defined as `CAST(event_time AS DATE)`. A query filters only on `event_time`. What happens?
A. Delta may derive a partition filter on event_date from the event_time filter
B. Delta scans every partition, because the query does not mention event_date
C. The query fails because partition columns must be filtered
D. Delta repartitions the table on the fly

*Answer:* A. Delta may derive a partition filter on event_date from the event_time filter. The Delta docs list `CAST(col AS DATE)` among the generation expressions for which Delta can populate partition filters from a filter on the base column.

## Lesson 7: Schema evolution: why columns need ids, not names

A data file written last year has columns `id`, `name` and `score`. Since then, three changes were made to the table: `score` was dropped, a new column also called `score` was added with a different meaning, and `name` was renamed to `user_name`. Nobody rewrote the old file. Now read it with today's schema. A reader that matches columns **by name** finds no `user_name` in the file (nulls, though the data is there) and finds a `score` column (last year's values, resurrecting a dropped column under a new meaning). Both are silent wrong answers.

```
# An old data file, written when the schema was 1:id, 2:name, 3:score
old_file = {"columns": [(1, "id"), (2, "name"), (3, "score")],
            "rows": [(7, "ana", 0.91), (8, "bo", 0.42)]}
# Since then: DROP COLUMN score, then ADD COLUMN score (a new meaning, new id 4),
# and RENAME name TO user_name.
table_schema = [(1, "id"), (2, "user_name"), (4, "score")]

def read(file, schema, by):
    pos = {(fid if by == "id" else name): i for i, (fid, name) in enumerate(file["columns"])}
    out = []
    for row in file["rows"]:
        key = lambda fid, name: fid if by == "id" else name
        out.append({name: (row[pos[key(fid, name)]] if key(fid, name) in pos else None)
                    for fid, name in schema})
    return out
print("by name:", read(old_file, table_schema, "name"))
print("by id:  ", read(old_file, table_schema, "id"))
```
*Reading an old file under today's schema, by name and by id (schema.py).*

```
by name: [{'id': 7, 'user_name': None, 'score': 0.91}, {'id': 8, 'user_name': None, 'score': 0.42}]
by id:   [{'id': 7, 'user_name': 'ana', 'score': None}, {'id': 8, 'user_name': 'bo', 'score': None}]
```
*Real output. By name, the renamed column is lost and the dropped one comes back. By id, both are right: the new score (id 4) is null for old rows.*

Iceberg's evolution docs state the rules this violates: added columns never read existing values from another column, dropping a column does not change any other column, and so on. Tracking by name breaks the first (a reused name un-deletes a column); tracking by position breaks the second (deleting a column shifts the rest). So Iceberg gives **every field a unique id**, including nested fields, list elements and map keys and values. Adding a field assigns a new id; renaming changes the name but never the id. The spec requires these ids to be written into each Parquet file as the `field_id` of its schema elements, and readers **project by id**.

The spec's own example: a file written with schema `1: a int, 2: b string, 3: c double`, read with projection `3: measurement, 2: name, 4: a`, returns file column `c` renamed to `measurement`, `b` now called `name`, and a column of nulls called `a`, in that order.

**Animation: Projection by field id (the spec's example)**
1. The data file stores three columns, each tagged with a field id in its Parquet schema: 1 a, 2 b, 3 c.
2. Today's schema asks for ids 3, 2 and 4, now named measurement, name and a. Names changed; ids did not.
3. Id 3 reads file column c, id 2 reads b. Id 4 does not exist in the file, so it reads as null (or its initial default in v3), even though a column named a exists there.

What changes are allowed? Iceberg supports add, drop, rename and reorder of fields in any struct, plus **type promotion**: `int` to `long`, `float` to `double`, `decimal(P, S)` to `decimal(P', S)` with larger precision, and in v3 `date` to `timestamp` and the placeholder type `unknown` to any type. Grouping fields into a new struct, or turning a primitive into a struct, is not allowed. Every change produces a new schema with a new schema id, appended to the table's list of schemas; none rewrites data.

One subtle cost: manifests store bounds as raw bytes, and promotion does not rewrite them. After `float` becomes `double`, old bounds are still 4 bytes, so readers infer the original type from the byte length, as a table in the spec lays out. Version 3 also adds **default values**: `initial-default` fills a newly added column for rows written before it existed, and `write-default` is used when a writer omits the field, giving SQL default behaviour without rewriting files.

Files written by tools that know nothing about ids, for example Parquet files imported from a Hive table, have no field ids. For those the spec defines a **name mapping**, the table property `schema.name-mapping.default`, a JSON list that maps names (including aliases) to field ids. Readers use it as a fallback only for files without ids.

**Delta Lake** reached the same design through **column mapping**. With `delta.columnMapping.mode` set to `name` or `id`, every column gets a fixed **physical name** (such as `col-5f422f40-...`) and a 32-bit id, stored in the schema's column metadata; data files use the physical name and the id is written as the Parquet `field_id`. The display name can then be renamed and columns dropped without rewriting data. In mode `none`, Delta reads columns by display name, which is why rename and drop need column mapping first. Delta also has a **type widening** table feature for promotions such as `Int` to `Long` or `Float` to `Double`, recording each column's type history in its metadata.

**Predict:** A Delta table without column mapping (mode `none`) has a column `amount`. Someone drops it and later adds a new `amount` with a different meaning. Assume the engine allowed it. What would readers of old files see in the new column?

*Answer:* The old values. In mode `none` the protocol says readers resolve Parquet columns by display name, so old files' `amount` column would be read as the new `amount`: exactly the resurrection bug from the opening example. That is why dropping and renaming columns in Delta requires column mapping, which gives each column a physical name unique across all versions of the table, so the new `amount` gets a new physical name and old files read as null for it.

> **warn:** Ids are only as good as the files that carry them. Files added to an Iceberg table from outside (for example with an add-files migration) may lack Parquet field ids; without a correct name mapping their columns read as null. Check the name mapping before registering foreign files.

> **key:** Table formats evolve schemas by giving every column a permanent id and projecting files by id. Renames change only metadata, dropped ids are never reused, new columns read as null or a default in old files, and only safe widening promotions are allowed.

**Quiz:** In Iceberg, a column `ts` with id 5 is renamed to `event_ts`, then a new column `ts` is added. Which id does the new `ts` get, and what do old files return for it?
A. Id 5; old files return their ts values
B. Id 0; old files return an error
C. Id 5 for both columns; the reader disambiguates by type
D. A new id (larger than any assigned); old files return null or its initial default

*Answer:* D. A new id (larger than any assigned); old files return null or its initial default. Adding a field always assigns a new id. Old files contain only id 5, which is now `event_ts`, so the new column reads as null, or its `initial-default` in v3.

**Quiz:** Which type change can an Iceberg v2 table make as a metadata-only schema update?
A. long to int
B. int to string
C. decimal(10, 2) to decimal(12, 2)
D. string to int

*Answer:* C. decimal(10, 2) to decimal(12, 2). Valid promotions in v1 and v2 are int to long, float to double, and widening a decimal's precision with the same scale. Narrowing or changing type family would make old files unreadable or change values.

## Lesson 8: The Delta log: actions, logical files and replay

The object storage course showed the outline: `_delta_log/` holds JSON files named by version, a writer commits by creating the next one only if it does not exist, and version v is the replay of versions 0 to v. Now read what is inside. Each commit file is **newline-delimited JSON**: one **action** per line, and the whole file is applied atomically. A small table's first three commits might look like this (simplified):

```
00000000000000000000.json
{"protocol":{"minReaderVersion":1,"minWriterVersion":2}}
{"metaData":{"id":"af23c9d7-...","format":{"provider":"parquet","options":{}},
  "schemaString":"...","partitionColumns":[],"configuration":{}}}
{"add":{"path":"f1","partitionValues":{},"size":100,"modificationTime":1700000000000,
  "dataChange":true,"stats":"{\"numRecords\":3,\"minValues\":{\"id\":1},...}"}}
00000000000000000001.json
{"add":{"path":"f2",...}}
{"txn":{"appId":"stream-a","version":7}}
00000000000000000002.json
{"remove":{"path":"f1","deletionTimestamp":1700000500000,"dataChange":true}}
{"add":{"path":"f3",...}}
{"txn":{"appId":"stream-a","version":8}}
```
*Shape of the actions per the Delta protocol; values are illustrative. Note that stats is a JSON string inside the add action.*

The actions that make up table state:

- `protocol`: the minimum reader and writer protocol versions, plus lists of **table features** from reader version 3 and writer version 7 (lesson 17).
- `metaData`: table id, file format, schema, `partitionColumns` and the `configuration` map of table properties. The first version must contain one; each new one replaces the previous entirely.
- `add`: a **logical file**: the data file's `path` (relative or absolute), `partitionValues`, `size`, `modificationTime`, `dataChange`, optional `stats` (`numRecords` plus per-column `minValues`, `maxValues`, `nullCount`), and optionally a `deletionVector` (lesson 12).
- `remove`: the file left the table at this version. It stays in the state as a **tombstone** until it expires, so VACUUM knows what may be deleted.
- `txn`: an application id and version, for idempotent writes (lesson 15).
- `commitInfo`: optional provenance (operation, who ran it); `cdc` and `domainMetadata` appear with their features.

**Reconciliation** rules turn the log into a snapshot. The latest `protocol` and latest `metaData` win. For each `txn` app id, the latest version wins. A logical file is identified by its `path` together with the id of its deletion vector (DV), or none, and for each logical file only the newest `add` or `remove` counts. The snapshot is the `add` set, used by queries, plus the `remove` set, kept only for VACUUM; the two never share a key.

Within one commit, actions are not ordered, so the protocol forbids ambiguity: at most one `add` and at most one `remove` per path, and an `add` and a `remove` in the same commit may not share the same (path, DV) pair. A path may appear in both an `add` and a `remove` with **different** DVs, which is exactly how a delete marks more rows in a file: remove the file with its old DV, add it back with a new one.

**Animation: Replaying three commits (replay.py, real output)**
1. Version 0 sets protocol and metadata and adds f1. Replaying only version 0 gives one live file.
2. Version 1 adds f2 and records the streaming app's progress: stream-a has committed its batch 7.
3. Version 2 removes f1 (it becomes a tombstone), adds f3 and moves stream-a to 8. Queries at version 2 read f2 and f3; VACUUM may later delete f1.
4. Time travel is just replaying fewer versions: snapshot(1) still returns f1 and f2, as long as f1's data file has not been vacuumed.

Two fields matter for streaming. `dataChange` is false when a commit only rearranges data, as compaction does: it removes small files and adds a bigger file with the same rows. Streaming readers tailing the log can skip such commits instead of reprocessing rows. The protocol requires every `add` and `remove` in a commit to share one `dataChange` value.

Statistics drive data skipping, exactly as Iceberg's manifest bounds do. By default Delta collects statistics for the first 32 columns of the schema (`delta.dataSkippingNumIndexedCols`, -1 for all), so column order matters: put the columns people filter on early, or change the setting. String minimum and maximum values are cut at a fixed prefix. When deletion vectors make a file's rows partly invalid, its stats may become **wide** rather than tight: still valid bounds for skipping, but no longer exact.

**Predict:** A table's version 7 contains `{"remove":{"path":"f9",...}}` and version 9 contains `{"add":{"path":"f9",...}}` with no deletion vector. Is `f9` part of the table at version 9? At version 8?

*Answer:* At **version 9, yes**: for each logical file only the newest action counts, and the newest is the `add`. At **version 8, no**: replaying versions 0 to 8 ends with the `remove`. Re-adding a previously removed path is legal, and it is why VACUUM must judge files by the current state, not by old tombstones. The Delta docs note the reverse risk too: `RESTORE` to an old version fails if VACUUM already deleted that version's data files.

> **warn:** Delta collects stats for only the first 32 columns by default. A table whose filter column sits at position 40 gets no file skipping on it, and changing `delta.dataSkippingNumIndexedCols` affects only files written afterwards: existing files keep the stats they were written with until they are rewritten.

> **key:** A Delta commit is an atomic set of actions. Replay keeps the latest protocol, metadata and per-app txn, and for each logical file (path plus DV) only the newest add or remove. Adds are the table; removes are tombstones kept for VACUUM; stats in adds drive data skipping.

**Quiz:** A commit contains an `add` for `p1.parquet` with deletion vector A and a `remove` for `p1.parquet` with no deletion vector. What does it mean?
A. The commit is invalid: a path cannot appear twice
B. Some rows of p1 were deleted: the old logical file (no DV) is replaced by p1 with DV A
C. p1 is deleted from storage
D. p1 is duplicated in the table

*Answer:* B. Some rows of p1 were deleted: the old logical file (no DV) is replaced by p1 with DV A. The logical file key is (path, DV id). Removing (p1, none) and adding (p1, A) swaps in a version of the file whose DV marks some rows deleted, without rewriting the Parquet data.

**Quiz:** Why does the protocol require that all add and remove actions in one commit share the same `dataChange` value?
A. So that streaming readers can skip or process a whole commit as a unit, knowing whether it changed data or only rearranged it
B. Because Parquet requires it
C. So VACUUM can run faster
D. Because commits are limited to one action

*Answer:* A. So that streaming readers can skip or process a whole commit as a unit, knowing whether it changed data or only rearranged it. Readers tailing the log decide per commit whether to process it. Mixing true and false would make a commit half a data change and half a rearrangement, which a reader could not handle correctly without inspecting every file.

## Lesson 9: Keeping the Delta log fast: checkpoints, compaction and cleanup

Replay is simple but grows without bound. A table at version 1,437 that had no checkpoints would need every commit file from 0 to 1,437: 1,438 GETs, plus 2 LISTs since an S3 LIST returns at most 1,000 keys. A streaming job that commits once a minute reaches 1,440 versions in a day. The Delta protocol's answer is the **checkpoint**: a Parquet file containing the complete replayed state at some version, with canceled actions removed and unexpired `remove` tombstones kept. The Delta paper says its clients write one every 10 commits by default.

The read protocol in the Delta paper (VLDB 2020) has five steps:

1. GET `_delta_log/_last_checkpoint`, a small pointer to a recent checkpoint version.
2. LIST the log directory starting at that version. Because versions are zero-padded to 20 digits, lexicographic listing returns them in order; this finds the checkpoint and every newer commit.
3. Rebuild the state from the checkpoint plus the newer JSON commits.
4. Use the per-file statistics to pick the files the query needs.
5. Read those data files, possibly in parallel across a cluster.

`_last_checkpoint` only saves work. If it is stale or missing, step 2 still finds newer files, so a crash while writing a checkpoint can never corrupt the table; the commit was already final when its JSON file appeared.

**Animation: Reading version 1,437 with a checkpoint at 1,430**
1. The log near the end. Commit 1,430 also has a checkpoint: a Parquet file holding the full state as of 1,430.
2. Step 1: _last_checkpoint says 1,430. Step 2: one LIST starting at 1,430 returns the checkpoint and commits 1,431 to 1,437. Older entries are never touched.
3. Step 3: load the checkpoint, then apply the 7 newer commits in order. Total: 10 requests (pointer, LIST, checkpoint, 7 JSON) instead of 1,440.
4. With a checkpoint every 10 commits, the tail is never longer than 9 JSON files, however old the table is.

**Animation: Requests to load version 1,437 (model, computed by script)**
1. Without checkpoints: 1,438 commit GETs plus 2 LISTs, 1,440 requests.
2. With a checkpoint at 1,430: 1 pointer GET, 1 LIST, 1 checkpoint GET and 7 JSON GETs, 10 requests. Simplified: a large checkpoint may be split into several files.

The protocol now defines three kinds of checkpoint:

- **Classic**: `n.checkpoint.parquet`, one file.
- **Multi-part**: `n.checkpoint.o.p.parquet`, p parts. Deprecated: the parts cannot be written atomically, so two racing writers can overwrite each other's parts into an arbitrary mix, and readers must ignore checkpoints with missing parts.
- **V2, UUID-named**: `n.checkpoint.<uuid>.json` or `.parquet`, which holds all non-file actions and may point to **sidecar** files in `_delta_log/_sidecars/` that hold the add and remove actions. A unique name means no two writers can clobber one checkpoint, and sidecars can be reused across checkpoints.

A lighter tool is the **log compaction file** `x.y.compacted.json`, which holds the reconciled actions of commits x to y. The protocol's example compacts commits 4 to 6: an `add` of f3 in commit 5 and its `remove` in commit 6 collapse into a single `remove` of f3, and two `txn` versions collapse into the latest. Readers may use it in place of those commits.

The log also has to shrink. When a checkpoint is written, Delta deletes log entries older than `delta.logRetentionDuration` (default 30 days), keeping the newest checkpoint before the cutoff and everything after it, so every retained version can still be rebuilt. This is separate from data retention: removed data files are deleted by **VACUUM**, which by default keeps files removed within the last 7 days (`delta.deletedFileRetentionDuration`). Time travel to a version needs both its log entries and its data files, so the shorter of the two settings bounds how far back you can go.

Compare Iceberg: each commit rewrites the table metadata JSON, which already lists every snapshot, so a reader never replays history; the cost moves to writers and to the size of that file, which snapshot expiry keeps in check (lesson 16).

**Predict:** A writer crashes after writing `00000000000000001440.checkpoint.parquet` but before updating `_last_checkpoint`, which still says 1,430. What happens to the next reader?

*Answer:* Nothing bad. It reads `_last_checkpoint` (1,430), LISTs from 1,430 and sees the newer checkpoint at 1,440 too, so it may use that one (the protocol says readers should prefer the newest complete checkpoint). Even if it ignored it, the checkpoint at 1,430 plus later commits gives the same state. Checkpoints and the pointer are performance aids; the JSON commits are the truth.

> **warn:** Setting `delta.logRetentionDuration` or the VACUUM retention very low saves little storage and breaks things: time travel and RESTORE stop working past the cutoff, and a streaming reader that falls behind further than the retention can no longer resume from its last processed version.

> **key:** Checkpoints bound replay: load the latest checkpoint via `_last_checkpoint` and one LIST, then apply at most a handful of JSON commits. V2 UUID-named checkpoints with sidecars replace multi-part ones, log compaction files collapse ranges, and log retention plus VACUUM retention bound time travel.

**Quiz:** With checkpoints every 10 commits, at most how many JSON commit files must a reader apply after loading the latest checkpoint?
A. 1
B. 9
C. 10
D. It depends on the age of the table

*Answer:* B. 9. A checkpoint at version 10k covers everything up to it, and the next one appears at 10k + 10. In between, at most 9 newer commits exist: 10k + 1 to 10k + 9.

**Quiz:** Why does the Delta protocol deprecate multi-part checkpoints?
A. Parquet cannot store more than one part
B. They are slower to read than JSON commits
C. Their parts cannot be written atomically, so racing writers can mix parts and readers may see an inaccurate snapshot
D. They cannot hold remove tombstones

*Answer:* C. Their parts cannot be written atomically, so racing writers can mix parts and readers may see an inaccurate snapshot. The protocol lists the problems: no validation before readers can use it, racing writers overwriting each other's parts, no room for optimizations, and a bloated log directory. UUID-named V2 checkpoints avoid all of them.

## Lesson 10: Concurrent writers: conflict detection and isolation levels

Two jobs touch the same Delta table, partitioned by `date`. Job A starts at version 10 and runs `DELETE FROM events WHERE date = '2024-06-01' AND user_id = 7`: it reads the files of that day, finds the rows, and writes replacements. Meanwhile job B appends new rows for `2024-06-01` and commits version 11. A now tries to create version 11, gets "already exists", and must decide: can it commit as version 12 on top of B, or has B invalidated what A read?

Creating the next log file only if absent (or swapping Iceberg's pointer) guarantees one winner per version. Deciding whether the loser may simply retry is **conflict detection**, and its rules define the isolation level.

Delta's docs describe optimistic concurrency in three stages:

1. **Read**: read the latest version and find the files that need to change.
2. **Write**: write all new data files.
3. **Validate and commit**: check whether any commit since the version that was read conflicts with this one. If not, commit as the next version; if so, fail with a concurrent modification exception rather than corrupt the table.

Validation reads the winning commits' actions and compares them with what this transaction read and removed. The docs name the outcomes: `ConcurrentAppendException` (someone added files in a partition this transaction read), `ConcurrentDeleteReadException` (someone removed a file it read), `ConcurrentDeleteDeleteException` (both removed the same file, for example two compactions), `MetadataChangedException` (schema or properties changed), and `ProtocolChangedException`.

**Animation: A DELETE loses a race to an append in its partition**
1. A reads version 10 and scans the 2024-06-01 files to find rows of user 7. It writes rewritten files under fresh names.
2. B appends rows for the same day and commits first: version 11 now exists and adds a file in that partition.
3. A tries to create 11.json; it already exists. A must check what version 11 did before trying 12.
4. Version 11 added f9 to the partition A read. f9 may hold rows of user 7 that A never saw, so A fails with ConcurrentAppendException instead of committing a delete that misses rows.

**Animation: Which pairs can conflict (Delta concurrency docs)**
1. 1 means the pair can conflict, 0 that it cannot. Two blind INSERTs never conflict: neither read anything the other changed.
2. Anything that reads and rewrites files (UPDATE, DELETE, MERGE) can conflict with INSERT and with each other, if they touch the same files or partitions.
3. Compaction (dataChange false) cannot conflict with INSERT, since appends remove nothing it rewrites, but can conflict with row updates and with another compaction of the same files.

"Can conflict" depends on whether the operations touch the same files. The docs' remedy is to make that visible: partition by the columns the operations filter on, and state the partition in the condition. Their example is a MERGE run concurrently for different dates and countries that still conflicts because its join condition does not pin `t.date` and `t.country`, so it may scan the whole table; adding `t.date = '...' AND t.country = '...'` makes the concurrent runs safe.

The Delta paper adds the cost side: a commit is an object-store write taking tens to hundreds of milliseconds, which limits one table to several write transactions per second. Streaming writers batch many files per commit to stay under that.

**Iceberg** expresses the same thing as validations chosen by each operation. The spec: appends need no checks; a replace (such as compaction) must verify that the files it removes are still in the table; a delete of specific files must verify they still exist, while a delete by expression can always be re-applied; schema and partition changes must verify the schema did not change.

For row-level DELETE, UPDATE and MERGE in Spark, the table properties `write.delete.isolation-level`, `write.update.isolation-level` and `write.merge.isolation-level` choose `serializable` (default) or `snapshot`. In Iceberg's Spark write code, serializable validates both that no conflicting data files were added and that no conflicting deletes happened since the scanned snapshot; snapshot validates only the deletes. On an Iceberg table with snapshot isolation, job A would commit and B's new rows for user 7 would survive the delete. Open-source Delta checks at the Serializable level, so A fails; Databricks defaults to WriteSerializable, where the blind append counts as running afterwards and A commits.

Retries are automatic up to a limit: Iceberg's `commit.retry.num-retries` defaults to 4, with waits between 100 ms and 60 s. With a **REST catalog** (lesson 17) a commit is sent as `requirements` plus `updates`: for example, the requirement `assert-ref-snapshot-id` says "the main branch must still point at snapshot S", and the update adds the new snapshot and moves the branch. If a requirement fails, the server answers 409 with `CommitFailedException` and the client may retry; the spec notes that sending changes rather than whole files lets the server resolve some conflicts itself.

**Predict:** Under Iceberg's `snapshot` isolation level for UPDATE, two jobs each run `UPDATE accounts SET balance = balance - 10 WHERE id = 1` from the same starting snapshot, rewriting the same data file. Can both succeed?

*Answer:* **No.** Each UPDATE removes the data file holding id 1 (copy-on-write) or adds a delete for its row (merge-on-read). Snapshot isolation still validates conflicting deletes, so the second commit finds that a file or row it is replacing was already replaced and fails. What snapshot isolation does not check is new data files added by others that match the condition, the append case from the start of the lesson.

> **warn:** Retries hide contention until they don't. Many small concurrent writers on one hot partition (for example several streaming jobs MERGE-ing into today's data) can keep invalidating each other, so commits fail after their retries. Fewer, larger commits, or routing writes to disjoint partitions, fixes it better than raising the retry count.

> **key:** The commit point picks one winner per version; conflict detection decides whether a loser may retry on top of the winner. Blind appends never conflict. Operations that read files conflict when someone else added to or removed from what they read. Serializable checks both; snapshot isolation checks only removals.

**Quiz:** Two Delta compactions start from the same version and both rewrite small files f1 to f5 into one big file. The first commits. What happens to the second?
A. It commits too; compactions never conflict
B. It silently duplicates rows
C. It fails with MetadataChangedException
D. It fails with ConcurrentDeleteDeleteException, since it removes files the first already removed

*Answer:* D. It fails with ConcurrentDeleteDeleteException, since it removes files the first already removed. Both remove f1 to f5. The docs list two concurrent compactions of the same files as the classic cause of ConcurrentDeleteDeleteException. Committing both would duplicate the rows in two big files.

**Quiz:** A Delta MERGE runs concurrently for different dates on a table partitioned by date, yet keeps failing with ConcurrentAppendException. What is the fix the Delta docs recommend?
A. Add explicit predicates on the target's partition column to the merge condition, so each run reads only its own partition
B. Turn off partitioning
C. Increase the retry count
D. Run VACUUM first

*Answer:* A. Add explicit predicates on the target's partition column to the merge condition, so each run reads only its own partition. Without explicit target partition predicates, each MERGE may scan the whole table, so any append anywhere conflicts with what it read. Pinning the partition makes the read sets disjoint.

## Lesson 11: Changing rows in immutable files: copy-on-write versus merge-on-read

A table holds 1 TiB in 2,048 Parquet files of 512 MiB, each with 4,194,304 rows of 128 bytes. A privacy request asks to delete one customer's single row. Parquet files are immutable, so there are only two ways to do it:

- **Copy-on-write (COW)**: rewrite the file containing the row, without it, and commit "remove old file, add new file". Readers see plain files. Cost: 512 MiB written to delete 128 bytes, a write amplification of 4,194,304.
- **Merge-on-read (MOR)**: leave the file alone and commit a small record saying "row 1,203,517 of file X is deleted". Writing costs almost nothing; every reader must now apply that record while scanning, until a later compaction rewrites the file.

The columnar course met this trade in column stores (delta stores, deletion vectors). Table formats make it a per-table, sometimes per-operation, setting.

How many files does a batch of k deleted rows touch? If rows are spread uniformly over F files, each file escapes all k deletes with probability $(1 - 1/F)^k$, so the expected number touched is:

$$
E[\text{files touched}] = F\left(1 - \left(1 - \tfrac{1}{F}\right)^{k}\right)
$$
*With F = 2,048 a script gives: 10 rows touch 10.0 files (5 GiB rewritten under COW), 100 rows touch 97.6 files (48.8 GiB), 1,000 rows touch 791.3 files (395.7 GiB), and 10,000 rows touch 2,032.5 files, almost the whole table.*

**Animation: Copy-on-write bytes rewritten for k scattered row changes**
1. 1 TiB table in F = 2,048 files. Under COW, a few scattered changes already rewrite gigabytes; by about 10,000 changes the whole table is rewritten. Model: rows spread uniformly at random.
2. Smaller files (F = 8,192 files of 128 MiB) cut the cost of a few changes fourfold, but more files mean more metadata and more per-file overhead on every read.
3. Fewer, larger files (F = 512 of 2 GiB) make each touched file more expensive. Under MOR all of these curves become kilobytes of delete records, paid back later at read and compaction time.

Merge-on-read moves cost to readers. After a fraction $p$ of a file's rows are marked deleted, a scan still reads every row and filters, so it reads $1/(1-p)$ bytes per live row; with $p = 0.3$ that is 1.43 times the bytes, plus the work of loading and applying the delete records. Hudi's docs summarise the same trade for their two table types: COW has zero read amplification and the highest write amplification, proportional to the file groups written; MOR's write amplification is proportional to the records changed, and readers pay merge cost proportional to the records changed in the file groups they read. **Compaction** resets the clock: it rewrites files with deletes applied, once, for many changes.

Each format exposes the choice differently:

- **Iceberg**: table properties `write.delete.mode`, `write.update.mode` and `write.merge.mode` are `copy-on-write` (the default) or `merge-on-read` (format v2 and above). Merge-on-read writes delete files: position deletes in v2, deletion vectors in v3 (lesson 12).
- **Delta Lake**: without deletion vectors, a DELETE rewrites whole files. With `delta.enableDeletionVectors`, DELETE, UPDATE and MERGE can mark rows deleted instead; per the docs, support arrived for scans in 2.3.0, DELETE in 2.4.0, UPDATE in 3.0.0 (default from 3.1.0) and MERGE in 3.1.0. Updated rows are written to new files and their old copies marked deleted.
- **Hudi**: a table type chosen at creation, Copy-On-Write or Merge-On-Read (in Spark SQL, the table property `type = 'cow'` or `'mor'`). MOR writes changes to row-based log files next to each base file and merges them at query time or during compaction (lessons 13 and 14).

**Animation: One file group, ten small update batches (illustrative arithmetic)**
1. A 120 MiB base file receives 10 batches of updates, each 2 MiB of changed rows. Under COW every batch rewrites the whole file: 10 x 120 = 1,200 MiB written.
2. Under MOR each batch appends 2 MiB of log, 20 MiB in total, and one compaction rewrites the 120 MiB once: 140 MiB, about 8.6 times less written. Readers merge up to 20 MiB of log until compaction runs.

**Predict:** A nightly batch job recomputes and overwrites whole daily partitions; nothing else changes the table. Should it use copy-on-write or merge-on-read for its writes?

*Answer:* **Neither row-level mode matters much**: replacing whole partitions writes new files and removes old ones; there are no surviving rows to keep, so there is nothing to merge. Row-level modes matter when a change touches a few rows in many existing files. For this job, copy-on-write (the default) keeps reads simplest; merge-on-read would add delete files only if it used DELETE or MERGE on a few rows.

> **warn:** Merge-on-read without compaction slowly degrades every query: delete records pile up, files carry more dead rows, and planners attach more delete files to each data file. Choosing MOR is a commitment to run compaction (lesson 16).

> **key:** Copy-on-write pays at write time by rewriting every touched file; merge-on-read pays at read time by merging small delete or change records, until compaction rewrites files once. Scattered small changes favour MOR; bulk rewrites and read-heavy tables favour COW.

**Quiz:** A table receives 50,000 single-row updates a day, spread randomly over 2,048 large files, and is queried a few times an hour. Which approach fits?
A. Copy-on-write: queries stay fastest, and rewriting is cheap
B. Copy-on-write with smaller files
C. Neither; immutable files cannot be updated
D. Merge-on-read with scheduled compaction: under COW these updates would touch nearly every file daily

*Answer:* D. Merge-on-read with scheduled compaction: under COW these updates would touch nearly every file daily. By the formula, 50,000 scattered changes touch essentially all 2,048 files, so COW would rewrite the whole table every day. MOR writes small records and compaction rewrites files on a schedule.

**Quiz:** In the 1 TiB model with F = 2,048, roughly how much does COW rewrite to change 100 scattered rows?
A. About 50 MiB
B. About 5 GiB
C. About 49 GiB
D. About 1 TiB

*Answer:* C. About 49 GiB. Expected files touched is 2,048 x (1 - (1 - 1/2048)^100), about 97.6, and 97.6 x 512 MiB is about 48.8 GiB.

## Lesson 12: Row-level deletes: position, equality and deletion vectors

Merge-on-read needs a way to say which rows are gone. Iceberg has used three, and the choice matters for both writers and readers. Picture a data file `A` holding orders, and three ways to delete the order with `id = 5`, which sits at row position 812:

- **Position delete**: "file A, position 812". The writer had to find the row first.
- **Equality delete**: "any row with id = 5". The writer did not need to read anything.
- **Deletion vector**: bit 812 set in a bitmap attached to file A.

**Position delete files** (format v2) are ordinary data files with columns `file_path` and `pos`, optionally the deleted `row`, sorted by `file_path` then `pos` so a reader can filter by file and stream positions alongside the scan. One delete file may cover many data files. Version 3 forbids writing new ones.

**Equality delete files** (v2 and v3) store values of one or more columns, listed by id in `equality_ids`. Each row of the delete file is a predicate: a data row is deleted if it equals that row on all delete columns, with null matching null. Writers that cannot afford to look up existing rows, such as streaming upserts from a change log, write these. Readers pay: every older data file in the partition must be compared against the delete set during the scan. The spec's draft v4 forbids writing new equality deletes, and v3 row lineage cannot follow rows updated this way.

**Deletion vectors** (v3) replace position delete files. A deletion vector (DV) encodes the deleted positions of exactly one data file as a bitmap, stored as a `deletion-vector-v1` blob in a **Puffin** file, Iceberg's file format for blobs such as indexes, statistics and DVs that do not fit in manifests ([Puffin spec](https://iceberg.apache.org/puffin-spec/)). Positions are 64-bit, split into a 32-bit key (high bytes) and a 32-bit position within a **Roaring bitmap** per key. At most one DV may exist per data file in a snapshot, so a writer adding deletes must merge them with the existing DV (or position delete files) into a new one.

Which deletes apply to which data files? Sequence numbers (lesson 3) decide, within the same partition:

- A **position delete** or **DV** applies to a data file if it references that file and the data file's sequence number is **less than or equal to** the delete's.
- An **equality delete** applies if the data file's sequence number is **strictly less than** the delete's (and partitions match, or the delete is unpartitioned, making it global).

Why the difference? An upsert of `id = 5` commits, in one snapshot, an equality delete for `id = 5` and a new data file containing the new row with `id = 5`. Both get the same sequence number. "Strictly less" makes the delete hit only the older copy, never the new row written with it. Position deletes use "less than or equal" so a commit can delete rows it added itself.

```
# Which delete files apply to which data files (Iceberg scan rules, one partition)
data = {"A.parquet": 1, "B.parquet": 2, "C.parquet": 3}          # file -> data sequence number
deletes = [  # (name, kind, data sequence number, referenced file or None)
    ("eq-2", "equality", 2, None),
    ("pos-2", "position", 2, "B.parquet"),
    ("eq-3", "equality", 3, None),
]
def applies(kind, dseq, ref, f, fseq):
    if kind == "equality":
        return fseq < dseq                      # strictly older data only
    return ref == f and fseq <= dseq            # same file, same or older commit
for f, fseq in data.items():
    hit = [n for n, k, s, r in deletes if applies(k, s, r, f, fseq)]
    print(f"{f} (seq {fseq}): {hit}")
```
*The spec's scope rules for one partition (seqscope.py).*

```
A.parquet (seq 1): ['eq-2', 'eq-3']
B.parquet (seq 2): ['pos-2', 'eq-3']
C.parquet (seq 3): []
```
*Real output. B, written in the same commit as eq-2, is not hit by eq-2 but is hit by the position delete pos-2 from that commit. C is newer than every delete.*

**Animation: A Delta deletion vector (the protocol's inline example)**
1. The Delta protocol's inline DV example decodes to row indexes 3, 4, 7, 11, 18 and 29 of one data file. Here are positions 0 to 29 as bits.
2. A scan reads the data file as usual and drops rows whose bit is set, turning the bitmap into a selection vector. cardinality = 6 is stored in the descriptor.
3. Deleting row 9 later means a new DV with 7 bits: the commit removes (file, old DV) and adds (file, new DV). The data file is never rewritten.

**Delta Lake**'s deletion vectors work the same way at the protocol level. An `add` action may carry a `deletionVector` descriptor: `storageType` is `u` (a file in the table directory whose name derives from a UUID), `p` (an absolute path) or `i` (inline in the log, encoded with Z85, a JSON-friendly Base85); plus `offset`, `sizeInBytes` and `cardinality`, the number of rows it removes. Small DVs can live inside the commit itself; larger ones go into `deletion_vector_<uuid>.bin` files, which may hold DVs for many data files.

Statistics need care: with a DV present, `numRecords` must count the physical rows in the file, not the live ones, and min and max values may now be **wide** (still valid bounds, flagged with `tightBounds: false`). Delta applies DVs physically when files are rewritten: by OPTIMIZE, by a DML command with DVs disabled, or fully with `REORG TABLE ... APPLY (PURGE)`.

**Predict:** An Iceberg v2 table receives a stream of upserts written with equality deletes, and compaction never runs. After a month, why are queries slow even on partitions that changed little?

*Answer:* Every equality delete applies to **all older data files in its partition** (or to the whole table if unpartitioned), so a scan must check each row of those files against every applicable delete set, typically by loading the delete keys into a hash set. The number of delete files and keys only grows. Column bounds can let a planner skip delete files whose value ranges cannot match a query's filter, but a plain scan of a partition pays for all of them. Compacting (rewriting data files with deletes applied, or converting equality deletes into position deletes or DVs) is the cure.

> **warn:** At most one deletion vector per data file per snapshot. Two concurrent merge-on-read deletes on the same file each produce a new DV that replaces the old one, so they conflict (lesson 10); one must retry and merge both sets of positions.

> **key:** Position deletes and DVs name rows by file and position and apply to data with sequence number less than or equal to theirs; equality deletes name rows by value and apply only to strictly older data. DVs (Iceberg v3, Delta) are one Roaring bitmap per data file and are cheapest to read; equality deletes are cheapest to write and costliest to read.

**Quiz:** In one Iceberg commit (sequence number 9), a writer adds data file N with a new row `id = 42` and an equality delete for `id = 42`. Data file M (sequence 4) holds the old `id = 42`. Which rows survive a scan?
A. Neither copy
B. Only the old row in M
C. Only the new row in N
D. Both copies

*Answer:* C. Only the new row in N. The equality delete applies to data files with sequence number strictly less than 9, so it deletes the row in M and spares N. This is exactly the upsert pattern the rule was designed for.

**Quiz:** A Delta `add` action has a deletion vector with cardinality 30,000, and stats with numRecords 1,000,000. How many rows does a scan of this logical file return, before any query filter?
A. 1,000,000
B. 970,000
C. 30,000
D. It cannot be known without reading the file

*Answer:* B. 970,000. numRecords must be the physical row count when a DV is present, and cardinality is the number of rows the DV removes: 1,000,000 - 30,000 = 970,000 live rows.

## Lesson 13: Hudi's model: a timeline of actions over file groups

Hudi was built at Uber for a specific job: keep a lake table in step with a stream of inserts and **updates** to keyed records, such as trip states changing every few minutes. Its design starts from records with keys rather than from files. Picture one partition of an `orders` table with one **file group** `fg1`: at 10:05 a compaction produced a Parquet **base file** with 1,000,000 orders; since then, a few small writes added **log files** of changed orders. A query at 10:12 that wants the latest state must merge the base file with those logs.

The storage layout, from Hudi's [storage layouts docs](https://hudi.apache.org/docs/storage_layouts):

- A table lives under a base path, optionally split into partition directories.
- Within a partition, records are grouped into **file groups**, each identified by a file id. Once a record key is written to a file group it stays there (only clustering or a cross-partition update moves it).
- A file group has **file slices**. A slice is a base file (Parquet, ORC, HFile, and in recent releases Lance are supported) written by one commit, plus the log files written by later commits before the next base file.
- Old slices remain until the **cleaner** deletes them, which is how Hudi gives readers multiple versions (MVCC, multi-version concurrency control: each reader keeps using the slices of the version it started with).

In a **Copy-On-Write** table, every update to a file group writes a new slice with a new base file and no logs. In a **Merge-On-Read** table, updates append log files to the current slice, and a **compaction** later merges them into a new base file, starting a new slice.

**Animation: File group fg1 in a merge-on-read table**
1. Slice 1: base file b@10:00. Two delta commits append log files l1 and l2 with updated orders. A snapshot query merges b@10:00 with l1 and l2.
2. A compaction planned at 10:05 merges base and logs into a new base b@10:05: slice 2 begins. Writes that arrive meanwhile go to new log files in slice 2.
3. A read-optimized query reads only the latest base file, b@10:05: fast pure columnar reads, but it misses l3 and later updates.
4. A snapshot query merges b@10:05 with l3 and l4, giving the freshest state. Once no reader needs slice 1, the cleaner deletes its three files.

Every change to the table is an **action** on the **timeline**, Hudi's commit log under `.hoodie/timeline/`. Action types include `COMMIT` (a write into base files), `DELTA_COMMIT` (a write into a merge-on-read table, possibly only into logs), `REPLACE_COMMIT` (replace whole file groups, used by insert-overwrite and clustering), `COMPACTION`, `LOGCOMPACTION`, `CLUSTERING`, `CLEANS`, `INDEXING`, `ROLLBACK`, `SAVEPOINT` and `RESTORE`.

Each action has a **requested instant**, which acts as its transaction id, a **completed instant**, and a state: REQUESTED, then INFLIGHT, then COMPLETED. Each transition writes a file named `<requested instant>.<action>.<state>`, and completion writes `<requested>_<completed>.<action>`; the action's state is the highest one recorded. A reader builds its view from completed actions only, so the files of an inflight write, or of a crashed one, are ignored; a `ROLLBACK` action later removes their partial files.

**Animation: Actions on the timeline (illustrative times in minutes)**
1. A writer runs delta commits; each is an interval from requested to completed instant. Readers see a commit's log files only after it completes.
2. A compaction is requested at minute 8 with an immutable plan (which file groups to merge), then runs in the background while writes continue.
3. A write crashes while inflight: no completed file appears, so no reader ever sees its files. A rollback action later deletes the partial files.
4. After the compaction completes, the cleaner removes slices no longer needed under its retention policy. Ordering actions by completed instant gives the serial order of writes.

Instant times must be unique and increase across all processes. Hudi's docs borrow Spanner's TrueTime idea: a process generates a time while holding a distributed lock and waits out the maximum expected clock drift, so every new instant is greater than every earlier one. Because Hudi targets transactions longer than a second, it can afford an uncertainty window over 100 ms.

The timeline must stay small to be read often. Hudi 1.x keeps recent actions in the **active timeline** and archives older completed ones into an LSM-tree-structured **timeline history** of Parquet files under `.hoodie/timeline/history/`; by default the active timeline keeps between 20 and 30 instants (`hoodie.keep.min.commits`, `hoodie.keep.max.commits`). File listings and column statistics come from the **metadata table** (`.hoodie/metadata/`), an internal merge-on-read Hudi table, so planners avoid listing directories or opening every footer.

Hudi offers more query types than the other formats, all from the same files:

- **Snapshot**: the latest committed state; for MOR it merges base and log files.
- **Read optimized** (MOR only): base files only; faster, but only as fresh as the last compaction.
- **Time travel**: the table as of an earlier instant.
- **Incremental**: only records changed after a given instant, as latest values or as change data capture with before and after images (lesson 15).

The **cleaner** bounds history: its default policy `KEEP_LATEST_COMMITS` retains the file slices needed by the last `hoodie.clean.commits.retained` commits (default 10), which, as the docs note, also sets how far back incremental queries can reach. A `SAVEPOINT` protects chosen slices from cleaning for recovery or long-term time travel.

**Predict:** A dashboard on a Hudi MOR table uses read-optimized queries. Compaction runs every hour. The team complains the dashboard is up to an hour stale. Why, and what are the two fixes?

*Answer:* Read-optimized queries read only base files, and new data lives in log files until compaction folds it in, so freshness equals the compaction interval. Fix 1: switch the dashboard to **snapshot** queries, which merge logs at read time (fresher, a bit slower). Fix 2: compact more often, at least for the newest partitions, as Hudi's docs suggest, at the cost of more rewriting.

> **warn:** Do not mix up Hudi's two kinds of compaction. Data compaction merges log files into a new base file; log compaction merges several small log files into one larger log file within the same slice. Rewriting files into fewer, better-sorted ones, which Iceberg and Delta call compaction or optimize, is what Hudi calls clustering.

> **key:** Hudi stores records in file groups whose slices are a base file plus log files. A timeline of actions with requested, inflight and completed states is the commit log; readers see completed actions only. MOR tables offer fresh snapshot queries (merge logs) or fast read-optimized queries (base files only).

**Quiz:** A Hudi writer's process dies after writing log files for instant t42 but before t42 reached COMPLETED. What does a snapshot query see?
A. The new log files, since they are in the file group
B. Nothing from t42: readers use only completed actions, and a rollback later removes the partial files
C. An error until someone repairs the table
D. Half of t42's records

*Answer:* B. Nothing from t42: readers use only completed actions, and a rollback later removes the partial files. Visibility comes from the timeline. Without a completed instant, t42's files are not part of any committed slice view; a ROLLBACK action cleans them up.

**Quiz:** In a merge-on-read table, which query type can be stale even right after a successful write?
A. Read optimized
B. Snapshot
C. Time travel to the latest instant
D. Incremental from the previous instant

*Answer:* A. Read optimized. Read-optimized queries ignore log files, so a write that only appended to logs is invisible to them until compaction produces a new base file.

## Lesson 14: Upserts in Hudi: record keys, indexes, merge modes and writers

An upsert batch arrives: 10,000 changed orders, each with a **record key** `order_id`. For each record the writer must answer one question before writing anything: is this key already in the table, and if so, in which file group? Without an answer it would have to compare the batch against every file. Hudi's docs make this the job of an **index**: a mapping from record key (plus partition path, for non-global indexes) to a file id. Since a key stays in its file group once written, the mapping rarely changes.

The `UPSERT` operation, Hudi's default write operation, proceeds in steps: look up the index to **tag** each incoming record as an insert or an update; route updates to their file groups and pack inserts into new or undersized file groups (file sizing); write base or log files; then complete the commit on the timeline. Per the docs, an upsert table never shows duplicate keys.

**Animation: The upsert path**
1. A batch of keyed records arrives. Each record carries its record key and, usually, an ordering field such as updated_at.
2. Index lookup tags each record: keys already in the table are updates and get their file group's id; unknown keys are inserts.
3. Updates go to their file groups: a new slice under COW, new log files under MOR. Inserts are packed into small existing file groups or new ones, to keep files near the target size.
4. The write becomes visible when its action completes on the timeline; the metadata table's file listing and indexes are kept in sync with it, since the two timelines are linked.

Hudi offers several index types, with different costs:

- **Simple** (the default on Spark): join the incoming keys with keys read from the table's files. Needs keys unique within a partition.
- **Bloom**: prune candidate files by their minimum and maximum record key, then test Bloom filters, stored in Parquet footers or centrally in the metadata table's `bloom_filter` partition. Range pruning suits keys with a time-ordered prefix.
- **Record index**: an explicit key-to-location map in the metadata table's `record_index` partition, hash-sharded across file groups. The global variant enforces uniqueness across all partitions; the partitioned variant (since 1.1.0) only within one.
- **Bucket**: hash the key into a fixed number of buckets, each a file group, so no lookup is needed at all; a consistent-hashing variant can resize buckets through clustering.

**Global** indexes find a key in any partition, so a record whose partition value changes can move rather than be duplicated; non-global ones are cheaper but guarantee uniqueness only within a partition.

When an incoming record and a stored record share a key, which one wins? Hudi's **merge modes** decide ([record merging docs](https://hudi.apache.org/docs/record_merger)). `COMMIT_TIME_ORDERING` keeps the record from the latest write, which is right when the input arrives in strict order, for example a database change log ordered by log sequence number. `EVENT_TIME_ORDERING` keeps the record with the highest value of a configured **ordering field** (historically the *precombine* field), so a late, older change cannot overwrite a newer one. Per the docs, if you configure no ordering field the mode defaults to commit time; if you configure one it defaults to event time. A `CUSTOM` mode plugs in your own merger.

```
# Two change records for order 42 arrive out of order (event time = updated_at)
base = {"42": {"status": "created", "updated_at": 100}}
commits = [  # commit order on the timeline
    [{"key": "42", "status": "paid",    "updated_at": 300}],   # commit 1
    [{"key": "42", "status": "pending", "updated_at": 200}],   # commit 2 (late, older event)
]
def merge(mode):
    t = {k: dict(v) for k, v in base.items()}
    for batch in commits:
        for r in batch:
            old = t.get(r["key"])
            if mode == "COMMIT_TIME_ORDERING" or old is None or r["updated_at"] >= old["updated_at"]:
                t[r["key"]] = {"status": r["status"], "updated_at": r["updated_at"]}
    return t["42"]
for mode in ["COMMIT_TIME_ORDERING", "EVENT_TIME_ORDERING"]:
    print(f"{mode:21}: {merge(mode)}")
```
*Two changes to order 42 arrive in the wrong order (hudimerge.py, a toy merger).*

```
COMMIT_TIME_ORDERING : {'status': 'pending', 'updated_at': 200}
EVENT_TIME_ORDERING  : {'status': 'paid', 'updated_at': 300}
```
*Real output. Commit-time ordering lets the late, older event move a paid order back to pending, the docs' own example of state jumping back in time. Event-time ordering keeps paid.*

Multiple writers need coordination. With **optimistic concurrency control**, Hudi checks conflicts at file level: writers touching disjoint file groups both succeed; if they overlap, one fails. A **lock provider** guards the short critical sections; options include ZooKeeper, Hive Metastore, DynamoDB, and a storage-based provider that keeps the lock under `.hoodie/` with no external service. The plain file-system lock provider is not for production and not supported on S3 or GCS. Table services such as compaction and cleaning can run asynchronously in the writer's process without an external lock service.

**Non-blocking concurrency control** (NBCC) lets several writers write into the same file groups of a MOR table at once; a lock is needed only to write the commit metadata, completion time gives the serial order, and readers and the compactor resolve conflicts by merging. The docs say NBCC currently works only with the simple or partition-level bucket index.

**Predict:** Two Flink jobs write updates for the same orders into one Hudi MOR table with NBCC and event-time ordering. Job A's write of order 42 (updated_at 300) completes after job B's write (updated_at 200). What does a snapshot query return for order 42?

*Answer:* The `updated_at 300` version. Both writes land as log records in order 42's file group without blocking each other. At read time (or at compaction) the merger applies event-time ordering and keeps the record with the larger ordering value. Here that is also the later commit, but the answer would be the same if A had completed first: event-time ordering does not depend on which commit finished last.

> **warn:** Plain `INSERT` and `BULK_INSERT` skip the index lookup for speed, and with multiple writers Hudi's docs say the table might contain duplicate keys even with deduplication enabled. Use `UPSERT` when keys must stay unique.

> **key:** Hudi upserts tag each record through an index from record key to file group, write updates into that group and inserts into new or small groups, then complete the action on the timeline. Merge modes decide which version of a key wins: by commit order or by an ordering field.

**Quiz:** Change records from two microservices about the same orders arrive out of order. Which Hudi configuration keeps an older status change from overwriting a newer one?
A. COMMIT_TIME_ORDERING with no ordering field
B. BULK_INSERT
C. EVENT_TIME_ORDERING with an ordering field such as updated_at
D. A larger cleaner retention

*Answer:* C. EVENT_TIME_ORDERING with an ordering field such as updated_at. Event-time ordering compares the ordering field and keeps the higher value, ignoring late older changes. Commit-time ordering trusts arrival order, which is wrong here.

**Quiz:** A table's record keys are random UUIDs. Why is a Bloom index with key-range pruning a poor fit?
A. Bloom filters cannot store strings
B. Range pruning works only for MOR tables
C. UUIDs collide too often
D. Every file's min and max keys span almost the whole key space, so range pruning removes nothing and many Bloom filters must be checked

*Answer:* D. Every file's min and max keys span almost the whole key space, so range pruning removes nothing and many Bloom filters must be checked. The docs note range pruning helps when keys have a monotonically increasing prefix such as a timestamp. With random keys every file's range overlaps every key; a record index or bucket index avoids that.

## Lesson 15: Incremental reads, change feeds and idempotent writes

A downstream job builds a daily summary from an `orders` table with a billion rows. Yesterday it processed the table up to version 41; since then three commits added 2 million rows and updated 50,000. Rescanning a billion rows to find those changes would be absurd. Because every format keeps an ordered history of commits, each can answer "what changed between version 41 and now?" from metadata. They differ in **how much** they can tell you: only appended files, row-level changes with before and after images, or the latest value per key.

**Delta Lake** readers can tail the log: each commit lists the files it added and removed, and commits with `dataChange: false` (compaction) can be skipped. That is how a Delta table works as a streaming source.

For row-level changes, **Change Data Feed** (CDF) is opt-in via `delta.enableChangeDataFeed = true` and records changes only from then on. Each change row carries `_change_type`, one of `insert`, `update_preimage`, `update_postimage` or `delete`, plus `_commit_version` and `_commit_timestamp`. For UPDATE, DELETE and MERGE, writers store change rows in `cdc` files under `_change_data/`; insert-only commits and whole-partition deletes need none, since the changes can be computed from the log. Reading is `SELECT * FROM table_changes('orders', 42, 44)`, with both ends inclusive. VACUUM deletes old change files too, so the feed only reaches back as far as retention allows.

**Iceberg** offers two levels. Spark's **incremental read** returns rows from data files appended between `start-snapshot-id` (exclusive) and `end-snapshot-id` (inclusive); the docs say it handles only append snapshots, not replace, overwrite or delete. For full changes, the `create_changelog_view` procedure builds a view over a snapshot range with metadata columns `_change_type` (`INSERT`, `DELETE`, `UPDATE_BEFORE`, `UPDATE_AFTER`), `_change_ordinal` and `_commit_snapshot_id`. Given `identifier_columns`, it pairs a delete and an insert of the same key in one snapshot into an update. Format v3's **row lineage** adds `_row_id` and `_last_updated_sequence_number` to every row, so engines can tell which rows changed since a sequence number without diffing values.

**Hudi** was designed around this. An **incremental query** with a begin instant returns, per record key, the latest value of every record written after that instant (`latest_state`), or with `cdc` format the inserts, updates and deletes with before and after images. Hudi's docs add an ordering guarantee for multiple writers: incremental queries will not expose completed commits that follow a still-inflight commit, so consumers never skip data that lands late.

**Animation: Three ways to read versions 42 to 44 (illustrative)**
1. Versions 42 to 44 since the consumer's last run: an append, a MERGE that updates some rows, and a compaction that only rearranges files.
2. Append-only incremental read (Iceberg's start-snapshot-id read): only v42's new rows. It silently skips non-append snapshots, so the MERGE's updates never appear.
3. Change feed (Delta CDF, Iceberg changelog view, Hudi cdc): v42 inserts plus v43 pre and post images of each updated row. v44 changed no data, so it contributes nothing.
4. Latest state per key (Hudi latest_state): one row per changed key with its newest value, convenient for upserting into another table.

The other direction matters as much: a streaming job writing **into** a table must not add a batch twice when it restarts after a crash. Exactly-once output needs two things: a source that can replay a batch, and a sink that is transactional or **idempotent** (writing the same batch twice has the same effect as writing it once). Delta builds the idempotent part into the protocol with the `txn` action, an `(appId, version)` pair committed atomically with the data. The protocol describes how the Spark Structured Streaming sink uses it:

1. Record in its own write-ahead log the data of batch n.
2. Read the table's latest `txn` version for its `appId`. If it is already n or more, the batch was committed before the crash: skip it.
3. Otherwise write the data files.
4. Commit the files and `txn(appId, n)` in one log entry.

Because step 4 is atomic, the data and the progress marker can never disagree.

**Animation: A crash between commit and acknowledgement, then a replay**
1. The sink writes batch 8's files, then commits them together with txn(stream-a, 8) as version 52.
2. The job crashes before recording locally that batch 8 is done. After restart it replays batch 8 from the source.
3. Before writing, it reads the latest txn version for stream-a from the table: 8. Batch 8 is already in the table, so it skips to batch 9. No duplicate rows.

**Predict:** An Iceberg downstream job uses the append-only incremental read. Upstream starts running a nightly MERGE that updates rows. What happens to the downstream job?

*Answer:* It silently misses every update. The incremental read returns only files added by append snapshots: Iceberg's incremental append scan skips any other snapshot in the range, such as the MERGE's overwrite, without raising an error. The job must move to a changelog view (which can report `UPDATE_BEFORE` and `UPDATE_AFTER` with identifier columns) or recompute affected partitions. Picking an incremental method means knowing which operations upstream will run.

> **warn:** Change feeds live only as long as history does. Delta's `_change_data` files are deleted by VACUUM, Iceberg changelogs need the snapshots in the range not yet expired, and Hudi's incremental reach is bounded by its cleaner retention. A consumer that pauses longer than retention must fall back to a full reload.

> **key:** Ordered commits make incremental processing cheap: read only the commits after your last position. Know the level you get (appended files, row changes with before and after images, or latest state per key), and make writes idempotent by committing progress markers atomically with data, as Delta's txn action does.

**Quiz:** A Delta streaming sink restarts and the table's latest `txn` for its appId is 17. It is about to write batch 17 again. What does it do?
A. Skips batch 17, since the table already contains it, and continues with batch 18
B. Writes batch 17 again, then deduplicates later
C. Deletes version 17 and rewrites it
D. Fails, because txn versions must decrease

*Answer:* A. Skips batch 17, since the table already contains it, and continues with batch 18. Step 2 of the protocol's sink procedure: if the recorded version is at least the batch being written, the data is already in the table, so the sink moves to the next batch.

**Quiz:** Which Delta CDF `_change_type` values does a single-row UPDATE produce?
A. insert and delete
B. delete only
C. update only
D. update_preimage and update_postimage

*Answer:* D. update_preimage and update_postimage. CDF records the row before the update as `update_preimage` and after it as `update_postimage`; inserts and deletes have their own types.

## Lesson 16: Table maintenance: small files, compaction, expiry and orphans

A streaming job writes 1 GiB an hour into a table, commits every 60 seconds, and runs 8 writer tasks that each produce one file per commit. A short script gives the consequences: 1,440 commits and 11,520 files a day, averaging 2.13 MiB each; after 30 days, 345,600 files. Every query now opens hundreds of thousands of tiny files, every file adds a manifest entry or log action to read during planning, and object-store request costs scale with file count, not bytes (the object storage course priced this). Table formats make writing cheap and safe; keeping the table fast is a separate, ongoing job called **maintenance**.

**Animation: One day of streaming writes, before and after compaction**
1. Raw: 11,520 files of about 2.13 MiB per day (1,440 commits x 8 tasks).
2. Compacted to the 512 MiB default target: the same 24 GiB fits in 48 files, 240 times fewer objects to open, list and track. Data is unchanged; only layout differs.

**Compaction** rewrites many small files into fewer large ones in a commit that removes the inputs and adds the outputs with the same rows. It is safe to run beside writers because it is just another optimistic commit, validated so that it fails if a concurrent operation removed one of its inputs (lesson 10).

- **Iceberg**: the `rewrite_data_files` procedure. Strategy `binpack` (default) or `sort`, where the sort order can be the table's, explicit columns, or `zorder(c1, c2)`; output files target `write.target-file-size-bytes`, 512 MB by default; a file group with at least 5 files (`min-input-files`) is rewritten. Related procedures rewrite position delete files and **rewrite manifests** to regroup metadata so files queried together share manifests.

- **Delta Lake** ([optimizations docs](https://docs.delta.io/latest/optimizations-oss.html)): `OPTIMIZE table [WHERE partition predicate]` bin-packs small files, and the docs call this idempotent; `OPTIMIZE ... ZORDER BY (col)` clusters rows by a Z-order curve to tighten per-file min and max (the columnar course drew why), is not idempotent, and loses effect with each extra column. Commits from OPTIMIZE carry `dataChange: false`.
- **Hudi**: **clustering** rewrites file groups with a new sort order or layout (a `REPLACE_COMMIT`), MOR **compaction** merges logs into base files, and writers size files automatically during upserts by packing inserts into small file groups.

Old versions must also be forgotten, or storage only grows. Each format separates "drop history from metadata" from "delete files nobody references":

- **Iceberg** `expire_snapshots` removes snapshots older than `older_than` (default 5 days ago, from `history.expire.max-snapshot-age-ms`) while keeping at least `retain_last` (default 1), then deletes data and manifest files that no remaining snapshot needs. Old `metadata.json` files are kept unless `write.metadata.delete-after-commit.enabled` is set (default false), which keeps the last `write.metadata.previous-versions-max` (default 100).
- **Delta** `VACUUM` deletes data files removed from the table longer ago than the retention threshold, default 7 days; log files are cleaned separately after checkpoints, default 30 days.
- **Hudi**'s **cleaner** deletes old file slices (by default keeping those needed by the last 10 commits), and **archival** moves old instants out of the active timeline.

**Animation: Expiring snapshots: what may be deleted**
1. Five snapshots. Compaction in S3 replaced f1 and f2 with m; S4 and S5 appended f5 and f6. f1 and f2 are still live in S1 and S2.
2. expire_snapshots with older_than between S2 and S3: S1 and S2 leave the metadata. Time travel to them is no longer possible.
3. Files that were live only in expired snapshots, f1 and f2, are now deleted. f3 is still live in S3 to S5 and stays. Only after this step does compaction actually save storage.

**Orphan files** are files in the table's location that no metadata references at all: data from failed or abandoned writes, or metadata files that fell out of tracking. Expiry cannot find them, because it starts from metadata. Iceberg's `remove_orphan_files` lists the table location and deletes files older than `older_than` (default 3 days) that no metadata mentions. Delta's VACUUM also deletes untracked files in the table directory (it skips directories starting with `_`, so do not keep foreign files under the table path).

Both docs carry the same warning: a file being written right now by an in-progress job is unreferenced too. If the cleanup's age threshold is shorter than the longest write, it deletes files a writer is about to commit, and the commit then points at missing data. Iceberg adds a subtler trap: matching is by path string, so if the same file is reachable under a different URI (a changed HDFS authority, say), live files look orphaned.

**Predict:** To save storage, a team runs Delta `VACUUM table RETAIN 0 HOURS` (after disabling the safety check) every hour while a 3-hour batch job is writing. What can go wrong?

*Answer:* VACUUM deletes files that are not referenced by the current table version. The batch job's freshly written data files are not referenced until its commit at the end, so VACUUM may delete them; the commit then references missing files and readers fail. Concurrent readers of an older version also lose files mid-query. The Delta docs recommend at least 7 days and an interval longer than the longest running transaction and the longest stream lag.

> **warn:** Compaction alone does not free storage: the replaced files stay live in older snapshots until those snapshots are expired or the files vacuumed. And expiry alone does not catch orphans. A healthy schedule runs all three: compact, expire, then remove orphans with a safe age threshold.

> **key:** Maintenance is part of running a table: compact small files (and sort or Z-order when queries filter on non-partition columns), rewrite manifests when planning slows, expire old snapshots or vacuum removed files to reclaim space, and remove orphans with an age threshold longer than any write.

**Quiz:** After `rewrite_data_files` compacted 1,000 small files into 4 big ones, the bucket's storage did not shrink at all. Why?
A. Compaction failed silently
B. Object storage never deletes files
C. The old files are still live in earlier snapshots; they are deleted only when those snapshots expire
D. Compaction duplicates data by design

*Answer:* C. The old files are still live in earlier snapshots; they are deleted only when those snapshots expire. Compaction is a commit that removes files from the current snapshot only. Older snapshots still reference them for time travel, so the files remain until expire_snapshots removes those snapshots and deletes unreferenced files.

**Quiz:** Iceberg's `remove_orphan_files` defaults to deleting only files older than 3 days. What is this threshold protecting?
A. Snapshots needed for time travel
B. Files of writes still in progress, which are not yet referenced by any metadata
C. Manifest lists
D. The catalog pointer

*Answer:* B. Files of writes still in progress, which are not yet referenced by any metadata. In-progress writes produce unreferenced files that will be committed later. The docs warn that a retention interval shorter than the time a write takes can corrupt the table.

## Lesson 17: Catalogs, protocol versions and moving between formats

Three questions come up the moment a second engine or a second team touches a table. Where is the table, by name? Can my engine version read it? Can engines that speak a different format read it too? The answers are the **catalog**, the format's **versioning** rules and the **interoperability** tools.

A **catalog** maps a table name such as `prod.sales.orders` to the table's current state. For Iceberg it is part of correctness: the catalog holds the pointer that each commit swaps. Hive Metastore, cloud catalogs and others filled this role through engine-specific plugins, which, as Iceberg's REST catalog page explains, meant each catalog had to be reimplemented for each language and engine.

The **REST catalog protocol** is an OpenAPI specification any catalog can implement and any client can call. Commits are sent as changes, `requirements` plus `updates` (lesson 10), which lets the server check requirements and resolve some conflicts itself, write the root metadata, and offer features such as multi-table commits (`POST /v1/{prefix}/transactions/commit`), server-side scan planning, and **credential vending** or remote signing, so the catalog, not each client, controls access to the table's storage.

**Animation: An Iceberg commit through a REST catalog**
1. The client loads the table and gets its metadata, including that branch main points at snapshot 41, plus storage credentials.
2. It writes data files and manifests directly to object storage, then sends the commit: requirement main = 41; updates add snapshot 42 and set main to 42.
3. Another writer got there first: main is 42 already. The requirement fails and the catalog answers 409 CommitFailedException.
4. The client reloads, validates its change against the new snapshot, and retries with assert main = 42. The catalog writes the new metadata and moves the pointer.

Delta Lake, designed to need no catalog, now also has **catalog-managed tables**. With this table feature, the catalog becomes the source of truth for whether a commit succeeded. A client writes its proposed commit as a **staged commit** `_delta_log/_staged_commits/<version>.<uuid>.json` (or sends it inline), the catalog **ratifies** version v only after v - 1 and at most once, and ratified commits are later **published** as ordinary `_delta_log/<v>.json` files, in order. Readers must ask the catalog for ratified but unpublished commits, and the protocol states that file-system-only access to such tables is not supported. Because publishing happens after the fact, these tables must use in-commit timestamps rather than file modification times for time travel.

**Versioning** decides who can read a table. Iceberg has **format versions**: v1 analytic tables, v2 row-level deletes, v3 new types (variant, geometry, nanosecond timestamps), default values, row lineage, deletion vectors and encryption keys; v4 is under development and not adopted. The version number goes up only when older readers would misread newer features, and a table may stay on an older version so more engines can read it.

Delta uses a `protocol` action with `minReaderVersion` and `minWriterVersion`, and from reader version 3 and writer version 7, explicit lists of **table features** such as `deletionVectors`, `columnMapping`, `typeWidening` or `v2Checkpoint`. A client must implement every listed reader feature to read and every writer feature to write. A feature can be **supported** (listed) without being **active** (its property turned on). Enabling deletion vectors, for example, upgrades the protocol, and the Delta docs warn that clients without DV support then cannot read the table; Delta 4.0 added `ALTER TABLE ... DROP FEATURE deletionVectors` to remove it again.

**Animation: One copy of data, metadata for two formats**
1. A Delta table: Parquet files plus _delta_log. Delta engines read it natively.
2. UniForm: after each Delta commit, Iceberg metadata for the same files is generated asynchronously. Iceberg engines read through it; no data is copied.
3. XTable generalises the idea: read one format's metadata and write another's, in any direction, keeping one primary format for writes.
4. The catch: metadata translates only what every format can express. Features one side lacks, such as Delta deletion vectors for UniForm Iceberg with IcebergCompatV2, must be off or purged.

Because all three formats keep data in Parquet and differ only in metadata, translation is possible. **Delta UniForm** generates Iceberg metadata (and, in preview, Hudi metadata) asynchronously after each Delta commit. Per the docs it needs column mapping, the `IcebergCompatV2` writer feature, reader version 2 or more and writer version 7, and a Hive Metastore catalog; the protocol's IcebergCompatV2 rules also require deletion vectors to be inactive, so tables with DVs are first rewritten with `REORG TABLE ... APPLY (UPGRADE UNIFORM(ICEBERG_COMPAT_VERSION=2))`.

**Apache XTable** (incubating, formerly OneTable) translates metadata in any direction between Hudi, Delta and Iceberg, writing each format's metadata under the table path. Its [features and limitations page](https://xtable.apache.org/docs/features-and-limitations) states the main limit: only copy-on-write or read-optimized views are synced, so Hudi log files and Delta or Iceberg deletion vectors are not carried over.

How do you choose? Start from what the projects themselves emphasise, then check your engines' support:

- **Iceberg**: engine-neutral spec and REST catalog, hidden partitioning and partition evolution, schema evolution by id, broad multi-engine support.
- **Delta Lake**: a self-contained log that is simple to operate from Spark, rich table features (deletion vectors, change data feed, clustering), and now catalog-managed commits.
- **Hudi**: record keys, indexes and merge-on-read for upsert-heavy and change-data-capture ingestion, incremental queries, and built-in table services.

In practice the deciding factors are usually which engines and catalog you already run, and whether your workload is mostly appends and batch rewrites or a high rate of keyed updates.

**Predict:** A team enables Delta deletion vectors on a table that is also read by an older Delta client and by Iceberg engines through UniForm. What breaks?

*Answer:* Both readers. Enabling DVs upgrades the protocol to reader version 3 with the `deletionVectors` reader feature, which the docs warn makes the table unreadable to clients without DV support. And UniForm's IcebergCompatV2 requires deletion vectors to be inactive, so the feature cannot be on while UniForm Iceberg is. With IcebergCompatV2, the team must pick: keep DVs and drop UniForm, or keep compatibility and use copy-on-write deletes.

> **warn:** Upgrading a table's format version or adding a reader feature is a one-way door for older clients. Before enabling a feature, inventory every engine and library version that reads the table, including ad hoc tools and other teams' jobs.

> **key:** The catalog names tables and, for Iceberg and catalog-managed Delta, owns the commit point; the REST protocol standardises it. Format versions and table features gate which clients may read and write. Interop tools translate metadata over one copy of Parquet, limited to features every side supports.

**Quiz:** A Delta table's protocol lists `deletionVectors` in readerFeatures, but `delta.enableDeletionVectors` is false. Which statement is true?
A. The feature is supported but not active: writers must not add new DVs, yet readers must still handle any DVs already in the table
B. Readers may ignore DVs because the property is off
C. The table is corrupt
D. Old clients can read it because the property is off

*Answer:* A. The feature is supported but not active: writers must not add new DVs, yet readers must still handle any DVs already in the table. Supported means listed; active means the property is set. The DV section says writers add new DVs only when the property is true, but readers must apply DVs whenever they exist, regardless of the property.

**Quiz:** In the REST catalog commit flow, what does a 409 response to an update-table request mean?
A. The table does not exist
B. The client is not authorised
C. A requirement such as assert-ref-snapshot-id failed because the table changed; the client may reload and retry
D. The server does not support the update type

*Answer:* C. A requirement such as assert-ref-snapshot-id failed because the table changed; the client may reload and retry. The OpenAPI spec defines 409 as CommitFailedException: one or more requirements failed and the client may retry. Unknown updates or requirements get 400, not 409.

## Lesson 18: Lab: build a tiny table format and break it on purpose

Time to put the course's mechanisms in about 60 lines of plain Python 3 with no libraries. The toy table keeps the essentials of a Delta-style log: data files written first under fresh names, a numbered log where each commit is created only if it does not exist, replay to get any version, deletion vectors, compaction and vacuum. Simplifications, so you know what is fake: data files are JSON lines instead of Parquet; the local file system's exclusive create (`O_CREAT | O_EXCL`) stands in for S3's `If-None-Match: *`; there are no statistics, checkpoints or conflict validation beyond put-if-absent.

```
import json, os, uuid
class Table:
    def __init__(s, root):
        s.root = root; os.makedirs(f"{root}/_log", exist_ok=True)
    def versions(s):
        return sorted(int(f[:-5]) for f in os.listdir(f"{s.root}/_log"))
    def state(s, v=None):                     # replay the log: path -> deleted positions
        files = {}
        for n in s.versions():
            if v is not None and n > v: break
            for a in json.load(open(f"{s.root}/_log/{n:06d}.json")):
                if a["op"] == "add": files[a["path"]] = set()
                elif a["op"] == "remove": files.pop(a["path"])
                elif a["op"] == "dv": files[a["path"]] |= set(a["pos"])
        return files
    def write_file(s, rows):                  # data first, under a fresh name
        p = f"part-{uuid.uuid4().hex[:8]}.jsonl"
        with open(f"{s.root}/{p}", "w") as f:
            f.writelines(json.dumps(r) + "\n" for r in rows)
        return p
    def commit(s, base, actions):             # put-if-absent on the next version
        try:
            fd = os.open(f"{s.root}/_log/{base + 1:06d}.json", os.O_CREAT | os.O_EXCL | os.O_WRONLY)
        except FileExistsError:
            return False
        with os.fdopen(fd, "w") as f: json.dump(actions, f)
        return True
    def scan(s, v=None):
        out = []
        for p, dead in sorted(s.state(v).items()):
            rows = [json.loads(l) for l in open(f"{s.root}/{p}")]
            out += [r for i, r in enumerate(rows) if i not in dead]
        return out
```
*tinytable.py: the table format. state() replays the log; commit() is put-if-absent on the next version.*

Read `commit` first. It tries to create `_log/<base + 1>.json` exclusively; if the file exists, another writer won that version and the call returns False without touching anything. Data files were already written by `write_file` under random names, so a lost race wastes nothing but a retry. `state(v)` is replay: `add` puts a path in the table with an empty set of deleted positions, `remove` drops it, `dv` adds positions to its deletion vector. `scan(v)` reads each live file and skips deleted positions, the selection-vector idea from the columnar course.

**Animation: Running the scenarios (run.py, real output)**
1. Version 0: the first commit adds one file with ids 1 to 3. Then writers A and B both build on version 0 and race for version 1. A wins; B's exclusive create fails.
2. B retries on top of version 1. An append conflicts with nothing, so it simply commits as version 2. Real formats would validate here; appends need no checks.
3. Delete id 2 by committing a deletion vector for its position instead of rewriting the file. Every version stays readable: replay up to v and scan.
4. Compaction writes one file with the live rows and commits remove-all plus add-one. The table has 1 file, but 4 remain on disk because older versions still need them.
5. Vacuum keeping only versions 4 and later deletes the 3 old files. Storage is reclaimed, and time travel to version 1 now fails: retention bounds history.

```
A commits v1: True
B commits v1: False
B retries v2: True
versions: [0, 1, 2, 3]
scan at v0: [1, 2, 3]
scan at v1: [1, 2, 3, 4]
scan at v2: [1, 2, 3, 4, 5]
scan at v3: [1, 3, 4, 5]
compact v4: True | files now: 1 | on disk: 4
time travel v1 still works: [1, 2, 3, 4]
vacuum keep>=4 deleted: 3
time travel v1 now fails: its files are gone
current: [1, 3, 4, 5]
```
*Full real output of run.py (Python 3.15.2).*

Now break it, one experiment at a time, and explain each result with a lesson from this course.

**Experiment 1: remove the exclusive create.** Replace `os.open(..., O_CREAT | O_EXCL | O_WRONLY)` with a plain `open(..., "w")`. Rerun: B's commit now silently overwrites A's version 1, and id 4 disappears from history. This is the last-writer-wins PUT that put-if-absent exists to prevent.

**Experiment 2: add conflict validation.** Make `commit` take the set of paths the operation read or removed, and on a lost race re-read the winning versions and fail if any of them removed one of those paths. Then run two compactions of the same file from the same base: the second must fail, like Delta's `ConcurrentDeleteDeleteException`.

**Experiment 3: vacuum an in-progress write.** Call `write_file` for a new batch, run `vacuum(t, 4)` before committing, then commit. The commit succeeds but the scan raises `FileNotFoundError`: the orphan cleanup deleted a file that was about to be committed. Add an age threshold based on file modification time, as Iceberg and Delta do.

**Experiment 4: add a checkpoint.** Every 3 versions, write `_log/<v>.checkpoint.json` holding the replayed state, and make `state` start from the newest checkpoint at or below the target version. Count how many log files a scan of the latest version opens before and after.

**Predict:** In experiment 2, writer X compacts file F while writer Y appends a new file G, both from the same base version. With your validation, which commit must fail?

*Answer:* **Neither.** Y's append removed nothing and read nothing X depends on; X's compaction removed only F, which Y did not touch. Whichever loses the race validates the winner's actions, finds no removed path in its own read or remove set, and retries at the next version. That matches the Delta conflict table: compaction cannot conflict with INSERT.

> **tip:** Keep both the code and its output for every experiment, change one thing at a time, and write down which lesson predicts the result before you run it. A prediction that turns out wrong is the most useful outcome: it shows exactly which part of your model of the format was off.

> **key:** A table format is a small amount of logic: immutable files, an atomic put-if-absent or compare-and-swap commit point, replay or a metadata tree for state, conflict validation on retry, and retention rules for cleanup. Everything else in Iceberg, Delta and Hudi makes those steps faster, safer or richer.

**Quiz:** In the lab, why did `compact v4` leave 4 data files on disk even though the table has 1 file?
A. Compaction failed to delete the inputs
B. JSON lines files cannot be deleted
C. The new file was written 4 times
D. Versions 0 to 3 still reference the old files, so they must stay until vacuum removes history that needs them

*Answer:* D. Versions 0 to 3 still reference the old files, so they must stay until vacuum removes history that needs them. Compaction is a logical change in the log. Deleting old files immediately would break time travel and any reader still on an older version, so physical deletion waits for vacuum with a retention rule.

**Quiz:** What does the lab's put-if-absent commit guarantee, and what does it not?
A. It guarantees one winner per version, but not that the loser's change is still valid on top of the winner's; that needs validation
B. It guarantees serializable isolation for every operation
C. It guarantees that data files are never orphaned
D. It guarantees nothing without a lock server

*Answer:* A. It guarantees one winner per version, but not that the loser's change is still valid on top of the winner's; that needs validation. Exclusive create gives a single history with one commit per version. Whether a losing operation may retry unchanged depends on what the winner did, which only conflict validation (experiment 2) can decide.

## Sources

- [Apache Iceberg table spec](https://iceberg.apache.org/spec/)
- [Apache Iceberg docs: Partitioning](https://iceberg.apache.org/docs/latest/partitioning/)
- [Apache Iceberg docs: Evolution](https://iceberg.apache.org/docs/latest/evolution/)
- [Apache Iceberg docs: Configuration (table properties)](https://iceberg.apache.org/docs/latest/configuration/)
- [Apache Iceberg docs: Maintenance](https://iceberg.apache.org/docs/latest/maintenance/)
- [Apache Iceberg docs: Spark procedures](https://iceberg.apache.org/docs/latest/spark-procedures/)
- [Apache Iceberg docs: Spark queries](https://iceberg.apache.org/docs/latest/spark-queries/)
- [Apache Iceberg REST catalog spec](https://iceberg.apache.org/rest-catalog-spec/)
- [Apache Iceberg source: SparkWrite.java (isolation level validation)](https://github.com/apache/iceberg/blob/main/spark/v4.0/spark/src/main/java/org/apache/iceberg/spark/source/SparkWrite.java)
- [Delta Lake transaction log protocol (PROTOCOL.md)](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
- [Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores (VLDB 2020)](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)
- [Lakehouse: A New Generation of Open Platforms (CIDR 2021)](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf)
- [Delta Lake docs: Concurrency control](https://docs.delta.io/latest/concurrency-control.html)
- [Delta Lake docs: Deletion vectors](https://docs.delta.io/latest/delta-deletion-vectors.html)
- [Delta Lake docs: Table properties reference](https://docs.delta.io/latest/table-properties.html)
- [Delta Lake docs: Change data feed](https://docs.delta.io/latest/delta-change-data-feed.html)
- [Delta Lake docs: Table utility commands (VACUUM, RESTORE)](https://docs.delta.io/latest/delta-utility.html)
- [Delta Lake docs: Universal Format (UniForm)](https://docs.delta.io/latest/delta-uniform.html)
- [Apache Hudi docs: Timeline](https://hudi.apache.org/docs/timeline)
- [Apache Hudi docs: Table and query types](https://hudi.apache.org/docs/table_types)
- [Apache Hudi docs: Indexes](https://hudi.apache.org/docs/indexes)
- [Apache Hudi docs: Concurrency control](https://hudi.apache.org/docs/concurrency_control)
- [Apache Hudi docs: Table metadata](https://hudi.apache.org/docs/metadata)
- [Apache XTable docs: Features and limitations](https://xtable.apache.org/docs/features-and-limitations)
