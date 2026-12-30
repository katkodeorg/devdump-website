# fsync, write-ahead logs and group commit

How a database makes a commit survive a crash: what fsync makes the kernel and drive do, how WAL records are framed and replayed, checkpoints and full-page writes, group commit, other engines' knobs, and a hands-on lab.

Storage, I/O and distributed · Core · 10 lessons · about 130 minutes · https://devdump.katkode.com/courses/fsync-wal-group-commit

Why it matters: Durability depends on write and fsync system calls.

Prerequisites: [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md)

## What you will learn

- Explain what write, fsync, fdatasync and a directory fsync each make durable, on Linux and on macOS
- Trace what fsync makes ext4 and the drive do, from journal commit to cache FLUSH and FUA writes
- Apply the write-ahead rule and the page-LSN redo rule to a crash scenario
- Explain how record CRCs and back-pointers let recovery find the true end of a torn log
- Estimate the WAL cost of full-page writes after a checkpoint and how the checkpoint interval changes it
- Compute commit throughput from flush time and batch size, and measure it with your own group-committing log
- Map commit_delay, async commit and the SQLite, RocksDB and InnoDB knobs to what a crash can lose
- Explain why retrying a failed fsync is unsafe and how PostgreSQL recovers instead

## Lesson 1: Why write() returning does not mean your data is safe

A database promises that once it says **committed**, the change survives a crash or a power cut. From the prerequisite course you know that `write()` is a system call that hands bytes to the kernel. The surprise is how little `write()` itself promises: it returns as soon as the kernel has a copy in memory.

Between your process and the stable media there are several caches. The kernel's **page cache** holds file pages in RAM and writes dirty ones back later. The drive may also have its own **write-back cache**: a small memory on the drive that reports a write as done as soon as it lands there and puts it on the media later. PostgreSQL's reliability docs warn that consumer SATA drives (SATA, Serial ATA, is the usual connection for desktop disks) are particularly likely, and many SSDs also, to have volatile write-back caches that lose their contents on power failure. A write is **durable** only once it sits on media that survives power loss.

**Animation: Where a written byte lives before it is durable**
1. write() copies the bytes into the kernel's page cache, marks the page dirty and returns. Nothing has touched the device yet.
2. Power fails now: the page cache is RAM, so the write is simply gone, even though write() reported success.
3. Instead, call fsync(fd). The kernel writes the file's dirty pages and its metadata (its size, and the block map that says which disk blocks hold the data) to the device.
4. On Linux, fsync also flushes the drive's volatile cache and blocks until the device reports completion. Only now may the program say committed. (macOS differs; lesson 2 shows how.)
5. A newly created file is also a name in a directory. fsync on the file does not promise that entry is on disk; it needs its own fsync on the directory.

The Linux man page defines the tools precisely:

- `fsync(fd)` flushes all modified data of the file **and** its metadata (inode fields such as size; the **inode** is the file's on-disk record of its size, block map and timestamps, everything about the file except its name), including flushing a disk cache if present, and blocks until the device reports completion.
- `fdatasync(fd)` does the same but skips metadata that is not needed to read the data back. A changed modification time is skipped; a grown file size is not.
- `O_DSYNC` and `O_SYNC` are flags passed to `open()`; the names stand for data-synchronous and synchronous. Opening with `O_DSYNC` makes each `write()` behave as if followed by `fdatasync()`; `O_SYNC` behaves like `fsync()` after every write.

Why might a database open its log with `O_DSYNC`? One system call per write instead of two, and lesson 2 shows that for a direct write over already-allocated blocks Linux can then finish with a single FUA write instead of a separate cache flush.

> **warn:** Calling fsync on a file does not necessarily make the file's **directory entry** durable. A newly created or renamed file also needs an fsync on a file descriptor for the directory, or after a crash the name may be missing.

**Predict:** You create `log.1`, write 4 KiB to it, call `fsync()` on it and the machine loses power right after. After reboot, is `log.1` guaranteed to exist?

*Answer:* No. The fsync made the file's data and inode durable, but the **name** lives in the parent directory, which is a separate file. The man page says an explicit fsync on the directory is also needed. Some file systems happen to persist it anyway; a portable program must not rely on that.

Applications that update a file in place combine these calls into an update protocol. The classic one writes a temporary file, fsyncs it, renames it over the original and fsyncs the directory. `rename()` is atomic for other processes: the man page says there is no point at which another process will find the target missing.

**Animation: Replacing a file so a crash leaves old or new**
1. Write the new version to a temporary name. If we crash here, the real file is untouched; at worst a partial config.tmp is left behind.
2. fsync the temporary file before anyone can see it under the real name. Its data and size are now on stable storage.
3. rename() swaps the name atomically for other processes: they see either the old or the new file, never neither. After a crash either name state is fine, since both files are complete.
4. fsync on the directory makes the new name itself durable. Only now has the update definitely happened.

Getting these protocols right is hard. Pillai et al., at OSDI 2014 (the Operating Systems Design and Implementation conference), built a tool, ALICE (Application-Level Intelligent Crash Explorer), that checks update protocols against file-system behaviour and found **60 crash vulnerabilities** in eleven widely used applications, including databases and version control systems. Their key finding: correctness depended on subtle persistence properties that differ between Linux file systems. One pattern they found: recovery code that carefully repairs torn data files but overlooks garbage at the end of an appended log, which lesson 4 builds the defence against.

**Quiz:** Spot the bug (a pattern from Pillai et al.). Like Git, a program appends data to `obj.tmp` with write(), calls `rename("obj.tmp", "obj/ab12")` and fsyncs the directory, but never fsyncs obj.tmp. It never failed on ext3 (ext4's predecessor). What is wrong?
A. Nothing: rename is atomic, so everything written before it is atomic too
B. The directory fsync must come before the rename
C. rename() cannot move a file into another directory
D. It assumes the file system persists the appends before the later rename; that varies between file systems and configurations, so a crash can leave the new name over missing data

*Answer:* D. It assumes the file system persists the appends before the later rename; that varies between file systems and configurations, so a crash can leave the new name over missing data. ALICE found Git's protocol needs the appends persisted before the rename, or later commits to the repository fail. ext3 in ordered mode happens to persist them in order, which the paper calls a false sense of security; other file systems and options need not. The portable fix is to fsync obj.tmp before the rename.

> **key:** Durable means: the bytes reached stable media **and** everything needed to find them (file size, block map, directory entry) did too. `write()` gives you neither; `fsync()` on the file and its directory gives you both.

**Quiz:** A log appends a 200-byte record to the end of a file, then calls `fdatasync()`. Which change may still be left unflushed?
A. The file's new size, since size is metadata
B. The modification time (st_mtime)
C. The record bytes themselves
D. Nothing: fdatasync and fsync are identical on Linux

*Answer:* B. The modification time (st_mtime). fdatasync skips metadata that is not needed to read the data back. The new size is needed (otherwise a reader would not see the appended bytes), so it is flushed. The modification time is not needed, so it can stay dirty. That saving is the whole point of fdatasync.

**Quiz:** Process A writes 4 KiB to `data.log` through its own file descriptor. Process B opened the same file separately and calls `fsync()` on its descriptor, which returns 0. Assuming an honest drive, is A's write now durable?
A. No: fsync only flushes data written through the same descriptor
B. Yes: fsync flushes all modified data of the file, whichever descriptor wrote it
C. Only if A also calls fsync on its own descriptor
D. Only if both processes opened the file with O_SYNC

*Answer:* B. Yes: fsync flushes all modified data of the file, whichever descriptor wrote it. The man page says fsync flushes all modified in-core data of the file referred to by the descriptor. Dirty pages belong to the file's page cache, not to a descriptor, so any process's fsync of the file makes them durable. This is why a database can hand fsync work for a file to a separate process, as PostgreSQL's checkpointer does (lesson 9).

## Lesson 2: What fsync makes the machine do: journal commits, FLUSH and FUA

Lesson 1 said fsync writes a file's dirty pages and flushes the drive's cache. Take one concrete call: a log appends 4 KiB to `wal.log` on ext4, a common Linux file system, and calls `fdatasync()`. Three layers do work before it returns: the page cache writes out the dirty page, the file system makes its own metadata (the new size and block map) crash-safe, and the **block layer** (the kernel layer that turns file-system requests into device commands) makes sure the drive's volatile cache cannot lose any of it.

A file system has the database's problem in miniature: appending one block touches several places on disk (the data block, the inode's size and block map, a free-space bitmap), and a crash can leave some done and others not. Most Linux file systems solve it with a **journal**, a small write-ahead log of their own, as the [OSTEP journaling chapter](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf) explains.

ext4's default mode, `data=ordered`, journals only metadata. Data blocks are written first; then the metadata change goes into the journal, sealed by a **commit block**, which the [ext4 journal docs](https://docs.kernel.org/filesystems/ext4/journal.html) call a sentry marking the transaction complete. On replay, a transaction without a commit block, or with a bad checksum, is discarded.

For that order to survive a drive with a volatile cache, the kernel's [writeback cache control](https://docs.kernel.org/block/writeback_cache_control.html) document gives file systems two flags on a write request:

- `REQ_PREFLUSH`: flush the drive's volatile cache before this write starts, so everything completed earlier is on non-volatile storage.
- `REQ_FUA` (Force Unit Access): report this write complete only once its data is on non-volatile storage.

If the drive supports FUA, the block layer passes the flag on; if not, it sends a cache flush after the write completes. A flush with no data at all is also possible, through the helper `blkdev_issue_flush()`.

**Animation: A 4 KiB append and fdatasync on ext4 (data=ordered)**
1. fdatasync first writes the file's dirty 4 KiB page to its data block and waits for it. The drive may only have it in its volatile cache.
2. The append grew the file, so the new size must be durable. ext4 waits for the journal transaction holding that change; jbd2 (ext4's journaling layer) writes the descriptor and metadata blocks.
3. jbd2 submits the commit block with REQ_PREFLUSH and REQ_FUA. The preflush makes the data and journal blocks durable first; FUA makes the commit block itself durable.
4. For a drive with a volatile cache that supports FUA, the block layer sends a cache FLUSH, then the commit write with FUA. Without FUA support it sends the write and then a second FLUSH.
5. Only when the drive reports the commit block on media does fdatasync return 0. Derived from the ext4 and jbd2 source and the kernel docs; Linux only, not traced here.

```
/* fs/jbd2/commit.c, journal_submit_commit_record() */
if (journal->j_flags & JBD2_BARRIER &&
    !jbd2_has_feature_async_commit(journal))
        write_flags |= REQ_PREFLUSH | REQ_FUA;
bh_submit(bh, write_flags, journal_end_buffer_io_sync);

/* fs/ext4/fsync.c, ext4_fsync_journal() */
tid_t commit_tid = datasync ? ei->i_datasync_tid : ei->i_sync_tid;
if (journal->j_flags & JBD2_BARRIER &&
    !jbd2_trans_will_send_data_barrier(journal, commit_tid))
        *needs_barrier = true;   /* caller then runs blkdev_issue_flush() */
return ext4_fc_commit(journal, commit_tid);
```
*Excerpts from the Linux source (jbd2 commit.c and ext4 fsync.c). JBD2_BARRIER is set by ext4's barrier mount option, on by default; the ext4 docs say barriers make volatile disk write caches safe to use.*

Notice `i_datasync_tid`. ext4 remembers, for each file, the last journal transaction that changed metadata needed to read its data back (the size or block map), and `fdatasync` waits only for that one. If the file was **preallocated** (written full of zeros up front, so every block already exists) and the log only overwrites those blocks, that transaction committed long ago. There is no journal commit at all; `jbd2_trans_will_send_data_barrier` reports that no barrier is coming, so ext4 issues one cache flush. One data write plus one flush is about as cheap as a durable write gets, and it is why WAL files are preallocated (lesson 4).

**Predict:** Two log designs on ext4, each doing 4 KiB writes followed by fdatasync. A appends to a growing file. B overwrites blocks of a file that was zero-filled to 16 MB in advance. Which one makes the kernel commit a journal transaction on every call?

*Answer:* **A.** Every append changes the file size (and often allocates a block), metadata that fdatasync must make durable, so each call waits for a jbd2 commit: data write, journal blocks, then a flushed FUA commit block. B changes no metadata needed to read the data back, so fdatasync writes the data block and issues one cache flush. RocksDB's [WAL performance notes](https://github.com/facebook/rocksdb/wiki/WAL-Performance) describe the same cost for appended WAL files: at least two I/Os per sync, one for data and one for metadata.

The journal is shared by the whole file system. ext4 gathers metadata changes from every file into one running transaction, and the comment in `ext4_sync_file` describes its approach as just kicking off a commit and waiting on it. So an fsync of a small log file can end up waiting while that commit also writes other files' journaled metadata and, in data=ordered mode, the data blocks of the inodes on the transaction's list (`journal_submit_data_buffers` in jbd2). Putting the WAL on its own file system avoids this wait, and PostgreSQL's docs recommend a separate disk for the WAL.

What if the drive has no volatile cache? Then the block layer completes empty flush requests itself and strips `REQ_PREFLUSH` and `REQ_FUA` from writes, so they cost nothing. Linux shows its view in `/sys/block/<disk>/queue/write_cache`, either "write back" or "write through". The [sysfs docs](https://github.com/torvalds/linux/blob/master/Documentation/ABI/stable/sysfs-block) warn that writing to that file changes only the kernel's view, not the drive, and that switching to write through also eliminates the kernel's cache flushes.

That is the honest way for fsync to be cheap: a drive whose cache survives power loss, for example with capacitors that hold enough energy to write it out (**power-loss protection**), has nothing volatile to flush. How a drive manages its cache and flash is a topic of its own (NVMe and SSD internals, a separate course). A drive that has a volatile cache but acknowledges flushes it did not perform is the dishonest case of lesson 9.

macOS (whose file system is APFS, the Apple File System) draws the line elsewhere. Its [fsync(2) man page](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html) says fsync moves data from the host to the drive, but the drive may not write it to permanent storage for some time, and may reorder it. For durability macOS offers `fcntl(fd, F_FULLFSYNC)`, which asks the drive to flush all buffered data to permanent storage. The current `man 2 fcntl` also lists `F_BARRIERFSYNC`, an fsync plus a barrier: earlier fsynced writes reach the media before any later I/O, with no promise about what is durable when the call returns. That is why PostgreSQL has `fsync_writethrough` and SQLite has `PRAGMA fullfsync`. Lesson 9 shows what each costs on an Apple SSD.

Three calls look like durability but are not, on their own:

- `O_DIRECT` skips the page cache, but the [open(2) man page](https://man7.org/linux/man-pages/man2/open.2.html) says it does not give the guarantees of O_SYNC that data and necessary metadata are transferred.
- `sync_file_range()` starts or waits for writeback of a byte range; its [man page](https://man7.org/linux/man-pages/man2/sync_file_range.2.html) calls it extremely dangerous, since it writes no metadata and does not flush disk write caches.
- Stores into a `MAP_SHARED` mapping need `msync()`, as the prerequisite course showed.

Combined, they can help: for a direct write opened with O_DSYNC that overwrites already-allocated blocks, Linux's [iomap code](https://github.com/torvalds/linux/blob/master/fs/iomap/direct-io.c) sets `REQ_FUA` on the write itself and so avoids a cache flush on completion, if the drive supports FUA or has no volatile cache.

> **key:** fsync is only as strong as the layers below it: the file system must commit its journal in order, and the drive must flush its cache or write with FUA. On Linux, fsync and fdatasync ask for both. On macOS only F_FULLFSYNC asks the drive.

**Quiz:** A database on macOS commits by calling plain `fsync()` on its log, then the power fails. According to Apple's fsync man page, what about a commit acknowledged just before?
A. It may be lost, or later writes may survive while earlier ones do not: fsync only moved the data to the drive, and F_FULLFSYNC is what asks the drive to flush
B. It is durable: fsync always flushes the drive cache
C. It is durable because APFS is copy-on-write
D. It is durable if the log was opened with O_APPEND

*Answer:* A. It may be lost, or later writes may survive while earlier ones do not: fsync only moved the data to the drive, and F_FULLFSYNC is what asks the drive to flush. The man page is explicit: after fsync the drive may not write the data to permanent storage for quite some time, may reorder it, and Apple calls this easily reproduced, not a theoretical edge case. Databases that need ordering and durability use F_FULLFSYNC.

**Quiz:** An admin sees `write back` in `/sys/block/nvme0n1/queue/write_cache` and, to make fsync faster, writes `write through` to it. The drive's cache really is volatile. What changed?
A. The drive's cache is now disabled, so fsync is both fast and safe
B. Nothing: the file is read-only
C. Only the kernel's view: it stops sending cache flushes, so fsync gets faster while acknowledged data can still sit in the volatile cache and be lost on power failure
D. fsync now fails with EIO until the setting is reverted

*Answer:* C. Only the kernel's view: it stops sending cache flushes, so fsync gets faster while acknowledged data can still sit in the volatile cache and be lost on power failure. The sysfs documentation says writing the file changes the kernel's view of the device, not the device state, and that switching to write through also eliminates the kernel's cache flushes. The block layer then strips PREFLUSH and FUA, exactly as for a drive with no volatile cache.

## Lesson 3: The write-ahead rule: flush the log first, pages later

The naive way to make a commit durable is to write and fsync every data page the transaction changed. A transaction touching 4 rows in 4 tables means 4 random page writes in 4 files and 4 fsyncs, all before the client hears back. Worse, a crash in the middle leaves some pages new and some old, and nothing records which.

A **write-ahead log (WAL)** fixes both. Every change is first described by a small **log record** appended to one sequential file. Each record has a **log sequence number (LSN)**, its position in the log, and every data page stores the LSN of the last record that changed it. A transaction ends with a **commit record**. Every few minutes the server also takes a **checkpoint**: it writes all changed data pages to disk, so that after a crash, recovery only has to **redo** (replay) the log from the last checkpoint onward. Lesson 5 covers checkpoints in detail.

> **key:** The write-ahead rule, in PostgreSQL's words: changes to data files must be written only after the log records describing them have been flushed to permanent storage. A commit is durable once its commit record is flushed; data pages can be written much later.

**Animation: Two transactions, one crash, one redo pass**
1. T1 changes pages P3 and P7 in RAM. Each change first appends a log record (LSN 1, 2) to WAL buffers, and each page remembers the LSN of its last change (L1, L2). Nothing is durable yet.
2. T1 commits: append a commit record (LSN 3) and flush the WAL through LSN 3. Only the log was written; the data pages on disk are still old (L0), yet T1 is durable.
3. T2 changes P3 again: record LSN 4 goes to the WAL buffers and P3 in RAM now carries L4. T2 has not committed.
4. Memory is short, so the buffer manager (the part that keeps data pages cached in RAM and picks which to write out) evicts P3. Write-ahead rule: before writing a page with LSN 4, flush the WAL through LSN 4. Then the page may go to disk.
5. Crash. RAM is gone. On disk: WAL records 1 to 4, P3 at L4 (includes T2's uncommitted change) and P7 still at L0 (missing T1's committed change).
6. Redo from the checkpoint. LSN 1 and 4: P3 is at L4, already contains them, skip. LSN 2: P7 is at L0 < 2, apply, P7 becomes L2. T2 has no commit record, so it counts as aborted: its change stays on P3, and readers skip it (see below).

How do readers know to skip T2's change on P3? In PostgreSQL every row version records the transaction that inserted it (`t_xmin` in its [tuple header](https://www.postgresql.org/docs/current/storage-page-layout.html)), and the `pg_xact` files record each transaction's commit status. T2 never committed, so its row version is invisible and later cleaned up; recovery needs no undo pass. Engines that update rows in place, such as InnoDB and ARIES-style systems, must undo such changes after redo: the later ARIES crash recovery course teaches that, and the later MVCC and isolation levels course explains the visibility rule.

The scene where P3 was evicted is the rule in action. PostgreSQL's buffer manager calls `XLogFlush` (XLog is the source code's name for the write-ahead log, so this is its flush function) up to the page's LSN before it writes any dirty permanent page. Note that the page carried a change from T2, which had not committed. That is allowed; what is never allowed is a page on disk whose change is missing from the durable log.

Recovery is **redo** (roll forward). Starting at the last checkpoint, replay each record against its page, but only if the page does not already contain it. Unless the record carries a full-page image (a copy of the whole page, explained in lesson 5, which is restored as is), PostgreSQL's redo code returns "block doesn't need replaying" exactly when the record's LSN is at most the page's LSN:

$$
\text{apply record } r \text{ to page } p \iff \mathrm{LSN}(r) > \mathrm{LSN}(p)
$$
*This makes replay idempotent: crashing during recovery and replaying again gives the same pages.*

**Quiz:** The buffer manager wants to write a dirty page whose page LSN is 4,812. What must be true first?
A. The transaction that last changed the page has committed
B. The WAL has been flushed at least through LSN 4,812
C. A checkpoint has completed since the page was changed
D. The page's full image has been written to the data file twice

*Answer:* B. The WAL has been flushed at least through LSN 4,812. Write-ahead means log before data. Pages with uncommitted changes may be written (recovery treats transactions without a commit record as aborted), but the log describing every change on the page must already be durable, or a crash could leave a change on disk that no log record explains.

**Quiz:** During redo, a record for page P has LSN 500. The page as read from disk has page LSN 730. What does recovery do?
A. Apply the record, since redo replays every record after the checkpoint
B. Stop recovery: the page is newer than the log, so it is corrupt
C. Skip the record: the page already contains this change and later ones
D. Roll the page back to LSN 500

*Answer:* C. Skip the record: the page already contains this change and later ones. The page was written after records up to 730 were applied, so the change at 500 is already in it. Applying only when the record LSN exceeds the page LSN is what makes redo safe to repeat.

## Lesson 4: Inside the log: record framing, CRCs and finding the end after a crash

Lesson 3 treated the WAL as a list of LSNs. On disk it is just bytes. Suppose the log holds three records and the power fails while the third is being written. After reboot, recovery reads the file: where does the real log end? The file size cannot say. WAL files are preallocated and recycled, so the bytes after the last real record may be zeros, a half-written record, or well-formed records left over from the file's previous life.

So every record must describe itself: a **length**, so the reader knows where the next record starts, and a **checksum** over its contents, so the reader can tell a complete record from a torn or stale one. PostgreSQL uses **CRC-32C**, a 32-bit cyclic redundancy check: a checksum computed by polynomial division over the bytes, very good at catching accidental bit errors and truncation, though not built to resist deliberate tampering. The [reliability docs](https://www.postgresql.org/docs/current/wal-reliability.html) say each WAL record carries one, set when the record is written and checked during crash recovery, archive recovery and replication.

**Animation: PostgreSQL's 24-byte WAL record header (XLogRecord)**
1. xl_tot_len, bytes 0 to 3: the total length of the record, header included. The reader uses it to find the next record, so it cannot be trusted until the CRC checks out.
2. xl_xid, bytes 4 to 7: the transaction that wrote the record. xl_prev, bytes 8 to 15: the LSN of the previous record, a back-pointer the reader compares with where it actually just was.
3. xl_info and xl_rmid, bytes 16 and 17: flag bits and the resource manager, the module (heap, B-tree, transactions) whose redo code replays this record. Two padding bytes follow.
4. xl_crc, bytes 20 to 23: CRC-32C over the record's data, then over the header up to this field. Block references and the change data follow (simplified: they have their own variable-size headers).

Records live in **segment files** in `pg_wal`, normally 16 MB each and divided into 8 kB pages, per the [WAL internals docs](https://www.postgresql.org/docs/current/wal-internals.html). Each page begins with a short header holding `xlp_pageaddr`, the WAL position the page is supposed to contain, and `xlp_rem_len`, the bytes still to come of a record continued from the previous page. A record that does not fit on one page simply continues on the next.

PostgreSQL's reader ([xlogreader.c](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/xlogreader.c)) believes a record only after these checks pass:

1. The page header's `xlp_pageaddr` matches the position being read. The source notes this typically fails when an old segment was recycled and not yet overwritten.
2. The length is within bounds, the resource manager is valid, and `xl_prev` equals the start of the record just read. The comment says this guards against torn WAL pages where a stale but valid-looking record starts on a sector boundary.
3. The CRC matches. The code says it does not believe a record's contents, beyond computing how much to read, until the CRC is checked.

During crash recovery, the first record that fails is taken as the end of the WAL, and redo stops there.

**Animation: Recovery scans a torn log tail (toy format)**
1. Three 38-byte records: an 8-byte header (4-byte length, 4-byte CRC-32) and 30 bytes of payload. R1 and R2 were flushed and acknowledged; R3 was written, but its flush had not returned.
2. Power fails. Part of R3's payload never reached the media, so d3 is half new bytes and half old. Past it lie leftovers from the file's previous use.
3. Recovery reads R1's header at byte 0: length 30, so the payload is bytes 8 to 37. The CRC over them matches. R1 is valid; the next record starts at 38.
4. R2 at byte 38: length 30, CRC matches. Valid; the next record starts at 76.
5. R3 at byte 76: the header says 30 bytes and 30 bytes are there, but the CRC over them does not match. Trusting the length alone would have replayed garbage.
6. The end of the log is byte 76. Dropping R3 is correct: its flush never completed, so its commit was never acknowledged. Everything after the first bad record is ignored, junk included.

**Predict:** A torn log tail costs nothing, yet a torn data page (lesson 5) can destroy committed data. Why the difference?

*Answer:* The log is append-only, and a commit is acknowledged only after the flush covering its record returns. A record torn by the crash was still being flushed, so nobody was promised it; dropping it loses nothing. A data page is overwritten in place and holds rows from many older, long-committed transactions: tearing it damages data that was durable for a long time, and a small row-level record cannot repair it. (A bad CRC in the middle of WAL that was flushed long ago is different again: that is real corruption, not a torn tail.)

Other logs frame records the same way. A [RocksDB log](https://github.com/facebook/rocksdb/wiki/Write-Ahead-Log-File-Format) is a sequence of 32 KB blocks; each record has a CRC, a 2-byte size and a type that splits large records across blocks, and its recyclable format adds the log file number so records from a previous writer of a reused file are recognized. SQLite's WAL ([file format](https://www.sqlite.org/fileformat2.html)) stamps every frame with two salt values copied from the WAL header and changed at each checkpoint, plus a cumulative checksum over the header and every frame so far; a frame is valid only if both match. Salts, log numbers and page addresses all solve one problem: a stale record with a perfectly good checksum.

RocksDB even lets you choose what a bad record means. Its [recovery modes](https://github.com/facebook/rocksdb/wiki/WAL-Recovery-Modes) include kPointInTimeRecovery (the default since 6.6), which stops replay at the first error; kTolerateCorruptedTailRecords, which ignores errors at the tail, a heuristic, since the wiki notes it cannot tell corruption at the tail from an incomplete write; and kAbsoluteConsistency, which treats any error as corruption.

Lesson 2 showed why preallocation pays: an fdatasync that changes no size or block map needs no journal commit. PostgreSQL's `wal_init_zero` (default on) fills each new WAL file with zeros so its space is allocated before records arrive, and `wal_recycle` (default on) reuses old segments by renaming them instead of creating new ones; the docs offer to turn both off on copy-on-write file systems, where they may not help. RocksDB's notes make the same point from the other side: it reserves space with `fallocate()`, but that does not prevent the metadata I/O in fsync, so it offers `recycle_log_file_num` to reuse files.

How PostgreSQL flushes the WAL is `wal_sync_method`: `open_datasync` (write with O_DSYNC), `fdatasync`, `fsync`, `fsync_writethrough` (fsync, forcing write-through of any disk write cache) or `open_sync` (O_SYNC). The default is the first one the platform supports, except that Linux and FreeBSD default to fdatasync. The docs say all should be equally reliable except fsync_writethrough, which can sometimes force a flush of the disk cache when the others do not, and that the fastest is platform-specific: measure with `pg_test_fsync` (lesson 10).

**Quiz:** Spot the bug. A key-value store's log recovery reads a 4-byte length n, then n bytes of payload, applies the payload, and repeats until fewer than 4 bytes remain. Records have no checksum. The log file is preallocated and reused. What can go wrong after a power cut?
A. Nothing, because each length is written before its payload
B. Recovery always stops too early and drops acknowledged commits
C. A torn or stale tail can parse as valid records, so recovery replays garbage or old operations as if they were new
D. Only performance suffers, because lengths must be read twice

*Answer:* C. A torn or stale tail can parse as valid records, so recovery replays garbage or old operations as if they were new. Without a checksum, any bytes that happen to form a plausible length are trusted: half-written payloads and leftovers from the file's previous use get replayed. Pillai et al. found this class in practice: recovery code that overlooks garbage in the log. The fix is a CRC per record plus a way to reject stale but valid records (a log number, salts or a page address).

**Quiz:** PostgreSQL recycled an old segment by renaming it. After a crash, the reader reaches a page in it that still holds old records, each with a correct CRC. Which check rejects them?
A. The page header's xlp_pageaddr (and the records' xl_prev) do not match the WAL position being read
B. The CRC check, since old records always fail it
C. The segment's file name
D. None: they are replayed, which is harmless because redo is idempotent

*Answer:* A. The page header's xlp_pageaddr (and the records' xl_prev) do not match the WAL position being read. A recycled record's CRC is still right, because it was a valid record once. What is wrong is where it claims to be: its page says it holds a different, older WAL address, and its back-pointer does not point at the record just read. Replaying it would apply old changes as new ones.

## Lesson 5: Checkpoints, torn pages and full-page writes

Recovery replays the log forward from some starting point. It cannot start at the beginning of time: the WAL would grow forever and replay would take as long as the database has existed. A **checkpoint** provides a later start. Tiny example: if every page change logged before LSN 1,000 is known to be in the data files, recovery can start at 1,000, and the WAL before it can be recycled.

PostgreSQL's [WAL configuration docs](https://www.postgresql.org/docs/current/wal-configuration.html) define a checkpoint as a point at which the data files are guaranteed to hold all information written before it. The checkpointer flushes all dirty data pages, writes a checkpoint record, and recovery later starts at that checkpoint's **redo point**. A checkpoint begins every `checkpoint_timeout` (default 5 minutes) or when `max_wal_size` (default 1 GB) is about to be exceeded, whichever comes first.

The subtle part: transactions keep running while the checkpoint writes pages, which can take minutes. `CreateCheckPoint` in xlog.c handles it in order. Since PostgreSQL 17 it first inserts an `XLOG_CHECKPOINT_REDO` record, whose LSN becomes the redo point. Then it writes out every page that was dirty. Finally it writes an `XLOG_CHECKPOINT_ONLINE` record that points back to the redo record.

Why is starting at the redo point safe? A change logged before it sits in a page the checkpoint writes. A change logged after it, even to a page the checkpoint already wrote, has its WAL record after the redo point, so replay from there covers it. Fuzzy checkpoints with a dirty page table, the ARIES approach, are in the later ARIES crash recovery course.

**Animation: An online checkpoint spread over its interval**
1. t = 0: a checkpoint starts. Its redo record goes into the WAL, and that LSN is the new redo point. Transactions keep committing throughout.
2. With checkpoint_completion_target = 0.9 (the default), the checkpointer spreads its page writes over about 0.9 x 300 s = 270 s instead of a burst, while transactions dirty more pages.
3. At about 270 s the pages are written and synced and the checkpoint record goes into the WAL. From now on recovery starts at the redo point, t = 0, and older WAL can be recycled.
4. t = 300: the next checkpoint begins. A crash at t = 500 interrupts it, so recovery uses the last completed checkpoint and replays from its redo point at t = 0, about 500 s of WAL.

The knobs trade recovery time against write load. Shorter intervals leave less WAL to replay after a crash but write more pages, because a page changed many times between checkpoints is written once per checkpoint. The docs warn against lowering checkpoint_completion_target, which bunches the writes into bursts. And there is a third cost, the subject of the rest of this lesson: more full-page images in the WAL.

**Predict:** PostgreSQL writes 8192-byte pages, while a disk sector is commonly 512 bytes. What can a power cut in the middle of a page write leave on disk, and can a small row-level log record repair it?

*Answer:* 8192 / 512 = 16 sectors, and power can fail after some of them are written: a **torn page**, half old and half new. A row-level record assumes a sane page to apply to, so it cannot fix this. PostgreSQL's answer is `full_page_writes` (default on): the first time a page is modified after a checkpoint, the whole page image goes into the WAL, and recovery restores it from there.

**Animation: A torn 8 KiB page on 512-byte sectors**
1. A dirty 8,192-byte page is being written over an old version: 16 sectors of 512 bytes, which the drive may persist one by one. (On 4 KiB sectors it would be 2.)
2. Power fails after 9 of the 16 sectors. The page is now half new and half old: its header, line pointers and rows may disagree, and its data checksum (on by default since PostgreSQL 18) fails.
3. Recovery writes the full-page image from the WAL over the torn page, then replays later records for it. What the torn page contained no longer matters.

That is [full_page_writes](https://www.postgresql.org/docs/current/runtime-config-wal.html) (default on): the first time a page is modified after each checkpoint, PostgreSQL logs the entire page; later changes to it in the same cycle log only the usual small record. Replay always starts at a checkpoint, so one image per page per cycle is enough. The price is WAL volume, and the docs name the lever: longer checkpoint intervals mean fewer first touches.

**Animation: WAL written per second after a checkpoint (model)**
1. Model: 100,000 pages (about 820 MB) and 1,000 random single-row updates per second, 100-byte records (assumed) and 8 KiB images. Just after a checkpoint nearly every update is a first touch: 8.3 MB/s.
2. Later updates more often hit pages already imaged in this cycle. By 300 s, 95% of pages have been imaged and the rate is down to 0.51 MB/s, near the 0.1 MB/s of plain records.
3. A table 10 times bigger (8 GB) at the same update rate: first touches stay common much longer. At 300 s the WAL rate is still 6.2 MB/s. Simplified model; real records and images vary in size.

$$
\text{WAL rate}(t) \approx U\left(r + S\,e^{-Ut/P}\right), \qquad \text{pages imaged by } T = P\left(1 - e^{-UT/P}\right)
$$
*U updates per second hit P pages uniformly at random, r is the record size and S the page size. A given page is still untouched after time t with probability e^(-Ut/P), so that is the fraction of updates paying for an image.*

Per checkpoint cycle for the 820 MB table: with `checkpoint_timeout` = 5 min, 300,000 updates write 30 MB of records plus 778 MB of page images (95% of the 100,000 pages), 808 MB in all, an average of 2.7 MB/s. With 30 min, records grow to 180 MB but images only to 819 MB (each page once): 999 MB per cycle, an average of 0.56 MB/s, almost 5 times less WAL per second. The price is longer replay after a crash. Simplified: PostgreSQL leaves the all-zero free hole in the middle of a page out of its image ([xlogrecord.h](https://github.com/postgres/postgres/blob/master/src/include/access/xlogrecord.h)), and `wal_compression` can compress images, so real images are often smaller.

Other engines pay for torn pages differently. InnoDB's [doublewrite buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-doublewrite-buffer.html) receives pages flushed from the buffer pool first, in one large sequential chunk with a single fsync, before they are written to their real positions; after a crash InnoDB finds a good copy there. Either protection can be dropped only when storage *guarantees* atomic page writes: PostgreSQL's docs name file systems that prevent partial page writes, such as ZFS, and note that a battery-backed controller does not prevent them unless it guarantees writing full 8 kB pages.

> **warn:** Turning off full_page_writes because the drive seems fast is a corruption risk, not tuning: the docs say it might lead to unrecoverable or silent data corruption after a system failure. Only an explicit atomic-write guarantee for the full page size, from the file system or device, makes it safe.

**Quiz:** A team raises `checkpoint_timeout` from 5 to 30 minutes on the update-heavy server in this lesson. What should they expect?
A. More WAL, because longer cycles need more full-page images
B. No change in WAL volume, since full-page writes depend only on the update rate
C. Faster crash recovery, because checkpoints are rarer
D. Less WAL per second, because each page is imaged at most once per longer cycle, but more WAL to replay after a crash

*Answer:* D. Less WAL per second, because each page is imaged at most once per longer cycle, but more WAL to replay after a crash. In the model the average WAL rate fell from 2.7 to 0.56 MB/s: most of the cost was first-touch images, and a 30-minute cycle images each page only once. Recovery starts at the last completed checkpoint's redo point, so about six times as much WAL to replay; as the timeline showed, that can be most of two intervals.

**Quiz:** A checkpoint began with redo point LSN 5,000. After the checkpointer has already written page P, a transaction changes P at LSN 5,300. The checkpoint completes, then the server crashes. Is the change lost?
A. Yes: P on disk predates it, and the checkpoint said every change is on disk
B. No: replay starts at the redo point 5,000, so the record at 5,300 is replayed onto P
C. No, because the checkpointer rewrites P at the end of every checkpoint
D. Only if full_page_writes is off

*Answer:* B. No: replay starts at the redo point 5,000, so the record at 5,300 is replayed onto P. The checkpoint only promises the data files contain changes logged before the redo point. Everything after it is replayed. If it is P's first change since the redo point, with full_page_writes it also carries a full image of P.

## Lesson 6: Group commit: one WAL flush makes many transactions durable

WAL turned many random page writes into one sequential flush per commit. But that flush is still the slowest step, and a commit cannot be acknowledged until it finishes. If every commit gets its own flush, the device's flush rate becomes a hard ceiling on commits per second, however many CPU cores you add.

The way out is that a flush is not per transaction: it makes everything in the log **up to some LSN** durable. If four transactions have all appended commit records before the flush starts, one flush through the last record commits all four. PostgreSQL's WAL docs say it directly: with many small concurrent transactions, one fsync of the WAL file may suffice to commit many transactions.

**Animation: Four commits at once: one flush each versus one shared flush**
1. Model: a WAL flush takes 2 ms. Four transactions reach commit at t = 0. If each commit must run its own flush, the flushes queue up.
2. One flush per commit: they finish at 2, 4, 6 and 8 ms. Mean commit latency is 5 ms and the device can never do more than 1 / 2 ms = 500 commits per second.
3. Group commit: all four commit records are already in the WAL buffer, so one flush through the last of them makes all four durable. Everyone is done at 2 ms with 1 flush instead of 4.

When the device is always busy flushing, each flush takes time $F$ and carries $B$ commit records on average. Throughput is then simply the batch size divided by the flush time:

$$
X = \frac{B}{F}, \qquad F = 2\text{ ms},\; B = 1 \Rightarrow X = 500\,/\text{s}, \qquad B = 7.42 \Rightarrow X \approx 3{,}710\,/\text{s}
$$
*X is commit throughput: B commits per flush divided by F seconds per flush. With F = 2 ms, one commit per flush gives 1 / 0.002 s = 500 per second; 7.42 commits per flush gives about 3,710. B is the average number of commits covered by one flush. Group commit raises B; it does not make F smaller.*

How does a server get batches without a central scheduler? PostgreSQL uses a **leader and followers** around one lock, `WALWriteLock`. PostgreSQL runs one server process, called a **backend**, for each client connection. Whichever backend gets the lock becomes the leader and writes and flushes all WAL inserted so far, not just its own record. Everyone else sleeps until the lock is released, then rechecks whether their record is already flushed. The source comment notes this helps maintain a good rate of group committing when the system is bottlenecked by fsync speed.

**Animation: PostgreSQL's XLogFlush, seen by a follower (simplified)**
1. Backend B wants its commit record (ending at LSN 340) durable. The log is flushed only through 200, so it must wait.
2. Backend A, the leader, already holds WALWriteLock. B and C inserted their records (ending at 340 and 380) before A computed how far to write, so A writes and fsyncs through 380.
3. A releases the lock. LWLockAcquireOrWait (LW for lightweight lock) waits out a busy lock and then returns false without taking it. B loops back instead of flushing.
4. B rereads the flush position: 340 <= 380, so its commit is already durable. B returns without ever calling fsync. That is group commit.
5. The leader's path for comparison: it got the lock, found its record still unflushed, optionally slept for commit_delay (lesson 7), then wrote and flushed up to insertpos, the end of all log inserted so far, covering everyone who had inserted.

> **warn:** Group commit does not make any single commit faster. With one client there is nothing to share and latency is one full flush. It raises **throughput** when many sessions commit concurrently, and it keeps latency from exploding as they queue.

To see the effect at scale, a small event simulation (closed loop: each client does some work, commits, repeats) compares the two designs. **Little's law**, a basic queueing rule proved by John Little in 1961, checks the numbers: the average number of items in a system equals the rate they pass through times the average time each spends inside. Here the items are the $N$ clients, each always somewhere in its cycle, and they finish cycles at the throughput $X$, so one cycle takes $N/X$ on average. A cycle is 1 ms of work plus one commit, so mean commit latency is $N/X - 1$ ms. For 16 clients at 500/s, a cycle takes 16 / 500 s = 32 ms; minus 1 ms of work, that gives 31 ms.

The rules matter, so here is the whole simulation. Times are in milliseconds over 200 simulated seconds; `ready` holds the time each client next reaches commit. Running it prints, for 16 clients, 500/s at 30.99 ms without group commit and 3,709/s at 3.31 ms with 7.42 commits per flush, the numbers in the figure below.

```
import heapq, random

def sim(n, group=True, delay=0.0, flush=2.0, work=1.0, T=200_000.0, seed=1):
    rng = random.Random(seed)
    ready = [rng.expovariate(1 / work) for _ in range(n)]  # commit times
    heapq.heapify(ready)
    t = done = flushes = lat = 0.0
    while True:
        start = max(t, ready[0])           # device free and someone waiting
        if group:
            start += delay                 # leader sleeps commit_delay
            batch = [heapq.heappop(ready) for _ in range(len(ready))
                     if ready and ready[0] <= start]
        else:
            batch = [heapq.heappop(ready)] # one flush per commit
        t = start + flush                  # flush covers the whole batch
        if t > T: break
        flushes += 1; done += len(batch); lat += sum(t - c for c in batch)
        for _ in batch:
            heapq.heappush(ready, t + rng.expovariate(1 / work))
    return 1000 * done / T, lat / done, done / flushes

for n in (1, 2, 4, 16, 32):
    for g, d in ((False, 0), (True, 0), (True, 1.0)):
        x, l, b = sim(n, g, d)
        print(f"n={n:2d} group={g!s:5} delay={d}: {x:6.0f}/s  {l:5.2f} ms  {b:5.2f}/flush")
```
*The simulation behind the next figure and lesson 7's commit_delay figure. A flush starts when the device is free and someone is waiting; with group commit it covers every record ready by then (after any leader delay); later records wait for the next flush. Its output reproduces every number shown.*

**Animation: Simulated commits per second: own flush versus shared flush**
1. Model: each client works for a random time (mean 1 ms), then commits; a flush takes 2 ms. With 1 client both designs give 333 commits/s and 2.0 ms commit latency.
2. 4 clients: one-per-commit hits the 500/s ceiling and latency climbs to 7.0 ms. Group commit flushes 1.87 commits per flush on average: 933/s at 3.29 ms.
3. 16 clients: 500/s at 31.0 ms versus 3,709/s at 3.31 ms, with 7.42 commits per flush. The device does the same 500 flushes per second either way.
4. 32 clients: 500/s at 63.0 ms versus 7,420/s at 3.31 ms. Simplified: real servers also hit CPU, lock and WAL bandwidth limits long before batches grow without bound.

**Quiz:** A WAL device needs 4 ms per flush and is busy flushing all the time. On average each flush carries 10 commit records. What is the commit throughput?
A. 250 commits/s
B. 2,500 commits/s
C. 40 commits/s
D. 25,000 commits/s

*Answer:* B. 2,500 commits/s. X = B / F = 10 / 0.004 s = 2,500 commits/s. Without sharing (B = 1) the same device tops out at 250/s.

**Quiz:** In the simulation, 2 clients gave 483 commits/s with or without group commit, and the average batch was 1.0. Why did sharing not help?
A. Group commit only works with more than 4 clients by design
B. PostgreSQL disables group commit below commit_siblings
C. Each client was back at work while the other's flush ran, so no two commit records were ever waiting at the start of the same flush
D. The flush time doubled with 2 clients

*Answer:* C. Each client was back at work while the other's flush ran, so no two commit records were ever waiting at the start of the same flush. With zero delay, a batch only contains records that were inserted before the leader started writing. With 2 clients, the one that just finished goes back to work while the other's flush runs, so each flush carries one record. Batches grow once several clients are waiting at the same time.

## Lesson 7: Trading latency for throughput: commit_delay and async commit

With zero delay, a group contains only the sessions that became ready while the previous flush was running. PostgreSQL's `commit_delay` widens that window: the leader, already holding `WALWriteLock`, sleeps for `commit_delay` microseconds before flushing, so other sessions can add their commit records and be covered by the same flush. The default is 0.

Two guards limit the damage. The sleep only happens if at least `commit_siblings` other sessions (default 5) are in active transactions, and never when `fsync` is off. Since PostgreSQL 9.3, followers wait only until the leader's flush finishes, not for the whole delay. The docs suggest starting at **half** the time `pg_test_fsync` reports for one flush after a single 8 kB write; `pg_test_fsync` is a program shipped with PostgreSQL that times flushes on your own disk.

**Predict:** Two transactions: A reaches commit at t = 0 and B at t = 0.3 ms; a flush takes 2 ms. Turning on a 1 ms commit_delay (with siblings satisfied): does A's latency go up or down? And B's?

*Answer:* A gets **slower**: 2.0 ms becomes 3.0 ms, because it sleeps before flushing. B gets **faster**: 3.7 ms becomes 2.7 ms, because it rides A's flush instead of waiting for a second one. The device does half the flushes. commit_delay moves latency from followers to the leader and frees device time.

**Animation: commit_delay: wait 1 ms so a second commit can join**
1. commit_delay = 0. A commits at t = 0 and flushes at once. B's commit record arrives at t = 0.3, too late for A's flush.
2. B leads a second flush from 2 to 4 ms. Result: 2 flushes, A waited 2.0 ms and B waited 3.7 ms.
3. commit_delay = 1 ms (half the 2 ms flush, the docs' suggested start). A, the leader, holds the lock and sleeps 1 ms. B inserts its record at 0.3 and queues behind A.
4. One flush from 1 to 3 ms covers both records. A waited 3.0 ms (1 ms worse), B waited 2.7 ms (1 ms better), and the device did 1 flush instead of 2.

**Animation: Simulated effect of a 1 ms commit_delay**
1. Same model as lesson 6 (work mean 1 ms, flush 2 ms), commit_siblings ignored. 1 client: the delay only adds latency, 333/s at 2.0 ms becomes 250/s at 3.0 ms. This is why commit_siblings exists.
2. 4 clients: batches grow from 1.87 to 2.98 commits per flush. Throughput rises from 933/s to 965/s and mean latency falls slightly, 3.29 to 3.14 ms.
3. 16 clients: 3,709/s versus 3,842/s. The gain is small: with this many clients, flushes run back to back and batches form even with no delay, which the docs call the gangway effect. Simplified model; measure on your own workload.

A bigger lever is not waiting at all. With `synchronous_commit = off` the server reports success as soon as the transaction is logically complete, before its WAL is flushed. A background **WAL writer** flushes every `wal_writer_delay` (default 200 ms), and the docs give the worst-case risk window as three times that, because during busy periods the WAL writer prefers to write whole pages and may hold back a partly filled one: 3 x 200 = 600 ms of recent commits can be lost in a crash. It can be set per transaction with `SET LOCAL synchronous_commit TO OFF`.

Crucially, asynchronous commit loses data but never corrupts it. Recovery replays WAL up to the last flushed record, in commit order, so the database looks as if the last few transactions had aborted cleanly. Turning off `fsync` is a different thing entirely: it disables every flush, including the ones that keep WAL ahead of data pages, and the docs warn this can cause unrecoverable corruption after a power failure or OS crash.

> **warn:** `synchronous_commit = off` and `fsync = off` sound similar but are not. The first may lose the last ~600 ms (by default) of acknowledged commits and stays consistent. The second can corrupt the whole cluster (PostgreSQL's word for all the databases one server manages) and is only for data you can recreate, such as an initial bulk load.

> **tip:** Commands such as DROP TABLE and two-phase commit (PREPARE TRANSACTION) always commit synchronously, whatever synchronous_commit says. Two-phase commit coordinates one transaction across several databases: each first prepares it, saving it to disk so it can still commit after a crash, and only once all have prepared are they told to commit.

**Quiz:** One application writes a high-volume table of click events and also records payments. Which configuration fits best?
A. fsync = off for the whole server, since clicks dominate the load
B. commit_delay = 1 s so every commit is batched
C. synchronous_commit = on everywhere and accept the click throughput
D. Default synchronous_commit = on, with SET LOCAL synchronous_commit TO OFF in the click-logging transactions

*Answer:* D. Default synchronous_commit = on, with SET LOCAL synchronous_commit TO OFF in the click-logging transactions. Commit mode is per transaction. Clicks can tolerate losing a fraction of a second of events after a crash and gain throughput; payments keep durable commits. fsync = off risks corrupting the payments too, and a 1 s delay would make every commit wait a second.

**Quiz:** A server has a single active client and commit_delay = 2000 microseconds with commit_siblings = 0. What happens to that client?
A. Each commit gets about 2 ms slower and throughput drops, since nobody else can join
B. Nothing, since commit_delay is ignored with one client
C. Commits get faster because flushes are batched
D. Commits become asynchronous

*Answer:* A. Each commit gets about 2 ms slower and throughput drops, since nobody else can join. With commit_siblings = 0 the sibling check always passes, so the lone leader sleeps 2 ms before every flush with no one to share it. That is pure added latency. The default commit_siblings = 5 exists to skip the sleep when joiners are unlikely.

## Lesson 8: The same ideas in other engines: SQLite, RocksDB and InnoDB

Everything so far used PostgreSQL. The same three questions apply to any engine: what is logged before data changes, when is the log flushed, and can several commits share a flush? Map your engine's settings onto them and you know exactly what a crash can cost.

SQLite has two journal modes. The **rollback journal** copies the original content of pages into a separate journal file, then writes changes directly into the database file; the commit happens when the journal is deleted, and after a crash a leftover journal is played back to undo the partial change. **WAL mode** inverts this, as the [SQLite WAL docs](https://www.sqlite.org/wal.html) put it: original pages stay in the database, changes are appended to a WAL file, and a commit is a frame carrying a commit marker. Readers consult the **wal-index**, a shared-memory index of which WAL frame holds each page's latest version, and a **checkpoint** copies pages back, by default once the WAL reaches 1,000 pages.

**Animation: SQLite: rollback journal versus WAL mode**
1. Rollback journal: before changing a page, copy its original content into the journal and flush it, so the old version survives a crash.
2. Then overwrite the pages in the database file. Deleting the journal is the commit; after a crash a leftover journal is played back to restore the old pages.
3. WAL mode: the database file is left alone. Changed pages are appended to the WAL as frames, and the commit is the frame with a commit marker.
4. Readers ask the wal-index for the newest frame of each page and fall back to the database file, so they keep reading while a writer appends.
5. A checkpoint copies WAL pages back into the database, by default once the WAL passes 1,000 pages. The WAL is synced before the copy, and the database before the WAL is reset.

[PRAGMA synchronous](https://www.sqlite.org/pragma.html) decides when SQLite syncs. In WAL mode, **FULL** syncs the WAL at every commit and is durable. **NORMAL** skips that sync and syncs only at checkpoints: the docs say WAL mode stays consistent and safe from corruption, and commits survive application crashes, but a commit might roll back after a power loss or system crash. **OFF** hands data to the OS without syncing: safe if only the application crashes, but an OS crash or power loss can corrupt the database. On macOS, recall lesson 2: those syncs are plain fsync unless `PRAGMA fullfsync` is on (default off).

RocksDB writes every update to its WAL before its memtable (the in-memory sorted buffer covered in the next course, B-trees versus LSM-trees). With `WriteOptions.sync = false`, the default, the WAL write reaches only the OS page cache: the [WAL wiki](https://github.com/facebook/rocksdb/wiki/Write-Ahead-Log-%28WAL%29) says this default still guarantees consistency across a process crash, but the data sits only in the page cache, so an OS crash or power loss can lose recent writes (lesson 1). With `sync = true` the WAL is fsynced before the write returns.

Group commit is built in: concurrent writes that qualify are combined and written to the WAL once with one fsync, up to 1 MB per group, and RocksDB does not delay writes to grow batches, so it has no commit_delay. `manual_wal_flush` keeps WAL data in RocksDB's own buffer until `FlushWAL()` is called, and `disableWAL` skips the log for writes whose loss is acceptable.

InnoDB, MySQL's default storage engine, keeps a **redo log**, and [innodb_flush_log_at_trx_commit](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html) sets its policy. **1** (the default, required for full ACID) writes and flushes the log at every commit. **2** writes the log at every commit but flushes it to disk about once per second. **0** both writes and flushes about once per second, so its newest log sits in mysqld's own memory; with 2 it is already in the OS at commit, so only an OS crash or power loss can cost the last second. The manual says transactions whose log was not flushed can be lost in a crash, about a second's worth by default, that the once-per-second flush is not guaranteed, and that crash recovery leaves each transaction either applied entirely or erased entirely.

MySQL also writes a **binary log** (binlog) of changes for replication, so one commit must be durable in two logs. Transactions are written to the binlog once the storage engine has prepared them, and the binlog's group commit then commits them as a group. With `sync_binlog = 1` (the default) the binlog is synced before commit, and the [manual](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) says that after a crash any transaction missing from the binlog is only prepared, so recovery rolls it back. `binlog_group_commit_sync_delay` is MySQL's version of commit_delay, and the manual recommends `sync_binlog = 1` with `innodb_flush_log_at_trx_commit = 1` for the greatest durability.

**Animation: What a crash can cost, by setting**
1. 0 = nothing acknowledged is lost, 1 = recent commits can be lost but the database stays consistent, 2 = corruption possible. All of it assumes a drive whose flush is honest (lessons 2 and 9).
2. SQLite NORMAL, RocksDB's default and InnoDB 2 all survive a process crash: their log data reached the OS at commit, which outlives the process but not the machine. Only an OS crash or power loss can cost the last moments.
3. PostgreSQL async commit and InnoDB 0 keep recent log data inside the server's memory, so even a server crash can lose it. Only skipping flushes altogether (SQLite OFF here, or PostgreSQL's fsync = off) risks corruption.

**Quiz:** A desktop app stores notes in SQLite in WAL mode. Losing the last few edits after a power cut is acceptable; a corrupt file is not; a sync on every keystroke-driven commit makes the app stutter. Which setting fits?
A. synchronous = OFF
B. synchronous = NORMAL
C. synchronous = FULL with fullfsync
D. Switch to the rollback journal with synchronous = OFF

*Answer:* B. synchronous = NORMAL. In WAL mode NORMAL never corrupts the database and survives application crashes; it only gives up durability of the newest commits on power loss, and syncs only at checkpoints, which can run in the background. OFF risks corruption on an OS crash or power loss; FULL pays a sync per commit.

**Quiz:** A payments service on MySQL replicates through the binlog. It must not lose an acknowledged commit on power loss, and a replica must never apply a transaction the primary lost. Which settings?
A. innodb_flush_log_at_trx_commit = 2, sync_binlog = 0
B. innodb_flush_log_at_trx_commit = 1, sync_binlog = 0
C. innodb_flush_log_at_trx_commit = 0, sync_binlog = 1
D. innodb_flush_log_at_trx_commit = 1, sync_binlog = 1

*Answer:* D. innodb_flush_log_at_trx_commit = 1, sync_binlog = 1. Both logs must be flushed at commit. With sync_binlog = 0, a power failure can leave committed transactions missing from the binlog; with the redo log at 0 or 2, InnoDB itself can lose them. The manual recommends exactly 1 and 1, and warns that a drive faking its flushes still defeats them.

## Lesson 9: When fsync lies or fails: drive caches and fsyncgate

Everything so far assumed that a successful fsync means the data is on stable media. Two things can break that. First, the hardware: a drive or RAID controller (a card that combines several disks into one volume; RAID stands for redundant array of independent disks) with a volatile write-back cache may report completion before the data is safe. PostgreSQL's reliability docs warn that many SSDs do not honor cache flush commands by default, and recommend battery-backed controller caches or disabling write-back caching that cannot survive power loss.

Operating systems differ too. On macOS, PostgreSQL's docs say to use `wal_sync_method = fsync_writethrough` to prevent write caching, and SQLite offers `PRAGMA fullfsync` (PRAGMA is SQLite's statement for changing settings), which really pushes data to the disk but which SQLite's older atomic-commit notes call too slow to recommend. For testing whether a whole storage stack behaves reliably, PostgreSQL's docs point to `diskchecker.pl`, a script by Brad Fitzpatrick: a second machine records which writes the tested machine reported as flushed, you cut the tested machine's power, and after reboot it checks whether those writes survived.

How fast should an honest flush be? Here is one measurement, labelled for what it is: a built-in Apple SSD, macOS on APFS, appending 4 KiB to a file and syncing it, 300 times for each call. The C program is in lesson 10. These are macOS numbers; Linux behaviour is different and was not run here.

**Animation: Mean time for a 4 KiB append plus sync (macOS, APFS, Apple SSD)**
1. Run 1: fsync 26 us, F_BARRIERFSYNC 560 us, F_FULLFSYNC 4,013 us (about 249 durable appends per second). Only F_FULLFSYNC asks the drive to flush its cache.
2. Run 2: 41, 484 and 4,136 us. Plain fsync is 100 to 150 times faster than F_FULLFSYNC because it never waits for the drive's cache to reach flash: on macOS it is not a durable flush.

That gap is the heuristic. If a drive without power-loss protection completes "durable" flushes far faster than its media could plausibly persist them, something in the stack is not flushing; test that stack with diskchecker.pl before a database depends on it. Hardware does fail such tests: Zheng et al. ([FAST 2013](https://www.usenix.org/conference/fast13/technical-sessions/presentation/zheng)) cut power to 15 SSDs from 5 vendors over more than three thousand fault cycles, and 13 of them lost data that should have survived, including supposedly enterprise-class devices; two became massively corrupted.

Second, the software contract. In 2018 Craig Ringer reported on the PostgreSQL mailing list ([LWN's account](https://lwn.net/Articles/752063/)) what became known as **fsyncgate** (the -gate ending is the usual nickname for a scandal): PostgreSQL assumed a successful fsync meant all data written since the last successful fsync was safe. But when buffered writeback fails (the kernel's background writing of dirty page-cache pages to the device), Linux (and, the wiki found, macOS and some BSDs, the Unix systems descended from Berkeley's BSD) can drop the failed pages by marking them clean, and Linux reports the error only once.

**Animation: fsyncgate: how a write error could vanish**
1. The database writes a data page. write() succeeds: the page is dirty in the page cache.
2. Later, background writeback sends the page to storage and the device reports an I/O error. No process is waiting on this write.
3. The checkpointer (the background process that runs checkpoints) calls fsync and gets the error, EIO (input/output error), once. On Linux before 4.13, errors could be lost entirely; and a file opened after the error, on 4.13 and 4.15, never saw it.
4. Retrying looks reasonable, but the failed page was already marked clean, so there is nothing left to write. The second fsync returns success while the data is lost.
5. PostgreSQL's fix: never retry. On a data-file fsync failure it PANICs (its most severe error level, which stops every session), restarts, and rebuilds the pages by replaying WAL from the last checkpoint.

Linux 4.13 added better writeback error tracking (an `errseq_t` error sequence counter), and the fsync man page now says errors are reported to all file descriptors that might have written the data. Even so, the PostgreSQL wiki records that on current kernels an error is still reported only once and the failed pages are dropped, so a retry can falsely succeed and a later read can return an older version of the page.

> **key:** After fsync fails on buffered data, assume the dirty data is gone. Do not retry and continue: recover from a log you know is durable. That is why PostgreSQL's [data_sync_retry](https://www.postgresql.org/docs/current/runtime-config-error-handling.html) defaults to off, which turns such a failure into a PANIC and a WAL replay.

PostgreSQL was not alone. The wiki notes similar changes in InnoDB/MySQL and WiredTiger/MongoDB (InnoDB and WiredTiger are the storage engines inside MySQL and MongoDB). Rebello et al., at USENIX ATC 2020 (the Annual Technical Conference), tested the Linux file systems ext4, XFS and Btrfs plus PostgreSQL, SQLite and the key-value stores LMDB, LevelDB and Redis. They found that the file systems always marked failed pages clean, and that none of the applications' failure-handling strategies was sufficient: fsync failures could cause data loss and corruption.

Putting the course together, a durable commit path needs every link to hold:

1. Append the commit record to the WAL, written sequentially.
2. Flush it with fsync, fdatasync or O_DSYNC, and fsync the directory whenever a log file is created or renamed (lesson 1).
3. Let group commit share that flush among concurrent sessions.
4. Write data pages later, never ahead of their WAL.
5. Use storage whose flush is honest, and treat a failed flush as a reason to recover, not retry.

**Quiz:** A checkpointer's fsync of a data file returns EIO. Which response is safe on Linux?
A. Call fsync again until it returns 0, then continue
B. Crash deliberately and replay the WAL from the last checkpoint
C. Close the file, reopen it and fsync the new descriptor
D. Ignore it: the next checkpoint will write the page again

*Answer:* B. Crash deliberately and replay the WAL from the last checkpoint. The failed pages may already be marked clean and dropped, so a retry can report success with the data lost, and a fresh descriptor may not see the old error at all. The WAL still holds every change since the last checkpoint, so redo can rebuild the pages.

**Quiz:** A server runs PostgreSQL with default settings on an SSD whose volatile write cache ignores flush commands. The power fails. What does WAL guarantee for transactions that were reported committed?
A. They survive, since fsync returned success for their commit records
B. They survive, because full_page_writes protects them
C. Nothing reliable: WAL relies on the flush being honest, so recently acknowledged commits, or even WAL before data ordering, can be lost
D. Only that they will be redone from the data files

*Answer:* C. Nothing reliable: WAL relies on the flush being honest, so recently acknowledged commits, or even WAL before data ordering, can be lost. Every guarantee in this course rests on the device persisting data when it says it has. If the drive acknowledges a flush that only reached volatile cache, both durability and the write-ahead ordering can break. The fix is in hardware or configuration, not in the database.

## Lesson 10: Lab: measure your flush and build a group-committing log

Time to test the course's model on a real machine. Measure what one durable flush costs, build a log of about 80 lines with group commit, measure it, then crash-test its recovery. The runs shown used a built-in Apple SSD, macOS on APFS. Your numbers will differ, and only your own run tells you about your drive.

On Linux, [pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html), shipped with PostgreSQL, times each wal_sync_method on the file system you point it at with `-f` (5 seconds per test by default) and reports the average time per sync in microseconds, the number lesson 7 halves for commit_delay. [fio](https://fio.readthedocs.io/en/latest/fio_doc.html) can time 4 KiB appends with `--rw=write --bs=4k --ioengine=sync --fdatasync=1`, which syncs after every write; on macOS fio falls back to fsync, which lesson 2 showed is not a drive flush. Neither was run here. The small C program below measures the three macOS calls directly.

```
/* Time 4 KiB append + sync for three macOS sync calls. N appends each. */
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

static double now_us(void) {
    struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec * 1e6 + t.tv_nsec / 1e3;
}
static int cmp(const void *a, const void *b) {
    double x = *(const double *)a, y = *(const double *)b; return (x > y) - (x < y);
}
static void run(const char *name, int how, int n) {
    char buf[4096]; memset(buf, 'x', sizeof buf);
    int fd = open("lat.dat", O_WRONLY | O_CREAT | O_TRUNC | O_APPEND, 0644);
    double *lat = malloc(n * sizeof *lat), sum = 0;
    for (int i = 0; i < n; i++) {
        double t0 = now_us();
        if (write(fd, buf, sizeof buf) != sizeof buf) { perror("write"); exit(1); }
        int r = how == 0 ? fsync(fd) : fcntl(fd, how == 1 ? F_BARRIERFSYNC : F_FULLFSYNC);
        if (r != 0) { perror(name); exit(1); }
        lat[i] = now_us() - t0; sum += lat[i];
    }
    close(fd); unlink("lat.dat");
    qsort(lat, n, sizeof *lat, cmp);
    printf("%-15s n=%d mean=%7.1f us  p50=%7.1f  p99=%7.1f  -> %6.0f appends/s\n",
           name, n, sum / n, lat[n / 2], lat[n * 99 / 100], 1e6 * n / sum);
    free(lat);
}
int main(int argc, char **argv) {
    int n = argc > 1 ? atoi(argv[1]) : 300;
    run("fsync", 0, n);
    run("F_BARRIERFSYNC", 1, n);
    run("F_FULLFSYNC", 2, n);
    return 0;
}
```
*flushlat.c: 300 appends of 4 KiB per call, each followed by a sync. Build with cc -O2 -o flushlat flushlat.c. On Linux, replace the fcntl(F_BARRIERFSYNC or F_FULLFSYNC) call with fdatasync(fd); those two flags exist only on macOS.*

Output of one run (a second run is in lesson 9's figure):

```
fsync           n=300 mean=   26.1 us  p50=   24.0  p99=   51.0  ->  38309 appends/s
F_BARRIERFSYNC  n=300 mean=  560.3 us  p50=  418.0  p99= 4075.0  ->    1785 appends/s
F_FULLFSYNC     n=300 mean= 4012.5 us  p50= 3854.0  p99= 4363.0  ->     249 appends/s
```

So F, the time of one durable flush here, is about 4 ms. Lesson 6's model then predicts at most 1 / 0.004 s = 250 commits per second without group commit.

Now the log, one Python file (`gclog.py`). Each record is an 8-byte header (payload length and CRC-32, 4 bytes each) followed by the payload, the toy format of lesson 4. Recovery scans forward and stops at the first record that is short or fails its CRC. `flush()` picks the durable call for the OS: F_FULLFSYNC on macOS, fdatasync on Linux.

```
# A tiny group-committing log: length + CRC32 + payload records,
# appends under a mutex, leader/follower flushing. macOS: F_FULLFSYNC.
import fcntl, os, random, struct, sys, threading, time, zlib

HDR = struct.Struct("<II")              # payload length, crc32(payload)

def flush(fd):                          # the durable flush on this OS
    if hasattr(fcntl, "F_FULLFSYNC"):
        fcntl.fcntl(fd, fcntl.F_FULLFSYNC)   # macOS: fsync alone is not enough
    else:
        os.fdatasync(fd)                     # Linux

def recover(path):
    data, pos, n = open(path, "rb").read(), 0, 0
    while pos + HDR.size <= len(data):
        length, crc = HDR.unpack_from(data, pos)
        body = data[pos + HDR.size: pos + HDR.size + length]
        if len(body) < length or zlib.crc32(body) != crc:
            break                            # torn or garbage tail: stop here
        pos, n = pos + HDR.size + length, n + 1
    return n, pos
```
*gclog.py, part 1: record format, the durable flush and the recovery scan.*

Appends happen under one mutex so records never interleave, and `end` is the LSN, the byte offset where the next record goes. `commit()` is lesson 6's leader and follower: whoever holds the flush lock first checks whether an earlier flush already covered its record; if not, it becomes the leader and flushes everything appended so far. Setting `group=False` keeps the lock but always flushes: one flush per commit.

```
class Log:
    def __init__(self, path, group):
        self.fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC | os.O_APPEND, 0o644)
        self.append_lock = threading.Lock()  # orders records, guards end
        self.flush_lock = threading.Lock()   # one flusher at a time
        self.end = 0                         # LSN = byte offset of log end
        self.flushed = 0                     # everything below is durable
        self.flushes = 0
        self.group = group

    def append(self, payload):
        rec = HDR.pack(len(payload), zlib.crc32(payload)) + payload
        with self.append_lock:
            os.write(self.fd, rec)
            self.end += len(rec)
            return self.end                  # this record's end LSN

    def commit(self, lsn):
        with self.flush_lock:
            if self.group and self.flushed >= lsn:
                return                       # a leader already flushed us
            with self.append_lock:
                target = self.end            # cover everyone appended so far
            flush(self.fd)
            self.flushes += 1
            self.flushed = max(self.flushed, target)
```
*gclog.py, part 2: the Log class with appends under a mutex and a leader/follower commit.*

**Animation: Three threads, one flush**
1. Threads A, B and C each appended a 108-byte record: they end at LSN 108, 216 and 324. A takes the flush lock first; B and C block on it.
2. A's record is not yet durable (0 < 108), so A is the leader. It reads the end of the log, 324, which covers B and C too.
3. A runs one F_FULLFSYNC, about 4 ms in the measured run, then records that everything below 324 is durable and releases the lock.
4. B gets the lock: 324 >= 216, so B returns at once. C does the same. Three commits, one flush.

```
def bench(threads, group, total=300, path="bench.log"):
    log, done, lock = Log(path, group), [0], threading.Lock()
    def worker():
        while True:
            with lock:
                if done[0] >= total: return
                done[0] += 1
            log.commit(log.append(os.urandom(100)))
    ts = [threading.Thread(target=worker) for _ in range(threads)]
    t0 = time.perf_counter()
    for t in ts: t.start()
    for t in ts: t.join()
    dt = time.perf_counter() - t0
    os.close(log.fd); os.unlink(path)
    return total / dt, total / log.flushes, 1000 * dt / log.flushes

if __name__ == "__main__":
    if sys.argv[1:] == ["crash"]:
        log = Log("crash.log", True)
        for i in range(50): log.commit(log.append(b"record %02d " % i + os.urandom(20)))
        os.close(log.fd)
        rng = random.Random(7)
        size = os.path.getsize("crash.log")
        for trial in range(3):
            cut = rng.randrange(size)
            os.truncate("crash.log", cut)                 # power cut mid-write
            with open("crash.log", "ab") as f: f.write(os.urandom(37))  # stale junk
            n, end = recover("crash.log")
            print(f"cut at byte {cut}: recovered {n} records, valid end {end}")
            size = end
        os.unlink("crash.log")
    else:
        for n in (1, 4, 16, 32):
            for g in (False, True):
                x, b, f = bench(n, g)
                print(f"threads={n:2d} group={g!s:5}: {x:6.0f} commits/s, "
                      f"{b:5.2f} commits/flush, {f:4.2f} ms/flush")
```
*gclog.py, part 3: the benchmark (300 commits of 100 random bytes, split over N threads) and the crash test. Run python3 gclog.py, or python3 gclog.py crash.*

Output of one run:

```
threads= 1 group=False:    264 commits/s,  1.00 commits/flush, 3.78 ms/flush
threads= 1 group=True :    262 commits/s,  1.00 commits/flush, 3.81 ms/flush
threads= 4 group=False:    324 commits/s,  1.00 commits/flush, 3.09 ms/flush
threads= 4 group=True :    741 commits/s,  2.73 commits/flush, 3.68 ms/flush
threads=16 group=False:    336 commits/s,  1.00 commits/flush, 2.97 ms/flush
threads=16 group=True :   3102 commits/s, 12.50 commits/flush, 4.03 ms/flush
threads=32 group=False:    396 commits/s,  1.00 commits/flush, 2.53 ms/flush
threads=32 group=True :   5945 commits/s, 25.00 commits/flush, 4.21 ms/flush
```

A second run agreed within about 10 percent. ms/flush is wall time divided by flushes, so it includes Python's own overhead.

**Animation: Measured commits per second, own flush versus group commit**
1. One flush per commit (macOS, F_FULLFSYNC): 264 to 396 commits/s however many threads wait. The flush rate is the ceiling, as lesson 6 predicted.
2. Group commit: 262, 741, 3,102 and 5,945 commits/s. One thread gains nothing; at 32 threads each flush carries 25 commits and throughput is 15 times higher.

Check it against $X = B/F$. With group commit at 16 threads, each flush carried $B = 12.5$ commits and took $F = 4.03$ ms, so $X = 12.5 / 0.00403 \approx 3{,}100$ commits per second, matching the 3,102 measured, as it must while the device is always flushing. Without group commit, B = 1 and the 2.97 ms flushes give 1 / 0.00297 s = 337 per second against 336 measured. The flushes were quicker with many threads and no grouping, so the ceiling sat a little above the 250 per second predicted from the 4 ms single-thread figure.

The crash test writes 50 committed records of 38 bytes, cuts the file at a random byte (a power cut mid-write), appends 37 random bytes (stale junk), recovers, and repeats on the recovered prefix:

```
cut at byte 663: recovered 17 records, valid end 646
cut at byte 154: recovered 4 records, valid end 152
cut at byte 101: recovered 2 records, valid end 76
```

Each time recovery stops at the last whole record: 17 x 38 = 646, 4 x 38 = 152, 2 x 38 = 76.

Killing the process is not a power cut: after SIGKILL, everything already written to the kernel survives in the page cache, which is why the test above truncates the file to imitate what a drive may lose. Serious projects go further. ALICE (lesson 1) explores the crash states a file system allows for an application's system-call trace, and CrashMonkey ([Mohan et al., OSDI 2018](https://www.usenix.org/conference/osdi18/presentation/mohan)) simulates power-loss crashes during small workloads to test file systems; with its workload generator Ace, its authors report finding 10 new crash-consistency bugs in mature Linux file systems.

**Quiz:** You test a log by running it, killing the process with SIGKILL at random moments, and checking that every acknowledged commit is present after restart. It passes 10,000 times. What has this shown?
A. Only that recovery handles a process crash: the page cache survived every kill, so the flush and the drive were never tested
B. That commits are durable across power loss
C. That the CRC check catches torn records
D. That group commit is correct under power loss

*Answer:* A. Only that recovery handles a process crash: the page cache survived every kill, so the flush and the drive were never tested. A process kill loses only what was still in the process. Bytes handed to write() are in the kernel and reach the file anyway, so the test never produced a torn record or a lost flush. Power-loss behaviour needs truncation tests like the lab's, a tool such as ALICE or CrashMonkey, or a real power cut with diskchecker.pl.

**Quiz:** Your log does 12.5 commits per flush with 4 ms flushes at 16 threads. You move it to a drive whose durable flush takes 0.5 ms, and batches shrink to 2 commits per flush because fewer threads are waiting when each flush starts. Predict the throughput.
A. 25,000 commits/s
B. 3,100 commits/s
C. 4,000 commits/s
D. 500 commits/s

*Answer:* C. 4,000 commits/s. X = B / F = 2 / 0.0005 s = 4,000 commits per second. Faster flushes shrink batches, because fewer commits pile up during each one, so throughput grows less than the 8 times faster flush suggests, and on a fast drive CPU and locking soon become the limit instead.

## Sources

- [fsync(2) Linux man page](https://man7.org/linux/man-pages/man2/fsync.2.html)
- [open(2) Linux man page (O_DSYNC, O_SYNC)](https://man7.org/linux/man-pages/man2/open.2.html)
- [rename(2) Linux man page](https://man7.org/linux/man-pages/man2/rename.2.html)
- [PostgreSQL docs: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL docs: Reliability](https://www.postgresql.org/docs/current/wal-reliability.html)
- [PostgreSQL docs: WAL Configuration (commit_delay, checkpoints)](https://www.postgresql.org/docs/current/wal-configuration.html)
- [PostgreSQL docs: Write Ahead Log settings](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL docs: Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [PostgreSQL source: xlog.c (XLogFlush)](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/xlog.c)
- [PostgreSQL wiki: Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors)
- [Pillai et al., All File Systems Are Not Created Equal (OSDI 2014)](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai)
- [Rebello et al., Can Applications Recover from fsync Failures? (ATC 2020)](https://www.usenix.org/conference/atc20/presentation/rebello)
- [Linux kernel docs: Explicit volatile write back cache control (REQ_PREFLUSH, REQ_FUA)](https://docs.kernel.org/block/writeback_cache_control.html)
- [Linux kernel docs: ext4 journal (jbd2)](https://docs.kernel.org/filesystems/ext4/journal.html)
- [Linux source: fs/jbd2/commit.c](https://github.com/torvalds/linux/blob/master/fs/jbd2/commit.c)
- [Linux source: fs/ext4/fsync.c](https://github.com/torvalds/linux/blob/master/fs/ext4/fsync.c)
- [Arpaci-Dusseau, OSTEP: Crash Consistency: FSCK and Journaling](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf)
- [Apple fsync(2) man page (F_FULLFSYNC)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fsync.2.html)
- [PostgreSQL docs: WAL Internals](https://www.postgresql.org/docs/current/wal-internals.html)
- [PostgreSQL source: xlogreader.c (record validation)](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/xlogreader.c)
- [SQLite: Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [SQLite: PRAGMA statements (synchronous, fullfsync)](https://www.sqlite.org/pragma.html)
- [RocksDB wiki: WAL Performance (sync mode, group commit)](https://github.com/facebook/rocksdb/wiki/WAL-Performance)
- [Zheng et al., Understanding the Robustness of SSDs under Power Fault (FAST 2013)](https://www.usenix.org/conference/fast13/technical-sessions/presentation/zheng)
