# Smashing the Stack for Fun and Profit (Phrack 49, 1996)

A 1996 Phrack article explained, step by step, how writing past a C stack buffer overwrites the saved return address. It made stack overflows common knowledge and set the agenda for defences: canaries, non-executable stacks and safer APIs.

## Affected

Not one product but a bug class: C and C++ programs that copy untrusted input into fixed-size stack buffers with unchecked functions such as strcpy, strcat, sprintf, gets or unbounded scanf.

## Story

In November 1996 issue 49 of Phrack magazine carried file 14 of 16, "Smashing The Stack For Fun And Profit", by the pseudonymous Aleph One. The introduction notes a recent surge of buffer overflow bugs being found and exploited, naming syslog, splitvt, sendmail 8.7.5, Linux and FreeBSD mount, the Xt library and at, and sets out to explain what buffer overflows are and how exploits for them work.

The technique was not new. The Morris worm had used a stack overflow in fingerd eight years earlier, and the StackGuard paper of 1998 opens by noting that buffer overflow attacks gained notoriety in that incident. What the article changed was access: it walked through process memory layout, the call stack and a working example on Linux x86, so a reader with some assembly could follow the whole idea.

This case file covers the article as a turning point, not as a recipe. The papers that answered it matter as much as the article itself. StackGuard (USENIX Security, January 1998) proposed a compiler-inserted "canary" to detect a smashed return address before it is used. Non-executable memory followed, and in 2007 Hovav Shacham's return-oriented programming paper showed why that alone was not enough. Each layer exists because the bug class described here never went away.

## How it worked

When a C function is called, the CPU pushes the **return address** (where to continue afterwards) onto the **stack**, a region of memory that grows and shrinks with each call. The function then saves the caller's frame pointer and reserves space below it for its local variables, including any fixed-size arrays. On x86 the stack grows downwards, so a local buffer sits *below* the saved frame pointer and return address, and writing past its end moves *up* into them.

The article's central example is a function that declares `char buffer[16]` and calls `strcpy(buffer, str)` with a 256-byte string. `strcpy` keeps copying until it finds a terminating zero byte; it has no idea how big `buffer` is. The copy runs over the saved frame pointer, the return address and the argument. With a string of `A` characters the return address becomes garbage and the program crashes with a segmentation violation when the function returns.

That crash is the important observation: **input chose where the CPU jumped next**. The article goes on to show how carefully chosen input can point the return address at code of the attacker's choice; that part is beyond this library.

The article also lists where to look for the bug: `strcat`, `strcpy`, `sprintf` and `vsprintf` do no bounds checking, `gets` reads a whole line with no limit, `scanf` with `%s` and no field width is unsafe, and hand-written loops that read with `getc` or `getchar` until a delimiter are just as risky without an explicit length check.

## Timeline

- 1988-11: The Morris worm overflows a 512-byte stack buffer in fingerd, read with gets(), as one of its ways in.
- 1996-11: Phrack 49 publishes Aleph One's "Smashing The Stack For Fun And Profit" (file 14).
- 1998-01: StackGuard is presented at the 7th USENIX Security Symposium: compiler-placed canary words next to the return address.
- 2001-07: Code Red spreads through a buffer overrun in IIS's idq.dll, showing the class at Internet scale.
- 2007-10: Hovav Shacham's ACM CCS paper introduces return-oriented programming, which runs existing code and so sidesteps non-executable memory.

## Impact

The article did not cause an incident; it changed who understood the bug. The StackGuard authors quoted the SANS Network Security Digest of the time: buffer overflows appeared to be the most common problems reported, with denial of service a distant second.

It also shaped defence. Almost every exploit mitigation in a modern compiler or kernel answers a step the article described: canaries detect the overwritten return address, and non-executable stacks stop injected code from running. Shacham's paper describes the stack overflow as "the traditional vulnerability" that attacks of this kind begin with.

## Fix

The root fix is in the code: never copy untrusted data into a fixed buffer without the destination's size.

- Replace `gets` with `fgets(buf, sizeof(buf), stdin)` or POSIX `getline`; C11 removed `gets`.
- Check lengths before `strcpy` or `strcat`, or use bounded functions and handle truncation explicitly, as SEI CERT C STR31-C shows.
- Give `scanf` `%s` a field width.

Then add layers that turn a missed bug into a crash:

- **Stack canaries**: GCC's `-fstack-protector` adds a guard variable to functions with vulnerable objects, checked on exit; `-fstack-protector-strong` covers any function with local arrays.
- **Non-executable memory**: Windows DEP, since Windows XP and Server 2003, marks the stack and default heap non-executable.
- **Address space layout randomization (ASLR)**: the loader places the stack, heap and libraries at random addresses, so input cannot rely on knowing where code or data sits. On Windows the `/DYNAMICBASE` linker option opts an image in; Windows has supported ASLR since Vista.
- **Memory-safe languages** for new code remove the class at the source.

## Detection

This bug class is found before release, not in logs.

- **Code review and search**: the article's own advice was that the vulnerable functions are easy to grep for. Every call to `strcpy`, `strcat`, `sprintf`, `gets` or an unbounded `scanf` with input-derived data deserves a size argument.
- **Compiler warnings and hardening flags** in CI, so a build without canaries or with deprecated functions fails.
- **Fuzzing** with memory-error detectors such as sanitizers, which catch out-of-bounds writes when they happen in testing.
- **At run time**, per the GCC manual, a failed guard check prints an error message and exits the program. Treat those crash reports as security bugs, not flaky tests.

## Lessons

- C copies trust the programmer: strcpy, strcat, sprintf and gets never know how big the destination is. Pass the size, every time.
- A crash with input-controlled bytes in the instruction pointer is a security bug, not just a crash.
- Mitigations raise the cost of exploitation but do not remove the bug. ROP showed non-executable memory alone was not enough.
- Layer defences: bounded code, canaries, non-executable memory, ASLR and memory-safe languages each stop different failures.
- Publishing how a bug class works helped defenders as much as attackers: StackGuard was built directly against the technique.

## Sources

- [Aleph One: Smashing The Stack For Fun And Profit (Phrack 49, file 14)](https://phrack.org/issues/49/smashing-the-stack-for-fun-and-profit.html)
- [Smashing The Stack For Fun And Profit (insecure.org mirror)](https://insecure.org/stf/smashstack.html)
- [Cowan et al.: StackGuard (USENIX Security 1998)](https://www.usenix.org/legacy/publications/library/proceedings/sec98/full_papers/cowan/cowan.pdf)
- [Shacham: The Geometry of Innocent Flesh on the Bone (ACM CCS 2007)](https://cseweb.ucsd.edu/~hovav/dist/geometry.pdf)
- [SEI CERT C Coding Standard: STR31-C](https://wiki.sei.cmu.edu/confluence/display/c/STR31-C.+Guarantee+that+storage+for+strings+has+sufficient+space+for+character+data+and+the+null+terminator)
- [GCC manual: program instrumentation options (-fstack-protector)](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
- [Microsoft Learn: Data Execution Prevention](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention)
- [Microsoft Security Bulletin MS01-033 (idq.dll unchecked buffer)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2001/ms01-033)
- [Donn Seeley: A Tour of the Worm (the fingerd overflow)](https://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html)
- [Microsoft Learn: /DYNAMICBASE (address space layout randomization)](https://learn.microsoft.com/en-us/cpp/build/reference/dynamicbase-use-address-space-layout-randomization)
