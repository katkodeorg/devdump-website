# Zenbleed

On AMD Zen 2 CPUs a mispredicted vzeroupper was rolled back incorrectly, leaving a vector register pointing at freed register-file space that other processes reuse. Unprivileged code could read their data at about 30 KB per core per second.

## Affected

All AMD Zen 2 processors per the finder: Ryzen 3000 and 4000, Ryzen 5000 and 7020 parts with Radeon Graphics, Threadripper 3000 and EPYC "Rome"; any OS, and VMs, containers and sandboxes on the same core.

## Story

Tavis Ormandy of Google Information Security found Zenbleed in May 2023 while fuzzing CPUs. The fuzzer generated random instruction sequences and compared each run with a serialized copy of the same program, padded with fences that should not change the result. When a component of that validation pipeline produced a mismatch on 9 May, Google isolated the cause within days and reported it to AMD's product security team on 15 May. AMD confirmed it two days later.

The bug sits in how Zen 2 tracks the 256-bit YMM vector registers. Ormandy compared it to a use-after-free in silicon: on a branch misprediction, the processor undid a register-zeroing operation after already releasing the storage behind it. The leaked values are whatever other code on the same physical core recently put in vector registers, and because glibc's `strlen`, `memcpy` and `strcmp` use those registers, that includes passwords and encryption keys as they are handled.

What set Zenbleed apart from Spectre-style bugs is that, in the words of Google's advisory, it is "not a timing attack or a side channel": the full values can simply be read. It needs no system calls and no privileges, works across processes, hyperthreads and virtual machines, and Ormandy's optimised version leaked about 30 KB per core per second. Disclosure came on 24 July 2023, after AMD had posted microcode for the server parts on 19 July.

## How it worked

Modern x86 CPUs have 128-bit XMM registers, extended to 256-bit YMM registers. Code that mixes the two can suffer false dependencies on the upper bits, so compilers and libraries such as glibc end vector routines with `vzeroupper`, which zeroes the upper 128 bits of every YMM register.

Inside the processor there is no fixed place where a register lives. A **register allocation table** (RAT) maps each architectural register onto entries in a shared **physical register file**, much as a pointer maps onto heap memory. Zeroing is cheap: the RAT just sets a flag, the z-bit, for the upper half, and the entry that held the old bits can be released for reuse.

CPUs also execute speculatively, guessing which way a branch goes and rolling back if the guess was wrong. Google's advisory describes the flaw: `vzeroupper` appears to remove the dependency speculatively, then fails to undo that correctly on a branch misprediction. Clearing the z-bit is not enough once the storage has been released, which is why Ormandy calls it a use-after-free. The upper half of the YMM register is left in an undefined state, referring to a register-file entry that may since have been handed to someone else.

The physical register file is shared by every process, thread and virtualised guest on that core, and both hyperthreads share it. So the stale bits are whatever another program most recently computed there. The advisory notes that this is not inferred through timing: the values appear directly in the attacker's own register. Triggering it requires a particular optimisation, a register rename and the misprediction to coincide in a tight window, which the published write-ups describe at the level of instruction classes.

## Timeline

- 2023-05-09: A component of Google's CPU validation pipeline produces an anomalous result (Google advisory timeline).
- 2023-05-12: Google isolates and reproduces the issue.
- 2023-05-15: Google reports the findings to AMD PSIRT.
- 2023-05-17: AMD confirms it can reproduce the issue; Google shares a reliable proof of concept.
- 2023-07-15: Borislav Petkov authors the Linux "Add a Zenbleed fix" commit with the DE_CFG fallback.
- 2023-07-19: AMD posts the microcode fix (Google advisory timeline).
- 2023-07-24: Public disclosure: Ormandy's write-up, Google advisory GHSA-v6wh-rxpg-cmm8, AMD-SB-7008 and the CVE; the kernel fix is merged the same day.
- 2023-07-25: Cloudflare describes rolling AMD microcode out across its fleet and reports no evidence of exploitation.
- 2023-11: First AGESA firmware target dates for client Ryzen parts in AMD's bulletin; others are listed into April 2024.

## Impact

Any code able to run native instructions on a Zen 2 core could read fragments of what other software on that core was processing: other users' processes, other containers and other virtual machines on a shared cloud host. Google's advisory says `REP MOV` and similar instructions also use the vector registers, so their contents leak too.

Ratings differ. Google's advisory scores it 7.1 (High); NVD lists 5.5; AMD's bulletin rates it Medium, and Cloudflare explained an initial CVE score of 6.5 (Medium) by the very precise timing exploitation needs, which is hard to achieve without native code. Cloudflare noted that attack from a web browser had not been demonstrated, and no public source reports exploitation in the wild.

## Fix

Apply AMD's fix: microcode for EPYC 7002 "Rome" processors, and BIOS updates containing the AGESA firmware versions listed in AMD-SB-7008 for client parts, which AMD scheduled from late 2023 into early 2024 and delivers through OEMs. Ormandy notes that the BIOS or operating system vendor may ship the microcode update.

Where microcode cannot be applied, the workaround is the chicken bit `DE_CFG[9]`, which may cost some performance. Linux sets it automatically on affected models when the loaded microcode is older than the fixed revision. Ormandy notes that disabling simultaneous multithreading (SMT) is not sufficient.

## Detection

Ormandy wrote that they were not aware of any reliable way to detect exploitation, because no special system calls or privileges are required, and that misuse of `vzeroupper` cannot be detected statically.

Defence therefore came down to exposure management: inventory which hosts run Zen 2 parts (AMD's bulletin lists the product families), check the loaded microcode revision against the fixed one, and confirm that the firmware or kernel fallback is active where it is not. Linux prints a notice asking for a microcode update when it applies the fallback.

## Lessons

- Resource lifetimes are hard in hardware too: undoing an operation after freeing what it used is a use-after-free, whether in C or in silicon.
- Shared hardware is a trust boundary. Processes, containers and VMs on one core share a register file, so a core-level bug crosses them all.
- Differential testing finds bugs crash-based fuzzing cannot: comparing a program with a serialized copy of itself exposed an error with no crash at all.
- Keep a fallback for hardware fixes. Microcode arrives slowly through OEMs, and a configuration bit applied by the OS closes the gap.
- Expect severity scores to disagree for hardware bugs; read what an attacker needs (here, local native code) and decide for your own fleet.

## Sources

- [Tavis Ormandy: Zenbleed](https://lock.cmpxchg8b.com/zenbleed.html)
- [Google Security Research: AMD Information Leak in Zen 2 (GHSA-v6wh-rxpg-cmm8)](https://github.com/google/security-research/security/advisories/GHSA-v6wh-rxpg-cmm8)
- [AMD-SB-7008: Cross-Process Information Leak](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7008.html)
- [NVD: CVE-2023-20593](https://nvd.nist.gov/vuln/detail/CVE-2023-20593)
- [Linux commit 522b1d6: x86/cpu/amd: Add a Zenbleed fix](https://github.com/torvalds/linux/commit/522b1d69219d8f083173819fde04f994aa051a98)
- [Cloudflare: How Cloudflare is staying ahead of Zenbleed](https://blog.cloudflare.com/zenbleed-vulnerability/)
