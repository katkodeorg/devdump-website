# Memory safety bugs: overflows, use-after-free and friends

How C bugs become security holes, with fixes: stack and heap overflows, over-reads (Heartbleed), off-by-one, integer overflow, use-after-free, uninitialized reads, type confusion and format strings.

Security · Foundation · 13 lessons · about 160 minutes · https://devdump.katkode.com/courses/memory-safety-bugs

Why it matters: The bug classes behind most critical CVEs in C and C++ code, shown in memory step by step.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md), [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Explain the process memory layout, and how a stack frame stores the return address next to local arrays
- Trace how a stack or heap overflow changes neighbouring bytes, and fix it with bounded copies and size checks
- Explain why out-of-bounds reads such as Heartbleed leak secrets, and check length fields against the real data
- Find integer overflow, signedness and off-by-one bugs in size calculations before they cause overflows
- Explain use-after-free, double free, uninitialized reads, type confusion and format string bugs, and fix each one
- Read AddressSanitizer reports, and choose between warnings, sanitizers, Valgrind and fuzzing to find memory bugs
- Explain why memory-safe languages remove whole bug classes, using data from Microsoft, Chromium and Android

## Lesson 1: What memory safety means and why breaking it is dangerous

In C, memory is one long row of numbered bytes. A pointer is only one of those numbers. When you write `scores[i] = 99`, the compiled program computes an address (start of `scores` plus `i` times the element size). Then the program stores 99 at that address. Nothing checks that `i` is a valid index. If `i` is 4 in a four-element array, the 99 lands in whatever happens to sit next in memory.

This course is about what goes wrong when a write lands outside its object. You will see why such a write so often turns a simple bug into a security hole. You will also see how to find and fix each kind of mistake.

```
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv) {
    int scores[4] = {10, 20, 30, 40};
    int i = argc > 1 ? atoi(argv[1]) : 0;   /* index comes from the user */
    scores[i] = 99;                          /* no check that 0 <= i < 4 */
    printf("%d\n", scores[0]);
    return 0;
}
```
*This compiles without an error. Run it with 2 and it is fine. Run it with 4 or 40 and it writes outside the array. What happens next depends on what was there.*

**Memory safety** means two things. Every memory access stays inside the object that the code meant to touch. The access also happens only while that object is alive. Google's 2024 paper *Secure by Design: Google's Perspective on Memory Safety* sorts the ways to break memory safety into a few families:

- **Spatial** (about space): the access is outside the object's bounds. Buffer overflows and out-of-bounds reads are spatial bugs.
- **Temporal** (about time): the access happens outside the object's lifetime. An example is an access through a pointer to memory that the program already freed.
- **Type**: the program reads memory that holds one type as another type.
- **Initialization**: the program reads memory before anything wrote to it.

The paper also lists data races between threads. Most bugs in this course belong to one of the first four families.

**Animation: Two ways to touch the wrong bytes**
1. Two heap objects side by side: a 4-byte name holding "ana" and its terminator, then a 4-byte PIN belonging to someone else. Each cell is one byte. Simplified: real allocators add headers and padding between blocks.
2. Spatial bug: the code writes name[4] and name[5]. Those addresses belong to the PIN, so the PIN silently changes. Nothing crashed.
3. Temporal bug, step 1: the name is freed, but a pointer p still holds its address. The pointer is now dangling: it points at memory the program gave back.
4. Step 2: the allocator hands the same 4 bytes to a new object, say a session key. Reading through p now reads the key; writing through p corrupts it.

Why is an out-of-bounds access a security problem, and not only a crash? The C standard calls out-of-bounds accesses *undefined behavior*: the language makes no promise about what happens. In practice the CPU does exactly what the bytes say. Suppose an attacker controls the input that decides which bytes the program writes or reads. Then the attacker controls the damage. From mildest to worst:

1. **Crash** (denial of service): the program touches an unmapped address, and the operating system kills the program.
2. **Leak**: the program reads and sends out memory it should not, such as keys or passwords.
3. **Data corruption**: a flag such as `is_admin` or a length field changes.
4. **Control-flow hijack**: a saved code address changes, so the program runs code the attacker chose.

Recall from security-basics: the bug is the *vulnerability*. A program that triggers the bug on purpose is an *exploit*. This course stays with the bugs, their consequences and their fixes.

> **key:** C and C++ do not check bounds or lifetimes for you. Every array index, every length and every `free` is a promise that the programmer must keep by hand. A memory safety bug is what happens when the code breaks one of these promises and the attacker gets to choose the input.

> **warn:** A common misconception is "if it didn't crash, it worked". An out-of-bounds write that lands in another variable usually does not crash at all. The program keeps running with corrupted data. Corrupted data is often worse than a crash.

**Quiz:** A function keeps a pointer to a buffer and frees the buffer. An hour later, the function reads through the pointer. Which family is this bug in?
A. Temporal: the read happens after the object's lifetime ended
B. Spatial: the read is past the end of the buffer
C. Type: the code reads the buffer as the wrong type
D. Not a memory safety bug, since the address is still valid

*Answer:* A. Temporal: the read happens after the object's lifetime ended. The address is the same one that was once valid, so the bug is not about bounds. The bug is about time: the object no longer exists, and the memory may now belong to something else. That is a temporal bug, usually called use-after-free.

**Quiz:** Which outcome of an out-of-bounds write is usually hardest to notice?
A. A crash with a segmentation fault
B. A compiler error
C. A neighbouring variable silently changes and the program keeps running
D. The operating system logs the write

*Answer:* C. A neighbouring variable silently changes and the program keeps running. A crash is loud, and people report it. A quiet change to a neighbour, such as a permission flag or a length, produces wrong behaviour with no error at all. The compiler accepts the code. The operating system only notices accesses to unmapped memory.

## Lesson 2: Where things live: code, static data, heap and stack

When a program starts, the operating system gives it an *address space*. The address space is the program's own private range of addresses, from 0 up to a very large number. The address space has regions with different jobs. The textbook of CS161, the computer security course at the University of California, Berkeley, describes four regions, from low addresses to high:

- **Code** (also called *text*): the machine instructions of the program.
- **Static data**: global variables and constants, which live for the whole run.
- **Heap**: memory you request at run time with `malloc` and give back with `free`. The heap grows upward as the program allocates more.
- **Stack**: local variables and the bookkeeping for each function call. The stack starts at high addresses. It grows downward as functions call other functions.

**Animation: A process address space, high addresses at the top**
1. Simplified layout of one process. Addresses increase from bottom to top. Real systems add shared libraries and gaps, and randomize the start of each region.
2. The stack holds each call's locals plus saved addresses the CPU needs to return. It grows down, toward the heap.
3. The heap holds malloc'd objects. It grows up. Blocks requested one after another often sit next to each other.
4. Static data holds globals, such as int counter = 42, for the whole run.
5. The code region holds the compiled instructions, including main. Normally it is read-only and executable.

You can see the regions by printing addresses. The program below prints one thing from each region:

```
#include <stdio.h>
#include <stdlib.h>

int counter = 42;                     /* global: static data */

int main(void) {
    int local = 7;                    /* stack */
    int *dyn = malloc(sizeof *dyn);   /* heap */
    printf("code  (main)    %p\n", (void *)main);
    printf("data  (counter) %p\n", (void *)&counter);
    printf("heap  (dyn)     %p\n", (void *)dyn);
    printf("stack (local)   %p\n", (void *)&local);
    free(dyn);
    return 0;
}

/* output on an arm64 Mac (clang, -Wall):
code  (main)    0x1008584f8
data  (counter) 0x100860000
heap  (dyn)     0x100ea1ce0
stack (local)   0x16f5a6398 */
```
*The order is code, then data, then heap, then stack, as in the diagram. Run it twice and every address changes. That change is ASLR (address space layout randomization), one of the mitigations in the exploit-mitigations course.*

Why does a security course care where things live? A memory bug damages whatever is *next to* the object it misuses. Each region has different neighbours:

- On the **stack**, local arrays sit right next to saved addresses. These addresses tell the CPU where to continue after a function returns. Overwrite them and you change where the program goes.
- On the **heap**, objects sit next to other objects, which often contain pointers or permission flags. Heap objects also sit next to the allocator's own bookkeeping. For example, the GNU C library (glibc) allocator stores each block's size in a header immediately before the bytes it gives you.
- In **static data**, globals sit in declaration order. So an overflowing global array runs into the next global.

> **key:** The bug class tells you how the code misuses memory. The region tells you what the bug damages. Stack overflows threaten return addresses. Heap overflows threaten neighbouring objects and allocator data.

**Quiz:** A function declares `char buf[64];` inside its body and calls `malloc(64)` into `char *p`. Where do the 64 bytes behind `buf` and behind `p` live?
A. Both on the heap
B. Both on the stack
C. buf in static data; p's bytes on the stack
D. buf on the stack; the bytes p points to on the heap (p itself is a local on the stack)

*Answer:* D. buf on the stack; the bytes p points to on the heap (p itself is a local on the stack). Local arrays are part of the function's stack frame. malloc returns memory from the heap. The pointer variable p is a local, so p itself sits on the stack. The 64 bytes that p points to are on the heap.

**Quiz:** On the test machine, the stack address was much higher than the heap address. What does the diagram predict happens as a deep chain of function calls runs?
A. The stack grows upward into higher addresses
B. The stack grows downward toward the heap
C. The heap shrinks to make room
D. Nothing: the stack has a fixed single frame

*Answer:* B. The stack grows downward toward the heap. Each call adds a frame at lower addresses. So the stack grows down toward the unused gap. The heap grows up into the same gap from below.

## Lesson 3: The call stack: frames, return addresses and saved frame pointers

Imagine `main` calls `greet`, and `greet` finishes. How does the CPU know to continue in `main`, on the line right after the call? The CPU wrote that location down before the jump. The CPU writes such notes on the **call stack**. The call stack is a last-in, first-out pile where each running function gets a **stack frame** (its own slice of the stack). When a function returns, the CPU discards the function's frame, and the caller's frame is on top again.

Three CPU registers (tiny storage slots inside the processor) manage the call stack. On 64-bit x86 they are:

- `rip`, the **instruction pointer**: the address of the instruction that the CPU runs now.
- `rsp`, the **stack pointer**: the current lowest address of the stack (its top, since it grows down).
- `rbp`, the **frame pointer** (base pointer): a fixed reference point inside the current frame.

A call and return follow a fixed routine. CS161 lists the routine step by step for 32-bit x86. 64-bit is the same idea with 8-byte slots.

1. `call` pushes the **return address**, the address of the next instruction in the caller. Then `call` jumps to the function.
2. The function pushes the caller's `rbp`. This copy is the **saved frame pointer** (sfp).
3. The function sets `rbp` to the current `rsp`. Then it moves `rsp` down to make room for its locals, such as `char buf[8]`.
4. On return, the function moves `rsp` back up and pops the saved frame pointer into `rbp`. Then `ret` pops the return address into `rip`.

Step 4 is the part to remember: the CPU trusts whatever 8 bytes sit in the return-address slot.

**Animation: Following one call and return**
1. main is running. It is about to call greet with a pointer to "Ana".
2. call pushed the return address (the instruction after the call, line 9) and jumped. greet's prologue then saved main's rbp and set up its own frame.
3. rsp moved down 8 more bytes to make room for buf. Nothing is written into buf yet, so it holds leftover bytes.
4. strcpy copies 'A','n','a' and a terminating zero byte into buf: 4 of its 8 bytes.
5. printf prints the greeting.
6. Epilogue: rsp goes back to rbp, the saved rbp is popped into rbp, and ret pops the saved return address into rip.
7. Execution continues exactly where the saved return address said.

Now look at the same events as memory. Each cell below is one 8-byte slot of the stack. Lower addresses are on the left, so the stack grows to the left. But writes into an array go to the right, toward higher addresses.

**Animation: The stack, one 8-byte slot per cell**
1. main's frame: the return address back into the C startup code, main's saved frame pointer, and a local holding the name pointer.
2. call greet pushes the return address into main (ret:mn). rsp moves one slot left.
3. greet pushes main's rbp (the saved frame pointer) and points rbp at it.
4. greet reserves one slot for buf[8]. Its bytes are leftovers from earlier calls.
5. strcpy writes "Ana" into buf. Note what sits immediately to the right of buf: the saved frame pointer, then the return address.
6. Return: rbp gets main's value back, and ret pops ret:mn into rip. greet's slots are abandoned but not erased; the next call will reuse them.

> **warn:** The stack grows toward lower addresses, so people often assume that an overflowing array also spills downward. The array does not spill downward. `strcpy`, `gets` and loops write from `buf[0]` toward `buf[7]` and beyond. That direction is toward *higher* addresses. So the writes go straight into the saved frame pointer and the return address of the same frame.

> **tip:** This is a simplified model. Compilers may add padding between locals, reorder them, keep some values only in registers, or insert a guard value (a *stack canary*). Phones and Apple laptops use ARM64 CPUs. An ARM64 CPU passes the return address in a register first. In functions that make further calls, the return address then goes to the stack. The principle holds on all of these CPUs: control data sits next to local arrays.

**Quiz:** Which value does the CPU use to decide where to continue after `ret`?
A. The saved frame pointer
B. The address of main, which it remembers in a hidden register
C. The 8 bytes in the return-address slot of the current frame
D. The value of buf

*Answer:* C. The 8 bytes in the return-address slot of the current frame. ret pops the top slot of the frame into rip. The CPU does not check where that value came from. If those 8 bytes changed, the return goes somewhere else.

**Quiz:** In the figure, which slot does an over-long string copied into buf hit first?
A. sfp, the saved frame pointer
B. name, main's local
C. ret:mn, the return address
D. Nothing; writes go to lower addresses

*Answer:* A. sfp, the saved frame pointer. Writes go to higher addresses. The slot directly above buf is greet's saved frame pointer, and the return address comes next. A long enough copy goes through both.

## Lesson 4: Stack buffer overflow: when a copy runs past the end

A **buffer** is a fixed-size block of memory that holds data, such as `char buf[8]`. A **buffer overflow** happens when a program writes more data into a buffer than the buffer can hold. The extra bytes land on whatever comes next.

MITRE's Common Weakness Enumeration (CWE) is a public catalogue of bug types. MITRE is a non-profit, and it also runs CVE. CWE calls the stack version CWE-121, *Stack-based Buffer Overflow*. It calls the general case CWE-787, *Out-of-bounds Write*.

The classic cause is a copy that does not know how big its destination is. `gets` (get string) reads a line of input until a newline, however long the line is. `strcpy` (string copy) and `strcat` copy until they reach the source's terminating zero byte. `sprintf` writes as much as the format produces. None of these functions gets the size of the destination.

```
#include <stdio.h>
#include <string.h>

void greet(const char *name) {
    char buf[8];
    strcpy(buf, name);              /* no length check */
    printf("hello %s\n", buf);
}

int main(int argc, char **argv) {
    if (argc > 1) greet(argv[1]);
    return 0;
}
```
*Vulnerable: buf holds 8 bytes, but strcpy copies the whole command-line argument plus its terminator.*

**Animation: Running greet with a 23-character name**
1. main passes argv[1], a 23-character string of A's, to greet. call pushes the return address into main.
2. greet's frame: 8 bytes for buf, then the saved frame pointer and the return address above it.
3. strcpy copies until it finds the terminator: 23 characters plus 1 byte = 24 bytes into an 8-byte buffer.
4. printf still works, reading the long string from buf. Nothing has failed yet.
5. The closing brace compiles to the epilogue and ret, which pops the corrupted return address. 0x0041414141414141 is not even a valid x86-64 address, so the CPU faults on the ret itself and the program crashes.

Here is greet's frame byte by byte. The figure uses the simplified 64-bit layout from the last lesson: 8 bytes of `buf`, the 8-byte saved frame pointer, then the 8-byte return address. x86 stores numbers *little-endian* (least significant byte first). So the return address 0x401176 appears as `76 11 40 00 00 00 00 00`. The addresses are example values.

**Animation: greet's frame as bytes (hex)**
1. Before the copy. buf (blue) holds leftover bytes, then the saved frame pointer (0x7ffc8a2b3e40) and the return address into main (0x401176).
2. Input "Ana": 41 6e 61 plus the 00 terminator. Four bytes used, nothing else touched. This is the case the programmer tested.
3. Input of exactly 8 characters: 8 bytes fill buf, and the terminator 00 lands on the lowest byte of the saved frame pointer. Already one byte too far.
4. Input of 23 'A' characters (0x41). The copy runs through the saved frame pointer and 7 bytes of the return address, then writes the 00 terminator.
5. greet returns. ret loads the slot as 0x0041414141414141. That is not a valid address at all, so the CPU faults and the program crashes. If the input had held a chosen address instead of A's, the return would jump there instead.

**Predict:** buf is 8 bytes. Predict what each input length does: 7 characters, 8 characters, 23 characters.

*Answer:* - **7 characters**: 7 bytes plus the terminator fill buf exactly. Safe.
- **8 characters**: the terminator (byte 9) overwrites the low byte of the saved frame pointer. Often nothing visible happens. Sometimes the caller crashes later. This off-by-one has its own lesson.
- **23 characters**: the copy overwrites the saved frame pointer and return address. On return the program jumps to garbage and crashes.

On the test Mac, an unprotected build survived while the overflow hit only nearby saved data. It crashed (bus error) at the return address. Two checks stopped the copy at once: macOS's checked strcpy, and AddressSanitizer (a compiler feature that checks memory accesses at run time).

That crash is the visible outcome. The dangerous outcome is the one in the last caption: whoever controls the input controls where the function returns. The name for this is **control-flow hijacking**. In the past, attackers put their own machine code in the input and pointed the return address at that code. People named the code *shellcode* because it usually started a command shell.

This course stops at the mechanism. The defences that make hijacking hard are the subject of exploit-mitigations. None of these defences removes the bug itself.

```
clang -g -fsanitize=address -fno-omit-frame-pointer stack_vuln.c -o sv
./sv AAAAAAAAAAAAAAAAAAAAAAA
==37579==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x00016db4a2a8
WRITE of size 24 at 0x00016db4a2a8 thread T0
    #0 in strcpy
    #1 in greet stack_vuln.c:6
    #2 in main stack_vuln.c:11
  This frame has 1 object(s):
    [32, 40) 'buf' (line 5) <== Memory access at offset 40 overflows this variable
SUMMARY: AddressSanitizer: stack-buffer-overflow stack_vuln.c:6 in greet
```
*Real AddressSanitizer output (trimmed) for the 23-character input. The output names the bug, the size of the write (23 characters plus the terminator), the line, and the variable that overflowed.*

```
#include <stdio.h>
#include <string.h>

int greet(const char *name) {
    char buf[8];
    if (strlen(name) >= sizeof buf) {   /* room for the '\0' too */
        fprintf(stderr, "name too long\n");
        return -1;
    }
    memcpy(buf, name, strlen(name) + 1);
    printf("hello %s\n", buf);
    return 0;
}

int main(int argc, char **argv) {
    if (argc > 1) greet(argv[1]);
    return 0;
}
```
*Fixed: check the length (including the terminator) against sizeof buf before the copy. Reject input that does not fit.*

Why the fix works: the copy now happens only after the code has proved the destination is big enough. The size comes from `sizeof buf`, so the size stays correct if someone changes the array. Other safe patterns:

- Use `fgets(buf, sizeof buf, stdin)` instead of `gets`. `fgets` never writes more than the size you give it, including the terminator.
- `snprintf(buf, sizeof buf, "%s", s)` truncates and always terminates.
- Do not use `strncpy` as a safe copy. When the source is too long, `strncpy` fills the buffer but does *not* write a terminator.

`gets` was so dangerous that C11 removed it from the language. The Linux manual page says: "Never use this function."

**Real case: the Morris worm (1988).** On 2 November 1988, a self-copying program, a *worm*, spread across the early Internet. A Cornell University panel concluded that Robert Morris, a Cornell graduate student, was responsible. One of the worm's ways in was `fingerd`, the finger daemon. A daemon is a background service. fingerd answered questions about a machine's users.

MIT's analysis by Mark Eichin and Jon Rochlis explains that fingerd read the request into a stack buffer with `gets`. The worm sent a line longer than the buffer. The overflow built a fake stack frame. So the worm's own small program ran when the procedure returned. Only VAX computers (made by Digital Equipment Corporation) running 4.3BSD, release 4.3 of the Berkeley Software Distribution of Unix, were hit through this route.

The next evening, Keith Bostic of Berkeley posted a fixed fingerd that used `fgets` instead of `gets`. People often quote a figure of 6,000 infected machines. By the MIT authors' own account, that figure was an extrapolation from a guessed 10 percent infection rate.

> **tip:** Defender view:
> 
> - **Prevent**: ban unbounded functions (`gets`, `strcpy`, `strcat`, `sprintf`) in review or with a linter. Enable warnings and test with AddressSanitizer.
> - **Detect**: overflows usually appear first as crashes. Watch crash reports, core dumps (a dead process's saved memory) and the Linux kernel log (`dmesg`, `journalctl -k`). It names processes killed by a segmentation fault. Investigate repeat crashes on odd input.
> - **Respond**: patch, then ask what the bug could have exposed.

**Quiz:** Which change fixes `strcpy(buf, name)` for `char buf[8]` without silently corrupting memory for long names?
A. Make buf 64 bytes so normal names fit
B. Call strcpy twice to check the result
C. Use strncpy(buf, name, sizeof buf) and nothing else
D. Use snprintf(buf, sizeof buf, "%s", name), or reject names with strlen(name) >= sizeof buf

*Answer:* D. Use snprintf(buf, sizeof buf, "%s", name), or reject names with strlen(name) >= sizeof buf. A bigger buffer only moves the limit: a 65-byte name still overflows. strncpy stops at the size but leaves buf unterminated for long names. So the next read runs past the end. snprintf truncates and terminates. An explicit length check rejects the input.

**Quiz:** After 23 'A's, the program crashes on return rather than during strcpy (without AddressSanitizer). Why?
A. strcpy checks the bounds but only reports the error when the function returns
B. The overwrite itself is a legal write into the stack; the damage is only used when ret loads the corrupted return address
C. The operating system checks every write but only kills the process at the next return
D. The return address is read-only until ret runs

*Answer:* B. The overwrite itself is a legal write into the stack; the damage is only used when ret loads the corrupted return address. Writing into the stack is legal: those addresses are mapped and writable. Nothing goes wrong until the program uses the corrupted value. The program uses the value when ret jumps to 0x0041414141414141. That delay is why overflow bugs can be hard to trace without a tool like AddressSanitizer.

## Lesson 5: Heap overflow: corrupting the neighbouring object

The heap has no return addresses, so is a heap overflow harmless? No. A **heap overflow** (CWE-122, *Heap-based Buffer Overflow*) writes past the end of a block you got from `malloc`. The extra bytes go into whatever the allocator put next: another object, or the allocator's own bookkeeping. Objects are full of security-relevant data: permission flags, lengths, and pointers, including pointers to functions.

The example keeps a 16-byte note next to a small session object:

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct session { int is_admin; char user[12]; };

int main(int argc, char **argv) {
    char *note = malloc(16);
    struct session *s = malloc(sizeof *s);
    s->is_admin = 0;
    strcpy(s->user, "ana");
    if (argc > 1)
        strcpy(note, argv[1]);      /* copies past 16 bytes if the note is long */
    printf("user=%s admin=%d\n", s->user, s->is_admin);
    free(s);
    free(note);
    return 0;
}
```
*Vulnerable: the note is 16 bytes, but strcpy copies the whole argument. The program allocated the session object right after the note.*

**Animation: Running heap_vuln with a 17-character note**
1. malloc(16) returns the note's block.
2. malloc for the 16-byte session returns the next block. On the test Mac it started exactly 16 bytes after the note.
3. The session is set up: not an admin, user ana.
4. strcpy copies 17 characters plus the terminator: 18 bytes into 16. Bytes 16 and 17 land in s->is_admin.
5. The program reports the corrupted state as if it were real.

On the test Mac, the two 16-byte blocks were exactly 16 bytes apart. So byte 16 of the note's overflow is byte 0 of the session. The first field of the session is `is_admin`, a 4-byte integer stored little-endian. The figure shows the two blocks as two rows. The second row continues at the address right after the first row.

**Animation: A note and the session object next to it**
1. Two neighbouring heap blocks. The session starts with is_admin = 0 (4 bytes), then the user name "ana".
2. A normal note, "hi", uses 3 bytes. The session is untouched.
3. A 17-character note: 16 A's then B. The 16 A's fill the note; B (0x42) and the terminator land in is_admin.
4. is_admin now reads 0x00000042 = 66. In C any non-zero value is true, so the program now treats ana as an administrator. The test run printed admin=66.
5. A longer note also flattens the user name. The program does not crash, so nothing alerts anyone.

Allocators differ. On Linux, glibc's allocator puts a small header right before every block it returns. The header records the block's size. With glibc, an overflow first overwrites that header. The program may then crash much later, inside an unrelated `malloc` or `free`, far from the buggy line.

In C++ the neighbour is often an object with a *vtable pointer* (virtual function table: a pointer to the list of the class's method addresses). CS161 shows the concept. Overwrite a neighbour's vtable pointer, and the next method call on that neighbour goes through memory the attacker filled.

```
==39051==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x6020000000e0
WRITE of size 41 at 0x6020000000e0 thread T0
    #0 in strcpy
    #1 in main heap_vuln.c:13
0x6020000000e0 is located 0 bytes after 16-byte region [0x6020000000d0,0x6020000000e0)
allocated by thread T0 here:
    #0 in malloc
    #1 in main heap_vuln.c:8
SUMMARY: AddressSanitizer: heap-buffer-overflow heap_vuln.c:13 in main
```
*AddressSanitizer output (trimmed) for a 40-character note. The report shows where the bad write happened. It also shows where the program allocated the 16-byte block, which is often the most useful clue.*

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct session { int is_admin; char user[12]; };

int main(int argc, char **argv) {
    size_t cap = 16;
    char *note = malloc(cap);
    struct session *s = malloc(sizeof *s);
    if (!note || !s) return 1;
    s->is_admin = 0;
    snprintf(s->user, sizeof s->user, "%s", "ana");
    if (argc > 1)
        snprintf(note, cap, "%s", argv[1]);   /* truncates, never writes past cap */
    printf("user=%s admin=%d note=%s\n", s->user, s->is_admin, note);
    free(s);
    free(note);
    return 0;
}
```
*Fixed: the code gives snprintf the block's real size (kept in cap next to the pointer), so snprintf truncates instead of overflowing. The code also checks the malloc results.*

Why the fix works: the size of the destination limits the copy, and that size travels with the pointer (`cap`). Heap code goes wrong most often when it computes the size in one place and does the copy in another. So keep the size and the pointer together, for example in a struct with a pointer and a length.

> **key:** A heap overflow damages whoever happens to be next. You cannot predict who that is. The neighbour depends on the allocator, the sizes and the order of allocations. Treat any heap overflow as able to corrupt any nearby object.

**Quiz:** Why did the 17-character note make ana an admin even though no code assigned is_admin?
A. The 17th byte landed one past the note's block, which on this allocator is the first byte of is_admin
B. strcpy writes a full 32-byte line whatever the input length
C. malloc put is_admin inside the note's own 16 bytes
D. The program freed the session and gave it to the note

*Answer:* A. The 17th byte landed one past the note's block, which on this allocator is the first byte of is_admin. The overflow wrote into memory that the program never meant to touch, and that memory belonged to the session. Nothing assigned is_admin. The overflow overwrote the bytes of is_admin as a side effect.

**Quiz:** On Linux with glibc, a heap overflow often crashes later inside free() rather than at the bad write. What explains that?
A. free() is unsafe
B. The kernel delays signals
C. The overflow corrupted the allocator's size header of the next block, and free() trusts that header
D. glibc does not use headers

*Answer:* C. The overflow corrupted the allocator's size header of the next block, and free() trusts that header. glibc keeps a size header before each block. Overwriting the header does not fault immediately. The allocator only notices, or misbehaves, when it later reads that corrupted size.

## Lesson 6: Out-of-bounds reads: Heartbleed and why leaks matter

Overflows write too far. An **out-of-bounds read** (CWE-125) *reads* too far: the program copies or sends bytes from past the end of a buffer. The read corrupts nothing, and often nothing crashes. So the bug can stay hidden for years. The leak shows whatever sits nearby, and nearby memory in a server is full of secrets:

- private keys and session cookies,
- users' passwords and messages from other requests,
- memory addresses, which help attackers defeat address randomization (the exploit-mitigations course explains why that matters).

The most famous read bug started with a length field that nobody checked.

TLS (Transport Layer Security, the protocol behind HTTPS) has a *heartbeat* extension, defined in RFC 6520. One side sends a small message: a length and that many bytes of payload. The other side echoes the payload back. The echo proves that the connection is alive.

The model below is that echo. The message starts with a 2-byte big-endian length field, then the payload. Big-endian means the most significant byte comes first, the opposite of x86's little-endian order:

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* rec = [len_hi][len_lo][payload ...]; rec_len = bytes really received */
int echo(const unsigned char *rec, size_t rec_len, unsigned char *out) {
    size_t claimed = (size_t)(rec[0] << 8 | rec[1]);   /* sender's length field */
    memcpy(out, rec + 2, claimed);                      /* trusts it */
    return (int)claimed;
}

int main(void) {
    unsigned char *rec = malloc(6);
    memcpy(rec, "\x00\x14" "bird", 6);    /* says 20 bytes, sends 4 */
    unsigned char out[64];
    int n = echo(rec, 6, out);
    printf("echoed %d bytes\n", n);
    free(rec);
    return 0;
}
```
*Vulnerable: the record claims a 20-byte payload, but only 4 bytes arrived. memcpy trusts the claim. With -Wall -Wextra, the compiler even warns that rec_len is never used. That unused value is exactly the bug.*

**Animation: Tracing the over-read**
1. The record is a 6-byte heap block.
2. The record arrives: length bytes 00 14, then "bird". 0x0014 is 20.
3. echo reads the length field from the message. Nothing compares it with rec_len.
4. memcpy copies 20 bytes starting at rec + 2: the 4 payload bytes, then 16 bytes beyond the block. AddressSanitizer reports heap-buffer-overflow, READ of size 20.
5. Without the sanitizer the program carries on and would send all 20 bytes back.

**Animation: A heartbeat that claims more than it sent**
1. The heap: a 6-byte record (2-byte length, then "bird"), and right after it, a buffer from someone else's request still holding a password and a session id.
2. Honest request: length 00 04, payload "bird". The server checks nothing, but copies only 4 bytes, so the reply is just "bird".
3. The request from the code above: length 00 14 (20), payload still only "bird". The server copies 20 bytes starting at the payload.
4. The reply carries "bird" plus 16 bytes the client never sent: another user's password and session id. Nothing crashed, nothing was written, and nothing was logged.

**Real case: Heartbleed (CVE-2014-0160).** The name comes from the TLS heartbeat extension, where the bug lives. heartbleed.com explains that an attack on the bug leaks memory contents from server to client and from client to server.

OpenSSL is the most widely used open-source TLS library. The bug entered the code in December 2011, and OpenSSL shipped it in version 1.0.1 on 14 March 2012. OpenSSL fixed it in 1.0.1g on 7 April 2014. Two groups found the bug independently: Neel Mehta of Google Security, and engineers at Codenomicon, a security testing company.

Each heartbeat could return up to 64 KB of server memory. An attacker could repeat the request easily. Codenomicon attacked their own servers. They recovered certificate private keys, user names and passwords, and emails.

The fix is two checks, added before the code trusts the length:

```
/* ssl/d1_both.c, OpenSSL commit 96db902 (April 2014) */
if (1 + 2 + 16 > s->s3->rrec.length)
    return 0; /* silently discard */
hbtype = *p++;
n2s(p, payload);
if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0; /* silently discard per RFC 6520 sec. 4 */
```
*The real fix: type (1 byte), length (2), payload and at least 16 bytes of padding must fit in rrec.length, the record that arrived. If not, the code drops the message. n2s, an OpenSSL macro, reads a 2-byte number. ssl/t1_lib.c (TLS) got the same check; d1_both.c is the DTLS (TLS over UDP) copy.*

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int echo(const unsigned char *rec, size_t rec_len,
         unsigned char *out, size_t out_len) {
    if (rec_len < 2) return -1;                         /* no length field */
    size_t claimed = (size_t)(rec[0] << 8 | rec[1]);
    if (2 + claimed > rec_len) return -1;               /* the Heartbleed fix */
    if (claimed > out_len) return -1;                   /* and protect out */
    memcpy(out, rec + 2, claimed);
    return (int)claimed;
}

int main(void) {
    unsigned char *rec = malloc(6);
    memcpy(rec, "\x00\x14" "bird", 6);
    unsigned char out[64];
    printf("echo returned %d\n", echo(rec, 6, out, sizeof out));
    memcpy(rec, "\x00\x04" "bird", 6);
    printf("echo returned %d\n", echo(rec, 6, out, sizeof out));
    free(rec);
    return 0;
}

/* output:
echo returned -1
echo returned 4 */
```
*Fixed model: before any copy, the code compares the claimed length with the bytes actually received, and with the size of out. The code rejects the lying request. The honest request still works.*

Why the fix works: the length field is input that the attacker controls. `rec_len` is a fact: how many bytes really arrived. The rule: never let a value from the message decide how much memory to touch. First check that value against the real size of the buffer.

> **tip:** Defender view, from heartbleed.com. **Detect**: an attack left no trace in normal logs. The content was encrypted, so network intrusion detection systems (IDS) gained rules that compare the size of a heartbeat request with the size of the reply.
> 
> **Respond**: patching alone was not enough. Teams had to treat anything that might have leaked as stolen. The steps were to revoke and reissue certificates with new private keys, then have users change passwords. A memory leak's damage outlives the bug.

**Quiz:** Heartbleed never wrote to memory. Why could it still leak private keys?
A. It replaced the key with a known value
B. TLS sends keys in heartbeats
C. It crashed the server, so the server dumped keys to disk
D. It copied up to 64 KB of whatever sat next to the heartbeat buffer into the reply, and server memory held keys and passwords

*Answer:* D. It copied up to 64 KB of whatever sat next to the heartbeat buffer into the reply, and server memory held keys and passwords. An over-read copies nearby memory out. Anything the server process held near that buffer could appear in the reply, including key material and other users' data. The attack needed no write and no crash.

**Quiz:** In the vulnerable echo, which single value should have limited the copy?
A. claimed, the length field from the message
B. rec_len, the number of bytes actually received
C. sizeof out
D. The constant 64

*Answer:* B. rec_len, the number of bytes actually received. claimed is what the sender says. rec_len is what really arrived. The copy must not read past rec_len. A check against sizeof out also protects the destination, but that check would not have stopped the leak.

## Lesson 7: Off-by-one: a single byte too far

An **off-by-one error** (CWE-193) is a count that is one too big or one too small. Two examples: `<=` where the code meant `<`, or a forgotten extra byte for the terminating zero (`'\0'`) of a C string. Another name is *fencepost error*. A fence with ten gaps needs eleven posts, and the classic mistake is to count the gaps instead of the posts. In memory, an off-by-one error means a write of exactly one byte past the end of a buffer.

One byte sounds harmless. It is not harmless, because that one byte can be the lowest byte of a length, a flag or a saved pointer.

```
#include <stdio.h>

void copy_tag(char dst[8], const char *src) {
    int i;
    for (i = 0; i < 8 && src[i] != '\0'; i++)
        dst[i] = src[i];
    dst[i] = '\0';             /* i can be 8: writes dst[8] */
}

int main(int argc, char **argv) {
    char tag[8];
    copy_tag(tag, argc > 1 ? argv[1] : "ok");
    printf("%s\n", tag);
    return 0;
}
```
*Vulnerable: when the source has 8 or more characters, the loop lets i reach 8. The code then writes the terminator to dst[8], one byte past the 8-byte array.*

**Animation: The loop that stops one step too late**
1. copy_tag is called with "12345678": 8 characters for an 8-byte array.
2. The loop copies while i < 8 and the source has characters left.
3. dst[7] = '8' is the last legal write.
4. i becomes 8; i < 8 is false, so the loop exits.
5. dst[i] with i = 8: the terminator is written one byte past the end. AddressSanitizer reports WRITE of size 1.

To see the effect, assume that the 4 bytes after `tag` hold another local variable: an integer `limit = 64` (0x40, stored little-endian as `40 00 00 00`). The compiler decides which variable actually sits there. The next figure shows the principle.

**Animation: One byte past the end**
1. tag holds "ok". Right after it in memory: limit = 64.
2. Copying "1234567": 7 characters, the loop stops at i = 7, and the terminator goes into tag[7]. Exactly full and still correct.
3. Copying "12345678": the loop fills tag[0] to tag[7], exits with i = 8, and writes the terminator into tag[8], the first byte of limit.
4. limit changed from 64 to 0, and tag is no longer terminated inside its own 8 bytes. Every later use of either value is now wrong.

Sometimes the byte after a stack buffer is the saved frame pointer. Then the damage is less obvious. The CS161 notes walk through this case:

1. A change to the lowest byte of the saved frame pointer can make it point somewhere nearby, such as back into the buffer.
2. When the function returns, the caller's frame pointer is now wrong.
3. When the *caller* returns, it reads its "return address" from inside the buffer.

So a single byte past the end can still redirect control, only one return later.

```
==40308==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x00016f20e2c8
WRITE of size 1 at 0x00016f20e2c8 thread T0
```
*AddressSanitizer catches the single byte (WRITE of size 1) with input 12345678. Input 1234567 runs cleanly.*

```
#include <stdio.h>

void copy_tag(char dst[8], const char *src) {
    int i;
    for (i = 0; i < 8 - 1 && src[i] != '\0'; i++)   /* leave room for '\0' */
        dst[i] = src[i];
    dst[i] = '\0';                                  /* i is at most 7 */
}

int main(int argc, char **argv) {
    char tag[8];
    copy_tag(tag, argc > 1 ? argv[1] : "ok");
    printf("%s\n", tag);
    return 0;
}
```
*Fixed: the loop stops at 8 - 1. So the loop copies at most 7 characters, and the terminator always fits inside the array.*

Why the fix works: the loop bound now keeps space for the terminator, so the final write is at index 7 at most. These habits prevent off-by-one errors:

- Write loop bounds as `i < n`, take `n` from `sizeof`, and count the terminator explicitly.
- Prefer functions that take the *whole* buffer size and handle the terminator for you (`snprintf`, `fgets`).
- Test with inputs of exactly the buffer size and one more. Off-by-one errors hide at the boundary.

> **key:** Off-by-one bugs live at the boundary. A test suite that tries length n - 1, n and n + 1 for every buffer finds most of them. AddressSanitizer turns the silent one-byte write into a loud error.

**Quiz:** Which loop writes one byte past `char a[10]`?
A. for (i = 0; i < 10; i++) a[i] = 0;
B. for (i = 9; i >= 0; i--) a[i] = 0;
C. for (i = 0; i <= 10; i++) a[i] = 0;
D. memset(a, 0, sizeof a);

*Answer:* C. for (i = 0; i <= 10; i++) a[i] = 0;. With <= the loop also runs for i = 10, and a[10] is the 11th byte of a 10-byte array. The other three touch exactly indices 0 to 9.

**Quiz:** A bug overwrites only the lowest byte of a saved frame pointer. Why can that one byte still change where the program goes?
A. The program restores the frame pointer into rbp, and later uses rbp to find the caller's saved return address, now in attacker-influenced memory
B. It makes the CPU reset
C. It changes the instruction pointer immediately
D. It cannot; one byte is always harmless

*Answer:* A. The program restores the frame pointer into rbp, and later uses rbp to find the caller's saved return address, now in attacker-influenced memory. The corrupted saved frame pointer becomes the caller's rbp. When the caller returns, it reads its saved values relative to that rbp, which now points into the buffer. So control goes elsewhere one return later.

## Lesson 8: Integer overflow and signedness: when the size math lies

Integers in C have fixed widths. A `uint32_t` (unsigned 32-bit integer) holds 0 to 4,294,967,295. The C standard says that an unsigned result that is too big *wraps around*. The result is reduced modulo $2^{32}$, like a car odometer that goes back to zero after its highest value. For signed integers, overflow is undefined behavior. By default, neither case raises an error.

The wrap matters most when the integer is a **size**. Suppose the code computes how many bytes to allocate, and the computation wraps. The code allocates a small buffer, then writes the large amount it meant to write. The result is an **integer overflow** (CWE-190) that becomes a heap overflow.

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

struct item { uint32_t id; uint32_t qty; uint64_t price; };  /* 16 bytes */

struct item *load(uint32_t count) {
    uint32_t bytes = count * (uint32_t)sizeof(struct item);   /* wraps mod 2^32 */
    struct item *v = malloc(bytes);
    if (!v) return NULL;
    printf("count=%u bytes=%u\n", count, bytes);
    for (uint32_t i = 0; i < count; i++)
        v[i].id = i;                     /* writes count items */
    return v;
}

int main(int argc, char **argv) {
    uint32_t count = argc > 1 ? (uint32_t)strtoul(argv[1], NULL, 0) : 3;
    free(load(count));
    return 0;
}
```
*Vulnerable: the code computes count * 16 in 32 bits. A huge count wraps to a small allocation, but the loop still writes count items.*

$$
\text{bytes} = (268{,}435{,}457 \times 16) \bmod 2^{32} = 4{,}294{,}967{,}312 - 4{,}294{,}967{,}296 = 16
$$
*count = 0x10000001. The true size is just over 4 GB. The 32-bit result is 16 bytes, room for exactly one item.*

**Animation: Tracing load() with a hostile count**
1. A normal file: count = 3, so bytes = 48. The allocation fits three 16-byte items.
2. A crafted file: count = 268435457 (0x10000001). The product needs 33 bits; the top bit is dropped and bytes = 16.
3. malloc(16) succeeds. The NULL check passes, so the code believes it has room for 268 million items.
4. i = 0: v[0].id is written at offset 0, inside the block.
5. i = 1: v[1].id is at offset 16, the first byte past the block. AddressSanitizer stops here with heap-buffer-overflow, WRITE of size 4.

**Animation: The 16-byte block and what follows it**
1. malloc(16) returned room for one item. The next 8 bytes (n) belong to a neighbouring allocation.
2. i = 0 writes id = 0 into bytes 0 to 3. Still inside.
3. i = 1 writes id = 1 into bytes 16 to 19: the neighbour. Without a sanitizer the loop keeps going, writing 16 bytes further each time, until it hits unmapped memory and crashes.

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

struct item { uint32_t id; uint32_t qty; uint64_t price; };

struct item *load(uint32_t count) {
    if (count == 0 || count > 1000000) return NULL;   /* sane limit for this format */
    struct item *v = calloc(count, sizeof *v);       /* calloc checks count*size */
    if (!v) return NULL;
    for (uint32_t i = 0; i < count; i++)
        v[i].id = i;
    return v;
}

int main(int argc, char **argv) {
    uint32_t count = argc > 1 ? (uint32_t)strtoul(argv[1], NULL, 0) : 3;
    struct item *v = load(count);
    printf("%s\n", v ? "loaded" : "rejected");
    free(v);
    return 0;
}
```
*Fixed: calloc(count, size) refuses a multiplication that overflows. A format-specific upper limit rejects absurd counts before the code touches any memory.*

Why the fix works: the code never computes the size with an unchecked multiplication. The Linux `malloc` manual page notes that `calloc` returns an error if `nmemb * size` would overflow. `malloc(n * size)` would not notice.

Sometimes you must do the arithmetic yourself. For that case, Clang and GCC offer checked builtins such as `__builtin_mul_overflow(a, b, &result)`, which returns true if the result did not fit. C23 makes the same idea standard as `ckd_mul` in `<stdckdint.h>`. Either way, detect the overflow before the code uses the result. Never detect it by inspecting the wrapped value afterwards.

**Signedness bugs** are closely related. A *signed* `int` can be negative. `size_t`, the type `memcpy` uses for lengths, cannot be negative. Sometimes code passes a negative `int` where C expects a `size_t`. C then converts the value silently: -1 becomes the largest possible `size_t`.

CWE-195 (*Signed to Unsigned Conversion Error*) covers this bug. The CS161 notes show the pattern:

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int copy_msg(char dst[64], const char *src, int len) {
    if (len > 64) return -1;        /* -1 is not > 64, so it passes */
    memcpy(dst, src, len);          /* -1 becomes SIZE_MAX as a size_t */
    return len;
}

int main(int argc, char **argv) {
    char buf[64], src[64] = "hi";
    int len = argc > 1 ? atoi(argv[1]) : 2;
    printf("%d\n", copy_msg(buf, src, len));
    return 0;
}

/* clang -Wsign-conversion:
warning: implicit conversion changes signedness: 'int' to 'unsigned long'
   with input -1, AddressSanitizer: negative-size-param: (size=-1) */
```
*Vulnerable: the check catches values above 64 but not negative ones. memcpy then sees an enormous length. On macOS the warning appears only with -fsanitize=address or -D_FORTIFY_SOURCE=0, because the default size-checked memcpy hides the conversion.*

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int copy_msg(char dst[64], const char *src, size_t len) {
    if (len > 64) return -1;        /* unsigned: no negative values exist */
    memcpy(dst, src, len);
    return (int)len;
}

int main(int argc, char **argv) {
    char buf[64], src[64] = "hi";
    long v = argc > 1 ? strtol(argv[1], NULL, 10) : 2;
    if (v < 0) { puts("rejected"); return 1; }      /* validate at the boundary */
    printf("%d\n", copy_msg(buf, src, (size_t)v));
    return 0;
}
```
*Fixed: the length is a size_t from the start. The code that converts user input rejects negative numbers at the boundary.*

**Real case: Stagefright (2015).** Stagefright is Android's media library. Joshua Drake of the mobile security company Zimperium found several bugs in its MP4 video parser. Estimates put the number of affected devices at 950 million. The media could arrive in an MMS (Multimedia Messaging Service, picture messaging), and phones processed that media with no tap from the user.

CVE-2015-1538 is an unchecked multiplication. CVE-2015-3824 is in the code for `tx3g` (subtitle) chunks, which allocated `size + chunk_size` bytes. With a huge `chunk_size` from the file, the sum wrapped to a small number. The copy then overflowed the heap block.

Google's August 2015 bulletin fixed the bugs. Google also changed Hangouts and Messenger so that they no longer passed media automatically to the vulnerable process.

Exodus Intel, a security company, and others noticed that one patch was wrong. Mark Brand of Google's Project Zero team explained why. The patch checked `SIZE_MAX - chunk_size <= size`. But `chunk_size` was a 64-bit number, while `SIZE_MAX` on 32-bit phones is $2^{32}-1$. So a large enough value got past the check (CVE-2015-3864).

**Pointer: EternalBlue (MS17-010, 2017).** The bug is a size bug in Windows' SMB (Server Message Block, the file-sharing protocol) server. Microsoft fixed it on 14 March 2017.

Check Point Research, the research team of the security company Check Point, published an analysis. The analysis describes a "wrong casting" bug. The bug is in the code that shrinks a list of file extended attributes (FEA, extra name and value data attached to files). The code updated only the low 2 bytes of a 4-byte size field. So the size grew instead of shrinking, and a buffer in kernel memory overflowed.

The NSA (the US National Security Agency) allegedly developed an exploit for the bug. A group calling itself The Shadow Brokers leaked the exploit on 14 April 2017. Later, WannaCry, a self-spreading ransomware worm, used the exploit. The advanced-memory-exploitation course studies the bug in detail.

> **key:** Every allocation size and every length passed to memcpy should come from a computation that cannot overflow. Each of these values should also be a value that cannot be negative. When a size comes from a file or a packet, first validate it against the real data.

**Quiz:** An image file gives a width w and a height h. The code does `uint32_t n = w * h * 4; char *px = malloc(n);`, then writes `w * h * 4` bytes. What is the bug?
A. None: malloc checks the size
B. The only bug is that the code does not check malloc's result
C. malloc cannot allocate images
D. `w * h * 4` can wrap in 32 bits, so px is smaller than the bytes later written

*Answer:* D. `w * h * 4` can wrap in 32 bits, so px is smaller than the bytes later written. For a large enough w and h, the product exceeds 4,294,967,295 and wraps, so the allocation is small. The later writes use the true size and overflow. A NULL check on malloc's result does not help, because malloc succeeds. Fix: check each multiplication (calloc or __builtin_mul_overflow) and limit w and h.

**Quiz:** The first Stagefright tx3g patch was `if (SIZE_MAX - chunk_size <= size)`. Why could an attacker still bypass it on 32-bit phones?
A. SIZE_MAX is smaller on 64-bit phones, so the check was too strict
B. chunk_size was a 64-bit value bigger than SIZE_MAX, so SIZE_MAX - chunk_size itself wrapped and the check passed
C. The check ran after the allocation instead of before it
D. The check compared signed and unsigned values, so -1 passed

*Answer:* B. chunk_size was a 64-bit value bigger than SIZE_MAX, so SIZE_MAX - chunk_size itself wrapped and the check passed. The check assumed that both sides were 32-bit size_t values. A 64-bit chunk_size above 2^32 - 1 made the subtraction give a wrapped result, so the check did not reject the input. Overflow checks must use the actual types involved.

## Lesson 9: Use-after-free and double free: dangling pointers

A **use-after-free** (UAF, CWE-416) is a temporal bug: the program frees a block, keeps a pointer to it, and uses that pointer later. CWE calls such a pointer a **dangling pointer**: a pointer that no longer points to valid memory. The problem is not that freed memory disappears. The problem is that the allocator *reuses* the memory. The next allocation of a similar size often gets the very same address. Then the old pointer and the new owner share memory, and each one corrupts what the other reads.

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct session { int is_admin; char user[12]; };

int main(void) {
    struct session *s = malloc(sizeof *s);
    s->is_admin = 0;
    strcpy(s->user, "ana");
    free(s);                              /* logout: memory goes back */

    char *note = malloc(16);              /* same size: may reuse it */
    memset(note, 'A', 16);                /* attacker-chosen bytes */

    printf("same block? %s\n", (void *)note == (void *)s ? "yes" : "no");
    printf("admin=%d\n", s->is_admin);    /* dangling pointer read */
    free(note);
    return 0;
}
```
*Vulnerable: the code frees s at logout but still uses s afterwards. The note that the code allocates next has the same size.*

**Animation: Following the dangling pointer**
1. The session gets a 16-byte block.
2. It is filled in.
3. free(s) returns block X to the allocator, but s still holds its address.
4. A new 16-byte request. The allocator reuses block X.
5. The note's owner writes 16 'A' bytes into block X.
6. Reading through the stale s sees the note's bytes as is_admin.

**Animation: A dangling pointer meets a new owner**
1. malloc gives the session a 16-byte block. s points to it: is_admin = 0, user "ana".
2. free(s): the block goes back to the allocator. s still holds the address. It is now a dangling pointer.
3. malloc(16) for the note returns the same block. On the test Mac the program printed "same block? yes".
4. The note's owner fills it with 'A' (0x41), as an attacker-supplied message would.
5. Reading is_admin through s now reads 0x41414141 = 1094795585, which is non-zero, so true. The test run printed admin=1094795585.

```
==41503==ERROR: AddressSanitizer: heap-use-after-free on address 0x6020000000d0
READ of size 4 at 0x6020000000d0 thread T0
    #0 in main uaf_vuln.c:17
freed by thread T0 here:
    #0 in free
    #1 in main uaf_vuln.c:11
previously allocated by thread T0 here:
    #0 in malloc
    #1 in main uaf_vuln.c:8
```
*AddressSanitizer output (trimmed). AddressSanitizer delays reuse of freed memory. So it can show you the bad read, where the code freed the block, and where the code allocated it.*

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct session { int is_admin; char user[12]; };

static void session_end(struct session **sp) {
    free(*sp);
    *sp = NULL;                 /* no dangling copy left behind */
}

int main(void) {
    struct session *s = malloc(sizeof *s);
    if (!s) return 1;
    s->is_admin = 0;
    strcpy(s->user, "ana");
    session_end(&s);

    char *note = malloc(16);
    if (!note) return 1;
    memset(note, 'A', 16);

    if (s != NULL)              /* the check now means something */
        printf("admin=%d\n", s->is_admin);
    else
        puts("no session");
    free(note);
    return 0;
}
```
*Fixed: a helper does the free and also clears the caller's pointer. The later check sees NULL instead of a stale address.*

Why the fix works, and its limits: after `session_end(&s)`, `s` is NULL. The code can now tell that the session is gone. An accidental use crashes on address 0 instead of reading someone else's data.

Dereferencing NULL is a bug class of its own: CWE-476, *NULL Pointer Dereference*, in the 2025 CWE Top 25. In an ordinary program, a NULL dereference is a crash, a denial of service. That is why the fixed code checks `s != NULL` before every use.

But setting one pointer to NULL does not clear *other copies* of the pointer. Real UAFs usually involve a second pointer elsewhere: in a list, a callback, or another thread. The lasting fix is a clear owner for every object. Everything else borrows the object only while the owner keeps it alive.

A **double free** (CWE-415) means freeing the same block twice. Usually one free is on an error path and one is in cleanup. CWE explains that a double free can corrupt the allocator's internal lists. A double free can even make two later `malloc` calls return the same pointer. That recreates the shared-memory situation of a UAF.

```
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
    (void)argv;
    char *buf = malloc(32);
    if (!buf) return 1;
    strcpy(buf, "draft");
    if (argc > 1) free(buf);    /* error path frees ... */
    free(buf);                  /* ... and so does cleanup: double free */
    return 0;
}

/* with an argument, AddressSanitizer: attempting double-free
   without ASan on the test Mac: the allocator detected it and aborted */
```
*Vulnerable: the error path and the cleanup path both free buf.*

```
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
    (void)argv;
    char *buf = malloc(32);
    if (!buf) return 1;
    strcpy(buf, "draft");
    if (argc > 1) { free(buf); buf = NULL; }
    free(buf);                  /* free(NULL) does nothing */
    return 0;
}
```
*Fixed: after the free, set the pointer to NULL. The C standard defines free(NULL) to do nothing, so the cleanup line is now harmless.*

**Real case: Chrome CVE-2019-13720.** Anton Ivanov and Alexey Kulaev of the security company Kaspersky found attackers exploiting this use-after-free as a zero-day. Recall that a zero-day is a bug attackers use before a fix exists. Google's Project Zero, its team of vulnerability researchers, published a root cause analysis (RCA). The bug was in WebAudio, the browser's audio-processing feature, in Blink, Chrome's rendering engine.

Two threads used the same `ConvolverNode` object. Threads are paths of execution that run at the same time in one program and share its memory. A lock lets only one thread at a time run the code it guards. The audio thread ran `Process()` while it held a lock. But the main thread's `SetBuffer(null)` freed the `reverb_` member *without* taking that lock. The audio thread could then use the freed object.

Chrome 78.0.3904.87 fixed the bug on 31 October 2019. The attackers paired it with a Windows privilege-escalation bug, CVE-2019-1458.

**Animation: CVE-2019-13720: two threads, one object**
1. The audio rendering thread takes the lock and starts Process(), which uses reverb_.
2. Meanwhile JavaScript sets convolver.buffer = null. SetBuffer runs on the main thread and frees reverb_, without taking the lock.
3. Process() keeps using reverb_ after it was freed: a use-after-free caused by missing synchronization.
4. The RCA names the root cause: SetBuffer lacked the lock. Taking process_lock_ before freeing makes the free wait until Process() is done.

> **tip:** Defender view. **Prevent**: give each object one owner, set pointers to NULL after free, and lock objects that threads share.
> 
> **Detect**: AddressSanitizer in tests and fuzzing (running a program on many generated inputs) finds UAFs reliably. In production, allocator crashes are a signal. Project Zero ran *variant analysis* (a hunt for similar bugs) with CodeQL. GitHub Security Lab later published more WebAudio UAFs.
> 
> **Respond**: browsers patch by auto-update, so keep it unblocked.

> **key:** Chromium reports that about 70 percent of its high-severity security bugs are memory safety problems. Chromium also reports that half of those are use-after-free bugs. In a large C++ program, lifetimes are the hardest promise to keep by hand.

**Quiz:** The code does `free(p); p = NULL;` but still crashes with a use-after-free. What is the most likely reason?
A. Another variable, such as an entry in a list, still holds a copy of the old address
B. free(NULL) is undefined, so the cleanup line is the real bug
C. p = NULL only takes effect when the function returns
D. AddressSanitizer is reporting a false alarm

*Answer:* A. Another variable, such as an entry in a list, still holds a copy of the old address. Clearing p clears only that one variable. Any other copy of the pointer still dangles. So real UAFs are usually ownership or synchronization bugs, as in the Chrome case, not a forgotten NULL.

**Quiz:** In CVE-2019-13720, which change removes the bug?
A. Set reverb_ to null right after freeing it in SetBuffer
B. Make reverb_ a global so it is never freed early
C. Take the same lock in SetBuffer that Process() holds, before freeing reverb_
D. Check in Process() whether reverb_ is null before each use, without a lock

*Answer:* C. Take the same lock in SetBuffer that Process() holds, before freeing reverb_. The two threads disagreed about who may touch reverb_ and when. When both sides hold process_lock_, the free cannot happen while Process() uses the object. Nulling the pointer, or checking it without the lock, still leaves a window. In that window, one thread frees the object while the other is in the middle of using it.

## Lesson 10: Uninitialized memory and type confusion

**Uninitialized memory** is memory that the program reads before anything writes to it (CWE-457, *Use of Uninitialized Variable*; CWE-908 for resources in general). In C, a local variable without an initializer holds whatever bytes were already on the stack. `malloc` returns a block with whatever bytes were already there. Those leftover bytes are not random noise. They are the remains of earlier work, such as an earlier function's secret.

The Google paper from lesson 1 calls this area *initialization safety*. The paper notes that bugs in this area lead to information disclosure.

```
#include <stdio.h>
#include <string.h>

void check_password(void) {
    char secret[16];
    strcpy(secret, "hunter2");       /* left on the stack when we return */
    (void)secret;
}

void build_reply(void) {
    char reply[16];                  /* never initialised */
    printf("reply: %.15s\n", reply); /* sends whatever was there */
}

int main(void) {
    check_password();
    build_reply();                   /* reuses the same stack bytes */
    return 0;
}

/* output, clang -O0 on the test Mac:
reply: hunter2 */
```
*Vulnerable: the code never initializes reply. reply occupies the same stack bytes that secret used a moment earlier.*

**Animation: Stack bytes outlive the function that wrote them**
1. check_password runs. Its frame includes secret[16] at these stack addresses.
2. strcpy writes "hunter2" and a terminator into secret.
3. check_password returns. The frame is abandoned, but returning does not erase it: the bytes stay.
4. build_reply is called next and its frame lands on the same addresses. reply[16] starts out holding hunter2.
5. Fixed version: char reply[16] = {0} zeroes all 16 bytes first, so the old secret is gone before anything reads it.

```
#include <stdio.h>
#include <string.h>

void check_password(void) {
    char secret[16];
    strcpy(secret, "hunter2");
    (void)secret;
}

void build_reply(void) {
    char reply[16] = {0};            /* every byte starts at zero */
    snprintf(reply, sizeof reply, "ok");
    printf("reply: %s\n", reply);
}

int main(void) {
    check_password();
    build_reply();
    return 0;
}
```
*Fixed: reply gets an initializer in its declaration. Then a bounded write fills it.*

Tools help here, but unevenly. Clang warns about simple cases. Take an `int ok;` that only one branch sets. Clang reports *variable 'ok' is used uninitialized whenever 'if' condition is false* (`-Wsometimes-uninitialized`, enabled by `-Wall`). Clang did *not* warn about the `reply` array above.

MemorySanitizer (MSan) is a Clang tool that tracks which bytes were ever written. MSan reports uses of uninitialized memory at run time. MSan runs only on Linux, NetBSD and FreeBSD (not macOS), and it makes programs about 3x slower. Clang's `-ftrivial-auto-var-init=zero` option fills every local variable with zeros automatically. With that option, the vulnerable program above printed an empty reply.

**Type confusion** (CWE-843, *Access of Resource Using Incompatible Type*) is the type-safety family: code uses memory that holds one type as another type. A common C shape is a *tagged union*. A tagged union is a struct with a `kind` field that says which member of a union is valid. If code forgets to check the tag, the code can use a number as a pointer:

```
#include <stdio.h>
#include <stdlib.h>

enum kind { NUM, STR };
struct value { enum kind kind; union { long num; const char *str; } u; };

void show(const struct value *v) {
    printf("%s\n", v->u.str);        /* assumes STR, never checks kind */
}

int main(int argc, char **argv) {
    struct value a = { STR, { .str = "ana" } };
    struct value b = { NUM, { .num = 1234 } };
    show(&a);
    if (argc > 1) b.u.num = strtol(argv[1], NULL, 0);  /* attacker picks the number */
    show(&b);                        /* 1234 is used as an address */
    return 0;
}
```
*Vulnerable: show() always reads the union as a string pointer. For b, the 8 bytes hold the number 1234.*

**Animation: show() reads a number as a pointer**
1. show(&a): a really holds a string, so reading u.str happens to be right.
2. show(&b): b.kind is NUM and the union holds the number 1234.
3. show() ignores kind and reads the same 8 bytes as a char pointer: address 0x4d2. printf tries to read a string there and the program crashes.

**Animation: The same 8 bytes, read as two types**
1. struct value b in memory: kind = NUM (0), 4 bytes of padding, then the 8-byte union holding 1234 = 0x4d2 (little-endian).
2. Correct reading: kind says NUM, so the union holds a long. Value 1234.
3. show() skips the tag and reads the same bytes as a char pointer: address 0x4d2. AddressSanitizer reported SEGV on unknown address 0x4d2.
4. If an attacker can choose the number, they choose the address the program reads from. That is why type confusion is a serious bug class, not just a crash.

```
#include <stdio.h>
#include <stdlib.h>

enum kind { NUM, STR };
struct value { enum kind kind; union { long num; const char *str; } u; };

void show(const struct value *v) {
    switch (v->kind) {               /* read the tag before the payload */
    case STR: printf("%s\n", v->u.str); break;
    case NUM: printf("%ld\n", v->u.num); break;
    default:  fprintf(stderr, "bad kind\n"); abort();
    }
}

int main(int argc, char **argv) {
    struct value a = { STR, { .str = "ana" } };
    struct value b = { NUM, { .num = 1234 } };
    show(&a);
    if (argc > 1) b.u.num = strtol(argv[1], NULL, 0);
    show(&b);
    return 0;
}
```
*Fixed: the code checks the tag before it interprets the payload. An unknown tag stops the program, so the code never guesses.*

Why the fix works: the code reads the union only as the type that the tag says it holds. In C++, the same bug appears as a cast of a base-class pointer to the wrong derived class. Type confusion is common in browser JavaScript engines, where an optimizing compiler wrongly assumes an object's type.

Project Zero keeps a list of root cause analyses of zero-days exploited in the wild. Examples on the list include Firefox CVE-2019-17026 (type confusion in IonMonkey, Firefox's optimizing JavaScript compiler) and Chrome CVE-2021-30551 (type confusion in V8, Chrome's JavaScript engine).

> **key:** Uninitialized reads leak what came before. Type confusion reinterprets what is there. In spirit, the fix for both is the same: never let code read bytes whose meaning it has not established. Initialize first, and check tags before use.

**Quiz:** build_reply never touched check_password's variable. Why did build_reply print hunter2?
A. printf prints its previous output again when a buffer is empty
B. The compiler merged the two arrays on purpose
C. check_password returned the secret in a register that printf read
D. Both functions' frames used the same stack addresses, and returning from check_password left its bytes in place

*Answer:* D. Both functions' frames used the same stack addresses, and returning from check_password left its bytes in place. The program reuses frames but does not wipe them. The uninitialized reply started with the bytes that check_password left behind.

**Quiz:** What is the best fix for show() in the tagged-union example?
A. Cast `v->u.num` to a pointer explicitly
B. Switch on `v->kind` and read only the member the tag names; reject unknown tags
C. Make the union bigger
D. Catch the crash with a signal handler

*Answer:* B. Switch on `v->kind` and read only the member the tag names; reject unknown tags. The bug is a read of a member that the tag does not vouch for. A tag check first removes the confusion. A cast only hides the confusion. Catching the crash still leaves a read from a chosen address possible.

## Lesson 11: Format string bugs: when user text becomes instructions

`printf` (print formatted) takes a **format string** as its first argument. The format string says how to print the remaining arguments: `%d` for an integer, `%s` for a string, `%p` for a pointer. The function trusts the format completely. For every `%` directive, it fetches the next argument from the place where arguments are passed (registers, then the stack). printf fetches the argument whether or not the caller passed one.

A **format string bug** (CWE-134, *Use of Externally-Controlled Format String*) happens when code passes user text *as* the format: `printf(name)` instead of `printf("%s", name)`. Any `%` in the user's text becomes an instruction.

```
#include <stdio.h>

void log_user(const char *name) {
    printf(name);              /* the user's text is the format */
    printf("\n");
}

int main(int argc, char **argv) {
    log_user(argc > 1 ? argv[1] : "ana");
    return 0;
}
```
*Vulnerable: the code uses the user's name as the format string.*

**Animation: printf reading arguments nobody passed**
1. Input "ana": no % signs, so the format just prints itself.
2. Input "%p %p %p": printf sees three directives and fetches three pointer arguments. None were passed.
3. It prints whatever was in those argument locations. On the test Mac these looked like stack and library addresses. A leak, from one line of logging.
4. The %n directive goes further: it writes the number of characters printed so far to the address given by the next argument. With user-controlled %n, the print call can write to memory.

**Animation: Where printf looks for its arguments**
1. Simplified view of the argument area when log_user calls printf(name). Only the format pointer was passed; the next slots hold leftovers.
2. First %p: printf takes the next slot as argument 1 and prints it.
3. Second and third %p: it keeps walking. More % signs read further.
4. Fixed call printf("%s", name) plus a newline: the format is a constant with one %s, and name is passed as that one argument. The user's % signs are printed as plain characters.

The Linux `printf` manual page states the risk plainly. Code such as `printf(foo);` often indicates a bug. If `foo` comes from untrusted input, it may contain `%n`, "causing the printf() call to write to memory and creating a security hole."

The CS161 notes give a summary: with a format string bug, assume that the attacker can read memory and can take control of the program.

```
#include <stdio.h>

void log_user(const char *name) {
    printf("%s\n", name);      /* fixed format; name is only data */
}

int main(int argc, char **argv) {
    log_user(argc > 1 ? argv[1] : "ana");
    return 0;
}

/* ./ff '%p %p %p'  prints:  %p %p %p */
```
*Fixed: the format is a string literal, and the user's text is only data.*

The fix works because `printf` interprets only its first argument. When that argument is a constant that you wrote, user input can never add directives. The same rule applies to every function in the family: `fprintf`, `sprintf`, `snprintf`, `syslog` (the Unix call that writes to the system log), and your own wrappers.

This bug class is unusually easy to catch at compile time. Clang enables `-Wformat-security` by default. For this program, Clang printed: *format string is not a string literal (potentially insecure)*. It also printed a note that suggests `"%s", `. You can turn that warning into an error with `-Werror=format-security`. Then the bug cannot be merged at all.

> **tip:** Defender view.
> 
> **Prevent**: never pass a format string that is not a literal. Make `-Werror=format-security` part of the build. Mark your own printf-style functions with `__attribute__((format(printf, 1, 2)))`, so that the compiler checks their callers too.
> 
> **Detect**: log lines with raw `%p`, `%x` or `%n` sequences suggest that someone is probing. So do hex addresses where a name should be.
> 
> **Respond**: fix the call site. Then search for other calls whose format is not a quoted string.

**Quiz:** Which call is safe when `msg` comes from a network client?
A. printf(msg);
B. syslog(LOG_INFO, msg);
C. fprintf(stderr, "%s", msg);
D. sprintf(out, msg);

*Answer:* C. fprintf(stderr, "%s", msg);. Only fprintf with a literal "%s" keeps msg as data. syslog and sprintf also take a format string. So passing msg to them has the same bug as printf(msg).

**Quiz:** Input `%p %p %p` printed three hex values. What were they?
A. The contents of the argument registers and stack slots where printf expected arguments, left over from earlier code
B. Random numbers generated by printf
C. The addresses of the three % signs
D. An error message

*Answer:* A. The contents of the argument registers and stack slots where printf expected arguments, left over from earlier code. printf fetched three pointer-sized arguments from the place where arguments live. The caller passed none, so printf read leftovers. Here the leftovers included stack and library addresses. That read is an information leak.

## Lesson 12: Finding memory bugs: warnings, sanitizers, Valgrind and fuzzing

Most of the bugs in this course do not crash right away, so ordinary tests miss them. To find them, you need tools that make memory errors loud. There are four layers, from cheapest to deepest:

1. **Compiler warnings**: `-Wall -Wextra`, plus `-Wformat-security` and `-Wsign-conversion`. They are free and instant. They caught three of this course's bugs: the format string, the signed length, and the unused `rec_len` in the Heartbleed model.
2. **AddressSanitizer** (ASan): a compiler option that checks every memory access while the program runs.
3. **Valgrind Memcheck**: a tool that checks an unmodified program by running it on a simulated CPU.
4. **Fuzzing**: a method that generates huge numbers of inputs to drive the program into its bugs while the sanitizer watches.

**AddressSanitizer** is part of Clang and GCC. To use it, compile with `-fsanitize=address`. Its documentation lists what it finds:

- out-of-bounds accesses to heap, stack and globals
- use-after-free
- use-after-return and use-after-scope (using a local variable after its function returned or its block ended)
- double free and invalid free
- leaks

ASan keeps a *shadow memory*: one shadow byte describes every 8 bytes of program memory. ASan marks the bytes around each object as forbidden *redzones*. Before each access, it checks the shadow. The typical slowdown is 2x.

ASan stops at the first error. The documentation says that it does not produce false alarms. ASan is a testing tool: its runtime is not meant to be linked into production programs.

```
clang -O1 -g -fsanitize=address -fno-omit-frame-pointer prog.c -o prog

How to read an ASan report:
  ERROR: AddressSanitizer: heap-use-after-free     <- bug class
  READ of size 4 at 0x6020000000d0 thread T0       <- read or write, how many bytes
      #0 in main uaf_vuln.c:17                     <- where it happened
  freed by thread T0 here:  ... uaf_vuln.c:11      <- (UAF) where it was freed
  previously allocated by thread T0 here: ... :8   <- where it was allocated
  Shadow bytes around the buggy address: ...       <- redzone map, for experts
```
*The flags come from the AddressSanitizer documentation. -O1 gives reasonable speed. -g and -fno-omit-frame-pointer give readable stack traces.*

**Valgrind** is named after the main entrance to Valhalla in Nordic mythology. The Valgrind FAQ explains that the first choice, Heimdall, was taken. The default Valgrind tool, **Memcheck**, needs no recompilation. Memcheck runs the program on a simulated CPU and tracks every byte. It reports invalid reads and writes, use of uninitialised values (*Conditional jump or move depends on uninitialised value(s)*), bad frees and leaks. The price is speed: the quick start guide says that programs run 20 to 30 times slower.

Valgrind runs on Linux and some other systems. It does not run on current Apple Silicon Macs, so this course's runs used ASan.

**Animation: How much slower a program runs under each checker**
1. Typical slowdowns from each tool's documentation: ASan about 2x, MemorySanitizer about 3x, Valgrind Memcheck 20 to 30x (drawn at 25). Real numbers depend on the program.
2. The tradeoff: compile-time tools (ASan, MSan) are fast enough to run whole test suites and fuzzers; Valgrind needs no rebuild, which helps with binaries you cannot recompile.

**Fuzzing** means feeding a program enormous numbers of generated inputs and watching for crashes. The term comes from a 1988 class project at the University of Wisconsin. Barton Miller, a professor there, set the project. The project fed random characters to Unix utilities and found that many of them crashed. Miller chose the name *fuzz* to evoke random, unstructured data.

Modern fuzzers are *coverage-guided*. One example is libFuzzer, part of LLVM (the compiler project Clang belongs to). libFuzzer "tracks which areas of the code are reached, and generates mutations on the corpus of input data in order to maximize the code coverage". The corpus is the set of saved inputs. The fuzzer keeps an input that reaches new code and mutates it further. It saves an input that triggers an ASan error as a crash reproducer.

You write a small *harness* function that passes the fuzzer's bytes to the code under test:

```
#include <stddef.h>
#include <stdint.h>
#include <string.h>

int echo(const unsigned char *rec, size_t rec_len, unsigned char *out) {
    size_t claimed = (size_t)(rec[0] << 8 | rec[1]);
    memcpy(out, rec + 2, claimed);          /* the bug from the Heartbleed lesson */
    return (int)claimed;
}

/* libFuzzer calls this with millions of generated inputs */
int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    unsigned char out[65536];
    if (size < 2) return 0;
    echo(data, size, out);
    return 0;
}

/* clang -g -fsanitize=fuzzer,address fuzz_echo.c -o fz && ./fz corpus
   ERROR: AddressSanitizer: heap-buffer-overflow ... READ of size 3598
       in echo fuzz_echo.c:7
   Test unit written to ./crash-71853c6197a6a7f222db0f1978c7cb232b87c5ee */
```
*A libFuzzer harness for the Heartbleed model. On the test machine, it found the over-read within seconds, from an empty corpus, and saved the input that triggers it. Apple's Xcode clang ships without libFuzzer, so on a Mac use LLVM's own clang (for example, from Homebrew).*

**Animation: One turn of a coverage-guided fuzzer**
1. The fuzzer keeps a corpus: inputs that each reached some new code.
2. It picks an input and mutates it: flips bits, changes lengths, splices inputs together.
3. The harness runs the code under test, built with ASan and coverage counters.
4. If the input reached new code, it joins the corpus, so the fuzzer digs deeper next time.
5. If ASan reports an error, the input is saved as a crash file: a ready-made, reproducible bug report.

At scale, Google runs **OSS-Fuzz**, a free continuous fuzzing service for open-source projects. The OSS-Fuzz site says that Google found thousands of security vulnerabilities and stability bugs by fuzzing Chrome components this way. Codenomicon found Heartbleed while improving SafeGuard, a feature of Defensics, its protocol fuzz-testing tool. The fuzzing-vuln-research course covers harnesses and triage in depth.

In production, sanitizers are off, so the signals are crashes:

- crash reporters and core dumps
- `SIGSEGV` (the segmentation fault signal) in service logs
- `SIGABRT` (the abort signal, raised when the allocator or a check gives up) in service logs
- allocator abort messages

Treat a crash on unusual input as a security lead until you can prove otherwise.

> **key:** Run the cheap layers on every change: warnings as errors, unit tests under ASan, and a fuzzer on every parser of untrusted input. One of these layers would have caught most memory bugs in this course before release. The [OpenSSF compiler hardening guide](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html) (Open Source Security Foundation) lists the warning and hardening flags to turn on.

**Quiz:** A team ships a C library that parses image files from the internet. Which single practice would most likely have caught the Stagefright-style size bugs before release?
A. Code comments explaining each size
B. Increasing all buffer sizes by 50 percent
C. Running the parser under a debugger once
D. Coverage-guided fuzzing of the parser built with AddressSanitizer

*Answer:* D. Coverage-guided fuzzing of the parser built with AddressSanitizer. Fuzzing generates exactly the strange sizes and lengths that trigger overflow and wraparound bugs. ASan turns each silent overflow into a precise report. Comments and one debugger run do not explore inputs. Bigger buffers only move the boundary.

**Quiz:** Why is AddressSanitizer usually not enabled in production builds?
A. It only works on Windows
B. Its documentation calls the runtime a testing tool, not designed for security-sensitive production use, and it costs about 2x speed and more memory
C. It produces many false alarms
D. It removes bounds checks

*Answer:* B. Its documentation calls the runtime a testing tool, not designed for security-sensitive production use, and it costs about 2x speed and more memory. ASan is precise: its docs say that it has no false alarms. But it slows programs about 2x and uses extra memory. Also, its developers did not build its runtime with production security constraints in mind. ASan belongs in testing, CI (continuous integration: the build and tests that run on every change) and fuzzing.

## Lesson 13: Why memory-safe languages remove whole bug classes

Every fix in this course was a check that a human had to remember: a bound here, a NULL there, a lock, a tag. A **memory-safe language** (MSL) makes the language or its compiler enforce those checks. Then programmers cannot write whole classes of bugs in normal code.

The joint guidance *The Case for Memory Safe Roadmaps* (December 2023) lists C#, Go, Java, Python, Rust and Swift as examples. CISA (the US Cybersecurity and Infrastructure Security Agency), the NSA (National Security Agency) and the FBI wrote the guidance. The cybersecurity agencies of Australia, Canada, the United Kingdom and New Zealand are also authors.

MSLs use two main techniques:

- run-time bounds checks
- either garbage collection or compile-time ownership rules for lifetimes

**Bounds checks** turn a silent overflow into an immediate, contained failure. In Rust, Go and Java, the program checks every array or slice index at run time:

- Rust: the program *panics* (stops the thread with an error) instead of reading past the end.
- Go: the language specification says that for an out-of-range index "a run-time panic occurs".
- Java: the access throws `ArrayIndexOutOfBoundsException`.

[The Rust book](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html) explains why bounds checks matter, with the same example as this course. In C, reading past the end is undefined behavior: a buffer overread that can expose data an attacker shouldn't see.

```
// Rust                                   rustc oob.rs && ./oob
fn main() {
    let buf = [0u8; 8];
    let i = std::env::args().count() + 10;   // 11, known only at run time
    println!("{}", buf[i]);
}
// thread 'main' panicked at oob.rs:5:20:
// index out of bounds: the len is 8 but the index is 11

// Go: the same index on a slice of length 8
// panic: runtime error: index out of range [11] with length 8
```
*Real output from both programs on the test machine. The bad index stops the program at the faulting line. The program does not read a neighbour's bytes.*

Languages handle **lifetimes** in two ways. Go, Java, C# and Python use a *garbage collector* (GC). The GC frees memory automatically, but only when no reference to it remains. So a dangling pointer cannot exist.

Rust has no garbage collector. Instead, it uses **ownership**, with three rules from the Rust book:

1. Each value has an owner.
2. There can be only one owner at a time.
3. When the owner goes out of scope, the value is dropped (freed).

The **borrow checker**, part of the compiler, proves that every reference ends before the value it points to is dropped. The book notes the payoff: these rules prevent double free, and "references will never be dangling references" ([chapter 4.2](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)).

```
// uaf.rs: the C use-after-free, written in Rust
struct Session { is_admin: bool, user: String }

fn main() {
    let s = Box::new(Session { is_admin: false, user: String::from("ana") });
    drop(s);                      // free it
    println!("{}", s.is_admin);   // use after free?
}

// rustc uaf.rs
// error[E0382]: borrow of moved value: `s`
//   |     drop(s);
//   |          - value moved here
//   |     println!("{}", s.is_admin);
//   |                    ^^^^^^^^^^ value borrowed here after move
```
*The compiler refuses the program. drop(s) takes ownership of s, so any use of s afterwards is a compile error, not a security bug. (Output trimmed.)*

**Animation: Which defence removes which bug class**
1. The bug classes from this course, on the left; language features on the right.
2. Bounds checks on every index and slice remove spatial bugs: stack and heap overflows, over-reads and off-by-ones become a panic or exception.
3. Ownership with a borrow checker (Rust), or garbage collection (Go, Java), removes temporal bugs: use-after-free and double free.
4. Mandatory initialization removes uninitialized reads; checked types and tagged enums remove most type confusion.
5. Rust's unsafe blocks, and native code reached from Java, switch these checks off. They are kept small so they can be reviewed hard.

Does this matter in practice? Yes, say the numbers from the people who maintain the biggest C and C++ codebases:

- **Microsoft**: BlueHat IL 2019 was a Microsoft security conference. There, the Microsoft Security Response Center (MSRC) looked at the vulnerabilities it fixed with a security update each year, 2006 to 2018. MSRC reported that about 70 percent of them were memory safety issues.
- **Chromium**: around 70 percent of high-severity security bugs are memory safety problems, based on 912 bugs since 2015. Half of those are use-after-free.
- **Android**: memory safety bugs fell as new code shifted to Rust, Java and Kotlin (a memory-safe language that compiles to the same bytecode as Java). They fell from 76 percent of Android's vulnerabilities in 2019 to 35 percent in 2022. Google reported zero memory safety vulnerabilities found in Android's Rust code up to then. Google later reported 24 percent for 2024 and under 20 percent for 2025.
- **Zero-days**: CISA cites Project Zero's finding that 67 percent of zero-days in 2021 were memory safety bugs.

**Animation: Share of vulnerabilities that are memory safety bugs**
1. Large C and C++ codebases: Microsoft (CVEs fixed 2006 to 2018), Chromium (high severity, since 2015), Android in 2019, and in-the-wild zero-days in 2021. These four sit around two thirds or more; the last bar comes next.
2. Android 2022: after most new code was written in memory-safe languages, the share fell to 35 percent. Old C and C++ was not rewritten; new code simply stopped adding memory bugs at the old rate.

The 2023 guidance asks every software maker to publish a **memory safe roadmap**. The roadmap includes:

- phases with dates
- a date after which new systems are written only in an MSL
- developer training
- regular public updates on progress

The guidance also asks for a plan for the C and C++ libraries that a product depends on. It notes that MSLs keep escape hatches (places where the compiler does not check memory safety), such as Rust's `unsafe` keyword. These escape hatches need careful review. A later CISA and FBI guide, *Product Security Bad Practices*, asked makers to publish such a roadmap by the end of 2025. Google's Android team and its 2024 memory safety paper make the same practical point. Large rewrites are rarely feasible, so the focus is on new code.

For the C and C++ that remains, the defences in this course still apply. Compilers and operating systems also build in *mitigations*: stack canaries, non-executable memory, address space layout randomization, control-flow integrity and hardened allocators. Mitigations make a bug much harder to exploit, but they do not remove the bug. They are the subject of the next course, exploit-mitigations.

> **key:** Memory-safe languages do not make programs bug-free. But they turn the bug classes of this course from silent corruption into compile errors or clean crashes. About two thirds of severe bugs in big C and C++ codebases are memory bugs. So when you move new code to memory-safe languages, you remove most of the worst bugs at the source.

**Practise legally.** Only test programs that you own, or platforms that invite testing.

- [pwn.college](https://pwn.college/) (Arizona State University): free, structured dojos. Its Program Security material covers memory errors.
- [Exploit Education](https://exploit.education/): virtual machines with deliberately vulnerable C programs for memory-corruption practice.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University): beginner capture-the-flag challenges, including binary exploitation.
- [OverTheWire wargames](https://overthewire.org/wargames/): start with Bandit for Linux basics. Then try Narnia, a wargame of small vulnerable C programs.

A good first exercise needs no platform at all:

1. Take each vulnerable program in this course.
2. Compile the program with `-fsanitize=address`.
3. Trigger the bug with a long or odd input.
4. Read the report.
5. Confirm that the fixed version runs clean.

**Quiz:** A team rewrites its image parser in Rust without any `unsafe` blocks. Which bug from this course can it still have?
A. A logic bug that accepts a huge width and exhausts memory, or panics on a bad index
B. A use-after-free of a decoded frame
C. A heap overflow from an unchecked length
D. A format string bug through println!

*Answer:* A. A logic bug that accepts a huge width and exhausts memory, or panics on a bad index. Safe Rust checks bounds and lifetimes, so overflows and UAFs become panics or compile errors. Its formatting macros also require literal format strings. But safe Rust does not stop logic errors. Code that accepts absurd sizes or panics on bad input still has a denial-of-service bug, and that bug needs validation.

**Quiz:** According to the Android data, what most reduced Android's share of memory safety vulnerabilities?
A. Rewriting all old C++ in Rust
B. Turning on AddressSanitizer in production
C. Writing most new code in memory-safe languages while leaving existing C++ in place
D. Removing the media library

*Answer:* C. Writing most new code in memory-safe languages while leaving existing C++ in place. Google's 2022 post says that the goal was not to convert existing C/C++. The goal was to shift new development to memory-safe languages. As new unsafe code shrank, the share of memory safety bugs fell from 76 to 35 percent.

## Sources

- [Berkeley CS161 textbook: Memory safety vulnerabilities](https://textbook.cs161.org/memory-safety/vulnerabilities.html)
- [Berkeley CS161 textbook: x86 assembly and call stack](https://textbook.cs161.org/memory-safety/x86.html)
- [Aleph One, Smashing the Stack for Fun and Profit (Phrack 49, 1996)](https://phrack.org/issues/49/14.html)
- [Eichin and Rochlis, With Microscope and Tweezers: the Internet virus of November 1988 (MIT)](https://web.mit.edu/eichin/www/virus/main.html)
- [RFC 1135: The Helminthiasis of the Internet](https://www.rfc-editor.org/rfc/rfc1135)
- [The Heartbleed Bug (Codenomicon)](https://heartbleed.com/)
- [OpenSSL security advisory, 7 April 2014 (CVE-2014-0160)](https://www.openssl.org/news/secadv/20140407.txt)
- [OpenSSL commit 96db902: Add heartbeat extension bounds check](https://github.com/openssl/openssl/commit/96db9023b881d7cd9f379b0c154650d6c108e9a3)
- [Zimperium: Experts found a unicorn in the heart of Android (Stagefright)](https://zimperium.com/blog/experts-found-a-unicorn-in-the-heart-of-android)
- [Project Zero: Stagefrightened? (Mark Brand)](https://googleprojectzero.blogspot.com/2015/09/stagefrightened.html)
- [Android (Nexus) Security Bulletin, August 2015](https://source.android.com/docs/security/bulletin/2015-08-01)
- [Project Zero RCA: CVE-2019-13720 Chrome use-after-free in WebAudio](https://googleprojectzero.github.io/0days-in-the-wild/0day-RCAs/2019/CVE-2019-13720.html)
- [NVD: CVE-2017-0144 (EternalBlue, SMBv1)](https://nvd.nist.gov/vuln/detail/CVE-2017-0144)
- [Microsoft Security Bulletin MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)
- [Google: Secure by Design, Google's perspective on memory safety (2024)](https://research.google/pubs/secure-by-design-googles-perspective-on-memory-safety/)
- [Chromium: Memory safety](https://www.chromium.org/Home/chromium-security/memory-safety/)
- [MSRC, BlueHat IL 2019: Trends, challenges, and shifts in software vulnerability mitigation](https://github.com/microsoft/MSRC-Security-Research/blob/master/presentations/2019_02_BlueHatIL/2019_01%20-%20BlueHatIL%20-%20Trends%2C%20challenge%2C%20and%20shifts%20in%20software%20vulnerability%20mitigation.pdf)
- [CISA, NSA, FBI et al.: The Case for Memory Safe Roadmaps (2023)](https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps)
- [Google Security Blog: Memory safe languages in Android 13](https://security.googleblog.com/2022/12/memory-safe-languages-in-android-13.html)
- [Clang AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Valgrind Memcheck manual](https://valgrind.org/docs/manual/mc-manual.html)
- [libFuzzer documentation (LLVM)](https://llvm.org/docs/LibFuzzer.html)
- [The Rust Programming Language: What is ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
- [MITRE CWE-416: Use After Free](https://cwe.mitre.org/data/definitions/416.html)
