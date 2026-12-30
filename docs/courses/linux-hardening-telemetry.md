# Linux fleet hardening and telemetry: CIS, auditd and eBPF

Harden and watch thousands of Linux hosts: CIS baselines as code with OpenSCAP, systemd and kernel lockdown, audit rules, eBPF sensors (Falco, Tetragon), fleet patching, immutable images.

Security · Core · 19 lessons · about 245 minutes · https://devdump.katkode.com/courses/linux-hardening-telemetry

Why it matters: Linux internals and hardening in 32% of postings; RHCSA/LFCS-style hardening, CIS. Draft scope duplicated os-security-isolation lessons 3-9.

Prerequisites: [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md), [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md)

## What you will learn

- Scan a host against a CIS profile with OpenSCAP, tailor it, and manage waivers that expire
- Measure and gate systemd unit sandboxing with systemd-analyze security
- Choose a kernel lockdown mode and verify sysctl values against a fleet baseline
- Write keyed audit rules, read audit records with auid, and detect lost events
- Explain how eBPF, Falco and Tetragon observe and enforce, and where syscall sensors go blind
- Run a fleet response to an SSH vulnerability from package inventory to verified fix
- Map Ebury and cryptojacking intrusions to the controls and signals that stop or reveal them

## Lesson 1: One host is a checklist, a fleet is a control loop

In Linux for security you finished with a hardening checklist for one server: patch, expose less, SSH keys only, least privilege, logs that survive, baselines. On one machine you can log in and tick each item. Now picture 2,000 servers. Three things break.

1. You cannot log in to each one, so every setting must be applied by a program.
2. Hosts change after you harden them. **Configuration drift** is the gap that grows between how a host was set up and how it is now: an engineer edits a file during an outage, a package update ships a new default, a debug setting is never reverted.
3. You cannot watch 2,000 shells, so each host must report what happens on it to a central place.

This course answers those three problems with three questions you can ask of any fleet (a **fleet** is a group of machines run the same way):

- **What should be true?** A **baseline**: the written list of settings every host must have. You will use the public CIS Benchmarks (configuration guides from the Center for Internet Security, lesson 2) as a starting point.
- **Is it true right now?** **Assessment**: a scanner checks each host against the baseline and reports pass or fail per rule. You will run OpenSCAP, an open-source compliance scanner, for real.
- **What is happening?** **Telemetry**: a stream of security events from each host to the SIEM (security information and event management system) you met in Logging and detection engineering. You will write Linux audit rules and detections based on eBPF (small checked programs that run inside the kernel, lesson 10).

**Animation: The fleet loop this course builds, one stage per lesson group**
1. Start from a written baseline. A config management tool turns it into the desired state and applies it to every host, not by hand.
2. Assessment asks whether each host still matches the baseline. Failures are drift, and they feed back into fixes.
3. Telemetry asks what is happening right now: which programs ran, which files changed, who did it. It flows off the host to the SIEM.
4. Incidents and drift both end in a change: a patch, a rebuilt image, or a better baseline. The loop never finishes; it just runs.

**Desired state.** A **configuration management** tool keeps hosts at a declared state. In Ansible, an open-source automation tool that reaches hosts over SSH, you "declare the desired state of a local or remote system in your playbook" (a playbook is a YAML file of tasks). The property that makes it safe to run every hour is **idempotence**: applying it twice has the same effect as applying it once. [The Ansible docs put it plainly](https://docs.ansible.com/ansible/latest/getting_started/introduction.html): when the system is already in the described state, "Ansible does not change anything, even if the playbook runs multiple times."

Idempotence turns hardening from a one-off project into a loop: run the playbook on a schedule and drift is pulled back each time.

**Animation: Simplified drift model: share of hosts still matching the baseline**
1. A toy model, not measured data: each week d% of still-compliant hosts drift. Hardened once with d = 3, the fleet is at 69.4% after 12 weeks and 45.3% after 26.
2. Re-applying the desired state every 2 weeks resets drifted settings, so compliance never falls below 94.1% in this model.
3. Enforce only every 13 weeks and the sawtooth dips to the same low points as before each run. How often you enforce sets the worst case.

**Predict:** With 3% of hosts drifting each week and no re-enforcement, roughly what share of the fleet still matches the baseline after six months (26 weeks)?

*Answer:* About **45%**: $0.97^{26} \approx 0.453$. Less than half the fleet, even though nobody did anything malicious. That is why this course treats hardening as a loop (enforce, assess, watch) rather than a project with an end date. The model is a simplification; real drift is lumpy, but the shape is the point.

> **key:** A baseline you apply once decays. Write it down, apply it with an idempotent tool on a schedule, scan for drift, and stream telemetry off every host. The rest of this course fills in each box of that loop.

**Quiz:** A team hardened 500 servers by hand last year using the CIS Benchmark and calls the job done. What is the main risk?
A. The CIS Benchmark is out of date after a year, so all of it is wrong
B. Drift: hand edits, package defaults and emergency changes have moved hosts away from the baseline, and nobody is measuring it
C. Hand hardening is fine as long as SSH passwords are off
D. Hardened hosts cannot be patched

*Answer:* B. Drift: hand edits, package defaults and emergency changes have moved hosts away from the baseline, and nobody is measuring it. Without scheduled enforcement and assessment, hosts drift silently. The benchmark itself is updated over time, but most of last year's recommendations still apply; the problem is that nobody knows which hosts still follow them.

**Quiz:** Why is idempotence the property that lets you run a hardening playbook every hour?
A. It makes the playbook run faster than a shell script
B. It encrypts the changes so attackers cannot see them
C. It guarantees the baseline itself is correct
D. A host already in the desired state is left unchanged, so repeated runs only fix what drifted

*Answer:* D. A host already in the desired state is left unchanged, so repeated runs only fix what drifted. An idempotent task checks the current state and changes only what differs. Running it again on a compliant host does nothing, which is what makes frequent enforcement safe. It says nothing about whether the baseline is a good one.

## Lesson 2: CIS Benchmarks: what one recommendation contains

Writing a baseline from scratch means deciding hundreds of settings yourself. Most teams start from a published one instead. The most widely used for Linux are the **CIS Benchmarks** from the **Center for Internet Security (CIS)**, an independent nonprofit. CIS describes them as "prescriptive configuration recommendations" for more than 25 vendor product families (over 100 benchmarks), written through a consensus process: security professionals and subject matter experts discuss drafts on a community site, CIS WorkBench, until they reach consensus, and only then is a benchmark published. They are free to download as PDF; other formats, including the machine-readable XCCDF you will meet next lesson, are for CIS SecureSuite members.

There is one benchmark per product and version: one for Ubuntu 22.04, another for Red Hat Enterprise Linux 9, and so on, because file paths and defaults differ.

**Profiles.** Every recommendation belongs to at least one profile:

- **Level 1**: a base set that "can be implemented fairly promptly" without a big performance cost, meant to lower attack surface "while keeping machines usable".
- **Level 2**: "defense in depth" for environments where security is paramount. CIS warns these "can have an adverse effect on your organization if not implemented appropriately".
- **STIG profile**: the recommendations that match a **STIG** (security technical implementation guide), the US Department of Defense's product-specific configuration guide. It replaces what used to be Level 3.

CIS also publishes the **CIS Controls** (now v8.1), a different product: a prioritised list of security practices made of Safeguards ("each require you to do one thing"), such as keeping an asset inventory. The Controls say *what* a programme should do; a Benchmark says *how* to configure one product.

**Anatomy of one recommendation.** Each item has a number, a title, the profiles it belongs to, a description, a rationale (why it matters), an audit procedure (how to check), a remediation (how to fix), and references to other frameworks. Below is a real rule from the open-source ComplianceAsCode content for Ubuntu 22.04 (more on that project next lesson). Its references map it to CIS Ubuntu benchmark item 1.5.4 (in the benchmark version this content was built from), NIST SP 800-53 control CM-6 (configuration settings), and PCI DSS v4 requirement 3.3.1 (PCI DSS, the Payment Card Industry Data Security Standard, is the card industry's security standard for card data).

```
Title:       Disable Core Dumps for All Users
Severity:    medium
Rationale:   A core dump includes a memory image taken at the time the
             operating system terminates an application. The memory image
             could contain sensitive data and is generally useful only for
             developers trying to debug problems.
Check:       /etc/security/limits.conf or limits.d/ contains
             *     hard   core    0
References:  CIS Ubuntu benchmark 1.5.4; NIST SP 800-53 CM-6, SC-7(10);
             PCI DSS v4 3.3.1; CIS Controls 1, 2, 7, 8, 12, 13, 15, 16
```
*Title, severity, rationale and references copied from rule disable_users_coredumps in ssg-ubuntu2204-ds.xml (from Ubuntu 24.04's ssg-debderived 0.1.71 package); the check line is condensed from its description. A core dump is a file holding a crashed program's memory.*

**Animation: One configuration rule, many frameworks asking for it**
1. An auditor for PCI, one for NIST and your own CIS baseline all ask for the same line in the same file.
2. So one automated check answers all of them. This is why compliance teams like mapped content: the evidence is collected once.
3. The flip side: a benchmark rule is only as good as its check. A host can pass the file check while a service sets its own limits at runtime.

> **warn:** Applying Level 2, or even all of Level 1, to production without testing is how hardening projects cause outages. CIS itself recommends trying the guidance in a test environment first. A benchmark is a starting point that you tailor (next lessons), not a script to run blind.

> **key:** CIS Benchmarks are consensus-written, product-specific configuration baselines with Level 1, Level 2 and STIG profiles. Each recommendation has a rationale, an audit check and a remediation, and maps to other frameworks, so one automated check can serve several auditors.

**Quiz:** Your company must show PCI DSS and NIST SP 800-53 evidence for 300 Ubuntu servers. Why is a mapped benchmark rule useful here?
A. One automated check of a setting produces evidence for every framework that maps to that rule
B. It removes the need for any auditor
C. PCI DSS requires the CIS Level 2 profile by name
D. Mapped rules are enforced by the kernel

*Answer:* A. One automated check of a setting produces evidence for every framework that maps to that rule. Mapped content lets one check serve several frameworks. Auditors still review the evidence, PCI DSS does not mandate a CIS profile by name, and nothing about mapping involves the kernel.

**Quiz:** What is the difference between the CIS Controls and a CIS Benchmark?
A. The Controls are a prioritised list of practices for a whole programme; a Benchmark gives configuration settings for one product version
B. They are two names for the same document
C. The Controls are for Windows, the Benchmarks for Linux
D. Benchmarks are paid; Controls are free

*Answer:* A. The Controls are a prioritised list of practices for a whole programme; a Benchmark gives configuration settings for one product version. CIS Controls v8.1 are programme-level Safeguards (inventory, access control, logging and so on). A Benchmark is product-specific configuration guidance, such as the Ubuntu 22.04 benchmark. Benchmark PDFs are free.

## Lesson 3: Automating a benchmark: SCAP, OpenSCAP and ComplianceAsCode

A PDF cannot check 2,000 hosts. To automate a benchmark you need it in a form a program can read. That form is **SCAP**, the **Security Content Automation Protocol** [maintained by NIST](https://csrc.nist.gov/projects/security-content-automation-protocol/specifications/xccdf) (the US National Institute of Standards and Technology): "a suite of interoperable specifications" for expressing and processing security configuration and vulnerability information. Two of its parts matter here:

- **XCCDF**, the **Extensible Configuration Checklist Description Format**: the checklist itself. It holds rules, groups them into profiles, and defines how results are stored and scored.
- **OVAL**, the **Open Vulnerability and Assessment Language**: the tests. An OVAL definition says exactly what machine state to look at (a file's contents, a package version, a sysctl value) and what counts as a match.

A single file bundling both, called a **source data stream**, is what you feed a scanner.

**The tools.** **OpenSCAP** is an open-source SCAP scanner; its command-line tool is `oscap`. The rules come from **ComplianceAsCode**, an open-source project that writes "security policy content" for Red Hat Enterprise Linux, Fedora, Ubuntu, Debian, SUSE and others, and builds it into SCAP data streams, Ansible playbooks and Bash fix scripts from the same source. Its profiles include CIS Level 1 and Level 2 for each supported distribution. Distributions package the content (on Ubuntu, in the `ssg-debderived` package).

Below is a real scan of a fresh Ubuntu 22.04 container against the CIS Level 1 Server profile.

```
$ oscap info ssg-ubuntu2204-ds.xml | grep -A1 Title
    Title: CIS Ubuntu 22.04 Level 1 Server Benchmark
        Id: xccdf_org.ssgproject.content_profile_cis_level1_server
    ...
    Title: CIS Ubuntu 22.04 Level 2 Server Benchmark
        Id: xccdf_org.ssgproject.content_profile_cis_level2_server
    ...

$ oscap xccdf eval \
    --profile xccdf_org.ssgproject.content_profile_cis_level1_server \
    --results res.xml --report report.html ssg-ubuntu2204-ds.xml > eval.txt
$ echo $?
2
$ grep '^Result' eval.txt | sort | uniq -c
     22 Result	fail
    183 Result	notapplicable
     86 Result	pass
```
*Real run (shortened): oscap 1.2.17 on an ubuntu:22.04 Docker container, content from Ubuntu 24.04's ssg-debderived 0.1.71 package. The scan of 291 rules took 26 seconds. report.html is a human-readable report; res.xml is machine-readable XCCDF results.*

**Animation: The same scan, by result**
1. 86 rules passed, 22 failed. Failures in this run were mostly PAM password rules (lockout, length, reuse), login.defs ages and umask defaults.
2. 183 were not applicable. Many rules (or their groups) carry a platform check that applies them only to a real machine, not a container; others need a package that is not installed.
3. So a container scan says little about the host it runs on. Scan the hosts (or VM images) themselves, and scan container images with image tools.

**From fail to pass, one rule.** You can evaluate a single rule, fix it, and evaluate again. In these runs `oscap` exited with status 2 when a rule failed and 0 when all evaluated rules passed, which is what lets a pipeline or a fleet agent act on the result without parsing text.

```
$ R=xccdf_org.ssgproject.content_rule_disable_users_coredumps
$ oscap xccdf eval --profile $P --rule $R ssg-ubuntu2204-ds.xml
Title	Disable Core Dumps for All Users
Rule	xccdf_org.ssgproject.content_rule_disable_users_coredumps
Result	fail
$ echo $?
2
$ echo '*        hard       core      0' >> /etc/security/limits.conf
$ oscap xccdf eval --profile $P --rule $R ssg-ubuntu2204-ds.xml
...
Result	pass
$ echo $?
0
```
*Real run in the same container ($P is the Level 1 Server profile id).*

**Remediation as code.** The same content generates fixes. `oscap xccdf generate fix --fix-type ansible --profile ...` printed a playbook of over 11,000 lines for this profile. Here is the task it generated for the core dump rule. Note that it is idempotent: `lineinfile` replaces a matching line or adds one, so a second run changes nothing, and the tags tie it back to the frameworks from last lesson.

```
- name: Disable core dumps with limits
  lineinfile:
    dest: /etc/security/limits.conf
    regexp: ^[^#].*core
    line: '*        hard       core      0'
    create: true
  when: '"libpam-runtime" in ansible_facts.packages'
  tags:
  - NIST-800-53-CM-6
  - NIST-800-53-SC-7(10)
  - PCI-DSSv4-3.3.1
  - disable_users_coredumps
  - low_complexity
  - low_disruption
  - medium_severity
  - no_reboot_needed
```
*Copied from the generated playbook. The low_disruption and no_reboot_needed tags help you choose which fixes to roll out first.*

> **warn:** Running every generated fix at once on production is the fastest way to lock yourself out: the same playbook also changes PAM lockout rules, SSH ciphers and firewall policy. Generate, read, tailor, and roll out in stages (next lesson).

**Quiz:** A scan of a production container returns 183 notapplicable results. What should you conclude?
A. The container is very secure
B. OpenSCAP is broken
C. Notapplicable results count as failures in CIS scoring
D. Many rules check machine-level settings that do not apply inside a container, so this scan says little about the host

*Answer:* D. Many rules check machine-level settings that do not apply inside a container, so this scan says little about the host. Many rules, such as those for the bootloader, partitions and mounts, apply only to a real machine in this content (a platform check detects containers), and others need packages that are absent. Scan hosts and VM images directly; a container scan is not evidence about the host.

**Quiz:** Why does the exit status of `oscap xccdf eval` matter for fleet automation?
A. A script can branch on it (0 versus 2 in these runs) without parsing the text report
B. It encrypts the results file
C. It tells the kernel to reboot
D. It sets the profile level

*Answer:* A. A script can branch on it (0 versus 2 in these runs) without parsing the text report. Machine-readable signals (the exit status, and res.xml) let a CI job, a cron wrapper or an agent mark a host non-compliant automatically. Parsing the human report is fragile.

## Lesson 4: Tailoring, exceptions and rolling a baseline out safely

No real fleet runs a benchmark unmodified. A Kubernetes node must forward IP packets; a build server may need a debugger; a database team may need a larger core dump for a vendor case. You have three honest options for each conflict:

1. **Tailor** the profile for a whole class of hosts. The OpenSCAP manual describes a **tailoring file**, which changes "behavior of SCAP content without its direct modification": select or unselect rules, or change a variable such as minimum password length. The `autotailor` tool, part of OpenSCAP's utilities, writes one.
2. Grant a time-limited **exception** (also called a waiver) for one host: a named owner, a reason and an end date.
3. Change the system so the rule can be met.

The dishonest option, silently ignoring failures, is how dashboards end up showing 100% while hosts are wide open.

```
# a profile for Kubernetes nodes: CIS Level 1 Server minus one rule,
# with a longer minimum password length
$ autotailor --unselect sysctl_net_ipv4_ip_forward \
             --var-value var_password_pam_minlen=16 \
             --new-profile-id cis_l1_k8s_node \
             --output k8s-node-tailoring.xml \
             ssg-ubuntu2204-ds.xml cis_level1_server
$ grep -E 'Profile id|select|set-value' k8s-node-tailoring.xml
<xccdf-1.2:Profile id="xccdf_org.ssgproject.content_profile_cis_l1_k8s_node"
    extends="xccdf_org.ssgproject.content_profile_cis_level1_server">
<xccdf-1.2:select idref="...content_rule_sysctl_net_ipv4_ip_forward" selected="false"/>
<xccdf-1.2:set-value idref="...content_value_var_password_pam_minlen">16</xccdf-1.2:set-value>

# scan with the tailored profile id, not the original one
$ oscap xccdf eval --tailoring-file k8s-node-tailoring.xml \
    --profile xccdf_org.ssgproject.content_profile_cis_l1_k8s_node \
    ssg-ubuntu2204-ds.xml | grep -c ip_forward
0
```
*Real run; XML lines shortened (...) and wrapped. autotailor from openscap-utils 1.3.9 wrote the file; oscap 1.2.17 in the Ubuntu 22.04 container used it. The unselected rule no longer appears in the results.*

**Exceptions as data.** Keep waivers in version control next to the baseline, and make the checker read them, so an expired waiver turns back into a failure without anyone remembering. The small Python checker below compares sysctl values collected from four hosts against a baseline and a waiver list. Step through it; the outputs are from a real run.

**Animation: A baseline check that honours waivers until they expire**
1. The baseline: four kernel settings every host must have. kptr_restrict hides kernel addresses; ip_forward = 0 means the host does not route packets.
2. Two waivers, each with an owner and an end date. One is still valid on 22 Nov 2026; the build-02 waiver ended on 1 Oct 2026.
3. Collected values. web-01 matches everything; the others differ on one or two settings.
4. k8s-node-07 forwards packets (got 1, want 0). A waiver covers it and is in date, so the result is WAIVED, not a silent pass.
5. build-02 has ptrace_scope 0. Its waiver expired in October, so waived() returns False and the host fails again automatically.
6. db-03 fails twice. Note unprivileged_bpf_disabled = 2: unprivileged BPF is off, but an admin may switch it back on, unlike 1. A strict check catches the weaker value.

**Rolling out a change.** Even a correct baseline change can break something you did not test: a cipher an old client needs, a PAM lockout that hits a service account. Roll out in **rings**: a few canary hosts first (a **canary** is an early host you watch closely), then a small share of production, then everyone, scanning and watching error rates between steps. If a ring breaks, stop and roll back with the same tooling. Lesson 16 uses the same ring idea for patches.

**Animation: A baseline change rolled out in rings (illustrative schedule)**
1. Day 0 to 2: apply the tailored profile to test hosts and run the application test suite.
2. Day 2 to 4: canaries in production. Scan them and watch error rates and tickets. Nothing else changes yet.
3. Day 4 to 6: ring 1. If something breaks, only 10% of hosts are affected and the rollback is the same playbook with the old profile.
4. Day 6 onward: everyone. From then on the scheduled scan reports drift against the new profile.

> **key:** Tailor per host class, waive per host with an owner and an end date, and store both as code so an expired waiver fails on its own. Roll changes out in rings with a scan between rings.

**Quiz:** An auditor finds that 40 hosts have had a failing SSH rule for a year, each with a waiver that says 'temporary, ops team'. What process fix matters most?
A. Delete the rule from the benchmark
B. Give every waiver an end date and a named owner, and have the checker treat expired waivers as failures
C. Stop scanning those 40 hosts
D. Move the hosts to the Level 2 profile

*Answer:* B. Give every waiver an end date and a named owner, and have the checker treat expired waivers as failures. A waiver without an expiry is a permanent silent exception. Expiry dates checked by the tool force a decision: renew with a reason, fix the host, or tailor the profile for that host class.

**Quiz:** Your profile requires `kernel.unprivileged_bpf_disabled = 1`. A host reports 2. Is it compliant?
A. Yes: any non-zero value disables unprivileged BPF, so 2 is at least as strong
B. Yes: 2 is the stricter value
C. The sysctl does not exist
D. No: 2 also disables unprivileged BPF now, but an admin can turn it back on later, while 1 cannot be undone until reboot

*Answer:* D. No: 2 also disables unprivileged BPF now, but an admin can turn it back on later, while 1 cannot be undone until reboot. Both values block unprivileged bpf() today. The difference is reversibility: 1 is one-way until reboot, 2 can be changed back. Whether to accept 2 is a tailoring decision; a strict check makes you take it on purpose.

## Lesson 5: Measuring a service sandbox with systemd-analyze security

OS security, privilege and isolation ended with one service wrapped in systemd sandboxing directives (`User=`, `NoNewPrivileges=`, `ProtectSystem=strict`, a seccomp `SystemCallFilter=` and more). On a fleet you run hundreds of different units, written by different teams. You need a way to *measure* how sandboxed each one is, and to stop a weak unit from shipping.

systemd ships that measurement. `systemd-analyze security` checks a unit's security settings, gives each missing one an "exposure" weight, and combines them into an overall **exposure level** from 0.0 (tight sandbox) to 10.0 (none). The manual is careful about what the number means: it only covers sandboxing systemd itself applies, and a high value "neither means that there is no effective sandboxing applied by the service code itself, nor that the service is actually vulnerable". It is a to-do list, not a verdict.

```
# webd.service: the minimal unit, only ExecStart=
$ systemd-analyze security --offline=yes webd.service
  NAME                         DESCRIPTION                                        EXPOSURE
x User=/DynamicUser=           Service runs as root user                             0.4
x CapabilityBoundingSet=~CAP_SYS_TIME  Service processes may change the system clock 0.2
x NoNewPrivileges=             Service processes may acquire new privileges          0.2
ok AmbientCapabilities=        Service process does not receive ambient capabilities
x PrivateDevices=              Service potentially has access to hardware devices    0.2
x PrivateNetwork=              Service has access to the host's network              0.5
x SystemCallFilter=~@module    Service does not filter system calls                  0.2
...
Overall exposure level for webd.service: 9.4 UNSAFE :-{
```
*Real output from systemd 255 on Ubuntu 24.04, shortened and re-aligned; the tool's check and cross symbols are shown as ok and x. --offline=yes reads unit files directly, without a running systemd.*

**Closing the gaps.** Starting from the prereq course's unit, these directives (in `systemd.exec(5)`; the IP address rules in `systemd.resource-control(5)`) remove most of the remaining exposure. Each answers "what could an attacker inside this service still reach?":

- `ProtectKernelLogs=yes`: no access to the kernel log buffer. `ProtectClock=yes`: cannot set the clock (log timestamps stay trustworthy).
- `ProtectProc=invisible`: other users' processes are hidden from this service's `/proc`.
- `PrivateDevices=yes`: a private `/dev` with only pseudo devices like `/dev/null`, no disks or `/dev/mem`.

- `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`: no raw packet or netlink sockets.
- `RestrictSUIDSGID=yes`: cannot create setuid or setgid files.
- `MemoryDenyWriteExecute=yes`: no memory that is both writable and executable (breaks programs with JIT compilers, so test).
- `SystemCallArchitectures=native`: only the native system call ABI, so a 32-bit call path cannot slip past the filter (lesson 8 shows the same trap in audit rules).
- `IPAddressDeny=any` plus `IPAddressAllow=10.0.0.0/8`: network traffic limited to the internal range.

```
[Service]
ExecStart=/usr/local/bin/webd
User=webd
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/webd
ProtectKernelModules=yes
ProtectKernelTunables=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ProtectProc=invisible
PrivateDevices=yes
RestrictNamespaces=yes
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
RestrictRealtime=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallArchitectures=native
SystemCallFilter=@system-service
SystemCallFilter=~@privileged @resources
SystemCallErrorNumber=EPERM
UMask=0077
IPAddressDeny=any
IPAddressAllow=10.0.0.0/8
```
*webd3.service: the prereq unit (webd2), the additions above, and a few small ones: ProtectControlGroups and ProtectHostname (cgroups, hostname read-only), RestrictRealtime, LockPersonality, UMask=0077, and a second SystemCallFilter line removing @privileged and @resources.*

**Animation: Exposure level of the same service, three unit files (real scores)**
1. Only ExecStart=: the service runs as root with every capability and every system call. Exposure 9.4, rated UNSAFE.
2. The prereq course's unit (own user, one capability, read-only system, seccomp allow-list) drops it to 3.6.
3. Adding the directives above gives 1.3. What is left is mostly by design: it binds a port with one ambient capability and uses the network.

**Make it a gate.** The `--threshold=` option (here with `--offline=yes`) makes the command fail when a unit is more exposed than you allow. The threshold is on a 0 to 100 scale (the default 100 never fails), so `--threshold=50` rejects anything above 5.0. Run it in the pipeline that builds your packages or images, and a new unit with no sandboxing never reaches the fleet.

```
$ for u in webd webd2 webd3; do
>   systemd-analyze security --offline=yes --threshold=50 $u.service >/dev/null 2>&1
>   echo "$u exit=$?"
> done
webd exit=1
webd2 exit=0
webd3 exit=0
```
*Real run. Exit 1 fails a CI job; 0 lets it pass.*

**Predict:** You add `PrivateNetwork=yes` to webd3 to bring the score even lower. What happens to the web service?

*Answer:* It stops serving clients. `PrivateNetwork=yes` gives the service its own network namespace with only a loopback interface, so it cannot reach or be reached by the host's network. The exposure score improves (the tool weighs host network access at 0.5), which shows why the number is a to-do list: some items are exactly what the service exists to do.

> **warn:** Every directive can break something: `MemoryDenyWriteExecute` breaks JIT runtimes, `ProtectProc=invisible` can break tools that inspect other processes, `ProcSubset=pid` is, per the manual, not suitable for most non-trivial programs. Add directives one at a time on a test host and watch the journal for denials.

> **key:** `systemd-analyze security` turns sandboxing into a number you can track per unit and gate in CI with `--offline=yes --threshold=`. Lower is better, but the score covers only systemd's own settings and cannot tell you what the service legitimately needs.

**Quiz:** A team's unit scores 2.1 and another's scores 7.8. Which statement is justified by the tool's documentation?
A. The 7.8 service is vulnerable and must be shut down
B. The 2.1 service cannot be exploited
C. Both scores measure the service's CVE count
D. The 7.8 service applies little systemd sandboxing and would likely benefit from more directives; neither score says whether the code is vulnerable

*Answer:* D. The 7.8 service applies little systemd sandboxing and would likely benefit from more directives; neither score says whether the code is vulnerable. The manual says high exposure means little sandboxing applied by systemd, not that the service is vulnerable, and it ignores sandboxing done inside the program. It is a prioritised to-do list.

**Quiz:** Why does `SystemCallArchitectures=native` matter for a seccomp filter on x86-64?
A. It speeds up system calls
B. It blocks the 32-bit system call interface, whose call numbers differ, so a process cannot use that path to avoid filters written for 64-bit numbers
C. It disables all networking
D. It is required for ProtectSystem to work

*Answer:* B. It blocks the 32-bit system call interface, whose call numbers differ, so a process cannot use that path to avoid filters written for 64-bit numbers. x86-64 Linux also accepts 32-bit system calls with a different numbering. Allowing only the native ABI closes that second door. Audit rules need the same care: rules for both arch=b64 and arch=b32 (lesson 8).

## Lesson 6: Kernel lockdown modes and sysctl baselines across a fleet

The prereq course introduced **kernel lockdown** (an LSM, a Linux Security Module, added in Linux 5.4) that stops even root from modifying the running kernel, and a list of hardening `sysctl` values. On a fleet you have to choose a lockdown *mode*, and that choice collides with your own security tools.

The kernel's boot parameter documentation defines two modes. `lockdown=integrity` disables "kernel features that allow userland to modify the running kernel". `lockdown=confidentiality` also disables features "that allow userland to extract confidential information from the kernel". The source code shows how: every restricted feature has a numbered reason, and one comparison decides.

**Animation: How the kernel decides what lockdown blocks**
1. Each restricted feature is a numbered reason (numbers from current mainline). Reasons below INTEGRITY_MAX protect the kernel from being changed; those between it and CONFIDENTIALITY_MAX protect kernel secrets from being read.
2. Integrity mode stores level 21. A request to load an unsigned module checks reason 1: 21 >= 1, so it is refused and logged.
3. In the same mode, an eBPF sensor attaching a kprobe checks reason 23: 21 >= 23 is false, so it is allowed. Integrity mode leaves tracing working.
4. Confidentiality mode stores 30. Now kprobes (23) and BPF reads of kernel memory (24) are refused too, which breaks most eBPF security sensors.
5. Switching modes at runtime goes through lock_kernel_down(). Asking for a lower level fails: root can raise lockdown, never lower it, until reboot.

**Reading the mode.** The current mode is in securityfs (a small pseudo-filesystem at /sys/kernel/security where security modules expose their settings); the active one is in brackets, so `[integrity]` below means integrity mode is on. Writing a higher level name to the file raises it.

**Choosing.** Bottlerocket, an open-source Linux distribution for hosting containers built at Amazon, documents that it enables lockdown in integrity mode on most variants, and sets it to none on GPU variants that must load unsigned kernel modules. Integrity is the usual fleet choice: it blocks rootkit modules, `/dev/mem` writes and unsigned `kexec`, while leaving the kprobes and BPF reads your telemetry needs. Confidentiality fits machines that hold secrets in kernel memory and run no tracing-based sensors.

```
$ cat /sys/kernel/security/lockdown
none [integrity] confidentiality

# choose at boot (kernel command line)
lockdown=integrity
module.sig_enforce=1
```
*Format of the securityfs file from lockdown_read() in the kernel source (illustrative).*

**sysctl at fleet scale: who wins?** Hardening values live in files under `/etc/sysctl.d`, but packages also ship files in `/usr/lib/sysctl.d`. `sysctl.d(5)` sets the rules: all files from all directories are sorted by file name, and when two files set the same key, the file whose name sorts **last** wins. A file in `/etc` replaces a file with the *same name* in `/usr/lib`. The manual recommends numbers 60 to 90 for administrator files in `/etc`.

So a vendor package dropping `99-vendor.conf` into `/usr/lib/sysctl.d` silently overrides your `60-hardening.conf`. The fix is to check the running value in `/proc/sys`, not the file you wrote.

**Animation: Which file sets kernel.kptr_restrict? (sorted by name, last wins)**
1. Three files set kptr_restrict: a distribution default, your hardening file in /etc, and a vendor file. sysctl reads them in name order.
2. Your 60-hardening.conf sets 2 and overrides the default 1. If that were the last file, the baseline would hold.
3. But 99-vendor.conf sorts later, so its 0 wins, even though it lives in /usr. The kernel runs with addresses exposed, and your file still says 2.
4. Fix: name your file so it sorts last (or override 99-vendor.conf by the same name in /etc), then verify with sysctl kernel.kptr_restrict on every host.

```
# what a running kernel says (a developer Linux VM, Nov 2026)
$ sysctl kernel.kptr_restrict kernel.unprivileged_bpf_disabled \
         kernel.modules_disabled kernel.io_uring_disabled
kernel.kptr_restrict = 0
kernel.unprivileged_bpf_disabled = 0
kernel.modules_disabled = 0
kernel.io_uring_disabled = 0
```
*Real output from a developer Linux VM: a kernel with none of the prereq course's hardening values. A fleet scan would flag every line.*

One new knob for this course: `kernel.io_uring_disabled`. **io_uring** is a Linux interface for asynchronous input and output in which a program places requests in ring buffers shared with the kernel instead of making one system call per operation. [Per the kernel docs](https://docs.kernel.org/admin-guide/sysctl/kernel.html), setting 1 stops unprivileged processes outside `io_uring_group` from creating io_uring instances, and 2 stops all processes; the docs say this "shrinks the kernel's attack surface". Lesson 13 shows why it also matters for telemetry.

> **key:** Use lockdown integrity mode on fleets that run eBPF or kprobe sensors; confidentiality also blocks the reads those sensors need. Lockdown only ever goes up until reboot. For sysctl, the last-sorted file wins across directories, so always verify running values, not config files.

**Quiz:** Your EDR's eBPF sensor stops working after a hardening change. Which change most likely caused it?
A. lockdown=integrity on the kernel command line
B. module.sig_enforce=1
C. lockdown=confidentiality on the kernel command line
D. kernel.kptr_restrict = 1

*Answer:* C. lockdown=confidentiality on the kernel command line. Confidentiality mode also refuses kprobes (reason 23) and BPF reads of kernel memory (reason 24), which tracing-based sensors depend on. Integrity mode allows them; module signing affects only modules.

**Quiz:** You ship /etc/sysctl.d/60-hardening.conf with kernel.yama.ptrace_scope = 1. A host reports 0. A package installed /usr/lib/sysctl.d/90-debug.conf setting it to 0. Why does the package win?
A. Files in /usr always beat files in /etc
B. The kernel ignores files in /etc/sysctl.d
C. All files are sorted by name across directories and the last one to set a key wins; 90-debug sorts after 60-hardening
D. ptrace_scope cannot be set from a file

*Answer:* C. All files are sorted by name across directories and the last one to set a key wins; 90-debug sorts after 60-hardening. sysctl.d(5): files are sorted lexicographically regardless of directory, and the latest name wins for a repeated key. /etc only wins over a file with the same name. Rename yours to sort later or override 90-debug.conf by name.

**Quiz:** An intruder with root runs `echo none > /sys/kernel/security/lockdown` on a host booted with lockdown=integrity. What happens?
A. Lockdown is turned off until reboot
B. The host reboots
C. Lockdown switches to confidentiality
D. The write fails: lock_kernel_down() refuses any level lower than the current one

*Answer:* D. The write fails: lock_kernel_down() refuses any level lower than the current one. lock_kernel_down() returns -EPERM when the current level is already at or above the requested one, and none (0) is below integrity (21). Only a reboot with different parameters lowers it, which is why boot integrity (Secure Boot) matters.

## Lesson 7: The Linux audit system: how a system call becomes a record

journald and auth.log (from Linux for security) record what programs *choose* to log. An intruder's own commands log nothing. The **Linux audit system** records from inside the kernel instead: when a system call matches a rule, the kernel writes a record whatever the program wanted. It is the oldest built-in source of Linux security telemetry, and benchmark audit sections (CIS included) are written for it.

Three parts:

- The **kernel audit subsystem** evaluates rules at system call exit and builds records.
- **auditd**, "the userspace component to the Linux Auditing System", reads records from the kernel over an audit netlink socket (a kernel-to-program message channel) and writes them to `/var/log/audit/audit.log`. It can also pass them to **plugins** configured in `/etc/audit/plugins.d/`, for example to forward them.
- Tools: `auditctl` loads rules and shows status, `ausearch` finds events, `aureport` summarises them.

**Animation: One command, from system call to log line**
1. A shell runs su alice -c id. The new process calls execve(), the system call that starts a program.
2. At system call exit the kernel checks the loaded rules. An execve rule matches, so it builds several records that share one event id.
3. The records go through the audit netlink socket to auditd, which writes them to disk.
4. A plugin or a log shipper sends the same records off the host. Once they have left, root on this host cannot unwrite them.

**One event, several records.** Here is that exact event as auditd stored it, captured from a real run. Every line starts with a record `type=` and `msg=audit(TIME:SERIAL)`. TIME is seconds since 1 January 1970 (Unix time) and SERIAL is the event number; lines with the same pair belong to the same event. With `log_format = ENRICHED` (the Ubuntu default) auditd appends resolved names in capitals after the raw numbers.

```
type=SYSCALL msg=audit(1795411850.553:7): arch=c00000b7 syscall=221 success=yes
  exit=0 ... ppid=66685 pid=66699 auid=1001 uid=0 gid=0 euid=0 ... ses=2
  comm="su" exe="/usr/bin/su" key="user_exec"ARCH=aarch64 SYSCALL=execve
  AUID="alice" UID="root" ...
type=EXECVE msg=audit(1795411850.553:7): argc=4 a0="su" a1="alice" a2="-c" a3="id"
type=CWD msg=audit(1795411850.553:7): cwd="/"
type=PATH msg=audit(1795411850.553:7): item=0 name="/usr/bin/su" inode=545174
  dev=00:45 mode=0104755 ouid=0 ogid=0 ...
type=PROCTITLE msg=audit(1795411850.553:7): proctitle=737500616C696365002D63006964
```
*Real records from auditd 3.1.2 on Ubuntu 24.04 (arm64), wrapped and shortened with ... . mode=0104755 is a regular file with the setuid bit. uid=0 here because the demo shell was already root; setuid changes only the effective uid (euid), so alice running su would log uid=1001 euid=0.*

**Reading it.**

- **SYSCALL** says which call (`syscall=221` is execve on 64-bit Arm; the number differs per architecture), whether it succeeded, the process and parent ids, the identities, the executable and the rule `key`.
- **EXECVE** holds the arguments, **CWD** the working directory, **PATH** one line per file the call touched, with owner and mode.
- **PROCTITLE** is the full command line, hex-encoded; inside, the arguments are separated by zero bytes. You decode it yourself or let `ausearch -i` do it.

The field that makes audit special is **auid**, the audit user id or **login uid**. `uid=0` says the process runs as root (here because the demo shell was root); `auid=1001` says which human logged in to start this chain. [The `pam_loginuid` module](https://man7.org/linux/man-pages/man8/pam_loginuid.8.html) "sets the loginuid process attribute for the process that was authenticated" at entry points like login and sshd, and its manual warns not to use it for sudo or su, because they must *keep* the original. So auid survives every su and sudo: the record still says alice. (In this demo container there was no SSH login, so the login uid was set by hand, as pam_loginuid would.)

```
import re

line = 'type=PROCTITLE msg=audit(1795411850.553:7): proctitle=737500616C696365002D63006964'
stamp, serial = re.search(r"audit\((\d+\.\d+):(\d+)\)", line).groups()
raw = bytes.fromhex(line.split("proctitle=")[1])
print("time  ", stamp, " event", serial)
print("bytes ", raw)
print("argv  ", raw.split(b"\x00"))

# output (real run):
# time   1795411850.553  event 7
# bytes  b'su\x00alice\x00-c\x00id'
# argv   [b'su', b'alice', b'-c', b'id']
```
*Decoding PROCTITLE in Python. The bytes are the argument list joined by zero bytes.*

**Animation: auid stays with the human while uid and euid change**
1. Before login, sshd runs as root and has no login uid yet (unset, printed as 4294967295).
2. pam_loginuid sets the login uid when alice authenticates. Alice's shell runs with uid and euid 1001 and auid 1001.
3. Alice runs su -c id. su is setuid root, so its euid becomes 0 while its real uid stays 1001 (its audit record says uid=1001 euid=0). auid stays 1001.
4. After the root password check, su switches every id to root and starts sh, which runs id. Both log uid=0 euid=0, yet auid is still 1001: every root record names alice.

> **tip:** The demo container's earlier records show `auid=4294967295` (unset) for processes started by the container runtime: nothing ever logged in. On a fleet, activity with an unset auid is normal for daemons and suspicious for interactive commands.

> **key:** Audit records come from the kernel, not the program, and one event is several records sharing TIME:SERIAL. auid (the login uid) is set once at login and survives su and sudo, which is what lets you attribute root actions to a person.

**Quiz:** A record shows `uid=0 auid=1004 comm="cat" exe="/usr/bin/cat"` reading /etc/shadow. What does it tell you?
A. Root logged in directly and read the file
B. cat has a setuid bug
C. The user with uid 1004 logged in and, through su or sudo, is now running cat as root
D. The record is corrupt because uid and auid differ

*Answer:* C. The user with uid 1004 logged in and, through su or sudo, is now running cat as root. uid is the real user id, which becomes 0 only after su or sudo switches user (a setuid program alone changes euid); auid is who logged in. Different values are exactly what you expect after su or sudo, and they let you name the person.

**Quiz:** Why should pam_loginuid not be added to the PAM stack of sudo?
A. It would slow sudo down
B. sudo does not use PAM
C. It would disable auditd
D. sudo would set the login uid to the target account (root), erasing the record of who actually logged in

*Answer:* D. sudo would set the login uid to the target account (root), erasing the record of who actually logged in. Its manual says to use it only at entry points (login, sshd, cron) because on su or sudo it would change the loginuid to the account switched to, which "defeats the purpose".

## Lesson 8: Writing audit rules that answer real questions

An audit rule should answer a question an investigator will ask: *who changed sudoers?*, *what did this person run as root?*, *was a kernel module loaded?*. `audit.rules(7)` describes three kinds of rule:

- **Control** rules configure the system: `-D` deletes all rules, `-b` sets the kernel backlog, `-f` the failure mode, `-e` the enabled flag.
- **File** rules, or **watches**: `-w /etc/sudoers -p wa -k priv_esc` records writes (`w`) and attribute changes (`a`) to that path. `r` and `x` (read, execute) also exist. A watch on a directory covers the tree below it.
- **System call** rules: `-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -k user_exec`. `-a always,exit` appends to the exit list with action always; `-S` names system calls; each `-F` adds a field test, and all tests must be true.

`-k` attaches a **key**, a free-text tag copied into every matching record. The manual's "best advice is to use keys": during an investigation you start from `aureport --key --summary` and drill down with `ausearch -k`.

```
## /etc/audit/rules.d/50-fleet.rules
## who changed identity or privilege files
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k priv_esc
-w /etc/sudoers.d/ -p wa -k priv_esc
## persistence locations
-w /etc/systemd/system/ -p wa -k persistence
-w /etc/cron.d/ -p wa -k persistence
-w /etc/ld.so.preload -p wa -k preload
## kernel modules loaded or removed
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -k modules
## every program started by a logged-in human
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -k user_exec
```
*The persistence lines map to ATT&CK techniques you met in Linux for security: systemd services (T1543.002), cron (T1053.003) and /etc/ld.so.preload (T1574.006, dynamic linker hijacking), which makes every program load a listed library first.*

**Two traps in that last rule.** First, `auid>=1000` alone would also match unset processes, because unset is stored as 4294967295, a very large number; the manual's own example adds `auid!=unset` for exactly this reason (1000 is where human accounts start, per `UID_MIN` in `/etc/login.defs`). Second, on 64-bit x86, programs can also make 32-bit system calls, whose numbers sometimes differ. A rule with only `arch=b64` never sees the 32-bit path, so the manual says to write each syscall rule twice, once with `-F arch=b32` and once with `-F arch=b64`. (The demo ran on 64-bit Arm and used b64 only.)

```
$ auditctl -R /etc/audit/rules.d/50-fleet.rules
$ auditctl -l
-w /etc/passwd -p wa -k identity
...
-a always,exit -F arch=b64 -S init_module,delete_module,finit_module -F key=modules
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=-1 -F key=user_exec

# a short intrusion story, run with login uid 1001 (alice) as root
cp /tmp/u/webd.service /etc/systemd/system/updater.service
echo "*/5 * * * * root /usr/local/bin/updater" > /etc/cron.d/updater
touch /etc/ld.so.preload
useradd -r svc-backup

$ aureport -k --summary
Key Summary Report
===========================
total  key
===========================
10  user_exec
4  identity
2  persistence
1  preload
```
*Real run in an Ubuntu 24.04 container (auditd 3.1.2). auditctl prints unset as -1. The script produced 17 keyed events; useradd alone wrote 4 identity events (opening and renaming passwd and shadow).*

```
$ ausearch -k persistence -i | grep -E '^type=(SYSCALL|PROCTITLE)'
type=PROCTITLE ... : proctitle=cp /tmp/u/webd.service /etc/systemd/system/updater.service
type=SYSCALL ... : arch=aarch64 syscall=openat success=yes ... auid=alice uid=root
  ... comm=cp exe=/usr/bin/cp key=persistence
type=PROCTITLE ... : proctitle=bash /tmp/story.sh
type=SYSCALL ... : arch=aarch64 syscall=openat success=yes ... auid=alice uid=root
  ... comm=bash exe=/usr/bin/bash key=persistence
```
*Real output, shortened. The cron file was written by a shell redirection, so the writing process is bash itself; the command line shows the script that ran it.*

**Order and the never action.** Syscall rules sit in lists, and in auditctl's words "the event triggers on the first matching rule". So a `never` rule that suppresses noise must come *before* the broad rule it carves out of; placed after, it never takes effect. Every syscall rule is also evaluated for every system call of every program, so the manual's performance advice is: few syscall rules, combine syscalls into one rule when the fields are identical, and always give `arch`.

The toy model below shows first-match evaluation. It is a simplification written for this course, not audit's code.

**Animation: First matching rule wins (toy model, real output)**
1. Three rules, top to bottom: drop a noisy helper, record humans' commands with key user_exec, record all other execs with key all_exec.
2. alice (auid 1001) runs id. Rule 1 does not match the exe; rule 2 matches all three fields and decides.
3. The noisy helper matches rule 1 first, so no record is written even though rule 2 would also match. Put never rules on top.
4. nginx started at boot has auid unset (4294967295). That passes auid>=1000 but fails auid!=unset, so rule 2 is skipped and rule 3 records it.
5. openat matches no rule, so nothing is recorded. Rules decide what exists in your logs later; nothing else will.

**Managing rules on a fleet.** Ship rules as files in `/etc/audit/rules.d/` and [let augenrules merge them](https://man7.org/linux/man-pages/man8/augenrules.8.html): it concatenates files ending in `.rules` in natural sort order into `/etc/audit/audit.rules`, and always moves the last `-D` to the top and the last `-e` to the bottom.

The bottom line in production is usually `-e 2`. In auditctl's words, it locks the configuration "so that it can't be changed"; any attempt "will be audited and denied", and only a reboot unlocks it. That stops an intruder with root from quietly deleting your rules, at the price that you also need a reboot to change them.

> **warn:** `-w` watches are the older syntax; audit.rules(7) calls them deprecated and slower, recommending `-a always,exit -F arch=b64 -F path=... -F perm=wa` instead. Many published baselines still use `-w`, and both work. And remember the limit: audit sees system calls. Lesson 13 shows activity that never makes one.

> **key:** Write rules for questions, give every rule a key, use auid>=1000 together with auid!=unset, write b32 and b64 rules on x86-64, put never rules first, keep syscall rules few, and end production rule sets with -e 2.

**Quiz:** You add `-a never,exit -F arch=b64 -S execve -F exe=/usr/bin/backup-agent` at the end of your rules to stop its noise, but its events keep appearing. Why?
A. never rules only work on the user list
B. exe= is not a valid field
C. The broad execve rule above it matches first, and the first matching rule decides
D. auditd ignores never rules unless -e 2 is set

*Answer:* C. The broad execve rule above it matches first, and the first matching rule decides. auditctl says events trigger on the first matching rule, so suppressions belong at the top. Move the never rule above the broad execve rule.

**Quiz:** On an x86-64 server your only execve rule is `-F arch=b64 -S execve`. What can an attacker do?
A. Nothing: b64 covers every call on a 64-bit kernel
B. Disable auditd without root
C. Run programs through the 32-bit system call interface, which this rule never evaluates
D. Read your rules file

*Answer:* C. Run programs through the 32-bit system call interface, which this rule never evaluates. The 32-bit ABI has its own syscall numbers and audit evaluates it separately. Add the same rule with -F arch=b32 (and consider SystemCallArchitectures=native for services, lesson 5).

**Quiz:** Why is `-e 2` placed as the last rule rather than the first?
A. It makes auditd start faster
B. It locks the configuration, so every rule must already be loaded before it runs
C. augenrules requires it alphabetically
D. It enables the b32 rules

*Answer:* B. It locks the configuration, so every rule must already be loaded before it runs. Once the configuration is locked, no rule can be added or removed until reboot. Rules after it would fail to load. augenrules moves the last -e to the bottom for this reason.

## Lesson 9: When audit falls behind: backlog, lost events and full disks

Rules decide what *should* be recorded. Whether it actually reaches your SIEM depends on a queue, a disk and a network, and each can fail under load or under attack.

**The kernel backlog.** Records wait in a kernel queue until auditd reads them. `auditctl -b` sets its limit, the **backlog limit** (the kernel default is 64; Ubuntu's packaged rules raise it to 8192 with the comment "Make this bigger for busy systems"). When the queue is full, the kernel waits up to `--backlog_wait_time` for room and then consults the **failure flag** (`-f`): 0 silent, 1 printk (write a kernel log message, the default), 2 **panic** (halt the machine). The manual says "Secure environments will probably want to set this to 2". Records the kernel had to drop are counted in the **lost** counter of `auditctl -s`.

```
$ auditctl -s
enabled 1
failure 1
pid 71249
rate_limit 0
backlog_limit 64
lost 3
backlog 0
backlog_wait_time 60000
backlog_wait_time_actual 0
loginuid_immutable 0 unlocked

# experiment: pause auditd, then start 300 programs as a logged-in user
$ auditctl --reset-lost; auditctl -b 64 --backlog_wait_time 0
$ kill -STOP $(pidof auditd)
$ for i in $(seq 1 300); do /bin/true; done
$ auditctl -s | grep -E '^(backlog_limit|lost|backlog) '
backlog_limit 64
lost 262
backlog 65
$ dmesg | grep audit | tail -3
audit: audit_lost=3 audit_rate_limit=0 audit_backlog_limit=64
audit: backlog limit exceeded
audit: audit_backlog=65 > audit_backlog_limit=64
```
*Real run, user_exec rule from lesson 8 loaded, kernel 6.12. With failure 1 the only traces are the counter and a rate-limited kernel message (so dmesg shows only the first losses, audit_lost=3). The wait time was set to 0 so the loop would not stall; by default the kernel waits for room.*

**Animation: Simplified queue model: seconds until a full backlog during a burst**
1. A toy model: records arrive faster than auditd drains them, and the backlog absorbs the difference. At 2,000 arriving and 1,500 drained per second, 8,192 slots last 16.4 seconds.
2. With the kernel default of 64 slots the same burst fills the queue in 0.13 seconds. The experiment above was the extreme case: auditd was paused and drained nothing.
3. A bigger backlog buys time, not capacity. If arrival stays above the drain rate the queue fills anyway, so the real fixes are fewer noisy rules and a faster consumer.

**The disk.** auditd's own settings in `auditd.conf(5)` decide what happens as its partition fills: `space_left_action`, `admin_space_left_action`, `disk_full_action` and `disk_error_action` can ignore, log to syslog, rotate, suspend logging, switch to single-user mode, or halt. Ubuntu 24.04's packaged defaults include `max_log_file_action = ROTATE` with `num_logs = 5`, `space_left_action = SYSLOG`, and `SUSPEND` for the admin-space, disk-full and disk-error cases, which means auditd *stops writing* when the disk is full. The manual's guidance for strict environments is the opposite: `single` or `halt` when the disk is full, because "no more audit capability exists".

That is the core trade-off of audit on a fleet: **completeness versus availability**. Panic and halt guarantee nothing happens unrecorded, at the cost of taking production down on a log storm. Most fleets keep printk and suspend, and instead *alert* on the signals of loss.

**Animation: Where audit data is lost, and the signal each loss leaves**
1. Loss point 1: the backlog fills. Signal: the lost counter rises and the kernel logs 'backlog limit exceeded'.
2. Loss point 2: auditd is stopped or killed. Root can do this. Signal: no audit records from that host, and an exec of auditctl or kill seen just before.
3. Loss point 3: the disk fills and auditd suspends, or someone deletes audit.log. Records already shipped off the host survive.
4. Defend the pipeline itself: collect auditctl -s lost values, alert when a host goes quiet, and forward continuously so deletion on the host does not erase the record.

**Attackers know this too.** MITRE ATT&CK's entry for TeamTNT, a cryptomining group you will meet in lesson 15, records that it "removed system logs from /var/log/syslog" and "cleared command history with history -c". ATT&CK files clearing Linux system logs under T1685.006, Clear Linux or Mac System Logs (formerly T1070.002). Local logs are evidence only until the intruder gets root; shipped logs, plus an alert when a host stops sending, are what survive.

> **key:** Size the backlog for bursts (8192 is the packaged default on Ubuntu), choose the failure and disk actions deliberately (availability versus completeness), ship records off the host continuously, and alert on lost > 0 and on hosts that go silent.

**Quiz:** `auditctl -s` on a busy host shows `lost 18402` and `failure 1`. What happened?
A. auditd lost its configuration file
B. 18402 rules failed to load
C. An attacker set -e 2
D. The kernel backlog filled at some point and the kernel dropped records, writing only a kernel log message because the failure mode is printk

*Answer:* D. The kernel backlog filled at some point and the kernel dropped records, writing only a kernel log message because the failure mode is printk. lost counts records discarded because the kernel queue overflowed (or similar critical errors). With failure 1 the kernel prints a message and continues. Find the noisy rule, raise the backlog, or speed up the consumer.

**Quiz:** A bank's audit requirement says no security-relevant action may happen unrecorded. Which settings match that requirement, and what is the cost?
A. -f 0 and disk_full_action = ignore; no cost
B. -f 1 and disk_full_action = suspend; the host may halt
C. -f 2 and disk_full_action = halt; the host stops (panic or halt) rather than run unaudited, so a log storm becomes an outage
D. -e 0; audit is temporarily disabled

*Answer:* C. -f 2 and disk_full_action = halt; the host stops (panic or halt) rather than run unaudited, so a log storm becomes an outage. Panic on audit failure and halt on a full disk guarantee nothing runs unrecorded, which is what the manual suggests for secure environments. The price is availability, so pair them with generous disk, rotation and alerting on space_left.

## Lesson 10: eBPF: small verified programs that watch the kernel from inside

Audit gives you fixed record types, filtered by a fixed rule language, delivered through one queue. Modern Linux sensors mostly use **eBPF** instead. The eBPF project describes it as technology that can "run sandboxed programs in a privileged context such as the operating system kernel", extending the kernel "without requiring to change kernel source code or load kernel modules". BPF originally stood for **Berkeley Packet Filter** (the e in eBPF is for extended), a mechanism for filtering network packets; the eBPF site says that now that eBPF does far more, "the acronym no longer makes sense" and eBPF is a name in its own right.

The idea in one sentence: you write a small function, the kernel checks it is safe, and then runs it every time a chosen event happens, inside the kernel, with access to the kernel's own view of that event.

**Animation: Loading and running one eBPF program**
1. The sensor compiles a small program to eBPF bytecode and loads it with the bpf() system call. Only root or a process with CAP_BPF (plus CAP_PERFMON for tracing programs) may do this, unless unprivileged eBPF is enabled.
2. The verifier walks every path: the program must always finish and must not touch memory it is not allowed to. Then the JIT compiler turns it into machine code.
3. The program is attached to a hook: a tracepoint, a kprobe on a kernel function, an LSM hook, or a network event.
4. Each time the event fires, the program runs in the kernel, filters, and writes only what matters into a map or ring buffer that the sensor reads.

**The parts, from the eBPF documentation.**

- **Hooks.** Programs are event-driven. Predefined hooks include system calls, function entry and exit, kernel **tracepoints** (stable, named instrumentation points), and network events. Where none exists you can create a **kprobe** (a kernel probe on almost any kernel function) or a **uprobe** (the same for a user program). The kernel also offers **LSM BPF** programs attached to Linux Security Module hooks, which can not only observe a check but return an error such as `-EPERM` to deny it.
- **Verifier.** Every program passes it. Programs must run to completion (loops only if bounded) and stay within a complexity limit. The docs stress it is "a safety tool, checking that programs are safe to run. It is not a security tool inspecting what the programs are doing."
- **JIT.** A just-in-time compiler turns bytecode into native instructions, so programs run about as fast as kernel code.
- **Maps.** Shared data structures, readable from both the program and user space; this is how events and counters leave the kernel.

**A real tracer in four lines.** bpftrace is a high-level tracing language for eBPF, inspired by awk and C. This program attaches to the `sched_process_exec` tracepoint, which fires whenever a process successfully starts a new program, and prints who ran what. Note `su` at uid 0: the demo shell was already root, as in lesson 7. bpftrace's `uid` is the real user id, so a setuid program started by alice would still show 1001 here; only its effective uid becomes 0.

```
$ cat exec.bt
tracepoint:sched:sched_process_exec
{
  printf("uid=%d pid=%d comm=%s file=%s\n", uid, pid, comm, str(args->filename));
}
$ bpftrace exec.bt          # in another shell: su alice -c "id; cat /etc/hostname"
Attaching 1 probe...
uid=0 pid=66631 comm=su file=/usr/bin/su
uid=1001 pid=66632 comm=sh file=/bin/sh
uid=1001 pid=66633 comm=id file=/usr/bin/id
uid=1001 pid=66634 comm=cat file=/usr/bin/cat
```
*Real run: bpftrace 0.20.2, kernel 6.12 (arm64), privileged container. Lines from the container runtime were filtered out.*

**Why sensors moved here.** Compared with audit, the filtering runs *inside* the kernel on the kernel's own data structures, so a sensor sends user space only the events it wants, with richer context (container, parent chain, file paths). [Microsoft documents this move](https://learn.microsoft.com/en-us/defender-endpoint/linux-support-ebpf) for Defender for Endpoint on Linux: its eBPF sensor replaced auditd as the supplementary event source, citing performance, stability and less "AuditD-related log noise", and since agent version 101.2408.0000 auditd is no longer supported for that role.

**And why defenders watch eBPF too.** Root can load eBPF programs, so an intruder with root can as well, and the verifier will not judge their intent. Record every program load: `bpf()` command 5 is `BPF_PROG_LOAD` (in the kernel's `enum bpf_cmd`), and an audit rule can match on it.

```
$ auditctl -a always,exit -F arch=b64 -S bpf -F a0=5 -k bpf_prog_load
$ bpftrace -e 'tracepoint:sched:sched_process_exec { @[comm] = count(); }'   # root, login uid alice
$ ausearch -k bpf_prog_load -i | grep '^type=SYSCALL'
type=SYSCALL ... : arch=aarch64 syscall=bpf success=yes exit=3 a0=BPF_PROG_LOAD ...
  auid=alice uid=root ... comm=bpftrace exe=/usr/bin/bpftrace key=bpf_prog_load
... (3 program loads in total for this one-liner)
```
*Real run. a0 is the first argument of bpf(), the command. bpftrace also made over a hundred other bpf() calls (maps, BTF (BPF Type Format) type data, feature probes), which is why this rule filters on a0=5.*

> **tip:** Two hardening knobs from the prereq course matter here: `kernel.unprivileged_bpf_disabled` keeps eBPF a root-only tool, and lockdown integrity mode (lesson 6) still lets your sensors attach kprobes while blocking BPF writes to user memory.

> **key:** eBPF lets a verified program run at a kernel hook and filter events in the kernel. That makes it the basis of modern Linux sensors. The verifier checks safety, not intent, so treat every BPF program load as a security event.

**Quiz:** What does the eBPF verifier guarantee about a program?
A. That it is not malicious
B. That it is signed by the kernel vendor
C. That it only reads, never writes
D. That it will finish and only access memory it is allowed to

*Answer:* D. That it will finish and only access memory it is allowed to. The documentation is explicit: the verifier is a safety tool, not a security tool. A program that safely reports every password typed would pass it. Who may load programs is controlled by CAP_BPF, root and unprivileged_bpf_disabled. Verifier bugs have allowed kernel exploits, one more reason to keep unprivileged BPF off.

**Quiz:** Why do EDR vendors prefer eBPF sensors over reading auditd output?
A. eBPF works without root
B. Filtering runs in the kernel close to the event, so fewer, richer events reach user space, without a kernel module
C. Audit cannot record execve
D. eBPF programs cannot be detected

*Answer:* B. Filtering runs in the kernel close to the event, so fewer, richer events reach user space, without a kernel module. In-kernel filtering cuts the volume that crosses into user space and gives access to kernel context; no custom module is needed. Audit can record execve fine (lesson 8), and eBPF loads are visible, as the audit rule above shows.

## Lesson 11: Falco: turning the system call stream into alerts

eBPF gives you raw events. A detection tool adds the rules. **Falco** is "a cloud native security tool that provides runtime security across hosts, containers, Kubernetes, and cloud environments", originally created by the company Sysdig and now a graduated project of the **CNCF** (Cloud Native Computing Foundation): [accepted on 10 October 2018, graduated on 29 February 2024](https://www.cncf.io/projects/falco/). Its docs summarise what it does in three steps: parse Linux system calls from the kernel at runtime, assert the stream against a rules engine, alert when a rule is violated.

To collect events Falco loads a **driver**. The default is the **modern eBPF probe**; a kernel module is the alternative. Falco keeps state about processes, open files and containers, so a rule about a single `openat` call can also ask about the process's parent, its container image and its login uid.

**Animation: One event through Falco: cat /etc/shadow in a container**
1. cat opens /etc/shadow for reading. The probe copies the event out of the kernel into a ring buffer.
2. Falco adds context it has been tracking: which container (lht22, image ubuntu:22.04), the parent process, the login uid.
3. The rule Read sensitive file untrusted asks: is it an open for read, is the file sensitive, and is the program not on a trusted list? All true.
4. Falco prints the rule's output with fields filled in, at priority Warning, and sends it on. Nothing was blocked: Falco detects, it does not enforce.

**A rule is YAML.** It has at least `rule` (a name), `desc`, `condition` (a Boolean expression over event fields), `output` (the alert text with `%field` placeholders) and `priority`. Two helpers keep conditions readable: a **macro** is a named, reusable piece of condition, and a **list** is a named set of values. Here is the real default rule from Falco 0.45.2, shortened.

```
- macro: open_read
  condition: (evt.type in (open,openat,openat2) and evt.is_open_read=true
              and fd.typechar='f' and fd.num>=0)

- list: sensitive_file_names
  items: [/etc/shadow, /etc/sudoers, /etc/pam.conf, /etc/security/pwquality.conf]

- macro: sensitive_files
  condition: >
    (fd.name in (sensitive_file_names) or
      fd.directory in (/etc/sudoers.d, /etc/pam.d))

- rule: Read sensitive file untrusted
  condition: >
    open_read
    and sensitive_files
    and proc_name_exists
    and not proc.name in (user_mgmt_binaries, userexec_binaries, package_mgmt_binaries,
     cron_binaries, read_sensitive_file_binaries, shell_binaries, hids_binaries, ...)
    and not ansible_running_python
    ...
  output: Sensitive file opened for reading by non-trusted program | file=%fd.name
    ... user=%user.name user_loginuid=%user.loginuid process=%proc.name
    parent=%proc.pname command=%proc.cmdline terminal=%proc.tty
  priority: WARNING
  tags: [maturity_stable, host, container, filesystem, mitre_credential_access, T1555]
```
*From /etc/falco/falco_rules.yaml in the falcosecurity/falco image. Most of the condition is exclusions for programs that legitimately read these files.*

```
$ docker exec lht22 cat /etc/shadow > /dev/null
Warning Sensitive file opened for reading by non-trusted program | file=/etc/shadow
  gparent=initd ... evt_type=openat user=root user_uid=0 user_loginuid=-1 process=cat
  proc_exepath=/usr/bin/cat parent=containerd-shim command=cat /etc/shadow terminal=0
  container_id=58f0189c5a62 container_name=lht22 container_image_repository=ubuntu
  container_image_tag=22.04 ...
```
*Real alert from Falco 0.45.2 with the modern eBPF probe on kernel 6.12 (timestamp removed, wrapped).*

**Writing your own.** Default rules cover common patterns; your fleet's persistence paths deserve rules of their own. This rule fires when anything other than the package manager or systemctl writes a file under `/etc/systemd/system`, the location used by ATT&CK T1543.002. It was loaded from `/etc/falco/rules.d/` and triggered for real. The condition's `not proc.name in (unit_writer_binaries)` is an **allowlist**: it trades a blind spot (an attacker who uses `systemctl edit`) for less noise, and you should know you made that trade.

```
- list: unit_writer_binaries
  items: [dpkg, rpm, systemctl, apt, dnf]

- rule: Unit file written outside package manager
  desc: A process wrote a file under /etc/systemd/system (ATT&CK T1543.002).
  condition: >
    evt.type in (open, openat, openat2) and evt.is_open_write=true
    and fd.typechar='f'
    and fd.name startswith /etc/systemd/system/
    and not proc.name in (unit_writer_binaries)
  output: >
    Unit file written | file=%fd.name process=%proc.name
    command=%proc.cmdline parent=%proc.pname user=%user.name
    loginuid=%user.loginuid container=%container.name
  priority: WARNING
  tags: [host, container, persistence, T1543.002]

# triggered by: cp /tmp/updater.service /etc/systemd/system/updater.service
Warning Unit file written | file=/etc/systemd/system/updater.service process=cp
  command=cp /tmp/updater.service /etc/systemd/system/updater.service parent=bash
  user=root loginuid=-1 container=lht22 ...
```
*Real rule and alert (the desc was shortened to one line here).*

**Noise is the real enemy.** During the same session the default rule *Drop and execute new binary in container*, at priority Critical, fired every time `auditctl` ran in the lab container, because auditd had been installed after the container started, so the binary was not part of the image. For a production container that pattern is a classic sign of an intruder; for a lab or debugging container it is normal. The rule's own description says so and suggests an allowlist of images. Tuning per environment, as in Logging and detection engineering, is part of running Falco.

> **warn:** Falco watches system calls. In April 2025 the security company ARMO showed a proof-of-concept rootkit that does its file and network work through io_uring (lesson 6), and reported Falco's default rules did not see it. Lesson 13 covers what that means for every syscall-based sensor.

> **key:** Falco = driver (modern eBPF by default) + state + YAML rules (condition, output, priority, macros, lists). It detects, it does not block. Every exclusion you add is a deliberate blind spot; write it down.

**Quiz:** A Falco rule condition ends with `and not proc.name in (backup_tools)`. An attacker copies their tool to /tmp/rsync and runs it. What happens?
A. Falco blocks the process
B. The rule still fires because Falco checks file hashes
C. If rsync is in backup_tools, the rule is skipped: proc.name is just the program name, which the attacker chose
D. Falco crashes

*Answer:* C. If rsync is in backup_tools, the rule is skipped: proc.name is just the program name, which the attacker chose. Name-based allowlists match whatever name the process has. Prefer stronger fields where possible (proc.exepath, container image, parent), and accept that every exclusion is a potential hiding place.

**Quiz:** What is the role of a Falco macro?
A. It runs a shell command when a rule fires
B. It is a named, reusable piece of a condition, such as open_read, so rules stay short and consistent
C. It loads the kernel driver
D. It sets the alert priority

*Answer:* B. It is a named, reusable piece of a condition, such as open_read, so rules stay short and consistent. Macros are condition fragments referenced by name; lists are named sets of values. Both let many rules share one definition, so fixing a macro fixes every rule that uses it.

## Lesson 12: Tetragon: filtering and enforcing inside the kernel

Falco moves every interesting event to user space and decides there. **Tetragon**, part of the Cilium project (an open-source, eBPF-based networking, observability and security project), takes the other approach: it "applies policy and filtering directly in eBPF in the kernel", sending only matching events to its agent, and it can act in the kernel before the operation completes. Its docs list process execution, system call activity and I/O (file and network access) as what it detects, with Kubernetes awareness when run in a cluster.

You describe what to watch in a **TracingPolicy**, a YAML document naming a hook (here a kprobe on a kernel function), the arguments to capture, and **selectors**: filters on those arguments, plus **actions** to take on a match.

```
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "shadow-read-block"
spec:
  kprobes:
  - call: "security_file_permission"
    syscall: false
    args:
    - index: 0
      type: "file"   # struct file *: Tetragon resolves the path
    - index: 1
      type: "int"    # requested access: 4 is MAY_READ
    selectors:
    - matchArgs:
      - index: 0
        operator: "Equal"
        values:
        - "/etc/shadow"
      - index: 1
        operator: "Equal"
        values:
        - "4"
      matchActions:
      - action: Sigkill
```
*Written for this course from the structure of Tetragon's file_monitoring_enforce.yaml example, narrowed to one file. security_file_permission is the kernel's LSM hook for file reads and writes.*

**Why hook `security_file_permission` and not the `openat` system call?** This LSM hook runs deeper in the kernel, on the kernel's own file object, after the path has already been resolved. System call arguments are pointers into the calling program's memory; [Tetragon's overview warns](https://tetragon.io/docs/overview/) that syscall tracing can see data that is "incorrectly read, maliciously altered by attackers, or missing", which is the TOCTOU (time of check to time of use) race you met in the prereq course. Hooking deeper avoids it.

This policy was run for real with Tetragon v1.8.0 in Docker, with two reads tried from a container.

**Animation: The policy in action (real run)**
1. cat asks to read /etc/shadow. The kernel calls security_file_permission with the file and MAY_READ (4).
2. Tetragon's eBPF program at the hook compares both arguments in the kernel. Both match the selector, so the Sigkill action fires.
3. The event goes to the agent with the action recorded. In the shell, cat died with status 137 (128 + 9, the SIGKILL signal number).
4. head reads /etc/passwd. The path does not match, the program filters it out in the kernel, and nothing is sent at all.

```
$ docker exec lht22 bash -c 'cat /etc/shadow > /dev/null; echo "cat exit=$?"; \
                             head -c 10 /etc/passwd > /dev/null; echo "head exit=$?"'
bash: line 1:  3096 Killed                  cat /etc/shadow > /dev/null
cat exit=137
head exit=0

$ docker exec tetragon tetra getevents        # one event, shortened
{"process_kprobe": {
   "process": {"pid": 70701, "uid": 0, "binary": "/usr/bin/cat",
               "arguments": "/etc/shadow", "auid": 4294967295,
               "docker": "58f0189c5a622a06b86616103508c74", ...},
   "parent":  {"binary": "/usr/bin/bash", ...},
   "function_name": "security_file_permission",
   "args": [{"file_arg": {"path": "/etc/shadow", "permission": "-rw-r-----"}},
            {"int_arg": 4}],
   "action": "KPROBE_ACTION_SIGKILL",
   "policy_name": "shadow-read-block"},
 "time": "2026-11-23T05:38:18.432027013Z"}
```
*Real run: Tetragon v1.8.0, kernel 6.12 (arm64). The JSON is a real event, trimmed and reformatted.*

**What Sigkill does and does not guarantee.** Tetragon's enforcement docs describe two mechanisms. **Override** changes a function's return value so the operation never runs and the caller gets an error; only system calls and security check functions allow it. **Signals** such as SIGKILL terminate the process synchronously, but "sending a SIGKILL signal does not always stop the operation": the docs give the example that a SIGKILL during `write()` does not guarantee the data is not written. To be sure the operation does not complete, combine Sigkill with Override.

Enforcement in the kernel is powerful and blunt. A policy typo can kill your own services across the fleet, so the usual path is to run a policy in observe-only mode (no action), read what it would have hit, and only then add actions.

> **warn:** A kprobe policy depends on a kernel function name and its arguments, which are not a stable interface and can change between kernel versions. Test policies against every kernel version in your fleet, and watch for the policy failing to load after a kernel update.

> **key:** Tetragon filters in the kernel and can act there. Hook LSM functions such as security_file_permission rather than raw system call arguments, start in observe mode, and pair Sigkill with Override when the operation itself must not happen.

**Quiz:** A Tetragon policy sends Sigkill when a process writes to /etc/passwd via a hook on the write path. An analyst says the file can no longer be modified. What is the gap?
A. Tetragon cannot watch /etc
B. Sigkill only works in Kubernetes
C. The write is blocked but no event is generated
D. SIGKILL ends the process, but per the docs it does not guarantee the write did not happen; add Override to make the call fail

*Answer:* D. SIGKILL ends the process, but per the docs it does not guarantee the write did not happen; add Override to make the call fail. The enforcement docs are explicit: a SIGKILL during write() does not guarantee the data is not written. Override makes the checked function return an error so the operation is not performed.

**Quiz:** Why does a sensor hook security_file_permission rather than reading the file name from the openat() system call arguments?
A. openat() cannot be traced
B. The hook sees the kernel's resolved file, which user space cannot change after the check, avoiding TOCTOU races on syscall arguments
C. security_file_permission runs in user space
D. It is faster to write in YAML

*Answer:* B. The hook sees the kernel's resolved file, which user space cannot change after the check, avoiding TOCTOU races on syscall arguments. Syscall arguments live in user memory and can be changed between when a sensor reads them and when the kernel uses them. The LSM hook runs on the kernel's own file object.

## Lesson 13: Linux EDR and fleet telemetry: what sensors see and miss

An **EDR** (endpoint detection and response) agent, as Logging and detection engineering defined it, records process, file and network activity on a host and can isolate it. On Linux, EDR products and open tools are built from the parts you have now seen:

- **Audit-based**: rules in the kernel audit system, records read from auditd or directly from the netlink socket.
- **eBPF-based**: programs at tracepoints, kprobes and LSM hooks (Falco, Tetragon, and Microsoft Defender for Endpoint on Linux since it dropped auditd).

- **Kernel modules**: the older approach, with full access and full crash risk, and blocked by lockdown unless signed.
- **Query-based**: **osquery** "[exposes an operating system as a high-performance relational database](https://osquery.readthedocs.io/en/stable/)", so you can ask SQL questions such as which processes listen on which ports. For a continuous event stream it can use either the audit system or, on kernels 4.18 and newer, BPF.

Whatever the product, the questions are the same: what does it see, what does it miss, and what happens when an intruder with root goes after it.

**Blind spot 1: work that makes no system call.** io_uring lets a program queue file and network operations in a ring buffer shared with the kernel instead of calling `openat`, `connect` and so on one by one. In April 2025 ARMO published a proof-of-concept rootkit, Curing, that works entirely through io_uring. ARMO reported that Falco's rules, which rely on system call hooks, were "completely blind" to it, and that Microsoft Defender for Endpoint missed its test actions whether or not io_uring was used (only its file integrity monitoring flagged file changes, either way), while Tetragon could catch it only with policies on kprobes or LSM hooks rather than system calls. ARMO added that the Falco maintainers were working on a plugin for LSM hooks.

Defences, all from sources in this course: hook LSM functions or kernel functions below the system call layer (lesson 12); add audit's `io_uring` filter list, which `audit.rules(7)` documents (`-a always,io_uring -S openat,openat2 -F key=access`); and where workloads do not need io_uring, set `kernel.io_uring_disabled` (lesson 6).

**Blind spot 2: lies told in user space.** A **userland rootkit** hides by hooking library functions inside processes, for example through `/etc/ld.so.preload`, so `ps`, `ls` and `netstat` on the infected host stop showing its files, processes and sockets. Anything that asks through those hooked functions is fooled; a sensor reading the kernel's own data is not. Lesson 14 shows a real one.

**Blind spot 3: the sensor itself.** An intruder with root can stop, uninstall or blind agents. MITRE ATT&CK records that TeamTNT "disabled and uninstalled security tools such as Alibaba, Tencent, and BMC cloud monitoring agents" and searched running processes for their names first. The defender's answer is off-host: alert when a host stops sending, and treat an agent stop that is not part of a change as an incident.

**Animation: Which sensor sees what (1 yes, 0.5 with extra rules, 0 no)**
1. Simplified, from this course's sources and test runs. Every kernel-side sensor records ordinary execs and file writes made through system calls.
2. io_uring: Falco's syscall rules missed ARMO's rootkit; LSM or kprobe hooks see the operation; audit needs its separate io_uring rules.
3. A userland rootkit fools tools that call hooked library functions on the host. Kernel-side sensors never ask those functions.
4. No on-host sensor reports its own death reliably. Only an off-host check, a host that went silent, covers that column.

```
# osquery: ask the fleet a question in SQL (illustrative query)
SELECT p.pid, p.name, p.path, l.port, l.address
FROM listening_ports AS l JOIN processes AS p USING (pid)
WHERE l.port NOT IN (22, 443);

# audit: watch io_uring file opens too (syntax from audit.rules(7))
-a always,io_uring -S openat,openat2 -F key=access

# kernel: refuse new io_uring instances where nothing needs them (kernel sysctl docs)
kernel.io_uring_disabled = 2
```
*Three layers for the blind spots above. io_uring_disabled = 2 fails io_uring_setup() for every process; 1 allows only privileged processes or members of io_uring_group.*

> **warn:** Do not set kernel.io_uring_disabled fleet-wide without checking workloads: io_uring exists for performance, and some of your workloads may use it. This is a tailoring decision per host class (lesson 4).

> **key:** Every sensor has a layer it watches and layers it cannot. Syscall hooks miss io_uring; host tools miss userland rootkits; nothing on the host reliably reports its own removal. Combine kernel-side sensors at LSM or kprobe level with off-host silence alerts.

**Quiz:** A host has a userland rootkit that hooks libc to hide a process. Which source still shows that process?
A. ps run in an SSH session on that host
B. ls /proc in an SSH session on that host
C. netstat on that host
D. An eBPF sensor recording sched_process_exec in the kernel

*Answer:* D. An eBPF sensor recording sched_process_exec in the kernel. The hooked library lies to programs that call it, and shells spawned on the host are injected. The eBPF program reads kernel events, which the userland hooks never touch.

**Quiz:** Your Falco deployment uses only default syscall rules. What does ARMO's 2025 io_uring research imply?
A. Falco is useless and should be removed
B. io_uring is only available on Windows
C. File and network operations done entirely through io_uring may produce no alert; add coverage below the syscall layer or restrict io_uring
D. Falco blocks io_uring by default

*Answer:* C. File and network operations done entirely through io_uring may produce no alert; add coverage below the syscall layer or restrict io_uring. Operations submitted through io_uring do not pass through the syscall hooks those rules use. Mitigate with LSM or kprobe hooks, audit's io_uring rules, or io_uring_disabled where workloads allow.

**Quiz:** Which single control best covers an intruder who stops your EDR agent with root?
A. An off-host alert when a host stops sending telemetry, plus a rule for agent stop events while they still flow
B. A longer audit backlog
C. Raising the Falco priority to Critical
D. Running the agent with ProtectSystem=strict

*Answer:* A. An off-host alert when a host stops sending telemetry, plus a rule for agent stop events while they still flow. Once the agent is stopped, the host reports nothing, so detection must come from outside: the SIEM notices the silence. TeamTNT's documented behaviour (disabling cloud monitoring agents) is why this matters.

## Lesson 14: Case: Ebury, an SSH backdoor on 400,000 servers over 15 years

**Ebury** is "the OpenSSH backdoor and credential stealer" that ESET, a Slovak security company, has tracked for over a decade. In 2014 ESET described it in a paper called Operation Windigo; on 14 May 2024 its researcher Marc-Etienne M.Léveillé published a follow-up, [*Ebury is alive but unseen*](https://web-assets.esetstatic.com/wls/en/papers/white-papers/ebury-is-alive-but-unseen.pdf). Its numbers explain why it belongs in a fleet course:

- About **400,000** servers compromised since 2009, nearly all Linux (the total includes roughly 400 FreeBSD and a dozen OpenBSD and SunOS servers), and more than 100,000 still compromised as of late 2023. The count comes from the operators' own records of hosts they compromised, which ESET obtained.

- One 2019 incident at a large US hosting provider covered about 2,500 physical and 60,000 virtual servers, all built the same way, so the same malware worked everywhere.
- ESET rented a server from a provider it believed was compromised and logged in once with the provider's root password; seven days later Ebury 1.8.2 was installed.

Installing Ebury requires root. Everything interesting is how the operators got root, and how they stayed invisible once there.

**How it spreads (ESET 2024).**

- **Credential reuse.** On each compromised host the operators collect `known_hosts` files (servers this host connected to) and `wtmp` login records (who connected in), then try the stolen passwords and keys on those related servers. Of 4.8 million `known_hosts` entries collected, about 2 million had hashed host names (OpenSSH's `HashKnownHosts` option); about 40% of those, roughly 800,000, were guessed or brute forced.
- **Hosting providers.** With access to a provider's infrastructure they installed Ebury on servers rented to customers, with no warning to the customers.
- **Adversary in the middle.** From compromised servers in a data centre they used ARP spoofing (from Network attacks and defences) against servers on the same segment to capture SSH credentials; more than 200 servers were targeted in 2023, including Bitcoin and Ethereum nodes.
- **Exploits.** In November 2020 they exploited Control Web Panel (a server admin web panel) via what became CVE-2021-45467 (a pre-auth file inclusion bug), and used Dirty COW (CVE-2016-5195) to gain root.

**Animation: Where Ebury hides: one repointed link in sshd's dependencies**
1. Per ESET, libkeyutils.so.1 is a dependency of libkrb5, which both the OpenSSH client and server load. Normally the link points at the packaged library.
2. The most common technique: drop a malicious copy next to the real one (ESET's example ends in .2) and repoint the link. It contains keyutils plus the Ebury payload.
3. Since version 1.6 Ebury injects itself with LD_PRELOAD (a variable that makes the loader load a library first) into shells spawned through the compromised sshd, hooking libc so files, processes, sockets and even memory maps are hidden.
4. ESET's advice: check from an untampered session. systemd-run -S (systemd 240 or newer) starts a shell whose parent is PID 1, which Ebury is not in.

**What an investigator on that host sees.** If you SSH in to check, your shell is a child of the infected sshd, so the rootkit is in your shell too: `ls` hides the extra library, `ps` hides the Ebury process. ESET lists ways to get a clean view: `systemd-run -S`, a physical or virtual console that does not go through OpenSSH, or (specific to Ebury) setting certain environment variables that make it stand down. Version 1.8, first seen late 2023, added new obfuscation, a new domain generation algorithm (DGA: code that computes fresh server domain names over time, so blocking one name does not cut contact) and a better userland rootkit; ESET notes its own detection script may already be outdated and publishes a more generic detector and indicators on GitHub.

**A fleet check that does not trust the library.** Package verification alone is not enough. In a lab container, the link was repointed to an unowned copy of the real library (no malware involved) and the package manager was asked.

```
# lab container: copy the real library, repoint the link (simulates the layout only)
$ ls -l /usr/lib/aarch64-linux-gnu/libkeyutils.so.1*
lrwxrwxrwx 1 root root    18 Nov 23 06:03 libkeyutils.so.1 -> libkeyutils.so.1.2
-rw-r--r-- 1 root root 67432 Apr  8  2024 libkeyutils.so.1.10
-rw-r--r-- 1 root root 67432 Nov 23 06:03 libkeyutils.so.1.2

$ dpkg --verify libkeyutils1; echo "verify exit=$?"
verify exit=0                        # no warning, yet the packaged link was repointed:
                                     # dpkg --verify checks file contents, not links

$ dpkg -S "$(readlink -f /usr/lib/aarch64-linux-gnu/libkeyutils.so.1)"
dpkg-query: no path found matching pattern /usr/lib/aarch64-linux-gnu/libkeyutils.so.1.2
                                     # the library actually loaded belongs to no package
```
*Real run on Ubuntu 24.04 (arm64), restored afterwards. On x86-64 the directory is /usr/lib/x86_64-linux-gnu. Run such checks from a clean session, or better, off the host against a disk snapshot.*

**Defender view, mapped to this course.**

- **Prevent.** SSH keys generated on the administrator's own trusted machine instead of provider-supplied root passwords, and MFA for SSH; ESET notes MFA "still isn't widely adopted for SSH" and needs third-party PAM modules. Patch (Dirty COW, CWP). Limit who can reach SSH. An immutable `/usr` (lesson 18) would refuse the dropped library outright.
- **Detect.** An audit watch on library directories or a Falco or Tetragon rule on writes under `/usr/lib` catches the drop; kernel-side exec and file events are not filtered by the userland rootkit (lesson 13). Fleet queries for "loaded library not owned by any package" and file integrity monitoring (AIDE, in the CIS benchmarks) catch the persistence.
- **Respond.** ESET is blunt: "a complete reinstallation is necessary", without reusing any keys or credentials from the server, and all credentials on it, encrypted or not, "must be regarded as compromised". Do not log in from the compromised host to anything else.

> **key:** Ebury spread by reusing credentials found on compromised hosts, hid in one repointed library link, and lied to every shell started through sshd. Check from below the lie (kernel sensors, clean sessions, off-host snapshots), verify ownership of what is loaded, not just package checksums, and rebuild rather than clean.

**Quiz:** You SSH into a suspected Ebury host and `ls -l /usr/lib/x86_64-linux-gnu/libkeyutils*` shows only the normal files. Why is that not reassuring?
A. Your shell was spawned by the possibly infected sshd, and Ebury's userland rootkit hooks libc in such shells to hide its files
B. ls cannot list symbolic links
C. Ebury only runs on FreeBSD
D. libkeyutils is not used by OpenSSH

*Answer:* A. Your shell was spawned by the possibly infected sshd, and Ebury's userland rootkit hooks libc in such shells to hide its files. ESET documents that Ebury injects into shells spawned through the compromised OpenSSH server and hides its file, process and socket. Use systemd-run -S, a console, or an off-host check.

**Quiz:** In the lab run, `dpkg --verify libkeyutils1` exited 0 while the loaded library belonged to no package. What does that teach?
A. dpkg is broken
B. The attack is impossible on Debian-based systems
C. Symbolic links are always safe
D. Checksum verification only covers files the package owns; an extra file plus a repointed link needs an ownership check of what is actually loaded

*Answer:* D. Checksum verification only covers files the package owns; an extra file plus a repointed link needs an ownership check of what is actually loaded. dpkg --verify only checksums the contents of the package's regular files. The repointed link is a package file, but dpkg does not check link targets, and the added .2 file belongs to no package, so nothing is flagged. (rpm -V does report a changed link.) Asking which package owns the resolved target (dpkg -S, rpm -qf) exposes it.

**Quiz:** After confirming Ebury on a server, what does ESET recommend?
A. Delete the malicious library and reboot
B. Rotate only the root password
C. Reinstall completely and treat every credential and key that was on the server as compromised
D. Run the detection script daily from then on

*Answer:* C. Reinstall completely and treat every credential and key that was on the server as compromised. ESET says a complete reinstallation is necessary, without reusing keys or credentials from the server. Cleaning in place leaves the stolen credentials valid and other persistence possibly in place.

## Lesson 15: Case: Kinsing and TeamTNT, cryptominers on exposed Linux hosts

Most Linux intrusions in the cloud are not spies; they are **cryptojacking**: running a cryptocurrency miner on someone else's machines. The money comes from CPU time, so the attackers want many hosts, quickly, and to stay on them. Two long-running groups show the whole pattern, and every step leaves a signal you have learned to collect.

**TeamTNT.** CERT-EU, the computer emergency response team for the EU's institutions, [summarised the August 2020 disclosure in a threat memo](https://cert.europa.eu/static/MEMO/2020/TLP-WHITE-CERT-EU-THREAT-MEMO-Cryptominer-steals-AWS-credentials-v1.0.pdf) dated 19 August 2020: a worm of the same name as the group behind it targeted AWS, Docker and Kubernetes, stole AWS credentials (which the AWS command-line tool stores unencrypted), reused them to spread, scanned for unsecured Docker instances, and installed the XMRig miner for the Monero cryptocurrency on at least 119 systems, including Jenkins servers (Jenkins automates software builds). [In 2021 Trend Micro found a script](https://www.trendmicro.com/en_us/research/21/c/teamtnt-continues-attack-on-the-cloud--targets-aws-credentials.html) of theirs that collected credentials from the AWS instance metadata service (an address inside each cloud VM that hands it data about itself, including temporary credentials); it counted over 4,000 infected instances, about 5% of them holding AWS customer information.

**What TeamTNT did on a host**, from its MITRE ATT&CK group entry (G0139): created a system service to run the miner via systemctl, added RSA keys to `authorized_keys`, created local privileged users, used libprocesshider to modify `/etc/ld.so.preload` and the open-source Diamorphine rootkit to hide mining, modified permissions on binaries with `chattr`, disabled iptables, removed `/var/log/syslog`, cleared shell history with `history -c`, searched for and uninstalled cloud monitoring agents, killed rival miners, and queried the instance metadata service for credentials.

**Kinsing.** Microsoft Defender for Cloud researchers wrote in January 2023 that Kinsing's two most common ways into Kubernetes clusters were **vulnerable images** (exploited applications included PHPUnit, Liferay, WebLogic and WordPress; one campaign scanned for WebLogic's default port 7001 and used CVE-2020-14882 and related bugs) and **exposed PostgreSQL** configured with `trust` authentication, which, per the PostgreSQL documentation Microsoft quotes, lets anyone who can connect log in as any database user, even a superuser. On 3 November 2023 the cloud security company Aqua Security [reported](https://www.aquasec.com/blog/loony-tunables-vulnerability-exploited-by-kinsing/) Kinsing attackers manually trying to exploit [Looney Tunables (CVE-2023-4911)](https://nvd.nist.gov/vuln/detail/CVE-2023-4911), a glibc dynamic loader overflow Qualys had disclosed in October that gave root on default Fedora, Ubuntu and Debian installs, and probing the AWS metadata service.

**Animation: One cryptojacking intrusion, and the control that breaks each step**
1. Access: the attack starts at something reachable from the internet. Prevention: no unauthenticated Docker API or database, patched images (lessons 1 to 4).
2. Root: a local privilege escalation or a privileged container. Prevention: patch fleets fast (lesson 16); detection: an exec as root from a web server's process tree (an eBPF sensor sees it; lesson 8's user_exec rule does not, since the auid is unset).
3. Persistence: a unit file, a key, a user. Detection: the persistence and identity audit keys and the Falco unit-file rule from lessons 8 and 11 fire here.
4. Hiding: /etc/ld.so.preload (audit key preload), a rootkit module (blocked by module signing and lockdown, lesson 6), agents killed (off-host silence alert, lesson 13).
5. Mining and theft: sustained CPU, connections to pools, metadata service queries. Spreading: stolen keys used elsewhere. Each step is a second chance to catch it.

```
# Falco default rules (falco_rules.yaml, all tagged maturity_stable) that match steps above
- rule: Clear Log Activities            # truncating log files (O_TRUNC), not rm
- rule: Search Private Keys or Passwords # hunting SSH keys
- rule: Find AWS Credentials            # hunting cloud credentials
- rule: Execution from /dev/shm         # running dropped payloads from memory-backed storage
- rule: Drop and execute new binary in container

# audit keys from lesson 8 that fire on the same steps
-w /etc/systemd/system/ -p wa -k persistence
-w /etc/ld.so.preload -p wa -k preload
-w /etc/passwd -p wa -k identity
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -k modules
```
*Rule names copied from the Falco 0.45.2 default rules file; the audit lines are lesson 8's rule set.*

**Defender view.**

- **Prevent.** Nothing management-related on the internet: Docker's API only on its local socket, PostgreSQL never with `trust` for remote addresses. Patch applications and base images. Apply the CIS baseline, including module signing and lockdown so a rootkit module cannot load.
- **Detect.** Audit keys or Falco and Tetragon rules on persistence paths, `ld.so.preload`, new users, and module loads; alerts on shells or downloads spawned by web servers and databases; Microsoft's alerts for this campaign were "a file was downloaded and executed" patterns. In the cloud, AWS GuardDuty (Amazon's managed threat detection service) has a finding for instance credentials used outside AWS, named by Trend Micro as a TeamTNT defence. And watch for the sensors themselves going quiet.
- **Respond.** Assume every credential on the host was taken (cloud keys, SSH keys, database passwords), rotate them, and rebuild the host from a known-good image rather than removing the miner.

> **warn:** "It is only a miner" is the wrong conclusion. The same access that runs XMRig stole cloud credentials and SSH keys in both cases, and TeamTNT reused them to reach new systems. Treat cryptojacking as a full root compromise.

> **key:** Cryptojacking chains are short and noisy: an exposed service, a root exploit, a service file, a hiding trick, a miner. A hardened, patched baseline breaks the first two steps, and the audit and eBPF rules from this course flag the rest.

**Quiz:** Your Falco alert shows a new file in /etc/systemd/system written by curl's child process on a web server, followed by high CPU. What is the right response?
A. Kill the miner process and close the ticket
B. Raise the Falco priority and keep watching
C. Uninstall Falco to reduce CPU
D. Treat it as a root compromise: isolate, collect evidence off-host, rotate every credential the host held, and rebuild from a known-good image

*Answer:* D. Treat it as a root compromise: isolate, collect evidence off-host, rotate every credential the host held, and rebuild from a known-good image. Writing to /etc/systemd/system needs root, so the attacker had root. Both TeamTNT and Kinsing stole credentials, so cleaning the miner alone leaves them access. Rebuild and rotate.

**Quiz:** Which single prevention would have stopped the Kinsing PostgreSQL route Microsoft described?
A. Disabling io_uring
B. Not exposing the database to the internet and not using `trust` authentication for remote connections
C. Using `trust` authentication only for 0.0.0.0/0
D. Running PostgreSQL with MemoryDenyWriteExecute

*Answer:* B. Not exposing the database to the internet and not using `trust` authentication for remote connections. With trust authentication anyone who can connect is accepted as any user, including superusers. Remove internet exposure and require real authentication; the other options do not touch that door.

## Lesson 16: Patching a fleet: automatic updates, restarts, reboots and rings

Linux for security called updates the single most effective defence on its checklist and showed `apt upgrade` on one host. On a fleet the hard parts are elsewhere: installing an update is not the same as *running* it, reboots cost availability, and a bad update shipped everywhere at once is its own outage.

**Step 1: install automatically.** On Ubuntu, [the unattended-upgrades package is installed by default](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/) and applies security updates "automatically, without user interaction", once per day by default, triggered by the systemd timers `apt-daily.timer` and `apt-daily-upgrade.timer` with a random delay. Its `Allowed-Origins` list decides which repositories count (by default, the release's `-security` pocket). On Fedora and Red Hat systems, [dnf-automatic](https://dnf.readthedocs.io/en/latest/automatic.html) does the same from `dnf-automatic.timer`; `upgrade_type = security` limits it to updates "with an issued security advisory", and `apply_updates` defaults to false, so out of the box it only downloads.

```
# /etc/apt/apt.conf.d/50unattended-upgrades (Ubuntu, excerpt)
Unattended-Upgrade::Allowed-Origins {
        "${distro_id}:${distro_codename}-security";
};
Unattended-Upgrade::Automatic-Reboot "false";        // default
Unattended-Upgrade::Automatic-Reboot-Time "02:30";   // if enabled: when

# /etc/dnf/automatic.conf (Fedora / RHEL)
[commands]
upgrade_type = security
apply_updates = yes
reboot = when-needed      # never (default), when-changed, when-needed
```
*Option names and defaults from Ubuntu's server documentation and the dnf-automatic manual. With reboot = when-needed, the machine reboots only when, for example, the kernel or systemd was upgraded.*

**Step 2: make the new code actually run.** A running program keeps the old library in memory until it restarts. Ubuntu's documentation gives the example directly: after a shared library update, "every running service linked against it keeps using the old version in memory until it is restarted". `needrestart` finds those services; unattended-upgrades calls it, and from Ubuntu 24.04 it restarts affected services automatically by default, except a built-in list of services it never restarts (such as the display manager). `$nrconf{override_rc}` excludes critical services you want to restart yourself. needrestart also detects when the running kernel is older than the installed one.

**Step 3: the kernel.** A new kernel runs only after a reboot. Unattended-upgrades leaves `/var/run/reboot-required` and, if `Automatic-Reboot` is true, reboots at the configured time. **Livepatching** is the alternative for urgent kernel fixes: [per the kernel documentation](https://docs.kernel.org/livepatch/livepatch.html) it redirects calls from a vulnerable function to a fixed one "without a system reboot". It has limits: only functions that can be traced with ftrace (the kernel's built-in function tracer) can be patched, and kprobes in the original function are ignored once calls are redirected, so a sensor probing that function goes quiet. Most fleets livepatch the urgent fix and still reboot in the next window.

**Animation: From advisory to running code on 2,000 hosts (illustrative schedule)**
1. Hour 0: the advisory lands. First question: which hosts have the affected package version? A fleet inventory answers in minutes (lesson 17).
2. Canaries install and restart first. You watch errors and the service's own health checks for a few hours before going wider.
3. Ring 1, then everyone else. Kernel fixes add a reboot inside a maintenance window, staggered so a service never loses all replicas at once.
4. Done means running, not installed: re-run the inventory for package versions, needrestart for stale services, and kernel version against the fixed one.

**Rings, automated.** Fedora CoreOS builds rings into its updater. Its agent, Zincati, takes a `rollout_wariness` value from 0.0 (most eager) to 1.0 (most conservative). [The Zincati docs describe the common setup](https://coreos.github.io/zincati/usage/auto-updates/): a few **canary** nodes at 0.0 that "receive updates as soon as they are available, can afford some downtime, and are specifically monitored in order to detect issues before they start affecting a larger fleet". Reboots can be limited to maintenance windows (the `periodic` strategy) or coordinated across the fleet with a lock manager so only a few nodes restart at once.

```
# /etc/zincati/config.d/51-rollout-wariness.toml   (a canary node)
[identity]
rollout_wariness = 0.0

# /etc/zincati/config.d/55-updates-strategy.toml   (reboot only in weekend windows)
[updates]
strategy = "periodic"
[[updates.periodic.window]]
days = [ "Sat", "Sun" ]
start_time = "22:30"
length_minutes = 60
```
*From the Fedora CoreOS and Zincati documentation (the docs' canary example uses 0.0; their eager example uses 0.001).*

**Cross-reference: the xz-utils backdoor** (Linux for security, "Packages and updates, and the xz-utils backdoor"), seen from the fleet. Two of its signals are fleet signals. *Exposure* was a package question: [CISA's alert advised](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094) downgrading to an uncompromised version "such as XZ Utils 5.4.6 Stable" and hunting for malicious activity, so the first job was a fleet query for xz 5.6.0 and 5.6.1. *Detection* was a performance anomaly: in Andres Freund's report on the oss-security list, a failed SSH login to localhost took 0.807 seconds after the backdoor versus 0.299 before, and logins used "a lot of CPU". A fleet that keeps per-service baselines (login latency, CPU per sshd session) can see that kind of change across thousands of hosts at once; one engineer noticing odd behaviour on a few Debian test installations happened to.

> **warn:** "Installed" is the most common false comfort in patch reports. An OpenSSL fix does nothing for an nginx that keeps running the old library; libraries need service restarts and kernels need reboots or livepatches. Report on what is running.

> **key:** Automate installation (unattended-upgrades, dnf-automatic), automate restarts (needrestart), schedule reboots or livepatch urgent kernel fixes, roll out in rings with canaries, and verify the running version, not the package database.

**Quiz:** A critical OpenSSL fix was installed on every host last night and the dashboard shows 100% patched. Which hosts are still exposed?
A. None: installed means fixed
B. Hosts where services linked to the old library were not restarted, since they still run the old code in memory
C. Only hosts without unattended-upgrades
D. Hosts with livepatch enabled

*Answer:* B. Hosts where services linked to the old library were not restarted, since they still run the old code in memory. A library update takes effect for a process only when it restarts. needrestart exists to find and restart those services. Livepatch is for the kernel, not user-space libraries.

**Quiz:** Why might a team running eBPF sensors still prefer a scheduled reboot to a livepatch for a non-urgent kernel fix?
A. Livepatch requires disabling lockdown
B. Livepatch only works on ARM
C. Per the kernel docs, kprobes in the original function are ignored once calls are redirected, so a sensor probing a patched function can silently stop seeing it
D. Reboots are faster than livepatches

*Answer:* C. Per the kernel docs, kprobes in the original function are ignored once calls are redirected, so a sensor probing a patched function can silently stop seeing it. The livepatch documentation lists this limitation. It is a good reason to livepatch only when the risk demands it and to reboot into the fixed kernel in the next window.

## Lesson 17: Case: regreSSHion across a fleet, from advisory to verified fix

Linux for security explained the bug: regreSSHion (CVE-2024-6387), a signal handler race in OpenSSH's server that Qualys disclosed on 1 July 2024, a regression of a 2006 bug. This lesson is the other half: you run 2,000 Linux hosts and the advisory has just landed. What do you do, in what order, and how do you know you are done?

The facts that drive the decisions, from the primary sources:

- **Affected**: Portable OpenSSH 8.5p1 to 9.7p1 inclusive, on glibc-based Linux; fixed upstream in 9.8p1.

- **Exploitability**: OpenSSH's release notes say exploitation was demonstrated on 32-bit Linux with ASLR (address space layout randomisation, which loads code and data at random addresses) and "under lab conditions, the attack requires on average 6-8 hours of continuous connections up to the maximum the server will accept"; 64-bit was believed possible but not yet demonstrated.
- **Vendor view**: [Red Hat rated it Important](https://access.redhat.com/security/cve/cve-2024-6387), noting attackers "are forced to retry the attack thousands of times", which "generates significant noise providing defenders with an opportunity" to detect. RHEL 9 was the only affected RHEL version; RHEL 6, 7 and 8 shipped older OpenSSH that was never affected.
- **Mitigation**: `LoginGraceTime 0` removes the race but leaves sshd open to connection exhaustion, a denial of service.

**Hour 0 to 1: who is affected?** The trap is version numbers. Distributions **backport** fixes: they patch the old upstream version and bump only their own package revision. Ubuntu's notice USN-6859-1 fixed 22.04 in package `1:8.9p1-3ubuntu0.10`; the upstream part, 8.9p1, sits squarely inside the affected range. A network scanner that keeps only the upstream part of the SSH banner (Qualys's own test target announced itself as `SSH-2.0-OpenSSH_9.2p1 Debian-2+deb12u2`, with the distribution revision after the upstream version) or an inventory that keeps only the upstream version will call patched hosts vulnerable, and a team that learns to ignore those false alarms will also ignore the real ones.

The answer is a package inventory compared with the vendor's fixed versions, using the distribution's own version comparison. The script below did that for a four-host toy inventory; the output is real.

**Animation: Package-aware triage: upstream version versus package version**
1. The fixed versions come from the vendor notice, per release. They are full package versions, epoch and revision included, not upstream versions.
2. For display only, the script strips the epoch (1:) and revision (-3ubuntu0.10) to get the upstream version. Every host here shows a version inside 8.5p1 to 9.7p1.
3. dpkg --compare-versions applies Debian's real ordering rules. api-01's package is at the fixed revision, so it is patched despite its upstream number.
4. api-02 has an older revision of the same upstream version: genuinely vulnerable.
5. All four rows. A scan that keeps only the upstream version would flag four hosts; the package check flags two. Same data, half the work, and no false alarms to train people to ignore.

**Hours 1 to 4: reduce exposure while patches roll.** Two levers that need no new code. Network: SSH that only a bastion or VPN can reach turns "remote unauthenticated" into "remote from three addresses" (Linux for security, lesson on regreSSHion). Configuration: push `LoginGraceTime 0` through your config management to hosts that cannot be patched today, accepting the documented denial-of-service risk; remove it after patching. Because it is a desired-state change, the same playbook reverts it everywhere.

**Hours 4 to 72: patch in rings** (lesson 16), restarting sshd. A package update replaces the binary on disk, and sshd re-executes it for each new connection, but the listener and open sessions keep the old code until the service restarts; restart it anyway.

**Detect while you wait.** Red Hat's point about noise is your detection: thousands of connections that never authenticate. The prereq course counted `Timeout before authentication` lines per host; on a fleet, the SIEM rule is that count per source address per hour, compared with each host's baseline.

```
# Hour 4: did we get everyone? Re-run the inventory, then check what is RUNNING.
$ bash check.sh | grep -c VULNERABLE              # packages still old
$ needrestart -b | grep NEEDRESTART-SVC            # services still on old code (batch mode)
$ dpkg-query -W openssh-server                     # installed package version (Debian, Ubuntu)

# SIEM: pre-auth timeouts per source per host per hour (pseudo-query)
count(message = "Timeout before authentication") by host, source_ip, hour
  | where count > 10 * baseline(host)
```
*Illustrative commands. needrestart -b is its batch mode for scripts. The query is pseudo-code: write it in your SIEM's language.*

> **warn:** Do not let a noisy, slow-to-exploit bug lull you: "6-8 hours" was the lab figure for one technique on 32-bit systems at disclosure. The process above (inventory, exposure, rings, verify) is the same one you will need for the next SSH bug, which may be fast.

> **key:** Fleet response = package-aware inventory, immediate exposure reduction through config management, ring rollout with restarts, verification of running code, and detection of the attack's noise in the meantime. Never triage on upstream version strings alone.

**Quiz:** Your vulnerability scanner reports `OpenSSH_8.9p1` on 300 Ubuntu 22.04 hosts as vulnerable to CVE-2024-6387. What should you check before escalating?
A. Nothing: 8.9p1 is in the affected range
B. Whether the hosts run Windows
C. Whether OpenSSL is installed
D. The installed package version against Ubuntu's fixed version 1:8.9p1-3ubuntu0.10, since Ubuntu backported the fix without changing the upstream number

*Answer:* D. The installed package version against Ubuntu's fixed version 1:8.9p1-3ubuntu0.10, since Ubuntu backported the fix without changing the upstream number. Distributions backport fixes. Compare the full package version with the vendor's notice (USN-6859-1 here) using the distribution's comparison rules.

**Quiz:** Why did Red Hat call the attack's noise an opportunity for defenders?
A. Because it crashes the server immediately
B. Because it disables logging
C. Because exploitation needs thousands of retries, each an unauthenticated connection timing out, which shows up as bursts of 'Timeout before authentication' in logs
D. Because it only works over IPv6

*Answer:* C. Because exploitation needs thousands of retries, each an unauthenticated connection timing out, which shows up as bursts of 'Timeout before authentication' in logs. Winning a timing race takes many attempts. Each failed attempt ends with the grace-time alarm, which sshd logs. A per-source count against a baseline catches it.

**Quiz:** After patching openssh-server on a host, why restart sshd?
A. The package manager requires it to finish installing
B. The sshd listener and open sessions keep the old code until the service restarts
C. To regenerate host keys
D. To reset LoginGraceTime

*Answer:* B. The sshd listener and open sessions keep the old code until the service restarts. Replacing the file on disk does not change code already loaded in memory. needrestart or an explicit restart makes the fix real.

## Lesson 18: Immutable OS images: rebuild instead of repair

Everything so far assumes hosts are *mutable*: you log in, packages change files in place, and you scan afterwards to see what drifted. An **immutable** operating system flips that. The OS is built once as an image, the system part is read-only at runtime, and updates replace the whole image instead of editing it. Drift in the OS has nowhere to happen, and neither does much of an intruder's persistence.

Two open-source examples show the pattern:

- **Fedora CoreOS** uses OSTree, [whose documentation describes](https://ostreedev.github.io/ostree/introduction/) "atomic transitions between parallel-installable read-only filesystem trees" and sums up its design as "git for operating system binaries". The Zincati agent fetches new versions and `rpm-ostree` switches between on-disk deployments at boot, so an update or a rollback is one reboot.
- **Bottlerocket**, a Linux distribution for hosting containers built at Amazon, lists as security features: automated security updates using "two partition sets and an active/passive flip", an immutable root filesystem backed by dm-verity, a stateless tmpfs (memory-backed) `/etc`, no shell or interpreters in production builds, SELinux enforcing, kernel lockdown in integrity mode, and Secure Boot.

**dm-verity** is a device-mapper target (device-mapper is the kernel's layer for virtual block devices) that "[provides transparent integrity checking](https://docs.kernel.org/admin-guide/device-mapper/verity.html)" of a read-only block device: every block is checked against a tree of cryptographic hashes whose root is trusted. Bottlerocket's root filesystem is read-only and "cannot be directly modified by userspace processes", and the kernel is configured to restart if corruption is detected, so the node fails closed. Bottlerocket's docs add the honest caveat: without Secure Boot, an attacker with full access to the disk could alter both the data and the verity metadata.

Configuration is not edited in files either. On Bottlerocket, `/etc` is rebuilt from templates at every boot using settings from an API, so a change made by hand (or by an intruder) to a file in `/etc` disappears at reboot.

**Animation: An A/B image update with rollback (simplified)**
1. The host runs image v41 from partition A, read-only. Partition B holds the previous image.
2. The agent downloads v42 and writes it to the inactive partition B. Nothing on the running system changes.
3. At the next allowed reboot the bootloader flips to B. The whole OS changes at once, never half-updated.
4. If v42 fails its health checks, flip back to A: rollback is the old image, untouched. Compare a failed package upgrade halfway through.

**What it changes for the threats in this course.**

- **Ebury-style library drops** (lesson 14) need to write into `/usr/lib`. On a read-only, verity-checked root, that write fails; OSTree deploys the OS as a read-only tree.
- **TeamTNT-style persistence** (lesson 15) in `/etc/systemd/system` or `/etc/ld.so.preload` does not survive a reboot when `/etc` is generated at boot. Writable areas remain (Bottlerocket keeps `/var` and `/opt` on a separate local filesystem), so they become the places your audit and eBPF rules focus on.
- **No shell** removes the interpreter an attacker usually needs to chain tools together after getting code execution, as Bottlerocket's docs argue.
- **Patching** (lesson 16) becomes "ship a new image": the CIS baseline, sysctl values, unit sandboxing and audit rules are baked in and tested once, then rolled out in rings.

**What it costs.** Debugging without a shell needs a separate admin container; agents (including your EDR) must run as containers or be built into the image; and workloads that expect to `apt install` at runtime have to change.

**Animation: Where an intruder's change can persist across a reboot (simplified)**
1. Mutable host: every location persists (1 = survives reboot). Only detection and baselines tell you something changed.
2. Bottlerocket-style host: read-only verity root, /etc rebuilt each boot, lockdown requires signed modules. Writable local storage like /var remains, so watch it.

> **warn:** Immutable does not mean uncompromisable. A remote bug still gives an attacker code execution in memory until the next reboot, and writable areas still persist. Keep runtime telemetry; immutability shrinks persistence, not intrusion.

> **key:** Immutable images make the OS read-only and replace it whole: drift and most persistence disappear, patching becomes shipping a tested image, and runtime telemetry focuses on the few writable areas. The price is new ways to debug and to run agents.

**Quiz:** On a Bottlerocket node an attacker with code execution writes a new unit file to /etc/systemd/system. What happens at the next reboot?
A. It runs at boot as root
B. It is gone: /etc is a memory-backed filesystem rendered from API settings at each boot
C. The node refuses to boot
D. dm-verity deletes it immediately

*Answer:* B. It is gone: /etc is a memory-backed filesystem rendered from API settings at each boot. Bottlerocket documents a stateless tmpfs /etc whose files are generated from templates on every boot, so hand edits do not persist. dm-verity protects the root filesystem, not /etc.

**Quiz:** Bottlerocket documents dm-verity on its root filesystem but says the protection is incomplete unless Secure Boot is enabled. Why?
A. dm-verity only works on ARM
B. Secure Boot speeds up hashing
C. dm-verity needs Secure Boot to mount
D. Without verified boot, an attacker with raw disk access could change both the filesystem and the hash metadata that verity trusts

*Answer:* D. Without verified boot, an attacker with raw disk access could change both the filesystem and the hash metadata that verity trusts. Verity checks blocks against a trusted root hash. If what supplies that trust (the boot chain) can be replaced, so can the hashes. Secure Boot anchors the chain.

## Lesson 19: Putting it together: a fleet plan, and where to practise

Here is the course as a plan you could start on Monday, in the order that removes the most risk per week of effort.

1. **Inventory.** Know every host, its distribution, kernel and package versions. Every incident in this course began with "which hosts are affected?" (xz-utils in Linux for security; regreSSHion in lesson 17).
2. **Patch pipeline.** Automatic security updates, needrestart, reboot windows, rings with canaries, and verification of running versions (lesson 16).
3. **Baseline as code.** CIS Level 1 through ComplianceAsCode, tailored per host class, waivers with owners and expiry dates, scanned on a schedule (lessons 2 to 4).

4. **Kernel and services.** Lockdown integrity, module signing, verified sysctl values, and `systemd-analyze security --threshold` in CI for every unit you ship (lessons 5 and 6).
5. **Telemetry.** Keyed audit rules for identity, privilege, persistence and modules, ended with `-e 2`; a kernel-level eBPF sensor; everything shipped off the host; alerts on lost events and silent hosts (lessons 7 to 13).
6. **Images.** Where the platform allows, move to immutable images so the baseline and sensors are built in (lesson 18).

**Animation: Each case in this course, and the first control that breaks it**
1. Ebury (lesson 14): stolen credentials and a repointed library link. Keys made on trusted machines, MFA, read-only system files and ownership checks break it.
2. Cryptojacking (lesson 15): exposed management services and old images first, then loud persistence that keyed audit rules and Falco see.
3. regreSSHion (lesson 17): answer 'who is affected' from packages, not banners; shrink exposure today; patch in rings and verify.
4. io_uring evasion (lesson 13): watch below the system call layer, or switch the interface off where nothing needs it.

**Where to practise (legally).** Only test systems you own or have written permission to test. Everything in this course runs on a laptop.

- **Your own lab.** Two or three Ubuntu or Fedora virtual machines are enough. Scan one with OpenSCAP's CIS profile, tailor it, fix the failures with the generated Ansible, and rescan. Load the lesson 8 audit rules, run the intrusion story, and find it with `aureport -k --summary`. Install Falco and Tetragon from their docs and write the unit-file rule and the shadow policy yourself; run Tetragon policies without actions first.
- [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/): a free dojo that gently teaches the Linux command line and core Linux concepts.

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/): a beginner wargame over SSH that drills the shell and file permissions behind every check here.
- [Blue Team Labs Online](https://blueteamlabs.online/): a gamified platform for defenders, with scenario-based investigations in incident response, forensics, security operations and threat hunting (free and paid tiers).
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University): the former picoCTF platform, with challenges in general skills (terminal and bash) and forensics.

> **key:** Inventory, patch, baseline, sandbox, watch, rebuild. Each is ordinary engineering on its own; run together as a loop on every host, they turn a fleet from 2,000 separate risks into one system you can measure.

**Quiz:** You can do only one thing this quarter for a 2,000-host fleet with no automation. Which gives the most risk reduction per effort, based on this course's cases?
A. Write custom Tetragon enforcement policies for every service
B. Build a package inventory and an automated, ring-based patch pipeline that verifies running versions
C. Move every host to an immutable OS
D. Apply CIS Level 2 to every host at once

*Answer:* B. Build a package inventory and an automated, ring-based patch pipeline that verifies running versions. Every case here needed either 'who is affected' answered fast or a patch applied everywhere, and inventory plus patching underpins the rest. Level 2 everywhere at once risks outages; immutable images and custom enforcement are later steps.

**Quiz:** Which statement about this course's tools is accurate?
A. OpenSCAP blocks attacks in real time
B. Falco enforces policy by killing processes by default
C. auditd and eBPF sensors make patching unnecessary
D. Assessment tools (OpenSCAP) find drift from a baseline; telemetry tools (audit, Falco, Tetragon) record or act on what happens; neither replaces patching

*Answer:* D. Assessment tools (OpenSCAP) find drift from a baseline; telemetry tools (audit, Falco, Tetragon) record or act on what happens; neither replaces patching. Assessment compares configuration with the baseline on a schedule. Telemetry watches activity; Tetragon can also enforce. None of them removes a vulnerability; patching and rebuilding do.

## Sources

- [CIS: CIS Benchmarks FAQ (profiles, consensus process)](https://www.cisecurity.org/cis-benchmarks/cis-benchmarks-faq)
- [NIST: Security Content Automation Protocol (SCAP)](https://csrc.nist.gov/projects/security-content-automation-protocol)
- [ComplianceAsCode content (SCAP, Ansible and Bash security content)](https://github.com/ComplianceAsCode/content)
- [OpenSCAP User Manual (oscap, tailoring, fixes)](https://static.open-scap.org/openscap-1.3/oscap_user_manual.html)
- [systemd-analyze(1): security, --offline, --threshold](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
- [systemd.exec(5): sandboxing directives](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [kernel_lockdown(7)](https://man7.org/linux/man-pages/man7/kernel_lockdown.7.html)
- [Linux source: security/lockdown/lockdown.c](https://github.com/torvalds/linux/blob/master/security/lockdown/lockdown.c)
- [sysctl.d(5): configuration precedence](https://man7.org/linux/man-pages/man5/sysctl.d.5.html)
- [auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)
- [audit.rules(7)](https://man7.org/linux/man-pages/man7/audit.rules.7.html)
- [auditd.conf(5)](https://man7.org/linux/man-pages/man5/auditd.conf.5.html)
- [ebpf.io: What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [Falco documentation](https://falco.org/docs/)
- [Tetragon documentation: Enforcement](https://tetragon.io/docs/concepts/enforcement/)
- [ARMO: io_uring rootkit bypasses Linux security tools (April 2025)](https://www.armosec.io/blog/io_uring-rootkit-bypasses-linux-security/)
- [ESET: Ebury is alive but unseen (May 2024)](https://www.welivesecurity.com/en/eset-research/ebury-alive-unseen-400k-linux-servers-compromised-cryptotheft-financial-gain/)
- [MITRE ATT&CK: TeamTNT (G0139)](https://attack.mitre.org/groups/G0139/)
- [Microsoft Defender for Cloud: Initial access techniques used by Kinsing (Jan 2023)](https://techcommunity.microsoft.com/blog/microsoftdefendercloudblog/initial-access-techniques-in-kubernetes-environments-used-by-kinsing-malware/3697975)
- [Qualys: regreSSHion advisory (CVE-2024-6387)](https://www.qualys.com/2024/07/01/cve-2024-6387/regresshion.txt)
- [OpenSSH 9.8 release notes](https://www.openssh.com/txt/release-9.8)
- [Ubuntu USN-6859-1: OpenSSH vulnerabilities](https://ubuntu.com/security/notices/USN-6859-1)
- [Bottlerocket: Security features](https://github.com/bottlerocket-os/bottlerocket/blob/develop/SECURITY_FEATURES.md)
- [Fedora CoreOS docs: auto-updates and rollbacks](https://github.com/coreos/fedora-coreos-docs/blob/main/modules/ROOT/pages/auto-updates.adoc)
