# Columnar storage and vectorized execution

How analytic engines store and run columns: Parquet footers, Bloom filters and nested levels, Arrow buffers, lightweight compression, vectorized primitives, hash joins, morsel parallelism and write paths.

Storage, I/O and distributed · Advanced · 12 lessons · about 175 minutes · https://devdump.katkode.com/courses/columnar-vectorized-execution

Why it matters: Vectorized execution runs relational operators with SIMD over columns.

Prerequisites: [Relational operators: joins, aggregation and planning](https://devdump.katkode.com/courses/relational-operators.md), [SIMD: AVX2, AVX-512, Arm Neon and SVE from the lanes up](https://devdump.katkode.com/courses/simd.md)

## What you will learn

- Compute bytes scanned in row versus column layouts and predict when Parquet statistics, Bloom filters or clustering let a reader skip data
- Encode nested records as Dremel repetition and definition levels and as Arrow offsets, validity bitmaps and child arrays
- Size a column under dictionary, RLE, frame of reference, delta and patched encodings, and evaluate filters and sums on compressed data
- Choose late or early materialization for a query from its selectivity, aggregation and compression
- Explain why vector-at-a-time execution beats tuple- and column-at-a-time, and trace selection vectors through primitives
- Trace a vectorized hash probe and hash aggregation, and explain why they overlap cache misses
- Explain morsel-driven parallelism, two-phase hash builds and how column stores absorb inserts, updates and deletes
- Choose between vectorized and compiled execution and measure vector size and selection strategies on your own machine

## Lesson 1: Why analytic scans want columns, not rows

A transactional workload (insert an order, read one customer) touches *all* columns of *few* rows. An analytic workload (total revenue per region last year) touches *few* columns of *many* rows. The physical layout that is best for one is poor for the other.

A **row store** keeps each row's fields next to each other on a page. The literature calls this the N-ary storage model (**NSM**): n-ary because each stored record carries all n attributes of its row together. A **column store** keeps all values of one column next to each other, the decomposition storage model (**DSM**), because the table is decomposed into one narrow piece per column, each value tied to its row by position. The query is the same SQL either way; only the bytes the engine must touch differ.

**Animation: SUM(price) over a 4-row table: row layout versus column layout**
1. The same 4-row table (id, name, price, qty) laid out two ways in memory. Assume, to keep it small, that one cache line or disk block holds 4 cells.
2. SUM(price) needs only pr0 to pr3. In the row layout they sit at positions 2, 6, 10 and 14, one per block, so the scan loads all 4 blocks to use 4 of 16 cells.
3. In the column layout the prices are contiguous at positions 8 to 11: one block, every byte useful. The other three blocks are never read.
4. The flip side: treat row 3 as a newly inserted row. In the row layout it is one contiguous record, but in the column layout its four values land in four separate column regions.

TPC-H is a standard decision-support benchmark from the Transaction Processing Performance Council: a fixed schema of orders, customers and parts, 22 analytic queries, and a scale factor that sets the data size (scale factor 1 is about 1 GB). Its largest table, `lineitem`, has one row per item of an order.

Scale this up with a simple model: a table of 6,000,000 rows (about the size of TPC-H `lineitem` at scale factor 1) with 16 columns of 8 bytes each, so 128 bytes per row. A row store must stream all 6,000,000 x 128 bytes = 768 MB to scan it, no matter how many columns the query names. A column store reads 6,000,000 x 8 = 48 MB per column it needs.

**Animation: Bytes scanned (MB) for 6M rows x 16 columns of 8 bytes**
1. Row store: every query streams the whole 768 MB, because the needed values are interleaved with the unneeded ones.
2. Column store: 48 MB per column touched. A 4-column query reads 192 MB, a 4x saving; the advantage vanishes only when the query needs every column.

**Predict:** In the row layout, scanning one 8-byte column of 128-byte rows from disk, what fraction of the bytes read is actually used?

*Answer:* 8 / 128 = **6.25%**. Disks and SSDs read whole pages (4 KB or more) that hold complete rows, so the other 93.75% is read and thrown away. In RAM the waste is similar: memory moves whole 64-byte cache lines (on typical x86 cores), so each 128-byte row costs at least one full line for its 8 useful bytes, at best 12.5% used. That waste costs bandwidth at every level: disk to RAM, RAM to cache, cache to registers.

Columns also **compress** better. All values in a column share one type and often a small set of values (a status flag, a country code, a date), so simple schemes work well: dictionary encoding stores each distinct value once and replaces every value by a small integer id, and run-length encoding (RLE) stores a run of repeated values once with a count. Abadi, Madden and Hachem measured that in C-Store, a research column store built by Stonebraker and colleagues, compression can give order-of-magnitude gains when the data allows it, and that keeping data in columns late into the plan and stitching values into rows (materializing them) only for rows that survive the filters (*late materialization*) gave about a factor of 3 across their benchmark. Lesson 5 shows these schemes and late materialization at work.

The costs are real too. MonetDB/X100's authors note that with vertical storage *a single row update or delete must perform one I/O for each column*. Their fix, used in some form by most analytic engines, is to treat the column fragments as immutable: deletes go into a deletion list, inserts go into small separate delta columns, and the system periodically reorganizes to fold the deltas back in. Reading a full row back also means fetching the value at the same position from every column, a step called **tuple reconstruction**. Lesson 11 shows how real column stores absorb writes and how reads merge the deltas back in.

A tempting shortcut is to imitate a column store inside a row store. *Vertical partitioning* splits a table into one two-column table (row id, value) per column. An *index-only plan* builds an index on every column and answers queries from the indexes alone, never reading the base rows.

> **warn:** Misconception: a column store is just a row store with one index per column. Abadi et al. tested exactly that (vertical partitioning and index-only plans in a commercial row store) and found it significantly slower, because the gains also come from the executor: compression-aware operators, late materialization and block-at-a-time processing (operators passing blocks of values instead of single rows, the subject of lesson 6).

> **key:** Columns win when queries read few columns of many rows; rows win for point reads and frequent updates of whole records. The layout decides how many bytes a scan must move.

**Quiz:** A dashboard query computes AVG(amount) and COUNT(*) grouped by region over 500 million rows of a 40-column table. What is the main reason a columnar layout helps?
A. It reads only the 2 needed columns instead of all 40, cutting bytes scanned roughly 20x
B. Column stores keep an index on every column, so the scan becomes index lookups
C. Each row is stored contiguously, so the CPU prefetcher works better
D. Columnar files are always smaller because they skip null values

*Answer:* A. It reads only the 2 needed columns instead of all 40, cutting bytes scanned roughly 20x. The query touches region and amount only. A column layout lets the scan skip the other 38 columns entirely, so it moves about 2/40 of the bytes (less after compression). No per-column index is needed; the win is the layout itself.

**Quiz:** A service writes 50,000 single-row updates per second, each changing every field of a record. Which choice fits best?
A. A pure column store, because each column compresses better
B. A row store, or a column store that buffers writes in row-wise delta structures
C. A column store with a larger page size
D. Either; layout does not affect update cost

*Answer:* B. A row store, or a column store that buffers writes in row-wise delta structures. Each update touches every column, so a pure column layout would write into one place per column. Row stores write one contiguous record. Column stores cope by sending writes to delta structures (as MonetDB/X100 does) and merging later.

## Lesson 2: Parquet on disk: row groups, column chunks, pages and a footer

A pure column-per-file layout makes writing awkward: a writer would have to keep one open file per column. **Apache Parquet** uses a hybrid. It cuts the table horizontally into **row groups**; inside a row group, it stores one **column chunk** per column, contiguous in the file; each column chunk is split into **pages**, the unit of encoding and compression.

The Parquet docs give the units of parallelism directly: file or row group for splitting work across tasks, column chunk for I/O, page for encoding and compression.

**Animation: Reading a Parquet file: footer first, then only the needed chunks**
1. File layout per the spec: the 4-byte magic number PAR1 (a fixed marker for Parquet files), then row groups (a chunk per column each), then the file metadata, its 4-byte little-endian length, and PAR1 again. Metadata comes last for one-pass writing.
2. A reader starts at the end: the last 8 bytes give the metadata length and the magic, so it knows exactly where the footer starts.
3. The footer lists every column chunk's byte offset and size, plus optional min and max statistics. The reader now plans its I/O without touching any data.
4. For SELECT SUM(price) WHERE shipdate >= X, it fetches only the shipdate and price chunks, and skips row group 1 entirely if its stats say no row can match.

The footer (Parquet calls it `FileMetaData`, defined in Thrift, an interface definition language from Apache that also gives a compact binary encoding for structs) holds, for each column chunk, a `ColumnMetaData` with the codec (the compression algorithm for its pages, such as Snappy or Zstd), the encodings used, `num_values`, compressed and uncompressed sizes, `data_page_offset`, and an optional `Statistics` struct with `min_value`, `max_value` and a null count. Those statistics let a reader prune whole row groups before reading them, often called *predicate pushdown* or *zone maps*. A predicate is a filter condition such as shipdate >= 1997-06-01; pushing it down means handing it to the file reader, so data is dropped before it is decoded. Zone map is the older database name for the same per-block min and max summary.

**Animation: Row-group pruning with min/max stats for WHERE shipdate >= 1997-06-01**
1. Four row groups of a file sorted by shipdate. Each has a min and max for the column in the footer (shown here as year-month).
2. A row group can contain a match only if its max is at least 1997-06-01. Groups 0 to 2 end before that date, so they are skipped without reading a byte of their data.
3. Same data written unsorted: every row group spans the full date range, so no min/max test can exclude any group and all four must be read. Pruning depends on how the data was clustered.

Parquet also has an optional **page index** (`ColumnIndex` and `OffsetIndex`) stored near the footer. It keeps min and max per *page*, so a selective scan can skip individual pages, and offsets let the reader skip the matching rows in the other columns.

Inside pages, values are **encoded**. `PLAIN` writes values back to back. **Dictionary encoding** (`RLE_DICTIONARY`) writes each distinct value once in a dictionary page and stores the data as small integer ids using the **RLE/bit-packing hybrid**: runs of a repeated id are stored once with a count, other ids are packed with just enough bits each.

**Animation: Bit-packing ids 0 to 7 at bit width 3 (Parquet spec example)**
1. Eight ids that each fit in 3 bits. Plain 32-bit storage would take 32 bytes.
2. Bit-packing fills each byte from its least significant bit up: values 0, 1 and the low 2 bits of value 2 form byte 0, binary 10001000 (0x88).
3. All 8 values occupy 24 bits, exactly 3 bytes: 10001000 11000110 11111010 (0x88 0xC6 0xFA). That is the spec's own worked example, reproduced by a script.

Work one column through. Take 1,000,000 values of a flag column with three distinct one-letter values. `PLAIN` byte arrays store a 4-byte length plus the byte: 5,000,000 bytes. With a dictionary, the 3 entries cost 15 bytes (each a 4-byte length plus 1 byte) and each id needs $\lceil \log_2 3 \rceil = 2$ bits: 1 bit gives only 2 codes, 2 bits give 4, enough for ids 0, 1 and 2. Bit-packing alone then gives 1,000,000 x 2 bits / 8 = 250,000 bytes (ignoring run headers), and 5,000,000 / 250,000 = 20x smaller.

If the data is sorted into 3 runs, RLE stores each run as a variable-length integer header plus one value byte. The header is the run length shifted left by one bit (a low bit of 0 marks a run), written as ULEB128, unsigned little-endian base 128: 7 bits of the number per byte, low bits first, with the top bit of a byte set when another byte follows. A run of a few hundred thousand values gives a header of about 20 bits, so 3 bytes. Three runs of 3 + 1 bytes make 12 bytes of runs, plus the 1-byte bit width that starts a dictionary data page.

> **tip:** The spec recommends large row groups (512 MB to 1 GB) for long sequential reads, and about 8 KB data pages for finer-grained access. Real writers expose these as tuning knobs; smaller row groups make min/max pruning finer at the cost of more metadata.

Min/max statistics cannot help an equality filter on a column whose values are spread over the whole range, such as `user_id = 42` in arrival order. Parquet's answer is an optional **Bloom filter** per column chunk: a compact bit array that answers a membership test with "definitely not here" or "probably here", never with a false negative. The spec defines split block Bloom filters: the column value is hashed with 64-bit xxHash, the top 32 bits pick one 256-bit block, and the low 32 bits set one bit in each of the block's eight 32-bit words, so a check touches a single block. The spec explains the motivation: Bloom filters are much smaller than dictionaries, so they allow pushdown even on high-cardinality columns.

Size follows the familiar Bloom tradeoff (the math is in the B-trees vs LSM-trees course): the spec's table gives about 10.5 bits per distinct value for a 1% false positive rate and 16.9 bits for 0.1%. For a row group with 1,048,576 distinct user ids, 1% costs 1,048,576 x 10.5 / 8, about 1.4 MB, next to 8 MB of plain 8-byte ids. A lookup over 200 such row groups then reads the one group that holds 42 plus, on average, about 2 false positives, instead of all 200. Bloom filters help only equality and IN tests, not ranges.

When queries filter on several columns, the sort order decides which ones prune. Sorting by `(a, b)` lexicographically, as a ClickHouse primary key does, makes a filter on `a` prune perfectly but leaves `b` scattered across every file. A **Z-order** (Morton order) sorts by a key made by interleaving the bits of a and b, so each file covers a compact square of both columns; Delta Lake's docs describe it as multi-dimensional clustering whose locality weakens with each added column.

**Animation: File number per (a, b) for 64 rows in 4 files**
1. Lexicographic sort by (a, b): each file of 16 rows holds two values of a and every value of b. The cell shows which file a row lands in.
2. WHERE a = 5 reads one file (file 2), but WHERE b = 5 overlaps all 4 files, since every file's b range is 0 to 7. The second sort column barely prunes.
3. Z-order: interleaving the bits of a and b gives each file a 4 x 4 square. Now a = 5 reads files 2 and 3, and b = 5 reads files 1 and 3: two of four for either column. Computed by script.

**Quiz:** A query filters on user_id = 42 over a 200 GB Parquet dataset written in arrival order (user_id random). Row-group stats show every group's min near 0 and max near the largest id. What will pruning achieve, and what fixes it?
A. Full pruning; min/max stats always locate a single value
B. Little pruning; sorting or clustering the data by user_id before writing makes min/max ranges narrow
C. Little pruning; switching from Snappy to Zstd compression fixes it
D. Full pruning, because dictionary encoding is applied to user_id

*Answer:* B. Little pruning; sorting or clustering the data by user_id before writing makes min/max ranges narrow. Min/max stats can only exclude a group whose range misses the value. With random ids every range covers 42. Clustering by user_id narrows each range so most groups are skipped. The codec does not change the stats.

**Quiz:** Why does Parquet put the file metadata at the end of the file instead of the start?
A. Readers must scan the data before they can parse the schema
B. So the writer can stream row groups out in a single pass and record their offsets and stats afterwards
C. Because Thrift requires trailing headers
D. To make appends to an existing file cheap

*Answer:* B. So the writer can stream row groups out in a single pass and record their offsets and stats afterwards. The spec says metadata is written after the data to allow single-pass writing: chunk offsets and statistics are only known once the chunks are written. Readers simply read the last 8 bytes first.

**Quiz:** The user_id = 42 dataset must stay in arrival order because other queries depend on it. What lets a reader skip most row groups for this equality filter anyway?
A. A larger row group size, so fewer footers are read
B. Zstd instead of Snappy compression
C. Min/max statistics on user_id
D. A Bloom filter on user_id in each column chunk, checked before reading the group

*Answer:* D. A Bloom filter on user_id in each column chunk, checked before reading the group. Min/max ranges all cover 42, and the codec does not affect pruning. A Bloom filter answers "definitely not here" for most groups; at 1% false positives the reader opens the true group plus about 1 in 100 of the others.

## Lesson 3: Arrow in memory: buffers, validity bitmaps and offsets

Parquet is optimized for storage: encoded, compressed, read sequentially. To compute on data you decode it into an in-memory columnar form. **Apache Arrow** standardizes that form so different libraries and processes can share it without converting. The spec lists its goals: data adjacency for scans, O(1) random access, SIMD and vectorization friendliness, and relocatable buffers that allow zero-copy sharing (another library or process reads the same bytes in place, with no copying or conversion), in exchange for more expensive mutation.

An Arrow **array** is a length, a null count, and a few flat **buffers**. A **record batch** is a set of equal-length arrays, one per column, with a schema.

**Animation: Arrow Int32 array [7, null, 3, null, 5, 9]**
1. Values live in one contiguous buffer of 4-byte slots, so element j is at byte 4j: O(1) access. Null slots still occupy space; their contents are unspecified.
2. A separate validity bitmap holds one bit per slot: 1 means valid, 0 means null. Here the null count is 2.
3. Bits are numbered least-significant first, so slot 0 is the lowest bit. Reading byte 0 from bit 7 down gives 00110101, which is 0x35. Padding bits are 0.

$$
\text{is\_valid}[j] = \text{bitmap}[\lfloor j/8 \rfloor] \;\mathbin{\text{AND}}\; (1 \mathbin{\text{shifted left by}} (j \bmod 8))
$$
*The validity test from the Arrow spec. Each byte holds 8 slots, so slot j lives in byte floor(j/8). Shifting 1 left by j mod 8 makes a mask with only that slot's bit set, least-significant bit first; ANDing it with the byte is nonzero exactly when the slot is valid.*

**Animation: Summing an Arrow array while skipping nulls**
1. Setup: the bitmap byte 0x35 and the values buffer. Slots 1 and 3 hold garbage because they are null.
2. j = 0: bit 0 of 0x35 is 1, so slot 0 is valid and 7 is added.
3. j = 1: bit 1 is 0, so the garbage in slot 1 is ignored.
4. j = 2 and j = 3: 3 is added, slot 3 is null and skipped.
5. j = 4 and j = 5: 5 and 9 are added. Result 24 over 4 valid values. Real kernels test 64 bits at a time and skip the bit check when the null count is 0.

Variable-length values such as strings use two buffers. An **offsets** buffer holds length + 1 integers; value j occupies bytes `offsets[j]` to `offsets[j+1]` of a **data** buffer. For `['scan', null, 'vec', 'simd']` the offsets are `0, 4, 4, 7, 11` and the data buffer is the 11 bytes `scanvecsimd`. The null in slot 1 has length 4 minus 4 = 0, and the validity bitmap is 00001101.

**Predict:** Why store strings as one big data buffer plus offsets, instead of an array of pointers to separately allocated strings?

*Answer:* Pointers are only meaningful inside one process's address space, so an array of pointers cannot be written to a file, mapped by another process, or sent over the network without rewriting every pointer (*pointer swizzling*). Offsets are relative, so the same bytes are valid anywhere. That is what lets Arrow buffers be shared zero-copy, and it also keeps the string bytes contiguous for scans.

Arrow recommends allocating buffers on 8- or 64-byte boundaries and padding them to a multiple of 8 or 64 bytes, and prefers 64. The spec says this matches the 512-bit width of AVX-512 registers (64 bytes x 8 = 512 bits; AVX-512 is Intel's Advanced Vector Extensions with 512-bit registers), so a loop can process whole SIMD registers without a scalar tail check, the extra one-at-a-time loop for leftover elements when a length is not a multiple of the register width. Our 6-value Int32 array uses 24 bytes of values but sits in a 64-byte padded buffer.

Arrow also defines an inter-process communication (IPC) format: record batches written as a stream or a file with their buffers unchanged, so another process can read them without converting anything. It may compress buffers with LZ4 or ZSTD, two fast general-purpose compressors.

Newer versions of the spec add layouts beside offsets: string and binary **view** arrays, where each slot is a 16-byte struct holding the length plus either the whole string (up to 12 bytes) or a 4-byte prefix with a buffer index and offset, and **run-end encoded** arrays that store runs as values plus run ends.

> **warn:** Arrow is not a file format for long-term storage like Parquet. Arrow data is laid out for fast random access and computation and is normally uncompressed in memory (the IPC format allows only optional LZ4 or ZSTD buffer compression); Parquet is encoded and compressed for small size on disk. A typical pipeline reads Parquet and decodes it into Arrow-style (or engine-specific) column vectors.

> **key:** A column in memory is a few flat buffers: values (or offsets plus data) and a validity bitmap. Flat, typed, contiguous buffers are what make tight loops and SIMD over columns possible.

**Quiz:** An Arrow Int8 array has validity bitmap byte 0 equal to 0b01000011 and length 7. Which slots are null?
A. Slots 0, 1 and 6
B. Slots 2, 3, 4 and 5
C. Slots 1, 6 and 7
D. Slots 0 and 1 only

*Answer:* B. Slots 2, 3, 4 and 5. Least-significant bit first: bits 0 and 1 are set, bits 2 to 5 are clear, bit 6 is set. Set means valid, so slots 2, 3, 4 and 5 are null. Bit 7 is padding beyond the length.

**Quiz:** A string array has offsets [0, 3, 3, 8, 10]. How long is the value in slot 2, and what can you conclude about slot 1?
A. Slot 2 has length 8; slot 1 is null
B. Slot 2 has length 3; slot 1 is invalid because offsets repeat
C. Slot 2 has length 5; slot 1 has length 0, so it is either null or the empty string (check the bitmap)
D. Slot 2 has length 2; slot 1 has length 3

*Answer:* C. Slot 2 has length 5; slot 1 has length 0, so it is either null or the empty string (check the bitmap). Length of slot j is offsets[j+1] minus offsets[j]: 8 minus 3 = 5 for slot 2, and 3 minus 3 = 0 for slot 1. Zero length alone does not tell null from empty string; only the validity bitmap does.

## Lesson 4: Nested data in columns: Dremel repetition and definition levels

Real data is often nested: an event with a list of tags, an order with a list of line items, a protobuf with optional sub-messages. A column holds one value per row, so a list breaks it. Take a column `x` that is a list of integers, and three records: `[1, 2]`, `[]` and `[3]`. Written out as plain values, the column is 1, 2, 3. But `[1], [2, 3]` or `[1, 2, 3]` give the same stream, and the empty list has vanished.

The stream needs two small integers per value to stay lossless. Google's Dremel paper (Melnik et al., VLDB 2010) introduced them, and Parquet uses the same encoding for every nested column.

The Dremel paper defines both levels per value, using the path of fields from the root to the leaf:

- The **repetition level** (r) says at which repeated field in the path the value repeated. Level 0 means a new record starts here.
- The **definition level** (d) says how many fields in the path that could be undefined (because they are optional or repeated) are actually present.

Both maxima come from the schema: the maximum r is the number of repeated fields in the path, the maximum d the number of optional plus repeated fields. A value with d below the maximum is a NULL placeholder, recording how deep the path existed.

**Animation: Levels for x = [1, 2], [], [3] (schema: repeated int32 x)**
1. The value stream alone. The empty list in record 2 needs a placeholder entry, or a reader could not tell that record 2 exists at all.
2. Repetition levels: 1 starts record 1 (r = 0), 2 repeats x inside the same record (r = 1), and 3 starts a new record (r = 0). Now [1, 2], [3] can no longer be confused with [1], [2, 3].
3. Definition levels: x is the only field that can be missing, so the maximum d is 1. Real values have d = 1; the placeholder for the empty list has d = 0, meaning x is absent in that record.
4. Reading back: each r = 0 opens a record, r = 1 appends to the current list, and d = 0 means an empty list. Three records come out, exactly as written. The NULL itself is not stored as a value; its level pair is enough.

Now the paper's own example, a `Document` with an optional `Links` group and a repeated `Name`, each holding a repeated `Language` with a required `Code` and an optional `Country`. Record r1 has three Names: the first with two Languages (en-us with Country us, then en), the second with only a Url, the third with one Language (en-gb, gb). Record r2 has one Name with only a Url.

The path `Name.Language.Code` crosses two repeated fields, so its r ranges from 0 to 2. `Name.Language.Country` adds an optional field, so its maximum d is 3.

```
message Document {
  required int64 DocId;
  optional group Links {
    repeated int64 Backward;
    repeated int64 Forward; }
  repeated group Name {
    repeated group Language {
      required string Code;
      optional string Country; }
    optional string Url; }}
```
*The Document schema from Figure 2 of the Dremel paper. Required fields never add to the definition level; optional and repeated ones do.*

**Animation: Column stripes for Name.Language.Code and Country (Dremel Figure 3)**
1. en-us is the first Code of record r1, so r = 0. Name and Language are both present, so d = 2, the maximum for Code. Its Country us also has every field present: d = 3.
2. en is a second Language in the same Name: Language repeated, so r = 2. It has no Country, so Country gets a NULL with d = 2 (Name and Language present, Country absent).
3. The second Name has no Language at all. Both columns get a NULL with r = 1 (Name repeated) and d = 1 (only Name present). Without it, en-gb would seem to belong to the second Name.
4. en-gb opens the third Name, so r = 1; its Country gb is fully defined (d = 3). Record r2's only Name has no Language: a NULL with r = 0 (new record) and d = 1. A script reproduced all ten pairs from the paper's figure.

**Predict:** Links.Backward is `repeated` inside the optional group Links. Record r1 has Links (with three Forward values) but no Backward values. What entry does r1 contribute to the Links.Backward column?

*Answer:* One NULL with **r = 0, d = 1**. r = 0 because it is the first entry of record r1; d = 1 because Links is present but Backward is not. This is exactly the paper's example of why integer levels beat a single null bit: the leaf column alone records how deep its parent path exists. Record r2 then contributes 10 (r = 0, d = 2) and 30 (r = 1, d = 2).

Going back from columns to records is **record assembly**. Dremel builds a finite state machine with one state per field reader: after reading a value, the reader looks at the *next* repetition level to decide which field to read next, and the machine runs once per record. Reading only a few fields builds a smaller machine, and the output keeps the nesting of just those fields.

Many queries skip assembly entirely. Dremel's project-select-aggregate plans scan columns in lockstep and emit results annotated with levels. For example, `COUNT(Name.Language.Code)` counts the entries whose d equals the maximum, 2: three Codes here, without building a single record.

Levels are cheap to store. NULLs are not written as values; any definition level below the maximum denotes one. Levels are packed with as many bits as the maximum needs, so a maximum d of 3 takes 2 bits. Fields that are always defined store no definition levels, and a flat required column stores no levels at all. Parquet's docs say the same: the maximum levels follow from the schema, and levels are encoded with the RLE/bit-packing hybrid from lesson 2, so a column that is rarely null costs almost nothing.

A flat optional column has maximum d = 1: its levels are a 0/1 stream, Parquet's on-disk counterpart of Arrow's validity bitmap.

**Animation: The same nesting in Arrow: offsets instead of levels**
1. Arrow stores List<Int32> [[1, 2], [], [3]] as an offsets buffer plus one child array: list j spans child[offsets[j]] to child[offsets[j+1]]. The empty list is the repeated offset 2, 2; it is valid, not null.
2. Nesting stacks offsets. Name offsets 0, 3, 4: record r1 has Names 0 to 2, r2 has Name 3. Language offsets 0, 2, 2, 3, 3: the four Names hold 2, 0, 1 and 0 Languages.
3. Only real values reach the leaf: Code holds en-us, en, en-gb, with no placeholders. The Country child would be us, null, gb with its own validity bitmap. A Parquet reader turns level streams into exactly these offsets.

Arrow represents `Language` as a **Struct** array: one child array per field (`Code`, `Country`), each with its own validity bitmap, plus the struct's own bitmap for nulls at the struct level. The spec says a child slot counts as valid only when *both* bits are set, since a null struct can hide a non-null child value. Parquet records the same facts with definition levels; Arrow records them with nested bitmaps and offsets.

> **warn:** Misconception: a definition level is just a null flag. It is a depth. For Name.Language.Country, d = 1 means the Name exists but has no Language, and d = 2 means the Language exists but has no Country. Those are different records, and a single bit could not tell them apart.

> **key:** Repetition levels say where a list continues or a record starts; definition levels say how deep an optional or repeated path really exists. Together they make nested data lossless in flat columns, and they cost only a few RLE-packed bits per value.

**Quiz:** Schema: `repeated group items { optional int32 qty; }`. Record A has items [{qty: 5}, {}]; record B has no items. Which (value, r, d) entries does column items.qty store?
A. (5, 0, 1), (NULL, 0, 0)
B. (5, 0, 2), (NULL, 0, 2), (NULL, 0, 0)
C. (5, 0, 2), (NULL, 1, 1), (NULL, 0, 0)
D. (5, 0, 2), (NULL, 1, 1)

*Answer:* C. (5, 0, 2), (NULL, 1, 1), (NULL, 0, 0). Max d is 2 (items repeated, qty optional), max r is 1. qty 5 opens record A with both fields present: (0, 2). The second item repeats items (r = 1) but lacks qty (d = 1). Record B has no items: a placeholder with r = 0, d = 0. Dropping it would lose record B.

**Quiz:** A query computes COUNT(Name.Language.Country) over the Dremel example column (r, d pairs 0,3 / 2,2 / 1,1 / 1,3 / 0,1). What should a scan count, without assembling records?
A. 2, the entries whose d equals the maximum 3
B. 5, every entry in the column
C. 3, the entries whose r is not 0
D. 4, the entries whose d is at least 1

*Answer:* A. 2, the entries whose d equals the maximum 3. Only entries with d equal to the maximum definition level (3 for Country) are real values: us and gb. Everything below the maximum is a NULL placeholder that records structure, so COUNT reads only the d stream.

## Lesson 5: Lightweight compression, compressed execution and late materialization

Eight sensor readings arrive about once a second, stamped in milliseconds: 1,700,000,000,000, then 1,000 ms, 2,001 ms and 2,999 ms after the first, and so on. Stored plainly that is 8 bytes per value, yet almost all of those bits repeat from value to value.

Analytic engines shrink such columns with **lightweight compression**: simple per-column schemes such as dictionary, RLE, frame of reference and delta, chosen per block and decoded so fast that a scan reads fewer bytes without spending much CPU. Lesson 2 showed dictionary encoding and RLE; this lesson adds the integer, string and float schemes, then shows how engines compute on compressed data and when to stitch columns back into rows.

**Frame of reference (FOR)** stores a block's minimum once as the base, then each value as its offset from the base, bit-packed. Lemire and Boytsov give the example of a block of integers in the range 1000 to 1127: offsets need $\lceil \log_2 128 \rceil = 7$ bits each instead of 32.

**Delta encoding** stores the difference between neighbors instead. Parquet's `DELTA_BINARY_PACKED` combines the two: it computes the deltas, subtracts the block's minimum delta (a frame of reference on the deltas, which also makes them non-negative), and bit-packs each miniblock of the block with its own bit width. The spec says the scheme is adapted from Lemire and Boytsov's binary packing.

**Animation: Eight timestamps: plain, FOR, then delta with a frame**
1. Values shown as milliseconds after t0 = 1,700,000,000,000. Stored plain, each takes 64 bits: 512 bits for all eight.
2. FOR: the base t0 is stored once and each value as an offset. The largest offset, 7000, needs 13 bits, so the block costs 8 x 13 = 104 bits plus the 64-bit base.
3. Delta: keep the first value in the header and store differences: 1000, 1001, 998, 1001, 1002, 997, 1001. They are all close to 1000.
4. Subtract the minimum delta 997: offsets 3, 4, 1, 4, 5, 0, 4. The largest is 5, so 3 bits each: 7 x 3 = 21 bits, plus the first value and the minimum delta. Computed by a script.

Scale it up by script: 1,048,576 timestamps one second apart with up to 3 ms of jitter. Plain storage is 8,388,608 bytes (8 bytes per value). FOR over blocks of 128 values needs 17.5 bits per value including each block's 8-byte base, about 3.7x smaller, because a block spans about 128 seconds of milliseconds. `DELTA_BINARY_PACKED` with blocks of 128 values in 4 miniblocks of 32 needs 3.38 bits per value including headers, about 19x smaller.

Delta wins on sorted, evenly spaced data; on unsorted data its deltas are large and signed, and plain FOR or a dictionary does better. That is why engines choose a scheme per block after looking at the data.

One outlier ruins bit-packing: Lemire and Boytsov note that 1, 4, 255, 4, 3, 12, 101 packs in slightly more than 8 bits per value, but replacing 101 with 4294967295 forces 32 bits for every value in the block. **Patched** schemes such as PFOR (Zukowski et al., ICDE 2006) pick a small bit width anyway and store the values that do not fit, the **exceptions**, in a separate area, patching them back in after unpacking. Their positions are chained through the slots they would have occupied, so no extra index is needed.

Strings get **FSST** (Fast Static Symbol Table, Boncz, Neumann and Leis, VLDB 2020). It replaces frequent substrings of 1 to 8 bytes, called symbols, with 1-byte codes; code 255 is reserved as an escape meaning the next byte is copied literally, so up to 255 symbols remain. In the paper's URL example, `http://in.tum.de` becomes three codes (`http://`, `in.tum`, `.de`): 16 bytes to 3. The table is static per block, so a single string can be decoded on its own, which block compressors such as LZ4 cannot do. The paper reports decoding at about 1 to 3 GB/s per core and about 2x compression on text.

Floats get schemes such as [ALP](https://github.com/cwida/ALP) (Afroozeh, Kuffó and Boncz, SIGMOD 2024): a decimal like 10.12 is multiplied by a power of 10 into the integer 1012 and then compressed with frame of reference.

Decoding speed matters as much as size. The FastLanes paper (Afroozeh and Boncz, VLDB 2023) notes that Parquet's variable-length runs of RLE and bit-packed values hinder vectorized decoding. FastLanes instead interleaves the 1024 values of a vector (a fixed-size batch of values decoded and processed together; lesson 6 shows why engines work in vectors) as if packed for a virtual 1024-bit SIMD register, so one simple loop unpacks many values side by side, and the plain scalar version is auto-vectorized by compilers. The paper reports decoding more than 40 values per CPU cycle. The SIMD course shows the underlying instructions.

The bigger win is computing **on** compressed data instead of decoding first:

- A filter on a dictionary-encoded column runs once per dictionary entry. `WHERE flag = 'R'` compares 3 strings, finds that 'R' is code 2, then compares small integer codes.
- A SUM over RLE runs adds value x run length once per run.
- A GROUP BY on codes can use the code itself as an array index, with no hashing.

DuckDB keeps such columns compressed in execution: its docs describe constant vectors (one value for all rows) and dictionary vectors (a child vector plus a *selection vector*, a list of positions into it; lesson 7 covers selection vectors) that storage emits when decompressing.

**Animation: Filtering and summing without decoding**
1. A dictionary-encoded flag column: 8 rows stored as 2-bit codes into a 3-entry dictionary. Below it, a separate quantity column stored as 3 RLE runs that stand for 9 rows.
2. WHERE flag = 'R': evaluate the predicate on the 3 dictionary entries, not on 8 rows. Only entry 2 matches, so the string test becomes code == 2.
3. Compare codes against 2: rows 2 and 4 pass, giving the selection vector [2, 4]. No string was decoded; on a million rows the string work is still 3 comparisons.
4. SUM over the RLE column: 5 x 4 + 3 x 2 + 9 x 3 = 53, using 3 multiply-adds instead of 9 additions. Sorted, low-cardinality columns form long runs, so this gap grows with the data.

The last decision is *when* to turn columns into rows. Abadi, Myers, DeWitt and Madden (ICDE 2007) compare **early materialization** (EM), which stitches the needed columns into tuples as soon as they are read, with **late materialization** (LM), which passes **position lists** (or bitmaps) between column scans and builds tuples only at the end. A position list names the rows that passed a filter, exactly like a selection vector.

Work it on lesson 1's table: 6,000,000 rows of 8-byte columns, `SELECT c1, c2, c3 WHERE c0 < X`, with 1% of rows passing. EM that builds 4-column tuples before filtering copies 6,000,000 x 32 bytes = 192 MB into tuples. LM scans c0, keeps 60,000 positions (240 KB as 4-byte integers, or a 750 KB bitmap), then fetches c1 to c3 only there: 60,000 x 24 bytes = 1.44 MB.

**Animation: Bytes copied into tuples: early versus late (simplified)**
1. At 1% selectivity, building tuples first copies 192 MB; late materialization copies 1.44 MB for the 60,000 survivors. Simplified: counts tuple bytes only, from the 6M-row table of lesson 1.
2. At 50% and 96% the survivors cost 72 MB and 138 MB, and LM also re-reads columns at scattered positions (position lists of 12 MB and 23 MB). The gap closes, and the extra passes can make EM win.

The paper's model and measurements give a heuristic: use late materialization if the output is aggregated, if the predicates are highly selective, or if the input uses lightweight compression (operators can then work on the compressed form); use early materialization for non-selective, non-aggregated, uncompressed data, where re-accessing columns costs more than it saves. It reports that on some workloads LM was an order of magnitude faster, and on others EM won. X100's selection vectors (lesson 7) are late materialization inside one vector.

> **warn:** Late materialization does not automatically cut I/O. Columns are read in pages: with 1,024 values per page and 1% of rows matching at random, the chance that a page holds no match is 0.99 to the power 1,024, about 0.003%, so nearly every page of c1 to c3 is read anyway. LM saves decoding and copying here; it saves I/O when matches are clustered (about 180 of about 17,580 pages when the 1% are contiguous).

> **key:** Lightweight schemes (dictionary, RLE, FOR, delta, patching, FSST, ALP) shrink columns by exploiting order and small ranges, and they let operators filter and aggregate on codes and runs. Keep data in columns as long as possible, and build rows only for what survives.

**Predict:** A user_id column is written in random order. Would `DELTA_BINARY_PACKED` or plain frame of reference over 128-value blocks produce fewer bits per value?

*Answer:* **Frame of reference, usually.** Random order makes neighbors far apart, so deltas span roughly twice the value range (they are signed, then shifted by the minimum delta), and every delta needs about one more bit than a FOR offset. Delta pays off only when neighbors are close, as in sorted keys and timestamps. Writers that analyze each block, as DuckDB's compression framework does, pick the cheaper one per block.

**Quiz:** A block of 128 order dates holds day numbers from 9,500 to 10,100. How many bits per value does frame of reference need, before headers?
A. 14 bits, because 10,100 needs 14 bits
B. 10 bits, because offsets run from 0 to 600
C. 7 bits, because the block has 128 values
D. 32 bits, because dates are 32-bit integers

*Answer:* B. 10 bits, because offsets run from 0 to 600. FOR subtracts the block minimum 9,500, so offsets lie in 0 to 600. The smallest width that holds 600 is 10 bits (2 to the 10 is 1,024). The block length does not set the width; the value range does.

**Quiz:** A report query returns every column of the 2% of rows matching a filter, and the data is dictionary- and RLE-encoded. Per Abadi et al.'s heuristic, which strategy fits?
A. Early materialization, because the query returns every column
B. Either; materialization only changes memory use, not speed
C. Early materialization, because compressed data must be decoded before filtering
D. Late materialization: the filter is highly selective and the input is lightweight-compressed

*Answer:* D. Late materialization: the filter is highly selective and the input is lightweight-compressed. Both conditions in the heuristic point to LM: few rows survive, and operators can filter on compressed codes and runs before any tuple is built. EM would decode and stitch every column of all rows only to drop 98% of them.

## Lesson 6: From tuple-at-a-time to vector-at-a-time execution

Storage is only half the story. Most engines run queries as a tree of operators using the **Volcano** iterator model, named after Goetz Graefe's Volcano research system and called a demand-pull pipeline in the relational operators course: each operator has a `next()` method that returns one tuple, pulling from its children. It is simple and composable, but every tuple pays for virtual calls (indirect calls through a table of function pointers, which the compiler cannot inline), and every expression is evaluated by an *interpreter* that walks an expression tree, because the operator only learns the column types and expressions at query time.

Boncz, Zukowski and Nes measured what that costs (CIDR 2005, the Conference on Innovative Data Systems Research). Their test was TPC-H Query 1 (**Q1**), the pricing summary report: it scans almost all of `lineitem` (about 5.9 of its 6 million rows at scale factor 1) and computes sums and averages of prices, discounts and taxes grouped by two one-letter flag columns, which gives only 4 groups. With no joins and a tiny hash table, it mostly measures how fast an engine evaluates expressions.

In a profile of MySQL 4.1 running Q1 (traced on an SGI machine with a MIPS R12000 CPU), the five functions doing the real arithmetic and aggregation took under 10% of the time; 28% went to the aggregation hash table and most of the rest to record navigation and copying. A single addition (`Item_func_plus::val`, the MySQL routine that evaluates one + node of the expression tree) executed 38 instructions at about 0.8 instructions per cycle, which the paper puts at about 49 cycles (cycles are instructions divided by instructions per cycle, and 38 / 0.8 is close to 50), versus a few cycles for a tight loop. Because each call does one addition, the compiler cannot overlap work across tuples (*loop pipelining*), and the call overhead is amortized over a single value.

MonetDB took the opposite extreme: **column-at-a-time**. Its Monet Interpreter Language (MIL) operators each process an entire column and write a fully materialized result column: every output value is written out to memory as a complete new column before the next operator starts. Interpretation overhead disappears, but on Query 1 the authors found nearly every MIL operator was *memory-bound*: stuck at about 500 MB/s of RAM bandwidth on their machine, and almost twice as fast when the data was shrunk to fit in cache.

**Animation: Order of work for select, compute, compute, aggregate**
1. Column-at-a-time (MonetDB/MIL): each operator runs over all 6M rows and writes a full intermediate column to RAM before the next starts. Simplified: shows ordering only, not measured time.
2. Tuple-at-a-time (Volcano): one row flows up the whole tree per round of next() calls. Nothing is materialized, but every row pays call and interpretation overhead at every operator.
3. Vector-at-a-time (X100): next() returns a vector of about 1000 values per column. Each operator runs a tight loop over the vector, and the intermediate stays in CPU cache for the next operator.

**MonetDB/X100** (the research system VectorWise, now Actian Vector, grew out of) strikes the balance: keep Volcano's pipelined `next()` interface, but pass small, cache-resident vertical chunks of each column called **vectors**. The per-call overhead is now paid once per vector, and the actual work happens in **primitives**: tiny type-specialized functions that loop over arrays, which compilers turn into pipelined (and often SIMD) machine code. In X100's Query 1 trace, a multiplication primitive ran at about 2.2 cycles per tuple, against roughly 49 for MySQL's per-tuple addition.

$$
\text{cycles per tuple}(n) \approx w + \frac{c}{n} + m \cdot \max\!\left(0,\; 1 - \frac{K}{n \cdot B}\right)
$$
*Simplified model: w = work per tuple, c = per-vector call overhead, n = vector size, B = bytes of all live vectors per tuple, K = cache size, m = extra cycles when vectors spill to RAM.*

Read the model term by term. w is the real work per tuple. c / n is the call and interpretation overhead, paid once per vector and shared by its n tuples, so it shrinks as vectors grow. The last term switches on once the live vectors, n x B bytes, outgrow a cache of K bytes: the fraction 1 - K / (nB) of them spills, and spilled tuples pay m extra cycles each to go through RAM.

The plot uses illustrative values w = 3, c = 100, m = 20 and B = 40. Then n = 1 costs 3 + 100 = 103 cycles, n = 1024 costs 3 + 100 / 1024, about 3.1, and with K = 320 KB = 327,680 bytes the cache fills at n = 327,680 / 40 = 8192.

**Animation: Vector size sweet spot (simplified cost model)**
1. n = 1 is tuple-at-a-time: the overhead c dominates (103 cycles per tuple in this model). Growing n amortizes it quickly: about 3.8 cycles at n = 128 and 3.1 at n = 1024.
2. With K = 320 KB (the AthlonMP's combined L1 and L2 in the X100 paper) and about 40 bytes of vectors per tuple, the vectors fill the cache at n = 8192. Beyond that, intermediates spill to RAM and cost rises again.
3. At n = 4M the engine is effectively column-at-a-time and memory-bound again, about 23 cycles per tuple here. A 3 MB cache moves the knee out to about 78,600 tuples.

The real measurements match this shape. X100 used a default vector size of 1024; on Query 1 the best was around 1000, and anything from 128 to 8K worked well. At a vector size of 1 it suffered the same interpretation overhead as MySQL, and at very large sizes, on those 2005 machines, it behaved like MonetDB/MIL. Kersten et al. (VLDB 2018, the International Conference on Very Large Data Bases) found the same in their vectorized engine: vectors smaller than 64 or larger than 64K hurt significantly, and about 1,000 was a good setting for all queries except TPC-H Q3 (a join of customers, orders and line items), which ran 15% faster with 64K. DuckDB, an in-process analytical database built on the same vector-at-a-time design, uses a default `STANDARD_VECTOR_SIZE` of 2048.

> **key:** Vectorization keeps the iterator model but changes its unit from one tuple to a cache-sized vector. That amortizes interpretation overhead (small n is bad) without materializing whole columns in RAM (huge n is bad).

**Quiz:** An engine uses vector size 1,000,000 and its query plan keeps about 60 bytes of live vectors per tuple. Its CPU has 2 MB of L2 per core. What do you predict?
A. It runs fastest, because overhead is amortized over a million values
B. It behaves like tuple-at-a-time, with high interpretation overhead
C. Vector size does not matter once primitives use SIMD
D. It behaves much like column-at-a-time: 60 MB of intermediates spill out of cache, losing the cache-residency benefit and risking memory-bound execution

*Answer:* D. It behaves much like column-at-a-time: 60 MB of intermediates spill out of cache, losing the cache-residency benefit and risking memory-bound execution. 1,000,000 x 60 bytes is 60 MB, far beyond a 2 MB cache, so every intermediate is written to and re-read from RAM, like MonetDB/MIL. Overhead is already negligible by about 1,000 values; going bigger only adds cache misses, and how much they cost depends on memory bandwidth (lesson 12 measures one case).

**Quiz:** In the MySQL profile from the X100 paper, why did one addition cost tens of cycles instead of about 3?
A. The MIPS CPU had no floating-point unit
B. Each call computed a single addition, so the dependent load-add-store chain could not overlap with other tuples and the call overhead was paid per value
C. Addition required a hash-table lookup
D. The data was compressed and needed decoding first

*Answer:* B. Each call computed a single addition, so the dependent load-add-store chain could not overlap with other tuples and the call overhead was paid per value. The paper explains that with one addition per call the compiler cannot pipeline the loop, so four dependent instructions wait on each other (about 20 cycles), and the routine call adds a similar amount again.

## Lesson 7: Inside a vectorized pipeline: primitives and selection vectors

Now follow one vector through X100's simplified version of TPC-H Query 1, the example from the original paper:

`SELECT returnflag, SUM((1 - discount) * extendedprice) FROM lineitem WHERE shipdate < DATE '1998-09-03' GROUP BY returnflag`

The plan is Scan, then Select, then Project, then Aggregate. Only the 4 referenced columns are scanned.

**Animation: X100 plan for simplified Query 1 and the primitives it calls**
1. Scan produces one vector per column (shipdate, discount, extendedprice, returnflag), about 1000 values each.
2. Select does not copy the qualifying rows. It produces a selection vector: the positions that passed the predicate.
3. Project computes 1 - discount and the product only at the selected positions, writing results at the same positions. The input vectors are left untouched.
4. Aggregate hashes returnflag for the selected rows and adds each product to its group; lesson 8 shows how a whole vector finds its groups. After the last vector, the hash table is the answer.

**Animation: One 8-row vector through Select, Project and Aggregate**
1. A toy vector of 8 rows (real vectors hold about 1000). Dates are month-day in 1998; the predicate is shipdate < 09-03.
2. select_lt_date marks rows 0, 2, 4, 5 and 7. The selection vector stores those 5 positions, sel = [0, 2, 4, 5, 7]; no data is moved.
3. map_sub then map_mul visit only the selected positions: (1 - 0.05) x 100 = 95, 1.00 x 50 = 50, 0.90 x 400 = 360, 0.98 x 150 = 147, 0.92 x 120 = 110.4. Unselected slots are never computed.
4. aggr_sum adds each product to its returnflag group: A gets 95 + 147 = 242, R gets 50, N gets 360 + 110.4 = 470.4.

X100's addition primitive, from the paper, shows the whole idea in a few lines. It takes the vector length, a result array, two input columns, and an optional selection vector `sel`. With `sel` it loops over the selected positions; without it, over every position. The `__restrict__` qualifiers promise the arrays do not overlap, which frees the compiler to pipeline and vectorize the loop. X100 generated hundreds of such primitives from short patterns rather than writing them by hand.

```
void map_plus_double_col_double_col(int n, double *__restrict__ res,
    double *__restrict__ col1, double *__restrict__ col2,
    int *__restrict__ sel) {
  if (sel) {
    for (int j = 0; j < n; j++) { int i = sel[j]; res[i] = col1[i] + col2[i]; }
  } else {
    for (int i = 0; i < n; i++) res[i] = col1[i] + col2[i];
  }
}
```
*The vectorized addition primitive as printed in the MonetDB/X100 paper (lightly reformatted).*

Selections are written without an if statement for a reason. A CPU guesses which way each branch will go so it can keep executing ahead; when a guess is wrong (a *branch misprediction*) it throws that work away and restarts from the branch. When rows match at random, the guess is wrong often, so a branch-free loop that does the same work for every row is faster.

**Animation: A branch-free selection primitive building the selection vector**
1. Instead of an if, the primitive always writes i into res[k] and advances k by the comparison result (0 or 1). No branch means no misprediction when matches are random.
2. i = 0: 08-30 < 09-03 is true, res[0] = 0 and k becomes 1.
3. i = 1: 09-05 fails. res[1] = 1 is written but k stays 1, so the next write overwrites it.
4. i = 2 to 6: rows 2, 4 and 5 match; rows 3 and 6 do not.
5. i = 7: 07-31 matches. The function returns k = 5, the number of selected rows, and res holds the selection vector.

Primitives that each do one operation must load two inputs and store one output for one unit of work, so vectorized code tends to become load/store bound: limited by memory loads and stores rather than by arithmetic. X100 therefore also supports **compound primitives** that fuse a small expression tree (for example `(1 - discount) * price`) into one loop, passing intermediates through registers; the authors report these often ran about twice as fast as chains of single-function primitives.

> **warn:** A selection vector is not a filtered copy. Downstream primitives read the original vectors at the listed positions. That avoids copying, but the reads are now indirect and sparse, which matters for SIMD (lesson 10).

> **key:** Vectorized engines split work into type-specialized primitives over arrays, and pass filters along as lists of positions instead of moving data.

**Quiz:** After Select, a vector of 1024 rows has a selection vector of length 900. The next primitive computes price x quantity. Which is the usual behavior?
A. It loops over the 900 positions in the selection vector and writes results at those same positions
B. It first copies the 900 rows into new contiguous vectors, then computes
C. It computes all 1024 rows and Select is re-applied afterwards
D. It switches to tuple-at-a-time for the selected rows

*Answer:* A. It loops over the 900 positions in the selection vector and writes results at those same positions. X100 primitives accept an optional selection vector and compute only for those positions, writing at the same positions, because leaving the child's vectors intact is usually cheaper than copying the selected data.

**Quiz:** Why does the branch-free select loop write res[k] = i even for rows that fail the predicate?
A. It is a bug that wastes memory
B. Because the selection vector must have length n
C. So the loop has no data-dependent branch; a failing row's write is simply overwritten by the next one
D. To keep the output sorted

*Answer:* C. So the loop has no data-dependent branch; a failing row's write is simply overwritten by the next one. Writing unconditionally and advancing k by the 0/1 comparison result removes the branch. With unpredictable predicates this avoids branch mispredictions; the stray write is harmless since k did not advance.

## Lesson 8: Vectorized hash joins and hash aggregation

The relational operators course covers the hash join itself: build a hash table on the smaller input, then probe it with every row of the larger one. Written for one tuple at a time, the probe is a single loop: hash the key, walk the bucket's chain, compare keys, hand each match to the parent. A compiled engine, one that generates machine code for each query (lesson 10 compares the two styles), produces exactly that loop.

A vectorized engine cannot. Its primitives each do one simple thing over a whole vector, so the probe must be split into steps that each run over all rows at once. Kersten et al. (VLDB 2018) built a vectorized engine, Tectorwise, and a compiled one, Typer, with the same algorithms; Tectorwise's probe has the shape below, and this lesson walks through it, then does the same for GROUP BY.

```
int HashJoin::next() {
  int n = probe->next();                   // a vector of probe tuples
  vec<int> hashes = probeHash_.eval(n);     // primitive: hash key columns
  vec<Entry*> candidates = ht.findCandidates(hashes); // gather bucket heads
  vec<Entry*, int> matches = {};
  while (candidates.size() > 0) {
    vec<bool> isEqual = compareKeys_.eval(n, candidates); // one primitive per key column
    hits, candidates = extractHits(isEqual, candidates);  // misses follow chains
    matches += hits;
  }
  buildGather_.eval(matches);   // copy build-side columns for the parent
  return matches.size();
}
```
*The vectorized probe from Figure 2b of Kersten et al., lightly simplified. Each step is a loop over a vector, not over one tuple.*

Read it as four primitives. `probeHash` hashes the key column(s) of the whole vector into a vector of hashes. `findCandidates` turns each hash into a bucket and **gathers** (loads from computed addresses) the bucket's first entry, dropping rows whose bucket is empty. `compareKeys` checks key equality for every candidate, one primitive per key column for composite keys. `extractHits` splits the result: equal keys become matches, and the rest move to the next entry of their chain and stay in the candidate list. The loop ends when no candidates remain, and `buildGather` finally copies the needed build-side columns for the matches.

**Animation: Probing 8 keys against a 4-bucket chained table**
1. Build side: 6 unique keys, hash = key mod 4 (a toy hash), each inserted at the head of its bucket's chain. Bucket heads: 0 to b3 (20, then 12), 1 to b5 (9, then 5), 2 empty, 3 to b4 (3, then 7).
2. probeHash computes all 8 hashes in one loop: 3, 0, 2, 1, 0, 3, 3, 1. Each iteration is independent of the others.
3. findCandidates gathers each bucket's head entry. p2 hits empty bucket 2 and drops out immediately; the other 7 rows become candidates.
4. Round 1, compareKeys on 7 candidates: p3 (9), p4 (20) and p6 (3) match. The other four follow their chain's next pointer: p0 and p5 to b1, p1 to b0, p7 to b2.
5. Round 2 on 4 candidates: p0 (7), p1 (12) and p7 (5) match. p5 (11) does not, and b1 has no next entry, so it leaves the list. No candidates remain.
6. Output: two position vectors, probe [3, 4, 6, 0, 1, 7] and build [5, 3, 4, 1, 0, 2], found with 11 key comparisons in 2 rounds. Rows are not copied; buildGather fetches only the columns the parent needs.

This shape is why vectorized engines do well on join-heavy queries. Kersten et al. found that Tectorwise's join advantage grew to 40% for larger data and hash tables, and the CPU's memory-stall counter explained it: the probe loop does nothing but probes, so the out-of-order engine (the CPU logic that runs later independent instructions while earlier ones wait) can run far ahead and keep many cache-missing loads in flight. The compiled engine's loop mixes scan, filter, probe and aggregation, so its instruction window fills sooner and it has fewer misses outstanding. This is the effect behind the Q9 and Q3 results in lesson 10.

Both of their engines stored hash table entries in row format for cache locality and chained collisions. They also used 16 unused bits of each pointer as a small Bloom-filter-like tag, so most probe misses skip the chain.

**Predict:** Every probe in a large table misses the cache. Why would the vectorized loop over 1,000 probes finish sooner than a fused tuple-at-a-time loop doing the same 1,000 probes, when both execute the same number of cache misses?

*Answer:* Because the misses **overlap**. In the vectorized gather loop the 1,000 loads are independent and the loop body is tiny, so the CPU issues many of them before the first one returns. In the fused loop each iteration also filters, computes and aggregates, so fewer probe loads fit in the out-of-order window at once and more of the miss latency is waited out one by one. Kersten et al. saw almost identical last-level cache miss counts in both engines; the stall cycles differed.

When the build side is far larger than the caches, two classic fixes appear. **Software prefetching** asks for a bucket's cache line before it is needed. Kersten et al. describe relaxed operator fusion in Peloton (a research database from Carnegie Mellon that compiles queries), which batches tuples inside compiled code so it can add SIMD and prefetch instructions, much like a vectorized engine. **Radix partitioning** splits both inputs by some bits of the hash until each build partition fits a cache-resident table. Polychroniou, Raghavan and Ross (SIGMOD 2015) compare joins with no partitioning (one shared table built with atomic instructions), minimal partitioning (one table per thread) and maximal partitioning (partitions small enough for cache, typically L1). Partitioning buys cache hits with extra passes over the data; which join to choose is planning, covered in the relational operators course.

**Hash aggregation** reuses the probe. For each vector the engine first finds every row's group in the hash table with the same candidate loop. Rows whose group is missing need a new one, but inserting one group per such row would be wrong: two rows of the same vector with the same new key would create the group twice. Tectorwise therefore partitions the group-less rows by key and adds one group per partition. Once every row has a group id, aggregation primitives update the aggregates with one tight loop each, a **scatter** (stores to computed addresses): `sum[gid[j]] += value[j]`. Kersten et al. note that, unlike the join, aggregation incurs extra work in vectorized form.

**Animation: Grouping lesson 7's five selected rows by returnflag**
1. Input from lesson 7: the selection vector [0, 2, 4, 5, 7] with flags A, R, N, A, N and discount prices 95, 50, 360, 147 and 110.4. The table starts empty.
2. Primitive 1 runs over all five rows. A, R and N are new and get ids 0, 1 and 2 in first-seen order (in the real engine through the partition step above); the second A and N find existing groups.
3. Primitive 2 is one tight loop of indexed adds: sum[0] gets 95 + 147, sum[1] gets 50, sum[2] gets 360 + 110.4. No per-tuple function call is made.
4. The result matches lesson 7's figure: A 242, R 50, N 470.4. After the last vector the hash table holds the final answer.

Small key domains skip hashing entirely. MonetDB/X100 offers three aggregation operators: **direct aggregation** for small types whose bit representation has a known small domain, **ordered aggregation** when group members arrive together, and hash aggregation otherwise. Query 1 groups by two one-byte flags, and the paper notes that two single-byte characters can never form more than 65,536 combinations, so their combined bits index the array of aggregates directly. X100's Query 1 trace runs exactly that: a `map_directgrp` primitive computes the index and `Aggr(DIRECT)` updates the sums.

> **warn:** A vectorized hash join does not copy matching rows into new tuples at every step. It carries pairs of positions (probe row, build entry) and gathers only the columns the parent needs, once. Copying whole rows per round would waste the bandwidth the column layout saved.

> **key:** Vectorized probing splits one complex loop into simple loops over a vector: hash, gather candidates, compare, follow chains, gather payload. The simple loops let the CPU overlap many cache misses. Aggregation finds group ids the same way, then updates aggregates with scatter loops.

**Quiz:** In a probe vector of 1,024 rows, the build side has unique keys and every bucket chain has length 1. 30% of the probe keys have a match. How many compareKeys rounds does the loop run?
A. 1,024, one per probe row
B. About 307, one per matching row
C. Exactly 1: after the first comparison no miss has a next entry to follow
D. 2, because misses always get a second chance

*Answer:* C. Exactly 1: after the first comparison no miss has a next entry to follow. Each round compares all remaining candidates at once. With chains of length 1, a candidate either matches in round 1 or has no next entry and leaves, so the candidate list is empty after one round. Longer chains add rounds, not per-row loops.

**Quiz:** Two rows in the same vector carry a new group key K that is not yet in the aggregation hash table. What goes wrong if the engine simply inserts one new group for every row that found no group?
A. Nothing; the second insert overwrites the first
B. K ends up with two groups, so its aggregate is split and the result is wrong
C. The hash table must be rebuilt from scratch
D. The vector has to be processed one tuple at a time

*Answer:* B. K ends up with two groups, so its aggregate is split and the result is wrong. Both rows missed in the same lookup pass, so each would add its own entry for K and the sums would be split across duplicates. Tectorwise partitions the group-less rows by key first and adds one group per partition.

## Lesson 9: Using every core: pipelines and morsel-driven parallelism

Four cores scan 4,000,000 rows. The obvious plan splits the table into four ranges of 1,000,000 rows, one per core. That finishes in a quarter of the time only if every row costs the same. If the first range holds most of the rows that pass a filter and go on to probe a hash table, its core works long after the others go idle.

To see where the work can be split, first name the units of a plan. A **pipeline** is a chain of operators that hand each tuple (or vector) on without storing it. It ends at a **pipeline breaker**, an operator that must consume all of its input before it can produce output, such as building a hash table, sorting or aggregating (the blocking nodes of the relational operators course).

**Animation: Three pipelines of a 3-way join (after Leis et al.)**
1. Pipeline 1 scans and filters T and ends at a breaker: building T's hash table. No tuple can probe it until the build is complete.
2. Pipeline 2 does the same for S. The paper runs pipelines of one query one after another; running independent ones side by side rarely helps and can hurt cache locality.
3. Pipeline 3 streams the large table R through both probes to the result without materializing anything. Each pipeline can be spread over all cores.

**Morsel-driven parallelism** (Leis, Boncz, Kemper and Neumann, SIGMOD 2014, built for HyPer, a main-memory database from TU Munich that compiles queries to machine code) splits each pipeline's input into **morsels**, small fragments of input tuples. The authors found experimentally that about 100,000 tuples per morsel balanced quick reaction, load balance and low overhead. One worker thread is created per hardware thread and pinned to it. A **dispatcher** hands out tasks, each a pipeline job plus one morsel, and a worker asks for its next task as soon as it finishes one.

The degree of parallelism is not fixed in the plan: workers can be moved between queries at any morsel boundary, which the paper calls elasticity. On multi-socket machines (NUMA, non-uniform memory access, where each socket has its own nearer memory) the dispatcher prefers morsels stored on the worker's own socket, and steals from other sockets only when its own run out.

**Animation: 4 threads, 40 morsels, the first 10 four times as costly**
1. Static ranges: each thread takes 10 consecutive morsels. Thread 0 gets the 10 heavy ones (4 units each) and runs 40 units; the others finish at 10 and then sit idle. Simplified cost model, computed by script.
2. Morsel dispatch: each free thread pulls the next morsel. The heavy ones spread over all four threads and everyone finishes within one morsel of each other, at 18 units against an ideal of 70 / 4 = 17.5.

The worked numbers: 40 morsels of 100,000 tuples, where the first 10 cost 4 units each (their rows pass the filter and probe) and the other 30 cost 1. Static ranges finish at 40 units, morsels at 18. The paper describes the second outcome as a photo finish: all threads working on a pipeline finish within the time it takes to process one morsel.

The same mechanism absorbs slow cores. With uniform work but one core shared with another query and running at half speed, static ranges finish at 20 units (that core's 10 morsels take twice as long), while morsel dispatch finishes at 12 because the slow core simply takes fewer morsels. Computed by the same script.

Shared hash tables need care. Leis et al. build a join's hash table in **two phases**. In phase 1 each thread filters its morsels and appends the surviving tuples to its own thread-local storage area, with no synchronization. Then the exact number of tuples is known, so the global hash table is allocated at exactly the right size, avoiding the high cost of growing a table under parallel inserts. In phase 2 the threads scan their areas and insert pointers into the table with the atomic compare-and-swap instruction, lock-free. Probing afterwards only reads the table, so the probe pipeline needs no synchronization at all.

**Animation: Two-phase parallel hash build**
1. Phase 1: workers ask for build-side morsels and write the filtered tuples into their own local areas. Nothing is shared, so nothing is locked.
2. When all build morsels are done, the total count of surviving tuples is known exactly, so the global table is allocated once at the right size.
3. Phase 2: each worker scans its own area and links pointers into buckets with compare-and-swap. A failed CAS just retries, so no locks are needed.
4. Then the dispatcher schedules the probe pipeline. Probes only read the table, so they run on every core without synchronization.

Aggregation also runs in two phases. Phase 1: each thread pre-aggregates its morsels into a small, fixed-size thread-local hash table, which absorbs the heavy hitters (keys that occur very often) cheaply; when it fills up, its groups are flushed into overflow partitions by hash. Phase 2: partitions are exchanged, each thread aggregates whole partitions into its own table, and each finished partition is pushed straight to the next operator while it is still in cache. Because an aggregate cannot output anything before reading all its input, partitioning replaces the single shared table used for joins.

The scheme is independent of how a pipeline is executed. Kersten et al. built it into both their vectorized and compiled engines, and both scaled well. The original VectorWise used exchange operators instead (plan operators that split and merge streams across a thread count fixed at plan time); on their 10-core, 20-thread machine, HyPer's average speedup on five TPC-H queries was 11.7x against VectorWise's 7.2x.

> **tip:** Where to go deeper: thread pools, run queues and stealing are covered in the optional work-stealing thread pools course (not a prerequisite), and PostgreSQL's Gather-based parallel query with partial and finalize aggregation in the relational operators course. This lesson only covers how a columnar engine cuts its work into morsels.

> **warn:** Morsel size is a tradeoff, not a detail. Tiny morsels make the dispatcher a hot spot and add per-task overhead; huge morsels bring back the imbalance of static ranges, because the finish line can be no tighter than one morsel. Leis et al. measured that overhead became negligible above about 10,000 tuples on their 64-thread machine, and use about 100,000 as a balance of elasticity, load balance and overhead.

> **key:** Split every pipeline into small morsels that idle threads pull from a dispatcher. Load balance, skew resistance and changing the number of threads mid-query all follow from that one choice; shared hash tables are built in two phases so the hot path needs no locks.

**Quiz:** A scan has 64 morsels on 8 threads. Morsels 0 to 7 cost 9 units each, the rest 1 unit. With static ranges of 8 consecutive morsels per thread, and with morsel dispatch, when does the scan finish?
A. Static 72, morsels 16
B. Static 16, morsels 16
C. Static 72, morsels 72
D. Static 9, morsels 16

*Answer:* A. Static 72, morsels 16. Static ranges give thread 0 all eight heavy morsels: 8 x 9 = 72 units, while the others finish at 8. Total work is 72 + 56 = 128, so the ideal is 16; with each free thread pulling the next morsel, every thread takes one heavy morsel and seven light ones and all finish at 16 (computed by script).

**Quiz:** Why does the two-phase hash build first copy filtered tuples into thread-local areas instead of inserting them straight into the shared table?
A. To sort the tuples before insertion
B. Because the probe side must be read first
C. Local copies compress better
D. It needs no synchronization, and it reveals the exact tuple count so the table is sized once and never grows

*Answer:* D. It needs no synchronization, and it reveals the exact tuple count so the table is sized once and never grows. Phase 1 is synchronization-free because each thread writes only its own area. Afterwards the exact count is known, so the table is allocated perfectly sized; growing a table during parallel inserts is costly. Phase 2 then inserts with lock-free compare-and-swap.

## Lesson 10: SIMD, compiled queries and where columnar engines hit limits

Primitives over flat arrays look like perfect SIMD targets. Kersten et al. tested this on an AVX-512 Skylake-X CPU (an Intel processor generation), which can execute two 512-bit operations per cycle. A 512-bit register holds 512 / 32 = 16 values of 32 bits, so two operations give 32 values per cycle, against 4 for scalar code. A selection primitive maps neatly to AVX-512: a vector compare produces a mask (one bit per lane, set where the value passed), and a *compress store* writes out the positions whose mask bit is set.

Their test query is TPC-H Query 6 (Q6): a scan of `lineitem` that filters on ship date, discount and quantity and sums extendedprice x discount over the rows that pass. Filters are described by their *selectivity*, the fraction of rows that pass: at 40% selectivity, 4 of every 10 rows survive.

**Predict:** In a microbenchmark (8192 32-bit integers in L1 cache, dense input) the AVX-512 selection was 8.4x faster than branch-free scalar code. What speedup would you expect on the full TPC-H Query 6, where almost 90% of time is in SIMD primitives?

*Answer:* Only **1.4x**. From the second filter on, each selection primitive reads through a selection vector, so it must gather values from scattered positions; with 40% selectivity that limited the gain to at most 2.7x. On large data the scan is memory-bound, and below about 50% selectivity scalar and SIMD ran nearly equal. In Q6 only the first filter (selecting 43% of rows) really benefited.

**Animation: AVX-512 selection speedup over scalar (Kersten et al., VLDB 2018)**
1. Best case: contiguous 32-bit values already in L1. Compare plus compress store gives 8.4x.
2. Selection vectors force sparse gathers: at 40% selectivity the gain is at most 2.7x.
3. In a real query, memory stalls and later sparse filters leave 1.4x end to end. SIMD helps most where data is dense and in cache.

Vectorization is not the only way to kill interpretation overhead. **Data-centric code generation** (pioneered by HyPer, a main-memory database from TU Munich) compiles each pipeline of the query (lesson 9: a chain of operators that hand a tuple along without storing it, ending at a pipeline breaker such as building a hash table) into one tight loop that pushes a tuple through all operators while it sits in registers. Kersten et al. built both styles in one system with identical algorithms (Typer compiled in HyPer's style, Tectorwise vectorized in VectorWise's style):

- Compiled code was 74% faster on Q1 (arithmetic-heavy, few cache misses): vectorized code executed up to 2.4x more instructions because each primitive materializes its result.
- Vectorized code was 32% faster on Q9 (a six-table join) and 4% on Q3 (hash-join heavy): independent probes (hash table lookups) in a tight loop let the CPU overlap more cache misses, the probe loop of lesson 8.
- Overall the two were close: small gaps next to the one to two orders of magnitude the authors cite between HyPer and PostgreSQL.

Real systems mix the two styles, as Kersten et al. survey. HyPer, a compiling engine, scans its compressed storage format, Data Blocks, with vectorized, precompiled code, because generating code for every combination of columns and compression formats would explode; it compiles the rest of the plan. Peloton's relaxed operator fusion goes the other way inside compiled code, cutting pipelines into stages that work on batches of tuples so it can use SIMD and prefetching. X100's compound primitives (lesson 7) fuse a few fixed expression patterns that were compiled ahead of time; fusing arbitrary primitives of each query into one loop would need JIT compilation (compiling code at run time), which Kersten et al. note had not yet been built into any system by 2018. Apache Impala keeps its operators apart and passes batches of tuples, while generating code for the functions inside each operator.

**Animation: A modern columnar scan, end to end**
1. Lessons 1 and 2: read only needed columns, and use min/max stats to skip row groups and pages before any data is fetched.
2. Lessons 2 to 5: decode the surviving pages into flat, typed column vectors with validity bitmaps. Some engines keep dictionary or constant encodings alive in the vector (DuckDB has dictionary and constant vectors).
3. Lessons 6 to 9: operators pull cache-sized vectors and run primitives with selection vectors. Only the final result is assembled into rows.

Where columnar engines struggle:

- **Point lookups and narrow updates.** Fetching or changing one full row touches every column; engines lean on delta stores and periodic merges (lesson 11).
- **Wide** `SELECT *` **results.** Tuple reconstruction at the end costs one access per column per row; late materialization helps by building rows only for survivors.
- **Small or unclustered data.** Min/max pruning needs sorted or clustered data; on random data every row group overlaps the predicate.
- **Very selective, dependent filters.** Sparse selection vectors erode SIMD gains, as the Q6 result shows.

> **tip:** When tuning a columnar query, check in this order: are only the needed columns read, are row groups and pages pruned (sort or cluster on common filter columns), is data dictionary-encoded where cardinality (the number of distinct values) is low, and only then look at CPU-level effects like SIMD.

> **key:** Columnar storage cuts bytes moved; vectorized execution cuts instructions per byte. SIMD multiplies the second only when data is dense and in cache.

**Quiz:** A team's query is a long arithmetic expression over in-cache columns with almost no joins. Per Kersten et al., which engine style tends to win and why?
A. Vectorized, because it hides cache-miss latency better
B. Compiled (data-centric), because it keeps intermediates in registers and executes fewer instructions
C. Neither; Volcano tuple-at-a-time is best for arithmetic
D. Vectorized, because SIMD always gives 8x on arithmetic

*Answer:* B. Compiled (data-centric), because it keeps intermediates in registers and executes fewer instructions. For computation-heavy, cache-resident queries like Q1, the compiled engine was 74% faster: vectorized primitives materialize every intermediate, costing extra loads, stores and instructions. Vectorized engines win on join-heavy, cache-miss-bound queries.

**Quiz:** A dashboard runs SELECT * WHERE order_id = X on a 60-column Parquet table, one order at a time, thousands of times a minute. Which lesson 10 limitation does this hit, and what helps?
A. Sparse selection vectors; a wider SIMD unit fixes it
B. Point lookups and wide results: each lookup touches all 60 columns, so a row store or a key-value index serves this better
C. None; min/max pruning makes columnar files ideal for point reads
D. Compiled execution, because it keeps the row in registers

*Answer:* B. Point lookups and wide results: each lookup touches all 60 columns, so a row store or a key-value index serves this better. Even with perfect pruning, each lookup reads and decodes a page or more from each of 60 column chunks and reconstructs one row: one access per column. Columnar layouts pay off when queries read few columns of many rows; frequent single-row reads belong in a row store or an index next to the lake.

## Lesson 11: Writes in a column store: delta stores, merges and deletion vectors

Change one row of lesson 1's table, all 16 columns of it. A row store rewrites one page, because the row is contiguous. A pure column store must touch 16 places, one block in each column, and every touched block may be compressed, so it must be decoded, changed and re-encoded. This is the per-column update cost lesson 1 quoted from the MonetDB/X100 authors: one I/O per column for a single row update or delete.

Every production column store therefore has a separate write path. The shapes differ, but the idea is the same: keep the big column files read-optimized and immutable, absorb changes somewhere cheap, and merge them in later.

C-Store (Stonebraker et al., VLDB 2005) made the split explicit. A small **Writeable Store** (WS) handles fast inserts and updates. A much larger **Read-optimized Store** (RS) holds the compressed columns and accepts only one kind of insert: batches moved in by the **tuple mover**. Inserts go to WS, deletes are only *marked* in RS (C-Store keeps a deleted record vector) and purged later, and an update is a delete plus an insert. Queries must read both stores.

The tuple mover runs in the background. Using a variant of the LSM-tree idea, its merge-out process merges ordered WS data with large RS blocks into a new copy of the RS segment, dropping rows deleted long enough ago, and installs the new copy when done.

**Animation: C-Store's write path: WS, RS and the tuple mover**
1. Inserts, and the insert half of every update, go to the small WS. Nothing in the large compressed RS is rewritten for them.
2. Deletes, and the delete half of every update, only mark rows in RS. The compressed column blocks stay as they are until the tuple mover runs.
3. A query reads both stores and ignores rows marked deleted. Its answer is the same as if every change had already been merged.
4. In the background the tuple mover merges WS batches with RS blocks into a new RS segment and drops purged rows. Bulk sequential writes replace many small random ones.

MonetDB/X100 uses the same idea with **delta structures**. Column fragments are immutable. A delete adds the tuple's id to a **deletion list**; an insert appends to separate **delta columns**, all stored together in one chunk, so either operation costs one I/O. Delta columns are never compressed, so updates do not complicate the compression schemes. When they grow beyond a small percentage of the table, the storage is reorganized so the columns are current and the deltas empty again.

Today's systems use the same three ingredients under different names:

- **ClickHouse MergeTree**: each insert creates a new data *part* sorted by the primary key; a background process merges parts into larger ones (parts of different partitions are never merged), and the sparse primary index points at blocks of 8,192 rows called granules by default.
- **DuckDB**: row groups of about 120,000 rows, with columns in fixed-size blocks so in-place ACID deletes and updates can reuse them.
- **Parquet-based table formats**: files are immutable. Delta Lake's docs: without deletion vectors, deleting one row rewrites the whole Parquet file; with them, rows are marked removed and the marks are applied on read until a rewrite (OPTIMIZE or REORG ... APPLY (PURGE)). The Delta protocol stores them as RoaringBitmaps, a compressed bitmap format, of row indexes. The [Iceberg spec](https://iceberg.apache.org/spec/) uses deletion vectors from v3 on; v2 used position delete files of (file path, row position) pairs. How such tables commit is covered in the optional object storage databases course.

**Animation: A scan that applies a deletion vector as a selection vector**
1. One immutable 10-row data file, never rewritten for a delete. (Real files hold millions of rows.)
2. Rows 2, 6 and 7 are deleted: the table format records their positions in a bitmap next to the file instead of rewriting it.
3. The scan turns the bitmap into a selection vector of live rows, [0, 1, 3, 4, 5, 8, 9], exactly like the output of a filter primitive. No data moved.
4. The query's own filter narrows the same selection vector: price > 100 keeps rows 0, 4 and 9. Deleted rows 2, 6 and 7 (300, 400, 150) would all have passed, which is why deletes must be applied first.

Each design trades write cost against read cost, in the vocabulary of the B-trees vs LSM-trees course: write amplification is the bytes physically written per byte of logical change. Rewriting a 128 MB file of 1,000,000 rows to delete one 128-byte row writes 128 MB for 128 bytes of change, an amplification of 1,000,000. A deletion vector writes a small bitmap and a commit record instead, but every later scan reads the deleted rows and checks the bitmap, until compaction rewrites the file. Merging later does the expensive rewrite once, for many changes at a time.

**Predict:** A Parquet file has 30% of its rows marked deleted in a deletion vector, and no compaction has run. How much more data does a full scan read per live row than right after compaction?

*Answer:* **About 1.43x.** The scan still reads and decodes every row and then drops 30% of them, so it reads 1 / 0.7 = 1.43 rows per live row. Its min/max statistics also stay looser than necessary, because they still cover the deleted rows. Running compaction (for example Delta Lake's OPTIMIZE or REORG) rewrites the file with only live rows and brings this back to 1.0.

> **warn:** Delta structures are not free. X100's delta columns are uncompressed and not indexed, so every query must read them; that is why they are kept small and folded back in. Skipping merges trades a cheap write today for slower reads on every query until compaction runs.

> **key:** Column stores keep their big compressed columns immutable and absorb changes in a side structure: a writeable store, delta columns, new parts, or deletion vectors. Reads merge the main data with the deltas, usually by applying deletes as a selection vector, and background merges fold the deltas back in.

**Quiz:** A data lake table on Parquet receives a few thousand single-row deletes per hour, and readers scan it all day. Which approach fits best?
A. Rewrite each affected Parquet file immediately on every delete
B. Store the table as Arrow IPC files instead
C. Record deletes as deletion vectors (or position deletes) and compact the files periodically
D. Lower the row group size to 1,000 rows so rewrites are cheap

*Answer:* C. Record deletes as deletion vectors (or position deletes) and compact the files periodically. Rewriting a whole file per deleted row gives enormous write amplification. Deletion vectors (or legacy position delete files) mark rows without rewriting, scans apply them as a selection vector, and periodic compaction removes the read overhead in bulk.

**Quiz:** In C-Store, how is an UPDATE of one row executed?
A. The value is overwritten in place inside the compressed RS column
B. As a delete marked in RS plus an insert into WS, merged into RS later by the tuple mover
C. The whole RS segment is rewritten immediately
D. Updates are rejected; C-Store is read-only

*Answer:* B. As a delete marked in RS plus an insert into WS, merged into RS later by the tuple mover. The paper implements updates as an insert and a delete: the new version goes to the Writeable Store, the old one is marked deleted in the Read-optimized Store, and the tuple mover later merges WS into a new RS segment, purging deleted rows.

## Lesson 12: Lab: inspect Parquet pruning and build a tiny vectorized engine

Time to measure the course's models instead of trusting them. You need Python 3 with NumPy and a C compiler; pyarrow and DuckDB are optional. Every number in this lesson was measured on an Arm CPU with NEON SIMD and 128-byte cache lines, running each benchmark on one thread and keeping the best of several runs. Your numbers will differ: read the shapes, then explain your own output.

The lab has four parts: zone-map pruning on a synthetic `lineitem`, reading a real Parquet footer, a Q1-style query three ways with a vector-size sweep, and filters with branches, selection vectors and masks.

**Part 1: pruning.** The first script needs only NumPy. It builds a 6,000,000-row shipdate column (uniform day numbers from 1992-01-01 to 1998-11-30), cuts it into row groups of 1,048,576 rows or 122,880 rows (120 x 1,024; DuckDB's storage uses row groups of about 120K rows), and applies lesson 2's min/max test for `shipdate >= 1998-06-01`, once in arrival order and once sorted.

```
import numpy as np
rng = np.random.default_rng(5)
N = 6_000_000
shipdate = rng.integers(0, 2526, N)          # days since 1992-01-01, uniform
CUT = 2343                                   # 1998-06-01: WHERE shipdate >= CUT
for order in ["unsorted", "sorted"]:
    col = shipdate if order == "unsorted" else np.sort(shipdate)
    for rg in [1_048_576, 122_880]:
        groups = [col[i:i + rg] for i in range(0, N, rg)]
        read = sum(1 for g in groups if g.max() >= CUT)    # min/max test
        print(f"{order:8} row group {rg:>9,} rows: {len(groups):3} groups, read {read:3}")
print(f"matching rows: {(shipdate >= CUT).mean():.1%}")
```
*Part 1: min/max row-group pruning, simulated with NumPy.*

```
unsorted row group 1,048,576 rows:   6 groups, read   6
unsorted row group   122,880 rows:  49 groups, read  49
sorted   row group 1,048,576 rows:   6 groups, read   1
sorted   row group   122,880 rows:  49 groups, read   4
matching rows: 7.3%
```
*Output.*

Unsorted, every group spans almost the full date range, so nothing is skipped at either size. Sorted, the 7.3% of matching rows sit in one contiguous stretch: with 1,048,576-row groups the reader must still read 1 of 6 groups (the last, shorter group of 757,120 rows, about 13% of the rows), while 122,880-row groups read 4 of 49 (about 8%), close to the 7.3% that actually match. Smaller groups prune more finely, at the price of more footer metadata, as lesson 2 said.

```
# Needs pyarrow; the query step also needs DuckDB.
import numpy as np, pyarrow as pa, pyarrow.parquet as pq
rng = np.random.default_rng(5)
sd = rng.integers(0, 2526, 6_000_000)            # shipdate as a day number
for name, col in [("unsorted", sd), ("sorted", np.sort(sd))]:
    t = pa.table({"shipdate": col, "price": rng.uniform(900, 105000, col.size)})
    pq.write_table(t, f"{name}.parquet", row_group_size=122_880)
    md = pq.ParquetFile(f"{name}.parquet").metadata  # parses only the footer
    skip = 0
    for i in range(md.num_row_groups):
        st = md.row_group(i).column(0).statistics     # shipdate chunk stats
        if st.has_min_max and st.max < 2343:          # WHERE shipdate >= 2343
            skip += 1
    c = md.row_group(0).column(0)
    print(name, md.num_row_groups, "groups,", skip, "skippable,",
          c.encodings, c.total_compressed_size, "bytes in group 0")

-- Optional, not run here: DuckDB reads the same footer and runs the query.
SELECT row_group_id, stats_min, stats_max, total_compressed_size
FROM parquet_metadata('sorted.parquet') WHERE path_in_schema = 'shipdate';
EXPLAIN ANALYZE SELECT sum(price) FROM 'sorted.parquet' WHERE shipdate >= 2343;
```
*Part 2 (needs pyarrow; the SQL needs DuckDB): write real Parquet files, read their footers, then run the query with per-operator row counts. Shown without output.*

If you run Part 2, check three things: the skippable counts should match Part 1 for the same row group size; `encodings` shows which of lesson 2's encodings the writer chose for shipdate; and `total_compressed_size` should be far smaller for the sorted file, because sorted dates turn into short dictionary ids and long runs. The [pyarrow write_table docs](https://arrow.apache.org/docs/python/generated/pyarrow.parquet.write_table.html) list the other writer knobs, such as the page index and Bloom filter options, and DuckDB documents the columns of [parquet_metadata](https://duckdb.org/docs/current/data/parquet/metadata).

**Part 3: one query, three ways.** The script below runs lesson 7's simplified Query 1 (filter on shipdate, compute (1 - discount) x price, sum per returnflag) on 4,194,304 rows. `q1_tuple` handles one row per loop iteration in plain Python, an interpreter like Volcano's. `q1_vector` calls NumPy primitives on n rows at a time and passes a selection vector from the filter to the projection, like X100. Its largest setting, n = 4,194,304, is the whole column at once, MonetDB/MIL style.

```
import numpy as np, time
rng = np.random.default_rng(1)
N = 1 << 22                                   # 4,194,304 rows
shipdate = rng.integers(0, 2526, N).astype(np.int32)  # days since 1992-01-01
discount = rng.integers(0, 11, N) / 100.0
price = rng.uniform(900, 105000, N)
flag = rng.integers(0, 3, N)                  # returnflag codes 0, 1, 2
CUT = 2437                                    # 1998-09-03, as in lesson 7

def q1_tuple(m):                              # one row at a time
    sums = [0.0, 0.0, 0.0]
    sd, dc, pr, fl = (c[:m].tolist() for c in (shipdate, discount, price, flag))
    for i in range(m):
        if sd[i] < CUT:
            sums[fl[i]] += (1 - dc[i]) * pr[i]
    return sums

def q1_vector(n):                             # n rows per primitive call
    sums = np.zeros(3)
    for s in range(0, N, n):
        e = s + n
        sel = np.flatnonzero(shipdate[s:e] < CUT)          # selection vector
        dp = (1 - discount[s:e][sel]) * price[s:e][sel]
        sums += np.bincount(flag[s:e][sel], weights=dp, minlength=3)
    return sums

def best(f, arg, reps=3):
    ts = []
    for _ in range(reps):
        t0 = time.perf_counter(); f(arg); ts.append(time.perf_counter() - t0)
    return min(ts)

m = 200_000
print(f"tuple at a time : {best(q1_tuple, m, 1) / m * 1e9:6.1f} ns/row")
for n in [16, 64, 256, 1024, 4096, 16384, 65536, 1 << 20, N]:
    print(f"vector n={n:>7} : {best(q1_vector, n) / N * 1e9:6.1f} ns/row")
```
*Part 3: Q1-style select, project and aggregate at different vector sizes.*

```
tuple at a time :   71.7 ns/row
vector n=     16 :  108.9 ns/row
vector n=     64 :   30.5 ns/row
vector n=    256 :   10.6 ns/row
vector n=   1024 :    5.8 ns/row
vector n=   4096 :    4.3 ns/row
vector n=  16384 :    3.8 ns/row
vector n=  65536 :    3.7 ns/row
vector n=1048576 :    3.7 ns/row
vector n=4194304 :    3.6 ns/row
```
*Measured output (one thread). A check confirmed that both versions give the same sums.*

**Animation: Measured ns per row for the Q1-style query (1 thread)**
1. Left side, as lesson 6 predicted: at n = 16 the fixed cost of each round of NumPy calls dominates (108.9 ns per row, worse than plain Python). By n = 1024 it is amortized: 5.8 ns.
2. Right side, measured: no rise. From 16K rows to the whole column the cost stays at 3.6 to 3.8 ns per row, about 20x faster than tuple at a time.

Why no knee on the right? The X100 curve came from 2005 machines: an AthlonMP with 320 KB of combined L1 and L2 cache and an Itanium 2 with a 3 MB L3, on which MonetDB/MIL's column-at-a-time operators were stuck at about 500 MB/s of RAM bandwidth. By a rough count this NumPy pipeline reads and writes about 120 bytes per row across its temporary arrays, which at 3.6 ns per row is about 33 GB/s; a plain single-thread NumPy copy of a 256 MB array (`np.copyto`) moved about 120 GB/s, read plus write, on the same CPU. So the whole-column run is not limited by memory bandwidth here, even though its temporaries are tens of MB, beyond the caches. That is an interpretation, not a profiled result. Try it on your machine, with more columns per row or several threads sharing the memory bus, and see whether the right side rises.

**Part 4: filters.** A C program times lesson 7's branch-free selection primitive against the same filter written with an `if`, over 16,777,216 integers at five selectivities. Compile with `cc -O2 sel.c -o sel`.

```
// Branching versus branch-free selection primitive. cc -O2 sel.c -o sel
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N (1 << 24)
static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }
__attribute__((noinline)) int sel_branch(int n, int *res, const int *col, int v) {
  int k = 0;
  for (int i = 0; i < n; i++) if (col[i] < v) res[k++] = i;
  return k; }
__attribute__((noinline)) int sel_nobranch(int n, int *res, const int *col, int v) {
  int k = 0;
  for (int i = 0; i < n; i++) { res[k] = i; k += (col[i] < v); }
  return k; }
int main(void) {
  int *col = malloc(N * sizeof(int)), *res = malloc(N * sizeof(int));
  srand(3); for (int i = 0; i < N; i++) col[i] = rand() % 100;   /* uniform 0..99 */
  int pct[] = {1, 10, 50, 90, 99};
  for (int p = 0; p < 5; p++) {
    double tb = 1e9, tn = 1e9; int kb = 0, kn = 0;
    for (int r = 0; r < 3; r++) {
      double t = now(); kb = sel_branch(N, res, col, pct[p]); t = now() - t; if (t < tb) tb = t;
      t = now(); kn = sel_nobranch(N, res, col, pct[p]); t = now() - t; if (t < tn) tn = t; }
    printf("selectivity %2d%%: branching %.2f ns/row, branch-free %.2f ns/row (%d = %d rows)\n",
           pct[p], tb / N * 1e9, tn / N * 1e9, kb, kn);
  }
  return 0; }
```
*Part 4a: branching versus branch-free selection.*

```
selectivity  1%: branching 0.26 ns/row, branch-free 0.23 ns/row (167621 = 167621 rows)
selectivity 10%: branching 0.61 ns/row, branch-free 0.22 ns/row (1678172 = 1678172 rows)
selectivity 50%: branching 2.16 ns/row, branch-free 0.22 ns/row (8385531 = 8385531 rows)
selectivity 90%: branching 0.56 ns/row, branch-free 0.22 ns/row (15099394 = 15099394 rows)
selectivity 99%: branching 0.22 ns/row, branch-free 0.23 ns/row (16609291 = 16609291 rows)
```
*Measured output (clang 21, -O2).*

The branch-free version costs the same 0.22 ns per row at every selectivity. The branching version matches it at 1% and 99%, where the branch almost always goes the same way, and is about 10x slower at 50%, where the outcome is random and the predictor guesses wrong about half the time. Performance counters were not read, so mispredictions are the standard explanation rather than a measured fact; the separate branch prediction course (not a prerequisite) shows how to check.

```
import numpy as np, time
rng = np.random.default_rng(2)
N = 1 << 22
x = rng.random(N)                       # filter column, uniform in [0, 1)
a = rng.uniform(1, 100, N); b = rng.uniform(0, 0.1, N)

def best(f, reps=5):
    ts = []
    for _ in range(reps):
        t0 = time.perf_counter(); f(); ts.append(time.perf_counter() - t0)
    return min(ts) / N * 1e9            # ns per input row

def with_sel(m):
    sel = np.flatnonzero(m)             # selection vector of positions
    return np.sum(a[sel] * b[sel])

for s in [0.01, 0.50, 0.99]:
    m = x < s
    t_mask = best(lambda: np.sum(a[m] * b[m]))   # boolean mask: compacting copies
    t_sel = best(lambda: with_sel(m))            # positions, then gathers
    t_all = best(lambda: np.dot(a * b, m))       # compute every row, mask at the end
    print(f"{s:4.0%}: mask {t_mask:4.2f}  sel-vector {t_sel:4.2f}  compute-all {t_all:4.2f} ns/row")
```
*Part 4b: three ways to compute SUM(a x b) over the rows that pass a filter.*

```
  1%: mask 0.47  sel-vector 0.24  compute-all 0.54 ns/row
 50%: mask 5.89  sel-vector 0.86  compute-all 0.55 ns/row
 99%: mask 1.22  sel-vector 1.32  compute-all 0.54 ns/row
```
*Measured output (NumPy, one thread).*

No strategy wins everywhere. At 1% the selection vector is fastest, because the gathers touch only 1% of a and b. At 99% computing every row and applying the mask at the end is fastest: it does a little wasted work but no gathers. At 50% the boolean-mask version was about 7x slower than the selection vector; NumPy's internals were not profiled, but the pattern matches the branching filter in Part 4a. This is the same tradeoff engines face when they choose between selection vectors and full computation, and why lesson 10 found SIMD gains shrinking once selection vectors make access sparse.

> **tip:** Rules for trustworthy runs: one benchmark at a time, a fixed thread count, the best of several repetitions, a correctness check (here, equal sums and row counts), and the machine named next to every number. Change one thing per experiment, and keep both the code and its output.

**Quiz:** In Part 4b, a filter passes 99% of rows. Which strategy was fastest, and why?
A. Selection vector, because it never touches filtered-out rows
B. Boolean mask, because NumPy compacts arrays without copying
C. Computing every row and masking at the end, because it avoids gathers and wastes only 1% of the work
D. All three tied, because the data was in cache

*Answer:* C. Computing every row and masking at the end, because it avoids gathers and wastes only 1% of the work. At 99% almost every row is needed anyway, so the selection vector saves nothing but adds indirect gathers (1.32 ns per row). Computing all rows costs 0.54 ns per row and throws away only 1% of the work.

**Quiz:** In Part 1's sorted case, why did 122,880-row groups read about 8% of the rows while 1,048,576-row groups read about 13%?
A. Smaller groups have tighter min/max ranges, so the partly matching groups at the edge are smaller and less unneeded data is read
B. Smaller groups compress better
C. Larger groups disable statistics
D. The filter was evaluated twice for large groups

*Answer:* A. Smaller groups have tighter min/max ranges, so the partly matching groups at the edge are smaller and less unneeded data is read. Pruning works at group granularity. The matching dates form one stretch, and the reader must read every group overlapping it. With smaller groups the overlap is cut more finely, so the bytes read approach the 7.3% that actually match.

## Sources

- [Boncz, Zukowski, Nes: MonetDB/X100, Hyper-Pipelining Query Execution (CIDR 2005)](https://www.cidrdb.org/cidr2005/papers/P19.pdf)
- [Kersten et al.: Everything You Always Wanted to Know About Compiled and Vectorized Queries (VLDB 2018)](https://www.vldb.org/pvldb/vol11/p2209-kersten.pdf)
- [Abadi, Madden, Hachem: Column-Stores vs. Row-Stores, How Different Are They Really? (SIGMOD 2008)](https://www.cs.umd.edu/~abadi/papers/abadi-sigmod08.pdf)
- [Apache Parquet: File format](https://parquet.apache.org/docs/file-format/)
- [Apache Parquet: Concepts](https://parquet.apache.org/docs/concepts/)
- [Apache Parquet: Configurations (row group and page size)](https://parquet.apache.org/docs/file-format/configurations/)
- [Apache Parquet: Encodings](https://parquet.apache.org/docs/file-format/data-pages/encodings/)
- [Apache Parquet: Page index](https://parquet.apache.org/docs/file-format/pageindex/)
- [parquet.thrift (FileMetaData, ColumnMetaData, Statistics)](https://raw.githubusercontent.com/apache/parquet-format/master/src/main/thrift/parquet.thrift)
- [Apache Arrow: Columnar format specification](https://arrow.apache.org/docs/format/Columnar.html)
- [DuckDB internals: Execution format (vectors)](https://duckdb.org/docs/current/internals/vector)
- [Melnik et al.: Dremel, Interactive Analysis of Web-Scale Datasets (VLDB 2010)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36632.pdf)
- [Apache Parquet: Nested encoding](https://parquet.apache.org/docs/file-format/nestedencoding/)
- [Apache Parquet: Bloom filter](https://parquet.apache.org/docs/file-format/bloomfilter/)
- [Abadi, Myers, DeWitt, Madden: Materialization Strategies in a Column-Oriented DBMS (ICDE 2007)](https://www.cs.umd.edu/~abadi/papers/abadiicde2007.pdf)
- [Lemire, Boytsov: Decoding billions of integers per second through vectorization](https://arxiv.org/abs/1209.2137)
- [Boncz, Neumann, Leis: FSST, Fast Random Access String Compression (VLDB 2020)](https://www.vldb.org/pvldb/vol13/p2649-boncz.pdf)
- [Afroozeh, Boncz: The FastLanes Compression Layout (VLDB 2023)](https://www.vldb.org/pvldb/vol16/p2132-afroozeh.pdf)
- [DuckDB: Lightweight compression in DuckDB](https://duckdb.org/2022/10/28/lightweight-compression.html)
- [Polychroniou, Raghavan, Ross: Rethinking SIMD Vectorization for In-Memory Databases (SIGMOD 2015)](https://www.cs.columbia.edu/~orestis/sigmod15.pdf)
- [Leis, Boncz, Kemper, Neumann: Morsel-Driven Parallelism (SIGMOD 2014)](https://db.in.tum.de/~leis/papers/morsels.pdf)
- [Stonebraker et al.: C-Store, A Column-oriented DBMS (VLDB 2005)](https://www.cs.umd.edu/~abadi/papers/vldb.pdf)
- [ClickHouse: MergeTree table engine](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree)
- [Delta Lake: What are deletion vectors?](https://docs.delta.io/latest/delta-deletion-vectors.html)
