# PwnKit: pkexec trusted argc and gave root on most Linux distributions (2022)

polkit's setuid-root pkexec assumed it always had at least one argument. Started with an empty argument list, it read and wrote one slot past argv, into the environment, letting any local user become root. The bug was 12 years old.

## Affected

pkexec in polkit since its first version in May 2009 until the January 2022 fix, installed by default on major Linux distributions; Qualys exploited Ubuntu, Debian, Fedora and CentOS.

## Story

polkit (formerly PolicyKit) is the Linux component that decides whether an unprivileged process may ask a privileged one to do something. It ships `pkexec`, a sudo-like tool that is **setuid root**: whoever runs it, it starts with root privileges and then decides, by policy, whether to run the requested command.

Researchers at Qualys found that `pkexec` mishandled one odd but legal situation, a program started with no arguments at all. They sent their advisory to Red Hat on 18 November, to the distributions' private list on 11 January 2022, and published on 25 January 2022 as CVE-2021-4034, nicknamed PwnKit. Qualys called it "an attacker's dream come true": installed by default, vulnerable since `pkexec` was created in May 2009, exploitable by any local user "instantly, reliably, in an architecture-independent way", and even when the polkit daemon is not running.

Qualys held back its exploit but warned that the bug was trivially exploitable and that other researchers might publish exploits soon after the patches. The underlying problem was not new: LWN notes that Ryan Mallon wrote about the argc == 0 behaviour of setuid programs, pkexec among them, in 2013 and evidently sent a polkit patch that was never applied. CISA added CVE-2021-4034 to its Known Exploited Vulnerabilities catalog on 27 June 2022 and lists it as known to be used in ransomware campaigns.

## How it worked

When a program starts, the kernel lays out its argument pointers (`argv`) and environment pointers (`envp`) **next to each other** on the new stack: `argv[0]` to `argv[argc-1]`, a NULL terminator, then `envp[0]` onward. By convention `argv[0]` is the program name, so `argc` is at least 1, but nothing forces a caller of `execve()` to follow that convention. An empty argument list gives `argc` of 0.

Qualys's advisory walks through what `pkexec`'s `main()` then does. Its argument loop starts at `n = 1` and never runs, so `n` stays 1. It then reads the program to run from `argv[n]`, which is `argv[1]`, one slot past the end of a zero-length list. Because of the layout, that slot is `envp[0]`, the first environment string. That is an **out-of-bounds read**. If the string is not an absolute path, `pkexec` searches `PATH` for it and **writes the resolved path back to `argv[n]`**: an out-of-bounds write into `envp[0]`.

Why that matters: before a setuid program's `main()` runs, the dynamic loader `ld.so` strips "unsecure" environment variables, ones that could make a root process load code chosen by the user. The out-of-bounds write lets a caller put such a variable back after that cleaning. Qualys's advisory shows that this leads to code running as root. Red Hat summarises the root cause as pkexec not validating the argument count and so treating environment content as the command to run.

The bug class is the lesson: trusting an invariant (`argc >= 1`) that the caller, not the program, controls, inside a program that runs with more privilege than its caller.

## Timeline

- 2009-05: pkexec is added to polkit (commit c8c3d83, "Add a pkexec(1) command"); Qualys says it has been vulnerable since.
- 2013: Ryan Mallon writes publicly about setuid programs started with argc == 0, including pkexec, and evidently sends a polkit patch that is never applied (per LWN).
- 2021-11-18: Qualys sends its advisory to Red Hat's security team.
- 2022-01-11: Advisory and patch go to the distros@openwall private list.
- 2022-01-25: Coordinated release: Qualys advisory, polkit fix commit a2bf5c9c and distribution updates such as Red Hat RHSB-2022-001 and Ubuntu USN-5252-1.
- 2022-06-27: CISA adds CVE-2021-4034 to the Known Exploited Vulnerabilities catalog, noting known ransomware use.

## Impact

Any local user, or any attacker who already had a foothold such as a compromised web application or stolen password, could become root on a default install of most major Linux distributions. Red Hat rated it Important and listed RHEL 6, 7 and 8 and products built on them, including container images that ship polkit. Qualys stressed that any unprivileged local user could exploit it to obtain full root privileges.

It was not remotely exploitable on its own: Red Hat notes the attacker must have login access. That is the typical profile of a local privilege escalation, which turns a small compromise into a full one.

## Fix

Update polkit. The upstream fix is commit `a2bf5c9c`, which makes `pkexec` and `pkcheck` exit when `argc` is less than 1; distributions shipped it in their polkit packages on 25 January 2022 (for example Red Hat RHSB-2022-001, Ubuntu USN-5252-1).

Where a patch was not yet available, Qualys gave a temporary mitigation: remove the setuid bit from `pkexec` (`chmod 0755 /usr/bin/pkexec`), so it no longer runs as root for unprivileged users. That breaks legitimate `pkexec` use, so it is a stopgap. Red Hat also published a SystemTap-based mitigation for systems that could not update, noting it does not work with Secure Boot enabled.

## Detection

Exposure is easy to measure: list hosts and container images whose polkit package predates the January 2022 fix, and look for setuid `pkexec` binaries.

Qualys's advisory notes that its technique leaves log entries: "The value for the SHELL variable was not found the /etc/shells file", or a message that an environment variable contains suspicious content. Qualys cautioned that the bug can also be exploited without leaving traces, so absence of these messages proves nothing. Process telemetry is a stronger signal: `pkexec` started with an empty argument list is never legitimate.

## Lessons

- Never trust an invariant the caller controls. argc >= 1 is a convention, not a guarantee.
- Setuid programs run attacker-controlled input with root privileges. Keep them few, small and paranoid.
- An out-of-bounds index into argv can reach envp, because the kernel lays them out next to each other.
- Security cleaning that runs before main() can be undone by a bug inside main(). Validate after every write to sensitive state.
- Old reports matter: the argc == 0 problem was written up, with a patch, in 2013 and left unfixed. Fix memory-safety bugs whether or not an exploit is known.

## Sources

- [Qualys Security Advisory: PwnKit, local privilege escalation in polkit's pkexec](https://www.qualys.com/2022/01/25/cve-2021-4034/pwnkit.txt)
- [polkit fix commit a2bf5c9c: pkexec local privilege escalation (CVE-2021-4034)](https://gitlab.freedesktop.org/polkit/polkit/-/commit/a2bf5c9c83b6ae46cbd5c779d3055bff81ded683)
- [NVD: CVE-2021-4034](https://nvd.nist.gov/vuln/detail/CVE-2021-4034)
- [Red Hat RHSB-2022-001: Polkit Privilege Escalation (CVE-2021-4034)](https://access.redhat.com/security/vulnerabilities/RHSB-2022-001)
- [Ubuntu USN-5252-1: PolicyKit vulnerability](https://ubuntu.com/security/notices/USN-5252-1)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [LWN: Handling argc==0 in the kernel (28 January 2022)](https://lwn.net/Articles/882799/)
