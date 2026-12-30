# Dirty COW: a copy-on-write race in the Linux kernel (2016)

A race condition in the Linux kernel's copy-on-write handling let any local user write to files they could only read, and so become root. It sat in the kernel for about nine years and was found because someone was already exploiting it.

## Affected

Linux kernels from 2.6.22 up to the fixed releases 3.2.83, 3.4.113, 3.10.104, 3.12.66, 3.16.38, 3.18.44, 4.1.35, 4.4.26, 4.7.9 and 4.8.3 (NVD), and the distributions built on them.

## Story

In October 2016 Linux developer Phil Oester found that an exploit had been uploaded to one of their web servers. For years Oester had been recording all inbound traffic to their servers for forensic analysis, and from those captures they extracted an uploaded binary, worked out what it did and reported it to the kernel maintainers. It was a working local privilege escalation exploit.

Linus Torvalds committed the fix on 13 October 2016. The commit message calls it "an ancient bug" that Torvalds had tried to fix "(badly)" eleven years earlier, a fix later undone because of problems on the s390 architecture. It also notes that what had been a purely theoretical race had become easier to trigger as the memory manager became more scalable. The fix went into stable kernel updates, and the CVE became public as CVE-2016-5195, nicknamed Dirty COW, with a satirical website and logo.

Ars Technica reported that the bug had been present for about nine years in virtually all versions of Linux. Researcher Dan Rosenberg told Ars it was "probably the most serious Linux local privilege escalation ever", because the nature of the bug lent itself to extremely reliable exploitation.

The fix also started an argument. LWN's Jonathan Corbet pointed out that neither the merge commit nor the stable updates said a vulnerability was being fixed, so users had to learn from others that they needed to update urgently. In 2022 CISA added the CVE to its Known Exploited Vulnerabilities catalog.

## How it worked

**Copy-on-write (COW)** lets processes share memory until one of them writes. When a program maps a file *privately*, its writes must never reach the file: the first write makes the kernel copy the page, and the process writes to its own copy. If the file is read-only for that user, the private copy is the only thing they can change.

The kernel also has back doors into a process's memory, such as `/proc/self/mem` and `ptrace`. They use an internal routine, `get_user_pages`, which looks up a page and, if needed, triggers the same fault handling a normal access would. A write through these paths carries the flags `FOLL_WRITE` (I want to write) and `FOLL_FORCE` (even to a read-only mapping, as debuggers do).

The bug, as the fix commit and Chao-tic's walk-through explain, was in a retry loop. On a forced write to a read-only private mapping, the fault handler made the COW copy. On the retry the page still was not writable, so to avoid looping forever the code simply **cleared `FOLL_WRITE`** and retried as if it were a read, trusting that the copy was still there. If another thread called `madvise(MADV_DONTNEED)` in that window, the kernel threw the private copy away. The read-style retry then found no page and mapped the **original file page** from the page cache, and the write went there.

That is a **race condition** (CWE-362): correctness depended on the timing of two threads. The result, in Red Hat's words quoted on the disclosure site, is that an unprivileged local user can "gain write access to otherwise read-only memory mappings". LWN notes that writing to files that should not be writable opens many ways to escalate privileges.

## Timeline

- 2007: The bug enters the kernel. The year is inferred from Ars Technica's report that it had been present for nine years; NVD lists 2.6.22 as the first affected release.
- 2016-10: Phil Oester extracts an in-the-wild exploit from captured HTTP traffic to their web server and reports it to the kernel maintainers.
- 2016-10-13: Linus Torvalds commits the fix to mm/gup.c, noting a first attempt eleven years earlier had been undone.
- 2016-10-20: Ars Technica reports the nine-year-old bug as under active exploit; Red Hat rates it Important.
- 2016-10-21: LWN criticises the kernel community for fixing the bug without saying it was a security vulnerability.
- 2016-11-10: NVD publishes CVE-2016-5195: kernels before 4.8.3 let local users gain privileges through incorrect COW handling.
- 2022-03-03: CISA adds CVE-2016-5195 to its Known Exploited Vulnerabilities catalog.

## Impact

Dirty COW was a local bug: an attacker needed to run code on the machine first. That limit mattered less than it sounds. Ars Technica described how such bugs are used on shared hosting with shell access, where one customer can attack others, or chained with a web application flaw that gives code execution as an unprivileged user. Oester said the exploit they caught had been uploaded to a web-facing server, and that anyone running Linux on a web-facing server was vulnerable.

Three things made it worse than most privilege escalations. The code was in essentially every Linux kernel for about nine years. Exploitation was reliable rather than a gamble. And LWN noted that the known exploit bypassed almost every hardening technique; strong sandboxing might slow it down, but the only real protection was a fixed kernel.

The disclosure site adds that exploitation left nothing abnormal in the logs.

## Fix

**Upgrade the kernel.** The fix is upstream commit `19be0eaffa3a`, and NVD lists the first fixed versions in each stable series: 3.2.83, 3.4.113, 3.10.104, 3.12.66, 3.16.38, 3.18.44, 4.1.35, 4.4.26, 4.7.9 and 4.8.3. Distribution kernels carry their own backports; follow the vendor advisory for the exact package.

The commit message adds a portability note: the fix relies on the page table dirty bit, which s390 gained in Linux 3.9, so older kernels have to look at the page state itself. That is why backports differ.

LWN was clear that hardening is not a substitute here. Filtering system calls with something like `seccomp()` might slow the exploit down, but counting on it is not wise. Boot every host into the patched kernel and check that it actually runs it.

## Detection

Detection was hard by design. The disclosure site states that exploitation leaves no trace of anything abnormal in the logs, and suggests that antivirus can at best spot a modified binary, for example by comparing its size against the original.

What did work was the approach that found it: Oester kept full captures of inbound traffic to their web servers and could pull the uploaded binary out after the fact. Recording what reaches internet-facing servers turns an invisible exploit into evidence.

In practice, detection meant **exposure management**: inventory kernel versions across servers, container hosts and appliances, and flag every host below the fixed version for its series. File integrity monitoring on setuid binaries and other root-owned files gives a chance to catch the result of an exploit even when the exploit itself is silent.

## Lessons

- A fix that is "theoretically" racy is still a bug. Hardware and scaling changes turn theoretical races into practical ones.
- When you trust an earlier check after dropping a lock or retrying, re-validate it. Here the code trusted that a COW copy still existed.
- Local privilege escalation matters for any server that runs untrusted code or has a web-facing foothold.
- Say when a commit fixes a security bug. Silent fixes leave users unaware that an update is urgent.
- Keep forensic data for internet-facing systems. Packet captures turned an in-the-wild exploit into a fix.

## Sources

- [Linux kernel commit 19be0eaffa3a: mm: remove gup_flags FOLL_WRITE games](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=19be0eaffa3ac7d8eb6784ad9bdbc7d67ed8e619)
- [The same commit on the GitHub mirror (diff)](https://github.com/torvalds/linux/commit/19be0eaffa3ac7d8eb6784ad9bdbc7d67ed8e619)
- [NVD: CVE-2016-5195](https://nvd.nist.gov/vuln/detail/CVE-2016-5195)
- [Dirty COW disclosure site and FAQ](https://dirtycow.ninja/)
- [LWN (Jonathan Corbet): Dirty COW and clean commit messages](https://lwn.net/Articles/704231/)
- [Chao-tic: Dirty COW and why lying is bad even if you are the Linux kernel](https://chao-tic.github.io/blog/2017/05/24/dirty-cow)
- [Ars Technica: Most serious Linux privilege-escalation bug ever is under active exploit](https://arstechnica.com/information-technology/2016/10/most-serious-linux-privilege-escalation-bug-ever-is-under-active-exploit/)
