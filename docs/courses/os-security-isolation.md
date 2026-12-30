# OS security, privilege and isolation

How operating systems separate programs and users: the kernel boundary, reference monitors, MAC, capabilities, privilege separation, seccomp, namespaces, sandboxes, VMs, and the bugs that break them.

Security · Foundation · 17 lessons · about 195 minutes · https://devdump.katkode.com/courses/os-security-isolation

Why it matters: How operating systems separate users and programs, and how setuid, capabilities and sandboxes fail.

Prerequisites: [Linux for security: users, permissions, processes and logs](https://devdump.katkode.com/courses/linux-for-security.md)

## What you will learn

- Explain why the system call is the only door into the kernel and why kernel bugs outrank all others
- Contrast DAC and MAC and read SELinux type rules, AppArmor profiles and their denial logs
- Grant one Linux capability instead of root and drop privileges correctly in C
- Explain OpenSSH privilege separation and Chrome's broker model, and why each contains a compromise
- Describe how seccomp, namespaces and cgroups build a container, and why chroot is not a boundary
- Compare containers, gVisor and microVMs by what untrusted code can reach in the host kernel
- Recognise confused deputies and TOCTOU races, and fix them with the caller's authority
- Explain Dirty Pipe, Baron Samedit, runc CVE-2019-5736 and Leaky Vessels and the layer that stops each

## Lesson 1: The kernel/user boundary: rings and the system call door

Every protection in this course rests on one fact: an ordinary program cannot touch the disk, the network card or another program's memory by itself. It has to ask the **kernel**, the core of the operating system that owns the hardware and decides every request.

Tiny example: when you run `cat notes.txt`, `cat` does not read the disk. It asks the kernel to open the file, the kernel checks the permission bits you met in linux-for-security, and only then hands back data. If the check passes, `cat` gets a **file descriptor**, a small number that stands for the open file in every later read; if it fails, `cat` gets an error number and nothing else.

The hardware enforces this split. The processor runs in one of two modes: **user mode**, where privileged instructions (talking to devices, changing memory mappings) are forbidden, and **kernel mode**, where everything is allowed. Programs run in user mode; the kernel runs in kernel mode.

On x86 processors the modes are called **privilege levels**, numbered 0 to 3, and Intel's manual draws them as concentric **rings of protection** with the kernel at the centre (level 0). The manual advises systems that use only two levels to use 0 and 3. That is where the phrases "ring 0" (kernel) and "ring 3" (programs) come from.

How does a user program get anything done? Through a **system call** (syscall): a numbered request to the kernel. The C library wrapper, for example `open()`, copies the syscall number and arguments into registers, then executes a special **trap** instruction that switches the processor to kernel mode and jumps to a handler (`syscall(2)`).

The program cannot choose where it lands. At boot the kernel registers a **trap table**, the list of entry points the hardware may jump to (OSTEP, *Operating Systems: Three Easy Pieces*, a free textbook by Remzi and Andrea Arpaci-Dusseau, chapter 6). So the only way into kernel mode is through doors the kernel built, and at each door the kernel checks who is asking.

The code in this course is C, the language of the kernel and most system tools. The comments say what each line does, so you can follow it without writing C yourself.

```
/* door.c: ask the kernel for two things an ordinary user may not have */
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void) {
    printf("uid=%d euid=%d\n", getuid(), geteuid());
    int fd = open("/etc/master.passwd", O_RDONLY);   /* root-only file on macOS */
    printf("open: %d (%s)\n", fd, fd < 0 ? strerror(errno) : "ok");
    int r = setuid(0);                               /* ask to become root */
    printf("setuid(0): %d (%s)\n", r, r < 0 ? strerror(errno) : "ok");
    return 0;
}

% cc -Wall -o door door.c && ./door
uid=501 euid=501
open: -1 (Permission denied)
setuid(0): -1 (Operation not permitted)
% ls -l /etc/master.passwd
-rw-------  1 root  wheel  10004 Sep 24 19:06 /etc/master.passwd
```
*Run on macOS. Both requests reach the kernel and both are refused: EACCES for the file (mode 600, owner root) and EPERM for becoming root. Linux behaves the same way with /etc/shadow.*

**Animation: One program, two system calls, two refusals**
1. door calls open(). The C library puts the syscall number and the path into registers.
2. The trap instruction switches the CPU to kernel mode and jumps to the kernel's registered entry point. The program cannot pick any other address.
3. The kernel compares the caller's effective UID (501) with the file's owner and mode (root, 600). No permission bit matches.
4. The kernel returns an error number and drops back to user mode. The wrapper turns it into -1 with errno EACCES.
5. Same door for setuid(0). Only a privileged process may set arbitrary user IDs, so the kernel answers EPERM.
6. Simplified: real kernels also check capabilities and security modules here. The point stands: every request crosses one guarded boundary.

**Predict:** A program written in assembly skips the C library and executes the trap instruction itself, with the syscall number for open. Does it get around the permission check?

*Answer:* No. The library only packages the arguments; the check happens inside the kernel after the trap. That is why every defence in this course lives in the kernel or below it, and why filters like seccomp (lesson 9) sit at the syscall entry where no program can avoid them.

**Why kernel bugs are the worst bugs.** The kernel is the thing doing all the checking. A bug in a setuid program gives an attacker that program's power; a bug in the kernel can switch off every check for every process at once, including processes in containers, which share the host kernel (lesson 13). You saw this with Dirty COW (CVE-2016-5195) in linux-for-security: one kernel race let any local user write to read-only files and so become root. Lesson 16 adds its successor, Dirty Pipe.

The defender view starts here: keep the kernel patched and rebooted, and shrink how much of it untrusted code can reach. Most of this course is about the second half.

> **key:** User programs run in ring 3 and can only ask; the kernel runs in ring 0 and decides. A system call is the only door between them. Sandboxing is mostly the art of closing doors and narrowing what each open door accepts.

**Quiz:** Why can't a user-mode program simply jump to the kernel function that writes blocks to the disk?
A. Because the C library refuses to call it
B. Because kernel functions are written in a different language
C. Because the processor only enters kernel mode through entry points the kernel registered at boot, and privileged instructions fault in user mode
D. Because disk writes need a password

*Answer:* C. Because the processor only enters kernel mode through entry points the kernel registered at boot, and privileged instructions fault in user mode. The hardware enforces the boundary. A jump to a kernel address from user mode does not raise privilege; only the trap instruction does, and it always lands on the kernel's registered handler, which checks the caller first.

**Quiz:** Which bug is usually the most severe for a multi-user Linux server?
A. A crash in a user's text editor
B. A memory bug in a kernel system call that any process can make
C. A memory bug in a setuid program that only root can run
D. A typo in a log message

*Answer:* B. A memory bug in a kernel system call that any process can make. A kernel bug reachable from any process can bypass every permission check, for every user and every container on the host. A setuid program that only root can run gives an attacker nothing new.

## Lesson 2: The reference monitor: one checker that sees every access

Picture an office where every door has its own lock and its own rules, set by whoever installed it. Now picture one guard who stands between everyone and everything, holds the single rulebook, and checks every attempt to open any door. The second office is far easier to reason about. That guard is the idea behind the **reference monitor**.

In 1972 James P. Anderson, a computer security consultant, wrote the *Computer Security Technology Planning Study* for the US Air Force. It describes a reference monitor whose job is "to validate all references (to programs, data, peripherals, etc.) made by programs in execution against those authorized for the subject". A **subject** is the active party (a process running for a user); an **object** is what it touches (a file, a socket, a device).

The report calls the real implementation the **reference validation mechanism** and adds three conditions:

1. it must be **tamper proof**;
2. it must **always be invoked**, with no path around it;
3. it must be **small enough** to be analysed and tested for correctness.

**Animation: A reference monitor sits on every path from subject to object**
1. A subject (a process) wants an object (a file). Under the reference monitor model, there is no direct path between them.
2. Every request goes to the monitor, which looks up the policy for this subject, this object and this kind of access (read, write, execute).
3. Allowed: the monitor performs or permits the access and can record it. Fail-safe default: anything the policy does not grant is refused.
4. Always invoked fails if any path skips the monitor, such as a raw disk device or a buggy driver. Then the policy no longer matters.
5. Tamper proof fails if the subject can rewrite the monitor or its policy, for example through a kernel memory bug. On Linux the kernel plays the monitor, so both failures mean kernel bugs.

Three years later Jerome Saltzer and Michael Schroeder, both at MIT, published *The Protection of Information in Computer Systems* (1975). Their design principles still frame OS security:

- **Complete mediation**: every access to every object must be checked. They warn to be sceptical of remembering the result of a check for speed.
- **Least privilege**: every program and user should operate with the least set of privileges needed for the job.
- **Fail-safe defaults**: base decisions on permission, not exclusion; the default is no access.
- **Separation of privilege**: where feasible, require two keys rather than one.
- **Economy of mechanism**: keep protection mechanisms small and simple so their mistakes can be found.

**How real systems map to it.** On Linux the kernel is the monitor, the user/kernel boundary from lesson 1 makes it tamper proof, and system calls are the only way in. On Windows the kernel's access check (a process's access token compared against an object's access list, covered in the optional windows-for-security course) plays the same role.

Linux falls short on the third condition: the kernel is millions of lines, far too big to verify. That is why defenders stack smaller checkers in front of it: seccomp filters (lesson 9), a small hypervisor (lesson 13). The authors of Firecracker, Amazon's minimal virtual machine monitor (lesson 13), give the same reason for writing it instead of reusing QEMU, a widely used open source machine emulator, which they put at more than 1.4 million lines.

Complete mediation is also bent on purpose. Linux checks file permissions when a file is opened; later reads through the open file descriptor are not checked again. Changing a file's mode does not revoke descriptors that are already open.

> **warn:** "We check permissions in the web UI" is not complete mediation. If the API behind the UI, a batch job or a debug endpoint reaches the same data without the check, the monitor is bypassed. Ask of every design: is there any path to the object that skips the checker?

**Quiz:** To save time, a file server remembers "alice may read report.pdf" for an hour after the first check. Alice is removed from the project after five minutes. Which principle does the cache weaken?
A. Separation of privilege
B. Open design
C. Complete mediation
D. Economy of mechanism

*Answer:* C. Complete mediation. Complete mediation says every access is checked against the current policy, and Saltzer and Schroeder warn specifically about remembered results. For 55 minutes alice keeps access they no longer have.

**Quiz:** A driver bug lets any process overwrite kernel memory, including the code that checks permissions. Which reference monitor condition fails first?
A. Tamper proof
B. Fail-safe defaults
C. Least privilege
D. Small enough to verify

*Answer:* A. Tamper proof. The monitor itself can be altered by a subject. Once that is possible, nothing it decides can be trusted, which is why kernel memory bugs are so severe.

## Lesson 3: Discretionary vs mandatory access control, and the LSM hooks

Ana owns `notes.txt` and runs `chmod 644 notes.txt`. Now every user on the machine can read it, and nobody asked the administrator. That is **discretionary access control** (DAC): the owner of an object decides who may access it.

Saltzer and Schroeder explain the name (a term they credit to Roger Schell): the pattern is "discretionary" because each user may, at their own discretion, decide who can use what they create. Linux permission bits and ACLs are DAC; the capability `CAP_DAC_OVERRIDE` is literally "bypass DAC" (`capabilities(7)`). Windows DACLs are DAC too: the D stands for discretionary.

**Mandatory access control** (MAC) is a system-wide policy that subjects cannot change or bypass, whoever owns the file. The idea came from military classification: Saltzer and Schroeder describe managers who need compartments that no employee can undo by editing an access list, and nested levels such as top secret, secret and confidential. The Bell-LaPadula model, a formal model named after its authors David Bell and Leonard LaPadula (cited by Saltzer and Schroeder), formalised that as "no read up, no write down".

One MAC system appears in windows-for-security (an optional course): Windows **integrity levels** are a mandatory check that runs before the DACL and forbids writing up, even when the DACL would allow it.

Why bother on a server? Suppose an attacker takes over a web server running as `www-data`. Under DAC alone the process can read every world-readable file on the machine (other users' notes, configuration, source code) and write anything `www-data` owns. A MAC policy can say instead: *the web server may read web content and write its logs, and nothing else*, no matter what the permission bits say.

Linux adds MAC through the **Linux Security Module** (LSM) framework: hooks at the points in the kernel where access decisions are made, which security extensions fill in. The kernel docs note that "module" is a misnomer: they are chosen when the kernel is built (`CONFIG_LSM`) or at boot (`lsm=`), not loaded later. The main users are SELinux and AppArmor (the next two lessons), plus two smaller MAC modules, Smack (Simplified Mandatory Access Control Kernel) and TOMOYO. The DAC check runs first; if it passes, the LSM is asked.

**Animation: One open() through DAC, then the LSM hook (simplified)**
1. Ana's editor opens Ana's own file for reading. The kernel runs the checks in order.
2. DAC: Ana is the owner and the owner triplet grants read.
3. The LSM policy also allows it, so open() returns a file descriptor.
4. Now a hijacked web server tries the same file. The others triplet is r--, so DAC says yes.
5. The LSM hook asks the MAC policy, which does not let the web server read home directories. Denied and logged, whatever the mode bits say.
6. Root passes DAC through CAP_DAC_OVERRIDE. The MAC check on line 8 still runs: a confined root process is still confined.

> **tip:** The function names in the figure are invented to keep it short; the order (DAC first, then the security module) follows the SELinux Notebook's description of how a system call is processed. MAC can only take permissions away: an LSM cannot grant an access that DAC refused.

> **warn:** MAC limits damage; it does not remove bugs. The SELinux Notebook is blunt: SELinux "will not stop memory leaks or buffer over-runs" and "will not stop kernel vulnerabilities", though it may contain their effects. A policy also cannot stop anything it allows.

**Quiz:** Ana runs `chmod 777 /home/ana/notes.txt`. The SELinux policy does not allow the web server's domain to read files in home directories. Can a compromised web server read the file?
A. Yes, because DAC is checked last and wins
B. No, because the MAC check runs after DAC and refuses
C. No, because chmod 777 removes read permission
D. Yes, because 777 lets everyone read

*Answer:* B. No, because the MAC check runs after DAC and refuses. Both checks must say yes. DAC passes (others have r), then the LSM hook asks the mandatory policy, which the file's owner cannot override, and it refuses.

**Quiz:** Which of these is mandatory, not discretionary?
A. A Windows integrity level that stops a medium-integrity process writing a high-integrity object
B. A POSIX ACL entry that grants bob read access
C. A Linux file's permission bits set by its owner
D. A Windows DACL edited by the folder's owner

*Answer:* A. A Windows integrity level that stops a medium-integrity process writing a high-integrity object. Integrity levels are set by the system and checked before the DACL; the object's owner cannot use them to grant write-up. The other three are all set at the owner's discretion.

## Lesson 4: SELinux: labels, types and the policy that decides

**SELinux** (Security-Enhanced Linux) is the main MAC system on Red Hat, Fedora and their relatives. It grew out of FLASK (Flux Advanced Security Kernel), built by the Flux team at the University of Utah with the US Department of Defense, was developed further by the NSA (US National Security Agency) and released as open source.

The core idea is simple: **everything gets a label**, and a central policy says which labels may do what to which other labels. Everything not allowed is denied.

A label is a **security context** with the form `user:role:type[:range]`, for example `system_u:object_r:httpd_sys_content_t:s0`. For everyday work only the third field matters: the **type**. By convention types end in `_t`.

Processes have types too; a process's type is called its **domain**. The web server runs in the domain `httpd_t`. This style of policy is **type enforcement** (TE): rules are written between a source type, a target type and a class of object, such as `file`, `dir` or `tcp_socket`.

Files get their types from file-context rules in the policy. The reference policy maps `/var/www(/.*)?` to `httpd_sys_content_t` and the nginx configuration under `/etc/nginx` to `httpd_config_t`.

```
# file context (reference policy, apache.fc): what label files here get
/var/www(/.*)?      gen_context(system_u:object_r:httpd_sys_content_t,s0)

# a type enforcement rule in the shape the SELinux Notebook shows:
#     allow  source_t  target_t : class  { permissions };
allow httpd_t httpd_sys_content_t:file { getattr open read };

# a policy switch (a "boolean"), off by default (reference policy, apache.te)
gen_tunable(httpd_can_network_connect, false)
```
*Simplified: the real reference policy writes the allow rule through macros. The boolean decides whether httpd_t may make outgoing TCP connections; an admin turns it on with setsebool -P httpd_can_network_connect on (Linux only).*

**Animation: Type enforcement: the domain decides, not the user**
1. The web server process runs in the domain httpd_t. Each file carries a type in its label.
2. Reading /var/www/html/index.html: an allow rule exists from httpd_t to httpd_sys_content_t for file read. Allowed.
3. Reading /home/ana/notes.txt (type user_home_t): no rule allows it. Denied with EACCES and an AVC record in the audit log, even if the mode is 777.
4. Even if the attacker gets root inside the web server, the process is still in httpd_t, so /etc/shadow (shadow_t) stays out of reach.
5. Outgoing connections depend on the boolean httpd_can_network_connect. Off by default, so a webshell (a script an attacker plants on a web server to run commands) cannot simply call home.

**Defender view: reading a denial.** SELinux writes refusals to the audit log (`/var/log/audit/audit.log` on most systems) as `type=AVC` records. AVC means access vector cache, the kernel's cache of policy decisions. The example below is from the SELinux Notebook. Read it as: the process `ls` in context `scontext` was denied `getattr` on a `file` whose context is `tcontext`.

A record with `permissive=1` (added in Linux 3.16) means the access was logged but allowed, because the system or that domain is in **permissive** mode. **Enforcing** mode blocks; permissive only watches. `getenforce` prints the current mode.

```
type=AVC msg=audit(1243332701.744:101): avc: denied { getattr }
    for pid=2714 comm="ls" path="/usr/lib/locale/locale-archive" dev=dm-0
    ino=353593 scontext=system_u:object_r:unlabeled_t:s0
    tcontext=system_u:object_r:locale_t:s0 tclass=file

# Linux only: find recent denials, show labels, fix a label
ausearch -m AVC -ts recent
ls -Z /var/www/html/index.html
restorecon -v /var/www/html/index.html
```
*The AVC record is quoted from the SELinux Notebook. restorecon (restore context) resets a file's label from the file-context rules, which fixes the most common cause of denials: a file copied or moved in with the wrong label.*

> **warn:** Two habits defeat SELinux: switching it to permissive "to make the app work", and feeding every denial to `audit2allow`, a tool that writes allow rules from log lines. The SELinux Notebook warns that new rules "may start opening holes". First ask whether the label is wrong (restorecon) or a boolean exists for the need.

**Case: runc CVE-2019-5736 and the label that mattered.** This container escape (lesson 16) was announced by Aleksa Sarai, a maintainer of runc, the low-level program that starts containers for Docker and others (containers are explained in lesson 10). The advisory says it was not blocked by the default SELinux policy for Fedora's `moby-engine` package, because container processes there ran as `container_runtime_t`. Fedora's `docker` package and Podman (another container engine) were protected, because they ran container processes as `container_t`. Same kernel, same policy language: the domain a process lands in decides what MAC can do for you.

**Quiz:** After a migration the site returns 403 and the audit log shows `avc: denied { read } ... scontext=...httpd_t... tcontext=...user_home_t... tclass=file` for files in /var/www/html. What is the best first fix?
A. Run audit2allow on the log and load every rule it prints
B. Relabel the files with restorecon so they get httpd_sys_content_t
C. chmod 777 the web root
D. setenforce 0, permanently

*Answer:* B. Relabel the files with restorecon so they get httpd_sys_content_t. The files kept the label of where they were created (a home directory). The policy is right; the labels are wrong. restorecon applies the file-context rule for /var/www, and httpd_t can read them again without widening the policy.

**Quiz:** What does a type=AVC record with permissive=1 tell you?
A. SELinux is disabled
B. The access was blocked and the process was killed
C. The policy has an explicit allow rule for it
D. The access would have been denied by policy but was allowed because SELinux is not enforcing for that domain

*Answer:* D. The access would have been denied by policy but was allowed because SELinux is not enforcing for that domain. In permissive mode SELinux logs what it would deny but lets it happen. It is useful while writing policy and provides no protection.

## Lesson 5: AppArmor: path-based profiles that confine one program

**AppArmor** (Application Armor) is the MAC system in Ubuntu's list of security features, and the one Docker, a popular tool for running containers (lesson 10), uses to confine containers by default. Its manual page states its model in one line: it binds access control attributes to **programs** rather than to users. Each confined program has a **profile**, a list of what that program may do; programs without a profile run unconfined, with ordinary DAC only.

The big difference from SELinux: AppArmor rules name **file paths**, not labels. SELinux asks "what type is this file?"; AppArmor asks "what path did the program use?". Paths make profiles easy to read and write, which is a large part of AppArmor's appeal.

```
# /etc/apparmor.d/bin.ping  (from the AppArmor project's profiles, trimmed)
abi <abi/5.0>,
include <tunables/global>

profile ping /{usr/,}bin/{,iputils-}ping {
  include <abstractions/base>
  include <abstractions/nameservice>

  capability net_raw,
  capability setuid,
  network inet raw,
  network inet6 raw,

  @{exec_path} mixr,
  /etc/modules.conf r,
  @{PROC}/sys/net/ipv6/conf/all/disable_ipv6 r,
}
```
*A real profile. ping may use two capabilities (lesson 6), open raw IPv4 and IPv6 sockets, map and read its own binary, and read two files. File modes: r read, w write, m map as executable, ix run a program inside the same profile.*

How it is applied (`apparmor(7)`):

- Profiles live in `/etc/apparmor.d/`, named after the program path with `/` turned into `.` (so `/usr/sbin/nscd` becomes `usr.sbin.nscd`), and are loaded into the kernel by `apparmor_parser`.
- A profile attaches when the program is started with `execve`. A process already running unconfined cannot be confined later; restart it.
- Even root is restricted: `apparmor(7)` lists privileged calls a confined process cannot make, such as `init_module`, `ptrace` and `reboot`.

Each profile runs in a **mode** (`apparmor.d(5)`): **enforce** (deny and log `DENIED`), **complain** (allow but log `ALLOWED`, for learning a program's behaviour), or **kill** (deny and also kill the task).

**Animation: Four requests checked against the ping profile**
1. ping opens a raw IPv4 socket to send ICMP echo. The network rule matches.
2. The kernel also needs the net_raw capability for a raw socket. The profile lists it, so the capability check passes this layer too.
3. Reading a file named in the profile with r is allowed.
4. A bug in ping is exploited and tries to write /etc/passwd. No rule grants it: in enforce mode the kernel returns EACCES and logs DENIED (log line simplified).
5. Same request in complain mode: allowed and logged as ALLOWED. Complain mode gives no protection, only a record.

**Defender view.** `aa-status` lists what is loaded and in which mode; the manual page shows this sample. Denials go to the kernel log or the audit log. Docker's documentation shows a real one, raised by the `docker-default` profile that Docker applies to every container unless told otherwise:

```
sudo aa-status            # Linux only; sample output from aa-status(8)
apparmor module is loaded.
110 profiles are loaded.
102 profiles are in enforce mode.
8 profiles are in complain mode.
Out of 129 processes running:
13 processes have profiles defined.
8 processes have profiles in enforce mode.
5 processes have profiles in complain mode.

[ 3256.689120] type=1400 audit(1405454041.341:73): apparmor="DENIED"
  operation="ptrace" profile="docker-default" pid=17651 comm="docker"
  requested_mask="receive" denied_mask="receive"
```
*The DENIED line is quoted from Docker's AppArmor documentation. Watch for profiles stuck in complain mode on production hosts, and for spikes of DENIED lines from one profile: either an update changed the program's behaviour or something is probing.*

> **warn:** AppArmor's manual warns that complain mode "does not provide any security, only auditing" and should not be used in a hostile environment, because an attacker's behaviour would be logged and could be added to the profile as if it were normal. Also remember the runc advisory: CVE-2019-5736 was not blocked by the default AppArmor policy. A profile protects only what it was written to cover.

**Quiz:** You load a new AppArmor profile for /usr/sbin/mydaemon while mydaemon has been running unconfined for a week. Is the running process now confined?
A. No: profiles attach at execve, so the running unconfined process stays unconfined until it is restarted
B. Only after the next reboot of the machine
C. Only if the profile is in complain mode
D. Yes, immediately

*Answer:* A. No: profiles attach at execve, so the running unconfined process stays unconfined until it is restarted. apparmor(7): a process that is already running unconfined cannot be confined. (Replacing a profile does update processes already running under that profile.) Restart the daemon after loading its first profile.

**Quiz:** What is the key design difference between AppArmor and SELinux?
A. AppArmor confines users, SELinux confines programs
B. AppArmor only works on Windows
C. AppArmor rules name paths a program uses; SELinux rules name types stored in labels on subjects and objects
D. SELinux is discretionary and AppArmor is mandatory

*Answer:* C. AppArmor rules name paths a program uses; SELinux rules name types stored in labels on subjects and objects. Both are mandatory and both confine programs. AppArmor writes rules in terms of paths, which makes profiles readable; SELinux writes them in terms of types, so a file's label travels with it.

## Lesson 6: Linux capabilities: splitting root into pieces

A web server needs root for exactly one thing: listening on port 80, because ports below 1024 are privileged. Should a bug in its HTTP parser then be able to load kernel modules and read `/etc/shadow`? Traditional UNIX says yes: a process with effective UID 0 **bypasses all kernel permission checks** (`capabilities(7)`).

Since Linux 2.2 the kernel splits root's power into **capabilities**, distinct units that can be enabled one by one. "Capability" here means a named slice of privilege. (Lesson 15 meets an older, different meaning of the word.)

A few you will see constantly, from `capabilities(7)`:

- `CAP_NET_BIND_SERVICE`: bind to ports below 1024.
- `CAP_NET_RAW`: use raw and packet sockets (ping, packet capture).
- `CAP_DAC_OVERRIDE`: bypass file read, write and execute permission checks. DAC abbreviates discretionary access control, so this is "ignore the permission bits".
- `CAP_CHOWN`: change any file's owner. `CAP_SETUID`: change process UIDs arbitrarily.
- `CAP_SYS_PTRACE`: trace and read the memory of any process.
- `CAP_SYS_MODULE`: load and unload kernel modules, which means running code in ring 0.
- `CAP_SYS_ADMIN`: mount filesystems, set the hostname, create namespaces, many device and filesystem operations, and more.

The man page tells kernel developers not to add to `CAP_SYS_ADMIN` and says it "can plausibly be called 'the new root'". Granting it to a container is close to granting root.

Each thread carries five capability sets:

- **Effective**: what the kernel checks right now.
- **Permitted**: the most the thread may raise into effective. Drop one from permitted and it is gone (unless a later execve grants it again).
- **Inheritable** and **ambient**: what may carry across `execve` to a new program.
- **Bounding**: a ceiling on what any `execve` can ever grant.

Programs can carry **file capabilities** too, stored in the extended attribute `security.capability` and set with `setcap`, so a binary can get one capability instead of being setuid root.

$$
P'(\text{perm}) = \big(P(\text{inh}) \,\&\, F(\text{inh})\big) \,|\, \big(F(\text{perm}) \,\&\, P(\text{bnd})\big) \,|\, P'(\text{amb})
$$
*How execve computes the new permitted set (capabilities(7)). P is the thread before, F the file, & is set intersection and | is union. If the file's effective bit is set, the new effective set equals the new permitted set.*

**Worked example.** Ana (no capabilities, full bounding set) runs `/usr/local/bin/webd`, which carries `cap_net_bind_service=ep` (in the permitted set, effective bit on). Inheritable and ambient are empty, so the first and last terms are empty. The middle term is {NET_BIND_SERVICE} intersected with the bounding set, which is {NET_BIND_SERVICE}. The effective bit copies it into effective. Result: webd can bind port 80 and can do nothing else root could.

```
# Linux only. An ordinary shell: no capabilities, full bounding set
grep Cap /proc/self/status
CapInh: 0000000000000000
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 000001ffffffffff
CapAmb: 0000000000000000

# give one binary one capability instead of making it setuid root
sudo setcap cap_net_bind_service=ep /usr/local/bin/webd
getcap /usr/local/bin/webd
/usr/local/bin/webd cap_net_bind_service=ep

# decode the CapEff of a root process in a default Docker container (output wrapped)
capsh --decode=00000000a80425fb
0x00000000a80425fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,
  cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,
  cap_net_raw,cap_sys_chroot,cap_mknod,cap_audit_write,cap_setfcap
```
*Masks computed from linux/capability.h (41 capabilities, CAP_LAST_CAP 40; older kernels show fewer) and Docker's documented default list of 14. Formats follow capsh(1) and cap_to_text(3). setcap and getcap set and show file capabilities; capsh --decode turns a hex mask into names.*

**Animation: Capability bits 0 to 23: root, a Docker container, one service**
1. A root process on the host: every bit set. Each column is one capability; bit 21 is CAP_SYS_ADMIN, bit 16 CAP_SYS_MODULE.
2. Root inside a default Docker container: 14 capabilities (11 fall in this range). Mount, module loading and tracing are gone.
3. webd started from a file with cap_net_bind_service=ep: exactly one bit, number 10.
4. Someone adds --cap-add SYS_ADMIN to the container to make one mount work. Bit 21 lights up and with it a long list of powers.

> **warn:** `docker run --privileged` gives the container all capabilities and access to all host devices (Docker documentation). Treat it as running the workload as root on the host. The same goes for adding `CAP_SYS_ADMIN` or `CAP_SYS_MODULE` "just for one feature".

**Quiz:** A container needs to bind port 443 as a non-root user. Which change is the least privilege fix?
A. Run it with --privileged
B. Add CAP_SYS_ADMIN
C. Run the process as root inside the container
D. Give the binary (or the process) only CAP_NET_BIND_SERVICE

*Answer:* D. Give the binary (or the process) only CAP_NET_BIND_SERVICE. Binding below 1024 is exactly what CAP_NET_BIND_SERVICE allows. The other options grant far more than the task needs. (Docker 20.10 and later also sets net.ipv4.ip_unprivileged_port_start to 0 inside a container's own network namespace, so no capability is needed there at all.)

**Quiz:** Ana's shell has empty permitted, inheritable and ambient sets. Ana runs a binary whose file capabilities are cap_net_raw=p (permitted only, effective bit off). Which capabilities are in the new effective set right after execve?
A. All capabilities, because it is a privileged file
B. CAP_NET_RAW and CAP_SETUID
C. None: the file effective bit is off, so the new permitted capability is not raised automatically
D. CAP_NET_RAW

*Answer:* C. None: the file effective bit is off, so the new permitted capability is not raised automatically. P'(permitted) is {NET_RAW}, but P'(effective) equals P'(permitted) only when the file effective bit is set; otherwise it equals P'(ambient), which is empty. A capability-aware program can raise NET_RAW itself later with capset.

## Lesson 7: Dropping privileges correctly, and sudo's Baron Samedit

Many daemons need root for a moment at startup: to bind port 22, read a private key or open a log file. After that, the safe move is to become an unprivileged user for good, so that a later bug runs with little power. This is **dropping privileges**, and it is easy to do half-way.

You know real and effective user IDs from linux-for-security. There is a third: the **saved set-user-ID**, a stored copy of the effective UID that lets a process switch its effective UID back later (`credentials(7)`). If a daemon changes only its effective UID, root is still sitting in the saved slot, and injected code can simply switch back.

```
/* VULNERABLE: looks like a drop, is not one */
seteuid(pw->pw_uid);     /* only the effective UID changes; saved UID is still 0 */
setgid(pw->pw_gid);      /* now fails with EPERM (no longer privileged), unchecked */
/* supplementary groups are never cleared: root's groups stay attached */

/* FIXED (Linux): groups first, then GIDs, then UIDs, check everything */
static void drop_to(uid_t uid, gid_t gid)
{
    if (setgroups(0, NULL) != 0)       die("setgroups");    /* 1. extra groups  */
    if (setresgid(gid, gid, gid) != 0) die("setresgid");    /* 2. real/eff/saved GID */
    if (setresuid(uid, uid, uid) != 0) die("setresuid");    /* 3. real/eff/saved UID */
    if (setuid(0) != -1)               die("regained root");/* 4. prove it is gone   */
    if (prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) != 0) die("no_new_privs");
}
```
*The fixed version compiles cleanly on macOS, given stub declarations for the Linux-only calls setresuid, setresgid and prctl. Order matters because changing GIDs and groups needs privilege that the UID change removes.*

Why the fixed version works:

- **Groups, then GID, then UID.** `setgroups` and `setresgid` need privilege (`CAP_SETGID`). Once the UIDs are no longer 0, that privilege is gone, so they must come first. rule POS36-C of the SEI CERT C Coding Standard (from Carnegie Mellon University's Software Engineering Institute) (Observe correct revocation order) says the same.
- **All three IDs.** `setresuid` sets real, effective and saved at once. When all three leave 0, the kernel clears the permitted and effective capability sets too (`capabilities(7)`).
- **Check every return value.** The `setresuid(2)` page calls omitting the check "a grave security error"; CERT POS37-C requires verifying the drop.
- **no_new_privs.** After `PR_SET_NO_NEW_PRIVS`, `execve` will never grant privileges again: setuid bits and file capabilities stop working for this process and its children. The flag cannot be unset.

**Animation: Watching the IDs during a correct drop**
1. The daemon starts as root, binds its port and opens its files.
2. Supplementary groups are cleared while the process still has the privilege to do it.
3. All three group IDs become the service group 999.
4. All three user IDs leave 0, so the kernel also empties the permitted and effective capability sets.
5. The self-test asks for root back. It must fail; if it ever succeeds, the program stops instead of running half-dropped.
6. No setuid program or file capability can raise this process or its children again.

**Case: Baron Samedit (CVE-2021-3156).** `sudo` is the opposite of a dropped process: a setuid-root program that must read untrusted input (the caller's arguments) while running as root. On 26 January 2021 the Qualys research team disclosed a heap buffer overflow in it. Any local user could exploit it, with or without a sudoers entry and without knowing a password. The bug was introduced in July 2011 and affected sudo 1.8.2 to 1.8.31p2 and 1.9.0 to 1.9.5p1 in their default configuration (the sudo project lists 1.7.7 to 1.7.10p9 as affected too).

The mechanism: in shell mode (`-s` or `-i`) the sudo front end escapes special characters with backslashes, and the policy plugin removes those escapes again, copying arguments into a heap buffer sized from their lengths. If an argument ends in a single backslash, the copy loop steps over the string's terminating zero byte and keeps copying whatever follows. Normally impossible, because the front end had escaped every backslash; but run as `sudoedit -s`, the shell flag was set while the escaping step was skipped.

**Animation: Baron Samedit: an unescape loop runs past the end (simplified)**
1. One argument ends in a lone backslash: A, B, backslash, then the zero byte that ends the string. Other data follows in memory. The buffer was sized for 4 bytes.
2. A and B are copied one by one.
3. At the backslash, the next byte is not a space, so the loop skips ahead one byte to the terminator and copies it, then advances again: from now points past the end of the string.
4. The loop only stops at a zero byte, so it copies X, Y and Z, which were never counted in the buffer size. Bytes land past the end of the heap buffer: an overflow inside a root process.
5. The fix: never skip onto the terminator, check the remaining space before every write, and unescape only when a command really runs through a shell.

```
/* vulnerable (sudoers.c set_cmnd, as quoted by Qualys) */
if (ISSET(sudo_mode, MODE_SHELL|MODE_LOGIN_SHELL)) {
    for (to = user_args, av = NewArgv + 1; (from = *av); av++) {
        while (*from) {
            if (from[0] == '\\' && !isspace((unsigned char)from[1]))
                from++;                   /* may step onto the final '\0' */
            *to++ = *from++;              /* ... and then past it */
        }
        *to++ = ' ';
    }
}

/* fixed (sudo commit 1f863857, released in 1.9.5p2 and 1.8.32) */
if (ISSET(sudo_mode, MODE_SHELL|MODE_LOGIN_SHELL) &&
        ISSET(sudo_mode, MODE_RUN)) {     /* only when a command really runs */
    for (to = user_args, av = NewArgv + 1; (from = *av); av++) {
        while (*from) {
            if (from[0] == '\\' && from[1] != '\0' &&
                    !isspace((unsigned char)from[1]))
                from++;                   /* never skip the terminator */
            if (size - (to - user_args) < 1)
                return NOT_FOUND_ERROR;   /* bounds check before every write */
            *to++ = *from++;
        }
        ...
```
*Trimmed from the Qualys advisory and the fix commit by Todd C. Miller, the sudo maintainer (logging calls shortened). Three independent fixes: the shell-mode condition now matches the escaping condition, the loop cannot step onto the terminator, and every write is bounds-checked.*

**Defender view.** Patch to sudo 1.9.5p2 or 1.8.32 or a vendor build; the sudo project said there was no workaround. Its advisory gives a safe check: on a vulnerable sudo, `sudoedit -s /` prompts for a password or prints `sudoedit: /: not a regular file`; a patched one prints a usage message. The bigger lesson: sudo parsed hostile input as root, before any policy decision. The next lesson shows the design that avoids that. Ubuntu 25.10 also made sudo-rs, a rewrite of sudo in the memory-safe language Rust, its default sudo.

**Quiz:** A daemon calls `seteuid(1000)` after startup and nothing else. An attacker gets code execution in it. What can the attacker do?
A. Nothing more than uid 1000 could
B. Load kernel modules, but not read files
C. Only read files owned by 1000
D. Call seteuid(0) and become root again, because the saved set-user-ID is still 0

*Answer:* D. Call seteuid(0) and become root again, because the saved set-user-ID is still 0. seteuid changes only the effective UID. The saved set-user-ID still holds 0, and an unprivileged process may set its effective UID to its saved one. A real drop changes all three IDs (setresuid) and then checks that setuid(0) fails.

**Quiz:** Why must setresgid come before setresuid when dropping from root?
A. It does not matter
B. setresuid resets the groups automatically
C. Group IDs are checked first by the kernel
D. After the UIDs leave 0 the process loses the capability needed to change GIDs, so a later setresgid would fail and leave root's group in place

*Answer:* D. After the UIDs leave 0 the process loses the capability needed to change GIDs, so a later setresgid would fail and leave root's group in place. Changing GIDs and supplementary groups needs CAP_SETGID. Dropping the UIDs first clears the capabilities, so the group change fails, and if the return value is not checked the process keeps group 0.

## Lesson 8: Privilege separation: OpenSSH's design case

Dropping privileges works when root is needed only at startup. The SSH server needs root throughout a login: to check passwords against `/etc/shadow`, sign with the host's private key and finally become the logged-in user. Yet its most dangerous code, the parser for bytes arriving from anyone on the internet, needs no privilege at all.

**Privilege separation** splits one program into a small privileged part and a larger unprivileged part that talk through a narrow interface. Saltzer and Schroeder's least privilege, applied inside a single program.

OpenSSH's version was built by Niels Provos (then at CITI, the Center for Information Technology Integration at the University of Michigan) with Markus Friedl (GeNUA) and Peter Honeyman (CITI), entered OpenBSD's source tree on 18 March 2002, and was described in their USENIX Security 2003 paper *Preventing Privilege Escalation*. Their summary:

- an unprivileged child process is the **only** process that handles network data; it changes to an unused UID and GID and `chroot`s (changes its root directory, lesson 11) to an empty directory (`/var/empty` in OpenSSH);
- the privileged parent is small enough to model as a finite-state machine;
- the child must ask the parent to decide whether authentication succeeded. If the child is corrupted and believes the user is logged in, access is still not granted unless the parent agrees.

Before this, they note, any memory corruption in sshd before authentication could mean immediate remote root.

**Animation: OpenSSH today: listener, privileged monitor, unprivileged child**
1. A client connects. The listener runs as root but only accepts connections and enforces limits; it does not parse SSH protocol data.
2. For each connection the listener starts sshd-session, the privileged monitor for this connection. It also never parses network bytes itself.
3. The monitor starts sshd-auth, which chroots to /var/empty and switches to the dedicated sshd user before reading a single network byte.
4. All SSH protocol parsing happens in sshd-auth. When it needs privilege (does this user exist, is this password right, sign with the host key) it sends a request to the monitor.
5. If a parser bug is exploited, the attacker holds an unprivileged process in an empty, read-only chroot. It cannot read keys or shadow, and the monitor only answers requests that fit its state machine.
6. After a successful login the monitor forks a child that drops to the user (uid 1000) and runs the session. The monitor stays as root for jobs such as allocating terminals.

```
# pre-authentication, from OpenSSH's README.privsep
  PID    PPID   UID CMD
 1436       1     0 sshd: /usr/sbin/sshd -D [listener] 1 of 10-100 startups
47077    1436     0 sshd-session: djm [priv]
47078   47077   107 sshd-auth: djm [net]

# post-authentication
47077    1436     0 sshd-session: djm [priv]
47091   47077  1000 sshd-session: djm@pts/1
47092   47091  1000 -bash

# preparing the privsep account (README.privsep): no shell, owns nothing
mkdir /var/empty && chown root:sys /var/empty && chmod 755 /var/empty
groupadd sshd
useradd -g sshd -c 'sshd privsep' -d /var/empty -s /bin/false sshd
```
*Process lists quoted from README.privsep. The [net] process runs as UID 107, the dedicated sshd user. The split into sshd and sshd-session arrived in OpenSSH 9.8 (which also removed the last code path for disabling privilege separation, mandatory since 7.5); sshd-auth was split out in 10.0.*

README.privsep lists the goals: reduce the privileged attack surface by handling untrusted data in unprivileged code, make it easy to wrap the exposed component in an OS sandbox (seccomp on Linux, lesson 9), share little between the halves, and contain attacks to the unprivileged process. The privsep user "must not be shared with any other system service, should own no files" and have a shell that refuses logins, and the chroot directory must be empty and not writable by that user. Otherwise a compromised child would have something to read or write.

The same broker pattern reappears in Chrome (lesson 12), and in Firecracker's jailer (lesson 13).

> **warn:** Privilege separation protects only the code that was moved into the unprivileged half. regreSSHion (CVE-2024-6387, covered in linux-for-security) was a signal-handler race in sshd's privileged code which, in Qualys's words, "is not sandboxed and runs with full privileges". That is why OpenSSH keeps shrinking the privileged parts: the 9.8 and 10.0 splits move more code out of them.

**Quiz:** An attacker exploits a parser bug in sshd-auth before authentication. Which outcome does privilege separation aim for?
A. Read access to /etc/shadow but no write access
B. A crash of every SSH session on the host
C. Control of an unprivileged process in an empty chroot that can only send the monitor the requests its state machine accepts
D. Root shell on the server

*Answer:* C. Control of an unprivileged process in an empty chroot that can only send the monitor the requests its state machine accepts. The network-facing child runs as a dedicated unprivileged user inside /var/empty. Anything privileged must go through the monitor, which refuses out-of-order or unexpected requests and decides authentication itself.

**Quiz:** Why does README.privsep insist that /var/empty is empty and not writable by the sshd user?
A. Because chroot only works on empty directories
B. So that a compromised child finds nothing to read and cannot plant files that a privileged process might later trust
C. So that log files go elsewhere
D. To save disk space

*Answer:* B. So that a compromised child finds nothing to read and cannot plant files that a privileged process might later trust. The chroot is the child's whole view of the filesystem. Empty means nothing to steal; not writable means nothing to tamper with or leave for others.

## Lesson 9: seccomp: filtering system calls at the door

Lesson 1 said the system call is the only door into the kernel. Linux has hundreds of them; Docker's documentation counts "300+". How many does a program really need? The Firecracker paper puts a trivial Linux program at 15 distinct syscalls and a typical Ubuntu installation at 224 (plus 52 `ioctl` calls; `ioctl`, input/output control, is the catch-all call for device-specific requests). Every syscall a process can make is kernel code it can reach, and kernel bugs are the worst kind.

**seccomp** (secure computing) lets a process tell the kernel which doors it will never use again.

It has two modes:

- **Strict mode** (Linux 2.6.12; the prctl interface since 2.6.23): after entering it, the thread may call only `read`, `write`, `_exit` and `sigreturn`; anything else kills it. Built for number-crunching on untrusted data that arrives through an already-open pipe.
- **Filter mode** (Linux 3.5), often called **seccomp-bpf**: the process installs a small program in **BPF** (Berkeley Packet Filter, a tiny instruction set first used to filter network packets in the kernel). The kernel runs it on every syscall the process makes.

The filter sees a `struct seccomp_data`: the syscall number `nr`, the architecture `arch`, the instruction pointer and the six raw arguments. It returns an action. In precedence order: `KILL_PROCESS`, `KILL_THREAD`, `TRAP` (send SIGSYS), `ERRNO` (fail with a chosen error), `USER_NOTIF`, `TRACE`, `LOG`, `ALLOW`.

**Animation: A seccomp-bpf filter (from seccomp(2)) deciding three calls**
1. Instruction [0] loads the architecture. [1] compares it with x86-64: it matches, so execution continues.
2. [2] loads the syscall number. [3] checks that no x32 bit is set (59 is far below the limit).
3. [4] matches the blocked number, so [5] returns ERRNO with 99. execve never runs; the program sees error 99. Output quoted from the man page.
4. Another call: [4] does not match, jumps to [6], ALLOW. The kernel runs write normally.
5. A call made with the 32-bit calling convention has different numbers. The arch check jumps straight to [7] and kills the process, so nobody slips past by switching ABI.

That filter is a **deny-list**: it blocks one call and allows the rest. `seccomp(2)` strongly recommends the opposite, an **allow-list**, because a deny-list must be updated every time a dangerous syscall is added, and the same effect can often be reached another way (block `open` and the attacker uses `openat`). Two more rules from the man page and kernel docs:

- Always check `arch`, and on x86-64 handle the x32 numbering bit (x32 is a second ABI, or application binary interface, that runs 64-bit code with 32-bit pointers and marks its syscall numbers with bit 30), or a deny-list can be bypassed.
- A process must first set **no_new_privs** (lesson 7) or hold `CAP_SYS_ADMIN`. This stops an unprivileged user from installing a filter and then running a setuid program that misbehaves under it. Filters are inherited by children and can only be added, never removed.

```
/* allow-list with libseccomp (Linux only): kill on anything not listed */
#include <seccomp.h>
#include <sys/prctl.h>

int lock_down(void)
{
    if (prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) != 0) return -1;
    scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_KILL_PROCESS);
    if (ctx == NULL) return -1;
    int rc = 0;
    rc |= seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
    rc |= seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 1,
                           SCMP_A0(SCMP_CMP_EQ, 1));      /* stdout only */
    rc |= seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
    if (rc == 0) rc = seccomp_load(ctx);                   /* now enforced */
    seccomp_release(ctx);
    return rc;
}
```
*libseccomp builds the BPF program, arch check included, from readable rules (seccomp_init(3), seccomp_rule_add(3)). Afterwards only read, write to fd 1 and exit work; anything else kills the process, even hidden libc calls (malloc may call brk), so set up first.*

**Containers use this by default.** Docker's default profile is an allow-list: `defaultAction` is `SCMP_ACT_ERRNO`, and a long list of names is set to `SCMP_ACT_ALLOW`. Docker says it disables "around 44 system calls out of 300+", including `mount`, `kexec_load`, the module-loading calls, `keyctl` and `add_key` (the kernel keyring is not namespaced), `unshare` and namespace-creating `clone` flags, and the `io_uring` calls (a fast asynchronous I/O interface), blocked after a run of kernel exploits through them. `/proc/<pid>/status` shows `Seccomp: 2` for a process in filter mode.

**Limits.** The kernel documentation states plainly: "System call filtering isn't a sandbox." A filter cannot follow pointers, so it cannot see the path string passed to `openat`; deciding *which files* is the job of an LSM or of Landlock (unprivileged self-sandboxing for file access). A filter also does nothing about bugs in the syscalls it allows.

**Defender view.** Since Linux 4.14 each kill by a filter goes to the audit log (`type=SECCOMP`, with the syscall number); a burst from one service deserves an alert.

```
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "syscalls": [
    { "names": ["accept", "accept4", "access", "adjtimex", "alarm", "bind", "brk", "..."],
      "action": "SCMP_ACT_ALLOW" },
    { "names": ["socket"], "action": "SCMP_ACT_ALLOW",
      "args": [ { "index": 0, "value": 3, "op": "SCMP_CMP_LT" } ] }
  ]
}
```
*Excerpt of Docker's default seccomp profile (moby/profiles default.json; the first rule lists 359 names in the current file). The second rule shows argument filtering: socket is allowed only for some address families.*

**Quiz:** A filter blocks `open` by number but allows everything else. The sandboxed program needs to read /etc/shadow. What happens?
A. It cannot read any files
B. It calls openat (or another route) instead, which the deny-list never mentioned
C. seccomp follows the path and blocks shadow
D. The kernel blocks it because shadow is sensitive

*Answer:* B. It calls openat (or another route) instead, which the deny-list never mentioned. Deny-lists fail open: anything not named is allowed. That is why seccomp(2) recommends allow-lists. And even an allow-list cannot inspect the path, because filters cannot dereference pointers.

**Quiz:** Why does the kernel require no_new_privs (or CAP_SYS_ADMIN) before an unprivileged process may install a seccomp filter?
A. To make filters faster
B. So that a user cannot apply a filter and then run a setuid-root program, making it fail in unexpected, exploitable ways while it holds root
C. It does not; any process may install filters freely
D. Because BPF needs root to compile

*Answer:* B. So that a user cannot apply a filter and then run a setuid-root program, making it fail in unexpected, exploitable ways while it holds root. With no_new_privs set, execve can no longer raise privileges, so a filter installed by an unprivileged user never constrains a program running with more privilege than that user had.

## Lesson 10: Namespaces and cgroups: the building blocks of containers

A container is not a small virtual machine. It is an ordinary Linux process that the kernel shows a private view of the system, limits in what it may consume, and usually restricts with dropped capabilities, a seccomp filter and an LSM profile. The Firecracker paper lists the pieces: cgroups for resource limits, namespaces for views, seccomp-bpf for syscalls, chroot for the filesystem. Underneath, every container on a host shares **one kernel**.

A **namespace** wraps a global resource so that processes inside see their own isolated instance of it; changes are visible inside and invisible outside (`namespaces(7)`).

**Animation: Eight namespace types, one kernel**
1. A host process and a container process. Both run on the same kernel; namespaces decide what each one sees.
2. PID namespace: process IDs. The container's first process is PID 1 inside and some other number outside, and it cannot see or signal host processes.
3. Mount namespace: the list of mount points. The container gets its own root filesystem (the image) and its own /proc.
4. Network namespace: network devices, protocol stacks and ports. Two containers can both listen on port 80.
5. UTS namespace: hostname and NIS domain name.
6. User namespace: UID and GID numbers. UID 0 inside can map to an unprivileged UID outside, and capabilities inside apply only to resources that namespace governs.
7. IPC namespace: System V IPC objects and POSIX message queues, so containers cannot attach to each other's shared memory.
8. Cgroup namespace: the container sees its own cgroup as the root of the cgroup tree.
9. Time namespace: per-namespace offsets for the boot-time and monotonic clocks. The calendar clock is not namespaced.
10. What no namespace changes: the kernel itself. Every system call from every container runs in the same kernel, so one kernel bug reaches them all.

```
# Linux only. Examples and outputs quoted from unshare(1).

# a new PID namespace (plus a fresh /proc): the command is PID 1
# unshare --fork --pid --mount-proc readlink /proc/self
1

# as an ordinary user, a user namespace where you are root
id -u; id -g
1000
1000
unshare --user --map-root-user \
        sh -c 'whoami; cat /proc/self/uid_map /proc/self/gid_map'
root
         0       1000          1
         0       1000          1
```
*The uid_map line reads: inside ID 0 maps to outside ID 1000, for a range of 1 ID. Root inside is plain user 1000 to the rest of the system.*

**Animation: A user namespace ID map (from /etc/subuid 1000:100000:65536)**
1. Inside IDs on top, the host IDs they stand for below. Inside 0 maps to the user's own UID 1000.
2. Inside 1 to 65535 map to the subordinate range starting at 100000, so inside 65535 is host 165534. None of these is privileged on the host.
3. A file created by inside UID 1 shows up on the host owned by 100000 (the unshare(1) example shows exactly this). Root inside cannot touch host files owned by real root.

**Why user namespaces matter for security.** The runc advisory for CVE-2019-5736 (lesson 16) says the escape *is* blocked by correct use of user namespaces where host root is not mapped into the container. Docker does not do this by default: unless you run it rootless, enable userns-remap, or set hostUsers: false on a Kubernetes pod, root in the container is UID 0 on the host. The flip side: creating namespaces exposes kernel code to unprivileged users, so Docker's default seccomp profile blocks `unshare` and namespace-creating `clone` flags inside containers, and Ubuntu (from 23.10) restricts them on the host: an unprivileged program gets no capabilities in a new user namespace unless its AppArmor profile allows `userns`.

**cgroups** (control groups) organise processes into a hierarchy whose resource use can be limited and monitored (`cgroups(7)`). Namespaces control what a container can *see*; cgroups control how much it can *use*, which stops one tenant from starving the host. In cgroup version 2, limits are plain files:

```
# Linux only, as root, cgroup v2, with the controllers enabled in the
# parent's cgroup.subtree_control
mkdir /sys/fs/cgroup/demo
echo 50M          > /sys/fs/cgroup/demo/memory.max   # hard limit; OOM killer inside the group
echo 100          > /sys/fs/cgroup/demo/pids.max     # fork/clone fail with EAGAIN beyond 100
echo "50000 100000" > /sys/fs/cgroup/demo/cpu.max    # 50 ms of CPU per 100 ms period
echo 4242         > /sys/fs/cgroup/demo/cgroup.procs # move process 4242 in
```
*From the kernel's cgroup-v2 docs: memory.max defaults to max (at the limit the OOM, out-of-memory, killer ends processes in the group), pids.max makes fork() and clone() return EAGAIN, and cpu.max takes a quota and period (default "max 100000"). A fork bomb in demo stops at 100 processes.*

**Quiz:** A process is root inside a user namespace (mapped to UID 1000 outside). It tries to set the system's calendar clock. What happens?
A. It changes the clock only for the container
B. It succeeds, because it has all capabilities in its namespace
C. It succeeds only inside a time namespace
D. It fails, because capabilities in a user namespace apply only to resources governed by that namespace, and the system clock is not one

*Answer:* D. It fails, because capabilities in a user namespace apply only to resources governed by that namespace, and the system clock is not one. user_namespaces(7) uses this very example: changing the system time is governed by CAP_SYS_TIME in the initial namespace. Time namespaces offset only the boot and monotonic clocks.

**Quiz:** Which statement about containers is accurate?
A. cgroups hide other containers' processes
B. Each container runs its own kernel
C. Namespaces give a private view and cgroups limit resources, but all containers on a host share the host kernel
D. A PID namespace stops kernel bugs from being reachable

*Answer:* C. Namespaces give a private view and cgroups limit resources, but all containers on a host share the host kernel. Views come from namespaces, limits from cgroups, and the kernel is shared. That shared kernel is why lesson 13 looks at gVisor and microVMs.

## Lesson 11: chroot is not a boundary, and Leaky Vessels shows why

`chroot` (change root) is the oldest isolation trick on UNIX: it changes the directory that paths starting with `/` resolve from, so a process that chroots into `/srv/jail` sees `/srv/jail/etc` when it opens `/etc`. It needs `CAP_SYS_CHROOT`.

The Linux manual page is unusually direct: chroot "changes an ingredient in the pathname resolution process and does nothing else". It "is not intended to be used for any kind of security purpose, neither to fully sandbox a process nor to restrict filesystem system calls."

The man page lists the holes:

- It does **not** change the current working directory, so `.` can still be outside the new root. With that, root can walk back out of a chroot (the man page shows the three commands).
- It does **not** close open file descriptors, and "such file descriptors may allow access to files outside the chroot tree".
- If a directory is moved out of the chroot while a process sits in it, the process can follow it out.

So chroot helps only when combined with other controls. OpenSSH's sshd-auth chroots to an empty directory **and** drops to an unprivileged user that cannot call chroot again. Containers instead use a mount namespace and `pivot_root`, which swaps the root mount for the whole namespace, plus everything from the previous lessons. Even then, an open file descriptor that points outside is a door.

**Case: Leaky Vessels (CVE-2024-21626).** On 31 January 2024 the runc maintainers (runc, from lesson 4) disclosed a container escape found by Rory McNamara of Snyk, a security company. Snyk named it and three bugs found alongside it in BuildKit (Docker's image builder) "Leaky Vessels".

In runc 1.1.11 and earlier, several file descriptors leaked into `runc init`, the process that becomes the container, including a handle to the host's `/sys/fs/cgroup` (leaked since v1.0.0-rc93). If the container's working directory was set to `/proc/self/fd/7/` (the number varies), the new process started with its working directory **in the host's filesystem**, after `pivot_root` had seemingly put it inside the container. runc also never checked that the final working directory was inside the container.

A malicious image could hide this behind an innocent-looking `WORKDIR` (the image's starting directory) that is really a symlink, a file that points to another path, to `/proc/self/fd/7/`. Variants used `runc exec` or overwrote host binaries. The advisory scores the worst variant 8.6 (high).

**Animation: Leaky Vessels: one descriptor that should have been closed**
1. runc init starts on the host side and opens the host's /sys/fs/cgroup. Without O_CLOEXEC, that descriptor survives into the container process.
2. runc joins the container's namespaces and pivot_roots into the image. Everything the process sees by path is now the container.
3. The image's WORKDIR is a symlink to /proc/self/fd/7/. chdir follows it through the leaked descriptor.
4. The container process now has a working directory in the host's mount namespace. Relative paths from there reach the whole host filesystem.
5. runc 1.1.12: descriptors are opened with O_CLOEXEC, all internal ones are closed before execve, and runc refuses to start if the working directory is outside the container.

```
/* VULNERABLE pattern (illustration in C; runc itself is written in Go) */
int cg = open("/sys/fs/cgroup", O_RDONLY | O_DIRECTORY);   /* no O_CLOEXEC */
/* ... join container namespaces, pivot_root into the image ... */
chdir(cfg->cwd);            /* "/proc/self/fd/7/" resolves to a host directory */
execve(cfg->argv[0], cfg->argv, cfg->envp);

/* FIXED, following the runc 1.1.12 advisory */
int cg = open("/sys/fs/cgroup", O_RDONLY | O_DIRECTORY | O_CLOEXEC);
/* ... join namespaces, pivot_root ... */
if (chdir(cfg->cwd) != 0) die("chdir");
if (getcwd(buf, sizeof buf) == NULL && errno == ENOENT)
    die("working directory is outside the container");    /* Linux reports ENOENT */
close_range(3, ~0U, CLOSE_RANGE_CLOEXEC);  /* every non-stdio fd closes at execve */
execve(cfg->argv[0], cfg->argv, cfg->envp);
```
*O_CLOEXEC (close on exec) makes a descriptor close automatically at execve. The advisory asks other runtimes to add at least the check that getcwd() does not return ENOENT, and suggests close_range(3, UINT_MAX, CLOSE_RANGE_CLOEXEC) before starting the container process.*

**Defender view.** Upgrade runc to 1.1.12 or later (Docker shipped fixes in moby 25.0.2 and 24.0.9). The advisory's workarounds: allow only a working directory of `/` (it cannot be a symlink), and run only trusted images. For the `runc exec` variant there is no practical workaround except patching. When reviewing images, a `WORKDIR` or path that is a symlink into `/proc/self/fd` is a red flag.

> **key:** chroot changes how paths are looked up, nothing more. Open file descriptors, the working directory and root's privileges all ignore it. Real filesystem isolation needs a mount namespace, no privilege to undo it, and no handles that point outside.

**Quiz:** Why can't an ordinary, non-root process inside a chroot use the chroot-then-cd-up trick from the man page to escape?
A. Because calling chroot itself requires CAP_SYS_CHROOT, which the process lacks
B. Because the kernel kills processes that call cd
C. Because cd .. is disabled in a chroot
D. It can; chroot never stops anyone

*Answer:* A. Because calling chroot itself requires CAP_SYS_CHROOT, which the process lacks. The escape relies on calling chroot again. That needs CAP_SYS_CHROOT, which is why OpenSSH combines its chroot with a drop to an unprivileged user.

**Quiz:** Which of runc 1.1.12's fixes also protects against file descriptor leaks nobody has found yet?
A. Renaming /sys/fs/cgroup
B. Closing all internal descriptors before execve and checking that the working directory is inside the container
C. Marking the one known cgroup descriptor O_CLOEXEC
D. Disabling WORKDIR in Dockerfiles

*Answer:* B. Closing all internal descriptors before execve and checking that the working directory is inside the container. Fixing the known leak removes one hole. Closing every non-stdio descriptor and verifying the working directory with getcwd stop the whole class, which is why the advisory recommends them to other runtimes.

## Lesson 12: Sandboxes: Chrome's broker model, macOS and iOS

A **sandbox** combines the mechanisms so far to run code you expect to be compromised. Chromium's design document is explicit: for threat modelling, the sandboxed code should be considered malicious once execution gets past a few early calls in `main()`. The browser parses hostile web pages all day; the question is not whether a renderer bug will be exploited but what the attacker gets when it is.

The sandbox's promise, from Chromium's FAQ: a bug in sandboxed code cannot install persistent malware in the user's account or read and steal arbitrary files.

Chromium's design rests on a few principles: do not invent a new OS security model, use the one the OS has; **least privilege**; **assume sandboxed code is malicious**; and "emulation is not security".

It works at process granularity with two roles. The **broker** (always the browser process) holds privilege, sets each target's policy, spawns the targets and performs policy-allowed actions for them. The **targets** (renderers and other sandboxed processes) run the risky code with almost no rights. Anything they need they request over IPC (inter-process communication), and the broker checks it against policy. The design doc notes the interception that forwards calls is for compatibility, not security: security comes from the target's lack of rights.

**Animation: Broker and target: the renderer asks, the browser decides**
1. The user saves a download. The renderer cannot open files itself, so it asks the browser process over IPC.
2. The request fits policy (a user-initiated download into Downloads). The broker, which has the user's rights, opens the file and hands over just that handle.
3. A malicious page exploits a renderer bug. The attacker's code tries to open an SSH key directly. The renderer's token (Windows) or namespaces and seccomp (Linux) make the kernel refuse.
4. It asks the broker instead. The broker must validate the request, not trust it: the key is outside policy.
5. What the sandbox cannot stop: a bug in the kernel itself, reached through a syscall the renderer is still allowed to make. Chromium's FAQ says so directly.

**On Windows** the target gets a restricted token, a job object, a separate desktop and an integrity level, Windows mechanisms covered in windows-for-security (not a prerequisite here): a token lists a process's identity and rights, a job object caps a group of processes, and the desktop isolates its windows. The most restrictive renderer token has no privileges, every SID (security identifier, the number that names a user or group) except the logon SID is deny-only, and its integrity level is **Untrusted** (`S-1-16-0x0`), below Low. The design doc says it is "near impossible" to find a resource the OS will grant to such a token, so almost everything a renderer uses is opened by the broker and its handle duplicated in.

**On Linux** Chromium layers mechanisms. The first layer puts the renderer in new PID and network namespaces, using unprivileged user namespaces where the kernel allows them and a setuid helper (`chrome-sandbox`) otherwise; it also chroots the renderer to an empty read-only directory, marks it undumpable and drops all capabilities. On top of that comes a seccomp-bpf filter, which, Chromium notes, also shrinks the kernel attack surface.

**macOS App Sandbox.** Apps declare **entitlements**, signed key-value pairs that list the resources they need (network client, user-selected files, camera). The App Sandbox is required for the Mac App Store. A sandboxed app gets a private container directory and no general access to the user's home folder; a file the user picks in an Open dialog becomes accessible through the `files.user-selected` entitlements. Apple's documentation says to verify with `codesign`. Here are two built-in macOS apps:

```
% codesign -d --entitlements - /System/Applications/TextEdit.app
Executable=/System/Applications/TextEdit.app/Contents/MacOS/TextEdit
[Dict]
	[Key] com.apple.application-identifier
	[Value]
		[String] com.apple.TextEdit
	...
	[Key] com.apple.security.app-sandbox
	[Value]
		[Bool] true
	[Key] com.apple.security.files.user-selected.executable
	[Value]
		[Bool] true
	[Key] com.apple.security.files.user-selected.read-write
	[Value]
		[Bool] true
	[Key] com.apple.security.print
	[Value]
		[Bool] true

% codesign -d --entitlements - /System/Applications/Calculator.app | grep -A2 network
	[Key] com.apple.security.network.client
	[Value]
		[Bool] true
```
*Real output (macOS, trimmed with ...). TextEdit is sandboxed and may read and write only files the user chooses; Calculator may make outgoing network connections.*

**iOS and iPadOS** go further, per Apple's Platform Security guide: **all** third-party apps are sandboxed; each app gets a unique, randomly assigned home directory; apps and most system processes run as the unprivileged user `mobile`; the operating system partition is mounted read-only; and entitlements are signed into apps so they "can't be changed". Apple uses entitlements so that system daemons can do specific privileged operations without running as root, which "greatly reduces the potential for privilege escalation". That is capabilities and privilege separation, built into the platform.

> **warn:** A broker is only as good as its request checking. A broker that performs "open this path" for any path a renderer names has turned itself into a tool for the attacker. That failure has a name, the confused deputy, and it is the subject of lesson 15.

**Quiz:** A Chromium renderer is fully compromised. Which outcome does the sandbox design aim to prevent?
A. The page displaying wrong content
B. The attacker running code in the renderer at all
C. Exploitation of bugs in the OS kernel
D. The attacker reading arbitrary files or installing persistent malware in the user's account

*Answer:* D. The attacker reading arbitrary files or installing persistent malware in the user's account. The design assumes renderer compromise. The goal is that the compromised process has no rights to files or persistence, and everything it asks the broker is checked. Kernel bugs are explicitly out of scope.

**Quiz:** Why does an iOS app's entitlements list need to be signed?
A. To make the app start faster
B. So that a compromised or modified app cannot grant itself new privileges by editing the list
C. Because Apple charges per entitlement
D. Entitlements are not signed

*Answer:* B. So that a compromised or modified app cannot grant itself new privileges by editing the list. Entitlements are signed with the app, so changing them breaks the signature. The platform can then trust the list when deciding what the app may do.

## Lesson 13: Virtual machines, containers, gVisor and Firecracker

Lesson 10 ended on the weak point of containers: one shared kernel. The other classic answer is the **virtual machine** (VM): each workload gets its own complete kernel, running on virtual hardware. Underneath sits a **hypervisor**, also called a **virtual machine monitor** (VMM; OSTEP notes the two terms mean the same thing), which uses the processor's hardware virtualisation features to keep each guest kernel inside its box. On Linux the in-kernel part is **KVM** (Kernel-based Virtual Machine), and a user-space VMM such as QEMU supplies the virtual devices.

The Firecracker paper, written by Amazon Web Services engineers (Alexandru Agache, Marc Brooker and colleagues), sorts isolation into three families: containers, which share a kernel; virtualisation, where each workload runs in its own VM; and language VMs, where a runtime such as a JavaScript engine does the isolating.

The security difference, in the paper's words: in Linux containers "untrusted code calls the host kernel directly, possibly with the kernel surface area restricted (such as with seccomp-bpf)". In virtualisation, untrusted code gets full access to a **guest** kernel, which is treated as untrusted, and hardware virtualisation and the VMM limit what the guest can reach. A guest kernel bug compromises one guest; the attacker then faces the much smaller VMM interface.

The cost was always weight: a full VM boots slowly and carries a large device model. QEMU, the usual VMM, is "more than 1.4 million" lines of code as of version 4.2, by the paper's count, which is a lot of trusted code.

**Animation: Three ways to run untrusted code on one host**
1. Container: the app's system calls go straight to the host kernel, narrowed by seccomp, an LSM, namespaces and capabilities.
2. gVisor: the app's system calls are caught by the Sentry, an application kernel written in Go that implements the Linux interface itself. The Sentry uses only a small set of host calls.
3. MicroVM: the app talks to its own guest kernel. The guest reaches the host only through virtual devices in a minimal VMM (Firecracker) and KVM.
4. A host kernel bug in a syscall the container may still make is directly reachable from the container app. That is the Dirty Pipe scenario of lesson 16.
5. Defence in depth inside the VMM: the jailer starts the VMM in a chroot, in its own PID and network namespaces and without privileges, and Firecracker then loads a seccomp allow-list on each of its threads.

**gVisor** (a Google project) keeps the container's process model but moves the system interface into a per-sandbox **application kernel** written in Go, a memory-safe language, running in user space. [Its docs](https://gvisor.dev/docs/) say it is "not a syscall filter" and "not a VM in the everyday sense". The Sentry implements Linux system calls itself and makes few host calls: no new sockets unless host networking is on, and under directfs (default since 2023) only file opens relative to directories that a helper, the Gofer, hands it. It ships as an OCI (Open Container Initiative, the standard container format) runtime, `runsc`, so Docker and Kubernetes can use it. The trade: some compatibility and performance for a much smaller host attack surface.

**Firecracker** keeps KVM but replaces QEMU with a new, minimal VMM built for serverless workloads. The paper reports under 5 MB of memory overhead per microVM, boot to application code in under 125 ms, and up to 150 microVMs created per second per host. It runs AWS Lambda and Fargate, and has been open source since December 2018.

**Animation: How much kernel interface is really needed? (Firecracker paper)**
1. Distinct system calls needed by a trivial Linux program, and by a typical Ubuntu 15.04 installation (Tsai et al., cited by the paper). A container exposes everything its filter allows.
2. In the 2020 paper the VMM's seccomp filter allowed only 24 system calls, each with argument filtering, plus 30 ioctls (22 for the KVM API). Today Firecracker loads per-thread filters itself; the main VMM thread's list allows about 60 syscalls.

> **key:** Containers share the host kernel; their strength is the strength of that kernel plus the filters in front of it. VMs give each workload its own kernel and put a small VMM on the boundary. gVisor puts a memory-safe kernel of its own in between. Choose by how untrusted the code is: your own services, other teams' code, or strangers' code.

**Quiz:** A new host kernel bug is reachable through a syscall that Docker's default seccomp profile allows. Which workload is most directly exposed?
A. A Firecracker microVM, because KVM is in the host kernel
B. A gVisor sandbox, because the Sentry is written in Go
C. A normal container, because its system calls go straight to the host kernel
D. None: namespaces hide the kernel

*Answer:* C. A normal container, because its system calls go straight to the host kernel. A container's syscalls are handled by the host kernel. In gVisor the app's calls are handled by the Sentry, and in a microVM by the guest kernel, so the host bug is not directly reachable from the app.

**Quiz:** Why does Firecracker run its own VMM inside a jailer (chroot, namespaces, no privileges) and under a tight seccomp allow-list?
A. Because KVM requires it
B. Defence in depth: if a guest exploits a VMM bug, the attacker lands in a process with almost no access to the host
C. Because the guest kernel is trusted
D. To make boot faster

*Answer:* B. Defence in depth: if a guest exploits a VMM bug, the attacker lands in a process with almost no access to the host. The paper describes the jailer as protection against unwanted VMM behaviour, such as a hypothetical bug that lets the guest inject code into the VMM. Every layer assumes the one in front of it can fail.

## Lesson 14: Secure boot, module signing and kernel hardening knobs

Every check so far assumes the kernel is the real one. An attacker who replaces the bootloader, or loads their own kernel module (a **rootkit**, malware that hides itself by modifying the kernel, often lives there), *becomes* the reference monitor, and can hide from everything above it. Two ideas defend the kernel itself: verify everything that runs before and inside it, and stop even root from changing the running kernel.

**UEFI Secure Boot** (UEFI: Unified Extensible Firmware Interface, the firmware interface of modern PCs) checks each binary loaded at boot against trusted keys stored in firmware. Most x86 machines ship with Microsoft's certificates, and Linux distributions build on that (Ubuntu security documentation).

**Animation: The Ubuntu secure boot chain, one signature at a time**
1. Firmware loads shim, a small first-stage loader signed by Microsoft, and checks that signature against the certificates in firmware.
2. shim carries Canonical's certificate and uses it to check GRUB (GRand Unified Bootloader), the bootloader. A failure at any stage stops the boot.
3. GRUB loads the kernel, a signed EFI binary, and checks its signature. Note from the docs: initrd images (the initial RAM disk the kernel unpacks at boot) are not validated.
4. The kernel checks every module before loading it. Ubuntu's own modules carry Canonical's signature; locally built ones need a Machine Owner Key (MOK).
5. An unsigned module, say a rootkit, is refused. insmod and modprobe fail with an error.

**Module signing** is a kernel feature in its own right: modules are signed at build time and the kernel checks the signature on load, using X.509 certificates (the standard certificate format, as used in TLS) for the public keys. With `CONFIG_MODULE_SIG_FORCE` or the boot option `module.sig_enforce=1`, only validly signed modules load. Without it, unsigned modules still load but **taint** the kernel (marked `E`), a flag that records the kernel is no longer pristine.

**Kernel lockdown** (Linux 5.4, `kernel_lockdown(7)`) goes one step further: it stops even root from reaching the running kernel image. Under lockdown `/dev/mem` and `/dev/kcore` (and `/dev/kmem` on kernels before 5.13) are closed, kprobes (kernel tracing hooks) and BPF are restricted, only signed modules load, kexec (starting a new kernel from the running one) accepts only signed kernels, and debugfs (a kernel debugging filesystem) is off. It logs lines like `Lockdown: X: Y is restricted, see man kernel_lockdown.7`. This is the line between "root" and "the kernel", the same line lesson 6 drew around `CAP_SYS_MODULE`.

**Runtime knobs.** Many hardening settings are `sysctl` values under `/proc/sys`, documented in the kernel's admin guide:

- `kernel.kptr_restrict`: hide kernel addresses printed via `%pK` (2 hides them from everyone). Kernel exploits usually need to know where kernel code and data sit in memory, so leaked addresses help attackers.
- `kernel.dmesg_restrict = 1`: only `CAP_SYSLOG` may read the kernel log.
- `kernel.unprivileged_bpf_disabled`: 1 disables unprivileged `bpf()` and cannot be undone; 2 disables it but an admin may change it later.
- `kernel.perf_event_paranoid`: limits performance monitoring for users without `CAP_PERFMON`; the default is 2.
- `kernel.yama.ptrace_scope = 1` (Yama is a small LSM that limits ptrace): a process may only `ptrace` its own descendants, so one compromised app cannot read the memory of your SSH agent.
- `fs.protected_symlinks`, `fs.protected_hardlinks`, `fs.protected_regular`: block the classic `/tmp` link races (lesson 15).
- `kernel.modules_disabled = 1`: no more module loading or unloading, ever, until reboot.

```
# /etc/sysctl.d/60-hardening.conf   (Linux only; apply with: sudo sysctl --system)
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.unprivileged_bpf_disabled = 1
kernel.perf_event_paranoid = 2
kernel.yama.ptrace_scope = 1
kernel.randomize_va_space = 2
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
fs.protected_regular = 2
fs.suid_dumpable = 0

# one-way switch: run late in boot, after every needed module is loaded
# sysctl -w kernel.modules_disabled=1
```
*Values and meanings from the kernel's sysctl documentation (kernel.html, fs.html) and the Yama LSM page. randomize_va_space = 2 also randomises the heap; suid_dumpable = 0 stops processes that changed privilege from dumping core.*

> **warn:** Secure boot proves *what* booted, not that it is bug-free. BlackLotus (2023) carried old, validly signed but vulnerable Windows boot managers to switch Secure Boot protections off, because they had not been revoked yet. Keep the firmware's revocation list (DBX) and certificates current (Microsoft's 2011 Secure Boot CAs expired in 2026, and machines that trust only them cannot receive new signed boot components; the 2023 CAs replace them), and never disable `module.sig_enforce` or lockdown "temporarily".

**Quiz:** An attacker has root on a server with kernel lockdown enabled and module signature enforcement on. What stops them loading a rootkit module they compiled?
A. Secure boot scans the disk at runtime
B. The rootkit must be in /lib/modules
C. The kernel refuses modules that are not validly signed with a trusted key, even for root
D. Nothing: root can do anything

*Answer:* C. The kernel refuses modules that are not validly signed with a trusted key, even for root. With enforcement, the kernel itself checks the signature at load time. Root controls the filesystem but does not hold the signing key, so the module is refused.

**Quiz:** What does `kernel.yama.ptrace_scope = 1` prevent?
A. All use of gdb
B. Root from debugging anything
C. A compromised process from attaching to unrelated processes of the same user, such as an SSH agent, to read their memory
D. Core dumps

*Answer:* C. A compromised process from attaching to unrelated processes of the same user, such as an SSH agent, to read their memory. Under classic rules any process can ptrace other dumpable processes of the same UID. Mode 1 limits attachment to descendants (or explicitly declared debuggers), while CAP_SYS_PTRACE still allows admins to attach.

## Lesson 15: What goes wrong: the confused deputy and TOCTOU races

Some failures are not missing checks but checks applied to the wrong authority, or at the wrong moment. Two classic patterns explain a large share of local privilege bugs.

**The confused deputy.** Norm Hardy, an architect at Key Logic who earlier worked at Tymshare, a commercial timesharing company, told the story in 1988. A compiler at Tymshare was allowed to write files in its own directory, SYSX, so that it could update a statistics file. Users could also name a file to receive debugging output. One user named `(SYSX)BILL`, the billing file. The compiler opened it with its own authority and overwrote it. The billing information was lost.

Hardy's diagnosis: the compiler "runs with authority stemming from two sources", the user who invoked it and its own licence to write in SYSX, and "has no way to keep them apart". It is a **deputy** acting for someone else, and it got **confused** about whose authority applied to which request.

Hardy's proposed cure was **capabilities** in the older, object sense: an unforgeable reference that both names an object and carries the right to use it. If the user passes a handle to the output file instead of a name, the compiler can only write where the user could. (This is a different idea from Linux capabilities, which are slices of root.) The everyday version of the cure: when acting on a name chosen by the caller, act with the caller's authority, or have the caller pass an already-open file descriptor.

**PwnKit read as a confused deputy.** In linux-for-security you saw how `pkexec` (CVE-2021-4034), a setuid-root program, read and wrote one slot past the end of `argv` when called with no arguments, and so re-inserted an environment variable the dynamic linker had just removed. Look at it through Hardy's lens: pkexec held root's authority to do privileged work for polkit, but it also carried the caller's arguments and environment. A bug let the caller's input steer root's authority. Every setuid program is a deputy in this sense, which is why sudo (lesson 7) and pkexec make such valuable targets, and why `no_new_privs` (setuid stops working) is such a strong control for services.

**TOCTOU** (time of check to time of use) is a race: a program checks a condition, then acts on it, and the world changes in between. The `access(2)` manual page warns that using `access()` to check whether the user may open a file before calling `open()` "creates a security hole", because the user can change the file in the gap.

The classic shape is a setuid-root program that checks with the *real* UID (`access`) and then opens with the *effective* UID (root). If an attacker swaps the path for a symbolic link to `/etc/passwd` between the two calls, root opens the wrong file.

**Animation: A check-then-use race on one path (not to scale)**
1. Honest case: a setuid logger checks that the user may write the path, then opens it as root and appends. Path and file stay the same throughout.
2. Attack: in the gap between check and use, the user replaces the path with a symlink to /etc/passwd. The check passed on the old file; root opens the new one.
3. Fix: no separate check. The program opens the file with the caller's own identity and O_NOFOLLOW, so the kernel's check and the use are one atomic step. The swap gains nothing.

```
/* VULNERABLE: check with the real UID, use with the effective UID (root) */
if (access(path, W_OK) == 0) {                     /* time of check */
    int fd = open(path, O_WRONLY | O_APPEND);      /* time of use: path may differ */
    if (fd >= 0) { write(fd, msg, len); close(fd); }
}

/* FIXED: let the kernel check and open in one step, as the caller */
uid_t euid = geteuid();
if (seteuid(getuid()) != 0) die("seteuid");        /* become the caller */
int fd = open(path, O_WRONLY | O_APPEND | O_NOFOLLOW);
if (seteuid(euid) != 0) die("seteuid back");
if (fd < 0) die("open");                           /* refused: caller may not write */
write(fd, msg, len);
close(fd);
```
*The fix is the one access(2) itself recommends: temporarily switch the effective UID to the real UID and then call open. Both versions compile on macOS. O_NOFOLLOW refuses a symbolic link as the last path component.*

**Defender view.** The kernel helps too: with `fs.protected_symlinks = 1` a symlink in a sticky world-writable directory such as `/tmp` is followed only if its owner matches the follower or the directory owner. The kernel docs describe these link races as "a long-standing class of security issues". `fs.protected_hardlinks` and `fs.protected_regular` close related tricks. seccomp filters are immune to this class by design: BPF programs cannot dereference pointers, so there is no second read that could see different data. Supervisors that use seccomp user notification are the exception: they read the target's memory from user space, and the seccomp_unotify man page warns they are open to exactly this race.

For review, look for these smells: `access()` or `stat()` followed by `open()` on the same path, privileged code that acts on caller-supplied names, and files created in shared directories with predictable names.

**Quiz:** A root-owned backup daemon accepts a destination path from any local user and writes the backup there with its own root authority. What is the core flaw?
A. It runs too often
B. It is a confused deputy: it applies its own authority to an object the caller chose, so callers can make it overwrite files they could not write
C. The backup is not encrypted
D. It should use TCP instead

*Answer:* B. It is a confused deputy: it applies its own authority to an object the caller chose, so callers can make it overwrite files they could not write. Hardy's compiler again. The fix is to open the destination with the caller's authority, or to have the caller hand over an open descriptor, so the daemon cannot be steered to files the caller has no right to.

**Quiz:** Which change removes the TOCTOU window in a setuid program that calls access() then open()?
A. Dropping the separate check and opening the file with the caller's own effective UID (and O_NOFOLLOW)
B. Adding sleep() between the calls
C. Calling access() twice
D. Checking that the path string does not contain /etc

*Answer:* A. Dropping the separate check and opening the file with the caller's own effective UID (and O_NOFOLLOW). Any separate check leaves a gap. Making the open itself run with the caller's identity lets the kernel do the check atomically on the file actually opened.

## Lesson 16: Kernel bugs and container escapes: Dirty Pipe and runc

Lesson 1 claimed kernel bugs are the worst bugs. Here are two real cases, one in the kernel and one in the container runtime, and what each layer of this course did or did not do about them.

**Dirty Pipe (CVE-2022-0847).** Max Kellermann, a developer at the hosting company CM4all (part of IONOS), started from a support ticket in April 2021 about corrupt log files. By February 2022 Kellermann had traced it to a Linux kernel bug that lets an unprivileged process **overwrite data in arbitrary read-only files**. Kellermann's summary: it is similar to Dirty COW but easier to exploit.

Three kernel ideas make it understandable:

- The **page cache** is the kernel's in-memory copy of file contents. Reads are served from it; writes change it and are later written back to disk.
- A **pipe** is a kernel buffer between two processes, organised as a ring of `pipe_buffer` entries, each pointing to a page.
- `splice()` moves data from a file into a pipe without copying: the pipe buffer simply points at the file's page in the page cache.

Pipe buffers holding ordinary written data carry a flag, `PIPE_BUF_FLAG_CAN_MERGE`, that lets the next small write be appended into the same page. A page borrowed from the page cache must never have that flag. Kernel 4.9 (2016) added code that created pipe buffers without initialising their flags, harmless at the time. Kernel 5.8 (2020) turned merge permission into that per-buffer flag, and the stale value became dangerous.

**Animation: Dirty Pipe: a stale flag on a borrowed page (simplified)**
1. A pipe is a ring of buffers inside the kernel. Each buffer has a flags field. CAN_MERGE means a later write may be appended into this buffer's page.
2. Ordinary data written into a pipe sits in anonymous pages that belong to the pipe, so merging writes into them is correct.
3. When the data is read out, the buffers are freed, but the flags field is left as it was. Nothing is wrong yet.
4. splice() puts a reference to a cached page of a read-only file into a slot. The code that set up this buffer never initialised flags, so the stale CAN_MERGE survives.
5. A later write() to the pipe sees CAN_MERGE and copies into that page: the kernel's in-memory copy of a read-only file. Pipe writes never check file permissions.
6. The fix sets flags = 0 whenever such a buffer is created. The file page is never mergeable, so a write goes into a new anonymous buffer instead.

Kellermann notes it works without write permission, on immutable files, on read-only btrfs snapshots and on read-only mounts, "because the page cache is always writable (by the kernel), and writing to a pipe never checks any permissions". Permission bits, setuid hygiene and read-only mounts are all checks the kernel does on the normal path, and this path skipped them. Overwriting the cached copy of a setuid-root program or a root-owned configuration file is enough for root.

A quieter detail matters for responders: overwriting the page cache this way does not mark the page dirty, so the change may never reach the disk. It can vanish after a reboot or when memory is reclaimed, leaving little for disk forensics.

```
From 9d2231c5d74e13b2a0546fee6737ee4446017903 Mon Sep 17 00:00:00 2001
From: Max Kellermann <max.kellermann@ionos.com>
Subject: [PATCH] lib/iov_iter: initialize "flags" in new pipe_buffer

--- a/lib/iov_iter.c
+++ b/lib/iov_iter.c
@@ static size_t copy_page_to_iter_pipe(struct page *page, size_t offset, ...
 	buf->ops = &page_cache_pipe_buf_ops;
+	buf->flags = 0;
 	get_page(page);
 	buf->page = page;
@@ static size_t push_pipe(struct iov_iter *i, size_t size,
 		buf->ops = &default_pipe_buf_ops;
+		buf->flags = 0;
 		buf->page = page;
```
*The whole fix: two lines that initialise a field. Bugs of the class 'uninitialised memory' can sleep for years until another change gives the stale value a meaning.*

Timeline from the disclosure: the bug report, patch and proof went to the kernel security team on 20 February 2022; fixed stable kernels 5.16.11, 5.15.25 and 5.10.102 followed on 23 February; it was reproduced on a Google Pixel 6 and reported to Android's security team on 21 February; public disclosure was 7 March 2022. Affected: Linux 5.8 and later until those fixes.

**Defender view.** Patch the kernel and reboot (a running kernel is not fixed by installing a package). No LSM policy, capability drop or user namespace stops a kernel bug reachable from an allowed system call; only refusing that call with seccomp, or a separate kernel (lesson 13), changes the picture. The published exploit uses splice, which Docker's default seccomp profile allows. Because the write may never hit the disk, file-integrity scanners can miss it.

**runc CVE-2019-5736.** On 11 February 2019 Aleksa Sarai of SUSE, a runc maintainer, announced a breakout found by Adam Iwaniuk and Borys Popławski. A malicious container could **overwrite the host's runc binary** and so gain root on the host the next time runc ran. It needed only the ability to run any command as root inside a container, either by starting a container from an attacker-controlled image or when an admin ran `docker exec` into a container the attacker had written to. NVD's description: "file-descriptor mishandling, related to /proc/self/exe". Affected runc through 1.0-rc6, as used in Docker before 18.09.2.

The idea at concept level: while runc enters a container to start a process, that process is briefly the host's runc program running inside the container's namespaces, and its `/proc/<pid>/exe` link points at the host's runc file. Container code that can reach that handle can write to the host binary. The Leaky Vessels advisory names the same `/proc/<pid>/exe` route as the path to overwriting host binaries.

**Animation: runc CVE-2019-5736: a host binary visible from inside**
1. An administrator runs docker exec. The host's runc binary starts and begins entering the container's namespaces.
2. Inside the container, runc's /proc entry is visible, and its exe link refers to the host file /usr/bin/runc, not to anything in the image.
3. Root in the container uses that handle to rewrite the host binary. The next runc invocation on the host runs the attacker's code as host root.
4. Fix (runc commit 0a8e4117): runc first copies itself into a sealed memfd (an in-memory file that can be locked against writes) and runs from that, so /proc/self/exe points at a throwaway copy.
5. Layers that also stopped it, per the advisory: user namespaces with host root unmapped, and SELinux when containers ran as container_t. Not stopped by default AppArmor.

**Defender view for both.** Inventory and patch the kernel and the container runtime: they are the boundary. Run containers rootless or with user namespaces so container root is not host root. Keep SELinux or AppArmor on and check which domain containers actually run in. Use only trusted images and be careful with `docker exec` into containers that ran untrusted code. For hostile multi-tenant code, move the boundary to gVisor or a microVM. For both bugs the reliable detection signal is the installed version, not a log line.

**Quiz:** Why did permission bits and a read-only mount fail to stop Dirty Pipe?
A. Read-only mounts only apply to root
B. They were misconfigured on the affected hosts
C. Those checks run on the normal file write path; Dirty Pipe changed the page cache through a pipe write, which never checks file permissions
D. Dirty Pipe disabled SELinux first

*Answer:* C. Those checks run on the normal file write path; Dirty Pipe changed the page cache through a pipe write, which never checks file permissions. The kernel enforces permissions where it expects writes to happen. A kernel bug that reaches the data by another path bypasses every check, which is the reason kernel bugs rank highest.

**Quiz:** Which setting, according to the runc maintainers, blocked CVE-2019-5736?
A. Docker's default seccomp profile
B. The default AppArmor profile
C. A read-only container root filesystem
D. Running containers in user namespaces where host root is not mapped into the container

*Answer:* D. Running containers in user namespaces where host root is not mapped into the container. The advisory says the attack is not blocked by default AppArmor (nor by Fedora's moby-engine SELinux domain), but is blocked by correct use of user namespaces: container root is then an unprivileged host UID that cannot write /usr/bin/runc.

## Lesson 17: Putting it together: one service, many layers

No single mechanism in this course is enough, and each has failed somewhere. The working answer is layers, each assuming the one in front of it has already fallen. systemd, the Linux service manager from linux-for-security, can apply most of these layers to any service with a few lines in its unit file ([systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)).

```
# /etc/systemd/system/webd.service   (Linux only)
# systemd allows comments only on their own lines, never after a value
[Service]
ExecStart=/usr/local/bin/webd
# lesson 7: not root
User=webd
# lesson 6: the one power it needs, and nothing else, ever
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
# lesson 7: setuid and file capabilities stop working
NoNewPrivileges=yes
# lessons 10-11: filesystem read-only, homes hidden, own /tmp
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/webd
# lesson 14: no module loading, /proc/sys and friends read-only
ProtectKernelModules=yes
ProtectKernelTunables=yes
# lesson 10: no new namespaces
RestrictNamespaces=yes
# lesson 9: seccomp allow-list; fail blocked calls instead of killing
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```
*Directive meanings from systemd.exec(5). @system-service is documented as the recommended starting point for allow-listing system calls for system services. Add an SELinux domain or AppArmor profile on top for MAC.*

Read the unit as a list of answers to "what if the parser is exploited?". The attacker runs as an unprivileged user with one capability that cannot grow (`NoNewPrivileges`, bounding set); setuid helpers such as pkexec or sudo will not raise them, so PwnKit and Baron Samedit gain nothing from inside this service. The filesystem is read-only apart from one directory, so persistence is hard. Many dangerous syscalls fail with EPERM. What remains is the kernel itself, through the syscalls still allowed, plus whatever the service's own data is worth.

**Animation: Which control stops or contains each case (documented or inferred)**
1. 1 means the control stops or contains the case: documented by a course source, except the no_new_privs and microVM cells, which are inferred from how those controls work. 0 means no source here says so. Only patching fixes every one.
2. no_new_privs neutralises the setuid route used by PwnKit and Baron Samedit, but a kernel bug like Dirty Pipe ignores it.
3. Inferred: a separate kernel contains a host-kernel-class bug. In a microVM the bug compromises the guest kernel, not the host (gVisor, lesson 13, also keeps apps off the host kernel). A seccomp filter that refused splice would also have blocked the published exploit.
4. For runc CVE-2019-5736 the advisory names user namespaces and SELinux's container_t domain. Leaky Vessels' workarounds (cwd /, trusted images) are not in these columns.

**Where to practise (legally).** Only test systems you own or have written permission to test. Good free places to try these mechanisms hands-on:

- [pwn.college](https://pwn.college/) has free structured modules that include sandboxing and kernel security, run in its own lab environment.
- [OverTheWire](https://overthewire.org/wargames/) (start with Bandit) drills Linux permissions, setuid programs and the shell on servers built for the purpose.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University) is a beginner capture-the-flag with general skills and binary challenges.

On your own Linux VM: write a small server, then add the unit directives above one at a time and watch what breaks; read `grep Cap /proc/<pid>/status` and `Seccomp:` before and after; put one profile in AppArmor complain mode and read the log it produces.

> **key:** Assume each layer will fail and ask what the next one still guarantees: least privilege inside the program (privsep, drops), MAC around it, seccomp and capabilities on its kernel access, namespaces and cgroups around its view, and a separate kernel when the code is hostile. Patching is the layer under all of them.

**Quiz:** A service unit has NoNewPrivileges=yes and runs as an unprivileged user. An attacker in the service runs the vulnerable pkexec from PwnKit. What happens?
A. They get root, because pkexec is setuid
B. pkexec runs without its setuid privilege, so the bug yields nothing beyond the service user's rights
C. systemd restarts the service
D. pkexec refuses to start

*Answer:* B. pkexec runs without its setuid privilege, so the bug yields nothing beyond the service user's rights. With no_new_privs set, execve does not honour setuid bits or file capabilities, so pkexec runs as the service user. The memory bug still exists but gains nothing; the same holds for sudo and Baron Samedit.

**Quiz:** You must run customer-supplied code on shared hosts. Which choice best matches the threat?
A. chroot jails
B. Plain containers with the default profiles
C. Containers with --privileged for compatibility
D. gVisor or Firecracker microVMs, with patched runtimes and kernels, because a host kernel bug should not be directly reachable

*Answer:* D. gVisor or Firecracker microVMs, with patched runtimes and kernels, because a host kernel bug should not be directly reachable. Hostile multi-tenant code calls for a boundary that does not rely on the full host kernel. Plain containers share it, --privileged removes most protections, and chroot is not a security boundary.

## Sources

- [James P. Anderson: Computer Security Technology Planning Study (1972)](https://csrc.nist.gov/files/pubs/conference/1998/10/08/proceedings-of-the-21st-nissc-1998/final/docs/early-cs-papers/ande72.pdf)
- [Saltzer and Schroeder: The Protection of Information in Computer Systems (1975)](https://www.cs.virginia.edu/~evans/cs551/saltzer/)
- [Norm Hardy: The Confused Deputy (1988)](http://cap-lore.com/CapTheory/ConfusedDeputy.html)
- [Intel 64 and IA-32 SDM Vol. 3: privilege levels and rings](https://cdrdv2.intel.com/v1/dl/getContent/671447)
- [capabilities(7) Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [seccomp(2) Linux manual page](https://man7.org/linux/man-pages/man2/seccomp.2.html)
- [Linux kernel docs: Seccomp BPF](https://docs.kernel.org/userspace-api/seccomp_filter.html)
- [namespaces(7) Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [user_namespaces(7) Linux manual page](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
- [Linux kernel docs: Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [chroot(2) Linux manual page](https://man7.org/linux/man-pages/man2/chroot.2.html)
- [The SELinux Notebook (SELinux Project)](https://github.com/SELinuxProject/selinux-notebook)
- [apparmor(7) manual page (Ubuntu)](https://manpages.ubuntu.com/manpages/noble/man7/apparmor.7.html)
- [OpenSSH README.privsep](https://raw.githubusercontent.com/openssh/openssh-portable/master/README.privsep)
- [Niels Provos: Privilege Separated OpenSSH (CITI)](http://www.citi.umich.edu/u/provos/ssh/privsep.html)
- [Chromium: Sandbox design document](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md)
- [Apple Platform Security: security of runtime process (iOS, iPadOS)](https://support.apple.com/guide/security/security-of-runtime-process-sec15bfe098e/web)
- [Agache et al.: Firecracker, Lightweight Virtualization for Serverless Applications (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache)
- [gVisor: security model](https://gvisor.dev/docs/architecture_guide/security/)
- [Ubuntu security documentation: UEFI Secure Boot](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)
- [Max Kellermann: The Dirty Pipe Vulnerability (CVE-2022-0847)](https://dirtypipe.cm4all.com/)
- [Aleksa Sarai: CVE-2019-5736 runc container breakout (oss-security)](https://www.openwall.com/lists/oss-security/2019/02/11/2)
- [runc advisory GHSA-xr7r-f8xq-vfvv: Leaky Vessels (CVE-2024-21626)](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv)
- [Qualys: Baron Samedit, heap overflow in sudo (CVE-2021-3156)](https://www.qualys.com/2021/01/26/cve-2021-3156/baron-samedit-heap-based-overflow-sudo.txt)
