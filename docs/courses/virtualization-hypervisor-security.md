# Virtualization and hypervisor security

How hypervisors keep VMs apart (VT-x/AMD-V, EPT/NPT, IOMMU), why device emulation and management planes break, real escapes from VENOM to ESXi 2025, cross-VM side channels and confidential VMs.

Security · Advanced · 16 lessons · about 230 minutes · https://devdump.katkode.com/courses/virtualization-hypervisor-security

Why it matters: Cloud provider and platform security roles; CyBOK OS and Virtualisation.

Prerequisites: [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md), [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md)

## What you will learn

- Explain how VMX/SVM, VM exits, EPT/NPT and the IOMMU confine a guest, and compute the cost of a 2D page walk
- Compare KVM/QEMU, Xen, Hyper-V, ESXi and Firecracker by where device emulation runs and how far one bug reaches
- Find bounds, TOCTOU and descriptor bugs in emulated-device logic, and write the fix and a fuzz invariant
- Read VENOM, XSAs, VMSA-2025-0004 and Hyper-V advisories to learn what broke, what fixed it, and whether the attack crossed a boundary
- Harden and monitor a hypervisor management plane against mass exploitation like ESXiArgs
- Choose host settings against cross-VM side channels (flushes, SMT, core scheduling) and read the status in sysfs
- Explain what SEV-SNP, TDX and Arm CCA protect, and check an attestation report field by field

## Lesson 1: The hypervisor as a security boundary: who must not reach whom

Plain idea: one physical server runs virtual machines for three customers. Each customer has full control of their own VM, including its kernel. Only the **hypervisor** and the code around it stand between customer A's kernel and customer B's data. The OS security, privilege and isolation course introduced the hypervisor, or **virtual machine monitor** (VMM). The VMM is the layer that gives each workload its own kernel. This course asks the defender's question: what exactly is that boundary made of, and how does it break?

Three words first. The **host** is the physical machine and the software that controls it. A **guest** is the operating system that runs inside a VM. A **VM escape** is, in the QEMU project's own words, what happens "when guest code gains control of execution on the host".

An attack can take three directions. Linux's kernel documentation names two of them in its CPU mitigation controls:

- **Guest-to-host**: a malicious VM reads or controls the hypervisor or host. This is the classic escape.
- **Guest-to-guest**: a malicious VM reaches the VM of another customer (a *tenant*). The path goes through the host or through shared hardware such as CPU caches.
- **Host-to-guest**: the host itself is the attacker (a rogue administrator, or a compromised hypervisor). Until recently nothing defended against this direction. Lessons 14 and 15 cover confidential VMs, which try.

The first two directions assume that the host is trustworthy and the guest is not. That is the normal cloud threat model. In this model, every byte, register and timing that the guest controls is attacker input.

**Animation: One host, three directions of attack**
1. The pieces. Each VM runs its own kernel. Under them sit device models, the hypervisor core, a management plane and shared hardware.
2. Guest-to-host: VM A drives emulated devices and VM exits with data it chooses. A bug in either turns guest input into host code execution.
3. Guest-to-guest: from the host, or around it through shared caches and predictors (lesson 13), VM A reaches VM B without any software bug in the hypervisor.
4. Host-to-guest: whoever controls the management plane or the hypervisor controls every VM. Confidential VMs (lessons 14 and 15) try to remove the host from what VM B must trust.

**How a hypervisor keeps control.** The classic method is **trap-and-emulate**. The VMM runs the guest kernel with reduced privilege. When the guest kernel executes a privileged instruction, the CPU raises a fault (a *trap*) into the VMM. The VMM then does what the instruction would have done, but to the guest's virtual machine instead of the real one.

Gerald Popek and Robert Goldberg formalised the requirement in 1974. Every **sensitive** instruction must also be **privileged**. A sensitive instruction reads or changes machine state. A privileged instruction traps when it runs deprivileged.

John Scott Robin and Cynthia Irvine checked the Intel Pentium against this requirement in 2000. The Pentium has roughly 250 instructions. They found **seventeen** that are sensitive but unprivileged. Examples are `SGDT` (store the global descriptor table register) and `PUSHF`/`POPF` (push and pop the flags register). Those instructions run silently in the guest, so the VMM "will never have the opportunity to simulate the effect".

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
*A toy CPU. Instructions in PRIVILEGED fault when the guest runs deprivileged. SGDT is sensitive but not privileged, so the VMM never sees it.*

```
$ python3 l1_trap.py
ADD      runs  natively (harmless)
OUT      trap  : VMM emulates it
SGDT     runs  : guest sees REAL host state
MOV_CR3  trap  : VMM emulates it
HLT      trap  : VMM emulates it
```

The output shows the problem in a small form: `SGDT` hands the guest real host state, and nobody tells the VMM. Robin and Irvine describe software workarounds: scan guest code and plant breakpoints before problem instructions, or translate code while the guest runs. They warned that "the complexity of this approach may render a highly secure VMM unachievable".

Another route was to change the guest kernel so that it calls the hypervisor instead. Xen's paravirtualised "PV" guests (lesson 9) are an example. The lasting fix was hardware, which the next lesson covers.

**Type 1 and Type 2.** Robin and Irvine follow Robert Goldberg's 1972 Harvard thesis. They call a VMM that "runs directly on the machine hardware" Type I. They call a VMM that "runs as an application" on a host OS Type II. Their security consequence still holds: "A highly secure Type II VMM will require a highly secure host OS."

Broadcom's own security team calls ESXi a Type 1 hypervisor and VMware Workstation a Type 2 hypervisor. KVM is a Linux kernel module, so with KVM the Linux kernel itself is the hypervisor.

> **warn:** Misconception: "a VM is a sealed box, so an escape needs a CPU bug." Almost every escape in this course is ordinary software. Examples are a buffer overflow in an emulated floppy controller, a race in a virtual network card and an unchecked pointer in a virtual switch. The boundary consists of code, and that code is large.

**Quiz:** In the toy, why does SGDT run without the VMM noticing, while the VMM catches MOV_CR3?
A. SGDT is not sensitive, so the VMM does not need to see it
B. The VMM chose to let SGDT through for speed
C. The VMM catches MOV_CR3 because MOV_CR3 is slower than SGDT
D. SGDT is sensitive but not privileged, so running it deprivileged causes no trap

*Answer:* D. SGDT is sensitive but not privileged, so running it deprivileged causes no trap. Trap-and-emulate works only if every sensitive instruction traps. SGDT reads machine state, so it is sensitive. But SGDT does not fault outside ring 0, so it is not privileged. SGDT therefore breaks Popek and Goldberg's condition. Robin and Irvine found seventeen such instructions on the Pentium.

**Quiz:** A cloud provider worries that one customer's VM can read another customer's memory through shared CPU caches. No software bug is involved. Which attack direction is that?
A. Host-to-guest
B. Guest-to-guest
C. Guest-to-host
D. It is not a virtualization problem

*Answer:* B. Guest-to-guest. The attacker is a guest, and the victim is another guest. The path runs through shared hardware, not through a hypervisor bug. That is why lesson 13 treats flushing and core isolation as hypervisor duties.

## Lesson 2: VT-x and AMD-V: VM entries, VM exits and the control structure

Plain idea: do not trick the guest into trapping. Instead, give the CPU a second "world" for guests. Intel's manual calls the feature **VMX** (virtual-machine extensions). Linux's KVM configuration calls it "Intel's VT extensions, a.k.a. Virtual Machine Extensions". AMD's equivalent is **AMD-V**, which Linux also calls **SVM** (secure virtual machine).

Intel defines two kinds of operation. The hypervisor runs in **VMX root operation**, and guests run in **VMX non-root operation**. A move into a guest is a **VM entry**. A return to the hypervisor is a **VM exit**. The SDM (Intel's Software Developer's Manual) describes non-root operation like this: "certain instructions (including the new VMCALL instruction) and events cause VM exits to the VMM".

These limits apply even at privilege level 0. So the guest kernel can run in ring 0, as it was designed to. The hypervisor, not the instruction set, decides what the hypervisor must see. For example, `CPUID` always exits.

**The life cycle** (Intel SDM volume 3C, chapter 26):

1. The hypervisor runs `VMXON` to enter VMX operation.
2. It enters a guest with `VMLAUNCH` or `VMRESUME`.
3. It regains control on each VM exit.
4. It leaves with `VMXOFF`.

A **VMCS** (virtual-machine control structure) describes each virtual CPU. A VMCS has six groups of fields:

- **Guest-state area**: guest registers, saved on exit and loaded on entry.
- **Host-state area**: hypervisor registers, loaded on exit.
- **VM-execution controls**: which guest actions cause exits.
- **VM-exit controls** and **VM-entry controls**.
- **VM-exit information**: why the exit happened.

AMD's design is similar. The hypervisor executes `VMRUN` with a VMCB (virtual machine control block) that describes the guest.

Every exit carries a **basic exit reason**. Intel's numbers include:

- 10: CPUID
- 12: HLT
- 18: VMCALL, a deliberate call to the hypervisor (a *hypercall*)
- 30: I/O instruction
- 48: EPT violation (next lesson)

**Animation: One port I/O write from a KVM guest**
1. The guest driver writes a byte to an I/O port, as it would on real hardware.
2. The VMCS says I/O instructions exit, so the CPU saves guest state and loads host state: a VM exit with basic reason 30.
3. KVM cannot satisfy this port itself, so its KVM_RUN call returns to the user-space VMM with exit_reason KVM_EXIT_IO and the data.
4. The VMM's device model handles the byte. This is the code a guest reaches most directly, and it runs as a host process.
5. The VMM calls KVM_RUN again; KVM performs a VM entry and the guest continues as if the hardware had answered.

The Firecracker design document describes exactly this split. Firecracker has one thread per guest CPU, "created via KVM". Each thread runs "the KVM_RUN main loop" and executes "synchronous I/O and memory-mapped I/O operations on devices models". Linux's KVM API documentation defines KVM_EXIT_IO as a port I/O instruction "which could not be satisfied by kvm".

**Why exits matter for security.** An exit handler is the hypervisor's equivalent of a system call handler. The guest chooses the instruction, its operands, the register values and the memory they point to. The handler must validate everything. The kernel in the OS security, privilege and isolation course validates system call arguments in exactly the same way. The toy below shows the simplest version of the mistake: the handler uses a hypercall number as a table index without a check.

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
*A toy exit dispatcher. The guest chooses rax, and the vulnerable VMCALL handler uses rax as an index.*

```
$ python3 l2_exits.py
rax= 0  vulnerable: hypercall returned 1         fixed: hypercall returned 1
rax= 2  vulnerable: hypercall returned 0         fixed: hypercall returned 0
rax= 7  vulnerable: HOST CRASH (IndexError)      fixed: hypercall returned -1
rax=-1  vulnerable: hypercall returned 0         fixed: hypercall returned -1
```

Read the four rows. Valid numbers behave the same in both versions.

`rax=7` crashes the vulnerable host. In a C hypervisor, that crash is an out-of-bounds read of a function pointer. A crash of the host is a denial of service for every tenant.

`rax=-1` is worse. Python's negative index silently picks the *last* handler. A C array with a negative index reads memory *before* the table in the same way. The fixed version checks the range first and returns an error.

> **warn:** "There is no software-visible bit whose setting indicates whether a logical processor is in VMX non-root operation," says the SDM. Do not rely on a guest being unable to tell that it runs in a VM, because timing and CPUID reveal it. Also, never rely on a guest being unable to call your exit handlers with hostile values.

**Quiz:** Which VMCS area does the CPU load from on every VM exit, so that the hypervisor regains control in a known state?
A. Guest-state area
B. Host-state area
C. VM-exit information fields
D. VM-entry control fields

*Answer:* B. Host-state area. Per the SDM, the CPU loads processor state from the host-state area on VM exits. The guest-state area is where the CPU saves the guest's registers. The exit information fields only describe why the exit happened.

**Quiz:** In the toy, the guest passes rax = -1. Why is the vulnerable handler's quiet success more dangerous than the crash at rax = 7?
A. It runs a handler that the guest should not reach, and no error alerts anyone; in C it would read memory outside the table
B. The CPU always rejects negative numbers
C. It is not dangerous, because hc_log is harmless
D. Python converts -1 to 0, so the first handler runs

*Answer:* A. It runs a handler that the guest should not reach, and no error alerts anyone; in C it would read memory outside the table. A crash is loud. A lookup that is wrong but silent is how out-of-bounds reads become control of a function pointer. In C, table[-1] reads whatever sits directly before the table.

## Lesson 3: Memory virtualization: shadow page tables, EPT/NPT and the 2D walk

Plain idea: a guest kernel thinks it owns physical memory that starts at address 0. It does not. The host gave it some pages scattered around real RAM. So there are three kinds of address:

- **Guest virtual (gVA)**: what guest programs use.
- **Guest physical (gPA)**: what the guest kernel believes is physical memory.
- **Host physical (hPA)**: real RAM.

The guest's own page tables map gVA to gPA. Something must map gPA to hPA, and that mapping is the memory wall between VMs. If a guest can ever make a gPA resolve to a page that the host did not give it, the guest can read or write another VM or the hypervisor.

**Shadow page tables** were the software answer. The hypervisor builds a hidden table that maps gVA straight to hPA, and installs that table in the real CPU. Ravi Bhargava and colleagues at AMD wrote a 2008 paper at ASPLOS, a conference on architectural support for programming languages and operating systems. They describe the problem: "the hypervisor must intervene in every attempt by the guest to install or update a page table". That approach is slow, and every intervention is guest-driven input to complex hypervisor code.

**Nested paging** is the hardware answer. Intel calls it **EPT** (extended page tables), and AMD calls it **NPT** (nested page tables). The guest keeps full control of its own page tables. For every guest-physical address, the CPU also walks a second set of tables, which the hypervisor owns.

Per the SDM, each EPT entry carries permission bits: bit 0 read, bit 1 write, bit 2 execute. The SDM adds: "attempts at disallowed accesses are called EPT violations and cause VM exits" (basic exit reason 48).

**The cost: a two-dimensional walk.** Every guest page table is itself in guest-physical memory. So the CPU must translate the gPA of a guest table entry through EPT before the CPU can read that entry. Bhargava et al. explain: "A single four-level guest table walk invokes the nested page walker five times, once for each guest page entry ... and once for the final translation of the guest physical address of the datum itself."

With 4 guest levels and 4 nested levels, one TLB miss costs up to 24 memory references. A native walk costs 4.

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
*Part 2: the hypervisor's EPT maps guest RAM gPA 0x0000-0x3FFF to host 0x8000-0xBFFF. The guest's own tables live inside that RAM.*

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

With 2 guest levels and 2 nested levels, the formula gives $3 \times 3 - 1 = 8$. The trace shows exactly 8 reads. The last line shows the security property. gPA 0x5000 is outside what the hypervisor mapped. So the access is an EPT violation, not a read of someone else's memory. The guest controls its own tables completely and still cannot name a host page that the hypervisor did not give it.

**Where the wall breaks.** The wall breaks in the software that *builds* these tables. Examples:

- a hypervisor that maps the wrong page
- a hypervisor that keeps a mapping after it frees a page
- a hypervisor that wrongly trusts page tables the guest wrote itself (for Xen's paravirtualised guests, lesson 9)

Devices that do DMA (direct memory access) can also bypass the wall, because they do not use EPT at all. The next lesson covers them.

**Predict:** A CPU supports 5-level paging for both the guest and the nested tables. Before reading on, use the formula: how many memory references can one TLB miss cost?

*Answer:* $(5+1)(5+1) - 1 = 35$. This cost is why hypervisors back guest memory with large pages (fewer nested levels). The cost is also why CPUs cache intermediate translations. Bhargava et al. measured 15 to 38 percent better guest performance from caching the nested dimension alone.

**Quiz:** Why can a guest kernel with complete control of its own page tables still not map host memory that belongs to another VM?
A. The guest cannot write to its own page tables
B. The CPU encrypts each VM's memory with its own key
C. Shadow page tables check each guest write
D. The CPU translates every guest-physical address again through EPT/NPT, which only the hypervisor writes

*Answer:* D. The CPU translates every guest-physical address again through EPT/NPT, which only the hypervisor writes. With nested paging, the guest's tables only produce guest-physical addresses. The hypervisor-owned second stage decides which host pages those addresses can reach. Encryption is a confidential-computing feature (lesson 14), not the basis of ordinary isolation.

## Lesson 4: I/O virtualization: emulation, virtio, passthrough and the IOMMU

Plain idea: a guest needs a disk and a network card. There are three ways to give it one. Each way moves the attack surface to a different place.

1. **Full emulation**: the VMM pretends to be a real, well-known device (a floppy controller, an Intel e1000 network card). The guest's unmodified driver pokes the device registers. Each poke exits to the VMM, which runs a software model of the device. This approach gives maximum compatibility and maximum guest-reachable code.
2. **Paravirtual devices**: the guest knows that it runs in a VM and uses a device designed for VMs. The **virtio** standard comes from OASIS, a standards body. virtio moves data through shared-memory rings that it calls virtqueues ("pretentiously called a virtqueue", says the specification). Hyper-V's equivalent is **enlightened I/O** over its VMBus channel. Exits are fewer and devices are simpler. But the guest now writes descriptors in shared memory, and host code parses them.

3. **Device assignment (passthrough)**: the host hands a real PCI device to the guest. Linux's VFIO (originally Virtual Function I/O) documentation says that device assignment "turns the VM into a userspace driver".

**Why passthrough is dangerous without help.** A device can do **DMA** (direct memory access): it reads and writes RAM without the CPU. A NIC (network card) handed to a guest will DMA to whatever addresses the guest's driver programs into it, and those are *guest-physical* addresses. Without translation, the device would treat them as host addresses and write there directly, inside other VMs or the hypervisor. VFIO's documentation is blunt: "DMA is by far the most critical aspect for maintaining a secure environment".

The fix is an **IOMMU** (input/output memory management unit), which is an MMU for devices. Microsoft's Hyper-V documentation describes the IOMMU as remapping "physical memory addresses to the addresses that are used by the child partitions". Intel's IOMMU is **VT-d** (Virtualization Technology for Directed I/O). AMD's IOMMU is **AMD-Vi** (AMD I/O Virtualization Technology). The same hardware also does **interrupt remapping**. VFIO describes "DMA and interrupt remapping facilities" that "help ensure I/O devices behave within the boundaries they've been allotted".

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
*A toy IOMMU: one I/O page table per device, with permissions. The PCI address identifies each device. The fault line imitates the AMD-Vi format that the Linux kernel docs show.*

```
$ python3 l4_iommu.py
write host PA 0x40040
AMD-Vi: Event logged [IO_PAGE_FAULT device=07:00.0 address=0x1040] blocked
AMD-Vi: Event logged [IO_PAGE_FAULT device=07:00.0 address=0x9000] blocked
read host PA 0x9000 (no check: device reaches all RAM)
```

**IOMMU groups.** Isolation is only as fine as the hardware path. VFIO's documentation gives two examples:

- A multi-function card may let its functions talk to each other without going through the IOMMU.
- A bridge without PCIe **ACS** (Access Control Services) can redirect traffic before the traffic reaches the IOMMU.

So Linux assigns devices in **IOMMU groups**: "a set of devices which is isolatable from all other devices in the system". You give a guest the whole group or nothing.

**Defender view.**

- **Prevent**: enable the IOMMU in firmware and kernel, and only assign whole groups. On Intel, the firmware's ACPI DMAR (DMA Remapping) table must be present, and the kernel prints `PCI-DMA: Using DMAR IOMMU`.
- **Detect**: the kernel logs each IOMMU fault with the device and address. On Intel the log line looks like `DMAR:[DMA Write] Request device [00:02.0] fault addr ...`. On AMD it looks like `AMD-Vi: Event logged [IO_PAGE_FAULT ...]`. A burst of these faults from an assigned device is worth an alert.
- **Respond**: detach the device and treat its VM as hostile.

> **key:** EPT/NPT confines what the guest's *CPU* can touch. The IOMMU confines what the guest's *devices* can touch. Device assignment without an IOMMU quietly removes the memory wall from lesson 3. Device assignment with a group shared across tenants does the same.

**Quiz:** A host assigns two functions of the same multi-function NIC to two different tenants' VMs. The IOMMU is on. What does the VFIO documentation warn about?
A. Nothing: the IOMMU translates each function separately
B. Multi-function devices cannot do DMA
C. Hosts must turn off interrupt remapping for multi-function devices
D. Functions inside one enclosure may talk to each other without their traffic reaching the IOMMU, so they belong to one group and should go to one owner

*Answer:* D. Functions inside one enclosure may talk to each other without their traffic reaching the IOMMU, so they belong to one group and should go to one owner. VFIO's documentation names this case: 'a multi-function PCI device with backdoors between functions'. The IOMMU group is the unit of ownership. A group split across tenants breaks isolation in a way the IOMMU cannot see.

**Quiz:** Which I/O approach exposes the least host device-emulation code to a guest?
A. Full emulation of a legacy floppy controller
B. An assigned NVMe drive behind an IOMMU
C. A virtio block device
D. Emulated IDE

*Answer:* B. An assigned NVMe drive behind an IOMMU. With passthrough, most of the device model is gone. The guest talks to real hardware, and the IOMMU plus interrupt remapping enforce the boundary. The trade-offs are hardware cost, live migration and trust in the device's own firmware.

## Lesson 5: Hypervisor designs: where device models run and what one bug reaches

Plain idea: every hypervisor needs device emulation somewhere. *Where* that emulation runs decides what an attacker gets after an emulation bug: one sandboxed process, a service VM, or the whole host.

The OS security, privilege and isolation course compared VMs, containers, gVisor and Firecracker. It compared them by how much kernel interface they expose. Here we compare hypervisors by their **TCB** (trusted computing base: the code that must be correct for isolation to hold). We look at the TCB that sits behind each guest-reachable interface.

**KVM with QEMU.** KVM in the Linux kernel handles CPU and memory virtualization. Each VM gets a QEMU user-space process that holds its device models.

QEMU's security documentation states the design goal: "The QEMU process should not have access to any resources that are inaccessible to the guest. This way the guest does not gain anything by escaping into the QEMU process". The documentation lists the tools:

- Run QEMU as an unprivileged user (never root).
- Confine QEMU with SELinux or AppArmor.
- Limit QEMU with cgroups and namespaces.
- Filter the system calls of QEMU with seccomp through `--sandbox`.

Red Hat's VENOM advisory calls its version of this confinement **sVirt**.

**Xen.** The Xen hypervisor is small. Device backends normally live in a privileged Linux VM called **dom0** ("domain 0"). Xen's `xl.cfg` manual names dom0 as the default backend domain. Hardware-virtualised (HVM) guests get a QEMU device model, which runs either in dom0 or in a separate **stub domain**.

PVH guests have no device model at all. Lesson 9 covers the trade-offs.

**Hyper-V.** Microsoft's architecture documentation describes a **root partition** that runs Windows and "has direct access to hardware devices". Guests run in **child partitions**.

Guest requests go over **VMBus**, "a logical inter-partition communication channel". The requests travel from **VSCs** (virtualization service consumers, in the guest) to **VSPs** (virtualization service providers, in the root partition). A per-VM user-mode **worker process** (VMWP) also serves each VM. So a VSP bug, such as the vmswitch case in lesson 11, runs in the root partition's kernel.

**ESXi.** VMware's bare-metal hypervisor runs its own kernel. ESXi also runs a **VMX process** for each VM. Here VMX means VMware's per-VM user-space process, not Intel's VMX from lesson 2. Broadcom's advisories describe escapes in two steps:

1. Code execution "as the virtual machine's VMX process running on the host".
2. An "arbitrary kernel write leading to an escape of the sandbox" (lesson 10).

**Firecracker.** Firecracker keeps KVM but replaces QEMU with a minimal VMM. Per its design document, this VMM has VirtIO net, block and vsock devices and a serial console. It also has a partial keyboard controller, used only to reset the VM.

Firecracker runs one process per microVM (its name for a lightweight VM). A `jailer` starts each process. The jailer applies chroot, namespaces and cgroups, and it drops privileges. The seccomp filters are "loaded in the Firecracker process, on a per-thread basis, before executing any guest code".

**Animation: Where an emulated-device bug lands**
1. Five designs, five places where guest-driven device code runs. The question for each: what does a single bug there give the attacker?
2. KVM with QEMU, and Firecracker: the bug gives an unprivileged, confined process. Reaching the host kernel takes a second bug, such as a kernel or sandbox escape.
3. Xen: with a stub domain, the bug gets only that service VM's rights (XSA-133's words). With QEMU in dom0, it gets dom0, which controls the host.
4. Hyper-V VSPs and kernel-side device code: a bug runs in the root partition's kernel. No second step is needed.
5. ESXi: the VMX process is sandboxed, so the 2025 in-the-wild chain needed a separate kernel write bug to finish the escape (lesson 10).

**gVisor as a contrast.** gVisor uses the same hardware virtualization features on some platforms. Yet gVisor "does not implement any device emulation". Instead, gVisor gives the sandbox a filtered set of host system calls. Its security model page draws the general lesson: "one should not assume that the mere use of virtualization hardware makes a system more or less secure". What matters is how much host code the untrusted side can reach, and with what privileges.

**Defender view: shrink the device model.** The cheapest hardening is to expose fewer devices. Machine types matter too. QEMU's security policy treats bugs as security bugs only for listed machine types with a hardware accelerator. For x86, those types are `microvm`, `pc`, `q35` and the Xen types. Users "must not" rely on emulation without KVM or HVF (Apple's Hypervisor.framework) for isolation.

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
*Inventory the emulated devices of each VM. Compare each list with the minimal device set of a microVM (synthetic data).*

```
$ python3 l5_inventory.py
build-runner  3 devices, 0 beyond a microVM: minimal
legacy-erp    7 devices, 6 beyond a microVM: review: e1000, ide, floppy, usb-tablet, sound-hda, vga
```

> **key:** Ask two questions of any hypervisor. Which host code does a guest reach directly? What privileges does that code hold? The best designs put device models in small, unprivileged, per-VM sandboxes. Then one bug gives the attacker one sandbox, not the host.

**Quiz:** A team runs untrusted customer VMs on KVM. QEMU currently runs as root 'to make /dev/net/tun easier'. What does QEMU's security documentation recommend instead?
A. Run QEMU unprivileged and pass it file descriptors or group access for the devices it needs
B. Keep root but add a firewall rule
C. Switch to the TCG emulator, which is safer
D. Disable seccomp so QEMU can open what it needs

*Answer:* A. Run QEMU unprivileged and pass it file descriptors or group access for the devices it needs. The docs call running QEMU as root 'a huge security risk'. They say file descriptor passing or UNIX groups give an unprivileged QEMU the device access it needs. TCG (pure emulation) is explicitly outside QEMU's security support.

**Quiz:** A bug in a Hyper-V VSP tends to be more severe than the same bug in a QEMU device model on a well-configured KVM host. Why?
A. The VSP runs in the root partition's kernel, while QEMU runs as a confined unprivileged process, so the QEMU bug needs a second escape
B. VSPs use an unsafe language and QEMU does not
C. Hyper-V has no IOMMU support
D. QEMU device models are never reachable from guests

*Answer:* A. The VSP runs in the root partition's kernel, while QEMU runs as a confined unprivileged process, so the QEMU bug needs a second escape. Both use C. The difference is where the code runs. Kernel-side device code already runs at the top. A confined user-space device model is one sandbox away from the top.

## Lesson 6: Device emulation: the attack surface the guest controls

Plain idea: an emulated device is a program whose input the attacker chooses, byte by byte and moment by moment. QEMU's documentation states the stance plainly.

The guest is untrusted. In QEMU's words, "QEMU presents an attack surface to the guest in the form of emulated devices". The documentation adds: "Bugs in emulated devices could allow malicious guests to gain code execution in QEMU. At this point the guest has escaped the virtual machine".

What a guest controls:

- **Register accesses**: port I/O and MMIO (memory-mapped I/O) writes, in any order. That includes orders no real driver would use.
- **Shared memory**: descriptors, lengths and pointers in rings that the device reads.
- **Timing and concurrency**: several virtual CPUs can change shared memory while the device reads it.
- **Configuration space**: PCI configuration registers and feature negotiation.

The bug classes are the ones from memory-safety courses, applied to device state:

- **Missing bounds checks** on an index or position (VENOM, lessons 7 and 8).
- **Integer overflow and underflow** in length arithmetic. Broadcom's VMSA-2025-0013 is a VMware Security Advisory (Broadcom now owns VMware). The advisory fixed an integer overflow in the VMXNET3 virtual network adapter. It also fixed an integer underflow in VMCI (Virtual Machine Communication Interface) that "leads to an out-of-bounds write".
- **Heap overflow**: the bug in the PVSCSI (paravirtual SCSI) controller, from the same advisory.

- **TOCTOU** (time of check to time of use) on shared memory: the device checks a value, the guest changes it, and the device uses the new value. The VMCI bug in VMSA-2025-0004 was this class (lesson 10).
- **Uninitialised memory** that the device returns to the guest: the vSockets information leak in VMSA-2025-0013.
- **Out-of-bounds reads** that leak host memory: the HGFS bug in VMSA-2025-0004. HGFS (Host-Guest File System) is the component behind VMware's shared folders.

**Animation: VMware virtual-device bugs fixed in 2025 (max CVSSv3 base score)**
1. VMSA-2025-0004 (March 2025): a VMCI race giving code execution in the VMX process, and an HGFS read that leaks its memory. Both exploited in the wild.
2. VMSA-2025-0013 (July 2025): bugs shown at Pwn2Own Berlin 2025, a hacking contest (lesson 10). Three critical memory-corruption bugs in three different virtual devices, plus a leak.
3. The pattern: every one sits in a virtual device a guest administrator can drive. Not one is in the CPU virtualization or the memory wall.

**Specifications constrain honest drivers, not attackers.** The virtio specification says "Drivers MUST NOT add a descriptor chain longer than $2^{32}$ bytes in total; this implies that loops in the descriptor chain are forbidden!" A malicious guest driver ignores every MUST NOT. The *device* must enforce these rules, because the device is the side that gets hurt. The code below makes the checks that a device should make on every descriptor chain it reads from guest memory.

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
*Device-side validation of a guest-written descriptor chain. The device checks that each index is in range and each length stays under a cap. It checks that each buffer is inside guest RAM with no wraparound. A hard limit catches loops.*

```
$ python3 l6_desc.py
head 0: ok: 2 buffers, 1024 bytes
head 2: reject: chain loops
head 4: reject: buffer runs outside guest RAM
head 5: reject: index 999 outside the queue
```

**How QEMU decides what is a security bug.** QEMU's policy looks at who can trigger a flaw. Suppose a code path needs root inside the guest and only crashes QEMU (an `assert` or `abort`). QEMU calls that "a self inflicted denial of service" and treats it as a hardening bug. If "an unprivileged guest OS account" can trigger the flaw, the flaw may be a security bug.

QEMU now annotates the types that aim to be a security boundary as "secure". Only those types are eligible for CVEs. The option `-compat insecure-input=reject` refuses to start a VM with any device not declared secure.

Note the mismatch with the VMware advisories above. Those advisories assume an attacker with "local administrative privileges on a virtual machine". In a cloud, the customer *is* root in their guest. So guest-root bugs matter there.

> **warn:** "Only root in the guest can reach this device" is not a mitigation on a multi-tenant host. Every cloud customer is root in their own VM. Score device bugs by what a guest administrator can do.

**Quiz:** The virtio spec forbids drivers from building descriptor loops. Why must the device still check for loops?
A. Because the driver may be malicious; an unchecked loop would make the device spin or walk memory forever
B. Because the spec also requires it of devices
C. Because loops are allowed in packed virtqueues
D. It need not; the IOMMU breaks loops

*Answer:* A. Because the driver may be malicious; an unchecked loop would make the device spin or walk memory forever. A requirement on drivers constrains only honest drivers. The device runs on the host and processes hostile input. So the device bounds chain length itself. The toy rejects a chain after QUEUE_SIZE descriptors.

**Quiz:** A guest-reachable QEMU device crashes on an assert. The crash happens only when the guest kernel sends a malformed command. How does QEMU's policy classify the bug, and why might a cloud provider still care?
A. A security bug in all cases
B. Not a bug, because asserts are intended
C. A security bug only under TCG
D. A hardening bug: guest root causes a self-inflicted denial of service. A provider still cares, because a crash may hide a memory bug. The provider should check that only the tenant's own VM is hit

*Answer:* D. A hardening bug: guest root causes a self-inflicted denial of service. A provider still cares, because a crash may hide a memory bug. The provider should check that only the tenant's own VM is hit. QEMU treats aborts that only guest root can trigger as self-inflicted DoS (denial of service). That classification is fair when the only victim is the guest's own VM. Providers still fix these bugs. The crash path may also reach memory corruption, and shared host resources must stay unaffected.

## Lesson 7: A toy emulated device: the bounds bug, the fix, and a fuzzer

Plain idea: build a tiny device model, break it the way real ones break, and fix it. **ToyFIFO** is a device we made up for this course.

The guest writes bytes to one data port. The first byte is a command, and the next bytes are its parameters. The device collects them in a 16-byte FIFO (first in, first out buffer). When all parameters have arrived, the command runs. Then the position resets to 0 for the next command.

The device's state is one flat buffer, to mirror a C struct. A 4-byte **DMA base address** follows directly after the 16 FIFO bytes. This address tells the device where in guest memory to transfer data. In C, a write past the FIFO would overwrite that field. Here we make the same layout explicit so the overwrite is visible.

One command, READ_ID, finishes later on a timer. Real devices do this to model slow hardware. So the READ_ID handler does *not* reset the position immediately.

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
*The vulnerable device. The code increments the position on every write but never compares it with the FIFO size. We save this code, with the fix below, as toydev.py.*

Trace one hostile sequence. The guest sends READ_ID (0x05) and its one parameter, then keeps writing 0x41 bytes. A normal command would reset `pos` to 0 after its parameters. READ_ID leaves `pos` at 2 while it waits for the timer. Every further byte lands at `mem[pos]` and increments `pos`. The writes go through the end of the FIFO at 15, and on into the DMA base at 16 to 19.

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
*The fix adds three independent checks: reject unknown commands, refuse bytes while a command is still pending, and never index past the FIFO.*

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

**Why the fix works.** The root cause was a position that could grow without limit while a command was pending. The fixed device keeps a small **state machine** (a fixed set of states and rules for moving between them). Once a command's parameters are complete, further bytes get "busy" until the command finishes, so `pos` cannot advance. The `pos >= FIFO_LEN` check is defence in depth: even if a future command forgets the busy rule, the index cannot leave the buffer. The rejection of unknown commands removes a whole class of "default handler" surprises.

QEMU chose an alternative fix for VENOM in the next lesson: wrap the index with a modulo so it always stays inside the buffer. That wrap stops memory corruption but keeps accepting nonsense. A device that rejects bad input and signals an error is easier to reason about.

**Finding the bug before an attacker does.** Device models are ideal targets for **fuzzing**. Fuzzing means feeding many random or mutated inputs and watching for crashes or broken invariants (conditions that must always hold). The fuzzer below sends random byte sequences, biased towards real command bytes. After each run, the fuzzer checks one invariant: the DMA base must never change because of data the guest wrote.

Real projects fuzz continuously. QEMU documents its own [virtual-device fuzzing infrastructure](https://www.qemu.org/docs/master/devel/testing/fuzzing.html), built on clang and libFuzzer. Here, Python's `IndexError` plays the role of the crash that a C sanitizer would report.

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
*A 20-line invariant fuzzer. It makes random guest writes, then checks that guest data never reached the DMA base.*

```
$ python3 l7_fuzz.py
ToyFifoVulnerable  run 2: crashed (wrote past the end of device memory)
ToyFifoFixed       2000 runs, invariant held
```

> **key:** Every device model is a parser for attacker input. Keep explicit state (idle, collecting, busy). Bound every index by the buffer it indexes. Reject what you do not understand. Fuzz with invariants about *what guest data may reach*, not only "does it crash".

**Quiz:** Why did only READ_ID trigger the overflow in the vulnerable ToyFIFO, while ECHO did not?
A. READ_ID has more parameters than the FIFO holds
B. The device rejects ECHO as unknown
C. ECHO resets pos once its parameters are complete; READ_ID defers the reset to a timer, so more guest bytes keep incrementing pos
D. READ_ID writes to the DMA base by design

*Answer:* C. ECHO resets pos once its parameters are complete; READ_ID defers the reset to a timer, so more guest bytes keep incrementing pos. The bug is the combination of an unchecked index and one code path that delays the reset. VENOM has the same shape. Most of its 32 FDC (floppy disk controller) command handlers reset the position immediately, but two did not.

**Predict:** The fuzzer found the bug in the vulnerable device at run 2 by catching an IndexError. In a C device model, the same write would not raise an exception. What would you add so the C fuzzer still notices?

*Answer:* Build the device model with a memory-error detector such as AddressSanitizer. It turns an out-of-bounds write into an immediate crash with a report. Check invariants after each input, like the DMA base check. Without either, a C overflow silently corrupts adjacent fields and the fuzzer sees nothing.

**Quiz:** The fixed device rejects bytes while a command is pending AND checks pos against FIFO_LEN. Which statement about the second check is right?
A. It is defence in depth: if a later change breaks the busy rule, the index still cannot leave the buffer
B. It is redundant and should be removed
C. It replaces the need for the busy state
D. It is needed because Python lists grow automatically

*Answer:* A. It is defence in depth: if a later change breaks the busy rule, the index still cannot leave the buffer. Layered checks protect against future edits. The busy state is the real fix for this bug. The bounds check makes the whole class of position bugs impossible, whatever the command logic does.

## Lesson 8: Case: VENOM, the floppy controller every guest had

**What broke.** On 13 May 2015, Jason Geffner of CrowdStrike disclosed **VENOM** (CVE-2015-3456). The name stands for Virtualized Environment Neglected Operations Manipulation. VENOM is a buffer overflow in QEMU's emulated **FDC** (floppy disk controller), and a guest can reach it.

Xen's advisory XSA-133 summarised the bug: the FDC code "did not correctly bounds check accesses to an array and therefore was vulnerable to a buffer overflow attack". The bug let a guest "take over the qemu process". QEMU's device models are shared code, so the bug affected both KVM and Xen HVM guests.

The part defenders remember: hardly anyone used virtual floppies, and that did not matter. [Red Hat's advisory](https://access.redhat.com/articles/1444903) says the issue is exploitable "even if a guest does not explicitly have a virtual floppy disk configured". The reason: the controller "is initialized for every x86 and x86_64 guest regardless of the configuration and cannot be removed or disabled".

**The mechanism, at write-up level.** Geffner's technical post explains that the FDC used a 512-byte FIFO. The guest sends a command byte and parameters to the FIFO I/O port. `fdctrl_write_data()` stores each byte at `fifo[data_pos++]`. Of the 32 commands, 30 reset `data_pos` to 0 as soon as they finish. Two did not:

- READ ID started a 20 ms timer and reset the position only when the timer fired.
- DRIVE SPECIFICATION COMMAND could stay waiting for more parameters.

During that window, every extra byte from the guest kept incrementing `data_pos` past the end of the 512-byte buffer. ToyFIFO in lesson 7 has the same shape.

**Animation: The READ ID window (simplified from the CrowdStrike write-up)**
1. The guest sends READ ID and its parameter. The handler arms a 20 ms result timer instead of resetting data_pos.
2. Inside the window the guest keeps writing to the FIFO port. Each byte is stored and data_pos keeps growing: nothing compares it with 512.
3. When the timer fires at about 21 ms, data_pos goes back to 0, but host memory beyond the FIFO has already been overwritten with guest data.
4. After the fix, every access computes pos modulo 512, so the same writes wrap around inside the buffer instead of leaving it.

**What fixed VENOM.** Petr Matousek of Red Hat wrote the patch, titled "fdc: force the fifo access to be in bounds of the allocated buffer". The patch changed the position variables from signed `int` to `uint32_t`. The patch also reduced every index modulo `FD_SECTOR_LEN` (512) before use. It made this change in the write path, the read path and the DRIVE SPECIFICATION handler. The excerpt below is the write path, simplified from XSA-133's patch file.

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
*The fix in C, the language of the bug. Wrapping keeps memory safe. The wrap does not make the device reject the extra bytes. That is why ToyFIFO's fix adds a state check as well.*

**What limited the damage.** XSA-133 notes that some Xen guests were "only vulnerable to takeover of that service domain": those whose device model ran in a **stub domain**. Per the same advisory, the bug did not affect PV-only and Arm systems.

Red Hat pointed to sVirt and seccomp. These tools "restrict host's QEMU process privileges and resource access" and "might mitigate the impact". Both points show lesson 5's argument in practice. The bug was the same everywhere, but how far the damage reached depended on the sandbox around the device model.

**Disclosure.** Xen's advisory carries a rule worth reading. During the embargo (the period before public disclosure), the rules allowed patching. They did *not* allow a switch to stub domains on public clouds, "because this configuration change may be visible to the guest". Lesson 9 explains the pre-disclosure process behind that rule.

> **key:** VENOM's lasting lesson is about inventory, not floppies. A legacy device that "cannot be removed or disabled" was guest-reachable on every x86 VM. Know which device models your VMs expose. Prefer machine types with fewer of them. Sandbox the process that runs them.

**Quiz:** Why were hosts vulnerable to VENOM even when no VM had a virtual floppy disk configured?
A. QEMU initialised the floppy controller for every x86 guest regardless of configuration, so its I/O ports were always reachable
B. The host kernel loaded the floppy driver
C. Guests could hot-plug a floppy drive themselves
D. The exploit used the CD-ROM controller instead

*Answer:* A. QEMU initialised the floppy controller for every x86 guest regardless of configuration, so its I/O ports were always reachable. Per Red Hat, QEMU initialised the FDC for every x86 and x86_64 guest. Users could not remove or disable the FDC. The attack surface was the controller's register interface, not a disk image.

**Quiz:** Two Xen hosts are equally unpatched for VENOM. Host A runs HVM guests with the device model in dom0. Host B uses qemu-dm stub domains. What does XSA-133 say about host B?
A. It is not vulnerable at all
B. It is more vulnerable, because stub domains share memory with dom0
C. It is vulnerable only to takeover of the stub (service) domain, not of dom0
D. Stub domains only help PV guests

*Answer:* C. It is vulnerable only to takeover of the stub (service) domain, not of dom0. XSA-133 says guests using a qemu-dm stubdomain 'are only vulnerable to takeover of that service domain'. The bug is unchanged, but the privileges it yields are much smaller.

## Lesson 9: Xen: guest types, stub domains and the XSA process

The main idea: Xen offers several kinds of guest, and each kind moves the attack surface. The Xen `xl.cfg` manual defines three kinds:

- **PV** (paravirtualised): for "Xen-aware guest operating systems". The guest kernel is modified so that it calls Xen with **hypercalls** instead of touching hardware. Per the manual, PV is still the default type on x86.
- **HVM** (hardware virtual machine): "a fully virtualised computer with emulated BIOS, disk and network peripherals". So an HVM guest needs a QEMU device model.
- **PVH**: "a lightweight HVM-like guest without a device model and without many of the emulated devices available to HVM guests".

Each Xen security advisory is an **XSA**. Xen numbers the XSAs in sequence on xenbits.xen.org, and the list passed XSA-530 in 2026. When you read a few XSAs, you see which guest type each bug class needs.

**PV page tables: Xen trusts the guest's own tables.** A PV guest has no EPT. The guest writes its own page tables and asks Xen to install them. Xen must validate every entry, so that the guest can map only its own pages. The guest must never get a writable mapping of a page that Xen relies on to stay read-only, such as the page tables themselves. For PV guests, that validation code *is* the memory wall.

**XSA-148** (October 2015, credited to a researcher at Alibaba) broke the wall: "The code to validate level 2 page table entries is bypassed when certain conditions are satisfied. This means that a PV guest can create writeable mappings using super page mappings." Such mappings "can violate Xen intended invariants for pages which Xen is supposed to keep read-only."

The impact: "Malicious PV guest administrators can escalate privilege so as to control the whole system." The bug affected Xen 3.4 onward, on x86 only. The advisory offered one mitigation: "Running only HVM guests will avoid this vulnerability."

**Animation: A Xen host and where two classic XSAs land**
1. Four guest configurations on one Xen host. Device models live in dom0 or in a stub domain; PV guests hand their page tables to Xen to validate.
2. XSA-133 (VENOM): HVM guest 1's device model runs in dom0, so a QEMU takeover lands in the domain that controls the host.
3. Same bug, HVM guest 2: its QEMU runs in a stub domain, so the attacker gets only that service domain's rights.
4. XSA-148: a PV guest's level 2 entries skip validation, giving it writable mappings of pages Xen keeps read-only, and from there the whole system.
5. The PVH guest has no device model and its memory is confined by hardware nested paging, so neither class reaches it this way.

**Design responses.** Xen's later options follow the same direction as lesson 5: give each piece less to trust.

- `device_model_stubdomain_override` moves the QEMU of an HVM guest out of dom0.
- PVH removes the device model completely.
- `pvshim` boots a legacy PV guest "within a PVH container", so that "processor hardware extensions are used to separate its address space to mitigate the Meltdown attack (CVE-2017-5754)".

Xen also supports **driver domains**. A driver domain is a small VM that owns a physical device and its backend, instead of dom0.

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
*Sort a host's guests by where a guest-reachable bug would land. The configs are synthetic; the option names come from xl.cfg.*

```
$ python3 l9_xen.py
web1   pvh  no device model at all
db1    hvm  device model in a stub domain: a QEMU bug gets only its rights
old7   pv   PV page tables validated by Xen itself (XSA-148 class); move to PVH/HVM
win2k  hvm  QEMU device model runs in dom0 (XSA-133 class lands there)
```

**The XSA process.** Xen publishes a detailed security policy. By default, a reported issue goes through two stages:

1. The security team gets one working week to prepare an advisory and patches.
2. For two working weeks, the advisory goes only to a **pre-disclosure list**. Then the public release follows.

The pre-disclosure list holds organisations that are large Xen users and vendors. List members must keep the advisory confidential. They may deploy fixes during the embargo only "if (and only if) the Security Team grants permission". After release, the policy promises "post embargo transparency" about decisions made in private.

This embargo rule is why XSA-133 forbade a switch to stub domains on public clouds during the embargo. A guest could notice the configuration change and infer the bug.

Defenders who run Xen can take two practical lessons. Track XSAs, or your vendor's rebuilds of them. If you run a large deployment, ask about joining the list.

**Quiz:** XSA-148 offered 'Running only HVM guests' as a mitigation. Why does that mitigation work?
A. HVM guests run faster, so the race is lost
B. HVM guests cannot use large pages
C. Xen's PV code does not validate HVM guest page tables; hardware nested paging confines their memory instead
D. HVM guests run on Arm only

*Answer:* C. Xen's PV code does not validate HVM guest page tables; hardware nested paging confines their memory instead. The bug was in Xen's validation of PV guest page tables. HVM guests use EPT/NPT, so Xen never uses that validation path for them. An HVM guest cannot reach the path.

**Quiz:** During an XSA embargo, a cloud operator on the pre-disclosure list wants to switch every guest to stub domains. Guests can see this change. What does the XSA-133 text say?
A. Allowed: any mitigation can be deployed
B. Allowed only on Arm
C. Required before patching
D. Not allowed on public clouds, because the change may be visible to the guest and reveal the issue

*Answer:* D. Not allowed on public clouds, because the change may be visible to the guest and reveal the issue. XSA-133 permitted deployment of the patches. It did not permit the stubdomain mitigation on public cloud systems, 'because this configuration change may be visible to the guest'.

## Lesson 10: Case: the 2025 ESXi escape chain, VMSA-2025-0004

**What happened.** On 4 March 2025 Broadcom published **VMSA-2025-0004** for VMware ESXi, Workstation and Fusion. The advisory credited the Microsoft Threat Intelligence Center (MSTIC) for reporting three bugs. For each bug, Broadcom stated that it "has information to suggest that exploitation ... has occurred in the wild".

The same day, CISA added all three bugs to its **KEV** (Known Exploited Vulnerabilities) catalogue. A KEV entry gives US federal agencies a remediation deadline, here 25 March 2025. The advisory listed no workarounds.

The three bugs, in the advisory's words:

- **CVE-2025-22224**, VMCI, CVSSv3 9.3: "a TOCTOU (Time-of-Check Time-of-Use) vulnerability that leads to an out-of-bounds write". A guest administrator "may exploit this issue to execute code as the virtual machine's VMX process running on the host".
- **CVE-2025-22226**, HGFS, 7.1: "an out-of-bounds read" that may "leak memory from the vmx process".
- **CVE-2025-22225**, ESXi, 8.2: "A malicious actor with privileges within the VMX process may trigger an arbitrary kernel write leading to an escape of the sandbox."

**Animation: How the three bugs fit together, per the advisory**
1. Starting point: administrator rights inside one VM. In a cloud or hosting provider, every customer has this.
2. The VMCI race gives an out-of-bounds write and code execution as that VM's VMX process. The HGFS read leaks VMX memory, the kind of information a reliable exploit needs.
3. The VMX process is a sandbox. The third bug, an arbitrary kernel write reachable from inside it, is what turns a process compromise into a host compromise.
4. With the kernel, the attacker reaches every VM and datastore on the host. CISA's KEV entry for CVE-2025-22225 is marked as known to be used in ransomware campaigns.

**The bug class, in miniature.** The details of the VMCI bug are not public, but its class is. The class is a **TOCTOU** on memory that the guest shares with the device, often called a **double fetch**. The device reads a length from guest memory and checks it. Then the device reads the length *again* to use it. A second guest vCPU changes the value between the two reads.

The made-up device below shows the shape and the standard fix. Copy the value into host memory once, then check and use only the copy. The Windows kernel and driver security course teaches the same rule for buffers that a driver reads from user mode.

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
*A made-up paravirtual device with a double fetch. The 'race' argument simulates another guest vCPU that writes between the two reads of the device.*

```
$ python3 l10_toctou.py
race=None: vulnerable: copy 32 bytes into 64-byte buffer
race=None: fixed:      copy 32 bytes into 64-byte buffer
race=4096: vulnerable: copy 4096 bytes into 64-byte buffer  OUT OF BOUNDS
race=4096: fixed:      copy 32 bytes into 64-byte buffer
```

**History repeats: Cloudburst, 2009.** Sixteen years earlier, VMware's VMSA-2009-0006 fixed CVE-2009-1244. The advisory called it "a critical vulnerability in the virtual machine display function" that "might allow a guest operating system to run code on the host". Kostya Kortchinsky of Immunity presented the bug at Black Hat USA 2009 as **Cloudburst**. The talk covered "3/4 bugs" in the emulated SVGA II video card. One example was a 2D copy command with signed bounds checks, which let a guest read and write host memory. The bugs worked in Workstation, Fusion and ESX alike.

**Trend data: Pwn2Own.** Pwn2Own is the hacking contest that Trend Micro's Zero Day Initiative (ZDI) runs. VMware products have been targets there since 2016.

At Pwn2Own Berlin on 16 May 2025, Nguyen Hoang Thach of STAR Labs SG "used a single integer overflow to exploit VMware ESXi - a first in Pwn2Own history". The entry earned USD 150,000. The next day, Corentin Bayet of REverse Tactics exploited ESXi with two bugs, and Synacktiv's team exploited Workstation. Broadcom's VMSA-2025-0013 (July 2025) fixed the bugs. They were in VMXNET3, VMCI, PVSCSI and vSockets, all virtual devices.

> **key:** Escapes are chains. First, a device bug gives code execution in the per-VM process. Often a leak makes that step reliable. Then a sandbox or kernel bug reaches the host. Each link is a place to defend: fewer devices, a tight per-VM sandbox, and fast patches when a vendor says "exploited in the wild".

**Quiz:** In VMSA-2025-0004, CVE-2025-22224 already gave code execution. Why was CVE-2025-22225 (kernel write) also needed?
A. It was not needed; the two are alternatives
B. 22225 was needed to log in to the guest first
C. 22224 gives code execution only as the per-VM VMX process, which is a sandbox; 22225 lets code in that process write the kernel and escape the sandbox
D. 22225 bypasses the IOMMU

*Answer:* C. 22224 gives code execution only as the per-VM VMX process, which is a sandbox; 22225 lets code in that process write the kernel and escape the sandbox. Broadcom's own text gives the reason. 22224 yields execution 'as the virtual machine's VMX process'. 22225 lets an actor 'with privileges within the VMX process' trigger a kernel write 'leading to an escape of the sandbox'. The sandbox forced a chain.

**Quiz:** In the double-fetch toy, which change fixes the bug?
A. Read the length from shared memory once into host memory, then check and use that copy
B. Check the length twice
C. Add a sleep between the reads
D. Make BUF_LEN larger

*Answer:* A. Read the length from shared memory once into host memory, then check and use that copy. The guest can change shared memory at any time. Only a private copy stays stable between check and use. A second check still leaves a window. A sleep makes the window wider. A bigger buffer only moves the limit.

## Lesson 11: Case: Hyper-V's vmswitch, and how to read a hypervisor advisory

**Recall the design** from lesson 5. A Hyper-V guest's synthetic network card is a VSC (virtualization service consumer) in the guest. The VSC sends requests over VMBus to a VSP (virtualization service provider) in the root partition. For networking, that VSP is the host driver `vmswitch.sys`, the virtual switch. `vmswitch.sys` is kernel code in the partition that controls the hardware, and every guest can send messages that reach it.

(The Windows kernel and driver security course, *Windows kernel and driver security: BYOVD and kernel hardening*, covers a related point. Windows itself also uses Hyper-V for virtualization-based security, VBS.)

Microsoft fixed **CVE-2021-28476** on 11 May 2021 and scored it 9.9. The MSRC FAQ explains the impact: "This issue allows a guest VM to force the Hyper-V host's kernel to read from an arbitrary, potentially invalid address."

Usually that read causes a host **bugcheck** (a blue-screen crash), which takes down every VM on the host. But the FAQ adds: "it is possible to read from a memory mapped device register corresponding to a hardware device attached to the Hyper-V host which may trigger additional, hardware device specific side effects that could compromise the Hyper-V host's security."

**Animation: The vmswitch path (simplified from the finders' write-up)**
1. The guest's network driver sends an RNDIS (Remote Network Driver Interface Specification) message carrying an OID (object identifier) request: a query or setting for the virtual NIC.
2. VMBus delivers it to the networking VSP in the root partition's kernel.
3. One OID wraps an inner request that holds a pointer. vmswitch used that guest-supplied value without validating it.
4. The host kernel reads from the address the guest chose: usually a crash of the whole host; if it hits a device register, device-specific side effects.
5. After Microsoft's May 2021 update the bad request no longer reaches the read. The finders blamed a too-permissive channel: the real guest driver never sends this request, so an allow-list of expected messages would close the path.

**Who found it and how.** Ophir Harpaz of Guardicore Labs (now part of Akamai) and Peleg Hadar of SafeBreach Labs found the bug with **hAFL1**, their fuzzer for Hyper-V. They presented the bug at Black Hat USA 2021. Their write-up describes RNDIS set messages (a Microsoft message format for network devices) over VMBus. The messages carry an `OID_SWITCH_NIC_REQUEST`, which wraps an inner request. "vmswitch never validates the value of OidRequest", so vmswitch could dereference a guest-chosen pointer. They found that the vulnerable code first appeared in a vmswitch build from August 2019. That code was in production for about a year and a half.

Defenders can take two lessons from the bug. The first lesson is device-side validation again (lesson 6). The second lesson is a design point that the finders made. netvsc, the legitimate guest driver, never sends this OID, yet vmswitch accepted it from a guest. The finders called this gap a too-permissive channel. An allow-list of expected message types would have closed it.

**Reading an advisory: what crosses a boundary?** CVSS (the Common Vulnerability Scoring System) version 3.1 has a **Scope** metric: "whenever the impact of a vulnerability breaches a security/trust boundary and impacts components outside the security scope in which vulnerable component resides, a Scope change occurs". For hypervisors, `S:C` (scope changed) is the quickest flag for "guest reaches host".

Compare **CVE-2025-21333**. Attackers exploited it in the wild, and CISA added it to KEV on 14 January 2025. Its title is "Windows Hyper-V NT Kernel Integration VSP Elevation of Privilege", which sounds like an escape. But the MSRC FAQ says the component serves "container-type VMs, such as Windows Sandbox and Microsoft Defender Application Guard". The FAQ also says the component "is not in a traditional Hyper-V VM environment", and the result is SYSTEM on the local machine.

Its vector is local, with scope unchanged. The bug is urgent, because it is exploited. But it is a local privilege escalation, not a VM escape. Also read PR (privileges required) together with the text. Broadcom scores CVE-2025-22224 PR:N, although the attacker needs admin rights inside the guest.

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

> **warn:** Do not triage by product name. "Hyper-V" in a title does not mean guest-to-host. A 9.9 with "Exploitation Less Likely" (CVE-2021-28476) may be less urgent today than a 7.8 that is already exploited (CVE-2025-21333). Read the impact text, the scope and the KEV status together.

**Quiz:** CVE-2021-28476 usually led to a host crash, not code execution. Why was it still scored 9.9?
A. A guest could crash the host (every tenant down) over a network-reachable path with low privileges, scope changed, and reads of device registers could have further side effects
B. Because Microsoft scores all Hyper-V bugs as critical
C. Because it was exploited in the wild
D. Because the bug was in a user-mode process

*Answer:* A. A guest could crash the host (every tenant down) over a network-reachable path with low privileges, scope changed, and reads of device registers could have further side effects. The vector is AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H. The scope change (guest to host) and the high impact ratings drive the score. MSRC listed the bug as not exploited, 'Exploitation Less Likely'.

**Quiz:** Which signal in an advisory most directly says 'a guest can affect the host or other guests'?
A. The word 'Hyper-V' or 'ESXi' in the title
B. A base score above 9.0
C. CVSS Scope: Changed (S:C), backed by impact text describing the host
D. Attack Vector: Network

*Answer:* C. CVSS Scope: Changed (S:C), backed by impact text describing the host. Scope captures the crossing of a security authority's boundary. Titles mislead (CVE-2025-21333). Scores mix many factors. AV:N describes the path, not the boundary.

## Lesson 12: The management plane: ESXiArgs, SLP and locking down hosts

The main idea: you do not need a VM escape if you can log in to the hypervisor. You also do not need one if you can exploit a service on its management interface. The **management plane** is everything used to administer the host: web consoles, SSH, APIs, discovery services, and managers such as vCenter. Whoever controls the management plane controls every VM on the host.

**ESXiArgs, February 2023.** On 3 February 2023, France's [CERT-FR](https://www.cert.ssi.gouv.fr/alerte/CERTFR-2023-ALE-015/) warned of campaigns that encrypted VMware ESXi hosts. The attackers seemed to target **SLP** (Service Location Protocol, a network discovery service). VMware had fixed several SLP bugs, notably CVE-2020-3992 and CVE-2021-21974. Exploit code had been public since at least May 2021. The hosts hit appeared to be ESXi 6.x before 6.7.

CVE-2021-21974 was an OpenSLP heap overflow. It was reachable by "a malicious actor residing within the same network segment as ESXi who has access to port 427". VMware fixed it in [VMSA-2021-0002](https://www.vmware.com/security/advisories/VMSA-2021-0002.html) on 23 February 2021: almost two years before the campaign.

**Animation: From patch to mass exploitation (months after the February 2021 fix)**
1. February 2021: VMSA-2021-0002 fixes the OpenSLP heap overflow CVE-2021-21974. Every host patched from here on is safe from it.
2. From about May 2021, according to CERT-FR, exploit code for the SLP bugs is public. Unpatched, internet-facing hosts are now exposed to anyone.
3. February 2023, month 24: the ESXiArgs campaign encrypts thousands of unpatched, exposed hosts. CISA and the FBI later count over 3,800.
4. Days later: CERT-FR (3 Feb), the CISA and FBI advisory with a recovery script (8 Feb), and a new attack wave the same day that encrypted more of each file.

**What the ransomware did, and why recovery was sometimes possible.** The joint CISA and FBI advisory AA23-039A (8 February 2023) says ESXiArgs "encrypts configuration files associated with the VMs; it does not encrypt flat files". So victims could sometimes rebuild the small descriptor files from the untouched `-flat.vmdk` disk data. CISA published a recovery script on GitHub and warned users to review it before use.

CERT-FR's update of 10 February reported a new wave that started on 8 February. The new wave changed the encryption to cover more of large files. That change made restoration much harder or impossible.

CISA's recommendations were blunt: update ESXi, "disabling the Service Location Protocol (SLP) service", and "Ensure the ESXi hypervisor is not exposed to the public internet."

The lesson is not the specific CVE. CISA itself only said that actors "may be exploiting known vulnerabilities". The lesson is this: an unpatched, internet-reachable management service on a hypervisor turns one bug into thousands of encrypted hosts.

**Locking a host down.** Broadcom's KB on **lockdown mode** describes two levels.

- In *normal* mode, you manage the host through vCenter. The DCUI (Direct Console User Interface, the host's local console) stays available for emergencies. Only listed **exception users** with admin rights and users named in the `DCUI.Access` option can use it.
- In *strict* mode, the DCUI service stops too. If vCenter is lost, "the ESXi host becomes unavailable unless the ESXi Shell and SSH services are enabled and Exception Users are defined".

The KB warns: "Adding ESXi administrators to this list defeats the purpose of lockdown mode."

**execInstalledOnly** is the ESXi answer to dropped binaries. With it, a host runs only programs from installed packages (VIBs, vSphere Installation Bundles). Broadcom's KB 344815 gives the exact log lines for three events: ESXi 8.0 blocks a non-installed binary, ESXi 8.0 only warns about one, or someone switches the protection off. Elastic, maker of the Elasticsearch-based Elastic Security platform, ships a prebuilt detection rule for the switch-off. The scanner below uses those log formats.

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
*Scan forwarded ESXi vobd.log lines and a host's settings for the signs that came before host-wide encryption. The log lines are synthetic, in the formats from Broadcom KB 344815.*

```
$ python3 l12_esxi.py
HIGH  protection switched off | 03:14:07 ExecInstalledOnly has been disabled.
MED   unknown binary blocked | 03:15:41 Execution of non-installed file prevented: /tmp/enc
HIGH  unknown binary allowed | 03:16:02 Execution of non-installed file: /tmp/enc
FIX   SLP running: disable it (ESXiArgs)
FIX   lockdown mode off
FIX   SSH enabled outside maintenance
```

**Defender view: prevent.**

- Patch ESXi and vCenter on vendor and KEV timelines.
- Disable SLP and SSH.
- Never expose management interfaces to the internet. Put them on a separate management network.
- Use lockdown mode and execInstalledOnly.
- Keep hosts joined to Active Directory (AD, Microsoft's directory service) out of reach of ordinary domain accounts. CVE-2024-37085 let anyone able to re-create a configured AD admin group take over the host. KEV lists it as used by ransomware.

**Detect.** Forward ESXi logs off the host, because an attacker with root on the host can edit local logs. Alert on SSH enablement, execInstalledOnly changes, new local accounts and mass VM power-offs.

**Respond.** Isolate the host and preserve the logs. Rebuild from known-good media. Restore VMs from backups that the attacker could not reach.

**Quiz:** CVE-2021-21974 was patched in February 2021. Why were thousands of hosts still encrypted in February 2023?
A. Many hosts stayed unpatched (including end-of-life 6.x versions) with SLP reachable from the internet, and exploit code had been public since 2021
B. The patch did not work
C. ESXiArgs used a new zero-day only
D. Lockdown mode was on by default and blocked patching

*Answer:* A. Many hosts stayed unpatched (including end-of-life 6.x versions) with SLP reachable from the internet, and exploit code had been public since 2021. CERT-FR and CISA both point at hosts that were unpatched, out of date or end-of-life, with exposed services. The fix existed for two years. Exposure plus delay did the rest.

**Quiz:** An admin enables strict lockdown mode on every host, with no exception users and SSH disabled. Then vCenter fails. What happens, per Broadcom's KB?
A. Hosts fall back to normal lockdown automatically
B. The DCUI still allows root to log in
C. Nothing; strict mode only affects the web client
D. The hosts become unmanageable until vCenter is restored; if it cannot be, reinstalling ESXi may be required

*Answer:* D. The hosts become unmanageable until vCenter is restored; if it cannot be, reinstalling ESXi may be required. Strict mode stops the DCUI. With no exception users and neither SSH nor Shell enabled, a vCenter loss leaves no way in. The KB says a reinstall may be required. Plan break-glass access before you turn strict mode on.

## Lesson 13: Side channels across VMs: what the hypervisor must flush and isolate

Plain idea: two VMs that never share a byte of memory still share a CPU core's caches, internal buffers and branch predictors. The bugs here are transient-execution bugs. The CPU runs instructions speculatively and discards the results, but it leaves traces in caches and buffers. Three bugs matter most:

- **Spectre** abuses mistrained branch prediction.
- **L1TF** (L1 Terminal Fault, also called Foreshadow) reads the L1 data cache (L1D) through a page table entry marked not present.
- **MDS** (Microarchitectural Data Sampling) leaks data from CPU internal buffers.

The Side channels and hardware security course covers the attacks in depth. This lesson covers the hypervisor's part of the job. First, what must the hypervisor clean up at each **VM entry** and **VM exit**? Second, what must it keep apart in time and in space?

Tiny example: VM A and the host kernel run on the two **hyperthreads** of core 0. Hyperthreads are **SMT** (simultaneous multithreading) siblings: two logical CPUs that share one physical core. The hypervisor flushes core 0's L1 data cache when VM A enters. That flush does nothing about data the host brings into the same cache a microsecond later from the sibling thread.

**L1TF in a VM.** Linux's L1TF documentation explains why VMs are special. A malicious guest controls its own page table entries directly. So the guest can aim the flaw at host physical memory, but "only ... data which is present in L1D". The kernel documents these mitigations:

- **L1D flush on VMENTER**: "the hypervisor flushes the L1D before entering the guest". The observed cost is "performance degradation in the range of 1% to 50%". The cost depends on how often the guest exits. The default is *conditional* mode, which skips the flush after exits that ran only audited code.
- But "L1D flush does not prevent the SMT problem because the sibling thread will also bring back its data into the L1D".
- So confine a guest's vCPUs to dedicated physical cores, steer interrupts away from them, or disable SMT.

**MDS.** The hypervisor clears CPU buffers before it enters a guest. On L1TF-affected CPUs, the L1D flush does the clearing. The kernel's verdict for untrusted guests: "If the MDS mitigation is enabled and SMT is disabled, guest to host and guest to guest attacks are prevented."

**Animation: One core, two hyperthreads (simplified)**
1. VM A runs on thread 0 while the host kernel handles interrupts on thread 1. Both fill the same L1 data cache, so host data sits where VM A can probe it.
2. VM A exits; the host handles it on thread 0 and flushes L1D just before re-entering VM A. Thread 0's own host data is gone.
3. But the sibling keeps running host code and refills L1D within microseconds. The flush protected one moment, not the core: the SMT problem the kernel docs describe.
4. Core scheduling: only one trusted group shares a core, so thread 1 runs VM A's other vCPU or idles. Better, not complete: host exit code (4 to 6 us) still shares the core with vCPU 2, so the kernel says it mitigates some, not all, cross-thread attacks.

**Branch predictors at VM exit.** Linux's Spectre documentation lists what KVM hosts do by default against two threats:

- A guest poisons predictions that the host kernel uses. Against that attack, hosts use "retpoline or Enhanced IBRS". Hosts also flush "the return stack buffer on every VM exit". The return stack buffer is the predictor for return addresses.
- A guest attacks another guest on one hardware thread. Against that attack, the branch target buffer "is sanitized by flushing before switching to a new guest on a CPU". That flush is **IBPB** (indirect branch prediction barrier).

A retpoline (short for return trampoline) traps speculation of indirect branches. IBRS (indirect branch restricted speculation) is the CPU feature that does the same job in hardware.

**VMSCAPE (2025).** Researchers at ETH Zurich's COMSEC group showed that these defenses still left a gap. The guest could steer predictions that the *user-space* VMM uses. The CVE is CVE-2025-40300. Linux's documentation explains the gap: the existing Spectre v2 mitigations "are applied at context switch time, while the userspace VMM can run after a VM-exit without a context switch". The researchers' demonstration leaked secrets from QEMU on AMD Zen 4 and Zen 5.

The fix is an IBPB "before the first exit to userspace after VM-exit". The kernel reports the fix in `/sys/devices/system/cpu/vulnerabilities/vmscape` as "Mitigation: IBPB before exit to userspace". Lesson 5's sandboxed QEMU process turned out to need protection *from* the guest's influence on the CPU too.

**Choosing the policy.** Linux groups these mitigations into **attack vector controls**. Guest-to-host and guest-to-guest mitigations "are enabled by default if KVM support is present". Cross-thread mitigations are only partly on by default, because many of them need SMT off. `mitigations=auto,nosmt` turns on everything, including SMT disabling.

**Core scheduling** (`CONFIG_SCHED_CORE`) lets you keep SMT on. Core scheduling makes sure "tasks that are not in the same group never run simultaneously on a core". The kernel notes that core scheduling "can mitigate some (not all) cross-HT attacks".

Firecracker's production guide adds three host settings for multi-tenant hosts:

- Disable SMT.
- Disable **KSM** (kernel samepage merging). KSM deduplicates identical pages. So KSM opens side channels that reveal which pages another process accesses.
- Use ECC (error-correcting code) memory with mitigations for Rowhammer. Rowhammer is a DRAM flaw that "can lead to unauthorized cross-process memory changes".

The guide also states the limit plainly: "Firecracker is not able to mitigate host's hardware vulnerabilities."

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
*Review a KVM host's vulnerability files. The listing is synthetic. Each line uses the exact format of the kernel's arch/x86/kernel/cpu/bugs.c. But the lines come from different CPU generations, so no single real CPU prints all four.*

```
$ python3 l13_vulns.py
REVIEW  l1tf: guest and host can share a core via SMT
REVIEW  mds: guest and host can share a core via SMT
ok      spectre_v2: Mitigation: Enhanced / Automatic IBRS
UNKNOWN vmscape: no file, kernel predates this check: update it
REVIEW  SMT active with untrusted guests: nosmt or core scheduling
```

Note the `UNKNOWN` line. On a kernel too old to know about VMSCAPE, the file does not exist. A missing file does not mean "not affected". A missing file means the kernel cannot tell you. Fleet inventories should flag missing files for issues newer than the kernel.

> **warn:** "We flush on VM entry, so we are safe" is the classic half-fix. A flush protects one moment on one hardware thread. If a sibling thread runs another tenant or the host, the data comes back. Cross-tenant hosts need flushes AND isolation in space: no SMT sharing across trust boundaries.

**Quiz:** A KVM host flushes L1D unconditionally on every VM entry. The host keeps SMT on and lets any vCPU run on any thread. Is VM A's L1TF exposure to host data closed?
A. Yes, the flush removes all host data before VM A runs
B. No: a sibling hyperthread running host code (or another VM) refills the shared L1D while VM A runs
C. Yes, because EPT blocks L1TF
D. No, because the flush is only conditional

*Answer:* B. No: a sibling hyperthread running host code (or another VM) refills the shared L1D while VM A runs. The kernel's L1TF document says: 'L1D flush does not prevent the SMT problem because the sibling thread will also bring back its data into the L1D'. Unconditional mode does not change that fact. Dedicated cores, core scheduling or nosmt do change it.

**Quiz:** IBPB was already used when switching between guests and processes. Why did VMSCAPE still need a new mitigation?
A. Because AMD CPUs do not support IBPB
B. Because the user-space VMM runs right after a VM exit with no context switch. So no existing barrier ran between the guest's training and QEMU's use of the predictor
C. Because QEMU runs as root
D. Because the guest could disable IBPB

*Answer:* B. Because the user-space VMM runs right after a VM exit with no context switch. So no existing barrier ran between the guest's training and QEMU's use of the predictor. Linux's VMSCAPE page says exactly this. Mitigations applied at context switch time miss the move from the guest to the VMM. The fix issues IBPB before the first return to user space after a VM exit.

## Lesson 14: Confidential VMs: SEV-SNP, TDX and Arm CCA stop trusting the host

Plain idea: so far the course trusted the host and did not trust the guest. Now flip that model. A hospital wants to run a VM in a public cloud. The hospital does not want to trust the cloud's administrators, hypervisor or firmware updates. **Confidential computing** aims to protect data *in use*.

Linux has a threat-model document for x86. That document describes the new adversary of the confidential VM as "a potentially misbehaving host (which can also include some part of a traditional VMM or all of it)". The document places the host outside the guest's TCB "due to its large SW attack surface".

The document gives two security objectives: "Preserve the confidentiality and integrity of CoCo guest's private memory and registers" and "Prevent privileged escalation from a host into a CoCo guest Linux kernel". The objectives explicitly do *not* cover availability. The host can still deny service at any time, by withholding CPU time, memory or network.

**AMD SEV, in three generations** (from AMD's developer page):

- **SEV** (Secure Encrypted Virtualization, first in EPYC 7001): the hardware encrypts each VM's memory with its own key. The **AMD Secure Processor** holds the keys, and the VM's ASID (address space identifier) selects the key. The host reads only ciphertext.
- **SEV-ES** (Encrypted State, EPYC 7002): "encrypts all CPU register contents when a VM stops running". So a VM exit no longer hands the hypervisor the guest's registers.
- **SEV-SNP** (Secure Nested Paging, EPYC 7003): adds "strong memory integrity protection to help prevent malicious hypervisor-based attacks like data replay, memory re-mapping".

The SNP mechanism is the **RMP** (reverse map table), which has one entry per physical page. AMD's ABI specification says the RMP "ensures that a page cannot be mapped into multiple guests at once, and it cannot be mapped multiple times into a single guest at once". The guest marks the pages that it expects the hardware to protect with the `PVALIDATE` instruction.

Encryption alone (plain SEV) left a gap. A hypervisor that cannot read memory can still swap, replay or remap encrypted pages. SNP's RMP closes that gap.

**Animation: Who is trusted: classic VM versus confidential VM**
1. Classic VM: the guest trusts the whole host stack. Whoever runs the hypervisor can read and change guest memory and registers.
2. Confidential VM: a small trusted component (AMD Secure Processor firmware, Intel's TDX module, or Arm's RMM) plus CPU encryption protect guest memory and registers.
3. The host still schedules, allocates and destroys the VM, but only by asking the trusted firmware, which enforces the rules. Denial of service stays possible.
4. I/O still goes through pages the guest deliberately shares with the host. Everything arriving there is untrusted input to the guest kernel.

**Intel TDX** (Trust Domain Extensions). In TDX, a confidential VM is a **TD** (trust domain). Linux's TDX documentation says TDX "introduces a new CPU mode called Secure Arbitration Mode (SEAM)" with a protected memory range. In that range, "a CPU-attested software module called 'the TDX module'" manages TDs.

The hardware encrypts TD memory with **MKTME** (multi-key total memory encryption). TDX-private key IDs "are only accessible within the SEAM mode". Each page of guest memory is either *private*, "protected against access from the hypervisor", or *shared* with the hypervisor. A page-table bit chooses which, per page.

The TDX module will not handle some instructions. Those instructions raise a **#VE** (virtualization exception) inside the guest. The guest may then ask the hypervisor for help through a hypercall.

**Arm CCA** (Confidential Compute Architecture). Arm systems with RME (Realm Management Extension) have four "worlds": Normal, Secure, Root and **Realm**. Linux's documentation describes the **RMM** (Realm Management Monitor), which runs in the Realm world. The RMM "acts a bit like a hypervisor", but "much of the control is handled by a hypervisor running in the Normal World". That Normal World hypervisor asks the RMM to act.

Arm CCA splits the guest's address space in two. The lower half is protected. The guest shares the upper half with the host. Arm's own page adds that the RMM "does not make policy decisions, such as which Realm to run or what memory to allocate".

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
*A toy reverse map table. The host can still assign pages. But the host cannot write a guest-owned page (a read returns only ciphertext). The host also cannot map the page twice or quietly move the page to a different guest address.*

```
$ python3 l14_rmp.py
page 0x50 assigned to vmA at gPA 0x1000
validated
vmA access to 0x50 ok
hypervisor access to 0x50: RMP check fails
refused: page 0x50 already belongs to vmA
vmA access to 0x50: RMP check fails
```

**The guest becomes the defender.** The host is now untrusted. So every interface that the guest kernel shares with the host becomes attack surface:

- port I/O, MMIO, DMA and PCI configuration space
- hypercalls, shared pages and injected interrupts
- side channels, which Linux's threat model lists explicitly

The threat matrix includes "Malformed runtime input" and "Malicious runtime input", such as "a malicious time" or tampered entropy.

The practical consequences:

- Encrypt network and disk traffic inside the guest, because the host still carries that traffic.
- Harden guest drivers against hostile devices.
- Verify the boot chain by attestation before you trust the VM with anything.

Devices are the next frontier. AMD's SEV-TIO and the PCI-SIG's TDISP protocol aim to bring PCIe devices inside the trust boundary.

> **key:** A confidential VM moves trust from the host's software to the CPU vendor's hardware and firmware. The confidential VM protects memory and registers from a curious or compromised host. The confidential VM does not protect availability or the guest's own bugs. The confidential VM also does not protect data that the guest sends unencrypted through shared pages.

**Quiz:** Plain SEV encrypts each VM's memory. Against what attack did SEV-SNP's reverse map table add protection?
A. Reading guest memory in plaintext
B. Denial of service by the host
C. Side channels through shared caches
D. The hypervisor remapping or replaying encrypted guest pages, for example mapping one page twice

*Answer:* D. The hypervisor remapping or replaying encrypted guest pages, for example mapping one page twice. Encryption hides the contents of pages but not their placement. A hypervisor that controls the nested page tables could swap or replay ciphertext pages. The RMP enforces one owner and one guest address per page. Denial of service stays out of scope.

**Quiz:** TDX and Arm CCA both split guest memory into protected and shared parts. Which data should a well-built confidential guest put in shared memory?
A. Only data meant for the host, such as I/O buffers, ideally already encrypted by the guest
B. Kernel stacks and page tables
C. Disk encryption keys, so the host can back them up
D. Nothing; shared memory is unused

*Answer:* A. Only data meant for the host, such as I/O buffers, ideally already encrypted by the guest. Linux's TDX docs say: 'Shared mappings must never be used for sensitive memory content'. Shared pages exist for I/O and for communication with the host. The host controls shared pages completely.

## Lesson 15: Attestation: proving what is running before you send it secrets

Plain idea: suppose the cloud starts a *different* VM, one with a backdoor, and you send your database key to that VM. Then encryption is useless. **Attestation** lets the trusted hardware sign a statement: "this VM was launched with exactly these contents, under this policy, on genuine hardware at this firmware level". A **relying party** (verifier) checks the statement and only then releases secrets.

The verifier also stops replays. First, the verifier sends a fresh **nonce** (a number used once). The signed statement must contain that nonce, so an old statement cannot pass as new. In a confidential VM, the CPU vendor's firmware is the signer.

On AMD SEV-SNP, the guest asks the AMD Secure Processor for an **attestation report**. Linux exposes this request as the `SNP_GET_REPORT` ioctl on `/dev/sev-guest`. The guest supplies 64 bytes of **REPORT_DATA**. REPORT_DATA is commonly a hash of the verifier's nonce and a new public key that the VM generated. So REPORT_DATA binds the report both to this request and to the channel that the secret will travel over.

**Animation: Releasing a disk key to an SEV-SNP VM**
1. The VM boots from an image whose launch measurement the owner computed in advance. It needs a disk key it does not have.
2. The verifier answers with a fresh nonce, so an old report cannot be replayed.
3. The VM asks the firmware for a report with REPORT_DATA = hash(nonce, its new public key). The host relays the request but cannot read or alter it.
4. The VM sends the report and certificate chain. The verifier checks signature, measurement, policy, TCB and the nonce binding.
5. Only if every check passes is the key released, encrypted to the public key named in REPORT_DATA, which only that VM holds.

**What is in the report.** AMD's SNP firmware ABI specification (publication 56860, table 23) fixes the layout. The report is 1184 bytes (0x4A0), and the signature covers bytes 0x0 to 0x29F. A verifier must check these fields:

- **MEASUREMENT** (0x90, 48 bytes): "The measurement calculated at launch", a hash of the initial guest memory. Compare the MEASUREMENT with the value you computed from your own image.
- **REPORT_DATA** (0x50, 64 bytes): your nonce binding.
- **POLICY** (0x08): the guest policy, fixed at launch. Bit 19 is DEBUG. If DEBUG is 1, the firmware's debug commands can decrypt the guest's memory for the host. Bit 16 allows SMT.

More fields that a verifier must check:

- **REPORTED_TCB** (0x180): security version numbers of the firmware components and microcode. Reject values below your minimum.
- **PLATFORM_INFO** (0x40): platform facts, such as SMT enabled (bit 0) and ALIAS_CHECK_COMPLETE (bit 5, see BadRAM below).
- **SIGNATURE** (0x2A0): an ECDSA (elliptic-curve signature) P-384 signature. The signer is the **VCEK** (versioned chip endorsement key, from chip secrets and a TCB version) or a cloud provider's **VLEK** (versioned loaded endorsement key). The signature chains to AMD's root.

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
*Build a synthetic report with the spec's offsets. The report is test data for the verifier, not a real report.*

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
*A verifier for these fields. The code describes signature checking but does not implement it. A real verifier must first validate the ECDSA signature and AMD certificate chain with a maintained library. For brevity, REPORT_DATA hashes only the nonce; a real one also binds the VM's new public key.*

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

**Case: BadRAM (2024).** Researchers from KU Leuven, the University of Lübeck and the University of Birmingham (IEEE S&P 2025) attacked the memory module. Each module has an **SPD** (serial presence detect) chip, which tells the CPU the module's size at boot. The researchers showed that an attacker can reprogram the SPD chip to lie. The CPU then sees two addresses for the same DRAM cell, an **alias**.

SNP's protections assume one address per cell, so the protections fail: the researchers replayed memory and faked attestation. AMD-SB-3015 (CVE-2024-21944, CVSS 5.3) blames improper validation of SPD data.

The fix added a boot-time alias check, and the attestation report *includes the result*: PLATFORM_INFO bit 5, ALIAS_CHECK_COMPLETE, "alias detection has completed since the last system reset and there are no aliasing addresses." The verifier above demands this bit. But the bit proves only a boot-time check.

In 2025, Battering RAM (KU Leuven and Birmingham) used a cheap memory-bus interposer that starts aliasing after boot. Battering RAM broke SNP attestation on patched systems. Physical access stays outside what SNP can stop.

**Intel TDX and Arm CCA, briefly.** In TDX, the TDX module records the build-time measurement in **MRTD** (the TD's build-time measurement register). The TDX module records runtime measurements (kernel, command line, initrd, ACPI tables) in **RTMRs** (runtime measurement registers). A TD gets a **TDREPORT** with 64 bytes of REPORTDATA. The TDREPORT's MAC "can only be verified on the local platform". So an Intel SGX (Software Guard Extensions) **Quoting Enclave** converts the TDREPORT into a remotely verifiable **Quote**.

In Arm CCA, a Realm requests attestation from the RMM through the Realm Services Interface. The verifier logic is the same everywhere: signature chain, measurement, policy, firmware versions and freshness.

> **warn:** The most common attestation bug is not cryptographic. The bug is a verifier that checks the signature but skips another field:
> 
> - not the nonce (replay)
> - not the measurement (any VM passes)
> - not the debug policy (the host can decrypt)
> 
> Check every field you depend on, and fail closed.

**Quiz:** A verifier checks the report's signature chain and the MEASUREMENT. The verifier never looks at REPORT_DATA. What can a malicious host do?
A. Nothing; the signature covers everything
B. Change the measurement without breaking the signature
C. Replay a genuine report from an earlier boot of the right image to a fake VM, and receive the secret
D. Disable SMT

*Answer:* C. Replay a genuine report from an earlier boot of the right image to a fake VM, and receive the secret. REPORT_DATA binds the report to this request and to the key that the verifier will seal the secret to. Without that check, any old valid report proves nothing about the VM that asks now.

**Quiz:** Why does a SEV-SNP verifier reject reports with POLICY bit 19 set, even when the measurement is correct?
A. Bit 19 means SMT is enabled
B. Bit 19 marks an old report format
C. Bit 19 means the VCEK was not used
D. Bit 19 is DEBUG: the firmware's debug commands could then decrypt guest memory for the host. That undoes the confidentiality the verifier relies on

*Answer:* D. Bit 19 is DEBUG: the firmware's debug commands could then decrypt guest memory for the host. That undoes the confidentiality the verifier relies on. The ABI spec defines bit 19 as DEBUG. The firmware's SNP_DBG_DECRYPT command only works when the guest's policy allows debugging. A debuggable confidential VM is not confidential.

## Lesson 16: A defender's playbook for virtualization, and where to practise

Plain idea: this lesson pulls the course together into one checklist per layer, with the signal that each layer produces. Everything below comes from an earlier lesson.

**Design and build:**

- Expose the fewest devices. Use virtio or a microVM machine type instead of legacy emulation (lessons 5 to 8). On QEMU, consider `-compat insecure-input=reject`.
- Put device models in per-VM, unprivileged sandboxes. Run QEMU as a non-root user with SELinux or AppArmor and `--sandbox`. Run Firecracker only through its jailer. On Xen, use stub domains or PVH (lesson 9).
- Run one tenant per VMM process. Do not share SMT between tenants: use core scheduling or `nosmt`. Turn KSM off on multi-tenant hosts (lesson 13).
- Use the IOMMU for any device assignment, and assign whole IOMMU groups (lesson 4).
- For workloads that must not trust the host, use confidential VMs. Pair them with a verifier that checks every report field (lessons 14 and 15).

**Operate:**

- Patch the hypervisor, the VMM, the host kernel and CPU microcode together, because many fixes need all of them.
- Track vendor advisories (VMSA, XSA, MSRC) and CISA's KEV catalogue. The label "exploited in the wild" moves a fix to the front of the queue (lessons 10 and 11).
- Treat the management plane as tier zero, the most protected level. Use a separate network with no internet exposure. Turn SLP and SSH off. Use lockdown mode and execInstalledOnly. Forward logs off the host (lesson 12).
- Inventory `/sys/devices/system/cpu/vulnerabilities` across the fleet, and flag missing files (lesson 13).

**Respond:** if you suspect a VM escape, treat the *host* as compromised, not only the VM. The scope is every VM on the host, the host's credentials and anything the host could reach. Then:

- Preserve host logs and memory where possible.
- Migrate clean workloads to patched hosts.
- Rebuild the host from known-good media.
- Rotate secrets that passed through any VM on the host.

**Animation: Which layer produces which signal**
1. Device models: a crash, a seccomp kill or an SELinux denial in a VMM process can be a failed escape attempt. Alert on them per VM.
2. Hypervisor and kernel: exposure comes from advisories and KEV; live signals are IOMMU faults from assigned devices and unexplained host crashes.
3. CPU: side channels leave no logs, so the signal is exposure, collected fleet-wide from sysfs and microcode versions.
4. Management plane: ransomware crews log in rather than escape. Configuration changes and mass VM power-offs are often the first visible step.

> **key:** The boundary between VMs is code that you can shrink, sandbox, patch and watch: device models, exit handlers and management services. Hardware gives you the tools (VMX/SVM, EPT/NPT, IOMMU, SNP/TDX/CCA). But every real escape in this course went through software that someone could have removed, confined or updated sooner.

**Practise legally.** Every script in this course is standard-library Python and changes nothing on your machine. Extend the scripts:

- Give ToyFIFO a DMA command. Fuzz ToyFIFO with an invariant that DMA stays inside guest RAM.
- Add a race to the descriptor checker.
- Make the attestation verifier reject reports whose TCB is lower than the TCB in your last accepted report (rollback).

On a Linux machine you own, *read* (do not change) `/sys/devices/system/cpu/vulnerabilities/` and `dmesg | grep -i -e DMAR -e AMD-Vi`. The two show your own CPU's mitigations and IOMMU state.

For broader systems practice, [pwn.college](https://pwn.college/) teaches low-level exploitation and defence down to the kernel. [CyLab Security Academy](https://cylabacademy.org/) (the new home of picoCTF) runs capture-the-flag practice.

Test only systems that you own or have written permission to test. A cloud provider's hypervisor is never yours to test outside its published bug bounty rules.

**Quiz:** Seccomp killed a customer VM's QEMU process after the process tried an unexpected system call. What is the best first response to this alert?
A. Ignore it; seccomp worked
B. Disable seccomp for that VM so it stops crashing
C. Reboot the host immediately and delete the logs
D. Treat it as a possible escape attempt. Preserve the event and the VM's state, check the host for other signs, and review whether the guest's activity triggered a device-model bug

*Answer:* D. Treat it as a possible escape attempt. Preserve the event and the VM's state, check the host for other signs, and review whether the guest's activity triggered a device-model bug. A device model that makes a system call outside its allow-list looks like a successful device bug followed by a failed sandbox step. Containment worked, but the bug still exists. Investigate and patch.

**Quiz:** Which single change most reduces the impact of the next VENOM-style device bug on a KVM host?
A. Raising the guest's RAM
B. Turning off EPT
C. Running QEMU unprivileged and confined (SELinux/AppArmor, seccomp), with only the devices each VM needs
D. Using larger pages for guest memory

*Answer:* C. Running QEMU unprivileged and confined (SELinux/AppArmor, seccomp), with only the devices each VM needs. VENOM's impact was 'the privileges of the host's QEMU process'. Fewer devices shrink the chance of a bug. A confined, unprivileged QEMU shrinks what a bug gives. EPT and page size do not touch device emulation.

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
