# Processes, threads and the real cost of a context switch

What a process owns versus what a thread shares, how processes are born and reaped, how Linux picks the next task, what the kernel does during a switch, and why cache refill often costs more than the switch.

Systems foundations · Core · 7 lessons · about 98 minutes · https://devdump.katkode.com/courses/processes-threads-context-switches

Why it matters: Processes and scheduling are introduced in OS basics.

Prerequisites: [Operating systems basics: the three easy pieces of OSTEP](https://devdump.katkode.com/courses/study-operating-systems-basics-ostep.md)

## What you will learn

- Explain which state is private to a thread and which is shared by every thread of a process
- Map fork() and pthread_create() to the clone() flags Linux uses for each
- Trace a process through fork, exec, exit and wait, and explain zombies, orphans and the D state
- Trace a context switch from the timer interrupt through switch_to and back to user mode
- Compute CPU shares from nice weights and explain how CFS and EEVDF pick the next task
- Compute the CPU share lost to switching from a switch rate and a per-switch cost
- Diagnose voluntary versus involuntary switch counts and choose a thread design to match

## Lesson 1: What a process owns and what a thread shares

From OS basics you know a **process** is a running program, and that the OS keeps each process's saved state in a **process control block (PCB)**. This course zooms into the questions that decide how fast concurrent software runs: what exactly is the difference between a process and a thread, how a process is born, lives and is cleaned up, which thread Linux runs next, and what it costs to switch the CPU from one thread to another.

It helps to split a process into two parts.

- **Resources**: the address space (code, heap, globals, memory mappings), the open file descriptor table (the list of open files, pipes and sockets, numbered by small integers called file descriptors), the current working directory, and the table of signal handlers (functions the program registered to run when a signal, an asynchronous notice such as the SIGINT sent by Ctrl-C, arrives).
- **An execution stream**: a program counter (PC), the CPU registers, and a stack for function calls.

A **thread** is just an execution stream. A classic process has exactly one; a multi-threaded process has several, all sharing one set of resources. On Linux and other Unix-like systems a program starts a new thread with `pthread_create()`, from POSIX threads (pthreads), the thread interface of the POSIX operating system standard, and a new process with `fork()`.

OSTEP (*Operating Systems: Three Easy Pieces*, the textbook behind the OS basics course) puts it this way: each thread is very much like a separate process, except that threads share the same address space. Each thread still needs its own saved registers, kept in a **thread control block (TCB)**, and its own stack, so a two-threaded process has two stacks in one address space. Local variables live on a thread's stack; globals and `malloc` memory are shared by every thread.

**Animation: Threads share one process; fork makes a second process**
1. A single-threaded process: one execution stream (thread 1) plus one bundle of resources. The thread's own state is tiny: a program counter, registers and a stack.
2. pthread_create adds thread 2. It gets its own registers and stack but points at the same memory, file descriptors and signal handlers. A write to a global by either thread is seen by both.
3. fork() instead creates a new process: a new thread inside a new resource bundle that starts as a copy. After the fork, writes on one side are invisible to the other.
4. The scheduler runs threads, not processes. Here it has three runnable threads to place on CPUs, two of which happen to belong to the same process.

**Predict:** In the program below, a child process sets the global `x = 1`, then later a thread sets `x = 1`. What does the parent print each time?

*Answer:* The parent prints `x=0` after the fork and `x=1` after the thread. `fork()` gives the child a private copy of memory, so its write is invisible to the parent. A thread shares the parent's address space, so its write is the parent's write.

**Animation: The same write, once from a child process, once from a thread**
1. The parent starts with x = 0 in its address space.
2. fork() returns 0 in the child, which sets x = 1. That write lands in the child's private copy of the page.
3. The parent waits for the child to exit, then prints its own x. The child's write never reached it.
4. Now a thread runs bump(). It shares the parent's address space, so x = 1 writes the very same memory the main thread reads.
5. Same instruction, different result: sharing is decided by what the new execution stream was given, not by the code it runs.

> **key:** A process is a **resource container** (memory, files, handlers); a thread is an **execution stream** (PC, registers, stack). Threads in one process see each other's writes; separate processes do not, unless they set up sharing on purpose.

Why have both? OSTEP gives two reasons to use threads: **parallelism** (one thread per CPU working on parts of a big job) and **overlapping I/O** (while one thread waits on disk or network, another computes). Threads make sharing data easy, which is also why shared data needs locks. Processes are the sounder choice for logically separate tasks that share little, since a bug or crash in one cannot scribble over the other's memory.

Signals need one more rule once a process has several threads. The handler table is shared, but each thread has its own **signal mask**, the set of signals it is currently blocking ([signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)).

- A **process-directed** signal, such as one sent with `kill` or the SIGINT the kernel generates for Ctrl-C, is delivered to any one thread that is not blocking it. If several qualify, the kernel picks one arbitrarily.
- A **thread-directed** signal goes to one thread: a fault such as SIGSEGV (invalid memory access) goes to the thread that ran the faulting instruction, and `pthread_kill()` or `tgkill()` target a chosen thread.

So a handler may run on any thread that is not blocking the signal. A common pattern blocks signals in every thread with `pthread_sigmask()` and lets one dedicated thread collect them with `sigwait()`.

**Quiz:** Thread A in a process opens a file and gets file descriptor 5. Thread B, in the same process, calls `read(5, buf, 100)` without opening anything. What happens?
A. It fails with EBADF (the bad file descriptor error), because descriptors are private to the thread that opened them
B. It reads from the same open file, because threads share the process's descriptor table
C. It reads from a fresh copy of the file starting at offset 0
D. It blocks until thread A closes the descriptor

*Answer:* B. It reads from the same open file, because threads share the process's descriptor table. The descriptor table is a process resource, so every thread in the process sees fd 5 and the same file offset. The main per-thread state is private: registers, stack, thread ID, and the signal mask.

**Quiz:** A function stores a pointer to one of its local variables in a global, then returns. Another thread later dereferences that pointer. What is wrong?
A. Nothing: threads share the address space, so the local is still valid
B. The other thread cannot see the first thread's stack at all
C. The local lived on the first thread's stack frame, which was freed when the function returned, so the pointer now dangles
D. The kernel copies the local to the other thread's stack

*Answer:* C. The local lived on the first thread's stack frame, which was freed when the function returned, so the pointer now dangles. The memory is reachable (it is all one address space), but the stack frame is dead once the function returns and will be reused by later calls. Sharing the address space does not extend the lifetime of stack variables.

## Lesson 2: Linux: every thread is a task, and clone() picks what to share

Linux does not have separate kernel objects for processes and threads. Every schedulable entity is a **task** (a `struct task_struct` in the kernel), and new tasks are made by one system call, [`clone()`](https://man7.org/linux/man-pages/man2/clone.2.html). Its flags say, resource by resource, whether the child **shares** the caller's resource or gets a **copy** of it.

The flags that matter most, from the clone(2) manual page:

- `CLONE_VM`: share the virtual memory (VM), so both run in the same memory space; writes and `mmap` changes (new regions mapped into the address space) by one are seen by the other.
- `CLONE_FS`: share root directory, current working directory and umask (the mask of permission bits removed from every newly created file).
- `CLONE_FILES`: share the file descriptor table.
- `CLONE_SIGHAND`: share the table of signal handlers.
- `CLONE_THREAD`: put the child in the caller's **thread group**: the set of tasks that together count as one process and report one process ID (PID). Each task still has its own **thread ID (TID)**.

**Animation: clone() flags decide what the new task shares**
1. Five of the flags, by what they share: memory (VM), cwd, root and umask (FS), the descriptor table (FILES), signal handlers (SIGHAND, shown as SIGHND), and membership in the caller's thread group (THREAD).
2. glibc's (the GNU C library's) fork() passes none of these flags, only SIGCHLD (the signal that tells the parent its child exited) plus TID bookkeeping. Every resource is copied and the child starts a new thread group, so it gets its own PID.
3. glibc's pthread_create passes all five (plus SYSVSEM, SETTLS and TID flags). The new task shares everything and joins the caller's thread group, so getpid() returns the same value in both.
4. Other mixes are legal: CLONE_VM alone gives a separate process (own PID, own descriptors) that shares memory. But THREAD without SIGHAND fails with EINVAL (invalid argument), and SIGHAND requires VM.

```
/* glibc nptl/pthread_create.c */
const int clone_flags = (CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SYSVSEM
                         | CLONE_SIGHAND | CLONE_THREAD
                         | CLONE_SETTLS | CLONE_PARENT_SETTID
                         | CLONE_CHILD_CLEARTID);

/* glibc sysdeps/unix/sysv/linux/arch-fork.h */
const int flags = CLONE_CHILD_SETTID | CLONE_CHILD_CLEARTID | SIGCHLD;
```
*The only kernel-visible difference between a thread and a forked process in glibc is this flag word. CLONE_SETTLS gives the thread its own thread-local storage (TLS), private variables such as errno; CLONE_SYSVSEM shares System V semaphore undo state; the TID flags let pthread_join see the thread exit.*

A **thread group** is how Linux implements the POSIX idea that all threads of a process share one PID. The shared PID is the **thread group ID (TGID)**, and `getpid()` returns it. Each task's own TID, which is unique, is returned by `gettid()`. The first thread's TID equals the TGID. Tools such as `ps -L` (the process lister, with one line per thread), or the directory `/proc/PID/task/`, list every thread of a process. `/proc` is not on disk: it is a virtual file system through which the kernel shows each process's state as files.

glibc (the GNU C library, which supplies `fork()` and `pthread_create()` on most Linux systems) ships a threading library called the Native POSIX Thread Library (NPTL). It is a **1:1** implementation, one kernel task per user thread, unlike M:N designs that multiplex many user threads onto fewer kernel threads: the [pthreads(7)](https://man7.org/linux/man-pages/man7/pthreads.7.html) page says each thread maps to a kernel scheduling entity, created with `clone()`, and that mutexes and joins are built on the `futex()` system call. A futex (fast user-space mutex) is a 32-bit word in memory: an uncontended lock or unlock just updates the word with an atomic instruction in user space, and only a thread that must wait enters the kernel, which puts it to sleep until the lock holder wakes it. So every pthread is scheduled, preempted and context-switched by the kernel exactly like a process.

> **warn:** Misconception: "threads are cheap because the kernel treats them as lighter objects." On Linux a thread and a process are the same kind of task. A thread is cheaper to create because there is less to set up (no new address space or page tables), and switching between two threads of one process is cheaper because the address space stays loaded. Those savings come from sharing, not from a different kind of object.

What about the cost of `fork()` for a big process? The fork(2) page notes that Linux uses **copy-on-write** pages, so the only cost is duplicating the parent's page tables and creating a task structure for the child. OSTEP describes the trick: map the same physical page into both address spaces read-only, and copy a page only when someone writes to it. The write to a read-only page traps into the kernel as a **page fault**, and the kernel makes the copy at that moment.

**Animation: Copy-on-write fork: copy page tables, not pages**
1. Before fork: the parent maps virtual pages 0 to 3 to physical frames 7, 8, 9 and 12, all writable. (Frame numbers are illustrative.)
2. fork() copies only the page table entries. Both processes now point at the same four frames, and the kernel marks every entry read-only in both.
3. The child writes to page 2. The read-only entry causes a page fault; the kernel sees a copy-on-write page, copies frame 9 into a new frame 20 and maps it writable for the child only.
4. Only one page was copied. If the child now calls exec(), its whole address space is replaced and the other three shared pages were never copied at all.

Put numbers on it. A process with 1 GiB of memory in 4 KiB pages has $2^{30}/2^{12} = 262{,}144$ pages. With 8-byte page table entries (as on x86-64), the last level of its page tables is $262{,}144 \times 8$ bytes $= 2$ MiB. So fork copies about 2 MiB of entries instead of 1 GiB of data, 512 times less, and then pays one page copy per page actually written. (Simplified: upper levels of the page table are tiny, and some mappings need no copying at all.)

**Quiz:** A thread in a 4-thread web server calls `chdir("/tmp")`, then another thread opens the relative path `log.txt`. Where does the file get opened?
A. In /tmp, because pthreads share CLONE_FS state such as the working directory
B. In the old working directory, because each thread keeps its own cwd
C. It depends on which CPU each thread runs on
D. The open fails because cwd changes are not allowed in multi-threaded programs

*Answer:* A. In /tmp, because pthreads share CLONE_FS state such as the working directory. pthread_create passes CLONE_FS, so the working directory is shared by all threads of the process. This is a real source of bugs: a library that calls chdir silently changes path resolution for every thread.

**Quiz:** A 16 GiB database process calls `fork()` to take a snapshot, and the child only reads memory and writes it to disk while the parent keeps serving writes. Which cost grows over time?
A. None: copy-on-write means fork never copies data
B. The child's reads, because reading a shared page triggers a copy
C. The parent's writes: each first write to a still-shared page faults and copies that page, so memory use grows with the number of distinct pages the parent modifies
D. The initial fork, which copies all 16 GiB before returning

*Answer:* C. The parent's writes: each first write to a still-shared page faults and copies that page, so memory use grows with the number of distinct pages the parent modifies. Reads of shared pages are free. Each page the parent modifies while the child still maps it must be copied once, so both memory use and page-fault work grow with the parent's write set during the snapshot.

## Lesson 3: A process's life: exec, exit, wait, zombies and orphans

Type `ls` in a shell. The shell calls `fork()`, the child calls `execve()` and becomes `ls`, `ls` prints and calls `exit()`, and the shell, which was waiting, collects the result and prints the next prompt. Four calls: create, transform, die, collect.

OS basics gave fork and exec one sentence each. This lesson follows one process through its whole life on Linux, including two ways it can linger after it is finished and the trap that waits when a multithreaded program calls `fork()`.

[`execve()`](https://man7.org/linux/man-pages/man2/execve.2.html) replaces the program the process is running: new code, a fresh stack, heap and data. It is still the same process, though. The manual page lists what changes and says every other attribute is preserved, so the PID stays the same and so do open file descriptors, unless a descriptor is marked **close-on-exec** (the `FD_CLOEXEC` flag, from fcntl(2)).

Some things cannot survive: memory mappings are gone, handlers for caught signals are reset to the default (the handler code went away with the old program), and every thread except the caller is destroyed.

When a process exits, the kernel tears it down but keeps a minimal record: PID, termination status and resource usage ([wait(2)](https://man7.org/linux/man-pages/man2/wait.2.html)). A process in that state is a **zombie**: dead, but not yet collected. The parent collects it with `wait()` or `waitpid()`, which returns the status (the exit code is read with `WEXITSTATUS`) and lets the kernel free the record. Collecting a dead child is called **reaping**.

Why keep the record? So the parent can learn how its child ended. The cost: a zombie holds a slot in the kernel's process table, and if the table fills, no new process can be created (in practice the limits are the PID space, the user's process limit and a container's pids.max).

**Predict:** The program below forks a child that exits immediately. The parent sleeps one second before calling `waitpid()`. What does `ps` report for the child during that second?

*Answer:* State **Z**. The child is dead (it ran `exit(7)`), but its exit status must wait for the parent, so the kernel keeps it as a zombie until `waitpid()` reaps it. After that, `ps` finds no such process at all.

**Animation: Make a zombie on purpose, then reap it**
1. fork() creates the child. In this real run the child got PID 33357; the number differs every run.
2. The child exits at once with status 7. The kernel tears it down but keeps a minimal record, including that status, until the parent asks for it.
3. The parent sleeps without calling wait(), so the dead child stays a zombie. ps shows its state as Z.
4. waitpid() reaps the child: it returns the exit status, 7, and the kernel frees the record.
5. Running ps again prints nothing: the process is gone. (Output from a real run on macOS. Linux ps also reports Z, often as Z+ when run from a terminal, the + meaning the foreground process group.)

What if the parent exits first? The child becomes an **orphan** and is re-parented. It is adopted by `init`, the first user process (PID 1), or by the nearest living ancestor that marked itself a **subreaper** with [`prctl(PR_SET_CHILD_SUBREAPER)`](https://man7.org/linux/man-pages/man2/PR_SET_CHILD_SUBREAPER.2const.html). From then on `getppid()` in the orphan returns the adopter's PID, and when the orphan later exits, the adopter receives SIGCHLD (the child-ended signal) and reaps it. `init` reaps adopted zombies automatically.

Inside a PID namespace, the kernel feature that gives a container its own process list, the first process is that namespace's PID 1 and adopts its orphans ([pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)). If it never calls `wait()`, zombies pile up there.

Linux reports a task's state as one letter, in field 3 of `/proc/PID/stat` and in the STAT column of `ps` ([proc_pid_stat(5)](https://man7.org/linux/man-pages/man5/proc_pid_stat.5.html)):

- **R**: running or runnable (on a run queue).
- **S**: sleeping in an interruptible wait.
- **D**: waiting in uninterruptible sleep, usually disk I/O.
- **T**: stopped by a signal.
- **Z**: zombie.

(`ps` also shows **I** for idle kernel threads, since Linux 4.14.)

OS basics used three states. Ready and Running both show as R, and Blocked splits into S and D.

**Animation: A task's life in Linux state letters**
1. fork() (clone() underneath) creates the task. It starts runnable: state R, queued for a CPU but not yet running.
2. The scheduler picks it. Linux reports R for both queued and running, so OS basics' Ready and Running share one letter.
3. It calls read() on an empty pipe and sleeps in S, OS basics' Blocked state. It leaves the CPU: a voluntary switch.
4. Data arrives and the kernel wakes it, back to R. An interruptible sleep also ends early if a signal arrives.
5. Some kernel waits are uninterruptible (D), typically disk I/O. Signals do not end them; only the awaited event does.
6. SIGSTOP (or SIGTSTP from Ctrl-Z) stops the task in T. SIGCONT makes it runnable again.
7. exit(): the task is torn down except for a small record (PID, exit status, resource usage). That is a zombie, Z, shown as <defunct> by ps.
8. The parent's wait() collects the status and the kernel frees the record. Until then the zombie occupies a slot in the process table.

The difference between S and D matters in production. An interruptible sleep ends when the awaited event happens or when a signal arrives. An uninterruptible sleep ignores signals and ends only on an explicit wakeup ([LWN, 2008](https://lwn.net/Articles/288056/)). Kernel code uses it where an interrupted wait would be hard to unwind, so a task in such a wait cannot be killed, not even with SIGKILL, until the wait ends. Linux later added a killable variant that lets fatal signals through; `ps` shows it as D too, so some D tasks can be killed and some cannot.

D also counts in the **load average**, the average number of tasks that are running or waiting, over the last 1, 5 and 15 minutes, that `uptime` and `top` print: [/proc/loadavg](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html) averages the tasks in state R or D. A pile of tasks waiting on slow storage therefore raises the load average while the CPUs sit idle.

Threads change what exit means. The raw `exit` system call ends only the calling thread; the process ends, its children are re-parented and its parent gets SIGCHLD, only when the last thread is gone. The C library's `exit()` and `_exit()` call `exit_group()` instead (since glibc 2.3), which ends every thread in the thread group at once ([_exit(2)](https://man7.org/linux/man-pages/man2/_exit.2.html)).

`fork()` has a sharper trap. In a multithreaded program, the child is created with a single thread, the one that called `fork()`, but it gets a copy of the whole address space, including every mutex in whatever state it was in ([fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html)). A mutex another thread held at that instant is copied locked, and the thread that would unlock it does not exist in the child.

So the rule: after `fork()` in a multithreaded program, the child may call only **async-signal-safe** functions (the short list that is safe inside a signal handler, see signal-safety(7)) until it calls `execve()`.

**Predict:** A server has a logging thread that holds `log_lock` while it writes each line. The main thread calls `fork()`, and the child calls `log_msg("child started")`, which locks `log_lock`, before calling `execve()`. What happens in the child some of the time?

*Answer:* It **hangs forever**. Whenever the fork lands while the logging thread holds `log_lock`, the child's copy of the lock is locked and no thread in the child will ever unlock it. It hangs only sometimes, so tests rarely catch it.

Remedies: call only async-signal-safe functions between `fork()` and `execve()`; or use [`posix_spawn()`](https://man7.org/linux/man-pages/man3/posix_spawn.3.html), which does fork plus exec in one call (glibc builds it on `clone()` with `CLONE_VM` and `CLONE_VFORK`). [`pthread_atfork()`](https://man7.org/linux/man-pages/man3/pthread_atfork.3.html) handlers were meant to reset such state, but its manual page calls that generally too difficult.

> **key:** A process's life is fork, exec, exit, wait. Every child must be reaped by its parent or by whoever adopts it, or it stays a zombie. And in a threaded program, a forked child should do nothing but async-signal-safe calls until it execs.

**Quiz:** A server forks a child for each request and never calls `wait()`. After a few days, `fork()` starts failing even though memory is plentiful. What is the most likely cause?
A. Copy-on-write has run out of physical pages
B. The children are stuck in D state waiting on disk
C. The scheduler refuses to run more than a fixed number of runnable tasks
D. Exited children are zombies that were never reaped, and they have filled the process table

*Answer:* D. Exited children are zombies that were never reaped, and they have filled the process table. Each finished child stays a zombie, holding a process-table slot, until its parent waits for it. Nothing else frees the slot while the parent is alive. Fixes: call `waitpid()` (for example from a SIGCHLD handler), or set SIGCHLD to SIG_IGN, which on Linux stops children from becoming zombies.

**Quiz:** A service holds a database connection on file descriptor 7, then runs an untrusted helper with `fork()` plus `execve()`. Which statement is true?
A. The helper inherits fd 7, still open, unless it was marked close-on-exec, so the helper can use the connection
B. execve() closes every descriptor except 0, 1 and 2
C. fd 7 is open in the helper but refers to a fresh copy of the socket
D. The helper cannot see fd 7 because execve() gives it a new PID

*Answer:* A. The helper inherits fd 7, still open, unless it was marked close-on-exec, so the helper can use the connection. execve() keeps the PID and keeps descriptors open by default; only those marked FD_CLOEXEC are closed. Mark sensitive descriptors close-on-exec when you open them, or close them in the child before exec.

## Lesson 4: Anatomy of a context switch, step by step

A **context switch** stops the thread running on a CPU, saves enough of its state to resume it later, and resumes a different thread. You already know the trigger mechanism from limited direct execution: the kernel only gets control on a system call, an exception or an interrupt. That gives two kinds of switch:

- **Voluntary**: the thread gives up the CPU before its time slice ends, usually to wait for a resource (a read on an empty pipe, a contended lock, `sleep`).
- **Involuntary** (preemption): a higher-priority task became runnable or the thread used up its time slice, typically noticed on a timer interrupt.

The getrusage(2) page defines exactly these two counters (`ru_nvcsw` and `ru_nivcsw`: the `ru_` prefix means resource usage, and the rest abbreviates number of voluntary, or involuntary, context switches), and Linux exposes them per thread as `voluntary_ctxt_switches` and `nonvoluntary_ctxt_switches` in `/proc/PID/task/TID/status` (`/proc/PID/status` shows the main thread's). We will use them in the last lesson.

Do not confuse a context switch with a **mode switch**. A system call that does not block is only a mode switch: the same thread enters the kernel in kernel mode, does the work and returns to user mode. No other thread runs, and neither `ru_nvcsw` nor `ru_nivcsw` changes. A system call turns into a context switch only if it blocks (voluntary) or the kernel preempts the thread on its way out (involuntary).

Some calls skip even the mode switch. The [vDSO](https://man7.org/linux/man-pages/man7/vdso.7.html) (virtual dynamic shared object) is a small library the kernel maps into every process; on x86-64 it provides `clock_gettime()` and `gettimeofday()`, so asking the time becomes an ordinary function call plus a few memory reads.

> **warn:** Misconception: "every system call is a context switch." A non-blocking call stays on the same thread, so it costs a mode switch, not a context switch. Even documentation blurs this: vdso(7) calls the cost of entering the kernel "context-switch overhead". Count real switches with the counters above, not syscalls.

A switch saves state in two places. When the trap happens, A's user registers are saved on A's **kernel stack** (every thread has one, used while the kernel runs on its behalf). In OSTEP's model the **hardware** does it; on x86-64, for an interrupt, the CPU pushes the user instruction pointer, stack pointer and flags, and the kernel entry code pushes the rest. Later, the kernel's switch routine saves A's *kernel* registers and loads B's; on Linux they go on A's kernel stack and only the stack pointer is stored in A's task structure. OSTEP's Figure 6.3 shows this protocol; the figure below follows it, with Linux names added.

**Animation: A preemptive switch from thread A to thread B, and back**
1. Thread A is running user code. The timer interrupt fires, as set up by limited direct execution.
2. The hardware saves A's user registers onto A's kernel stack, switches to kernel mode and jumps to the interrupt handler.
3. A has used its slice, so the tick marks it for preemption, and on the way out of the interrupt the scheduler picks B (how Linux chooses is the next lesson). If B is in another process, the kernel also loads B's page table (on x86, a write to CR3, the page table root register).
4. switch_to pushes A's kernel registers onto A's kernel stack, stores A's stack pointer in A's task struct and loads B's. From now on the kernel is running on B's kernel stack.
5. Return-from-trap pops B's user registers off B's kernel stack and resumes B exactly where it was interrupted earlier. This was an involuntary switch for A.
6. Later B calls read() on an empty pipe. It cannot continue, so it gives up the CPU: a voluntary switch. The same save and restore steps run in the other direction.

The routine that swaps kernel stacks is short assembly, and two conventions make it readable. `rsp` is the stack pointer register, the address of the top of the current stack, and the first two function arguments arrive in `rdi` and `rsi`. In the x86-64 C calling convention Linux uses, a called function must hand back six registers (`rbx`, `rbp` and `r12` to `r15`) exactly as it found them, so callers can keep values there across a call. These are the **callee-saved** registers; any call may overwrite the rest.

**Predict:** Look at the assembly below. After `movq TASK_threadsp(%rsi), %rsp` loads B's stack pointer, the code pops six registers. Whose values do those pops restore: A's, which were just pushed, or B's?

*Answer:* **B's.** The pushes went onto A's stack; the pops read from B's stack, where B's registers were pushed the last time B itself ran this same code. The switch is the single instruction that changes `rsp`. Everything before it freezes A; everything after it thaws B. That is why the routine looks like it undoes itself but does not.

**Animation: Linux x86-64 __switch_to_asm, simplified**
1. Entered from context_switch() on A's kernel stack. Addresses are illustrative: A's stack top is 0xA000, and B saved its stack pointer at 0xAFD0 when it was last switched out.
2. Six pushes save A's callee-saved registers. Each is 8 bytes, so rsp drops by 48 bytes to 0x9FD0.
3. Save A's stack pointer into A's task struct. A is now frozen: everything needed to resume it is on its kernel stack plus this one pointer.
4. The actual switch is a single instruction: load B's saved stack pointer. The CPU is now on B's kernel stack.
5. The pops mirror the pushes, but they read B's stack, so they restore the values B pushed when it was switched out. rsp climbs back by 48 bytes to 0xB000.
6. __switch_to (C) saves A's floating-point unit (FPU) state, loads B's thread-local storage base and sets current to B. Its final ret pops B's return address, so B resumes inside its own earlier call to the scheduler.

Linux saves only the **callee-saved** registers here because `switch_to` is called like a normal function: the C calling convention already lets it clobber the others. The x86-64 path then continues in `__switch_to`, which saves A's floating-point and vector registers (the FPU state) and arranges for B's to be reloaded before B returns to user mode, loads B's thread-local storage base, and updates the per-CPU `current` pointer. OSTEP's Figure 6.4 shows the same idea in the 32-bit `swtch` routine of xv6, MIT's small Unix-like teaching operating system.

The next figure turns on the translation lookaside buffer (TLB): from OS basics, the CPU's small cache of recent virtual-to-physical page translations, valid only for the address space that filled it. It also mentions speculation mitigations. Modern CPUs execute ahead along predicted paths (speculative execution), and since the Spectre attacks of 2018 showed that one program can steer or observe another's speculation through shared predictor state, kernels can clear that state when switching between processes.

**Animation: The Linux switch path: what is skipped for threads**
1. Every switch goes through context_switch() in kernel/sched/core.c. It first deals with the address space (mm), then calls switch_to for registers and the stack.
2. Thread to thread in the same process: switch_mm_irqs_off sees the same mm already loaded and returns early. The x86 source comments: no TLB flush required.
3. Process to process: the kernel writes the new page table root into CR3, applies process-to-process speculation mitigations if enabled, and may need to flush TLB entries.
4. Switching to a kernel thread (no user memory): it borrows the previous task's address space instead of loading one, called lazy TLB mode. No page table switch at all.

> **key:** Register save and restore is the same for every switch. The difference between a thread switch and a process switch is the address space: if `next` shares `prev`'s memory, the page table stays loaded and the TLB stays valid.

**Quiz:** Two threads of the same process alternate on one CPU. Compared with two separate processes alternating, which step does the kernel skip?
A. Saving and restoring the general-purpose registers
B. Switching kernel stacks
C. Loading a new page table root (CR3 on x86) and the TLB work that comes with it
D. Running the scheduler to pick the next task

*Answer:* C. Loading a new page table root (CR3 on x86) and the TLB work that comes with it. Each thread still has its own registers and kernel stack, so those are always swapped, and the scheduler always runs. Only the address space is shared, so switch_mm finds the same mm and returns without touching CR3.

**Quiz:** A thread calls `pthread_mutex_lock` on a lock another thread holds, and it sleeps until the lock is free. How is this counted?
A. As an involuntary switch, because the thread did not want to stop
B. As a voluntary switch, because it gave up the CPU before its slice ended to wait for a resource
C. It is not a context switch, because the lock is in user space
D. As a system call but not a switch

*Answer:* B. As a voluntary switch, because it gave up the CPU before its slice ended to wait for a resource. Blocking on anything (I/O, a futex-based lock, sleep) is a voluntary switch in the getrusage sense: the thread released the CPU early. Involuntary means it was preempted while it still wanted to run.

## Lesson 5: Who runs next: run queues, CFS, EEVDF and nice

Three CPU-bound programs share one core: a build and a test run at the default priority, and a backup you started with `nice -n 5` to be polite. Who gets the core, and for how long?

OS basics answered this kind of question with round robin and MLFQ on one CPU, and the switch lesson simply said "the scheduler picks B". This lesson opens that box for Linux: what it picks, how long the winner runs, and why tasks move between CPUs.

First, [sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html): every thread has a **scheduling policy** and a static priority.

- **Real-time policies**, `SCHED_FIFO` and `SCHED_RR`, use priorities 1 (low) to 99 (high) and always beat normal threads. A runnable higher-priority thread preempts at once; `SCHED_FIFO` has no time slicing at all. By default the kernel still keeps back a small share of each CPU for normal tasks, so a runaway real-time thread cannot freeze the machine.
- **Normal policies**, `SCHED_OTHER` (called `SCHED_NORMAL` inside the kernel), `SCHED_BATCH` and `SCHED_IDLE`, all sit at static priority 0. Above both sits `SCHED_DEADLINE`, for tasks that declare a runtime, deadline and period; it preempts even `SCHED_FIFO`.

Almost every thread runs `SCHED_OTHER`, and the rest of this lesson is about how Linux shares CPUs among them.

Linux keeps **one run queue per CPU**: the kernel declares a per-CPU `struct rq` in `kernel/sched/core.c`. OSTEP calls this multi-queue scheduling. Each CPU picks from its own queue without a global lock, and a task tends to stay on one CPU, where its data is already in cache. OS basics' Ready state simply means: queued on some CPU's run queue.

The fair class began as [CFS](https://docs.kernel.org/scheduler/sched-design-CFS.html), the Completely Fair Scheduler written by kernel developer Ingo Molnar, merged in Linux 2.6.23. Its model is an ideal CPU that runs all $n$ runnable tasks at once, each at $1/n$ speed. A real CPU runs one at a time, so CFS tracks each task's **virtual runtime** (vruntime): the CPU time it has received, in nanoseconds, scaled by its weight. It always runs the task with the smallest vruntime, the one furthest behind.

Runnable tasks are kept in a red-black tree (a self-balancing binary search tree) sorted by vruntime, so the next task is simply the leftmost node.

$$
\Delta v = \Delta t \times \frac{1024}{w}
$$
*How much a task's vruntime grows when it runs for real time Δt. w is its weight; 1024 is the weight of nice 0 (from sched_prio_to_weight in kernel/sched/core.c). A nice 0 task's virtual clock runs at real speed; a lighter task's runs faster, so it gets picked less often.*

The weight comes from the **nice value**, from -20 (favoured) to 19 (least favoured), set with `nice` or `setpriority()`. On Linux it is per thread. sched(7) says each unit of nice difference is a factor of 1.25, and the comment above the kernel's weight table puts it as about 10 percent less CPU per level up. Some entries of `sched_prio_to_weight`: nice 0 is 1024, nice 1 is 820, nice 5 is 335, nice 10 is 110 and nice 19 is 15.

Runnable tasks on one CPU share it in proportion to their weights:

$$
\text{share}_i = \frac{w_i}{\sum_j w_j} \qquad \frac{1024}{1024 + 335} = 75.3\%
$$
*A nice 0 task competing with a nice 5 task gets 75.3 percent of the CPU; the nice 5 task gets 24.7.*

**Animation: CPU share of a task competing with one nice 0 task**
1. Two CPU-bound tasks, both nice 0 (weight 1024 each): 50 percent each.
2. One nice level is a factor of about 1.25 in weight: 1024 against 820, so the nice 1 task gets 820/1844 = 44.5 percent.
3. Five levels: 1024 against 335, so 335/1359 = 24.7 percent, and the nice 0 task gets 75.3.
4. The factors multiply: nice 10 (weight 110) gets 9.7 percent, nice 19 (weight 15) just 1.4 percent. Still not zero: nice 19 is not "run only when idle".

Back to the build, the tests and the backup. Weights 1024, 1024 and 335 make long-run shares of about 43, 43 and 14 percent. (That assumes all three are in the same scheduling group: with autogroup, which gives each terminal session its own group, or with separate cgroups, Linux first splits the CPU between groups, and nice only ranks threads inside a group.) The figure plays the vruntime rule out slice by slice.

**Animation: Smallest vruntime runs next: two nice 0 tasks and one nice 5**
1. Simplified model: one CPU, 3 ms slices, always run the smallest vruntime. All start at 0, so each runs once. Now build is at 3, tests at 3, backup at 9.17 (3 x 1024/335).
2. Backup's vruntime (9.17) is ahead, so build and tests alternate. Each slice adds 3 to theirs, until at 27 ms both reach 12.
3. Now backup has the smallest vruntime (9.17 against 12) and runs. In these 30 ms: build 12 ms, tests 12 ms, backup 6 ms.
4. Over a long run the shares approach the weight ratio: 1024, 1024 and 335 out of 2383, about 43, 43 and 14 percent. Real EEVDF slices are about 0.7 ms x (1 + log2 of the CPU count up to 8, rounded down), so 2.8 ms on 8 or more CPUs, and EEVDF also uses deadlines.

Since Linux 6.6 the fair class has been moving from CFS to [EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html), Earliest Eligible Virtual Deadline First, a 1995 algorithm in a version proposed in 2023 by Peter Zijlstra, a maintainer of the Linux scheduler. It keeps virtual runtime but adds two ideas:

- **Lag**: how much CPU a task is owed compared with its fair share. Only tasks with lag of zero or more are **eligible**.
- **Virtual deadline**: each task requests a slice, and its deadline is its vruntime plus that slice scaled by its weight. Among eligible tasks the earliest deadline runs.

A latency-sensitive task can ask for a shorter slice with `sched_setattr()` (since Linux 6.12). It gets an earlier deadline and runs sooner, in smaller pieces, without getting more total CPU.

$$
vd_i = v_i + r_i \times \frac{1024}{w_i}
$$
*EEVDF's virtual deadline, from update_deadline() in kernel/sched/fair.c. r is the requested slice, by default 0.7 ms x (1 + log2 of the CPU count, rounded down, counting at most 8 CPUs): 2.8 ms on 8 or more CPUs (older kernels such as 6.6 and 6.12 use 0.75 ms, so 3 ms). For a nice 5 task there, 2.8 x 1024/335 = 8.56 ms of virtual time.*

Where do involuntary switches come from? Two paths, both named in the CFS document:

1. **The tick**: on each scheduler tick, `task_tick` charges the running task for its time and, once its slice is used up and another task should go first, marks it to be preempted.
2. **Wakeups**: when a sleeping task becomes runnable (its read completed), `wakeup_preempt` checks whether it should preempt the current task. Under EEVDF a woken task with an earlier deadline can take the CPU.

Either way the preempted task records a nonvoluntary switch. With more runnable tasks than CPUs, every queue always has a contender when a slice ends.

With one queue per CPU, queues can get out of balance. OSTEP's answer is **migration**: move tasks from busy queues to idle ones, for example by **work stealing**, where a CPU low on work takes tasks from a fuller queue. Linux balances load across its per-CPU queues. The catch: a migrated task arrives cache-cold. [sched_setaffinity(2)](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html) names exactly this cost, cache invalidation when a thread stops on one CPU and resumes on another, as a reason to restrict a thread to one CPU.

**Animation: Per-CPU run queues, imbalance and migration**
1. Each CPU has its own run queue. Here CPU 0 holds three runnable tasks while CPU 1 has nothing to run: a load imbalance.
2. The load balancer moves C to CPU 1 (OSTEP calls this migration; an idle CPU taking work from a busy one is work stealing). Both CPUs are now busy.
3. But C's working data sits in caches private to CPU 0, so its first stretch on CPU 1 runs cache-cold: the indirect cost the next lesson measures.
4. Pinning C with sched_setaffinity() to CPU 0 forbids the move: C stays warm, at the price of waiting while CPU 1 could have run it.

To see the scheduler at work, measure how long runnable tasks wait. [perf sched](https://man7.org/linux/man-pages/man1/perf-sched.1.html), a subcommand of perf, the Linux performance counter tool, records scheduling events and reports, per task, runtime and delay, the time it was ready to run but kept waiting. Without perf, the second field of `/proc/PID/schedstat` is the total time the task has spent waiting on a run queue, in nanoseconds ([scheduler statistics](https://docs.kernel.org/scheduler/sched-stats.html)).

```
# record every scheduling event for 5 seconds, then summarize
perf sched record -- sleep 5
perf sched latency        # per task: runtime, avg and max delay

# one task, no perf needed: three fields
#   ns on a CPU, ns waiting on a run queue, timeslices run
cat /proc/4242/schedstat
```
*High delay with the CPU at 100 percent means more runnable tasks than CPUs. High delay with idle CPUs points at affinity or balancing.*

> **warn:** Misconception: "nice 19 means it only runs when the machine is idle." A nice 19 task still has weight 15, so against one nice 0 task it gets about 1.4 percent. For truly leftover CPU, use the `SCHED_IDLE` policy, which the CFS document describes as even weaker than nice 19.

> **key:** Linux runs, on each CPU, a task that has not had more than its weighted fair share: CFS picks the smallest vruntime; EEVDF picks, among eligible tasks (lag of zero or more), the earliest virtual deadline. Nice values set weights 1.25x apart; slices end on ticks and wakeups, and those are your involuntary switches.

**Quiz:** Two CPU-bound threads share one core: one at nice 0 (weight 1024) and one at nice 2 (weight 655). Roughly what share does the nice 0 thread get?
A. 50 percent: nice only matters when there is spare CPU
B. 90 percent: each nice level is a 10x factor
C. 100 percent: the nice 2 thread waits until the nice 0 thread blocks
D. About 61 percent: shares follow the weights

*Answer:* D. About 61 percent: shares follow the weights. 1024/1679 = 61 percent against 39 for the nice 2 thread. Each nice level is a factor of about 1.25, so two levels make about 1.56.

**Quiz:** On an 8-CPU server, `/proc/PID/schedstat` shows a worker's run-queue wait time growing almost as fast as its CPU time, and the CPUs are at 100 percent. What does that tell you?
A. The worker is often runnable but waiting for a CPU: there are more runnable threads than CPUs
B. The worker is blocked on disk I/O
C. The worker is mostly asleep on a lock
D. The counter is broken: wait time cannot grow while CPUs are busy

*Answer:* A. The worker is often runnable but waiting for a CPU: there are more runnable threads than CPUs. The second schedstat field counts time spent runnable but queued, not time sleeping. Lock waits and I/O are sleeps (S or D) and are not on a run queue. Run-queue wait growing with busy CPUs means oversubscription, the case the pool-sizing advice of the final lesson addresses.

**Quiz:** A bug puts a `SCHED_FIFO` priority 50 thread into an infinite loop that never blocks, on a machine with default settings. Why can a normal shell on the same CPU still run, slowly?
A. SCHED_FIFO threads are preempted after a 0.7 ms slice like everyone else
B. The shell's nice value outranks real-time priority
C. EEVDF gives the shell an earlier virtual deadline
D. Starvation protection: by default normal tasks are guaranteed about 5 percent of each CPU (50 ms of every 1 s)

*Answer:* D. Starvation protection: by default normal tasks are guaranteed about 5 percent of each CPU (50 ms of every 1 s). Real-time threads always beat normal ones and SCHED_FIFO has no time slice, so without a safety net the loop would starve the CPU. Older kernels reserve it with RT throttling (sched_rt_runtime_us 950,000 of 1,000,000 us, as sched(7) documents); since Linux 6.12 a fair deadline server gives normal tasks 50 ms of every 1 s on each CPU instead.

## Lesson 6: What a switch really costs: direct work and cold caches

The **direct cost** of a switch is the work the kernel does every time: enter the kernel, run the scheduler, save and restore registers, possibly load a new page table, and return. OSTEP reports measurements from 1996 made with lmbench, a suite of small operating system benchmarks by Larry McVoy and Carl Staelin: on a 200 MHz P6 (the Intel Pentium Pro generation) running Linux 1.3.37, a system call took about 4 microseconds and a context switch about 6. It adds that modern 2 to 3 GHz machines are almost an order of magnitude faster, with sub-microsecond results.

How do you measure something that short? John Ousterhout's trick, from a 1990 paper asking why operating systems were not getting faster as fast as hardware, later used by lmbench, is a **pipe ping-pong** between two processes; on a multicore machine you also pin both to the same CPU (set their CPU affinity so the kernel may run them only there), connect them with two pipes, and pass one byte back and forth. Each process blocks on `read` until the other writes, so every hop forces a switch. Li, Ding and Shen (2007) subtract the system-call work by also timing one process that writes and reads one pipe to itself, which does the same calls with no switch.

$$
c_1 = \frac{t_1}{20000} - \frac{t_2}{10000}
$$
*c1 is the direct cost of one switch: time per real hop minus time per hop of system-call work. t1: 10,000 real round trips (20,000 switches, each paired with one read and one write). t2: 10,000 simulated round trips (one read plus one write each, no switch).*

Worked example with illustrative timings: if the 10,000 real round trips take $t_1 = 120$ ms and the 10,000 simulated ones take $t_2 = 22$ ms, then each real hop costs $120\text{ ms}/20000 = 6$ microseconds, of which $22\text{ ms}/10000 = 2.2$ microseconds is the read and write. That leaves $c_1 = 3.8$ microseconds for the switch itself, which happens to be the value the paper measured.

Here is the complete program, so you can measure $c_1$ yourself. It times $t_2$ first, with one process writing and reading its own pipe, then forks the partner and times $t_1$. It prints $t_1$, $t_2$ and $c_1$ using the formula above. Your numbers will differ from the paper's 3.8 microseconds: CPU, kernel version and speculation mitigations all change them.

```
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <time.h>
#include <unistd.h>
#define N 10000

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

int main(void) {
#ifdef __linux__
    cpu_set_t one;                     /* both processes on CPU 0 */
    CPU_ZERO(&one); CPU_SET(0, &one);
    sched_setaffinity(0, sizeof one, &one);   /* inherited by fork */
#endif
    char b = 'x';
    int ab[2], ba[2], self[2];
    pipe(ab); pipe(ba); pipe(self);

    /* t2: N simulated round trips, one write + one read, no switch */
    double s = now();
    for (int i = 0; i < N; i++) {
        write(self[1], &b, 1); read(self[0], &b, 1);
    }
    double t2 = now() - s;

    /* t1: ping-pong, every read blocks until the other side writes */
    if (fork() == 0) {
        for (int i = 0; i < N; i++) {
            read(ab[0], &b, 1); write(ba[1], &b, 1);
        }
        _exit(0);
    }
    s = now();
    for (int i = 0; i < N; i++) {
        write(ab[1], &b, 1); read(ba[0], &b, 1);
    }
    double t1 = now() - s;

    printf("t1 = %.1f ms, t2 = %.1f ms\n", t1 * 1e3, t2 * 1e3);
    printf("c1 = %.2f us per switch\n", (t1 / (2.0 * N) - t2 / N) * 1e6);
    return 0;
}
```
*The whole benchmark (Linux; compile with cc -O2 pingpong.c -o pingpong). Both processes are pinned to CPU 0, so every hop is a real switch there. The child inherits the affinity mask through fork.*

To confirm that each hop really is one switch, count with perf (met in the scheduler lesson). `perf stat` runs a command and prints event counts; `context-switches` and `cpu-migrations` are software events the kernel counts for it (the child is counted too, since perf follows forked children by default):

```
perf stat -e context-switches,cpu-migrations ./pingpong
```

**Predict:** Before you run it: roughly how many context switches and CPU migrations should `perf stat` report for `pingpong`?

*Answer:* About **20,000 context switches**: 10,000 round trips of 2 hops, each hop a blocking `read` that hands the CPU to the other process, plus a handful from start-up and exit. The $t_2$ loop adds none, because its reads never block. **CPU migrations** should be near 0, since both processes are pinned to CPU 0. Remove the pinning and the processes may land on different CPUs: then you are timing cross-CPU wakeups instead of switches on one CPU, which is why this benchmark, like Li et al.'s, pins both processes.

The bigger cost is **indirect**. The incoming thread finds caches, TLB and branch predictors (tables that remember which way recent branches went) full of the previous thread's state, so its first stretch of work runs slowly while it refills them. Li et al. measured the **total** cost $c_2$ by having each process sweep an array between switches, and estimate the indirect part as $c_2 - c_1$. The caches in the figure are the L1 and L2 caches, small fast memories beside the core (L2 is the second, larger and slower level). Sweeping in order also lets the prefetcher help: hardware that spots a regular access pattern and loads the next cache lines before they are asked for.

**Animation: Cost per switch measured by Li, Ding and Shen (2007)**
1. Direct cost with processes that touch no data: 3.8 microseconds on a 2.0 GHz Xeon running Linux 2.6.17.
2. Each process now sweeps an array between switches. While everything fits in the 512 KB L2 cache, the total stays between 4.2 and 8.7 microseconds.
3. Arrays of 256 KB to 512 KB: one process alone fits in L2 but the two together do not, so each switch means refilling the cache. Cost rises from 38.6 to 203.2 microseconds.
4. Arrays too big for the cache, swept with a 128-byte stride that defeats the prefetcher: a mean of 825.3 microseconds per switch (8-byte stride: 116.5). Direct cost is now under 1 percent.

> **warn:** Misconception: "a context switch costs a few microseconds, so it does not matter." That is the direct cost on an idle cache. Li et al. found the total ranged from several microseconds to more than a thousand, depending on working set size and access pattern. Benchmarks that touch no data hide the part that hurts.

The TLB is a special case of the same problem. Translations cached for one address space are meaningless for another. OSTEP describes two fixes: **flush the TLB** on every process switch, or tag each entry with an **address space identifier (ASID)** so entries from several processes coexist. Threads of one process share an address space, so switching between them needs neither.

**Animation: Why tagged TLB entries survive a process switch**
1. P1 runs and its virtual page 10 maps to physical frame 100 (OSTEP's example). The TLB caches that translation.
2. Switch to P2, whose page 10 maps to frame 170. With untagged entries the TLB cannot tell whose 10 is whose, so the switch flushes it. P2 starts by missing.
3. P2 walks its page table and refills. When P1 runs again it will miss on everything it used before: that refill work is part of the switch's real cost.
4. Now with address space identifiers. Each entry carries the ASID of its owner, so both translations of page 10 can live in the TLB at once and nothing is flushed.
5. Back to P1 (ASID 1): its lookup of page 10 matches entry 0 and hits immediately. On x86 the hardware tag is the PCID, described next.

On x86 the tag is the **PCID**, a 12-bit number stored with each TLB entry. Rather than giving every process a permanent tag, Linux keeps a small per-CPU array caching the last few address spaces that ran there (6, set by `TLB_NR_DYN_ASIDS` in `arch/x86/include/asm/tlbflush.h`), so switching back to a recently run process can skip the flush. Process switches can also trigger speculative-execution mitigations that thread switches skip, which widens the gap further.

**Predict:** A service handles 10,000 requests per second on one core, and each request moves between two threads via a queue, causing 2 switches, and each thread sweeps its own 256 KB array, so together they overflow a 512 KB cache as in Li et al.'s test. If each switch costs 3.8 microseconds directly plus a cache refill that brings the total to about 38.6 microseconds, how much of the core goes to switching?

*Answer:* $20{,}000$ switches per second $\times$ $38.6$ microseconds $= 0.772$ seconds per second, so about **77 percent** of the core. Counting only the 3.8 microsecond direct cost would suggest 7.6 percent. Handing every request between threads is a design choice with a real price.

**Animation: Share of a core lost to switching**
1. Simplified model: lost fraction = switches per second x cost per switch. At 10,000 switches per second, 3.8 microseconds each costs 3.8 percent of a core.
2. With a cache refill of the size measured for 256 KB working sets (38.6 microseconds total), the same 10,000 switches per second cost 38.6 percent.
3. With 203.2 microseconds per switch, even 1,000 switches per second cost 20.3 percent. The indirect cost, not the register save, decides whether switching hurts.

**Quiz:** You benchmark a context switch with a ping-pong of two processes that touch no memory, and get 2 microseconds. Your real service switches 5,000 times a second between processes with 400 KB working sets on a CPU with a 512 KB cache. What should you expect?
A. About 1 percent overhead, since 5,000 x 2 us = 10 ms per second
B. No overhead, since the working sets fit in cache
C. Noticeably more than 1 percent, because each switch also refills cache the other process evicted, and the benchmark measured none of that
D. Less than 1 percent, because larger working sets amortize the switch

*Answer:* C. Noticeably more than 1 percent, because each switch also refills cache the other process evicted, and the benchmark measured none of that. Two 400 KB working sets do not fit in a 512 KB cache together, the regime where Li et al. saw tens to hundreds of microseconds per switch. The empty ping-pong measures only the direct cost.

**Quiz:** Why is switching between two threads of the same process usually cheaper than between two processes, even though both save and restore the same registers?
A. Threads have fewer registers
B. The address space stays loaded, so there is no page table switch, no TLB flush and the shared code and data may still be in cache
C. The kernel does not run the scheduler for threads
D. Thread switches happen entirely in user space on Linux

*Answer:* B. The address space stays loaded, so there is no page table switch, no TLB flush and the shared code and data may still be in cache. With NPTL's 1:1 model the kernel schedules threads like any task, so the scheduler and register work are the same. The saving is the address space: no CR3 write, valid TLB entries, and shared data that may still be warm.

## Lesson 7: Counting switches and designing around them

You cannot optimize what you do not count. Linux keeps two counters per thread: `/proc/PID/task/TID/status` shows each thread's, and `/proc/PID/status` shows the main thread's only, and `getrusage()` reports the same split for the whole process:

```
# shell: the grep process reports its own counters
grep ctxt /proc/self/status
# prints two lines of the form
#   voluntary_ctxt_switches:     N
#   nonvoluntary_ctxt_switches:  M

# per thread of a running process (PID 4242):
grep ctxt /proc/4242/task/*/status

/* from inside a program */
struct rusage ru;
getrusage(RUSAGE_SELF, &ru);
printf("voluntary %ld involuntary %ld\n", ru.ru_nvcsw, ru.ru_nivcsw);
```
*ru_nvcsw counts voluntary switches, ru_nivcsw involuntary ones.*

The two counters point at different problems:

- **Many involuntary switches**: threads are being preempted while they still want to run, so there are more runnable threads than cores. As the scheduler lesson showed, each CPU's run queue then always holds a contender, and the running thread is preempted whenever its slice ends or a woken thread should go first. Check whether CPU-bound work is spread over far more threads than cores, or whether noisy neighbours (other busy workloads on the same machine) compete for its CPUs. In a container, also check the CPU quota: a cgroup that uses up its quota is throttled until the next period ([CFS bandwidth control](https://docs.kernel.org/scheduler/sched-bwc.html)).
- **Many voluntary switches**: threads keep blocking. That is healthy for I/O, but a high rate on CPU-bound code often means lock contention or fine-grained handoffs between threads through queues.

**Animation: Same work, different numbers of threads, on two cores**
1. Four CPU-bound jobs of 6 ms each, run by a pool of 2 worker threads (one per core) taking jobs from a queue. Jobs finish at 6, 12, 6 and 12 ms: mean 9 ms, zero switches between workers.
2. One thread per job instead, with a 3 ms time slice (simplified round robin). Each core switches 3 times, but the third is T1 or T3 finishing: 4 involuntary switches in all. Jobs finish at 9, 12, 9 and 12 ms: mean 10.5 ms. Same total work, later answers.
3. At ms-scale slices the direct cost is tiny (3 switches x 3.8 us is under 0.1 percent of 12 ms). The real losses are later completions and, if working sets collide in cache, refill time after each switch.
4. Where switches pay off: T1 computes 2 ms, then blocks on a 4 ms disk read. The voluntary switch lets T2 use the core meanwhile, so the core never idles.

> **warn:** Misconception: "more threads means more parallelism." Parallelism is capped by the number of cores. Past that, extra CPU-bound threads only take turns: they add involuntary switches, push answers later, and make threads evict each other's cache. Extra threads help only when they spend time blocked, as in the I/O scene.

Common designs follow from the cost model:

1. **Size CPU pools to cores.** A worker pool with about one thread per core keeps involuntary switches near zero for CPU-bound work.
2. **Do not hand off per item.** Passing every request between threads costs two switches each; batching, or letting one thread carry a request to completion, removes them.
3. **Multiplex I/O on few threads.** Event loops let one thread wait for thousands of sockets: `epoll` is the Linux call that reports which of many file descriptors are ready, and `io_uring` passes I/O requests and completions through rings of memory shared with the kernel. Either way, blocking does not require one thread per connection.
4. **Pin threads** with `sched_setaffinity()`, which sets the CPUs a thread may run on, when cache warmth matters; context-switch benchmarks such as the ping-pong of the previous lesson also keep both processes on one CPU, but for another reason: so every hop is a real switch on that CPU.

Some runtimes go further and switch in user space. A goroutine is a function running concurrently under the Go runtime, with its own small stack that the runtime, not the kernel, saves and restores. Go's scheduler multiplexes many goroutines (G) onto worker threads (M, for machine), each needing a processor slot (P) to run Go code, as the comment at the top of [runtime/proc.go](https://github.com/golang/go/blob/master/src/runtime/proc.go) describes. Switching goroutines on the same thread needs no kernel entry, so the direct cost shrinks. The indirect cost does not vanish: a different goroutine still brings different data into the cache.

What does a user-space switch look like? The C library's [ucontext functions](https://man7.org/linux/man-pages/man3/makecontext.3.html) show it in a few lines. `makecontext()` prepares a context that will run a function on a stack you allocate, and `swapcontext(&from, &to)` saves the current registers into `from` and loads `to`: the same job as `__switch_to_asm`, but done by a library call inside one kernel thread. (POSIX dropped these functions in 2008, recommending threads instead, but glibc still provides them, and they show the mechanism plainly.)

**Animation: A user-space switch with swapcontext**
1. main prepares a second context: its own 16 KiB stack, the function to run, and uc_link, where to go when that function returns.
2. swapcontext saves main's registers in main_ctx and loads co_ctx. The coroutine starts on its own stack. glibc makes one quick system call to swap the signal mask, but the kernel never switches threads.
3. The coroutine yields: it saves itself in co_ctx and resumes main right after main's swapcontext call.
4. main switches back. The coroutine resumes after its own swapcontext, prints, and returns; uc_link sends control back to main.
5. Real output of this program. The kernel saw one thread the whole time, so these switches never appear in voluntary_ctxt_switches.

**Predict:** Two coroutines run on one kernel thread with swapcontext. Coroutine A calls a blocking `read()` on a socket with no data. What happens to coroutine B? And in Go, if goroutine G1 makes a blocking system call, what happens to the other goroutines that were sharing its thread's P?

*Answer:* **B stops too.** The kernel knows only the one thread, and that thread is asleep in `read()`, so no coroutine on it can run until the read returns. The kernel cannot see user-space switches, so coroutine libraries pair them with non-blocking I/O and an event loop.

**Go keeps going.** The M (thread) stays blocked in the call, but the runtime's monitor thread, sysmon, retakes a P stuck in a system call for over one of its ticks (at least 20 microseconds) and hands it to another M (`handoffp` in runtime/proc.go). Network I/O avoids the problem altogether: Go's network poller (epoll on Linux, kqueue on BSD and macOS) parks a goroutine waiting on a socket without blocking a thread.

> **key:** The one number to remember is not the microseconds of a single switch but **switches per second times total cost per switch**, where total includes the cache and TLB refill when working sets collide. Keep CPU-bound threads near the core count, and reserve extra threads or async I/O for work that actually waits.

**Quiz:** A CPU-bound image service runs 64 worker threads on an 8-core machine. `nonvoluntary_ctxt_switches` climbs by thousands per second per thread, and p99 latency (the time that 99 percent of requests finish within) is high even though CPU is at 100 percent. What is the best first change?
A. Add more worker threads so each request is more likely to find one free
B. Cut the pool to about 8 workers and queue requests, so each runs to completion on a core
C. Raise the time slice so involuntary switches become voluntary
D. Move the workers into separate processes for isolation

*Answer:* B. Cut the pool to about 8 workers and queue requests, so each runs to completion on a core. There are 8 times more runnable threads than cores, so threads keep preempting each other: high involuntary counts and late completions, as in the timeline. A core-sized pool with a queue removes most switches. Processes would make each switch more expensive, not rarer.

**Quiz:** A logging thread receives each log line from 16 worker threads through a mutex-protected queue and is woken for every line. At 200,000 lines per second, `voluntary_ctxt_switches` on the logger is enormous. Which fix targets the cause?
A. Give the logger a higher scheduling priority
B. Use more logging threads, one per worker
C. Batch: let workers append to a buffer and wake the logger once per batch (or every few milliseconds) instead of per line
D. Pin the logger to core 0

*Answer:* C. Batch: let workers append to a buffer and wake the logger once per batch (or every few milliseconds) instead of per line. Each line wakes the logger, which handles it and sleeps again: one voluntary switch per line on the logger, plus wakeup work for the workers. Batching turns 200,000 handoffs into a few hundred. More logging threads multiply the switches, and priority or pinning do not change how often they happen.

**Quiz:** Which workload benefits most from running more threads than cores?
A. Matrix multiplication that never blocks
B. A crawler where each request spends 95 percent of its time waiting on the network
C. A compression job reading from a RAM disk
D. A tight spin loop measuring time

*Answer:* B. A crawler where each request spends 95 percent of its time waiting on the network. Threads that mostly wait free the core through voluntary switches, so extra threads overlap waiting with useful work. CPU-bound jobs gain nothing beyond the core count. (An event loop is the other way to get the same overlap with fewer threads.)

## Sources

- [OSTEP ch. 6: Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf)
- [OSTEP ch. 26: Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)
- [OSTEP ch. 19: Paging: Faster Translations (TLBs)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf)
- [OSTEP ch. 23: Complete Virtual Memory Systems (copy-on-write)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-complete.pdf)
- [Li, Ding, Shen: Quantifying the Cost of Context Switch (ExpCS 2007)](https://www.usenix.org/legacy/events/expcs07/papers/2-li.pdf)
- [clone(2) Linux manual page](https://man7.org/linux/man-pages/man2/clone.2.html)
- [pthreads(7) Linux manual page](https://man7.org/linux/man-pages/man7/pthreads.7.html)
- [fork(2) Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html)
- [getrusage(2) Linux manual page](https://man7.org/linux/man-pages/man2/getrusage.2.html)
- [Linux source: kernel/sched/core.c (context_switch)](https://github.com/torvalds/linux/blob/master/kernel/sched/core.c)
- [Linux source: arch/x86/mm/tlb.c (switch_mm_irqs_off, PCID)](https://github.com/torvalds/linux/blob/master/arch/x86/mm/tlb.c)
- [glibc source: nptl/pthread_create.c](https://github.com/bminor/glibc/blob/master/nptl/pthread_create.c)
- [wait(2) Linux manual page (zombies, reaping)](https://man7.org/linux/man-pages/man2/wait.2.html)
- [execve(2) Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html)
- [proc_pid_stat(5) Linux manual page (task states)](https://man7.org/linux/man-pages/man5/proc_pid_stat.5.html)
- [PR_SET_CHILD_SUBREAPER(2const) Linux manual page](https://man7.org/linux/man-pages/man2/PR_SET_CHILD_SUBREAPER.2const.html)
- [signal(7) Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html)
- [sched(7) Linux manual page](https://man7.org/linux/man-pages/man7/sched.7.html)
- [Linux kernel docs: CFS Scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html)
- [Linux kernel docs: EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html)
- [Linux source: kernel/sched/fair.c (vruntime, EEVDF deadline)](https://github.com/torvalds/linux/blob/master/kernel/sched/fair.c)
- [OSTEP ch. 10: Multiprocessor Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf)
- [sched_setaffinity(2) Linux manual page](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html)
- [vdso(7) Linux manual page](https://man7.org/linux/man-pages/man7/vdso.7.html)
