# Virtualization and hypervisor security

How hypervisors isolate VMs (VT-x/AMD-V, EPT/NPT, IOMMU), why device emulation and management planes break, real escapes from VENOM to ESXi 2025, cross-VM side channels, and confidential VMs.

Security · Advanced · 16 lessons · about 230 minutes · https://devdump.katkode.com/courses/virtualization-hypervisor-security

Why it matters: Cloud provider and platform security roles; CyBOK OS and Virtualisation.

Prerequisites: [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md), [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md)

## What you will learn

- Explain how VMX/SVM, VM exits, EPT/NPT and the IOMMU confine a guest, and compute the cost of a 2D page walk
- Compare KVM/QEMU, Xen, Hyper-V, ESXi and Firecracker by where device emulation runs and what one bug reaches
- Spot bounds, TOCTOU and descriptor bugs in emulated-device logic and write the fix and a fuzz invariant
- Read VENOM, XSAs, VMSA-2025-0004 and Hyper-V advisories for what broke, what fixed it, and whether a boundary was crossed
- Harden and monitor a hypervisor management plane against ESXiArgs-style mass exploitation
- Choose host settings against cross-VM side channels (flushes, SMT, core scheduling) and read the sysfs status
- Explain what SEV-SNP, TDX and Arm CCA protect, and verify an attestation report field by field

## Lesson 1: The hypervisor as a security boundary: who must not reach whom

Plain idea: one physical server runs virtual machines for three customers. Each customer has full control of their own VM, including its kernel. The only thing standing between customer A's kernel and customer B's data is the **hypervisor** and the code around it. The OS security, privilege and isolation course introduced the hypervisor, or **virtual machine monitor** (VMM), as the layer that gives each workload its own kernel. This course asks the defender's question: what exactly is that boundary made of, and how does it break?

Three words first. The **host** is the physical machine and the software that controls it. A **guest** is the operating system running inside a VM. A **VM escape** is, in the QEMU project's own words, what happens "when guest code gains control of execution on the host".

There are three directions an attack can take, and Linux's kernel documentation names two of them in its CPU mitigation controls:

- **Guest-to-host**: a malicious VM reads or controls the hypervisor or host. This is the classic escape.
- **Guest-to-guest**: a malicious VM reaches another tenant's VM, through the host or through shared hardware such as CPU caches.
- **Host-to-guest**: the host itself is the attacker (a rogue administrator, or a compromised hypervisor). Until recently mainstream hardware offered no defence against this; lessons 14 and 15 cover confidential VMs, which try.

The first two assume the host is trustworthy and the guest is not. That is the normal cloud threat model, and it means every byte, register and timing the guest controls is attacker input.

**Animation: One host, three directions of attack**
1. The pieces. Each VM runs its own kernel. Under them sit device models, the hypervisor core, a management plane and shared hardware.
2. Guest-to-host: VM A drives emulated devices and VM exits with data it chooses. A bug in either turns guest input into host code execution.
3. Guest-to-guest: from the host, or around it through shared caches and predictors (lesson 13), VM A reaches VM B without any software bug in the hypervisor.
4. Host-to-guest: whoever controls the management plane or the hypervisor controls every VM. Confidential VMs (lessons 14 and 15) try to remove the host from what VM B must trust.

**How a hypervisor keeps control.** The classic method is **trap-and-emulate**: run the guest kernel with reduced privilege, so that when it executes a privileged instruction the CPU raises a fault (a *trap*) into the VMM, which then does what the instruction would have done, but to the guest's virtual machine instead of the real one. Gerald Popek and Robert Goldberg formalised the requirement in 1974: every **sensitive** instruction (one that reads or changes machine state) must also be **privileged** (it traps when run deprivileged).

John Scott Robin and Cynthia Irvine checked the Intel Pentium against this in 2000. Of its roughly 250 instructions they found **seventeen** that are sensitive but unprivileged, such as `SGDT` (store the global descriptor table register) and `PUSHF`/`POPF` (push and pop the flags register). Those run silently in the guest, so the VMM "will never have the opportunity to simulate the effect".

```
# Toy CPU: which guest instructions does the VMM get to see?
PRIVILEGED = {"HLT", "OUT", "MOV_CR3"}       # fault outside ring 0
SENSITIVE  = {"HLT", "OUT", "MOV_CR3", "SGDT"}  # touch machine state

def run_guest(program):
    for insn in program:
        if insn in PRIVILEGED:            # guest kernel runs deprivileged,
            print(f"{insn:8} trap  : VMM emulates it")   # so these fault
        elif insn in SENSITIVE:
            print(f"{insn:8} runs  : guest sees REAL host state")
        else:
            print(f"{insn:8} runs  natively (harmless)")

run_guest(["ADD", "OUT", "SGDT", "MOV_CR3", "HLT"])
```
*A toy CPU. Instructions in PRIVILEGED fault when the guest runs deprivileged; SGDT is sensitive but not privileged, so the VMM never sees it.*

```
$ python3 l1_trap.py
ADD      runs  natively (harmless)
OUT      trap  : VMM emulates it
SGDT     runs  : guest sees REAL host state
MOV_CR3  trap  : VMM emulates it
HLT      trap  : VMM emulates it
```

The output shows the problem in miniature: `SGDT` hands the guest real host state and the VMM is never told. Robin and Irvine describe the software workarounds: scan guest code and plant breakpoints before problem instructions, or translate code on the fly. They warned that "the complexity of this approach may render a highly secure VMM unachievable". Another route was to change the guest kernel so it calls the hypervisor instead (Xen's paravirtualised "PV" guests, lesson 9). The lasting fix was hardware, next lesson.

**Type 1 and Type 2.** Robin and Irvine, following Robert Goldberg's 1972 Harvard thesis, call a VMM that "runs directly on the machine hardware" Type I, and one that "runs as an application" on a host OS Type II. Their security consequence still holds: "A highly secure Type II VMM will require a highly secure host OS." Broadcom's own security team calls ESXi a Type 1 and VMware Workstation a Type 2 hypervisor. KVM is a Linux kernel module, so with KVM the Linux kernel itself is the hypervisor.

> **warn:** Misconception: "a VM is a sealed box, so an escape needs a CPU bug." Almost every escape in this course is ordinary software: a buffer overflow in an emulated floppy controller, a race in a virtual network card, an unchecked pointer in a virtual switch. The boundary is made of code, and it is large.

**Quiz:** In the toy, why does SGDT run without the VMM noticing while MOV_CR3 is caught?
A. SGDT is not sensitive, so the VMM does not need to see it
B. The VMM chose to let SGDT through for speed
C. MOV_CR3 is caught because it is slower than SGDT
D. SGDT is sensitive but not privileged, so running it deprivileged causes no trap

*Answer:* D. SGDT is sensitive but not privileged, so running it deprivileged causes no trap. Trap-and-emulate depends on every sensitive instruction trapping. SGDT reads machine state (sensitive) but did not fault outside ring 0 on the Pentium (not privileged), so it violates Popek and Goldberg's condition. Robin and Irvine found seventeen such instructions on the Pentium.

**Quiz:** A cloud provider worries about one customer's VM reading another customer's memory through shared CPU caches, with no software bug involved. Which attack direction is that?
A. Host-to-guest
B. Guest-to-guest
C. Guest-to-host
D. It is not a virtualization problem

*Answer:* B. Guest-to-guest. The attacker is a guest and the victim is another guest. The path runs through shared hardware rather than a hypervisor bug, which is why lesson 13 treats flushing and core isolation as hypervisor duties.

## Lesson 2: VT-x and AMD-V: VM entries, VM exits and the control structure

Plain idea: instead of tricking the guest into trapping, give the CPU a second "world" for guests. Intel's manual calls the feature **VMX** (virtual-machine extensions; Linux's KVM configuration calls it "Intel's VT extensions, a.k.a. Virtual Machine Extensions"). AMD's equivalent is **AMD-V**, also called **SVM** (secure virtual machine) in Linux.

In Intel's terms there are two kinds of operation: **VMX root operation**, where the hypervisor runs, and **VMX non-root operation**, where guests run. Moving into a guest is a **VM entry**; coming back is a **VM exit**. In non-root operation, the SDM (Intel's Software Developer's Manual) says, "certain instructions (including the new VMCALL instruction) and events cause VM exits to the VMM". Because these limits apply even at privilege level 0, the guest kernel can run in ring 0 as it was designed to, and the hypervisor, not the instruction set, decides what it must see: `CPUID`, for example, always exits.

**The life cycle** (Intel SDM volume 3C, section 24.4): the hypervisor runs `VMXON` to enter VMX operation, enters a guest with `VMLAUNCH` or `VMRESUME`, regains control on each VM exit, and leaves with `VMXOFF`. Each virtual CPU is described by a **VMCS** (virtual-machine control structure) with six groups of fields:

- **Guest-state area**: guest registers, saved on exit and loaded on entry.
- **Host-state area**: hypervisor registers, loaded on exit.
- **VM-execution controls**: which guest actions cause exits.
- **VM-exit controls** and **VM-entry controls**.
- **VM-exit information**: why the exit happened.

AMD's design is similar: the hypervisor executes `VMRUN` with a VMCB (virtual machine control block) describing the guest. Every exit carries a **basic exit reason**; Intel numbers include 10 (CPUID), 12 (HLT), 18 (VMCALL, a deliberate call to the hypervisor, a *hypercall*), 30 (I/O instruction) and 48 (EPT violation, next lesson).

**Animation: One port I/O write from a KVM guest**
1. The guest driver writes a byte to an I/O port, as it would on real hardware.
2. The VMCS says I/O instructions exit, so the CPU saves guest state and loads host state: a VM exit with basic reason 30.
3. KVM cannot satisfy this port itself, so its KVM_RUN call returns to the user-space VMM with exit_reason KVM_EXIT_IO and the data.
4. The VMM's device model handles the byte. This is the code a guest reaches most directly, and it runs as a host process.
5. The VMM calls KVM_RUN again; KVM performs a VM entry and the guest continues as if the hardware had answered.

The Firecracker design document describes exactly this split: one thread per guest CPU "created via KVM" running "the KVM_RUN main loop", executing "synchronous I/O and memory-mapped I/O operations on devices models". Linux's KVM API documentation defines KVM_EXIT_IO as a port I/O instruction "which could not be satisfied by kvm".

**Why exits matter for security.** An exit handler is the hypervisor's equivalent of a system call handler. The guest chooses the instruction, its operands, the register values and the memory they point to. The handler must validate everything, exactly as the OS security, privilege and isolation course's kernel validates system call arguments. The toy below shows the simplest version of the mistake: a hypercall number used as a table index without a check.

```
# Toy VM-exit loop. Exit reason numbers are Intel's basic exit reasons.
CPUID, HLT, VMCALL, IO = 10, 12, 18, 30

def hc_version(regs): return 1
def hc_yield(regs):   return 0
def hc_log(regs):     return 0
HYPERCALLS = [hc_version, hc_yield, hc_log]   # guest picks one by number in rax

def vmcall_vulnerable(regs):
    return HYPERCALLS[regs["rax"]](regs)       # trusts a guest register

def vmcall_fixed(regs):
    nr = regs["rax"]
    if not (0 <= nr < len(HYPERCALLS)):        # validate before use
        return -1                              # error: no such hypercall
    return HYPERCALLS[nr](regs)

def handle_exit(reason, regs, vmcall):
    if reason == CPUID: return "emulate CPUID"
    if reason == HLT:   return "deschedule vCPU"
    if reason == IO:    return "forward to device model"
    if reason == VMCALL:
        try:    return f"hypercall returned {vmcall(regs)}"
        except IndexError: return "HOST CRASH (IndexError)"

for rax in [0, 2, 7, -1]:
    v = handle_exit(VMCALL, {"rax": rax}, vmcall_vulnerable)
    f = handle_exit(VMCALL, {"rax": rax}, vmcall_fixed)
    print(f"rax={rax:>2}  vulnerable: {v:28} fixed: {f}")
```
*A toy exit dispatcher. The guest chooses rax; the vulnerable VMCALL handler uses it as an index.*

```
$ python3 l2_exits.py
rax= 0  vulnerable: hypercall returned 1         fixed: hypercall returned 1
rax= 2  vulnerable: hypercall returned 0         fixed: hypercall returned 0
rax= 7  vulnerable: HOST CRASH (IndexError)      fixed: hypercall returned -1
rax=-1  vulnerable: hypercall returned 0         fixed: hypercall returned -1
```

Read the four rows. Valid numbers behave the same in both versions. `rax=7` crashes the vulnerable host (in a C hypervisor that is an out-of-bounds read of a function pointer, and a crash of the host is a denial of service for every tenant). `rax=-1` is worse: Python's negative index silently picks the *last* handler, the same way a C array indexed with a negative number reads memory *before* the table. The fixed version checks the range first and returns an error.

> **warn:** "There is no software-visible bit whose setting indicates whether a logical processor is in VMX non-root operation," says the SDM. Do not rely on a guest being unable to tell it is virtualised (timing and CPUID reveal it), and never rely on a guest being unable to call your exit handlers with hostile values.

**Quiz:** Which VMCS area does the CPU load from on every VM exit, so that the hypervisor regains control in a known state?
A. Guest-state area
B. Host-state area
C. VM-exit information fields
D. VM-entry control fields

*Answer:* B. Host-state area. Per the SDM, processor state is loaded from the host-state area on VM exits. The guest-state area is where the guest's registers are saved; the exit information fields only describe why the exit happened.

**Quiz:** In the toy, the guest passes rax = -1. Why is the vulnerable handler's quiet success more dangerous than the crash at rax = 7?
A. It runs a handler the guest was not meant to reach, with no error to alert anyone; in C it would read memory outside the table
B. Negative numbers are always rejected by the CPU
C. It is not dangerous, because hc_log is harmless
D. Python converts -1 to 0, so the first handler runs

*Answer:* A. It runs a handler the guest was not meant to reach, with no error to alert anyone; in C it would read memory outside the table. A crash is loud. A wrong-but-silent lookup is how out-of-bounds reads become control of a function pointer. In C, table[-1] reads whatever sits just before the table.

## Lesson 3: Memory virtualization: shadow page tables, EPT/NPT and the 2D walk

Plain idea: a guest kernel thinks it owns physical memory starting at address 0. It does not; the host gave it some pages scattered around real RAM. So there are three kinds of address:

- **Guest virtual (gVA)**: what guest programs use.
- **Guest physical (gPA)**: what the guest kernel believes is physical memory.
- **Host physical (hPA)**: real RAM.

The guest's own page tables map gVA to gPA. Something must map gPA to hPA, and that something is the memory wall between VMs: if a guest can ever make a gPA resolve to a page it was not given, it can read or write another VM or the hypervisor.

**Shadow page tables** were the software answer. The hypervisor builds a hidden table that maps gVA straight to hPA and installs it in the real CPU. As Ravi Bhargava and colleagues at AMD describe in their 2008 paper at ASPLOS (a conference on architectural support for programming languages and operating systems), "the hypervisor must intervene in every attempt by the guest to install or update a page table". That is slow, and every intervention is guest-driven input to complex hypervisor code.

**Nested paging** is the hardware answer: Intel calls it **EPT** (extended page tables), AMD **NPT** (nested page tables). The guest keeps full control of its own page tables; the CPU walks a second table set, owned by the hypervisor, for every guest-physical address. Per the SDM, each EPT entry carries permission bits (bit 0 read, bit 1 write, bit 2 execute), and "attempts at disallowed accesses are called EPT violations and cause VM exits" (basic exit reason 48).

**The cost: a two-dimensional walk.** Every guest page table is itself in guest-physical memory, so before the CPU can read a guest table entry, it must translate that entry's gPA through EPT. Bhargava et al.: "A single four-level guest table walk invokes the nested page walker five times, once for each guest page entry ... and once for the final translation of the guest physical address of the datum itself." With 4 guest levels and 4 nested levels that is up to 24 memory references for one TLB miss, against 4 natively.

$$
\text{refs}(n, m) = (n+1)(m+1) - 1 \qquad \text{refs}(4,4) = 5 \times 5 - 1 = 24
$$
*n guest levels, m nested levels: n+1 nested walks of m reads each, plus the n guest entries.*

**Animation: The 24 steps of a 2D page walk (order from Bhargava et al.)**
1. Row gL4: before reading the top guest table entry, the CPU walks all four nested levels to find where that guest table really is (steps 1 to 4), then reads it (step 5).
2. Rows gL3 to gL1 repeat the pattern: four nested reads, then one guest entry. Every guest level costs five references.
3. Row gPA: the final guest-physical address of the data needs one more nested walk, steps 21 to 24. Bhargava's step 24 is {nL1, gPA}. The data access itself (0 here) is not counted.
4. Column nL1 ends each nested walk. If any EPT entry on a nested walk is missing or lacks the needed permission, the access is an EPT violation and a VM exit.

```
# Toy two-dimensional walk: 16-bit addresses, 4 KiB pages, 2-level tables.
# Each table index is 2 bits here (real x86-64: 9 bits per level, 4 levels).
R, W, X = 1, 2, 4
host_mem = {}                       # host physical address: table entry
refs = []                           # every memory read the "hardware" makes

def read(hpa, why):
    refs.append(why)
    return host_mem.get(hpa)

def ept_walk(gpa, need, eptp=0x1000):
    """guest-physical to host-physical, checking R/W/X like EPT does"""
    table = eptp
    for level, shift in ((2, 14), (1, 12)):
        idx = (gpa >> shift) & 0x3
        entry = read(table + idx * 8, f"EPT L{level} for gPA {gpa:#06x}")
        if entry is None or not (entry[1] & need) == need:
            raise PermissionError(f"EPT violation (exit 48) at gPA {gpa:#06x}")
        table = entry[0]
    return table | (gpa & 0xFFF)

def guest_walk(gva, guest_cr3):
    table_gpa = guest_cr3
    for level, shift in ((2, 14), (1, 12)):
        idx = (gva >> shift) & 0x3
        entry_hpa = ept_walk(table_gpa + idx * 8, R)   # each guest table read
```
*A toy 2D walk with 16-bit addresses and 2-level tables, so the whole walk fits on screen. EPT entries carry R/W/X bits like the real thing (part 1: walks).*

```
        entry = read(entry_hpa, f"guest L{level}")     # needs an EPT walk first
        table_gpa = entry
    return ept_walk(table_gpa | (gva & 0xFFF), R)      # and so does the data

# EPT: gPA 0x0000-0x3FFF (guest RAM) maps to host 0x8000-0xBFFF.
host_mem[0x1000] = (0x2000, R | W | X)                 # EPT L2[0]
for i in range(4):
    host_mem[0x2000 + i * 8] = (0x8000 + i * 0x1000, R | W | X)  # EPT L1[i]
# Guest page tables live in guest RAM: L2 at gPA 0x0000, L1 at gPA 0x1000.
host_mem[0x8000] = 0x1000                              # guest L2[0] points to L1
host_mem[0x9000 + 3 * 8] = 0x2000                      # guest L1[3] points to the data page

hpa = guest_walk(0x3ABC, guest_cr3=0x0000)
print(f"gVA 0x3abc maps to hPA {hpa:#06x} after {len(refs)} memory references")
for r in refs: print("  ", r)
n, m = 4, 4
print("x86-64 worst case:", (n + 1) * (m + 1) - 1, "references")
try:
    ept_walk(0x5000, R)
except PermissionError as e:
    print(e)
```
*Part 2: the hypervisor's EPT maps guest RAM gPA 0x0000-0x3FFF to host 0x8000-0xBFFF; the guest's own tables live inside that RAM.*

```
$ python3 l3_ept.py
gVA 0x3abc maps to hPA 0xaabc after 8 memory references
   EPT L2 for gPA 0x0000
   EPT L1 for gPA 0x0000
   guest L2
   EPT L2 for gPA 0x1018
   EPT L1 for gPA 0x1018
   guest L1
   EPT L2 for gPA 0x2abc
   EPT L1 for gPA 0x2abc
x86-64 worst case: 24 references
EPT violation (exit 48) at gPA 0x5000
```

With 2 guest levels and 2 nested levels the formula gives $3 \times 3 - 1 = 8$, and the trace shows exactly 8 reads. The last line is the security property: gPA 0x5000 is outside what the hypervisor mapped, so the access is an EPT violation, not a read of someone else's memory. The guest controls its own tables completely and still cannot name a host page the hypervisor did not give it.

**Where the wall breaks.** It breaks in the software that *builds* these tables: a hypervisor that maps the wrong page, keeps a mapping after freeing a page, or (for Xen's paravirtualised guests, lesson 9) wrongly trusts page tables the guest wrote itself. It can also be bypassed by devices doing DMA, which do not use EPT at all. That is the next lesson.

**Predict:** A CPU supports 5-level paging for both the guest and the nested tables. Before reading on, use the formula: how many memory references can one TLB miss cost?

*Answer:* $(5+1)(5+1) - 1 = 35$. This is why hypervisors back guest memory with large pages (fewer nested levels) and why CPUs cache intermediate translations; Bhargava et al. measured 15 to 38 percent better guest performance from extending the page walk cache to the nested dimension.

**Quiz:** Why can a guest kernel with complete control of its own page tables still not map host memory that belongs to another VM?
A. Guest page tables are read-only to the guest
B. The CPU encrypts each VM's memory with its own key
C. Shadow page tables check each guest write
D. Every guest-physical address it produces is translated again through EPT/NPT, which only the hypervisor writes

*Answer:* D. Every guest-physical address it produces is translated again through EPT/NPT, which only the hypervisor writes. With nested paging, the guest's tables only produce guest-physical addresses. The hypervisor-owned second stage decides which host pages those can reach. Encryption is a confidential-computing feature (lesson 14), not the basis of ordinary isolation.

## Lesson 4: I/O virtualization: emulation, virtio, passthrough and the IOMMU

Plain idea: a guest needs a disk and a network card. There are three ways to give it one, and each moves the attack surface somewhere different.

1. **Full emulation**: the VMM pretends to be a real, well-known device (a floppy controller, an Intel e1000 network card). The guest's unmodified driver pokes registers; each poke exits to the VMM, which runs a software model of the device. Maximum compatibility, maximum guest-reachable code.
2. **Paravirtual devices**: the guest knows it is virtualised and uses a device designed for VMs. The **virtio** standard (from OASIS, a standards body) moves data through shared-memory rings it calls virtqueues ("pretentiously called a virtqueue", says the specification). Hyper-V's equivalent is **enlightened I/O** over its VMBus channel. Fewer exits, simpler devices, but the guest now writes descriptors in shared memory that host code parses.
3. **Device assignment (passthrough)**: hand a real PCI device to the guest. Linux's VFIO (originally Virtual Function I/O) documentation says this "turns the VM into a userspace driver".

**Why passthrough is dangerous without help.** A device can do **DMA** (direct memory access): read and write RAM without the CPU. A NIC handed to a guest will DMA to whatever addresses the guest's driver programs into it, and those are *guest-physical* addresses. Without translation, the device would write to those host addresses directly, inside other VMs or the hypervisor. VFIO's documentation is blunt: "DMA is by far the most critical aspect for maintaining a secure environment".

The fix is an **IOMMU** (input/output memory management unit): an MMU for devices, which Microsoft's Hyper-V documentation describes as remapping "physical memory addresses to the addresses that are used by the child partitions". Intel's is **VT-d** (Virtualization Technology for Directed I/O) and AMD's is **AMD-Vi** (AMD I/O Virtualization Technology). The same hardware also does **interrupt remapping**: VFIO describes "DMA and interrupt remapping facilities" that "help ensure I/O devices behave within the boundaries they've been allotted".

**Animation: Three I/O paths, and where checks happen**
1. Full emulation: each register access exits to a software device model on the host. Its code is the attack surface (VENOM, lesson 8).
2. Paravirtual: the guest writes descriptors into a shared ring and the host parses them. Fewer exits, but every descriptor is untrusted input (lesson 6).
3. Passthrough without an IOMMU: the device writes wherever the guest told it to, and those addresses mean host RAM. Isolation is gone.
4. Passthrough with an IOMMU: each DMA request is translated through a per-device table; pages outside the VM's mapping fault and are logged.

```
# Toy IOMMU: each device (PCI requester ID) gets its own I/O page table.
PAGE = 0x1000
io_tables = {
    "07:00.0": {0x0000: (0x40000, "rw"), 0x1000: (0x41000, "r")},  # VM A's NIC
}

def dma(device, iova, op, iommu_on=True):
    if not iommu_on:
        return f"{op} host PA {iova:#x} (no check: device reaches all RAM)"
    entry = io_tables.get(device, {}).get(iova & ~(PAGE - 1))
    if entry is None or op[0] not in entry[1]:
        return (f"AMD-Vi: Event logged [IO_PAGE_FAULT device={device} "
                f"address={iova:#x}] blocked")
    return f"{op} host PA {entry[0] | (iova & (PAGE - 1)):#x}"

print(dma("07:00.0", 0x0040, "write"))            # inside VM A's buffer
print(dma("07:00.0", 0x1040, "write"))            # mapped read-only
print(dma("07:00.0", 0x9000, "read"))             # not mapped for this device
print(dma("07:00.0", 0x9000, "read", iommu_on=False))
```
*A toy IOMMU: one I/O page table per device (identified by its PCI address), with permissions. The fault line imitates the AMD-Vi format shown in the Linux kernel docs.*

```
$ python3 l4_iommu.py
write host PA 0x40040
AMD-Vi: Event logged [IO_PAGE_FAULT device=07:00.0 address=0x1040] blocked
AMD-Vi: Event logged [IO_PAGE_FAULT device=07:00.0 address=0x9000] blocked
read host PA 0x9000 (no check: device reaches all RAM)
```

**IOMMU groups.** Isolation is only as fine as the hardware path. VFIO's documentation explains that a multi-function card may let its functions talk to each other without going through the IOMMU, and a bridge without PCIe **ACS** (Access Control Services) can redirect traffic before it reaches the IOMMU. Linux therefore assigns devices in **IOMMU groups**: "a set of devices which is isolatable from all other devices in the system". You give a guest the whole group or nothing.

**Defender view.** Prevent: enable the IOMMU in firmware and kernel (on Intel, the firmware's ACPI DMAR (DMA Remapping) table must be present and the kernel prints `PCI-DMA: Using DMAR IOMMU`), and only assign whole groups. Detect: IOMMU faults are logged with the device and address, as `DMAR:[DMA Write] Request device [00:02.0] fault addr ...` on Intel or `AMD-Vi: Event logged [IO_PAGE_FAULT ...]` on AMD; a burst of these from an assigned device is worth an alert. Respond: detach the device and treat its VM as hostile.

> **key:** EPT/NPT confines what the guest's *CPU* can touch; the IOMMU confines what the guest's *devices* can touch. Device assignment without an IOMMU (or with a group shared across tenants) quietly removes the memory wall from lesson 3.

**Quiz:** A host assigns two functions of the same multi-function NIC to two different tenants' VMs. The IOMMU is on. What does the VFIO documentation warn about?
A. Nothing: the IOMMU translates each function separately
B. Multi-function devices cannot do DMA
C. Interrupt remapping must be turned off for multi-function devices
D. Functions inside one enclosure may talk to each other without their traffic reaching the IOMMU, so they belong to one group and should go to one owner

*Answer:* D. Functions inside one enclosure may talk to each other without their traffic reaching the IOMMU, so they belong to one group and should go to one owner. VFIO's documentation names this case: 'a multi-function PCI device with backdoors between functions'. The IOMMU group is the unit of ownership; splitting a group across tenants breaks isolation the IOMMU cannot see.

**Quiz:** Which I/O approach exposes the least host device-emulation code to a guest?
A. Full emulation of a legacy floppy controller
B. An assigned NVMe drive behind an IOMMU
C. A virtio block device
D. Emulated IDE

*Answer:* B. An assigned NVMe drive behind an IOMMU. With passthrough the device model is mostly gone; the guest talks to real hardware, and the IOMMU plus interrupt remapping enforce the boundary. The trade-offs are hardware cost, live migration and trusting the device's own firmware.

## Lesson 5: Hypervisor designs: where device models run and what one bug reaches

Plain idea: every hypervisor needs device emulation somewhere. *Where* it runs decides what an attacker gets after an emulation bug: one sandboxed process, a service VM, or the whole host. The OS security, privilege and isolation course compared VMs, containers, gVisor and Firecracker by how much kernel interface they expose; here we compare hypervisors by the **TCB** (trusted computing base: the code that must be correct for isolation to hold) that sits behind each guest-reachable interface.

**KVM with QEMU.** KVM in the Linux kernel handles CPU and memory virtualization; each VM gets a QEMU user-space process holding its device models. QEMU's security documentation makes the design goal explicit: "The QEMU process should not have access to any resources that are inaccessible to the guest. This way the guest does not gain anything by escaping into the QEMU process". It lists the tools: run QEMU as an unprivileged user (never root), confine it with SELinux or AppArmor, limit it with cgroups and namespaces, and filter its system calls with seccomp via `--sandbox`. Red Hat's VENOM advisory calls its version of this confinement **sVirt**.

**Xen.** The Xen hypervisor is small; device backends normally live in a privileged Linux VM called **dom0** ("domain 0", the default backend domain in Xen's `xl.cfg` manual). Of Xen's three guest types, paravirtualised guests call Xen directly instead of touching hardware, and hardware-virtualised (HVM) guests get a QEMU device model, either in dom0 or in a separate **stub domain**. PVH guests, a lightweight hardware-virtualised type, have no device model at all. Lesson 9 covers the trade-offs.

**Hyper-V.** Microsoft's architecture documentation describes a **root partition** running Windows, which "has direct access to hardware devices", and **child partitions** for guests. Guest requests go over **VMBus**, "a logical inter-partition communication channel", from **VSCs** (virtualization service consumers, in the guest) to **VSPs** (virtualization service providers, in the root partition). A per-VM user-mode **worker process** (VMWP) also serves each VM. So a VSP bug, such as the vmswitch case in lesson 11, runs in the root partition's kernel.

**ESXi.** VMware's bare-metal hypervisor runs its own kernel and, per VM, a **VMX process** (VMware's per-VM user-space process; not Intel's VMX from lesson 2). Broadcom's advisories describe escapes in two steps: code execution "as the virtual machine's VMX process running on the host", then an "arbitrary kernel write leading to an escape of the sandbox" (lesson 10).

**Firecracker.** Keeps KVM, replaces QEMU with a minimal VMM: per its design document, VirtIO net, block and vsock devices, a serial console and a partial keyboard controller used only to reset the VM. One process per microVM, started through a `jailer` that applies chroot, namespaces, cgroups and drops privileges, with seccomp filters "loaded in the Firecracker process, on a per-thread basis, before executing any guest code".

**Animation: Where an emulated-device bug lands**
1. Five designs, five places where guest-driven device code runs. The question for each: what does a single bug there give the attacker?
2. KVM with QEMU, and Firecracker: the bug gives an unprivileged, confined process. Reaching the host kernel takes a second bug, such as a kernel or sandbox escape.
3. Xen: with a stub domain, the bug gets only that service VM's rights (XSA-133's words). With QEMU in dom0, it gets dom0, which controls the host.
4. Hyper-V VSPs and kernel-side device code: a bug runs in the root partition's kernel. No second step is needed.
5. ESXi: the VMX process is sandboxed, so the 2025 in-the-wild chain needed a separate kernel write bug to finish the escape (lesson 10).

**gVisor as a contrast.** gVisor uses the same hardware virtualization features on some platforms, yet "does not implement any device emulation" and instead gives the sandbox a filtered set of host system calls. Its security model page draws the general lesson: "one should not assume that the mere use of virtualization hardware makes a system more or less secure". What matters is how much host code the untrusted side can reach, and with what privileges.

**Defender view: shrink the device model.** The cheapest hardening is to expose fewer devices. Machine types matter too: QEMU's security policy only treats bugs as security bugs for listed machine types with a hardware accelerator (for x86: `microvm`, `pc`, `q35` and the Xen types). Emulation without KVM or HVF (Apple's Hypervisor.framework) "must not" be relied on for isolation.

```
# Which emulated devices does each VM expose? Every one is guest-reachable
# code running on the host. (Synthetic inventory, one line per VM.)
MICROVM_SET = {"virtio-net", "virtio-block", "virtio-vsock",
               "serial", "i8042"}        # Firecracker's set, per its design doc
VMS = {
    "build-runner": ["virtio-net", "virtio-block", "serial"],
    "legacy-erp":   ["e1000", "ide", "floppy", "usb-tablet", "sound-hda",
                     "vga", "virtio-block"],
}
for vm, devices in VMS.items():
    extra = [d for d in devices if d not in MICROVM_SET]
    verdict = "review: " + ", ".join(extra) if extra else "minimal"
    print(f"{vm:13} {len(devices)} devices, {len(extra)} beyond a microVM: {verdict}")
```
*Inventory the emulated devices per VM and compare each with a microVM's minimal set (synthetic data).*

```
$ python3 l5_inventory.py
build-runner  3 devices, 0 beyond a microVM: minimal
legacy-erp    7 devices, 6 beyond a microVM: review: e1000, ide, floppy, usb-tablet, sound-hda, vga
```

> **key:** Ask two questions of any hypervisor: which host code does a guest reach directly, and what privileges does that code hold? The best designs put device models in small, unprivileged, per-VM sandboxes, so one bug buys one sandbox, not the host.

**Quiz:** A team runs untrusted customer VMs on KVM. QEMU currently runs as root 'to make /dev/net/tun easier'. What does QEMU's security documentation recommend instead?
A. Run QEMU unprivileged and pass it file descriptors or group access for the devices it needs
B. Keep root but add a firewall rule
C. Switch to the TCG emulator, which is safer
D. Disable seccomp so QEMU can open what it needs

*Answer:* A. Run QEMU unprivileged and pass it file descriptors or group access for the devices it needs. The docs call running QEMU as root 'a huge security risk' and say file descriptor passing or UNIX groups give an unprivileged QEMU the device access it needs. TCG (pure emulation) is explicitly outside QEMU's security support.

**Quiz:** Why does a bug in a Hyper-V VSP tend to be more severe than the same bug in a QEMU device model on a well-configured KVM host?
A. The VSP runs in the root partition's kernel, while QEMU runs as a confined unprivileged process, so the QEMU bug needs a second escape
B. VSPs are written in an unsafe language and QEMU is not
C. Hyper-V has no IOMMU support
D. QEMU device models are never reachable from guests

*Answer:* A. The VSP runs in the root partition's kernel, while QEMU runs as a confined unprivileged process, so the QEMU bug needs a second escape. Both are written in memory-unsafe languages. The difference is where the code runs: kernel-side device code is already at the top, while a confined user-space device model is one sandbox away from it.

## Lesson 6: Device emulation: the attack surface the guest controls

Plain idea: an emulated device is a program whose input is chosen, byte by byte and moment by moment, by the attacker. QEMU's documentation states the stance plainly: the guest is untrusted, "QEMU presents an attack surface to the guest in the form of emulated devices", and "Bugs in emulated devices could allow malicious guests to gain code execution in QEMU. At this point the guest has escaped the virtual machine".

What a guest controls:

- **Register accesses**: port I/O and MMIO (memory-mapped I/O) writes, in any order, including orders no real driver would use.
- **Shared memory**: descriptors, lengths and pointers in rings the device reads.
- **Timing and concurrency**: several virtual CPUs can change shared memory while the device is reading it.
- **Configuration space**: PCI configuration registers, feature negotiation.

The bug classes are the ones from memory-safety courses, applied to device state:

- **Missing bounds checks** on an index or position (VENOM, lessons 7 and 8).
- **Integer overflow and underflow** in length arithmetic. Broadcom's VMSA-2025-0013 (a VMware Security Advisory; Broadcom now owns VMware) fixed an integer overflow in the VMXNET3 virtual network adapter and an integer underflow in VMCI (Virtual Machine Communication Interface) that "leads to an out-of-bounds write".
- **Heap overflow**: the same advisory's PVSCSI (paravirtual SCSI) controller bug.
- **TOCTOU** (time of check to time of use) on shared memory: the device checks a value, the guest changes it, the device uses the new one. VMSA-2025-0004's VMCI bug was this class (lesson 10).
- **Uninitialised memory** returned to the guest: the vSockets information leak in VMSA-2025-0013.
- **Out-of-bounds reads** that leak host memory: the bug in HGFS (Host-Guest File System), the component behind VMware's shared folders, in VMSA-2025-0004.

**Animation: VMware virtual-device bugs fixed in 2025 (max CVSSv3 base score)**
1. VMSA-2025-0004 (March 2025): a VMCI race giving code execution in the VMX process, and an HGFS read that leaks its memory. Both exploited in the wild.
2. VMSA-2025-0013 (July 2025): bugs shown at Pwn2Own Berlin 2025, a hacking contest (lesson 10). Three critical memory-corruption bugs in three different virtual devices, plus a leak.
3. The pattern: every one sits in a virtual device a guest administrator can drive. Not one is in the CPU virtualization or the memory wall.

**Specifications constrain honest drivers, not attackers.** The virtio specification says "Drivers MUST NOT add a descriptor chain longer than $2^{32}$ bytes in total; this implies that loops in the descriptor chain are forbidden!" A malicious guest driver ignores every MUST NOT. The *device* must enforce them, because the device is the side that gets hurt. The checks below are the ones a device should make on every descriptor chain it reads from guest memory.

```
# Device-side checks on a descriptor the guest wrote into shared memory.
QUEUE_SIZE, MAX_LEN, GUEST_RAM = 256, 64 * 1024, 0x4000_0000

def check_chain(descs, head):
    seen, i, total = 0, head, 0
    while True:
        if not 0 <= i < QUEUE_SIZE:
            return f"reject: index {i} outside the queue"
        addr, length, nxt = descs[i]
        if length > MAX_LEN:
            return f"reject: length {length} too large"
        if addr + length > GUEST_RAM or addr + length < addr:
            return "reject: buffer runs outside guest RAM"
        total += length
        seen += 1
        if seen > QUEUE_SIZE:                 # the spec forbids loops for
            return "reject: chain loops"      # drivers; devices must check
        if nxt is None:
            return f"ok: {seen} buffers, {total} bytes"
        i = nxt

descs = {0: (0x1000, 512, 1), 1: (0x2000, 512, None),
         2: (0x3000, 64, 3), 3: (0x4000, 64, 2),            # 2 and 3 loop
         4: (0x3FFF_FF00, 4096, None), 5: (0x5000, 8, 999)}
for head in (0, 2, 4, 5):
    print(f"head {head}: {check_chain(descs, head)}")
```
*Device-side validation of a guest-written descriptor chain: index in range, length capped, buffer inside guest RAM with no wraparound, and a hard limit that catches loops.*

```
$ python3 l6_desc.py
head 0: ok: 2 buffers, 1024 bytes
head 2: reject: chain loops
head 4: reject: buffer runs outside guest RAM
head 5: reject: index 999 outside the queue
```

**How QEMU decides what is a security bug.** Its policy separates who can trigger a flaw: if a code path needs root inside the guest and only crashes QEMU (an `assert` or `abort`), that is "a self inflicted denial of service" and a hardening bug; if "an unprivileged guest OS account" can trigger it, it may be a security bug. Types that aim to be a security boundary are now annotated "secure" (only those are eligible for CVEs), and in recent QEMU releases `-compat insecure-input=reject` refuses to start a VM with any device not declared secure. Note the mismatch with the VMware advisories above, which assume an attacker with "local administrative privileges on a virtual machine": in a cloud, the customer *is* root in their guest, so guest-root bugs matter there.

> **warn:** "Only root in the guest can reach this device" is not a mitigation on a multi-tenant host. Every cloud customer is root in their own VM. Score device bugs by what a guest administrator can do.

**Quiz:** The virtio spec forbids drivers from building descriptor loops. Why must the device still check for loops?
A. Because the driver may be malicious; an unchecked loop would make the device spin or walk memory forever
B. Because the spec also requires it of devices
C. Because loops are allowed in packed virtqueues
D. It need not; the IOMMU breaks loops

*Answer:* A. Because the driver may be malicious; an unchecked loop would make the device spin or walk memory forever. A requirement on drivers constrains only honest drivers. The device runs on the host and processes hostile input, so it bounds chain length itself. The toy rejects a chain after QUEUE_SIZE descriptors.

**Quiz:** A guest-reachable QEMU device crashes on an assert, but only when the guest kernel sends a malformed command. According to QEMU's policy, how is it classified, and why might a cloud provider still care?
A. A security bug in all cases
B. Not a bug, because asserts are intended
C. A security bug only under TCG
D. A hardening bug, since guest root causes a self-inflicted denial of service; a provider still cares because a crash may hide a memory bug, and it should check that only the tenant's own VM is affected

*Answer:* D. A hardening bug, since guest root causes a self-inflicted denial of service; a provider still cares because a crash may hide a memory bug, and it should check that only the tenant's own VM is affected. QEMU treats guest-root-only aborts as self-inflicted DoS. That is fair when the only victim is the guest's own VM. Providers still fix them: the crash path may also reach memory corruption, and shared host resources must stay unaffected.

## Lesson 7: A toy emulated device: the bounds bug, the fix, and a fuzzer

Plain idea: build a tiny device model, break it the way real ones break, and fix it. **ToyFIFO** is made up for this course. The guest writes bytes to one data port. The first byte is a command; the next bytes are its parameters, collected into a 16-byte FIFO (first in, first out buffer). When all parameters have arrived, the command runs, and the position resets to 0 for the next command.

To mirror a C struct, the device's state is one flat buffer: the 16 FIFO bytes are followed directly by a 4-byte **DMA base address**, which tells the device where in guest memory to transfer data. In C, writing past the FIFO would overwrite that field; here we make the same layout explicit so the overwrite is visible.

One command, READ_ID, finishes later on a timer (real devices do this to model slow hardware), so its handler does *not* reset the position immediately.

```
# ToyFIFO: a made-up emulated device. The guest writes bytes to one data port.
# Byte 0 is a command, then its parameters. Device state is one flat buffer,
# like a C struct: a 16-byte FIFO followed by the DMA base address.
FIFO_LEN, DMA_OFF = 16, 16
PARAMS = {0x01: 2, 0x02: 0, 0x05: 1}          # ECHO, STATUS, READ_ID

class ToyFifoVulnerable:
    def __init__(self):
        self.mem = bytearray(20)              # fifo[16] + dma_base[4]
        self.mem[DMA_OFF:] = (0x8000).to_bytes(4, "little")
        self.pos, self.length = 0, 0
    def dma_base(self):
        return int.from_bytes(self.mem[DMA_OFF:], "little")
    def write_data(self, value):
        if self.pos == 0:                     # first byte: a command
            self.length = PARAMS.get(value, 0) + 1
        self.mem[self.pos] = value            # BUG: pos never checked
        self.pos += 1
        if self.pos == self.length:
            self.run_command(self.mem[0])
    def run_command(self, cmd):
        if cmd == 0x05:
            pass                              # READ_ID: finishes on a timer;
        else:                                 # pos is reset only then
            self.pos = 0
```
*The vulnerable device. The position is incremented on every write but never compared with the FIFO size. Saved, with the fix below, as toydev.py.*

Trace one hostile sequence: the guest sends READ_ID (0x05) and its one parameter, then keeps writing 0x41 bytes. A normal command would reset `pos` to 0 after its parameters. READ_ID leaves it at 2, waiting for the timer. Every further byte lands at `mem[pos]` and increments `pos`: through the end of the FIFO at 15, and on into the DMA base at 16 to 19.

**Animation: ToyFIFO memory while the guest keeps writing after READ_ID**
1. After READ_ID and its parameter: bytes 0 and 1 are used, pos = 2. The DMA base (cells 16 to 19, little-endian 0x00008000) is intact.
2. The command is waiting on its timer, so pos is not reset. The guest's next 14 bytes fill the rest of the FIFO: still inside the buffer, but already more than READ_ID takes.
3. Bytes 17 and 18 go to cells 16 and 17: nothing compares pos with 16, so the writes continue into the DMA base field.
4. After 20 bytes the DMA base reads 0x41414141, a value the guest chose. The device would now transfer data to an address outside what the guest was given.

```

class ToyFifoFixed(ToyFifoVulnerable):
    def write_data(self, value):
        if self.pos == 0:
            if value not in PARAMS:           # unknown command: reject
                return "error: bad command"
            self.length = PARAMS[value] + 1
        elif self.pos >= self.length:         # busy: command already complete
            return "error: busy"
        if self.pos >= FIFO_LEN:              # belt and braces: never index
            self.pos = 0                      # past the buffer
            return "error: overflow"
        self.mem[self.pos] = value
        self.pos += 1
        if self.pos == self.length:
            self.run_command(self.mem[0])
```
*The fix. Three independent checks: reject unknown commands, refuse bytes while a command is still pending, and never index past the FIFO.*

```
from toydev import ToyFifoVulnerable, ToyFifoFixed
guest_bytes = [0x05, 0x00] + [0x41] * 18      # READ_ID, then keep writing

for cls in (ToyFifoVulnerable, ToyFifoFixed):
    dev = cls()
    results = [dev.write_data(b) for b in guest_bytes]
    errors = sorted({r for r in results if r})
    print(f"{cls.__name__:18} pos={dev.pos:2}  dma_base={dev.dma_base():#010x}  {errors}")
```
*Send the same 20 guest bytes to both versions.*

```
$ python3 l7_run.py
ToyFifoVulnerable  pos=20  dma_base=0x41414141  []
ToyFifoFixed       pos= 2  dma_base=0x00008000  ['error: busy']
```

**Why the fix works.** The root cause was a position that could grow without limit while a command was pending. The fixed device keeps a small **state machine**: once a command's parameters are complete, further bytes get "busy" until the command finishes, so `pos` cannot advance. The `pos >= FIFO_LEN` check is defence in depth: even if a future command forgets the busy rule, the index cannot leave the buffer. Rejecting unknown commands removes a whole class of "default handler" surprises.

An alternative fix, the one QEMU chose for VENOM in the next lesson, is to wrap the index with a modulo so it always stays inside the buffer. That stops memory corruption but keeps accepting nonsense; rejecting and signalling an error is easier to reason about.

**Finding it before an attacker does.** Device models are ideal targets for **fuzzing** (feeding many random or mutated inputs and watching for crashes or broken invariants). The fuzzer below sends random byte sequences, biased towards real command bytes, and checks one invariant after each run: the DMA base must never change because of data the guest wrote. Real projects do this continuously: QEMU documents its own [virtual-device fuzzing infrastructure](https://www.qemu.org/docs/master/devel/testing/fuzzing.html), built on clang and libFuzzer. Here, Python's `IndexError` stands in for the crash a C sanitizer would report.

```
import random
from toydev import ToyFifoVulnerable, ToyFifoFixed

def fuzz(cls, runs=2000, seed=1):
    rng = random.Random(seed)
    for i in range(runs):
        dev = cls()
        data = [rng.choice([0x01, 0x02, 0x05, rng.randrange(256)])
                for _ in range(rng.randrange(1, 40))]
        try:
            for b in data:
                dev.write_data(b)
        except IndexError:
            return f"run {i}: crashed (wrote past the end of device memory)"
        if dev.dma_base() != 0x8000:          # invariant: guest bytes must
            return f"run {i}: dma_base corrupted to {dev.dma_base():#x}"
    return f"{runs} runs, invariant held"

for cls in (ToyFifoVulnerable, ToyFifoFixed):
    print(f"{cls.__name__:18} {fuzz(cls)}")
```
*A 20-line invariant fuzzer: random guest writes, then check that guest data never reached the DMA base.*

```
$ python3 l7_fuzz.py
ToyFifoVulnerable  run 2: crashed (wrote past the end of device memory)
ToyFifoFixed       2000 runs, invariant held
```

> **key:** Every device model is a parser for attacker input. Keep explicit state (idle, collecting, busy), bound every index by the buffer it indexes, reject what you do not understand, and fuzz with invariants about *what guest data may reach*, not just "does it crash".

**Quiz:** Why did only READ_ID trigger the overflow in the vulnerable ToyFIFO, while ECHO did not?
A. READ_ID has more parameters than the FIFO holds
B. ECHO is rejected as unknown
C. ECHO's handler resets pos when its parameters are complete; READ_ID defers the reset to a timer, so further guest bytes keep incrementing pos
D. READ_ID writes to the DMA base by design

*Answer:* C. ECHO's handler resets pos when its parameters are complete; READ_ID defers the reset to a timer, so further guest bytes keep incrementing pos. The bug is the combination of an unchecked index and one code path that delays the reset. That is the same shape as VENOM, where most of the 32 FDC command handlers reset the position immediately but two did not.

**Predict:** The fuzzer found the vulnerable device's bug at run 2 by catching an IndexError. In a C device model, the same write would not raise an exception. What would you add so the C fuzzer still notices?

*Answer:* Build the device model with a memory-error detector such as AddressSanitizer (which turns an out-of-bounds write into an immediate crash with a report), and check invariants after each input, like the DMA base check here. Without either, a C overflow silently corrupts adjacent fields and the fuzzer sees nothing.

**Quiz:** The fixed device rejects bytes while a command is pending AND checks pos against FIFO_LEN. Which statement about the second check is right?
A. It is defence in depth: if a later change breaks the busy rule, the index still cannot leave the buffer
B. It is redundant and should be removed
C. It replaces the need for the busy state
D. It is needed because Python lists grow automatically

*Answer:* A. It is defence in depth: if a later change breaks the busy rule, the index still cannot leave the buffer. Layered checks protect against future edits. The busy state is the real fix for this bug; the bounds check makes the whole class of position bugs impossible regardless of command logic.

## Lesson 8: Case: VENOM, the floppy controller every guest had

**What broke.** On 13 May 2015, Jason Geffner of CrowdStrike disclosed **VENOM** (CVE-2015-3456; the name stands for Virtualized Environment Neglected Operations Manipulation): a buffer overflow in QEMU's emulated **FDC** (floppy disk controller), reachable from a guest. Xen's advisory XSA-133 summarised it: the FDC code "did not correctly bounds check accesses to an array and therefore was vulnerable to a buffer overflow attack", letting a guest "take over the qemu process". Because QEMU's device models are shared, KVM and Xen HVM guests were affected.

The part defenders remember: hardly anyone used virtual floppies, and it did not matter. [Red Hat's advisory](https://access.redhat.com/articles/1444903): the issue is exploitable "even if a guest does not explicitly have a virtual floppy disk configured", because the controller "is initialized for every x86 and x86_64 guest regardless of the configuration and cannot be removed or disabled".

**The mechanism, at write-up level.** Geffner's technical post explains that the FDC used a 512-byte FIFO. The guest sends a command byte and parameters to the FIFO I/O port; `fdctrl_write_data()` stores each byte at `fifo[data_pos++]`. Of the 32 commands, 30 reset `data_pos` to 0 as soon as they finish. Two did not: READ ID started a 20 ms timer and reset the position only when it fired, and DRIVE SPECIFICATION COMMAND could be left waiting for more parameters. During that window, every extra byte from the guest kept incrementing `data_pos` past the end of the 512-byte buffer. ToyFIFO in lesson 7 has the same shape.

**Animation: The READ ID window (simplified from the CrowdStrike write-up)**
1. The guest sends READ ID and its parameter. The handler arms a 20 ms result timer instead of resetting data_pos.
2. Inside the window the guest keeps writing to the FIFO port. Each byte is stored and data_pos keeps growing: nothing compares it with 512.
3. When the timer fires at about 21 ms, data_pos goes back to 0, but host memory beyond the FIFO has already been overwritten with guest data.
4. After the fix, every access computes pos modulo 512, so the same writes wrap around inside the buffer instead of leaving it.

**What fixed it.** The patch by Petr Matousek of Red Hat, titled "fdc: force the fifo access to be in bounds of the allocated buffer", changed the position variables from signed `int` to `uint32_t` and reduced every index modulo `FD_SECTOR_LEN` (512) before using it, in the write path, the read path and the DRIVE SPECIFICATION handler. The excerpt below is the write path, simplified from XSA-133's patch file.

```
/* hw/block/fdc.c, fdctrl_write_data(): before */
    int pos;
    ...
    fdctrl->fifo[fdctrl->data_pos++] = value;   /* index never bounded */

/* after (CVE-2015-3456 fix) */
    uint32_t pos;
    ...
    pos = fdctrl->data_pos++;
    pos %= FD_SECTOR_LEN;                      /* FD_SECTOR_LEN is 512 */
    fdctrl->fifo[pos] = value;                 /* always inside fifo[] */
```
*The fix in C, the language of the bug. Wrapping keeps memory safe; it does not make the device reject the extra bytes, which is why ToyFIFO's fix adds a state check as well.*

**What limited the damage.** XSA-133 notes that Xen guests whose device model ran in a **stub domain** were "only vulnerable to takeover of that service domain", and that PV-only and Arm systems were not affected. Red Hat pointed to sVirt and seccomp: they "restrict host's QEMU process privileges and resource access" and "might mitigate the impact". Both are lesson 5's argument in practice: the bug was the same everywhere; the blast radius depended on the sandbox around the device model.

**Disclosure.** Xen's advisory carries a rule worth reading: during the embargo, patching was allowed, but switching to stub domains was *not* allowed on public clouds, "because this configuration change may be visible to the guest". Lesson 9 explains the pre-disclosure process behind that.

> **key:** VENOM's lasting lesson is about inventory, not floppies: a legacy device that "cannot be removed or disabled" was guest-reachable on every x86 VM. Know which device models your VMs expose, prefer machine types with fewer of them, and sandbox the process that runs them.

**Quiz:** Why were hosts vulnerable to VENOM even when no VM had a virtual floppy disk configured?
A. QEMU initialised the floppy controller for every x86 guest regardless of configuration, so its I/O ports were always reachable
B. The floppy driver was loaded in the host kernel
C. Guests could hot-plug a floppy drive themselves
D. The exploit used the CD-ROM controller instead

*Answer:* A. QEMU initialised the floppy controller for every x86 guest regardless of configuration, so its I/O ports were always reachable. Per Red Hat, the FDC was initialised for every x86 and x86_64 guest and could not be removed or disabled. The attack surface was the controller's register interface, not a disk image.

**Quiz:** Two Xen hosts are equally unpatched for VENOM. Host A runs HVM guests with the device model in dom0; host B uses qemu-dm stub domains. What does XSA-133 say about host B?
A. It is not vulnerable at all
B. It is more vulnerable, because stub domains share memory with dom0
C. It is vulnerable only to takeover of the stub (service) domain, not of dom0
D. Stub domains only help PV guests

*Answer:* C. It is vulnerable only to takeover of the stub (service) domain, not of dom0. XSA-133: guests using a qemu-dm stubdomain 'are only vulnerable to takeover of that service domain'. The bug is unchanged; the privileges it yields are much smaller.

## Lesson 9: Xen: guest types, stub domains and the XSA process

Plain idea: Xen offers several kinds of guest, and each kind moves the attack surface. Its `xl.cfg` manual defines three:

- **PV** (paravirtualised): for "Xen-aware guest operating systems"; the guest kernel is modified to call Xen with **hypercalls** instead of touching hardware. Still the default type on x86, per the manual.
- **HVM** (hardware virtual machine): "a fully virtualised computer with emulated BIOS, disk and network peripherals", so a QEMU device model is needed.
- **PVH**: "a lightweight HVM-like guest without a device model and without many of the emulated devices available to HVM guests".

Each Xen security advisory is an **XSA**, numbered in sequence on xenbits.xen.org; the list passed XSA-530 in 2026. Reading a few shows which guest type each bug class needs.

**PV page tables: trusting the guest's own tables.** A PV guest has no EPT. It writes its own page tables and asks Xen to install them; Xen must validate every entry so that the guest can only map its own pages, and never get a writable mapping of a page Xen relies on staying read-only (such as the page tables themselves). That validation code *is* the memory wall for PV guests.

**XSA-148** (October 2015, credited to a researcher at Alibaba) broke it: "The code to validate level 2 page table entries is bypassed when certain conditions are satisfied. This means that a PV guest can create writeable mappings using super page mappings." Such mappings "can violate Xen intended invariants for pages which Xen is supposed to keep read-only." Impact: "Malicious PV guest administrators can escalate privilege so as to control the whole system." Affected: Xen 3.4 onward, x86 only. Mitigation offered: "Running only HVM guests will avoid this vulnerability."

**Animation: A Xen host and where two classic XSAs land**
1. Four guest configurations on one Xen host. Device models live in dom0 or in a stub domain; PV guests hand their page tables to Xen to validate.
2. XSA-133 (VENOM): HVM guest 1's device model runs in dom0, so a QEMU takeover lands in the domain that controls the host.
3. Same bug, HVM guest 2: its QEMU runs in a stub domain, so the attacker gets only that service domain's rights.
4. XSA-148: a PV guest's level 2 entries skip validation, giving it writable mappings of pages Xen keeps read-only, and from there the whole system.
5. The PVH guest has no device model and its memory is confined by hardware nested paging, so neither class reaches it this way.

**Design responses.** Xen's later options show the same direction as lesson 5: give each piece less to trust. `device_model_stubdomain_override` moves an HVM guest's QEMU out of dom0. PVH removes the device model entirely. And `pvshim` boots a legacy PV guest "within a PVH container", so that "processor hardware extensions are used to separate its address space to mitigate the Meltdown attack (CVE-2017-5754)". Xen also supports **driver domains**, small VMs that own a physical device and its backend instead of dom0.

```
# Flag Xen guest configs by where a guest-reachable bug would land.
# Guest types and options are those documented in xl.cfg(5).
GUESTS = {
    "web1":  {"type": "pvh"},
    "db1":   {"type": "hvm", "device_model_stubdomain_override": 1},
    "old7":  {"type": "pv"},
    "win2k": {"type": "hvm"},
}
for name, cfg in GUESTS.items():
    t = cfg["type"]
    if t == "pv":
        note = "PV page tables validated by Xen itself (XSA-148 class); move to PVH/HVM"
    elif t == "hvm" and not cfg.get("device_model_stubdomain_override"):
        note = "QEMU device model runs in dom0 (XSA-133 class lands there)"
    elif t == "hvm":
        note = "device model in a stub domain: a QEMU bug gets only its rights"
    else:
        note = "no device model at all"
    print(f"{name:6} {t:4} {note}")
```
*Classify a host's guests by where a guest-reachable bug would land (synthetic configs; option names from xl.cfg).*

```
$ python3 l9_xen.py
web1   pvh  no device model at all
db1    hvm  device model in a stub domain: a QEMU bug gets only its rights
old7   pv   PV page tables validated by Xen itself (XSA-148 class); move to PVH/HVM
win2k  hvm  QEMU device model runs in dom0 (XSA-133 class lands there)
```

**The XSA process.** Xen publishes a detailed security policy. A reported issue gets, by default, one working week for the security team to prepare an advisory and patches, then two working weeks during which the advisory goes only to a **pre-disclosure list** of organisations (large Xen users and vendors) before public release. List members must keep it confidential and may deploy fixes during the embargo only "if (and only if) the Security Team grants permission". After release, the policy promises "post embargo transparency" about decisions made in private.

That is why XSA-133 forbade switching to stub domains on public clouds during the embargo: a guest could notice the configuration change and infer the bug. For defenders running Xen, the practical lessons are to track XSAs (or your vendor's rebuilds of them), and if you run a large deployment, to ask about joining the list.

**Quiz:** XSA-148 offered 'Running only HVM guests' as a mitigation. Why does that work?
A. HVM guests run faster, so the race is lost
B. HVM guests cannot use large pages
C. HVM guests do not have their page tables validated by Xen's PV code; their memory is confined by hardware nested paging instead
D. HVM guests run on Arm only

*Answer:* C. HVM guests do not have their page tables validated by Xen's PV code; their memory is confined by hardware nested paging instead. The bug was in Xen's validation of PV guest page tables. HVM guests use EPT/NPT, so that validation path is never used for them and a guest cannot reach it.

**Quiz:** During an XSA embargo, a cloud operator on the pre-disclosure list wants to switch every guest to stub domains, a change visible to guests. What does the XSA-133 text say?
A. Allowed: any mitigation can be deployed
B. Allowed only on Arm
C. Required before patching
D. Not allowed on public clouds, because the change may be visible to the guest and reveal the issue

*Answer:* D. Not allowed on public clouds, because the change may be visible to the guest and reveal the issue. XSA-133 permitted deploying the patches, but not the stubdomain mitigation on public cloud systems, 'because this configuration change may be visible to the guest'.

## Lesson 10: Case: the 2025 ESXi escape chain, VMSA-2025-0004

**What happened.** On 4 March 2025 Broadcom published **VMSA-2025-0004** for VMware ESXi, Workstation and Fusion, crediting the Microsoft Threat Intelligence Center (MSTIC) for reporting three bugs, and for each stating that Broadcom "has information to suggest that exploitation ... has occurred in the wild". The same day CISA added all three to its **KEV** (Known Exploited Vulnerabilities) catalogue, which gives US federal agencies a remediation deadline (here 25 March 2025). The advisory listed no workarounds.

The three, in the advisory's words:

- **CVE-2025-22224**, VMCI, CVSSv3 9.3: "a TOCTOU (Time-of-Check Time-of-Use) vulnerability that leads to an out-of-bounds write". A guest administrator "may exploit this issue to execute code as the virtual machine's VMX process running on the host".
- **CVE-2025-22226**, HGFS, 7.1: "an out-of-bounds read" that may "leak memory from the vmx process".
- **CVE-2025-22225**, ESXi, 8.2: "A malicious actor with privileges within the VMX process may trigger an arbitrary kernel write leading to an escape of the sandbox."

**Animation: How the three bugs fit together, per the advisory**
1. Starting point: administrator rights inside one VM. In a cloud or hosting provider, every customer has this.
2. The VMCI race gives an out-of-bounds write and code execution as that VM's VMX process. The HGFS read leaks VMX memory, the kind of information a reliable exploit needs.
3. The VMX process is a sandbox. The third bug, an arbitrary kernel write reachable from inside it, is what turns a process compromise into a host compromise.
4. With the kernel, the attacker reaches every VM and datastore on the host. CISA's KEV entry for CVE-2025-22225 is marked as known to be used in ransomware campaigns.

**The bug class, in miniature.** VMCI's details are not public, but its class is: a **TOCTOU** on memory the guest shares with the device, often called a **double fetch**. The device reads a length from guest memory, checks it, then reads it *again* to use it. A second guest vCPU changes the value between the two reads. The made-up device below shows the shape and the standard fix: copy the value into host memory once, then check and use only the copy. The Windows kernel and driver security course teaches the same rule for buffers a driver reads from user mode.

```
# Made-up paravirtual device: the guest puts {length, payload} in shared
# memory; the device copies the payload into a 64-byte host buffer.
BUF_LEN = 64

class SharedPage:                       # guest memory the device can read
    def __init__(self, length, race=None):
        self.length, self.race, self.reads = length, race, 0
    def read_length(self):
        self.reads += 1
        if self.reads == 2 and self.race:   # another guest vCPU writes
            self.length = self.race         # between the two reads
        return self.length

def handle_vulnerable(page):
    if page.read_length() > BUF_LEN:    # time of check: fetch 1
        return "rejected"
    n = page.read_length()              # time of use:   fetch 2
    return f"copy {n} bytes into {BUF_LEN}-byte buffer" + (
        "  OUT OF BOUNDS" if n > BUF_LEN else "")

def handle_fixed(page):
    n = page.read_length()              # fetch once into host memory
    if n > BUF_LEN:
        return "rejected"
    return f"copy {n} bytes into {BUF_LEN}-byte buffer"

for race in (None, 4096):
    print(f"race={race}: vulnerable: {handle_vulnerable(SharedPage(32, race))}")
    print(f"race={race}: fixed:      {handle_fixed(SharedPage(32, race))}")
```
*A made-up paravirtual device with a double fetch. The 'race' argument simulates another guest vCPU writing between the device's two reads.*

```
$ python3 l10_toctou.py
race=None: vulnerable: copy 32 bytes into 64-byte buffer
race=None: fixed:      copy 32 bytes into 64-byte buffer
race=4096: vulnerable: copy 4096 bytes into 64-byte buffer  OUT OF BOUNDS
race=4096: fixed:      copy 32 bytes into 64-byte buffer
```

**History repeats: Cloudburst, 2009.** Sixteen years earlier, VMware's VMSA-2009-0006 fixed CVE-2009-1244, "a critical vulnerability in the virtual machine display function" that "might allow a guest operating system to run code on the host". Kostya Kortchinsky of Immunity presented it at Black Hat USA 2009 as **Cloudburst**: "3/4 bugs" in the emulated SVGA II video card, such as a 2D copy command whose signed bounds checks let a guest read and write host memory, in Workstation, Fusion and ESX alike.

**Trend data: Pwn2Own.** VMware products have been targets in Pwn2Own, the hacking contest run by Trend Micro's Zero Day Initiative (ZDI), since 2016. At Pwn2Own Berlin on 16 May 2025, Nguyen Hoang Thach of STAR Labs SG "used a single integer overflow to exploit VMware ESXi - a first in Pwn2Own history", earning USD 150,000; the next day Corentin Bayet of REverse Tactics exploited ESXi with two bugs and Synacktiv's team exploited Workstation. Broadcom's VMSA-2025-0013 (July 2025) fixed the bugs: in VMXNET3, VMCI, PVSCSI and vSockets, all virtual devices.

> **key:** Escapes are chains: a device bug for code execution in the per-VM process, often a leak to make it reliable, then a sandbox or kernel bug to reach the host. Each link is a place to defend: fewer devices, a tight per-VM sandbox, and fast patching when a vendor says "exploited in the wild".

**Quiz:** In VMSA-2025-0004, why was CVE-2025-22225 (kernel write) needed if CVE-2025-22224 already gave code execution?
A. It was not needed; the two are alternatives
B. 22225 was needed to log in to the guest first
C. 22224 gives code execution only as the per-VM VMX process, which is sandboxed; 22225 lets code in that process write the kernel and escape the sandbox
D. 22225 bypasses the IOMMU

*Answer:* C. 22224 gives code execution only as the per-VM VMX process, which is sandboxed; 22225 lets code in that process write the kernel and escape the sandbox. Broadcom's own text: 22224 yields execution 'as the virtual machine's VMX process', and 22225 lets an actor 'with privileges within the VMX process' trigger a kernel write 'leading to an escape of the sandbox'. The sandbox forced a chain.

**Quiz:** In the double-fetch toy, which change fixes the bug?
A. Reading the length from shared memory once into host memory, then checking and using that copy
B. Checking the length twice
C. Adding a sleep between the reads
D. Making BUF_LEN larger

*Answer:* A. Reading the length from shared memory once into host memory, then checking and using that copy. The guest can change shared memory at any time. Only a private copy is stable between check and use. Checking twice still leaves a window; a sleep widens it; a bigger buffer just moves the limit.

## Lesson 11: Case: Hyper-V's vmswitch, and how to read a hypervisor advisory

**Recall the design** from lesson 5: a Hyper-V guest's synthetic network card is a VSC (virtualization service consumer) in the guest that sends requests over VMBus to a VSP (virtualization service provider) in the root partition. For networking, that VSP is the host driver `vmswitch.sys`, the virtual switch. It is kernel code in the partition that controls the hardware, reachable by messages every guest can send. (The Windows kernel and driver security course, *Windows kernel and driver security: BYOVD and kernel hardening*, covers how Windows itself also uses Hyper-V for virtualization-based security, VBS.)

**CVE-2021-28476** was fixed on 11 May 2021 and scored 9.9 by Microsoft. MSRC's FAQ explains the impact: "This issue allows a guest VM to force the Hyper-V host's kernel to read from an arbitrary, potentially invalid address." Usually that means a host **bugcheck** (a blue-screen crash), taking down every VM on it. But "it is possible to read from a memory mapped device register corresponding to a hardware device attached to the Hyper-V host which may trigger additional, hardware device specific side effects that could compromise the Hyper-V host's security."

**Animation: The vmswitch path (simplified from the finders' write-up)**
1. The guest's network driver sends an RNDIS (Remote Network Driver Interface Specification) message carrying an OID (object identifier) request: a query or setting for the virtual NIC.
2. VMBus delivers it to the networking VSP in the root partition's kernel.
3. One OID wraps an inner request that holds a pointer. vmswitch used that guest-supplied value without validating it.
4. The host kernel reads from the address the guest chose: usually a crash of the whole host; if it hits a device register, device-specific side effects.
5. After Microsoft's May 2021 update the bad request no longer reaches the read. The finders blamed a too-permissive channel: the real guest driver never sends this request, so an allow-list of expected messages would close the path.

**Who found it and how.** Ophir Harpaz of Guardicore Labs (now part of Akamai) and Peleg Hadar of SafeBreach Labs found it with **hAFL1**, their fuzzer for Hyper-V, and presented it at Black Hat USA 2021. Their write-up describes RNDIS set messages (a Microsoft message format for network devices) over VMBus carrying an `OID_SWITCH_NIC_REQUEST`, which wraps an inner request; "vmswitch never validates the value of OidRequest", so it could dereference a guest-chosen pointer. They found that the vulnerable code first appeared in a vmswitch build from August 2019, so it was in production for about a year and a half. Two lessons for defenders: device-side validation again (lesson 6), and a design point the finders made: netvsc, the legitimate guest driver, never sends this OID, yet vmswitch accepted it from a guest, which they called a too-permissive channel. An allow-list of expected message types would have closed it.

**Reading an advisory: what crosses a boundary?** CVSS (the Common Vulnerability Scoring System) version 3.1 has a **Scope** metric: "whenever the impact of a vulnerability breaches a security/trust boundary and impacts components outside the security scope in which vulnerable component resides, a Scope change occurs". For hypervisors, `S:C` (scope changed) is the quickest flag for "guest reaches host".

Compare **CVE-2025-21333**, exploited in the wild and added to KEV on 14 January 2025, titled "Windows Hyper-V NT Kernel Integration VSP Elevation of Privilege". It sounds like an escape, but MSRC's FAQ says the component serves "container-type VMs, such as Windows Sandbox and Microsoft Defender Application Guard", "is not in a traditional Hyper-V VM environment", and the result is SYSTEM on the local machine. Its vector is local with scope unchanged. Urgent, because it is exploited, but a local privilege escalation, not a VM escape. Also read Privileges Required against the impact text: Broadcom scores CVE-2025-22224 as Privileges Required: None, although the attacker needs admin rights inside the guest.

```
# Triage hypervisor advisories by their CVSS 3.1 vectors (as published).
ADVISORIES = {
    "CVE-2021-28476 Hyper-V vmswitch":  "AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H",
    "CVE-2025-21333 Hyper-V NT VSP":    "AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H",
    "CVE-2025-22224 ESXi VMCI":         "AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
}
AV = {"N": "network", "A": "adjacent", "L": "local", "P": "physical"}

for name, vector in ADVISORIES.items():
    m = dict(part.split(":") for part in vector.split("/"))
    crosses = m["S"] == "C"     # impact beyond the vulnerable component's scope
    print(f"{name:34} AV={AV[m['AV']]:8} PR={m['PR']}  "
          f"{'scope CHANGED: crosses a boundary' if crosses else 'scope unchanged'}")
```
*Triage three advisories by their published CVSS 3.1 vectors.*

```
$ python3 l11_cvss.py
CVE-2021-28476 Hyper-V vmswitch    AV=network  PR=L  scope CHANGED: crosses a boundary
CVE-2025-21333 Hyper-V NT VSP      AV=local    PR=L  scope unchanged
CVE-2025-22224 ESXi VMCI           AV=local    PR=N  scope CHANGED: crosses a boundary
```

> **warn:** Do not triage by product name. "Hyper-V" in a title does not mean guest-to-host, and a 9.9 with "Exploitation Less Likely" (CVE-2021-28476) may be less urgent today than a 7.8 that is already exploited (CVE-2025-21333). Read the impact text, the scope, and the KEV status together.

**Quiz:** CVE-2021-28476 usually led to a host crash rather than code execution. Why was it still scored 9.9?
A. A guest could crash the host (every tenant down) over a network-reachable path with low privileges, scope changed, and reads of device registers could have further side effects
B. Because Microsoft scores all Hyper-V bugs as critical
C. Because it was exploited in the wild
D. Because the bug was in a user-mode process

*Answer:* A. A guest could crash the host (every tenant down) over a network-reachable path with low privileges, scope changed, and reads of device registers could have further side effects. The vector is AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H. The scope change (guest to host) and the high impact ratings drive the score. MSRC listed it as not exploited, 'Exploitation Less Likely'.

**Quiz:** Which signal in an advisory most directly says 'a guest can affect the host or other guests'?
A. The word 'Hyper-V' or 'ESXi' in the title
B. A base score above 9.0
C. CVSS Scope: Changed (S:C), backed by impact text describing the host
D. Attack Vector: Network

*Answer:* C. CVSS Scope: Changed (S:C), backed by impact text describing the host. Scope captures crossing a security authority's boundary. Titles mislead (CVE-2025-21333), scores mix many factors, and AV:N describes the path, not the boundary.

## Lesson 12: The management plane: ESXiArgs, SLP and locking down hosts

Plain idea: you do not need a VM escape if you can log in to the hypervisor, or exploit a service on its management interface. The **management plane** is everything used to administer the host: web consoles, SSH, APIs, discovery services, and managers such as vCenter. Whoever controls it controls every VM on the host.

**ESXiArgs, February 2023.** On 3 February 2023 France's [CERT-FR](https://www.cert.ssi.gouv.fr/alerte/CERTFR-2023-ALE-015/) warned of campaigns encrypting VMware ESXi hosts. Attackers seemed to target **SLP** (Service Location Protocol, a network discovery service), where VMware had fixed several bugs, notably CVE-2020-3992 and CVE-2021-21974. Exploit code had been public since at least May 2021, and the hosts hit appeared to be ESXi 6.x before 6.7. CVE-2021-21974 was an OpenSLP heap overflow reachable by "a malicious actor residing within the same network segment as ESXi who has access to port 427", fixed in [VMSA-2021-0002](https://www.vmware.com/security/advisories/VMSA-2021-0002.html) on 23 February 2021: almost two years before the campaign.

**Animation: From patch to mass exploitation (months after the February 2021 fix)**
1. February 2021: VMSA-2021-0002 fixes the OpenSLP heap overflow CVE-2021-21974. Every host patched from here on is safe from it.
2. From about May 2021, according to CERT-FR, exploit code for the SLP bugs is public. Unpatched, internet-facing hosts are now exposed to anyone.
3. February 2023, month 24: the ESXiArgs campaign encrypts thousands of unpatched, exposed hosts. CISA and the FBI later count over 3,800.
4. Days later: CERT-FR (3 Feb), the CISA and FBI advisory with a recovery script (8 Feb), and a new attack wave the same day that encrypted more of each file.

**What the ransomware did, and why recovery was sometimes possible.** The joint CISA and FBI advisory AA23-039A (8 February 2023) says ESXiArgs "encrypts configuration files associated with the VMs; it does not encrypt flat files", so victims could sometimes rebuild the small descriptor files from the untouched `-flat.vmdk` disk data. CISA published a recovery script on GitHub and warned to review it before use. CERT-FR's update of 10 February reported that a new wave starting 8 February changed the encryption to cover more of large files, making restoration much harder or impossible. CISA's recommendations were blunt: update ESXi, "disabling the Service Location Protocol (SLP) service", and "Ensure the ESXi hypervisor is not exposed to the public internet."

The lesson is not the specific CVE: CISA itself only said actors "may be exploiting known vulnerabilities". It is that an unpatched, internet-reachable management service on a hypervisor turns one bug into thousands of encrypted hosts.

**Locking a host down.** Broadcom's KB on **lockdown mode** describes two levels. In *normal* mode the host is managed through vCenter, and the DCUI (Direct Console User Interface, the host's local console) stays available only to listed **exception users** with admin rights and to users named in the `DCUI.Access` option, for emergencies. In *strict* mode the DCUI service is stopped too; if vCenter is lost, "the ESXi host becomes unavailable unless the ESXi Shell and SSH services are enabled and Exception Users are defined". The KB warns that "Adding ESXi administrators to this list defeats the purpose of lockdown mode."

**execInstalledOnly** is ESXi's answer to dropped binaries: a host runs only programs from installed packages (VIBs, vSphere Installation Bundles). Broadcom's KB 344815 gives the exact log lines when ESXi 8.0 blocks or merely warns about a non-installed binary, and when the protection is switched off. Elastic, maker of the Elasticsearch-based Elastic Security platform, ships a prebuilt detection rule for the switch-off. The scanner below uses those formats.

```
# Scan forwarded ESXi logs (synthetic lines in the formats Broadcom's KB
# 344815 documents) and a host's settings (synthetic) for warning signs.
VOBD = """\
2026-11-02T03:14:07Z [esx.audit.uw.security.User.ExecInstalledOnly.disabled] ExecInstalledOnly has been disabled.
2026-11-02T03:15:41Z [vob.uw.exec.installonly.violation] Execution of non-installed file prevented: /tmp/enc
2026-11-02T03:16:02Z [vob.uw.exec.installonly.warning] Execution of non-installed file: /tmp/enc
"""
HOST = {"slpd_running": True, "lockdown": "disabled", "ssh": True}

RULES = {
    "ExecInstalledOnly.disabled": "HIGH  protection switched off",
    "installonly.violation":      "MED   unknown binary blocked",
    "installonly.warning":        "HIGH  unknown binary allowed",
}
for line in VOBD.splitlines():
    for key, verdict in RULES.items():
        if key in line:
            print(verdict, "|", line[11:19], line.split("] ")[1])

if HOST["slpd_running"]:          print("FIX   SLP running: disable it (ESXiArgs)")
if HOST["lockdown"] == "disabled": print("FIX   lockdown mode off")
if HOST["ssh"]:                   print("FIX   SSH enabled outside maintenance")
```
*Scan forwarded ESXi vobd.log lines (synthetic, in the formats from Broadcom KB 344815) and a host's settings for the signs that preceded host-wide encryption.*

```
$ python3 l12_esxi.py
HIGH  protection switched off | 03:14:07 ExecInstalledOnly has been disabled.
MED   unknown binary blocked | 03:15:41 Execution of non-installed file prevented: /tmp/enc
HIGH  unknown binary allowed | 03:16:02 Execution of non-installed file: /tmp/enc
FIX   SLP running: disable it (ESXiArgs)
FIX   lockdown mode off
FIX   SSH enabled outside maintenance
```

**Defender view.** Prevent: patch ESXi and vCenter on vendor and KEV timelines; disable SLP and SSH; never expose management interfaces to the internet; put them on a separate management network; use lockdown mode and execInstalledOnly; keep hosts joined to Active Directory (AD, Microsoft's directory service) out of reach of ordinary domain accounts (CVE-2024-37085, which let anyone able to re-create a configured AD admin group take over the host, is in KEV as used by ransomware). Detect: forward ESXi logs off the host (an attacker with root on it can edit local logs), and alert on SSH enablement, execInstalledOnly changes, new local accounts and mass VM power-offs. Respond: isolate the host, preserve logs, rebuild from known-good media and restore VMs from backups the attacker could not reach.

**Quiz:** CVE-2021-21974 was patched in February 2021. Why were thousands of hosts still encrypted in February 2023?
A. Many hosts stayed unpatched (including end-of-life 6.x versions) with SLP reachable from the internet, and exploit code had been public since 2021
B. The patch did not work
C. ESXiArgs used a new zero-day only
D. Lockdown mode was on by default and blocked patching

*Answer:* A. Many hosts stayed unpatched (including end-of-life 6.x versions) with SLP reachable from the internet, and exploit code had been public since 2021. CERT-FR and CISA both point at unpatched, out-of-date or end-of-life hosts with exposed services. The fix existed for two years; exposure plus delay did the rest.

**Quiz:** An admin enables strict lockdown mode on every host, with no exception users and SSH disabled, and vCenter then fails. What happens, per Broadcom's KB?
A. Hosts fall back to normal lockdown automatically
B. The DCUI still allows root to log in
C. Nothing; strict mode only affects the web client
D. The hosts become unmanageable until vCenter is restored; if it cannot be, reinstalling ESXi may be required

*Answer:* D. The hosts become unmanageable until vCenter is restored; if it cannot be, reinstalling ESXi may be required. Strict mode stops the DCUI. Without exception users and SSH or Shell enabled, losing vCenter leaves no way in, and the KB says a reinstall may be required. Plan break-glass access before turning it on.

## Lesson 13: Side channels across VMs: what the hypervisor must flush and isolate

Plain idea: two VMs that never share a byte of memory still share a CPU core's caches, internal buffers and branch predictors. These are transient-execution bugs: the CPU runs instructions speculatively, discards the results, but leaves traces in caches and buffers. **Spectre** abuses mistrained branch prediction; **L1TF** (L1 Terminal Fault, also called Foreshadow) reads the L1 data cache through a page table entry marked not present; **MDS** (Microarchitectural Data Sampling) leaks data from CPU internal buffers. The Side channels and hardware security course covers the attacks in depth. This lesson is about the hypervisor's side of the bargain: what it must clean up at each **VM entry** and **VM exit**, and what it must keep apart in time and space.

Tiny example: VM A and the host kernel run on the two **hyperthreads** (SMT siblings: two logical CPUs sharing one physical core) of core 0. Flushing core 0's L1 data cache when VM A enters does nothing about data the host brings into that same cache a microsecond later from the sibling thread.

**L1TF in a VM.** Linux's L1TF documentation explains why VMs are special: a malicious guest controls its own page table entries directly, so it can aim the flaw at host physical memory, but "only ... data which is present in L1D". Mitigations, as the kernel documents them:

- **L1D flush on VMENTER**: "the hypervisor flushes the L1D before entering the guest". Observed cost: "performance degradation in the range of 1% to 50%", depending on how often the guest exits. The default is *conditional* mode, which skips the flush after exits that ran only audited code.
- But "L1D flush does not prevent the SMT problem because the sibling thread will also bring back its data into the L1D".
- So: confine a guest's vCPUs to dedicated physical cores, steer interrupts away from them, or disable SMT.

**MDS.** CPU buffers are cleared before entering a guest; on L1TF-affected CPUs the L1D flush does it. The kernel's verdict for untrusted guests: "If the MDS mitigation is enabled and SMT is disabled, guest to host and guest to guest attacks are prevented."

**Animation: One core, two hyperthreads (simplified)**
1. VM A runs on thread 0 while the host kernel handles interrupts on thread 1. Both fill the same L1 data cache, so host data sits where VM A can probe it.
2. VM A exits; the host handles it on thread 0 and flushes L1D just before re-entering VM A. Thread 0's own host data is gone.
3. But the sibling keeps running host code and refills L1D within microseconds. The flush protected one moment, not the core: the SMT problem the kernel docs describe.
4. Core scheduling: only one trusted group shares a core, so thread 1 runs VM A's other vCPU or idles. Better, not complete: host exit code (4 to 6 us in this simplified timeline) still shares the core with vCPU 2, so the kernel says it mitigates some, not all, cross-thread attacks.

**Branch predictors at VM exit.** Linux's Spectre documentation lists what KVM hosts do by default: against a guest poisoning predictions used by the host kernel, "retpoline or Enhanced IBRS" (retpoline, short for return trampoline, traps speculation of indirect branches; IBRS, indirect branch restricted speculation, is the CPU feature that does the same in hardware), plus flushing "the return stack buffer on every VM exit" (the predictor for return addresses); against guest-to-guest attacks on one hardware thread, the branch target buffer "is sanitized by flushing before switching to a new guest on a CPU" (that flush is **IBPB**, indirect branch prediction barrier).

**VMSCAPE (2025).** Researchers at ETH Zurich's COMSEC group showed that this still left a gap: the guest could steer predictions used by the *user-space* VMM. The CVE is CVE-2025-40300. Linux's documentation explains the gap: the existing Spectre v2 mitigations "are applied at context switch time, while the userspace VMM can run after a VM-exit without a context switch". Their demonstration leaked secrets from QEMU on AMD Zen 4 and Zen 5. The fix is an IBPB "before the first exit to userspace after VM-exit", reported in `/sys/devices/system/cpu/vulnerabilities/vmscape` as "Mitigation: IBPB before exit to userspace". Lesson 5's sandboxed QEMU process turned out to need protecting *from* the guest's influence on the CPU too.

**Choosing the policy.** Linux groups these mitigations into **attack vector controls**. Guest-to-host and guest-to-guest mitigations "are enabled by default if KVM support is present"; cross-thread mitigations are only partly enabled by default, because many need SMT off. `mitigations=auto,nosmt` turns on everything including SMT disabling. **Core scheduling** (`CONFIG_SCHED_CORE`) lets you keep SMT on while making sure "tasks that are not in the same group never run simultaneously on a core"; the kernel notes it "can mitigate some (not all) cross-HT attacks".

Firecracker's production guide adds three host settings for multi-tenant hosts: disable SMT, disable **KSM** (kernel samepage merging, which deduplicates identical pages and so opens side channels that reveal which pages another process accesses), and use ECC (error-correcting code) memory with mitigations for Rowhammer, a DRAM flaw that "can lead to unauthorized cross-process memory changes". It also states the limit plainly: "Firecracker is not able to mitigate host's hardware vulnerabilities." Separate cores are not the whole answer either: cross-VM attacks on the shared last-level cache (Liu et al., IEEE S&P 2015) and Rowhammer across VMs through memory deduplication (Flip Feng Shui, USENIX Security 2016) need cache partitioning such as Intel CAT, or a dedicated host, which is why clouds sell sole-tenant hosts.

```
# A synthetic listing of /sys/devices/system/cpu/vulnerabilities/ from a KVM
# host, using the exact string formats in the kernel's arch/x86 bugs.c.
LISTING = {
    "l1tf":       "Mitigation: PTE Inversion; VMX: conditional cache flushes, SMT vulnerable",
    "mds":        "Mitigation: Clear CPU buffers; SMT vulnerable",
    "spectre_v2": "Mitigation: Enhanced / Automatic IBRS; IBPB: conditional; RSB filling; PBRSB-eIBRS: SW sequence; BHI: BHI_DIS_S",
    "meltdown":   "Not affected",
}
VM_RELEVANT = ["l1tf", "mds", "spectre_v2", "vmscape"]
SMT_ACTIVE = True                      # from /sys/devices/system/cpu/smt/active

def review(listing, untrusted_guests=True):
    for issue in VM_RELEVANT:
        state = listing.get(issue)
        if state is None:
            print(f"UNKNOWN {issue}: no file, kernel predates this check: update it")
        elif state.startswith("Vulnerable"):
            print(f"ACTION  {issue}: {state}")
        elif "SMT vulnerable" in state and untrusted_guests:
            print(f"REVIEW  {issue}: guest and host can share a core via SMT")
        else:
            print(f"ok      {issue}: {state.split(';')[0]}")
    if SMT_ACTIVE and untrusted_guests:
        print("REVIEW  SMT active with untrusted guests: nosmt or core scheduling")

review(LISTING)
```
*Review a KVM host's vulnerability files (synthetic: each line uses the exact format of the kernel's arch/x86/kernel/cpu/bugs.c, but the lines are mixed from different CPU generations, so no single real CPU prints all four).*

```
$ python3 l13_vulns.py
REVIEW  l1tf: guest and host can share a core via SMT
REVIEW  mds: guest and host can share a core via SMT
ok      spectre_v2: Mitigation: Enhanced / Automatic IBRS
UNKNOWN vmscape: no file, kernel predates this check: update it
REVIEW  SMT active with untrusted guests: nosmt or core scheduling
```

Note the `UNKNOWN` line: on a kernel too old to know about VMSCAPE, the file simply does not exist. A missing file is not "not affected"; it means the kernel cannot tell you. Fleet inventories should flag missing files for issues newer than the kernel.

> **warn:** "We flush on VM entry, so we are safe" is the classic half-fix. A flush protects a moment on one hardware thread. If a sibling thread runs another tenant or the host, the data comes back. Cross-tenant hosts need flushes AND isolation in space: no SMT sharing across trust boundaries.

**Quiz:** A KVM host flushes L1D unconditionally on every VM entry, keeps SMT on, and lets any vCPU run on any thread. Is VM A's L1TF exposure to host data closed?
A. Yes, the flush removes all host data before VM A runs
B. No: a sibling hyperthread running host code (or another VM) refills the shared L1D while VM A runs
C. Yes, because EPT blocks L1TF
D. No, because the flush is only conditional

*Answer:* B. No: a sibling hyperthread running host code (or another VM) refills the shared L1D while VM A runs. The kernel's L1TF document: 'L1D flush does not prevent the SMT problem because the sibling thread will also bring back its data into the L1D'. Unconditional mode does not change that; dedicated cores, core scheduling or nosmt do.

**Quiz:** Why did VMSCAPE need a new mitigation even though IBPB was already used when switching between guests and processes?
A. Because AMD CPUs do not support IBPB
B. Because the user-space VMM runs right after a VM exit without a context switch, so no existing barrier ran between the guest's training and QEMU's use of the predictor
C. Because QEMU runs as root
D. Because the guest could disable IBPB

*Answer:* B. Because the user-space VMM runs right after a VM exit without a context switch, so no existing barrier ran between the guest's training and QEMU's use of the predictor. Linux's VMSCAPE page says exactly this: mitigations applied at context switch time miss the guest-to-VMM transition. The fix issues IBPB before the first return to user space after a VM exit.

## Lesson 14: Confidential VMs: SEV-SNP, TDX and Arm CCA stop trusting the host

Plain idea: so far the host was trusted and the guest was not. Flip it. A hospital wants to run a VM in a public cloud without trusting the cloud's administrators, hypervisor or firmware updates. **Confidential computing** aims to protect data *in use*; Linux's threat-model document for x86 describes the confidential VM's new adversary as "a potentially misbehaving host (which can also include some part of a traditional VMM or all of it)", placed outside the guest's TCB "due to its large SW attack surface".

The security objectives, per that document: "Preserve the confidentiality and integrity of CoCo guest's private memory and registers" and "Prevent privileged escalation from a host into a CoCo guest Linux kernel". Explicitly *not* covered: the host can still deny service at any time, by withholding CPU time, memory or network.

**AMD SEV, in three generations** (from AMD's developer page):

- **SEV** (Secure Encrypted Virtualization, first in EPYC 7001): each VM's memory is encrypted with its own key, held by the **AMD Secure Processor** and selected by the VM's ASID (address space identifier). The host reads only ciphertext.
- **SEV-ES** (Encrypted State, EPYC 7002): "encrypts all CPU register contents when a VM stops running", so a VM exit no longer hands the hypervisor the guest's registers.
- **SEV-SNP** (Secure Nested Paging, EPYC 7003): adds "strong memory integrity protection to help prevent malicious hypervisor-based attacks like data replay, memory re-mapping".

The SNP mechanism is the **RMP** (reverse map table), one entry per physical page, which per AMD's documentation "ensures that a page cannot be mapped into multiple guests at once, and it cannot be mapped multiple times into a single guest at once". The guest marks pages it expects to be protected with the `PVALIDATE` instruction.

Encryption alone (plain SEV) left a gap: a hypervisor that cannot read memory can still swap, replay or remap encrypted pages. SNP's RMP closes that gap.

**Animation: Who is trusted: classic VM versus confidential VM**
1. Classic VM: the guest trusts the whole host stack. Whoever runs the hypervisor can read and change guest memory and registers.
2. Confidential VM: a small trusted component (AMD Secure Processor firmware, Intel's TDX module, or Arm's RMM) plus CPU encryption protect guest memory and registers.
3. The host still schedules, allocates and destroys the VM, but only by asking the trusted firmware, which enforces the rules. Denial of service stays possible.
4. I/O still goes through pages the guest deliberately shares with the host. Everything arriving there is untrusted input to the guest kernel.

**Intel TDX** (Trust Domain Extensions; a confidential VM is a **TD**, trust domain). Linux's TDX documentation: TDX "introduces a new CPU mode called Secure Arbitration Mode (SEAM)" with a protected memory range, where "a CPU-attested software module called 'the TDX module'" manages TDs. Memory is encrypted with **MKTME** (multi-key total memory encryption), and TDX-private key IDs "are only accessible within the SEAM mode". Guest memory is either *private*, "protected against access from the hypervisor", or *shared* with it, chosen per page by a page-table bit; instructions the TDX module will not handle raise a **#VE** (virtualization exception) inside the guest, which may then ask the hypervisor through a hypercall.

**Arm CCA** (Confidential Compute Architecture). Arm systems with RME (Realm Management Extension) have four "worlds": Normal, Secure, Root and **Realm**. Per Linux's documentation, the **RMM** (Realm Management Monitor) in the Realm world "acts a bit like a hypervisor", but "much of the control is handled by a hypervisor running in the Normal World", which asks the RMM to act. The guest's address space is split: the lower half is protected, the upper half shared with the host. Arm's own page adds that the RMM "does not make policy decisions, such as which Realm to run or what memory to allocate".

```
# Toy reverse map table: one entry per host physical page (simplified;
# the real RMP also holds page size, VMPL permissions and more).
rmp = {}   # host page: {"owner", "gpa", "validated"}

def assign(page, guest, gpa):
    e = rmp.get(page)
    if e and e["owner"] != "hypervisor":
        return f"refused: page {page:#x} already belongs to {e['owner']}"
    rmp[page] = {"owner": guest, "gpa": gpa, "validated": False}
    return f"page {page:#x} assigned to {guest} at gPA {gpa:#x}"

def pvalidate(page, guest, gpa):         # run by the guest itself
    e = rmp[page]
    if e["owner"] == guest and e["gpa"] == gpa:
        e["validated"] = True
        return "validated"
    return "validation failed: not the page the guest expected"

def access(page, who, gpa=None):
    e = rmp.get(page, {"owner": "hypervisor"})
    if e["owner"] == who and (who == "hypervisor" or
                              (e["gpa"] == gpa and e["validated"])):
        return f"{who} access to {page:#x} ok"
    return f"{who} access to {page:#x}: RMP check fails"

print(assign(0x50, "vmA", 0x1000)); print(pvalidate(0x50, "vmA", 0x1000))
print(access(0x50, "vmA", 0x1000))
print(access(0x50, "hypervisor"))          # host tries to write guest memory
print(assign(0x50, "vmB", 0x1000))         # host tries to map it twice
print(access(0x50, "vmA", 0x2000))         # host remapped it at another gPA
```
*A toy reverse map table: the host can still assign pages, but cannot write a guest-owned page (a read returns only ciphertext), map it twice, or quietly move it to a different guest address.*

```
$ python3 l14_rmp.py
page 0x50 assigned to vmA at gPA 0x1000
validated
vmA access to 0x50 ok
hypervisor access to 0x50: RMP check fails
refused: page 0x50 already belongs to vmA
vmA access to 0x50: RMP check fails
```

**The guest becomes the defender.** With the host untrusted, every interface the guest kernel shares with it becomes attack surface: port I/O, MMIO, DMA, PCI configuration space, hypercalls, shared pages and injected interrupts, plus side channels, which Linux's threat model lists explicitly. Its threat matrix includes "Malformed runtime input" and "Malicious runtime input", such as "a malicious time" or tampered entropy. Practical consequences: encrypt network and disk traffic inside the guest (the host still carries it), harden guest drivers against hostile devices, and verify the boot chain by attestation before trusting the VM with anything. Devices are the next frontier: AMD's SEV-TIO and the PCI-SIG's TDISP protocol aim to bring PCIe devices inside the trust boundary.

> **key:** A confidential VM moves trust from the host's software to the CPU vendor's hardware and firmware. It protects memory and registers from a curious or compromised host, not availability, not the guest's own bugs, and not data the guest sends through shared pages unencrypted.

**Quiz:** Plain SEV encrypts each VM's memory. What attack did SEV-SNP's reverse map table add protection against?
A. Reading guest memory in plaintext
B. Denial of service by the host
C. Side channels through shared caches
D. The hypervisor remapping or replaying encrypted guest pages, for example mapping one page twice

*Answer:* D. The hypervisor remapping or replaying encrypted guest pages, for example mapping one page twice. Encryption hides contents but not placement. A hypervisor that controls the nested page tables could swap or replay ciphertext pages. The RMP enforces one owner and one guest address per page; denial of service remains out of scope.

**Quiz:** In TDX and Arm CCA alike, guest memory is split into protected and shared parts. Which data should a well-built confidential guest put in shared memory?
A. Only data meant for the host, such as I/O buffers, ideally already encrypted by the guest
B. Kernel stacks and page tables
C. Disk encryption keys, so the host can back them up
D. Nothing; shared memory is unused

*Answer:* A. Only data meant for the host, such as I/O buffers, ideally already encrypted by the guest. Linux's TDX docs: 'Shared mappings must never be used for sensitive memory content'. Shared pages exist for I/O and communication with the host, which controls them completely.

## Lesson 15: Attestation: proving what is running before you send it secrets

Plain idea: encryption is useless if the cloud can start a *different* VM, one with a backdoor, and you send your database key to it. **Attestation** lets the trusted hardware sign a statement: "this VM was launched with exactly these contents, under this policy, on genuine hardware at this firmware level". A **relying party** (verifier) checks the statement and only then releases secrets. To stop replays, the verifier first sends a fresh **nonce** (a number used once), and the signed statement must contain it, so an old statement cannot pass as new. In a confidential VM, the CPU vendor's firmware is the signer.

On AMD SEV-SNP, the guest asks the AMD Secure Processor for an **attestation report** (Linux exposes this as the `SNP_GET_REPORT` ioctl on `/dev/sev-guest`). The guest supplies 64 bytes of **REPORT_DATA**, commonly a hash of the verifier's nonce and a public key the VM just generated, so the report is bound both to this request and to the channel the secret will travel over.

**Animation: Releasing a disk key to an SEV-SNP VM**
1. The VM boots from an image whose launch measurement the owner computed in advance. It needs a disk key it does not have.
2. The verifier answers with a fresh nonce, so an old report cannot be replayed.
3. The VM asks the firmware for a report with REPORT_DATA = hash(nonce, its new public key). The host relays the request but cannot read or alter it.
4. The VM sends the report and certificate chain. The verifier checks signature, measurement, policy, TCB and the nonce binding.
5. Only if every check passes is the key released, encrypted to the public key named in REPORT_DATA, which only that VM holds.

**What is in the report.** AMD's SNP firmware ABI specification (publication 56860, table 23) fixes the layout: 1184 bytes (0x4A0), with the signature over bytes 0x0 to 0x29F. Fields a verifier must check:

- **MEASUREMENT** (0x90, 48 bytes): "The measurement calculated at launch", a hash of the initial guest memory. Compare with the value you computed from your own image.
- **REPORT_DATA** (0x50, 64 bytes): your nonce binding.
- **POLICY** (0x08): the guest policy fixed at launch. Bit 19 is DEBUG; if set, the firmware's debug commands can decrypt the guest's memory for the host. Bit 16 allows SMT.
- **REPORTED_TCB** (0x180): security version numbers of the firmware components and microcode; reject values below your minimum.
- **PLATFORM_INFO** (0x40): platform facts such as SMT enabled (bit 0) and ALIAS_CHECK_COMPLETE (bit 5, see BadRAM below).
- **SIGNATURE** (0x2A0): ECDSA (elliptic-curve signature) P-384, by the **VCEK** (versioned chip endorsement key, from chip secrets and a TCB version) or a cloud provider's **VLEK** (versioned loaded endorsement key), chained to AMD's root.

```
# Build a SYNTHETIC SEV-SNP attestation report using the byte offsets of
# Table 23 in AMD's SNP firmware ABI spec (56860). Not a real report.
import hashlib, struct
def tcb(boot, tee, snp, ucode):          # Milan/Genoa TCB_VERSION layout
    return boot | tee << 8 | snp << 48 | ucode << 56

def make_report(nonce, measurement, debug=False, tcb_v=tcb(3, 0, 8, 115),
                alias_checked=True):
    r = bytearray(0x4A0)                 # 1184 bytes; signature at 0x2A0
    policy = (1 << 17) | (1 << 16) | (debug << 19)   # bit 17 must be one
    struct.pack_into("<IIQ", r, 0x00, 5, 1, policy)  # VERSION, GUEST_SVN, POLICY
    struct.pack_into("<II", r, 0x30, 0, 1)           # VMPL 0, ECDSA P-384
    struct.pack_into("<QQ", r, 0x38, tcb_v, 1 | alias_checked << 5)  # CURRENT_TCB, PLATFORM_INFO
    r[0x50:0x90] = hashlib.sha512(nonce).digest()    # REPORT_DATA (64 bytes)
    r[0x90:0xC0] = measurement                       # MEASUREMENT (48 bytes)
    struct.pack_into("<Q", r, 0x180, tcb_v)          # REPORTED_TCB
    return bytes(r)
```
*Build a synthetic report with the spec's offsets (this is test data for the verifier, not a real report).*

```
import hashlib, struct
from snp_make import make_report, tcb

EXPECTED = hashlib.sha384(b"ovmf+kernel+initrd+cmdline v42").digest()
MIN_TCB = {"boot": 3, "tee": 0, "snp": 8, "ucode": 115}

def verify(report, nonce):
    # Step 0 (not shown): check the ECDSA P-384 signature over bytes
    # 0x0-0x29F with the chip's VCEK, chained to AMD's root key.
    problems = []
    version, svn, policy = struct.unpack_from("<IIQ", report, 0x00)
    platform = struct.unpack_from("<Q", report, 0x40)[0]
    t = struct.unpack_from("<Q", report, 0x180)[0]
    got = {"boot": t & 0xFF, "tee": t >> 8 & 0xFF, "snp": t >> 48 & 0xFF, "ucode": t >> 56}
    if report[0x50:0x90] != hashlib.sha512(nonce).digest():
        problems.append("REPORT_DATA does not bind our nonce (replay?)")
    if report[0x90:0xC0] != EXPECTED:
        problems.append("MEASUREMENT is not the image we built")
    if policy >> 19 & 1:
        problems.append("POLICY.DEBUG=1: host may read guest memory")
    problems += [f"TCB {k}={got[k]} below {v}" for k, v in MIN_TCB.items() if got[k] < v]
    if not platform >> 5 & 1:
        problems.append("ALIAS_CHECK_COMPLETE=0: no BadRAM mitigation proof")
    return problems or ["all checks passed: release the secret"]

nonce = b"verifier-nonce-7f3a"
good = make_report(nonce, EXPECTED)
bad = make_report(b"old-nonce", EXPECTED, debug=True,
                  tcb_v=tcb(3, 0, 7, 115), alias_checked=False)
for name, rep in (("good", good), ("bad", bad)):
    print(name, len(rep), "bytes")
    for p in verify(rep, nonce): print("  ", p)
```
*A verifier for the fields above. Signature checking is described, not implemented: a real verifier must validate the ECDSA signature and the AMD certificate chain first, using a maintained library. For brevity REPORT_DATA here hashes only the nonce; a real one also binds the VM's new public key.*

```
$ python3 snp_verify.py
good 1184 bytes
   all checks passed: release the secret
bad 1184 bytes
   REPORT_DATA does not bind our nonce (replay?)
   POLICY.DEBUG=1: host may read guest memory
   TCB snp=7 below 8
   ALIAS_CHECK_COMPLETE=0: no BadRAM mitigation proof
```

**Case: BadRAM (2024).** Researchers from KU Leuven, the University of Lübeck and the University of Birmingham (IEEE S&P 2025) showed that a memory module's **SPD** (serial presence detect) chip, which tells the CPU the module's size at boot, can be reprogrammed to lie. The CPU then sees two addresses for the same DRAM cell, an **alias**, and SNP's protections, which assume one address per cell, fail: the researchers replayed memory and faked attestation. AMD-SB-3015 (CVE-2024-21944, CVSS 5.3) blames improper validation of SPD data.

The fix added a boot-time alias check, *reported in the attestation report*: PLATFORM_INFO bit 5, ALIAS_CHECK_COMPLETE, "alias detection has completed since the last system reset and there are no aliasing addresses." The verifier above demands it. But it proves only a boot-time check: in 2025 Battering RAM (KU Leuven and Birmingham) used a cheap memory-bus interposer that starts aliasing after boot and broke SNP attestation on patched systems. Physical access stays outside what SNP can stop.

**Intel TDX and Arm CCA, briefly.** In TDX, the TDX module records the build-time measurement in **MRTD** (the TD's build-time measurement register) and runtime measurements (kernel, command line, initrd, ACPI tables) in **RTMRs** (runtime measurement registers). A TD gets a **TDREPORT** with 64 bytes of REPORTDATA; because the TDREPORT's MAC "can only be verified on the local platform", an Intel SGX (Software Guard Extensions) **Quoting Enclave** converts it into a remotely verifiable **Quote**. In Arm CCA, a Realm requests attestation from the RMM through the Realm Services Interface. The verifier logic is the same everywhere: signature chain, measurement, policy, firmware versions, freshness.

> **warn:** The most common attestation bug is not cryptographic: a verifier that checks the signature but not the nonce (replay), not the measurement (any VM passes), or not the debug policy (the host can decrypt). Check every field you depend on, and fail closed.

**Quiz:** A verifier checks the report's signature chain and the MEASUREMENT, but never looks at REPORT_DATA. What can a malicious host do?
A. Nothing; the signature covers everything
B. Change the measurement without breaking the signature
C. Replay a genuine report from an earlier boot of the right image to a fake VM, and receive the secret
D. Disable SMT

*Answer:* C. Replay a genuine report from an earlier boot of the right image to a fake VM, and receive the secret. REPORT_DATA binds the report to this request and to the key the secret will be sealed to. Without that check, any old valid report proves nothing about the VM asking now.

**Quiz:** Why does a SEV-SNP verifier reject reports with POLICY bit 19 set, even when the measurement is correct?
A. Bit 19 means SMT is enabled
B. Bit 19 marks an old report format
C. Bit 19 means the VCEK was not used
D. Bit 19 is DEBUG: the firmware's debug commands could then decrypt guest memory for the host, undoing the confidentiality the verifier is relying on

*Answer:* D. Bit 19 is DEBUG: the firmware's debug commands could then decrypt guest memory for the host, undoing the confidentiality the verifier is relying on. The ABI spec defines bit 19 as DEBUG, and the firmware's SNP_DBG_DECRYPT command only works when the guest's policy allows debugging. A debuggable confidential VM is not confidential.

## Lesson 16: A defender's playbook for virtualization, and where to practise

Plain idea: pull the course together into one checklist per layer, with the signal each layer produces. Everything below was introduced in an earlier lesson.

**Design and build:**

- Expose the fewest devices: virtio or a microVM machine type instead of legacy emulation (lessons 5 to 8). On recent QEMU releases, consider `-compat insecure-input=reject`.
- Put device models in per-VM, unprivileged sandboxes: QEMU as a non-root user with SELinux or AppArmor and `--sandbox`; Firecracker only through its jailer; Xen stub domains or PVH (lesson 9).
- One tenant per VMM process, and no SMT sharing between tenants: core scheduling or `nosmt`; KSM off on multi-tenant hosts (lesson 13).
- Use the IOMMU for any device assignment, and assign whole IOMMU groups (lesson 4).
- For workloads that must not trust the host: confidential VMs, with a verifier that checks every report field (lessons 14 and 15).

**Operate:**

- Patch the hypervisor, the VMM, the host kernel and CPU microcode together; many fixes need all of them. Track vendor advisories (VMSA, XSA, MSRC) and CISA's KEV catalogue; "exploited in the wild" moves a fix to the front of the queue (lessons 10 and 11).
- Treat the management plane as tier zero: separate network, no internet exposure, SLP and SSH off, lockdown mode, execInstalledOnly, logs forwarded off the host (lesson 12).
- Inventory `/sys/devices/system/cpu/vulnerabilities` across the fleet and flag missing files (lesson 13).

**Respond:** if a VM escape is suspected, treat the *host* as compromised, not just the VM: every VM on it, the host's credentials and anything the host could reach. Preserve host logs and memory where possible, migrate clean workloads to patched hosts, rebuild the host from known-good media, and rotate secrets that passed through any VM on it.

**Animation: Which layer produces which signal**
1. Device models: a crash, a seccomp kill or an SELinux denial in a VMM process can be a failed escape attempt. Alert on them per VM.
2. Hypervisor and kernel: exposure comes from advisories and KEV; live signals are IOMMU faults from assigned devices and unexplained host crashes.
3. CPU: side channels leave no logs, so the signal is exposure, collected fleet-wide from sysfs and microcode versions.
4. Management plane: ransomware crews log in rather than escape. Configuration changes and mass VM power-offs are often the first visible step.

> **key:** The boundary between VMs is code you can shrink, sandbox, patch and watch: device models, exit handlers, management services. Hardware gives you the tools (VMX/SVM, EPT/NPT, IOMMU, SNP/TDX/CCA), but every real escape in this course went through software someone could have removed, confined or updated sooner.

**Practise legally.** Every script in this course is standard-library Python and changes nothing on your machine; extend them. Give ToyFIFO a DMA command and fuzz it with an invariant that DMA stays inside guest RAM. Add a race to the descriptor checker. Make the attestation verifier reject reports whose TCB is lower than the one in your last accepted report (rollback). On a Linux machine you own, *read* (do not change) `/sys/devices/system/cpu/vulnerabilities/` and `dmesg | grep -i -e DMAR -e AMD-Vi` to see your own CPU's mitigations and IOMMU state.

For broader systems practice, [pwn.college](https://pwn.college/) teaches low-level exploitation and defence down to the kernel, and [CyLab Security Academy](https://cylabacademy.org/) (the new home of picoCTF) runs capture-the-flag practice. Test only systems you own or have written permission to test; a cloud provider's hypervisor is never yours to test outside its published bug bounty rules.

**Quiz:** An alert shows that a customer VM's QEMU process was killed by seccomp after attempting an unexpected system call. What is the best first response?
A. Ignore it; seccomp worked
B. Disable seccomp for that VM so it stops crashing
C. Reboot the host immediately and delete the logs
D. Treat it as a possible escape attempt: preserve the event and the VM's state, check the host for other signs, and review whether the guest's activity triggered a device-model bug

*Answer:* D. Treat it as a possible escape attempt: preserve the event and the VM's state, check the host for other signs, and review whether the guest's activity triggered a device-model bug. A device model making a system call outside its allow-list is what a successful device bug followed by a failed sandbox step looks like. Containment worked, but the bug still exists; investigate and patch.

**Quiz:** Which single change most reduces the impact of the next VENOM-style device bug on a KVM host?
A. Raising the guest's RAM
B. Turning off EPT
C. Running QEMU unprivileged and confined (SELinux/AppArmor, seccomp), with only the devices each VM needs
D. Using larger pages for guest memory

*Answer:* C. Running QEMU unprivileged and confined (SELinux/AppArmor, seccomp), with only the devices each VM needs. VENOM's impact was 'the privileges of the host's QEMU process'. Fewer devices shrink the chance of a bug; a confined, unprivileged QEMU shrinks what a bug gives. EPT and page size do not touch device emulation.

## Sources

- [Robin and Irvine: Analysis of the Intel Pentium's Ability to Support a Secure VMM (USENIX Security 2000)](https://www.usenix.org/legacy/events/sec2000/robin.html)
- [Intel 64 and IA-32 SDM Volume 3: VMX, VMCS, exit reasons, EPT](https://cdrdv2.intel.com/v1/dl/getContent/671447)
- [Bhargava et al.: Accelerating Two-Dimensional Page Walks for Virtualized Systems (ASPLOS 2008)](https://courses.physics.illinois.edu/ece598ms/fa2019/papers/paper223.pdf)
- [Linux kernel: KVM API (KVM_RUN, KVM_EXIT_IO)](https://docs.kernel.org/virt/kvm/api.html)
- [Linux kernel: VFIO, IOMMU groups and device assignment](https://docs.kernel.org/driver-api/vfio.html)
- [QEMU documentation: Security](https://www.qemu.org/docs/master/system/security.html)
- [Firecracker design document](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)
- [Firecracker production host setup (side channels, SMT, KSM)](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md)
- [gVisor security model](https://gvisor.dev/docs/architecture_guide/security/)
- [Microsoft Learn: Hyper-V architecture](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/reference/hyper-v-architecture)
- [MSRC: CVE-2021-28476 Windows Hyper-V Remote Code Execution](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2021-28476)
- [Xen XSA-133: privilege escalation via emulated floppy disk drive (VENOM)](https://xenbits.xen.org/xsa/advisory-133.html)
- [Xen XSA-148: uncontrolled creation of large page mappings by PV guests](https://xenbits.xen.org/xsa/advisory-148.html)
- [Xen Project security policy](https://xenproject.org/about/security-policy/)
- [CrowdStrike: VENOM vulnerability details (2015)](https://www.crowdstrike.com/en-us/blog/venom-vulnerability-details/)
- [Broadcom VMSA-2025-0004: ESXi, Workstation and Fusion (exploited in the wild)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/25390)
- [Broadcom VMSA-2025-0013: Pwn2Own Berlin 2025 fixes](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/35877)
- [CISA and FBI AA23-039A: ESXiArgs ransomware recovery guidance](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-039a)
- [Linux kernel: L1TF, L1 Terminal Fault (VMX mitigations)](https://docs.kernel.org/admin-guide/hw-vuln/l1tf.html)
- [Linux kernel: VMSCAPE](https://docs.kernel.org/admin-guide/hw-vuln/vmscape.html)
- [Linux kernel: Confidential Computing threat model for x86 virtualization](https://docs.kernel.org/security/snp-tdx-threat-model.html)
- [Linux kernel: Intel Trust Domain Extensions (TDX)](https://docs.kernel.org/arch/x86/tdx.html)
- [AMD SEV Secure Nested Paging Firmware ABI Specification (56860)](https://www.amd.com/content/dam/amd/en/documents/developer/56860.pdf)
- [AMD-SB-3015: BadRAM, CVE-2024-21944](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3015.html)
