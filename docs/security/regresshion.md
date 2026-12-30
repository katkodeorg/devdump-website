# regreSSHion: an 18-year-old sshd signal race comes back (2024)

A 2020 logging refactor in OpenSSH accidentally undid the fix for a 2006 bug: when a login timed out, sshd's signal handler called syslog(), which is unsafe there. On glibc Linux that race could give an unauthenticated remote attacker root.

## Affected

Portable OpenSSH sshd from 8.5p1 to 9.7p1 inclusive on glibc-based Linux (also versions before 4.4p1 lacking the 2006 fixes). OpenBSD was not vulnerable. Fixed in OpenSSH 9.8p1.

## Story

OpenSSH's server, `sshd`, gives a connecting client `LoginGraceTime` seconds (120 by default) to authenticate. When the time runs out, a timer signal, `SIGALRM`, interrupts whatever `sshd` is doing and runs a signal handler that logs the timeout and exits.

In 2006 Mark Dowd reported that this handler did unsafe work, CVE-2006-5051, and OpenSSH 4.4 fixed it: inside the signal handler, the logging function was compiled down to a bare `_exit(1)`. In October 2020, commit `752250c` ("revised log infrastructure for OpenSSH"), released in OpenSSH 8.5p1, accidentally removed the `#ifdef DO_LOG_SAFE_IN_SIGHAND` that made that happen. The old bug was back.

Researchers at Qualys found it, named it regreSSHion, and showed it was exploitable on 32-bit glibc Linux, something they said had never been done for the 2006 bug. They contacted OpenSSH on 19 May 2024. OpenSSH fixed it on 6 June, and the advisory, OpenSSH 9.8 and distribution updates came out together on 1 July 2024. Qualys's advisory opens by calling OpenSSH "one of the most secure software in the world" and this "one slip-up in an otherwise near-flawless implementation".

## How it worked

A **signal handler** runs asynchronously: the kernel can interrupt a program between any two instructions to run it. So a handler may only call **async-signal-safe** functions, ones that do not depend on state the interrupted code might be halfway through changing. `malloc()` and `free()` are the classic unsafe ones: if a signal lands while the heap allocator is updating its internal lists, and the handler calls `malloc()` again, the allocator works on half-updated data.

In affected versions, sshd's `SIGALRM` handler calls `sigdie()`, which calls `sshlogv()`, which ends in `syslog()`. Qualys's advisory explains that on glibc, `syslog()` itself can call `malloc()` and `free()`. So if the grace timer fires while sshd is in the middle of a heap operation, here while parsing data from the unauthenticated client, the handler's `syslog()` runs on an inconsistent heap. That is a **race condition** (CWE-362) in a **signal handler** (CWE-364), and it happens in sshd's privileged, unsandboxed code, so winning it can mean code running as root.

Winning is hard, and both Qualys and OpenSSH say so. The window is tiny, so the attacker has to open connection after connection and let each one time out. Qualys reported about 10,000 tries on average for the race and, on 32-bit Debian 12 with ASLR (address space layout randomisation, which moves code to random addresses), about 6 to 8 hours of connections to get a root shell. OpenSSH's release notes say exploitation on 64-bit systems "is believed to be possible but has not been demonstrated at this time". Qualys also notes that OpenBSD is not affected because its handler uses `syslog_r()`, a signal-safer variant.

## Timeline

- 2001: Michal Zalewski publishes "Delivering Signals for Fun and Profit", the paper Qualys drew on.
- 2006: Mark Dowd reports CVE-2006-5051, a signal handler race in sshd; OpenSSH 4.4p1 makes the handler's logging a safe _exit(1).
- 2020-10: Commit 752250c, "revised log infrastructure for OpenSSH", accidentally drops the guard; released in OpenSSH 8.5p1.
- 2024-05-19: Qualys contacts the OpenSSH developers.
- 2024-06-06: OpenSSH commits the fix (81c1099), moving the unsafe code out of the SIGALRM handler.
- 2024-06-20: Qualys notifies the distros@openwall list.
- 2024-07-01: Coordinated release: Qualys advisory, OpenSSH 9.8 and distribution updates, for example Ubuntu and Red Hat.

## Impact

The prize was large: unauthenticated remote code execution as root on an Internet-facing service that almost every Linux server runs. Qualys's advisory calls it "an unauthenticated remote code execution as root".

The practical bar was high. Red Hat rated it Important, citing the unpredictable race and ASLR and NX as the main factors against a higher rating, and noted attackers must retry thousands of times, which "generates significant noise". OpenSSH's release notes add that exploitation on 64-bit systems was "believed to be possible but has not been demonstrated at this time". Only recent releases were affected: Ubuntu says 22.04 LTS, 23.10 and 24.04 LTS, and Red Hat says only RHEL 9 among RHEL versions, since RHEL 6 to 8 ship older OpenSSH.

## Fix

Upgrade to OpenSSH 9.8p1 or a distribution package with the backported fix. Upstream, commit `81c1099` makes the `SIGALRM` handler simply `_exit()`, and the listener deals with the timeout synchronously. Qualys gives a smaller backport for distributions: remove the logging from `sshsigdie()` so it only calls `_exit(1)`.

If sshd cannot be updated, Qualys, Canonical and Red Hat give the same workaround: set `LoginGraceTime 0` in `sshd_config`. The vulnerable code only runs when that timer fires, so disabling it removes the race, at the cost of letting unauthenticated clients hold connections until `MaxStartups` is exhausted, a denial-of-service risk. Red Hat notes the setting is not removed automatically when you later install the fixed package.

OpenSSH 9.8 also added `PerSourcePenalties`, on by default, which refuses connections from addresses that repeatedly fail to authenticate or crash sshd.

## Detection

Find exposure first: sshd versions 8.5p1 to 9.7p1 on glibc Linux, especially those reachable from the Internet, and check whether your distribution's package carries the fix.

Attacks are noisy by nature. Each attempt is a connection that never authenticates and is killed by the grace timer, and sshd logs "Timeout before authentication" for it. Red Hat points out that the thousands of retries generate significant noise, "providing defenders with an opportunity to detect and disrupt potential attacks": watch for floods of these timeouts and for sshd running at its `MaxStartups` connection limit. Red Hat suggests pairing the LoginGraceTime workaround with a tool such as fail2ban and a firewall to watch the logs and manage connections. Connection-rate limiting and `PerSourcePenalties` turn that signal into a defence.

## Lessons

- Signal handlers may only call async-signal-safe functions. Logging, malloc and free are not; set a flag or _exit() instead.
- A security fix is an invariant. Protect it with a regression test or a code comment, or a future refactor will remove it.
- Platform details decide exploitability: glibc's syslog() allocates, OpenBSD's syslog_r() does not.
- Keep privileged pre-authentication code tiny. This race ran in sshd's unsandboxed, root part.
- ASLR and connection limits turned a remote root bug into an hours-long noisy attack. Mitigations buy time, not immunity.

## Sources

- [Qualys Security Advisory: regreSSHion, RCE in OpenSSH's server on glibc-based Linux](https://www.qualys.com/2024/07/01/cve-2024-6387/regresshion.txt)
- [OpenSSH 9.8 release notes](https://www.openssh.com/txt/release-9.8)
- [OpenSSH fix commit 81c1099](https://github.com/openssh/openssh-portable/commit/81c1099d22b81ebfd20a334ce986c4f753b0db29)
- [NVD: CVE-2024-6387](https://nvd.nist.gov/vuln/detail/CVE-2024-6387)
- [Red Hat: CVE-2024-6387](https://access.redhat.com/security/cve/cve-2024-6387)
- [Canonical: What you need to know about regreSSHion](https://canonical.com/blog/ubuntu-regresshion-security-fix)
