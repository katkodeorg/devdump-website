# Meltdown

On affected Intel CPUs, a user program could read kernel memory: a forbidden load ran ahead of its permission check, and its value left a trace in the cache that timing could recover. Operating systems answered by unmapping the kernel from user space (KPTI).

## Affected

Intel CPUs with out-of-order execution (per the researchers, potentially all since 1995 except Itanium and pre-2013 Atom; tested back to 2011) and some ARM cores; unpatched Linux, Windows, macOS, Xen PV, containers.

## Story

Every mainstream operating system mapped the kernel into the address space of every process, protected only by a permission bit, so that system calls and interrupts did not need to switch page tables. In 2017 three teams independently found that on Intel processors this bit was not enough: Jann Horn of Google Project Zero; Werner Haas and Thomas Prescher of Cyberus Technology; and Daniel Gruss, Moritz Lipp, Stefan Mangard and Michael Schwarz of Graz University of Technology. Project Zero reported its findings to Intel, AMD and ARM on 1 June 2017.

A defence called KAISER, written to protect kernel address space layout randomisation (KASLR), already separated kernel and user page tables. Under embargo it became the Meltdown fix. Its Linux version, renamed kernel page-table isolation (KPTI), moved unusually fast, with preparatory patches merged late in a release cycle, which LWN noted had "all the markings of a security patch being readied under pressure from a deadline". On 3 January 2018, amid press reports about mysterious kernel patches, the researchers and Project Zero published Meltdown together with Spectre.

The Meltdown paper showed an unprivileged process reading kernel memory, and on Linux and macOS all of physical memory, at between 3.2 KB/s and 503 KB/s, without any software bug. It broke the isolation between applications and the operating system, and between paravirtualised guests and the hypervisor. The fix cost performance on every affected machine, and it changed how people think about CPUs: the processor's internal shortcuts became part of the attack surface.

## How it worked

Modern CPUs execute instructions **out of order**: when one instruction waits, later ones that do not depend on it run early, and their results are committed in program order only once everything before them is known to be valid. If an instruction faults, the CPU throws away the results of everything after it. On the architectural level, the Meltdown paper notes, no security problem arises.

The problem is what is left behind. On vulnerable Intel processors, a user-mode load from a kernel address returned the data to the instructions that followed it before the permission check raised the fault. Those **transient** instructions could use the secret value, for example to choose which line of a buffer to touch. When the fault arrived the registers were rolled back, but the cache was not: one line of the attacker's buffer was now cached.

The attacker then times reads of each line, a cache side channel called Flush+Reload. The fast one reveals the value. The paper combines this with either handling the fault or suppressing it, and reads arbitrary kernel memory a byte at a time. It works because the kernel and, on Linux and macOS, a direct map of all physical memory sat in every process's page tables.

Meltdown is a race between the load and the permission check inside one core. Project Zero's write-up calls it variant 3, rogue data cache load, and notes their proof of concept needed the target data to be in the L1 data cache. The countermeasure follows from the root cause: if kernel memory is not mapped while user code runs, there is nothing for the transient load to read.

## Timeline

- 2017-06-01: Google Project Zero reports the speculative execution issues, including variant 3 (Meltdown), to Intel, AMD and ARM.
- 2017-10: The KAISER patch set separating kernel and user page tables is posted for Linux (LWN).
- 2017-12-20: LWN describes the renamed KPTI series: 51 patches, an estimated 5% cost, preparatory patches merged after 4.15-rc4.
- 2018-01-03: Ars Technica reports on the mysterious Intel-related kernel patches; the same day Meltdown and Spectre are disclosed with papers, meltdownattack.com and Project Zero's write-up.
- 2018-01-04: NVD publishes CVE-2017-5754.
- 2018-01-05: LWN reports KPTI merged for Linux 4.15, and stable kernels 4.9.75 and 4.4.110 released with their own KPTI variants.
- 2018: Lipp et al. present Meltdown: Reading Kernel Memory from User Space at USENIX Security 2018.

## Impact

The Meltdown paper reports reading kernel memory at 3.2 KB/s to 503 KB/s, including all of physical memory on Linux, Android and macOS and a large fraction of it on Windows. The researchers verified it on Intel processors as old as 2011. In the cloud, meltdownattack.com names providers using Intel CPUs with Xen paravirtualisation (PV) without patches, and container platforms where tenants share one kernel, such as Docker, LXC and OpenVZ, as exposed to other customers' data.

No exploitation in the wild is publicly known; asked whether it had been abused, the researchers answered "We don't know." The broader cost was performance. Before disclosure Ars Technica reported that a benchmark doing almost nothing but system calls slowed by about 50% with the patches, while workloads that rarely enter the kernel might see perhaps 2 to 3 percent, and LWN cited an estimate of about 5% for KPTI. Every affected server, laptop and cloud host had to be patched.

## Fix

The fix is **kernel page-table isolation**: Linux KPTI (from KAISER), with variants of KAISER implemented for Windows and macOS, as the Meltdown paper notes. While user code runs, the CPU uses page tables that map only the small amount of kernel code and data needed to enter and leave the kernel. On every system call, interrupt and exception the kernel switches to its full page tables and back, which is where the cost comes from.

In Linux, PTI is on by default for CPUs the kernel knows to be affected (`pti=auto`) and can be forced or disabled with `pti=on`, `pti=off` or `nopti`. Upgrading to fixed kernels (4.15, or the stable 4.9 and 4.4 backports) was the urgent step; hypervisors running Xen PV guests needed their own fixes, and the Linux sysfs file says so for PV guests. With `pti=auto` the kernel detects whether the CPU model is vulnerable, so unaffected processors skip the cost.

## Detection

There was little to detect. The researchers' Q&A says exploitation "does not leave any traces in traditional log files" and that antivirus could at best recognise known binaries, because the attack looks like ordinary code. That made exposure management the defence.

Operators inventoried CPU models and kernel versions, and on Linux read `/sys/devices/system/cpu/vulnerabilities/meltdown`, a file added in January 2018 that reports `Not affected`, `Vulnerable` or `Mitigation: PTI`. Cloud providers had to confirm the patch state of both hosts and guests, since a container host or PV hypervisor without fixes exposed every tenant.

## Lessons

- Architectural correctness is not security. A result that is discarded can still leak through what it changed on the way, such as the cache.
- Do not map secrets into a context that should not read them. KPTI works because nothing sensitive is mapped while user code runs.
- Defence in depth paid off: KAISER was written to protect address randomisation and turned out to be the fix for a bug nobody had found yet.
- Security fixes can cost real performance; measure your syscall-heavy workloads instead of trusting a single headline number.
- Expose mitigation state where operators can read it, as the Linux sysfs vulnerabilities files do, so fleets can be audited quickly.

## Sources

- [Meltdown and Spectre (meltdownattack.com): Q&A, affected systems, finders](https://meltdownattack.com/)
- [Lipp et al., Meltdown: Reading Kernel Memory from User Space](https://meltdownattack.com/meltdown.pdf)
- [Google Project Zero (Jann Horn): Reading privileged memory with a side-channel](https://googleprojectzero.blogspot.com/2018/01/reading-privileged-memory-with-side.html)
- [NVD: CVE-2017-5754](https://nvd.nist.gov/vuln/detail/CVE-2017-5754)
- [Linux kernel documentation: Page Table Isolation (PTI)](https://docs.kernel.org/arch/x86/pti.html)
- [Linux kernel parameters: pti= and nopti](https://docs.kernel.org/admin-guide/kernel-parameters.html)
- [Linux ABI: /sys/devices/system/cpu/vulnerabilities](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-devices-system-cpu)
- [Linux arch/x86/kernel/cpu/bugs.c (vulnerability reporting)](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/cpu/bugs.c)
- [LWN: The current state of kernel page-table isolation (December 2017)](https://lwn.net/Articles/741878/)
- [LWN: Addressing Meltdown and Spectre in the kernel (January 2018)](https://lwn.net/Articles/743265/)
- [Ars Technica: What's behind the Intel design flaw forcing numerous patches?](https://arstechnica.com/gadgets/2018/01/whats-behind-the-intel-design-flaw-forcing-numerous-patches/)
- [Lipp et al. at USENIX Security 2018 (talk and slides)](https://www.usenix.org/conference/usenixsecurity18/presentation/lipp)
- [Raspberry Pi (Eben Upton): Why Raspberry Pi isn't vulnerable to Spectre or Meltdown](https://www.raspberrypi.com/news/why-raspberry-pi-isnt-vulnerable-to-spectre-or-meltdown/)
