# Spectre

Spectre tricks a CPU's branch prediction into running a victim's own code down the wrong path, where it reads secrets and leaves a trace in the cache. It hit Intel, AMD and Arm chips, worked from JavaScript, and is mitigated in layers, not fixed once.

## Affected

Nearly all modern speculating CPUs: the paper verified Intel (Ivy Bridge to Kaby Lake), AMD Ryzen and Arm-based Samsung and Qualcomm chips; kernels, hypervisors, browsers and JIT sandboxes running untrusted code.

## Story

Spectre was found independently in 2017 by Jann Horn of Google Project Zero and by Paul Kocher working with Daniel Genkin, Mike Hamburg, Moritz Lipp and Yuval Yarom. Project Zero reported it, with Meltdown, to Intel, AMD and ARM on 1 June 2017, and both were made public on 3 January 2018. The name comes from the root cause, speculative execution, and, as the researchers put it, because it "will haunt us for quite some time".

Where Meltdown let a program read the kernel directly, Spectre turns other code against itself. The researchers' site puts it this way: it tricks "error-free programs, which follow best practices, into leaking their secrets", and safety checks such as bounds checks can make it worse. Two variants were disclosed: bounds check bypass (variant 1, CVE-2017-5753) and branch target injection (variant 2, CVE-2017-5715).

The paper demonstrated the attack from native code, from JavaScript reading the memory of the browser process running it, and through the Linux eBPF interpreter and JIT. Project Zero showed a guest in a KVM virtual machine reading host kernel memory. Spectre is harder to exploit than Meltdown but also harder to mitigate, because the behaviour it abuses is the speculation every fast CPU depends on. The response became a long programme of compiler changes, kernel hardening, microcode controls and browser redesign.

## How it worked

When a CPU reaches a conditional branch whose condition is not yet known, for example because a value is still coming from memory, it predicts the outcome and runs ahead **speculatively**. If the guess was wrong, it discards the results. The prediction is learned from past behaviour, and that history can be trained.

**Variant 1, bounds check bypass.** The paper's example is `if (x < array1_size) y = array2[array1[x] * 4096];`. If the code is first called many times with valid `x`, the predictor learns that the check passes. Called once with an out-of-bounds `x` while `array1_size` is not cached, the CPU guesses the check passes and speculatively reads `array1[x]`, which is some secret byte beyond the array. It then loads a line of `array2` chosen by that byte. When the check resolves, the results are thrown away, but the line stays in the cache, and timing reveals which one it was.

**Variant 2, branch target injection.** Indirect branches, such as virtual calls and jump tables, are predicted from a branch target buffer. An attacker who can influence that buffer can make the victim speculatively jump to a fragment of the victim's own code that leaks data, without ever changing its control flow for real.

In both cases the program is architecturally correct. The leak is a footprint left by work the CPU was never supposed to do, read back through a cache side channel. That is why NVD classifies both as CWE-203, observable discrepancy.

## Timeline

- 2017-06-01: Google Project Zero reports variants 1, 2 and 3 to Intel, AMD and ARM.
- 2018-01-03: Spectre and Meltdown are disclosed: papers, spectreattack.com and Project Zero's write-up.
- 2018-01-03: Mozilla announces that Firefox will reduce performance.now() resolution to 20 microseconds and disable SharedArrayBuffer by default; the changes ship in Firefox 57.0.4 the next day.
- 2018-01-04: NVD publishes CVE-2017-5753 and CVE-2017-5715.
- 2018-01-05: LWN: Spectre defences are still outside mainline Linux; retpoline patches by David Woodhouse and IBRS patches are under review.
- 2018-07-11: Google reports Site Isolation enabled in Chrome 67 for 99% of desktop users as a Spectre defence, and plans to re-enable precise timers.

## Impact

The paper verified Spectre on Intel Ivy Bridge, Haswell, Broadwell, Skylake and Kaby Lake processors, on AMD Ryzen, and on Arm-based Samsung and Qualcomm processors in phones. Project Zero's variant 1 proof of concept read kernel memory from user space at about 2000 bytes per second on a Haswell Xeon, and its variant 2 proof of concept let a KVM guest read host kernel memory at about 1500 bytes per second.

Because JavaScript could do it, every browser had to treat a web page as able to read anything in its own process. Because variant 2 crosses into the kernel and hypervisor, every cloud host had to apply microcode and kernel changes. No in-the-wild abuse was known at disclosure; the researchers' answer was "We don't know." The lasting cost is engineering effort and performance spread across compilers, kernels, hypervisors and browsers.

## Fix

Spectre has no single patch. The main lines of defence:

- **Variant 1**: find code where untrusted input controls a bounds-checked load and stop speculation there, with index masking such as Linux `array_index_nospec()` or a speculation barrier such as `lfence`.
- **Variant 2**: **retpoline**, from Google's Paul Turner, replaces indirect jumps and calls with a return-based sequence so speculation bounces harmlessly; LWN reported an estimated cost of 0 to 1.5%. Compilers generate it. Microcode added controls that kernels use alongside it: IBRS before calls into firmware, IBPB to clear the branch target buffer on context switches, and STIBP to isolate sibling hyperthreads, per the Linux admin guide.
- **Browsers**: Firefox 57.0.4 coarsened `performance.now()` and disabled `SharedArrayBuffer`; Chrome 67 enabled Site Isolation, putting each site in its own process, at a cost of about 10 to 13% more memory.

Keep CPU microcode, kernels, hypervisors, compilers and browsers current, since each holds part of the fix.

## Detection

Like Meltdown, Spectre leaves nothing in traditional log files, and the researchers judged antivirus detection unlikely except for known binaries. Finding vulnerable code is hard too: the Linux admin guide warns that despite its name, variant 1 "is not only about user-controlled array bounds checks. It can affect any conditional checks."

For exposure, Linux reports the state of each variant in `/sys/devices/system/cpu/vulnerabilities/spectre_v1` and `spectre_v2`, showing whether the CPU is affected and which mitigations are active, such as retpoline or hardware IBRS, plus IBPB and STIBP enabled by microcode. Browser and cloud teams tracked microcode revisions and kernel builds across their fleets rather than looking for attacks.

## Lessons

- Secrets and untrusted code should not share an address space. Site Isolation in Chrome is the clearest example of moving the boundary to a process.
- A bounds check stops architectural access, not speculative access. Where untrusted input indexes memory near secrets, clamp the index as well.
- Precise timers are an attack tool; giving untrusted code fewer of them buys time, but it is not a fix on its own.
- Mitigations can live in the compiler. Retpoline protected whole programs by changing how indirect calls are emitted.
- Plan for a class, not a bug. Spectre kept producing new variants, and each one needed its own mitigation and sysfs entry.

## Sources

- [Spectre and Meltdown (spectreattack.com)](https://spectreattack.com/)
- [Kocher et al., Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf)
- [Google Project Zero (Jann Horn): Reading privileged memory with a side-channel](https://googleprojectzero.blogspot.com/2018/01/reading-privileged-memory-with-side.html)
- [NVD: CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)
- [NVD: CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)
- [Linux kernel documentation: Speculation (array_index_nospec)](https://docs.kernel.org/staging/speculation.html)
- [Linux admin guide: Spectre side channels](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)
- [Google (Paul Turner): Retpoline, a software construct for preventing branch-target-injection](https://support.google.com/faqs/answer/7625886)
- [LWN: Addressing Meltdown and Spectre in the kernel](https://lwn.net/Articles/743265/)
- [Mozilla: Mitigations landing for new class of timing attack](https://blog.mozilla.org/security/2018/01/03/mitigations-landing-new-class-timing-attack/)
- [Google Security Blog: Mitigating Spectre with Site Isolation in Chrome](https://security.googleblog.com/2018/07/mitigating-spectre-with-site-isolation.html)
- [Raspberry Pi (Eben Upton): Why Raspberry Pi isn't vulnerable to Spectre or Meltdown](https://www.raspberrypi.com/news/why-raspberry-pi-isnt-vulnerable-to-spectre-or-meltdown/)
