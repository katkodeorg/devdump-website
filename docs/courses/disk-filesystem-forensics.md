# Disk, file system and mobile forensics

Read disk images like an examiner: partitions, FAT, NTFS, ext4 and APFS internals, deleted files and carving, Windows user artefacts, phone extraction, anti-forensics, tool trust and expert reports.

Security · Advanced · 17 lessons · about 210 minutes · https://devdump.katkode.com/courses/disk-filesystem-forensics

Why it matters: GCFE/GCFA, CHFI and DFIR postings; CyBOK Forensics KA; 'carving', 'APFS' and 'mobile forensics' have 0 hits in the existing 38.

Prerequisites: [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Parse an MBR, a FAT directory, an NTFS MFT record and an ext4 inode from raw bytes and explain each field
- Explain what deletion changes on FAT, NTFS, ext4 and APFS, and recover files from metadata, snapshots or carving
- Detect timestomping by comparing SI and FN times and corroborating with the USN journal
- Tie a document to a USB drive using USBSTOR, setupapi, LNK files and volume serial numbers
- Choose a mobile extraction level and explain how BFU, AFU and file-based encryption limit it
- Decide when to acquire live, and recognise encrypted volumes by their signatures
- Name the traces each anti-forensics action leaves and write a detection for recovery-data destruction
- Validate tools and write an expert report that meets Daubert, FRE 702 and the ACPO principles

## Lesson 1: What storage remembers: the BTK floppy disk (2005)

The course *incident-response-forensics* taught you to acquire a disk image, hash it and keep custody. This course is about what you do next: reading the image. **Disk and file system forensics** means recovering and interpreting what storage holds, including what its owner thinks is gone. **Mobile forensics** applies the same ideas to phones, where encryption changes the rules.

A tiny example first. You delete a file called `notes.doc`. Your computer does not scrub its bytes; it marks the space as free and forgets the name. Until something new is written over that space, the old bytes, and often the old name, are still on the disk. That single fact caught a serial killer.

**The case.** A serial killer in Wichita, Kansas, who used the name BTK, had been sending messages to police. Before mailing a disk, the killer asked police whether a floppy disk could be traced: "Can I communicate with Floppy and not be traced to a computer. Be honest." ([Oxygen](https://www.oxygen.com/snapped/crime-time/floppy-disk-exposed-dennis-rader-btk-killer)).

A lilac floppy disk arrived at a Wichita TV station in a mailing on 16 February 2005 ([Deseret News](https://www.deseret.com/2005/3/2/19879898/disk-may-have-led-to-btk-arrest/)). Its visible file held instructions for detectives. Randy Stone, a Wichita police officer skilled with computers, examined it: forensic software recovered **deleted** files and hidden data showing that the disk had been used on a computer at Christ Lutheran Church by a user named "Dennis". The church's website listed Dennis Rader as president of the congregation, and police arrested Rader on 25 February 2005 ([Oxygen](https://www.oxygen.com/snapped/crime-time/floppy-disk-exposed-dennis-rader-btk-killer)).

The church's pastor later said Rader had brought a floppy disk to the church in January, saying it held a council meeting agenda that needed printing ([Lawrence Journal-World](https://www2.ljworld.com/news/2005/mar/04/computer_disk_dna/)).

**Animation: Where the BTK evidence sat, layer by layer**
1. Every investigation reads storage in layers. The disk is just numbered blocks; meaning appears only as you climb.
2. The visible layer: the file system listed the file BTK meant to send. A naive look stops here.
3. Deletion freed the earlier files' directory entries and space, but their bytes stayed in blocks on the disk. Forensic software recovered them.
4. The recovered data recorded where and by whom the disk had been used: a computer at Christ Lutheran Church, user "Dennis". A name and a place, from files the sender believed were gone.

**Predict:** The disk's directory listed only the message file. Before reading on: where could a second, deleted document have come from, given that Rader had used this disk on another computer?

*Answer:* The disk had been used before. Rader had brought a floppy to the church in January to print a council agenda, and data deleted from the disk pointed to a church computer and a user "Dennis". Deleting freed the space but did not erase the bytes, and nothing later overwrote them. The disk carried its own history.

Note what the evidence did **not** do: it named an account ("Dennis") and a place, not a person at a keyboard. Reporting at the time says DNA, obtained from a tissue sample in the medical records of Rader's daughter, then linked Rader to the killings ([Lawrence Journal-World](https://www2.ljworld.com/news/2005/mar/04/computer_disk_dna/)).

**The method behind every lesson.** NIST SP 800-86 (a 2006 guide from the US National Institute of Standards and Technology on forensics in incident response) splits the work into four phases:

1. **Collection**: identifying, labelling, recording and acquiring data while preserving its integrity. You did this in the prereq.
2. **Examination**: processing the collected data with automated and manual methods and extracting what matters. Most of this course: file systems, deleted files, Windows artefacts, phones.
3. **Analysis**: deriving useful information from the examination results, with legally justifiable methods, to answer the questions that started the work.
4. **Reporting**: presenting results, including how tools were chosen and what other explanations were considered. The last lessons.

The course goes down the stack first (disks, partitions, FAT, NTFS, ext4, APFS, carving), then up into Windows user activity, then phones, then the people problems: encryption at arrest, anti-forensics, tool trust and court.

> **key:** Deleting a file usually removes the *pointer* to the data, not the data. Recovery works until the space is reused. Everything in the first half of this course is a variation on that sentence.

**Quiz:** Why could examiners read a document that had been deleted from the BTK floppy?
A. Floppy disks keep a hidden backup copy of every file
B. Forensic software can reverse any overwrite by reading residual magnetism
C. Deletion marked the space as free but left the file's bytes in place, and nothing had overwritten them yet
D. The deleted file was still listed as live in the directory

*Answer:* C. Deletion marked the space as free but left the file's bytes in place, and nothing had overwritten them yet. Deletion freed the entry and the space; the content stayed until reused. There is no hidden backup on a floppy, and overwritten data is not recoverable with standard tools. The directory listed only the message file, so the earlier files were not live.

**Quiz:** An examiner has recovered the deleted files and now asks: does data showing use by "Dennis" on a church computer identify the sender, and how strongly? Which NIST SP 800-86 phase is this?
A. Analysis
B. Collection
C. Examination
D. Reporting

*Answer:* A. Analysis. Recovering the files and their metadata was examination. Weighing what the facts mean for the question being asked is analysis. Reporting comes after, when the conclusion and its limits are written down.

## Lesson 2: From sectors to partitions to image files

Storage hardware presents a **block device**: a long row of fixed-size blocks, usually 512 or 4096 bytes each, that can be read or written by number. The block device has no idea what a file is ([CyBOK Forensics](https://www.cybok.org/media/downloads/Forensics_v1.0.1.pdf), the forensics knowledge area of the UK-funded Cyber Security Body of Knowledge). A **sector** is the old name for a magnetic disk's transfer unit; **LBA** (logical block addressing) simply numbers blocks from 0. Imaging, which you learned in the prereq, copies this row of blocks, so everything else must be found inside it.

Tiny example: a 9 MiB lab disk we built for this course (`disk.img`, made in our scratch folder with a script) holds 18,432 sectors of 512 bytes. Sector 0 is special.

**MBR** (master boot record, the first sector of a disk) holds a partition table. Per the UEFI specification ([UEFI 2.10, chapter 5](https://uefi.org/specs/UEFI/2.10/05_GUID_Partition_Table_Format.html)): four 16-byte partition records start at byte 446, and bytes 510 and 511 hold the signature 0x55 0xAA. In each record, byte 4 is the partition type, bytes 8 to 11 the starting LBA and bytes 12 to 15 the size in sectors, both little-endian (least significant byte first).

**GPT** (GUID Partition Table; a GUID is a globally unique identifier) is the modern scheme. Its header sits at LBA 1 and starts with the ASCII string `EFI PART`. LBA 0 then holds a *protective MBR* with a single record of type 0xEE covering the whole disk, so old tools see the disk as full rather than empty.

**Animation: Reading one MBR partition record (lab disk, bytes 446 to 461)**
1. The 16 raw bytes of the first partition record, exactly as they sit on our lab disk.
2. Byte 4 is the partition type. We set 0x06 when building the image; the boot sector inside will tell us the real file system.
3. Bytes 8 to 11, little-endian: 00 08 00 00 reads as 0x00000800 = 2048. The partition starts at sector 2048, byte 2048 x 512 = 1,048,576.
4. Bytes 12 to 15: 00 40 00 00 is 0x4000 = 16,384 sectors, which is 8 MiB. Sectors 1 to 2047 belong to no partition: check them too.

```
import struct, sys
with open(sys.argv[1], 'rb') as f:
    lba0 = f.read(512)                        # sector 0 = the MBR
print('signature ok' if lba0[510:512] == b'\x55\xaa' else 'no MBR signature')
for i in range(4):                            # four 16-byte partition records
    rec = lba0[446 + 16*i : 446 + 16*(i+1)]
    ptype = rec[4]
    start, count = struct.unpack_from('<II', rec, 8)
    if ptype == 0:
        continue                              # empty slot
    print(f'partition {i}: type 0x{ptype:02x}, start LBA {start} '
          f'(byte {start*512}), {count} sectors = {count*512 // 2**20} MiB')
    if ptype == 0xEE:
        print('  protective MBR: read the GPT header at LBA 1 ("EFI PART")')
```
*mbr.py: list the partitions in an MBR. Read-only; run it on an image, never on a live evidence drive.*

```
$ python mbr.py disk.img
signature ok
partition 0: type 0x06, start LBA 2048 (byte 1048576), 16384 sectors = 8 MiB
```
*Real output on our lab disk.*

**Image formats.** A *raw* image (often made with `dd`) is the block row byte for byte, nothing more. The **E01** format, properly EWF (Expert Witness Compression Format, originally specified by ASR Data and used by EnCase and FTK), wraps the same data with extras ([libewf format notes](https://github.com/libyal/libewf/blob/main/documentation/Expert%20Witness%20Compression%20Format%20%28EWF%29.asciidoc)):

- the image can be split across *segment files* (`.E01`, `.E02` and so on);
- data is stored in chunks (by default 64 sectors of 512 bytes), optionally compressed;
- header sections record case details such as case number and examiner name;
- a hash section stores the MD5 of the acquired media.

Tools such as The Sleuth Kit and Autopsy read both raw and E01 images, so the choice is about storage size and built-in metadata, not about what can be examined.

> **warn:** Do not stop at the partitions. NIST SP 800-86 counts *free space* (areas not allocated to any partition, including whole deleted volumes) as a place where data may remain. Our lab disk already has 2,047 sectors before the first partition that no file system owns.

**Quiz:** A partition record says the partition starts at LBA 2048 and the disk uses 512-byte sectors. At what byte offset in the image does the partition's boot sector begin?
A. 2,048
B. 524,288
C. 2,097,152
D. 1,048,576

*Answer:* D. 1,048,576. Byte offset = LBA x sector size = 2048 x 512 = 1,048,576. 2,048 forgets the multiplication, 524,288 uses 256-byte sectors, and 2,097,152 uses 1024-byte sectors.

**Quiz:** An MBR shows exactly one partition, type 0xEE, covering the whole disk. What should your tool do next?
A. Report a single unformatted partition
B. Read the GPT header at LBA 1 and its partition entries; the MBR is only a protective placeholder
C. Treat the disk as wiped, since 0xEE marks erased space
D. Search for 0x55 0xAA signatures to find hidden MBRs

*Answer:* B. Read the GPT header at LBA 1 and its partition entries; the MBR is only a protective placeholder. Type 0xEE is the GPT protective MBR. The real partition table is the GPT starting at LBA 1 (signature EFI PART). It does not mean unformatted or wiped.

## Lesson 3: What deleting a file really does: a FAT walk-through

Every file system solves the same four problems: **names** (which file is called what, in which folder), **metadata** (size, times, attributes), **allocation** (which blocks are in use) and **content**. Deletion changes some of these and not others, and the difference is where evidence lives.

FAT is the simplest real example. It is named after its **File Allocation Table**: an array with one entry per *cluster* (the allocation unit, a fixed group of sectors). Each entry holds the number of the file's next cluster, so a file is a chain. Microsoft's on-disk description ([FAT: General Overview of On-Disk Format](https://www.cs.miami.edu/home/burt/learning/Csc521.071/docs/FatFormat.pdf)) defines: a free cluster has entry value 0; on FAT16 a value of 0xFFF8 or more marks the end of a chain.

A FAT **directory entry** is 32 bytes. The ones we need: bytes 0 to 10 hold the 8.3 name (eight characters, then a three-character extension), byte 11 the attributes, bytes 26 and 27 the first cluster and bytes 28 to 31 the size. The specification says that if the first byte of the name is 0xE5, *the directory entry is free*; 0x00 means free and no more entries follow.

So a FAT driver typically deletes a file by writing 0xE5 over the name's first byte and setting the file's chain entries to 0. The size, the first cluster and the content clusters are left as they were.

Our lab: we made an 8 MiB FAT16 volume (a 16-bit FAT) with the open-source pyfatfs library, wrote `NOTES.TXT` and `PHOTO.JPG` (a 1,174-byte JPEG we generated), then deleted `PHOTO.JPG` exactly as the specification describes.

**Animation: Deleting PHOTO.JPG on our FAT16 lab volume**
1. Before: the directory entry spells PHOTO JPG, starts at cluster 3 and is 0x496 = 1,174 bytes. FAT[3] points to cluster 4; FAT[4] = FFFF ends the chain.
2. Delete: the first name byte becomes E5 (entry free) and FAT[3] and FAT[4] become 0000 (clusters free). Nothing else in the entry changes.
3. What survives: start cluster 3 and size 1,174 are intact. Read 1,174 bytes from cluster 3 onward and you have the file, if the clusters were contiguous and not reused.

```
import struct, hashlib, sys
disk = open(sys.argv[1], 'rb').read()
ptype, lba, nsec = struct.unpack_from('<4xB3xII', disk, 446)   # first MBR record
print(f'MBR: type 0x{ptype:02x}, starts at LBA {lba}, {nsec} sectors')
v = disk[lba*512:]                                             # the FAT volume
bps, spc, rsv, nfats, nroot = struct.unpack_from('<HBHBH', v, 11)
spf = struct.unpack_from('<H', v, 22)[0]
serial = struct.unpack_from('<I', v, 39)[0]                     # BS_VolID
print(f'FAT16: {bps*spc}-byte clusters, volume serial {serial>>16:04X}-{serial&0xFFFF:04X}')
fat, root = rsv*bps, (rsv + nfats*spf)*bps
data = root + nroot*32
for i in range(0, nroot*32, 32):
    e = v[root+i:root+i+32]
    if e[0] == 0x00: break                  # no more entries
    if e[11] & 0x08: continue               # volume label or long-name piece
    name = (e[0:8].rstrip() + b'.' + e[8:11]).decode('latin-1')
    clus, size = struct.unpack_from('<HI', e, 26)
    nxt = struct.unpack_from('<H', v, fat + 2*clus)[0]
    state = 'DELETED' if e[0] == 0xE5 else 'live   '
    if e[0] == 0xE5: name = '?' + name[1:]   # first letter is gone
    print(f'{state} {name:12} cluster {clus}  {size:5} bytes  FAT[{clus}]=0x{nxt:04X}')
    if e[0] == 0xE5:                        # data may still be there
        off = data + (clus-2)*bps*spc
        blob = v[off:off+size]
        print(f'        first bytes {blob[:4].hex()}  sha256 {hashlib.sha256(blob).hexdigest()[:16]}')
```
*fat_list.py: walk the root directory of the first partition, including deleted entries, and recover deleted content by first cluster and size.*

```
$ python fat_list.py disk.img
MBR: type 0x06, starts at LBA 2048, 16384 sectors
FAT16: 1024-byte clusters, volume serial 1234-ABCD
live    NOTES.TXT    cluster 2     25 bytes  FAT[2]=0xFFFF
DELETED ?HOTO.JPG    cluster 3   1174 bytes  FAT[3]=0x0000
        first bytes ffd8ffe0  sha256 fb067d78afd6c66a
$ shasum -a 256 photo.jpg | cut -c1-16   # the original we wrote
fb067d78afd6c66a
```
*Real output. The recovered bytes hash to the same SHA-256 as the original JPEG, so the recovery is exact. The first letter of the name is gone: 0xE5 overwrote it.*

**Why this works, and when it fails.**

- The recovery assumed the file's clusters were *contiguous* (3, then 4). The chain that would tell us otherwise was zeroed. A fragmented file recovered this way is right for the first fragment and garbage after it.
- If a new file has since been allocated cluster 3, you recover the new file's bytes under the old name.
- **Slack space** is the unused tail of the last cluster. NIST SP 800-86's example: with 32 KB clusters a 7 KB file leaves 25 KB of slack, which may hold remnants of older files. In our image `NOTES.TXT` is 25 bytes in a 1,024-byte cluster, leaving 999 bytes of slack.

The volume serial number printed above (1234-ABCD, from the boot sector field `BS_VolID`) matters later: Windows records it when files on this volume are opened.

> **tip:** Floppy disks use FAT: Microsoft has described it as the only file system Windows supports on floppies ([FAT32 File System](https://learn.microsoft.com/en-us/previous-versions/aa364047%28v=vs.85%29)). So the BTK disk was almost certainly FAT-formatted, and its deleted files survived for the reason shown above: nothing had reused their space yet.

**Quiz:** A deleted FAT file's entry says first cluster 3, size 5,000 bytes, 1,024-byte clusters. Unknown to you, the file was stored in clusters 3, 4, 9, 10 and 11. You recover 5,000 bytes from cluster 3 onward. What do you get?
A. The exact file, because FAT keeps a backup chain
B. The first 2,048 bytes correct, then whatever sits in clusters 5 to 7
C. Nothing, because a deleted entry has no first cluster
D. The exact file, because FAT never fragments files

*Answer:* B. The first 2,048 bytes correct, then whatever sits in clusters 5 to 7. Clusters 3 and 4 are right (2,048 bytes). Deletion zeroed the chain, so the jump to 9 is lost and you read clusters 5, 6, 7 instead. The entry keeps the first cluster; there is no backup chain; and FAT files can fragment.

**Quiz:** After deletion, which piece of the PHOTO.JPG directory entry is gone for good?
A. The first character of its name
B. Its size
C. Its first cluster number
D. Its extension

*Answer:* A. The first character of its name. Deletion overwrote only the name's first byte with 0xE5. Size, first cluster and extension remain, which is why tools show deleted names as ?HOTO.JPG or _HOTO.JPG.

## Lesson 4: NTFS and the master file table, record by record

NTFS is the primary file system of Windows versions based on Windows NT. Its centre is the **MFT** (master file table). Per Microsoft ([Master File Table](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)), every file, including the MFT itself, has at least one MFT entry; everything about a file is stored in entries or in space they describe; and a deleted file's entry is *marked as free and may be reused*.

Concretely, each MFT entry is a 1,024-byte record on typical volumes (the boot sector states the size) starting with the ASCII signature `FILE`. The first records are the file system's own metadata files ([libfsntfs notes](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20%28NTFS%29.asciidoc)): 0 `$MFT`, 1 `$MFTMirr` (a backup of the first four entries), 2 `$LogFile` (metadata transaction journal), 5 the root directory, 6 `$Bitmap` (which clusters are allocated), 11 `$Extend` (a folder of newer metadata files, including the change journal of lesson 6).

Inside a record ([FILE_RECORD_SEGMENT_HEADER](https://learn.microsoft.com/en-us/windows/win32/devnotes/file-record-segment-header)):

- **Fixups.** Before writing, NTFS saves the last two bytes of each 512-byte stride in an *update sequence array* and overwrites them with a sequence number. If a stride does not end with that number on read, the write was torn. Parsers restore the saved bytes first.
- **Flags.** 0x0001 means in use; 0x0002 means it has a file name index (a directory).
- **Sequence number.** Incremented each time the record is freed. A *file reference* is the 48-bit record number plus this 16-bit sequence, so a stale reference to a reused record can be spotted.
- **Attributes** follow, each with a type code ([ATTRIBUTE_RECORD_HEADER](https://learn.microsoft.com/en-us/windows/win32/devnotes/attribute-record-header)): 0x10 `$STANDARD_INFORMATION`, 0x30 `$FILE_NAME`, 0x80 `$DATA`, 0x90 and 0xA0 for directory indexes. A list ends with 0xFFFFFFFF. *Resident* attributes keep their value inside the record; *non-resident* ones store a list of runs (cluster ranges) elsewhere.

**Animation: Walking MFT record 41 (File.txt) in a public test image**
1. Record 41 begins with FILE. The header says: fixup array at byte 48 with 3 entries, sequence number 1, first attribute at byte 56, flags 1 (in use).
2. Fixups: the last 2 bytes of each 512-byte half read 0x0008, the update sequence number. The real values (here 0000) are copied back from the array before parsing.
3. Attribute 1 at byte 56: type 0x10, `$STANDARD_INFORMATION`, 96 bytes, resident. Its first four 8-byte values are the SI timestamps.
4. Attribute 2 at byte 152: type 0x30, `$FILE_NAME`: parent folder reference, four more timestamps, the name File.txt.
5. Then 0x40 (`$OBJECT_ID`, an identifier used for link tracking) and 0x80 (`$DATA`). This data attribute is resident: the file's text lives inside the record itself.
6. 0xFFFFFFFF at byte 344 ends the list. Everything about File.txt fit in 344 bytes of one record.

```
import struct, sys
from datetime import datetime, timedelta, timezone
img = open(sys.argv[1], 'rb').read()
bps, spc = struct.unpack_from('<HB', img, 11)            # NTFS boot sector
mft = struct.unpack_from('<Q', img, 48)[0] * bps * spc   # where $MFT starts

def ft(v):  # FILETIME: 100 ns ticks since 1601 UTC
    t = datetime(1601, 1, 1, tzinfo=timezone.utc) + timedelta(microseconds=v // 10)
    return f'{t:%y-%m-%d %H:%M:%S}.{v % 10**7:07d}'

def record(n):
    r = bytearray(img[mft + n*1024 : mft + (n+1)*1024])
    assert r[:4] == b'FILE'
    uo, un = struct.unpack_from('<HH', r, 4)             # update sequence array
    for k in range(1, un):                               # undo the fixups
        r[k*512-2 : k*512] = r[uo + 2*k : uo + 2*k + 2]
    return r

for n in map(int, sys.argv[2:]):
    r = record(n)
    print(f'record {n}:', 'in use' if r[22] & 1 else 'FREE')
    a = struct.unpack_from('<H', r, 20)[0]               # first attribute
    while (t := struct.unpack_from('<I', r, a)[0]) != 0xFFFFFFFF:
        val = a + struct.unpack_from('<H', r, a+20)[0]   # resident value
        if t == 0x10:
            c, m = struct.unpack_from('<QQ', r, val)
            print(f'  $SI born {ft(c)}  modified {ft(m)}')
        elif t == 0x30:
            c, m = struct.unpack_from('<QQ', r, val+8)
            name = r[val+66 : val+66+2*r[val+64]].decode('utf-16-le')
            print(f'  $FN born {ft(c)}  modified {ft(m)}  {name}')
        elif t == 0x80:
            print('  $DATA', 'non-resident' if r[a+8] else 'resident')
        a += struct.unpack_from('<I', r, a+4)[0]
```
*mft_record.py: a minimal MFT record parser (fixups, flags, SI, FN and data attributes). Our test image is ntfs.bin, a 10 MB NTFS volume published as test data by the open-source dissect.ntfs project of Fox-IT (a security company that is part of NCC Group).*

```
$ python mft_record.py ntfs.bin 41 44
record 41: in use
  $SI born 22-05-12 23:17:23.1413977  modified 22-05-12 23:17:34.9131977
  $FN born 22-05-12 23:17:23.1413977  modified 22-05-12 23:17:23.1413977  File.txt
  $DATA resident
record 44: in use
  $SI born 22-05-12 23:18:30.5897415  modified 22-05-12 23:19:04.9517170
  $FN born 22-05-12 23:18:30.5897415  modified 22-05-12 23:18:30.5897415  Large.txt
  $DATA non-resident
```
*Real output. Times are UTC, to 100-nanosecond resolution. Limit: the parser assumes `$MFT` is one contiguous run. Here it has three fragments, so only records 0 to 939 are reachable; real tools follow record 0's data runs (lesson 16).*

**Reading the output.** In both files the SI modified time moved after creation when content was written, while the FN times still equal the creation time. Across all 2,292 records in this image that have a file name attribute, the FN modified time equals the FN creation time, and in 220 of them SI modified is later. The two attribute sets are maintained differently, which the next lesson uses.

`Large.txt` has a non-resident data attribute: its record holds only the runs, and the content is in clusters elsewhere.

**Deleted files on NTFS.** Deleting clears the in-use flag, frees the clusters in `$Bitmap` and removes the name from the parent folder's index, but the record itself stays until it is reused. Tools such as MFTECmd (one of Eric Zimmerman's free DFIR parsers, for `$MFT`, `$J`, `$LogFile` and more; [list](https://ericzimmerman.github.io/)) report these records with in-use false, often with full names, times and, for small files, their resident content.

> **warn:** A free MFT record with a resident `$DATA` still contains the old file's bytes. A large file's record holds only runs, and those clusters may already belong to someone else. Always check whether the clusters a deleted record points to are now allocated before trusting the content.

**Quiz:** Your parser reads an MFT record without applying fixups. What goes wrong?
A. Nothing: fixups only matter for directories
B. The FILE signature is missing, so the record is skipped
C. Two bytes at the end of each 512-byte stride are wrong, which can corrupt any attribute that crosses a stride boundary
D. All timestamps are shifted by 100 nanoseconds

*Answer:* C. Two bytes at the end of each 512-byte stride are wrong, which can corrupt any attribute that crosses a stride boundary. The stride ends hold the update sequence number, not the real data. Attributes spanning byte 510 to 511 or 1022 to 1023 read wrong values. Fixups apply to all records, the signature is at the start and unaffected, and timestamps are not shifted.

**Quiz:** Record 812 is marked free and its sequence number is 4. An entry in the NTFS change journal (lesson 6) refers to file reference 812 with sequence 3. What does that tell you?
A. The journal entry describes the same file that the record holds now
B. The journal is corrupt, because sequence numbers never change
C. Record 812 is a directory
D. The journal entry describes an earlier file that used record 812 before it was freed

*Answer:* D. The journal entry describes an earlier file that used record 812 before it was freed. The sequence number increments each time a record is freed. Sequence 3 in the reference versus 4 in the record means the record has been freed since; the reference points to an older occupant.

## Lesson 5: Eight NTFS timestamps, and how timestomping gets caught

Each NTFS file carries two sets of four times: **created, modified, MFT-entry modified, accessed**. One set sits in `$STANDARD_INFORMATION` (SI), one in `$FILE_NAME` (FN). Each is a FILETIME: 100-nanosecond ticks since 1 January 1601 UTC. Forensic tools label the four as MACB (modified, accessed, changed, born), as in the prereq's super timelines.

Two cautions about the accessed time: Windows can defer writing last-access updates to disk by up to one hour, and the update can be turned off entirely (`fsutil behavior` setting `disablelastaccess`; [Microsoft](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-behavior)). Treat access times as weak evidence.

**Timestomping** (MITRE ATT&CK T1070.006, under the Stealth tactic) is altering file times to hide new files or changes. ATT&CK's description ([T1070.006](https://attack.mitre.org/techniques/T1070/006/)) explains why the two sets matter:

- SI times are what users and Explorer see; FN times are maintained by the kernel.
- Changing SI times is common because ordinary programs can do it through API calls such as `SetFileTime` (which exists for legitimate uses: installers and archive tools restore original times).
- Changing FN times typically requires kernel-level access, or moving or renaming the file.
- Some intruders try to change both ("double timestomping") precisely to defeat SI versus FN comparison.

So the comparison is a lead, not a verdict. Strong cases stack several independent signals.

**Animation: Four witnesses to one file's birth (days since 1 March 2019)**
1. The SI creation time, what Explorer shows: 1 March 2019, 09:00:00.0000000. Plausible on its own.
2. The FN creation time of the same record: 12 May 2022, about 1,168.6 days later. A file cannot be born twice; one of these is wrong.
3. Independent witness: the change journal (next lesson) would hold a BASIC_INFO_CHANGE record, which Microsoft defines as a change to attributes or time stamps, at the moment of alteration.
4. Another: endpoint telemetry of the process that called SetFileTime. Several sources agreeing on 2022 outweigh one attribute claiming 2019. (Illustrative positions.)

```
import struct, sys
img = open(sys.argv[1], 'rb').read()
bps, spc = struct.unpack_from('<HB', img, 11)
mft = struct.unpack_from('<Q', img, 48)[0] * bps * spc
nrec = int(sys.argv[2])

def times(n):
    r = bytearray(img[mft + n*1024 : mft + (n+1)*1024])
    if r[:4] != b'FILE': return None
    uo, un = struct.unpack_from('<HH', r, 4)
    for k in range(1, un): r[k*512-2:k*512] = r[uo+2*k:uo+2*k+2]
    si = fn = name = None
    a = struct.unpack_from('<H', r, 20)[0]
    while (t := struct.unpack_from('<I', r, a)[0]) != 0xFFFFFFFF:
        val = a + struct.unpack_from('<H', r, a+20)[0]
        if t == 0x10: si = struct.unpack_from('<Q', r, val)[0]
        if t == 0x30 and fn is None:
            fn = struct.unpack_from('<Q', r, val+8)[0]
            name = r[val+66 : val+66+2*r[val+64]].decode('utf-16-le')
        a += struct.unpack_from('<I', r, a+4)[0]
    return si, fn, name

checked = 0
for n in range(nrec):
    t = times(n)
    if not t or None in t: continue
    si, fn, name = t
    checked += 1
    flags = []
    if si < fn: flags.append('SI born before FN')
    if si % 10**7 == 0: flags.append('SI has zero fraction')
    if flags:
        print(f'record {n} "{name}": {", ".join(flags)}; gap {(fn - si) / 10**7 / 86400:.1f} days')
print(f'checked {checked} records')
```
*stomp_check.py: flag records whose SI creation time is earlier than FN creation, or has a zero sub-second fraction.*

```
$ python stomp_check.py ntfs.bin 1200
checked 928 records
$ python stomp_check.py ntfs_altered.bin 1200
record 41 "File.txt": SI born before FN, SI has zero fraction; gap 1168.6 days
checked 928 records
```
*Real output. ntfs_altered.bin is a copy of the test image in which we overwrote the SI created and modified times of record 41 with 2019-03-01 09:00:00 as a lab fixture.*

**Why those two checks.**

- *SI born before FN born.* Both are set when the file is created. If SI later claims an earlier birth, something rewrote SI. Benign causes exist (software restoring times), so you check what wrote it.
- *Zero fraction.* Times written by the file system normally carry a sub-second part. In the unaltered test image, none of the 928 records our script reaches (nor any of the 2,292 that dissect.ntfs reads) has an SI creation time with a zero fraction; our altered record does. A round number is a lead, nothing more: a careful tool can write any fraction.

**What a defender also checks**: the USN journal (BASIC_INFO_CHANGE records), `$LogFile`, process creation events, and Prefetch or Amcache entries for whatever tool made the change. ATT&CK's own analytic for this technique combines API use, command-line tools and SI versus FN mismatches.

**Predict:** An intruder used a kernel-level tool to make SI and FN agree on 2019. The comparison now shows nothing. What evidence could still contradict the 2019 date?

*Answer:* Several things the tool did not touch:

- **The change journal** records the time change itself (BASIC_INFO_CHANGE), and any rename that moved FN, at the real time.
- **`$LogFile`** may still hold the recent metadata transaction.
- **Telemetry outside the disk**: process creation events, EDR records of the tool running, Prefetch for the tool.
- **Context**: a file claiming 2019 whose content refers to events from 2022.

Anti-forensics usually moves evidence rather than removing it.

> **key:** One timestamp is a claim. Two attributes, a journal, a log and telemetry that agree are a finding. Write the finding with the corroboration, not the single field.

**Quiz:** SI created = 2023-01-10 14:22:31.0000000, FN created = 2024-06-02 08:15:44.3871190. What is the most defensible statement?
A. SI created was probably rewritten after June 2024; corroborate with the USN journal and process telemetry before concluding
B. The file was created on 10 January 2023
C. The file was timestomped by the user who owns it
D. The FN time is wrong because FN is less reliable than SI

*Answer:* A. SI created was probably rewritten after June 2024; corroborate with the USN journal and process telemetry before concluding. SI earlier than FN plus a zero fraction is a strong lead that SI was rewritten, not proof of who did it or why. FN is the harder set to change, so the 2023 claim is the suspect one.

**Quiz:** Why is last-access time weak evidence on NTFS?
A. It is stored only in FN, which users cannot see
B. Updates to it can be deferred by up to an hour and can be disabled entirely
C. It uses local time instead of UTC
D. It records the time the antivirus scanned the file

*Answer:* B. Updates to it can be deferred by up to an hour and can be disabled entirely. Microsoft documents that NTFS may defer last-access updates by up to one hour and that the update can be turned off (disablelastaccess). It is a FILETIME in UTC and exists in SI too.

## Lesson 6: The USN change journal: a diary of every file change

Backup and indexing software needs to know what changed without rescanning the disk. So NTFS keeps an **update sequence number (USN) change journal**: when any file or directory on the volume changes, the journal gets a record describing the change and the file's name ([Change Journals](https://learn.microsoft.com/en-us/windows/win32/fileio/change-journals)). For an investigator it is a diary of file activity, including files that no longer exist.

It is a metadata file named `$UsnJrnl` inside the `$Extend` folder, with a data stream named `$J` (the records, stored sparse, so the trimmed start reads as zeros) and a stream named `$Max` (settings such as the maximum size) ([libfsntfs notes](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20%28NTFS%29.asciidoc)).

Each record is a `USN_RECORD_V2` ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2)): record length, version, the file's reference (MFT record number plus sequence), the parent folder's reference, the USN (the record's offset in the journal), a FILETIME timestamp, a **reason** bit field, attributes and the file name. Reason flags you will use most:

- 0x100 FILE_CREATE, 0x200 FILE_DELETE
- 0x1 DATA_OVERWRITE, 0x2 DATA_EXTEND, 0x4 DATA_TRUNCATION
- 0x1000 RENAME_OLD_NAME, 0x2000 RENAME_NEW_NAME
- 0x8000 BASIC_INFO_CHANGE: attributes or *time stamps* changed
- 0x80000000 CLOSE

Reasons accumulate while a file is open, and closing writes a final record with CLOSE set. A rename or move writes two records, one with the old name and parent, one with the new.

**Animation: How one file's life lands in the journal**
1. A program creates report.xlsx and writes to it. Each change appends a record; reasons accumulate until the file is closed.
2. Someone changes the file's timestamps. The journal records BASIC_INFO_CHANGE at the real time of the change, whatever value was written.
3. A rename writes two records, the old name then the new, and closing the file adds the usual CLOSE record. Now the journal links report.xlsx and svc_update.dat to the same MFT record.
4. Deletion: the journal records FILE_DELETE; the MFT record is marked free. Later the record may be reused, but the journal entries keep the names and times.

```
import struct, sys
from datetime import datetime, timedelta, timezone
REASONS = {0x1: 'DATA_OVERWRITE', 0x2: 'DATA_EXTEND', 0x100: 'FILE_CREATE',
           0x200: 'FILE_DELETE', 0x1000: 'RENAME_OLD_NAME', 0x2000: 'RENAME_NEW_NAME',
           0x8000: 'BASIC_INFO_CHANGE', 0x80000000: 'CLOSE'}
buf = open(sys.argv[1], 'rb').read()
off = 0
while off < len(buf):
    (length, major, minor, ref, parent, usn, ts, reason,
     src, sec, attrs, nlen, noff) = struct.unpack_from('<IHHQQqqIIIIHH', buf, off)
    if length == 0: break                       # sparse padding
    name = buf[off+noff : off+noff+nlen].decode('utf-16-le')
    when = datetime(1601, 1, 1, tzinfo=timezone.utc) + timedelta(microseconds=ts // 10)
    entry, seq = ref & 0xFFFFFFFFFFFF, ref >> 48
    why = '|'.join(v for k, v in REASONS.items() if reason & k)
    print(f'{when:%H:%M:%S} usn {usn:#x} MFT {entry}/{seq} {name:15} {why}')
    off += length
```
*usn_parse.py: decode USN_RECORD_V2 records from an exported `$J` stream.*

```
$ python usn_parse.py usn_J.bin
14:05:11 usn 0x2a6f000 MFT 1207/3 report.xlsx     FILE_CREATE
14:05:11 usn 0x2a6f058 MFT 1207/3 report.xlsx     DATA_EXTEND|FILE_CREATE
14:05:12 usn 0x2a6f0b0 MFT 1207/3 report.xlsx     DATA_EXTEND|FILE_CREATE|CLOSE
14:09:40 usn 0x2a6f108 MFT 1207/3 report.xlsx     BASIC_INFO_CHANGE
14:09:40 usn 0x2a6f160 MFT 1207/3 report.xlsx     BASIC_INFO_CHANGE|CLOSE
14:10:03 usn 0x2a6f1b8 MFT 1207/3 report.xlsx     RENAME_OLD_NAME
14:10:03 usn 0x2a6f210 MFT 1207/3 svc_update.dat  RENAME_NEW_NAME
14:10:03 usn 0x2a6f268 MFT 1207/3 svc_update.dat  RENAME_NEW_NAME|CLOSE
14:31:57 usn 0x2a6f2c0 MFT 1207/3 svc_update.dat  FILE_DELETE|CLOSE
```
*Real output on 9 synthetic records that our own script built with the USN_RECORD_V2 layout. Times are UTC.*

**Reading the story.** `report.xlsx` was created at 14:05:11, its times were changed at 14:09:40, it was renamed to `svc_update.dat` at 14:10:03 and deleted at 14:31:57. Even if the MFT record 1207 has since been reused (its sequence would then be higher than 3), the journal still holds both names.

**Limits.** The journal has a target maximum size: at NTFS checkpoints, once it exceeds MaximumSize plus AllocationDelta, it is trimmed from the beginning ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/fileio/creating-modifying-and-deleting-a-change-journal)). How far back it reaches depends on how busy the volume is, so record the first USN and its time. An administrator can also delete the journal; Microsoft notes this resets the USN of every file to zero, which is itself a visible trace (lesson 15).

**Companion: `$LogFile`**, the NTFS metadata transaction journal used for crash recovery. It holds recent low-level metadata operations; MFTECmd parses both `$J` and `$LogFile`. On a live host, Velociraptor's `Windows.Forensics.Usn` artifact reads the journal across a fleet.

**Quiz:** A file was renamed once. Why do you find two journal records with the same file reference at the same moment?
A. NTFS writes every record twice for safety
B. One record is in the J stream and its copy is in the Max stream
C. The second record is the CLOSE of the first
D. A rename or move writes one record with the old name and parent and one with the new

*Answer:* D. A rename or move writes one record with the old name and parent and one with the new. Microsoft documents that a rename or move generates two USN records: RENAME_OLD_NAME with the old parent, RENAME_NEW_NAME with the new. The Max stream holds settings, not records.

**Quiz:** The oldest record in a server's change journal is from three days ago. Your intrusion window starts two weeks ago. What do you write?
A. No files were changed before three days ago
B. The intruder deleted the journal
C. The journal does not cover the window; absence of earlier records says nothing about earlier activity
D. The server was rebuilt three days ago

*Answer:* C. The journal does not cover the window; absence of earlier records says nothing about earlier activity. The journal is trimmed from the start once it exceeds its maximum size, so on a busy volume coverage is short. Deletion or a rebuild would need other evidence (for example a USN reset or a process event).

## Lesson 7: Linux ext4: superblock, inodes, extents and the journal

**ext4** is the Linux file system that succeeded ext2 and ext3. The prereq showed timestamps through `stat`; here we read them from the disk, where an image puts them.

The layout, from the Linux kernel's documentation ([block groups](https://docs.kernel.org/filesystems/ext4/blockgroup.html)): the volume is divided into **block groups**. In group 0 the first 1,024 bytes are left free for an x86 boot sector, then comes the **superblock** (volume-wide settings: magic number 0xEF53 at offset 0x38, block size as 2 to the power of 10 plus `s_log_block_size`, inodes per group, inode size). Group descriptors follow; each points to its group's bitmaps and **inode table**.

An **inode** (index node) is the per-file metadata record, numbered from 1. In the first block group, inode N lives at position N minus 1 in the table. Lesson 4's MFT record is NTFS's counterpart.

Inside an inode ([kernel: inodes](https://www.kernel.org/doc/html/latest/filesystems/ext4/inodes.html)):

- offsets 0x08 `atime`, 0x0C `ctime` (inode change), 0x10 `mtime`, 0x14 `dtime` (deletion time), each seconds since 1970 UTC;
- by default ext4 inodes are 256 bytes, which adds `crtime` (creation, offset 0x90) and `_extra` fields: two bits extend the seconds so times do not overflow until May 2446, thirty bits give nanoseconds;
- ext2 and ext3 used fixed 128-byte inodes, which have none of that: no creation time, whole seconds only;
- `crtime` and `dtime` are not visible through `stat()`; debugfs (the ext2/ext3/ext4 file system debugger) reports them;
- `i_block` at offset 0x28 starts with an extent header, magic 0xF30A ([extent tree](https://docs.kernel.org/filesystems/ext4/ifork.html)), which lists the file's block ranges.

**Animation: One ext4 inode, field by field (inode 12, xattr_cap)**
1. The first bytes of a 128-byte inode: mode (file type and permissions) and size, then the times (shown as minutes:seconds after 12:00 UTC).
2. atime and mtime are 12:15:58. ctime is 12:16:08, ten seconds later: the inode itself changed after the content was written (for this test file, plausibly when its extended attribute was added).
3. dtime is 0: never deleted. On deletion ext4 sets dtime and frees the inode; the inode bitmap marks it free.
4. i_block begins with the extent header F30A; this empty file has 0 extents. A 128-byte inode ends soon after: no crtime field exists to read.

```
import struct, sys
from datetime import datetime, timezone
img = open(sys.argv[1], 'rb').read()
sb = img[1024:2048]                                   # superblock: byte 1024
magic = struct.unpack_from('<H', sb, 0x38)[0]
bsize = 1024 << struct.unpack_from('<I', sb, 0x18)[0]
ipg   = struct.unpack_from('<I', sb, 0x28)[0]         # inodes per group
isz   = struct.unpack_from('<H', sb, 0x58)[0]         # bytes per inode
print(f'magic {magic:#06x}, {bsize}-byte blocks, {isz}-byte inodes, {ipg} inodes/group')
gdt = (2 if bsize == 1024 else 1) * bsize             # group descriptor table
table = struct.unpack_from('<I', img, gdt + 8)[0]     # bg_inode_table_lo, group 0

def utc(sec): return datetime.fromtimestamp(sec, timezone.utc).strftime('%Y-%m-%d %H:%M:%S')

for n in (11, 12, 13):                                # inodes start at 1
    r = img[table*bsize + (n-1)*isz : table*bsize + n*isz]
    mode, size = struct.unpack_from('<HxxI', r, 0)
    atime, ctime, mtime, dtime = struct.unpack_from('<4I', r, 0x08)
    eh_magic, eh_entries = struct.unpack_from('<HH', r, 0x28)   # i_block
    print(f'inode {n}: mode {mode:o}, {size} B, extents {eh_entries} (magic {eh_magic:#06x})')
    print(f'   m {utc(mtime)}  c {utc(ctime)}  a {utc(atime)}  dtime {dtime}')
    if isz >= 160:
        print('   crtime', utc(struct.unpack_from('<I', r, 0x90)[0]))
```
*ext4_inodes.py: read the superblock and three inodes straight from an image. Test image: ext4.bin, published as test data by Fox-IT's dissect.extfs project.*

```
$ python ext4_inodes.py ext4.bin
magic 0xef53, 1024-byte blocks, 128-byte inodes, 256 inodes/group
inode 11: mode 40700, 12288 B, extents 1 (magic 0xf30a)
   m 2018-05-29 08:56:52  c 2018-05-29 08:56:52  a 2018-05-29 08:56:52  dtime 0
inode 12: mode 100644, 0 B, extents 0 (magic 0xf30a)
   m 2022-02-14 12:15:58  c 2022-02-14 12:16:08  a 2022-02-14 12:15:58  dtime 0
inode 13: mode 100644, 26 B, extents 1 (magic 0xf30a)
   m 2018-05-29 08:57:58  c 2018-05-29 08:57:58  a 2018-05-29 08:57:58  dtime 0
```
*Real output (UTC). This image uses 128-byte inodes, so there is no creation time to report.*

**Deletion on ext4.** Portland State University course notes: on deletion the inode is marked free in the inode bitmap, `dtime` is set, the data blocks are not overwritten, and ext4 by default zeroes the block pointers in the inode ([PSU notes](https://web.cecs.pdx.edu/~dmcgrath/courses/Su26/forensics/ext.html)). Following the metadata to the old content, the FAT and NTFS trick, mostly fails. Two routes remain:

- **The journal.** ext4 journals through jbd2 (its journal layer). By default (`data=ordered`) only *metadata* goes through the journal ([kernel: journal](https://docs.kernel.org/filesystems/ext4/journal.html)), so the journal can still hold an older copy of the block containing the inode, with its block map intact; if the transaction is still there, the pointers can be reconstructed (same notes). Tools such as ext4magic work this way (same notes); success depends on how much was written since, as the journal is reused.
- **Carving** the unallocated blocks (lesson 9).

`dtime` set and the inode free in the bitmap is your sign a file was deleted, and when.

> **tip:** Collect timestamps from the image, not from a mounted copy: mounting read-write can change atime and the journal, and the classic `stat()` call does not return crtime (the newer `statx()` call, Linux 4.11 and later, can report it as a birth time).

**Quiz:** An ext4 image has 128-byte inodes. A colleague asks for each file's creation time. What do you answer?
A. 128-byte inodes have no creation time field; use other sources (journal, logs, application data) for when files appeared
B. Read crtime at offset 0x90
C. Use ctime, which is the creation time
D. Use dtime, which records the first write

*Answer:* A. 128-byte inodes have no creation time field; use other sources (journal, logs, application data) for when files appeared. crtime exists only in the larger inode format. ctime is the inode change time, not creation (the prereq's backdating trick relies on that difference), and dtime is deletion time.

**Quiz:** With the default data=ordered journal mode, what can the ext4 journal give you after a file is deleted?
A. Possibly an older copy of the metadata block holding the file's inode, with its extents
B. A full copy of the file's content
C. Nothing, because the journal is erased on deletion
D. The user name of whoever deleted it

*Answer:* A. Possibly an older copy of the metadata block holding the file's inode, with its extents. data=ordered sends metadata, not file data, through the journal. Older inode blocks in the journal can point recovery tools to the content blocks. ext4 does not log who deleted a file.

## Lesson 8: APFS: containers, copy-on-write and snapshots

**APFS** (Apple File System) is the default file system on Apple platforms and the successor to HFS Plus ([Apple File System Reference](https://developer.apple.com/support/downloads/Apple-File-System-Reference.pdf)). Two ideas from Apple's reference change how you examine a Mac or an iPhone:

- **Containers and volumes.** An APFS partition holds one *container*, which manages space and crash protection, and the container holds up to 100 *volumes* that share its free space. The container superblock's magic is `NXSB`, which Apple says it chose because it reads as an abbreviation of "NX superblock" in hex dumps.
- **Copy-on-write.** Modified objects are written to a new location instead of overwriting the old one, and the container records periodic *checkpoints*. Old versions are not destroyed by the act of changing them.

**Snapshots** follow from copy-on-write. Apple defines them as a stable, read-only copy of the file system at a point in time, fast and cheap to create (deleting one is more work). Each snapshot keeps the blocks it references alive. For an examiner: a file deleted after a snapshot was taken is still readable inside that snapshot.

APFS timestamps count **nanoseconds since 1 January 1970 UTC**.

**Encryption is the default.** On Macs with Apple silicon or an Apple T2 Security Chip, every APFS volume is created with a volume encryption key, and key handling happens in the Secure Enclave (a separate security processor). With FileVault (macOS full-volume encryption) on, the user's password is needed too, and moving the drive to another computer does not help ([Apple Platform Security](https://support.apple.com/guide/security/volume-encryption-with-filevault-sec4c6dc1b6e/web)). A raw image of such a drive without credentials is ciphertext: plan acquisition from the running, unlocked system (lesson 14).

**Animation: Copy-on-write: why a snapshot keeps an old version alive**
1. The live file system's tree points to block 100, which holds version 1 of the file.
2. A snapshot is taken: it records the same tree. Both views now reference block 100.
3. The file is edited. Copy-on-write puts version 2 in a new block, 205, and the live tree moves to it. Block 100 is untouched.
4. The file is deleted from the live volume. The snapshot still references block 100, so version 1 survives until the snapshot is deleted.

```
import struct, sys
from dissect.apfs import APFS              # Fox-IT's open-source APFS parser
raw = open(sys.argv[1], 'rb').read(4096)
magic, bsize, bcount = struct.unpack_from('<4sIQ', raw, 32)   # nx_superblock_t
print(f'{magic.decode()}: {bsize}-byte blocks, {bsize*bcount // 2**20} MiB container')

vol = APFS(open(sys.argv[1], 'rb')).volumes[0]
print(f'volume "{vol.name}": {len(vol.snapshots)} snapshots')
print('live volume root:', sorted(vol.get('/').listdir()))
for i in (0, 1, 511):
    snap = vol.snapshots[i]
    data = snap.open().get('/file').open().read()  # same path, older state
    print(f'{snap.name:13} taken {snap.create_time:%H:%M:%S.%f}  '
          f'/file = {data[:12]!r}')
```
*apfs.py: read the container superblock by hand, then list snapshots and read the same path from three of them with dissect.apfs. Test image: snapshot.bin from that project's published test data.*

```
$ python apfs.py snapshot.bin
NXSB: 4096-byte blocks, 32 MiB container
volume "Snapshots": 512 snapshots
live volume root: ['.fseventsd']
Snapshot 0    taken 10:55:35.282069  /file = b'Snapshot 0\n'
Snapshot 1    taken 10:55:35.549548  /file = b'Snapshot 1\n'
Snapshot 511  taken 10:58:18.197620  /file = b'Snapshot 511'
```
*Real output. The live volume no longer has /file, but every snapshot does, each with the content it had when that snapshot was taken.*

**What this means in practice.**

- Enumerate snapshots before concluding a file never existed; examine each as its own point in time.
- Snapshot creation times give you a ladder of states: our 512 snapshots span 10:55:35 to 10:58:18.
- Copy-on-write also leaves older metadata in earlier checkpoints, which specialised tools can use, but do not promise it: space is reused once nothing references it.
- On iPhones and Apple silicon Macs the useful acquisition is almost always logical (from the unlocked system), so these structures reach you through an extraction tool rather than a raw image.

**Quiz:** A suspect deleted a document from their Mac at 15:00. The volume has a snapshot from 14:30. What can you expect?
A. Nothing: APFS overwrites deleted files immediately
B. The document is in the snapshot only if it was saved after 15:00
C. The 14:30 snapshot still contains the document as it was at 14:30
D. Snapshots hold only metadata, never file content

*Answer:* C. The 14:30 snapshot still contains the document as it was at 14:30. A snapshot is a read-only copy of the file system at its creation time and keeps referenced blocks alive. Later deletion from the live volume does not touch it.

**Quiz:** You take a chip-level image of the internal storage of an Apple silicon Mac with FileVault on. What do you have?
A. A readable APFS volume, because write-blockers bypass encryption
B. Encrypted data that stays unreadable without valid credentials or a recovery key
C. A blank image, because the SSD erases itself
D. A readable image as long as you image the whole container

*Answer:* B. Encrypted data that stays unreadable without valid credentials or a recovery key. Apple documents that internal APFS volumes stay encrypted without valid login credentials or a cryptographic recovery key, even attached to another computer. A write-blocker preserves data; it does not decrypt it.

## Lesson 9: Carving: recovering files with no metadata at all

When the metadata is gone (ext4 nulled the pointers, the MFT record was reused, the volume was reformatted), you can still look for the content itself. The CyBOK Forensics knowledge area (the UK-funded Cyber Security Body of Knowledge) defines **file carving** as recovering and reconstructing file content directly from block storage without using the file system metadata ([CyBOK](https://www.cybok.org/media/downloads/Forensics_v1.0.1.pdf)).

It rests on two observations: most file formats have fixed beginning and end markers (a *header* and a *footer*), and file systems favour sequential layout. JPEG images start with the bytes FF D8 FF and end with FF D9. The basic algorithm: scan for a header, scan on for the footer, copy what is between.

**Animation: Carving a JPEG out of raw sectors**
1. Raw bytes from unallocated space. No name, no size, no directory entry: just bytes. (Excerpt; offsets abbreviated.)
2. Scan for FF D8 FF. Found at byte 1,099,264 of the disk, sector 2,147: a JPEG probably starts here.
3. Scan on for FF D9. Found 1,174 bytes after the start.
4. Copy header through footer and hash it: the SHA-256 matches the photo recovered through the FAT entry in lesson 3. Two independent methods, one answer.

```
import hashlib, sys
img = open(sys.argv[1], 'rb').read()
HEAD, FOOT = b'\xff\xd8\xff', b'\xff\xd9'      # JPEG start and end markers
pos, found = 0, 0
while (start := img.find(HEAD, pos)) != -1:
    end = img.find(FOOT, start)
    if end == -1: break
    blob = img[start:end + 2]                   # header .. footer inclusive
    found += 1
    print(f'jpeg #{found}: offset {start} (sector {start // 512}), '
          f'{len(blob)} bytes, sha256 {hashlib.sha256(blob).hexdigest()[:16]}')
    pos = end + 2
print('done,', found, 'candidate(s)')
```
*carve.py: a minimal header and footer carver for JPEG.*

```
$ python carve.py disk.img
jpeg #1: offset 1099264 (sector 2147), 1174 bytes, sha256 fb067d78afd6c66a
done, 1 candidate(s)
```
*Real output on the lab disk from lesson 3. The hash equals the original photo's (fb067d78afd6c66a).*

**Where simple carving breaks** (CyBOK's catalogue of layouts):

- **Contiguous**: the usual case, and the one above.
- **Nested**: one file's bytes inside another's. JPEGs commonly embed a thumbnail, itself a JPEG, so a naive carver stops at the thumbnail's FF D9 and returns a truncated image.
- **Bifragmented** and **interleaved**: the file is split, or two files alternate. Header and footer carving returns garbage; better carvers validate the format's internal structure.

**Tools.** PhotoRec (by Christophe Grenier, GPL) ignores the file system and goes after the underlying data, opens media read-only and knows over 480 file extensions ([PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec)). Foremost carves by headers, footers and file structure ([Kali](https://www.kali.org/tools/foremost/)). bulk_extractor, by Simson Garfinkel, scans raw data without parsing the file system and extracts structured features such as email addresses, credit card numbers, JPEGs and JSON snippets, with histograms of what it finds ([bulk_extractor](https://github.com/simsong/bulk_extractor)).

**SSDs change the odds.** Solid-state drives must erase blocks before reuse, so the TRIM and UNMAP commands (added to the ATA and SCSI drive command sets respectively) let the file system tell the drive which blocks are free. Windows calls this *delete notification* and enables it by default on NTFS ([fsutil behavior](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-behavior)). CyBOK summarises experiments by Christopher King and Timothy Vidas (at DFRWS 2011, the Digital Forensics Research Workshop): on a TRIM-aware OS (Windows 7 and later) recovery rates were almost universally zero, against near-perfect recovery under Windows XP. Graeme Bell and Richard Boddington of Murdoch University, Perth, had warned in 2010 that SSDs can destroy evidence on their own, without instructions from the computer ([JDFSL](https://commons.erau.edu/jdfsl/vol5/iss3/1/)).

Practical consequence: on a modern SSD, deleted-file recovery is the exception, so the artefacts *about* files (journals, logs, LNK files, registry) carry more weight.

> **warn:** A carved file has no name, no path, no timestamps and no owner. You can testify that these bytes were on the disk at this offset. Who created them, and when, needs other evidence.

**Quiz:** Your carver recovers a 9 KB JPEG that opens as a tiny 160 x 120 picture, while the camera wrote 4 MB images. What most likely happened?
A. The camera compressed the image after deletion
B. TRIM shrank the file
C. The JPEG header was corrupted
D. The carver stopped at the FF D9 of an embedded thumbnail (nested content)

*Answer:* D. The carver stopped at the FF D9 of an embedded thumbnail (nested content). JPEGs commonly carry a thumbnail that is itself a complete JPEG. A header and footer carver that stops at the first FF D9 returns the thumbnail. TRIM discards blocks; it does not shrink files.

**Quiz:** Why does carving deleted files from a Windows 11 laptop's NVMe SSD usually fail?
A. NVMe drives do not use sectors
B. With delete notifications (TRIM) on by default, the drive is told freed blocks are unused and typically clears them
C. Windows 11 encrypts deleted files with a separate key
D. Carving only works on FAT

*Answer:* B. With delete notifications (TRIM) on by default, the drive is told freed blocks are unused and typically clears them. Delete notification tells the drive which clusters were freed, and the drive's garbage collection makes them read back empty. CyBOK cites near-zero recovery on TRIM-aware systems. Carving is file system independent, and NVMe still exposes blocks.

## Lesson 10: The registry in depth, and proving a USB drive was used

*windows-for-security* showed the registry as configuration and a persistence spot (Run keys). On a disk image it is also a record of what the machine and its users did. Microsoft defines a **hive** as a group of keys, subkeys and values with supporting files that are loaded when the system starts or a user logs on ([Registry Hives](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-hives)):

- `HKLM\SAM`, `SECURITY`, `SOFTWARE` and `SYSTEM` come from files of those names in `%SystemRoot%\System32\Config`;
- each user's `HKEY_CURRENT_USER` comes from `NTUSER.DAT` in their profile, and a second user hive, `UsrClass.dat`, sits under `AppData\Local\Microsoft\Windows`;
- `.log` files beside a hive are transaction logs of changes to it. Collect them with the hive: recent changes may be there and not yet in the main file.

Every key also has a **last write time**, the last time the key or any of its values was modified ([RegQueryInfoKey](https://learn.microsoft.com/en-us/windows/win32/api/winreg/nf-winreg-regqueryinfokeyw)). It belongs to the key, not to each value, so it says *something under this key changed then*.

**Tools.** Eric Zimmerman's free tools include Registry Explorer (a viewer that searches across hives and handles locked files) and RECmd (its command-line twin) ([list](https://ericzimmerman.github.io/)).

**USB storage.** When a device is plugged in, the Plug and Play (PnP) manager identifies it by a *device instance ID* built from its vendor ID (VID), product ID (PID) and, if it has one, its serial number, for example `USB\VID_045E&PID_0840\0C33CG9212501N0` ([Microsoft](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-device-specific-registry-settings)). A device with no usable serial gets an ID derived from the port instead, so the same stick on another port looks like a new device.

Oleg Afonin of ElcomSoft (a forensic software vendor) describes the main places this lands ([ElcomSoft, 2026](https://blog.elcomsoft.com/2026/02/usb-device-forensics-on-windows-10-and-11/)):

- `HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR`: storage devices Windows has enumerated, by product, then serial. If the serial's second character is `&`, Windows probably generated it.
- Under each device's `Properties\{83da6326-97a6-4088-9453-a1923f573b29}`, timestamps that in many builds mean: 0x64 last driver install, 0x65 first install, 0x66 last arrival (plugged in), 0x67 last removal.

More witnesses:

- `setupapi.dev.log` in `%SystemRoot%\inf` is the plain-text device installation log written by the PnP manager and SetupAPI, one section per installation ([Microsoft](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-text-logs)). It helps date the first time a device was set up.
- The `Microsoft-Windows-Partition/Diagnostic` event log's event 1006 can include a copy of the device's volume boot record, from which the **volume serial number** (VSN) can be read: at offset 0x48 on NTFS, 0x43 on FAT32, 0x64 on exFAT ([ElcomSoft](https://blog.elcomsoft.com/2026/02/usb-device-forensics-on-windows-10-and-11/)). On FAT16, Microsoft's on-disk format puts the same field (`BS_VolID`) at byte 39. ElcomSoft notes major Windows updates may clear this log.

The VSN is the bridge: shortcut files record the VSN of the volume a file was opened from (next lesson). Match the two and you tie a document to a physical drive. These sources describe the machine, not a user: to link a drive to an account, look for its volume GUID under MountPoints2 in that user's NTUSER.DAT, mapped to the device through the SYSTEM hive's MountedDevices key.

**Animation: From a USB stick to a document: the correlation chain**
1. Start with the physical exhibit: a seized USB stick, its serial reported in its USB descriptor, and its FAT volume with serial 1234-ABCD.
2. The SYSTEM hive's USBSTOR key lists the stick's serial, with first install, last arrival and last removal times.
3. setupapi.dev.log dates the first installation independently. Two sources, one device.
4. Partition/Diagnostic event 1006 holds the boot record seen when it was mounted, giving the VSN 1234-ABCD.
5. A shortcut file in the user's Recent folder records a document opened from a removable volume with VSN 1234-ABCD. The chain now runs from the exhibit to a file and a user profile.

```
import struct, sys
def vsn_from_vbr(vbr):
    """Volume serial number from a volume boot record (first sector of a volume)."""
    if vbr[3:11] == b'NTFS    ':  off = 0x48          # NTFS: 8 bytes, Windows shows the low 4
    elif vbr[82:90] == b'FAT32   ': off = 0x43
    elif vbr[3:11] == b'EXFAT   ': off = 0x64         # exFAT ('EXFAT   ' at byte 3)
    elif vbr[54:59] == b'FAT16' or vbr[54:59] == b'FAT12': off = 0x27
    else: return None
    v = struct.unpack_from('<I', vbr, off)[0]
    return f'{v >> 16:04X}-{v & 0xFFFF:04X}'

disk = open(sys.argv[1], 'rb').read()
start = struct.unpack_from('<I', disk, 446 + 8)[0]     # first partition's start LBA
vbr = disk[start*512 : start*512 + 512]
mine = vsn_from_vbr(vbr)
print('VSN on the seized USB drive :', mine)
print('VSN recorded in the LNK file:', sys.argv[2])
print('unknown file system: no verdict' if mine is None
      else 'match' if mine == sys.argv[2] else 'no match')
```
*vsn_match.py: read a volume serial number from a boot record and compare it with the one in a shortcut file. Offsets: NTFS, FAT32 and exFAT from ElcomSoft, FAT12/16 from Microsoft's FAT format description.*

```
$ python vsn_match.py disk.img 1234-ABCD
VSN on the seized USB drive : 1234-ABCD
VSN recorded in the LNK file: 1234-ABCD
match
```
*Real output on our lab disk (the drive), with the serial taken from the LNK file parsed in the next lesson.*

> **warn:** A VSN changes when a volume is reformatted and is only 32 bits on FAT, so a match is strong corroboration, not a unique fingerprint. Combine it with the device serial and times. The meanings of the 0x64 to 0x67 properties also vary by Windows build: test on a reference system before testifying to them.

**Quiz:** A USBSTOR entry's serial is `7&2a4d1f0&0`. What does that suggest?
A. The serial was probably generated by Windows from the port, so it may not identify this device uniquely across machines
B. The device is a phone, not a storage device
C. The device was encrypted with BitLocker To Go
D. The device was connected seven times

*Answer:* A. The serial was probably generated by Windows from the port, so it may not identify this device uniquely across machines. ElcomSoft's heuristic: a second character of & suggests a Windows-generated ID because the device lacked a unique serial. Microsoft documents that such IDs are tied to the port.

**Quiz:** A registry key's last write time is 2026-03-02 14:28. Which statement is safe?
A. Every value under this key was written at 14:28
B. A user opened this key in regedit at 14:28
C. The key or at least one of its values was last modified at 14:28
D. The key was created at 14:28

*Answer:* C. The key or at least one of its values was last modified at 14:28. Microsoft defines it as the last time the key or any of its values was modified. It is per key, not per value, and it records modification, not viewing or creation.

## Lesson 11: Shortcuts, Jump Lists, ShellBags and the Recycle Bin

When a user opens a document, Windows quietly writes down where it was. These records survive after the document, and even the drive it lived on, are gone.

**LNK files** (shell links, the format of Windows shortcuts, named for their `.lnk` extension) are specified by Microsoft in MS-SHLLINK ([ShellLinkHeader](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/c3376b21-0931-45e4-b2fc-a48ac0e60d15)). The header is exactly 0x4C bytes, carries the class identifier `00021401-0000-0000-C000-000000000046`, and stores the **target's** creation, access and write times (FILETIME, UTC) and size. An optional LinkInfo block holds a VolumeID with the drive type (for example DRIVE_REMOVABLE), the volume serial number and label, plus the local path ([VolumeID](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/b7b3eea7-dbff-4275-bd58-83ba3f12d87a)).

Windows keeps such shortcuts in each user's `AppData\Roaming\Microsoft\Windows\Recent` folder ([libyal](https://github.com/libyal/dtformats/blob/main/documentation/Jump%20lists%20format.asciidoc)).

```
import struct, sys, uuid
from datetime import datetime, timedelta, timezone
DRIVE = {2: 'REMOVABLE', 3: 'FIXED', 4: 'REMOTE', 5: 'CDROM'}
def filetime(v):
    return f'{datetime(1601, 1, 1, tzinfo=timezone.utc) + timedelta(microseconds=v // 10):%Y-%m-%d %H:%M:%S}'
b = open(sys.argv[1], 'rb').read()
size, clsid, flags, attrs, ctime, atime, wtime, fsize = struct.unpack_from('<I16sIIQQQI', b, 0)
assert size == 0x4C and uuid.UUID(bytes_le=clsid) == uuid.UUID('00021401-0000-0000-c000-000000000046')
print('target created ', filetime(ctime))
print('target accessed', filetime(atime))
print('target written ', filetime(wtime))
print('target size    ', fsize, 'bytes')
off = 0x4C
if flags & 0x1:                                   # HasLinkTargetIDList: skip it
    off += 2 + struct.unpack_from('<H', b, off)[0]
if flags & 0x2:                                   # HasLinkInfo
    li = off
    _, _, liflags, voff, boff = struct.unpack_from('<IIIII', b, li)
    if liflags & 1:                               # VolumeIDAndLocalBasePath
        _, dtype, serial, loff = struct.unpack_from('<IIII', b, li + voff)
        label = b[li+voff+loff:].split(b'\0')[0].decode()
        path = b[li+boff:].split(b'\0')[0].decode()
        print(f'drive type      {DRIVE.get(dtype, dtype)}, label "{label}"')
        print(f'volume serial   {serial >> 16:04X}-{serial & 0xFFFF:04X}')
        print('local path     ', path)
```
*lnk_parse.py: parse the LNK header and the LinkInfo VolumeID, following MS-SHLLINK.*

```
$ python lnk_parse.py payroll_export.csv.lnk
target created  2026-03-02 13:58:20
target accessed 2026-03-02 14:20:41
target written  2026-03-02 14:01:07
target size     48213 bytes
drive type      REMOVABLE, label "EVIDENCE"
volume serial   1234-ABCD
local path      E:\Q3\payroll_export.csv
```
*Real output on a shortcut we built ourselves to the MS-SHLLINK layout; the times, size and path are synthetic. The serial matches our lab USB volume from lessons 3 and 10.*

Never confuse two sets of times: those *inside* the LNK describe the target (here created 13:58:20, written 14:01:07). The LNK file's own times say when the shortcut was created and last updated; examiners read them as the first and last time the target was opened through this account, and confirm with Jump Lists.

**Jump Lists** (a taskbar feature since Windows 7) keep per-application recent items ([libyal](https://github.com/libyal/dtformats/blob/main/documentation/Jump%20lists%20format.asciidoc)). In `Recent\AutomaticDestinations`, each `.automaticDestinations-ms` file is an OLE (Object Linking and Embedding) Compound File (a little file system inside a file) holding a `DestList` stream plus one embedded LNK stream per item. DestList entries record the host name, an entry number, a last modification time, pin status and the path. The file name begins with an application ID derived from the program's path, so you know which program opened what. JLECmd parses them.

**ShellBags.** Explorer stores folder view settings in `BagMRU` keys in `NTUSER.DAT` and `UsrClass.dat`, which is why investigators use them to recover folder navigation history ([Velociraptor artifact](https://docs.velociraptor.app/artifact_references/pages/windows.forensics.shellbags/)). Vincent Lo's SANS paper warns that many activities change ShellBag timestamps and that the structure varies by Windows version ([SANS, 2014](https://www.sans.org/white-papers/34545/)): treat their times with care. ShellBags Explorer and SBECmd parse them.

**Recycle Bin.** Deleting through Explorer moves a file into the `$Recycle.Bin` folder at the root of the drive, in a subfolder named after the user's SID (security identifier), as a pair: a `$R` file with the content and a `$I` file with the format version, original size, deletion time (FILETIME) and original path ([libyal](https://github.com/libyal/dtformats/blob/main/documentation/Windows%20Recycle.Bin%20file%20formats.asciidoc)). The SID folder tells you whose bin it was. RBCmd parses them.

**Animation: One double-click, five footprints**
1. The user double-clicks `E:\Q3\payroll_export.csv` on the USB stick in Explorer, and it opens in a spreadsheet program.
2. A shortcut appears in Recent: target times, size, drive type REMOVABLE, VSN 1234-ABCD, path.
3. The program's Jump List gains a DestList entry and an embedded LNK, with its own last modification time.
4. Browsing to the folder updated ShellBags in UsrClass.dat: evidence that this account navigated to `E:\Q3`.
5. Meanwhile the device itself left USBSTOR and setupapi entries (lesson 10). Each artefact answers a different question: which file, which program, which folder, which device.

> **key:** These artefacts show that a *user account* interacted with a file, a folder or a drive. They are strongest together and with the drive in hand.

**Quiz:** An LNK file in Recent says its target was written 2026-03-02 14:01:07. The LNK file itself was created 2026-03-04 09:12. What can you say?
A. The target was modified on 4 March
B. The LNK file is forged because its dates disagree
C. The target was deleted on 4 March
D. When the shortcut was last updated, the target's write time was 2 March 14:01:07; the user most likely first opened it through this account on 4 March

*Answer:* D. When the shortcut was last updated, the target's write time was 2 March 14:01:07; the user most likely first opened it through this account on 4 March. Header times describe the target as it was when the link was last updated; the LNK's own creation time reflects when the shortcut was made. Different dates are normal, not a sign of forgery.

**Quiz:** The USB stick is lost. What can still show that the user browsed its folder `E:\Q3`?
A. Only the stick itself
B. The master file table of the laptop's C: drive
C. SRUM
D. ShellBags in the user's hives, and LNK and Jump List entries pointing to `E:\Q3`

*Answer:* D. ShellBags in the user's hives, and LNK and Jump List entries pointing to `E:\Q3`. ShellBags record navigated folders, and LNK and Jump List entries record opened files with their paths and volume serial, all stored on the laptop. The laptop's C: MFT does not index files on E:.

## Lesson 12: SRUM and browser history: network use and what was visited

Two more databases answer *which program moved data* and *what the user looked at*.

**SRUM** (System Resource Usage Monitor) is a Windows database at `C:\Windows\System32\sru\SRUDB.dat`, stored in ESE (the Extensible Storage Engine, Microsoft's embedded database engine; [Microsoft](https://learn.microsoft.com/en-us/windows/win32/extensible-storage-engine/extensible-storage-engine)). Velociraptor's SRUM artifact extracts its Execution Stats, Application Resource Usage, Network Connections and Network Usage tables; Network Usage rows carry BytesSent and BytesRecvd per application and user ([Velociraptor](https://docs.velociraptor.app/artifact_references/pages/windows.forensics.srum/)). SrumECmd processes SRUDB.dat together with the SOFTWARE hive. In an exfiltration case, SRUM can say *chrome.exe under this account sent this many bytes* in a period, even after the browser history was cleared. SRUM writes to SRUDB.dat about once an hour, so its rows place activity within an hour, not at an exact minute.

**Browser history** lives in SQLite databases in the user's profile. Chromium-based browsers (Chrome, Edge) keep a file named `History` with tables including `urls` (url, title, visit_count, typed_count, last_visit_time) and `visits` (one row per visit, with visit_time); Velociraptor's Chrome artifact queries exactly these ([Velociraptor](https://docs.velociraptor.app/artifact_references/pages/windows.applications.chrome.history/)).

Two epochs to know:

- Chromium time is **microseconds since 1 January 1601 UTC** (the Windows epoch), per Chromium's own `base/time/time.h` ([source](https://chromium.googlesource.com/chromium/src/+/main/base/time/time.h)). The gap to the Unix epoch is 11,644,473,600 seconds.
- Firefox's `places.sqlite` uses PRTime, **microseconds since 1 January 1970 UTC** ([NSPR](https://firefox-source-docs.mozilla.org/nspr/reference/prtime.html)).

So 13416934350000000 in Chrome and 1772460750000000 in Firefox are the same instant: 2026-03-02 14:12:30 UTC.

```
import sqlite3, sys
db = sqlite3.connect(f'file:{sys.argv[1]}?mode=ro', uri=True)   # read-only
# Chromium stores microseconds since 1601-01-01 UTC; 11644473600 s separate 1601 and 1970
q = '''SELECT datetime(v.visit_time / 1000000 - 11644473600, 'unixepoch') AS utc,
              u.url, u.title, u.visit_count, u.typed_count
       FROM visits v JOIN urls u ON u.id = v.url ORDER BY v.visit_time'''
for row in db.execute(q):
    print(' | '.join(map(str, row)))
```
*chrome_history.py: list visits from a copy of a Chromium History database, opened read-only, converting times to UTC.*

```
$ python chrome_history.py History
2026-03-02 13:51:09 | https://mail.example.com/inbox | Inbox | 3 | 1
2026-03-02 14:12:30 | https://files.example.net/upload | Upload a file | 1 | 1
2026-03-02 14:28:02 | https://www.example.org/how-to-clear-usb-history | How to clear USB history | 1 | 0
```
*Real output on a small History database we built with the same table and column names; the visits are synthetic and use example domains.*

**Collection notes.**

- Copy the database *with* its `-wal` and `-shm` files. In SQLite's write-ahead log mode, new changes are appended to the WAL file and moved into the main file at a checkpoint ([SQLite](https://sqlite.org/wal.html)), so recent visits may exist only in the WAL.
- Always work on a copy and open it read-only; opening a live database in a normal client can trigger a checkpoint and change the evidence.
- Deleted rows can linger in free pages inside SQLite files; specialised tools recover them, which is another form of carving.

**Animation: One afternoon, three sources on one axis (synthetic case, UTC)**
1. Minutes after 13:45. Browser: webmail at 13:51. Nothing unusual yet.
2. LNK target times: payroll_export.csv created on the USB stick at 13:58, written at 14:01.
3. Browser: a file upload page at 14:12. The question becomes: what was uploaded, and how much?
4. SRUM: a Network Usage row for the browser under this account in that period, with bytes sent. It cannot name the file, but it sizes the transfer. (Illustrative position.)
5. Browser: a search on how to clear USB history at 14:28. Not proof of anything alone, but it speaks to intent, and it tells you to look hard for cleanup (lesson 15).

**Quiz:** A Chrome visit_time is 13416934350000000. Which conversion gives the Unix time in seconds?
A. Divide by 1,000
B. Divide by 1,000,000, then subtract 11,644,473,600
C. Divide by 10,000,000, then subtract 11,644,473,600
D. Divide by 1,000,000

*Answer:* B. Divide by 1,000,000, then subtract 11,644,473,600. Chromium counts microseconds since 1601, so divide by one million and subtract the 11,644,473,600 seconds between 1601 and 1970. Dividing by ten million would be FILETIME's 100 ns ticks; skipping the subtraction gives a date in 2395.

**Quiz:** The suspect cleared their browser history. What can SRUM still offer?
A. Per-application, per-user network byte counts with timestamps, showing that the browser moved data
B. The URLs that were visited
C. The content of the uploaded file
D. Nothing, because clearing history also clears SRUM

*Answer:* A. Per-application, per-user network byte counts with timestamps, showing that the browser moved data. SRUM's Network Usage table records BytesSent and BytesRecvd per application and user. It does not record URLs or content, and the browser's clear-history function does not touch SRUDB.dat.

## Lesson 13: Mobile forensics: extraction levels, encryption and isolation

Phones hold much of a person's digital life, and they are built so that the approach of this course so far (pull the storage, image it, parse it) rarely works.

NIST SP 800-101 Revision 1 ([Guidelines on Mobile Device Forensics, 2014](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-101r1.pdf)) classifies extraction methods in five levels, a pyramid NIST attributes to Sam Brothers (2008), a US Customs and Border Protection examiner and one of the guide's authors. Going up, methods become more technical, invasive, time consuming and expensive.

1. **Manual extraction**: photographing what the screen shows by using the phone's interface. Deleted data cannot be recovered at this level.
2. **Logical extraction**: connecting over USB or a wireless link and asking the phone for its data. The most used level; the protocol chosen can change data (for example marking unread SMS as read).
3. **Hex dumping and JTAG**: a physical acquisition of memory in place. JTAG (Joint Test Action Group, a hardware test and debug interface) gives raw flash access.
4. **Chip-off**: removing the flash chip and reading it; the wear-levelling layout must be reverse engineered.
5. **Micro read**: examining the gates of the chip under an electron microscope; reserved, NIST says, for cases on the scale of a national security crisis.

**Animation: NIST SP 800-101r1 extraction levels (rank, not measured cost)**
1. Level 1 to level 5 by rank on NIST's scale: higher means more technical, invasive, time consuming and expensive.
2. Day-to-day casework lives at level 2: logical extraction through the phone's own interfaces.
3. Levels 3 to 5 read physical storage. On modern phones that storage is encrypted with keys held in hardware, so a raw dump without the keys is ciphertext.

**Encryption decides what any level can reach.**

- **iOS Data Protection** gives every new file its own 256-bit key and assigns the file to a class ([Apple](https://support.apple.com/guide/security/data-protection-classes-secb010e978a/web)): Class A *Complete Protection* (key discarded shortly after lock: 10 seconds when Require Password is Immediately), Class B *Protected Unless Open*, Class C *Protected Until First User Authentication* (the default for third-party app data; the key stays in memory after the first unlock) and Class D *No Protection*.
- **Android file-based encryption (FBE)**, required for devices launching with Android 10 or later, splits storage into *credential encrypted* (CE) storage, available only after the user unlocks, and *device encrypted* (DE) storage, available during Direct Boot before unlock ([Android](https://source.android.com/docs/security/features/encryption/file-based)).

Examiners therefore speak of **BFU** (before first unlock: the phone was powered off or rebooted and the passcode not entered since) and **AFU** (after first unlock). ElcomSoft's work shows how little a BFU iPhone yields compared with AFU ([ElcomSoft](https://blog.elcomsoft.com/2019/12/bfu-extraction-forensic-analysis-of-locked-and-disabled-iphones/)).

```
# Simplified model of iOS Data Protection classes (Apple Platform Security guide).
# Which class keys are in memory, and so which files are readable, in each state?
CLASSES = {
    'A Complete':                 lambda s: s == 'unlocked',
    'B Unless Open (open files)': lambda s: s == 'unlocked',   # simplified: new writes allowed when locked
    'C Until First User Auth':    lambda s: s in ('AFU locked', 'unlocked'),
    'D No Protection':            lambda s: True,
}
for state in ('BFU', 'AFU locked', 'unlocked'):
    readable = [name for name, ok in CLASSES.items() if ok(state)]
    print(f'{state:11} readable: {", ".join(readable)}')
```
*ios_classes.py: a deliberately simplified model of which Data Protection classes are readable in each state. Real devices have exceptions (for example Class B files already open when the phone locked).*

```
$ python ios_classes.py
BFU         readable: D No Protection
AFU locked  readable: C Until First User Auth, D No Protection
unlocked    readable: A Complete, B Unless Open (open files), C Until First User Auth, D No Protection
```
*Real output of the model.*

**Seizure and isolation.** NIST warns that phones can be reset remotely, so they must be isolated from networks; that Faraday containers (shielded bags) attenuate the signal but may not eliminate it, and an exposed cable can act as an antenna; and that devices can power off when the battery runs low ([SP 800-101r1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-101r1.pdf)). Given BFU and AFU, a phone that powers off or reboots in an evidence bag can lose most of what a lawful extraction could have read. Since iOS 18.1, an iPhone left locked for about 72 hours also restarts itself into BFU, whatever the bag and charger do, so time matters as much as power. Plan power and isolation together, under the legal authority you have.

**Extraction in practice.** Signal's 2021 analysis described UFED, the phone extraction product of the forensic vendor Cellebrite, as essentially a front end to `adb backup` (the backup command of the Android Debug Bridge, Android's developer connection tool) on Android and iTunes backup on iPhone, with Physical Analyzer parsing the result (lesson 16). Such routes narrow: since Android 12, `adb backup` leaves out data of apps that target Android 12 or later.

> **warn:** Turning a seized phone off "to preserve it" can move it from AFU to BFU and lock most of its data away for good. Decide on power, isolation and extraction before you touch it, and document every interaction.

**Quiz:** A seized iPhone was found switched off and has not been unlocked since. Which data is most likely readable without the passcode?
A. Everything in Class C, because it is the default
B. Everything, because a chip-off bypasses Data Protection
C. Only data protected by Class D (No Protection) and similar always-available items
D. All messages, because the phone was off

*Answer:* C. Only data protected by Class D (No Protection) and similar always-available items. This is BFU: no class keys except D's are available. Class C keys appear only after the first unlock. Chip-off yields ciphertext, since keys are bound to the device's hardware.

**Quiz:** Why does NIST caution that logical extraction may modify data?
A. The connection type and protocol used to talk to the phone can change data on it, for example marking unread SMS as read
B. Logical extraction always wipes the phone
C. Logical extraction writes a forensic agent into the bootloader
D. It uses JTAG, which resets memory

*Answer:* A. The connection type and protocol used to talk to the phone can change data on it, for example marking unread SMS as read. SP 800-101r1 notes that different connection methods and protocols may modify data, giving unread SMS as the example. It does not wipe the phone, and JTAG is level 3, not logical.

## Lesson 14: Live acquisition and encryption: the Ross Ulbricht laptop (2013)

The prereq's order of volatility said memory goes first. Full-disk encryption adds a harsher rule: **once a machine locks or powers off, the disk may become unreadable for good.** Sometimes the most important forensic act is keeping a computer awake.

**The case.** Silk Road was a dark-web drug marketplace run by an administrator called "Dread Pirate Roberts". On 1 October 2013, agents followed Ross Ulbricht to a public library in San Francisco's Glen Park neighbourhood ([Computerworld](https://www.computerworld.com/article/1617041/prosecution-silk-road-founder-caught-red-handed.html)). An undercover Homeland Security agent, Jared Der-Yeghiayan, chatting as the user "Cirrus", asked the administrator to log in and check something. Once Ulbricht had logged in, other agents moved in, took the laptop out of Ulbricht's reach and made the arrest; another agent photographed the screen ([KQED](https://www.kqed.org/news/12023762/2013-sf-sting-captured-ross-ulbricht-silk-road-operator-pardoned-by-trump)).

At the January 2015 trial, FBI computer scientist Thomas Kiernan testified about the laptop, a Samsung 700Z running Ubuntu Linux ([PCWorld](https://www.pcworld.com/article/2873572/prosecutors-tighten-case-against-alleged-silk-road-mastermind.html)). Kiernan also testified ([Vice](https://www.vice.com/en/article/prosecutors-in-silk-road-trial-present-damning-evidence-from-ross-ulbrichts-computer/)) that a male-female FBI team faked a domestic spat behind Ulbricht, drawing Ulbricht up from the seat; agents grabbed the computer while it was open and unencrypted; Kiernan kept it active for hours so it would not lock; it held chat logs, journal entries, expense reports and an apparent backup of the Silk Road site; and a private PGP key in a `keys` folder matched the public key posted on Silk Road.

Ulbricht got two life sentences plus 40 years; President Trump pardoned Ulbricht in January 2025 ([KQED](https://www.kqed.org/news/12023762/2013-sf-sting-captured-ross-ulbricht-silk-road-operator-pardoned-by-trump)). Forensically, the case turned on capturing a running, decrypted system.

**Animation: Glen Park library, 1 October 2013 (simplified from trial reporting)**
1. The undercover agent, chatting as Cirrus, asks the site administrator to log in and check something.
2. Ulbricht logs in. The laptop is now unlocked, decrypted and showing the administrator's session.
3. A staged argument behind Ulbricht draws attention; agents move in and take the laptop out of reach before the lid can close. An agent photographs the screen.
4. Kiernan keeps the machine active for hours so it never relocks, then examines the decrypted contents: chats, journal, keys.

**Live or dead acquisition?** A *dead* acquisition images a powered-off disk through a write-blocker: clean, repeatable, but useless if the volume is encrypted and you hold no key. A *live* acquisition works on the running system: it can copy the decrypted file system and memory, but every action changes the machine a little.

Recognise encryption before you decide. Most volumes announce themselves near their start: NTFS writes `NTFS` at byte 3 of its boot sector; a BitLocker volume writes `-FVE-FS-` there instead (FVE: full volume encryption) ([libfsntfs notes](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20%28NTFS%29.asciidoc)); APFS shows `NXSB` even when its volumes are encrypted, because APFS encrypts per volume: check each volume superblock's `APFS_FS_UNENCRYPTED` flag ([Apple](https://developer.apple.com/support/downloads/Apple-File-System-Reference.pdf)). ext4 shows 0xEF53. Data that matches no known signature and looks random is a strong hint of encryption.

```
import sys
SIGS = [  # (offset, magic, meaning)
    (3,    b'NTFS    ', 'NTFS'),
    (3,    b'-FVE-FS-', 'BitLocker-encrypted volume'),
    (54,   b'FAT16   ', 'FAT16'),
    (82,   b'FAT32   ', 'FAT32'),
    (32,   b'NXSB',     'APFS container (volumes may be encrypted)'),
    (1080, b'\x53\xef', 'ext2/3/4 (superblock magic 0xEF53)'),
]
for path in sys.argv[1:]:
    with open(path, 'rb') as f:
        head = f.read(4096)
    kind = next((m for o, s, m in SIGS if head[o:o+len(s)] == s), 'unknown: check for encryption')
    print(f'{path:22} {kind}')
```
*what_volume.py: identify a volume by its signature. Run it on images or on a read-only device node.*

```
$ python what_volume.py usb_volume.img windows.img linux.img mac.img photo.jpg
usb_volume.img         FAT16
windows.img            NTFS
linux.img              ext2/3/4 (superblock magic 0xEF53)
mac.img                APFS container (volumes may be encrypted)
photo.jpg              unknown: check for encryption
```
*Real output on this course's test images. The last line shows the limit: a file that is not a volume also matches nothing.*

**A live acquisition plan, in order** (each step written in your notes with the time):

1. Prevent locking: keep the session active, do not close the lid, connect power.
2. Photograph the screen and what is running.
3. Capture memory (prereq tools), because keys and unlocked containers live there.
4. Copy the decrypted data you need: a logical image of mounted volumes, or a full image taken from the running system.
5. Record recovery keys if the law and your authority allow it.
6. Only then decide whether to shut down.

The ACPO guide's Principle 2 (ACPO: the Association of Chief Police Officers of England, Wales and Northern Ireland) applies directly: whoever must access original data has to be competent to do so and able to explain the relevance and implications of their actions ([ACPO v5](https://www.digital-detective.net/digital-forensics-documents/ACPO_Good_Practice_Guide_for_Digital_Evidence_v5.pdf)).

> **key:** Encryption turns *keep it running* into the first forensic step. If you arrive at a decrypted, unlocked machine, you may never get that state back.

**Quiz:** You arrive at a suspect's unlocked Windows laptop with a BitLocker-encrypted system drive. What should you avoid first?
A. Photographing the screen
B. Shutting it down to take a clean write-blocked image
C. Capturing memory
D. Connecting the power adapter

*Answer:* B. Shutting it down to take a clean write-blocked image. A powered-off BitLocker drive is unreadable without a key, so shutting down first can destroy the only decrypted view. Photographing, connecting power and capturing memory preserve state.

**Quiz:** A live acquisition inevitably changes the running system. Which ACPO principle governs this?
A. Principle 1: no action should change data that may be relied on in court, so live acquisition is forbidden
B. Principle 3: only a second examiner may access live systems
C. Principle 4: the investigation lead must perform the acquisition
D. Principle 2: the person accessing original data must be competent and able to explain the relevance and implications of their actions

*Answer:* D. Principle 2: the person accessing original data must be competent and able to explain the relevance and implications of their actions. Principle 2 covers the case where accessing original data is necessary. Principle 1 is the default, not a ban; Principle 3 requires an audit trail; Principle 4 puts overall responsibility on the person in charge.

## Lesson 15: Anti-forensics from the defender's side: what each trick leaves

**Anti-forensics** is any action meant to destroy, hide or falsify evidence. This lesson is written for the investigator: what each family of actions leaves behind and how a defender detects it. It deliberately contains no instructions for doing any of it.

The families, with their MITRE ATT&CK entries:

- **Deleting files** (T1070.004, File Deletion): the content and metadata traces of lessons 3 to 9 remain until overwritten, and the USN journal logs FILE_DELETE.
- **Wiping**: SP 800-86 describes wiping utilities that overwrite media or files with random or constant values. They work well against recovery of the wiped content, but the tool itself leaves execution traces (Prefetch, Amcache, process events) and the overwrite is itself recorded in the change journal (DATA_OVERWRITE).
- **Timestomping** (T1070.006): lesson 5's SI versus FN checks, BASIC_INFO_CHANGE records.

- **Clearing event logs** (now T1685.005, Clear Windows Event Logs): the prereq's event 1102 (audit log cleared) and a hole in the timeline.
- **Hiding data in NTFS attributes** (T1564.004): NTFS files can carry named *alternate data streams* (ADS) besides their main content (SP 800-86 gives `file.txt:Stream1` as the form). Forensic tools list all streams of each MFT record, so ADS are a standard check.
- **Slack and free space**: CyBOK notes that once you know data can be hidden in slack, it is relatively easy to examine, and doing so is a standard step.
- **Destroying recovery data** (T1490, Inhibit System Recovery): deleting Volume Shadow Copies, Windows' point-in-time volume snapshots, which otherwise give investigators older versions of files. ATT&CK lists many ransomware families that do this, and the built-in Windows tools involved, which is what defenders write detections against.
- **Deleting the USN journal**: possible for administrators; Microsoft notes it resets every file's USN to zero, an anomaly in itself.

**Animation: Every cleanup action leaves a different trace**
1. Five cleanup actions an intruder might take after a theft.
2. File deletion: USN FILE_DELETE records, free MFT records, Recycle Bin `$I` files, carvable content (on disks without TRIM).
3. Timestomping: SI versus FN mismatch, BASIC_INFO_CHANGE in the journal, the tool's own execution traces.
4. Clearing the Security log writes event 1102 and leaves a hole in the timeline. The SIEM copy, if logs were forwarded, is untouched.
5. Deleting shadow copies or the USN journal needs administrator rights and leaves process creation events with telling command lines. Detect those in real time.

**Detect it while it happens.** Destruction of recovery data is a strong signal for a SOC, because ordinary users rarely do it. The prereq chain taught Sigma (a generic rule format that converts to many SIEM query languages). The rule below fires on process creation events for shadow copy deletion through `vssadmin` or `wmic` (both named in ATT&CK T1490) or USN journal deletion through `fsutil` (whose `usn deletejournal` subcommand Microsoft documents).

```
title: Recovery and journal evidence being destroyed
status: experimental
description: Shadow copy deletion (ATT&CK T1490) or USN change journal deletion
logsource:
    category: process_creation
    product: windows
detection:
    shadows_vssadmin:
        Image|endswith: '\vssadmin.exe'
        CommandLine|contains|all: ['delete', 'shadows']
    shadows_wmic:
        Image|endswith: '\wmic.exe'
        CommandLine|contains|all: ['shadowcopy', 'delete']
    usn_journal:
        Image|endswith: '\fsutil.exe'
        CommandLine|contains|all: ['usn', 'deletejournal']
    condition: 1 of shadows_* or usn_journal
level: high
```
*A Sigma rule (parses with pySigma, the reference Sigma library). Tune it for backup software that deletes shadow copies legitimately. It covers three tools only: T1490 also lists diskshadow.exe, wbadmin.exe and bcdedit.exe, each needing its own selection.*

> **key:** The cleanup is evidence too. A 1102 event, a reset journal or deleted shadow copies at 14:35 tell you someone with administrator rights was covering tracks then, which often dates the intrusion better than anything they deleted.

**Predict:** An intruder cleared the Security event log on a server. Logs were forwarded to a SIEM every minute. What do you still have?

*Answer:* Nearly everything up to the clearing: the forwarded copies in the SIEM, which the intruder did not touch. On the server itself you also get event 1102 (who cleared it and when) in the fresh log, and the other channels (System, Sysmon, PowerShell) unless they were cleared too, each leaving its own trace.

This is why log forwarding is a preparation item in the prereq: it turns log clearing from destruction into an alert.

**Quiz:** Which observation is the strongest sign of deliberate anti-forensics rather than normal use?
A. Files in the Recycle Bin
B. Last-access times that are hours old
C. A Security log containing event 1102 shortly after an unusual administrator logon
D. Large free space on the disk

*Answer:* C. A Security log containing event 1102 shortly after an unusual administrator logon. Event 1102 records that the audit log was cleared, which ordinary users do not do, and timing next to an unusual admin logon raises it further. Recycle Bin items, lazy access times and free space are normal.

**Quiz:** Why does wiping a file often fail to hide that something was wiped?
A. Wiping tools are blocked by NTFS
B. The wipe overwrites the content but leaves traces such as the tool's execution artefacts and change journal records of the overwrite
C. Wiped data can always be recovered by carving
D. Windows keeps a copy of every wiped file in SRUM

*Answer:* B. The wipe overwrites the content but leaves traces such as the tool's execution artefacts and change journal records of the overwrite. SP 800-86 notes wiping is effective at preventing collection of the content itself, so carving does not undo it. But running a tool and rewriting a file leave execution and journal traces. SRUM stores usage statistics, not files.

## Lesson 16: Trusting your tools: Cellebrite, Signal (2021) and validation

Every forensic tool is a parser fed with data the suspect controlled. If the parser has bugs, the evidence can attack the examiner. *memory-safety-bugs* showed how crafted input exploits a parser; here the parser is the forensic suite.

**The case.** Cellebrite sells UFED, which extracts data from phones, and Physical Analyzer, which parses the extraction for browsing. On 21 April 2021 Signal published an analysis of both ([Signal](https://signal.org/blog/cellebrite-vulnerabilities/)). It reported:

- the FFmpeg libraries (an open-source media framework) bundled for media parsing had been built in 2012 and not updated since, despite over a hundred security updates to FFmpeg in that time;
- industry-standard exploit mitigations were missing;
- so a specially formatted file inside any app on a scanned phone could run code on the examiner's Cellebrite machine and alter its reports, past and future, with *no detectable timestamp changes or checksum failures*;
- the installer also bundled Apple-signed DLLs (shared libraries), which Signal suggested Apple might not have licensed.

The post gave no exploit details. Under the heading "The completely unrelated", it added that future versions of Signal would periodically fetch files that are never used inside the app, for a small share of long-active installs, because "they look nice, and aesthetics are important in software."

**The response.** A week later Cellebrite told customers it had released UFED 7.44.0.205 and Physical Analyzer 7.44.2 to address a recently identified security vulnerability, and that the Advanced Logical iOS extraction flow was now available in UFED only ([9to5Mac](https://9to5mac.com/2021/04/27/cellebrite-physical-analyzer-iphone/)).

**Why examiners should care.** Lesson 7 of the prereq taught you to hash evidence so you can prove it did not change. That protects the *input*. It says nothing about whether the tool's *output*, your report, is what the evidence says. If the analysis machine is compromised, the hashes still match while the report lies.

**Animation: How a crafted file could reach an examiner's report (per Signal)**
1. The phone contains an app file the suspect, or anyone who sent them data, controls.
2. The analysis suite parses every file, including media, with libraries that were years out of date.
3. A crafted file makes the parser run code on the analysis machine, which can alter reports without changing hashes or timestamps.
4. Defences: analyse on an isolated, rebuilt workstation; patch tools; cross-check key findings with a second tool and against the raw extraction.

**Validation is the discipline that answers this.** NIST's Computer Forensics Tool Testing (CFTT) programme, supported by the US Department of Homeland Security, publishes tool specifications, test procedures and test reports for categories including disk imaging, write blockers, deleted file recovery, file carving, mobile devices, Windows registry tools and SQLite ([NIST CFTT](https://www.nist.gov/itl/ssd/software-quality-group/computer-forensics-tool-testing-program-cftt)). SP 800-86 already pointed to CFTT for imaging tools in 2006.

In your own lab:

- validate each tool version against reference images with known answers (NIST's CFReDS portal publishes such data sets; [CFReDS](https://cfreds.nist.gov/));
- confirm key findings with a second, independent tool, and against the raw bytes;
- keep the analysis workstation isolated and rebuilt from a known state;
- record tool names and versions in your notes and report.

```
import struct, sys
from dissect.ntfs import NTFS                  # tool B: Fox-IT's NTFS parser
img = open(sys.argv[1], 'rb').read()
bps, spc = struct.unpack_from('<HB', img, 11)
mft = struct.unpack_from('<Q', img, 48)[0] * bps * spc

def si_created_ours(n):                        # tool A: our own minimal parser
    r = bytearray(img[mft + n*1024 : mft + (n+1)*1024])
    if r[:4] != b'FILE': return None
    uo, un = struct.unpack_from('<HH', r, 4)
    for k in range(1, un): r[k*512-2:k*512] = r[uo+2*k:uo+2*k+2]
    a = struct.unpack_from('<H', r, 20)[0]
    if struct.unpack_from('<I', r, a)[0] != 0x10: return None
    return struct.unpack_from('<Q', r, a + struct.unpack_from('<H', r, a+20)[0])[0]

fs = NTFS(open(sys.argv[1], 'rb'))
same = differ = missing = 0
for rec in fs.mft.segments():
    ours = si_created_ours(rec.segment)
    attr = rec.attributes[0x10]
    if not attr: continue
    if ours is None: missing += 1; continue      # tool A could not read it
    theirs = attr[0].creation_time_ns // 100 + 116444736000000000
    if ours == theirs: same += 1
    else: differ += 1; print('DIFFER at record', rec.segment)
print(f'{same} agree, {differ} differ, {missing} unreadable by tool A')
```
*cross_check.py: dual-tool verification. Our own minimal MFT parser (tool A) and Fox-IT's dissect.ntfs library (tool B) decode every SI creation time in the test image, and the script also counts records tool A could not read.*

```
$ python cross_check.py ntfs.bin
932 agree, 0 differ, 1364 unreadable by tool A
```
*Real output. The parsers agree on all 932 records both could read, but tool A missed 1,364 of the 2,296: it assumes the MFT is one contiguous run, and this image's $MFT is in three fragments. Counting what a tool skipped is part of validation.*

> **warn:** A matching hash proves the evidence did not change. It does not prove your tool read it correctly or that your report is untampered. Validation and independent cross-checks cover that gap.

**Quiz:** An examiner hashes a phone extraction before and after analysis and the hashes match. Why could the report still be wrong, per Signal's 2021 findings?
A. Code running on the analysis machine could alter reports without changing the extraction's hash
B. Hashes of phone extractions are unreliable
C. Matching hashes mean the extraction was empty
D. The phone may have changed after extraction

*Answer:* A. Code running on the analysis machine could alter reports without changing the extraction's hash. The hash covers the evidence input. Signal described malicious files that could alter Cellebrite reports with no detectable timestamp changes or checksum failures, i.e. the output, not the input.

**Quiz:** Which practice most directly addresses the risk that one tool misparses a crucial artefact?
A. Running the same tool twice
B. Using a newer computer
C. Hashing the report
D. Confirming the finding with an independent tool and against the raw data

*Answer:* D. Confirming the finding with an independent tool and against the raw data. A second, independent implementation is unlikely to share the first tool's bug, and checking the raw bytes removes tool interpretation. Running the same tool repeats the same error; hashing the report only shows it did not change later.

## Lesson 17: Evidence law and writing the expert report

Everything so far ends in a document that someone else must trust. NIST SP 800-86's reporting phase lists the factors ([SP 800-86](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf)):

- **Alternative explanations.** When an event has two or more plausible explanations, each deserves consideration; analysts should methodically try to prove or disprove each one.
- **Audience.** Law enforcement, system administrators and senior management need different levels of detail.
- **Actionable information.** New leads, and things that prevent future harm.

The report should also say what was done, and how tools and procedures were chosen.

**United States.** The Supreme Court's *Daubert versus Merrell Dow Pharmaceuticals* (1993), with *General Electric versus Joiner* (1997) and *Kumho Tire versus Carmichael* (1999), made trial judges gatekeepers of expert testimony, replacing the 1923 *Frye* test. CyBOK summarises the four Daubert criteria ([CyBOK](https://www.cybok.org/media/downloads/Forensics_v1.0.1.pdf)): the method yields testable, falsifiable predictions; it is preferably published in peer-reviewed literature; it has a known error rate; and it is generally accepted in the relevant community.

Federal Rule of Evidence 702, as amended in 2023, lets an expert testify only if the proponent shows it is *more likely than not* that the knowledge will help the court, rests on sufficient facts or data, comes from reliable principles and methods, and reflects a reliable application of them to the case; the committee note adds that each opinion must stay within what that application supports ([FRE 702](https://www.law.cornell.edu/rules/fre/rule_702)). Rule 902(14), added in 2017, makes data copied from a device self-authenticating when certified as verified by a process of digital identification, in practice a hash ([FRE 902](https://www.law.cornell.edu/rules/fre/rule_902)).

**England and Wales.** The ACPO Good Practice Guide for Digital Evidence ([v5](https://www.digital-detective.net/digital-forensics-documents/ACPO_Good_Practice_Guide_for_Digital_Evidence_v5.pdf)) sets four principles: (1) no action should change data that may later be relied on in court; (2) a person who must access original data must be competent and able to explain the relevance and implications of their actions; (3) an audit trail of all processes applied must be kept, such that an independent third party can repeat them and get the same result; (4) the person in charge of the investigation is responsible for adherence to the law and these principles.

The Forensic Science Regulator Act 2021 made the Regulator's code statutory, in force from 2 October 2023 ([v1](https://www.gov.uk/government/publications/statutory-code-of-practice-for-forensic-science-activities)), version 2 from 2 October 2025 ([v2](https://www.gov.uk/government/publications/forensic-science-activities-statutory-code-of-practice-version-2)). CyBOK notes the Law Commission proposed criteria building on Daubert.

**Animation: From bytes to an opinion a court can test**
1. Evidence received: what it is, its hash at acquisition, its custody. This is the foundation every later statement stands on.
2. Examination produces facts: "record 41's SI creation time reads 2019-03-01 09:00:00.0000000". Facts state what the data says, with the tool and version used.
3. Analysis turns facts into inferences: "the SI time was probably rewritten after May 2022". Each inference names the facts it rests on.
4. Alternative explanations are tested before any opinion: an installer restoring times? an archive extraction? Each is supported or ruled out, in writing.
5. The opinion states its limits: what is supported, how strongly, and what the evidence cannot show (who sat at the keyboard).

**A report skeleton that survives cross-examination.**

1. Instructions and the questions you were asked.
2. Evidence received: description, identifiers, hashes, custody.
3. Methods: procedures, tools and versions, validation of those tools.
4. Findings of fact, each traceable to an exhibit and a location (offset, record number, path).
5. Analysis and opinion, with the alternatives considered and why they were rejected.
6. Limitations: what was not examined, gaps such as a trimmed journal or a TRIM-enabled SSD.
7. Appendices: timelines, tool output, glossary for non-specialists.

Write so that ACPO Principle 3 holds: another examiner should be able to repeat every step from your notes and get the same result.

> **warn:** Artefacts identify accounts, devices and volumes, not people. The BTK disk said "Dennis" and a church; identity came from DNA. Write "the account dennis" or "a user of this profile", unless other evidence puts a person at the keyboard.

**Practise legally.** Examine only devices and images you own or are authorised to examine.

- Public disk images: [Digital Corpora](https://digitalcorpora.org/) and NIST's [CFReDS](https://cfreds.nist.gov/) publish training images and reference data.
- Open-source tools: [The Sleuth Kit and Autopsy](https://www.sleuthkit.org/), [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec), [Eric Zimmerman's tools](https://ericzimmerman.github.io/) for Windows artefacts, and the parsers used in this course.
- Challenge platforms: [CyberDefenders](https://cyberdefenders.org/) and [Blue Team Labs Online](https://blueteamlabs.online/) have disk and endpoint forensics labs; [TryHackMe](https://tryhackme.com/) has guided DFIR rooms.
- Rebuild this course's lab: make a small FAT image with a script, delete a file, and recover it three ways (directory entry, carving, and a second tool), then write a one-page report on it.

**Quiz:** Under the Daubert criteria as CyBOK summarises them, which question about a new carving tool matters most to admissibility?
A. Is it the most popular tool in the lab?
B. Was it written in a memory-safe language?
C. Has its method been tested, with a known error rate, ideally published and generally accepted?
D. Does it run on Windows?

*Answer:* C. Has its method been tested, with a known error rate, ideally published and generally accepted?. Daubert asks for testability, peer review, a known error rate and general acceptance. Popularity, language and platform are not criteria, though popularity can feed general acceptance.

**Quiz:** Your analysis shows a USB stick with VSN 1234-ABCD was mounted and a document on it was opened from the profile of user jsmith. Which sentence belongs in the opinion section?
A. J. Smith stole the payroll file
B. The jsmith profile opened payroll_export.csv from a removable volume with serial 1234-ABCD; this is consistent with, but does not by itself establish, J. Smith personally doing so
C. The USB stick belongs to J. Smith
D. No conclusions can be drawn from artefacts

*Answer:* B. The jsmith profile opened payroll_export.csv from a removable volume with serial 1234-ABCD; this is consistent with, but does not by itself establish, J. Smith personally doing so. The opinion should state what the artefacts support (an account and a volume) and its limits. Attributing the act to a person or ownership of the stick needs other evidence; saying nothing ignores real findings.

## Sources

- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response (2006)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf)
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics (2014)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-101r1.pdf)
- [CyBOK Forensics Knowledge Area v1.0.1 (Vassil Roussev)](https://www.cybok.org/media/downloads/Forensics_v1.0.1.pdf)
- [UEFI Specification 2.10, chapter 5: GUID Partition Table format](https://uefi.org/specs/UEFI/2.10/05_GUID_Partition_Table_Format.html)
- [Microsoft: FAT General Overview of On-Disk Format v1.02 (hosted copy)](https://www.cs.miami.edu/home/burt/learning/Csc521.071/docs/FatFormat.pdf)
- [Microsoft Learn: Master File Table](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)
- [Microsoft Learn: ATTRIBUTE_RECORD_HEADER structure](https://learn.microsoft.com/en-us/windows/win32/devnotes/attribute-record-header)
- [Joachim Metz (libyal): NTFS format notes](https://github.com/libyal/libfsntfs/blob/main/documentation/New%20Technologies%20File%20System%20%28NTFS%29.asciidoc)
- [Microsoft Learn: USN_RECORD_V2 structure](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2)
- [MITRE ATT&CK T1070.006: Timestomp](https://attack.mitre.org/techniques/T1070/006/)
- [Linux kernel documentation: ext4 index nodes](https://www.kernel.org/doc/html/latest/filesystems/ext4/inodes.html)
- [Apple File System Reference](https://developer.apple.com/support/downloads/Apple-File-System-Reference.pdf)
- [Microsoft Open Specifications: MS-SHLLINK ShellLinkHeader](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/c3376b21-0931-45e4-b2fc-a48ac0e60d15)
- [Joachim Metz (libyal): Jump lists format](https://github.com/libyal/dtformats/blob/main/documentation/Jump%20lists%20format.asciidoc)
- [Oleg Afonin, ElcomSoft: USB device forensics on Windows 10 and 11 (2026)](https://blog.elcomsoft.com/2026/02/usb-device-forensics-on-windows-10-and-11/)
- [Apple Platform Security: Data Protection classes](https://support.apple.com/guide/security/data-protection-classes-secb010e978a/web)
- [Oxygen: How a floppy disk exposed Dennis Rader, the BTK killer](https://www.oxygen.com/snapped/crime-time/floppy-disk-exposed-dennis-rader-btk-killer)
- [Vice: Silk Road trial evidence from Ross Ulbricht's computer (2015)](https://www.vice.com/en/article/prosecutors-in-silk-road-trial-present-damning-evidence-from-ross-ulbrichts-computer/)
- [KQED: the 2013 San Francisco sting that captured Ross Ulbricht (2025)](https://www.kqed.org/news/12023762/2013-sf-sting-captured-ross-ulbricht-silk-road-operator-pardoned-by-trump)
- [Signal: Exploiting vulnerabilities in Cellebrite UFED and Physical Analyzer (2021)](https://signal.org/blog/cellebrite-vulnerabilities/)
- [NIST: Computer Forensics Tool Testing Program (CFTT)](https://www.nist.gov/itl/ssd/software-quality-group/computer-forensics-tool-testing-program-cftt)
- [Federal Rules of Evidence, Rule 702 (Cornell LII)](https://www.law.cornell.edu/rules/fre/rule_702)
- [ACPO Good Practice Guide for Digital Evidence, version 5](https://www.digital-detective.net/digital-forensics-documents/ACPO_Good_Practice_Guide_for_Digital_Evidence_v5.pdf)
- [Fox-IT dissect: open-source NTFS, ext and APFS parsers whose test images this course uses](https://github.com/fox-it/dissect.ntfs)
