# Linkers and loaders: ELF, relocations, symbols and dynamic linking

How object files become running programs on Linux: ELF sections and symbols, relocations, static libraries, a linker built in Python, PIC, the GOT and PLT, ld.so start-up, interposition, versions and TLS.

Systems foundations · Core · 16 lessons · about 190 minutes · https://devdump.katkode.com/courses/linkers-loaders-elf

Why it matters: Undefined symbols, slow startup, LD_PRELOAD and PLT/GOT exploits all make sense once you know what the linker and loader actually do.

Prerequisites: [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Read sections, symbols and relocations with readelf, explain resolution and relocation, and how sections become loadable segments
- Compute the bytes a linker writes for PC32, PLT32 and absolute relocations from S, A and P
- Predict link failures from archive order, duplicate or weak symbols, and non-PIC objects in a PIE
- Explain how PIC, the GOT, the PLT and lazy binding let shared libraries run at any address
- Trace what ld.so does before main: mapping, dynamic and copy relocations, and initializer order
- Explain lookup scope, interposition, LD_PRELOAD and visibility, and their effect on inlining
- Explain how thread-local variables are reached from the thread pointer, the four TLS access models, and linker relaxation
- Use sonames, symbol versions, GNU hash and DT_RELR, and debug load failures with readelf and LD_DEBUG

## Lesson 1: The address problem: what linkers and loaders are for

Recall from **Learn C: pointers, memory and the toolchain**: each `.c` file is compiled on its own into a `.o` object file, and the linker joins the objects by symbol name. This course opens that last step up, and the one after it: getting the program into memory and running. Everything here is ELF on Linux; macOS (Mach-O) and Windows (PE) use the same ideas with other formats and tools, so follow along in a Linux container or VM.

Tiny example. `main.c` calls `area(2, 5)`, which lives in `area.c`. When the compiler turns `main.c` into machine code, it must emit a `call` instruction with a target address. What address can it write? It has never seen `area.c`, it does not know where the linker will put `area`'s code, and `printf` lives in a C library whose address may only be chosen when the program starts.

```
$ x86_64-linux-musl-gcc -O1 -fno-pie -c main.c area.c
$ x86_64-linux-musl-objdump -dr main.o        (trimmed)
   e:  e8 00 00 00 00     call   13 <main+0x13>
                f: R_X86_64_PLT32   area-0x4
  15:  8b 15 00 00 00 00  mov    0x0(%rip),%edx
                17: R_X86_64_PC32   area_calls-0x4
  25:  e8 00 00 00 00     call   2a <main+0x2a>
                26: R_X86_64_PLT32  printf-0x4
```
*Real output for the running example (x86-64 Linux target, GCC 14, GNU binutils 2.44). The four zero bytes after each opcode are holes; the indented lines are the notes that describe them. In later listings, gcc, readelf, objdump and nm stand for these x86-64 Linux tools.*

The answer: it writes **zeros** and leaves a note. `e8` is the x86-64 `call` opcode, followed by a 4-byte target field that is still `00 00 00 00`. The indented line under it is a **relocation**: an instruction to a later tool that says, in effect, 'at byte 0xf of this code, write the address of `area`, computed this way'. The same happens for the global variable `area_calls` and for `printf`.

So someone must later (1) find which file defines each name and (2) choose final addresses and fill every hole. That someone is the **linker** (on Linux usually GNU `ld`, LLVM `lld` or `mold`, run for you by `gcc`).

Ian Lance Taylor's series on linkers puts it simply: a linker converts object files into executables and shared libraries. Inside, it does two jobs:

- **Symbol resolution**: match every use of a name to exactly one definition.
- **Relocation**: give every piece of code and data a final address, then patch every hole using those addresses.

A third job happens when the program runs: **loading**, which maps the program into memory. On Linux the kernel maps the executable, and for programs that use shared libraries a user-space program called the **dynamic loader** (`ld.so`, also called the dynamic linker) maps the libraries and fills the holes that could not be filled at link time.

**Animation: Who fills each hole, and when**
1. Compile time: each .c file becomes a .o with holes. main.o knows it calls area and printf and reads area_calls, but has no address for any of them.
2. Link time: the linker reads all objects plus the C library, resolves each name to one definition, picks addresses and patches the holes it can.
3. Static linking: libc's code is copied into the executable, so every hole is filled now. The kernel only has to map the file and jump to its entry point.
4. Dynamic linking: printf stays in libc.so, whose address is chosen at start-up. Some holes survive into the executable, and ld.so fills them before main runs.

**Predict:** After linking the program statically, the `call area` instruction at address 0x400343 reads `e8 21 00 00 00`, and `area` starts at 0x400369. The instruction is 5 bytes long. Where does 0x21 come from?

*Answer:* x86-64 `call` stores a **distance**, not an address: target minus the address of the next instruction. The next instruction starts at 0x400343 + 5 = 0x400348, and 0x400369 - 0x400348 = 0x21, stored little-endian as `21 00 00 00`. So the linker could only fill this hole after it had chosen addresses for both `main` and `area`. Lesson 5 turns this into the general formula the linker applies to every hole.

> **key:** The compiler cannot know final addresses, so it leaves holes and writes relocations describing them. The linker resolves names to definitions, picks addresses and fills the holes. Whatever depends on where shared libraries land is filled by the dynamic loader at start-up, or even later.

> **warn:** A linker does not just concatenate files. It decides the address of every function and variable, discards what nobody uses from static libraries, rewrites instructions to point at the right places, and builds the tables the loader needs.

**Quiz:** Every file compiles, but the build stops with "undefined reference to `area'". Which tool printed this, and why could no earlier step notice?
A. The linker, because only it sees all object files together and finds that none defines area
B. The preprocessor, because the header declaring area was not included
C. The compiler, because it type-checks calls against definitions
D. The kernel, because execve could not find area in memory

*Answer:* A. The linker, because only it sees all object files together and finds that none defines area. Each .c file is compiled alone, so the compiler is happy with a declaration. Only the linker sees every object at once, and it is the first tool that can notice that no input defines the name.

**Quiz:** On a system that randomizes where libraries are loaded, which address can only be known once the program starts?
A. The distance from main to area when both are in the same executable
B. The size of the area_calls variable
C. The address of printf inside a shared libc.so
D. The offset of main inside main.o's .text section

*Answer:* C. The address of printf inside a shared libc.so. A shared library is mapped at a base address chosen when the program starts, so its functions' addresses are unknown until then. Distances inside one executable are fixed when it is linked, and sizes and section offsets are already known when the object is compiled.

## Lesson 2: Inside an ELF object file: header, sections and their flags

Every file the linker reads or writes on Linux uses one format: **ELF**, the Executable and Linkable Format, defined by the System V generic ABI (gABI). One format covers four kinds of file, told apart by the `e_type` field of the header: relocatable objects (`.o`, type REL), executables (EXEC), shared objects (DYN, which also covers position-independent executables) and core dumps (CORE).

Every ELF file starts with a fixed header (its first four bytes are 0x7f followed by the letters `ELF`), and the rest can be viewed two ways: as *segments* (what gets loaded into memory) and as *sections* (named pieces for linkers and tools). **Binary reverse engineering: ARM64, compiled languages and firmware** covers both views from a reverser's side. This lesson looks at an object file from the linker's side, where sections are everything: a `.o` has no program headers at all, because nobody loads it directly.

```
$ x86_64-linux-musl-readelf -S -W main.o     (columns trimmed)
[Nr] Name               Type      Off    Size   ES Flg Lk Inf
[ 1] .text              PROGBITS  000040 000034 00  AX  0   0
[ 2] .rela.text         RELA      0001d8 000060 18   I 11   1
[ 3] .data              PROGBITS  000074 000000 00  WA  0   0
[ 4] .bss               NOBITS    000074 000000 00  WA  0   0
[ 5] .rodata.str1.1     PROGBITS  000074 000007 01 AMS  0   0
[ 6] .comment           PROGBITS  00007b 000013 01  MS  0   0
[ 7] .note.GNU-stack    PROGBITS  00008e 000000 00      0   0
[ 9] .eh_frame          PROGBITS  0000c0 000030 00   A  0   0
[11] .symtab            SYMTAB    0000f0 0000c0 18     12   4
[12] .strtab            STRTAB    0001b0 000024 00      0   0
[13] .shstrtab          STRTAB    000250 00007b 00      0   0
Flags: W write, A alloc, X execute, M merge, S strings, I info
```
*main.o from lesson 1. Off and Size are byte offsets in the file; ES is the size of one entry for tables.*

Reading the table:

- `.text`: machine code. Flags `AX`: occupies memory at run time (alloc) and is executable.
- `.data` and `.bss`: initialized and zero-initialized writable globals (`WA`). `.bss` has type NOBITS: it has an offset but takes **no bytes in the file**; the loader creates zeros.
- `.rodata.str1.1`: our format string. `M` and `S` mark mergeable strings of 1-byte characters, so the linker may keep one copy of identical strings from many files.
- `.rela.text`: the relocations for section 1 (`Inf` = 1). Entry size 0x18 = 24 bytes.
- `.symtab` and `.strtab`: the symbol table and the names it points into (next lesson). `.shstrtab` holds the section names themselves.
- `.eh_frame`: unwind tables used by C++ exceptions and debuggers. `.note.GNU-stack`: an empty marker meaning this code does not need an executable stack. `.comment`: the compiler's version string.

**Animation: main.o laid out byte by byte (offsets in hex)**
1. The ELF header sits at offset 0 and is 64 bytes in ELF64. Its e_shoff field (0x2d0 here) says where the section header table starts, at the end of the file.
2. Code and data come first: .text (0x34 bytes of main), the 7-byte format string, then .comment, notes and .eh_frame. .data and .bss are empty in main.o, so they take no cells.
3. Then the linker's tables: the symbol table (8 entries of 24 bytes = 0xc0), its strings, and .rela.text: 0x60 bytes = 4 relocations of 24 bytes, one per hole in main.
4. Last, the section names and the section header table: 14 headers of 64 bytes each = 0x380 bytes, ending at 0x650 = 1616, exactly the size of main.o on disk.

**Predict:** `.rela.text` is 0x60 bytes and each entry is 0x18 bytes. How many relocations does main.o's code have, and what are they?

*Answer:* 0x60 / 0x18 = **4**. They are exactly the four holes from lesson 1: the call to `area`, the load of `area_calls`, the address of the format string, and the call to `printf`. A relocation section always applies to one target section, named by its Info field, which is why there is a separate `.rela.eh_frame` (0x238) for the unwind tables.

The header fields a linker reads first are few: `e_type` (REL here), `e_machine` (x86-64), `e_shoff` (where the section header table is), `e_shnum` (14 sections) and `e_shstrndx` (which section holds the names: 13). From the section headers it finds everything else. An executable additionally has `e_phoff` and `e_phnum` for program headers and `e_entry` for the first instruction to run (lesson 6).

The full definitions are in the gABI and in the [elf(5) man page](https://man7.org/linux/man-pages/man5/elf.5.html), which lists every structure with its C declaration.

> **key:** An object file is a list of sections: code, data, read-only data, and the tables the linker needs (symbols, strings, relocations). Flags say how each section behaves at run time (alloc, write, execute), and NOBITS sections like .bss cost no file space.

**Quiz:** A file has `.bss` with Size 0x400 but the file is only 0x300 bytes long in total. Is it corrupt?
A. Yes: a section cannot be larger than the file
B. No: .bss is NOBITS, so it records a size in memory but stores no bytes in the file
C. Yes, unless the file is compressed
D. No: .bss is always stored at the end of the file, after the section headers

*Answer:* B. No: .bss is NOBITS, so it records a size in memory but stores no bytes in the file. .bss holds zero-initialized data. Storing zeros would waste space, so the section header records its size and the loader produces zero-filled memory. Its file offset is only a placeholder.

**Quiz:** Which section tells the linker where the holes in `.text` are?
A. .symtab
B. .strtab
C. .shstrtab
D. .rela.text

*Answer:* D. .rela.text. .rela.text holds one relocation entry per hole in .text: the offset of the hole, the symbol it refers to, the relocation type and an addend. .symtab and .strtab describe the symbols those entries point at.

## Lesson 3: Symbol tables: global, local, weak and undefined

A **symbol** is a name the linker tracks: a function, a global variable, or a section. Each entry in `.symtab` is a 24-byte `Elf64_Sym` with the name (an offset into `.strtab`), a **value** (in an object file, the offset inside its section), a size, a **type** (FUNC, OBJECT, SECTION, FILE, NOTYPE), a **binding** (LOCAL, GLOBAL, WEAK), a **visibility** (whether other modules may see it, lesson 12), and a **section index** saying which section defines it.

The section index carries the key fact for linking: `UND` means 'used here, defined somewhere else'. Our two objects show it.

```
$ readelf -s main.o area.o     (trimmed)
File: main.o
 Num: Value  Size Type    Bind   Vis      Ndx Name
   4: 0000     52 FUNC    GLOBAL DEFAULT    1 main
   5: 0000      0 NOTYPE  GLOBAL DEFAULT  UND area
   6: 0000      0 NOTYPE  GLOBAL DEFAULT  UND area_calls
   7: 0000      0 NOTYPE  GLOBAL DEFAULT  UND printf
File: area.o
   3: 0000     13 FUNC    GLOBAL DEFAULT    1 area
   4: 0000      4 OBJECT  GLOBAL DEFAULT    4 area_calls
```
*main is defined in section 1 (.text) of main.o; area_calls is defined in section 4 (.bss) of area.o, because it is initialized to 0; it is 4 bytes long.*

**Animation: Resolution: matching each undefined symbol to one definition**
1. Each object's symbol table splits into definitions (with a section index) and references (UND). main.o defines only main.
2. area.o defines area (FUNC in .text) and area_calls (OBJECT in .bss). The linker records both in one global table.
3. Each UND reference in main.o is bound to the one global definition with that name. These links are what the relocations of lesson 5 use.
4. printf is still undefined, so the linker keeps looking in the libraries on the command line: the C library supplies it.

**Bindings.** A `static` function or file-scope variable is **LOCAL**: other objects never see it, so two files may each have a local `helper`. Non-static names are **GLOBAL**. The gABI sets the rules: the linker refuses two GLOBAL definitions of one name, and a **WEAK** definition yields to a GLOBAL one without an error. Two more weak rules: the linker does not pull archive members just to satisfy an undefined weak reference, and an unresolved weak reference gets the value zero.

Weak definitions give libraries overridable defaults. Below, `lib.c` provides an empty weak `log_hook`; `app.c` defines a real one, and the linker keeps the GLOBAL definition with no complaint.

```
/* lib.c */  __attribute__((weak)) void log_hook(const char *m) { (void)m; }
/* app.c */  void log_hook(const char *m) { printf("hook: %s\n", m); }

$ readelf -s lib.o app.o | grep log_hook
     3: 0000  1 FUNC    WEAK   DEFAULT    1 log_hook     (lib.o)
     4: 0000 27 FUNC    GLOBAL DEFAULT    1 log_hook     (app.o)

/* undefined weak: call it only if someone defined it */
extern void maybe(void) __attribute__((weak));
int main(void) { if (maybe) maybe(); return 0; }
$ objdump -d wu     (after a static link with no definition of maybe)
  400315:  b8 00 00 00 00   mov  $0x0,%eax     # address of maybe = 0
  40031a:  48 85 c0         test %rax,%rax
```

**Tentative definitions.** In C, `int count;` at file scope with no initializer is a *tentative definition*. Old compilers emitted it as a **COMMON** symbol (section index `COM`), and the linker silently merged all COMMON symbols of the same name into one variable. The Porting to GCC 10 guide says GCC now defaults to `-fno-common`: such variables are ordinary definitions in `.bss`, so declaring `int count;` in a header included by two files is a link error, as it should be. `-fcommon` restores the old behavior.

C++ creates duplicates on purpose: inline functions and template instantiations are emitted into every object that uses them. The compiler puts each copy in a **COMDAT group** (a gABI section group identified by a signature, such as the mangled name), and the linker keeps one group per signature and discards the rest, with no error.

**Predict:** Two files each contain `int count;` at file scope (no `extern`, no initializer). You build with GCC 14 defaults. Does it link?

*Answer:* **No.** GNU ld reports `t2.o:(.bss+0x0): multiple definition of 'count'; t1.o:(.bss+0x0): first defined here`. Since GCC 10, `int count;` is a normal definition in `.bss`. With `-fcommon`, readelf shows `count` with section index `COM` in each object and the link succeeds, merging them into one variable. The fix is the one from the prereq course: `extern int count;` in the header, one definition in one .c file.

> **warn:** With glibc, weak definitions only matter at static link time. Ulrich Drepper's *How To Write Shared Libraries* notes that a definition in a shared library being weak has no effect: the dynamic linker takes the first definition it finds, weak or not (lesson 12).

> **key:** A symbol's section index says whether it is defined here or UND; its binding says who may see it (LOCAL) and how clashes are handled (two GLOBALs is an error, GLOBAL beats WEAK, unresolved WEAK is zero).

**Quiz:** `util.o` defines a GLOBAL `parse` and `fallback.o` defines a WEAK `parse`. Both are on the link line. What happens?
A. Link error: multiple definition of parse
B. The weak definition wins because it appears later
C. The global definition is used and the weak one is ignored, with no error
D. Both are kept and the loader picks one at random

*Answer:* C. The global definition is used and the weak one is ignored, with no error. The gABI rule: a GLOBAL definition plus a WEAK one of the same name is not an error, and references bind to the GLOBAL one. Two GLOBAL definitions would be an error.

**Quiz:** What does `if (maybe) maybe();` rely on when `maybe` is declared weak and nobody defines it?
A. An unresolved weak symbol has the value 0, so the test is false
B. The call is removed by the compiler
C. The linker pulls a default definition from libc
D. The program crashes at the call

*Answer:* A. An unresolved weak symbol has the value 0, so the test is false. Unresolved weak references resolve to zero; in the static build the address load became `mov $0x0`, so the test is false and the call never runs. The linker does not extract archive members to satisfy undefined weak references.

## Lesson 4: Static libraries: why the order of -l flags matters

A static library (`libarea.a`) is an **archive**: a bundle of `.o` files made by `ar`, plus an index of which member defines which symbol. The prereq course used one with `-larea`. Two surprises follow from how the linker uses it:

1. It pulls **whole members**, and only those that define a symbol that is undefined at that moment. A member nobody needs is not copied at all.
2. GNU ld searches each archive **once**, at the point where it appears on the command line. Within that one archive it rescans the members until no new one is pulled, so member order inside one archive does not matter; it never goes back to an earlier archive.

```
$ ar rcs libarea.a area.o
$ gcc -static -no-pie -L. -larea main.o -o bad
ld: main.o: in function `main':
main.c:(.text+0xf): undefined reference to `area'
ld: main.c:(.text+0x17): undefined reference to `area_calls'
$ gcc -static -no-pie main.o -L. -larea -o good       # links
$ gcc -static -no-pie main.o -L. -larea -o good -Wl,-Map=app.map
$ head -3 app.map
Archive member included to satisfy reference by file (symbol)

./libarea.a(area.o)           main.o (area)
```
*Real output. With the library first, nothing was undefined yet when the linker scanned it, so area.o was skipped. The link map records why each member was pulled in.*

The GNU ld manual describes the rule: if an archive defines a symbol that was undefined in some object *before* the archive on the command line, the linker includes the member; an undefined symbol in an object appearing *later* will not cause the archive to be searched again. In other words the linker keeps a running set of undefined names while it walks the command line left to right.

That also explains why static programs stay small: our `app_static` pulled **36 of the 1,345 members** of musl's `libc.a` (printf, the stdio internals it calls, exit, and start-up code), according to its link map. The unit is the member: if one `.o` defines ten functions and you use one, all ten come along. Compiling with `-ffunction-sections` and linking with `--gc-sections` lets the linker drop unused functions inside members.

**Animation: The left-to-right scan for: m.o -la -lb**
1. m.o is an object file, so it is always included. It defines main and leaves a1 undefined.
2. liba.a: member a1.o defines a1, so it is pulled in. a1.o itself needs b1. a2.o and unused.o define nothing needed right now and are skipped.
3. libb.a: b1.o defines b1 and is pulled in, but it needs a2, which lives in liba.a. The linker has already left liba.a behind.
4. End of the command line with a2 still undefined: ld reports libb.a(b1.o): undefined reference to a2. Listing -la again after -lb, or grouping the two archives, fixes it.

```
$ gcc -static -no-pie m.o -L. -la -lb -o t1
ld: ./libb.a(b1.o): in function `b1':
b1.c:(.text+0x5): undefined reference to `a2'
$ gcc -static -no-pie m.o -L. -la -lb -la -o t2                           # ok
$ gcc -static -no-pie m.o -L. -Wl,--start-group -la -lb -Wl,--end-group -o t3   # ok
$ nm t3 | grep -E 'a1|a2|b1|never_used'
0000000000400323 T a1
0000000000400345 T a2
0000000000400334 T b1
```
*never_used lives in liba.a(unused.o); no input referenced it, so it is absent from the program.*

`--start-group ... --end-group` makes GNU ld search the grouped archives repeatedly until no new undefined references appear. Its manual warns that this has a significant performance cost and suggests using it only for unavoidable circular references.

Not every linker behaves this way. LLVM's `lld` documentation says lld remembers the symbol table of archives it has already seen, so a later reference can still be resolved from an earlier archive and groups are redundant (`--warn-backrefs` reports links that would fail with GNU ld). Linking the failing `m.o liba.a libb.a` order above with lld 20 succeeded. A build that only works with lld may therefore break on GNU ld. Shared libraries can hit the same trap: Ubuntu's GCC passes `--as-needed` to the linker by default, so a shared library listed before the objects that use it is dropped and the link fails with the same undefined reference.

> **tip:** Order link inputs from users to providers: your objects first, then libraries in dependency order (a library before the libraries it needs). If two libraries need each other, list one twice or group them.

**Quiz:** You link `gcc main.o -lnet -lcrypto` statically, and libnet's members call functions in libcrypto. Will it link with GNU ld?
A. No: libcrypto must come first so its symbols are known
B. Only with --start-group
C. Only with lld
D. Yes: libnet is scanned first, which adds its undefined crypto calls, and libcrypto then resolves them

*Answer:* D. Yes: libnet is scanned first, which adds its undefined crypto calls, and libcrypto then resolves them. When the linker reaches -lcrypto, the undefined set already contains the crypto functions that libnet's pulled members need, so the right libcrypto members are extracted. Users before providers is exactly the order the single pass needs.

**Quiz:** A static library has one member, `strutil.o`, defining 40 functions. Your program calls one of them. With default flags, what ends up in the executable?
A. Only the one function you call
B. All 40 functions, because the whole member is included
C. Nothing: static libraries are loaded at run time
D. All members of the library

*Answer:* B. All 40 functions, because the whole member is included. The linker's unit is the archive member. Pulling strutil.o brings all of its code. Splitting functions into separate sections (-ffunction-sections) and linking with --gc-sections lets the linker discard the unreferenced ones.

## Lesson 5: Relocations: the notes that say how to patch each hole

A relocation answers three questions about one hole: **where** is it, **which symbol** does it need, and **how** should the value be computed. On x86-64 each entry is a 24-byte `Elf64_Rela`:

- `r_offset`: the byte offset of the hole inside the target section.
- `r_info`: the symbol index (upper 32 bits) and the relocation type (lower 32 bits).
- `r_addend`: a constant to add. The x86-64 psABI (the processor supplement to the gABI) uses only this 'RELA' form with explicit addends.

```
$ readelf -r main.o
Relocation section '.rela.text' contains 4 entries:
    Offset          Info           Type            Sym. Name + Addend
00000000000f  000500000004 R_X86_64_PLT32   area - 4
000000000017  000600000002 R_X86_64_PC32    area_calls - 4
00000000001c  00030000000a R_X86_64_32      .rodata.str1.1 + 0
000000000026  000700000004 R_X86_64_PLT32   printf - 4
```
*Info 0x000500000004 = symbol 5 (area in main.o's symbol table), type 4 (PLT32).*

The psABI defines each type as a formula over a few letters: **S** is the symbol's final address, **A** the addend, **P** the address of the hole itself (the 'place'), and **L** the address of the symbol's PLT entry, a stub used for calls into shared libraries (lesson 11). The four types in our example:

- `R_X86_64_64`: S + A, an 8-byte absolute address.
- `R_X86_64_32`: S + A truncated to 4 bytes; the linker must check that the value zero-extends back to the full 64-bit address.
- `R_X86_64_PC32`: S + A - P, a 4-byte signed distance.
- `R_X86_64_PLT32`: L + A - P. In a static link no PLT entry is needed, so the linker uses the function itself and it behaves like PC32.

$$
\text{value} = S + A - P \qquad \text{(PC32 and PLT32)}
$$
*Why the addend is -4: the CPU measures a RIP-relative distance from the end of the instruction. When the 4-byte field is the last thing in the instruction, the end is P + 4, so the distance to S is S - (P + 4) = S + (-4) - P.*

**Worked example**, with the addresses GNU ld chose for `app_static`: `main` at 0x400335, `area` at 0x400369, `area_calls` at 0x406170, the format string at 0x403980.

- Call to area: the hole is at main + 0xf, so P = 0x400344. S + A - P = 0x400369 - 4 - 0x400344 = **0x21**.
- Load of area_calls in main: P = 0x400335 + 0x17 = 0x40034c. 0x406170 - 4 - 0x40034c = **0x5e20**.
- The string: R_X86_64_32 gives S + A = **0x403980**, written into `mov $0x403980,%edi`.

Now the odd one. Inside `area`, the instruction `addl $0x1,area_calls(%rip)` has one more byte, the immediate `01`, *after* the 4-byte field. The instruction ends at P + 5, so the assembler wrote addend **-5**: P = 0x40036b and 0x406170 - 5 - 0x40036b = **0x5e00**. The linker never decodes instructions; the addend already encodes the geometry.

**Animation: Patching three holes in app_static (bytes in hex)**
1. Before relocation: each instruction carries a zero-filled 4-byte field. The red cells are the holes; their positions are the r_offset values plus the section's final address.
2. call area at 0x400343: P = 0x400344, S = 0x400369, A = -4, so 0x21. Stored little-endian, lowest byte first.
3. mov area_calls(%rip),%edx at 0x40034a: P = 0x40034c, S = 0x406170, A = -4, so 0x5e20.
4. The addl in area: the 01 immediate follows the field, so A = -5. P = 0x40036b gives 0x5e00. Both instructions now reach 0x406170.

**Predict:** The link error in lesson 4 said `main.c:(.text+0xf): undefined reference to 'area'`. What is the `+0xf`?

*Answer:* It is the **r_offset** of the relocation that could not be resolved: the hole at byte 0xf of main.o's `.text`. The second error, `(.text+0x17)`, is the `area_calls` relocation. GNU ld reports the hole, not a source line: it takes the file name from the object's FILE symbol. Built with `-g`, the same error reads `main.c:5:(.text+0xf)`, because ld then looks the offset up in the debug line table.

> **key:** Every hole gets one formula: absolute types compute S + A, PC-relative types compute S + A - P. The assembler puts instruction-shape details into the addend, so the linker only needs the symbol's address, the hole's address and the formula.

**Quiz:** Suppose the linker had placed `area` at 0x400400 instead (main unchanged at 0x400335). What 4-byte value goes into the call at main + 0xf?
A. 0xb8
B. 0x400400
C. 0xbc
D. 0xcb

*Answer:* A. 0xb8. P = 0x400335 + 0xf = 0x400344 and A = -4, so 0x400400 - 4 - 0x400344 = 0xb8. Equivalently, the target minus the next instruction's address 0x400348.

**Quiz:** Why do the two instructions that access `area_calls` use different addends (-4 in main, -5 in area)?
A. The variable moved between the two links
B. PLT32 always uses -5
C. In area's addl, a 1-byte immediate follows the displacement, so the instruction ends 5 bytes after the hole
D. The addend depends on the size of the variable

*Answer:* C. In area's addl, a 1-byte immediate follows the displacement, so the instruction ends 5 bytes after the hole. RIP-relative addressing measures from the end of the instruction. In main the 4-byte field ends the instruction (P + 4); in area the immediate 01 comes after it (P + 5). The assembler accounts for that in the addend.

## Lesson 6: From sections to segments: laying out an executable

After resolution, the linker decides the **layout**: which address every byte gets. It works in two steps. First it merges input sections with the same name into **output sections**, in command-line order: every `.text` from every input becomes one `.text`. Then it groups output sections by permission into **segments**, described by program headers that the kernel and ld.so use to map the file (lesson 2's 'segments' view).

The rules come from a **linker script**. GNU ld has a built-in default, printed by `ld --verbose`. For a non-PIE x86-64 executable it starts at 0x400000 and lists which input sections go where. Most Linux distributions' GNU ld defaults to `-z separate-code`, which keeps the headers and read-only data out of the executable segment, so you will usually see four LOAD segments (R, R E, R, RW) instead of the two this toolchain made; the grouping-by-permission rule is the same.

```
$ ld --verbose      (excerpt of the default script)
  PROVIDE (__executable_start = SEGMENT_START("text-segment", 0x400000));
  . = SEGMENT_START("text-segment", 0x400000) + SIZEOF_HEADERS;
  ...
  .text           :
  {
    *(.text.unlikely .text.*_unlikely .text.unlikely.*)
    *(.text.exit .text.exit.*)
    *(.text.startup .text.startup.*)
    *(.text.hot .text.hot.*)
    *(.text .stub .text.* .gnu.linkonce.t.*)
    ...
  . = DATA_SEGMENT_ALIGN (CONSTANT (MAXPAGESIZE), CONSTANT (COMMONPAGESIZE));
  ...
  .data           : { ... }
  .bss            : { ... }
```
*The dot is the location counter: the address of the next byte. Each line inside .text names input sections to place there, in order.*

```
$ readelf -l -W app_static
Elf file type is EXEC (Executable file)
Entry point 0x40021b
  Type       Offset   VirtAddr  FileSiz  MemSiz   Flg Align
  LOAD       0x000000 0x400000  0x004790 0x004790 R E 0x1000
  LOAD       0x004ff0 0x405ff0  0x000120 0x000800 RW  0x1000
  NOTE       0x000190 0x400190  0x000030 0x000030 R   0x8
  GNU_STACK  0x000000 0x000000  0x000000 0x000000 RW  0x10
  GNU_RELRO  0x004ff0 0x405ff0  0x000010 0x000010 R   0x1
 Section to Segment mapping:
   00     .note.gnu.property .init .text .fini .rodata .eh_frame
   01     .init_array .fini_array .data .bss
```
*Addresses trimmed to 6 hex digits. The C library's start-up objects came first on the link line, which is why _start (0x40021b) precedes main (0x400335).*

**Animation: Input sections become output sections, then segments**
1. Inputs: start-up code from the C runtime (crt1.o), our two objects and 36 members of libc.a. Each brings its own .text, and some bring .rodata, .data and .bss.
2. Merging: the .text pieces are concatenated in command-line order into one output .text, and likewise for .rodata, .data and .bss.
3. Grouping: read-only and executable output sections share the first LOAD segment (R E); writable ones share the second (RW). Two segments, so the kernel needs only two file mappings.
4. The ELF header's entry point names _start, the C runtime's first instruction. It sets up the environment, calls __libc_start_main, which calls main.

Two rules shape these numbers.

**Congruence.** The gABI requires loadable segments to have `p_vaddr` and `p_offset` congruent modulo the page size: the second segment starts at file offset 0x4ff0 and address 0x405ff0, and both end in 0xff0. That lets the kernel map file pages straight into memory pages without copying, because a page of the file lands exactly on a page of the address space.

**Zero fill.** The RW segment has FileSiz 0x120 but MemSiz 0x800. The extra 0x6e0 bytes are mostly `.bss`: the loader maps the file part and supplies zero-filled memory for the rest. How the kernel does this, and the VMAs it creates, is covered in **System calls and mmap** (lesson 5). `GNU_RELRO` marks the range ld.so may make read-only after relocation (**Exploit mitigations: ASLR, DEP, canaries and CFI**, lesson 7), and `GNU_STACK` with flags RW says the stack need not be executable.

**Predict:** The RW segment's MemSiz is 0x800 and its FileSiz is 0x120. How many bytes of zeros does the loader create, and why is that cheaper than storing them?

*Answer:* 0x800 - 0x120 = **0x6e0** (1,760) bytes. They cover `.bss` and the padding before it. Storing zeros would grow the file and cost disk reads; zero-filled anonymous memory costs nothing until a page is first touched.

> **tip:** To see exactly where every input section landed, link with `-Wl,-Map=app.map`. The map lists each archive member pulled in (and which reference pulled it), then every output section with its input pieces and addresses.

> **key:** The linker merges same-named input sections into output sections, assigns addresses following a linker script, and groups output sections by permission into a few PT_LOAD segments whose file offsets and addresses agree modulo the page size.

**Quiz:** Why do the RW segment's file offset (0x4ff0) and address (0x405ff0) end in the same three hex digits?
A. Coincidence of this particular program
B. The gABI requires offset and address to be congruent modulo the page size, so file pages map directly onto memory pages
C. The kernel copies the segment and needs matching low bits to find it
D. So that .bss lands on a page boundary

*Answer:* B. The gABI requires offset and address to be congruent modulo the page size, so file pages map directly onto memory pages. With 4 KiB pages, the low 12 bits (three hex digits) must match. mmap maps whole pages from a page-aligned file offset, and congruence makes the right bytes appear at the right addresses.

**Quiz:** Which address does the kernel jump to first when it starts the statically linked app_static?
A. main, at 0x400335
B. 0x400000, the start of the first LOAD segment
C. __libc_start_main
D. _start, at 0x40021b, the ELF header's entry point

*Answer:* D. _start, at 0x40021b, the ELF header's entry point. e_entry in the ELF header points at _start from the C runtime's crt1.o. _start calls __libc_start_main, which runs initializers and then calls main.

## Lesson 7: Build it: a static linker in about 110 lines of Python

The fastest way to be sure you understand lessons 2 to 6 is to write a linker. Ours links three freestanding objects (no C library) into an x86-64 Linux executable: `start.o`, a 4-instruction `_start` that calls `main` and exits through the `exit` system call (number 60 on x86-64 Linux), plus `main.o` and `area.o` from before, with `main` now returning `area(2, 5) + area_calls`.

It does what a real linker does, minus everything optional: parse each object's sections, symbols and relocations; lay out `.text` at 0x401000 and `.data`/`.bss` at 0x402000; build one global symbol table; apply PC32, PLT32, 32 and 64 relocations; write an ELF header and two PT_LOAD program headers. Only the Python standard library is used (`struct` to unpack the binary records).

```
# start.s
    .globl _start
    .text
_start:
    call main          # result in eax
    mov  %eax, %edi    # exit status
    mov  $60, %eax     # SYS_exit on x86-64 Linux
    syscall
    .section .note.GNU-stack,"",@progbits   # stack need not be executable

# link.ld: the same layout for GNU ld, to compare against
ENTRY(_start)
SECTIONS {
  . = 0x401000;
  .text : { *(.text) }
  . = 0x402000;
  .data : { *(.data) }
  .bss  : { *(.bss) }
}
```
*Objects were built with x86_64-linux-musl-gcc -O1 -fno-pie -fno-asynchronous-unwind-tables -ffreestanding -c, and start.s with the matching assembler.*

```
# 2. Resolve: one global table, exactly one definition per name
glob = {}
for o in objs:
    for s in o['syms']:
        if s['bind'] == 1 and s['shndx'] != 0:        # GLOBAL, defined
            if s['name'] in glob:
                sys.exit(f"multiple definition of {s['name']}")
            glob[s['name']] = o['addr'][s['shndx']] + s['value']

# 3. Relocate: patch every hole
for o in objs:
    for r in o['relas']:
        sec = o['secs'][r['target']]
        if sec['name'] not in image: continue     # skip .eh_frame etc.
        S = sym_addr(o, o['syms'][r['sym']])      # exits if undefined
        A, P = r['addend'], o['addr'][r['target']] + r['off']
        at = P - base[sec['name']]
        if r['type'] in (2, 4):                   # PC32, PLT32
            struct.pack_into('<i', image[sec['name']], at, S + A - P)
        elif r['type'] == 10:                     # R_X86_64_32
            struct.pack_into('<I', image[sec['name']], at, S + A)
        elif r['type'] == 1:                      # R_X86_64_64
            struct.pack_into('<Q', image[sec['name']], at, S + A)
```
*The heart of minilink.py. Step 1 (layout) already gave every input section an address in o['addr']; sym_addr returns a symbol's final address, or its section's address for section symbols.*

**Animation: The relocation loop, one hole at a time**
1. First relocation, in start.o: the call to main. S is main's final address after layout; P is start.o's .text (0x401000) plus offset 1.
2. PLT32 in a static link uses the function itself: S + A - P = 0x9. The call lands 9 bytes after the next instruction (0x401005), at main.
3. main.o's call to area. main.o's .text starts at 0x40100e, so the hole at offset 0xf is P = 0x40101d.
4. main.o reads area_calls with a PC32 load: 0x402000 - 4 - 0x401023 = 0xfd9.
5. area.o's addl has its immediate after the field, so A = -5: 0x402000 - 5 - 0x40102e = 0xfcd. All four holes are filled; nothing else in the bytes changed.

```
$ python3 minilink.py mine start.o main.o area.o
patch 0x401001: type  4 main       S=0x40100e A=-4 -> 0x00000009
patch 0x40101d: type  4 area       S=0x40102c A=-4 -> 0x0000000b
patch 0x401023: type  2 area_calls S=0x402000 A=-4 -> 0x00000fd9
patch 0x40102e: type  2 area_calls S=0x402000 A=-5 -> 0x00000fcd
symbols: {'_start': '0x401000', 'main': '0x40100e', 'area': '0x40102c', 'area_calls': '0x402000'}
$ ld -T link.ld start.o main.o area.o -o ref
$ python3 compare.py      # ref's .text bytes vs mine at file offset 0x1000
identical text bytes: True 57
$ readelf -l -W mine | grep LOAD
  LOAD  0x001000 0x0000000000401000 ... 0x000039 0x000039 R E 0x1000
  LOAD  0x002000 0x0000000000402000 ... 0x000000 0x000004 RW  0x1000
$ python3 minilink.py bad start.o main.o
patch 0x401001: type  4 main       S=0x40100e A=-4 -> 0x00000009
main.o: undefined reference to area
$ python3 minilink.py bad start.o main.o area.o area.o
multiple definition of area
```
*Real runs. Instead of running the executable, we checked it against GNU ld: with the same layout, all 57 bytes of code are identical.*

Look at what the output file contains: a 64-byte ELF header, two 56-byte program headers, 57 bytes of code and a data segment with FileSiz 0 and MemSiz 4 (just `area_calls`, created as zeros). No section headers at all: `readelf -l` reads it fine, because the kernel loads executables from program headers alone (segments are what gets loaded, lesson 2).

What a production linker adds on top: archives and the scan of lesson 4, COMMON and weak rules, dozens more relocation types, merging of identical strings, `.eh_frame` handling, garbage collection of unused sections, linker scripts, link-time optimization through compiler plugins (**Compilers and optimization levels (-O2, LTO, inlining)**, lesson 6), and for dynamic linking a whole second output: PLT, GOT, dynamic symbol table and dynamic relocations. The next five lessons build that second half.

**Predict:** You run `python3 minilink.py out start.o area.o main.o` (area.o before main.o). Will the program still compute the same result? What changes in the output file?

*Answer:* **Same result, different bytes.** Layout follows input order, so `area` now sits right after `_start` and `main` after `area`. Every S and P changes, so every displacement changes, but each still points at the right target: that is the whole point of relocation. Even `_start` could move: the linker writes its final address, wherever it lands, into the header's entry point.

> **key:** A linker is a layout pass, a symbol table and a relocation loop. Everything else in a real linker is more input formats, more relocation types, more output tables, or speed.

**Quiz:** Why must the linker finish layout for **all** inputs before applying any relocation?
A. Relocations must be applied in file order
B. Python cannot modify the buffer until it is complete
C. A hole may refer to a symbol in a later file, and S + A - P needs that symbol's final address
D. The ELF header must be written first

*Answer:* C. A hole may refer to a symbol in a later file, and S + A - P needs that symbol's final address. main.o refers to area, defined in a later input. Its address exists only once layout has placed area.o, so the linker lays everything out, builds the symbol table, then patches.

**Quiz:** Our output has no section headers. Which tool would fail to show its code?
A. objdump -d, which disassembles by section
B. readelf -l, which reads program headers
C. The Linux kernel's execve
D. None: section headers are only needed for shared libraries

*Answer:* A. objdump -d, which disassembles by section. objdump -d walks sections, so it has nothing to disassemble without them. readelf -l and the kernel use program headers. That is also why stripped or damaged section headers do not stop a binary from running.

## Lesson 8: Position-independent code: RIP-relative addressing and the GOT

So far the linker fixed every address. That works for one executable at 0x400000, but a shared library may be mapped at a **different address in each process** that uses it, and with address space layout randomization (ASLR) at a different address on every run (**Exploit mitigations**, lesson 5). If ld.so had to patch addresses inside the library's code at start-up, each process would need its own written copy of those code pages, and the point of sharing one copy of libc among hundreds of processes would be lost.

The fix is **position-independent code** (PIC): machine code that works unchanged at any address. It uses two tricks:

1. For anything inside the same module, use a **PC-relative** distance. The distance between two parts of one library never changes, wherever the library lands.
2. For anything that might be in another module, go through a table of addresses, the **global offset table** (GOT). The GOT lives in a writable data page, so ld.so patches only the table, never the code.

```
$ gcc -O1 -c area.c -o area.o          # position-dependent (lesson 1)
   0:  83 05 00 00 00 00 01    addl   $0x1,0x0(%rip)
                2: R_X86_64_PC32         area_calls-0x5
$ gcc -O1 -fPIC -c area.c -o area.pic.o
   0:  48 8b 05 00 00 00 00    mov    0x0(%rip),%rax
                3: R_X86_64_REX_GOTPCRELX area_calls-0x4
   7:  83 00 01                addl   $0x1,(%rax)
```
*Same C code. The PIC version first loads area_calls's address from a GOT slot (PC-relative), then increments through that pointer.*

The new relocation is a GOT-relative one. The psABI defines `R_X86_64_GOTPCREL` as **G + GOT + A - P**, where G + GOT is the address of the symbol's GOT slot: the instruction gets the PC-relative distance to the slot, not to the variable. The `REX_GOTPCRELX` variant computes the same value but tells the linker the exact instruction around it, so if at link time the symbol turns out to be in the same module, the linker may rewrite `mov slot(%rip),%rax` into `lea area_calls(%rip),%rax` and skip the GOT (psABI appendix B, 'Optimize GOTPCRELX Relocations').

Why go through the GOT for `area_calls` at all, when it is defined in this very file? Because in a shared library, a default-visibility global may be **interposed**: at run time the definition actually used can come from another module, such as the executable (lessons 10 and 12). The compiler must allow for that, so it uses the table.

**Animation: One copy of library code, a private GOT per process**
1. Process A maps libarea.so at one base. Its code page holds mov slot(%rip): a fixed distance from the instruction to the GOT slot.
2. ld.so writes area_calls's real address for process A into A's GOT slot at start-up. Only this data page is modified.
3. Process B maps the same library at a different base. The code bytes are identical, so both processes share the same physical page.
4. B's GOT slot holds B's address. Same instruction, same distance to its own GOT, different answer: that is position independence.

**Executables can be position-independent too.** A PIE (position-independent executable) is built with `-fPIE` at compile time and `-pie` at link time; readelf then reports type DYN, addresses start near 0, and the kernel picks the base. `-fPIE` differs from `-fPIC` in one assumption: symbols defined in the executable cannot be interposed, so the compiler may address them directly. Compare `main.o`: built position-dependent, it loads the format string's address with `mov $0x0,%edi` and an absolute `R_X86_64_32`; built with `-fPIE`, it uses `lea 0x0(%rip),%rdi` with a PC-relative relocation.

An absolute 32-bit address cannot work in a file loaded at an unknown base, so GNU ld refuses to put such an object into a PIE. If your compiler produces PIEs by default, this is the error you get when an old non-PIC object or static library ends up on the link line.

**Predict:** You link the position-dependent `main.o` from lesson 1 into a PIE: `gcc -pie main.o area.pic.o -o bad`. Predict GNU ld's complaint.

*Answer:* `relocation R_X86_64_32 against '.rodata.str1.1' can not be used when making a PIE object; recompile with -fPIE`. The `mov $0x403980,%edi` style instruction has room for a 32-bit absolute address only, and in a PIE the address is not known until load time (and may not fit in 32 bits). The fix is exactly what it says: compile with `-fPIE` (or `-fPIC`).

> **warn:** GCC's manual explains `-fpic` versus `-fPIC`: `-fpic` may produce smaller code but can hit a machine-specific limit on GOT size (it names 8k on SPARC and 28k on AArch64), and the linker then tells you to recompile with `-fPIC`. When in doubt, use `-fPIC` for shared libraries and `-fPIE` for executables.

> **key:** Position-independent code reaches its own module PC-relatively and other modules through the GOT, a table of addresses in a writable data page. ld.so patches the GOT, so code pages stay read-only and shared.

**Quiz:** Why does PIC load addresses from the GOT instead of having ld.so patch them directly into the instructions?
A. Instructions cannot hold 64-bit addresses
B. The GOT is faster to read than an immediate operand
C. The kernel forbids ld.so from writing to any memory
D. Patching code would make each process's code pages private and writable, losing sharing and W^X

*Answer:* D. Patching code would make each process's code pages private and writable, losing sharing and W^X. Writing into code pages forces copy-on-write private copies in every process and needs them writable during start-up. Keeping all per-process addresses in the GOT leaves code shared and read-only. W^X (write xor execute) means no page is both writable and executable.

**Quiz:** In a shared library built with `-fPIC`, why is a global variable defined in the same file still accessed through the GOT?
A. Because -fPIC disables RIP-relative addressing
B. Because the variable might be interposed: at run time the definition used may live in another module
C. Because the GOT is the only writable memory in a library
D. It is not; only extern variables use the GOT

*Answer:* B. Because the variable might be interposed: at run time the definition used may live in another module. Default-visibility symbols in shared libraries can be preempted by an earlier definition in the lookup scope. Lesson 10 shows the executable's copy of area_calls winning; hidden visibility (lesson 12) removes the indirection.

## Lesson 9: Shared libraries: the dynamic section, sonames and .dynsym

Now build the shared library and a PIE that uses it. Linking against a `.so` copies **no code**: the linker checks that every symbol is defined somewhere, then writes into the executable the *names* of the libraries and symbols it needs, plus tables telling ld.so what to patch.

```
$ gcc -O1 -fPIC -c area.c -o area.pic.o
$ gcc -shared -Wl,-soname,libarea.so.1 area.pic.o -o libarea.so.1.0.0
$ ln -s libarea.so.1.0.0 libarea.so.1      # the soname
$ ln -s libarea.so.1 libarea.so            # the name -larea finds
$ gcc -O1 -fPIE -c main.c -o main.pie.o
$ gcc -pie main.pie.o -L. -larea -o app
$ readelf -d app      (trimmed)
 0x0000000000000001 (NEEDED)     Shared library: [libarea.so.1]
 0x0000000000000001 (NEEDED)     Shared library: [libc.so]
 0x0000000000000019 (INIT_ARRAY) 0x1de0
 0x000000006ffffef5 (GNU_HASH)   0x308
 0x0000000000000005 (STRTAB)     0x460
 0x0000000000000006 (SYMTAB)     0x340
 0x0000000000000003 (PLTGOT)     0x1fe8
 0x0000000000000017 (JMPREL)     0x5f8
 0x0000000000000007 (RELA)       0x520
 0x000000006ffffffb (FLAGS_1)    Flags: PIE
 0x000000006ffffff9 (RELACOUNT)  3
```
*Built for musl (libc.so); against glibc the second entry would read libc.so.6. Values are offsets from the load base.*

**Three names for one library.** The *real name* `libarea.so.1.0.0` is the file. The **soname** `libarea.so.1` is stored inside it (`DT_SONAME`), and the gABI says the dependency list of a program holds copies of its libraries' sonames. The *linker name* `libarea.so` exists only so that `-larea` finds something at build time. Even though we linked against `libarea.so`, the executable records `libarea.so.1`.

The convention: a compatible bug-fix release ships a new real name with the **same** soname, so every installed program picks it up at its next start. An incompatible change gets a **new** soname (`libarea.so.2`), so old programs keep loading the old file side by side with new ones.

**The dynamic section** is the loader's table of contents. It is an array of (tag, value) pairs, found through the `PT_DYNAMIC` program header, and every value above is something ld.so needs: which libraries to load (`NEEDED`), where the dynamic symbol table and its strings are (`SYMTAB`, `STRTAB`), a hash table to search it fast (`GNU_HASH`, lesson 13), the dynamic relocations (`RELA` for data, `JMPREL` for PLT slots), the GOT used by the PLT (`PLTGOT`), and the initializers to run (`INIT_ARRAY`).

**.dynsym** is a second, smaller symbol table holding only what matters at run time: the symbols this module imports and the ones it exports. Unlike `.symtab`, it sits in a loaded segment and cannot be stripped, which is why imports stay visible in stripped binaries (**Binary reverse engineering**, lesson 3).

**Animation: How ld.so navigates a dynamically linked executable**
1. ld.so finds the program headers (the kernel passes their address), and among them PT_DYNAMIC, which points at the .dynamic array.
2. DT_NEEDED entries name the libraries to load: libarea.so.1 and libc.so. Each is a string offset into .dynstr.
3. DT_SYMTAB, DT_STRTAB and DT_GNU_HASH locate the dynamic symbol table, its names and the hash table used to search it.
4. DT_RELA and DT_JMPREL locate the relocations ld.so must apply; DT_PLTGOT locates the GOT they write into. The next two lessons walk through applying them.

```
$ readelf --dyn-syms -W app      (trimmed)
 Num: Value  Size Type    Bind   Vis      Ndx Name
   1: 0000      0 FUNC    GLOBAL DEFAULT  UND printf
   5: 0000      0 FUNC    GLOBAL DEFAULT  UND __libc_start_main
   6: 0000      0 FUNC    GLOBAL DEFAULT  UND area
  10: 2020      4 OBJECT  GLOBAL DEFAULT   23 area_calls
$ readelf --dyn-syms -W libarea.so.1.0.0      (trimmed)
   6: 0625     16 FUNC    GLOBAL DEFAULT    9 area
   8: 2070      4 OBJECT  GLOBAL DEFAULT   20 area_calls
```
*Odd detail: app now *defines* area_calls (in its .bss at 0x2020) even though area.c defines it. That is a copy relocation, explained in the next lesson.*

Finding the library file at start-up (the order of `DT_RPATH`, `LD_LIBRARY_PATH`, `DT_RUNPATH`, `/etc/ld.so.cache` and the default directories, and why installed programs fail with 'cannot open shared object file') is covered in **Building large projects from source (CMake, CUDA builds)**, lesson 7. Here we assume the file is found.

> **key:** A dynamically linked program stores names, not code: DT_NEEDED sonames for libraries and .dynsym entries for symbols. The .dynamic array is the index ld.so uses to find every run-time table.

**Predict:** You link with `-larea`, and the directory holds libarea.so (a symlink), libarea.so.1 (a symlink) and libarea.so.1.0.0 (the file, with soname libarea.so.1). Which name does `readelf -d app` show in NEEDED?

*Answer:* **libarea.so.1**, the soname stored inside the library. The linker opened `libarea.so` because that is what `-larea` searches for, but it copies `DT_SONAME` into the executable's dependency list. Linked against a copy built without `-soname`, the same command records the file name it found, `libnosoname.so` in our test.

**Quiz:** libarea ships a bug fix as libarea.so.1.0.1 with the same soname, and the libarea.so.1 symlink is updated. What happens to `app`, linked months ago?
A. It uses the fix at its next start, because it looks the library up by soname
B. It must be relinked to use the fix
C. It keeps using 1.0.0 because the full version was recorded
D. It fails to start: version mismatch

*Answer:* A. It uses the fix at its next start, because it looks the library up by soname. app's DT_NEEDED says libarea.so.1, so ld.so opens whatever file that name resolves to. Keeping the soname is the promise that the ABI did not change.

**Quiz:** Why can `strip` remove `.symtab` from `app` but not `.dynsym`?
A. .dynsym is encrypted
B. .symtab is larger
C. ld.so needs .dynsym at run time to resolve imports and exports; .symtab is only for linkers, debuggers and tools
D. Because .dynsym is in the section header table

*Answer:* C. ld.so needs .dynsym at run time to resolve imports and exports; .symtab is only for linkers, debuggers and tools. .dynsym lives in a loaded segment and is referenced from .dynamic; the loader cannot work without it. .symtab is never mapped at run time.

## Lesson 10: What ld.so does before main: mapping, relocating, initializing

Start `./app`. **System calls and mmap** (lesson 5) followed `execve` inside the kernel: it maps the program's PT_LOAD segments, sees `PT_INTERP` (here `/lib/ld-musl-x86_64.so.1`; on glibc systems `/lib64/ld-linux-x86-64.so.2`), maps that interpreter too and starts it, not your program. This lesson follows the interpreter, ld.so, from its first instruction to the jump into your code.

The kernel leaves ld.so a message on the new stack: below `argv` and the environment sits the **auxiliary vector**, a list of key/value pairs. The ones ld.so needs, as [getauxval(3)](https://man7.org/linux/man-pages/man3/getauxval.3.html) documents them: `AT_PHDR` (address of the program's program headers), `AT_ENTRY` (the program's entry address), `AT_BASE` (where the interpreter itself was loaded), and `AT_SECURE` (nonzero for set-user-ID, set-group-ID and file-capability programs, which switches on secure-execution mode).

**Animation: From execve to main (glibc-style ld.so, simplified)**
1. The kernel maps app and the interpreter named by PT_INTERP, builds the stack with argv, envp and the auxiliary vector, and jumps to ld.so's entry point.
2. ld.so is itself a shared object loaded at an unknown base, so its first job is to apply its own relocations. glibc's comment: relocate ourselves so we can do normal function calls and data access.
3. Using AT_PHDR it finds app's PT_DYNAMIC and reads the NEEDED list, then maps each library with mmap, breadth-first: app's needs, then their needs, each object once.
4. Relocation: glibc walks the load list from the end, so libraries are processed before the objects that depend on them and the executable comes last. RELATIVE, GLOB_DAT, COPY and (without lazy binding) JUMP_SLOT entries are applied.
5. ld.so then makes the GNU_RELRO range read-only. Then initializers run (DT_INIT, DT_INIT_ARRAY): every library's before the executable gets control, and an object's dependencies before the object.
6. Finally ld.so jumps to AT_ENTRY, the program's _start. The C runtime calls __libc_start_main, which calls main. Everything above happened before your first line of C.

```
$ readelf -r -W app      (trimmed)
Relocation section '.rela.dyn' contains 9 entries:
  Offset   Type                 Sym. Value  Sym. Name + Addend
  1de0     R_X86_64_RELATIVE                7c0
  1de8     R_X86_64_RELATIVE                760
  2018     R_X86_64_RELATIVE                2018
  1fc0     R_X86_64_GLOB_DAT    0000        __cxa_finalize + 0
  ...      (4 more GLOB_DAT for optional runtime hooks)
  2020     R_X86_64_COPY        2020        area_calls + 0
Relocation section '.rela.plt' contains 3 entries:
  2000     R_X86_64_JUMP_SLOT   0000        printf + 0
  2008     R_X86_64_JUMP_SLOT   0000        __libc_start_main + 0
  2010     R_X86_64_JUMP_SLOT   0000        area + 0
```
*Dynamic relocations of the PIE app from lesson 9. The offsets are addresses relative to the load base.*

The psABI formulas again, now applied by ld.so with **B** for the module's load base:

- `RELATIVE`: **B + A**. A pointer to the module's own data, such as the `INIT_ARRAY` entry at 0x1de0 that points at a function at 0x7c0. No symbol lookup at all: just add the base. PIEs and libraries have many of these (lesson 13 packs them).
- `GLOB_DAT`: **S**. Fill a GOT slot with a symbol's run-time address, found by searching the loaded objects.
- `JUMP_SLOT`: **S**. The same for the GOT slots used by PLT stubs (next lesson).
- `COPY`: copy the symbol's initial contents from the library into the executable's own storage.
- `IRELATIVE`: call the resolver function at **B + A** and store what it returns. It serves GNU indirect functions (`STT_GNU_IFUNC`), which let a library choose an implementation at load time, for example a `memcpy` tuned for the running CPU.

**Why a copy relocation?** `main.pie.o` was compiled with `-fPIE`, which assumes variables are in the executable and reads `area_calls` with one PC-relative load, no GOT. Since the variable really lives in libarea.so, the linker reserved 4 bytes in app's `.bss` (0x2020) and asked ld.so to copy the initial value there. libarea.so's own code reaches `area_calls` through its GOT (`GLOB_DAT area_calls` in the library), and the lookup finds the executable's definition first, so app and the library share one variable: app's copy.

**Animation: app's data slots before and after ld.so relocates (B = load base)**
1. On disk: RELATIVE targets hold the link-time value (the addend), GOT slots for imports hold 0, and app's area_calls is an empty .bss slot.
2. RELATIVE entries get B added: the init_array entry becomes B + 0x7c0, a real address in this process. No symbol is looked up.
3. GLOB_DAT: ld.so searches for __cxa_finalize and writes its address (in libc) into the GOT slot at 0x1fc0.
4. COPY: ld.so copies area_calls's initial value (0) from libarea.so into app's slot at 0x2020. libarea's GOT entry for area_calls now points here too.

**Predict:** You delete libarea.so.1 and run `./app`. Which of these run: app's constructors, libc's initializers, main?

*Answer:* **None of them.** Loading fails before any initializer: glibc's ld.so prints `./app: error while loading shared libraries: libarea.so.1: cannot open shared object file: No such file or directory` and exits (glibc's wording; our musl-built app gets musl's loader, which reports the same failure in its own words). Mapping all of NEEDED comes first, relocation second, initializers third, so a missing library stops everything at the first step.

> **key:** Before main, ld.so relocates itself, maps every library in NEEDED (breadth-first), applies RELATIVE, GLOB_DAT, COPY and possibly JUMP_SLOT relocations, protects RELRO, runs initializers dependencies-first, and jumps to the program's entry point.

**Quiz:** Why can ld.so apply a RELATIVE relocation without consulting any symbol table?
A. It is applied lazily
B. Its value is B + A: the module's own load base plus a constant already stored in the entry
C. RELATIVE relocations only apply to strings
D. The kernel already applied them

*Answer:* B. Its value is B + A: the module's own load base plus a constant already stored in the entry. RELATIVE describes a pointer to something inside the same module. Only the base B is unknown until load time, so the value is B plus the addend; no name needs resolving.

**Quiz:** Library libx.so depends on liby.so, and app depends on libx.so. In which order do initializers run?
A. app, libx, liby
B. libx, liby, app
C. Unspecified, including app possibly first
D. liby, libx, app

*Answer:* D. liby, libx, app. The gABI requires an object's dependencies to be initialized before the object, and all shared objects before the executable gains control: liby, then libx, then app.

## Lesson 11: Lazy binding: following a call through the PLT and GOT

`main` calls `area`, which lives in libarea.so. The call instruction in app's code is PC-relative with a fixed distance, but area's address is only known at run time. The linker bridges the gap with a **procedure linkage table** (PLT): a stub per imported function, inside app's own code, which the call can reach with a fixed distance. The stub jumps through a GOT slot that ld.so fills.

When should ld.so fill those slots? A large program imports thousands of functions and calls few of them in a typical run. **Lazy binding** fills each slot on the function's first call. The GNU ld manual says lazy binding is the default it marks in outputs, and glibc's ld.so implements it. musl's documentation says musl does not support lazy binding at all, for robustness and simplicity, and resolves everything at load time. Our app was built with the musl toolchain, but GNU ld emits the same lazy-binding PLT either way; what follows is what glibc's ld.so does with it.

```
$ objdump -d -j .plt app
0000000000000650 <printf@plt-0x10>:
 650:  ff 35 9a 19 00 00   push   0x199a(%rip)   # 1ff0 <_GLOBAL_OFFSET_TABLE_+0x8>
 656:  ff 25 9c 19 00 00   jmp    *0x199c(%rip)  # 1ff8 <_GLOBAL_OFFSET_TABLE_+0x10>
0000000000000660 <printf@plt>:
 660:  ff 25 9a 19 00 00   jmp    *0x199a(%rip)  # 2000 <printf>
 666:  68 00 00 00 00      push   $0x0
 66b:  e9 e0 ff ff ff      jmp    650
0000000000000680 <area@plt>:
 680:  ff 25 8a 19 00 00   jmp    *0x198a(%rip)  # 2010 <area>
 686:  68 02 00 00 00      push   $0x2
 68b:  e9 c0 ff ff ff      jmp    650
$ objdump -s -j .got.plt app
 1fe8 f01d0000 00000000 00000000 00000000
 1ff8 00000000 00000000 66060000 00000000
 2008 76060000 00000000 86060000 00000000
```
*The PLT and the GOT it uses, as GNU ld wrote them into app (the __libc_start_main stub is trimmed). main's call is e8 78 fe ff ff, a distance of -0x188 from 0x808: area@plt at 0x680.*

Decode the `.got.plt` bytes as 8-byte little-endian words: slot 0 at 0x1fe8 holds 0x1df0, the address of `.dynamic` (the psABI reserves GOT entry 0 for `_DYNAMIC`). Slots 1 and 2 are zero on disk; ld.so fills them. Then come the three function slots, holding **0x666, 0x676 and 0x686**: each points back into its own stub, at the `push` right after the `jmp`. In lazy mode, glibc's `elf_machine_lazy_rel` adds the load base to each of these slots, so the first jump through one falls through to the next instruction of its stub.

glibc's x86-64 code (`elf_machine_runtime_setup`) writes the object's `link_map` (its bookkeeping record) into GOT slot 1 and the address of a `_dl_runtime_resolve` variant into slot 2.

**Animation: The first and second call to area**
1. main calls area@plt, a stub at a fixed distance inside app's own .plt section.
2. The stub jumps through area's GOT slot. Not yet resolved, the slot points at the very next instruction, so the jump falls through.
3. It pushes 2: area's index in .rela.plt (the JMPREL table). That R_X86_64_JUMP_SLOT entry names the symbol and the slot to fill.
4. It jumps to PLT0, the shared stub. PLT0 pushes GOT[1], the link_map identifying app, so the resolver knows which object's tables to read.
5. PLT0 jumps through GOT[2] into ld.so's _dl_runtime_resolve. It saves registers and calls _dl_fixup, which looks area up in app's scope and finds it in libarea.so.
6. _dl_fixup writes area's address into slot 0x2010, then the resolver jumps to area. The first call costs a symbol lookup; area runs as if called directly.
7. Second call: the stub's jmp now goes straight to area. One indirect jump per call, no ld.so involvement ever again for this function.

The psABI spells out these steps: the first jump goes through the GOT entry, which initially holds the address of the following push; the push supplies a relocation index into the `DT_JMPREL` table; PLT0 pushes GOT+8 and jumps to GOT+16, which transfers control to the dynamic linker; the dynamic linker stores the real address in the GOT entry and transfers control to the function; subsequent calls go directly to it.

**Turning it off.** Linking with `-z now` sets `BIND_NOW`; the environment variable `LD_BIND_NOW` does the same at run time. ld.so then fills every JUMP_SLOT before main, and with `-z relro` the whole GOT can become read-only: the full RELRO of **Exploit mitigations**, lesson 7, which explains why a writable GOT is an attack target. GCC's `-fno-plt` goes further and makes each call site do `call *area@GOTPCREL(%rip)`; its manual notes that lazy binding requires the PLT, so with `-fno-plt` all external symbols are resolved at load time. The `hello` program we build with Zig's toolchain for glibc in lesson 14 came out with `BIND_NOW` set without our asking.

**Predict:** Before the first call, what address sits in area's GOT slot at run time, if app was loaded at base B?

*Answer:* **B + 0x686**: the address of the `push $0x2` inside area's own PLT stub. So the stub's `jmp *slot` lands on the next instruction of the same stub, which starts the resolution path. After the first call the slot holds area's address in libarea.so.

> **warn:** Lazy binding moves errors to the first call. If a function is missing from the loaded libraries, glibc's ld.so reports `symbol lookup error: ... undefined symbol: name` only when that call happens, possibly hours into a run. Testing with `LD_BIND_NOW=1` surfaces such errors at start-up.

> **tip:** Reproducing this on your own machine? Two common defaults change the picture. Builds with `-fcf-protection` (x86 CET) can get the psABI's IBT-enabled PLT: each stub starts with `endbr64`, and the `jmp *slot` stubs that calls target move to a second section, `.plt.sec`. Hardened builds also often link with `-z now`, so every slot is filled before main. `-fcf-protection=none -Wl,-z,lazy` gives the classic layout shown here.

> **key:** A PLT stub jumps through a GOT slot. With lazy binding the slot first points back into the stub, which pushes a relocation index and enters ld.so; ld.so resolves the symbol, patches the slot and jumps to the function. Later calls are one indirect jump.

**Quiz:** Why is lazy binding incompatible with a fully read-only GOT (full RELRO)?
A. Lazy binding needs the PLT to be writable
B. Read-only memory cannot be read by indirect jumps
C. ld.so must write each function's address into its GOT slot on the first call, which can happen at any time while the program runs
D. Full RELRO disables the PLT

*Answer:* C. ld.so must write each function's address into its GOT slot on the first call, which can happen at any time while the program runs. With lazy binding, slots are filled during the whole run, so the GOT must stay writable. BIND_NOW fills them all before main, after which the range can be made read-only.

**Quiz:** Our app was in fact built for musl, so musl's loader runs it. When is area's GOT slot filled?
A. At load time, before main: musl does not support lazy binding
B. On the first call, like glibc
C. Never: musl calls functions through the PLT directly
D. When the program exits

*Answer:* A. At load time, before main: musl does not support lazy binding. musl's documentation states it does not support lazy binding; its dynamic linker resolves all symbol references when the program is loaded. The PLT stubs GNU ld generated still work: the slot already holds area's address.

## Lesson 12: Symbol lookup order, interposition and LD_PRELOAD

Tiny example: two loaded libraries both define `malloc`, libc and a debugging allocator. A GLOB_DAT or JUMP_SLOT relocation for `malloc` must pick one. Which?

ld.so searches the objects of a **lookup scope** in order and takes the **first definition it finds**. The gABI describes the order as a breadth-first search: first the executable itself, then the libraries in its `DT_NEEDED` entries in order, then *their* dependencies, and so on, each object once. glibc's `dl-deps.c` adds the preloaded libraries 'after MAP but before any of its dependencies', that is, right after the executable. Ulrich Drepper's *How To Write Shared Libraries* calls the effect **interposition**: if B precedes A in the scope, a reference in A is satisfied by the definition in B, even when A defines the symbol itself.

**Animation: Building the global lookup scope, then resolving two symbols**
1. app's NEEDED list says libnet.so then libc.so.6; libnet.so in turn needs libssl.so. LD_PRELOAD names libtrace.so.
2. The scope starts with the executable, then the preloaded library, then app's direct dependencies in NEEDED order.
3. Then the second level, breadth-first: libssl.so comes last. Objects already in the list are never added twice.
4. Lookup of malloc, for any object's relocation: app has no definition, libtrace.so does, so every malloc reference, even libc's own, binds to libtrace.
5. Lookup of SSL_new: objects 1 to 4 lack it (GNU hash filters reject most of them cheaply, lesson 13) and libssl.so supplies it.

**LD_PRELOAD** uses exactly this. [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html) describes it as a list of shared objects to be loaded before all others, used to selectively override functions in other shared objects. In secure-execution mode (set-user-ID, set-group-ID or file-capability programs, where `AT_SECURE` is set) preload names containing slashes are ignored. Building a working malloc interposer, including `dlsym(RTLD_NEXT, "malloc")` to reach the real one, is covered in **Allocation tracing and replay**, lesson 2.

The copy relocation of lesson 10 was interposition too: app comes first in the scope and defines `area_calls`, so libarea.so's own references to `area_calls` bind to app's copy. This is also why a shared library compiled with `-fPIC` calls even its **own** exported functions through the PLT.

For static links, GNU ld offers link-time interposition instead: with `--wrap=malloc`, undefined references to `malloc` resolve to `__wrap_malloc`, and references to `__real_malloc` resolve to the original.

```
/* vis.c */
int helper(int x) { return x * 3; }
int api(int x)    { return helper(x) + 1; }

$ gcc -O2 -fPIC -c vis.c && objdump -dr vis.o      (api, trimmed)
  14:  e8 00 00 00 00   call  19 <api+0x9>
            15: R_X86_64_PLT32  helper-0x4
  1d:  83 c0 01         add   $0x1,%eax
$ gcc -O2 -fPIC -shared vis.c -o libvis.so && readelf -r libvis.so | grep helper
  ...  R_X86_64_JUMP_SLOT  0000000000000630 helper + 0

$ gcc -O2 -fPIC -fvisibility=hidden -c vis.c       # or -fno-semantic-interposition
  10:  8d 44 7f 01      lea   0x1(%rdi,%rdi,2),%eax     # helper inlined
  14:  c3               ret
$ gcc -O2 -fPIC -shared -Wl,-Bsymbolic vis.c -o libvis_bs.so
$ readelf -r libvis_bs.so | grep helper             # no output: bound at link time
```
*Real output. At -O2 GCC would normally inline helper; with -fPIC and default visibility it may not, because a preloaded library could replace helper. Clang assumes no interposition here and inlines it anyway.*

Three ways out, each with a cost:

- **Hidden visibility.** The gABI's `STV_HIDDEN` makes a symbol invisible outside its module, so it can be neither imported nor interposed. GCC's manual strongly recommends `-fvisibility=hidden` for any shared object you distribute, marking the real API with `__attribute__((visibility("default")))`; it says this can very substantially improve linking and load times. The export list can also be set with a version script (`local: *;`, lesson 14).
- **-fno-semantic-interposition.** The symbol stays exported, but GCC assumes any interposing definition has the same semantics, so it may inline and optimize calls inside the library.
- **-Bsymbolic.** The GNU ld manual: bind references to global symbols to the definition within the shared library. Symbols stay exported, but an LD_PRELOAD can no longer override calls the library makes to itself.

**Predict:** A program calls `time()` from libc. You run it with `LD_PRELOAD=./libfaketime.so`, which defines `time`. Then you make the same program set-user-ID root and run it the same way. What happens in each case?

*Answer:* First run: libfaketime.so sits right after the executable in the scope, so the program's `time` reference binds to the fake one. Second run: the kernel sets `AT_SECURE`, ld.so enters secure-execution mode and ignores preload entries containing a slash, so `./libfaketime.so` is skipped and the real libc `time` is used. Otherwise any user could inject code into privileged programs.

> **warn:** Interposition is global and silent. If two unrelated libraries both export a function named `init` or `log_error`, every reference in the process binds to whichever comes first in the scope, including references inside the other library. Hidden visibility for everything that is not API prevents these clashes.

> **key:** ld.so binds each symbol to the first definition in the lookup scope: the executable, then LD_PRELOAD objects, then NEEDED libraries breadth-first. That makes interposition possible, and it is why exported functions in PIC code are called through the PLT unless hidden, -fno-semantic-interposition or -Bsymbolic say otherwise.

**Quiz:** libA.so and libB.so both export `log_msg`. app's NEEDED order is libA.so, libB.so. Code inside libB.so calls `log_msg`. Which definition runs?
A. libB's, because a library always prefers its own definitions
B. Whichever was compiled later
C. The link fails with a duplicate symbol
D. libA's, because libA.so comes earlier in the lookup scope and the first definition wins

*Answer:* D. libA's, because libA.so comes earlier in the lookup scope and the first definition wins. Unless libB was built with hidden visibility, -Bsymbolic or similar, its call goes through the PLT and the lookup returns the first definition in scope: libA's. That is interposition, intended or not.

**Quiz:** You want calls between functions inside your shared library to be direct (and inlinable), while keeping `api` exported. Which change does that and still lets LD_PRELOAD override `api` for outside callers?
A. Link with -Bsymbolic
B. Mark the internal helpers hidden (or build with -fvisibility=hidden and export only api)
C. Link with -z now
D. Build with -fno-plt

*Answer:* B. Mark the internal helpers hidden (or build with -fvisibility=hidden and export only api). Hidden helpers cannot be interposed, so the compiler calls or inlines them directly, and api stays a normal exported, interposable symbol. -Bsymbolic acts only at link time, so the compiler still cannot inline, and it also binds the library's own calls to api internally; -z now and -fno-plt change when or how binding happens, not where.

## Lesson 13: Making start-up fast: GNU hash tables and packed relocations

Every GLOB_DAT and JUMP_SLOT relocation is a symbol lookup, and a lookup may visit every object in the scope. Drepper's *How To Write Shared Libraries* measured what that costs. OpenOffice.org 1.0 had 144 shared objects and performed about 20,000 relocations at start-up; with the original ELF hash table Drepper estimated about 1.7 million string comparisons for symbol resolution, and noted that relocation processing takes around 50 to 70% of the dynamic linker's start-up time when files are already in the page cache.

Two changes attack the two terms of that cost: make each failed lookup in an object nearly free (the **GNU hash table**), and make the many lookup-free relocations smaller (**packed relative relocations**).

**The GNU hash table** (`.gnu.hash`, tag `DT_GNU_HASH`) replaced the original `.hash` in practice. Drepper's paper lists the lookup steps:

1. Hash the name. glibc's function (`dl-new-hash.h`) starts at h = 5381 and does h = h x 33 + c for each byte c, modulo 2 to the 32. For the name `a`: 5381 x 33 + 97 = 177,670.
2. Check a **2-bit Bloom filter** (a bit array where each stored name sets bits; one 0 bit proves absence): an array of 64-bit words. Pick a word using the hash, then test two bits, h mod 64 and (h shifted right by `shift`) mod 64. If either bit is 0, this object certainly lacks the name; go to the next object.
3. Otherwise take bucket h mod nbuckets, which gives the first symbol index of that bucket's chain.
4. Walk the chain array, which stores each symbol's hash with bit 0 reused as an end marker. Compare hashes first and strings only on a hash match.

Drepper reports that the Bloom filter alone usually filters out 80% or more of lookups, and the result is start-up speed-ups of 50% or more.

```
def gnu_hash(name):                      # glibc: h = h*33 + c
    h = 5381
    for c in name.encode():
        h = (h * 33 + c) & 0xffffffff
    return h
...
word = bloom[(h // 64) % bloom_size]
b1, b2 = h % 64, (h >> shift) % 64
hit = (word >> b1) & (word >> b2) & 1

$ python3 gnuhash.py libarea.so.1.0.0 area area_calls printf missing_fn
nbuckets=3 symoffset=6 bloom_size=1 shift=6
bloom words: ['0x0140042040009400']
area         hash=0x7c94329e bits 30,10 bloom=maybe bucket=0 -> dynsym[6]
area_calls   hash=0xe2b3c94c bits 12,37 bloom=maybe bucket=1 -> dynsym[8]
printf       hash=0x156b2bb8 bits 56,46 bloom=NO
missing_fn   hash=0x68223db2 bits 50,54 bloom=NO
```
*Our 48-line reader parses libarea.so's real .gnu.hash and follows the steps above. printf and missing_fn are rejected by the filter without touching the symbol table.*

**Animation: libarea.so's Bloom filter word, 64 bits in rows of 16**
1. GNU ld built one 64-bit filter word for libarea's 4 exported symbols (area, area_calls, _init, _fini). Each sets 2 bits, so 8 bits are 1.
2. Lookup area: hash 0x7c94329e gives bits 30 and 10. Both are 1, so the answer is maybe: go on to bucket 0, compare the chain hash, then the string. Found at dynsym[6].
3. Lookup printf: hash 0x156b2bb8 gives bits 56 and 46. Bit 56 happens to be set (by _init), but bit 46 is 0, so libarea certainly does not define printf. One memory read, no string compared.

**Packed relative relocations.** RELATIVE relocations need no lookup, but a PIE or library full of pointers has thousands of them, each a 24-byte `Elf64_Rela`. A test PIE with a table of 1,000 pointers had **1,003** RELATIVE entries: 24,072 bytes. glibc 2.36 added support for **DT_RELR**, produced by GNU ld with `-z pack-relative-relocs`. glibc's loop in `elf/dynamic-link.h` shows the format: a list of 8-byte words. An even word is an address: relocate it. An odd word is a bitmap: each of its upper 63 bits says whether to relocate one of the next 63 words. The place itself already holds the link-time value; ld.so adds the load base.

```
$ gcc -O1 -fPIE -pie tab.c -o tab_rela
$ gcc -O1 -fPIE -pie -Wl,-z,pack-relative-relocs tab.c -o tab_relr
$ readelf -S tab_rela | grep rela.dyn
  [ 7] .rela.dyn  RELA  ...  005e80 18   A     # 24,192 bytes
$ readelf -r tab_relr | grep relr
Relocation section '.relr.dyn' at offset 0x570 contains 19 entries which relocate 1003 locations:
0000:  0000000000001dc0 0000000000001dc0  __frame_dummy_init_array_entry
0001:  0000000000000003 0000000000001dc8  __do_global_dtors_aux_fini_array_entry
0002:  fffffffffffe2001 0000000000002020  __dso_handle
                        0000000000002040  table
                        0000000000002048  table + 0x8
$ ls -l tab_rela tab_relr
  40168 tab_rela
  15664 tab_relr
```
*tab.c declares int *table[1000] = { &vals[0], ..., &vals[999] }. Decoding: word 0 (even) relocates 0x1dc0; word 1 (odd, bit pattern 1) relocates the next word 0x1dc8; word 2 is a bitmap covering 63 words from 0x1fc0, of which 48 are set (__dso_handle and the first 47 table entries).*

**Animation: Relocation data for 1,003 relative relocations**
1. Classic RELA: 1,003 RELATIVE entries plus 5 GLOB_DAT, 24 bytes each: 24,192 bytes of .rela.dyn.
2. With DT_RELR: the 1,003 relative relocations fit in 19 words (152 bytes); the 5 GLOB_DAT stay in .rela.dyn (120 bytes). 272 bytes in total, about 89 times smaller.
3. Whole file: 40,168 bytes shrinks to 15,664. Fewer bytes also means fewer pages to read and fewer cache misses while ld.so relocates.

**Predict:** Our filter word is 0x0140042040009400 with shift 6. A name hashes to 0x00000a4c. Will the Bloom filter let it through?

*Answer:* Bit 1 is 0x0a4c mod 64 = 0x0c = **12**; bit 2 is (0x0a4c shifted right by 6) mod 64 = 0x29 = **41**. Bit 12 is set (0x1000 is in the word) but bit 41 is not, so the answer is **no**: the name is not in libarea, decided with one word and no string compare. Two set bits would only have meant maybe.

> **tip:** Practical start-up wins, in Drepper's spirit: export fewer symbols (hidden visibility), load fewer libraries, keep the GNU hash table (both toolchains used in this course emitted `.gnu.hash` without being asked), and on glibc 2.36 or later link PIEs and libraries with `-z pack-relative-relocs`. The GNU ld manual notes that linking against glibc this way adds a `GLIBC_ABI_DT_RELR` version dependency, so the binary refuses to start on older glibc instead of misbehaving.

> **key:** GNU hash makes a miss cost one Bloom-filter word, and chains compare hashes before strings. DT_RELR stores relative relocations as addresses plus bitmaps, shrinking them by more than an order of magnitude when pointers sit next to each other.

**Quiz:** Why can RELATIVE relocations be packed into bitmaps while GLOB_DAT relocations cannot?
A. A RELATIVE relocation needs only its address (the value is the base plus what is stored there); GLOB_DAT also needs a symbol index to look up
B. GLOB_DAT relocations are applied lazily
C. RELATIVE relocations only exist in executables
D. Bitmaps cannot describe 8-byte slots

*Answer:* A. A RELATIVE relocation needs only its address (the value is the base plus what is stored there); GLOB_DAT also needs a symbol index to look up. RELR drops everything except the place: no type, no symbol, no explicit addend. That works only for relocations whose value is the load base plus the link-time contents of the place.

**Quiz:** A process has 40 libraries in scope, and a symbol is defined only in the last one. Roughly what does the GNU hash table save on the 39 misses?
A. Nothing: each object must still compare the string against every symbol
B. It skips the 39 objects entirely without looking at them
C. Most misses end after one Bloom-filter word and two bit tests, without touching the symbol or string tables
D. It caches the answer in the executable

*Answer:* C. Most misses end after one Bloom-filter word and two bit tests, without touching the symbol or string tables. Each object is still visited, but a miss usually costs a single filter-word read. Only false positives (a few percent with a well-sized filter) fall through to buckets and chain hashes, and string comparisons are rarer still.

## Lesson 14: Symbol versions and dlopen: evolving libraries, loading plugins

A soname bump (lesson 9) is a big hammer: every program must be rebuilt to use the new library. **Symbol versioning** lets one library file carry several versions of one function. GNU ld's version scripts use the format of Sun's Solaris 2.5 linker; GNU added `.symver` and several versions of one name. glibc's loader implements all of it, but musl's loader only picks each symbol's default version, so what follows describes glibc. Programs linked long ago keep binding to the old behavior; newly linked programs get the new one.

Tiny example: `area` should start treating negative sides as zero. Old callers must keep the old behavior. We keep both implementations and label them with `.symver`, then declare the version nodes in a **version script**.

```
/* geo.c */
int area_v1(int w, int h) { return w * h; }
int area_v2(int w, int h) { return (w < 0 ? 0 : w) * (h < 0 ? 0 : h); }
__asm__(".symver area_v1, area@GEO_1.0");
__asm__(".symver area_v2, area@@GEO_2.0");   /* @@ = default for new links */
int internal_helper(void) { return 0; }

/* geo.map */
GEO_1.0 { global: area; local: *; };
GEO_2.0 { global: area; } GEO_1.0;

$ gcc -O1 -fPIC -shared -Wl,--version-script=geo.map -Wl,-soname,libgeo.so.1 geo.c -o libgeo.so.1
$ readelf --dyn-syms libgeo.so.1 | grep -E 'area|helper'
     6: 068b  24 FUNC  GLOBAL DEFAULT  11 area@@GEO_2.0
     7: 0685   6 FUNC  GLOBAL DEFAULT  11 area@GEO_1.0
$ gcc -O1 use.c -L. -lgeo -o use && readelf --dyn-syms use | grep area
     1: 0000   0 FUNC  GLOBAL DEFAULT UND area@GEO_2.0 (2)
```
*local: * hides everything not listed: internal_helper is not exported at all. A program linked now records area@GEO_2.0; one linked against the old library recorded area@GEO_1.0 and still gets area_v1.*

The pieces, per the GNU ld manual's VERSION section: `.gnu.version_d` lists the versions a library *defines*; `.gnu.version_r` lists the versions a program *needs* from each library; `.gnu.version` tags each `.dynsym` entry with its version. At start-up ld.so checks that every needed version exists, and during lookup it compares version names along with symbol names (step 2.f in Drepper's lookup algorithm).

glibc versions nearly everything, which is the source of a famous portability problem. We built the same `hello.c` with Zig's cross toolchain twice, once targeting glibc 2.39 and once glibc 2.17:

```
$ zig cc -target x86_64-linux-gnu.2.39 -O1 hello.c -o hello_gnu
$ readelf --dyn-syms hello_gnu
     1: 0  0 FUNC GLOBAL DEFAULT UND __libc_start_main@GLIBC_2.34 (2)
     2: 0  0 FUNC GLOBAL DEFAULT UND strcpy@GLIBC_2.2.5 (3)
     3: 0  0 FUNC GLOBAL DEFAULT UND strlen@GLIBC_2.2.5 (3)
     4: 0  0 FUNC GLOBAL DEFAULT UND printf@GLIBC_2.2.5 (3)
$ readelf -V hello_gnu | sed -n '/version_r/,$p'
  000000: Version: 1  File: libc.so.6  Cnt: 2
  0x0010:   Name: GLIBC_2.2.5  Flags: none  Version: 3
  0x0020:   Name: GLIBC_2.34  Flags: none  Version: 2
$ zig cc -target x86_64-linux-gnu.2.17 -O1 hello.c -o hello_gnu217
$ readelf --dyn-syms hello_gnu217 | grep start_main
     1: 0  0 FUNC GLOBAL DEFAULT UND __libc_start_main@GLIBC_2.2.5 (2)
```
*GLIBC_2.2.5 is the oldest version on x86-64. Building against glibc 2.34 or newer pulls in __libc_start_main@GLIBC_2.34, so that binary needs glibc 2.34 or newer to start.*

**Animation: One library file, two versions of area**
1. libgeo.so.1 exports two definitions named area: area@GEO_1.0 (the old code) and area@@GEO_2.0 (the default, the new code).
2. old_app was linked against the first release, so its .gnu.version_r asks for GEO_1.0 and its area reference is tagged GEO_1.0. ld.so binds it to area_v1.
3. new_app was linked now; the linker picked the default version, GEO_2.0, and ld.so binds it to area_v2. Both programs run against the same file.
4. Run new_app on a machine with the older libgeo.so.1, which never defined GEO_2.0: ld.so refuses to start it with a version not found error, before main, rather than calling the wrong code.

**dlopen: loading at run time.** Plugins, language extensions and optional features are loaded after start-up with `dlopen`, which runs the same machinery as start-up (map, load dependencies, relocate, run initializers) for one more object and returns a handle; `dlsym` looks a name up; `dlclose` drops a reference. The [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html) flags map onto earlier lessons:

- `RTLD_LAZY` or `RTLD_NOW`: bind function references at first call, or before `dlopen` returns (failing if any cannot be resolved). Variables are always bound immediately.
- `RTLD_LOCAL` (the default) or `RTLD_GLOBAL`: whether the object's symbols become available to resolve references in objects loaded later. Drepper describes a local scope searched after the global one for each dlopened object and its dependencies.

```
#include <dlfcn.h>
#include <stdio.h>
int main(int argc, char **argv) {
    const char *path = argc > 1 ? argv[1] : "./plugin.so";
    void *h = dlopen(path, RTLD_NOW | RTLD_LOCAL);
    if (!h) { printf("dlopen failed: %s\n", dlerror()); return 1; }
    int (*area)(int, int) = (int (*)(int, int))dlsym(h, "plugin_area");
    int (*ver)(void) = (int (*)(void))dlsym(h, "plugin_version");
    if (!area || !ver) { printf("dlsym failed: %s\n", dlerror()); return 1; }
    void *missing = dlsym(h, "plugin_volume");
    printf("version %d, area(2,5) = %d\n", ver(), area(2, 5));
    printf("plugin_volume: %s\n", missing ? "found" : dlerror());
    dlclose(h);
    return 0;
}
/* Output (run on macOS, whose dlopen follows the same POSIX API;
   glibc's dlerror wording differs):
version 2, area(2,5) = 10
plugin_volume: dlsym(0x75480a40, plugin_volume): symbol not found */
```
*Always check dlopen and dlsym for NULL and read dlerror(): a missing file, a missing dependency and a missing symbol all surface here, at run time.*

**Predict:** You build `prog` on a laptop with glibc 2.39 and copy it to a server running glibc 2.17. It starts with an error before main. What does the error say, and what are the fixes?

*Answer:* glibc's loader reports a missing version of the form `version 'GLIBC_2.34' not found (required by ./prog)`: the binary needs `__libc_start_main@GLIBC_2.34`, which glibc 2.17 never defined. Fixes: build against the **oldest** glibc you must support (an old distribution container or sysroot, or a cross toolchain that targets a glibc version, as `zig cc -target x86_64-linux-gnu.2.17` did above), or link statically against a libc such as musl.

> **key:** Symbol versions let one library keep old behaviors for old binaries: each reference records name plus version, and ld.so matches both. The flip side: binaries built against a new glibc need that glibc. dlopen applies the start-up machinery to one more object at run time.

**Quiz:** Plugin A is dlopened with RTLD_LOCAL and defines `codec_init`. Plugin B, dlopened later, calls `codec_init` but does not list A in its NEEDED entries. With RTLD_NOW, what happens when B is loaded?
A. It works: all loaded objects are searched
B. dlopen of B fails: A's symbols were not made available to later objects, so codec_init cannot be resolved
C. B gets its own copy of codec_init
D. B loads, and the call crashes later

*Answer:* B. dlopen of B fails: A's symbols were not made available to later objects, so codec_init cannot be resolved. RTLD_LOCAL (the default) keeps A's symbols out of the scope used for later objects. B should list A as a dependency (then A is in B's local scope), or A must be opened with RTLD_GLOBAL.

**Quiz:** In the version script, what does `local: *;` inside GEO_1.0 do?
A. Makes area a local symbol
B. Forces all symbols to be resolved locally with -Bsymbolic
C. Marks GEO_1.0 as the default version
D. Hides every symbol not explicitly listed as global, so internal functions are not exported

*Answer:* D. Hides every symbol not explicitly listed as global, so internal functions are not exported. The wildcard applies to everything not named in a global: clause. internal_helper vanished from .dynsym, which is the version-script way to get the effect of hidden visibility.

## Lesson 15: Thread-local variables: four access models and linker relaxation

`__thread int counter;` (C11 spells it `_Thread_local`; C23 adds the keyword `thread_local`) gives **every thread its own copy** of `counter`. The same instruction, run by two threads, must reach two different addresses. How?

Ulrich Drepper's *ELF Handling For Thread-Local Storage* is the reference design. On x86-64 each thread has a **thread pointer**: the base address of the `%fs` segment register. For the executable and every library loaded at start-up, each thread's thread-local storage (TLS) blocks sit **just below** the address the thread pointer points to ('variant II' in the paper), so code can reach them at a negative offset from `%fs`. The linker collects `.tdata` (initialized) and `.tbss` (zeroed) sections into a `PT_TLS` segment, a template that the C library copies for each new thread.

**Animation: Two threads, one variable each (variant II layout, simplified)**
1. The executable's TLS block is 8 bytes: other (initialized to 5, from .tdata) at offset 0 and counter (from .tbss) at offset 4. Each thread gets its own block.
2. The block ends at the thread pointer, so counter is at %fs - 8 + 4 = %fs - 4 in every thread. The linker knows that offset, so code reads mov %fs:-4.
3. Thread 1 increments counter. Its %fs points into its own memory, so only T1's copy changes; T2 still sees 0.
4. Thread 2 increments too, through the identical instruction, and gets its own 1. Same code, same offset, different thread pointer.

That fixed offset only works when the linker knows the variable's place in the static TLS area. Drepper's paper defines **four access models**, from most general to fastest:

- **General dynamic**: any module, any variable. Call `__tls_get_addr` with a (module ID, offset) pair stored in two GOT slots filled by ld.so (`DTPMOD64`, `DTPOFF64` relocations). The default for `-fPIC`. With TLS descriptors (`-mtls-dialect=gnu2` on x86-64, the default on AArch64) the call goes through a descriptor instead.
- **Local dynamic**: the variable is in the same module, so one `__tls_get_addr` call finds the module's block and each variable is a known offset from it.
- **Initial exec**: the defining module is loaded at start-up, so its block is in the static area at a fixed offset from `%fs`, but that offset is only known at load time. Read it from a GOT slot (`GOTTPOFF`, filled through `TPOFF64`).
- **Local exec**: the variable is in the executable; the offset is a link-time constant (`TPOFF32`).

```
/* tls.c */
__thread int counter;          /* defined here */
extern __thread int other;     /* defined in some other module */
int bump(void)       { return ++counter; }
int read_other(void) { return other; }

$ gcc -O1 -fPIC -c tls.c && objdump -dr tls.o      (general dynamic)
   6: 66 48 8d 3d 00 00 00 00   data16 lea 0x0(%rip),%rdi
            a: R_X86_64_TLSGD    counter-0x4
   e: 66 66 48 e8 00 00 00 00   data16 data16 rex.W call ...
            12: R_X86_64_PLT32   __tls_get_addr-0x4
$ gcc -O1 -fPIE -c tls.c && objdump -dr tls.o      (local exec, initial exec)
   0: 64 8b 04 25 00 00 00 00   mov    %fs:0x0,%eax
            4: R_X86_64_TPOFF32  counter
  14: 48 8b 05 00 00 00 00      mov    0x0(%rip),%rax
            17: R_X86_64_GOTTPOFF other-0x4
  1b: 64 8b 00                  mov    %fs:(%rax),%eax
```
*With -fPIE, counter (defined in the executable) uses local exec, and other (defined elsewhere, but necessarily in a module present at start-up) uses initial exec.*

**Linker relaxation.** The compiler must assume the worst, but the linker often knows more. The odd-looking `data16` and `rex.W` prefixes pad the general-dynamic sequence to a fixed 16 bytes so the linker can rewrite it in place. We linked the `-fPIC` object into a static executable, where every variable's offset is known:

```
$ gcc -static -no-pie tls_pic.o m.o -o tstatic      # m.c defines: __thread int other = 5;
$ objdump -d tstatic --disassemble=bump
  40033b:  64 48 8b 04 25 00 00 00 00   mov    %fs:0x0,%rax
  400344:  48 8d 80 fc ff ff ff         lea    -0x4(%rax),%rax
$ readelf -l tstatic | grep TLS
  TLS   0x000fec 0x0000000000401fec ... 0x000004 0x000008 R   0x4
$ readelf -s tstatic | grep -E ' (counter|other)$'
    55: 0000000000000000  4 TLS  GLOBAL DEFAULT  7 other
    67: 0000000000000004  4 TLS  GLOBAL DEFAULT  8 counter
```
*The lea + call __tls_get_addr pair became a load of the thread pointer plus the constant -4. Drepper notes that on GNU systems the word at the thread pointer holds the thread pointer itself. PT_TLS: FileSiz 4 (other's initial 5), MemSiz 8.*

**Predict:** The executable's PT_TLS block has MemSiz 8 and `counter` has TLS offset 4. Using variant II, what constant did the linker put in `lea ...(%rax)`?

*Answer:* The block ends at the thread pointer, so it starts at tp - 8, and counter sits at tp - 8 + 4 = **tp - 4**: the `-0x4` in `lea -0x4(%rax),%rax`, stored as `fc ff ff ff`. (Real layouts can add alignment padding; with 4-byte alignment there is none here.)

> **warn:** Initial exec in a library is a promise that the library is loaded at start-up. The gABI defines a `DF_STATIC_TLS` flag for objects using a static TLS scheme and says it instructs the dynamic linker to reject attempts to load the file dynamically. glibc is more lenient: it reserves a small surplus of static TLS, so dlopen of an initial-exec library works until the surplus runs out, then fails with `cannot allocate memory in static TLS block`.

> **key:** Thread-local variables live in per-thread blocks found from the thread pointer (%fs on x86-64). General and local dynamic call __tls_get_addr; initial exec reads an offset from the GOT; local exec uses a link-time constant. The linker relaxes general sequences into faster ones when it can prove more.

**Quiz:** A shared library built with `-fPIC` reads its own `static __thread int depth;`. Which model can the compiler use without help from the linker?
A. Local exec, because the variable is static
B. Initial exec, because the library might be loaded at start-up
C. Local dynamic: the variable is in the same module, but the module's TLS block is only found at run time
D. None: shared libraries cannot have TLS

*Answer:* C. Local dynamic: the variable is in the same module, but the module's TLS block is only found at run time. The offset of depth inside the library's own block is known, but where that block lives depends on when and how the library is loaded, so one __tls_get_addr call per function finds the block. Local exec is only valid for the executable itself.

**Quiz:** Why does `bump` in the static executable no longer call `__tls_get_addr`?
A. The linker knew every TLS offset at link time and rewrote the 16-byte general-dynamic sequence into a local-exec one
B. The compiler inlined it
C. musl's __tls_get_addr is a macro
D. Static executables cannot use threads

*Answer:* A. The linker knew every TLS offset at link time and rewrote the 16-byte general-dynamic sequence into a local-exec one. This is linker relaxation: the fixed-size padded sequence lets the linker swap in mov %fs:0,%rax plus lea -4(%rax), once it sees the variable is in the executable.

## Lesson 16: Debugging link and load failures, and the linkers you will meet

Every error in this area comes from one of four moments: **link time** (ld), **load time** (ld.so before main), **first call** (lazy binding), or **dlopen**. The message tells you which, and the earlier lessons tell you what it means. A field guide follows.

- `undefined reference to 'x'` (ld): nothing on the link line defines x. Missing object or library, a library listed before its users (lesson 4), a `static` definition, or a C++ name mismatch (a C function called from C++ without `extern "C"`, so the mangled name differs).
- `multiple definition of 'x'` (ld): two GLOBAL definitions, often a variable defined in a header (lesson 3).
- `relocation R_X86_64_32 against ... can not be used when making a PIE object; recompile with -fPIE` (ld): a non-PIC object in a PIE or shared library (lesson 8).
- `cannot open shared object file` (ld.so): a NEEDED soname not found on the search path.
- `version 'GLIBC_2.34' not found` (ld.so): built against a newer library than the one installed (lesson 14).
- `symbol lookup error: ... undefined symbol: x` (ld.so, at start-up or first call): the library found at run time lacks a symbol that the one used at link time had.

**Animation: Which moment failed, and which tool to reach for**
1. Start from the message. ld errors come from the build; error while loading shared libraries and symbol lookup error come from ld.so when the program runs.
2. Link-time failure: list what each input defines and needs. nm (or readelf -s) on the objects and libraries; -Wl,--trace-symbol=x shows every file that references or defines x; -Wl,-Map=f shows why each archive member came in.
3. Load-time failure: inspect what the binary asks for. readelf -d (NEEDED, RUNPATH), readelf -V (needed versions), then LD_DEBUG=libs,versions to watch glibc's ld.so search.
4. Wrong function at run time (interposition, two copies of a library): LD_DEBUG=bindings prints which definition each symbol bound to. On untrusted binaries, never run ldd: use objdump -p and read NEEDED.

```
$ gcc -static -no-pie main.o -L. -larea -o app -Wl,--trace-symbol=area -Wl,--trace-symbol=area_calls
ld: main.o: reference to area
ld: main.o: reference to area_calls
ld: ./libarea.a(area.o): definition of area
ld: ./libarea.a(area.o): definition of area_calls

$ nm -D --undefined-only ./app      # what a dynamic binary imports
$ objdump -p ./app | grep NEEDED     # direct dependencies, without running anything
$ LD_DEBUG=help ./app                # glibc: list the debug categories
$ LD_DEBUG=libs,bindings LD_DEBUG_OUTPUT=/tmp/ld ./app
$ LD_BIND_NOW=1 ./app                # surface missing functions at start-up
```
*The first command's output is real (GNU ld, ld: prefix shortened). The LD_DEBUG categories (libs, reloc, files, symbols, bindings, versions, scopes, statistics, unused) are documented in ld.so(8); they work with glibc's loader.*

> **warn:** Do not run `ldd` on a binary you do not trust. The [ldd(1) man page](https://man7.org/linux/man-pages/man1/ldd.1.html) explains that ldd may execute the program to list its dependencies, and says to never employ it on an untrusted executable. It suggests `objdump -p /path/to/program | grep NEEDED` instead, which only reads the file (and shows only direct dependencies).

**The linkers you will meet.** GNU `ld` (the BFD linker in binutils) is the traditional default on Linux and the one used throughout this course. LLVM's **lld** is used by Clang-based toolchains; as lesson 4 showed, it remembers archive symbol tables, so link order that fails with GNU ld can succeed with lld. **mold** describes itself as a high-performance drop-in replacement for existing Unix linkers, written by the original developer of lld. With GCC or Clang you choose one with `-fuse-ld=lld` or `-fuse-ld=mold`. Linking is often the serial step at the end of a large incremental build (**Building large projects from source**, lesson 6), which is why linker speed gets so much attention; measure on your own project rather than trusting published ratios.

Whatever the linker, the model is the one you now have: sections and symbols in, layout and relocation, segments and dynamic tables out, and ld.so finishing the job at start-up.

**Predict:** A program built on CI runs fine there, but on a user's machine it dies right after start with `symbol lookup error: ./app: undefined symbol: area_scaled`. ld.so found libarea.so.1. What happened, and how do you confirm it?

*Answer:* The user's libarea.so.1 is an **older build with the same soname** that does not define `area_scaled`; the CI machine had the newer one. Confirm with `nm -D --defined-only` on both libraries (or `readelf --dyn-syms`) and compare. The real fix is ABI discipline: adding a symbol is compatible only in one direction, which is exactly what symbol versions (lesson 14) make explicit, since a missing version is reported before main with a clear message.

> **key:** Locate the moment (ld, ld.so at start-up, first call, dlopen), then inspect the tables that moment uses: symbol tables and archives at link time; NEEDED, run paths, versions and bindings at load time. readelf, nm, objdump, the link map and LD_DEBUG answer nearly every question.

**Quiz:** `gcc main.o -lfoo` fails with `undefined reference to 'foo_init'`, yet `nm libfoo.a` shows `T _Z8foo_initv`. What is wrong?
A. libfoo.a must come before main.o
B. foo_init is a weak symbol
C. The library needs -fPIC
D. libfoo was compiled as C++, so the symbol is mangled; the C caller looks for plain foo_init. Declare it extern "C" when building libfoo (or call it from C++)

*Answer:* D. libfoo was compiled as C++, so the symbol is mangled; the C caller looks for plain foo_init. Declare it extern "C" when building libfoo (or call it from C++). _Z8foo_initv is the Itanium C++ ABI mangling of foo_init(). A C caller references the unmangled name, so no definition matches. extern "C" on the declaration used to build libfoo gives it a C name.

**Quiz:** A tool reports `version 'GLIBC_2.34' not found (required by ./tool)` on one server. Which check confirms the cause fastest?
A. Run ldd ./tool as root
B. readelf -V ./tool (or readelf --dyn-syms) to list the glibc versions it needs, and compare with the server's glibc version
C. Rebuild with -O0
D. Set LD_LIBRARY_PATH to /usr/lib

*Answer:* B. readelf -V ./tool (or readelf --dyn-syms) to list the glibc versions it needs, and compare with the server's glibc version. The version-needs section lists every GLIBC_x.y the binary requires; if the server's glibc is older than the highest one, the binary cannot start there. Rebuild against an older glibc or ship for the oldest target.

## Sources

- [System V gABI: Symbol Table (ELF)](https://www.sco.com/developers/gabi/latest/ch4.symtab.html)
- [System V gABI: Program Header](https://www.sco.com/developers/gabi/latest/ch5.pheader.html)
- [System V gABI: Dynamic Section](https://www.sco.com/developers/gabi/latest/ch5.dynamic.html)
- [System V Application Binary Interface, AMD64 supplement (x86-64 psABI)](https://gitlab.com/x86-psABIs/x86-64-ABI)
- [Ulrich Drepper: How To Write Shared Libraries (PDF)](https://www.akkadia.org/drepper/dsohowto.pdf)
- [Ulrich Drepper: ELF Handling For Thread-Local Storage (PDF)](https://www.akkadia.org/drepper/tls.pdf)
- [elf(5) man page](https://man7.org/linux/man-pages/man5/elf.5.html)
- [ld.so(8) man page](https://man7.org/linux/man-pages/man8/ld.so.8.html)
- [dlopen(3) man page](https://man7.org/linux/man-pages/man3/dlopen.3.html)
- [GNU ld manual: Command-line Options](https://sourceware.org/binutils/docs/ld/Options.html)
- [GNU ld manual: VERSION command (symbol versioning)](https://sourceware.org/binutils/docs/ld/VERSION.html)
- [GCC manual: Code Generation Options (-fPIC, -fno-plt, -fvisibility)](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)
- [GCC manual: Optimize Options (-fsemantic-interposition)](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [Porting to GCC 10 (-fno-common default)](https://gcc.gnu.org/gcc-10/porting_to.html)
- [lld documentation: --warn-backrefs (archive semantics)](https://lld.llvm.org/ELF/warn_backrefs.html)
- [glibc source: elf/rtld.c](https://github.com/bminor/glibc/blob/master/elf/rtld.c)
- [glibc source: elf/dl-deps.c](https://github.com/bminor/glibc/blob/master/elf/dl-deps.c)
- [glibc source: sysdeps/x86_64/dl-machine.h](https://github.com/bminor/glibc/blob/master/sysdeps/x86_64/dl-machine.h)
- [glibc source: sysdeps/generic/dl-new-hash.h](https://github.com/bminor/glibc/blob/master/sysdeps/generic/dl-new-hash.h)
- [glibc source: elf/dynamic-link.h (DT_RELR)](https://github.com/bminor/glibc/blob/master/elf/dynamic-link.h)
- [glibc NEWS (2.36: DT_RELR support)](https://github.com/bminor/glibc/blob/master/NEWS)
- [musl wiki: Functional differences from glibc](https://wiki.musl-libc.org/functional-differences-from-glibc.html)
- [Ian Lance Taylor: Linkers part 1](https://www.airs.com/blog/archives/38)
- [mold: A Modern Linker (README)](https://github.com/rui314/mold)
