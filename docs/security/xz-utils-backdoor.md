# XZ Utils backdoor

After two years of earning trust as a co-maintainer, "Jia Tan" hid a backdoor in the release tarballs of the xz compression library that reached OpenSSH's sshd on some Linux distributions. Andres Freund caught it because SSH logins got half a second slower.

## Affected

XZ Utils (liblzma) 5.6.0 and 5.6.1 tarballs built as deb or rpm packages on x86-64 glibc Linux; sshd was reached only where OpenSSH is patched to link libsystemd. Mostly pre-release and rolling distributions.

## Story

XZ Utils is the compression tool and library (`liblzma`) behind the `.xz` format, present on almost every Linux system. For years it was maintained by one volunteer, Lasse Collin.

From late 2021 a contributor calling themselves Jia Tan sent good patches. In 2022 a handful of accounts that, as Russ Cox's timeline notes, appear nowhere else on the internet pressed Collin on the mailing list to hand over maintenance. Collin replied that it was an unpaid hobby project and mentioned long-term mental health issues; by the end of 2022 Jia Tan had commit access, and in 2023 began making releases.

In February and March 2024 Jia Tan released 5.6.0 and 5.6.1. Their tarballs contained a modified build script that, when building a Debian or RPM package, assembled a hidden binary from "test" files in the repository and linked it into `liblzma`. Accounts then urged Debian, Ubuntu and Fedora to ship the new version.

Andres Freund, a PostgreSQL developer at Microsoft, noticed on Debian unstable that failed SSH logins were using a lot of CPU and that valgrind reported errors in liblzma. Tracing it, Freund found the backdoor and on 29 March 2024 posted to the oss-security list: "The upstream xz repository and the xz tarballs have been backdoored."

The backdoor gave whoever held a particular private key a way to run commands on affected SSH servers before any login. Red Hat assigned CVE-2024-3094 with a CVSS score of 10.0. Because it was caught weeks after release, it had reached mainly development and rolling distributions, not the stable releases most servers run. Russ Cox wrote that it appears to be the first serious known supply chain attack on widely used open source software. Who is behind Jia Tan has not been established by any government or court document, so no attribution is given here.

## How it worked

The backdoor had three parts, each hiding where reviewers were unlikely to look.

**Build time.** Projects that use GNU Autoconf ship release tarballs with generated build files that are not in Git. In the 5.6.0 and 5.6.1 tarballs, one of these, `m4/build-to-host.m4`, was modified. At the end of `configure` it decoded a script from a binary file committed to Git as a "corrupt" test input but never used by any test. Freund found that the script only modified the build when it saw x86-64 Linux, gcc with the GNU linker, and a Debian or RPM package build. It then extracted a precompiled object file from a second test file and linked it into `liblzma`.

**Link time.** OpenSSH does not use liblzma. But Debian, Fedora and others patch `sshd` to send systemd readiness notifications through `libsystemd`, which depends on liblzma, so sshd loads it. The object used glibc's indirect function (IFUNC) mechanism, which runs resolver code while the dynamic linker is still setting up the process, before relocation tables become read-only. LWN explains that the backdoor used this window, plus a linker audit hook, to redirect sshd's call to `RSA_public_decrypt`, used when checking an RSA key a client presents.

**Run time.** Per LWN's summary, the replacement function looked for a command hidden in the client's RSA certificate, checked that it was signed by the attacker's private key, and if so ran it as the user running sshd, usually root. Anything else was handed to the real function, so normal logins worked and the server looked unchanged to anyone without the key.

This is CWE-506, embedded malicious code. There was no memory bug to patch, only code that should never have been built.

## Timeline

- 2021-10-29: Jia Tan sends a first, innocuous patch to the xz-devel mailing list (Russ Cox's timeline).
- 2022-06-07: Amid a run of emails pushing for a new maintainer, "Jigar Kumar" writes that progress will not happen until there is one.
- 2022-06-29: Lasse Collin writes that Jia Tan is "practically a co-maintainer already".
- 2022-12-30: Jia Tan merges a batch of commits directly, showing they now have commit access.
- 2023-03-18: Jia Tan tags and builds their first release, 5.4.2.
- 2023-06-22: Patches adding IFUNC-based CRC function selection are merged; Cox notes this later gave the backdoor its hook.
- 2024-02-23: Jia Tan commits the binary test files that hide the backdoor code.
- 2024-02-24: XZ Utils 5.6.0 is released with a malicious build-to-host.m4 in the tarball only.
- 2024-02-26: Jia Tan commits a reworked Landlock check for the CMake build that a single stray character makes always fail (commit 328c52d; Cox's timeline dates it 28 February).
- 2024-03-05: systemd merges a change to stop linking liblzma into libsystemd, which Cox notes would have defeated the attack.
- 2024-03-09: 5.6.1 is released with updated backdoor files, presented as a fix for valgrind errors.
- 2024-03-28: Andres Freund privately reports to Debian and the distros list; Red Hat assigns CVE-2024-3094; Debian rolls back.
- 2024-03-29: Freund posts the backdoor publicly on oss-security; CISA issues an alert advising a downgrade.
- 2024-03-30: Collin commits the fix for the sabotaged Landlock check, and the project email address stops forwarding to Jia Tan.
- 2024-05-29: Clean XZ Utils releases and version 1.0 of the project's review notes are published.

## Impact

The backdoor allowed unauthenticated remote command execution, as root in the usual setup, but only for the holder of the attacker's private key. That made it a targeted capability rather than something any attacker could use. The CVE record's CISA assessment lists exploitation as none.

It was caught early. Freund wrote that 5.6.0 and 5.6.1 had not yet been widely integrated, and mostly in pre-release versions. Ars Technica, citing Tenable, lists Fedora Rawhide and Fedora 41 (Red Hat also named the Fedora 40 beta), Debian testing, unstable and experimental, openSUSE Tumbleweed and MicroOS, and Kali Linux among those that shipped it. Systems like Arch Linux, Gentoo and NixOS that do not patch sshd to link libsystemd did not get the sshd path, per Cox.

The larger cost was trust. Distributions rebuilt from older versions, Debian rebuilt its build machines, and every project with a lone tired maintainer looked different afterwards.

## Fix

There was nothing to patch, only versions to remove. CISA advised downgrading to an uncompromised version such as XZ Utils 5.4.6 and hunting for malicious activity. Debian shipped `5.6.1+really5.4.5-1`, and other distributions reverted or rebuilt.

Upstream, GitHub suspended the accounts and disabled the repository for a time. Collin removed the `xz.tukaani.org` subdomain Jia Tan had controlled, moved the project back to infrastructure only Collin controls, fixed the Landlock check, and published 5.6.2 as a cleanup release along with review notes covering Jia Tan's changes. The project chose not to rewrite Git history: the test files are inert without the build-script trigger, which was never in Git.

On the systemd side, the change merged in March 2024 stopped linking liblzma into libsystemd, and Lennart Poettering posted example code for sending readiness notifications without linking libsystemd at all.

## Detection

No scanner, signature or code review caught it. Freund noticed failed SSH logins taking about 0.8 seconds instead of 0.3, and valgrind errors in liblzma, then followed the anomaly with a CPU tracer and a debugger until it led into the injected code. Freund's report noted that the backdoor stayed quiet in some debugging setups, which made it harder for investigators to reproduce.

Another signal existed in hindsight: Red Hat distributions saw valgrind errors in liblzma's backdoor entry point from 4 March, which the 5.6.1 "fix" papered over.

For checking hosts, defenders compared installed xz versions against 5.6.0 and 5.6.1. Vegard Nossum wrote a script, attached to Freund's report, to check whether an sshd binary was likely vulnerable. Detecting a backdoored server from the network was close to impossible, LWN notes, because it behaves normally without the attacker's key.

## Lessons

- Review what you actually build. Release tarballs, generated files and binary test fixtures can differ from what is in Git.
- Reproducible builds and diffing tarballs against tags turn a hidden build-time change into a visible mismatch.
- Every library a root daemon loads is attack surface. Trim dependencies of privileged processes.
- Pressure to hand over maintenance is a warning sign. Support maintainers before someone else offers to.
- Investigate performance anomalies and tool warnings in security-critical code. They were the only signal that worked here.

## Sources

- [Andres Freund: backdoor in upstream xz/liblzma leading to ssh server compromise (oss-security)](https://www.openwall.com/lists/oss-security/2024/03/29/4)
- [CISA: Reported supply chain compromise affecting XZ Utils, CVE-2024-3094](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094)
- [CVE-2024-3094 record (CVE.org), with Red Hat CVSS and CISA assessment](https://www.cve.org/CVERecord?id=CVE-2024-3094)
- [NVD: CVE-2024-3094](https://nvd.nist.gov/vuln/detail/CVE-2024-3094)
- [Lasse Collin: XZ Utils backdoor (tukaani.org)](https://tukaani.org/xz-backdoor/)
- [xz commit f9cf4c0: CMake: Fix sabotaged Landlock sandbox check](https://github.com/tukaani-project/xz/commit/f9cf4c05edd14dedfe63833f8ccbe41b55823b00)
- [Russ Cox: Timeline of the xz open source attack](https://research.swtch.com/xz-timeline)
- [Russ Cox: The xz attack shell script](https://research.swtch.com/xz-script)
- [LWN.net: How the XZ backdoor works](https://lwn.net/Articles/967192/)
- [Ars Technica: What we know about the xz Utils backdoor that almost infected the world](https://arstechnica.com/security/2024/04/what-we-know-about-the-xz-utils-backdoor-that-almost-infected-the-world/)
