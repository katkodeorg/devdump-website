# Memory forensics

Acquire RAM and learn how Volatility 3 rebuilds processes from page tables and symbols. Then use a real image to find injected code, hidden processes, credential exposure, Beacon configs and Linux implants.

Security · Advanced · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/memory-forensics

Why it matters: GCFA and GREM test memory analysis; DFIR ads (9 of 9) name Volatility; existing IR course has one lesson.

Prerequisites: [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Walk page tables to translate a virtual address to a physical address, and explain what Volatility's layers and symbols do
- Choose an acquisition method for Windows, Linux, VMs and cloud, and explain smear and the footprint of the tool
- Find hidden or exited processes: compare list walks with pool scans, and explain every difference
- Triage malfind, hollowing and thread findings with VADs and with comparisons of kernel and PEB data
- Scope credential exposure from memory, and recognise LSASS access without extracting secrets
- Read a Cobalt Strike Beacon configuration from memory, and turn it into response actions
- Analyse Linux images with matching symbols, and build timelines from memory and state their limits

## Lesson 1: What only RAM knows: Duqu 2.0 and the case for memory

The incident response course gave memory one lesson: capture it first, run a few Volatility plugins, and look for injected code. Volatility is a framework that analyses memory images. This course goes inside that lesson. By the end, you should be able to take a memory image and explain how the tool turns raw bytes into processes. You should also be able to judge each finding the way the GCFA (GIAC Certified Forensic Analyst) exam expects a candidate to.

Here is a tiny example first. An intruder runs a backdoor that loads straight into a running process. The backdoor is never written to disk. You image the disk and find nothing. You read the logs and find a few odd logons.

Then you image RAM. The backdoor's code, its configuration, its network connections and the process it hides in are all there. They stay there only until the machine reboots.

**Case: Duqu 2.0 at Kaspersky (2015).** Kaspersky, a Russian security company, found an intrusion in several of its internal systems during a security sweep. It published its analysis on 10 June 2015. Kaspersky named the platform Duqu 2.0, an updated version of the 2011 Duqu malware.

Kaspersky's FAQ says the attack "didn't create or modify any disk files or system settings". The FAQ also says the platform "survives almost exclusively in the memory of infected systems, without need for persistence".

How can malware survive with no persistence? The technical paper explains the method. The attackers infected servers with high uptime. They re-infected any machine that a reboot cleaned. They pushed a small "basic" in-memory backdoor (about 500 KB) around the domain. Where they needed it, they deployed a full espionage platform (about 18 MB).

The attack at Kaspersky used a kernel zero-day: a bug that the vendor had not yet fixed. Its name is CVE-2015-2360. Microsoft patched CVE-2015-2360 on 9 June 2015.

The paper states the forensic consequence plainly. With Duqu 2.0, "one needs to grab memory snapshots of infected machines and then identify the infection in memory". A disk image of an infected machine would show almost nothing.

The paper also shows the attacker planning around the defender. The attacker wanted to survive a mass reboot, such as a power failure. So they placed drivers on a small number of Internet-connected machines. These drivers could tunnel traffic back in. For this reason, Kaspersky's FAQ recommended rebooting all computers at once, then changing all passwords. A reboot of machines one by one lets an infected neighbour re-infect them.

**Animation: Where each kind of evidence lives**
1. Two images of the same machine answer different questions. Memory holds the present: what is running and talking now.
2. Only memory shows processes, their threads and open handles as they were at capture time, including processes that never wrote a file.
3. Duqu 2.0's platform lived here: code inside processes, with no file on disk to scan or hash.
4. Memory also holds data that is encrypted on disk or on the wire: configurations, keys and decoded scripts.
5. The disk holds the past: files, logs and timestamps going back months. A full investigation needs both.

A second case shows that memory-only attacks are not exotic. In 2022, Volexity, a US incident response company, investigated two Confluence wiki servers. The attacker exploited a then-unknown bug (later CVE-2022-26134). The attacker then loaded an in-memory copy of BEHINDER, an open-source web server implant. An implant is malicious code that an attacker leaves on a system.

Volexity notes the trade-off: the implant writes nothing to disk, but "a reboot or service restart will wipe it out". Volexity found the exploit by analysing the memory and key files that it had collected. We return to this case in the Linux lesson.

> **key:** Memory-resident code trades persistence for stealth. The defender's answer has two parts. First, capture memory before anyone reboots, restarts a service or "cleans" the host. Second, treat the image as the only copy of that evidence.

**Quiz:** Kaspersky advised rebooting every computer in the network at the same moment to remove Duqu 2.0. Why at the same moment?
A. Because Windows updates install only during a simultaneous reboot
B. Because the malware's files on disk are deleted only on a cold boot
C. Because the malware lived only in memory and spread from infected machines to cleaned ones, so a staggered reboot lets it spread back
D. Because rebooting one at a time corrupts the domain controller

*Answer:* C. Because the malware lived only in memory and spread from infected machines to cleaned ones, so a staggered reboot lets it spread back. Duqu 2.0 had no persistence. It survived by re-infecting rebooted machines from the machines that were still infected. A reboot of every machine at once removes every in-memory copy together. The malware had no files to delete.

**Quiz:** You image only the disk of a server. An attacker used an in-memory web shell like BEHINDER on that server. What are you most likely to miss?
A. The implant's code and the commands it ran, because they existed only in the server process's memory
B. Nothing, because every web shell is written to the web root
C. Only the timestamps, which memory cannot hold anyway
D. The operating system version

*Answer:* A. The implant's code and the commands it ran, because they existed only in the server process's memory. An in-memory implant loads into the running server process and is never written to disk. Volexity found BEHINDER and the attacker's commands in process memory, not in files.

## Lesson 2: Virtual addresses, page tables and the DTB, walked by hand

A memory image is a copy of **physical** memory. For a raw image, byte 0 of the file is physical address 0. But every pointer inside the operating system is a **virtual** address. To follow one pointer, a tool must do what the CPU does: translate the address.

Here is a tiny example from the Volatility 3 documentation. The operating system's map says that virtual page 1 is physical page 9. The map of process 1 says that virtual page 1 is physical page 12. The virtual address is the same, but the data is different, because each process has its own map. Parts of the kernel appear in the map of every process.

The map is a tree of **page tables**. Memory is cut into fixed-size **pages**, usually 4 KB (4096 bytes). The Linux kernel documentation describes the levels:

- A page table entry (PTE) maps one virtual page to one physical page.
- A page middle directory (PMD) points to page tables.
- Higher directories point to PMDs.

Each entry holds a physical frame address in its upper bits. Each entry holds flags (present, writable, and so on) in its lower bits.

The physical address of the top table is the root of the tree. Windows stores this root address for each process in a kernel field named DirectoryTableBase. Analysts call the root address the **DTB**. Without the right DTB, a tool cannot translate a single kernel address.

The image in this lesson is real. The image is Lab 0 of [MemLabs](https://github.com/stuxnet999/MemLabs), a free set of educational, CTF-style memory challenges (CTF: capture the flag). The image comes from a 32-bit Windows 7 SP1 virtual machine that ran in VirtualBox. For this reason, the VBoxService and VBoxTray processes appear later.

The machine uses **PAE** (Physical Address Extension). PAE lets a 32-bit CPU address more than 4 GB with 64-bit table entries. On this image, `windows.info` printed `DTB 0x185000`, `IsPAE True` and `Kernel Base 0x82604000`.

PAE splits a 32-bit virtual address into four fields:

- 2 bits choose one of 4 entries in the page directory pointer table (PDPT).
- 9 bits choose one of 512 entries in a page directory (PD).
- 9 bits choose one of 512 entries in a page table (PT).
- 12 bits are the offset inside the 4 KB page.

$$
\mathtt{0x851A6610} = 2\cdot 2^{30} + 40\cdot 2^{21} + 422\cdot 2^{12} + \mathtt{0x610}
$$
*The virtual address of the cmd.exe process object in the image. The address splits into PDPT index 2, PD index 40, PT index 422 and page offset 0x610.*

**Animation: One PAE translation on the real image**
1. Start: virtual address 0x851A6610 split into its four fields. The DTB (0x185000) is the physical address of the PDPT.
2. Read 8 bytes at DTB + 2 x 8. The PDPT entry is 0x188001: bit 0 says present, the frame is at physical 0x188000.
3. Read entry 40 of that page directory: 0x3E6B3863. Present, and bit 7 (large page) is 0, so there is one more level.
4. Read entry 422 of the page table: 0x3D3A6863. Its frame is physical 0x3D3A6000.
5. Add the offset: physical 0x3D3A6610. That is exactly the offset psscan reports for cmd.exe. Simplified: real tools also handle paged-out and large pages.

```
import struct, sys
IMG = sys.argv[1]
DTB = 0x185000          # from windows.info
VA  = 0x851A6610        # cmd.exe EPROCESS, from windows.pslist

f = open(IMG, "rb")
def q(addr):            # read one 8-byte table entry at a physical address
    f.seek(addr); return struct.unpack("<Q", f.read(8))[0]
FRAME = 0x000FFFFFFFFFF000   # bits 12-51: physical frame address

i_pdpt = (VA >> 30) & 0x3    # 2 bits
i_pd   = (VA >> 21) & 0x1FF  # 9 bits
i_pt   = (VA >> 12) & 0x1FF  # 9 bits
off    = VA & 0xFFF          # 12 bits
print(f"VA {VA:#x}: pdpt[{i_pdpt}] pd[{i_pd}] pt[{i_pt}] offset {off:#x}")

pdpte = q(DTB + i_pdpt * 8)
print(f"PDPTE {pdpte:#018x} present={pdpte & 1}")
pde = q((pdpte & FRAME) + i_pd * 8)
print(f"PDE   {pde:#018x} present={pde & 1} large={(pde >> 7) & 1}")
if (pde >> 7) & 1:                      # 2 MB page: stop one level early
    pa = (pde & 0x000FFFFFFFE00000) | (VA & 0x1FFFFF)
else:
    pte = q((pde & FRAME) + i_pt * 8)
    print(f"PTE   {pte:#018x} present={pte & 1}")
    pa = (pte & FRAME) | off
print(f"physical {pa:#x}")
f.seek(pa); print("bytes", f.read(8).hex(" "))
```
*The script runs with Python 3 against the 1 GB Lab 0 image (python3 walk.py Challenge.raw). A raw image is a flat copy, so a physical address is a file offset. The output is below.*

```
VA 0x851a6610: pdpt[2] pd[40] pt[422] offset 0x610
PDPTE 0x0000000000188001 present=1
PDE   0x000000003e6b3863 present=1 large=0
PTE   0x000000003d3a6863 present=1
physical 0x3d3a6610
bytes 03 00 26 00 00 00 00 00
```
*Real output. The first bytes at the target are the header of a process object. In the symbol table of this kernel, type 3 is ProcessObject.*

A 64-bit x86 machine works the same way, with more levels. Four levels of 512-entry tables (9 bits each) plus a 12-bit offset cover 48-bit virtual addresses. Linux's [5-level paging documentation](https://docs.kernel.org/arch/x86/x86_64/5level-paging.html) describes a fifth level. The fifth level raises the limit of virtual address space from 256 TiB to 128 PiB (57 bits). Each table is one 4 KB page of 8-byte entries, and 4096 / 8 = 512. So every level uses a 9-bit index.

> **warn:** If the present bit of an entry is 0, the page is not in RAM. The page may be in the page file, compressed, or never used. In that case, the data is not in a raw image at all. Tools report such reads as invalid addresses or blank fields. An absent value is not evidence that something did not exist.

**Predict:** Process A and process B both use virtual address 0x00400000. Does translation through A's DTB and through B's DTB give the same physical address?

*Answer:* Usually not. Each process has its own page-table tree, so the same virtual address can map to different physical pages. A tool therefore needs the DTB of each process to read the memory of that process. For the same reason, Volatility builds a separate layer for each process. Shared pages (system DLLs, kernel space) are the exception: different maps can point at the same physical page.

**Quiz:** A tool translates kernel address 0x851A6610 but uses the wrong DTB. What happens?
A. It still gets the right answer, because kernel addresses never need translation
B. The image file becomes corrupted
C. The CPU in the analysis machine corrects the error
D. It follows the wrong tree of page tables, so it reads unrelated physical pages or finds entries marked not present

*Answer:* D. It follows the wrong tree of page tables, so it reads unrelated physical pages or finds entries marked not present. Translation depends entirely on the starting table. With the wrong root, every later lookup lands somewhere unrelated. The CPU of the analysis machine has no role when a tool reads an image.

**Quiz:** In the PAE split, why are the PD and PT indices 9 bits each?
A. Because Windows reserves 3 bits of every address
B. Each table is a 4 KB page holding 8-byte entries, so it has 512 entries, and 512 = 2^9
C. Because PAE pages are 9 KB
D. Because 9 bits is the size of a PID

*Answer:* B. Each table is a 4 KB page holding 8-byte entries, so it has 512 entries, and 512 = 2^9. A table has 4096 bytes and each entry has 8 bytes, so a table holds 512 entries. A choice of one entry from 512 needs exactly 9 bits.

## Lesson 3: Acquiring RAM: WinPmem, DumpIt, LiME, AVML and virtual machines

**Acquisition** is the copying of RAM into a file without destroying what you came for. The prerequisite course covered the order of volatility and chain of custody. Here, we look at how the tools work, what formats they write and where each one fails.

Here is a tiny example: the Lab 0 image itself. Its process list includes `DumpIt.exe` (PID 2412). DumpIt started from the user's desktop 3 seconds before the recorded system time of the image. DumpIt is a memory acquisition tool for Windows, created by Comae Technologies. Magnet Forensics, a digital forensics company, acquired Comae Technologies in 2022. Every live acquisition leaves a footprint like this: the tool is a process in the image that it creates.

**Windows.** [WinPmem](https://github.com/Velocidex/WinPmem) is an open-source acquisition driver. Velocidex now maintains WinPmem. The project left Rekall, Google's now retired memory forensics framework. The standalone `winpmem_mini_x64.exe` loads the right driver, writes a raw image and unloads the driver.

The README says that WinPmem has three independent reading methods. With three methods, one method should work even against kernel-mode rootkits (malware that hides inside the kernel). The README also says that the signed drivers have write support disabled. Acquisition needs kernel drivers because user programs cannot read physical memory.

Microsoft crash dumps are another source. Volatility 3 has layers for 32-bit and 64-bit Windows crash dump formats. So you can analyse a full crash dump like a raw image.

**Linux.** [LiME](https://github.com/504ensicsLabs/LiME) (Linux Memory Extractor) is a loadable kernel module. LiME writes to a file or over a TCP port. LiME offers three formats:

- `lime`: a header before each memory range records the address of that range.
- `padded`: zeros fill the gaps, starting from address 0.
- `raw`: LiME concatenates the ranges. The README warns that the original positions are likely lost, which makes most analysis impossible.

You must compile the LiME module for the exact running kernel.

[AVML](https://github.com/microsoft/avml) (Acquire Volatile Memory for Linux) comes from Microsoft. AVML is a static Rust binary that needs no compilation on the target. AVML has these properties:

- It reads from `/proc/kcore`, `/dev/crash` or `/dev/mem`.
- It writes LiME format (or Snappy-compressed pages).
- It can stream to a remote listener or Azure storage.
- It cannot acquire when the lockdown feature of the kernel is enabled.

**Animation: Four routes from RAM to an image**
1. On Windows a signed kernel driver reads physical memory; the user-mode program writes the image to external media.
2. On Linux, LiME runs inside the kernel and must match it exactly; AVML is one static binary that reads /proc/kcore or similar sources.
3. For a virtual machine, the hypervisor can save the guest's RAM without running anything inside the guest. Nothing in the suspect system sees it happen.
4. Every route ends the same way: an image plus its hash and notes (who, when, which tool, which version) on media the suspect never touched.

**Virtual machines.** When you suspend or snapshot a VMware guest, VMware writes the guest's RAM to a `.vmem` file. The VMware layer of Volatility 3 reads the `.vmem` file together with the matching `.vmss` or `.vmsn` file. The `.vmss` or `.vmsn` file holds the metadata that describes the layout of that memory. Volatility 3 also ships layers for QEMU suspend images and Xen core dumps. A capture from the hypervisor (the software that runs the virtual machines) runs no code inside a guest that may be compromised.

**Cloud.** A cloud disk snapshot contains no RAM. One documented route on AWS is [hibernation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html). EC2 tells the operating system to suspend to disk. EC2 saves the RAM contents to the EBS root volume, and you can then snapshot that volume.

Hibernation works only on instances launched with hibernation enabled, so plan it before an incident. Otherwise, run an acquisition tool inside the instance. The guest operating system itself performs hibernation. So, unlike a hypervisor snapshot, hibernation runs code inside the machine that you suspect.

```
# Windows, from the responder's drive E: (lab or authorised incident only)
E:\tools\winpmem_mini_x64.exe E:\case42\WKS-07\mem.raw

# Linux with AVML: static binary, no compilation on the host
sudo ./avml acquire /mnt/evidence/case42/web01.lime

# Linux with LiME: module built for this exact kernel, lime format
sudo insmod ./lime-$(uname -r).ko "path=/mnt/evidence/case42/web01.lime format=lime"

# Then, on the evidence drive, hash what you collected
sha256sum /mnt/evidence/case42/web01.lime > /mnt/evidence/case42/web01.lime.sha256
```
*Command forms from the WinPmem, AVML and LiME READMEs. Each command writes only to evidence media. Use these commands only on systems that you own or are authorised to examine.*

> **warn:** Every acquisition changes the system that it copies. The tool's process, its driver or module, and the memory that they allocate all land in the image. LiME's README even warns that its optional digest and compression features disturb more of the target's memory. Record the tool, version, command and time. With that record, you can separate the tool's footprint from the attacker's footprint.

**Quiz:** A responder runs LiME with format=raw on a server with several separate RAM ranges. Why does the LiME README advise against this format?
A. Raw concatenates the ranges and loses where each one sat in physical memory, so most analysis tools cannot translate addresses
B. Raw output is encrypted and needs a key
C. Raw is slower than every other format
D. Raw format skips the kernel's memory entirely

*Answer:* A. Raw concatenates the ranges and loses where each one sat in physical memory, so most analysis tools cannot translate addresses. Address translation needs physical positions. The lime format keeps a header for each range. The padded format fills the gaps with zeros. The raw format only joins the ranges together.

**Quiz:** You must capture RAM from a VMware guest you suspect has a kernel rootkit. Which option runs no code inside the guest?
A. Run WinPmem inside the guest
B. Copy the guest's pagefile from inside Windows
C. Take a disk snapshot of the guest's virtual disk
D. Suspend or snapshot the VM and collect the .vmem with its .vmss or .vmsn file from the host

*Answer:* D. Suspend or snapshot the VM and collect the .vmem with its .vmss or .vmsn file from the host. The hypervisor holds the guest's RAM and can save it without the guest's cooperation. A disk snapshot has no RAM. Anything that you run inside the guest is exposed to the rootkit.

## Lesson 4: An image is not a photograph: smear, footprint and checks

A camera captures a scene in one instant. A memory acquisition tool does not. The tool copies pages one after another, usually in ascending physical order, while the system keeps running. A page copied at second 2 and a page copied at second 40 describe different moments.

Here is a tiny example: a linked list of processes. The tool copies the page that holds process A. The "next" pointer of process A names process B. Before the tool reaches the page of B, B exits and the system reuses B's memory. The image now contains a pointer to something that is no longer a process. Nothing in the file is corrupt: the tool copied the inconsistency faithfully.

Analysts call this effect **smear**, or page smearing when page tables are affected. Andrea Oliveri and Davide Balzarotti of EURECOM, a French research institute, [measured it](https://arxiv.org/abs/2503.15065). They tracked every kernel write during acquisition. On their Linux dataset, page smearing affected user-space processes in 100% of the dumps. Page smearing affected kernel memory in 60% of the dumps. Every dump contained at least one inconsistent value.

Their conclusion: inconsistencies are very common and can undermine the reliability of memory analysis.

You can see the passage of time in the Lab 0 image. `windows.info` reports a `SystemTime` of 08:30:51 UTC. The plugin reads this value from a kernel page that the system updates continuously. Yet `windows.netscan` lists sockets created at 08:31:02 and 08:31:13.

The most likely explanation: DumpIt was still copying RAM. DumpIt copied the pages that hold those socket objects 11 and 22 seconds after the page that holds the clock. The script below lines up the real values.

```
from datetime import datetime
# Rows copied from Volatility 3 output on MemLabs Lab 0 (all UTC)
rows = [
    ("windows.info",    "2018-10-23 08:30:51", "SystemTime in the image"),
    ("windows.pslist",  "2018-10-23 08:29:16", "System (PID 4) created: boot"),
    ("windows.pslist",  "2018-10-23 08:30:04", "explorer.exe 324: user desktop"),
    ("windows.pslist",  "2018-10-23 08:30:18", "cmd.exe 2096, child of explorer"),
    ("windows.pslist",  "2018-10-23 08:30:48", "DumpIt.exe 2412: acquisition starts"),
    ("windows.netscan", "2018-10-23 08:31:02", "UDP socket, VBoxService 652"),
    ("windows.netscan", "2018-10-23 08:31:13", "UDP socket, VBoxService 652"),
]
t = lambda s: datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
sys_time = t(rows[0][1])
for src, ts, what in sorted(rows, key=lambda r: r[1]):
    d = (t(ts) - sys_time).total_seconds()
    flag = "  (after SystemTime)" if d > 0 else ""
    print(f"{ts[11:]}  {d:+5.0f}s  {src:15} {what}{flag}")
```
*Values copied from Volatility 3 output on MemLabs Lab 0. The script runs as shown with Python 3.*

```
08:29:16    -95s  windows.pslist  System (PID 4) created: boot
08:30:04    -47s  windows.pslist  explorer.exe 324: user desktop
08:30:18    -33s  windows.pslist  cmd.exe 2096, child of explorer
08:30:48     -3s  windows.pslist  DumpIt.exe 2412: acquisition starts
08:30:51     +0s  windows.info    SystemTime in the image
08:31:02    +11s  windows.netscan UDP socket, VBoxService 652  (after SystemTime)
08:31:13    +22s  windows.netscan UDP socket, VBoxService 652  (after SystemTime)
```
*Real output. Two objects in the image are younger than the image's own clock.*

**Animation: Acquisition takes time: Lab 0 (seconds after 08:29:00 UTC)**
1. Boot at 08:29:16; the user's desktop (explorer) starts at 08:30:04 and a command prompt at 08:30:18.
2. DumpIt starts at 08:30:48 and begins copying pages. The clock page is copied with the value 08:30:51.
3. Sockets created at 08:31:02 and 08:31:13 are in the image too: their pages were copied later. The image spans at least 22 seconds, not one instant.

Run these checks before you trust an image:

- **Hash** the image at collection and again before analysis (the custody rules from the prerequisite course).
- **Identify it**: `windows.info` (or `banners` on Linux) must find a kernel and plausible values. Look at the build, the processor count, and a system time near the collection notes.
- **Sanity-check structures**: a process list with zero entries points to smear or a failed acquisition. So do many processes with impossible times or parents. Oliveri and Balzarotti cite earlier reports of page-table errors in at least 20% of acquired images. They also cite reports of a corrupted image once every five acquisitions.
- **Cross-check** important findings with a second method (list walk and scan, as in lesson 6). Keep the collection log, so that you can explain the tool's own processes.

> **key:** Treat a memory image as many snapshots stitched together. A single odd pointer or timestamp may be smear. A finding that two independent methods agree on is evidence.

**Quiz:** An analyst finds that one process's "next" pointer leads to bytes that are not a valid process object. What is the most cautious reading?
A. It proves a rootkit unlinked the process
B. The image must be discarded
C. It may be smear from a process that exited during acquisition; confirm with an independent method before calling it tampering
D. The acquisition tool wrote fake data

*Answer:* C. It may be smear from a process that exited during acquisition; confirm with an independent method before calling it tampering. The tool copies pages at different moments, so a stale pointer is a normal smear effect. Malware can also unlink a process. That possibility is exactly why you compare the list walk with a scan.

**Quiz:** A socket's creation time in the image is 22 seconds later than the image's SystemTime. Which explanation fits best?
A. The socket was created by the analyst's machine
B. The clock page was copied before the page holding the socket, because acquisition took tens of seconds
C. Windows clocks run backwards during dumps
D. netscan converts times to local time

*Answer:* B. The clock page was copied before the page holding the socket, because acquisition took tens of seconds. SystemTime shows the moment when the tool copied its page, not the end of acquisition. Later pages can hold objects created after that moment.

## Lesson 5: Inside Volatility 3: layers, symbols, templates and automagic

**Volatility** is an open-source memory forensics framework written in Python. Its README calls it the world's most widely used framework for extracting artefacts (items of evidence) from RAM samples. In 2019 the Volatility Foundation released Volatility 3, a complete rewrite.

Volatility has four building blocks. If you know them, you can tell why a run succeeds, why it fails, and how far to trust a result.

Tiny example: `vol -f Challenge.raw windows.info` printed `layer_name 0 WindowsIntelPAE` and `memory_layer 1 FileLayer`. These are two stacked layers: the file at the bottom, and a PAE translation on top of the file.

The documentation defines the four parts like this:

- **Memory layers:** a layer is a body of data that you read by address. A *data layer* is the bottom layer (the image file). A *translation layer* maps its addresses onto a lower layer. The Intel layer does page-table walks. A LiME layer finds where each range sits in a LiME file, and a swap layer can supply pages from a page file. Layers form a directed graph, so a LiME file and a page file can both feed one Intel layer.
- **Templates and objects:** a template knows the size and member offsets of a structure, but holds no data. Place a template on a layer at an offset, and it becomes an object. You can read the object and follow its pointers.

- **Symbol tables:** a symbol table holds the names and types of kernel structures and globals, such as `_EPROCESS` and `PsActiveProcessHead`. Volatility stores symbol tables as JSON in the **ISF** (Intermediate Symbol File) format.
- **Automagic:** automagic is setup code that runs before a plugin. It stacks the layers and finds the DTB and the right symbols, so you do not have to.

**Animation: How one windows.pslist run is assembled**
1. Automagic starts with the file as a data layer and tries stacking translation layers on it until one works: here a PAE Intel layer with DTB 0x185000.
2. It scans the image for the kernel's debug record, which names the exact PDB file by GUID and age.
3. If no matching symbol table is cached, Volatility downloads the PDB from Microsoft's symbol server and converts it to ISF JSON.
4. The plugin receives a translated kernel layer and a symbol table, builds objects from templates and walks them.
5. Results come back as a TreeGrid, which the command line renders as a table or exports as CSV or JSON for other tools.

**Windows symbols** come from Microsoft. A **PDB** (program database) file is Microsoft's debug symbol file. Compilers store the debug information of an executable in the PDB, separately from the executable.

Volatility identifies the needed PDB by its GUID and age. If it has no match, Volatility downloads the PDB from Microsoft's Symbol Server and converts it. Our run stored `ntkrpamp.pdb/EDD3760CEE2B45D2A63BF8C26EE11FAF-2.json.xz`: the kernel's PDB name, GUID and age.

So Windows analysis usually works with no extra setup. For the same reason, an analysis workstation without Internet access needs a symbol pack prepared in advance.

**Linux and macOS symbols** must match the kernel **banner** of the image exactly, down to the compiler version and build time. Kernels built with different configurations lay out structures differently.

You build these symbols with [dwarf2json](https://github.com/volatilityfoundation/dwarf2json) from a kernel with debug information. The debug information is in DWARF, the standard debug-information format of Linux compilers. Distributions ship that debug kernel as a separate package, and they do not always keep old versions.

```
$ vol -q -f Challenge.raw windows.info
Variable	Value
Kernel Base	0x82604000
DTB	0x185000
Symbols	file:///.../symbols/windows/ntkrpamp.pdb/EDD3760CEE2B45D2A63BF8C26EE11FAF-2.json.xz
Is64Bit	False
IsPAE	True
layer_name	0 WindowsIntelPAE
memory_layer	1 FileLayer
NTBuildLab	7601.24260.x86fre.win7sp1_ldr.18
KeNumberProcessors	1
SystemTime	2018-10-23 08:30:51+00:00
```
*Real output from Volatility 3 Framework 2.28.2 on MemLabs Lab 0, shortened (the symbol path is abbreviated). The -q flag hides the progress bar.*

> **tip:** A plugin can fail with an unsatisfied requirement. Treat that failure as a layer or symbol problem first. The usual causes are:
> 
> - no kernel found (a bad or partial image)
> - no symbols (offline, or a Linux banner with no matching ISF)
> - an unsupported version
> 
> A newer framework release often adds support. Record the version you used in your notes.

**Quiz:** A Linux image analysis fails with no symbol table found. You have an ISF built from the same distribution's kernel version 5.15.0-91. But the banner of the image shows a different build date. What should you do?
A. Rename the existing ISF so that its banner matches
B. Use the ISF anyway, because the same version number means the same layout
C. Find the debug kernel that matches the banner exactly, and build its ISF with dwarf2json
D. Switch to the Windows plugins

*Answer:* C. Find the debug kernel that matches the banner exactly, and build its ISF with dwarf2json. Volatility requires an exact banner match, because structure layouts change with configuration and build. A forced near match produces wrong answers that look plausible.

**Quiz:** What does a translation layer do in Volatility 3?
A. It maps addresses on itself to addresses on a lower layer, for example virtual to physical by walking page tables
B. It converts the image to a different file format on disk
C. It translates plugin output into other languages
D. It downloads symbols from Microsoft

*Answer:* A. It maps addresses on itself to addresses on a lower layer, for example virtual to physical by walking page tables. Data layers hold bytes. Translation layers map addresses onto lower layers. The Intel layer, the LiME layer and the swap layer are all translation layers.

## Lesson 6: Finding processes: walking the list versus scanning for tags

Windows represents each process with an **EPROCESS** structure. Microsoft describes EPROCESS as the process object for a process. Microsoft does not document its layout for programmers (EPROCESS is an opaque structure). So tools rely on symbol files for the offsets.

Tiny example: the symbol table of the Lab 0 kernel gives these offsets. `UniqueProcessId` is at offset 0xB4, `ActiveProcessLinks` at 0xB8 and `CreateTime` at 0xA0. The parent's PID is at 0x140, and the 15-byte `ImageFileName` is at 0x16C. With those five numbers and the page-table walk from lesson 2, you can list processes yourself.

`ActiveProcessLinks` is a pair of pointers: Flink (forward) and Blink (backward). These pointers chain every live EPROCESS into a circular **doubly linked list**. The kernel global `PsActiveProcessHead` is the list head.

Each Flink points to the *links field* of the next process, not to its start. So you subtract 0xB8 to get back to the start of the EPROCESS. `windows.pslist` does exactly this. The script below does the same walk by hand on the real image, and finds the same 34 processes.

```
import struct, sys
from datetime import datetime, timedelta, timezone
f = open(sys.argv[1], "rb")
DTB, KBASE = 0x185000, 0x82604000          # windows.info
HEAD = KBASE + 0x14DD70                     # PsActiveProcessHead (from symbols)
PID, LINKS, PPID, CTIME, NAME = 0xB4, 0xB8, 0x140, 0xA0, 0x16C  # _EPROCESS

def phys(va):                               # PAE walk from the previous step
    rd = lambda a: (f.seek(a), struct.unpack("<Q", f.read(8)))[1][0]
    M = 0x000FFFFFFFFFF000
    pde = rd((rd(DTB + (va >> 30) * 8) & M) + ((va >> 21) & 0x1FF) * 8)
    if pde & 0x80:
        return (pde & 0x000FFFFFFFE00000) | (va & 0x1FFFFF)
    return (rd((pde & M) + ((va >> 12) & 0x1FF) * 8) & M) | (va & 0xFFF)

def read(va, n):
    f.seek(phys(va)); return f.read(n)
u32 = lambda va: struct.unpack("<I", read(va, 4))[0]

def filetime(va):
    ft = struct.unpack("<Q", read(va, 8))[0]
    return datetime(1601, 1, 1, tzinfo=timezone.utc) + timedelta(microseconds=ft // 10)

flink, seen = u32(HEAD), 0
while flink != HEAD:                        # circular list: stop back at the head
    ep = flink - LINKS                      # from the list entry back to the EPROCESS
    name = read(ep + NAME, 15).split(b"\0")[0].decode()
    if seen < 3 or name in ("cmd.exe", "DumpIt.exe"):
        print(f"{u32(ep + PID):>5} {u32(ep + PPID):>5} {name:15} {filetime(ep + CTIME):%H:%M:%S}")
    seen += 1
    flink = u32(flink)                      # Flink: next entry
print("processes on the list:", seen)
```
*A hand-made pslist for this one image. The offsets come from its symbol table. The 0x14DD70 offset of PsActiveProcessHead is relative to the kernel base.*

```
    4     0 System          08:29:16
  260     4 smss.exe        08:29:16
  340   332 csrss.exe       08:29:21
 2096   324 cmd.exe         08:30:18
 2412   324 DumpIt.exe      08:30:48
processes on the list: 34
```
*Real output: the same PIDs, parents and times as windows.pslist.*

A list has a weakness. Any code with kernel write access can **unlink** an entry: it points the Flink and Blink of the neighbours around the entry. The process keeps running, because the scheduler works with threads, not with this list. But list walkers no longer see the process.

`windows.psscan` does not trust the list. The kernel allocates its objects from **pools**. Each pool allocation carries a 4-byte **pool tag** that names its owner. Process objects use `Proc`. The psscan source searches for `Pro\xe3` and `Proc`. The first is `Proc` with the high bit of the last byte set.

psscan scans the physical image for the tag and validates the data that follows. It finds unlinked processes. It also finds exited processes whose memory Windows has not reused yet.

```
import mmap, struct, sys
f = open(sys.argv[1], "rb")
m = mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ)
TAG = b"Pro\xe3"            # "Proc" with the top bit set, as psscan searches
hits, procs, pos = 0, [], m.find(TAG)
while pos != -1:
    hits += 1
    win = m[pos: pos + 0x80]
    k = win.find(b"\x03\x00\x26\x00")   # process object header: Type 3, size 0x26
    if k != -1:
        ep = pos + k
        pid = struct.unpack("<I", m[ep + 0xB4: ep + 0xB8])[0]
        name = m[ep + 0x16C: ep + 0x17B].split(b"\0")[0].decode("latin-1")
        if 0 < pid < 65536 and name:
            procs.append((ep, pid, name))
    pos = m.find(TAG, pos + 1)
print("tag hits:", hits, " plausible processes:", len(procs))
for ep, pid, name in procs:
    if name in ("cmd.exe", "dwm.exe"):
        print(f"  physical {ep:#x}  pid {pid}  {name}")
```
*A rough psscan. It finds the tag, then looks nearby for a process object header (type 3, size 0x26) and reads the PID and name. The real psscan validates many more fields.*

```
tag hits: 40  plausible processes: 36
  physical 0x3d309030  pid 1992  dwm.exe
  physical 0x3d3a6610  pid 2096  cmd.exe
  physical 0x3d3bc030  pid 1992  dwm.exe
```
*Real output. windows.psscan also reports 36 rows, including two copies each of dwm.exe and VBoxTray.exe. The physical offset of cmd.exe matches the walk in lesson 2.*

**Animation: Unlinking hides a process from the walk, not from the scan**
1. Normal list: head, then 2096, then 5120, then 2412 (a simplified three-process list; PID 5120 is hypothetical, not in Lab 0).
2. Kernel-level malware rewrites 2096's Flink to point at 2412 (and 2412's Blink back at 2096). Process 5120 still runs.
3. pslist follows Flinks and never reaches 5120.
4. psscan reads every page looking for process pool tags and finds 5120's object anyway. In pslist but not psscan, or the reverse: explain every difference.

`windows.malware.psxview` (formerly `windows.psxview`) puts several views side by side. Its source says that it uses four methods from *The Art of Memory Forensics*, a standard reference book on the subject:

- the active process list
- the pool scan
- a scan of threads (thrdscan)
- the process table that csrss.exe keeps (csrss.exe is the Windows subsystem process)

On Lab 0, rows for the same process appear twice, because the list walk reports virtual offsets and the scan reports physical ones. There are also two extra copies of dwm.exe (Desktop Window Manager, which draws the desktop) and VBoxTray.exe (the VirtualBox helper inside the guest). These copies have identical PIDs and times. They are stale copies of live processes, not hidden ones. Differences need an explanation, not alarm.

> **warn:** Scanning finds what the list misses. It also finds things that are no longer true: exited processes and stale copies of live ones. A psscan-only entry with an exit time is history. The interesting case is a psscan-only entry with no exit time, whose PID is not in the list.

**Quiz:** psscan shows two entries for PID 1992 dwm.exe, with the same create time and different physical offsets. pslist shows one entry. What is the most likely explanation?
A. Two different processes share PID 1992
B. A rootkit cloned dwm.exe
C. pslist has a bug that drops processes
D. One is the live object and the other is a stale copy left in memory: one process, not a hidden twin

*Answer:* D. One is the live object and the other is a stale copy left in memory: one process, not a hidden twin. Windows does not run two live processes with the same PID. Identical PIDs and times at different physical offsets point to leftover memory. Scanners find leftover memory because they ignore whether memory is in use.

**Quiz:** Why must you subtract 0xB8 from each Flink when you walk ActiveProcessLinks?
A. Because Windows encrypts pointers with 0xB8
B. Each Flink points to the links field inside the next EPROCESS, which sits 0xB8 bytes after the start of that structure
C. Because 0xB8 is the size of a page header
D. Because PIDs are stored 0xB8 bytes before each list

*Answer:* B. Each Flink points to the links field inside the next EPROCESS, which sits 0xB8 bytes after the start of that structure. Embedded list entries point at each other, not at the structures that contain them. To reach the other fields of the structure, you step back by the offset of the links field.

## Lesson 7: Know normal: the process tree, command lines and the PEB

Most findings in memory are comparisons with normal. A `svchost.exe` is ordinary. A `svchost.exe` whose parent is `explorer.exe` is not ordinary, and neither is one that runs from a user's Downloads folder. You learn normal from clean images.

Lab 0 is a benign Windows 7 machine, built as a beginner CTF (capture the flag) challenge. From a command prompt, a user ran a small Python script (the puzzle), then the acquisition tool. Nothing malicious ran, so Lab 0 serves as a baseline.

Tiny example from its `windows.pstree`: `wininit.exe` (388) is the parent of `services.exe` (484), `lsass.exe` (492) and `lsm.exe` (500). Every one of the ten `svchost.exe` processes has parent 484, services.exe.

**Animation: Lab 0's real process tree (abridged)**
1. System (PID 4) starts the session manager smss.exe. Its per-session children have exited, so csrss and wininit show a parent PID (332) found in neither pslist nor psscan.
2. wininit.exe starts services.exe and lsass.exe. An lsass.exe with any other parent, or a second lsass.exe, would be a red flag.
3. Every svchost.exe here is a child of services.exe and has a -k service-group argument. That pattern is the baseline.
4. User activity hangs off explorer.exe: cmd.exe and the acquisition tool DumpIt. Both are explained by the collection notes.

Some plugins give the next layer of detail:

- **windows.cmdline** prints the command line of each process. On Lab 0 every svchost has one: `C:\Windows\system32\svchost.exe -k DcomLaunch`, `-k RPCSS`, `-k netsvcs` and so on.
- **windows.dlllist** lists the DLLs that a process has loaded, with base address and path. The list for DumpIt has 15 modules. One is the program itself, run from the user's Desktop. The other 14 are DLLs, all from `C:\Windows\system32` (the listing writes the folder in two letter cases).

- **windows.malware.ldrmodules** compares three DLL lists that the loader (the Windows code that loads DLLs) keeps: load order, memory order and initialisation order. It compares them with the real memory regions that map files. A DLL that is mapped in memory but missing from the lists is a classic sign of hiding or manual loading.
- **windows.cmdscan** and **windows.consoles** recover typed commands and console output from conhost.exe memory. Volatility 3 2.28.2 does not support them on this Windows 7 build. But the MemLabs walkthrough (Volatility 2) recovers a Python command run from the Lab 0 prompt.

Where do the command line and DLL lists come from? They come from the **PEB** (Process Environment Block). The PEB is a structure in the process's *own* user-mode memory. Microsoft documents the PEB as containing process information. Volatility's cmdline plugin reads `ProcessParameters.CommandLine` from the PEB.

The PEB lives in user memory, so the process itself (or anything injected into it) can rewrite the PEB. Volatility's hollowprocesses source says so directly: the image base in the PEB "is writable by process malware". The EPROCESS, in kernel memory, is much harder to change. So defenders compare the two. `windows.malware.pebmasquerade` detects process name spoofing by comparing EPROCESS data with PEB data.

> **key:** Kernel-side data (EPROCESS, and the VADs of the next lesson) is data that the process cannot easily edit. User-side data (PEB, loader lists, command line) is data that the process can edit. When the two sides disagree, believe the kernel side. Then ask why someone changed the user side.

**Predict:** A process named svchost.exe in the image has parent explorer.exe and no -k argument. It runs from `C:\Users\ana\AppData\Roaming`. Which single detail would you report first, and why?

*Answer:* All three details break the baseline, but the parent is the strongest. In the clean image, services.exe starts every svchost.exe. The missing -k argument and the user-profile path then support the parent finding. Next steps: run dlllist and malfind on that PID, run netscan for its sockets, and find the matching file on disk.

**Quiz:** Why is a command line read from the PEB weaker evidence than a field read from EPROCESS?
A. The PEB is compressed and loses characters
B. Windows copies EPROCESS to disk at every boot
C. The PEB sits in the process's own user memory, so code running in that process can rewrite it
D. The PEB exists only on Linux

*Answer:* C. The PEB sits in the process's own user memory, so code running in that process can rewrite it. Anything that runs in user mode inside the process can edit its PEB, including the command line and image path. A change to kernel structures needs kernel access.

**Quiz:** ldrmodules shows a memory region that maps a DLL file. The DLL is absent from all three loader lists. What does that suggest?
A. Something may have loaded or hidden the DLL outside the normal loader, so investigate the region and its file
B. The DLL is a normal system DLL, and you can ignore it
C. The image is from Linux
D. The process exited before capture

*Answer:* A. Something may have loaded or hidden the DLL outside the normal loader, so investigate the region and its file. The normal loader records each DLL in its lists. A file-backed mapping with no list entries means that something bypassed or edited the lists. Unlink-to-hide and manual mapping both look like this.

## Lesson 8: VADs and malfind: finding code that has no file

The kernel tracks every range of a process's user memory with a **VAD** (virtual address descriptor). Each process has its own tree of VADs. Each VAD records the start and end addresses of its range and the initial protection. It also records whether the range is private (allocated by the process) or a mapped file.

The protection is one of the [memory protection constants](https://learn.microsoft.com/en-us/windows/win32/memory/memory-protection-constants): `PAGE_READONLY`, `PAGE_READWRITE`, `PAGE_EXECUTE_READ`, `PAGE_EXECUTE_READWRITE` and so on. Normal code comes from mapped image files (EXEs and DLLs). Windows maps these files with `PAGE_EXECUTE_WRITECOPY`.

Tiny example: a 4 KB private region that is executable and writable, and not backed by any file. Legitimate programs rarely need such a region. Injected code usually does.

Its documentation says that `windows.malware.malfind` (formerly `windows.malfind`) lists process memory ranges that potentially contain injected code. Its source applies this rule to each VAD:

1. The protection must include EXECUTE and WRITE. (Newer versions also flag an EXECUTE-only region whose pages are marked dirty. Dirty means written after mapping.)
2. Then the VAD must be private memory with the short VAD tag `VadS`. Or it must be mapped memory whose protection is not `PAGE_EXECUTE_WRITECOPY`.
3. Skip the VAD if it is all zeros or entirely paged out.
4. Print the first 64 bytes as hex and disassembly. Add a note if they start with `MZ` (a PE header).

**Animation: malfind's decision for one VAD (simplified from the source)**
1. Lab 0, explorer.exe, VAD 0x3FE0000 to 0x3FE1FFF (two pages). Read its protection.
2. EXECUTE and WRITE are both present, so the first test passes and the function continues.
3. Private memory with tag VadS: it is not backed by any file.
4. Not empty, so malfind reports it with its first 64 bytes.
5. Result: a hit. The bytes are short repeating instructions, not a PE. Real output; the region is benign as far as we know, which is the next point.

```
PID  Process         Start VPN  End VPN    Tag   Protection
324  explorer.exe    0x2f20000  0x2f20fff  VadS  PAGE_EXECUTE_READWRITE
324  explorer.exe    0x3fe0000  0x3fe1fff  VadS  PAGE_EXECUTE_READWRITE
1292 SearchFilterHo  0x710000   0x74ffff   VadS  PAGE_EXECUTE_READWRITE

0x3fe0000: b0 00 eb 70 b0 01 eb 6c b0 02 eb 68 b0 03 eb 64 ...
```
*Real windows.malfind output on the clean Lab 0 image, shortened. It shows three hits, no MZ header and no known-bad code.*

Three hits on a clean machine is normal. Some memory is legitimately executable and writable, for example:

- memory from just-in-time compilers (which create machine code while a program runs)
- small code stubs ("trampolines") that programs create at run time
- some heaps

malfind gives a list of places to look, not a list of infections.

Check each hit like this:

- **What is at the start?** An `MZ` header, or a jump into an otherwise empty region, is far more suspicious than padding or data.
- **How big is it, and does it fit the process?** A 4 KB stub in explorer is common. A 300 KB private executable region in notepad is not.
- **Dump and scan it.** Extract the region, and apply the YARA rules and static analysis from the malware course.
- **Who touched it?** Look for threads that start inside the region (next lesson). Also look for other processes that hold handles with write access to this process.
- **Compare with a baseline** image of the same build.

> **warn:** A clean malfind result also proves little. These rules will not match code injected into an EXECUTE_READ region with a properly mapped file. They will also miss code that hides its pages while it sleeps (lesson 12). Use malfind together with the other views, never alone.

**Quiz:** malfind reports a 1 MB private PAGE_EXECUTE_READWRITE region in notepad.exe. The first bytes of the region are MZ. Which is the best next step?
A. Ignore it, because malfind always has false positives
B. Dump the region, scan it with YARA, parse it as a PE, and check for threads that start inside it
C. Delete notepad.exe from the disk image
D. Re-acquire memory until the region disappears

*Answer:* B. Dump the region, scan it with YARA, parse it as a PE, and check for threads that start inside it. A large executable private region that starts with a PE header, inside a simple program, is a strong lead. Extract the region and analyse it. Threads that start there would confirm that the code runs.

**Quiz:** Why does malfind not report code regions from normally loaded DLLs?
A. Because DLLs are never executable
B. Because malfind only scans the kernel
C. Because the loader encrypts DLLs in memory
D. They are mapped image files with PAGE_EXECUTE_WRITECOPY protection, which the malfind rule excludes

*Answer:* D. They are mapped image files with PAGE_EXECUTE_WRITECOPY protection, which the malfind rule excludes. Image mappings get EXECUTE_WRITECOPY. malfind looks for private executable memory, or for a mapping with some other protection. Normal loading does not create either of these.

## Lesson 9: Hollowing, reflective loading and how memory gives them away

Two injection families matter most in memory work. Both run code inside a process that looks legitimate. Both also leave traces on the kernel side that disagree with the story on the user side.

**Process hollowing** (ATT&CK T1055.012) works like this, per MITRE ATT&CK, a public catalogue of attacker techniques:

1. The attacker creates a process in a suspended state.
2. The attacker unmaps or overwrites its original image.
3. The attacker writes new code into the process.
4. The attacker points the main thread at that code and resumes the thread.

The process keeps its trusted name and path.

**Reflective code loading** (T1620): the attacker allocates and runs code directly in a process's memory. The code does not load from a file path on disk. So no DLL file appears in the loader's normal records.

Tiny example: `svchost.exe` starts suspended, and the attacker replaces its image. Task Manager shows svchost, but the code that runs is something else.

**Animation: Normal process versus hollowed process: what the kernel still records**
1. Normal: the PEB's image base, the kernel's section base and the main thread all point at one VAD that maps the real file with EXECUTE_WRITECOPY.
2. Hollowed: new code lives in a private executable region. The thread now starts there, in memory backed by no file.
3. Many samples also rewrite the PEB's image base to match. Now the PEB (user side) and EPROCESS (kernel side) disagree.
4. Some variants unmap the original image entirely, so no VAD starts at the section base, or the VAD there has an unexpected protection. Each is a separate check.

Volatility 3 turns each disagreement into a plugin check. We read these rules from the plugin source:

- **windows.malware.hollowprocesses** reports a process when the PEB's ImageBaseAddress does not match the EPROCESS SectionBaseAddress. It also reports when no VAD starts at the executable's base, or when the initial protection of that VAD is not `PAGE_EXECUTE_WRITECOPY`.
- **windows.malware.suspicious_threads** reports threads that started in a VAD that no file backs, or in a VAD with an unexpected protection.
- **windows.malware.ldrmodules** and **malfind** come from the last two lessons. Reflective DLLs typically show as private executable regions that start with `MZ` and are absent from the loader lists.
- **windows.malware.processghosting** looks for processes whose image file has a mark for deletion. Process ghosting is a related trick: the file that a process came from no longer exists.

On Lab 0, `windows.malware.hollowprocesses` printed only its header: no hits. A clean baseline is worth recording too.

> **tip:** Pair memory with telemetry. EDR (endpoint detection and response) sensors and Sysmon (a Microsoft tool that logs system activity) record the endpoint behaviour behind hollowing at run time. That behaviour includes a process created suspended, memory writes from one process into another, and thread context changes. Memory confirms what finally ran. Telemetry shows who did it and when.

**Quiz:** hollowprocesses reports that a process's PEB ImageBaseAddress differs from its EPROCESS SectionBaseAddress. Why does that mismatch matter?
A. Code in the process can write the PEB, but the kernel keeps the section base in kernel memory. So a mismatch suggests that someone replaced the image and edited the PEB
B. It means that the process is 32-bit on a 64-bit system
C. It shows that someone deleted the image file from disk
D. It is normal for every service

*Answer:* A. Code in the process can write the PEB, but the kernel keeps the section base in kernel memory. So a mismatch suggests that someone replaced the image and edited the PEB. The two values normally agree. Hollowing techniques often rewrite the PEB on the user side to hide the swap. The value on the kernel side does not follow that change.

**Quiz:** A thread in lsass.exe started at an address inside a private VAD that maps no file. Which ATT&CK techniques does this start address fit, and what do you do next?
A. Normal LSASS start-up; no action
B. A disk failure; check SMART data
C. Process injection or reflective loading; dump the VAD, check malfind and ldrmodules for it, and find who opened lsass with write access
D. Kerberos ticket renewal; check the domain controller

*Answer:* C. Process injection or reflective loading; dump the VAD, check malfind and ldrmodules for it, and find who opened lsass with write access. Threads normally start in mapped image code. A start inside private memory that no file backs is the footprint of injected or reflectively loaded code. In lsass, this finding is urgent.

## Lesson 10: Handles, mutexes, sockets and registry hives in memory

A process acts on the system through **handles**. A handle is an entry in the process's handle table. It points to a kernel object, such as a file, registry key, other process, thread, event or mutex. Each handle records the **granted access**, a bit mask of what the holder may do.

Tiny example from Lab 0, `windows.handles --pid 2096` (cmd.exe):

- Handle 0x8 is a File object, `\Device\HarddiskVolume2\Users\hello`, the prompt's current directory.
- Handle 0x3c is a Thread object for TID 2100 of PID 2096, the prompt's own thread.
- Several handles are Key objects under `MACHINE\SYSTEM\CONTROLSET001\CONTROL\NLS`. These keys hold language settings that every console reads.

Defenders search handles for three things:

- **Process handles to sensitive processes.** A handle to lsass.exe that includes `PROCESS_VM_READ` (0x0010) lets the holder read the memory of lsass.exe (next lesson).
- **Mutexes** (mutants in kernel terms). A mutex is a named lock, and malware often uses one to avoid running twice. The mutex name of a known family is a precise indicator. `windows.mutantscan` scans for mutant objects.
- **Files and keys** that an unknown process has open: its working files, persistence keys and staged archives.

**Network objects.** `windows.netscan` scans memory for TCP and UDP endpoint objects. It prints local and remote addresses, state, owning PID and, for many objects, a creation time. Like psscan, netscan can find closed connections whose objects remain. On Lab 0 it found only listeners and unconnected UDP sockets. System owned ports 445 and 139, svchost 716 owned port 135, and lsass.exe listened on 49154.

**Animation: From a process to the objects it holds**
1. Each EPROCESS points to its handle table. windows.handles walks it and resolves every entry to an object, a type and a name.
2. Real entries for cmd.exe: its working directory (File), a registry key it read (Key) and its own thread (Thread).
3. A malware sample would add its own mutex here. A known mutex name, found by handles or mutantscan, is a high-confidence indicator.
4. Sockets are found by scanning for endpoint objects; each records its owning process, which links network evidence back to a PID.

**Registry in memory.** Windows stores the registry in **hive** files, and the loaded hives sit in kernel memory. On Lab 0, `windows.registry.hivelist` lists SYSTEM, SOFTWARE, SAM, SECURITY, DEFAULT and the BCD boot store, among others. It also lists the NTUSER.DAT and UsrClass.dat of user `hello`.

`windows.registry.printkey` reads a key from these hives. Plugins such as `windows.registry.userassist` and `windows.shimcachemem` decode execution artefacts that the registry and caches in memory hold. ShimCache is the artefact that the prereq course met on disk.

Memory can show keys with changes that Windows has not yet flushed to the hive file. Memory can also show keys of hives that a disk image would show only in their saved state.

```
Proto  LocalAddr  LocalPort  ForeignAddr  State      PID  Owner
TCPv4  0.0.0.0    445        0.0.0.0      LISTENING  4    System
TCPv4  10.0.2.15  139        0.0.0.0      LISTENING  4    System
TCPv4  0.0.0.0    135        0.0.0.0      LISTENING  716  svchost.exe
TCPv4  0.0.0.0    49154      0.0.0.0      LISTENING  492  lsass.exe
UDPv4  0.0.0.0    5355       *            -          1192 svchost.exe
```
*Real windows.netscan rows from Lab 0 (a few of 45). There are no established connections: no process was talking out at capture time.*

> **key:** Every network row in memory names its owning process. Every handle names its holder. That pairing turns a list of artefacts into an attribution inside the host: this PID talked to that address, and this PID opened that process.

**Quiz:** netscan shows a TCP connection to 203.0.113.50:443 in state CLOSED. Its owner PID is in psscan but not in pslist, and has an exit time. What does this evidence tell you?
A. Nothing: closed connections are always false positives
B. The analyst's workstation made the connection
C. The PID is still running and hidden
D. A process that has since exited made that connection. Its objects survived in memory, so hunt the address and investigate the process's history

*Answer:* D. A process that has since exited made that connection. Its objects survived in memory, so hunt the address and investigate the process's history. Scanners recover objects that are no longer in use. An exit time means that the process ended normally or that something killed it. The connection and the process are still evidence of what happened.

**Quiz:** Why might a registry value found in memory differ from the same value in the hive file on disk?
A. The disk version is always encrypted
B. Windows holds changes in memory and writes them to the hive file later, so memory can hold newer values
C. Windows never loads registry hives into memory
D. Memory stores only deleted keys

*Answer:* B. Windows holds changes in memory and writes them to the hive file later, so memory can hold newer values. The loaded hive in kernel memory is the live copy. Windows updates the file on disk when the system flushes, so recent changes may exist only in RAM.

## Lesson 11: Credential artefacts: what memory exposes and how to scope it

The Windows course explained why attackers want LSASS. LSASS keeps credential material for signed-in users so that they get single sign-on. A memory analyst asks a different question: **whose credentials were exposed on this machine, and did anyone take them?** The answer decides which passwords to reset and which accounts to watch.

Tiny example: an image from a jump server shows sessions from three admins and one service account during the intrusion window. Those four accounts are in scope for resets, even before you know whether anything read LSASS.

Where credential material lives in a Windows image, at the level a defender needs:

- **lsass.exe process memory**: material for interactive and cached logons. Security packages (the authentication DLLs loaded in LSASS) handle this material.
- **Registry hives in memory**: SAM (local accounts) and SECURITY (cached domain logons, LSA secrets). Lab 0's hivelist shows both loaded.
- **With Credential Guard**: Microsoft's documentation says the NTLM hashes and Kerberos ticket-granting tickets move into an isolated LSA process, `LSAIso.exe`. Virtualization-based security protects that process, and the rest of the operating system cannot access it. Microsoft also notes what stays exposed: credentials typed for NTLM authentication, and Kerberos service tickets.

Volatility includes plugins that decode some of this material. This course does not cover them. Scoping needs to know *that* material was present, not what it was.

Signs in memory that someone took credentials:

- **A handle to lsass.exe with read access.** On clean Lab 0, only four processes hold a Process handle to lsass: System, csrss.exe, wininit.exe and lsass itself. Any other holder with `PROCESS_VM_READ` (0x0010) in its [access mask](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights) is a lead. `PROCESS_ALL_ACCESS` includes that right.
- **Dump files.** `windows.filescan` lists file objects in memory. A `.dmp` file named after lsass, or one from an unexpected tool, matters.
- **An unexpected DLL in lsass.** Security Support Provider DLLs load into LSASS at start-up and see passwords. Adding one is ATT&CK [T1547.005](https://attack.mitre.org/techniques/T1547/005/). Lab 0's lsass loads msv1_0, kerberos, wdigest, tspkg, pku2u, schannel and credssp, among the 59 modules in its DLL list. Compare against a baseline of the same build.
- **Injected code in lsass**: malfind and suspicious_threads results in PID 492 (here) deserve top priority.

**Animation: Lab 0: who holds a Process handle to lsass.exe (handle count)**
1. Real windows.handles result on the clean image: four handles from System, one each from csrss and wininit, three from lsass to itself.
2. Hypothetical compromised host: one extra process (say taskmgr.exe, or a renamed tool) holds a handle with VM_READ. That one bar is the finding.

**Case: Ivanti VPN intrusion, 2023 to 2024.** Volexity reports on an attacker that it tracks as UTA0178. After entry through the VPN appliance, the attacker used stolen credentials to log into workstations and servers. On those systems, the next step was to "dump the memory of the LSASS process to disk using Task Manager". The attacker exfiltrated the output to extract more credentials offline.

No attack tool was necessary: Task Manager is part of Windows. ATT&CK [T1003.001](https://attack.mitre.org/techniques/T1003/001/) describes LSASS memory dumping in general.

If you capture memory during or soon after such a dump, the image may show two things. One is a Task Manager process with a handle to lsass. The other is a .dmp file object. Once Task Manager closes, its handle is gone.

> **key:** Scope by exposure, not only by proof of theft. Every account with a session or cached logon on a compromised host goes on the reset list. Memory adds who touched LSASS and how. That detail tells you whether the attacker could also have reached accounts that were not logged on.

**Quiz:** In Lab 0, only System, csrss, wininit and lsass hold handles to lsass. In a case image, rundll32.exe holds a Process handle to lsass with access 0x1fffff. Why does that handle matter?
A. 0x1fffff means the handle is closed
B. Any handle to lsass is normal
C. 0x1fffff is PROCESS_ALL_ACCESS, which includes PROCESS_VM_READ, so rundll32 could read LSASS memory
D. It means rundll32 is a protected process

*Answer:* C. 0x1fffff is PROCESS_ALL_ACCESS, which includes PROCESS_VM_READ, so rundll32 could read LSASS memory. PROCESS_ALL_ACCESS grants every right, including VM_READ. An unexpected holder with that access is a direct lead for credential theft.

**Quiz:** A host had Credential Guard enabled. Which statement matches Microsoft's documentation?
A. LSAIso.exe isolates NTLM hashes and Kerberos TGTs, but Credential Guard does not protect credentials typed for NTLM authentication or Kerberos service tickets
B. Credential Guard removes all credentials of every kind from memory
C. Credential Guard has no effect on LSASS
D. Credential Guard stores passwords on disk instead of in memory

*Answer:* A. LSAIso.exe isolates NTLM hashes and Kerberos TGTs, but Credential Guard does not protect credentials typed for NTLM authentication or Kerberos service tickets. Credential Guard narrows exposure, but it does not remove it. Scope still includes service tickets and anything typed in, so resets and monitoring remain necessary.

## Lesson 12: Cobalt Strike Beacon in memory: finding and reading its configuration

The malware course introduced Cobalt Strike, the commercial adversary simulation platform. Attackers widely abuse its implant, Beacon, in cracked copies. In an intrusion, a Beacon's **configuration** is the most valuable thing in memory. The configuration names:

- the C2 servers to block
- the sleep time and jitter that shaped its traffic
- the programs named in its spawn-to settings
- a numeric watermark value

Tiny example: a malfind hit lands in a `rundll32.exe` region. A YARA rule for Beacon matches inside that region. A config parser prints `C2Server 203.0.113.50,/updates` and `SleepTime 60000`. You now have a block, a hunt and a timing signature.

Defender tools describe how Beacon stores its configuration. SentinelOne's open-source [CobaltStrikeParser](https://github.com/Sentinel-One/CobaltStrikeParser) parses Beacon configurations from PE files, URLs or memory dumps. Its source defines the format as a sequence of settings. Each setting has four parts, all big-endian:

- a 2-byte setting number
- a 2-byte type (1 short, 2 int, 3 string or blob)
- a 2-byte length
- the value

The whole block uses a single-byte XOR key: 0x69 for version 3 and 0x2E for version 4. Setting 1 is BeaconType, 2 Port, 3 SleepTime, 5 Jitter, 8 C2Server, 37 Watermark.

Setting 1 always comes first, with type 1 and length 2. So an encoded v4 configuration always starts with the same bytes. The parser uses those bytes to find the configuration in a memory dump. It also searches for the decoded start (00 01 00 01 00 02), since a configuration in memory is not always still encoded.

Didier Stevens, a security researcher who publishes free analysis tools, maintains another set of blue-team tools. These include [1768.py](https://blog.didierstevens.com/programs/cobalt-strike-tools/) for the same job.

```
import struct
# Synthetic, defanged blob in the documented Beacon v4 layout:
# entries of (setting id, type, length, value), big-endian, XORed with 0x2e.
SHORT, INT, STR = 1, 2, 3
def entry(sid, typ, val):
    if typ == SHORT: v = struct.pack(">H", val)
    elif typ == INT: v = struct.pack(">I", val)
    else:            v = val.encode().ljust(32, b"\0")
    return struct.pack(">HHH", sid, typ, len(v)) + v
plain = (entry(1, SHORT, 8) + entry(2, SHORT, 443) + entry(3, INT, 60000)
         + entry(5, SHORT, 20) + entry(8, STR, "203.0.113.50,/updates")
         + entry(37, INT, 123456789) + b"\0\0")
blob = bytes(b ^ 0x2E for b in plain)          # what sits in memory
print("in memory:", blob[:12].hex(" "))

NAMES = {1: "BeaconType", 2: "Port", 3: "SleepTime", 5: "Jitter",
         8: "C2Server", 37: "Watermark"}
data, i = bytes(b ^ 0x2E for b in blob), 0     # undo the single-byte XOR
print("decoded:  ", data[:12].hex(" "))
while i + 6 <= len(data):
    sid, typ, ln = struct.unpack(">HHH", data[i:i + 6])
    if sid == 0: break                          # end of the settings
    raw = data[i + 6:i + 6 + ln]
    val = raw.rstrip(b"\0").decode() if typ == STR else int.from_bytes(raw, "big")
    print(f"  {sid:>2} {NAMES.get(sid, '?'):10} {val}")
    i += 6 + ln
```
*A toy parser on a synthetic, defanged configuration (documentation-only IP, made-up watermark). We built it with the layout that CobaltStrikeParser's source describes. It encodes nothing that runs.*

```
in memory: 2e 2f 2e 2f 2e 2c 2e 26 2e 2c 2e 2f
decoded:   00 01 00 01 00 02 00 08 00 02 00 01
   1 BeaconType 8
   2 Port       443
   3 SleepTime  60000
   5 Jitter     20
   8 C2Server   203.0.113.50,/updates
  37 Watermark  123456789
```
*Real output. BeaconType 8 is HTTPS in the parser's table. Sleep is in milliseconds, and jitter is a percentage.*

**Animation: Decoding the first setting of a v4 configuration**
1. The bytes as they sit in process memory. The repeating 2e makes them look like noise to a string search.
2. XOR every byte with 0x2E (v4). 0x2E XOR 0x2E is 0, and 0x2F XOR 0x2E is 1.
3. Bytes 0 to 1: setting number 1 (BeaconType). Bytes 2 to 3: type 1, a short.
4. Bytes 4 to 5: length 2. Bytes 6 to 7: the value, 8, which the parser maps to HTTPS. Then the next setting starts.

Why the configuration is not always readable: Fortra's documentation says that the default **sleep mask** obfuscates Beacon in memory while Beacon sleeps, and unmasks it to work. A memory image taken mid-sleep may hold a masked Beacon. The configuration and code of that Beacon do not match signatures. Didier Stevens publishes `cs-analyze-processdump.py` for exactly this case: beacons that use a sleep mask to XOR-encode their writable memory while they sleep.

Some evidence still helps:

- The masking code itself must stay readable to run.
- The thread that sleeps still has a start address (suspicious_threads).
- The process still owns its sockets.
- Network evidence (the regular check-ins from the malware course) points to the PID.

To scan a process's memory with YARA in Volatility, use `windows.vadyarascan`. That plugin needs yara-python or yara-x installed.

> **tip:** Write down what the configuration gives you as response actions:
> 
> - Block and hunt the C2 hosts and URIs.
> - Search proxy logs for the user agent and the sleep pattern.
> - Search the memory or EDR of other hosts for the spawn-to programs.
> - Give the watermark and other values to your threat intelligence team to compare across intrusions.
> 
> A config without actions is trivia.

**Quiz:** You find the bytes 2e 2f 2e 2f 2e 2c at the start of a block in a rundll32.exe region. What is the most likely reading?
A. A Cobalt Strike version 4 Beacon configuration: XOR 0x2E gives setting 1, type 1, length 2
B. A PE header
C. A Linux ELF file
D. Random data; config blocks have no fixed start

*Answer:* A. A Cobalt Strike version 4 Beacon configuration: XOR 0x2E gives setting 1, type 1, length 2. Decoded with 0x2E, the bytes are 00 01 00 01 00 02: setting 1 (BeaconType), type short, length 2. Parsers search for that fixed start.

**Quiz:** Your YARA rules for Beacon match nothing in an image. But netscan shows rundll32.exe with regular HTTPS connections to a rare host. What fits Fortra's documentation?
A. Beacon never runs in rundll32.exe
B. YARA cannot read memory images
C. Sleep masks delete the network objects
D. The sleep mask may have masked the Beacon at capture time, so absence of a match is not absence of Beacon

*Answer:* D. The sleep mask may have masked the Beacon at capture time, so absence of a match is not absence of Beacon. The default sleep mask obfuscates Beacon while it sleeps. Pivot to the process's threads, sockets and unmasked code. Consider a second capture, and use tools built for masked process dumps.

## Lesson 13: Linux memory: banners, task lists, bash history and kernel checks

Linux memory analysis uses the same ideas as Windows, with different structures. Each process (and thread) is a `task_struct`. `linux.pslist` walks the task list, starting at the kernel symbol `init_task`. `linux.psscan` scans memory for task structures. Both plugins work like their Windows counterparts.

Symbols are usually the hard part. Here is a tiny example from the Volatility 3 Linux tutorial, which uses a CTF image. The image is the "Getdents" challenge from the 2020 teaser CTF of Insomni'hack, a Swiss security conference. In that image, the `banners` plugin found **two** different kernel versions: `4.15.0-42-generic` once and `4.15.0-72-generic` four times.

Leftover copies of old kernel files can hold banners too. The ISF must match the banner of the running kernel exactly.

```
$ python3 vol.py -f memory.vmem banners
Offset      Banner
0x141c1390  Linux version 4.15.0-42-generic ... #45-Ubuntu SMP Thu Nov 15 ...
0x63a00160  Linux version 4.15.0-72-generic ... #81-Ubuntu SMP Tue Nov 26 ...

$ python3 vol.py -f memory.vmem linux.boottime
Boot Time  2022-02-10 06:50:16.450008 UTC

$ python3 vol.py -f memory.vmem linux.bash
PID   Process  CommandTime                  Command
1733  bash     2020-01-16 14:00:36.000000   uname -a
1733  bash     2020-01-16 14:00:41.000000   chmod +x meterpreter
1733  bash     2020-01-16 14:00:42.000000   sudo ./meterpreter
```
*Output from the Volatility 3 Linux tutorial for that CTF image, shortened. Meterpreter is the in-memory payload of Metasploit, an open-source penetration testing framework from Rapid7. Here it is part of the challenge story.*

Notice two clocks that disagree. The bash history times are in January 2020, but the boot time is in February 2022. The tutorial prints both times without comment. When two clocks in one image disagree by two years, find the reason before you use either clock. Timestamps from memory need the same cross-checking as any other timestamps.

`linux.bash` recovers history from the heap (the memory area for data created at run time) of running bash processes. So the plugin can find commands even when bash never wrote the `.bash_history` file. It can also find them when someone deleted that file.

Other plugins worth knowing, all in the current release:

- `linux.malware.malfind`: finds mappings that are read-write-execute, executable with no file, or executable with pages written after mapping.
- `linux.lsmod` reads the module list. `linux.malware.hidden_modules` carves memory for kernel modules missing from the module list. `linux.malware.modxview` combines them.
- `linux.malware.check_syscall` checks for system call table hooks.
- `linux.ebpf` covers eBPF (extended Berkeley Packet Filter: small sandboxed programs that run in the kernel).
- `linux.malware.check_creds` checks whether any processes share credential structures.

**Animation: Volexity, Confluence 2022: what memory showed (Linux server)**
1. Volexity believes one unauthenticated exploit request per server against what became CVE-2022-26134 loads a malicious class into the Java process's memory.
2. The in-memory implant (BEHINDER) runs commands: the Java process spawns bash, which spawns Python, which spawns an interactive bash.
3. Volexity had collected memory. Process trees from it showed the web server's unusual children, all running as root.
4. Heap regions of the Python and bash processes held the typed commands and their output; heap strings about Java classes and methods identified the implant as BEHINDER.

Volexity's write-up describes the method step by step. First, Volexity spotted the suspicious Python and bash children of the web server. Then it extracted the memory regions that mapped the **heap** of each process. For web servers, the heap holds HTTP requests and responses. For shells, the heap holds the commands that attackers typed and their output.

Volexity then reported the bug to Atlassian on 31 May 2022. The bug became CVE-2022-26134. Volexity also noted that the attacker tried to make forensic analysis harder by altering web access logs. But web requests stored inside the memory samples still helped Volexity rebuild the activity.

> **warn:** Linux images fail more often than Windows images because of symbols. Before an incident, build or collect ISF files for the kernels you run. The volatility3-symbols project publishes some pre-generated ISF files. Also record `uname -a` at collection, so you know which banner to match. The `-u` (`--remote-isf-url`) option lets Volatility search an online ISF index. The `--offline` option stops all downloads.

**Quiz:** The banners plugin shows two different kernel versions in one image. Which one must your ISF match?
A. The first one printed
B. The banner of the running kernel, which you confirm from collection notes such as uname -a
C. The oldest one
D. Either; Volatility merges them

*Answer:* B. The banner of the running kernel, which you confirm from collection notes such as uname -a. Old banners can survive in memory from earlier kernels or cached files. Volatility needs the exact banner of the running kernel. So record uname -a when you collect.

**Quiz:** Why can linux.bash find commands that are not in the user's .bash_history file?
A. It decrypts the history file
B. It reads the kernel's audit log
C. It replays the terminal's keystrokes from the network
D. It reads the history in the heap of the running bash process, which exists before (and even without) bash writing the file

*Answer:* D. It reads the history in the heap of the running bash process, which exists before (and even without) bash writing the file. Bash keeps the history of each shell in its own memory. The file on disk is a separate copy. Bash may never have written that copy, or someone may have deleted it. Memory holds the live history.

## Lesson 14: Timelines from memory: what carries a time, and merging it

The prereq course built a super timeline from disk and logs. Memory adds times that the disk does not hold:

- when each running process and thread started
- when sockets were created
- when a session began
- the system time at capture

Here is a tiny example. In Lab 0, pslist gives cmd.exe a create time of 08:30:18 and DumpIt a create time of 08:30:48. Explorer started both programs. Compare these times with the Prefetch and event log entries on disk for the same programs. The memory times confirm (or contradict) the disk story to the second.

Sources of time in a Windows image, by plugin:

- **windows.pslist / psscan**: process create and exit times (from EPROCESS).
- **windows.threads / thrdscan**: thread create and exit times. An injected thread created minutes after its process started stands out.
- **windows.netscan**: creation times for many socket objects.
- **windows.sessions**: which user session started each process.
- **windows.registry.userassist**, **windows.shimcachemem**: execution artefacts decoded from the registry and cache in memory.
- **windows.info**: `SystemTime`, the clock at the moment that page was copied.

`timeliner` runs all relevant plugins that provide time information, per its description. Then it orders the results by time. With `--create-bodyfile`, it also writes `volatility.body` to merge into a disk timeline. The body file is pipe-separated, with these fields: MD5, name, inode, mode, UID, GID, size, then access, modify, change and creation times.

In Volatility 3 2.28.2, trust the body file, not the printed table. The table stamps rows with the times of other objects.

**Animation: Lab 0: timeliner rows versus the processes behind them**
1. pslist on its own: 34 processes with 21 distinct create times, for example cmd.exe at 08:30:18 and DumpIt at 08:30:48.
2. A full timeliner run (over 14,000 rows) prints 476 PsList rows: in Volatility 3 2.28.2 every row collected so far is printed again after each later plugin, so each process appears 14 times.
3. Those 476 rows carry only 5 distinct created times, and cmd.exe's 08:30:18 is not one of them: each pass copies one object's times onto every row. Use the deduplicated body file, and check rows against the plugins.

```
# Volatility 3: run every time-bearing plugin; -o sets where volatility.body goes
mkdir -p mem_tl
vol -q -f Challenge.raw -o mem_tl timeliner --create-bodyfile > /dev/null

# 2.28.2 writes most body lines many times: drop exact duplicates
sort -u mem_tl/volatility.body > mem.body     # 14,275 lines become 1,424

# The last field is the creation time in Unix seconds
grep -i -E 'cmd.exe|DumpIt' mem.body | head
# |PsList - Process: 2096 cmd.exe (2233099792)|0|0|0|0|0|0|0|0|1540283418

# Then merge mem.body with the disk super timeline from the prereq course
```
*Run on Lab 0 with Volatility 3 2.28.2. Its timeliner table and CSV copy the times of one object onto many rows (see the figure). The body file keeps the times that belong to each object. Rows with identical descriptions merge, so confirm key rows with the plugin itself.*

Rules for memory times:

1. **Know what each time means.** A thread's create time is not the time when the code inside the thread was written there. A socket's creation time is not the time when data flowed.
2. **Remember smear** (lesson 4): objects in the image can be younger than its SystemTime.
3. **Convert and record zones.** Volatility prints UTC. Before you merge with local-time logs, check the host's zone and clock offset in the collection notes.
4. **Expect gaps.** Exited processes may be gone. A timeline from memory covers hours or days of uptime, not months.

> **key:** Memory gives you the start times of what is running now, and a few remnants of what ran before. Disk gives you the long history. A timeline becomes solid where the two overlap. Example: a process in memory whose start time matches a Prefetch run and a 4688 event. A 4688 event is the Windows Security log event for a new process.

**Quiz:** A thread in explorer.exe was created at 10:42. Explorer itself started at 08:05, and malfind flags the region where the thread starts. What does the thread time add?
A. Nothing; thread times are random
B. It proves explorer was restarted at 10:42
C. It dates when the injected code started running, so you can match it against other events around 10:42
D. It is the time the image was acquired

*Answer:* C. It dates when the injected code started running, so you can match it against other events around 10:42. The thread was created long after its process began, and it starts in a flagged region. So the thread time dates the injection. Look for what happened shortly before 10:42 on this host and its neighbours.

**Quiz:** Why must you deduplicate and filter timeliner output before reading it?
A. Several plugins report the same objects, and some report several times per object, so raw rows overstate and repeat events
B. Because timeliner output is encrypted
C. Because duplicates mean the image is corrupt
D. Because body files cannot be sorted

*Answer:* A. Several plugins report the same objects, and some report several times per object, so raw rows overstate and repeat events. pslist and psscan both list every process. In Volatility 3 2.28.2, timeliner also prints earlier rows again after each later plugin. In a full run, PsList gave 476 rows for 34 processes. Run alone, it gave 34 rows. Group the rows by object and keep the source plugin.

## Lesson 15: Anti-forensics against memory analysis, and the cross-view answer

Attackers who expect memory analysis try to make the image lie. As a defender, you need to know the categories of tricks. For each category, you need the view that still tells the truth. This lesson explains how analysts catch each trick. It does not explain how to perform any of them.

The general answer is **cross-view analysis**: get the same fact from two places that one change cannot alter together. Here is a tiny example from lesson 6. Unlinking a process changes the list, but not the pool allocation. So pslist and psscan disagree. The disagreement is the evidence.

**Animation: Hiding trick (rows) versus the view that still sees it (columns)**
1. Each 1 marks a view that still exposes the trick. No single view covers every row, which is why analysts run several.
2. Unlinking defeats the list walk; the pool scan and the thread scan still find the process (psscan, psxview).
3. Rewriting the PEB and hollowing fool user-side views; comparing with EPROCESS, VADs, loader lists and thread start addresses exposes them (pebmasquerade, hollowprocesses, ldrmodules, malfind, suspicious_threads).
4. Hooks are checked against the kernel's own tables and clean system call stubs (ssdt, unhooked_system_calls, check_syscall); a module scan can also find the hiding driver (modscan versus modules).
5. Sleep masking still leaves threads and sockets in the image; blocked acquisition can only be answered outside it: a hypervisor snapshot, a second capture, network evidence or EDR telemetry.

The categories, with defender checks:

- **Rootkits** (ATT&CK T1014) hide processes, files, connections and drivers by intercepting or modifying the system's own reporting. Checks: compare list versus scan for processes (psxview) and for modules (`windows.modscan` versus `windows.modules`; on Linux `hidden_modules`, `modxview`). Also check for hooks in the system call table and in kernel callbacks (`windows.callbacks`). For the system call table, `windows.ssdt` lists the kernel's system call table. `windows.malware.unhooked_system_calls` checks the system call stubs of ntdll.dll in each process. On Linux, use `linux.malware.check_syscall`.

- **Masquerading in user space**: edited PEBs, renamed images, and DLLs hidden from loader lists. Checks: compare the kernel-side view with the user-side view (lessons 7 to 9).
- **Memory-only code that hides between uses**: sleep masking (lesson 12). Checks: threads, sockets, and repeat captures at different times.

- **Interfering with acquisition**: tampering with the APIs or drivers that an acquisition tool relies on. WinPmem answers with three independent reading methods. The methods were chosen so that one of them should work against kernel-mode rootkits. For virtual machines, the strongest answer is to capture memory from the hypervisor, outside the reach of the guest.
- **Keeping data out of RAM**: pages that are paged out are not in a raw image. Volatility can combine a page file with the image through a swap layer. So collect the page file too when you can.
- **Destroying the evidence**: attackers who expect analysis also wipe logs. Volexity saw this in the Ivanti case (next lesson). The response is the same as for Duqu 2.0: capture memory early, before restarts and before the attacker knows you are looking.

Note that ATT&CK has moved the log-clearing techniques. Clear Windows Event Logs is now T1685.005. Clear Linux or Mac System Logs is now T1685.006.

> **warn:** Every hiding trick must leave the hidden thing working. Working things touch the kernel: they have threads, memory, handles and sockets. Look for the part that the attacker could not change without breaking their own code.

**Quiz:** A driver appears in windows.modscan but not in windows.modules. What is the most useful interpretation?
A. modscan is always wrong
B. The driver may have been unloaded or unlinked from the module list; check for an unload record, its memory and any hooks pointing into it
C. The driver belongs to the analysis machine
D. It proves the image was taken from a hypervisor

*Answer:* B. The driver may have been unloaded or unlinked from the module list; check for an unload record, its memory and any hooks pointing into it. Like psscan, modscan finds structures regardless of the list. A driver that only the scan finds is either history (unloaded) or hidden. Hooks into its memory, or callbacks that it registered, decide which.

**Quiz:** Which capture method gives the best chance against a kernel rootkit that interferes with acquisition inside a virtual machine?
A. Running the same acquisition tool twice inside the guest
B. Copying the guest's pagefile
C. Rebooting the guest into safe mode first
D. Taking the guest's memory from the hypervisor, outside the guest

*Answer:* D. Taking the guest's memory from the hypervisor, outside the guest. The hypervisor holds the guest's RAM and does not depend on the guest's kernel. Rebooting destroys the evidence. A rootkit can interfere with tools inside the guest.

## Lesson 16: Case: Ivanti Connect Secure, and a memory-first workflow

**Ivanti Connect Secure, December 2023 to January 2024.** In the second week of December 2023, Volexity detected suspicious lateral movement on a customer's network. It also found webshells being placed on internal and external web servers. Volexity suspected a zero-day but lacked evidence. Working with Ivanti, Volexity obtained **disk and memory images** of the customer's Ivanti Connect Secure (ICS) VPN appliance.

Volexity writes that it "analyzed one of the collected memory samples and uncovered the exploit chain used by the attacker". The chain joined two zero-days for unauthenticated remote code execution:

- CVE-2023-46805 (authentication bypass, CVSS 8.2)
- CVE-2024-21887 (command injection, CVSS 9.1)

From the memory sample, Volexity could recreate proof-of-concept exploits. It published on 10 January 2024. It attributed the activity to UTA0178, which it believed to be a Chinese nation-state-level actor.

Why memory was decisive, from the same report:

- The exploit requests did not appear in the appliance's logs, even with unauthenticated request logging enabled. So "you cannot tell from logs if the server is being exploited."
- In at least one case, the attacker cleared logs and disabled further logging.
- The attacker modified legitimate components and added entries meant to evade Ivanti's Integrity Checker Tool. Some files run from `/tmp` were no longer on disk.

Volexity combined memory and disk forensics with the Integrity Checker Tool results to find the malicious files. Its advice for a compromised appliance:

1. Do not simply wipe and rebuild.
2. First collect logs, snapshots, and memory and disk images.
3. Then hunt for lateral movement from the device.

**Animation: Ivanti case as Volexity reported it (weeks from 4 Dec 2023)**
1. Second week of December 2023: Volexity's network monitoring sees lateral movement and webshells being placed on web servers.
2. Volexity and the customer obtain memory and disk images from the VPN appliance through Ivanti. Logs alone could not show the exploit. Bar lengths are approximate: the report gives no dates for these steps.
3. Analysis of a memory sample reveals the chain of two zero-days. Volexity publishes on 10 January 2024 (week 5), naming both CVEs.

**A memory-first workflow** that ties the course together:

1. **Collect** before anything restarts. Collect memory with the right tool for the platform (lesson 3), the page file if possible, then disk. Hash and log everything.
2. **Identify and verify** the image: `windows.info` or `banners`, symbols, and a sane process list (lessons 4 and 5).
3. **Processes**: pslist, psscan, psxview, pstree, cmdline. Explain every difference and every odd parent (lessons 6 and 7).
4. **Code**: malfind, hollowprocesses, suspicious_threads, ldrmodules. Dump what they flag and scan it with YARA (lessons 8 and 9).
5. **Connections and objects**: netscan, handles, mutants, registry (lesson 10).
6. **Credentials in scope**: sessions, handles to lsass, dump files, lsass DLLs (lesson 11).
7. **Implant configs**, where you have identified a family (lesson 12).
8. **Timeline and anti-forensics checks** (lessons 14 and 15). Then feed IOCs (indicators of compromise) back into containment and the hunt.

**Practise legally on public training images.** Never practise on a system unless you own it or have written permission to examine it.

- [MemLabs](https://github.com/stuxnet999/MemLabs): six Windows memory challenges plus a walkthrough (Lab 0, used in this course). Its walkthrough uses Volatility 2. Redo it with Volatility 3.
- The [Volatility 3 Linux tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html), which walks through a CTF Linux image.
- [CyberDefenders](https://cyberdefenders.org/) and [Blue Team Labs Online](https://blueteamlabs.online/): blue-team labs that include memory forensics challenges.

Keep a baseline. Run every plugin in this course on a clean image of each Windows and Linux build you defend. Save the outputs. Most findings are differences from that baseline.

> **key:** Memory holds code without files, decrypted configs, live connections and the attacker's last commands. Memory is also the first evidence to disappear. Capture it early and verify it. Trust only what two independent views agree on.

**Quiz:** In the Ivanti case, why could Volexity not rely on the appliance's logs to confirm exploitation?
A. The appliance had no logging feature
B. Logs were encrypted by Ivanti
C. The exploit requests did not appear in the logs even with unauthenticated request logging, and the attacker cleared or disabled logging in at least one case
D. Volexity had no access to the appliance

*Answer:* C. The exploit requests did not appear in the logs even with unauthenticated request logging, and the attacker cleared or disabled logging in at least one case. Volexity reports both points. The memory sample, by contrast, held evidence of the exploit chain itself.

**Quiz:** A VPN appliance is confirmed compromised. Following Volexity's advice, what comes first?
A. Wipe and rebuild immediately to stop the attacker
B. Collect logs, a system snapshot, and memory and disk images before wiping or rebuilding, then hunt for lateral movement
C. Apply the patch and close the case
D. Reboot the appliance to clear in-memory implants

*Answer:* B. Collect logs, a system snapshot, and memory and disk images before wiping or rebuilding, then hunt for lateral movement. Patching and rebuilding do not reveal past compromise. A reboot destroys memory evidence. Collect first, then contain, then hunt from the device inward.

## Sources

- [Volatility 3 documentation: Volatility 3 Basics (layers, templates, symbols, automagic)](https://volatility3.readthedocs.io/en/latest/basics.html)
- [Volatility 3 documentation: Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html)
- [Volatility 3 documentation: Linux tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html)
- [Volatility 3 source code (plugins and layers), Volatility Foundation](https://github.com/volatilityfoundation/volatility3)
- [dwarf2json: generating Linux and macOS symbol tables](https://github.com/volatilityfoundation/dwarf2json)
- [WinPmem: physical memory acquisition for Windows (Velocidex)](https://github.com/Velocidex/WinPmem)
- [LiME: Linux Memory Extractor](https://github.com/504ensicsLabs/LiME)
- [AVML: Acquire Volatile Memory for Linux (Microsoft)](https://github.com/microsoft/avml)
- [Magnet Forensics: DumpIt for Windows](https://www.magnetforensics.com/resources/magnet-dumpit-for-windows/)
- [MemLabs: educational, CTF-styled memory forensics labs (Lab 0 image used here)](https://github.com/stuxnet999/MemLabs)
- [Oliveri and Balzarotti: A Comprehensive Quantification of Inconsistencies in Memory Dumps (arXiv 2503.15065)](https://arxiv.org/abs/2503.15065)
- [Linux kernel documentation: Page Tables](https://docs.kernel.org/mm/page_tables.html)
- [Microsoft: Memory Protection Constants](https://learn.microsoft.com/en-us/windows/win32/memory/memory-protection-constants)
- [Microsoft: How Credential Guard works](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/how-it-works)
- [Kaspersky GReAT: The Mystery of Duqu 2.0 (2015)](https://securelist.com/the-mystery-of-duqu-2-0-a-sophisticated-cyberespionage-actor-returns/70504/)
- [Kaspersky: Duqu 2.0 Frequently Asked Questions (PDF)](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2015/06/20081904/Duqu-2-0-Frequently-Asked-Questions.pdf)
- [Kaspersky: The Duqu 2.0 technical details (PDF)](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2018/03/07205202/The_Mystery_of_Duqu_2_0_a_sophisticated_cyberespionage_actor_returns.pdf)
- [Volexity: Active Exploitation of Two Zero-Day Vulnerabilities in Ivanti Connect Secure VPN (10 Jan 2024)](https://www.volexity.com/blog/2024/01/10/active-exploitation-of-two-zero-day-vulnerabilities-in-ivanti-connect-secure-vpn/)
- [Volexity: Zero-Day Exploitation of Atlassian Confluence (2 Jun 2022)](https://www.volexity.com/blog/2022/06/02/zero-day-exploitation-of-atlassian-confluence/)
- [MITRE ATT&CK T1055.012: Process Hollowing](https://attack.mitre.org/techniques/T1055/012/)
- [MITRE ATT&CK T1620: Reflective Code Loading](https://attack.mitre.org/techniques/T1620/)
- [SentinelOne: CobaltStrikeParser (Beacon configuration parser)](https://github.com/Sentinel-One/CobaltStrikeParser)
- [Didier Stevens: Cobalt Strike tools for blue teams](https://blog.didierstevens.com/programs/cobalt-strike-tools/)
- [Fortra Cobalt Strike user guide: The Sleep Mask Kit](https://hstechdocs.helpsystems.com/manuals/cobaltstrike/current/userguide/content/topics/artifacts-antivirus_sleep-mask-kit.htm)
