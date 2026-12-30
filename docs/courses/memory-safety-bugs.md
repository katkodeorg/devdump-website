# Memory safety bugs: overflows, use-after-free and friends

How C bugs become security holes: stack and heap overflows, over-reads (Heartbleed), off-by-one, integer overflow, use-after-free, uninitialized reads, type confusion and format strings, with fixes.

Security · Foundation · 13 lessons · about 160 minutes · https://devdump.katkode.com/courses/memory-safety-bugs

Why it matters: The bug classes behind most critical CVEs in C and C++ code, shown in memory step by step.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md), [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Explain the process memory layout and how a stack frame stores the return address next to local arrays
- Trace how a stack or heap overflow changes neighbouring bytes, and fix it with bounded copies and size checks
- Explain why out-of-bounds reads such as Heartbleed leak secrets, and validate length fields against real data
- Spot integer overflow, signedness and off-by-one bugs in size calculations before they become overflows
- Explain use-after-free, double free, uninitialized reads, type confusion and format string bugs, and fix each
- Read AddressSanitizer reports and choose between warnings, sanitizers, Valgrind and fuzzing to find memory bugs
- Explain why memory-safe languages remove whole bug classes, using Microsoft, Chromium and Android data

## Lesson 1: What memory safety means and why breaking it is dangerous

In C, memory is one long row of numbered bytes, and a pointer is just one of those numbers. When you write `scores[i] = 99`, the compiled program computes an address (start of `scores` plus `i` times the element size) and stores 99 there. Nothing checks that `i` is a valid index. If `i` is 4 in a four-element array, the 99 lands in whatever happens to sit next in memory.

This course is about what goes wrong when that happens, why it so often turns a simple bug into a security hole, and how each kind of mistake is found and fixed.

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
*This compiles without an error. Run it with 2 and it is fine; run it with 4 or 40 and it writes outside the array. What happens next depends on what was there.*

**Memory safety** means every memory access stays inside the object it was meant to touch, and only while that object is alive. Google's 2024 paper *Secure by Design: Google's Perspective on Memory Safety* sorts the ways to break it into a few families:

- **Spatial** (about space): the access is outside the object's bounds. Buffer overflows and out-of-bounds reads.
- **Temporal** (about time): the access happens outside the object's lifetime, for example through a pointer to memory that was already freed.
- **Type**: memory holding one type is read as another type.
- **Initialization**: memory is read before anything was written to it.

The paper also lists data races between threads. Most bugs in this course belong to one of the first four.

**Animation: Two ways to touch the wrong bytes**
1. Two heap objects side by side: a 4-byte name holding "ana" and its terminator, then a 4-byte PIN belonging to someone else. Each cell is one byte. Simplified: real allocators add headers and padding between blocks.
2. Spatial bug: the code writes name[4] and name[5]. Those addresses belong to the PIN, so the PIN silently changes. Nothing crashed.
3. Temporal bug, step 1: the name is freed, but a pointer p still holds its address. The pointer is now dangling: it points at memory the program gave back.
4. Step 2: the allocator hands the same 4 bytes to a new object, say a session key. Reading through p now reads the key; writing through p corrupts it.

Why is this a security problem rather than just a crash? The C standard calls out-of-bounds accesses *undefined behavior*: the language makes no promise about what happens. In practice the compiler may assume the bad access never happens and optimize on that, and the CPU does exactly what the resulting bytes say. If an attacker controls the input that decides which bytes are written or read, they control the damage. From mildest to worst:

1. **Crash** (denial of service): the program touches an unmapped address and the operating system kills it.
2. **Leak**: the program reads and sends out memory it should not, such as keys or passwords.
3. **Data corruption**: a flag such as `is_admin` or a length field changes.
4. **Control-flow hijack**: a saved code address changes, so the program runs code the attacker chose.

Recall from security-basics: the bug is the *vulnerability*; a program that triggers it on purpose is an *exploit*. This course stays with the bugs, their consequences and their fixes.

> **key:** C and C++ do not check bounds or lifetimes for you. Every array index, every length and every `free` is a promise the programmer must keep by hand. Memory safety bugs are what happens when one promise is broken, and the attacker gets to choose the input.

> **warn:** A common misconception: "if it didn't crash, it worked". An out-of-bounds write that lands in another variable usually does not crash at all. The program keeps running with corrupted data, which is often worse than crashing.

**Quiz:** A function keeps a pointer to a buffer, frees the buffer, and an hour later reads through the pointer. Which family is this?
A. Temporal: the read happens after the object's lifetime ended
B. Spatial: the read is past the end of the buffer
C. Type: the buffer is read as the wrong type
D. Not a memory safety bug, since the address is still valid

*Answer:* A. Temporal: the read happens after the object's lifetime ended. The address is the same one that was once valid, so it is not about bounds. It is about time: the object no longer exists and the memory may belong to something else now. That is a temporal bug, usually called use-after-free.

**Quiz:** Which outcome of an out-of-bounds write is usually hardest to notice?
A. A crash with a segmentation fault
B. A compiler error
C. A neighbouring variable silently changes and the program keeps running
D. The operating system logs the write

*Answer:* C. A neighbouring variable silently changes and the program keeps running. A crash is loud and gets reported. A quiet change to a neighbour, such as a permission flag or a length, produces wrong behaviour with no error at all. The compiler accepts the code, and the operating system only notices accesses to unmapped memory.

## Lesson 2: Where things live: code, static data, heap and stack

When a program starts, the operating system gives it an *address space*: its own private range of addresses, from 0 up to a very large number. The address space is divided into regions with different jobs. The textbook of CS161, the computer security course at the University of California, Berkeley, describes four, from low addresses to high:

- **Code** (also called *text*): the machine instructions of the program.
- **Static data**: global variables and constants, which live for the whole run.
- **Heap**: memory you request at run time with `malloc` and give back with `free`. It grows upward as more is allocated.
- **Stack**: local variables and the bookkeeping for each function call. It starts at high addresses and grows downward as functions call other functions.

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

/* output of one run (arm64, clang, -Wall):
code  (main)    0x1008584f8
data  (counter) 0x100860000
heap  (dyn)     0x100ea1ce0
stack (local)   0x16f5a6398 */
```
*The order is code, then data, then heap, then stack, as in the diagram. Run it twice and every address changes: that is ASLR (address space layout randomization), one of the mitigations in the exploit-mitigations course.*

Why does a security course care where things live? Because a memory bug damages whatever is *next to* the object it misuses, and each region has different neighbours:

- On the **stack**, local arrays sit right next to saved addresses that tell the CPU where to continue after a function returns. Overwrite those and you change where the program goes.
- On the **heap**, objects sit next to other objects (which often contain pointers or permission flags) and next to the allocator's own bookkeeping. The GNU C library (glibc) allocator, for example, stores each block's size in a header immediately before the bytes it hands you.
- In **static data**, globals sit close together, often but not always in declaration order, so an overflowing global array can run into a neighbouring global.

> **key:** The bug class tells you how memory is misused; the region tells you what gets damaged. Stack overflows threaten return addresses, heap overflows threaten neighbouring objects and allocator data.

**Quiz:** A function declares `char buf[64];` inside its body and calls `malloc(64)` into `char *p`. Where do the 64 bytes behind `buf` and behind `p` live?
A. Both on the heap
B. Both on the stack
C. buf in static data; p's bytes on the stack
D. buf on the stack; the bytes p points to on the heap (p itself is a local on the stack)

*Answer:* D. buf on the stack; the bytes p points to on the heap (p itself is a local on the stack). Local arrays are part of the function's stack frame. malloc returns memory from the heap; the pointer variable p is a local, so p itself sits on the stack while the 64 bytes it points to are on the heap.

**Quiz:** In the program's output, the stack address was much higher than the heap address. What does the diagram predict happens as a deep chain of function calls runs?
A. The stack grows upward into higher addresses
B. The stack grows downward toward the heap
C. The heap shrinks to make room
D. Nothing: the stack has a fixed single frame

*Answer:* B. The stack grows downward toward the heap. Each call adds a frame at lower addresses, so the stack grows down toward the unused gap, while the heap grows up into it from below.

## Lesson 3: The call stack: frames, return addresses and saved frame pointers

Imagine `main` calls `greet`, and `greet` finishes. How does the CPU know to continue in `main`, on the line right after the call? It wrote that down before jumping. The place it writes such notes is the **call stack**: a last-in, first-out pile where each running function gets a **stack frame** (its own slice of the stack). When a function returns, its frame is thrown away and the caller's frame is on top again.

Three CPU registers (tiny storage slots inside the processor) manage this. On 64-bit x86 they are:

- `rip`, the **instruction pointer**: the address of the instruction being run.
- `rsp`, the **stack pointer**: the current lowest address of the stack (its top, since it grows down).
- `rbp`, the **frame pointer** (base pointer): a fixed reference point inside the current frame.

A call and return follow a fixed routine (CS161 lists it step by step for 32-bit x86; 64-bit is the same idea with 8-byte slots):

1. `call` pushes the **return address**, the address of the next instruction in the caller, then jumps to the function.
2. The function pushes the caller's `rbp`. This copy is the **saved frame pointer** (sfp).
3. It sets `rbp` to the current `rsp` and moves `rsp` down to make room for its locals, such as `char buf[8]`.
4. On return it moves `rsp` back up, pops the saved frame pointer into `rbp`, and `ret` pops the return address into `rip`.

Step 4 is the part to remember: the CPU trusts whatever 8 bytes are sitting in the return-address slot.

**Animation: Following one call and return**
1. main is running. It is about to call greet with a pointer to "Ana".
2. call pushed the return address (the instruction after the call, line 9) and jumped. greet's prologue then saved main's rbp and set up its own frame.
3. rsp moved down 8 more bytes to make room for buf. Nothing is written into buf yet, so it holds leftover bytes.
4. strcpy copies 'A','n','a' and a terminating zero byte into buf: 4 of its 8 bytes.
5. printf prints the greeting.
6. Epilogue: rsp goes back to rbp, the saved rbp is popped into rbp, and ret pops the saved return address into rip.
7. Execution continues exactly where the saved return address said.

Now the same events as memory. Each cell below is one 8-byte slot of the stack. Lower addresses are on the left, so the stack grows to the left, but writes into an array go to the right, toward higher addresses.

**Animation: The stack, one 8-byte slot per cell**
1. main's frame: the return address back into the C startup code, main's saved frame pointer, and a local holding the name pointer.
2. call greet pushes the return address into main (ret:mn). rsp moves one slot left.
3. greet pushes main's rbp (the saved frame pointer) and points rbp at it.
4. greet reserves one slot for buf[8]. Its bytes are leftovers from earlier calls.
5. strcpy writes "Ana" into buf. Note what sits immediately to the right of buf: the saved frame pointer, then the return address.
6. Return: rbp gets main's value back, and ret pops ret:mn into rip. greet's slots are abandoned but not erased; the next call will reuse them.

> **warn:** The stack grows toward lower addresses, so people often assume an overflowing array also spills downward. It does not. `strcpy`, `gets` and loops write from `buf[0]` toward `buf[7]` and beyond, which means toward *higher* addresses: straight into the saved frame pointer and the return address of the same frame.

> **tip:** Simplified model: compilers may add padding between locals, reorder them, keep some values only in registers, or insert a guard value (a *stack canary*). ARM64 CPUs, used in phones and Apple laptops, pass the return address in a register first and save it to the stack in functions that make further calls. The principle, control data stored next to local arrays, holds on all of them.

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

*Answer:* A. sfp, the saved frame pointer. Writes go to higher addresses, and the slot directly above buf is greet's saved frame pointer, followed by the return address. A long enough copy goes through both.

## Lesson 4: Stack buffer overflow: when a copy runs past the end

A **buffer** is a fixed-size block of memory that holds data, such as `char buf[8]`. A **buffer overflow** happens when a program writes more data into it than it can hold, so the extra bytes land on whatever comes next. MITRE's Common Weakness Enumeration (CWE, a public catalogue of bug types run by the non-profit MITRE, which also runs CVE) calls the stack version CWE-121, *Stack-based Buffer Overflow*, and the general case CWE-787, *Out-of-bounds Write*.

The classic cause is a copy that does not know how big its destination is. `gets` (get string) reads a line of input until a newline, however long. `strcpy` (string copy) and `strcat` copy until they reach the source's terminating zero byte. `sprintf` writes as much as the format produces. None of them is told the size of the destination.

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

Here is greet's frame byte by byte, using the simplified 64-bit layout from the last lesson: 8 bytes of `buf`, the 8-byte saved frame pointer, then the 8-byte return address. x86 stores numbers *little-endian* (least significant byte first), so the return address 0x401176 appears as `76 11 40 00 00 00 00 00`. The addresses are example values.

**Animation: greet's frame as bytes (hex)**
1. Before the copy. buf holds leftover bytes, then the saved frame pointer (0x7ffc8a2b3e40) and the return address into main (0x401176).
2. Input "Ana": 41 6e 61 plus the 00 terminator. Four bytes used, nothing else touched. This is the case the programmer tested.
3. Input of exactly 8 characters: 8 bytes fill buf, and the terminator 00 lands on the lowest byte of the saved frame pointer. Already one byte too far.
4. Input of 23 'A' characters (0x41). The copy runs through the saved frame pointer and 7 bytes of the return address, then writes the 00 terminator.
5. greet returns. ret loads the slot as 0x0041414141414141. That is not a valid address at all, so the CPU faults and the program crashes. If the input had held a chosen address instead of A's, the return would jump there instead.

**Predict:** buf is 8 bytes. Predict what each input length does: 7 characters, 8 characters, 23 characters.

*Answer:* - **7 characters**: 7 bytes plus the terminator fill buf exactly. Safe.
- **8 characters**: the terminator is byte 9, so it overwrites the low byte of the saved frame pointer. Often no visible effect, sometimes a crash later in the caller. This is an off-by-one, a lesson of its own.
- **23 characters**: the saved frame pointer and the return address are overwritten. On return the program jumps to a garbage address and crashes.

In one run on arm64 macOS, an unprotected build kept running while the overflow only hit nearby saved data, and crashed (a bus error) once the copy reached the saved return address. macOS's default checked strcpy and AddressSanitizer both stopped the copy at once, and a default Linux build, with the stack protector on, aborts with "stack smashing detected" before ret.

That crash is the visible outcome. The dangerous outcome is the one in the last caption: whoever controls the input controls where the function returns. That is called **control-flow hijacking**. Historically attackers put their own machine code in the input and pointed the return address at it; this was named *shellcode* because it usually started a command shell. This course stops at the mechanism. The defences that make hijacking hard are the subject of exploit-mitigations, and none of them removes the bug itself.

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
*Real AddressSanitizer output (trimmed) for the 23-character input. It names the bug, the size of the write (23 characters plus the terminator), the line, and the variable that overflowed.*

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
*Fixed: check the length (including the terminator) against sizeof buf before copying, and reject input that does not fit.*

Why the fix works: the copy now happens only after the code has proved the destination is big enough, and the size comes from `sizeof buf`, so it stays correct if someone changes the array. Other safe patterns:

- `fgets(buf, sizeof buf, stdin)` instead of `gets`: it never writes more than the size you give it, including the terminator.
- `snprintf(buf, sizeof buf, "%s", s)`: truncates and always terminates.
- Avoid `strncpy` as a safe copy: when the source is too long it fills the buffer but does *not* write a terminator.

`gets` was so dangerous that C11 removed it from the language; the Linux manual page says simply: "Never use this function."

**Real case: the Morris worm (1988).** On 2 November 1988 a self-copying program, a *worm*, spread across the early Internet. A Cornell University panel concluded that Robert Morris, a Cornell graduate student, was responsible. One of its ways in was `fingerd`, the finger daemon (a background service that answered questions about a machine's users). MIT's analysis by Mark Eichin and Jon Rochlis explains that fingerd read the request into a stack buffer with `gets`. The worm sent a line longer than the buffer; the overflow built a fake stack frame, so its own small program ran when the procedure returned. Only VAX computers (made by Digital Equipment Corporation) running 4.3BSD, release 4.3 of the Berkeley Software Distribution of Unix, were hit this way.

The next evening Keith Bostic of Berkeley posted a fixed fingerd that used `fgets` instead of `gets`. The often-quoted 6,000 infected machines was, by the MIT authors' own account, an extrapolation from a guessed 10 percent infection rate.

> **tip:** Defender view. **Prevent**: ban unbounded functions (`gets`, `strcpy`, `strcat`, `sprintf`) in review or with a linter, enable warnings, and test with AddressSanitizer. **Detect**: overflows usually show up first as crashes. Watch crash reports, core dumps (a dead process's saved memory) and the Linux kernel log (`dmesg`, `journalctl -k`), which names processes killed by a segmentation fault. Repeated crashes on odd input need a look. **Respond**: patch, then ask what the bug could have exposed.

**Quiz:** Which change fixes `strcpy(buf, name)` for `char buf[8]` without silently corrupting memory for long names?
A. Make buf 64 bytes so normal names fit
B. Call strcpy twice to check the result
C. Use strncpy(buf, name, sizeof buf) and nothing else
D. Use snprintf(buf, sizeof buf, "%s", name), or reject names with strlen(name) >= sizeof buf

*Answer:* D. Use snprintf(buf, sizeof buf, "%s", name), or reject names with strlen(name) >= sizeof buf. A bigger buffer only raises the bar: a 65-byte name still overflows. strncpy stops at the size but leaves buf unterminated for long names, so the next read runs off the end. snprintf truncates and terminates; an explicit length check rejects the input.

**Quiz:** After 23 'A's, the program crashes on return rather than during strcpy (without AddressSanitizer). Why?
A. strcpy checks the bounds but only reports the error when the function returns
B. The overwrite lands on mapped, writable stack memory, so nothing stops it; the damage is only used when ret loads the corrupted return address
C. The operating system checks every write but only kills the process at the next return
D. The return address is read-only until ret runs

*Answer:* B. The overwrite lands on mapped, writable stack memory, so nothing stops it; the damage is only used when ret loads the corrupted return address. Nothing in the hardware stops the write: those addresses are mapped and writable (in C it is still undefined behavior). Nothing goes wrong until the corrupted value is used, which is when ret jumps to 0x0041414141414141. That delay is why overflow bugs can be hard to trace without a tool like AddressSanitizer.

## Lesson 5: Heap overflow: corrupting the neighbouring object

The heap has no return addresses, so is a heap overflow harmless? No. A **heap overflow** (CWE-122, *Heap-based Buffer Overflow*) writes past the end of a block you got from `malloc`, into whatever the allocator put next: another object, or the allocator's own bookkeeping. Objects are full of security-relevant data: permission flags, lengths, and pointers, including pointers to functions.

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
*Vulnerable: the note is 16 bytes, but strcpy copies the whole argument. The session object was allocated right after it.*

**Animation: Running heap_vuln with a 17-character note**
1. malloc(16) returns the note's block.
2. malloc for the 16-byte session returns the next block. In one run it started exactly 16 bytes after the note.
3. The session is set up: not an admin, user ana.
4. strcpy copies 17 characters plus the terminator: 18 bytes into 16. Bytes 16 and 17 land in s->is_admin.
5. The program reports the corrupted state as if it were real.

In one run the two 16-byte blocks were exactly 16 bytes apart, so byte 16 of the note's overflow is byte 0 of the session. The first field of the session is `is_admin`, a 4-byte integer stored little-endian. The figure shows the two blocks as two rows; the second row continues at the address right after the first.

**Animation: A note and the session object next to it**
1. Two neighbouring heap blocks. The session starts with is_admin = 0 (4 bytes), then the user name "ana".
2. A normal note, "hi", uses 3 bytes. The session is untouched.
3. A 17-character note: 16 A's then B. The 16 A's fill the note; B (0x42) and the terminator land in is_admin.
4. is_admin now reads 0x00000042 = 66. In C any non-zero value is true, so the program now treats ana as an administrator. One run printed admin=66.
5. A longer note also flattens the user name. The program does not crash, so nothing alerts anyone.

Allocators differ. On Linux, glibc's allocator puts a small header, which records the block's size, right before every block it hands out. There an overflow first tramples that header. The program may then crash much later, inside an unrelated `malloc` or `free`, far from the buggy line.

In C++ the neighbour is often an object with a *vtable pointer* (virtual function table: a pointer to the list of the class's method addresses). CS161 shows the concept: overwrite a neighbour's vtable pointer and the next method call on that neighbour is directed through memory the attacker filled.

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
*AddressSanitizer output (trimmed) for a 40-character note. It reports where the bad write happened and where the 16-byte block was allocated, which is often the most useful clue.*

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
*Fixed: snprintf is given the block's real size (kept in cap next to the pointer), so it truncates instead of overflowing. malloc results are checked too.*

Why the fix works: the copy is bounded by the size of the destination, and that size travels with the pointer (`cap`). Heap code goes wrong most often when the size is computed in one place and the copy happens in another, so keep them together, for example in a struct with a pointer and a length.

> **key:** A heap overflow damages whoever happens to be next, and you cannot predict who that is: it depends on the allocator, the sizes and the order of allocations. Treat any heap overflow as able to corrupt any nearby object.

**Quiz:** Why did the 17-character note make ana an admin even though no code assigned is_admin?
A. The 17th byte was written one past the note's block, which on this allocator is the first byte of is_admin
B. strcpy writes a full 32-byte line whatever the input length
C. malloc put is_admin inside the note's own 16 bytes
D. The session was freed and given to the note

*Answer:* A. The 17th byte was written one past the note's block, which on this allocator is the first byte of is_admin. The overflow wrote into memory the program never meant to touch, and that memory belonged to the session. Nothing assigned is_admin; its bytes were overwritten as a side effect.

**Quiz:** On Linux with glibc, a heap overflow often crashes later inside free() rather than at the bad write. What explains that?
A. free() is unsafe
B. The kernel delays signals
C. The overflow corrupted the allocator's size header of the next block, and free() trusts that header
D. glibc does not use headers

*Answer:* C. The overflow corrupted the allocator's size header of the next block, and free() trusts that header. glibc keeps a size header before each block. Overwriting it does not fault immediately; the allocator only notices, or misbehaves, when it later reads that corrupted size.

## Lesson 6: Out-of-bounds reads: Heartbleed and why leaks matter

Overflows write too far. An **out-of-bounds read** (CWE-125) *reads* too far: the program copies or sends bytes from past the end of a buffer. Nothing is corrupted and often nothing crashes, so it can go unnoticed for years. What leaks is whatever sits nearby, and nearby memory in a server is full of secrets:

- private keys and session cookies,
- users' passwords and messages from other requests,
- memory addresses, which help attackers defeat address randomization (the exploit-mitigations course explains why that matters).

The most famous read bug started with a length field nobody checked.

TLS (Transport Layer Security, the protocol behind HTTPS) has a *heartbeat* extension, defined in RFC 6520. One side sends a small message: a length and that many bytes of payload. The other side echoes the payload back, proving the connection is alive. The model below is that echo, with a 2-byte big-endian length field (most significant byte first, the opposite of x86's little-endian order) followed by the payload:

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
*Vulnerable: the record claims a 20-byte payload but only 4 bytes arrived. memcpy trusts the claim. Compiling with -Wall -Wextra even warns that rec_len is never used, which is exactly the bug.*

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

**Real case: Heartbleed (CVE-2014-0160).** The name comes from the TLS heartbeat extension the bug lives in; heartbleed.com explains that exploiting it leaks memory contents from server to client and from client to server. OpenSSL, the most widely used open-source TLS library, shipped the bug in version 1.0.1 on 14 March 2012 (it was introduced in December 2011), and fixed it in 1.0.1g on 7 April 2014. It was found independently by Neel Mehta of Google Security and by engineers at Codenomicon, a security testing company. Each heartbeat could return up to 64 KB of server memory, and an attacker could simply repeat the request. Codenomicon attacked their own servers and recovered certificate private keys, user names and passwords, and emails.

The fix is two checks, added before the length is trusted:

```
/* ssl/d1_both.c, OpenSSL commit 96db902 (April 2014) */
if (1 + 2 + 16 > s->s3->rrec.length)
    return 0; /* silently discard */
hbtype = *p++;
n2s(p, payload);
if (1 + 2 + payload + 16 > s->s3->rrec.length)
    return 0; /* silently discard per RFC 6520 sec. 4 */
```
*The real fix: type (1 byte), length (2), payload and at least 16 bytes of padding must fit in the record that arrived (rrec.length), or the message is dropped. n2s is an OpenSSL macro that reads a 2-byte number. The same check went into ssl/t1_lib.c (TLS); d1_both.c is the DTLS (TLS over UDP) copy.*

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
*Fixed model: the claimed length is compared with the bytes actually received before any copy, and with the size of out. The lying request is rejected; the honest one still works.*

Why the fix works: the length field is attacker-controlled input, while `rec_len` is a fact (how many bytes really arrived). The rule is to never let a value from the message decide how much memory to touch until it has been checked against the real size of the buffer.

> **tip:** Defender view, from heartbleed.com. **Detect**: exploitation left no trace in normal logs. Network intrusion detection systems (IDS) gained rules that compare the size of a heartbeat request with the size of the reply, since the content was encrypted. **Respond**: patching alone was not enough. Anything that might have leaked had to be treated as stolen: revoke and reissue certificates with new private keys, then have users change passwords. A memory leak's damage outlives the bug.

**Quiz:** Why could Heartbleed leak private keys even though the bug never wrote to memory?
A. It replaced the key with a known value
B. TLS sends keys in heartbeats
C. It crashed the server so keys were dumped to disk
D. It copied up to 64 KB of whatever was next to the heartbeat buffer into the reply, and server memory held keys and passwords

*Answer:* D. It copied up to 64 KB of whatever was next to the heartbeat buffer into the reply, and server memory held keys and passwords. An over-read copies neighbouring memory out. Whatever the server process had in memory near that buffer, including key material and other users' data, could appear in the reply. No write and no crash was needed.

**Quiz:** In the vulnerable echo, which single value should have limited the copy?
A. claimed, the length field from the message
B. rec_len, the number of bytes actually received
C. sizeof out
D. The constant 64

*Answer:* B. rec_len, the number of bytes actually received. claimed is what the sender says; rec_len is what really arrived. The copy must not read beyond rec_len. (Checking against sizeof out as well protects the destination, but would not have stopped the leak.)

## Lesson 7: Off-by-one: a single byte too far

An **off-by-one error** (CWE-193) is a count that is one too big or one too small: `<=` where `<` was meant, or forgetting that a C string needs one extra byte for its terminating zero (`'\0'`). It is sometimes called a *fencepost error*: a fence with ten gaps needs eleven posts, and counting the gaps instead of the posts is the classic way to be one off. In memory it means writing exactly one byte past the end of a buffer.

One byte sounds harmless. It is not, because that one byte can be the lowest byte of a length, a flag or a saved pointer.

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
*Vulnerable: the loop allows i to reach 8 when the source has 8 or more characters, and then the terminator is written to dst[8], one byte past the 8-byte array.*

**Animation: The loop that stops one step too late**
1. copy_tag is called with "12345678": 8 characters for an 8-byte array.
2. The loop copies while i < 8 and the source has characters left.
3. dst[7] = '8' is the last legal write.
4. i becomes 8; i < 8 is false, so the loop exits.
5. dst[i] with i = 8: the terminator is written one byte past the end. AddressSanitizer reports WRITE of size 1.

To see the effect, assume the 4 bytes after `tag` hold another local, an integer `limit = 64` (0x40, stored little-endian as `40 00 00 00`). Which variable actually sits there depends on the compiler; the next figure shows the principle.

**Animation: One byte past the end**
1. tag holds "ok". Right after it in memory: limit = 64.
2. Copying "1234567": 7 characters, the loop stops at i = 7, and the terminator goes into tag[7]. Exactly full and still correct.
3. Copying "12345678": the loop fills tag[0] to tag[7], exits with i = 8, and writes the terminator into tag[8], the first byte of limit.
4. limit changed from 64 to 0, and tag is no longer terminated inside its own 8 bytes. Every later use of either value is now wrong.

If the byte after a stack buffer is the saved frame pointer, the damage is subtler. The CS161 notes walk through it: changing the lowest byte of the saved frame pointer can make it point somewhere nearby, such as back into the buffer. When the function returns, the caller's frame pointer is now wrong, and when the *caller* returns it reads its "return address" from inside the buffer. A single byte past the end can therefore still redirect control, just one return later; on a default build today a stack canary usually sits between a local char array and the saved frame pointer, so the stray byte lands in the canary instead.

```
==40308==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x00016f20e2c8
WRITE of size 1 at 0x00016f20e2c8 thread T0
```
*AddressSanitizer catches the single byte (WRITE of size 1) with input 12345678; input 1234567 runs cleanly.*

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
*Fixed: the loop stops at 8 - 1, so at most 7 characters are copied and the terminator always fits inside the array.*

Why the fix works: the loop bound now reserves space for the terminator, so the final write is at index 7 at most. Habits that prevent off-by-ones:

- Write loop bounds as `i < n`, with `n` taken from `sizeof`, and count the terminator explicitly.
- Prefer functions that take the *whole* buffer size and handle the terminator for you (`snprintf`, `fgets`).
- Test with inputs of exactly the buffer size and one more. Off-by-ones hide at the boundary.

> **key:** Off-by-one bugs live at the boundary. A test suite that tries length n - 1, n and n + 1 for every buffer finds most of them; AddressSanitizer turns the silent one-byte write into a loud error.

**Quiz:** Which loop writes one byte past `char a[10]`?
A. for (i = 0; i < 10; i++) a[i] = 0;
B. for (i = 9; i >= 0; i--) a[i] = 0;
C. for (i = 0; i <= 10; i++) a[i] = 0;
D. memset(a, 0, sizeof a);

*Answer:* C. for (i = 0; i <= 10; i++) a[i] = 0;. With <= the loop runs for i = 10 as well, and a[10] is the 11th byte of a 10-byte array. The other three touch exactly indices 0 to 9.

**Quiz:** Why can overwriting only the lowest byte of a saved frame pointer still change where a program goes?
A. The frame pointer is restored into rbp and later used to find the caller's saved return address, which now comes from attacker-influenced memory
B. It makes the CPU reset
C. It changes the instruction pointer immediately
D. It cannot; one byte is always harmless

*Answer:* A. The frame pointer is restored into rbp and later used to find the caller's saved return address, which now comes from attacker-influenced memory. The corrupted saved frame pointer becomes the caller's rbp. When the caller returns, it reads its saved values relative to that rbp, which now points into the buffer. Control is redirected one return later.

## Lesson 8: Integer overflow and signedness: when the size math lies

Integers in C have fixed widths. A `uint32_t` (unsigned 32-bit integer) holds 0 to 4,294,967,295. When an unsigned result is too big, the C standard says it *wraps around*: it is reduced modulo $2^{32}$, like a car odometer rolling over. For signed integers overflow is undefined behavior, so the compiler may assume it never happens and delete a later check such as `a + b < a`. Neither raises an error by default.

That matters most when the integer is a **size**. If the code computes how many bytes to allocate and the computation wraps, it allocates a small buffer, then writes the large amount it originally meant to: an **integer overflow** (CWE-190) that becomes a heap overflow.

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
*Vulnerable: count * 16 is computed in 32 bits. A huge count wraps to a small allocation, but the loop still writes count items.*

$$
\text{bytes} = (268{,}435{,}457 \times 16) \bmod 2^{32} = 4{,}294{,}967{,}312 - 4{,}294{,}967{,}296 = 16
$$
*count = 0x10000001. The true size is just over 4 GB; the 32-bit result is 16 bytes, room for exactly one item.*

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
*Fixed: calloc(count, size) refuses a multiplication that overflows, and a format-specific upper limit rejects absurd counts before any memory is touched.*

Why the fix works: the size is never computed with an unchecked multiplication. The Linux `malloc` manual page notes that `calloc` returns an error if `nmemb * size` would overflow, while `malloc(n * size)` would not notice. Where you must do the arithmetic yourself, Clang and GCC offer checked builtins such as `__builtin_mul_overflow(a, b, &result)`, which returns true if the result did not fit. C23 standardizes the same idea as `ckd_mul` in `<stdckdint.h>`. Either way, detect the overflow before the result is used, never by inspecting the wrapped value afterwards.

**Signedness bugs** are the close cousin. A *signed* `int` can be negative; `size_t`, the type `memcpy` uses for lengths, cannot. When a negative `int` is passed where a `size_t` is expected, C converts it silently: -1 becomes the largest possible `size_t`. CWE-195 (*Signed to Unsigned Conversion Error*) covers this. The CS161 notes show the pattern:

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
*Vulnerable: the check catches values above 64 but not negative ones, and memcpy then sees an enormous length. On macOS the warning appears only with -fsanitize=address or -D_FORTIFY_SOURCE=0, because the default size-checked memcpy hides the conversion.*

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
*Fixed: the length is a size_t from the start, and the conversion from user input rejects negative numbers at the boundary.*

**Real case: Stagefright (2015).** Stagefright is Android's media library. Joshua Drake of the mobile security company Zimperium found several bugs in its MP4 video parser, estimated to affect 950 million devices. The media could arrive in an MMS (Multimedia Messaging Service, picture messaging), which phones processed with no tap from the user. CVE-2015-1538 is an unchecked multiplication; CVE-2015-3824 is in the handling of `tx3g` (subtitle) chunks, where the code allocated `size + chunk_size` bytes. With a huge `chunk_size` from the file, the sum wrapped to a small number and the copy overflowed the heap block.

Google's August 2015 bulletin fixed the bugs and changed Hangouts and Messenger so media was no longer passed automatically to the vulnerable process. Exodus Intel, a security company, and others noticed one patch was wrong; Mark Brand of Google's Project Zero team explained why: it checked `SIZE_MAX - chunk_size <= size`, but `chunk_size` was a 64-bit number while `SIZE_MAX` on 32-bit phones is $2^{32}-1$, so a large enough value slipped through (CVE-2015-3864).

**Pointer: EternalBlue (MS17-010, 2017).** A size bug in Windows' SMB (Server Message Block, the file-sharing protocol) server, fixed by Microsoft on 14 March 2017. The analysis by Check Point Research, the research team of the security company Check Point, describes a "wrong casting" bug: when shrinking a list of file extended attributes (FEA, extra name and value data attached to files), the code updated only the low 2 bytes of a 4-byte size field, so the size grew instead of shrinking and a buffer in kernel memory overflowed. An exploit for it, allegedly developed by the NSA (the US National Security Agency), was leaked by a group calling itself The Shadow Brokers on 14 April 2017 and was later used by WannaCry, a self-spreading ransomware worm. It is studied in detail in advanced-memory-exploitation.

> **key:** Every allocation size and every length passed to memcpy should come from a computation that cannot overflow and a value that cannot be negative. When a size comes from a file or a packet, validate it against the real data first.

**Quiz:** Code does `uint32_t n = w * h * 4; char *px = malloc(n);` for an image of width w and height h from a file, then writes `w * h * 4` bytes. What is the bug?
A. None: malloc checks the size
B. The bug is only that malloc's result is not checked
C. malloc can't allocate images
D. `w * h * 4` can wrap in 32 bits, so px is smaller than the bytes later written

*Answer:* D. `w * h * 4` can wrap in 32 bits, so px is smaller than the bytes later written. For a large enough w and h the product exceeds 4,294,967,295 and wraps, so the allocation is small. The later writes use the true size and overflow. Checking malloc's result for NULL does not help because malloc succeeds. Fix: check each multiplication (calloc or __builtin_mul_overflow) and limit w and h.

**Quiz:** Why was the first Stagefright tx3g patch, `if (SIZE_MAX - chunk_size <= size)`, still bypassable on 32-bit phones?
A. SIZE_MAX is smaller on 64-bit phones, so the check was too strict
B. chunk_size was a 64-bit value bigger than SIZE_MAX, so SIZE_MAX - chunk_size itself wrapped and the check passed
C. The check ran after the allocation instead of before it
D. The check compared signed and unsigned values, so -1 passed

*Answer:* B. chunk_size was a 64-bit value bigger than SIZE_MAX, so SIZE_MAX - chunk_size itself wrapped and the check passed. The check assumed both sides were 32-bit size_t values. With a 64-bit chunk_size above 2^32 - 1, the subtraction gave a wrapped result and did not reject the input. Overflow checks must use the actual types involved.

## Lesson 9: Use-after-free and double free: dangling pointers

A **use-after-free** (UAF, CWE-416) is a temporal bug: the program frees a block, keeps a pointer to it, and uses that pointer later. CWE calls such a pointer a **dangling pointer**: one that no longer points to valid memory. The problem is not that freed memory disappears. It is that the allocator *reuses* it. The next allocation of a similar size often gets the very same address, so the old pointer and the new owner share memory, and each corrupts what the other reads.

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
*Vulnerable: s is freed at logout but still used afterwards. The note allocated next is the same size.*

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
3. malloc(16) for the note returns the same block. In one run the program printed "same block? yes".
4. The note's owner fills it with 'A' (0x41), as an attacker-supplied message would.
5. Reading is_admin through s now reads 0x41414141 = 1094795585, which is non-zero, so true. One run printed admin=1094795585.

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
*AddressSanitizer output (trimmed). It delays reuse of freed memory, so it can tell you the bad read, where the block was freed and where it was allocated.*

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
*Fixed: freeing goes through a helper that also clears the caller's pointer, so the later check sees NULL instead of a stale address.*

Why the fix works, and its limits: after `session_end(&s)`, `s` is NULL, so the code can tell that the session is gone, and an accidental use crashes on address 0 instead of reading someone else's data. Dereferencing NULL is a bug class of its own (CWE-476, *NULL Pointer Dereference*, in the 2025 CWE Top 25): in an ordinary program it is a crash, a denial of service, which is why the fixed code checks `s != NULL` before every use. But setting one pointer to NULL does not clear *other copies* of it. Real UAFs usually involve a second pointer elsewhere: in a list, a callback, or another thread. The lasting fix is a clear owner for every object, with everything else borrowing it only while the owner keeps it alive.

A **double free** (CWE-415) is freeing the same block twice, usually once on an error path and once in cleanup. CWE explains that it can corrupt the allocator's internal lists, and can even make two later `malloc` calls return the same pointer, which recreates the shared-memory situation of a UAF.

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
   without ASan: the macOS allocator detected it and aborted */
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
*Fixed: after freeing, set the pointer to NULL. free(NULL) is defined to do nothing, so the cleanup line is now harmless.*

**Real case: Chrome CVE-2019-13720.** Anton Ivanov and Alexey Kulaev of the security company Kaspersky found this use-after-free being exploited as a zero-day (recall: a bug attackers use before a fix exists). Google's Project Zero, its team of vulnerability researchers, published a root cause analysis (RCA). The bug was in WebAudio, the browser's audio-processing feature, in Blink, Chrome's rendering engine. Two threads (paths of execution running at the same time in one program, sharing its memory) used the same `ConvolverNode` object. A lock lets only one thread at a time run the code it guards. The audio thread ran `Process()` while holding a lock, but the main thread's `SetBuffer(null)` freed the `reverb_` member *without* taking that lock. The audio thread could then use the freed object. Chrome 78.0.3904.87 fixed it on 31 October 2019. The attackers paired it with a Windows privilege-escalation bug, CVE-2019-1458.

**Animation: CVE-2019-13720: two threads, one object**
1. The audio rendering thread takes the lock and starts Process(), which uses reverb_.
2. Meanwhile JavaScript sets convolver.buffer = null. SetBuffer runs on the main thread and frees reverb_, without taking the lock.
3. Process() keeps using reverb_ after it was freed: a use-after-free caused by missing synchronization.
4. The RCA names the root cause: SetBuffer lacked the lock. Taking process_lock_ before freeing makes the free wait until Process() is done.

> **tip:** Defender view. **Prevent**: one owner per object, NULL after free, locks around objects shared by threads. **Detect**: AddressSanitizer in tests and fuzzing finds UAFs reliably, and ThreadSanitizer finds data races like the one behind the Chrome bug; in production, crashes inside the allocator are a signal. Project Zero then ran *variant analysis* (searching for similar bugs) with CodeQL, a code query tool; GitHub Security Lab later published more WebAudio use-after-frees. **Respond**: browsers patch by automatic update, so make sure updates are not blocked.

> **key:** Chromium reports that about 70 percent of its high-severity security bugs are memory safety problems, and that half of those are use-after-free. Lifetimes are the hardest promise to keep by hand in a large C++ program.

**Quiz:** After `free(p); p = NULL;` the program still crashes with a use-after-free. What is the most likely reason?
A. Another variable, such as an entry in a list, still holds a copy of the old address
B. free(NULL) is undefined, so the cleanup line is the real bug
C. p = NULL only takes effect when the function returns
D. AddressSanitizer is reporting a false alarm

*Answer:* A. Another variable, such as an entry in a list, still holds a copy of the old address. Clearing p only clears that one variable. Any other copy of the pointer still dangles. That is why real UAFs are usually ownership or synchronization bugs, as in the Chrome case, rather than a forgotten NULL.

**Quiz:** In CVE-2019-13720, which change removes the bug?
A. Set reverb_ to null right after freeing it in SetBuffer
B. Make reverb_ a global so it is never freed early
C. Take the same lock in SetBuffer that Process() holds, before freeing reverb_
D. Check in Process() whether reverb_ is null before each use, without a lock

*Answer:* C. Take the same lock in SetBuffer that Process() holds, before freeing reverb_. The two threads disagreed about who may touch reverb_ and when. With both sides holding process_lock_, the free cannot happen while Process() is using the object. Nulling the pointer or checking it without the lock still leaves a window where one thread frees while the other is mid-use.

## Lesson 10: Uninitialized memory and type confusion

**Uninitialized memory** is memory read before anything was written to it (CWE-457, *Use of Uninitialized Variable*; CWE-908 for resources in general). In C, a local variable without an initializer holds whatever bytes were already on the stack, and `malloc` returns a block with whatever bytes were already there. Those leftover bytes are not random noise: they are the remains of earlier work, such as an earlier function's secret.

The Google paper calls this *initialization safety* and notes it leads to information disclosure.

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

/* output of one run, clang -O0:
reply: hunter2 */
```
*Vulnerable: reply is never initialized, and it occupies the same stack bytes that secret used a moment earlier.*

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
*Fixed: reply is initialized when declared, then filled with a bounded write.*

Tools help here, unevenly. Clang warns about simple cases: for an `int ok;` set only on one branch it reports *variable 'ok' is used uninitialized whenever 'if' condition is false* (`-Wsometimes-uninitialized`, enabled by `-Wall`). It did *not* warn about the `reply` array above. MemorySanitizer (MSan), a Clang tool that tracks which bytes were ever written, reports uses of uninitialized memory at run time, but runs only on Linux, NetBSD and FreeBSD (not macOS) and makes programs about 3x slower. Clang's `-ftrivial-auto-var-init=zero` option fills every local variable with zeros automatically; with it, the vulnerable program above printed an empty reply.

**Type confusion** (CWE-843, *Access of Resource Using Incompatible Type*) is the type-safety family: memory that holds one type is used as another. A common C shape is a *tagged union*, a struct with a `kind` field that says which member of a union is valid. If code forgets to check the tag, a number can be used as a pointer:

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
*Fixed: the tag is checked before the payload is interpreted, and an unknown tag stops the program instead of guessing.*

Why the fix works: the code reads the union only as the type the tag says it holds. In C++, the same bug appears as casting a base-class pointer to the wrong derived class. Type confusion is common in browser JavaScript engines, where an optimizing compiler wrongly assumes an object's type. Project Zero's list of in-the-wild zero-day root cause analyses includes, for example, Firefox CVE-2019-17026 (type confusion in IonMonkey, Firefox's optimizing JavaScript compiler) and Chrome CVE-2021-30551 (type confusion in V8, Chrome's JavaScript engine).

> **key:** Uninitialized reads leak what came before; type confusion reinterprets what is there. Both are fixed the same way in spirit: never let code read bytes whose meaning it has not established, by initializing first and checking tags before use.

**Quiz:** Why did build_reply print hunter2 although it never touched check_password's variable?
A. printf prints its previous output again when a buffer is empty
B. The compiler merged the two arrays on purpose
C. check_password returned the secret in a register that printf read
D. Both functions' frames used the same stack addresses, and returning from check_password left its bytes in place

*Answer:* D. Both functions' frames used the same stack addresses, and returning from check_password left its bytes in place. Frames are reused, not wiped. The uninitialized reply started with the bytes check_password left behind.

**Quiz:** Which is the best fix for show() in the tagged-union example?
A. Cast `v->u.num` to a pointer explicitly
B. Switch on `v->kind` and read only the member the tag names; reject unknown tags
C. Make the union bigger
D. Catch the crash with a signal handler

*Answer:* B. Switch on `v->kind` and read only the member the tag names; reject unknown tags. The bug is reading a member the tag does not vouch for. Checking the tag first removes the confusion; casting just hides it, and catching the crash leaves a chosen-address read possible.

## Lesson 11: Format string bugs: when user text becomes instructions

`printf` (print formatted) takes a **format string**, its first argument, which says how to print the remaining arguments: `%d` for an integer, `%s` for a string, `%p` for a pointer. The function trusts the format completely. For every `%` directive it fetches the next argument from where arguments are passed (registers, then the stack, on x86-64 Linux; Apple's arm64 ABI passes them all on the stack), whether or not the caller actually passed one.

A **format string bug** (CWE-134, *Use of Externally-Controlled Format String*) is passing user text *as* the format: `printf(name)` instead of `printf("%s", name)`. Any `%` in the user's text becomes an instruction.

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
*Vulnerable: the user's name is used as the format string.*

**Animation: printf reading arguments nobody passed**
1. Input "ana": no % signs, so the format just prints itself.
2. Input "%p %p %p": printf sees three directives and fetches three pointer arguments. None were passed.
3. It prints whatever was in those argument locations. In one run these looked like stack and library addresses. A leak, from one line of logging.
4. The %n directive goes further: it writes the number of characters printed so far to the address given by the next argument. With user-controlled %n, the print call can write to memory.

**Animation: Where printf looks for its arguments**
1. Simplified view of the argument area when log_user calls printf(name). Only the format pointer was passed; the next slots hold leftovers.
2. First %p: printf takes the next slot as argument 1 and prints it.
3. Second and third %p: it keeps walking. More % signs read further.
4. Fixed call printf("%s", name) plus a newline: the format is a constant with one %s, and name is passed as that one argument. The user's % signs are printed as plain characters.

The Linux `printf` manual page states the risk plainly: code such as `printf(foo);` often indicates a bug, and if `foo` comes from untrusted input it may contain `%n`, "causing the printf() call to write to memory and creating a security hole." The CS161 notes summarize: with a format string bug, assume the attacker can read memory and can take control of the program.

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
*Fixed: the format is a string literal and the user's text is only data.*

Why the fix works: `printf` interprets only its first argument. When that argument is a constant you wrote, user input can never add directives. The same applies to every function in the family: `fprintf`, `sprintf`, `snprintf`, `syslog` (the Unix call that writes to the system log), and your own wrappers.

This bug class is unusually easy to catch at compile time. Clang enables `-Wformat-security` by default and printed for this program: *format string is not a string literal (potentially insecure)*, with a note suggesting `"%s", `. Turning that warning into an error (`-Werror=format-security`) stops the bug from being merged at all.

> **tip:** Defender view. **Prevent**: never pass non-literal format strings; make `-Werror=format-security` part of the build; mark your own printf-style functions with `__attribute__((format(printf, 1, 2)))` so the compiler checks their callers too. **Detect**: log lines containing raw `%p`, `%x` or `%n` sequences, or hex addresses where a name should be, suggest someone is probing. **Respond**: fix the call site, then search for other calls whose format is not a quoted string.

**Quiz:** Which call is safe when `msg` comes from a network client?
A. printf(msg);
B. syslog(LOG_INFO, msg);
C. fprintf(stderr, "%s", msg);
D. sprintf(out, msg);

*Answer:* C. fprintf(stderr, "%s", msg);. Only fprintf with a literal "%s" keeps msg as data. syslog and sprintf take a format string as well, so passing msg there has the same bug as printf(msg).

**Quiz:** Input `%p %p %p` printed three hex values. What were they?
A. The contents of the argument registers and stack slots where printf expected arguments, left over from earlier code
B. Random numbers generated by printf
C. The addresses of the three % signs
D. An error message

*Answer:* A. The contents of the argument registers and stack slots where printf expected arguments, left over from earlier code. printf fetched three pointer-sized arguments from where arguments live. Since none were passed, it read leftovers, which here included stack and library addresses. That is an information leak.

## Lesson 12: Finding memory bugs: warnings, sanitizers, Valgrind and fuzzing

Most of the bugs in this course do not crash right away, so ordinary tests miss them. Finding them takes tools that make memory errors loud. Four layers, from cheapest to deepest:

1. **Compiler warnings**: `-Wall -Wextra`, plus `-Wformat-security` and `-Wsign-conversion`. Free, instant, and they caught three of this course's bugs (the format string, the signed length, and the unused `rec_len` in the Heartbleed model).
2. **AddressSanitizer** (ASan): a compiler option that checks every memory access while the program runs.
3. **Valgrind Memcheck**: checks an unmodified program by running it on a simulated CPU.
4. **Fuzzing**: generating huge numbers of inputs to drive the program into its bugs while the sanitizer watches.

**AddressSanitizer** is part of Clang and GCC: compile with `-fsanitize=address`. Its documentation lists what it finds: out-of-bounds accesses to heap, stack and globals, use-after-free, use-after-return and use-after-scope (using a local variable after its function returned or its block ended), double free and invalid free, and leaks. It keeps a *shadow memory*, one shadow byte describing every 8 bytes of program memory, marks the bytes around each object as forbidden *redzones*, and checks the shadow before each access. Typical slowdown is 2x. It stops at the first error, and the documentation says it does not produce false alarms. It is a testing tool: its runtime is not meant to be linked into production programs.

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
*The flags come from the AddressSanitizer documentation: -O1 for reasonable speed, -g and -fno-omit-frame-pointer for readable stack traces.*

**Valgrind** is named after the main entrance to Valhalla in Nordic mythology (its FAQ explains the first choice, Heimdall, was taken). Its default tool, **Memcheck**, needs no recompilation: it runs the program on a simulated CPU and tracks every byte. It reports invalid reads and writes, use of uninitialised values (*Conditional jump or move depends on uninitialised value(s)*), bad frees and leaks. The price is speed: the quick start guide says programs run 20 to 30 times slower. Valgrind runs on Linux and some other systems but not on current Apple Silicon Macs, where ASan is the practical choice.

**Animation: How much slower a program runs under each checker**
1. Typical slowdowns from each tool's documentation: ASan about 2x, MemorySanitizer about 3x, Valgrind Memcheck 20 to 30x (drawn at 25). Real numbers depend on the program.
2. The tradeoff: compile-time tools (ASan, MSan) are fast enough to run whole test suites and fuzzers; Valgrind needs no rebuild, which helps with binaries you cannot recompile.

**Fuzzing** means feeding a program enormous numbers of generated inputs and watching for crashes. The term comes from a 1988 class project at the University of Wisconsin set by Barton Miller, a professor there, which fed random characters to Unix utilities and found that many crashed. Miller chose the name *fuzz* to evoke random, unstructured data. Modern fuzzers are *coverage-guided*: libFuzzer, part of LLVM (the compiler project Clang belongs to), "tracks which areas of the code are reached, and generates mutations on the corpus of input data in order to maximize the code coverage". An input that reaches new code is kept and mutated further; an input that triggers an ASan error is saved as a crash reproducer. You write a small *harness* function that passes the fuzzer's bytes to the code under test:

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
*A libFuzzer harness for the Heartbleed model. In one run it found the over-read within seconds, starting from an empty corpus, and saved the input that triggers it. Apple's Xcode clang ships without libFuzzer, so on a Mac use LLVM's own clang (for example from Homebrew).*

**Animation: One turn of a coverage-guided fuzzer**
1. The fuzzer keeps a corpus: inputs that each reached some new code.
2. It picks an input and mutates it: flips bits, changes lengths, splices inputs together.
3. The harness runs the code under test, built with ASan and coverage counters.
4. If the input reached new code, it joins the corpus, so the fuzzer digs deeper next time.
5. If ASan reports an error, the input is saved as a crash file: a ready-made, reproducible bug report.

At scale, Google runs **OSS-Fuzz**, a free continuous fuzzing service for open-source projects; its site says Google found thousands of security vulnerabilities and stability bugs by fuzzing Chrome components this way. Codenomicon found Heartbleed while improving SafeGuard, a feature of Defensics, its protocol fuzz-testing tool. The fuzzing-vuln-research course goes deep on harnesses and triage.

In production, where sanitizers are off, the signals are crashes: crash reporters, core dumps, `SIGSEGV` (the segmentation fault signal) and `SIGABRT` (the abort signal, raised when the allocator or a check gives up) in service logs, and allocator abort messages. A crash on unusual input is a security lead until proven otherwise.

> **key:** Run the cheap layers on every change: warnings as errors, unit tests under ASan, and a fuzzer on every parser of untrusted input. Most memory bugs in this course would have been caught by one of them before release. The [OpenSSF compiler hardening guide](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html) (Open Source Security Foundation) lists the warning and hardening flags to turn on.

**Quiz:** A team ships a C library that parses image files from the internet. Which single practice would most likely have caught the Stagefright-style size bugs before release?
A. Code comments explaining each size
B. Increasing all buffer sizes by 50 percent
C. Running the parser under a debugger once
D. Coverage-guided fuzzing of the parser built with AddressSanitizer

*Answer:* D. Coverage-guided fuzzing of the parser built with AddressSanitizer. Fuzzing generates exactly the strange sizes and lengths that trigger overflow and wraparound bugs, and ASan turns each silent overflow into a precise report. Comments and one debugger run do not explore inputs; bigger buffers only move the boundary.

**Quiz:** Why is AddressSanitizer usually not enabled in production builds?
A. It only works on Windows
B. Its documentation says the runtime is a testing tool not designed for security-sensitive production use, and it costs about 2x speed and more memory
C. It produces many false alarms
D. It removes bounds checks

*Answer:* B. Its documentation says the runtime is a testing tool not designed for security-sensitive production use, and it costs about 2x speed and more memory. ASan is precise (its docs say no false alarms) but slows programs about 2x, uses extra memory, and its runtime was not built with production security constraints in mind. It belongs in testing, CI (continuous integration: the build and tests that run on every change) and fuzzing.

## Lesson 13: Why memory-safe languages remove whole bug classes

Every fix in this course was a check a human had to remember: a bound here, a NULL there, a lock, a tag. A **memory-safe language** (MSL) makes the language or its compiler enforce those checks, so whole classes of bugs cannot be written in normal code. The joint guidance *The Case for Memory Safe Roadmaps* (December 2023), from CISA (the US Cybersecurity and Infrastructure Security Agency), the NSA (National Security Agency), the FBI and the cybersecurity agencies of Australia, Canada, the United Kingdom and New Zealand, lists C#, Go, Java, Python, Rust and Swift as examples.

They use two main techniques: run-time bounds checks, and either garbage collection or compile-time ownership rules for lifetimes.

**Bounds checks** turn a silent overflow into an immediate, contained failure. In Rust, Go and Java, every array or slice index is checked when it runs:

- Rust: the program *panics* (stops the thread with an error) instead of reading past the end.
- Go: the language specification says that for an out-of-range index "a run-time panic occurs".
- Java: the access throws `ArrayIndexOutOfBoundsException`.

[The Rust book](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html) explains why this matters with the same example as this course: in C, reading past the end is undefined behavior, a buffer overread that can expose data an attacker shouldn't see.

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
*Real output from both programs. The bad index stops the program at the faulting line instead of reading a neighbour's bytes.*

**Lifetimes** are handled in two ways. Go, Java, C# and Python use a *garbage collector* (GC): memory is freed automatically only when no reference to it remains, so a dangling pointer cannot exist. Rust has no garbage collector. Instead it uses **ownership**, with three rules from the Rust book: each value has an owner; there can be only one owner at a time; when the owner goes out of scope, the value is dropped (freed). The **borrow checker**, part of the compiler, proves that every reference ends before the value it points to is dropped. The book notes the payoff: these rules rule out double free, and "references will never be dangling references" ([chapter 4.2](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)).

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
*The compiler refuses the program. drop(s) takes ownership of s, so using s afterwards is a compile error rather than a security bug. (Output trimmed.)*

**Animation: Which defence removes which bug class**
1. The bug classes from this course, on the left; language features on the right.
2. Bounds checks on every index and slice remove spatial bugs: stack and heap overflows, over-reads and off-by-ones become a panic or exception, and an integer that wraps (as Rust release builds allow) is still caught at the next index.
3. Ownership with a borrow checker (Rust), or garbage collection (Go, Java), removes temporal bugs: use-after-free and double free.
4. Mandatory initialization removes uninitialized reads; checked types and tagged enums remove most type confusion.
5. Rust's unsafe blocks, and native code reached from Java or Python, switch these checks off. They are kept small so they can be reviewed hard.

Does this matter in practice? The numbers from the people who maintain the biggest C and C++ codebases say yes:

- **Microsoft**: at BlueHat IL 2019, a Microsoft security conference, the Microsoft Security Response Center (MSRC) reported that about 70 percent of the vulnerabilities it fixed with a security update each year, 2006 to 2018, were memory safety issues.
- **Chromium**: around 70 percent of high-severity security bugs are memory safety problems, based on 912 bugs since 2015; half of those are use-after-free.
- **Android**: as new code shifted to Rust, Java and Kotlin (a memory-safe language that compiles to the same bytecode as Java), memory safety bugs fell from 76 percent of Android's vulnerabilities in 2019 to 35 percent in 2022, and Google reported zero memory safety vulnerabilities found in Android's Rust code up to then. Google later reported 24 percent for 2024 and under 20 percent for 2025.
- **Zero-days**: CISA cites Project Zero's finding that 67 percent of zero-days in 2021 were memory safety bugs.

**Animation: Share of vulnerabilities that are memory safety bugs**
1. Large C and C++ codebases: Microsoft (CVEs fixed 2006 to 2018), Chromium (high severity, since 2015), Android in 2019, and in-the-wild zero-days in 2021. These four sit around two thirds or more; the last bar comes next.
2. Android 2022: after most new code was written in memory-safe languages, the share fell to 35 percent. Old C and C++ was not rewritten; new code simply stopped adding memory bugs at the old rate.

The 2023 guidance asks every software maker to publish a **memory safe roadmap**: phases with dates, a date after which new systems are written only in an MSL, developer training, and regular public updates on progress. It also asks for a plan for the C and C++ libraries a product depends on, and it notes that MSLs keep escape hatches, such as Rust's `unsafe` keyword, that need careful review. A later CISA and FBI guide, *Product Security Bad Practices*, asked makers to publish such a roadmap by the end of 2025. Google's Android team and its 2024 memory safety paper make the same practical point: large rewrites are rarely feasible, so the focus is on new code.

For the C and C++ that remains, the defences in this course still apply, plus *mitigations* built into compilers and operating systems: stack canaries, non-executable memory, address space layout randomization, control-flow integrity and hardened allocators. They make a bug much harder to exploit but do not remove it. They are the subject of the next course, exploit-mitigations.

> **key:** Memory-safe languages do not make programs bug-free, but they turn the bug classes of this course from silent corruption into compile errors or clean crashes. About two thirds of severe bugs in big C and C++ codebases are memory bugs, so moving new code to memory-safe languages removes most of the worst bugs at the source.

**Practise legally.** Only test programs you own or platforms that invite it.

- [pwn.college](https://pwn.college/) (Arizona State University): free, structured dojos; its Program Security material covers memory errors.
- [Exploit Education](https://exploit.education/): virtual machines with deliberately vulnerable C programs for memory-corruption practice.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University): beginner capture-the-flag challenges, including binary exploitation.
- [OverTheWire wargames](https://overthewire.org/wargames/): start with Bandit for Linux basics, then Narnia, a wargame of small vulnerable C programs.

A good first exercise needs no platform at all: take each vulnerable program in this course, compile it with `-fsanitize=address`, trigger the bug with a long or odd input, read the report, and confirm the fixed version runs clean.

**Quiz:** A team rewrites its image parser in Rust without any `unsafe` blocks. Which bug from this course can it still have?
A. A logic bug that accepts a huge width and exhausts memory, or panics on a bad index
B. A use-after-free of a decoded frame
C. A heap overflow from an unchecked length
D. A format string bug through println!

*Answer:* A. A logic bug that accepts a huge width and exhausts memory, or panics on a bad index. Safe Rust checks bounds and lifetimes, so overflows and UAFs become panics or compile errors, and its formatting macros require literal format strings. It does not stop logic errors: accepting absurd sizes or panicking on bad input is still a denial-of-service bug that needs validation.

**Quiz:** According to the Android data, what most reduced Android's share of memory safety vulnerabilities?
A. Rewriting all old C++ in Rust
B. Turning on AddressSanitizer in production
C. Writing most new code in memory-safe languages while leaving existing C++ in place
D. Removing the media library

*Answer:* C. Writing most new code in memory-safe languages while leaving existing C++ in place. Google's 2022 post says the goal was not to convert existing C/C++ but to shift new development to memory-safe languages. As new unsafe code shrank, the share of memory safety bugs fell from 76 to 35 percent.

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
