# eBPF tracing with bpftrace: probes, verifier, maps

How eBPF runs verified programs at kernel and user hooks, and how bpftrace uses them: probe types, uprobes and USDT, the verifier, maps, real scripts, measured overhead and the bcc toolbox.

Performance · Advanced · 8 lessons · about 115 minutes · https://devdump.katkode.com/courses/ebpf-bpftrace

Why it matters: bpftrace probes syscalls and kernel functions, extending perf-style tracing.

Prerequisites: [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md), [perf and flame graphs](https://devdump.katkode.com/courses/perf-flame-graphs.md)

## What you will learn

- Explain how a bpftrace one-liner becomes verified, JIT-compiled eBPF attached to a kernel hook
- Choose between tracepoints, kprobes, fentry/fexit, uprobes, USDT and profile for stability, context and cost
- Explain how a uprobe traps into the kernel and why one on a hot user function costs far more than a kernel probe
- Predict whether the verifier accepts a program: null checks, initialized registers, bounded loops, 1M limit
- Compute hist() power-of-2 buckets and time calls with the @start[tid] pattern
- Write a multi-probe bpftrace script with per-thread state, per-second output, typed struct reads and parameters
- Estimate overhead as event rate x cost per event, and measure the cost with bpf_stats_enabled and bpftool
- Diagnose slow reads with biolatency, ext4slower and runqlat, and tell run queue latency from off-CPU time

## Lesson 1: Why run your tracing logic inside the kernel

Suppose a production database box has sudden latency spikes and you suspect slow file reads. You want to know **which process** is reading, **how long each read takes**, and **how the latencies are distributed**, right now, without restarting anything.

Recall from perf-flame-graphs that `perf record` samples or records events into a buffer, and the analysis happens later in user space. That works well for CPU profiles, but a question like "time every `read` per process and give me a histogram" needs custom logic that runs at the moment each event happens.

The obvious tools all have a catch:

- **strace** uses ptrace (a system call that lets one process stop another, read its registers and memory, and resume it) and stops the traced process on system calls so a separate tracer process can inspect them. Its own man page warns that a traced process runs more slowly.
- **Adding printk to the kernel** (printk is the kernel's own print function, which writes to the kernel log) means patching, rebuilding and rebooting, which is exactly what you cannot do on the box that is misbehaving.
- **A custom kernel module** (code loaded into the running kernel with full kernel privileges) can run code at any point, but one bug (a bad pointer, an endless loop) crashes or hangs the whole machine.

What you want is the module's power with a guarantee that your code cannot break the kernel.

**eBPF** provides that. An eBPF program is a small program, written as bytecode for a simple virtual instruction set, that the kernel runs when an event (a *hook*) fires: a system call, a kernel function entry, a tracepoint (a fixed hook that kernel developers placed in the source), a timer. Before it is attached, the kernel's **verifier** proves the program is safe: it terminates, never reads an uninitialized register and never touches memory out of bounds. A **JIT** (just-in-time) compiler then translates the bytecode into native machine code, so it runs at near native speed.

Programs keep state in **maps**: kernel data structures (hash tables, arrays, per-CPU variants with one private copy per CPU, ring buffers) that both the eBPF program and user space can read and write. The name once stood for extended Berkeley Packet Filter: classic BPF was a tiny in-kernel language for filtering network packets, and Linux extended it into a general-purpose instruction set. Today eBPF is treated as a standalone name.

**bpftrace** is a high-level tracing language on top of eBPF, inspired by awk, C, DTrace and SystemTap. Of these, awk is the Unix text tool whose `pattern { action }` shape bpftrace borrows, and DTrace (from Solaris) and SystemTap (for Linux) are older tracers with their own scripting languages. You write a probe (the event to hook), an optional filter (a condition) and an action (the code to run). bpftrace compiles it with LLVM, the compiler framework behind clang, into eBPF bytecode and loads it through libbpf, the kernel project's C library for loading eBPF programs and creating maps:

- `probe /filter/ { action }`
- `@name[key]` is a **map**; functions like `count()` and `hist()` say how the map is filled.
- When bpftrace exits (for example on Ctrl-C) it prints every map by default.

```
# count system calls per process name, print on Ctrl-C
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# trace file opens as they happen
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args.filename)); }'
```
*Two one-liners from the official bpftrace tutorial. comm is the current process name; args holds the tracepoint's arguments.*

**Animation: From a one-liner to code running inside the kernel**
1. In user space, bpftrace parses your script and uses LLVM to emit eBPF bytecode. Nothing has touched the kernel yet.
2. The bytecode is handed to the kernel with the bpf() system call. The verifier walks every possible path through the program before anything runs.
3. If any path could loop forever, read uninitialized memory or go out of bounds, the load is refused and you get the verifier's log. Your program's bugs never reach the kernel.
4. A program that passes is JIT-compiled to the CPU's instruction set and attached to its hook. From now on it runs every time the event fires.
5. Each run updates maps inside the kernel. When you press Ctrl-C, bpftrace reads the maps through the bpf() system call and prints them.

**Animation: 1,000 reads: printf per event versus a count() map**
1. With printf, every event is copied out to user space and bpftrace formats a line for it. The formatting happens in user space, per event.
2. The other 999 reads each send their own record. At high event rates this per-event traffic is what makes tracing expensive, and records can be dropped if user space falls behind.
3. With @[comm] = count(), the same 1,000 events only increment a counter inside the kernel. Nothing crosses to user space per event.
4. At exit, bpftrace reads the finished summary once. 1,000 events became one small map read: this is why bpftrace prefers aggregating in maps.

> **key:** eBPF lets you run your own logic at the moment an event happens, inside the kernel, with a load-time proof that it cannot crash or hang the machine. bpftrace makes that a one-liner: probe, optional filter, action, and maps that summarize in the kernel.

> **warn:** The verifier is a **safety** check, not a security review. It proves your program cannot crash or hang the kernel; it does not judge what the program observes. That is why loading tracing programs requires root, or both the CAP_BPF and CAP_PERFMON capabilities (slices of root's privilege granted on their own: CAP_BPF for loading BPF programs and maps, CAP_PERFMON for tracing). Kernel lockdown mode restricts BPF and kprobes, so tracing can fail even as root.

**Quiz:** Why is a kernel module a poor way to add ad hoc tracing to a production machine, compared with an eBPF program?
A. A module cannot read kernel function arguments
B. Nothing checks the module's code before it runs, so one bad pointer or endless loop can crash or hang the whole machine
C. Modules can only be loaded at boot time
D. Modules run in user space and are therefore slow

*Answer:* B. Nothing checks the module's code before it runs, so one bad pointer or endless loop can crash or hang the whole machine. Modules run arbitrary native code in the kernel with no load-time safety proof. eBPF programs are verified first (termination, initialized registers, in-bounds memory) and only then JIT-compiled and attached.

**Quiz:** You need per-process counts of 2 million syscalls per second. Which bpftrace action is cheapest?
A. printf the process name on every event and count lines with sort and uniq -c
B. Write each event to a file with system()
C. They cost the same, since all run in the kernel
D. @[comm] = count(), printed once at exit

*Answer:* D. @[comm] = count(), printed once at exit. count() updates a map inside the kernel, so nothing crosses to user space per event. printf sends a record per event that user space must read and format, which is far more work at millions of events per second.

## Lesson 2: Probes: kprobes, tracepoints, fentry, uprobes and profile

A **probe** is a named instrumentation point. In bpftrace it is written `provider:options`, for example `kprobe:vfs_read` or `tracepoint:syscalls:sys_enter_openat`. `bpftrace -l 'pattern'` lists probes and accepts wildcards, where a star matches any run of characters and a question mark matches one character; `bpftrace -lv` also shows each probe's arguments.

Probe types differ on two axes: **where** they attach (kernel or user code, a function or a fixed marker, or a timer) and **how stable** they are across software versions. The names say where: a kprobe is a kernel probe and a uprobe a user-space probe, fentry and fexit fire at function entry and exit, and usdt stands for user statically defined tracing, markers compiled into a program. BTF, the BPF Type Format, is the kernel's built-in description of its own types, which lets probes read arguments by name.

**Animation: Where each probe type attaches**
1. Kernel dynamic tracing: a kprobe can attach to almost any kernel function at runtime. Powerful, but the function names and arguments are internal details that change between kernel versions.
2. fentry and fexit also attach to kernel functions, through a BPF trampoline (a generated stub that calls your program) and BTF (the kernel's built-in type info), so args are typed, and fexit still sees them on return.
3. Kernel static tracing: tracepoints are hooks compiled into the kernel source by its developers. They are the preferred choice because their interface is meant to stay stable.
4. The same split exists in user space: uprobes attach to any function in a binary or library, while usdt probes are static markers the developers built in. The next lesson covers both.
5. Finally, profile fires on every CPU at a fixed rate (sampling, like perf), and interval fires on one CPU for periodic output or timeouts.

**How a kprobe works.** When a kprobe is registered, the kernel copies the probed instruction and overwrites its first byte(s) with a breakpoint instruction (`int3` on x86). When a CPU reaches it, it traps; the kprobes code runs the attached handler (here, your eBPF program), single-steps the saved copy of the original instruction (runs just that one instruction, then regains control), then resumes after the probe point.

On x86 kernels built with `CONFIG_OPTPROBES`, many kprobes are later **optimized**: the breakpoint is replaced with a jump, which avoids the trap and lowers the cost per hit. Here, ftrace is the kernel's built-in function tracer: the compiler puts a tiny call at the start of each traceable function, which the kernel turns into a no-op at boot and patches back into a call when tracing is switched on. So a kprobe on a function's first instruction (like `kprobe:vfs_read`) is usually ftrace-based on x86: it uses the function's ftrace call site, with no breakpoint. The breakpoint path below is the general mechanism.

**Animation: One hit on kprobe:vfs_read, then kretprobe on return**
1. At attach time, kprobes saves a copy of vfs_read's first instruction and writes a breakpoint over it. The running kernel is patched in memory, with no reboot.
2. A thread calls vfs_read. The CPU executes the breakpoint and traps, saving the registers, which is where arg0, arg1 and so on come from.
3. kprobes runs the attached eBPF program with the saved registers as its context. Your filter and action execute here, on the same CPU, in the thread's context.
4. kprobes single-steps its copy of the original instruction and resumes vfs_read. Stepping a copy avoids removing the breakpoint, so other CPUs never slip past it.
5. A kretprobe swaps the return address at entry for a trampoline. When vfs_read returns, the trampoline fires the return handler (retval is available), then jumps to the real caller.

**Arguments and context.** For `kprobe`, and `uprobe` without debug info, you read raw arguments as `arg0`, `arg1`, ... taken from CPU registers (each an int64 you may need to cast). For `tracepoint`, `rawtracepoint` (the same tracepoints attached at a lower level, skipping the step that copies arguments into a formatted record), `fentry` and `fexit`, arguments come as a typed `args` struct. `retval` holds the return value in `kretprobe` and `uretprobe` (the return versions of kprobe and uprobe) and in `fexit`. Useful builtins: `pid`, `tid`, `comm` (process name), `nsecs` (nanoseconds since the machine booted), `kstack` and `ustack` (stack traces).

The builtins describe **whichever thread is on the CPU when the probe fires**, which is not always the thread you care about.

> **warn:** Probe context matters. `tracepoint:block:block_rq_issue` often fires in the context of the process that issued the I/O, but it can also fire from kernel context (for example readahead, where the kernel reads file pages before anyone asks for them), so `comm` and `pid` may not name the application you expect.

```
# stable: syscall tracepoint, typed args
bpftrace -e 'tracepoint:syscalls:sys_exit_read /pid == 18644/ { @bytes = hist(args.ret); }'

# dynamic: any kernel function, raw return value
bpftrace -e 'kretprobe:vfs_read { @bytes = lhist(retval, 0, 2000, 200); }'

# sampling: kernel stacks at 99 Hz on every CPU (flame graph input)
bpftrace -e 'profile:hz:99 { @[kstack] = count(); }'
```
*Adapted from the bpftrace one-liner tutorial. /pid == 18644/ is a filter: the action runs only when it is true.*

**Which kernel probe to choose.** The same kernel event can often be reached four ways:

- **tracepoint**: a stable hook with fixed, documented arguments. Use it whenever one exists for your question.
- **rawtracepoint**: the same hooks, but the program receives the raw arguments; bpftrace's docs give performance as the reason to prefer it, and its `args` differ from the tracepoint's.
- **fentry / fexit**: a BPF trampoline instead of a breakpoint, with near zero overhead per bpftrace's docs, typed `args` from BTF, and args and `retval` together in fexit. Needs a kernel with BTF, and attaches only at function entry and exit.
- **kprobe / kretprobe**: any function, even an offset inside one (`kprobe:fn+offset`), on kernels without BTF too, but with raw int64 arguments and an unstable target.

Rule of thumb: a tracepoint when one exists; otherwise fentry/fexit, falling back to kprobe on kernels without BTF.

```
# kprobe: arguments are raw int64 registers, so cast to the struct type first
bpftrace -e 'kprobe:vfs_open { printf("open path: %s\n", str(((struct path *)arg0).dentry.d_name.name)); }'

# fexit: typed args and the return value in one probe
bpftrace -e 'fexit:fget { printf("fd %d name %s\n", args.fd, str(retval.f_path.dentry.d_name.name)); }'

# documented fexit output
# fd 3 name ld.so.cache
# fd 3 name libselinux.so.1
```
*Both from the bpftrace language reference. With BTF, every kernel struct is known, and `.` on a pointer dereferences it (the C-style `->` is an alias).*

**profile and flame graphs.** The output of `profile:hz:99 { @[kstack] = count(); }` is a count for each distinct kernel stack, which is exactly the input a CPU flame graph is drawn from. Folding those stacks, reading the graph, and off-CPU analysis (where blocked time goes) are taught in perf-flame-graphs; for blocked time see its lesson "Off-CPU flame graphs: where blocked time goes".

**Quiz:** You are writing a script that teammates will run for years across kernel upgrades. It counts file opens per process. Which probe should you choose first?
A. kprobe:do_sys_openat2, because kprobes can reach any function
B. uprobe on libc's open wrapper
C. tracepoint:syscalls:sys_enter_openat, because tracepoints are stable interfaces in the kernel source
D. profile:hz:99, because sampling has the lowest overhead

*Answer:* C. tracepoint:syscalls:sys_enter_openat, because tracepoints are stable interfaces in the kernel source. Tracepoints are placed by kernel developers and meant to keep a stable interface. Internal function names that kprobes target can be renamed or change arguments between versions. A libc uprobe misses programs that make the syscall directly, and sampling would miss most opens.

**Quiz:** In a kretprobe on a function, you try to print arg0 to see which file descriptor was passed in. What goes wrong, and what fixes it?
A. Arguments are not available at return in a kretprobe; save them in a map keyed by tid at entry, or use fexit, which still has args
B. Nothing; arg0 is preserved for kretprobe
C. kretprobes cannot access any data at all; use printf instead
D. You must cast arg0 to a pointer first

*Answer:* A. Arguments are not available at return in a kretprobe; save them in a map keyed by tid at entry, or use fexit, which still has args. A kretprobe only has retval: argument registers may have been overwritten by the time the function returns. Save what you need at entry, keyed by tid, or use fexit, whose args remain available on return.

## Lesson 3: Tracing user space: uprobes, USDT and user stacks

Some requests to a service stall for 80 ms, and you suspect DNS. Kernel probes see the socket system calls a lookup makes, but not which host name the program asked for or how long the whole library call took. That lives in user space, inside libc's `getaddrinfo` function. A **uprobe** (user-space probe) puts a probe on that function.

The bpftrace tool `gethostlatency.bt` does exactly this. Its documented output shows a first lookup of `www.netflix.com` by curl taking 81 ms and a second one 17 ms, which its author reads as caching. This lesson explains how such probes attach, what they cost, how to read user strings and stacks, and the static alternative, USDT.

**How a uprobe attaches.** The kernel registers a uprobe against a **file**, not a process: an inode (the kernel's object for a file on disk) plus the byte offset of the probed instruction in that file. bpftrace turns `uprobe:libc:malloc` into that pair by finding the library through `/etc/ld.so.cache` and the symbol's offset in the ELF file (ELF is the executable format on Linux); the raw tracefs interface (the kernel's tracing control files, usually under /sys/kernel/tracing) instead makes you compute the offset yourself.

Because the probe belongs to the file, every process that maps that binary or library hits it, including ones started later. In each process, the kernel breaks copy-on-write (gives the process its own private copy of the code page), writes a breakpoint instruction over the probed instruction in that copy, and keeps the original instruction to run later from a small execute-out-of-line area.

**Animation: One uprobe hit, then one kprobe hit for contrast**
1. The thread runs malloc in user mode and reaches the breakpoint the kernel wrote into its copy of the libc page. The CPU traps: it switches from user mode to kernel mode.
2. The trap handler finds the uprobe registered for this file and offset and runs the attached BPF program with the saved user registers as its context (arg0 is malloc's size).
3. The displaced original instruction still has to run. Simplified: the kernel emulates it or single-steps a copy in the out-of-line area, then returns to user mode after the probe point.
4. A kprobe or fentry on a kernel function fires while the CPU is already in kernel mode: no switch out of user mode and back. That missing round trip is most of why uprobes cost more per hit.

**What a hit costs.** When Andrii Nakryiko added uprobe benchmarks to the kernel's BPF selftests in 2021, the commit reported, on Nakryiko's development machine, about **1.4 microseconds per uprobe hit** and about 2 microseconds per uretprobe hit (the return version). Probing a no-op instruction was cheaper: about 0.56 and 1.13 microseconds. For comparison, a very low-overhead system call with nothing attached ran 4.83 million times per second, about 0.21 microseconds each. Even the cheaper no-op uprobe cost about 2.7 times that plain kernel round trip, and an ordinary uprobe about 6.6 times.

These are one machine's numbers on a 2021 kernel; measure your own (the overhead lesson shows how). The shape is what matters: a uprobe pays a mode switch on every hit.

**Animation: Per-hit cost, kernel BPF selftest bench (2021)**
1. Computed as 1 / (hits per second) from the commit's figures: 4.83M, 1.798M, 0.883M, 0.729M and 0.508M per second. Every uprobe variant costs more than a whole system call.

$$
\text{CPU share} = r \cdot c = 10^{6}\ \text{calls/s} \times 1.4\ \mu\text{s} = 1.4\ \text{CPUs}
$$
*The overhead lesson's rate x cost model applied to a uprobe on malloc in a service making a million allocations per second: more than a whole CPU, so the service itself slows down. Even 100,000 calls per second would cost 14% of a CPU.*

**Arguments, return values and strings.** In a uprobe, `arg0`, `arg1`, ... are the argument registers as int64 values. If the binary carries DWARF debug information (the compiler's description of types and functions), `args` gives typed arguments instead: `bpftrace -lv 'uprobe:/bin/bash:rl_set_prompt'` lists `const char* prompt`. In a uretprobe, `retval` is the return value. For C++ methods, bpftrace's docs warn that `arg0` may be the hidden `this` pointer, shifting the real arguments by one.

`str(arg0)` copies a string out of user memory with the `bpf_probe_read_user_str` helper. The kernel performs that copy with **page faults disabled** (kernel/trace/bpf_trace.c and mm/maccess.c), because the program may run where sleeping is not allowed. If the string's page is not resident in memory, for example swapped out or never touched yet, the read fails and you get an empty or zeroed result instead of the text.

```
# debugging only, on hosts you own or are authorized to trace: this records every
# command line typed into any bash, secrets included (simplified from tools/bashreadline.bt)
bpftrace -e 'uretprobe:/bin/bash:readline { printf("%d %s\n", pid, str(retval)); }'

# documented output of the full bashreadline.bt, which adds a TIME column
# TIME      PID    COMMAND
# 06:40:06  5526   df -h
# 06:40:09  5526   ls -l

# getaddrinfo latency per process, in ms, with the @start[tid] pattern
bpftrace -e 'uprobe:libc:getaddrinfo { @start[tid] = nsecs; }
  uretprobe:libc:getaddrinfo /has_key(@start, tid)/ {
    @ms[comm] = hist((nsecs - @start[tid]) / 1000000);
    delete(@start, tid); }'
```
*Adapted from bashreadline.bt and gethostlatency.bt in the bpftrace tools directory. The return probe reads readline's result, because at entry the line has not been typed yet.*

> **warn:** Two reasons `str()` comes back empty. The page holding the string was not resident, and the helper cannot fault it in. Or you read an **output** buffer too early: at the entry of `read(fd, buf, n)` the buffer still holds old bytes. Save the pointer in a map keyed by tid at entry and read it in the return probe. bpftrace hides failed reads by default; its `-k` flag prints warnings such as `Failed to probe_read_user: Bad address (-14)`.

**USDT: static markers in user programs.** USDT (user statically defined tracing) probes are markers that a program's developers compiled in, the user-space twin of kernel tracepoints. Each one is recorded in an ELF note section, `.note.stapsdt`, with its address, how to find its arguments and an optional **semaphore**. Builds have to opt in: PostgreSQL with `--enable-dtrace`, CPython with `--with-dtrace`.

PostgreSQL's `query-start` marker passes the query text as `arg0`. In the ELF notes the names use double underscores where the docs write hyphens, so bpftrace attaches to `query__start`. Markers are more deliberate than uprobes on internal functions, but not guaranteed forever: CPython's docs call its markers implementation details that can change between versions.

```
# list the markers in a PostgreSQL built with --enable-dtrace
bpftrace -l 'usdt:/usr/local/pgsql/bin/postgres:*'

# count queries by their text: only on databases you own or are authorized to trace;
# query text can carry personal data and secrets, so keep the output private
bpftrace -e 'usdt:/usr/local/pgsql/bin/postgres:query__start { @[str(arg0)] = count(); }'

# see the notes yourself: location, arguments and semaphore address
readelf -n /usr/local/pgsql/bin/postgres | grep -A4 stapsdt
```
*Probe names from PostgreSQL's dynamic tracing docs, the .note.stapsdt section from CPython's instrumentation docs (which check it with readelf -S).*

**Semaphores.** A marker's arguments are computed even when nobody traces: PostgreSQL's docs warn that the arguments are evaluated whenever control passes the macro, and offer an `ENABLED()` check to skip expensive ones. That check reads the semaphore, a counter in the program's memory. The kernel's uprobe registration takes the counter's offset (`ref_ctr_offset` in kernel/events/uprobes.c) and raises it while a tracer is attached, so guarded markers do no argument work until then. bpftrace does this automatically when the kernel supports uprobe reference counters.

**User stacks.** `@[ustack] = count()` counts distinct user-space call stacks, the user-side twin of `kstack`. bpftrace's `ustack` walks **frame pointers**, so in binaries built without them the stack is cut short or shows wrong callers; its docs note that bash had to be rebuilt with frame pointers for their examples. The alternative `dw_ustack` unwinds with DWARF `.eh_frame` data instead; per the bpftrace standard library docs it is x86_64 only, marked unstable, and needs the target process ids up front (`-p` or `-c`).

Why frame pointers go missing, and how DWARF unwinding and symbols work, is taught in perf-flame-graphs, lesson "Broken stacks: frame pointers, DWARF, LBR and symbols".

> **key:** A uprobe belongs to a file and fires in every process that runs it, through a breakpoint that traps into the kernel on every hit. That makes any user function traceable, at roughly a microsecond per hit: estimate the call rate before probing hot functions such as malloc, and prefer USDT markers when the program has them, for stability: they are still uprobes, so each hit still traps.

**Quiz:** A team adds a uprobe on malloc to a busy service and throughput drops by tens of percent. A tracepoint firing at the same rate would barely register. Why?
A. uprobes run the BPF program in user space, which is slower than the kernel
B. The verifier re-checks a uprobe program on every hit
C. malloc's arguments have to be copied with str() on every call
D. Each hit traps from user mode into the kernel and back, about a microsecond per hit, and malloc is called extremely often

*Answer:* D. Each hit traps from user mode into the kernel and back, about a microsecond per hit, and malloc is called extremely often. The program runs in the kernel either way, and verification happens once at load time. What differs is the mode switch: a tracepoint fires inside kernel code, while every uprobe hit is a breakpoint trap from user space and a return. At around 1.4 microseconds per hit, a million calls per second is more than a CPU.

**Quiz:** At the entry of a function, `str(arg0)` prints an empty string, though the program clearly passes a valid path. Which explanation fits the helper's rules?
A. The verifier truncates user strings to zero bytes
B. The page holding the string was not resident, and the helper reads with page faults disabled, so the copy failed and returned zeros
C. uprobes cannot read user memory at all
D. arg0 always holds the return address in a uprobe

*Answer:* B. The page holding the string was not resident, and the helper reads with page faults disabled, so the copy failed and returned zeros. bpf_probe_read_user_str copies with page faults disabled; it cannot bring a swapped-out or untouched page into memory, so it fails and zero-fills the result. Reading later (for example in the return probe, after the program touched the page) usually works. If the buffer is an output, it is not filled until the function returns.

## Lesson 4: The verifier: proving every path safe before it runs

The verifier is what makes it acceptable to run your code inside a production kernel. To understand its rules, picture the machine it checks. eBPF has **11 registers**, `r0` to `r10`, all 64 bits wide. `r1` to `r5` pass arguments to helper calls, `r0` holds return values, `r6` to `r9` are preserved across calls, and `r10` is a **read-only frame pointer** to a stack of at most **512 bytes**. At program start, `r1` points to the *context* (for a kprobe, the saved registers).

Programs cannot call arbitrary kernel functions. They call **helpers**, a fixed API the kernel exposes per program type, such as map lookup, reading the time or reading memory safely.

The verifier works in two steps. First it builds the control flow graph and rejects unreachable code and malformed jumps. Then it **simulates every path** from the first instruction, tracking for each register and stack slot a *type* (uninitialized, scalar meaning a plain number, pointer to context, pointer to map value, pointer to map value *or NULL*, pointer to stack) and, for scalars, a range of possible values. Each branch forks the state, and both sides are explored.

The trace below is a simplified, hand-written program of the kind a map update compiles to: look up a map slot, then atomically increment it. Watch the register types.

**Animation: The verifier tracking register types, path by path**
1. Start: r1 is the context pointer, r10 the frame pointer, everything else is unreadable. Line 1 loads a map pointer into r1 (the context pointer is dropped).
2. r2 becomes a pointer into the stack at offset -8. Any access through it must stay inside the 512-byte stack, offsets [-512, 0).
3. The 8-byte key slot is written, so the helper reads a defined key. Unprivileged programs may only read stack they wrote; since v6.3, CAP_PERFMON programs (all tracing) may read uninitialized stack.
4. The helper call is checked against its signature: r1 must be a map, r2 must point to key-sized initialized memory. After the call r1 to r5 become unreadable and r0 may be NULL.
5. The branch forks the state. On the taken path r0 == 0, so the verifier knows it is the scalar 0 and queues that path for later.
6. On the fall-through path r0 has been narrowed to a valid map value pointer, so the 8-byte atomic add at offset 0 is in bounds and allowed.
7. Both paths reach r0 = 0 and exit with a readable return value. Every path is safe, so the program is accepted and JIT-compiled.

**Predict:** Delete line 6 (the null check) and load the program again. What does the verifier do, and at which line?

*Answer:* It **rejects the program at line 8**. After the helper call, r0 has type map_value_or_null, and dereferencing it is an `invalid mem access 'map_value_or_null'`. The program never runs, so a missing key can never become a kernel NULL dereference. Deleting line 4 is subtler: an unprivileged program fails at line 5 with an `invalid read from stack` error, but since v6.3 privileged tracing programs (CAP_PERFMON) may read uninitialized stack, so it loads and looks up a garbage key.

**Seeing the verifier's log.** When a load fails, the verifier's log is the explanation: it lists the instructions it simulated, with register types, and ends at the failing one. bpftrace prints the full log with `-d verifier`, and `-v` shows each program's ID once loaded. bpftrace adds the null check after every map lookup itself, so you mostly meet `invalid mem access 'map_value_or_null'` in hand-written BPF C.

```
# print the kernel verifier's log for each program bpftrace loads
bpftrace -d verifier -e 'kprobe:vfs_read { @[comm] = count(); }'

# the last line when a map value is used without a null check
# (message text from kernel/bpf/verifier.c)
# R0 invalid mem access 'map_value_or_null'
```
*Flags from the bpftrace man page.*

**Termination.** The verifier must finish its own analysis, and the program must finish too. Early verifiers rejected every loop (compilers had to unroll them). Since kernel v5.3, **bounded loops** are allowed when the verifier can prove the exit condition eventually holds, but it does so by walking the loop's iterations. Total work is capped: `BPF_COMPLEXITY_LIMIT_INSNS` is 1,000,000 *processed* instructions across all explored paths (before v5.2 the limits were 4,096 instructions of program length and 128K processed instructions). Every time the verifier simulates one instruction on one path counts once, so an instruction reached by many paths, or by every iteration of a loop, is counted many times. To save work it also prunes: when a path reaches an instruction in a state equivalent to one already proved safe there, that path stops. So complexity grows with branches and loop iterations, not just program length.

**Animation: Simplified model: verifier work for a loop**
1. Simplified model: processed instructions are roughly iterations x body size (real counts also depend on branches and state pruning). 100 iterations of a 20-instruction body is about 2,000.
2. With a 20-instruction body the 1,000,000 limit is reached at 50,000 iterations. Past that line the program is rejected even though it would terminate.
3. A 100-instruction body hits the limit at 10,000 iterations. Bigger bodies and more branches shrink how much looping you can afford.

**Escaping the loop walk.** The `bpf_loop` helper (kernel v5.17) calls a callback function up to 8,388,608 times (2 to the 23rd); per the [eBPF Docs loops page](https://docs.ebpf.io/linux/concepts/loops/) termination is guaranteed without the verifier checking each iteration, so a long loop no longer eats the 1M budget the plot shows. Since v6.4, open-coded numeric iterators give plain for loops the same benefit: the verifier only has to check two states, not every iteration.

**Reading kernel memory.** A kprobe script that casts `arg0` to `struct path *` and follows `.dentry` is reading through a number taken from a register; the verifier cannot know it points anywhere valid. Tracing programs read such memory with the helper `bpf_probe_read_kernel(dst, size, ptr)`. It copies with page faults disabled, and on a bad address it returns a negative error and fills `dst` with zeros instead of crashing (kernel/trace/bpf_trace.c).

fentry programs and BTF-enabled tracepoint programs (tp_btf) get **BTF-typed pointers** instead. The verifier tracks such a register as `PTR_TO_BTF_ID`, a pointer to a known kernel struct, checks each field access against the struct's BTF layout, and allows a direct load. The JIT compiler gives every such load an exception-table entry, so a fault skips the load and zeroes the destination, the same outcome as the helper. bpftrace generates these safe reads for you.

> **tip:** When bpftrace reports that the BPF stack limit of 512 bytes is exceeded, its docs suggest using less data per probe (for example `pid` instead of the `comm` string), fewer map keys, or splitting the work across multiple probes.

> **key:** The verifier runs once, at load time, and proves properties of **all** paths: bounded execution, typed pointers, null checks before dereference, initialized registers, in-bounds stack and map access. Because most of the proof is done up front, the JIT-compiled code needs only a few cheap run-time guards, such as those exception-table entries, and runs at near native speed.

**Quiz:** A kprobe script casts arg1 to a struct pointer and prints a field, but on some calls the register holds a garbage address. What happens on those calls?
A. The kernel crashes, because kprobes run without the verifier's checks
B. The verifier rejects the script at load time, since it cannot prove the pointer valid
C. The read fails with an error and the destination is zero-filled, so the script prints 0 or an empty string for those calls
D. bpftrace retries the read from user space after the probe returns

*Answer:* C. The read fails with an error and the destination is zero-filled, so the script prints 0 or an empty string for those calls. The verifier accepts the program because the read goes through bpf_probe_read_kernel, which cannot fault: it disables page faults, returns a negative error on a bad address and zeroes the destination. The cost of safety is silent zeros, not a crash.

**Quiz:** A hand-written BPF C program runs a plain loop `for (i = 0; i < n; i++)`, where n is read from a map value with no upper bound check. The verifier rejects it. Why?
A. Maps cannot be read inside loops
B. Loops are never allowed in eBPF
C. The verifier cannot prove the loop terminates within its limits, because N could be any 64-bit value
D. The JIT does not support loop instructions

*Answer:* C. The verifier cannot prove the loop terminates within its limits, because N could be any 64-bit value. A plain loop is a backward jump the verifier must walk iteration by iteration within its 1M processed-instruction budget (bounded loops since v5.3); an unbounded n defeats that proof. Clamp n to a small constant first, or use bpf_loop or an open-coded iterator, which the verifier does not walk per iteration.

**Quiz:** Which statement about the verifier is correct?
A. It checks programs at every execution, so bugs are caught at runtime
B. It only checks the first 4,096 instructions of a program
C. It lets tracing programs call any kernel function directly
D. It proves a program is safe for the kernel but does not judge whether the data it collects is sensitive

*Answer:* D. It proves a program is safe for the kernel but does not judge whether the data it collects is sensitive. Verification is a one-time load-time proof of safety, not a security policy. Access control is separate (root, or CAP_BPF plus CAP_PERFMON for tracing). Since v5.2 the complexity limit is 1M processed instructions, and programs call a fixed set of helpers rather than arbitrary functions.

## Lesson 5: Maps: counting, histograms and timing in the kernel

Maps are what turn a stream of events into an answer. In bpftrace, `@name[key] = f(value)` names a map, picks its key (any expression or tuple, such as `comm` or `pid, comm`) and an **aggregation function** that decides how values combine:

- `count()`, `sum(x)`, `avg(x)`, `min(x)`, `max(x)`, `stats(x)` (count, average and total in one)
- `hist(x)`: power-of-2 histogram; `lhist(x, min, max, step)`: linear histogram, with equal-width buckets of size step from min to max

Maps live for the lifetime of bpftrace, are shared by all probes, and are printed on exit. `$name` variables, by contrast, are scratch values on the 512-byte BPF stack that vanish when the action finishes.

**Why `count()` and not `@x++`?** Many CPUs fire the same probe at once. `count()` and `sum()` use **per-CPU maps**: each CPU owns a private slot, so updates are cheap and never collide. The price is paid on read, when bpftrace has to visit every CPU's slot and sum them. A plain `@x++` updates one shared value with no atomic instruction, so concurrent updates can be lost.

**Animation: count() on 4 CPUs: private slots, summed on read**
1. The map value is really one slot per CPU. All start at zero.
2. Probes fire on all four CPUs at the same time. Each one increments only its own CPU's slot, so there is no contention and no lost update.
3. More events arrive: cpu0 has now seen 3, cpu1 2, cpu2 1, cpu3 4.
4. On exit (or a cast like (int64)@), bpftrace reads every CPU's slot and adds them: 3 + 2 + 1 + 4 = 10. Reads are the slow part, writes are the fast part.

**Animation: Why @x++ can lose updates across CPUs**
1. Simplified timing: @x holds 5. CPU 0 loads it to add one.
2. Before CPU 0 stores, CPU 1 loads the same value 5. Neither CPU knows about the other.
3. Both store 6. Two events happened but @x only grew by one: an update was lost. count() avoids this with per-CPU slots.

**hist() buckets.** Latency and size distributions span many orders of magnitude, so `hist()` uses power-of-2 buckets. Value 0 and value 1 each get their own bucket, negative values go to one underflow bucket, and every value $n \ge 2$ lands in the bucket below. Finding the bucket only needs the position of the highest set bit: a number whose highest set bit is bit b lies between 2 to the b and 2 to the b+1, minus 1. For example 905 is 1110001001 in binary, ten bits long, so its highest set bit is bit 9 and it lies between 512 and 1023. That bit position is b, the floor of log base 2 of n. The number of buckets is small and fixed, which keeps the per-event work tiny enough to do in the kernel. Labels use K = 1024 and M = 1024 x 1024.

$$
n \in \left[\,2^{b},\; 2^{b+1}\right) \quad \text{where} \quad b = \lfloor \log_2 n \rfloor
$$
*A square bracket includes its end and a round bracket excludes it. For example 905 has b = 9 and lands in [512, 1K); 1024 has b = 10 and lands in [1K, 2K).*

**Worked example.** One process does 18 reads with these durations in nanoseconds: 640, 710, 820, 905, 980, 1100, 1350, 1500, 1720, 2300, 48000, 52000, 61000, 70500, 88000, 97000, 131000, 250000. The first 10 are page cache hits; the last 8 had to wait for the disk.

The mean is about 45 microseconds (44,974 ns), a value that describes neither group. Below is what `hist()` prints.

**Animation: hist() of 18 read durations (ns)**
1. All values bucketed by their highest set bit. Two clusters appear: around 1 microsecond (cache hits) and 32K to 256K ns (disk).
2. The cached cluster: 10 reads in [512, 1K), [1K, 2K) and [2K, 4K).
3. The disk cluster: 8 reads from 32K up to 256K ns. The mean (44,974 ns) sits in [32K, 64K) and hides that the distribution is bimodal: two separate peaks.

**Timing between two probes.** To measure a duration you need a start time from the entry probe and an end time from the return probe. The standard pattern stores the start in a map keyed by **thread id**: a thread can only be inside one `vfs_read` call at a time, so `tid` uniquely identifies the in-flight call.

**Animation: The @start[tid] pattern, step by step**
1. Thread 4211 enters vfs_read. The entry probe stores the timestamp under its tid.
2. Thread 4211 returns. The filter checks that a start time exists for this tid, so the action runs.
3. Duration = 5,000,905 - 5,000,000 = 905 ns, added to the histogram under this process name in bucket [512, 1K).
4. The start entry is deleted. Without this the map keeps growing, and stale entries could be reused by the next call.
5. Thread 4300 was already inside vfs_read when tracing began, so only its return fires. No start exists, the filter is false, and a bogus now-minus-zero duration is avoided.

**Getting per-event data out.** Aggregations stay in the kernel, but `printf` and similar actions send one record per event to user space through a buffer. There are two kinds. The older **perf buffer** (`BPF_MAP_TYPE_PERF_EVENT_ARRAY`) is one ring per CPU. The **BPF ring buffer** (`BPF_MAP_TYPE_RINGBUF`, Linux 5.8) is a single ring shared by all CPUs; the kernel's design notes give its two motivations as better memory use and keeping events in the order they happened across CPUs. In both, a record that does not fit when user space falls behind is not written, so producers never block: that is the lost-events message in the overhead lesson. Per bpftrace's docs, it creates at most one of each, sized by `perf_rb_pages`.

**Animation: Two ways per-event records reach user space**
1. Perf buffer: each CPU writes into its own ring, and user space reads all of them. Records from different CPUs arrive in separate streams, so their relative order is not preserved.
2. BPF ring buffer: all CPUs reserve space in one shared ring, so records come out in the order they were reserved and one buffer's memory serves every CPU.
3. If user space falls behind and the ring fills, a reservation fails at once and that record is dropped; the program never waits. Fewer records per event is the real fix.

**Bounding per-key state.** bpftrace's undeclared maps hold at most `max_map_keys` entries (4,096 by default); once full, updates with new keys are lost. C tools often use an **LRU hash** instead (`BPF_MAP_TYPE_LRU_HASH`): when it is full, the approximately least recently used entries are evicted to make room, so a start-time map cannot fill up with stale entries from calls whose return was never seen. bpftrace can declare one too, for example `let @start = lruhash(100000);`. Both its docs and the eBPF Docs warn that eviction is approximate, so do not rely on exactly which entry goes.

**Quiz:** A read takes exactly 1,024 ns. In which hist() bucket does it appear?
A. [512, 1K)
B. [1K, 2K)
C. [1K, 2K]
D. [1024]

*Answer:* B. [1K, 2K). 1024 = 2^10, so b = 10 and the bucket is [2^10, 2^11) = [1K, 2K). Bucket intervals include their lower bound and exclude their upper bound; only 0 and 1 get single-value buckets.

**Quiz:** You remove the /has_key(@start, tid)/ filter from the timing script. What do you most likely see?
A. Nothing changes
B. The verifier rejects the script
C. A few enormous durations near the system uptime, from calls that started before tracing began and read a start time of 0
D. Every duration becomes 0

*Answer:* C. A few enormous durations near the system uptime, from calls that started before tracing began and read a start time of 0. Calls already in flight at attach time only hit the return probe. Their @start[tid] reads as 0, so nsecs - 0 equals the time since boot, which pollutes the top buckets of the histogram.

**Quiz:** Many CPUs increment the same counter. Why does bpftrace recommend @c = count() over @c++?
A. count() uses per-CPU slots, so concurrent updates never collide; @c++ is a non-atomic shared update that can lose increments
B. @c++ is rejected by the verifier
C. count() is faster to read than @c++
D. @c++ sends an event to user space each time

*Answer:* A. count() uses per-CPU slots, so concurrent updates never collide; @c++ is a non-atomic shared update that can lose increments. Per-CPU maps make writes cheap and exact. The trade is that reading the value is slower, since every CPU's slot must be summed.

## Lesson 6: Writing real bpftrace scripts: structure, state and output

One-liners answer one question once. The scripts that ship in bpftrace's `tools/` directory answer a question every second, combine several probes and take options. The smallest example is `vfsstat.bt`: one block prints a header at start, one block counts calls to five groups of VFS functions (the kernel's virtual file system layer, which every file read and write passes through), and one block fires every second to print the counts and reset them. Its documented output shows `vfs_read` running over 10,000 times per second in the tool's own example.

```
// tools/vfsstat.bt from the bpftrace repository (header comments trimmed)
BEGIN
{
  printf("Tracing key VFS calls... Hit Ctrl-C to end.\n");
}

kprobe:vfs_read*,
kprobe:vfs_write*,
kprobe:vfs_fsync,
kprobe:vfs_open,
kprobe:vfs_create
{
  @[func] = count();
}

interval:1s
{
  time();
  print(@);
  clear(@);
}

END
{
  clear(@);
}

// documented output, one block per second:
// 21:30:38
// @[vfs_write]: 1274
// @[vfs_open]: 8675
// @[vfs_read]: 11515
```
*Several probes can share one action (comma-separated, with wildcards), and func names the function that fired.*

**Anatomy of a script.** A file that starts with `#!/usr/bin/env bpftrace` runs directly once made executable. bpftrace's language reference fixes the order of sections: C definitions first (`#include`, `#define`, struct definitions), then a `config` block and any imports, then action blocks, macros and map declarations in any order. Comments use `//` and `/* */`.

The special probe `begin` fires once before the other probes attach and `end` once after they detach. The current docs spell them in lower case; older scripts, including most of `tools/`, use `BEGIN` and `END`. Maps still left in memory are printed at exit, which is why tools clear them in `end` when they have printed them already.

**Three kinds of state.**

- `@name` maps are global: every probe on every CPU sees the same map, and it lives until bpftrace exits.
- Maps keyed by `tid` hold per-thread state, like the `@start[tid]` timestamps from the maps lesson.
- `$name` scratch variables live only while one action runs, on the 512-byte BPF stack.

Three functions empty maps, with different timing. `delete(@m, key)` removes one key at once, inside the kernel. `clear(@m)` removes every key, but asynchronously: bpftrace does it from user space after the probe returns. `zero(@m)` keeps the keys and sets every value to 0. To size a map, set `max_map_keys` in the config block, or declare it, for example `let @start = lruhash(100000);`.

**Periodic output.** `interval:s:1` fires once a second on one CPU (unlike `profile`, which fires on every CPU). The idiom `print(@); clear(@);` turns a whole-run summary into one that describes only the last second, which is what shows a spike when it happens. `print(@, 10)` prints only the 10 entries with the highest values.

Two ways to stamp the time: `time("%H:%M:%S")` prints the wall clock when bpftrace in user space handles the event, and `strftime(fmt, nsecs)` formats the timestamp taken inside the probe. `print` and `clear` are asynchronous too: maps are printed by reference, so the docs warn that values printed while probes keep updating the map can be inconsistent.

**Control flow and strings.** Actions support `if` / `else` and the ternary `cond ? a : b`, whose two branches must have the same type. Loops are bounded, for the verifier's sake: `for` over an integer range (`0..10` runs 0 to 9) or over a map's entries, and `unroll(n)`, which copies the body n times at compile time. The docs mark `while` loops as deprecated, because a `for` range is easier for the verifier to prove bounded.

`str(ptr)` copies at most `max_strlen` bytes (default 1024), since BPF must know every buffer size in advance. Compare strings with `==` in a filter, for example `/comm == "postgres"/`.

**Typed kernel data.** With BTF, an `fentry` probe's `args` already carry types. `vfs_read` takes a `struct file *`, so `args.file.f_path.dentry.d_name.name` walks from the open file to its path, to the directory entry (dentry: the kernel's record that names one file), to the name string. In bpftrace, `.` on a pointer dereferences it automatically; the C-style `->` still works as an alias.

Each step in that chain is a read of kernel memory through a pointer. bpftrace compiles every one into a read the verifier accepts and that cannot crash on a bad pointer, such as the `bpf_probe_read_kernel` helper described in the verifier lesson. With a `kprobe` you get the same result by casting first, `((struct file *)arg0).f_path`.

**Parameters.** Positional parameters look like numbered scratch variables: `$1` is the first argument after the script name. A missing one reads as 0 in a number context and as an empty string in a string context, so a filter such as "no PID given, or this PID" works without extra code. The docs recommend **named** parameters for anything more: `getopt("pid", 0)` reads `--pid=1234` passed after a `--` on the command line, with 0 as the default. `pid` is the process ID as seen from bpftrace's own PID namespace, so when tracing a container from the host, pass the host's PID, not the one shown inside the container.

```
#!/usr/bin/env bpftrace
// readlat.bt: vfs_read latency per process and per file name.
// Usage: ./readlat.bt [PID]    (no PID: every process)
config = { max_map_keys = 16384; }

begin {
  printf("Tracing vfs_read... Hit Ctrl-C to end.\n");
}

fentry:vfs_read
/$1 == 0 || pid == $1/
{
  @start[tid] = nsecs;
}

fexit:vfs_read
/has_key(@start, tid)/
{
  $us = (nsecs - @start[tid]) / 1000;
  @us[comm] = hist($us);
  @slow_us[str(args.file.f_path.dentry.d_name.name)] = max($us);
  delete(@start, tid);
}

interval:s:1 {
  time("%H:%M:%S\n");
  print(@us);
  print(@slow_us, 10);
  clear(@us);
  clear(@slow_us);
}

end {
  clear(@start);
  clear(@us);
  clear(@slow_us);
}
```
*The first lesson's question answered: which process reads, how long each read takes, the distribution and the slowest files, every second. Uses only features from bpftrace's language and stdlib docs, and needs bpftrace 0.25 or newer for this syntax.*

Walk through it block by block. The `config` block raises the key limit so a busy box with many files does not silently stop recording new ones. The entry probe stores a start time per thread, filtered to one process if a PID was given. The return probe turns the elapsed nanoseconds into microseconds, adds them to a histogram per process name and keeps the worst latency seen per file name, then deletes the start entry. Once a second the interval probe prints both maps and clears them, so each block of output describes one second. The `end` probe clears everything, so exit does not dump the leftover start times and the unprinted partial last second.

**Animation: readlat.bt on three kinds of events: enter, return, tick**
1. Before any probe attaches, config raises the map key limit and begin prints the header. Run as ./readlat.bt 1234, so positional parameter 1 is 1234.
2. postgres thread 4211 (pid 1234) enters vfs_read. The filter is true, so its start time is stored under its tid.
3. It returns 905 ns later. The filter finds its start, and integer division by 1000 turns 905 ns into 0 us: every read under 1,000 ns lands in bucket [0].
4. The histogram for postgres gains one value in [0], the file pg_filenode.map records a maximum of 0 us, and the start entry is deleted.
5. A read of data file 16410 by thread 4300 had to go to disk: 7,100,000 to 7,350,000 ns is 250 us, which lands in [128, 256) and becomes that file's maximum.
6. Thread 4388 enters a read at 9,990,000 ns, just before the one-second tick. Its start time is in @start, and the read is still in flight.
7. The tick prints the second's 18 reads (full output in the next block) and clears @us and @slow_us. It does not touch @start, so the in-flight read keeps its start.
8. When thread 4388 returns after the tick, its start is still there, so the read is counted in the next second. Clearing @start in the tick would have lost it.

```
# ./readlat.bt 1234
Tracing vfs_read... Hit Ctrl-C to end.
10:15:01
@us[postgres]:
[0]                    5 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[1]                    4 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@           |
[2, 4)                 1 |@@@@@@@@@@                                          |
[4, 8)                 0 |                                                    |
[8, 16)                0 |                                                    |
[16, 32)               0 |                                                    |
[32, 64)               3 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@                     |
[64, 128)              3 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@                     |
[128, 256)             2 |@@@@@@@@@@@@@@@@@@@@                                |

@slow_us[pg_filenode.map]: 0
@slow_us[postgresql.conf]: 1
@slow_us[2619]: 1
@slow_us[1259]: 2
@slow_us[16402]: 97
@slow_us[16399]: 131
@slow_us[16410]: 250
```
*Output for one second containing the 18 reads from the maps lesson (640 ns to 250,000 ns), assigned to made-up file names. Computed by script from those durations, not measured. print(@, 10) lists the top entries in ascending order.*

Compare `tools/biolatency.bt` from the bpftrace repository. It uses the same start-and-finish pattern on the stable `block` tracepoints, but keys `@start` by **disk sector**, not by tid. A block I/O request is issued by one thread and completed later in another context (often an interrupt), so the thread id at completion says nothing about which request finished. The key must name the operation in flight: tid works for a synchronous call like `vfs_read`, a (device, sector) pair or the request pointer for asynchronous I/O.

> **warn:** Clear the **result** maps on each tick, never the **in-flight** state. If the interval probe cleared `@start`, every read that spans a tick would lose its start and be filtered out at return. Long reads are the most likely to span a tick, so the histogram would quietly lose its slowest values.

**Quiz:** A colleague's version of readlat.bt clears @start instead of @us in the interval probe. What happens to the output?
A. Nothing changes: @start is rebuilt every second anyway
B. The verifier rejects the script because @start is still in use
C. Reads in flight at each tick lose their start time, are skipped at return, and the slowest reads are under-counted
D. @us grows forever, so bpftrace eventually runs out of memory and exits

*Answer:* C. Reads in flight at each tick lose their start time, are skipped at return, and the slowest reads are under-counted. A read whose entry came before the tick and whose return comes after it finds no start and fails the has_key filter. The longer a read, the more likely it spans a tick, so the loss is biased toward exactly the slow reads you are hunting. @us, never cleared, also turns into a whole-run summary.

**Quiz:** You change the script to key @slow_us by each file's full path. On a busy server it soon stops showing new files. Why?
A. Each distinct path is a new key; an undeclared map holds max_map_keys entries (4096 by default) and new keys beyond that are not stored
B. Strings cannot be used as map keys
C. hist() and max() reject string keys
D. Paths longer than 64 bytes crash the program

*Answer:* A. Each distinct path is a new key; an undeclared map holds max_map_keys entries (4096 by default) and new keys beyond that are not stored. Map capacity is fixed when the map is created. Past the limit, updates with new keys fail, so new files silently vanish from the output. Raise max_map_keys, declare a bigger map, or key by something with fewer distinct values. Every string key also takes up to max_strlen bytes.

**Quiz:** You write a script that times block I/O from issue to completion. Which key should the start-time map use?
A. tid, as in the vfs_read script
B. The request's device and sector (or request pointer), which identifies the I/O in flight
C. comm, so each process has one start time
D. cpu, since completion happens on the issuing CPU

*Answer:* B. The request's device and sector (or request pointer), which identifies the I/O in flight. Block I/O completes asynchronously, often in interrupt context on another thread or CPU, so tid, comm and cpu at completion do not identify the request. biolatency.bt keys by sector for this reason. tid works only when the same thread starts and finishes the operation.

## Lesson 7: Overhead, pitfalls and using bpftrace in production

eBPF tracing is low overhead, not zero overhead. A useful mental model: every probe hit costs some fixed time $c$ on the CPU where it fires (trap or trampoline, your program, map updates). If a probe fires $r$ times per second on one CPU, the share of that CPU spent tracing is $r \times c$.

For scale, the kernel's kprobes documentation measured 0.5 to 1.0 microseconds per kprobe hit on 2005-era CPUs, with return probes taking 50 to 75% longer. Modern CPUs, jump-optimized kprobes and fentry trampolines are cheaper, while uprobes, at about 1.4 microseconds per hit in a 2021 kernel benchmark, are dearer. Measure your own hardware (shown below); the model is what matters.

$$
\text{CPU share} = r \cdot c = \frac{2\times10^{5}\ \text{events/s} \times 0.5\ \mu\text{s}}{10^{6}\ \mu\text{s/s}} = 0.10
$$
*200,000 hits per second at 0.5 microseconds each consumes 10% of a CPU.*

**Animation: Tracing cost model: event rate times cost per event**
1. Simplified model at 1 microsecond per hit: 10,000 hits/s costs 1% of a CPU, 100,000 hits/s costs 10%, and 1,000,000 hits/s would consume the whole CPU.
2. At 0.5 microseconds per hit, 200,000 hits/s is 10%. Halving the per-hit cost (cheaper probe type, smaller action) doubles the rate you can afford.
3. Sampling at 99 Hz is about 99 hits per second per CPU: far below 1% even at 2 microseconds each. Rate, not probe count, decides cost.

**Predict:** Which costs more: a kprobe on a function called 50 times per second, with a fairly heavy action that walks a stack, or a cheap count() on raw_syscalls:sys_enter on a server doing 500,000 syscalls per second per CPU?

*Answer:* The syscall counter, by far. Even a heavy action at 50 hits per second is negligible, but 500,000 hits per second at, say, 0.2 microseconds each is 10% of every CPU. **Event frequency dominates.** Before tracing a hot path, estimate its rate first, for example with a short `count()` run over a few seconds or with perf's counters.

**Animation: Same model, four realistic choices**
1. Computed with rate x cost from the model above (assumed costs, simplified). Sampling and rare events are effectively free.

**Practical rules that follow from the mechanism:**

1. **Aggregate in maps** (`count`, `hist`, `stats`) instead of `printf` per event. Output from `printf` is formatted asynchronously in user space; if bpftrace cannot drain its ring buffer fast enough, events are dropped (the buffer size is the `perf_rb_pages` config).
2. **Filter early.** A predicate like `/pid == 1234/` ends the program before map work.
3. **Prefer tracepoints** for stability; between the two function probes, fentry/fexit is cheaper and typed, but both target internal functions. Expect kprobe and fentry scripts to break when kernel functions are renamed or change their arguments, and inlined or notrace functions cannot be probed at all.
4. **Bound your maps.** Undeclared maps default to `max_map_keys` = 4096 entries; once full, new keys are lost. Keys like `kstack` or per-page addresses can need more.
5. **Sample** CPU questions with `profile:hz:99` rather than probing every function; 99 instead of 100 avoids running in lockstep with periodic activity (a task that wakes 10 or 100 times a second would otherwise be sampled at the same point of its cycle every time, and be over or under counted).

**Measuring c on your own machine.** The kernel can time every BPF program run, but does not by default. Setting the sysctl `kernel.bpf_stats_enabled` to 1 makes it collect, per program, the total run time and the number of runs; the kernel's sysctl docs warn this causes a slight slowdown on each run, so turn it off afterwards. `bpftool prog show` then prints `run_time_ns` and `run_cnt` for each program (since Linux 5.1).

The arithmetic closes the loop with the model: run_time_ns divided by run_cnt is $c$ for the program body, and run_cnt divided by the seconds you watched is $r$.

```
# 1. collect per-program run statistics (off by default; small cost per run)
sysctl -w kernel.bpf_stats_enabled=1

# 2. start the probe; -v prints the ID of each program bpftrace loads
bpftrace -v -e 'kprobe:vfs_read { @ = count(); }'
#   ... Program ID: 42 ...

# 3. in a second terminal, 10 seconds later
bpftool prog show id 42
# 42: kprobe  name <prog>  tag ...  gpl run_time_ns 9212000 run_cnt 115150

# 4. optional: hardware counters per run
bpftool prog profile id 42 duration 10 cycles instructions

# 5. stop collecting
sysctl -w kernel.bpf_stats_enabled=0
```
*Commands from the kernel sysctl docs and the bpftool-prog man page; the program ID and the two numbers are example values, not a measurement.*

$$
c = \frac{9{,}212{,}000\ \text{ns}}{115{,}150} = 80\ \text{ns}, \quad r = \frac{115{,}150}{10\ \text{s}} = 11{,}515/\text{s}, \quad r \cdot c = 0.92\ \text{ms/s} \approx 0.09\%
$$
*Example numbers (computed by script): an 80 ns program at vfs_read's rate from vfsstat's documented output, 11,515 calls per second, uses about 0.09% of one CPU for the program body.*

> **warn:** `run_time_ns` covers only the program itself: the kernel reads the clock just before and just after running it (`__bpf_prog_run` in include/linux/filter.h for kprobe programs; fentry and fexit programs are timed the same way by their trampoline, in kernel/bpf/trampoline.c). The trap or trampoline that gets there, and a uprobe's switch into the kernel and back, are not included. When the total matters, compare the workload's own throughput or `perf stat` counts with tracing on and off.

> **tip:** eBPF is also how many Linux security sensors watch a host (Falco, Tetragon). How they use it for detection and enforcement, and what they miss, is covered later in the separate course linux-hardening-telemetry (not a prerequisite), lesson "eBPF: small verified programs that watch the kernel from inside".

> **warn:** Common misconception: "eBPF is safe, so tracing can't hurt production." The verifier guarantees the kernel won't crash or hang, but it does not bound *how often* your program runs, or how long each run takes. A kprobe on a function called millions of times per second can still cost a large fraction of every CPU.

> **key:** Estimate cost as event rate x cost per event. Keep the rate low (stable, specific probes; filters; sampling) and keep the work in the kernel (maps, not printf). That is what makes bpftrace usable on a live production system.

**Quiz:** With bpf_stats_enabled on, bpftool shows run_time_ns 50,000,000 and run_cnt 1,000,000 for a program after 10 seconds. What CPU cost does that show?
A. About 5% of one CPU
B. About 50% of one CPU
C. About 0.05% of one CPU
D. About 0.5% of one CPU for the program body, plus the per-hit trap or trampoline cost, which run_time_ns does not include

*Answer:* D. About 0.5% of one CPU for the program body, plus the per-hit trap or trampoline cost, which run_time_ns does not include. c = 50,000,000 / 1,000,000 = 50 ns and r = 1,000,000 / 10 s = 100,000 per second, so r x c = 5 ms of CPU per second, 0.5% of one CPU. The trap or trampoline is outside the timed region, so the true cost is somewhat higher.

**Quiz:** You need to know where CPU time goes in a busy service, across all functions, for 30 seconds in production. Which approach fits best?
A. kprobe on every kernel function with kprobe:* and count()
B. profile:hz:99 { @[kstack] = count(); } and render the result as a flame graph
C. printf the stack on every sched_switch
D. uprobe on every function in the binary

*Answer:* B. profile:hz:99 { @[kstack] = count(); } and render the result as a flame graph. Sampling at 99 Hz costs about 99 probe hits per CPU per second regardless of how busy the service is, and kstack keys give a frequency count of stacks for a flame graph. Probing every function makes the cost scale with the call rate, which can be enormous.

**Quiz:** A bpftrace script printing one line per network packet starts reporting lost events under load. What is the best fix?
A. Replace printf with a map aggregation such as @[comm] = count() or hist(), so per-event data stays in the kernel
B. Increase max_strlen
C. Switch the probe from tracepoint to kprobe
D. Run two copies of the script

*Answer:* A. Replace printf with a map aggregation such as @[comm] = count() or hist(), so per-event data stays in the kernel. Lost events mean user space cannot drain the ring buffer fast enough. Raising perf_rb_pages only buys headroom; aggregating in a map removes the per-event traffic entirely.

**Quiz:** A colleague's kprobe-based script worked last year but now fails to attach after a kernel upgrade. What is the most likely cause?
A. The verifier became stricter about printf
B. bpftrace no longer supports kprobes
C. Tracepoints replaced all kprobes
D. The probed kernel function was renamed, removed or changed, because kprobes target internal, unstable functions

*Answer:* D. The probed kernel function was renamed, removed or changed, because kprobes target internal, unstable functions. kprobes can attach to almost any kernel function, but those functions are not an API. Tracepoints are the resilient choice; fentry attaches to the same internal functions, so it breaks the same way. By default bpftrace exits with an error if any probe fails to attach, unless the missing_probes config is set to warn or ignore.

## Lesson 8: The ready-made toolbox and a worked investigation

Most eBPF investigations in production start with a tool someone already wrote, not a new script. Run `ext4slower` on a box with slow file reads and it prints one line per ext4 operation slower than 10 ms: the time, the process, its PID, read or write, the size, the latency and the file name. In its documented example, cron read `common-auth` in 16 ms because the file system cache had just been emptied. One command, no code, and you know who waited on what.

**Two families of tools, one set of names.**

- **bcc tools** (bcc is the BPF Compiler Collection) are Python programs that embed BPF C source as a string. At startup, bcc compiles it with its embedded Clang/LLVM against the kernel headers installed on that box. The kernel's libbpf overview names runtime overhead and a large binary from embedding the compiler; bcc also depends on the right kernel-headers package.
- **libbpf-tools** (in the bcc repository) are C programs compiled once and linked statically against libbpf. They carry the same names (biolatency, runqlat, and so on; ext4slower is built from the generic fsslower) and need neither compiler nor headers on the target.
- bpftrace's own `tools/` directory has `.bt` versions of many of the same tools.

**How one binary runs on many kernels: CO-RE.** Struct layouts differ between kernel versions: a field moves when another is added before it. With CO-RE (compile once, run everywhere), Clang does not bake in a field's offset; it records a relocation saying, for example, "field pid of type pid_t in struct task_struct". At load time libbpf reads the running kernel's own type information, its BTF at `/sys/kernel/btf/vmlinux` (present when the kernel is built with `CONFIG_DEBUG_INFO_BTF=y`), finds that field by name and type, and patches the real offset into the program.

Writing your own libbpf C program with a generated skeleton is taught in the follow-on course sched-ext (it builds on this one), lesson "Build, load and run your own scheduler end to end".

**A core set, and the question each one answers** (descriptions from the bcc README and examples):

- `execsnoop`: every new program started through exec, with its arguments, however briefly it runs.
- `opensnoop`: which files get opened, by whom.
- `biolatency`, `biosnoop`: how long block device I/O takes, as a histogram or one line per I/O with its PID.
- `ext4slower`, `fileslower`: which file system operations are slower than a threshold, with process and file name.
- `runqlat`: how long runnable threads wait for a CPU (run queue latency).
- `tcpconnect`, `tcplife`, `tcpretrans`: outgoing TCP connections, each session's lifespan with bytes sent and received, and retransmits.
- `profile`: sampled stacks for CPU flame graphs, and `offcputime` for blocked time (both belong to perf-flame-graphs).

**Animation: Where each tool looks along a request's path**
1. A request enters the kernel through system calls. execsnoop and opensnoop watch this layer: which processes start and which files they open.
2. A read passes through the VFS into the file system. ext4slower times the whole operation, so its latency includes disk I/O, file system locks and waiting for a CPU.
3. On a page cache miss the file system issues block I/O. biolatency and biosnoop time only the device part, from issue to completion.
4. Separately, every thread needs a CPU to run. runqlat measures how long runnable threads wait for one; profile samples what they run once they have it.
5. Network requests leave through the TCP stack, watched by tcpconnect, tcplife and tcpretrans. Pick the layer your symptom points to, then the tool.

**A worked investigation.** Back to the first lesson's database box with latency spikes and suspected slow reads. The outputs below are the documented examples from the bcc repository ([biolatency](https://github.com/iovisor/bcc/blob/master/tools/biolatency_example.txt), [ext4slower](https://github.com/iovisor/bcc/blob/master/tools/ext4slower_example.txt), [runqlat](https://github.com/iovisor/bcc/blob/master/tools/runqlat_example.txt)), recorded on other systems; they show what each step looks like and how to read it, not measurements of this box.

**Step 1: is the disk slow?** biolatency summarizes block I/O latency. In the second shown, the distribution is **bimodal**: 36 I/Os took under 2 ms, and a second peak of 33 sits at 16 to 31 ms, with a few up to 127 ms.

```
# step 1: block I/O latency, 1-second summaries in ms with timestamps
# ./biolatency -mT 1 5
06:20:16
     msecs           : count     distribution
       0 -> 1        : 36       |**************************************|
       2 -> 3        : 1        |*                                     |
       4 -> 7        : 3        |***                                   |
       8 -> 15       : 17       |*****************                     |
      16 -> 31       : 33       |**********************************    |
      32 -> 63       : 7        |*******                               |
      64 -> 127      : 6        |******                                |
```
*From bcc's biolatency_example.txt. Buckets are powers of two, like hist(); the -m flag switches the unit to milliseconds.*

**Step 2: who waits, on which file?** biolatency cannot say which process or file caused the slow I/O; ext4slower can. It prints every ext4 read, write, open or fsync slower than a threshold (10 ms by default) with process, PID and file name. Its docs stress that this latency is measured from the VFS into the file system and spans everything below: block I/O, file system CPU time, file system locks and run queue latency. That makes it closer to what the application feels than the block-level number.

```
# step 2: which process and file suffered, ext4 operations slower than 10 ms
# ./ext4slower
Tracing ext4 operations slower than 10 ms
TIME     COMM           PID    T BYTES   OFF_KB   LAT(ms) FILENAME
06:35:01 cron           16464  R 1249    0          16.05 common-auth
06:35:01 cron           16465  R 4096    0          10.62 login.defs
06:35:01 cron           16465  R 2972    0          18.52 pam_env.conf
06:35:02 postdrop       16546  R 118     0          32.94 Universal
06:35:02 pickup         9574   R 118     0          21.02 localtime
```
*From bcc's ext4slower_example.txt (rows trimmed). The file system cache had just been emptied, so these reads went to disk.*

**Step 3: rule out CPU saturation.** If threads were queuing for CPUs, every operation would get slower, and ext4slower's numbers would include that wait. runqlat measures it directly: the time from a thread becoming runnable to it running. In bcc's example with 16 threads doing heavy disk I/O, most waits are 4 to 15 microseconds; the example's text concludes that while the disks are 100% busy there is plenty of CPU headroom. Waits that small cannot explain reads of tens of milliseconds, so the latency is storage.

```
# step 3: is anyone waiting for a CPU? (16 threads doing heavy disk I/O)
# ./runqlat 5 1
     usecs               : count     distribution
         0 -> 1          : 204      |                                        |
         2 -> 3          : 944      |*                                       |
         4 -> 7          : 16315    |*********************                   |
         8 -> 15         : 29897    |****************************************|
        16 -> 31         : 1044     |*                                       |
        32 -> 63         : 23       |                                        |
        64 -> 127        : 128      |                                        |
       128 -> 255        : 24       |                                        |
       256 -> 511        : 5        |                                        |
       512 -> 1023       : 13       |                                        |
      1024 -> 2047       : 15       |                                        |
      2048 -> 4095       : 13       |                                        |
      4096 -> 8191       : 10       |                                        |
```
*From bcc's runqlat_example.txt. Compare its heavily loaded example in the same file, where a second mode at 16 to 32 ms shows CPU-bound threads waiting their turn.*

**Step 4: when threads are blocked, not queued.** Suppose instead that biolatency is fast, runqlat is tight, and requests are still slow. Then threads are spending time **off-CPU** for some other reason: waiting on a lock, a condition variable, a network reply. The method for that is off-CPU analysis, which records how long each stack was blocked; it belongs to perf-flame-graphs, lesson "Off-CPU flame graphs: where blocked time goes" (with bcc's `offcputime` and `perf record --off-cpu`).

The two terms are easy to mix up. **Run queue latency** is time a thread is runnable and waiting for a CPU. **Off-CPU time** is all the time a thread is not running: blocked plus that run queue wait.

**Animation: One slow read: what each tool counts**
1. Simplified model of one read: the thread runs for 2 ms, blocks 38 ms on a read that misses the page cache, waits 3 ms for a CPU after it is woken, then runs again.
2. biolatency counts only the device I/O inside the blocked period, here 36 ms from issue to completion.
3. runqlat counts only the 3 ms between wakeup and running. Small run queue waits rule out CPU saturation, but say nothing about the 38 ms the thread was blocked.
4. Off-CPU tracing counts all 41 ms the thread was off the CPU, blocked plus runnable, and keys it by stack. That is why it finds lock and network waits the other tools miss.

> **warn:** Misconception: "runqlat shows tiny waits, so nothing is waiting." runqlat only sees threads that are **runnable**. A thread blocked on a lock or a disk read is not runnable, so its wait never appears there. Low run queue latency rules out CPU saturation, nothing more.

> **key:** Start with the ready-made tools, in an order that narrows the search: the device (biolatency), the file system with process and file names (ext4slower), the CPU queue (runqlat), and off-CPU analysis when threads are blocked on something else. Write a bpftrace script when no tool asks your exact question.

**Quiz:** runqlat shows nearly all waits under 16 microseconds, while biolatency shows a large mode at 32 to 64 ms. Where is the request latency most likely coming from?
A. CPU saturation: threads queue for CPUs
B. Disk I/O: requests wait tens of milliseconds for the device, while woken threads get a CPU almost at once
C. The BPF programs of the two tools slowing the box down
D. Both equally, since the two histograms measure the same thing

*Answer:* B. Disk I/O: requests wait tens of milliseconds for the device, while woken threads get a CPU almost at once. runqlat measures the wait for a CPU after wakeup; microseconds there mean the CPUs keep up. biolatency measures device time; a mode of tens of milliseconds there is the latency. Next, ext4slower would show which processes and files suffer.

**Quiz:** You must diagnose a production box that has no compiler and no kernel headers installed, but its kernel was built with BTF. Which tools can you run there as they are?
A. libbpf-tools binaries such as biolatency and runqlat, which use CO-RE and the kernel's own BTF
B. bcc's Python tools, which compile at startup
C. Neither; eBPF always needs a compiler on the target
D. Only perf, since eBPF needs kernel headers

*Answer:* A. libbpf-tools binaries such as biolatency and runqlat, which use CO-RE and the kernel's own BTF. bcc compiles BPF C on the target with embedded Clang and needs the matching kernel headers. libbpf-tools are compiled ahead of time; libbpf relocates their struct accesses against /sys/kernel/btf/vmlinux at load time, so they run as plain binaries.

**Quiz:** ext4slower shows reads taking 15 to 20 ms, but biolatency shows every block I/O finishing in under 1 ms. Where can the rest of the time be?
A. Nowhere; one of the tools must be broken
B. In the network stack
C. In the BPF verifier
D. Above the block layer: file system locks, file system CPU time, or waiting for a CPU; check runqlat, then off-CPU stacks

*Answer:* D. Above the block layer: file system locks, file system CPU time, or waiting for a CPU; check runqlat, then off-CPU stacks. ext4slower's latency spans everything from the VFS call down, including file system locks and run queue latency. biolatency covers only the device. A gap between them points above the block layer: runqlat tests the CPU queue, and off-CPU analysis shows where threads block.

## Sources

- [ebpf.io: What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [bpftrace language reference](https://github.com/bpftrace/bpftrace/blob/master/docs/language.md)
- [bpftrace standard library (map functions, builtins)](https://github.com/bpftrace/bpftrace/blob/master/docs/stdlib.md)
- [bpftrace one-liner tutorial (Brendan Gregg)](https://bpftrace.org/tutorial-one-liners)
- [bpftrace hist() log2 bucketing (codegen_llvm.cpp)](https://github.com/bpftrace/bpftrace/blob/master/src/ast/passes/codegen_llvm.cpp)
- [Linux kernel docs: eBPF verifier](https://docs.kernel.org/bpf/verifier.html)
- [Linux kernel docs: classic vs extended BPF (registers)](https://docs.kernel.org/bpf/classic_vs_extended.html)
- [eBPF Docs: the verifier (limits, bounded loops)](https://docs.ebpf.io/linux/concepts/verifier/)
- [Linux include/linux/bpf.h (BPF_COMPLEXITY_LIMIT_INSNS)](https://github.com/torvalds/linux/blob/master/include/linux/bpf.h)
- [Linux kernel docs: Kprobes](https://docs.kernel.org/trace/kprobes.html)
- [Linux kernel docs: tracepoints](https://docs.kernel.org/trace/tracepoints.html)
- [strace(1) man page](https://man7.org/linux/man-pages/man1/strace.1.html)
- [Linux kernel docs: Uprobe-tracer](https://docs.kernel.org/trace/uprobetracer.html)
- [Linux kernel/events/uprobes.c (inode+offset registration, breakpoints)](https://github.com/torvalds/linux/blob/master/kernel/events/uprobes.c)
- [Nakryiko: selftests/bpf uprobe triggering overhead benchmarks (2021 commit)](https://github.com/torvalds/linux/commit/d41bc48bfab2076f7db88d079a3a3203dd9c4a54)
- [Linux kernel/trace/bpf_trace.c (probe read helpers)](https://github.com/torvalds/linux/blob/master/kernel/trace/bpf_trace.c)
- [Starovoitov: bpf: Add support for BTF pointers to x86 JIT (2019 commit)](https://github.com/torvalds/linux/commit/3dec541b2e632d630fe7142ed44f0b3702ef1f8c)
- [Linux kernel docs: BPF ring buffer](https://docs.kernel.org/bpf/ringbuf.html)
- [Linux kernel docs: sysctl kernel (bpf_stats_enabled)](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
- [bpftool-prog man page](https://github.com/libbpf/bpftool/blob/main/docs/bpftool-prog.rst)
- [bpftrace tools directory](https://github.com/bpftrace/bpftrace/tree/master/tools)
- [bcc: tools and examples (README)](https://github.com/iovisor/bcc)
- [bcc libbpf-tools](https://github.com/iovisor/bcc/tree/master/libbpf-tools)
- [Linux kernel docs: libbpf overview (BPF CO-RE)](https://docs.kernel.org/bpf/libbpf/libbpf_overview.html)
