# Dirty Pipe: an uninitialised pipe flag that wrote into read-only files (2022)

A missing two-line initialisation in the Linux kernel let any local user overwrite the cached contents of files they could only read, including setuid binaries. It was found by chasing corrupted log files, not by hunting for bugs.

## Affected

Linux kernel 5.8 and later until the fixed stable releases 5.16.11, 5.15.25 and 5.10.102, and Android builds on affected kernels (for example the Pixel 6 at the time).

## Story

In April 2021 Max Kellermann, a developer at the web host CM4all (part of IONOS), got a support ticket: a customer's downloaded access logs could not be decompressed. Over the following months more files turned up with the same corruption, always the same eight bytes at the end. Kellermann eventually recognised them as the start of a ZIP header written by a different service, one that only ever *read* those log files and had no permission to write them.

Two tiny test programs reproduced the effect, and `git bisect` across the kernel history pointed at commit `f6dd975583bd`, a 2020 refactoring of pipe buffers. Kellermann reported the bug, a fix and a proof of concept to the Linux kernel security team on 20 February 2022, reproduced it on a Google Pixel 6 and told the Android security team the next day. The fix shipped in stable kernels 5.16.11, 5.15.25 and 5.10.102 on 23 February, and Kellermann published the full story on 7 March, naming the bug Dirty Pipe after the 2016 Dirty COW bug it resembles but which, in Kellermann's words, is "easier to exploit".

LWN called it "a disconcerting kernel vulnerability", and Datadog Security Labs described it as trivial to exploit. CISA added CVE-2022-0847 to its Known Exploited Vulnerabilities catalog on 25 April 2022.

## How it worked

Three kernel ideas meet here. The **page cache** keeps file contents in memory pages so that reads do not hit the disk. A **pipe** is a ring of `struct pipe_buffer` entries, each pointing at a page. And `splice()` moves data into a pipe *without copying* (zero-copy): when you splice from a file, the pipe buffer points straight at the file's page in the page cache.

For ordinary (anonymous) pipe buffers, a small write may be appended to the last page if it has room. Since Linux 5.8 that permission is a per-buffer flag, `PIPE_BUF_FLAG_CAN_MERGE`. A buffer that points into the page cache must never get that flag, because the page belongs to the file, not to the pipe.

The bug, as Kellermann's write-up and the fix commit describe it, is an **uninitialised field**. Two functions in `lib/iov_iter.c` that create new pipe buffers, `copy_page_to_iter_pipe()` and `push_pipe()`, set the page, offset and length but never set `flags`. Ring slots are reused, so a new page-cache buffer could inherit a stale `CAN_MERGE` flag left over from an earlier anonymous buffer in the same slot. A later `write()` to the pipe then appended into the file's cached page.

The missing initialisation dates from Linux 4.9 (2016) and was harmless while the flags were "boring". It became dangerous in 5.8, when the merge check moved into those flags. The consequences follow from the page cache: no permission check is involved, so it works on files opened read-only, immutable files and read-only mounts. The change is not marked dirty, so it is not written back to disk and disappears on reboot or cache eviction, but every process that reads the file meanwhile sees the altered bytes. Kellermann lists the limits: the attacker needs read access, cannot cross a page boundary and cannot grow the file.

## Timeline

- 2016: Commit 241699cd72a8 (Linux 4.9) adds pipe-backed iov_iter functions that create pipe buffers without initialising flags. Harmless at the time.
- 2020-05-20: Commit f6dd975583bd turns the merge check into the per-buffer flag PIPE_BUF_FLAG_CAN_MERGE, making the missing initialisation dangerous.
- 2020-08-02: Linux 5.8, the first release with the vulnerability, is released.
- 2021-04-29: CM4all receives the first support ticket about corrupt log files.
- 2022-02-19: Kellermann identifies the corruption as a Linux kernel bug that is an exploitable vulnerability.
- 2022-02-20: Bug report, exploit and patch go to the Linux kernel security team.
- 2022-02-21: Bug reproduced on a Google Pixel 6 and reported to Android; the patch goes to LKML without vulnerability details.
- 2022-02-23: Stable kernels 5.16.11, 5.15.25 and 5.10.102 ship the fix.
- 2022-03-07: Public disclosure on oss-security and the Dirty Pipe write-up.
- 2022-04-25: CISA adds CVE-2022-0847 to the Known Exploited Vulnerabilities catalog.

## Impact

Any local user, including a low-privilege service account, could change the in-memory contents of any file they could read. Kellermann notes this leads to privilege escalation "because unprivileged processes can inject code into root processes". Datadog Security Labs called it trivial to exploit, and there was no configuration workaround: the fix is a patched kernel.

Containers did not contain it: Datadog Security Labs reported overwriting the `runc` binary on the host from inside an unprivileged container. Android was exposed too: Kellermann reproduced the bug on a Google Pixel 6, and Datadog noted that some Android versions were affected and that patches there would be slow to arrive.

## Fix

Update the kernel. The fix is commit `9d2231c5d74e` ("lib/iov_iter: initialize flags in new pipe_buffer"), shipped in Linux 5.16.11, 5.15.25 and 5.10.102 and in distribution kernels, and merged into the Android kernel on 24 February 2022. Datadog's guidance: a kernel at 5.8 or later but older than those releases on its branch is likely vulnerable; check your distribution's advisory for the exact package.

There was no configuration workaround, because pipes and `splice()` are core kernel features. Because the change lives only in the page cache, rebooting after patching also drops any altered pages that had not been written back. Kernel patches need a reboot or live patching, which is why Datadog expected many systems, especially Android devices, to stay vulnerable for a long time.

## Detection

Exposure first: inventory kernel versions across servers, container hosts and devices, and compare them with the fixed releases on each branch. Container hosts matter most, since the bug crosses the container boundary.

At runtime, exploitation involves a `splice()` from a file the process cannot write, followed by a write into the same pipe. Datadog added `splice` to the system calls its eBPF agent monitors and wrote rules that flag a splice from a file that is not world-writable where the pipe buffer carries `PIPE_BUF_FLAG_CAN_MERGE`, with narrower rules for overwritten executable files and for files in critical system paths.

File-integrity checks that hash files on disk can miss it, because the disk copy is unchanged; Kellermann notes the change can leave no trace on disk. Checks that read files through the page cache, or unexpected changes in the behaviour of setuid programs, are better signals.

## Lessons

- Initialise every field of a struct you hand out, especially when the memory is reused. A stale value is an input nobody validated.
- A refactor can turn a harmless old bug into a critical one. Dirty Pipe's missing initialisation sat quietly from 2016 to 2020.
- Zero-copy paths share memory between owners. Anywhere a buffer can point at someone else's page, write permission must be enforced on that buffer.
- Strange, reproducible data corruption deserves a root cause. This one was a security bug hiding in a support queue for ten months.
- Containers share the host kernel, so a local kernel bug is a container escape. Patch container hosts first.
- Integrity checks that read the disk can miss attacks that live only in the page cache.

## Sources

- [Max Kellermann (CM4all/IONOS): The Dirty Pipe Vulnerability](https://dirtypipe.cm4all.com/)
- [oss-security: CVE-2022-0847, Linux kernel: overwriting read-only files](https://www.openwall.com/lists/oss-security/2022/03/07/1)
- [Fix commit 9d2231c5d74e: lib/iov_iter: initialize flags in new pipe_buffer](https://github.com/torvalds/linux/commit/9d2231c5d74e13b2a0546fee6737ee4446017903)
- [NVD: CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [LWN: The dirty pipe vulnerability](https://lwn.net/Articles/887056/)
- [Datadog Security Labs: The Dirty Pipe vulnerability, overview, detection and remediation](https://www.datadoghq.com/blog/dirty-pipe-vulnerability-overview-and-remediation/)
