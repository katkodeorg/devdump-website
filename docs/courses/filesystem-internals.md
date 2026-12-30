# File system internals: inodes, journaling and copy-on-write

How real file systems lay out and update data: the VFS, ext4 block groups, extents and htrees, jbd2 journaling, soft updates, log-structured F2FS, and copy-on-write ZFS and btrfs with snapshots and checksums.

Storage, I/O and distributed · Core · 16 lessons · about 205 minutes · https://devdump.katkode.com/courses/filesystem-internals

Why it matters: Durability, crash consistency and snapshot behaviour all come from how the file system lays out and updates data.

Prerequisites: [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md), [fsync, write-ahead logs and group commit](https://devdump.katkode.com/courses/fsync-wal-group-commit.md)

## What you will learn

- Explain how the VFS, dentry cache and struct file sit above any on-disk format
- Compute ext4 layout numbers: block groups, inode tables, extents and htree capacity
- Trace a jbd2 transaction from handles to commit, replay and revoke, and compare data modes
- Explain soft updates' ordering rules and LFS cleaning, and compute write cost 2/(1-u)
- Describe how copy-on-write trees commit atomically and how snapshots decide which blocks to free
- Explain why checksums in parent pointers catch lost and misdirected writes that in-block checksums miss
- Compute RAID-Z allocation sizes and the write amplification of a recordsize mismatch
- Choose a file system design for a workload by where it pays for crash consistency

## Lesson 1: One open() through the VFS: dentries, inodes and file objects

Run `cat /home/ana/notes.txt` on a Linux laptop whose root is ext4, then `cat /mnt/usb/photo.jpg` on a USB stick formatted as FAT. Same program, same `open()` and `read()` calls, two completely different on-disk formats. The kernel layer that makes that work is the **VFS** (the Virtual File System, also called the virtual filesystem switch): it implements the system calls once and hands the format-specific work to whichever file system owns the path.

In *Operating systems basics: the three easy pieces of OSTEP* you met the on-disk view through vsfs: directories map names to inode numbers, inodes map file offsets to blocks, and fsck or a journal repairs crashes. This course is about how real file systems (ext4, XFS, btrfs, ZFS, F2FS) do those jobs at scale, and how they keep their structures consistent when power fails. First, the in-memory side that sits above all of them.

The [kernel's VFS overview](https://docs.kernel.org/filesystems/vfs.html) describes four main objects:

- **superblock**: one per mounted file system, with the operations table of that file system type.
- **inode**: the in-memory copy of a file's metadata. Inodes on disk are copied into memory when needed and changes are written back. One inode can be reached through several names (hard links).
- **dentry** (directory entry): links one path component to an inode. Dentries live only in RAM in the **dentry cache** (dcache) and are never written to disk; they exist only for speed.
- **file**: created by `open()`. It points at the dentry, carries the file operations taken from the inode, and holds the current offset. It is the kernel side of a file descriptor.

**Animation: open() through the VFS: a dcache hit, a miss, then a read**
1. open("/home/ana/notes.txt") enters the VFS. It walks the path one component at a time, asking the dentry cache for each name under its parent.
2. Warm path: every component is already a cached dentry pointing at an in-memory inode. The lookup finishes without calling ext4 or touching the disk.
3. Cold path: notes.txt is not cached, so the VFS calls the parent directory inode's lookup() method, which ext4 installed. ext4 reads the directory block and the VFS adds a dentry for the answer.
4. If the name does not exist, the VFS can keep a negative dentry (one whose inode pointer is NULL), so the next lookup of the same missing name fails fast from memory.
5. open() then allocates a struct file holding the offset and the file operations from the inode, and puts it in the descriptor table. Later read() calls go through it.
6. A path under /mnt/usb crosses a mount point; the walk continues in the vfat superblock. Same VFS code, different format code below it.

The lookup itself has two modes, explained in the kernel's [pathname lookup notes](https://docs.kernel.org/filesystems/path-lookup.html) by Neil Brown. **RCU-walk** tries to walk the whole path without taking locks or reference counts, relying on RCU (read-copy-update, a way to read shared data safely while writers publish new versions) and sequence counters to detect concurrent renames. When it meets a case it refuses to handle, it falls back to **REF-walk**, which takes reference counts and spinlocks on each dentry. Mount points are found through a mount hash table while walking.

Below the VFS, each file system decides three things that this course examines one by one:

1. **Layout**: where inodes, directories and data blocks live, and how a file's offsets map to blocks.
2. **Allocation**: which free blocks a new write gets, which decides fragmentation.
3. **Crash consistency**: in what order blocks reach the disk so that a power cut leaves a usable state. Answers range from journaling (ext4, XFS) and ordered writes (soft updates) to never overwriting anything (log-structured and copy-on-write designs).

> **key:** Dentries, in-memory inodes and struct file are caches and bookkeeping; they vanish at reboot. What survives is the on-disk format and the order in which its blocks were written. Everything after this lesson is about those two things.

> **warn:** A common belief is that every open() reads directory blocks from disk. After the first lookup, the dentry cache answers, and negative dentries make repeated lookups of missing names cheap too. Disk reads come back only when the cache is cold or has been reclaimed.

**Quiz:** A build tool checks for the same 10,000 header files across six include directories, and most of the paths do not exist. The second build's lookups are much faster than the first's. Why?
A. The VFS keeps negative dentries for the missing names, so repeat lookups fail from memory
B. The disk's own cache now holds those directory blocks
C. ext4 rebuilds its directories as hash trees after the first build
D. open() results are cached per process by the C library

*Answer:* A. The VFS keeps negative dentries for the missing names, so repeat lookups fail from memory. Negative dentries record that a name does not exist under a parent. A repeat lookup finds the negative dentry in the dcache and returns ENOENT without calling the file system. Drive caches would still cost a block-layer request per miss, and libc does not cache open().

**Quiz:** Two processes open the same file and read from it. Which object holds each one's current offset?
A. The inode, shared by both
B. The dentry for the file's name
C. Each process's own struct file, created by its open()
D. The superblock of the mounted file system

*Answer:* C. Each process's own struct file, created by its open(). Each open() creates a struct file with its own offset. Both struct files point at the same dentry and inode, which is why the offsets are independent, the same rule OSTEP showed for the open file table.

## Lesson 2: ext4 at scale: block groups, flex_bg and backup superblocks

Format a 1 TiB disk with ext4 and where do 67 million inodes go? On disk, the ext4 superblock sits at byte 1024 with magic number 0xEF53, and group descriptors point at each group's bitmaps and inode table. Here we look at the same layout through its numbers, from a real 1 TiB sparse image made with mke2fs 1.47 and its stock configuration (4 KiB blocks, 256-byte inodes, one inode per 16 KiB).

```
$ truncate -s 1T big.img
$ mke2fs -q -t ext4 -E lazy_itable_init=1,lazy_journal_init=1 big.img
$ dumpe2fs -h big.img
Inode count:              67108864
Block count:              268435456
Reserved block count:     13421772
Reserved GDT blocks:      1024
Blocks per group:         32768
Inodes per group:         8192
Inode blocks per group:   512
Flex block group size:    16
Inode size:               256
Total journal size:       1024M
$ dumpe2fs big.img | grep -A7 '^Group 1:'
Group 1: (Blocks 32768-65535) csum 0x91c7 [INODE_UNINIT]
  Backup superblock at 32768, Group descriptors at 32769-32896
  Reserved GDT blocks at 32897-33920
  Block bitmap at 1154 (bg #0 + 1154), csum 0xca8676c3
  Inode bitmap at 1170 (bg #0 + 1170), csum 0x00000000
  Inode table at 1697-2208 (bg #0 + 1697)
```
*Real output (trimmed). The image is sparse: mke2fs writes only metadata, and lazy init skips zeroing the inode tables.*

**Block groups.** The volume is cut into groups of 32,768 blocks, which at 4 KiB is 128 MiB, and is exactly as many blocks as one 4 KiB bitmap block can describe (4096 bytes of 8 bits). 1 TiB is 268,435,456 blocks, so 8,192 groups. The [ext4 layout docs](https://docs.kernel.org/filesystems/ext4/blockgroup.html) list a group's parts: superblock copy (in some groups), group descriptors (the group descriptor table, GDT: one 64-byte entry per group locating its bitmaps and inode table), reserved GDT blocks (room for the descriptor table to grow when the file system is resized; here 1024 blocks, enough to grow to about 9 TiB), a block bitmap, an inode bitmap, the inode table, then data.

**Inodes are fixed at mkfs time.** One inode per 16 KiB gives 67,108,864 inodes, 8,192 per group. At 256 bytes each, that is 512 blocks of inode table per group and 16 GiB in total, 1.5625% of the disk. The mke2fs man page warns that the bytes-per-inode ratio cannot be changed after creation.

**Animation: Groups 0 and 1 of the 1 TiB image, without and with flex_bg**
1. Classic layout (ext2 and ext3): each group carries its own block bitmap (BB), inode bitmap (IB) and inode table (IT). Here the superblock, 128 descriptor blocks and 1024 reserved GDT blocks come first.
2. With flex_bg size 16, the bitmaps and inode tables of groups 0 to 15 are packed together in group 0. Real numbers: block bitmaps at 1153 to 1168, inode bitmaps at 1169 to 1184, inode tables from 1185, 512 blocks each.
3. Now the row shows group 1. Its bitmaps and inode table live in group 0, so apart from a few groups that keep backup copies, groups 1 to 15 are almost all data: a large file can run across group boundaries, and 16 groups of metadata are read with fewer seeks.
4. That row is group 1, which also holds a backup superblock and descriptor copy (SB', GDT'). Its block bitmap lives at block 1154 inside group 0, exactly as dumpe2fs reported.

**Backup superblocks.** With the sparse_super feature, copies of the superblock and descriptors sit only in groups 0, 1 and powers of 3, 5 and 7. For 8,192 groups that is 18 backups: groups 1, 3, 5, 7, 9, 25, 27, 49, 81, 125, 243, 343, 625, 729, 2187, 2401, 3125 and 6561, which is why mke2fs printed backups at blocks 32768, 98304, 163840 and so on (group number times 32,768). If the start of the disk is destroyed, `e2fsck -b 32768` can rebuild from group 1's copy.

**Lazy initialization.** Group descriptors carry INODE_UNINIT and BLOCK_UNINIT flags so mkfs need not write empty bitmaps, and the kernel zeroes inode tables in the background later. That is why formatting a 1 TiB disk takes seconds.

**Animation: Where 1 TiB goes before the first file (GiB)**
1. Inode tables take 16 GiB (67,108,864 inodes of 256 bytes). The journal is 1 GiB. The 5% root reserve (13,421,772 blocks, 51.2 GiB) is free space held back, not metadata.
2. Superblock and descriptor copies are tiny: 19 copies of 1 + 128 + 1024 blocks is about 0.08 GiB. Change the inode ratio and the first bar moves; nothing else does.

> **warn:** An ext4 file system can report free space and still refuse to create files: once all 67,108,864 inodes are used, `df -i` shows 100% and creates fail with ENOSPC. Workloads with hundreds of millions of tiny files need a smaller bytes-per-inode at mkfs time (`-i` or `-N`); the reverse, `-T largefile`, makes far fewer inodes for disks of big media files.

**Quiz:** You plan to store 200 million 2 KiB files on this 1 TiB ext4 volume formatted with the defaults. What happens?
A. ext4 allocates more inode tables on demand from free data blocks
B. Creates fail once 67,108,864 inodes are used, even though space remains, and the ratio cannot be changed in place
C. Each file uses a full 128 MiB group, so space runs out first
D. The journal fills up and the file system remounts read-only

*Answer:* B. Creates fail once 67,108,864 inodes are used, even though space remains, and the ratio cannot be changed in place. ext4 creates every inode table at mkfs time from the bytes-per-inode ratio. 200 million files need 200 million inodes, three times the 67 million available. The fix is choosing `-i` or `-N` when formatting; the man page says the ratio cannot be changed afterwards.

**Quiz:** An accidental `dd` overwrote the first megabyte of an ext4 partition with zeros. Where can e2fsck find a superblock to recover from?
A. Nowhere: ext4 keeps a single superblock
B. In the journal, which stores the superblock in every transaction
C. In the last block of the partition
D. At the start of group 1 (block 32768 with 4 KiB blocks), one of the sparse_super backups

*Answer:* D. At the start of group 1 (block 32768 with 4 KiB blocks), one of the sparse_super backups. With sparse_super, groups 1, 3, 5, 7, 9, 25 and so on keep backup superblocks and descriptor tables. Group 1 starts at block 32,768, so `e2fsck -b 32768` works for 4 KiB blocks.

## Lesson 3: From block maps to extents: the ext4 extent tree

Put the same 64 MiB file (16,384 blocks of 4 KiB) on an ext3 image and an ext4 image and ask debugfs, the ext2/3/4 debugger, where its blocks are. ext3 lists a direct map, an indirect block, a double-indirect block and fifteen more indirect blocks: 17 blocks of pure mapping metadata. ext4 prints one line.

```
$ debugfs -R 'stat /data.bin' ext3.img | tail -4
BLOCKS:
(0-11):6174-6185, (IND):6186, (12-1035):6187-7210, (DIND):7211,
(IND):7212, (1036-2059):7213-8236, (IND):8237, ... (IND):21562,
(15372-16383):21563-22574
TOTAL: 16401

$ debugfs -R 'stat /data.bin' ext4.img | tail -2
EXTENTS:
(0-16383):4171-20554
```
*Real output from two 256 MiB images built with mke2fs -b 4096 -d (without -b, images under 512 MiB get 1 KiB blocks; the ext3 line is shortened). TOTAL 16401 is 16,384 data blocks plus 17 mapping blocks.*

The block map is the multi-level index from the OSTEP course: one 4-byte pointer per block, so mapping cost grows with file size even when the file is perfectly contiguous. An **extent** instead says "file blocks starting at L, for N blocks, live at physical block P". The [extent tree docs](https://docs.kernel.org/filesystems/ext4/ifork.html) give the exact shapes:

- Each extent is 12 bytes: `ee_block` (first file block), `ee_len` (length), and a 48-bit start block.
- The inode's 60-byte `i_block` holds a 12-byte header (magic 0xF30A, entry count, depth) plus four extents.
- `ee_len` up to 32,768 means a normal extent, so one extent covers at most 32,768 blocks, 128 MiB with 4 KiB blocks. Values above 32,768 mark an **unwritten** extent of length `ee_len` minus 32,768.
- When four extents are not enough, the root in the inode holds index entries pointing at tree blocks; a 4 KiB leaf holds 340 extents plus a checksum tail. The tree is at most 5 levels deep.

**Animation: Mapping metadata for a contiguous file (KiB)**
1. 64 MiB: 17 indirect blocks (68 KiB) for ext3; one extent stored inside the inode, zero extra blocks, for ext4.
2. 1 GiB is 262,144 blocks. ext3 needs 257 mapping blocks (1028 KiB). ext4 needs 8 extents of 128 MiB; that is more than the inode's 4, so one 4 KiB leaf block and a depth-1 tree.

Contiguity is what makes extents small, so a fragmented file gets a bigger tree. To see one, we filled a 24 MiB ext4 image with forty 256 KiB files, deleted every other one, and wrote a 4 MiB file into the holes with debugfs. The free space was now twenty separate 64-block holes, so the new file had to be split.

```
$ debugfs -R 'ex /big' frag.img
Level Entries       Logical      Physical Length Flags
 0/ 1   1/  1     0 -  1023  1965           1024
 1/ 1   1/ 18     0 -    63  1452 -  1515     64
 1/ 1   2/ 18    64 -   127  1580 -  1643     64
 1/ 1   3/ 18   128 -   191  1708 -  1771     64
 1/ 1   4/ 18   192 -   255  1836 -  1899     64
 1/ 1   5/ 18   256 -   256  1964 -  1964      1
 1/ 1   6/ 18   257 -   318  1966 -  2027     62
 ...
 1/ 1  18/ 18  1023 -  1023  3500 -  3500      1
```
*Real output (middle rows trimmed). debugfs allocates with the e2fsprogs library, not the kernel's allocator, but no allocator can beat free space that is itself in 64-block pieces.*

**Animation: The fragmented file's extent tree, from the debugfs output**
1. 18 extents do not fit in the inode's four slots, so the inode holds a header with depth 1 and a single index entry: file blocks from 0 onward are described by tree block 1965.
2. Block 1965 is a leaf (depth 0) with 18 extents. Each covers up to 64 blocks, the size of the holes left by the deleted files.
3. To read file block 100: binary search the root (one entry), read leaf 1965, find the extent starting at file block 64, and compute 1580 + (100 - 64) = 1616. One metadata read, then the data.
4. Simplified: the real leaf has 18 entries and a crc32c tail. The four inode slots need no checksum of their own because the whole inode is checksummed.

**Unwritten extents** let a program reserve space without writing it. `fallocate()` allocates blocks and records them as unwritten, so reads return zeros and nothing stale leaks. The first real write must convert the extent to written, which is a metadata change: the admin guide's `dioread_nolock` description spells out the same steps (allocate an uninitialized extent, write, then convert it after the I/O completes). That is why the *fsync, write-ahead logs and group commit* course recommended WAL files that are actually written full of zeros: only then do later overwrites followed by `fdatasync` need no journal commit.

**Predict:** Same fragmented file, nothing cached except its inode. How many metadata block reads does ext4 need before it can read file block 700?

*Answer:* **One.** The root in the inode has one index entry, which points at leaf block 1965. Reading that leaf gives the extent covering block 700 (the one starting at 639, physical 2732), so the data block is 2732 + 61 = 2793. Contiguous files need no tree block at all: the extents fit in the inode.

> **key:** An extent costs 12 bytes whatever its length, up to 128 MiB. Mapping cost now tracks fragmentation, not size, which is why the allocator's job (next lesson) matters so much.

**Quiz:** Why can an initialized ext4 extent cover at most 32,768 blocks when `ee_len` is a 16-bit field that could count to 65,535?
A. The kernel limits extents to one block group of 32,768 blocks
B. Extents longer than 128 MiB would overflow the 48-bit physical address
C. Lengths above 32,768 are used to mark the extent as unwritten, so the top half of the range is taken
D. The checksum covers only the low 15 bits

*Answer:* C. Lengths above 32,768 are used to mark the extent as unwritten, so the top half of the range is taken. The ifork docs: if `ee_len` is at most 32,768 the extent is initialized; larger values mean an unwritten extent of length `ee_len` minus 32,768. With flex_bg, an extent can still cross group boundaries; the limit is the encoding.

**Quiz:** A database preallocates its 1 GiB log with fallocate() and then writes 4 KiB records followed by fdatasync. Compared with a log filled with zeros up front, what extra cost does the fallocate version pay early on?
A. Each first write into a new range converts an unwritten extent to written, a metadata change the journal must commit
B. None: both have every block allocated
C. fallocate writes the zeros itself, doubling I/O
D. Reads of the log return garbage until it is fully written

*Answer:* A. Each first write into a new range converts an unwritten extent to written, a metadata change the journal must commit. fallocate allocates but leaves extents unwritten. The first write to each range must flip it to written, and that metadata change has to reach the journal before fdatasync returns. A zero-filled log already has written extents, so overwrites change no mapping metadata.

## Lesson 4: Where new blocks go: mballoc, delayed allocation and locality

A program writes a 1 MiB file as 256 `write()` calls of 4 KiB. If the file system picked a disk block during each call, it would make 256 decisions with no idea how big the file will end up, and a busy disk would interleave this file with others. ext4 instead waits until the data is about to leave memory, when it knows the file has 256 dirty blocks, and asks for one 256-block extent.

The [ext4 allocation docs](https://docs.kernel.org/filesystems/ext4/allocators.html) list the tricks:

1. **Multi-block allocator (mballoc)**: allocates many blocks per request and, when a file is created, speculatively reserves 8 KiB, freeing what is unused at close.
2. **Delayed allocation (delalloc)**: defers choosing blocks until dirty pages are written out (commit timeout, sync, or memory pressure).
3. Keep a file's data in the same block group as its inode.
4. Put a directory's inodes in the directory's group (with flex_bg, its flex group).
5. Spread new top-level directories: a directory created in `/` goes to the least loaded group, so unrelated trees do not crowd one group.

On SSDs the docs note that locality still pays: fewer, larger requests.

When does delayed data leave memory? The kernel's flusher threads wake every 5 seconds and write data that has been dirty for longer than 30 seconds (`dirty_writeback_interval` and `dirty_expire_interval` in [mm/page-writeback.c](https://github.com/torvalds/linux/blob/master/mm/page-writeback.c), exposed as `vm.dirty_writeback_centisecs` and `vm.dirty_expire_centisecs`). Writeback also starts early when dirty memory crosses `dirty_background_ratio` (default 10%), and at `dirty_ratio` (default 20%) a process that is generating writes must start writing back itself. ext4's `commit=5` bounds how old journaled *metadata* can be, but the admin guide warns that with delayed allocation even older data can be lost, because writeback starts only after the dirty-expire time.

**Animation: A 1 MiB write under delayed allocation (simplified)**
1. At t = 0 the program issues 256 writes of 4 KiB. They are copied into the page cache and marked delalloc: space is reserved, but no block numbers exist yet.
2. jbd2 commits every 5 seconds, but this file has no allocation yet, so those commits carry nothing for it. A crash at t = 12 loses all 1 MiB, even though several commits happened.
3. Past 30 seconds the flusher picks the pages up. Now mballoc sees 256 contiguous dirty blocks and allocates one extent; the data is written in large requests.
4. In data=ordered mode the next commit carries the new extent and size, after the data blocks. Only now does a crash keep the file. Simplified: memory pressure, sync or fsync can start writeback much earlier.

Delayed allocation has a famous side effect. Many programs replace a file by writing `foo.new`, closing it and renaming it over `foo`, without calling fsync. With delalloc, the rename (metadata) could commit seconds before the new file's blocks were ever allocated, so a crash left `foo` pointing at an empty file. The admin guide calls this the zero-length problem. ext4's answer is `auto_da_alloc`, on by default: it detects replace-via-rename and replace-via-truncate and forces the delayed blocks to be allocated, so in data=ordered mode the new data reaches disk before the rename commits.

> **warn:** auto_da_alloc is a heuristic for one pattern on one file system, not a durability guarantee. The protocol from *fsync, write-ahead logs and group commit* still applies everywhere: write the temporary file, fsync it, rename, then fsync the directory.

**Predict:** A logger appends a line to a file every second and never calls fsync. The machine loses power at an arbitrary moment. Roughly how much of the log can be missing after reboot, according to the defaults above?

*Answer:* **Up to about half a minute, sometimes more.** Appended data waits in the page cache until it is older than `dirty_expire_centisecs` (30 s), and the flusher only checks every 5 s; the size and extents then reach the journal at the following commit. ext4's 5-second commit interval only bounds metadata that has already been created. Memory pressure or another process calling sync can make it shorter, never guaranteed.

**Quiz:** Why does delayed allocation usually produce less fragmented files than allocating at each write()?
A. It allocates blocks in the order write() calls arrive, keeping them sorted
B. At writeback time the allocator sees the whole run of dirty blocks for the file and can request one large extent
C. It always places files at the start of the disk
D. It defragments files in the background

*Answer:* B. At writeback time the allocator sees the whole run of dirty blocks for the file and can request one large extent. Deciding late means deciding with more information: by writeback, the file's dirty range is known, so mballoc can look for a single free extent that fits instead of growing the file block by block among other writers' allocations.

**Quiz:** ext4 places a new directory created in `/` in the least loaded block group instead of next to its parent. What does that buy?
A. Faster rename across directories
B. It avoids needing backup superblocks
C. Directories in different groups can be journaled in parallel
D. Unrelated top-level trees spread across the disk, so each has room to keep its files near their inodes

*Answer:* D. Unrelated top-level trees spread across the disk, so each has room to keep its files near their inodes. Files of one directory are kept in the directory's group; if every top-level directory started in group 0, they would all compete for the same space. Spreading top-level directories gives each tree its own neighbourhood. The docs' author notes the downside on spinning disks: groups near the end of the disk are slower.

## Lesson 5: Big directories: ext4's hashed B-tree (htree)

Put 20,000 files in one directory. In the classic format a directory is a series of blocks, each holding a linear array of entries (inode number, record length, name length, file type, name). With 14-character names each entry takes 24 bytes, so a 4 KiB block holds 170 of them and the directory needs 118 blocks. Looking up a name means scanning blocks until it turns up; creating a file means scanning all 118 to prove the name is new.

ext3 added the **htree**, described in the [ext4 directory docs](https://docs.kernel.org/filesystems/ext4/directory.html): a balanced tree keyed by a 31-bit hash of the name. If the directory inode has flag 0x1000 (EXT4_INDEX_FL), block 0 is the root:

- It starts with the `.` and `..` entries, but `..` has a record length that spans the rest of the block. Old linear-scan code therefore sees an empty block and skips it: the tree nodes are hidden inside fake empty entries, which kept the format readable by ext2.
- After that comes tree info (hash version, depth) and an array of (hash, block) pairs.
- Leaves are ordinary directory blocks, each holding the names whose hashes fall in its range.

Lookup hashes the name, binary searches the root (and interior nodes if any) and reads one leaf.

```
$ truncate -s 128M dir.img
$ mke2fs -t ext4 -b 4096 -N 32768 -d d3 dir.img   # d3/big: 20,000 files
$ debugfs -R 'stat /big' dir.img | grep -E 'Flags|Size'
Inode: 13   Type: directory    Mode:  0755   Flags: 0x80000
Size: 483328                              # 118 blocks, linear
$ e2fsck -fyD dir.img                     # -D: optimize directories
$ debugfs -R 'htree /big' dir.img
Root node dump:
	 Hash Version: 1
	 Indirect levels: 0
Number of entries (count): 146
Number of entries (limit): 507
Entry #0: Hash 0x00000000, block 1
Entry #1: Hash 0x01a50b1c, block 2
Entry #2: Hash 0x036ecebc, block 3
Reading directory block 2, phys 6203
2643 0x01a50b1c-73886887 (24) file-02629.txt
3103 0x01afb9a8-bd82ec70 (24) file-03089.txt
```
*Real output (trimmed). mke2fs -d builds linear directories; e2fsck -D rebuilt this one as an htree, setting flag 0x1000.*

**Animation: Looking up file-02629.txt in the htree**
1. The root holds 146 (hash, block) pairs: each leaf covers the hashes from its entry up to the next entry. The root could hold 507 before a level must be added.
2. Hash the name with half MD4, a cut-down MD4 (hash version 1): file-02629.txt hashes to 0x01a50b1c. Binary search finds the last root entry not above it, entry 1.
3. Read leaf block 2 and scan its roughly 137 entries for the name, which yields inode 2643. Two block reads in all, against up to 118 for the linear directory.
4. A miss costs the same two reads: if the name is not in the right leaf, it is not anywhere (except across a split of equal hashes, where the next leaf is checked too).

$$
\underbrace{507}_{\text{root slots}} \times \underbrace{170}_{\text{names per leaf}} = 86{,}190 \qquad 507 \times 510 \times 170 \approx 44 \text{ million}
$$
*Capacity with 14-character names if leaves were full: one level of index, then two (interior nodes hold 510 entries with the checksum tail). Real leaves split and sit partly full: here 20,000 names in 146 leaves, about 137 each.*

The depth field `indirect_levels` may be at most 2 normally, or 3 with the `largedir` feature. Hashing has a cost too: entries are stored in hash order, so the leaf that receives a new name depends on its hash, and a burst of creates touches leaves across the whole directory instead of appending to the last block.

**Predict:** Without the htree, how many directory blocks must ext4 read to confirm that a new name does not already exist in the 118-block directory before creating it? With the htree?

*Answer:* **All 118 without it**: a name can be anywhere in a linear directory, so proving absence means reading every block. **Two with it**: the root, then the one leaf whose hash range contains the new name's hash.

> **key:** An htree turns a directory from a list into a hash-keyed B-tree while staying readable as a list. The cost of a lookup becomes a couple of blocks however large the directory grows.

**Quiz:** debugfs shows a directory's flags as 0x80000 before `e2fsck -D` and 0x81000 after. What changed?
A. The INDEX flag (0x1000) was set: the directory is now an htree
B. The directory gained the extents flag
C. The directory was marked immutable
D. The directory moved to a different block group

*Answer:* A. The INDEX flag (0x1000) was set: the directory is now an htree. 0x80000 is the extents flag, present both times. 0x1000 is EXT4_INDEX_FL, which tells ext4 that block 0 holds an htree root.

**Quiz:** Why are htree interior nodes stored as directory entries with inode number 0 spanning a whole block?
A. To make them faster to read
B. Because ext4 cannot store anything else in directory blocks
C. So that code which only understands linear directories sees empty entries and skips them, keeping compatibility
D. To store the hash in the inode field

*Answer:* C. So that code which only understands linear directories sees empty entries and skips them, keeping compatibility. Entries with inode 0 are unused entries in the linear format. Hiding the tree there let ext2-era code still read the directory, which just sees blocks with no live names except in the leaves.

## Lesson 6: jbd2: how ext4 groups metadata into journal transactions

The OSTEP course drew one journal transaction: TxB, the new blocks, TxE, then checkpoint. On a real system thousands of `create`, `write` and `rename` calls change metadata every second. ext4 hands all of them to **jbd2**, the kernel's journaling layer, which gathers them into one transaction at a time and writes it with the same begin, blocks, commit pattern.

The [journalling API docs](https://docs.kernel.org/filesystems/journalling.html) and `include/linux/jbd2.h` describe the moving parts:

- A **handle** is one atomic operation, such as creating a file. ext4 calls `jbd2_journal_start()` with a credit count (the most blocks it may touch) and `jbd2_journal_stop()` at the end.
- Every handle joins the single **running** transaction, a *compound transaction*: many system calls' changes committed together, so a bitmap block touched by 500 creates is logged once.
- Before modifying a buffer, ext4 calls `jbd2_journal_get_write_access()`, which lets jbd2 keep a copy of the unmodified data if that buffer still belongs to a transaction being committed.
- The journal tracks one running transaction, one **committing** transaction and a list of transactions waiting for **checkpoint** (their blocks written home so journal space can be reused).

**Animation: Three transactions moving through jbd2 (simplified)**
1. Transaction 41 is running. Every metadata-changing system call in the next few seconds opens a handle on it.
2. At the 5-second commit timer (or an fsync, or a nearly full journal) T41 stops accepting handles and starts committing; T42 starts running at once, so new system calls do not wait for T41's disk writes.
3. Once T41's commit block is durable, its blocks may be written to their home locations whenever convenient; until then they stay pinned in memory and in the journal.
4. When T41's home writes finish, the journal superblock's start moves past it and that log space is reused. A crash now replays only T42 and later.

On disk the format is in the [ext4 journal docs](https://docs.kernel.org/filesystems/ext4/journal.html). Every journal block starts with a 12-byte big-endian header: magic 0xC03B3998, a block type and the transaction ID. A **descriptor block** (type 1) lists tags giving the final location of each data block that follows. A **commit block** (type 2) seals the transaction. A **revocation block** (type 5) stops older copies of a block from being replayed. If a logged block happens to start with the magic number, those four bytes are zeroed and the tag is flagged as escaped. With no commit block, or a bad checksum, replay discards the transaction. Disks keep a volatile write cache and may reorder writes, so jbd2 flushes the cache before it writes the commit block, and writes the commit block with forced unit access, so the commit is on stable media when that write completes. The `nobarrier` mount option turns these flushes off, trading crash safety for speed.

debugfs can write a transaction into an unmounted image (`journal_open`, `journal_write`, `journal_close`), which lets us watch replay with real tools. We logged two 4 KiB blocks of the letter J destined for free blocks 30000 and 30001, then ran e2fsck, which replays the journal. In a second copy we zeroed the commit block before replaying.

```
$ printf 'jo\njw -b 30000,30001 two.blk\njc\n' > j.cmd
$ debugfs -w -f j.cmd j.img
$ debugfs -R logdump j.img
Journal starts at block 1, transaction 1
Found expected sequence 1, type 1 (descriptor block) at block 1
Found expected sequence 1, type 2 (commit block) at block 4
No magic number at block 5: end of journal.
$ e2fsck -fy j.img | head -2
e2fsck 1.47.4 (6-Mar-2025)
j.img: recovering journal
$ debugfs -R 'bd 30000' j.img | head -1
0000  4a4a 4a4a 4a4a 4a4a 4a4a 4a4a 4a4a 4a4a  JJJJJJJJJJJJJJJJ

# copy 2: commit block (header c03b3998 00000002 00000001) zeroed
$ debugfs -R logdump t.img
Found expected sequence 1, type 1 (descriptor block) at block 1
No magic number at block 4: end of journal.
$ e2fsck -fy t.img > /dev/null; debugfs -R 'bd 30000' t.img | head -1
0000  0000 0000 0000 0000 0000 0000 0000 0000  ................
```
*Real output from e2fsprogs 1.47.4 on a 128 MiB image made with mke2fs -b 4096; two.blk is 8 KiB of the letter J (commands condensed).*

**Animation: The journal blocks from the experiment**
1. Block 0 is the journal superblock. Block 1 is the descriptor for transaction 1 with two tags (to 30000 and 30001); blocks 2 and 3 are the logged copies.
2. Block 4 is the commit block. Only now is transaction 1 complete: replay may copy blocks 2 and 3 home.
3. e2fsck finds the needs_recovery flag, replays, and blocks 30000 and 30001 now hold the J bytes. The journal is then marked empty.
4. Torn version: block 4 never made it. logdump stops at block 4 (no magic), replay skips transaction 1, and the home blocks stay zero: the old, consistent state.

Why revoke records? Suppose a block held a directory's metadata, was logged in transaction 10, and later the directory was deleted and the block reused for file data written directly to disk (data blocks are not journaled in ordered mode). If transaction 10 were replayed after a crash, it would overwrite the new file data with stale directory bytes. A revoke record in a later transaction tells replay to skip earlier copies of that block. The docs add a subtlety: logging the block again removes any earlier revoke for it.

> **tip:** ext4's journal is a file (inode 8), 1 GiB on the 1 TiB image from lesson 2. Commit frequency is set by `commit=` (default 5 s) and by fsync; `max_batch_time` and `min_batch_time` let ext4 wait briefly so concurrent synchronous writers share one commit, the same group-commit idea the fsync course built for a database log.

**Quiz:** In the torn experiment the descriptor and both logged blocks were in the journal, but the commit block was zeros. What did replay do, and why is that the right answer?
A. Replayed the two blocks, since their data was complete
B. Skipped the whole transaction: without a commit block it never committed, so the file system stays in its earlier consistent state
C. Replayed only the descriptor block
D. Refused to mount until the user chose

*Answer:* B. Skipped the whole transaction: without a commit block it never committed, so the file system stays in its earlier consistent state. The commit block is the single atomic marker. Everything before it might be partial, so replay treats a transaction without a valid commit as never having happened. The real output confirms it: block 30000 stayed zero.

**Quiz:** A block of directory metadata was journaled in transaction 10, then freed and reused as file data written in place. What prevents a crash replay from clobbering that file data?
A. The commit timer expires before reuse
B. Checksums on data blocks catch the overwrite
C. Freed blocks are never reused until the journal is empty
D. A revocation record in a later transaction tells replay to skip the older logged copy

*Answer:* D. A revocation record in a later transaction tells replay to skip the older logged copy. Revoke blocks list block numbers whose earlier journaled copies must not be replayed. Ordered mode does not journal data, so without revocation the stale metadata copy would win at replay.

## Lesson 7: Journal modes and fast commits: what each choice risks

Crash an ext4 machine right after it appended to a log file. Depending on one mount option, after reboot you may find the new bytes, a file of the right size full of old data from someone else's deleted file, or the old size. ext4 has three data modes, defined in the [ext4 admin guide](https://docs.kernel.org/admin-guide/ext4.html):

- `data=ordered` (default): only metadata is journaled, but data blocks are forced out before the metadata that points to them commits. This is OSTEP's ordered journaling.
- `data=writeback`: data ordering is not preserved; data may reach disk after the metadata commits. The guide warns this can expose stale data in recently written files after an unclean shutdown, a possible security problem.
- `data=journal`: data goes through the journal too. It disables delayed allocation and O_DIRECT, and the current guide marks it deprecated, with removal planned for January 2028.

**Animation: Appending one block: ordered versus writeback, crash in between**
1. ordered: the new data block is written to its home location first and waited on.
2. Then the transaction with the new extent and size commits. A crash before this point keeps the old size; after it, the file holds the new data. Never garbage.
3. writeback: the commit may come first. The inode now claims the block, but the block still holds whatever was there before, perhaps another user's deleted file.
4. A crash here leaves a file of the right size whose tail is stale data. Metadata is consistent, so no fsck error points it out.

**Fast commits** attack a different cost. A full jbd2 commit logs whole 4 KiB metadata blocks: the inode table block, bitmaps, extent blocks. For an fsync after a small append, that is several blocks to say little. With the `fast_commit` feature (set at mkfs time or later with `tune2fs -O fast_commit`, and used in data=ordered mode), ext4 instead writes the minimal delta into a fast commit area shared with the journal, as tag-length-value records: add a range to an inode, delete a range, create, link and unlink directory entries, and the inode itself. When the area fills, when a change cannot be expressed this way, or when the commit timer fires, ext4 does a traditional full commit, which invalidates the earlier fast commits.

The interesting rule is how replay stays safe if it crashes and runs twice. The docs' example: `rm A; mv B A`, where A was inode 10 and B inode 11. Logging the *operations* is not idempotent: replay it, crash after the rename, replay again, and the second `rm A` deletes the file that the rename created. Fast commits therefore log *outcomes*:

**Animation: Replaying outcomes twice gives the same result**
1. Before replay the disk still shows the old names: A is inode 10, B is inode 11.
2. First replay: unlink A, then link A to inode 11.
3. Unlink B. Then a crash interrupts replay before the inode record.
4. Second replay from the top: unlink A removes the name pointing at inode 11, and link puts it right back.
5. unlink B finds nothing and is skipped. The final inode record fixes inode 11's link count. Same end state as one clean replay.

> **key:** Pick the data mode by what a crash may leave: ordered never shows garbage, writeback can show stale blocks, journal writes data twice. Fast commits change only how cheaply an fsync is made durable, not what is guaranteed.

**Quiz:** Which mode can make a crash expose another user's deleted data inside a recently extended file?
A. data=ordered
B. data=journal
C. data=writeback
D. None of them; the journal prevents it

*Answer:* C. data=writeback. In writeback mode the extent and size can commit before the new data is written, so the file's new blocks still hold whatever they contained before, which may be freed blocks from someone else's file. The admin guide calls this out as a possible security exposure.

**Quiz:** Why do ext4 fast commits record "link A to inode 11" rather than "rename B to A"?
A. Replaying outcomes is idempotent, so a crash during replay followed by a second replay gives the same result
B. Records of outcomes are smaller
C. Rename cannot be journaled at all
D. The fast commit area only supports link records

*Answer:* A. Replaying outcomes is idempotent, so a crash during replay followed by a second replay gives the same result. Operations like rm and rename depend on the state they run in; repeating them after a partial replay can destroy data. Outcomes such as "name A points to inode 11" can be enforced any number of times with the same result.

## Lesson 8: Soft updates: crash consistency by ordering, not logging

Create a file in a directory. Two blocks change: an inode block (the new inode is initialized) and a directory block (a new entry points to it). If the directory block reaches disk first and power fails, the entry points to an uninitialized inode: a dangling pointer. If the inode reaches disk first, the worst case is an initialized inode no directory names, a leak. Old BSD file systems got the safe order by writing metadata synchronously, one write at a time. Journaling adds a log. **Soft updates**, proposed by Gregory Ganger and Yale Patt in 1994 and brought into the BSD Fast File System (FFS, McKusick and colleagues' 1984 design, whose cylinder groups are the ancestor of ext4's block groups) by Marshall Kirk McKusick and Ganger, does neither: it tracks which writes must precede which and enforces the order with delayed writes.

The [soft updates paper](https://www.usenix.org/legacy/publications/library/proceedings/usenix99/full_papers/mckusick/mckusick.pdf) (USENIX 1999) states three ordering rules:

1. Never point to a structure before it has been initialized (an inode must be initialized before a directory entry references it).
2. Never reuse a resource before nullifying all previous pointers to it (an inode's pointer to a block must be cleared before the block is reallocated).
3. Never reset the old pointer to a live resource before the new pointer has been set (on rename, do not remove the old name until the new name is written).

The file system keeps per-field dependency records in memory, so it knows that this directory entry must wait for that inode.

The hard part is that dependencies are per *field* but disks write whole *blocks*. One directory block can hold a new entry whose inode is not yet on disk and another entry that is safe. Soft updates solves cycles like this with **rollback**: when a block must be written, any updates in it that are not yet safe are temporarily undone in the copy sent to disk, the block is written, and the updates are redone in memory. The block will be written again later, once its dependencies are met.

**Animation: Rolling back an unsafe entry to write a block early**
1. In memory: file x is created (new inode 77, new entry "x" in the directory block). Dependency: the entry must wait for inode 77 to be on disk.
2. The directory block must be written now (another entry in it is safe and wanted). The copy sent to disk has entry x rolled back, so disk never sees a pointer to an uninitialized inode.
3. The inode block with initialized inode 77 is written. Rule 1 is now satisfied for entry x.
4. Later the directory block is written again, this time with entry x. A crash at any point leaves at worst an unreferenced inode, never a dangling entry. Simplified: one block of each kind.

What it buys, per the paper: because many operations are aggregated into delayed writes, disk writes drop by 40 to 70% in file-intensive environments such as program development and mail servers, with performance within a few percent of optimal. Because the only possible inconsistencies are unclaimed blocks or inodes, the system can come up immediately after a crash and reclaim leaks with a background check on the live file system. The paper also reports what was harder than expected: fsync and fsck needed rethinking, because the dependency chains reach into other files and directories.

> **warn:** Soft updates do not make data durable sooner; like delayed allocation, they make writes later and fewer while keeping metadata *consistent*. An application still needs fsync for durability.

**Predict:** Rule 3 says: on rename, do not remove the old name until the new name is on disk. What could a crash do if the file system wrote the old directory block (name removed) before the new directory block (name added)?

*Answer:* **Lose the file.** After the crash neither directory names the inode, so the file is unreachable: its blocks and inode are leaked, and its contents are gone from the user's point of view. With the rule, the worst case is that both names exist, and the link count is fixed up later.

**Quiz:** A soft-updates file system crashes. What kind of inconsistency can it be left with?
A. Directory entries pointing at uninitialized inodes
B. Only unclaimed blocks or inodes, which a background check can reclaim
C. Blocks claimed by two files
D. Any inconsistency; that is why fsck must run before mount

*Answer:* B. Only unclaimed blocks or inodes, which a background check can reclaim. The three rules ensure there are no dangling pointers and no doubly owned resources. What remains are leaks: resources marked in use that nothing points to, safe to reclaim while the file system is live.

**Quiz:** Why does soft updates need rollback at all?
A. To undo transactions that failed their checksum
B. Because the journal is full
C. To implement snapshots
D. Because disks write whole blocks while dependencies are tracked per field, so a block may contain both safe and unsafe updates

*Answer:* D. Because disks write whole blocks while dependencies are tracked per field, so a block may contain both safe and unsafe updates. If a block holding an unsafe directory entry had to wait, a cycle of dependencies between blocks could stall forever. Writing a copy with the unsafe updates undone breaks the cycle without ever exposing them.

## Lesson 9: Log-structured file systems: the whole disk is the log

Journaling writes metadata twice: once to the log, once home. In 1991 Mendel Rosenblum and John Ousterhout asked a sharper question: why have a home at all? Their argument in [The Design and Implementation of a Log-Structured File System](https://people.eecs.berkeley.edu/~brewer/cs262/LFS.pdf): memory caches were getting big enough to absorb most reads, so disk traffic would be dominated by writes, and small writes scattered over a disk spend almost all their time seeking. Unix FFS could use only 5 to 10% of a disk's bandwidth for writing new data on small-file workloads. So **Sprite LFS** writes everything, data, inodes, directories, sequentially into a log, and the log is the only structure on disk.

The pieces, from the paper:

- Writes are buffered in memory and flushed as large **segments** (512 KiB or 1 MiB in Sprite LFS), so the disk sees one long sequential write.
- Inodes move every time they are written, so an **inode map** records the current location of each inode. Its blocks are also written to the log; they are compact enough to cache in memory.
- A fixed **checkpoint region** locates the inode map blocks and the segment usage table and marks the last checkpoint.
- Crash recovery reads the latest checkpoint, then **rolls forward** through log written after it, instead of scanning the whole disk.

The cost is that overwriting or deleting leaves dead blocks behind in old segments. A **segment cleaner** reads segments, copies their live blocks to the head of the log, and frees the segments. SSDs face the same problem inside their flash translation layer (the firmware that maps logical blocks to flash pages), where it is called garbage collection.

**Animation: Appending, overwriting and cleaning in a tiny log**
1. Segment 1 filled in one sequential write: data blocks of files A to D, the inode that points at them, and the inode map block that locates the inode.
2. Files B and C are rewritten. New copies go to segment 2 with a new inode and inode map block; the old B1, C1, inode and imap blocks are now dead.
3. Segment 1 is now 2 of 6 blocks live: utilization u = 0.33. The cleaner reads it, copies A1 and D1 to the log head with a new inode and map block, so segment 2's inode and map block die too.
4. Segment 1 is clean and becomes free space for new writes. Simplified: real segments hold hundreds of blocks plus a summary block naming each block's owner.

How expensive is cleaning? The paper defines **write cost** as the total bytes moved to and from the disk per byte of new data, with seeks negligible because segments are large. To produce space for new data, the cleaner reads N whole segments, writes back the live fraction $u$ of them, and the remaining $N(1-u)$ segments' worth of space receives new data:

$$
\text{write cost} = \frac{N + N u + N(1-u)}{N(1-u)} = \frac{2}{1-u}
$$
*From the LFS paper, equation 1. If a cleaned segment has no live blocks (u = 0) it need not be read, and the cost is 1.*

**Animation: LFS write cost versus utilization of cleaned segments**
1. Write cost climbs steeply as cleaned segments get fuller: 2.5 at u = 0.2, 4 at 0.5, 10 at 0.8, 20 at 0.9.
2. The paper's reference lines: FFS at a write cost of 10 to 20 on small files, and an estimated improved FFS at 4. LFS beats FFS only if cleaned segments are below about 0.8 utilization, and the improved FFS only below 0.5.

The key word is *cleaned*: what matters is the utilization of the segments the cleaner picks, not of the whole disk. Rosenblum and Ousterhout found that a greedy cleaner (always pick the emptiest segment) did badly with realistic locality: cold segments, whose data rarely changes, sat just above the cleaning point for a long time and tied up free space. Their **cost-benefit** policy ranks segments by the ratio below, where age is the time since the youngest block in the segment was modified.

$$
\frac{\text{benefit}}{\text{cost}} = \frac{\text{free space generated} \times \text{age}}{\text{cost}} = \frac{(1-u)\,\text{age}}{1+u}
$$
*From the LFS paper. Cost is 1 to read the segment plus u to write back its live data.*

Free space in a cold segment is worth more, because it will stay free. Example: a hot segment with $u = 0.30$ and age 1 scores 0.538; a cold segment with $u = 0.75$ and age 40 scores 5.714, so the cold one is cleaned first despite holding more live data. The result is a bimodal distribution: most segments nearly full, a few nearly empty, cheap to clean.

> **key:** A log-structured design trades random writes for sequential ones plus cleaning. Its performance is set by how full the cleaned segments are, which is why free space and hot/cold separation matter more than raw disk speed.

**Quiz:** A log-structured file system cleans segments that are on average 80% live. Using the paper's model, what is its write cost?
A. 10
B. 1.25
C. 2.5
D. 1.8

*Answer:* A. 10. 2 / (1 - 0.8) = 10: for each byte of new data the disk moves ten bytes (read the segments, write back the 80% that is live, then write the new data into the 20% freed).

**Quiz:** Why does the cost-benefit cleaner sometimes pick a segment that is 75% live over one that is 30% live?
A. Fuller segments are faster to read
B. It always prefers the oldest segment on disk
C. The fuller segment is cold: its free space will stay free, while space freed in the hot segment would soon be needed again anyway
D. To keep segments in physical disk order

*Answer:* C. The fuller segment is cold: its free space will stay free, while space freed in the hot segment would soon be needed again anyway. Hot segments keep losing live blocks on their own, so cleaning them early wastes work; waiting makes them cheaper. Cold segments change slowly, so space reclaimed there is long-lived. The formula weights free space by age to capture that.

## Lesson 10: F2FS: a log-structured file system built for flash

Flash storage changed the argument for logs. An SSD already writes out of place and runs its own garbage collection (in its flash translation layer, mentioned in the previous lesson). Random writes from the file system make that internal cleaning worse; large sequential writes make it cheap. **F2FS**, the Flash-Friendly File System from Samsung (Changman Lee and colleagues, [FAST 2015](https://www.usenix.org/system/files/conference/fast15/fast15-paper-lee.pdf)), keeps LFS's append-only logging but fixes the problems that made LFS awkward, and aligns its units with the device.

**The wandering tree problem.** In LFS, updating one data block moves it, so the pointer block above it must be rewritten (moving it too), then that block's parent, and so on up to the inode and the inode map. F2FS breaks the chain with a **node address table** (NAT): node blocks (inodes, direct and indirect pointer blocks) refer to each other by node ID, and only the NAT maps a node ID to its current physical address. When a data block moves, F2FS rewrites the one direct node block that points to it and updates that node's NAT entry. The paper's example: appending 4 KB to a file between 8 MB and 4 GB makes LFS update two pointer blocks recursively, while F2FS updates only one direct node block.

**Animation: One data block moves: LFS pointer chain versus F2FS's NAT**
1. Left, LFS-style: each block holds the physical address of its child. Right, F2FS: pointers between node blocks are node IDs, resolved through the NAT; only the direct node holds data addresses.
2. The data block is rewritten at the log head. In LFS its direct block must change (new address), so it moves too...
3. ...which forces new copies of the indirect block, the inode and the inode map entry: the wandering tree.
4. In F2FS only the direct node is rewritten, and its NAT entry is updated. The indirect node still names the direct node by ID, so nothing above it changes.

**Multi-head logging.** LFS had one log; F2FS keeps six open by default, separating node from data blocks and each by temperature:

- hot node: direct node blocks of directories; warm node: direct node blocks of regular files; cold node: indirect node blocks.
- hot data: directory entry blocks; warm data: data written by users; cold data: blocks moved by cleaning, data marked cold by the user, and multimedia files recognized by extension.

Data with similar lifetimes lands in the same segments, so segments tend to become all-dead together, the bimodal distribution LFS wanted. Users can choose two or four logs instead.

Units match the device: a 2 MiB **segment**, **sections** of consecutive segments (the unit of cleaning), and **zones** of sections, with different active logs mapped to different zones.

**Adaptive logging.** When free space is plentiful, F2FS logs normally into clean segments. When fewer than k clean sections remain (k defaults to 5% of sections), it switches to **threaded logging**: it writes new blocks into the holes of existing dirty segments, which needs no cleaning at all at the price of more random writes. The paper reports that normal logging alone can lose over 90% of its performance under harsh, nearly full conditions.

**fsync without a checkpoint.** A database such as SQLite calls fsync constantly. A full F2FS checkpoint would be expensive, so fsync writes only the data blocks and their direct node blocks, marked with a special flag. After a crash, F2FS rolls back to the last checkpoint and then **rolls forward** through the flagged node blocks to recover fsynced data. Results reported in the paper: up to 3.1 times ext4 on iozone and 2 times on SQLite on a phone, and up to 2.5 times (SATA SSD) and 1.8 times (PCIe SSD) on a server.

> **tip:** An SSD's write amplification (extra flash writes per byte the host writes) depends on whether data that dies together was written together. F2FS's hot/cold logs and segment sizes are the file system doing that grouping before the drive has to.

**Quiz:** A file's data block is rewritten. Which blocks must F2FS write besides the new data block?
A. Every pointer block from the data block up to the inode, plus the inode map
B. The direct node block pointing at it, plus that node's NAT entry
C. Only the data block; F2FS never changes metadata on overwrite
D. The whole segment containing the old block

*Answer:* B. The direct node block pointing at it, plus that node's NAT entry. The direct node holds the data block's address, so it must be rewritten and moves; the NAT entry records the direct node's new address. Parents refer to the direct node by ID, which did not change.

**Quiz:** An F2FS volume is nearly full and has fewer clean sections than its threshold. How does it keep writing without long cleaning stalls?
A. It refuses writes until a background cleaner runs
B. It converts itself to update-in-place mode permanently
C. It asks the SSD to run TRIM
D. It switches to threaded logging, filling holes in dirty segments instead of needing clean ones

*Answer:* D. It switches to threaded logging, filling holes in dirty segments instead of needing clean ones. Threaded logging writes into invalidated space inside existing dirty segments. It needs no cleaning, at the cost of more random writes, and F2FS returns to normal logging when clean sections come back.

## Lesson 11: Copy-on-write file systems: never overwrite, then flip the root

Picture a file system as one tree: a root at a fixed place, pointing down through inodes and indirect blocks to every data block. Now forbid overwriting any block that the current tree uses. To change a data block you write a new copy elsewhere; its parent must then point to the new copy, so the parent is copied too, and so on up to the root. Finally you overwrite only the root pointer, in one atomic write. Before that write the disk holds the complete old tree; after it, the complete new tree. No journal, no fsck. This is **shadowing**, or **copy-on-write** (COW), and NetApp's WAFL, ZFS and btrfs are all built on it.

[WAFL](https://www.cs.princeton.edu/courses/archive/fall04/cos318/docs/netapp.pdf) (Write Anywhere File Layout; Dave Hitz, James Lau and Michael Malcolm's 1994 paper) shows the idea plainly. Metadata lives in files: an inode file, a block-map file for free space, an inode-map file. The only fixed-location block is the root inode, which describes the inode file. When a block is modified it is written to a new place and every ancestor is rewritten up to the root. Writing that many blocks per NFS request would be hopeless, so WAFL gathers hundreds of requests and writes them together, and frequently changed blocks such as indirect blocks are written once per batch. Every few seconds it writes a **consistency point**, a complete self-consistent image; after a crash it reverts to the latest one, rebooting in about a minute even with 20 GB or more of data, the paper reports. Requests acknowledged since that consistency point are not lost: WAFL logs them in non-volatile RAM and replays them at boot.

**Animation: Changing one data block in a copy-on-write tree**
1. The committed tree for transaction group 100. The root pointer (an uberblock in ZFS, the superblock in btrfs) is the only block ever overwritten.
2. Block D changes. Its new contents go to a free location as D'. Nothing the old tree uses has been touched.
3. D's parent must point at D', so a new indirect 2' is written, still sharing C. Then a new root' that shares the untouched indirect 1.
4. Flush the device cache, then write the root pointer for txg 101 and flush again. A crash before it lands leaves txg 100 intact; after it, txg 101 is complete.
5. Old root, indirect 2 and D are now unreferenced by the live tree and can be freed, unless a snapshot still points at them (next lesson).

ZFS's version, from the OpenZFS source: every block is described by a 128-byte **block pointer** (16 words of 8 bytes in [spa.h](https://github.com/openzfs/zfs/blob/master/include/sys/spa.h)) holding up to three device addresses, sizes, the **birth transaction group** and a 256-bit checksum of the block it points to. Changes are batched into **transaction groups** (txgs); `zfs_txg_timeout` makes ZFS write dirty data at least every 5 seconds. The root is the **uberblock**. Each device label holds an array of uberblocks, and at import ZFS picks the best one by txg. The commit order is spelled out in [vdev_label.c](https://github.com/openzfs/zfs/blob/master/module/zfs/vdev_label.c): flush the write cache of every disk written in this txg, so all its blocks are stable before any uberblock that references them; write the new uberblocks; flush again.

btrfs is the same shape built from B-trees: everything except the superblock lives in trees, and the superblock points at the tree of tree roots. Its primary superblock sits at 64 KiB with mirrors at 64 MiB and 256 GiB; the `barrier` mount option describes the commit as flush, write the superblock, flush again. Periodic commits default to every 30 seconds (`commit=`).

**Animation: Indirect blocks written per data block, one transaction group**
1. Simulated ZFS-like 4 TiB file: 128 KiB indirect blocks of 128-byte pointers (1024 per block), three indirect levels. One isolated 4 KiB change rewrites 3 indirect blocks: 3 metadata blocks per data block.
2. Batching many changes into one txg shares ancestors: 1,000 random writes need 1.6 indirect blocks each, 100,000 need under 1. Sequential writes share almost everything: 3 indirect blocks for 1,000 data blocks.

> **key:** Copy-on-write makes consistency free and cheap snapshots possible, but every change rewrites a path to the root. Batching changes into transaction groups is what makes that affordable, and random small writes are where it costs the most.

**Predict:** A ZFS pool loses power after the new txg's data and indirect blocks were written, but before any new uberblock landed. What does the pool look like after import?

*Answer:* **Exactly as of the previous txg.** The newest valid uberblock still points at the old tree, which was never overwritten. The blocks written for the lost txg are simply unreferenced free space. Recent synchronous writes are not lost, though: ZFS replays them from its intent log, covered in a later lesson.

**Quiz:** In a copy-on-write file system, which on-disk block is overwritten in place during a normal commit?
A. Every modified data block
B. The parent of each modified block
C. Only the root pointer (uberblock or superblock), written after everything it references is stable
D. Nothing; even the root is appended to a log

*Answer:* C. Only the root pointer (uberblock or superblock), written after everything it references is stable. All tree blocks go to new locations; the root pointer at a known place is the one in-place write, and it is ordered after a cache flush so it never points at blocks that are not yet stable. ZFS even rotates through an array of uberblock slots.

**Quiz:** A ZFS-like tree has three indirect levels. One isolated 4 KiB block changes in a transaction group. How many blocks are written, counting the data block?
A. 4
B. 1
C. 2
D. 3

*Answer:* A. 4. The new data block plus a new copy of each of its three indirect ancestors: 4 blocks (and, above the file, the dnode and object set path to the uberblock, left out of this simplified count).

## Lesson 12: Snapshots, clones and reflinks: who still needs this block?

In a copy-on-write tree a snapshot is almost free: keep the old root instead of discarding it. WAFL creates one by duplicating the root inode, and the paper notes that a new snapshot consumes no disk space except the snapshot inode itself. Compare that with copying all inodes: on a 10 GB file system with one inode per 4 KB, the paper computes 320 MB of I/O and space per snapshot. The hard part is not creating snapshots. It is deciding, when the live file system stops using a block, whether some snapshot still needs it.

**WAFL: one bit per snapshot.** Instead of a free bitmap, WAFL's block-map file has a 32-bit entry per 4 KB block: bit 0 means the active file system uses the block, bit 1 the first snapshot, and so on. A block is free only when every bit is clear. Creating a snapshot copies the active bit into that snapshot's bit for every block in use.

**Animation: One block-map entry over time (WAFL paper, Figure 5)**
1. t1: all bits clear, the block is free.
2. t2: allocated for the active file system (bit 0).
3. t3 and t4: snapshots 1 and 2 are created; each copies the active bit into its own bit.
4. t5: the block is deleted or rewritten elsewhere by the active file system. Bit 0 clears, but snapshots still hold it, so it cannot be reused.
5. t6: snapshot 3 is created, but the active bit is already clear, so bit 3 stays 0. t7: snapshot 1 is deleted.
6. t8: snapshot 2 is deleted. Every bit is clear and the block is free again.

**ZFS: birth times.** Every block pointer records the txg in which the block was born. When the live file system releases a block, OpenZFS's `dsl_dataset_block_kill()` in [dsl_dataset.c](https://github.com/openzfs/zfs/blob/master/module/zfs/dsl_dataset.c) compares that birth txg with the txg of the most recent snapshot. Born after the snapshot: no snapshot can reference it, so it is freed. Born at or before: the snapshot still needs it, so it goes on the dataset's **dead list**, to be examined when snapshots are destroyed. No per-block reference counts and no per-snapshot bits are needed for this decision.

```
# simplified birth-time rule from dsl_dataset_block_kill()
blocks = {}            # block id: birth txg
prev_snap_txg = 0
free, deadlist = [], []

def write(bid, txg): blocks[bid] = txg
def snapshot(txg):
    global prev_snap_txg; prev_snap_txg = txg
def kill(bid):
    birth = blocks.pop(bid)
    (free if birth > prev_snap_txg else deadlist).append((bid, birth))

write('A', 1); write('B', 1); write('C', 2)
snapshot(2)                      # snapshot at the end of txg 2
write('D', 3)
kill('B'); write('B2', 3)        # overwrite B (copy-on-write)
kill('D')                        # D was born after the snapshot
print('live     ', sorted(blocks.items()))
print('freed    ', free)
print('dead list', deadlist)

# output:
# live      [('A', 1), ('B2', 3), ('C', 2)]
# freed     [('D', 3)]
# dead list [('B', 1)]
```
*A runnable model of the rule (real output). The real code also handles clones, gang and dedup blocks and space accounting.*

**btrfs and XFS: reference counts.** btrfs keeps one extent tree that records byte ranges in use, a reference count per extent, and back references to each tree or file using it ([btrfs trees](https://btrfs.readthedocs.io/en/latest/dev/dev-btrees.html)). A snapshot is just another subvolume, a file system tree whose root initially shares everything. XFS, which overwrites in place, added sharing without becoming copy-on-write everywhere: a per-allocation-group **reference count B+tree** lists only shared blocks with a count of 2 or more. A write to a shared block allocates a new block and remaps the file; unsharing decrements the count and frees the block at zero (from the [XFS on-disk format book](https://mirrors.edge.kernel.org/pub/linux/utils/fs/xfs/docs/xfs_filesystem_structure.pdf)).

Those counts enable **reflinks**: `cp --reflink=always a b` makes `b` share all of `a`'s extents, so even a huge VM image copies almost at once, since only metadata is written, and the two files diverge block by block as either is written. btrfs, XFS and (through block cloning) OpenZFS support it. Reflinks only work within one file system, since the sharing is in its metadata. The btrfs docs also warn that defragmenting can break reflinks and snapshot sharing, multiplying space use.

> **warn:** A snapshot is not a backup. The btrfs docs say it bluntly: a snapshot and its original share the same blocks, so a bad sector, a cosmic ray or a stray dd damages both. Snapshots protect against deleting or overwriting files, not against losing the disk.

**Quiz:** Under ZFS's rule, the most recent snapshot was taken at the end of txg 500. A block born in txg 480 is overwritten in txg 530. What happens to the old block?
A. It is freed immediately
B. It goes on the dead list because the snapshot still references it
C. Its reference count drops from 2 to 1
D. It is copied into the snapshot

*Answer:* B. It goes on the dead list because the snapshot still references it. Birth 480 is not later than the snapshot's txg 500, so the snapshot may still use it. ZFS records it on the dead list; only when snapshots that could reference it are destroyed is it freed.

**Quiz:** A WAFL block-map entry reads 0b0110 (snapshots 1 and 2 set, active clear). Snapshot 2 is deleted. Can the block be reused?
A. Yes, the active bit is clear
B. Yes, once snapshot 3 is created
C. Only after a consistency point rewrites it
D. No, snapshot 1's bit is still set

*Answer:* D. No, snapshot 1's bit is still set. A block is free only when every bit in its entry is clear. After deleting snapshot 2 the entry is 0b0010: snapshot 1 still needs it.

**Quiz:** Why can't `cp --reflink` share blocks between two different file systems on the same machine?
A. Sharing is recorded in one file system's metadata (extent references or a refcount tree); another file system has no way to reference those blocks
B. Reflinks need both files to be in the same directory
C. The kernel forbids copying between mounts
D. Each file system uses a different block size, so extents cannot line up

*Answer:* A. Sharing is recorded in one file system's metadata (extent references or a refcount tree); another file system has no way to reference those blocks. A reflink is two files' extents pointing at the same physical blocks, with the file system counting references. Blocks of one file system mean nothing to another, so a cross-file-system copy must move the bytes.

## Lesson 13: End-to-end checksums: catching what the disk does not report

Disks report the errors they detect. The dangerous ones are those they do not: **silent data corruption**. Lakshmi Bairavasundaram and colleagues studied it in production NetApp systems with 1.53 million disk drives over 41 months ([FAST 2008](https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram.pdf)). They found more than 400,000 checksum mismatches. 3,088 of the 358,000 nearline disks (0.86%) and 767 of the 1.17 million enterprise disks (0.065%) developed at least one, and mismatches on a disk were not independent: they clustered in space and time.

The [OSTEP data integrity chapter](https://pages.cs.wisc.edu/~remzi/OSTEP/file-integrity.pdf) names the failure modes a checksum must face:

- **Bit corruption**: the block's contents are wrong.
- **Misdirected write**: the right data is written to the wrong address, corrupting another block and leaving the intended one stale.
- **Lost write**: the device reports success but never stores the data, so the old contents remain.

A checksum stored *inside* the block it protects catches the first kind. It cannot catch a lost write, because the old block is perfectly consistent with its own old checksum. The chapter's answer is ZFS's: store each block's checksum in its parent, the inode or indirect block that points to it. Then a lost data write is caught unless the parent's write was lost too.

```
import zlib

def write(disk, addr, data, fault):
    if fault == 'lost': return            # drive acks, stores nothing
    if fault == 'misdirected': addr += 1  # lands on the neighbour
    disk[addr] = data

def seal(data):                            # block carries its own CRC
    return data + zlib.crc32(data).to_bytes(4, 'little')

def run(scheme, fault):
    old, new = b'balance=100', b'balance=250'
    if scheme == 'self':
        disk = {7: seal(old), 8: seal(b'other')}
        write(disk, 7, seal(new), fault)
        raw = disk[7]
        data, ok = raw[:-4], zlib.crc32(raw[:-4]) == int.from_bytes(raw[-4:], 'little')
    else:                                  # parent pointer holds the CRC
        disk = {7: old, 8: b'other'}
        write(disk, 7, new, fault)
        parent_crc = zlib.crc32(new)       # lives in the new parent block
        data = disk[7]
        ok = zlib.crc32(data) == parent_crc
    return data.decode(), ok

for fault in ('none', 'lost', 'misdirected'):
    for scheme in ('self', 'parent'):
        data, ok = run(scheme, fault)
        print(f'{fault:12} {scheme:6} read {data!r:14} {"OK" if ok else "MISMATCH"}')
```
*A small model: a plain CRC stored with the block versus one stored in the parent pointer.*

```
none         self   read 'balance=250'  OK
none         parent read 'balance=250'  OK
lost         self   read 'balance=100'  OK
lost         parent read 'balance=100'  MISMATCH
misdirected  self   read 'balance=100'  OK
misdirected  parent read 'balance=100'  MISMATCH
```
*Real output. With the checksum in the block, a lost or misdirected write returns stale data that verifies as OK.*

**Animation: A checksum tree (Merkle tree): read, detect, repair**
1. Each block pointer carries the checksum of the block below; the uberblock's own checksum covers the root. Verifying from the top authenticates every block on the path.
2. The application reads D. ZFS reads mirror copy 1 and computes its checksum: mismatch. The drive returned no error, so without this check the bad data would reach the application.
3. ZFS reads copy 2, which matches the checksum in the parent, and returns it to the application.
4. Self-healing: the good data is written back over the bad copy. A scrub does the same for every block in the pool, finding latent damage before it is needed.

What real systems do:

- **ZFS** checksums all data and metadata by default; `checksum=on` currently means fletcher4 ([zfsprops](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)), with sha256 and others selectable. Bad blocks are repaired from mirror or RAID-Z redundancy, or from extra copies set with `copies=2` or `3`. `zpool scrub` reads and verifies everything.
- **btrfs** checksums data and metadata by default, crc32c unless chosen otherwise. Metadata blocks carry an inline checksum in the B-tree node header; data checksums are detached, stored in a checksum tree. `btrfs scrub` repairs from DUP, RAID1, RAID10 or RAID56 copies.
- **ext4** has had `metadata_csum` since 2012: crc32c over metadata, often mixed with the file system UUID and inode number (the extent block checksum covers UUID, inode number, generation and the block). File data is not checksummed.

> **warn:** RAID alone does not catch silent corruption. A mirror returns whichever copy it reads; parity is checked only during a scrub, and then, with single parity, the RAID layer cannot tell which disk is wrong. The FAST 2008 paper notes that basic RAID may be unable to detect these problems. Detection needs a checksum the file system verifies on every read.

**Quiz:** A drive acknowledges a write to block 7 but silently drops it. Block 7 has a crc32c of its own contents stored inside it. What happens on the next read?
A. The checksum mismatches and the error is reported
B. The drive returns an I/O error
C. The old data is returned and passes the check, because the old block matches its own old checksum
D. The file system detects it during the next journal commit

*Answer:* C. The old data is returned and passes the check, because the old block matches its own old checksum. A lost write leaves a self-consistent old block. Only a checksum stored elsewhere and written with the new data (in the parent pointer, as ZFS does) can notice that the block is not the version that should be there.

**Quiz:** A two-disk ZFS mirror reads a block whose first copy fails its checksum and whose second copy passes. What does ZFS do?
A. Returns an I/O error to the application
B. Returns the good copy and rewrites the bad copy from it
C. Returns the first copy, since the disk reported no error
D. Marks the pool read-only

*Answer:* B. Returns the good copy and rewrites the bad copy from it. The checksum in the parent pointer says which copy is right. ZFS serves the matching copy and repairs the other, the self-healing behaviour the OpenZFS checksum docs describe.

## Lesson 14: RAID-Z and the write hole: parity without read-modify-write

RAID-5 stripes data across disks with one parity block per stripe: the XOR of the stripe's data blocks, so any single lost block can be recomputed from the others. Updating a single 4 KiB block in a stripe means reading the old data and old parity, computing new parity, and writing both: the 4-to-1 write penalty the WAFL paper avoids by writing full stripes. Worse is the **write hole**: if power fails after the data is written but before the parity (or the reverse), the stripe's data and parity disagree, and nothing records which is right. A later disk failure then reconstructs garbage.

ZFS's **RAID-Z** sidesteps both, as the [RAIDZ docs](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/RAIDZ.html) describe. Stripe width is dynamic: every block is written as its own full stripe across as many disks as it needs, with its own parity, into free space. Because ZFS is copy-on-write, it never updates part of a live stripe, so there is no read-modify-write and no moment when a live stripe's data and parity disagree. raidz1, raidz2 and raidz3 tolerate one, two or three failed disks; for double and triple parity the code uses Reed-Solomon style coding over GF(2^8) (see the comment at the top of [vdev_raidz.c](https://github.com/openzfs/zfs/blob/master/module/zfs/vdev_raidz.c)).

Variable width has a space cost for small blocks. The allocation size comes from `vdev_raidz_psize_to_asize_width()` in vdev_raidz.c. With sector size $2^{\text{ashift}}$, $p$ parity disks and $n$ disks:

1. data sectors $s = \lceil \text{psize} / 2^{\text{ashift}} \rceil$
2. add $p$ parity sectors per row of $n - p$ data sectors: $s + p\lceil s/(n-p) \rceil$
3. round up to a multiple of $p + 1$, so no free gap too small to use is left behind.

**Animation: How blocks land on a 5-disk raidz1 with 4 KiB sectors**
1. A 4 KiB block: 1 data sector + 1 parity sector = 2 sectors, already a multiple of p + 1 = 2. It uses 8 KiB: 50% efficiency, the same as a mirror.
2. An 8 KiB block: 2 data + 1 parity = 3 sectors, rounded up to 4 with a skip sector. 16 KiB for 8 KiB of data: still 50%.
3. A 16 KiB block: 4 data + 1 parity = 5 sectors, a full row, rounded up to 6 with one skip sector (not drawn): 24 KiB for 16 KiB of data, 66.7%.
4. A 128 KiB record: 32 data sectors in rows of 4, plus 8 parity sectors = 40 sectors, 160 KiB: 80%. Two of its eight rows are drawn. Simplified: real layouts rotate parity and continue across rows.

**Animation: Space efficiency by block size (ashift 12)**
1. raidz1 on 5 disks, from the allocation formula: small blocks pay mirror-like overhead, large records approach (n - p) / n = 80%.
2. raidz1 on 3 disks: 128 KiB records take 192 KiB (66.7%), matching the example in the OpenZFS docs.
3. raidz2 on 8 disks: 4 KiB and 8 KiB blocks reach only 33.3% (each needs two parity sectors and padding to a multiple of 3); 128 KiB reaches 71.1%.

Performance follows the same geometry. A block that spans all data columns, the usual case with the default 128 KiB recordsize, costs one I/O on every data disk, so random-read IOPS of a RAID-Z group is roughly that of one disk however wide it is; the docs recommend mirrors when random-read IOPS is the binding constraint. Small records on a wide group touch only a few disks, so IOPS scales, at the poor space efficiency shown above. On the btrfs side, the [status page](https://btrfs.readthedocs.io/en/latest/Status.html) still lists RAID56 as unstable (as of 2026), while its RAID1 and RAID10 profiles are fine.

> **key:** RAID-Z avoids the write hole by never modifying a live stripe: each block is written whole, with its parity, into free space, and only then does the tree point at it. The price is padding and parity overhead for small blocks.

**Quiz:** A database on a 6-disk raidz2 uses 8 KiB records. Using the allocation formula (ashift 12), how much space does each 8 KiB record take?
A. 10 KiB
B. 12 KiB
C. 16 KiB
D. 24 KiB

*Answer:* D. 24 KiB. 2 data sectors + 2 parity (one row) = 4 sectors, rounded up to a multiple of p + 1 = 3 gives 6 sectors = 24 KiB, only 33% efficient. That is why small-record workloads on wide RAID-Z waste space.

**Quiz:** Why does RAID-Z not suffer the RAID-5 write hole?
A. It writes parity before data
B. It uses battery-backed caches
C. Every block is written as a new full stripe into free space and the tree is updated only after it is stable, so no live stripe is ever partially rewritten
D. It verifies parity on every read

*Answer:* C. Every block is written as a new full stripe into free space and the tree is updated only after it is stable, so no live stripe is ever partially rewritten. The write hole needs an in-place update of a live stripe interrupted midway. Copy-on-write plus variable-width stripes mean a half-written stripe belongs to a block nothing points to yet.

## Lesson 15: What copy-on-write costs: sync writes, recordsize and databases

A database commits a transaction and calls fsync on its log. On ext4 that means a journal commit. On ZFS, transaction groups are written at least every 5 seconds (sooner when dirty data piles up); nobody wants a commit to wait up to 5 seconds, or to force a whole txg with its path-to-root rewrites for every fsync. ZFS answers with a separate log for synchronous writes, and the rest of this lesson is the other costs that copy-on-write puts on databases.

**The ZFS Intent Log (ZIL).** From the comments in [zil.c](https://github.com/openzfs/zfs/blob/master/module/zfs/zil.c): every system call that changes a dataset creates an in-memory transaction record. Records are discarded when their txg commits, or written to the dataset's on-disk ZIL when an fsync, O_DSYNC or other synchronous requirement arrives. The ZIL is a chain of blocks, each pointing to the next, allocated from the pool or preferably from a separate log device (SLOG). After a crash, the ZIL is replayed when the dataset is first mounted. Small writes go into the log record itself; with the default `logbias=latency`, writes larger than `zfs_immediate_write_sz` (32 KiB) may be written to their final place with the log just pointing at them (only on pools without a log device), and `logbias=throughput` keeps written data off the log devices. btrfs has the same idea in its **tree log**, which the [btrfs man page](https://btrfs.readthedocs.io/en/latest/btrfs-man5.html) describes as a fsync optimization replayed after an unclean shutdown.

**Animation: fsync on ZFS: the ZIL answers now, the txg follows (simplified)**
1. write() of a 4 KiB log record changes the dataset in memory and creates an intent record for the current txg.
2. fsync() writes the record into a ZIL block (data included, since it is small) and flushes the device. fsync returns: the commit is durable without waiting for the txg.
3. At most 5 seconds later the txg syncs: the data is written into its real place in the tree, with indirect blocks up to a new uberblock.
4. Once the txg is on disk, its ZIL records are no longer needed. The small data was written twice (log, then home), which is why large sequential writers may prefer logbias=throughput.

**Record size.** ZFS stores a file in records of up to `recordsize` (default 128 KiB). Because a record is never modified in place, changing 8 KiB in the middle of a 128 KiB record means writing a whole new 128 KiB record, and reading the other 120 KiB first if it is not cached. In a simplified model without compression, that is 16 times the bytes for each 8 KiB database page. The OpenZFS [workload tuning guide](https://openzfs.github.io/openzfs-docs/Performance%20and%20Tuning/Workload%20Tuning.html) therefore suggests `recordsize=16K` for InnoDB data files, and for PostgreSQL `recordsize=32K` with `compression=lz4`, on separate datasets for data and logs.

**Animation: Bytes written to change one 8 KiB page (simplified, no compression)**
1. The default 128 KiB record turns each 8 KiB page update into a 128 KiB write: 16 times. Indirect blocks and the ZIL come on top.
2. Matching records to the page size removes the amplification, but small records compress worse and, on RAID-Z, waste space (previous lesson). The guide's advice is a compromise.

**What COW gives databases back.** The tuning guide says InnoDB's doublewrite buffer and PostgreSQL's `full_page_writes` exist to survive torn pages, half old and half new after a power cut, and that ZFS never commits a partial record, so both can be turned off on ZFS. It also gives the caveats: not if `recordsize` is below the database page size, and not if the configuration might be copied to a non-ZFS system, where turning them off risks corruption. (Torn pages and full-page writes are covered in *fsync, write-ahead logs and group commit*.)

**Fragmentation.** COW turns random overwrites into scattered new locations. The guide's example: files downloaded by BitTorrent in random order into a 16 KiB-record dataset were later read sequentially at about half the speed on 7200 RPM disks, fixed by rewriting them sequentially.

**Opting out.** btrfs can disable COW per file (`chattr +C`) or per mount (`nodatacow`). The man page lists the price: no data checksums, no compression, and possible partial writes if a write is interrupted.

> **warn:** Turning off a database's torn-page protection is safe only because of a property of one file system configuration. Keep that setting tied to the storage it was validated on; copied to ext4 or XFS, the same config can corrupt data on power loss. Since Linux 6.13, ext4 can do untorn writes (RWF_ATOMIC, direct I/O only, on devices with hardware atomic write support), but only if the database is built and configured to use them.

**Predict:** A PostgreSQL server on ZFS sees heavy fsync traffic from WAL commits and has a fast, power-loss-protected NVMe device available. Where should it go to help commit latency the most, and why?

*Answer:* **As a separate log device (SLOG) for the pool.** Commit latency is fsync latency, which on ZFS is the time to write and flush ZIL blocks. A dedicated low-latency log device takes those writes off the main disks. It does not speed up txg syncs or reads; the data still goes to the main pool when its txg commits.

**Quiz:** An application on ZFS calls fsync after a 4 KiB write. What must reach stable storage before fsync returns?
A. The write's intent log record in a ZIL block, followed by a device flush
B. The whole current transaction group, up to a new uberblock
C. Nothing, ZFS returns immediately and syncs within 5 seconds
D. Only the data block at its final location, without metadata

*Answer:* A. The write's intent log record in a ZIL block, followed by a device flush. Synchronous semantics are met by the ZIL: the record (with the small data) is written to the log chain and flushed. The txg, with the real tree update, follows later; after a crash the ZIL is replayed on mount.

**Quiz:** Why does the OpenZFS guide say PostgreSQL's full_page_writes can be turned off on ZFS, but warns against copying that setting elsewhere?
A. Because ZFS compresses pages
B. Because ZFS never commits a partially written record, so torn pages cannot occur there; on an in-place file system they can
C. Because ZFS keeps two copies of every page
D. Because PostgreSQL detects ZFS automatically

*Answer:* B. Because ZFS never commits a partially written record, so torn pages cannot occur there; on an in-place file system they can. full_page_writes protects against torn pages. Copy-on-write means a record is either the old version or the new one after a crash. ext4 or XFS overwrite in place, so a power cut can leave half an 8 KiB page new.

## Lesson 16: Putting it together: four answers to the same crash

Every design in this course answers one question: a file update touches several blocks, the disk writes them one at a time, and power can fail between any two. Take one operation, appending 4 KiB to a file and calling fsync, and replay it in each family:

- **Update in place with a journal** (ext4, XFS): data to its home block, metadata changes logged and committed, checkpointed home later.
- **Ordered writes** (BSD FFS with soft updates): no log; dependent writes reach the disk in a safe order, with rollback inside blocks.
- **Log-structured** (Sprite LFS, F2FS): append everything at the log head, update a map, clean old segments later.
- **Copy-on-write tree** (WAFL, ZFS, btrfs): write new blocks and a new path to the root, then flip the root; a side log (ZIL, btrfs log tree, WAFL's NVRAM) makes fsync fast.

**Animation: The design families and what each one pays**
1. One problem, a multi-block update with power failing in between, and three classic answers: log the intent first, order the writes, or never overwrite and append instead.
2. Journaling pays by writing metadata twice (data too in data=journal) and by a commit on every fsync. In return the layout stays put, so reads stay contiguous.
3. Soft updates pay in code complexity: per-field dependencies, rollback, and a harder fsync. In return no log and fewer writes.
4. Log-structured designs pay with cleaning, whose cost grows as 2/(1-u) with the live fraction of cleaned segments. In return small writes become sequential.
5. A fourth answer, copy-on-write trees, combines never-overwrite with a tree: consistency, checksums in parent pointers and snapshots come almost free. They pay with path-to-root rewrites, fragmentation under random overwrites, and a side log for fsync.

Some rules of thumb that fall out of the lessons:

- Need checksums on file data, snapshots and cheap clones on one box: a COW file system (ZFS or btrfs), knowing that btrfs RAID56 is still marked unstable and that ZFS RAID-Z wants records much larger than its sector size.
- Many small random overwrites in place, such as a database that already has its own WAL and checksums: ext4 or XFS avoid COW fragmentation; on ZFS, tune recordsize and add a log device.
- Flash-only devices with heavy small writes, such as phones: F2FS was designed for exactly that.
- Whatever the file system, durability is still the application's job: fsync the file, rename, fsync the directory.

> **key:** There is no free crash consistency. Each design moves the cost: into a second write (journal), into ordering logic (soft updates), into cleaning (log-structured) or into path rewrites and fragmentation (copy-on-write). Knowing where the cost went tells you which workloads will feel it.

**Quiz:** A team stores VM images that are cloned many times and wants corruption in file data detected and repaired automatically from a mirror. Which choice fits best?
A. ext4 with metadata_csum
B. XFS with reflinks
C. F2FS with six logs
D. ZFS or btrfs on a mirror

*Answer:* D. ZFS or btrfs on a mirror. Only the COW file systems here checksum file data and repair from redundancy; both also clone cheaply (snapshots and reflinks or block cloning). ext4 checksums metadata only; XFS has reflinks but no data checksums.

**Quiz:** A log-structured file system and a copy-on-write file system both never overwrite live blocks. What is the main structural difference in how they find a file's current blocks?
A. LFS locates moving inodes through an inode map (F2FS through its NAT), while a COW tree rewrites the path of parent pointers up to a root it flips atomically
B. COW file systems have no metadata
C. LFS overwrites the inode in place
D. There is no difference

*Answer:* A. LFS locates moving inodes through an inode map (F2FS through its NAT), while a COW tree rewrites the path of parent pointers up to a root it flips atomically. LFS adds a level of indirection (inode map, or NAT for nodes) so that moving a block need not move all its ancestors. A COW tree instead rewrites every ancestor up to the root, then updates the root pointer, which also makes snapshots trivial.

**Quiz:** Your service writes config files with write(), close() and rename(), with no fsync, and has run fine for years on ext4. Moving to another file system, what should you change?
A. Nothing: rename() is always durable
B. Switch to data=writeback for speed
C. Add fsync on the temporary file before the rename, and on the directory after it, as the portable protocol requires
D. Mount with nobarrier

*Answer:* C. Add fsync on the temporary file before the rename, and on the directory after it, as the portable protocol requires. On ext4, auto_da_alloc quietly covers this exact pattern. Other file systems are not required to; the protocol from *fsync, write-ahead logs and group commit* is what makes the update crash safe everywhere.

## Sources

- [Linux kernel: Overview of the Virtual File System](https://docs.kernel.org/filesystems/vfs.html)
- [Linux kernel: Pathname lookup (Neil Brown)](https://docs.kernel.org/filesystems/path-lookup.html)
- [Linux kernel: ext4 block groups](https://docs.kernel.org/filesystems/ext4/blockgroup.html)
- [Linux kernel: ext4 extent tree (i_block)](https://docs.kernel.org/filesystems/ext4/ifork.html)
- [Linux kernel: ext4 directory entries and htree](https://docs.kernel.org/filesystems/ext4/directory.html)
- [Linux kernel: ext4 block and inode allocation policy](https://docs.kernel.org/filesystems/ext4/allocators.html)
- [Linux kernel: ext4 journal (jbd2) on-disk format and fast commits](https://docs.kernel.org/filesystems/ext4/journal.html)
- [Linux kernel: ext4 admin guide (data modes, commit, auto_da_alloc)](https://docs.kernel.org/admin-guide/ext4.html)
- [Linux kernel: The Linux Journalling API](https://docs.kernel.org/filesystems/journalling.html)
- [Mathur et al., The new ext4 filesystem (OLS 2007)](https://www.kernel.org/doc/ols/2007/ols2007v2-pages-21-34.pdf)
- [McKusick and Ganger, Soft Updates (USENIX 1999)](https://www.usenix.org/legacy/publications/library/proceedings/usenix99/full_papers/mckusick/mckusick.pdf)
- [Rosenblum and Ousterhout, The Design and Implementation of a Log-Structured File System](https://people.eecs.berkeley.edu/~brewer/cs262/LFS.pdf)
- [Lee et al., F2FS: A New File System for Flash Storage (FAST 2015)](https://www.usenix.org/system/files/conference/fast15/fast15-paper-lee.pdf)
- [Hitz, Lau and Malcolm, File System Design for an NFS File Server Appliance (WAFL, 1994)](https://www.cs.princeton.edu/courses/archive/fall04/cos318/docs/netapp.pdf)
- [OpenZFS source: include/sys/spa.h (block pointer layout)](https://github.com/openzfs/zfs/blob/master/include/sys/spa.h)
- [OpenZFS source: vdev_label.c (uberblock commit order)](https://github.com/openzfs/zfs/blob/master/module/zfs/vdev_label.c)
- [OpenZFS source: dsl_dataset.c (birth-time freeing rule)](https://github.com/openzfs/zfs/blob/master/module/zfs/dsl_dataset.c)
- [OpenZFS source: vdev_raidz.c (RAID-Z allocation)](https://github.com/openzfs/zfs/blob/master/module/zfs/vdev_raidz.c)
- [OpenZFS docs: zfsprops(7)](https://openzfs.github.io/openzfs-docs/man/master/7/zfsprops.7.html)
- [OpenZFS docs: RAIDZ](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/RAIDZ.html)
- [OpenZFS docs: Workload Tuning](https://openzfs.github.io/openzfs-docs/Performance%20and%20Tuning/Workload%20Tuning.html)
- [btrfs docs: B-trees](https://btrfs.readthedocs.io/en/latest/dev/dev-btrees.html)
- [XFS Algorithms and Data Structures (on-disk format book)](https://mirrors.edge.kernel.org/pub/linux/utils/fs/xfs/docs/xfs_filesystem_structure.pdf)
- [Bairavasundaram et al., An Analysis of Data Corruption in the Storage Stack (FAST 2008)](https://www.usenix.org/legacy/event/fast08/tech/full_papers/bairavasundaram/bairavasundaram.pdf)
