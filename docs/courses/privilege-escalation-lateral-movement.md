# Privilege escalation and lateral movement

How one foothold becomes a domain compromise, from the defender's side: Linux and Windows escalation classes with their audits, credential theft, movement channels and the logs each step leaves.

Security · Core · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/privilege-escalation-lateral-movement

Why it matters: How one foothold becomes a domain compromise, and what defenders see at each step.

Prerequisites: [OS security, privilege and isolation](https://devdump.katkode.com/courses/os-security-isolation.md), [Windows for security: accounts, processes, registry and event logs](https://devdump.katkode.com/courses/windows-for-security.md), [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md)

## What you will learn

- Explain how the ATT&CK tactics TA0004, TA0006, TA0007 and TA0008 chain together after initial access
- Audit a Linux host for risky sudo rules, root-run writable files, stray setuid bits and root-equivalent groups
- Audit a Windows host for unquoted or weak services, AlwaysInstallElevated and dangerous token privileges
- Explain from the NTLM formula why a stolen hash or ticket works like a password, and which controls blunt it
- Name the target-side events each movement channel leaves (4624 types, 5140, 7045, 4688, Sysmon) and read them as a chain
- Choose segmentation, tiering, LAPS, Credential Guard, JIT admin and EDR controls for each step of an intrusion

## Lesson 1: After the foothold: the four tactics defenders must see

A **foothold** is an intruder's first point of control: one account on one machine. In pentest-methodology-recon you saw how authorised testers find that first way in. This course is about everything that happens next, told from the defender's side.

Tiny example: Ana in finance opens a booby-trapped spreadsheet, and malware now runs as Ana on LAPTOP-07. That is all the intruder has. Ana cannot read the payroll database, cannot log in to the domain controller and cannot touch the backups. Real intrusions spend days or weeks turning that one foothold into control of what the intruder came for.

**A real one.** Ireland's Health Service Executive (HSE), the national public health service, commissioned an independent review from PwC (PricewaterhouseCoopers, a professional services and audit firm) after a 2021 ransomware attack. It found that a staff member opened a malicious Excel file from a phishing email on 18 March 2021. Attackers then operated in the network for **eight weeks** before running Conti ransomware (a ransomware-as-a-service operation: its developers let criminal affiliates deploy it) on 14 May 2021.

In between, the incident response firm found the attacker had compromised **180 systems** and many highly privileged accounts across eight organisations and 19 domains (a **domain** is a group of Windows machines managed together, from windows-for-security). More than 2,800 servers and 3,500 workstations showed encryption. Nearly all of the damage came from what happened after the foothold.

To talk about "what happens next" precisely, defenders use **MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge), a public knowledge base run by the MITRE Corporation. It sorts attacker behaviour into **tactics** (the goal, the *why*, with IDs starting TA) and **techniques** (the method, the *how*, with IDs starting T). Four tactics cover the post-foothold phase. ATT&CK describes each as a sentence about the adversary:

- **Privilege Escalation** ([TA0004](https://attack.mitre.org/tactics/TA0004/)): "trying to gain higher-level permissions", such as root, SYSTEM or local administrator.
- **Credential Access** ([TA0006](https://attack.mitre.org/tactics/TA0006/)): "trying to steal account names and passwords".
- **Discovery** ([TA0007](https://attack.mitre.org/tactics/TA0007/)): "trying to figure out your environment".
- **Lateral Movement** ([TA0008](https://attack.mitre.org/tactics/TA0008/)): "trying to move through your environment". *Lateral* means sideways: across to other machines rather than up on the same one.

**Animation: One foothold becomes a domain compromise**
1. Initial access: malware from an email attachment runs as Ana on LAPTOP-07. Ana is a normal user, so the intruder is too.
2. Privilege escalation: a misconfiguration or bug on the laptop turns Ana's rights into SYSTEM (TA0004). Only now can the intruder read protected memory.
3. Credential access and discovery: the intruder takes cached credentials and maps file shares and servers (TA0006, TA0007). Nothing has moved yet.
4. Lateral movement: a credential stolen on the laptop works on the helpdesk PC, where a domain admin once logged in (TA0008). The loop restarts there.
5. With a domain admin credential the intruder reaches the domain controller and the backups. Each hop used valid accounts and built-in tools.
6. Defender view: every hop wrote logon, process and service events. If they reach a central store and someone acts on them, the chain can be cut at any link.

The steps are a loop, not a line. On each new machine the intruder escalates, collects credentials, looks around and moves again. The US joint advisory on Conti (AA21-265A, by CISA, the FBI, the NSA and, since its March 2022 update, the US Secret Service) describes exactly this: the actors "use tools already available on the victim network" and add tools such as Mimikatz (a public credential-extraction tool) "to obtain users' hashes and clear-text credentials, which enable the actors to escalate privileges within a domain and perform other post-exploitation and lateral movement tasks".

For every technique in this course we ask the same four defender questions:
1. **What does the attacker gain?**
2. **Why does it work?** (which design choice or misconfiguration)
3. **What does it leave behind?** (which log, file or process)
4. **How do we prevent and detect it?**

This course explains mechanisms and audits. It never gives the commands that carry out escalation or movement. Practise only on systems you own or are allowed to test.

```
# HSE 2021 (PwC independent review), mapped to ATT&CK tactics
- date: 2021-03-18
  event: malware from a phishing attachment runs on "patient zero"
  tactic: TA0001 Initial Access
- date: 2021-03-23
  event: attacker creates a persistence mechanism on patient zero
  tactic: TA0003 Persistence
- date: 2021-03-31
  event: antivirus detects Cobalt Strike and Mimikatz (monitor mode, not blocked)
  tactic: [TA0011 Command and Control, TA0006 Credential Access]
- date: 2021-05-07
  event: AD and domain reconnaissance; highly privileged accounts used
  tactic: [TA0007 Discovery, TA0004 Privilege Escalation]
- date: 2021-05-08
  event: first systems compromised in other hospitals
  tactic: TA0008 Lateral Movement
- date: 2021-05-14
  event: Conti ransomware executed
  tactic: TA0040 Impact
```
*Tagging an incident timeline with tactic IDs, as analysts do. Cobalt Strike is a commercial red-team tool whose cracked copies are widely used by criminals for command and control.*

> **key:** The foothold is rarely the disaster. Escalation, credential theft, discovery and lateral movement turn one infected laptop into a domain-wide incident, and each of them leaves evidence on the machines it touches.

**Predict:** The HSE's antivirus detected Cobalt Strike and Mimikatz on patient zero on 31 March 2021, six weeks before the ransomware ran. Predict why that detection did not end the intrusion.

*Answer:* PwC found the antivirus was set to **monitor mode**, so it recorded the tools but did not block them, and the detection did not start an incident investigation. A detection that nobody acts on is only a log line. Lesson 14 returns to the full HSE timeline and the other warnings that were missed.

**Quiz:** An intruder on a workstation runs built-in commands that list domain admins, domain controllers and open file shares. Which ATT&CK tactic is this?
A. Privilege Escalation (TA0004)
B. Discovery (TA0007)
C. Lateral Movement (TA0008)
D. Credential Access (TA0006)

*Answer:* B. Discovery (TA0007). Listing accounts, servers and shares is Discovery: learning the environment. No privilege changed, no credential was taken and no other machine was entered yet, although the results guide all three.

## Lesson 2: Linux escalation 1: reading sudo rules like an auditor

Recall from linux-for-security: a **sudoers** rule says *who* may run *which command* *as whom*. The danger is a rule that grants more than its text suggests.

Tiny example. On web1 the deploy account may run `systemctl restart webapp` as root. That is narrow: one program, fixed arguments. Now add a second rule letting deploy run `less /var/log/webapp/*` as root, to read logs. `less` is a pager, and pagers and editors can start a shell from inside. A shell started by a root `less` is a root shell. The second rule is a full root grant written to look like read access.

**What the attacker gains:** root, from any account (or stolen session) that holds such a rule. ATT&CK files sudo abuse under [T1548.003](https://attack.mitre.org/techniques/T1548/003/).

**Why it works: four ways a rule says more than it means.** All four are documented in the `sudoers(5)` manual.

1. **Programs that run programs.** Editors, pagers, interpreters and many archive tools can start other commands, and those inherit root. The `NOEXEC` tag can stop a dynamically linked program from running further commands, where sudo was built with that support. For editing, `sudoedit` is better: "the editor is run with the permissions of the invoking user".
2. **Wildcards in arguments.** The manual warns they "can match any character, including white space", and in arguments they match `/` too. So `*` can append extra options or `../` paths. Use regular expressions (sudo 1.9.10 and later) or a root-owned wrapper script that takes no arguments.
3. **Commands the user can change.** A rule naming a script that the user can edit hands them root.
4. **The environment.** `env_reset` is on by default. Never add loader variables such as `LD_PRELOAD` (which makes the dynamic linker load a chosen library first, see `ld.so(8)`) to `env_keep`.

**Animation: Auditing one account's sudo -l output, line by line**
1. Defaults first: env_reset strips the caller's environment and secure_path fixes PATH, so nothing the caller sets steers what root runs. Good.
2. One program, fixed arguments. deploy can restart the app and nothing else. This is what a narrow rule looks like.
3. tar with wildcards: * matches any text, spaces included, so deploy can add any tar options. tar has options that run other programs. Treat as root.
4. less is a pager that can run shell commands, and the * also matches ../ in the path. Read access via a log group is the right fix.
5. A script: the rule is only as safe as the file. If deploy can write rotate.sh or its directory, deploy is root. Check owner and mode next (lesson 3).
6. sudoedit edits a temporary copy with deploy's own permissions, then copies it back. No root editor, no shell escape. This is the safe way to delegate editing.

How do you know which programs can start other programs? **GTFOBins** is a curated list "of Unix-like executables that can be used to bypass local security restrictions in misconfigured systems", maintained by Emilio Pinna and Andrea Cardaci with other contributors. Attackers use it, so defenders should too: for every program in a sudo rule, look it up. If it is listed as usable under sudo, treat the rule as a root grant and rewrite it.

The manual adds one more trap. Rules like `ALL, !/bin/su` that try to subtract commands from ALL are "advisory at best", because the user can copy the program under another name or escape from an editor.

```
# /etc/sudoers.d/deploy   (always edit with: visudo -f /etc/sudoers.d/deploy)
Defaults:deploy  env_reset, use_pty, log_output

# restart only, fixed arguments
deploy  web1 = (root) NOPASSWD: /usr/bin/systemctl restart webapp
# backup through a root-owned wrapper; "" means no arguments allowed
deploy  web1 = (root) NOPASSWD: /usr/local/sbin/backup-webapp ""
# config edits run deploy's editor on a copy, not a root editor
deploy  web1 = (root) sudoedit /etc/webapp/app.conf

# Log reading needs no sudo: add deploy to the group that owns
# /var/log/webapp. rotate.sh moved to /usr/local/sbin, owned by root, mode 755.
```
*The fixed rule set. log_output turns on sudo's I/O logging for this account, so session output is recorded too. An empty-string argument list is documented in sudoers(5) as 'no arguments'.*

**What it leaves behind.** sudo logs every command it runs, with the user, working directory and full command line (you saw the line format in linux-for-security). A sudo log line for `less` or `tar` is normal; a **root shell whose parent process is less, vim or tar** is not. Process-tree rules that alert on shells spawned by pagers, editors or archivers under sudo catch this class. With `log_output`, sudo also records what appeared on screen.

**Prevent:** grant commands, not programs; no wildcards in arguments; `sudoedit` for files; wrappers owned by root; review every rule against GTFOBins. **Detect:** forward sudo logs off the host, alert on unexpected children of sudo-run programs, and diff sudoers files against a reviewed baseline.

> **warn:** Misconception: "NOPASSWD is the dangerous part." It does remove a hurdle for an intruder who has a shell but not the password (a web shell, a stolen SSH key). But a rule that leads to a shell is a root grant with or without a password prompt. Fix what the command can do first, then decide on the password.

**Even perfect rules sit on top of the sudo program itself.** Baron Samedit (CVE-2021-3156), which you met in os-security-isolation, was a heap overflow in sudo disclosed by Qualys on 26 January 2021. Qualys reported it was "exploitable by any local user", including users not listed in sudoers at all, in sudo 1.8.2 to 1.8.31p2 and 1.9.0 to 1.9.5p1 in their default configuration. The bug had been present since July 2011. The audit of a host therefore always includes the sudo version, not just its rules.

**Quiz:** Which sudoers line gives the least room for escalation?
A. alice ALL = (root) /usr/bin/vim /etc/nginx/nginx.conf
B. alice ALL = (root) /usr/bin/find /var/www -name *
C. alice ALL = (root) sudoedit /etc/nginx/nginx.conf
D. alice ALL = ALL, !/bin/su, !/bin/bash

*Answer:* C. alice ALL = (root) sudoedit /etc/nginx/nginx.conf. sudoedit runs alice's editor with alice's own permissions on a copy. vim as root can start a shell; find with a wildcard can take extra arguments, and find can run commands; subtracting programs from ALL is advisory at best, as the manual says.

**Quiz:** A sudo rule allows `/opt/app/bin/rotate.sh` as root. The file is owned by root with mode 755, but `/opt/app/bin` is owned by the app user, who holds the rule. Is the rule safe?
A. Yes, the file is owned by root and not writable by others
B. No: whoever can write the directory can rename the file and put their own rotate.sh in its place
C. Yes, because sudo checks the file's owner before running it
D. Only if NOPASSWD is removed

*Answer:* B. No: whoever can write the directory can rename the file and put their own rotate.sh in its place. Write permission on a directory lets you create, delete and rename entries in it (linux-for-security). The app user can replace rotate.sh with a new file. sudo does not check ownership of the target by default, so the directory must be root-owned too.

## Lesson 3: Linux escalation 2: jobs, scripts and paths that root trusts

One rule covers a whole family of Linux escalations: **if root runs it and you can change it, you are root.**

Tiny example. `/etc/cron.d/report` says `*/5 * * * * root /opt/report/build.sh`: every five minutes cron runs build.sh as root. The file belongs to the report user with mode 775. Anyone who can write it (the report user, or anyone in its group) decides what root does within five minutes. Cron runs a job with the privileges named in the job, not those of the file's owner, so the file's weak permissions become root's problem.

**What the attacker gains:** root code execution on a schedule, which doubles as persistence. ATT&CK lists cron abuse as [T1053.003](https://attack.mitre.org/techniques/T1053/003/).

**Where root's trust hides.** Each of these is a place where root runs something that someone else might control:

- **System crontabs**: `/etc/crontab` and files in `/etc/cron.d/`. These are system jobs, and unlike user tables they carry a user field (`crontab(5)`). Also the directories run by `run-parts`, such as `/etc/cron.daily`.
- **Root's own crontab**, stored under `/var/spool/cron/` (Debian and Ubuntu use a `crontabs` subdirectory).
- **systemd units and timers** whose `ExecStart=` runs as root because no `User=` is set (linux-for-security showed unit files).
- **What those scripts touch**: files they `source`, programs they call by a bare name and directories in their `PATH`. A writable directory early in PATH lets someone plant a program with the same name.
- **Missing targets**: a job pointing at a file that no longer exists. Whoever can create it controls root.
- **The directory, not just the file**: write permission on a directory lets you replace any file inside it.

**Animation: An audit script finds root's cron targets that others can change**
1. System tables have a user field in column 6. awk keeps lines where that field is root and the command (column 7) is an absolute path.
2. Root's personal crontab has no user field, so the command is column 6. Each file is checked for existence first, because some awk versions stop at a missing file.
3. build.sh exists. The script checks the file and then its directory: owner must be root and the group and other write bits (octal 022) must be clear.
4. Owner is report and the group write bit is set, so it is reported. The directory /opt/report is root 755 and passes.
5. backup.sh and its directory are root-owned with mode 755: nothing printed. cleanup.sh does not exist at all, which is its own finding.

```
# /etc/crontab (excerpt)
30 2  * * *  root  /usr/local/bin/backup.sh
# /etc/cron.d/report
*/5 *  * * *  root  /opt/report/build.sh --quiet
# root's crontab
0 3  * * *  /usr/local/bin/cleanup.sh

$ sudo ./root-cron-targets.sh
RISK    /opt/report/build.sh  owner=report mode=775
MISSING /usr/local/bin/cleanup.sh  (whoever can create it controls root)
```
*The input the trace used and the script's real output (tested on a mock tree). Simplified: it skips @reboot lines and commands run through cd or a shell wrapper, so read those by hand. It also checks only the file and its parent; check every directory above by hand.*

**Predict:** A root cron job runs `/srv/tools/sync.sh`. The file is owned by root with mode 755, but `/srv/tools` is mode 777. Is this safe, and does the script above report it?

*Answer:* **Not safe.** With write permission on `/srv/tools`, any user can delete or rename `sync.sh` and create a new one with the same name, which root then runs. That is why the script checks `dirname` as well as the file: it prints `RISK /srv/tools owner=root mode=777`, because the other-write bit (part of 022) is set even though the owner is root.

**What it leaves behind.** A change to a root-run file is a file-modification event: watches in auditd (the Linux audit daemon, which records kernel audit events; `auditctl -w <file> -p wa` watches a file for writes and attribute changes) or a file-integrity monitor record the write and the process that made it. Cron logs each job it starts to syslog or the journal. After the change, root's job behaves differently: new child processes under cron, outbound connections from a script that never made any.

**Prevent:** everything root runs, and every directory above it, is owned by root and not group or world writable; jobs that do not need root run under their own user (cron's user field, systemd `User=`); scripts use absolute paths and set their own `PATH`. **Detect:** run the audit on a schedule, keep hashes of root-run scripts as a baseline (linux-for-security), and alert on writes to them.

> **key:** The same rule covers the files that define privilege themselves. A writable `/etc/passwd`, `/etc/shadow`, `/etc/sudoers.d/` entry or systemd unit directory is instant root. Treat any group or world write bit under `/etc` or `/usr` as a finding.

**Quiz:** A systemd service runs `ExecStart=/home/dev/tools/agent` and its unit has no `User=` line. Developers can edit files in their home directories. What is the best fix?
A. Add `NoNewPrivileges=yes` to the unit
B. Make /home/dev/tools/agent mode 700
C. Move the binary to a root-owned directory and run the service as a dedicated unprivileged user
D. Restart the service less often

*Answer:* C. Move the binary to a root-owned directory and run the service as a dedicated unprivileged user. Without User=, the service runs as root, so whoever controls the file controls root. Moving it to a root-owned path removes the write path, and running as its own user limits the damage even if something else goes wrong. NoNewPrivileges does not help when the process already is root.

**Quiz:** Why does the audit script also print targets that do not exist?
A. A missing file makes cron crash
B. Whoever can create a file at that path decides what root runs
C. Missing files are a sign the system was already compromised
D. cron falls back to running /bin/sh

*Answer:* B. Whoever can create a file at that path decides what root runs. cron will run whatever appears at that path, as root. If any non-root user can create the file (check the directory), the job is an escalation waiting to happen. It is usually an old job someone forgot to remove.

## Lesson 4: Linux escalation 3: setuid, capabilities, kernel bugs, docker group

Some privilege is attached to files and groups rather than written in a rule. Four classes remain on Linux, each paired with the check that finds it.

Tiny example. Years ago someone fixed a permission problem by copying an interpreter to `/usr/local/bin/py-admin` and setting the setuid bit on it. Every user on the machine can now run Python as root. No sudo rule, no cron job: a single mode bit.

**1. Setuid binaries that should not be setuid.** You know the mechanism from linux-for-security: a setuid-root program runs as root whoever starts it. Two risks follow. A **non-vendor setuid file** (a copied shell or interpreter, a vendor tool installed by hand) can grant root by design. A **vendor setuid program with a bug** grants root by accident: PwnKit (CVE-2021-4034, pkexec, disclosed 25 January 2022) and Baron Samedit (sudo) were both setuid-root programs that any local user could exploit.

**Check:** list every setuid and setgid file and compare it with the package database; anything no package installed needs a reason. Mount user-writable filesystems with **nosuid**, which the `mount(8)` manual says makes the kernel "not honor set-user-ID and set-group-ID bits or file capabilities" for programs there.

**2. File capabilities.** Capabilities (os-security-isolation) split root into pieces. Some pieces are root in disguise: `CAP_SETUID` lets a process "make arbitrary manipulations of process UIDs", and `CAP_DAC_OVERRIDE` bypasses file permission checks. Either one on an interpreter or shell is a root grant.

```
#!/bin/bash
# privesc-inventory.sh: read-only checks for classes 1 to 4 (Debian/Ubuntu; run as root)

# 1. setuid/setgid files that no package installed
find / -xdev -type f \( -perm -4000 -o -perm -2000 \) 2>/dev/null |
while read -r f; do
  dpkg -S "$f" >/dev/null 2>&1 || echo "NOT FROM A PACKAGE: $f"
done

# 2. files carrying capabilities (expect a short list such as ping)
getcap -r / 2>/dev/null

# 3. running kernel versus the newest one installed
echo "running: $(uname -r)"; ls /boot/vmlinuz-* 2>/dev/null

# 4. who can drive the Docker daemon (root-equivalent)
getent group docker
ls -l /var/run/docker.sock 2>/dev/null
```
*On RPM systems use `rpm -qf` instead of `dpkg -S`. On merged-/usr systems dpkg may know a file only by its /bin path, so check each hit by hand before acting.*

**3. Kernel bugs.** The kernel enforces every check, so one kernel bug can bypass all of them, for every process and every container on the host. Dirty COW (2016) and Dirty Pipe (2022), from earlier courses, both let an unprivileged user write to files they could only read.

**Check:** compare the *running* kernel with your vendor's fixed version. A common trap is a patched kernel package that was installed but never booted: `uname -r` still shows the old one. Reboot after kernel updates, or use your distribution's live-patching service.

**4. Group memberships that equal root.** Docker's documentation is blunt: the daemon "always runs as the root user", it creates a Unix socket "accessible by members of the docker group", and "the docker group grants root-level privileges to the user". The reason, also from Docker's docs: you can start a container whose `/host` directory is the host's `/`, and "the container can alter your host filesystem without any restriction". ATT&CK lists this kind of escape as [T1611](https://attack.mitre.org/techniques/T1611/).

**Animation: Why the docker group is root-equivalent**
1. A developer is added to the docker group so they can skip sudo. Group membership gives their processes access to the daemon's socket.
2. The daemon runs as root and does what the API asks, including starting a container with the host's root directory mounted inside it.
3. Inside that container, writes to the mounted directory land on the host as root. No bug was needed: the feature works as documented.
4. Defences: treat docker group membership as root in access reviews, prefer rootless mode, and log container creation with host mounts.

**What these classes leave behind.** A new setuid file is a change you can catch by diffing the inventory against yesterday's. Capability changes show up in the same diff. Kernel exploits often crash or leave kernel messages, but not reliably. Container abuse appears as container creation with host paths mounted, in the daemon's events and your audit logs.

PwnKit shows the limit of logs. Qualys noted that the public exploitation technique leaves traces in syslog (messages that the SHELL value was not found in `/etc/shells`, or that an environment variable contains suspicious content), and then warned that the bug "is also exploitable without leaving any traces in the logs". Inventory, patch level and removing needless setuid bits are the controls; logs are a bonus.

**Quiz:** A contractor's account is in the docker group but has no sudo rights. How should an access review classify it?
A. Unprivileged: no sudo means no root
B. Root-equivalent: the docker group can start containers that write the host filesystem as root
C. Low risk unless the account also has a password
D. Privileged only inside containers

*Answer:* B. Root-equivalent: the docker group can start containers that write the host filesystem as root. Docker's own documentation says the docker group grants root-level privileges, because the root daemon will mount the host filesystem into a container on request. Review it exactly like a sudo ALL rule.

**Quiz:** Your patch tool reports that the fixed kernel for Dirty Pipe was installed yesterday. `uname -r` shows the old version. What is the state of the host?
A. Protected: the package is installed
B. Protected only for new processes
C. Still vulnerable: the old kernel is the one running until a reboot or live patch
D. Partly protected: half the kernel is updated

*Answer:* C. Still vulnerable: the old kernel is the one running until a reboot or live patch. The kernel in memory is the one that booted. Installing a new kernel package changes files in /boot, not the running code. Until the host reboots into it, or a live patch is applied, the bug is still there.

## Lesson 5: Windows escalation 1: unquoted paths and weak service permissions

Many Windows services run as **LocalSystem** (SYSTEM), the most powerful local identity (windows-for-security). A service's configuration names a file to run. If an ordinary user can influence *which file* runs, they get SYSTEM the next time the service starts.

There are three ways that happens, and ATT&CK gives each its own entry:

- the path is ambiguous because it has spaces and no quotes ([T1574.009](https://attack.mitre.org/techniques/T1574/009/));
- the file or its folder is writable by users ([T1574.010](https://attack.mitre.org/techniques/T1574/010/)), which you met as the AcmeAgent folder in windows-for-security;
- the service's own configuration, its security descriptor or registry key, can be changed by users ([T1574.011](https://attack.mitre.org/techniques/T1574/011/)).

**Why unquoted paths are ambiguous.** Services are started through `CreateProcess`, and Microsoft's documentation for it explains the problem. When the program name is not given separately, the first white-space-delimited token of the command line is taken as the program. With a long file name that contains a space and no quotes, "the file name is ambiguous". For the string `c:\program files\sub dir\program name`, the documentation lists the order the system tries:

1. `c:\program.exe`
2. `c:\program files\sub.exe`
3. `c:\program files\sub dir\program.exe`
4. `c:\program files\sub dir\program name.exe`

The first file that exists wins. **What the attacker gains:** if they can create a file at an earlier position, their program runs instead, as the service's account.

**Animation: How Windows resolves one unquoted service path**
1. The path has three spaces before .exe and no quotes, so Windows cannot tell where the file name ends. Each space is a possible end.
2. Candidates 1 and 2 sit in folders whose ACLs normally keep users out. They do not exist, so Windows moves on.
3. Candidate 3 lives in Acme Corp. An installer gave Users Modify (M) on that folder, so any user can create Agent.exe there.
4. If Agent.exe appears, it runs as SYSTEM at the next service start, before the real agent.exe is ever tried. Quoting the path and fixing the ACL each close this.

```
# Read-only: services whose path is unquoted and has white space before the first .exe
Get-CimInstance -ClassName Win32_Service |
  Where-Object PathName -NotMatch '^\s*"' |
  Where-Object PathName -Match '^(?:(?!\.exe)\S)*\s.*\.exe' |
  Select-Object Name, StartName, StartMode, PathName

# Fix (as an administrator): store the path with quotes around the executable
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\AcmeAgent' -Name ImagePath `
  -Value '"C:\Program Files\Acme Corp\Agent Service\agent.exe" -service'
```
*The regular expression walks non-space characters up to the first .exe and reports the path if white space comes first. Service settings live under the Services registry key (ATT&CK T1574.011). A finding is only exploitable if a user can write an earlier folder, so pair it with the ACL check below.*

**Weak service permissions.** A service is itself a securable object with a DACL (windows-for-security). Microsoft's page on service access rights singles out **SERVICE_CHANGE_CONFIG**: "Because this grants the caller the right to change the executable file that the system runs, it should be granted only to administrators." **WRITE_DAC** and **WRITE_OWNER** are just as bad, because they let the holder grant themselves that right. The same applies to the service's registry key: ATT&CK notes that weak permissions there let someone point `ImagePath` at a program they control.

**Weak file permissions** are the third route: if the executable or its folder is writable, replace the file. The checks below cover all three routes.

```
# Read-only: which SYSTEM services run which files?
Get-CimInstance -ClassName Win32_Service -Filter "StartName='LocalSystem'" |
  Select-Object Name, PathName

# Then, for each executable and the folder that holds it:
icacls "C:\Program Files\Acme Corp\Agent Service\agent.exe"
icacls "C:\Program Files\Acme Corp"
# A finding is any entry for Everyone, BUILTIN\Users, NT AUTHORITY\Authenticated Users
# or NT AUTHORITY\INTERACTIVE that includes (F) full, (M) modify, (W) write,
# or the specific rights (WD) create files or (AD) create folders.

# The service object's own security descriptor, in SDDL form
sc.exe sdshow AcmeAgent
```
*sdshow prints SDDL (Security Descriptor Definition Language, a text form of the DACL), one ACE per bracket such as (A;;CCLCRP;;;AU). A finding: a non-admin trustee (AU, BU, IU, or WD, which as a trustee means Everyone) holding DC (change config), WD (write DAC), WO (write owner), GA or GW.*

**What it leaves behind.** Each route changes something, and Sysmon (windows-for-security) records most of it:

- a new or overwritten executable in a program folder: Sysmon **event 11** (FileCreate) with the process that wrote it;
- a changed `ImagePath`: Sysmon **event 13** (registry value set) under the Services key;
- the payoff: at the next service start, a process whose parent is `services.exe` running from an unexpected path or with a new hash (Security **4688** or Sysmon **event 1**, which records hashes).

**Prevent:** quote every service path, keep installers from loosening ACLs under Program Files, grant service rights only to administrators, and run both audits on every new image and after software installs. Application control that only allows signed, known binaries to run as services blocks the payoff even when a path is wrong.

> **key:** Run the path audit and the ACL audit together. An unquoted path with no writable folder before it is a hygiene fix; with one, it is a working escalation to SYSTEM.

**Quiz:** A service's ImagePath is `C:\Tools\Log Shipper\ship.exe`, unquoted, and users can create files in `C:\Tools`. Which file would run as the service's account if a user created it?
A. `C:\Tools\Log Shipper\ship.exe`
B. `C:\Log.exe`
C. `C:\Tools\Log.exe`
D. `C:\Tools\Shipper.exe`

*Answer:* C. `C:\Tools\Log.exe`. The first space falls after Log, so Windows first tries `C:\Tools\Log.exe`, and that folder is writable. `C:\Log.exe` is never a candidate because the path does not break at the root, and Shipper.exe is not a prefix of the path.

**Quiz:** Which right on a service object, granted to ordinary users, amounts to giving them SYSTEM?
A. SERVICE_QUERY_STATUS
B. SERVICE_INTERROGATE
C. SERVICE_ENUMERATE_DEPENDENTS
D. SERVICE_CHANGE_CONFIG

*Answer:* D. SERVICE_CHANGE_CONFIG. SERVICE_CHANGE_CONFIG lets the holder change the executable the service runs; Microsoft says it should be granted only to administrators. The other three only read status or dependency information.

## Lesson 6: Windows escalation 2: AlwaysInstallElevated and token privileges

Two more Windows classes have nothing to do with files: a **policy** that elevates every install, and **privileges** in a token that are one step from SYSTEM.

Tiny example. A school's IT team wanted pupils to install approved software without calling the helpdesk, so they switched on a Group Policy that makes Windows Installer always install with elevated privileges. It worked. It also meant any pupil could install *any* package, with SYSTEM rights.

**AlwaysInstallElevated.** Windows Installer is the Windows component that installs `.msi` packages. Microsoft's documentation for the AlwaysInstallElevated policy says it installs a package "with elevated (system) privileges" when the value is 1 under **both** `HKEY_CURRENT_USER` and `HKEY_LOCAL_MACHINE` (`Software\Policies\Microsoft\Windows\Installer`), and warns: "This option is equivalent to granting full administrative rights, which can pose a massive security risk. Microsoft strongly discourages the use of this setting."

**Why it works:** an installer package can run programs while it installs. ATT&CK's entry for `msiexec.exe` ([T1218.007](https://attack.mitre.org/techniques/T1218/007/)) notes that its execution "may also be elevated to SYSTEM privileges if the AlwaysInstallElevated policy is enabled". **What it leaves behind:** Windows Installer activity in the Application log, and a process tree in which `msiexec.exe` running as SYSTEM starts children that no approved package would.

```
# Read-only: Windows elevates only when BOTH values are 1, but once HKLM is 1
# any user may set the HKCU value, so treat HKLM = 1 alone as the finding.
# Each command prints the value if it is set and nothing if it is not.
Get-ItemProperty -Path 'HKLM:\Software\Policies\Microsoft\Windows\Installer' `
  -Name AlwaysInstallElevated -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKCU:\Software\Policies\Microsoft\Windows\Installer' `
  -Name AlwaysInstallElevated -ErrorAction SilentlyContinue

# Which privileges does this process's token hold, and are they enabled?
whoami /priv
```
*Fix: remove the policy (or set it to 0) through the same Group Policy that set it, and deliver software with a deployment tool instead. A privilege listed as Disabled in whoami /priv can still be enabled by the process that holds it.*

**Token privileges.** Recall from windows-for-security: privileges live in the access token and apply system-wide. A handful are effectively SYSTEM:

- **SeDebugPrivilege** ("Debug programs"): attach to and read any process, including LSASS, unless LSA protection is on (then even an administrator needs kernel code, one reason attackers bring vulnerable drivers, lesson 7). By default only Administrators hold it, and Microsoft advises assigning it "only to trusted users".
- **SeBackupPrivilege** and **SeRestorePrivilege**: read or write any file regardless of its DACL.
- **SeLoadDriverPrivilege**: load kernel drivers (lesson 7 shows why that matters).
- **SeImpersonatePrivilege** ("Impersonate a client after authentication"): the subtle one.

**Impersonation**, in Microsoft's words, is "the ability of a thread to run in a security context that is different from the context of the process that owns the thread". It exists so a server can do work *as its client*: when a file server thread impersonates Ana, access checks use Ana's token.

**Animation: SeImpersonatePrivilege: the server becomes whoever connects**
1. A service account (say a web app pool) holds SeImpersonatePrivilege, as all services started by the service control manager do by default.
2. A client connects to the service, for example over a named pipe (a named channel between processes) or RPC (Remote Procedure Call: calling a function in another process), and authenticates. The service now holds a token for that client.
3. Normal use: the thread impersonates the client so that access checks run as the client. For an ordinary client that restricts what the server can do.
4. Abuse: if the attacker controls the service and can get a SYSTEM process to connect, impersonation hands them a SYSTEM context. Microsoft's policy page describes exactly this risk.

Microsoft's page for this user right explains why it is restricted: without the requirement, "an unauthorized user" could "cause a client to connect" to a service they created and impersonate that client, which "could elevate the unauthorized user's permissions to administrative or system levels". By default the right belongs to Administrators, Local Service, Network Service and Service, and services started by the service control manager get the Service group added to their tokens.

The defender's consequence: **a compromised service account is often one step from SYSTEM.** A web shell running as an IIS (Internet Information Services) app pool identity already holds the privilege.

**What it leaves behind:** Security event **4672** ("Special privileges assigned to new logon") lists sensitive privileges, including SeImpersonatePrivilege, granted at logon. Process trees show the payoff: a shell or new SYSTEM process descended from a web worker or database process.

> **tip:** Prevent: keep this user right at its defaults (Microsoft's countermeasure for member servers is to grant it only to Administrators and the service groups); never grant SeDebug, SeBackup or SeLoadDriver to ordinary accounts; patch and harden internet-facing services, because their accounts already hold SeImpersonate. Detect: alert on shells and LOLBins (built-in Windows programs that can be misused, explained next) whose parent is a web or database worker process.

**LOLBins** in that callout are "living off the land" binaries: programs that ship with Windows and can be misused, catalogued by the LOLBAS project (Living Off The Land Binaries, Scripts and Libraries). Like GTFOBins on Linux, the list is useful to defenders because it names the built-in programs that deserve alerts when an unusual parent starts them.

**Quiz:** On a workstation, AlwaysInstallElevated is 1 under HKLM but not set under HKCU. What does Windows Installer do for a package a user brings in?
A. Installs it with SYSTEM privileges
B. Refuses to install it
C. Installs it with the user's own privileges, because elevation requires both values
D. Asks for UAC consent and then installs as SYSTEM

*Answer:* C. Installs it with the user's own privileges, because elevation requires both values. Microsoft's documentation requires the value 1 under both keys. Otherwise managed applications get elevation and unmanaged ones install with the user's privileges. But the same page warns that once the per-machine value is set, "any user can set their per-user setting", so HKLM = 1 alone is the real finding: remove the policy.

**Quiz:** An attacker uploads a web shell to an IIS server; it runs as the app pool identity. Why do defenders treat this as close to SYSTEM compromise?
A. App pool identities are members of Administrators
B. IIS runs every request as SYSTEM
C. Web shells disable UAC
D. Service identities hold SeImpersonatePrivilege by default, which turns a connecting SYSTEM client into SYSTEM code

*Answer:* D. Service identities hold SeImpersonatePrivilege by default, which turns a connecting SYSTEM client into SYSTEM code. Processes started as services get the Service group and with it SeImpersonatePrivilege. If the attacker can make a privileged client connect to something they control, impersonation gives them that client's rights. That is why web servers need patching, least-privilege identities and process-tree alerting.

## Lesson 7: Windows escalation 3: UAC bypass, vulnerable drivers, PrintNightmare

Some lines on Windows look like security boundaries but are not treated as boundaries by Microsoft. Knowing which is which tells a defender where an attacker's next step is cheap.

Microsoft's published **Windows security servicing criteria** list what it promises to fix. **User Account Control** appears in the table of defence-in-depth features, with no promise to service bypasses. And for the NT kernel the criteria state: "Administrator-to-kernel is not a security boundary." Administrators are part of the trusted computing base (TCB: the parts of the system that must be trusted for its security to hold) and "can disable security features". So two steps are cheap once an attacker is an administrator: getting a high-integrity token without a prompt, and getting code into the kernel.

**UAC bypass as a class.** Recall the split token from windows-for-security: an administrator's programs run with a filtered, medium-integrity token until a consent prompt elevates them. A **UAC bypass** gets the full token *without* that prompt. ATT&CK ([T1548.002](https://attack.mitre.org/techniques/T1548/002/)) explains the usual route: unless UAC is set to its highest level, "certain Windows programs can elevate privileges or execute some elevated Component Object Model objects without prompting". If such an auto-elevating program reads something the user controls (a registry key under HKCU, a file path), the user steers what runs at high integrity. ATT&CK names `eventvwr.exe` as one documented example of an auto-elevating program that has been misused, which is why defenders watch what such programs start.

**What the attacker gains:** high integrity, from an account that is already an administrator. A standard user has no administrator token to unlock, so there is nothing to bypass.

**Prevent:** give people standard accounts for daily work and separate admin accounts (lesson 10), and set UAC to *Always notify* where admins must work locally. **Detect:** in 4688, the Token Elevation Type field (windows-for-security) shows a full token; combine it with the parent process. An auto-elevating Microsoft program that starts an unexpected child, especially right after a Sysmon **event 13** registry write under the user's HKCU classes, is the classic pattern.

**Bring your own vulnerable driver (BYOVD).** Microsoft has "strict requirements for code running in kernel", including driver signing. ATT&CK ([T1068](https://attack.mitre.org/techniques/T1068/)) records the workaround: attackers bring a driver that is **legitimately signed but has a bug**, load it with admin rights, then use the bug to run their code in the kernel. Its examples include BlackByte 2.0 ransomware using a flaw in the RTCore64.sys driver (CVE-2019-16098) for "privilege escalation and defense evasion" (avoiding or disabling security tools; ATT&CK now files this under its Stealth and Defense Impairment tactics). Microsoft's own page states the trend: "malicious actors are turning to exploit vulnerabilities in legitimate and signed kernel drivers".

**Animation: BYOVD: from administrator to kernel, and the blocklist**
1. The attacker already has administrator rights (and with them SeLoadDriverPrivilege). Administrator-to-kernel is not a boundary Microsoft services.
2. The driver is genuinely signed, so Windows loads it. Its bug lets the attacker run code or write memory in the kernel.
3. From the kernel the attacker can remove the hooks that EDR (endpoint detection and response: per-host security software, lesson 14) and antivirus rely on.
4. Defence: the vulnerable driver blocklist (on by default since the Windows 11 2022 update, also enforced when HVCI, memory integrity, is on) refuses known-bad drivers, and Sysmon event 6 logs every driver load with hash and signature.

**BYOVD defences** from Microsoft's recommended driver block rules page: the vulnerable driver blocklist "is enabled by default for all devices" since the Windows 11 2022 update, and is also enforced when **memory integrity**, also called **HVCI** (hypervisor-protected code integrity: the hypervisor checks code before the kernel may run it), Smart App Control or S mode is on. HVCI "is on by-default for most new Windows 11 devices". Microsoft also recommends the attack surface reduction rule *Block abuse of exploited vulnerable signed drivers*, which stops the driver being written to disk, and warns the blocklist "isn't guaranteed to block every driver found to have vulnerabilities".

**What it leaves behind:** Sysmon **event 6** (driver loaded, with hashes and signature), and a new kernel-driver service: Security event **4697** records service type `0x1` (kernel driver) and, as its documentation notes, kernel drivers have no service account logged. Compare loaded driver hashes against Microsoft's blocklist.

```
# Read-only: the last 20 driver loads Sysmon saw (event 6), with signer and hashes
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 6 } -MaxEvents 20 |
  Select-Object TimeCreated, Message

# Read-only: PrintNightmare-era Point and Print hardening (1 or absent = admins only)
Get-ItemProperty -Path 'HKLM:\Software\Policies\Microsoft\Windows NT\Printers\PointAndPrint' `
  -Name RestrictDriverInstallationToAdministrators -ErrorAction SilentlyContinue
```
*Both queries change nothing. Sysmon must be enabled for the first one (built in as an optional feature on Windows 11 and Windows Server 2025, or the standalone Sysinternals tool); the second reads the registry value described in Microsoft's KB5005652.*

**Case: PrintNightmare (CVE-2021-34527).** You saw the basics in windows-for-security. Read it now as a *class*: a service running as SYSTEM exposes a privileged operation to ordinary users. CISA's Emergency Directive 21-04 (13 July 2021) says the Print Spooler "improperly performs privileged file operations and fails to restrict access to functionality that allows users to add printers and related drivers", letting "a remote authenticated attacker" run code with SYSTEM privileges. Agencies had to stop the spooler on all domain controllers by 14 July and install the July updates by 20 July 2021.

Microsoft then changed a default: since the updates of 10 August 2021, installing printer drivers through Point and Print requires administrator rights (KB5005652). It warns that setting `RestrictDriverInstallationToAdministrators` to 0 "makes devices vulnerable". The Conti advisory reports that a leaked Conti playbook told affiliates to use PrintNightmare to escalate and move laterally.

**Quiz:** A user with a standard (non-admin) account runs a published UAC bypass. What happens?
A. They get SYSTEM
B. They get a high-integrity administrator token
C. Nothing useful: a standard user has no administrator token for the bypass to unlock
D. UAC is disabled for all users on the machine

*Answer:* C. Nothing useful: a standard user has no administrator token for the bypass to unlock. UAC bypasses skip the consent prompt between an administrator's filtered token and full token. A standard user has only one, unprivileged token. That is why standard accounts for daily work blunt this whole class.

**Quiz:** Why does a vulnerable but signed driver get past Windows' requirement that kernel drivers be signed?
A. Because signing only proves who published the driver, not that the driver is free of bugs
B. Because administrators can turn off signature checks with no reboot
C. Because the blocklist only covers unsigned drivers
D. Because Sysmon allows it

*Answer:* A. Because signing only proves who published the driver, not that the driver is free of bugs. A signature binds code to a publisher. A legitimately signed driver with a flaw still loads, and its flaw does the attacker's work. Blocking by hash or version, as the vulnerable driver blocklist does, is the fix.

## Lesson 8: Credentials are the real currency: where they live on a host

Escalation gets an intruder one machine. **Credentials** (anything that proves an identity: passwords, password hashes, Kerberos tickets, private keys, cloud tokens) get them every machine that accepts those credentials.

Tiny example. A helpdesk administrator signs in to Ana's laptop to fix a printer and leaves. For single sign-on, Windows keeps credential material for that session in LSASS memory (windows-for-security). An intruder who later becomes SYSTEM on the laptop can take it and sign in as the helpdesk admin to hundreds of other machines. Microsoft's guidance on secure workstations puts it plainly: "An attacker who compromises a PC or device can impersonate or steal credentials/tokens for all accounts that use it."

**Why credential theft beats exploits**, from the attacker's side:

- **It looks like work.** A valid account using normal admin tools blends in. ATT&CK says lateral movement with "legitimate credentials with native network and operating system tools" may be stealthier.
- **Patching does not stop it.** CISA's analysis of NotPetya (2017) found the first and "in most cases" most effective way it spread was a modified Mimikatz stealing Windows credentials, then using WMIC or PsExec to reach other systems. The EternalBlue exploit was a second method, for *unpatched* machines only. Credentials reached the patched ones too.
- **Nothing crashes.** Exploits can fail and leave crash dumps; a correct password just works.

The Conti advisory makes the same point from 2021: hashes and clear-text credentials "enable the actors to escalate privileges within a domain".

**Animation: Where credentials live on one Windows laptop, and who can read them**
1. Six places credential material commonly sits. The question for each is: what level of access does an intruder need to read it?
2. LSASS memory and the SAM hive need administrator or SYSTEM rights (ATT&CK T1003.001, T1003.002). This is why escalation usually comes first.
3. The browser store is decrypted with the user's own logon credentials (T1555.003), so any code running as the user can read it. No escalation needed.
4. Files, keys and tokens need only read access to wherever they were left (T1552.001, T1552.004). Group Policy Preferences files in SYSVOL are readable by every domain user.
5. On a cloud VM, any process that can reach the metadata service can ask it for the instance role's temporary credentials (T1552.005).

Details a defender needs for each store:

- **LSASS** ([T1003.001](https://attack.mitre.org/techniques/T1003/001/)): after logon, the system "generates and stores a variety of credential materials in LSASS process memory". Protections: LSA protection and Credential Guard (windows-for-security, and lesson 10). Signal: Sysmon **event 10**, a process opening LSASS.
- **SAM** ([T1003.002](https://attack.mitre.org/techniques/T1003/002/)): local account hashes; reading it "requires SYSTEM level access". A stolen local hash matters only where the same password is reused, which lesson 10 removes.
- **Browser stores** ([T1555.003](https://attack.mitre.org/techniques/T1555/003/)): Windows' `CryptUnprotectData` decrypts them using "the victim's cached logon credentials as the decryption key".

- **Files** ([T1552.001](https://attack.mitre.org/techniques/T1552/001/)): passwords in scripts, configuration and backups. **Group Policy Preferences** ([T1552.006](https://attack.mitre.org/techniques/T1552/006/)) once let admins push passwords to machines; they sit in SYSVOL (a folder on every domain controller, shared with the whole domain, that holds Group Policy files), which "any domain user can view", encrypted with a key that "has been made public". Microsoft's MS14-025 update (2014) stopped new ones being saved and recommends removing any that still exist.

- **Cloud metadata** ([T1552.005](https://attack.mitre.org/techniques/T1552/005/)): a cloud VM can ask a local web service about itself (on AWS, the **Instance Metadata Service**, IMDS, at 169.254.169.254), including temporary credentials for the role attached to the instance. ATT&CK notes it is "accessible by anyone who can access the instance", which includes a web application tricked into making requests for an attacker (server-side request forgery, SSRF).

AWS's defence is **IMDSv2**, a "session-oriented" version: a client must first get a session token with a PUT request, PUT requests carrying an `X-Forwarded-For` header (a header proxies add) are rejected, and by default the token response has an IP hop limit of 1, so it cannot travel past the instance. AWS describes it as defence in depth "against open firewalls, reverse proxies, and SSRF vulnerabilities". You can make an instance accept only IMDSv2.

```
# Defender checks (run by admins). Nothing here reads anyone's secrets.

# 1. Require IMDSv2 session tokens on an EC2 instance (AWS CLI)
aws ec2 modify-instance-metadata-options \
    --instance-id i-1234567890abcdef0 \
    --http-tokens required \
    --http-endpoint enabled

# 2. Find old Group Policy Preferences files that still carry a password field
#    (PowerShell, any domain-joined machine; MS14-025 calls it the CPassword attribute)
Get-ChildItem -Path "\\$env:USERDNSDOMAIN\SYSVOL" -Recurse -Filter *.xml -ErrorAction SilentlyContinue |
  Select-String -Pattern 'cpassword' -List | Select-Object Path
```
*The first command is AWS's documented way to require IMDSv2 on an existing instance. For the second, Microsoft's KB2962486 (MS14-025) provides a script that finds such preferences; delete them and change any password they held.*

> **warn:** Misconception: "we have MFA, so stolen hashes and tickets don't matter." Multi-factor authentication protects the sign-in that asks for it, usually remote access and cloud portals. Inside a Windows network, NTLM and Kerberos authentication to a file server or another workstation uses the hash or ticket directly and does not prompt for a second factor.

**Quiz:** An intruder has code running as an ordinary user on a laptop, with no admin rights yet. Which store can they most likely read immediately?
A. LSASS memory
B. The SAM hive
C. The user's browser password store
D. Other users' SSH keys

*Answer:* C. The user's browser password store. Browser stores have traditionally been decrypted with the user's own logon credentials, so code running as that user can read them (Chrome's newer App-Bound Encryption, starting with cookies, raises that bar). LSASS and SAM need admin or SYSTEM, and other users' home directories are normally not readable.

**Quiz:** CISA found NotPetya also infected fully patched Windows machines. What made that possible?
A. Credentials stolen from memory were reused with built-in admin tools (WMIC, PsExec)
B. EternalBlue worked on patched systems too
C. It exploited a zero-day in Windows Update
D. Patched machines had SMBv1 re-enabled

*Answer:* A. Credentials stolen from memory were reused with built-in admin tools (WMIC, PsExec). EternalBlue only worked against unpatched SMBv1. The modified Mimikatz plus WMIC or PsExec route needed no vulnerability, just valid credentials, so patching did nothing to stop it.

## Lesson 9: Pass-the-hash and pass-the-ticket: why a hash works like a password

windows-for-security stated that an NTLM hash "works like the password". Here is the reason, straight from Microsoft's protocol specification, so you can see why no amount of password complexity helps once the hash is stolen.

**NTLM** (NT LAN Manager) authenticates with a **challenge-response** mechanism that, in Microsoft's words, "proves to a server or domain controller that a user knows the password associated with an account". Three messages: the client sends NEGOTIATE, the server replies with a CHALLENGE containing a random server challenge, and the client sends AUTHENTICATE with a response computed from a key and that challenge.

$$
\text{NTOWFv2} = \text{HMAC\_MD5}\big(\,\underbrace{\text{MD4}(\text{UNICODE}(\text{Passwd}))}_{\text{NT hash}},\ \text{UNICODE}(\text{Upper}(\text{User}) \,\|\, \text{UserDom})\big)
$$
*From MS-NLMP (NTLM v2). The response key is derived from the NT hash plus the user and domain names. The proof sent to the server is HMAC_MD5(ResponseKeyNT, ServerChallenge || ...).*

Read the formula slowly. **MD4** (Message Digest 4) is an old hash function; **HMAC** (hash-based message authentication code) combines a key with data. The password appears in exactly one place: inside `MD4(UNICODE(Passwd))`, which is the **NT hash** stored in the SAM and cached in LSASS. Everything else is the user name, the domain name and the server's challenge, which travel over the network or are public.

So whoever holds the NT hash can compute every valid response for that account, for any challenge, forever, without knowing the password. That is **pass-the-hash** (PtH), ATT&CK [T1550.002](https://attack.mitre.org/techniques/T1550/002/): "authenticating as a user without having access to the user's cleartext password". The hash stays valid until the password changes.

**Animation: Pass-the-hash, then pass-the-ticket (concept)**
1. The intruder holds an admin's NT hash, taken from LSASS on another machine. No password is known.
2. NTLM starts normally: NEGOTIATE, then the server sends a fresh random challenge.
3. The response is computed from the NT hash and the challenge, exactly as the real client would. The password itself is never needed.
4. For a domain account the server asks the domain controller to verify. The DC recomputes from its stored hash and says yes.
5. Pass-the-ticket: with a stolen Kerberos TGT the intruder asks the DC for service tickets as that user, then presents one to the server.
6. Either way the server logs a successful network logon by a real account. The evidence is context: which account, from which machine, using which protocol.

**Pass-the-ticket** (PtT, [T1550.003](https://attack.mitre.org/techniques/T1550/003/)) is the Kerberos version (Kerberos was introduced in windows-for-security). Tickets live in LSASS too. ATT&CK distinguishes two prizes: "A service ticket allows for access to a particular resource, whereas a TGT can be used to request service tickets" for anything the user may access. A **TGT** is the ticket-granting ticket, the first ticket a user receives at logon. A stolen ticket works until it expires. ATT&CK also describes **overpass-the-hash**: using a stolen hash to obtain Kerberos tickets, so turning off NTLM alone does not end hash theft. Forged tickets (golden and silver tickets) and Zerologon belong to active-directory-attacks.

**Microsoft's guard rail for local accounts.** By default, when a member of the local Administrators group connects over the network with a *local* account, "they won't connect as a full administrator" (UAC remote restrictions). Setting the registry value `LocalAccountTokenFilterPolicy` to 1 "builds an elevated token" and removes that protection, so audit for it. Domain accounts that are local admins get a full token remotely. So does the built-in Administrator account (RID 500, the same number on every Windows machine): Admin Approval Mode for it is off by default (`FilterAdministratorToken` = 0), so it "runs all applications with full administrative privilege". That is why one shared built-in Administrator password is so dangerous, and why lesson 10 makes it unique per machine.

```
<!-- Security log on FS01: one network logon (Microsoft field names; values illustrative) -->
<EventID>4624</EventID>
<Data Name="TargetUserName">adm-jlee</Data>
<Data Name="TargetDomainName">CORP</Data>
<Data Name="LogonType">3</Data>
<Data Name="AuthenticationPackageName">NTLM</Data>
<Data Name="LmPackageName">NTLM V2</Data>
<Data Name="WorkstationName">LAPTOP-07</Data>
<Data Name="IpAddress">10.0.4.27</Data>
<Data Name="ElevatedToken">%%1842</Data>   <!-- Yes: administrator session -->
```
*Defender questions: should adm-jlee ever log on from LAPTOP-07, a user's laptop? Why NTLM, when domain machines normally use Kerberos? Network fields depend on the protocol (Microsoft notes Kerberos network logons may lack a workstation name), so correlate name and address. Overpass-the-hash shows elsewhere: on domain controllers as 4768 or 4769 with RC4 encryption (type 0x17) for an account that normally uses AES, and on the source host as a 4624 logon type 9 with logon process seclogo.*

```
title: Privileged account network logon over NTLM from a non-admin host
id: be017d5e-bcc7-4892-9cb1-a20ef9eac2a4
status: experimental
description: Admin accounts should authenticate with Kerberos from admin workstations.
    An NTLM network logon by one, from anywhere else, deserves a look.
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4624
        LogonType: 3
        AuthenticationPackageName: 'NTLM'
        TargetUserName|startswith: 'adm-'
    filter_admin_workstations:
        WorkstationName|startswith: 'PAW-'
    condition: selection and not filter_admin_workstations
falsepositives:
    - Legacy applications that only speak NTLM
level: medium
tags:
    - attack.lateral-movement
    - attack.t1550.002
```
*A Sigma rule. Sigma is an open, vendor-neutral format for detection rules (logsource says which logs, detection says what to match, condition combines selections), converted into each SIEM's query language. The adm- and PAW- naming is an example convention; use your own.*

**Predict:** A company disables NTLM across the domain. Is pass-the-hash now impossible?

*Answer:* **No.** ATT&CK's overpass-the-hash uses the same stolen hash "to create a valid Kerberos ticket", which then works for pass-the-ticket. Disabling NTLM removes one channel and is worth doing, but the real fix is to stop the hash being stolen or reusable: Credential Guard, the Protected Users group (which stops Kerberos keys for the old RC4 and DES ciphers, the RC4 one being the NT hash itself), unique local passwords and keeping admin credentials off ordinary machines. Lesson 10 covers each.

> **key:** A hash or ticket is a password-equivalent. Protect where it is cached, make each one valid in as few places as possible, and watch for valid logons in the wrong context: right account, wrong machine, wrong protocol, wrong time.

**Quiz:** To pass the hash for a domain account, what does the attacker need?
A. The cleartext password
B. The NT hash, the user name and the domain name
C. The server's private key
D. A valid TGT and the password

*Answer:* B. The NT hash, the user name and the domain name. The NTLMv2 key is HMAC_MD5 of the NT hash with the upper-cased user name and the domain. The challenge comes from the server. Nothing else is secret.

## Lesson 10: Credential hygiene: LAPS, Credential Guard, tiers and JIT admin

You cannot stop every credential from being stolen. The achievable goal is that each stolen credential is **worth little**: unique to one machine, short-lived, and never present on a machine an attacker is likely to control.

Tiny example. Five hundred laptops share one local Administrator password. Steal its hash from one laptop and you hold admin on all five hundred. Give each laptop its own random password and the same theft yields one laptop. The theft did not get harder; it got worthless.

**1. Unique local admin passwords: LAPS.** Microsoft's Windows LAPS (Local Administrator Password Solution) documentation names the problem: "Local administrator accounts often share the same password across many devices, which bad actors can exploit to move laterally". Windows LAPS automatically manages, rotates and backs up each device's local admin password, readable only by authorised administrators. It also manages the DSRM (Directory Services Restore Mode) password on domain controllers.

**2. Keep local accounts off the network.** Microsoft's local accounts guidance: denying local accounts network sign-in "helps to prevent lateral movement" by making sure stolen local credentials cannot be used on other computers. Two well-known SIDs make this name-independent: **S-1-5-113** (Local account) and **S-1-5-114** (Local account and member of Administrators group).

```
; Security template excerpt (secedit .inf) for workstations and member servers
[Privilege Rights]
; "Deny access to this computer from the network"
SeDenyNetworkLogonRight = *S-1-5-114
; "Deny log on through Remote Desktop Services"
SeDenyRemoteInteractiveLogonRight = *S-1-5-114

; Credential Guard check (PowerShell, elevated): 1 in the output = running
; (Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
```
*The two user-right constants are from Microsoft's policy reference pages. Most organisations set these through Group Policy rather than a raw template; the template shows exactly what the policy stores.*

**3. Credential Guard.** It "uses Virtualization-based security (VBS) to isolate secrets", protecting "NTLM password hashes, Kerberos Ticket Granting Tickets (TGTs), and credentials stored by applications as domain credentials". With it on, LSASS talks to an isolated process, `LSAIso.exe`, whose memory the rest of the OS cannot read. It is on by default from Windows 11 22H2 and Windows Server 2025 on domain-joined machines that are not domain controllers and meet the licensing (Enterprise or Education) and hardware requirements. Limits from the same documentation: it does not protect the Active Directory database on domain controllers, and when enabled, NTLMv1, MS-CHAPv2, Digest and CredSSP cannot use the signed-in credentials. Windows logs System event 13 from WinInit when LsaIso.exe starts.

**4. Protected Users group.** For members, NTLM stops caching the NT hash, Kerberos stops creating DES or RC4 keys and does not cache long-term keys after the first TGT, delegation is refused, and TGTs cannot be renewed beyond their initial four-hour lifetime. Put admin accounts in it; test first, because NTLM-only applications will break for them.

**5. Tiers and admin workstations.** If a domain admin signs in to an ordinary laptop, that laptop now holds a domain admin credential, and every laptop is a path to the domain. Microsoft's **AD tier model** "focused on containing unauthorized escalation of privilege" by splitting administration into tiers; in practice, credentials from a more valuable tier are never used on a less trusted machine. Its successor, the **enterprise access model**, keeps the idea: the old Tier 0 becomes the **control plane** (identity systems such as domain controllers), and the rest splits into a management plane, a data or workload plane, and user and app access.

Admins of the control plane work from a **privileged access workstation** (PAW): Microsoft's highest-security configuration, which blocks email and web browsing, "the most common vector for phishing attacks". For remote desktop to servers, **Remote Credential Guard** redirects Kerberos requests back to the connecting device so credentials "are never passed over the network to the target device".

**Animation: Why admin credentials must not touch lower tiers**
1. Three planes of decreasing value. User laptops face phishing every day, so assume some of them are compromised at any time.
2. The broken habit: a domain admin signs in to a laptop to help a user. Their credential is now cached in that laptop's LSASS.
3. An intruder on that laptop who reaches SYSTEM takes the credential and goes straight to the control plane. One phish, whole domain.
4. The tiered habit: control-plane admins use a PAW and never sign in to lower tiers, so no laptop or server ever caches a control-plane credential.

**6. Just-in-time and just-enough admin.** A standing admin account is a credential that is always worth stealing. **Just-in-time** (JIT) access makes privilege temporary: Microsoft Entra (Microsoft's cloud identity service, formerly Azure Active Directory) **Privileged Identity Management** (PIM) offers "just-in-time privileged access", "time-bound access" with start and end dates, approval to activate a role and MFA at activation. **Just Enough Administration** (JEA) narrows what an admin session can do in PowerShell and lets you "reduce the number of administrators on your machines using virtual accounts". Fewer, shorter, narrower privileges mean fewer valuable credentials sitting in memory.

**Animation: Which control blunts which credential-theft path (simplified)**
1. Rows are controls from this lesson, columns are theft paths from lessons 8 and 9. 1 means the control is designed to stop that path, 0.5 that it limits it, 0 that it does not address it.
2. Reused local admin hashes are stopped by unique passwords (LAPS) and by refusing local accounts on the network. Credential Guard does not help: the SAM is not what it protects.
3. Domain credentials in LSASS: Credential Guard isolates them, Protected Users stops NTLM hash caching, tiering keeps them off risky machines. JIT shortens how long they are worth stealing.
4. Nothing on this list fixes a password left in a script or GPP file. That needs secret scanning and a vault, and changing every password that was exposed.

**Quiz:** Which control directly stops a local Administrator hash stolen from one laptop being reused on the other 499?
A. Credential Guard
B. Protected Users group
C. Remote Credential Guard
D. Windows LAPS

*Answer:* D. Windows LAPS. LAPS gives every device its own rotating local admin password, so the stolen hash is valid on one machine only. Credential Guard protects domain credentials in LSASS, not local SAM hashes; Protected Users is for domain accounts; Remote Credential Guard protects RDP sessions.

**Quiz:** A team enables Credential Guard on its domain controllers and concludes the domain's password hashes are now protected. What is wrong?
A. Nothing: Credential Guard protects all hashes on the machine
B. Credential Guard does not protect the Active Directory database on domain controllers
C. Credential Guard only works on Linux
D. Credential Guard needs Protected Users to be empty

*Answer:* B. Credential Guard does not protect the Active Directory database on domain controllers. Microsoft's documentation states Credential Guard does not protect the AD database running on domain controllers, and default enablement covers machines that are not DCs. Domain controllers are protected by tiering: only control-plane admins from PAWs ever touch them.

## Lesson 11: Discovery: how intruders map a network, and why it is noisy

An intruder who lands on LAPTOP-07 has no map. Before moving, they need answers: which accounts are admins, which servers exist, which shares are open, which hosts answer on admin ports. **Discovery** (ATT&CK [TA0007](https://attack.mitre.org/tactics/TA0007/)) is that information gathering, and ATT&CK notes that "native operating system tools are often used" for it.

Tiny example. Ana opens the finance share every morning: one connection to one file server. Malware on Ana's laptop that wants to find every share in the building tries hundreds of machines in minutes. Same protocol, same port, completely different shape.

**What real attackers looked for.** The Conti advisory lists the discovery behaviour of Conti ransomware itself:

- reading the local ARP cache (the table of recently seen neighbours on the network) with the `GetIpNetTable()` API, and checking that targets are local, non-internet addresses (T1016);
- listing network connections (T1049) and processes, looking for any with "sql" in the name (T1057), because databases are worth encrypting;
- enumerating SMB shares on other machines with `NetShareEnum()` ([T1135](https://attack.mitre.org/techniques/T1135/)).

In the HSE intrusion, PwC's timeline records "AD and domain reconnaissance" on 7 May 2021, the same day the attacker first used highly privileged accounts and compromised servers. Discovery came right before the damage spread, which makes it one of the best places to catch an intrusion.

**Why it is noisy.** Ordinary users and services have narrow, repetitive habits: the same few servers, the same few ports. Most discovery is broad by definition. Directory discovery is the exception: a collector such as BloodHound or AdFind sends a burst of LDAP (directory) queries to one domain controller, so watch query volume per client in directory logs or EDR telemetry. Two shapes stand out:

1. **Fan-out**: one source contacting many distinct hosts on administrative ports (RPC 135, SMB 445, RDP 3389, WinRM 5985 and 5986) in a short window.
2. **Bursts of built-in commands** from an unusual parent: account, group, domain-trust and share listings run one after another by a process that is not an admin's shell.

The code below measures fan-out from connection records, such as firewall logs, NetFlow (network flow summaries exported by routers) or Sysmon event 3.

```
# fanout.py: which hosts touched many distinct peers on admin ports?
from collections import defaultdict

ADMIN_PORTS = {135, 445, 3389, 5985, 5986}   # RPC, SMB, RDP, WinRM
THRESHOLD = 10                                # distinct peers per window

def fanout(conns, window_s=600):
    peers = defaultdict(set)                  # (source, window) -> {dest}
    for ts, src, dst, port in conns:
        if port in ADMIN_PORTS:
            peers[(src, ts // window_s)].add(dst)
    return {k: len(v) for k, v in peers.items() if len(v) >= THRESHOLD}

conns = [
    (12, "laptop1", "fs01", 445), (40, "laptop1", "dc01", 445),
    (95, "laptop2", "fs01", 445), (130, "laptop3", "fs01", 445),
    (300, "laptop3", "dc01", 135),
]
conns += [(200 + i, "laptop7", f"10.0.1.{i}", 445) for i in range(1, 41)]
conns += [(100 + 9 * i, "backup01", f"srv{i:02d}", 445) for i in range(25)]
print(fanout(conns))
# {('laptop7', 0): 40, ('backup01', 0): 25}
```
*Runnable as shown; the last comment is its actual output. Timestamps are seconds, and window 0 covers the first 10 minutes.*

**Animation: Distinct admin-port peers per source in one 10-minute window**
1. Normal users: one to two peers each (a file server and a domain controller).
2. laptop7 touches 40 different hosts on SMB in 40 seconds. No user does that; share enumeration or a worm does.
3. backup01 also crosses the threshold with 25 servers. It is the backup server doing its job: a known high-fan-out role, to allowlist by name and role.

**Tuning without going blind.** Backup servers, vulnerability scanners, management and monitoring servers legitimately talk to everything. Allowlist them by *role* (and watch those systems closely, because a compromised management server is an excellent pivot). Do not raise the threshold until the alerts stop: that also hides laptop7.

**Slow discovery** defeats short windows. Add a second view: distinct peers per host per day, compared with that host's own history. A laptop that has never touched more than three servers and today touched thirty is worth a question even if no 10-minute window was busy.

**Prevent:** host firewalls that stop workstations accepting SMB, RPC and WinRM from other workstations (lesson 14) turn discovery into failed connections, which are themselves a loud signal.

**Predict:** An intruder spreads the same 40 SMB probes evenly over four hours, one every six minutes. Does the 10-minute, threshold-10 rule above fire?

*Answer:* **No.** One probe every 360 seconds puts at most two in any 600-second window, far below 10. That is why the slow, per-day view against the host's own baseline matters: over the day, laptop7 still reaches 40 distinct hosts, against a history of two or three.

**Quiz:** backup01 triggers the fan-out alert every night. What is the best response?
A. Raise the global threshold to 30
B. Delete the rule; it is too noisy
C. Allowlist backup01 for its known role and destinations, keep the rule for everything else, and monitor backup01 itself closely
D. Block backup01 from using SMB

*Answer:* C. Allowlist backup01 for its known role and destinations, keep the rule for everything else, and monitor backup01 itself closely. The alert is correct but expected for that role. A targeted exception keeps the signal for every other host. Raising the threshold would also have hidden laptop7, and blocking the backup server breaks backups.

## Lesson 12: Lateral movement channels and the logs each one leaves

**Lateral movement** is signing in to another machine with credentials you hold, and running something there. Almost every channel is a normal administration tool, which is the point: ATT&CK's tactic page notes that using legitimate credentials "with native network and operating system tools" may be stealthier than installing new tools.

Tiny example. An IT admin uses remote PowerShell to restart a service on FS01. An intruder holding that admin's hash does exactly the same thing. The target sees a valid network logon and a process start in both cases. The difference is in context: source machine, time, account habits and what ran.

The channels, what happens on the target, and what it writes there:

- **SMB admin shares plus a service** (PsExec-style). Over TCP 445 the tool copies a program to a hidden admin share such as `ADMIN$` ([T1021.002](https://attack.mitre.org/techniques/T1021/002/)) and starts it through "a temporary Windows service created through the service control manager API" ([T1569.002](https://attack.mitre.org/techniques/T1569/002/)). Target logs: **4624** type 3; **5140** share accessed (if *Audit File Share* is on); **7045** / **4697** service installed; a process whose parent is `services.exe`. PsExec is a Sysinternals tool for running processes on other machines.

- **WMI** (Windows Management Instrumentation, Windows' management interface): remote WMI travels over DCOM (Distributed Component Object Model), which starts on port 135 and then moves to a dynamically assigned high port, or over WinRM ([T1047](https://attack.mitre.org/techniques/T1047/)). Target: 4624 type 3; new processes whose parent is the WMI Provider Host, `wmiprvse.exe`.
- **WinRM / PowerShell remoting** (Windows Remote Management, ports 5985 HTTP and 5986 HTTPS, [T1021.006](https://attack.mitre.org/techniques/T1021/006/)): 4624 type 3; with script block logging on, PowerShell **4104** records the script.
- **Remote scheduled tasks** ([T1053.005](https://attack.mitre.org/techniques/T1053/005/)) and **DCOM objects** ([T1021.003](https://attack.mitre.org/techniques/T1021/003/)): also common. Target: 4624 type 3, then Security **4698** (task created, with *Audit Other Object Access Events* on) or a child of the DCOM host process.

- **RDP** ([T1021.001](https://attack.mitre.org/techniques/T1021/001/)): an interactive desktop over TCP 3389; 4624 **type 10** (RemoteInteractive), plus the *Restricted Admin Mode* field (Yes when the client connected in Restricted Admin mode, which does not hand reusable credentials to the server; the trade-off is that such a session can be opened with an NT hash alone, so an unexpected Yes is worth an alert).
- **SSH** ([T1021.004](https://attack.mitre.org/techniques/T1021/004/)): Linux auth logs record `Accepted publickey` or `Accepted password` with the source address (linux-for-security). Modern Windows also ships an SSH server.
- **Cloud consoles and APIs** ([T1021.007](https://attack.mitre.org/techniques/T1021/007/)): many enterprises federate on-premises identities to the cloud, so a stolen domain credential may log in to the cloud control plane. The trail is in the cloud's audit log; AWS CloudTrail, for example, records actions "taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs".

Every channel needs an account the target accepts. That is why lessons 8 to 10 come before this one: credential hygiene shrinks the number of channels that work at all.

**Animation: Which log signal each movement channel produces on the target**
1. Simplified map of the main signals on the target host. Dark cells mean the channel normally produces that event, given the audit settings from windows-for-security.
2. SMB plus service creation is the loudest: a network logon, a new service and a process started by services.exe, within seconds.
3. Network logons (type 3) are shared by SMB, WMI and WinRM. On their own they are everyday noise; the process that follows tells them apart.
4. RDP is the one Windows channel with its own logon type (10). SSH lives in a different log entirely, so collect Linux auth logs too.

**Animation: One PsExec-style hop as an event stream on the target (illustrative)**
1. t = 0 s: a network logon by an admin account from LAPTOP-07 (4624, type 3), with 4672 listing its special privileges.
2. t = 1 s: the hidden ADMIN$ share is accessed (5140) and a new executable appears in the Windows folder (Sysmon 11).
3. t = 3 s: the service control manager installs a new service pointing at that file (System 7045; Security 4697 if auditing is on).
4. t = 4 s: the service starts: its binary runs as a child of services.exe and starts the requested command (4688, Sysmon 1).
5. Read as a sequence, eight events in about five seconds tell one story. Any one alone is ordinary; the chain from one source account is not.

```
title: Service installed from outside the usual program folders
id: dd773c1e-aac1-4311-a964-6f92e7a678da
status: experimental
description: Remote execution tools often install a short-lived service whose binary
    sits in the Windows folder or a temp path rather than Program Files or System32.
logsource:
    product: windows
    service: system
detection:
    selection:
        Provider_Name: 'Service Control Manager'
        EventID: 7045
    usual_locations:
        ImagePath|contains:
            - '\Program Files\'
            - '\Program Files (x86)\'
            - '\System32\'
    condition: selection and not usual_locations
falsepositives:
    - Agents and installers that place service binaries elsewhere (allowlist them)
level: medium
tags:
    - attack.lateral-movement
    - attack.t1569.002
```
*Field names follow the SigmaHQ repository's System-log rules. SigmaHQ also maintains a narrower rule that matches the PsExec service by its name, PSEXESVC; layered rules catch both the known tool and its look-alikes.*

**SSH has its own credential trap: agent forwarding.** An SSH agent holds your unlocked private keys. With agent forwarding on, a server you connect to can ask your agent to sign logins onward. The `ssh_config(5)` manual warns that users who can bypass file permissions on that server "can access the local agent through the forwarded connection": they cannot copy the key, but "they can perform operations on the keys that enable them to authenticate using the identities loaded into the agent". A root intruder on a jump host can therefore ride every admin who forwards an agent through it. Prefer `ProxyJump`, which connects to the jump host and then opens a TCP forward to the destination, so authentication to the final server happens from your own machine.

**Quiz:** On a file server you see 4624 type 3 from an admin account, then 7045 for a service called `XYZSVC` with an image path in `C:\Windows\`, then a process started by services.exe. What happened most likely?
A. Someone logged in at the console
B. A remote execution tool used SMB and a temporary service to run a command
C. A scheduled task ran
D. RDP session reconnected

*Answer:* B. A remote execution tool used SMB and a temporary service to run a command. A network logon followed by a freshly installed service and a child of services.exe is the SMB-plus-service pattern (T1021.002 with T1569.002). Console logons are type 2, RDP is type 10, and scheduled tasks write their own events.

**Quiz:** Which logon type separates an RDP session from SMB, WMI or WinRM access in 4624?
A. Type 2
B. Type 3
C. Type 10
D. Type 9

*Answer:* C. Type 10. RDP produces type 10 (RemoteInteractive). SMB, WMI and WinRM all produce type 3 (Network), so for those you need the events that follow to tell them apart.

## Lesson 13: Pivoting and tunnelling: reaching networks you cannot reach

Firewalls divide networks into zones. An intruder's own computer on the internet usually cannot reach the internal database or the domain controllers at all. **Pivoting** means using a compromised machine as a stepping stone: it can reach places the attacker cannot, so the attacker sends traffic *through* it.

Tiny example. A company's web server sits in a DMZ (demilitarised zone: a network segment between the internet and the internal network). The internet can reach the web server on port 443. The web server can reach the database on port 5432 because the application needs it. Nothing on the internet can reach port 5432. Once the web server is compromised, it becomes the attacker's relay to everything the web server is allowed to talk to.

ATT&CK describes two related techniques:

- **Internal proxy** ([T1090.001](https://attack.mitre.org/techniques/T1090/001/)): a compromised system relays command-and-control traffic for others, to "reduce the number of simultaneous outbound network connections", survive connection loss, or "ride over existing trusted communications paths". Peer-to-peer relays over SMB blend into normal Windows traffic.
- **Protocol tunnelling** ([T1572](https://attack.mitre.org/techniques/T1572/)): "explicitly encapsulating a protocol within another", for example SSH tunnelling (SSH port forwarding). It can hide traffic inside an allowed protocol and reach "otherwise unreachable systems", such as SMB or RDP that firewalls would filter.

A **tunnel** hides what is inside it, not that it exists. Its outer connection still has a source, a destination, a duration and a byte count.

**Animation: A pivot through the DMZ, and where defenders see it**
1. Direct connections from the internet to internal admin ports are dropped at the perimeter. This is what segmentation is for.
2. The web server is reachable on 443 and is allowed to reach the database. After compromise, the attacker carries their traffic inside a tunnel to it.
3. If the DMZ firewall also lets the web server reach the domain controller, the relay extends there: RDP and SMB from a web server.
4. Defender view: a web server opening RDP or SMB to a DC is a source and destination pair it never had. Egress rules should refuse it and flow logs should flag it.

**What pivoting leaves behind:**

- **New connection pairs.** A server that suddenly talks to hosts or ports it never used. Flow logs and firewall logs show this without decrypting anything.
- **Long-lived connections with steady, small traffic**, typical of interactive sessions or relays rather than web requests.
- **New listening ports or relay processes** on the compromised host (Sysmon event 3 for connections, and a comparison with the host's normal listeners).
- **SSH sessions carrying forwards** on Linux jump hosts.

**Prevent:** give every server an **egress** (outbound) policy that allows only what its job needs, so a compromised web server can reach its database and nothing else. On SSH servers that are not meant to be jump hosts, disable forwarding.

```
# nftables on the DMZ web server: it may only start the connections its job needs
table inet egress {
  chain out {
    type filter hook output priority 0; policy drop;
    ct state established,related accept      # replies to inbound HTTPS
    oif "lo" accept
    ip daddr 10.0.20.15 tcp dport 5432 accept # the application's database
    ip daddr 10.0.0.53 udp dport 53 accept    # the internal DNS resolver
    log prefix "egress-drop " drop            # everything else: refused and logged
  }
}

# /etc/ssh/sshd_config.d/60-no-forwarding.conf on servers that are not jump hosts
DisableForwarding yes
```
*nftables is the Linux kernel's packet filter. DisableForwarding turns off TCP, agent, X11 and socket forwarding in sshd. sshd_config(5) adds a caveat: disabling forwarding does not help much if users still have a shell and can run their own forwarders, so the egress policy does the real work.*

**Predict:** The egress policy above is in place and the web server is compromised. The attacker tries to reach the domain controller's SMB port through it. What do defenders get?

*Answer:* The connection is **refused**, and the `egress-drop` log line records a source (the web server), a destination (the DC) and port 445 that this server has no reason to use. A blocked attempt like that is a high-quality alert: almost no false positives, and it arrives at the moment the intruder starts pivoting, before anything internal is touched.

**Quiz:** Why does protocol tunnelling not make the activity invisible to network defenders?
A. Tunnels are always unencrypted
B. The outer connection still shows its endpoints, timing, duration and volume
C. Firewalls decrypt all SSH traffic by default
D. Tunnels only work over UDP

*Answer:* B. The outer connection still shows its endpoints, timing, duration and volume. Encapsulation hides the inner protocol, not the outer flow. A web server holding a long SSH session to an unusual host, or moving steady traffic for hours, stands out in flow and firewall logs without any decryption.

## Lesson 14: Defending the path: segmentation, admin hygiene, EDR, HSE timeline

No single control stops a post-foothold intrusion. The working approach is to put an obstacle and a sensor at **every** link of the chain from lesson 1, so the intruder has to win many times in a row while you only have to notice once and act.

The US advisories in this course converge on the same short list. For Conti, CISA, the FBI and the NSA recommended multifactor authentication, "robust network segmentation", timely patching, removing unneeded remote-access tools, endpoint detection and response tools, restricting RDP, and auditing admin accounts under "least privilege and separation of duties". For NotPetya, CISA advised host-based firewalls that "block workstation-to-workstation communications", disabling or limiting remote WMI and file sharing, and limiting who holds admin rights.

Mapped to the chain:

- **Escalation:** the Linux and Windows audits from lessons 2 to 7 on a schedule; patch known-exploited bugs first. CISA tracks them in its Known Exploited Vulnerabilities catalogue; CISA closed PrintNightmare's emergency directive and moved its required actions to Binding Operational Directive (BOD) 22-01, the directive behind that catalogue.
- **Credential access:** Credential Guard, LSA protection, Protected Users, LAPS, no secrets in files (lessons 8 to 10).
- **Discovery:** fan-out and command-burst detection (lesson 11).
- **Lateral movement:** workstations do not accept admin protocols from other workstations; admins work from PAWs with just-in-time rights; the event chains from lesson 12 are alerts.
- **Everywhere:** **EDR** (endpoint detection and response: security software on each host that records what runs there and can alert and respond; CISA says such tools "allow a high degree of visibility into the security status of endpoints") and central log collection that the intruder cannot erase from the host.

```
# Workstations: refuse SMB, RPC, WinRM and RDP from the workstation subnet (PowerShell, admin)
# Deploy through Group Policy in practice; servers and admin PAWs keep their own rules.
New-NetFirewallRule -DisplayName 'Block admin protocols from workstations' `
  -Direction Inbound -Action Block -Protocol TCP `
  -LocalPort 135, 445, 3389, 5985, 5986 `
  -RemoteAddress 10.0.4.0/22

# Check what is now enforced
Get-NetFirewallRule -DisplayName 'Block admin protocols from workstations' |
  Get-NetFirewallPortFilter
```
*One rule implements CISA's NotPetya advice to block workstation-to-workstation traffic for the ports in this course. Test it first: some helpdesk tools rely on these ports and need an exception from their own management hosts only.*

**Case: Colonial Pipeline and DarkSide (May 2021).** DarkSide was, in CISA's words, ransomware-as-a-service. Joseph Blount, Colonial's CEO, told the US Senate that the company found a ransom note on 7 May 2021 and halted the pipeline to keep the malware away from the operational technology (OT: the systems that control physical equipment). Blount's testimony says the attacker "exploited a legacy virtual private network (VPN) profile that was not intended to be in use". CISA's advisory on the incident stressed "robust network segmentation between IT and OT networks" and reported "no indications that the threat actor moved laterally to OT systems". Two lessons: forgotten remote access is a foothold, and segmentation is what kept the intrusion in IT.

**Case: the Conti playbook.** CISA reports that a leaked Conti playbook told affiliates to escalate and move laterally with known bugs including the 2017 SMBv1 vulnerabilities, PrintNightmare (lesson 7) and **Zerologon** (CVE-2020-1472), a flaw in the Netlogon protocol of domain controllers that is covered in active-directory-attacks (found by Tom Tervoort of the security firm Secura, now part of Bureau Veritas; CISA ordered it patched in [Emergency Directive 20-04](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday)). Every one had a patch. Criminal playbooks favour old, patched bugs because many networks have not applied the fix.

**Animation: The HSE intrusion, day by day from the phishing email (16 March 2021)**
1. Day 0: phishing email with a malicious Excel file. Day 2 (18 March): it is opened and patient zero is infected. Day 7: persistence is added.
2. Day 15 (31 March): antivirus detects Cobalt Strike and Mimikatz on patient zero. It is in monitor mode, so nothing is blocked, and no investigation starts.
3. Days 16 to 51: the response provider found no significant attacker activity. Day 52 (7 May): AD reconnaissance, privileged accounts used, first servers compromised.
4. Days 53 to 57: hospitals are compromised. Hospital C asks about Cobalt Strike alerts (day 55) and is told the risk is low. Hospital A's responders reset 4,500 passwords (day 57).
5. Day 58: a provider emails that threats went unhandled on at least 16 systems since 7 May. Day 59 (14 May, 01:00): Conti runs. Several sensors fired; the response never caught up.

Read the HSE timeline as a defender. There was an eight-week window and at least three detections. PwC also records that the Department of Health, "a third party to the HSE's environment", "successfully acted on a detection" and prevented the ransomware across the vast majority of its systems. The difference was not the sensor; it was whether a detection became an investigation. That is why this course pairs every technique with what it leaves behind: evidence only matters if someone is expected to act on it.

> **key:** Escalation and lateral movement are a chain of small, valid-looking steps. Make each step harder (least privilege, unique and protected credentials, segmentation, patching known-exploited bugs) and make each step visible (forwarded logs, EDR, the event chains in this course), then make sure every alert has an owner.

**Practise legally.** Only test systems you own or have written permission to test.

- [EVTX-ATTACK-SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES): Windows event logs recorded during attack techniques, in folders by ATT&CK tactic, including Privilege Escalation, Credential Access and Lateral Movement. Practise reading 4624, 7045 and Sysmon chains.
- [OTRF Security-Datasets](https://github.com/OTRF/Security-Datasets): recorded security events from simulated attacks, to replay and hunt through.
- [SigmaHQ rules](https://github.com/SigmaHQ/sigma): the public Sigma rule repository; read the rules for the techniques in this course and test them on the datasets above.
- [Blue Team Labs Online](https://blueteamlabs.online/): investigation challenges for defenders.
- [Hack The Box](https://www.hackthebox.com/): legal practice machines where Linux and Windows privilege escalation can be tried hands-on, then compared with the logs they leave.

**Quiz:** PwC found several detections in the HSE network weeks before the ransomware ran. What was the main failure?
A. There were no security tools at all
B. The attacker used an unknown zero-day exploit
C. Logs were encrypted by the ransomware before anyone could see them
D. Detections did not lead to an investigation and response in time

*Answer:* D. Detections did not lead to an investigation and response in time. Antivirus saw Cobalt Strike and Mimikatz on 31 March, hospitals saw alerts in May, and a provider flagged unhandled threats the day before. None became an incident investigation in time. Where the Department of Health did act, the ransomware was largely prevented.

**Quiz:** CISA reported no indication that the DarkSide actors moved laterally from Colonial's IT network to OT. Which control does that point to?
A. Segmentation between IT and OT networks
B. Disabling the Print Spooler
C. AlwaysInstallElevated set to 0
D. Longer passwords on the VPN

*Answer:* A. Segmentation between IT and OT networks. CISA's advisory stressed robust IT/OT segmentation so attackers cannot pivot to OT even if IT is compromised. Colonial still shut the pipeline as a precaution, which shows how much the IT side mattered operationally.

## Sources

- [MITRE ATT&CK: Privilege Escalation (TA0004)](https://attack.mitre.org/tactics/TA0004/)
- [MITRE ATT&CK: Lateral Movement (TA0008)](https://attack.mitre.org/tactics/TA0008/)
- [CISA, FBI, NSA, USSS: AA21-265A Conti Ransomware (PDF)](https://www.cisa.gov/sites/default/files/publications/AA21-265A-Conti_Ransomware_TLP_WHITE.pdf)
- [CISA: Petya Ransomware alert (NotPetya propagation)](https://www.cisa.gov/news-events/alerts/2017/07/01/petya-ransomware)
- [CISA: AA21-131A DarkSide ransomware (Colonial Pipeline)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a)
- [Joseph Blount testimony to the US Senate (June 2021)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [PwC: Conti cyber attack on the HSE, independent post incident review](https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf)
- [sudoers(5) manual](https://www.sudo.ws/docs/man/sudoers.man/)
- [Qualys: Baron Samedit advisory (CVE-2021-3156)](https://www.qualys.com/2021/01/26/cve-2021-3156/baron-samedit-heap-based-overflow-sudo.txt)
- [Qualys: PwnKit advisory (CVE-2021-4034)](https://www.qualys.com/2022/01/25/cve-2021-4034/pwnkit.txt)
- [Docker: Linux post-installation steps (docker group warning)](https://docs.docker.com/engine/install/linux-postinstall/)
- [Microsoft: CreateProcess (unquoted path resolution)](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessa)
- [Microsoft: Service security and access rights](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights)
- [Microsoft: AlwaysInstallElevated](https://learn.microsoft.com/en-us/windows/win32/msi/alwaysinstallelevated)
- [Microsoft: Impersonate a client after authentication](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/impersonate-a-client-after-authentication)
- [Microsoft: Recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules)
- [CISA: Emergency Directive 21-04 (PrintNightmare)](https://www.cisa.gov/news-events/directives/ed-21-04-mitigate-windows-print-spooler-service-vulnerability)
- [Microsoft: MS-NLMP NTLM v2 authentication](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/5e550938-91d4-459f-b67d-75d70009e3f3)
- [Microsoft: Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft: Credential Guard overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/)
- [Microsoft: Enterprise access model (privileged access)](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model)
- [Microsoft: Event 4624, an account was successfully logged on](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4624)
- [AWS: Instance Metadata Service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [SigmaHQ: Sigma rule format](https://sigmahq.io/docs/basics/rules.html)
