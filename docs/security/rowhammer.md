# Rowhammer

Reading the same DRAM rows over and over can flip bits in neighbouring rows the program never touches. Researchers measured it in 2014, and in 2015 Google Project Zero turned those flips into a sandbox escape and kernel privileges.

## Affected

Commodity DRAM: 110 of 129 DDR3 modules tested in the ISCA 2014 study, every module made in 2012 and 2013 among them; later work showed DDR4, LPDDR4 phones and cloud virtual machines are affected too.

## Story

Software assumes that memory keeps what was written to it until something writes it again. In 2014 a team from Carnegie Mellon University and Intel Labs, Yoongu Kim, Onur Mutlu and colleagues, published *Flipping Bits in Memory Without Accessing Them* at ISCA, showing that this assumption no longer held. Repeatedly reading from the same address, with the cache flushed in between, corrupted data in nearby rows of the memory chip. They induced errors in 110 of 129 modules from three major manufacturers, and found that every module made in 2012 and 2013 was vulnerable.

The paper treated it as a reliability problem with security potential. In March 2015 Mark Seaborn and Thomas Dullien of Google Project Zero showed it was a security bug outright. They built two working exploits: one escaped Google's Native Client (NaCl) sandbox, and one gained access to all of physical memory from an ordinary Linux process by flipping a bit in a page table entry.

Rowhammer mattered because it broke isolation from below: no software bug was involved, only a pattern of legitimate memory reads. It opened a decade of research. VUSec's Drammer (2016) rooted Android phones with an app that needed no permissions, Xiao et al. showed a guest virtual machine breaking Xen paravirtualized memory isolation, and TRRespass (2020) showed that the in-DRAM mitigations shipped with DDR4 could be overwhelmed.

## How it worked

DRAM stores each bit as charge in a tiny capacitor. Cells sit in a grid: each row shares a wire called the wordline, and a group of rows forms a bank with one row buffer. To read any cell, the memory controller **activates** its row by raising the wordline, copying the whole row into the row buffer, and later closes it. Cells slowly leak charge, so every row is refreshed periodically, by default every 64 ms under the DDR3 standard.

The ISCA 2014 paper traced the root cause to the wordline. Toggling one row's wordline on and off many times disturbs the cells in physically adjacent rows and makes them leak charge faster. If a victim cell loses enough charge before its next refresh, its bit flips. The paper found that as few as 139 thousand activations could cause an error, and that up to one cell in 1.7 thousand was susceptible on the worst modules. Shrinking cells closer together is what made the effect appear.

Two conditions make it reachable from software. The reads must miss the CPU cache (on x86 the unprivileged `CLFLUSH` instruction evicts a line), and the two addresses must sit in different rows of the same bank, so that each read forces a new activation instead of hitting the row buffer. Project Zero found that hammering the rows on both sides of a victim (double-sided hammering) flips far more bits.

Flips are repeatable: the same weak cells tend to flip again. Project Zero's privilege escalation used that to make a page table entry, the structure that maps a virtual page to a physical one, point at one of the process's own page tables, which then gives read and write access to all physical memory. Public write-ups describe how the exploit arranged memory to make that likely; the essential point is that a single bit flip in the right place undoes the operating system's isolation.

## Timeline

- 2012: Intel files patent applications on the row hammer problem, according to the ISCA 2014 paper, which says industry had known of it since at least then.
- 2014: Kim et al. publish Flipping Bits in Memory Without Accessing Them at ISCA 2014: 110 of 129 DRAM modules show disturbance errors.
- 2015-03-09: Google Project Zero publishes two working exploits: a Native Client sandbox escape and a Linux kernel privilege escalation via page table bit flips.
- 2015-03: Native Client's x86 validator is changed to disallow CLFLUSH, tracked as CVE-2015-0565.
- 2016: Xiao et al. present cross-VM Rowhammer attacks and privilege escalation at USENIX Security 2016.
- 2016-10: VUSec discloses Drammer around CCS 2016: deterministic Rowhammer root on Android, with bit flips on 18 of 27 phones tested; Google patched it in November (CVE-2016-6728).
- 2019-04: Mutlu and Kim publish RowHammer: A Retrospective, surveying the attacks and defences that followed.
- 2020-03-03: VUSec and ETH Zurich publish TRRespass: many-sided hammering defeats DDR4 Target Row Refresh, with flips on 12 of 42 DIMMs.

## Impact

No single incident is attributed to Rowhammer; its impact is that a hardware reliability fault became a way to break the isolation every operating system, hypervisor and sandbox relies on.

The ISCA 2014 study found errors in 110 of 129 modules from three manufacturers. Project Zero found a large subset of the x86 laptops they tested flipped bits, and showed both a sandbox escape and kernel privilege escalation. Follow-up research extended the reach: Drammer flipped bits on 18 of 27 Android phones and rooted a fully patched Nexus 5, Xiao et al. broke memory isolation between virtual machines, and TRRespass found bit flips on 12 of 42 DDR4 DIMMs that resisted all previously known hammering patterns, and on LPDDR4 phones such as the Pixel 3 and Galaxy S10.

## Fix

There is no single patch, because the cause is in the memory cells. Defences come in layers:

- **In DRAM and the memory controller**: refresh rows next to frequently activated ones. The paper proposed PARA, which refreshes neighbours with a small probability on each activation. LPDDR4 specified Target Row Refresh (TRR) and a Maximum Activate Count, but TRRespass showed vendor TRR implementations can be overwhelmed.
- **Higher refresh rates**: after one laptop's BIOS update, Project Zero needed almost 40 minutes instead of under 5 for a flip, which they conjectured came from a higher refresh rate, and TRRespass reports that even double refresh does not stop all flips.
- **ECC memory** corrects single-bit errors, but TRRespass observed many flips per row and notes ECC is not completely effective.
- **Software**: Native Client banned `CLFLUSH`. Project Zero notes that kernels cannot disable `CLFLUSH` for normal user code, and that its Linux exploit relied on reading physical addresses from `/proc/PID/pagemap`, so limiting such interfaces raises the bar.

## Detection

Rowhammer leaves no software trace: the attacker only reads its own memory. Project Zero suggested watching CPU performance counters, because effective hammering produces bursts of cache misses that ordinary desktop workloads rarely produce, and reported detecting aggressive hammering this way even under heavy load, while noting attackers could adapt.

For exposure, the question is whether a given machine's memory flips at all. Researchers released test tools (Google's rowhammer-test, the Drammer app, the TRRespass fuzzer), but Project Zero and VUSec both stress that a test with no flips does not prove a machine is safe.

## Lessons

- Isolation built in software rests on hardware assumptions. If memory can change without being written, every check above it can be bypassed.
- Reliability bugs are security bugs when an attacker can trigger them on purpose and repeatably.
- Unprivileged instructions and interfaces that look harmless (cache flush, physical address lookups) can become attack primitives; expose as little as possible.
- Mitigations kept secret by vendors are hard to evaluate, and TRRespass showed one that failed in the field; publish enough detail for others to test.
- A negative test result proves little. Prefer defences that hold by design, such as ECC plus correct refresh management, over the absence of observed flips.

## Sources

- [Kim et al., Flipping Bits in Memory Without Accessing Them (ISCA 2014)](https://users.ece.cmu.edu/~yoonguk/papers/kim-isca14.pdf)
- [Google Project Zero: Exploiting the DRAM rowhammer bug to gain kernel privileges](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)
- [NVD: CVE-2015-0565 (NaCl allowed CLFLUSH)](https://nvd.nist.gov/vuln/detail/CVE-2015-0565)
- [Ars Technica: Cutting-edge hack gives super user status by exploiting DRAM weakness](https://arstechnica.com/information-technology/2015/03/cutting-edge-hack-gives-super-user-status-by-exploiting-dram-weakness/)
- [VUSec: Drammer, Flip Feng Shui goes mobile](https://www.vusec.net/projects/drammer/)
- [Xiao et al., One Bit Flips, One Cloud Flops (USENIX Security 2016)](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/xiao)
- [VUSec and ETH Zurich: TRRespass](https://www.vusec.net/projects/trrespass/)
- [Mutlu and Kim, RowHammer: A Retrospective](https://arxiv.org/abs/1904.09724)
