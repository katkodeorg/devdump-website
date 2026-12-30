# Binary reverse engineering: ARM64, compiled languages and firmware

Read compiled code the way compilers write it: ELF and Mach-O, System V and ARM64 calls, compiler idioms, C++, Rust and Go binaries, Ghidra scripting, firmware images, and patch diffing.

Security · Advanced · 16 lessons · about 240 minutes · https://devdump.katkode.com/courses/binary-reverse-engineering

Why it matters: Vuln research ads (8%) and RE (10%); OSED, GREM, university RE courses (e.g. RPI Modern Binary Exploitation).

Prerequisites: [Malware and reverse engineering](https://devdump.katkode.com/courses/malware-reverse-engineering.md)

## What you will learn

- Explain what ELF and Mach-O headers, segments, sections and symbol tables contain, and what survives stripping
- Read x86-64 System V and ARM64 (AAPCS64 and Apple) code: arguments, returns, prologues and tail calls
- Undo common compiler idioms such as division by multiplication, lookup and jump tables, and branchless selects
- Recover structs, C++ vtables and RTTI, and recognise Rust and Go binaries from their runtime fingerprints
- Automate Ghidra in headless mode with Java and Python scripts, and judge where decompiler output is wrong
- Map, carve and audit a firmware image: headers, entropy, filesystem and boot-chain verification
- Find the security fix between two stripped builds by matching functions, and report findings defensively

## Lesson 1: Beyond triage: what binary reverse engineering is for

In the malware course you read PE files, x86-64 assembly and decompiler output to answer one question: what does this sample do? **Binary reverse engineering** (RE) in depth asks harder questions about any compiled program: how was it built, what was the source code likely to be, where is the bug, and what exactly did the vendor's patch change.

Tiny example: we wrote one short C file, `hello.c`, that sums the bytes of a string and prints the total. We compiled it three times. The same source became three different files, for two CPUs and two operating systems, and nothing in them says "hello.c" any more.

```
$ aarch64-linux-musl-gcc -O2 -o hello_arm64 hello.c
$ x86_64-linux-musl-gcc  -O2 -o hello_x64   hello.c
$ clang -O2 -o hello_macho hello.c          # native macOS build
$ file hello_arm64 hello_x64 hello_macho
hello_arm64: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-musl-aarch64.so.1, not stripped
hello_x64:   ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-musl-x86_64.so.1, not stripped
hello_macho: Mach-O 64-bit executable arm64
$ ls -l hello_*
-rwxr-xr-x  69984  hello_arm64
-rwxr-xr-x  33512  hello_macho
-rwxr-xr-x   7120  hello_x64
```
*Real output from the course lab (ls columns trimmed). Two cross-compilers built Linux programs on macOS (musl is a small C standard library for Linux; each compiler is named after its CPU, OS and C library); clang built a native macOS one.*

Why go this deep? The jobs that need it:
- **Vulnerability research**: finding bugs in software whose source you do not have, such as router firmware or a closed-source driver.
- **Patch analysis**: a vendor ships a fix with a one-line advisory. Defenders compare the old and new binaries to learn what was really fixed and how urgent it is; attackers do the same, which is why the gap between patch and attack keeps shrinking.
- **Firmware and device audits**: routers, cameras and industrial controllers ship as binary images, often for ARM or MIPS (a RISC CPU family common in routers) CPUs rather than x86.
- **Malware written in newer languages**: Rust and Go malware compiles to code that looks nothing like C, and analysts need to recognise the compiler's fingerprints.

**Animation: Compiling goes forward; reverse engineering walks back**
1. A compiler and linker turn source into a binary. Names, comments, types and structure are mostly thrown away on the way.
2. Reverse engineering starts from the binary. A disassembler decodes bytes into instructions; this needs only the CPU's instruction set.
3. A decompiler rebuilds C-like code from the instructions. It must guess what was lost: variable names, types, and which branches were loops.
4. You end with a model of the source, not the source itself. Every lesson in this course is about making that model accurate: knowing what each compiler does lets you undo it.

**Case: Ghidra goes public (2019).** On 5 March 2019, at the RSA Conference (a large annual security industry conference) in San Francisco, Rob Joyce, then the US National Security Agency's cybersecurity adviser, presented Ghidra and released it as open source, as [Wired reported](https://www.wired.com/story/nsa-ghidra-open-source-tool/). Joyce described it as a tool built for the agency's internal use; Wired counted 1.2 million lines of code, running on Windows, macOS and Linux, with support for several analysts working on one project. Ghidra had already been named in WikiLeaks' March 2017 "Vault 7" documents, but the code had never been seen. Wired noted that comparable tools such as IDA cost money, so this was the first time a tool of its calibre was free. This course uses Ghidra 12.2, run without its graphical interface.

**The lab and the rules.** Every binary in this course is one we compiled ourselves from harmless source code, so you can rebuild each one and check every output. The tools are free and need no system-wide installation:
- GNU **binutils** for each target CPU: `objdump` (disassembler), `readelf` (ELF structure), `nm` (symbols), `strings`, `strip`.
- macOS's `otool`, `nm` and `dyld_info` for Mach-O files.
- Ghidra run headless (from the command line) with small scripts.

We use only **static analysis**: reading files, never running them under a debugger. Debuggers such as GDB and WinDbg let you pause a running program and inspect its registers, which is the dynamic half of the craft and belongs in an isolated lab.

> **warn:** The legal line from security-basics still applies: analyse software you own or are authorised to test. Reverse engineering is also limited by licence terms and by laws on bypassing protection measures, such as section 1201 of the US Digital Millennium Copyright Act, which the [US Copyright Office](https://www.copyright.gov/1201/) administers with periodic exemptions. This course never touches copy protection, licence checks or downloaded vendor firmware.

**Quiz:** Why does a binary built from `hello.c` no longer contain the word hello.c or the names of its local variables?
A. The compiler encrypts names to protect intellectual property
B. Names are stored, but only in the Mach-O version
C. The CPU executes only instructions and addresses, so the toolchain keeps names only where a later step (linker, loader, debugger) needs them
D. The `file` command hides them

*Answer:* C. The CPU executes only instructions and addresses, so the toolchain keeps names only where a later step (linker, loader, debugger) needs them. Machine code refers to registers and addresses. Names survive only in tables that something else needs: the linker and loader need imported function names, and debuggers need debug info. Lesson 3 shows exactly which names survive stripping.

**Quiz:** A vendor fixes a bug and publishes a one-line advisory. Why do both defenders and attackers compare the old and new binaries?
A. Because the binary diff shows what really changed, which tells defenders how urgent patching is and tells attackers where the bug was
B. To recover the vendor's source code exactly
C. Because advisories are legally required to be wrong
D. To check the file sizes match

*Answer:* A. Because the binary diff shows what really changed, which tells defenders how urgent patching is and tells attackers where the bug was. A diff of the two builds points at the changed function and the added check. That is how Rapid7 located the Juniper backdoor code within days of the advisory in 2015 (lesson 15), and why the time between a patch and attacks keeps shrinking.

## Lesson 2: ELF and Mach-O: the containers on Linux, devices and Macs

The malware course taught **PE**, the Windows container. Linux, Android, most routers and many embedded devices use **ELF**, the Executable and Linkable Format; Apple's systems use **Mach-O**. All three answer the same questions for the operating system's loader: which CPU is this for, which bytes are code and which are data, where does execution start, and which libraries must be loaded first.

Tiny example: the first four bytes of every ELF file are `7f 45 4c 46`, which is the byte 0x7f followed by the letters E, L, F. Our Mach-O file starts with `cf fa ed fe`. Tools such as `file` decide what a file is from these **magic numbers**, not from its name.

```
$ aarch64-linux-musl-readelf -h hello_arm64
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Type:                              EXEC (Executable file)
  Machine:                           AArch64
  Entry point address:               0x400628
  Start of program headers:          64 (bytes into file)
  Start of section headers:          68320 (bytes into file)
  Number of program headers:         8
  Number of section headers:         26
```
*readelf output, trimmed to the fields discussed. Byte 4 (02) means 64-bit, byte 5 (01) little-endian.*

**Animation: The first 20 bytes of two ELF files and one Mach-O**
1. Bytes 0 to 3 are the ELF magic in both ELF files: 0x7f then the ASCII codes for E, L and F.
2. Byte 4 is the class: 02 is 64-bit (our ARM64 hello), 01 is 32-bit (a MIPS build of a toy web server). Byte 5 is the byte order: 01 little-endian, 02 big-endian.
3. Bytes 18 and 19 hold e_machine, the CPU type, in the file's own byte order: b7 00 is 0xb7 (AArch64) read little-endian; 00 08 is 8 (MIPS) read big-endian.
4. Mach-O starts differently: cf fa ed fe is MH_MAGIC_64 (0xfeedfacf) stored little-endian, then the CPU type 0x0100000c, which otool prints as ARM64.

An ELF file has two views of the same bytes:
- **Program headers** describe **segments**: the ranges the kernel and dynamic loader map into memory, with permissions. Our file has two `LOAD` segments: one readable and executable (R E) holding code and constants, one readable and writable (RW) holding data. This view is all a program needs to run.
- **Section headers** describe **sections**: finer, named pieces that the linker and analysis tools use, such as `.text` (code), `.rodata` (read-only data like strings), `.data` and `.bss` (writable data, `.bss` zero-filled), and `.symtab` (symbol names).

Because the loader uses only segments, a binary can run with its section headers removed or corrupted. Tools that rely on sections, such as objdump, then see little or nothing, while tools that read the program headers (readelf -l, Ghidra) can still follow the segments.

```
$ aarch64-linux-musl-readelf -lW hello_arm64      (trimmed)
  Type    Offset   VirtAddr           FileSiz  MemSiz   Flg Align
  INTERP  0x000200 0x0000000000400200 0x00001a 0x00001a R   0x1
      [Requesting program interpreter: /lib/ld-musl-aarch64.so.1]
  LOAD    0x000000 0x0000000000400000 0x0008e4 0x0008e4 R E 0x10000
  LOAD    0x00fdf0 0x000000000041fdf0 0x000240 0x000278 RW  0x10000
  GNU_RELRO 0x00fdf0 0x000000000041fdf0 0x000210 0x000210 R 0x1

 Section to Segment mapping:
   02     .interp .hash .gnu.hash .dynsym .dynstr .rela.dyn .rela.plt .init .plt .text .fini .rodata .eh_frame_hdr .eh_frame
   03     .init_array .fini_array .dynamic .got .got.plt .data .bss
```
*The first LOAD segment holds code (.text) and constants (.rodata); the second holds writable data. MemSiz is larger than FileSiz in the second because .bss takes no space in the file.*

**Dynamic linking.** `printf` is not inside our binary; it lives in the C library. The `INTERP` segment names the **dynamic loader** (`/lib/ld-musl-aarch64.so.1`), which runs first, loads the libraries and fills in addresses. Two tables make this work:
- The **GOT** (global offset table): a table of addresses in writable memory that the loader fills with the real locations of imported functions and variables.
- The **PLT** (procedure linkage table): tiny stubs in the code. A call to `printf` really calls `printf@plt`, which jumps through the GOT entry. In disassembly you will see `bl 400550 <printf@plt>`.

The names to resolve sit in `.dynsym` and `.dynstr`, the dynamic symbol table. Some systems also support **IFUNC** (indirect function) symbols: a resolver function runs at load time and picks which version of a function to use, for example one optimised for the current CPU. The GNU C library (glibc) supports IFUNC; musl, the C library in our lab builds, does not.

**Case: the XZ Utils backdoor (2024).** On 29 March 2024 Andres Freund, investigating odd symptoms on Debian unstable (sid) (SSH logins using a lot of CPU, and errors from the memory checker Valgrind), reported on the oss-security mailing list (not linked: it attaches the backdoor's object file) that the upstream xz repository and the release tarballs of xz 5.6.0 and 5.6.1 were backdoored ([CVE-2024-3094](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094)). [LWN's analysis](https://lwn.net/Articles/967192/) shows how the attack lived inside the dynamic linking machinery just described. A precompiled object file hidden in test data was linked into liblzma. Its fake IFUNC resolvers for `crc32` and `crc64` ran while the loader was still working, registered an audit hook (a callback the dynamic linker makes while resolving symbols), and waited for OpenSSH's `RSA_public_decrypt` to be resolved so it could substitute its own code. Some distributions linked sshd to libsystemd, which pulls in liblzma.

The same case shows why reverse engineers needed the binary, not just the source: the backdoor was 87 KB of compiled code that never existed as source code (it sat in the repository only in encoded form, inside binary test files), and LWN notes it hid its strings (such as `RSA_public_decrypt@got.plt`) in a trie, a compact lookup structure, so a plain `strings` run would not show them. Analysts recovered its behaviour by disassembling and decompiling that object file.

**Defender view.** Detection came from behaviour: CPU time and Valgrind errors that did not fit. Prevention lessons include building from the reviewed repository rather than a release tarball, reproducible builds that can be compared byte for byte, and watching which libraries security-critical daemons such as sshd load.

**Mach-O in one paragraph.** A Mach-O file is a header followed by **load commands**, each telling the loader one thing. `otool -l hello_macho` lists 17 of them, including `LC_SEGMENT_64` for the segments `__PAGEZERO`, `__TEXT` (code in section `__text`, C strings in `__cstring`, call stubs in `__stubs`), `__DATA_CONST` (with the `__got`) and `__LINKEDIT` (linker data), plus `LC_MAIN` (entry point), `LC_LOAD_DYLIB` (a library to load), `LC_FUNCTION_STARTS` and `LC_CODE_SIGNATURE`. A **universal** (fat) file packs several Mach-O files for different CPUs into one; `lipo` lists and extracts them.

**Quiz:** A Linux router binary has its section headers zeroed out. Will it still run, and why?
A. No: the loader needs .text to find the code
B. Only if it is statically linked
C. Only on x86-64
D. Yes: the kernel and dynamic loader map the file using program headers (segments); sections are for linkers and tools

*Answer:* D. Yes: the kernel and dynamic loader map the file using program headers (segments); sections are for linkers and tools. Loading uses the segment view. Removing section headers hurts tools that rely on them, such as objdump, but execution is unaffected.

**Quiz:** In the readelf output, why does the second LOAD segment have MemSiz 0x278 but FileSiz 0x240?
A. The file is corrupted
B. The extra 0x38 bytes are .bss, zero-initialised data that is created in memory but stored as nothing in the file
C. The loader compresses the segment
D. Alignment padding on disk

*Answer:* B. The extra 0x38 bytes are .bss, zero-initialised data that is created in memory but stored as nothing in the file. `.bss` holds zero-initialised globals; storing zeros would waste space, so the loader allocates and zeroes them. The section table shows .bss with size 0x38, exactly the difference.

**Predict:** Byte 5 of our MIPS build is 02 (big-endian). Its e_machine field holds the value 8. Predict the two bytes at offsets 18 and 19.

*Answer:* `00 08`. In a big-endian file the most significant byte comes first, so the 16-bit value 8 is stored as 00 then 08. In the little-endian ARM64 file, 0xb7 is stored as `b7 00`. Reading multi-byte fields in the wrong byte order is one of the most common beginner mistakes with MIPS and older ARM firmware.

## Lesson 3: Symbols, stripping and debug info: what survives

A **symbol** is a name attached to an address: a function, a global variable, an imported routine. Compilers write symbols so that the linker can connect pieces, and so that debuggers and crash reports can say "crashed in checksum" rather than "crashed at 0x400790". **Stripping** removes the symbols a program does not need to run. Release builds are usually stripped, so the first job on an unknown binary is to know what stripping removes and what it cannot remove.

Tiny example: `nm hello_arm64` lists `checksum` at 0x400780 and `main` at 0x4005a0. After `strip`, `nm` says "no symbols", yet `printf` and `strlen` are still named. Why those two? Because the dynamic loader needs them.

```
$ aarch64-linux-musl-nm hello_arm64 | grep -E "checksum|main|printf|strlen"
                 U __libc_start_main
0000000000400780 T checksum
00000000004005a0 T main
                 U printf
                 U strlen
$ aarch64-linux-musl-strip -o hello_arm64_stripped hello_arm64
$ aarch64-linux-musl-nm hello_arm64_stripped
aarch64-linux-musl-nm: hello_arm64_stripped: no symbols
$ aarch64-linux-musl-nm -D hello_arm64_stripped | grep " U "
                 U __libc_start_main
                 U printf
                 U strlen
```
*T means a function defined in the file's code; U means undefined here and imported. -D reads the dynamic symbol table, which stripping must keep.*

There are two symbol tables in a dynamically linked ELF file:
- `.symtab` (the full table, in a section the loader never maps). `strip` deletes it.
- `.dynsym` (dynamic symbols, inside a loaded segment). It must stay, because the loader uses it to find imports and exports. So imports such as `printf` are always visible, which is why reading imports works even on stripped binaries, as you did with PE import tables.

A **statically linked** binary copies the library code inside. Then even `printf` is just another unnamed function. With symbols, Ghidra found 76 functions in our static build (its symbol table names 75 distinct function addresses); after stripping, Ghidra's analysis found 65 functions and could name only one of them (`entry`, the start address from the ELF header).

**Animation: Functions Ghidra finds and names in our static build**
1. With symbols: Ghidra finds 76 functions (main, checksum and the C library code copied in) and names 75 of them from the symbol table.
2. The same file stripped: Ghidra finds 65 functions by following calls from the entry point, but only one keeps a name (entry); 64 get placeholders like FUN_00400680.
3. And 11 functions are not found at all: code that nothing reaches by a direct call or jump is easy to miss once its symbol is gone.

That last point matters. In our dynamic build GCC **inlined** `checksum` into `main` (copied its body into the caller) but also kept a separate copy at 0x400780 because the function was not `static`. Nothing calls that copy. With symbols, Ghidra knows it is a function. After stripping, Ghidra's list of functions in the stripped file had no entry at 0x400780 at all: its bytes are still there, but analysis that starts from the entry point and follows calls never reaches them.

**Library identification** recovers names in stripped static binaries by matching known code. IDA's **FLIRT** ([Fast Library Identification and Recognition Technology](https://docs.hex-rays.com/user-guide/signatures/flirt)) recognises standard library functions from byte signatures; Ghidra's [Function ID](https://github.com/NationalSecurityAgency/ghidra/tree/master/Ghidra/Features/FunctionID) does the same with hashes of function bodies. Both only work when a signature database exists for that compiler and library version.

**Debug information** is far richer than symbols. Compiled with `-g`, our binary gained eight `.debug_*` sections in the **DWARF** format, the standard debug format for ELF (the name is a pun on ELF; its creator Brian Russell expanded it as Debugging With Attributed Record Formats, per the [DWARF FAQ](https://dwarfstd.org/faq.html)): types, variable names, and a **line table** mapping each address to a source line. Its decoded form says address 0x400780 is `hello.c` line 6, the first line of `checksum`. Debug info is almost never shipped, but leaks happen: a build with `-g` uploaded by mistake makes reverse engineering nearly trivial.

**Mach-O keeps a hint.** Stripping our Mach-O binary left `nm` showing only the imports and the linker's `__mh_execute_header`, but the `LC_FUNCTION_STARTS` load command survives, and `dyld_info -function_starts` still lists both function addresses (0x100000460 and 0x100000560). The table exists to help tools such as crash reporters find function boundaries; it helps reverse engineers too.

```
$ aarch64-linux-musl-gcc -O2 -g -o hello_dbg hello.c
$ aarch64-linux-musl-objdump --dwarf=decodedline hello_dbg   (first lines)
File name                        Line number    Starting address
hello.c                                    6            0x400780
hello.c                                    7            0x400780
hello.c                                    8            0x400780
hello.c                                    7            0x40078c
hello.c                                    9            0x4007a0
$ strip hello_macho_stripped && dyld_info -function_starts hello_macho_stripped
hello_macho_stripped [arm64]:
    -function_starts:
        0x100000460  __TEXT,__text
        0x100000560  __TEXT,__text+256
```
*Real output (repeated rows and some columns trimmed). Several lines map to one address because optimised code mixes statements.*

**Defender view.** Strip release builds, but keep the exact debug files privately, indexed by a **build ID** (a hash the linker stores in a note section; our Go binary's `file` output shows one). Crash reports from the field can then be symbolised on your side. Linux distributions publish debug files through servers such as [debuginfod](https://sourceware.org/elfutils/Debuginfod.html), so analysts of open-source binaries can fetch symbols that match a build ID. Stripping is not a security control: it slows a reverse engineer down, it does not stop one.

**Quiz:** A stripped, dynamically linked ELF binary calls `connect` and `SSL_write`. Will those names appear in `nm -D` output?
A. No, strip removes all names
B. Yes, imported functions stay in .dynsym because the dynamic loader must resolve them at run time
C. Only if the binary was built with -g
D. Only on Mach-O

*Answer:* B. Yes, imported functions stay in .dynsym because the dynamic loader must resolve them at run time. The dynamic symbol table is part of what the program needs to run, so strip cannot delete it. Imports are a reliable map of behaviour even in stripped binaries.

**Quiz:** After stripping, a function that exists in the file never appears in Ghidra's function list. What is the most likely reason?
A. Ghidra cannot read stripped files
B. Stripping deletes the function's bytes
C. The function is in .bss
D. Nothing calls it, so analysis that follows calls and jumps from the entry point never reaches it

*Answer:* D. Nothing calls it, so analysis that follows calls and jumps from the entry point never reaches it. Strip removes names, not code. Without a symbol, a function is found only if something references it. Look for gaps of unexplained code between known functions and define functions there by hand.

## Lesson 4: x86-64 on Linux and macOS: the System V calling convention

The malware course used the Microsoft x64 calling convention (arguments in `rcx`, `rdx`, `r8`, `r9`, plus a 32-byte shadow store). Linux, BSD and macOS on x86-64 follow a different contract, the [System V AMD64 ABI](https://gitlab.com/x86-psABIs/x86-64-ABI) (named after UNIX System V, whose generic ABI it extends). Reading Linux binaries means switching contracts.

Tiny example: `sum8(1, 2, 3, 4, 5, 6, 7, 8)` adds eight numbers. Before the call you will see 1 to 6 loaded into six registers and 7 and 8 pushed onto the stack. Knowing the contract, you can recover the call's arguments without any source.

The integer rules, from the ABI document:
- Arguments 1 to 6 go in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`. Further arguments go on the stack, the 7th at the lowest address. Floating-point arguments use `xmm0` to `xmm7` separately, so an `int` after a `double` is still in `rdi`.
- The result comes back in `rax` (and `rdx` for a second 8-byte part).
- **Callee-saved** registers (a function must restore them before returning): `rbx`, `rbp`, `r12` to `r15`. All others may be overwritten by any call, so the caller must save what it needs.
- The stack must be 16-byte aligned just before a `call`.
- The **red zone**: 128 bytes below `rsp` that signal and interrupt handlers must not touch, so a **leaf function** (one that calls nothing) can keep its locals there without moving `rsp`.
- For a call to a variadic function such as `printf`, `al` holds an upper bound on the number of vector registers used for arguments.

```
struct point { long x, y, z; };          /* 24 bytes: too big for registers */

long sum8(long a, long b, long c, long d, long e, long f, long g, long h) {
    return a + b + c + d + e + f + g + h;
}
struct point make_point(long x, long y, long z) {
    struct point p = { x, y, z };
    return p;
}
long caller(void) {
    return sum8(1, 2, 3, 4, 5, 6, 7, 8);
}
```
*abi.c, compiled with x86_64-linux-musl-gcc -O2 -fno-inline (GCC 14.2) so each function stays separate.*

```
0000000000000000 <sum8>:
   0:  add    rdi,rsi
   3:  add    rdi,rdx
   6:  add    rdi,rcx
   9:  add    rdi,r8
   c:  lea    rax,[rdi+r9*1]
  10:  add    rax,QWORD PTR [rsp+0x8]
  15:  add    rax,QWORD PTR [rsp+0x10]
  1a:  ret
0000000000000020 <make_point>:
  20:  mov    QWORD PTR [rdi],rsi
  23:  mov    rax,rdi
  26:  mov    QWORD PTR [rdi+0x8],rdx
  2a:  mov    QWORD PTR [rdi+0x10],rcx
  2e:  ret
0000000000000030 <caller>:
  30:  push   0x8
  32:  mov    r9d,0x6
  38:  mov    r8d,0x5
  3e:  mov    ecx,0x4
  43:  push   0x7
  45:  mov    edx,0x3
  4a:  mov    esi,0x2
  4f:  mov    edi,0x1
  54:  call   59 <caller+0x29>
            55: R_X86_64_PLT32  sum8-0x4
  59:  pop    rdx
  5a:  pop    rcx
  5b:  ret
```
*objdump -dr -M intel output (padding nops between functions omitted). The call target is not filled in yet: this is an unlinked object file, and the relocation line tells the linker to patch in sum8.*

**Animation: The stack when sum8 starts (8-byte slots, lowest address on the left)**
1. caller pushes 8 first, then 7, so 7 ends up at the lower address: the 7th argument always sits closest to the return address.
2. call pushes the return address. At sum8's first instruction rsp points at it, so the 7th argument is at rsp+0x8 and the 8th at rsp+0x10, exactly the two memory operands in sum8.
3. sum8 is a leaf function and needs no locals, so it never moves rsp. After ret, caller's two pops (into rdx and rcx, values ignored) are just a compact way to drop the 16 bytes it pushed.

`make_point` shows the rule for a large return value. A 24-byte struct does not fit in `rax` and `rdx`, so the ABI classifies it as MEMORY: the caller reserves space and passes its address as a **hidden first argument** in `rdi`. Every real argument shifts by one register: `x` arrives in `rsi`, `y` in `rdx`, `z` in `rcx`, and the function returns the hidden pointer in `rax`.

This trips up decompilers and people alike. If you see a function that writes through `rdi` and returns `rdi`, suspect a struct return, and expect the source to have one fewer parameter than the registers suggest.

> **warn:** Do not apply Windows habits to Linux binaries. On Windows the first argument is in `rcx`; on Linux and macOS `rcx` is the fourth. Misreading the convention shifts every argument by several positions and makes a correct analysis look nonsensical. Check the file format first: PE means Microsoft x64, ELF or Mach-O on x86-64 means System V.

**Quiz:** In a Linux x86-64 binary, a function is called after `mov rdi, rbx; mov esi, 0x100; mov rdx, r12`. What are its first three arguments?
A. rbx, 0x100 and r12, in that order
B. r12, 0x100 and rbx
C. Only 0x100; rdi is the return address
D. rcx, rdx and r8

*Answer:* A. rbx, 0x100 and r12, in that order. System V passes arguments 1, 2 and 3 in rdi, rsi and rdx. esi is the low half of rsi; writing it zero-extends into rsi.

**Quiz:** A function begins `mov QWORD PTR [rdi], rsi` and ends `mov rax, rdi; ret`. Its source most likely
A. takes no arguments
B. returns rsi
C. returns a large struct by value, with rdi as the hidden pointer to the caller's space
D. is a Windows function

*Answer:* C. returns a large struct by value, with rdi as the hidden pointer to the caller's space. Writing through rdi and returning rdi is the MEMORY-class return pattern: the caller passed the destination address as a hidden first argument.

**Predict:** A leaf function stores a local at `[rsp-0x10]` and never subtracts from rsp. Is that a bug?

*Answer:* No. It is using the red zone: the 128 bytes below rsp that the System V ABI reserves, so signal and interrupt handlers will not overwrite them. Only leaf functions can rely on it, because a call would push a return address into that area. The Windows x64 convention has no red zone.

## Lesson 5: ARM64 from zero: registers, loads, stores and branches

Apple Silicon Macs, most phones and many embedded devices run **ARM64**, also called **AArch64** (Arm's name for the 64-bit execution state of its architecture). The prereq course showed one ARM64 snippet; here you learn to read it properly.

Tiny example: `ldrb w3, [x0], #1` reads one byte from the address in `x0` into register `w3`, then adds 1 to `x0`. One instruction does what a C loop writes as `c = *p++`. ARM64 packs a lot into each instruction, but every instruction is exactly 4 bytes long (the addresses in any listing step by 4), which makes disassembly reliable: there is no ambiguity about where an instruction starts.

**Registers.** There are 31 general registers, `x0` to `x30`, each 64 bits. Writing `w0` uses the low 32 bits of `x0` (and clears the top half). Special names:
- `sp`: the stack pointer. `xzr` / `wzr`: reads as zero, writes are discarded.
- `x29`: the **frame pointer** (FP). `x30`: the **link register** (LR), which `bl` (branch with link) fills with the return address instead of pushing it on the stack.
- The program counter is not a general register; you see it only through branches and PC-relative addressing.

**Load/store architecture.** Arithmetic works only on registers. Memory is touched only by loads (`ldr`, `ldrb` byte, `ldrh` 16-bit, `ldp` pair) and stores (`str`, `strb`, `strh`, `stp`). Compare with x86, where `add rax, QWORD PTR [rsp+0x8]` reads memory inside an add.

The calling convention is Arm's [AAPCS64](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst) (Procedure Call Standard for the Arm 64-bit Architecture):
- `x0` to `x7`: integer arguments and results (floating-point ones use `v0` to `v7` separately). `x8`: the **indirect result location**, the address where a large returned struct should go (the job `rdi` did as a hidden argument on x86-64).
- `x9` to `x15`: scratch, may be clobbered by calls. `x16` and `x17` (IP0, IP1): scratch that the linker may use in PLT stubs and veneers (small trampolines for far calls).
- `x18`: the **platform register**, reserved on some systems.
- `x19` to `x28`: callee-saved. A function that uses them must save and restore them.

Our `abi.c` from the last lesson, compiled for ARM64, passes all eight `sum8` arguments in `x0` to `x7`, returns the struct through `x8` (`stp x0, x1, [x8]` then `str x2, [x8, #16]`), and `caller` ends with `b 0 <sum8>`: a plain branch, not a call, because the result of `sum8` is returned unchanged. That is a **tail call**: sum8 will return straight to caller's caller.

```
00000000004005a0 <main>:
  4005a0:  stp   x29, x30, [sp, #-32]!     ; save FP and LR, sp -= 32
  4005a4:  mov   x29, sp                   ; new frame pointer
  4005a8:  str   x19, [sp, #16]            ; save callee-saved x19
  4005ac:  cmp   w0, #0x1                  ; argc vs 1
  4005b0:  b.le  400610 <main+0x70>        ; no argument: use greeting
  4005b4:  ldr   x19, [x1, #8]             ; x19 = argv[1]
  4005b8:  mov   x0, x19
  4005bc:  bl    400580 <strlen@plt>
  4005c0:  cmp   w0, #0x0
  4005c4:  b.le  400620 <main+0x80>
  4005c8:  sub   w0, w0, #0x1              ; (the inlined checksum loop starts here)
  4005cc:  add   x4, x19, #0x1
  4005d0:  add   x4, x4, x0                ; x4 = end pointer
  4005d4:  mov   x0, x19
  4005d8:  mov   w2, #0x0                  ; sum = 0
  4005e0:  ldrb  w3, [x0], #1              ; w3 = *p++
  4005e4:  add   w2, w2, w3
  4005e8:  cmp   x0, x4
  4005ec:  b.ne  4005e0 <main+0x40>
  4005f0:  mov   x1, x19                   ; printf(fmt, s, sum)
  4005f4:  adrp  x0, 400000 <_init-0x520>
  4005f8:  add   x0, x0, #0x7e0            ; x0 = 0x4007e0, "%s -> %d\n"
  4005fc:  bl    400550 <printf@plt>
  ...
  400610:  adrp  x19, 400000 <_init-0x520>
  400614:  mov   x0, #0xf                  ; strlen("hello, reverser") = 15
  400618:  add   x19, x19, #0x7d0          ; x19 = "hello, reverser"
  40061c:  b     4005c8 <main+0x28>
```
*main from hello_arm64 (GCC 14.2 -O2), objdump output with our comments after the semicolons; a nop and the epilogue are omitted.*

Four ARM64 habits are visible here:
1. **Prologue with a pair store**: `stp x29, x30, [sp, #-32]!` stores two registers and moves `sp` down by 32 first (the `!` means pre-index: update the base register, then use it). The epilogue mirrors it with `ldp x29, x30, [sp], #32` (post-index).
2. **Addresses in two steps**: an instruction cannot hold a full 64-bit address, so `adrp x0, 400000` loads the address of the 4 KB page containing the target (relative to the current instruction's page), and `add x0, x0, #0x7e0` adds the offset inside that page. When you see `adrp` followed by `add` or `ldr`, combine them: here 0x400000 + 0x7e0 = 0x4007e0, the format string in `.rodata`.
3. **Compare and branch**: `cmp` sets flags; `b.le`, `b.ne`, `b.hi` (unsigned higher), `b.cs` (carry set, unsigned higher or same) read them. `cbz`/`cbnz` compare with zero and branch in one instruction.
4. **The compiler did your work**: `checksum` was inlined, and because `greeting` is a constant, `strlen` of it was computed at compile time: `mov x0, #0xf`.

In binaries from the wild you will also meet `paciasp` and `autiasp` (pointer authentication of the return address) and `bti c` (a landing pad for indirect branches) at function edges, a call to `__stack_chk_fail` when a stack canary check fails, and on x86-64 `endbr64` as the first instruction of a function.

**Animation: The checksum loop on ARM64, run on the 3 bytes of "Hi!"**
1. checksum(buf, 3), buf at an example address 0x5000 (listing simplified: nops removed, labels added). Arguments arrive in x0 and w1, as AAPCS64 says.
2. x2 becomes the moving pointer, w0 the sum, and x3 the end address: add x3, x2, w1, sxtw adds the sign-extended 32-bit length to the pointer.
3. ldrb with post-index loads 'H' (72) and advances x2 in the same instruction. The length register w1 is reused for the byte: it is no longer needed.
4. x2 is not yet at the end, so b.ne jumps back. The loop counts by pointer, not by index i: the decompiler will show a pointer loop too.
5. Second byte: 72 + 105 = 177.
6. Third byte: 177 + 33 = 210, and x2 now equals the end pointer.
7. The branch falls through and ret returns to the address in x30. The result is already in w0, the return register.

**Apple's variant.** Apple platforms follow AAPCS64 with documented [differences](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms): `x18` is reserved and must not be used, the frame pointer `x29` must always point to a valid frame record, and **variadic arguments go on the stack**, not in registers. The same `report(a, b)` that calls `printf("%d %d", a, b)` compiles very differently:

```
; Linux (GCC, AAPCS64): variadic ints go in registers, then a tail call
report:
   0:  mov   w2, w1
   4:  mov   w1, w0
   8:  adrp  x0, 0 <report>
   c:  add   x0, x0, #0x0
  10:  b     0 <printf>

; macOS (Apple clang, otool -tvV): variadic ints are stored to the stack
_report:
   0:  sub   sp, sp, #0x20
   4:  stp   x29, x30, [sp, #0x10]
   8:  add   x29, sp, #0x10
   c:  stp   x0, x1, [sp]          ; a and b written to stack slots
  10:  adrp  x0, 0 ; 0x0
  14:  add   x0, x0, #0x0
  18:  bl    0x18
  1c:  ldp   x29, x30, [sp, #0x10]
  20:  add   sp, sp, #0x20
  24:  ret
```
*Object files (otool addresses shortened), so call targets and page offsets are still 0 until linking. Mach-O symbols also gain a leading underscore: report becomes _report.*

**Quiz:** You see `adrp x1, 412000` then `ldr x1, [x1, #0x58]`. What does x1 hold afterwards?
A. The 8-byte value stored in memory at 0x412058, for example a GOT entry or a global pointer
B. The address 0x412058
C. The value 0x412000 + 0x58 shifted left by 12
D. The current program counter

*Answer:* A. The 8-byte value stored in memory at 0x412058, for example a GOT entry or a global pointer. adrp gives the page address 0x412000; ldr with offset #0x58 reads memory at 0x412058. With add instead of ldr, x1 would hold the address itself.

**Quiz:** An ARM64 function ends with `b some_function` instead of `bl some_function` followed by `ret`. What happened?
A. A bug: the return address is lost
B. A tail call: the compiler jumps to the callee, which will return directly to our caller using the unchanged x30
C. The function never returns
D. It is a Thumb instruction

*Answer:* B. A tail call: the compiler jumps to the callee, which will return directly to our caller using the unchanged x30. When a call's result is returned unchanged, the compiler can reuse the current return address. It saves a frame and an instruction, and it means the caller's frame never appears in a stack trace.

**Quiz:** Which register should you check for the address where an ARM64 function will write a 32-byte struct it returns?
A. x0
B. x30
C. x18
D. x8

*Answer:* D. x8. AAPCS64 reserves x8 as the indirect result location register. x0 to x7 carry ordinary arguments, x30 is the link register, and x18 is the platform register.

## Lesson 6: Compiler idioms: multiply to divide, tables and branchless code

Optimising compilers replace what you wrote with faster code that has the same result. The output looks strange until you know the handful of patterns, called **idioms**, that compilers reuse. Recognising them turns a screen of arithmetic back into one line of C.

Tiny example: `unsigned div10(unsigned x) { return x / 10; }` contains a division, but neither GCC build below divides. On ARM64 it loads the constant 0xcccccccd, multiplies, and shifts right by 35. This is an optimisation: compilers replace division by a constant with multiplication by a scaled reciprocal, which typical CPUs execute much faster than a divide.

```
unsigned div10(unsigned x)  { return x / 10; }
int      sdiv10(int x)      { return x / 10; }
unsigned mod7(unsigned x)   { return x % 7; }
int      maxi(int a, int b) { return a > b ? a : b; }

; ARM64 (GCC 14.2 -O2)                 ; x86-64 (GCC 14.2 -O2)
div10:  mov   w1, #0xcccd              div10:  mov    eax,edi
        movk  w1, #0xcccc, lsl #16             mov    edx,0xcccccccd
        umull x0, w0, w1                       imul   rax,rdx
        lsr   x0, x0, #35                      shr    rax,0x23
        ret                                    ret
sdiv10: mov   w1, #0x6667              sdiv10: movsxd rax,edi
        movk  w1, #0x6666, lsl #16             sar    edi,0x1f
        smull x1, w0, w1                       imul   rax,rax,0x66666667
        asr   x1, x1, #34                      sar    rax,0x22
        sub   w0, w1, w0, asr #31              sub    eax,edi
        ret                                    ret
mod7:   mov   w1, #0x7                 maxi:   cmp    esi,edi
        udiv  w1, w0, w1                       mov    eax,edi
        lsl   w2, w1, #3                       cmovge eax,esi
        sub   w1, w2, w1                       ret
        sub   w0, w0, w1
        ret
maxi:   cmp   w1, w0
        csel  w0, w1, w0, ge
        ret
```
*Real objdump output, rearranged side by side. mov plus movk builds a 32-bit constant 16 bits at a time; 0x23 = 35 and 0x22 = 34.*

**Why 0xcccccccd?** Let $m = \lceil 2^{35}/10 \rceil = 3435973837$ = 0xcccccccd. Then $x \cdot m / 2^{35}$ is $x/10$ plus a tiny error, and shifting right by 35 takes the floor. The compiler picks the shift so that the error can never push the result past the next integer for any 32-bit input. LLVM's [source code](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Support/DivisionByConstantInfo.cpp) notes that it computes these magic numbers with the method in chapter 10 of Henry S. Warren Jr.'s book *Hacker's Delight*. As a reverse engineer, you only need to undo it: divide $2^{s}$ by the constant and round.

$$
\left\lfloor \frac{x \cdot 3435973837}{2^{35}} \right\rfloor = \left\lfloor \frac{x}{10} \right\rfloor \quad \text{for all } 0 \le x < 2^{32}
$$
*10 x 3435973837 is 2 more than 2^35, so the multiplier overshoots 1/10 very slightly. Even in the worst case (largest x with remainder 9) the error stays below the next integer, as the script checks.*

```
m = 0xCCCCCCCD
print("m =", m, "  2**35 / 10 =", 2**35 / 10)
print("m * 10 - 2**35 =", m * 10 - 2**35)
for x in [0, 9, 10, 1234567, 4294967295]:
    print(f"x={x:>10}  (x*m)>>35 = {(x * m) >> 35:>9}   x//10 = {x // 10:>9}")
x = 4294967289                    # largest 32-bit x with x % 10 == 9
print("worst-case fraction:", x % 10 / 10 + x * 2 / (10 * 2**35))

$ python3 magic.py
m = 3435973837   2**35 / 10 = 3435973836.8
m * 10 - 2**35 = 2
x=         0  (x*m)>>35 =         0   x//10 =         0
x=         9  (x*m)>>35 =         0   x//10 =         0
x=        10  (x*m)>>35 =         1   x//10 =         1
x=   1234567  (x*m)>>35 =    123456   x//10 =    123456
x=4294967295  (x*m)>>35 = 429496729   x//10 = 429496729
worst-case fraction: 0.9249999999592546
```
*The fractional part never reaches 1, so the floor is always right.*

**Animation: div10 and sdiv10, step by step**
1. div10(1234567). mov loads the low 16 bits (0xcccd), movk keeps them and inserts 0xcccc into bits 16 to 31.
2. umull multiplies two unsigned 32-bit values into a 64-bit product: 1234567 x 3435973837.
3. Shifting right by 35 divides by 2^35 and drops the fraction: 123456, which is 1234567 / 10 rounded down.
4. sdiv10(-25). Signed division uses smull and an arithmetic shift (asr keeps the sign).
5. The shift rounds toward minus infinity: floor(-2.5) is -3. But C division truncates toward zero, so -25 / 10 must be -2.
6. The fix-up: w0 asr #31 is -1 for negative inputs and 0 otherwise, and subtracting it adds 1 only for negatives. That sub is the tell that the source divided a signed int.

Two more lessons from the same file. First, **the idiom depends on the target**: for `x % 7`, x86-64 GCC used a multiply-and-shift sequence, while ARM64 GCC simply used `udiv` (ARM64 has a hardware divide) and then computed $x - 7 \lfloor x/7 \rfloor$ with `lsl #3` and two subtractions ($8q - q = 7q$). Second, **branchless selects**: `a > b ? a : b` became `csel` (conditional select) on ARM64 and `cmovge` (conditional move) on x86-64. No jump at all, so a decompiler shows a ternary or a `max`.

**Switch statements** compile three ways, and the compiler chooses:
- **Lookup table**: when every case just returns a constant, the cases become an array in `.rodata`. Our `opcode_cost(op)` (six cases returning 11, 23, 37, 41, 59, 61) became `cmp w0, #0x5; b.hi default; ldr w0, [x1, w0, uxtw #2]`: bounds check, then load element `op` from a table of 4-byte ints (`uxtw #2` zero-extends the 32-bit `op` and multiplies it by 4).
- **Jump table**: when cases run different code, the table holds code addresses (on ARM64 and in position-independent x86-64 code, usually offsets added to a base address). On x86-64 our `run(op, arg)` became `cmp eax,0x5; ja default; jmp QWORD PTR [rax*8+table]`.
- **Compare tree**: for the very same `run` function, ARM64 GCC chose a chain of `cmp` and `b.eq` instead of a table.

The bounds check before a table load is the most important instruction to read: a missing or signed check in front of a table is a classic source of out-of-bounds reads.

**Animation: opcode_cost: a switch turned into a table in .rodata**
1. The six case values become six 4-byte entries. The code does not branch per case at all.
2. cmp w0, #0x5 then b.hi rejects op > 5. b.hi is an unsigned test, so a negative op (a huge unsigned value) is rejected too.
3. op = 3: ldr w0, [x1, w0, uxtw #2] loads from table + 3 x 4 = table + 12, giving 41. The decompiler may show this as an array read, not a switch.

> **tip:** Other idioms to expect: `memcpy`, `memset` and `strlen` of known sizes inlined as a few loads and stores; loops **unrolled** (body repeated) or **vectorised** with SIMD registers (`v0` to `v31` on ARM64, `xmm`/`ymm` on x86-64, as in the prereq's -O2 checksum); and `lea` used for plain arithmetic on x86-64.

**Quiz:** ARM64 code does `mov w1, #0xaaab; movk w1, #0xaaaa, lsl #16; umull x0, w0, w1; lsr x0, x0, #33`. What does it compute?
A. x multiplied by 0xaaaaaaab
B. x % 3
C. x / 3 for an unsigned 32-bit x
D. x / 33

*Answer:* C. x / 3 for an unsigned 32-bit x. 2^33 / 0xaaaaaaab = 8589934592 / 2863311531 is very close to 3, so the code divides by 3. Rule of thumb: magic constant m with shift s divides by about 2^s / m.

**Quiz:** A switch with six cases appears in the binary as a bounds check and a single `ldr w0, [x1, w0, uxtw #2]`. What do you conclude about the source?
A. The switch called six different functions
B. Each case returned a constant, so the compiler built a lookup table
C. The code is obfuscated
D. The switch had no default

*Answer:* B. Each case returned a constant, so the compiler built a lookup table. A data load (not an indirect branch) means the table holds values, not code addresses. A jump table ends in br/blr on ARM64 or jmp [table] on x86-64.

## Lesson 7: Recovering structs and types from offsets

Compiled code never mentions a struct. It only says "read one byte at pointer + 1" or "write 4 bytes at pointer + 0x14". **Type recovery** is the work of turning those offsets back into a struct definition, and it is what makes decompiler output readable.

Tiny example: if a function reads `*(byte *)(p + 1)`, copies `n` bytes to `p + 2`, and writes a 4-byte zero to `p + 0x14`, then `p` points to something with a byte at offset 1, a buffer starting at offset 2, and a 32-bit field at offset 20. Name them and the function explains itself.

Our test subject is a small config-file parser we wrote, `cfg.c`, built for ARM64 with `-O2 -fno-inline` and stripped. One function reads a record from a buffer into a struct. Here is Ghidra 12.2's decompiler output for it, exactly as printed: no names, no types, only offsets.

```
int FUN_00400940(undefined1 *param_1,ulong param_2,undefined1 *param_3)
{
  byte bVar1;
  if (param_2 < 2) {
    return -1;
  }
  *param_3 = *param_1;
  bVar1 = param_1[1];
  param_3[1] = bVar1;
  memcpy(param_3 + 2,param_1 + 2,(ulong)bVar1);
  *(undefined4 *)(param_3 + 0x14) = 0;
  return bVar1 + 2;
}
```
*Ghidra headless decompilation of the stripped cfg_v1. undefined1 and undefined4 are Ghidra's names for '1 byte (or 4 bytes) of unknown type'.*

Read it field by field:
- `*param_3 = *param_1`: offset 0 of the output receives the first input byte. A 1-byte field.
- `param_3[1] = bVar1`: offset 1 gets the second byte, and the same value is used as a length for `memcpy`. A 1-byte **length** field.
- `memcpy(param_3 + 2, param_1 + 2, len)`: a byte buffer starts at offset 2. Its size is not stated anywhere in this function.
- `*(undefined4 *)(param_3 + 0x14) = 0`: a 4-byte field at offset 20.
- Return value `len + 2`: how many input bytes were consumed.

What sits between offset 2 and offset 20? Probably the buffer. C's layout rules help: each field is placed at the next offset that is a multiple of its alignment (4 for a 32-bit int), so a buffer at offset 2 followed by an int at 20 suggests a buffer of 16 bytes (offsets 2 to 17) plus 2 bytes of padding. A `char name[18]` filling offsets 2 to 19 would fit too; the patched build's check against 16 settles it. The struct's total size is a multiple of its largest alignment: 24 bytes.

**Animation: Rebuilding struct record from the offsets, one byte per cell**
1. Offsets 0 and 1: two single bytes. The second one is also passed to memcpy as the length, so call it len.
2. Offset 2 onwards: the memcpy destination. Its end is not in this function; the next known field gives an upper bound.
3. Offset 20 (0x14): a 4-byte field written as zero. 4-byte alignment explains 2 padding bytes at 18 and 19 if the buffer is 16 bytes.
4. The hypothesis: struct { u8 type; u8 len; char name[16]; u8 pad[2]; u32 flags; }, 24 bytes. Now ask the security question: len can be up to 255 but name holds 16.

Next you teach the decompiler. In Ghidra you would open the Data Type Manager, create the structure and set the function's signature; the same steps can be scripted. We ran a 36-line Ghidra script that defines `struct record` with those fields, renames the function `parse_record`, and sets its parameters to `(byte *buf, ulong n, record *out)`. The script printed the struct's size as 24, matching our layout, and the decompiler re-ran with the new types. The output below is the patched build of the same program (lesson 15 compares the two builds).

```
int parse_record(byte *buf,ulong n,record *out)
{
  byte bVar1;
  int iVar2;
  uint uVar3;
  if (n < 2) {
    return -1;
  }
  out->type = *buf;
  bVar1 = buf[1];
  out->len = bVar1;
  uVar3 = (uint)bVar1;
  if ((bVar1 < 0x10 || uVar3 == 0x10) && ((ulong)uVar3 + 2 <= n)) {
    memcpy(out->name,buf + 2,(ulong)uVar3);
    out->flags = 0;
    iVar2 = uVar3 + 2;
  }
  else {
    iVar2 = -1;
  }
  return iVar2;
}
```
*Real Ghidra output after our script applied the struct and signature to the fixed build (cfg_v2).*

Two reading skills show up here. First, decompilers sometimes split one comparison into two: `bVar1 < 0x10 || uVar3 == 0x10` is simply `len <= 16`, because the ARM64 code used `b.hi` (unsigned higher) against 0x10. Second, **signedness comes from the instructions, not the decompiler's types**: `b.hi`, `b.cs`, `b.lo` are unsigned comparisons; `b.gt`, `b.ge`, `b.lt` are signed. A length check done with a signed comparison lets a negative value through, which the memory-safety course showed is how many overflows start.

**Arrays of structs** show up as a **stride**: the index multiplied by the struct size. With a 24-byte struct you will see an index multiplied by 24, often built from shifts and adds such as `(i << 4) + (i << 3)`.

**Quiz:** A loop reads `ldr x8, [x0, x9, lsl #3]` then `add x9, x9, #1`. What is the element size of the array at x0?
A. 8 bytes
B. 1 byte
C. 3 bytes
D. 9 bytes

*Answer:* A. 8 bytes. lsl #3 multiplies the index by 8, and the load fills the 64-bit x8, so each element is one 8-byte value (a pointer, a long, or a small struct read whole). In a scaled load the shift is log2 of the access size.

**Quiz:** The decompiler shows `if ((int)len < 0x20) memcpy(dst, src, len);` and the assembly uses `b.ge` after `cmp w2, #0x20`. Why does this matter?
A. b.ge is a signed comparison, so a negative len passes the check and then becomes a huge size_t in memcpy
B. It does not; signed and unsigned compares are the same
C. b.ge means the copy never happens
D. Because 0x20 is a pointer

*Answer:* A. b.ge is a signed comparison, so a negative len passes the check and then becomes a huge size_t in memcpy. A signed check lets negative values through; memcpy's size parameter is unsigned, so -1 becomes the maximum value. Confirm signedness in the branch instruction, then fix the decompiler's types to match.

## Lesson 8: C++ binaries: name mangling, vtables and RTTI

C++ adds three things you will see in every C++ binary: **mangled names** (function names with their namespace and parameter types encoded, so overloads do not collide), **vtables** (tables of function pointers that make virtual calls work), and **RTTI** (run-time type information, which supports `dynamic_cast` and `typeid`). Outside Windows, all three usually follow the [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), which was originally written for Intel's Itanium processor and is now a generic specification meant for a variety of platforms; GCC on Linux follows it, as our build shows.

Tiny example: `_ZNK3geo4Rect4areaEv` is the mangled name of `geo::Rect::area() const`. Every piece is there: `N...E` brackets a nested name, `K` marks a const method, each name is prefixed by its length (`3geo`, `4Rect`, `4area`), and `v` means the parameter list is void.

```
namespace geo {
struct Shape {
    virtual ~Shape() {}
    virtual long area() const = 0;
    virtual const char *name() const { return "shape"; }
};
struct Rect : Shape {
    long w, h;
    Rect(long w, long h) : w(w), h(h) {}
    long area() const override { return w * h; }
    const char *name() const override { return "rect"; }
};
struct Square : Rect {
    explicit Square(long s) : Rect(s, s) {}
    const char *name() const override { return "square"; }
};
long total(const Shape *const *shapes, int n) {
    long t = 0;
    for (int i = 0; i < n; i++) t += shapes[i]->area();
    return t;
}
}
```
*shapes.cpp (main omitted), compiled with aarch64-linux-musl-g++ 14.2 -O2 -fno-inline.*

```
$ aarch64-linux-musl-nm shapes | grep geo            (selection)
0000000000400a80 W _ZN3geo4RectC1Ell
0000000000400900 T _ZN3geo5totalEPKPKNS_5ShapeEi
00000000004009a0 W _ZNK3geo4Rect4areaEv
0000000000400b70 V _ZTVN3geo4RectE
0000000000400b30 V _ZTIN3geo4RectE
0000000000400b20 V _ZTSN3geo4RectE
$ aarch64-linux-musl-nm -C shapes | grep geo         (same lines, demangled)
0000000000400a80 W geo::Rect::Rect(long, long)
0000000000400900 T geo::total(geo::Shape const* const*, int)
00000000004009a0 W geo::Rect::area() const
0000000000400b70 V vtable for geo::Rect
0000000000400b30 V typeinfo for geo::Rect
0000000000400b20 V typeinfo name for geo::Rect
```
*-C (or c++filt) demangles. _ZTV is a vtable, _ZTI a typeinfo object, _ZTS a typeinfo name string. C1 is the complete-object constructor; D0, D1 and D2 are destructors.*

**How a virtual call works.** Every object of a class with virtual functions starts with a hidden pointer, the **vptr**, to its class's vtable. The Itanium ABI lays a vtable out as: an **offset-to-top** (0 for simple classes; used to find the start of the full object from a base subobject), a pointer to the **typeinfo** object, then one pointer per virtual function. The vptr points just past the first two entries, at the first function pointer (the ABI calls that spot the **address point**).

So in `Rect`, the object is 24 bytes: vptr at offset 0, `w` at 8, `h` at 16. The constructor's first job is to store the vptr: `Rect::Rect` does `adrp x3, 400000; add x3, x3, #0xb80; stp x3, x1, [x0]`, storing 0x400b80 (the vtable at 0x400b70 plus 16) and `w` together. `Square`'s constructor calls `Rect`'s, then overwrites the vptr with 0x400bb0, its own vtable plus 16. That overwrite is how you spot inheritance in a stripped binary.

**Animation: From an object to the code a virtual call runs**
1. A Square object in memory: vptr, then w and h inherited from Rect. The vptr was set last by Square's constructor.
2. The vptr points into Square's vtable at 0x400bb0, past offset-to-top (0) and the typeinfo pointer. Slots: two destructors, then area, then name.
3. Slot 2 (byte offset 16 from the vptr target) holds area. Square did not override it, so the slot points to Rect::area at 0x4009a0, shared with Rect's vtable.
4. Slot 3 holds Square::name at 0x400a00: an override replaces just that slot. RTTI's typeinfo name string N3geo6SquareE survives stripping, so class names leak even from stripped binaries.

```
  400944:  ldr   x0, [x19]          ; x0 = shapes[i]         (object pointer)
  400948:  ldr   x1, [x0]           ; x1 = object->vptr
  40094c:  ldr   x1, [x1, #16]      ; x1 = vtable slot 2      (area)
  400950:  cmp   x1, x22            ; is it Rect::area (x22 = 0x4009a0)?
  400954:  b.eq  400930             ;   yes: direct call bl Rect::area
  400958:  blr   x1                 ;   no: indirect call through the slot
```
*From geo::total. The load-load-load-blr chain is the virtual call pattern. The cmp and b.eq are GCC's speculative devirtualisation: it guesses the common target and calls it directly.*

Ghidra's decompiler renders that loop as `(**(code **)(*(long *)*param_1 + 0x10))()` with a special case for `== _ZNK3geo4Rect4areaEv`. Two lessons: the `+ 0x10` is the vtable slot (16 / 8 = slot 2), and the call shows **no arguments** even though `x0` carries the object pointer (`this`) into `area`. The decompiler did not know the slot's signature. Defining a vtable struct whose slot 2 is a function pointer taking `Shape *` fixes both the name and the missing argument.

**MSVC is different.** Windows C++ compiled by Microsoft's compiler uses Microsoft's own mangling (names start with `?`) and its own RTTI structures, so the Itanium rules above do not apply to most Windows binaries. Ghidra ships demanglers for both schemes (its GnuDemangler and MicrosoftDemangler modules).

> **warn:** RTTI is useful evidence, not proof. Typeinfo name strings like `N3geo4RectE` survive stripping, and the vtables they point to let you list every polymorphic class and its virtual methods. But builds can disable RTTI (`-fno-rtti`), and malware authors can pick misleading class names. Confirm with constructors (which store the vptr) and with the code itself.

**Quiz:** A stripped C++ binary has a function that stores 0x5130 + 16 at [x0], then later another function calls it and stores 0x5190 + 16 at [x0]. What is the likely relationship?
A. Two unrelated classes
B. A memory corruption bug
C. Both are destructors
D. The second is a derived class constructor that calls the base constructor and then installs its own vtable

*Answer:* D. The second is a derived class constructor that calls the base constructor and then installs its own vtable. Constructors set the vptr. A derived constructor runs the base constructor (which sets the base vptr) and then overwrites the vptr with the derived class's vtable.

**Quiz:** In `ldr x1, [x0]; ldr x1, [x1, #24]; blr x1`, which virtual function is being called?
A. The first virtual function in the class
B. The typeinfo
C. The fourth function-pointer slot after the vtable's address point (24 / 8 = index 3)
D. The offset-to-top

*Answer:* C. The fourth function-pointer slot after the vtable's address point (24 / 8 = index 3). The vptr points at the first function pointer, so offset 24 is index 3 (0-based). In our classes index 0 and 1 are the two destructors, 2 is area and 3 is name.

## Lesson 9: Rust binaries: mangled paths, slices and panics

Rust compiles through LLVM to ordinary machine code, but its binaries have a recognisable shape: large (the standard library is linked in), full of bounds checks, and carrying panic messages with source file paths. Malware analysts now meet them regularly, since ransomware such as BlackCat was written in Rust.

Tiny example: `scores[i] * 2` in Rust is not one load. The compiler first checks `i < scores.len()`, and if the check fails it calls a panic routine with the index, the length and the source location `main.rs:6:5`. That location is stored in the binary, and it survives stripping.

**Case: BlackCat, ransomware in Rust (2021 to 2022).** Kaspersky's GReAT (Global Research and Analysis Team) wrote in [A Bad Luck BlackCat](https://securelist.com/a-bad-luck-blackcat/106254/) (April 2022) that the group, also called ALPHV, began advertising its ransomware-as-a-service on a Russian underground forum in early December 2021, and that "one of the biggest differences from other ransomware actors is that BlackCat malware is written in Rust". Because Rust cross-compiles easily, both Windows and Linux samples appeared. The sample they analysed was a 2.94 MB 32-bit Windows executable; they noted that Rust's safety checks, allocations and string handling make disassembly harder, and that applying Rust standard library function signatures in IDA or Ghidra makes full static analysis possible. The joint CISA, FBI and HHS (US Department of Health and Human Services) advisory [AA23-353A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-353a), updated in February 2024, reported that the healthcare sector had been the group's most common victim since mid-December 2023.

```
use std::env;
use std::hint::black_box;

#[inline(never)]
pub fn pick(scores: &[u32], i: usize) -> u32 {
    scores[i] * 2
}

#[inline(never)]
pub fn checksum(data: &[u8]) -> u32 {
    data.iter().map(|&b| b as u32).sum()
}

fn main() {
    let arg = env::args().nth(1).unwrap_or_else(|| String::from("hello, reverser"));
    let scores = [10u32, 20, 30];
    let i = arg.len() % 4;
    println!("{} {}", checksum(arg.as_bytes()), pick(black_box(&scores), black_box(i)));
}
```
*main.rs, built with rustc 1.90 -O for aarch64-unknown-linux-musl. black_box stops the optimiser from proving i is in range, so the bounds check stays.*

```
$ ls -l rmain rmain_stripped
-rwxr-xr-x  4165128  rmain            # static, with symbols and debug info
-rwxr-xr-x   462888  rmain_stripped
$ aarch64-linux-musl-nm rmain | grep -E "4pick|8checksum"
000000000040494c t _ZN4main4pick17hc4b164e0396f6dd4E
000000000040497c t _ZN4main8checksum17h9e9d8d91fe373039E
$ aarch64-linux-musl-nm rmain_v0 | grep -E "4pick|8checksum"      # -C symbol-mangling-version=v0
000000000040494c t _RNvCsiTHC7ExSeJm_4main4pick
000000000040497c t _RNvCsiTHC7ExSeJm_4main8checksum
$ aarch64-linux-musl-strings -n 6 rmain_stripped | grep -c "\.rs"
118
$ aarch64-linux-musl-strings -n 6 rmain_stripped | grep "/rustc/" | head -1
/rustc/1159e78c4747b02ef996e55082b704c09b970588/library/alloc/src/boxed/convert.rs
```
*Real output. The /rustc/<hash> path names the exact compiler commit (1159e78c4 is rustc 1.90.0).*

**Two mangling schemes.** The legacy scheme reuses C++'s `_ZN...E` form and appends `17h` plus a 16-hex-digit hash: `_ZN4main4pick17hc4b...E` is `main::pick`. The newer **v0** scheme starts with `_R` and encodes Rust paths, generics and crates properly: `_RNvCsiTHC7ExSeJm_4main4pick` reads as N (nested path) v (value namespace) inside C (crate root `main`, with disambiguator `siTHC7ExSeJm_`), then `4pick`. The [rustc book](https://doc.rust-lang.org/rustc/symbol-mangling/index.html) now describes v0 as the stable scheme, and the [release notes](https://github.com/rust-lang/rust/blob/master/RELEASES.md) record that Rust 1.97.0 (July 2026) made it the default. Expect both forms in the wild, depending on the toolchain that built a sample.

**What stripping leaves.** Our stripped binary has no function names, yet `strings` finds 118 `.rs` paths: panic locations from the standard library and our own `main.rs`, plus the compiler commit hash. Builds can shorten such paths with rustc's `--remap-path-prefix`, but the panic messages themselves remain.

```
000000000040494c <_ZN4main4pick17hc4b164e0396f6dd4E>:
  40494c:  cmp   x2, x1              ; i (x2) vs len (x1)
  404950:  b.cs  404960              ; unsigned i >= len: panic path
  404954:  ldr   w8, [x0, x2, lsl #2]; scores[i], 4-byte elements
  404958:  lsl   w0, w8, #1          ; * 2
  40495c:  ret
  404960:  stp   x29, x30, [sp, #-16]!
  404964:  mov   x29, sp
  404968:  adrp  x8, 46d000
  40496c:  add   x8, x8, #0x6a8      ; x8 = 0x46d6a8, a Location struct
  404970:  mov   x0, x2              ; arg 1: the index
  404974:  mov   x2, x8              ; arg 3: &Location (x1 is still len)
  404978:  bl    404258 <_ZN4core9panicking18panic_bounds_check17ha8ef3f7660e030b3E>
```
*pick: a slice arrives as two registers, pointer in x0 and length in x1, then i in x2. Comments are ours.*

**Animation: The slice and the panic Location, decoded from the binary**
1. A Rust slice &[u32] is a fat pointer: two machine words, data pointer and element count. It travels in two registers, x0 and x1.
2. The bounds check compares i with len using b.cs, an unsigned test, so it also rejects any value that would be negative if viewed as signed.
3. At 0x46d6a8 the panic Location: a pointer to the file name (0x44c121), its length 7 ("main.rs" is not NUL-terminated), line 6 and column 5.
4. Line 6, column 5 of main.rs is exactly the expression that indexes scores[i] and doubles it. Even stripped, each bounds check points the analyst at a source location.

```
$ aarch64-linux-musl-objdump -s --start-address=0x46d6a8 --stop-address=0x46d6c0 rmain
 46d6a8 21c14400 00000000 07000000 00000000  !.D.............
 46d6b8 06000000 05000000                    ........
```
*Little-endian words: 0x0044c121 (file name pointer), 7 (length), then the 32-bit line 6 and column 5.*

More Rust fingerprints:
- **Strings without NUL bytes**: Rust strings are (pointer, length) pairs, so string data is packed back to back. `strings` output runs messages together, such as `RefCell already mutably borrowedindex out of bounds: the len is`.
- **Monomorphisation**: generic code is compiled once per concrete type, so the same logic appears many times with small differences.
- **Vectorised iterators**: our one-line `checksum` became a SIMD loop with `ldp q16, q17` and `uaddw` instructions handling 32 bytes per step, plus scalar tails: 77 instructions in all.
- **Calling convention**: Rust functions use Rust's own calling convention, which Ghidra labels `__rustcall` on x86 (its Rust extension defines it only there, not for our ARM64 builds). Do not assume arguments match the source order exactly.

Ghidra 12.2 demangles Rust names and printed `pick` as: `if (param_2 <= param_3) { core::panicking::panic_bounds_check(param_3, param_2, &PTR_s_main_rs_0046d6a8); }` followed by the load. Read that as: if len <= i, panic; the pointer is the Location.

> **key:** In Rust binaries, follow the panics. Every `panic_bounds_check`, `unwrap` failure and `expect` message carries a source location or message string. Even when symbols are stripped, cross-references to those strings map functions back to files and lines in the original crate.

**Quiz:** In a stripped Rust binary, a function compares x2 with x1 and on `b.cs` calls a routine that takes x2, x1 and a pointer into .data.rel.ro. What source construct is this?
A. A string comparison
B. Indexing a slice: the bounds check calls panic_bounds_check with index, length and a Location
C. A heap allocation
D. Integer division

*Answer:* B. Indexing a slice: the bounds check calls panic_bounds_check with index, length and a Location. Rust inserts a bounds check for slice indexing. The panic routine receives the index, the length and a pointer to the static Location (file, line, column).

**Quiz:** Why do `strings` results from Rust and Go binaries often look like several messages glued together?
A. They are encrypted
B. strings is buggy on ARM64
C. The compiler compresses them
D. Their strings are stored as (pointer, length) pairs without NUL terminators, so the data is packed back to back

*Answer:* D. Their strings are stored as (pointer, length) pairs without NUL terminators, so the data is packed back to back. C strings end in a 0 byte, which is what `strings` uses to split them. Rust and Go store a length instead, so you need the code's (pointer, length) references to know where each string ends.

## Lesson 10: Go binaries: the runtime, stack checks and pclntab

Go programs carry their own runtime (scheduler, garbage collector, goroutine stacks), and our build is statically linked, so a tiny program becomes a binary of more than a megabyte. In exchange, Go leaves rich metadata that survives stripping. Intezer, a malware analysis company, reported in [Year of the Gopher](https://www.intezer.com/blog/research/year-of-the-gopher-2020-go-malware-round-up/) (February 2021) an increase of almost 2000% in new malware written in Go over a few years, used by both nation-state and criminal groups, and noted that one Go code base can target several operating systems.

Tiny example: our 30-line Go program, stripped with `-ldflags="-s -w"`, has no symbol table, yet `strings` on it prints `main.checksum` and `main.greet`, and `go version -m` prints the Go version and build settings.

```
package main

import ("fmt"; "os")

//go:noinline
func checksum(data []byte) uint32 {
	var sum uint32
	for _, b := range data { sum += uint32(b) }
	return sum
}

//go:noinline
func greet(name string, times int) string {
	out := ""
	for i := 0; i < times; i++ { out += "hi " + name + "; " }
	return out
}

func main() {
	name := "reverser"
	if len(os.Args) > 1 { name = os.Args[1] }
	fmt.Println(checksum([]byte(name)), greet(name, 2))
}
```
*main.go (layout compressed), built with Go 1.24.2 for linux/arm64. Run natively, it prints: 878 hi reverser; hi reverser;*

```
$ GOOS=linux GOARCH=arm64 go build -ldflags="-s -w" -o greeter_stripped .
$ ls -l greeter greeter_stripped
-rwxr-xr-x  2184454 greeter
-rwxr-xr-x  1441976 greeter_stripped
$ aarch64-linux-musl-nm greeter_stripped
aarch64-linux-musl-nm: greeter_stripped: no symbols
$ strings greeter_stripped | grep -E "^main\."
main.checksum
main.greet
main.main
$ go version -m greeter_stripped
greeter_stripped: go1.24.2
	path	example.com/greeter
	build	-ldflags="-s -w"
	build	CGO_ENABLED=0
	build	GOARCH=arm64
	build	GOOS=linux
```
*Real output (go version -m trimmed). -s omits the symbol table and debug info; the function names still come from pclntab.*

**Why the names survive.** Go's runtime needs to map any program counter back to a function, file and line: for stack traces when a program panics, and for [runtime.FuncForPC](https://pkg.go.dev/runtime#FuncForPC), which returns the function containing a given program counter. That data lives in the **pclntab** (program counter to line number table) section, `.gopclntab`. The linker's `-s` flag omits "the symbol table and debug information" ([cmd/link](https://pkg.go.dev/cmd/link)) but cannot remove what the running program needs. The runtime's `pcHeader` (in runtime/symtab.go) starts with the magic 0xFFFFFFF1, the value used since Go 1.20 (older versions used 0xFFFFFFFB for Go 1.2 to 1.15, 0xFFFFFFFA for 1.16 and 1.17, and 0xFFFFFFF0 for 1.18 and 1.19); in our binary its next fields give an instruction size of 4, a pointer size of 8 and **1780 functions**. Ghidra reads this table and names every function, even listing the source file and line.

The **build info** blob (found by its marker `\xff Go buildinf:`) records the module path, dependencies with versions, and build flags, which is how `go version -m` works on a stripped file. For defenders that is an SBOM (software bill of materials) for free: you can list a suspicious Go binary's dependencies without any reversing.

```
000000000009fe00 <main.greet>:
   9fe00:  ldr   x16, [x28, #16]     ; x28 = current goroutine g; +16 = g.stackguard0
   9fe04:  cmp   sp, x16
   9fe08:  b.ls  9fe94               ; stack too small: grow it first
   9fe0c:  str   x30, [sp, #-96]!    ; normal prologue
   ...
   9fe94:  stp   x0, x1, [sp, #8]    ; spill the arguments (name.ptr, name.len)
   9fe98:  str   x2, [sp, #24]       ; and times
   9fe9c:  mov   x3, x30
   9fea0:  bl    7bf80 <runtime.morestack_noctxt.abi0>
   9fea4:  ldp   x0, x1, [sp, #8]    ; reload arguments
   9fea8:  ldr   x2, [sp, #24]
   9feac:  b     9fe00 <main.greet>  ; and start the function again
```
*The stack-growth check that begins almost every Go function, from the unstripped build. Comments are ours.*

**Animation: Go's function prologue: check the stack, grow it, retry**
1. (Listing simplified.) On arm64 Go keeps the current goroutine's g struct in x28. The runtime source says g starts with stack {lo, hi} (16 bytes), so offset 16 is stackguard0, the guard value the stack pointer must stay above.
2. Goroutine stacks start small and grow on demand. If sp is above the guard, the function proceeds normally.
3. Otherwise it spills its register arguments to the caller's spill area and calls runtime.morestack_noctxt, which allocates a bigger stack and copies the old one.
4. Then it reloads the arguments and jumps back to the first instruction. The same function runs again, now with room. Decompilers often show this as a strange loop at the top.

**Go's register ABI.** Since Go 1.17 (amd64) and Go 1.18 (arm64), Go functions pass arguments in registers under the internal register-based ABI, ABIInternal. Older binaries, including much of the Go malware of 2020, pass every argument on the stack. The [ABI document](https://github.com/golang/go/blob/master/src/cmd/compile/abi-internal.md) lists, for arm64, integer arguments and results in R0 to R15, R28 as the current goroutine and R26 as the closure context; for amd64, RAX, RBX, RCX, RDI, RSI, R8, R9, R10 and R11. So `greet(name string, times int)` receives the string as two registers (pointer in x0, length in x1) and `times` in x2, and returns a string in x0 and x1. A **string** is a two-word struct `{ptr, len}` and a **slice** is three words `{ptr, len, cap}`, as the runtime source defines them.

Inside `greet`, `out += "hi " + name + "; "` joins four strings (out, "hi ", name and "; "), so it became a call to `runtime.concatstring4` with the constants passed as (address, length) pairs: (0xc1acd, 3) for "hi " and (0xc1a93, 2) for "; ". At those addresses the bytes sit in the middle of unrelated text, with no terminator.

> **warn:** Go binaries leak build paths unless built with `-trimpath`. Our stripped build contained the full path of the source directory on the build machine (shown here shortened: `.../lab/gosrc/main.go`); rebuilt with `-trimpath`, it says `example.com/greeter/main.go`. In malware, such paths have revealed usernames and project names. For your own releases, `go build -trimpath` removes them ([cmd/go](https://pkg.go.dev/cmd/go)).

**Quiz:** A stripped ELF binary has a section named .gopclntab and almost every function begins by loading from [x28, #16] and comparing with sp. What is it, and what should you try first?
A. A Go binary; recover function names and file/line info from pclntab (Ghidra does this) and read the build info with go version -m
B. A Rust binary; run c++filt
C. A packed binary; compute entropy
D. A C++ binary with RTTI

*Answer:* A. A Go binary; recover function names and file/line info from pclntab (Ghidra does this) and read the build info with go version -m. x28 is the goroutine register on arm64 and the load is the stack-guard check. pclntab and buildinfo give names, source files and dependencies even after -s -w.

**Quiz:** Why can't `-ldflags="-s -w"` remove function names from a Go binary?
A. It is a linker bug
B. Go encrypts names
C. The runtime itself reads pclntab while running, for panic stack traces and FuncForPC, so the names in it must stay
D. Because Go binaries are dynamically linked

*Answer:* C. The runtime itself reads pclntab while running, for panic stack traces and FuncForPC, so the names in it must stay. -s removes the ELF symbol table and debug info, which only tools use. pclntab is data the program itself reads while running.

## Lesson 11: Reading decompiler output critically

The prereq course said: trust the decompiler for orientation, confirm in assembly. Now you have seen enough real output to know *where* it goes wrong. A decompiler is a pipeline of guesses, and each guess can fail in a predictable way.

Tiny example: Ghidra decompiled our hello `main` as `undefined8 main(int param_1, long param_2)`, with `__s = *(char **)(param_2 + 8)`. That is `argv[1]`, but the decompiler typed `argv` as a `long` and wrote the index as a byte offset. Nothing is wrong; it is just unfinished until you retype `param_2` as `char **`.

**Animation: Inside a decompiler, and what each stage can lose**
1. Bytes are decoded by a processor specification. Ghidra describes each CPU in SLEIGH, its language for instruction sets, so one decompiler serves ARM, x86, MIPS and more.
2. Each instruction is translated to p-code, Ghidra's small intermediate language of loads, stores and arithmetic. Flow analysis finds blocks and functions; unreached code is never decoded.
3. Data-flow analysis merges registers and stack slots into variables. The calling convention decides which registers are parameters; guess the convention wrong and the parameters are wrong.
4. Types are propagated from known signatures (imports like strlen, printf) outward. Unknown memory becomes undefined1, undefined4 or long.
5. Finally control flow is structured into if, while and goto, and C is printed. Your edits (names, types, signatures) feed back in and the whole pipeline reruns.

The failure modes we hit in this course's own binaries, all from real Ghidra 12.2 runs:
1. **Functions not found.** In stripped `hello_arm64`, the unused out-of-line `checksum` never appeared; in the stripped static build 11 of 76 functions were missing.
2. **main not identified.** In stripped ARM64 `hello`, main was `FUN_004005a0`. In the 32-bit ARM web server from lesson 14, Ghidra never found main at all: the startup stub passes its address to `__libc_start_main` as a constant (`DAT_000103d0` = 0x102fc), so we defined the function there ourselves.
3. **Lost arguments.** The C++ virtual call in lesson 8 showed `area()` with no `this` argument.

Three more from the same runs:
4. **Compiler-inserted machinery shown as code.** Go's stack-growth retry became a `for` loop over `register0x00000008` at the top of `main.greet`.
5. **Unresolved indirect jumps.** For a startup routine in the ARM server, Ghidra printed `WARNING: Could not recover jumptable ... Too many branches` and treated the jump as a call.
6. **Names from the tool, not the source.** The sum in hello's main was called `param2`, most likely from the call-site signature Ghidra's "Variadic Function Signature Override" analyzer built for `printf`.

Two more to expect in embedded code: on 32-bit ARM a branch target with the low bit set means Thumb code, which decodes as garbage if read as ARM; on MIPS the instruction after a branch (the delay slot) runs before the branch takes effect.

```
undefined4 FUN_000102fc(int param_1,int param_2)
{
  int iVar1;
  char *__s;
  if (param_1 < 3) {
    puts(DAT_00010370);
    return 2;
  }
  iVar1 = strcmp(*(char **)(param_2 + 4),DAT_00010360);
  if (iVar1 == 0) {
    iVar1 = strcmp(*(char **)(param_2 + 8),DAT_00010368);
    ...
```
*Ghidra output for the toy ARM32 web server's main once we created the function at 0x102fc. Strings appear as DAT_ pointers: 32-bit ARM loads addresses from literal pools, constants stored next to the code.*

A habit that catches most of these: **read the warnings and the edges**. Ghidra prints `WARNING:` comments for unreachable blocks it removed, jump tables it could not recover, and calling conventions it guessed. Check function boundaries against the disassembly, especially after a call to a function that never returns (a decompiler that does not know `exit` or `panic` never returns will glue the next function onto this one). And remember that pointer arithmetic is shown in bytes when the type is unknown: `param_2 + 8` on a 64-bit `char **` is index 1, but on a 32-bit one (as in the ARM server) `param_2 + 4` is index 1.

> **key:** A decompiler's output is a hypothesis built from guesses about functions, conventions and types. Each fix you make (define a function, set a signature, apply a struct) removes a guess, and the output improves everywhere that information flows.

**Quiz:** Ghidra shows `lVar2 = _ZNK3geo4Rect4areaEv();` with no arguments, but the assembly loads x0 with the object pointer just before the call. What should you do?
A. Trust the decompiler: area takes no arguments
B. Switch to x86-64 syntax
C. Fix the callee's signature (a this pointer in x0) so the decompiler shows the argument
D. Delete the call

*Answer:* C. Fix the callee's signature (a this pointer in x0) so the decompiler shows the argument. Calling-convention and signature guesses decide which registers count as arguments. The assembly is the ground truth; setting the signature makes the decompiler agree with it.

**Quiz:** In a 32-bit ARM binary the decompiler shows `strcmp(*(char **)(param_2 + 8), DAT_00010368)` in main. What is `*(char **)(param_2 + 8)`?
A. argv[8]
B. argv[2], because pointers are 4 bytes on 32-bit ARM
C. argc + 8
D. The 8th character of argv[0]

*Answer:* B. argv[2], because pointers are 4 bytes on 32-bit ARM. With an unknown type the decompiler prints byte offsets. 8 bytes into an array of 4-byte pointers is index 2.

## Lesson 12: Automating Ghidra: headless analysis and scripts

Clicking through one binary is fine; comparing twenty firmware versions or checking every `memcpy` in a large program is not. Ghidra can run without its graphical interface (**headless**) and run scripts written in Java or Python against each program. Every Ghidra output in this course came from that mode.

Tiny example: the question "which calls to `memcpy` use a length that is not a constant?" is a good first filter for overflow bugs. A 20-line script answers it for any binary in a few seconds.

```
$ export JAVA_HOME=/opt/homebrew/opt/openjdk          # Ghidra 12.2 needs Java 25
$ ghidra_12.2_PUBLIC/support/analyzeHeadless ./proj tmp \
      -import lab/hello_static_stripped \
      -scriptPath ./scripts -postScript ListFuncs.java \
      -deleteProject
...
INFO  ListFuncs.java> functions=65 unnamed(FUN_)=64 (GhidraScript)
```
*analyzeHeadless creates a temporary project, imports the file, runs auto-analysis, runs the script, and deletes the project. Output trimmed to the script's line.*

```
// ListFuncs.java: count functions and how many lack a real name.
import ghidra.app.script.GhidraScript;
import ghidra.program.model.listing.*;

public class ListFuncs extends GhidraScript {
    @Override
    public void run() throws Exception {
        int total = 0, unnamed = 0;
        for (Function f : currentProgram.getFunctionManager().getFunctions(true)) {
            total++;
            if (f.getName().startsWith("FUN_")) unnamed++;
        }
        println("functions=" + total + " unnamed(FUN_)=" + unnamed);
    }
}
```
*A Ghidra script is a class extending GhidraScript; currentProgram is the analysed binary.*

Ghidra 12.2 also runs scripts in native CPython 3 through **PyGhidra** (the [PyGhidra README](https://github.com/NationalSecurityAgency/ghidra/blob/master/Ghidra/Features/PyGhidra/README.md) describes the plugin and Python library). We installed its bundled Python package into a virtual environment inside our scratch folder, so nothing was installed system-wide. The script below uses the decompiler's intermediate form rather than text: for each call site of `memcpy`, it reads the call's p-code operation and checks whether input 3 (the length; input 0 is the call target) is a constant.

```
# find_copies.py: list every call to memcpy and whether its length is constant.
# @runtime PyGhidra
from ghidra.app.decompiler import DecompInterface
from ghidra.program.model.pcode import PcodeOp

ifc = DecompInterface()
ifc.openProgram(currentProgram)
memcpy = [f for f in currentProgram.getFunctionManager().getFunctions(True)
          if f.getName() == "memcpy" and f.isThunk()][0]
for ref in getReferencesTo(memcpy.getEntryPoint()):
    site = ref.getFromAddress()
    func = getFunctionContaining(site)
    if func is None:
        continue
    high = ifc.decompileFunction(func, 60, monitor).getHighFunction()
    for op in high.getPcodeOps(site):
        if op.getOpcode() == PcodeOp.CALL:
            length = op.getInput(3)        # input 0 is the call target
            kind = "constant" if length.isConstant() else "VARIABLE"
            print(f"{func.getName()} @ {site}: memcpy length is {kind}")

$ python -c "import pyghidra; pyghidra.run_script('cfg_v1', 'find_copies.py')"   (simplified)
FUN_00400940 @ 00400978: memcpy length is VARIABLE
```
*Run against the stripped cfg_v1 parser. The 4-byte memcpy in check_header does not appear: the compiler turned it into a plain load.*

**Animation: One headless run, from command line to report**
1. The analyst starts analyzeHeadless with a project folder, the file to import and the script to run afterwards.
2. Ghidra picks a loader from the file's magic (ELF, Mach-O, PE, raw) and a language (here AARCH64, little-endian).
3. Auto-analysis runs the analyzers: disassembly from the entry point, function discovery, references, demangling, DWARF import if present, Go and Rust support.
4. The post-script runs with the analysed program as currentProgram. It can query anything the GUI shows, and change names and types.
5. The script prints its findings; -deleteProject throws the project away. Wrap this in a loop over files and you have a batch triage tool.

What scripts are good for, beyond this example:
- **Bulk renaming and typing**: apply a struct to every function that takes the same pointer, or name functions from log strings they print (firmware often logs its own function names).
- **Variant hunting**: list calls to risky functions (`strcpy`, `sprintf`, `system`) with non-constant arguments across every binary in a firmware image.
- **Diffing at scale**: export per-function features for two builds and match them (lesson 15 does this).

Ghidra also has two built-in tools for comparing programs. **Version Tracking** matches functions and data from an older version of a binary to a newer one and moves your markup (names, types, comments) across, as Ghidra's [class slides](https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/GhidraClass/Intermediate/VersionTracking.html) describe. **BSim**, per its [tutorial](https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/GhidraClass/BSim/README.md), finds structurally similar functions in large collections of binaries, across compilers, architectures and small source changes, using the decompiler.

> **tip:** Pin the tool version in your notes. Analysis results depend on the Ghidra version and its analyzers, so record "Ghidra 12.2, default analysis" with any finding, just as you record a sample's hash.

**Quiz:** Why does the memcpy script inspect the decompiler's p-code instead of searching the disassembly for `mov x2, #...` before each call?
A. The length may be computed several instructions earlier or in another register; data flow in the decompiler's representation tracks the actual value reaching the call
B. p-code is faster to print
C. Disassembly is not available headless
D. Ghidra cannot read ARM64 instructions

*Answer:* A. The length may be computed several instructions earlier or in another register; data flow in the decompiler's representation tracks the actual value reaching the call. A text search sees only the instruction right before the call. The decompiler's high-level p-code has already followed the data flow, so a constant shows up as a constant wherever it was produced.

**Quiz:** You must check 40 firmware builds for calls to `system()` whose argument is not a constant string. What is the most practical approach?
A. Open each build in the GUI and search by hand
B. Run strings on each build
C. Diff the files with cmp
D. A headless Ghidra run with a post-script over all builds, writing one line per suspicious call site

*Answer:* D. A headless Ghidra run with a post-script over all builds, writing one line per suspicious call site. Headless mode plus a script turns a manual review into a repeatable batch job, and the output becomes your list of call sites to read by hand.

## Lesson 13: Firmware images: layout, signatures and entropy

**Firmware** is the software built into a device: a router's operating system, a camera's web server, a controller's logic. Vendors ship it as one **image**, a single file that is written to the device's flash memory. Unlike an ELF file, an image usually has no table of contents a generic tool understands. It is several things glued together at fixed offsets: a bootloader, a compressed kernel, a compressed root filesystem, and areas for configuration.

Tiny example: our toy image `toyfw.bin` is 262144 bytes (256 KiB). We built it ourselves from our own files, so we know the answer; this lesson shows how to find it without knowing. A scan for known magic numbers finds three things at offsets 0x1000, 0x1040 and 0x20000.

> **warn:** Everything here uses an image we built from our own code. Real vendor firmware is often covered by licence terms, and some contains other parties' secrets; analyse only devices and images you own or are authorised to test, and never download firmware to attack devices you do not control.

What typically sits inside an embedded Linux image:
- A **bootloader**, often **U-Boot** (officially "Das U-Boot", an open-source bootloader for many CPUs), which initialises the hardware and loads the kernel.
- A **kernel**, usually compressed. U-Boot's legacy format wraps it in a 64-byte **uImage header**, defined in U-Boot's [image.h](https://github.com/u-boot/u-boot/blob/master/include/image.h): magic 0x27051956, a CRC (cyclic redundancy check, an error-detecting checksum) of the header, a timestamp, the data size, load and entry addresses, a CRC of the data, then one byte each for OS, CPU architecture, image type and compression, and a 32-byte name. All fields are big-endian. The newer **FIT** (Flat Image Tree) format packs kernel, device tree and ramdisk in one structured file.

- A **root filesystem**, commonly **SquashFS**, which the [kernel documentation](https://docs.kernel.org/filesystems/squashfs.html) describes as a compressed read-only filesystem (zlib, LZ4, LZO, XZ or Zstandard). Its superblock begins with `hsqs`: the kernel's [SQUASHFS_MAGIC](https://github.com/torvalds/linux/blob/master/include/uapi/linux/magic.h) 0x73717368 stored little-endian.
- Configuration and calibration areas, sometimes encrypted.

```
# scan.py: a tiny signature-and-entropy scanner (the idea behind binwalk)
import math, struct, sys, zlib
from collections import Counter

MAGICS = {
    b"\x27\x05\x19\x56": "U-Boot legacy uImage header",
    b"\x1f\x8b\x08": "gzip stream",
    b"070701": "cpio archive (newc)",
    b"\x7fELF": "ELF executable",
    b"hsqs": "SquashFS (little-endian)",
    b"\xfd7zXZ\x00": "xz stream",
}

def entropy(block):
    n = len(block)
    return sum(c / n * math.log2(n / c) for c in Counter(block).values())

data = open(sys.argv[1], "rb").read()
for magic, what in MAGICS.items():
    at = data.find(magic)
    while at != -1:
        line = f"0x{at:06X}  {what}"
        if magic == b"\x27\x05\x19\x56":
            size, load = struct.unpack(">II", data[at + 12:at + 20])
            dcrc, os_, arch, typ, comp = struct.unpack(">I4B", data[at + 24:at + 32])
            name = data[at + 32:at + 64].rstrip(b"\0").decode()
            ok = zlib.crc32(data[at + 64:at + 64 + size]) == dcrc
            line += f": name={name!r} size={size} load=0x{load:X} arch={arch} comp={comp} data_crc_ok={ok}"
        print(line)
        at = data.find(magic, at + 1)
print("entropy per 16 KiB block (bits per byte):")
print(" ".join(f"{entropy(data[i:i + 0x4000]):.1f}" for i in range(0, len(data), 0x4000)))
```
*The entropy function is the same Shannon formula as in the malware course's packing lesson.*

```
$ python3 scan.py toyfw.bin
0x001000  U-Boot legacy uImage header: name='toy-kernel' size=46063 load=0x80008000 arch=2 comp=1 data_crc_ok=True
0x001040  gzip stream
0x020000  gzip stream
entropy per 16 KiB block (bits per byte):
6.8 8.0 8.0 0.9 0.0 0.0 0.0 0.0 1.2 0.0 0.0 0.0 0.0 0.0 0.0 2.8
```
*arch=2 is IH_ARCH_ARM and comp=1 is IH_COMP_GZIP in U-Boot's enums. The gzip stream at 0x1040 starts right after the 64-byte header.*

**Animation: The toy image as an entropy map, one cell per 16 KiB**
1. Each cell is one 16 KiB block. Near 8 means compressed or encrypted; near 0 means padding (here 0xFF bytes).
2. Blocks 0 to 2: the bootloader bytes, then the uImage header at 0x1000 and its gzip-compressed kernel (46063 bytes), entropy 8.0. Its data CRC checks out.
3. Block 8 (0x20000): a small gzip stream. Only 1580 bytes, so the block's entropy (1.2) is dominated by padding. Small high-entropy regions hide in averages.
4. The last block (2.8) hides 4 KiB with no signature at all. Measured alone it scores 7.95: compressed or encrypted data in an unknown format. In real images this is often an encrypted config.

**Carving and extraction.** Once you know an offset and a format, you **carve**: cut the bytes from that offset and hand them to the right decoder. Decompressing the gzip stream at 0x20000 gives a **cpio** archive in the "newc" format, the same archive format the Linux kernel uses for its initial RAM filesystem (initramfs), as the [kernel docs](https://docs.kernel.org/driver-api/early-userspace/buffer-format.html) describe: each file is a 110-byte ASCII header starting `070701`, the name, then the data, padded to 4 bytes.

```
$ python3 extract.py toyfw.bin 0x20000
gzip at 0x20000: 1580 bytes in, 5968 bytes out
  0o644      30  etc/passwd
  0o755      28  etc/init.d/rcS
  0o644      33  etc/version
  0o755    5244  usr/sbin/httpd
$ file rootfs/usr/sbin/httpd
rootfs/usr/sbin/httpd: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-musl-armhf.so.1, stripped
```
*extract.py (about 25 lines) uses zlib to inflate the stream and walks the cpio headers. The ELF signature inside was invisible to the first scan because it was compressed.*

That last point is why real tools work recursively. [binwalk](https://github.com/ReFirmLabs/binwalk), the best-known firmware tool (version 3 is a rewrite in Rust), identifies and optionally extracts files embedded in other files, and plots entropy to spot unknown compression or encryption. Its `-M` ("matryoshka") option, as its [source](https://github.com/ReFirmLabs/binwalk/blob/master/src/cliparser.rs) puts it, will "recursively scan extracted files": decompress, scan again, repeat. Our 32-line scanner is the same idea without the large signature library.

**Case: the Juniper ScreenOS firmware (2015).** When Juniper announced "unauthorized code" in its ScreenOS firewall software in December 2015, HD Moore, then a researcher at the security company Rapid7, described the unpacking in a blog post (not linked here: it prints the working backdoor password; [CERT/CC's note VU#640184](https://www.kb.cert.org/vuls/id/640184) summarises the flaw): the firmware ZIP held a single binary made of a decompression stub followed by a gzip-compressed kernel. The x86 images came apart easily with binwalk; the XScale (big-endian ARM) images needed more work, then loaded into IDA Pro at address 0x80000 from file offset 0x20. ScreenOS is a single monolithic kernel, not Linux or BSD, so the "filesystem" was one large binary to reverse. Lesson 15 continues the story.

> **key:** Firmware analysis starts with layout, not code: find the magic numbers, check the headers' sizes and CRCs, map the entropy, carve each region, and repeat on what comes out. Only then pick the CPU and load address for the disassembler.

**Quiz:** An entropy map shows a 64 KiB region at 7.99 with no known magic number at its start. What is the best interpretation?
A. It is padding
B. Compressed or encrypted data in a format the scanner does not know; look for a header just before it and for the code that reads it
C. Uncompressed ARM code
D. An ELF file

*Answer:* B. Compressed or encrypted data in a format the scanner does not know; look for a header just before it and for the code that reads it. Near-8 entropy means the bytes look random: compressed or encrypted. Without a known signature, look nearby for a header, and in the bootloader or kernel for the routine that unpacks or decrypts it.

**Quiz:** Our scan found no ELF signature in the image, yet the extracted filesystem contained an ARM ELF binary. Why?
A. The ELF magic is different on ARM
B. The scanner only reads the first 16 KiB
C. The filesystem was gzip-compressed, so the ELF bytes only existed after decompression
D. ELF files have no magic number

*Answer:* C. The filesystem was gzip-compressed, so the ELF bytes only existed after decompression. Signatures are only visible in uncompressed data. That is why extraction tools work recursively: decompress, then scan again.

**Predict:** The uImage header says size=46063 and the data CRC matches. What does a matching CRC tell you, and what does it not tell you?

*Answer:* It tells you the kernel bytes are intact and that you found the right start and length. It does not tell you they are authentic: a CRC is not a signature, and anyone who modifies the kernel can recompute it. U-Boot's documentation makes the same point about FIT hashes: they protect against corruption, not substitution. Authenticity needs a digital signature checked by the bootloader (lesson 14).

## Lesson 14: Inside extracted firmware: boot chain, filesystem and findings

Extraction gives you a directory tree that looks like a small Linux system. The audit question is: what does this device trust, and what would let someone else in? The answers live in the boot chain (what code is allowed to run), the startup scripts (what runs), and the network-facing binaries (what listens).

Tiny example: our toy root filesystem's `etc/init.d/rcS` is two lines, and the second is `/usr/sbin/httpd &`. In two seconds you know which binary faces the network and deserves the most reversing time.

**Animation: A typical embedded boot chain, and where verification can happen**
1. The first code runs from ROM inside the chip (the boot ROM). It is read-only, so a bug in it cannot be patched: CERT/CC said exactly this of Apple's SecureROM bug in A5 to A11 chips (VU#941987, 2019).
2. The ROM loads the next stage from flash: often a small first-stage loader, then U-Boot. A secure design has each stage verify a signature on the next before running it.
3. U-Boot loads the kernel and the device tree (the hardware description). With FIT signature verification it checks a signature over them before booting.
4. The kernel mounts the root filesystem and runs init, which runs startup scripts such as rcS. Without verification at every link, the first unverified stage is where persistent changes go.

U-Boot's [FIT signature documentation](https://docs.u-boot.org/en/latest/usage/fit/signature.html) states the distinction clearly: hashes in a FIT image protect against corruption but do not prevent one image being substituted for another; signing the hash with a private key, and verifying it on the device with a public key stored in non-volatile memory, does. When you audit firmware, record which stages verify the next one. A device that verifies nothing can be made to run anything by whoever can write its flash or its update file.

Signing keys for devices live for many years. NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures such as RSA and elliptic-curve ones after 2030 and disallows them after 2035, so new device designs should plan for post-quantum signature schemes in the boot chain ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)).

**A filesystem checklist** for an authorised audit:
1. `etc/version`, banners and package lists: the software versions, to match against known CVEs.
2. `etc/passwd` and `etc/shadow`: accounts, and whether any have fixed or empty passwords.
3. `etc/init.d/` and other startup scripts: what runs as root at boot, and with which options.
4. Network-facing binaries (web server, CGI programs, management daemons): their architecture, their imports (`system`, `popen`, `strcpy`), and their strings.
5. Keys and certificates: private keys baked into every unit, shared by all devices of the model.

Our `httpd` is a 32-bit ARM ELF. `strings` on it is short and revealing:

```
$ arm-linux-musleabihf-readelf -h rootfs/usr/sbin/httpd | grep -E "Class|Data|Machine"
  Class:                             ELF32
  Data:                              2's complement, little endian
  Machine:                           ARM
$ strings -n 6 rootfs/usr/sbin/httpd | grep -v "^\."
/lib/ld-musl-armhf.so.1
strcmp
__libc_start_main
libc.so
__deregister_frame_info
__register_frame_info
welcome
denied
usage: httpd USER PASS
support
Sup0rt!2019
GCC: (GNU) 14.2.0
```
*Real output. The word support next to a password-like string is a lead, not yet a finding: confirm in the code what they are used for.*

```
/* VULNERABLE: a fixed service account, identical on every device */
static int check_login(const char *user, const char *pass) {
    if (strcmp(user, "support") == 0 && strcmp(pass, "Sup0rt!2019") == 0)
        return 1;
    return check_user_db(user, pass);
}

/* FIXED: no built-in account. Each device gets a unique admin secret at
   manufacture or first boot, and only salted hashes are stored. */
static int check_login(const char *user, const char *pass) {
    return check_user_db(user, pass);     /* compares against stored hashes */
}
```
*Simplified versions of our toy (check_user_db is a stand-in for the real account store). MITRE catalogues this weakness as CWE-798, Use of Hard-coded Credentials.*

The vulnerable version is dangerous because the secret is the same in every unit and anyone can extract it from a public firmware file, exactly as we just did. Removing it from the next release does not help devices that are never updated. The fix works because there is no shared secret left to extract: each device's credential is unique and stored only as a hash.

To confirm the lead, we decompiled `httpd`. Ghidra did not find `main` on its own: the stripped startup code passes main's address to `__libc_start_main` through a literal pool constant, `DAT_000103d0`, which holds 0x102fc. After we defined a function there, the decompiler showed two `strcmp` calls against `argv[1]` and `argv[2]` with string constants, and `puts` of "welcome" or "denied" (lesson 11 shows the output). The compiler had inlined `check_login` into `main`. To test such a lead dynamically, you can run a single ARM program on a PC under QEMU's user-mode emulation and attach gdb-multiarch.

**Case: KV-botnet on end-of-life routers (2022 to 2024).** Black Lotus Labs, Lumen's threat research team, [described](https://blog.lumen.com/routers-roasting-on-an-open-firewall-the-kv-botnet-investigation/) a botnet of small office and home office (SOHO) devices active since at least February 2022, mostly **end-of-life** models that no longer receive updates: Cisco RV320s, DrayTek Vigor routers and NETGEAR ProSAFE firewalls, later Axis IP cameras. Their analysis of the infection chain found a shell script that killed competing malware and security tools, then fetched a payload matching the device's CPU; the family covered ARM, MIPS, MIPSEL (little-endian MIPS), x86_64, i686, i486 and i386. The payload renamed its process to `[kworker/0:1]` to look like a kernel thread, and files were deleted from disk after loading into memory.

CISA's advisory [AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) states that Volt Typhoon, a state-sponsored group, used Cisco and NETGEAR end-of-life routers implanted with KV-botnet malware to hide its traffic, and the US Justice Department [announced](https://www.justice.gov/archives/opa/pr/us-government-disrupts-botnet-peoples-republic-china-used-conceal-hacking-critical) a court-authorised operation to disrupt the botnet on 31 January 2024.

**Defender view for embedded devices.**
- *Prevent*: replace end-of-life devices (they will never be fixed), disable remote management on the internet-facing side, and prefer vendors with signed updates and a verified boot chain.
- *Detect*: on the network, watch for small office routers making outbound connections to unusual hosts or acting as relays. On a Linux device you can inspect, a process whose `/proc/<pid>/exe` link ends in " (deleted)" (the marker the [proc man page](https://man7.org/linux/man-pages/man5/proc_pid_exe.5.html) documents for an unlinked executable) was started from a file that is now gone: worth explaining, especially under a kernel-thread-style name.
- *Respond*: Lumen's advice for SOHO owners includes regular reboots and installing security updates. An end-of-life model stays vulnerable after any reboot, so replacement is the real fix.

**Quiz:** During an authorised audit you find the same RSA private key in the firmware of every unit of a camera model. Why is this a serious finding even if the key is only used for the web interface's TLS?
A. Anyone with the public firmware can extract the key and impersonate or decrypt traffic for every unit of that model
B. It is not serious; TLS is encrypted anyway
C. Only because RSA is slow
D. Because the key makes the firmware larger

*Answer:* A. Anyone with the public firmware can extract the key and impersonate or decrypt traffic for every unit of that model. A secret shared by all devices is a secret shared with everyone who downloads the firmware. Per-device keys generated at manufacture or first boot fix it.

**Quiz:** A Linux router shows a process named `[kworker/0:1]` whose /proc entry points to a deleted file. What does that suggest?
A. A normal kernel worker thread
B. A crashed process
C. A filesystem error only
D. A user-space program disguised as a kernel thread, running from a file that was deleted after launch: a strong sign of compromise

*Answer:* D. A user-space program disguised as a kernel thread, running from a file that was deleted after launch: a strong sign of compromise. A /proc exe link means the process was started from a program file, so it is user-space code whatever its name says; the deleted file means someone removed the evidence. KV-botnet used exactly this masquerade and deletion.

## Lesson 15: Patch diffing: finding the fix in a stripped binary

**Patch diffing** compares a vulnerable build with its fixed build to find what changed. Here we do it on stripped binaries, which is what you have for closed-source software.

Tiny example: our toy parser has a version 1 with a bug and a version 2 with the fix. The two stripped ARM64 files are exactly the same size, 67344 bytes, yet `cmp -l` reports 511 differing bytes. Most of them are not the fix: inserting six instructions moved every later function, and every address that points past them changed too. A byte diff is useless; you need to match functions.

```
int parse_record(const uint8_t *buf, size_t n, struct record *out) {
    if (n < 2) return -1;
    out->type = buf[0];
    out->len  = buf[1];
#ifdef FIXED
    if (out->len > sizeof out->name || (size_t)out->len + 2 > n) return -1;
#endif
    memcpy(out->name, buf + 2, out->len);
    out->flags = 0;
    return 2 + out->len;
}
```
*From cfg.c (lesson 7's struct record). Built twice with aarch64-linux-musl-gcc -O2 -fno-inline, with and without -DFIXED, then stripped. -fno-inline keeps each source function separate; in a normal build the change would appear inside the caller.*

Without the check, `len` comes straight from the input (0 to 255) and is used as the copy size into `name`, a 16-byte field: a classic heap or stack overflow, depending on where `out` lives (here `main` passes a stack variable). The memory-safety course showed what such an overflow corrupts; the fix adds two conditions, and both matter. `len > sizeof out->name` stops the write past `name`; `len + 2 > n` stops the **read** past the end of the input buffer, which would otherwise copy neighbouring memory into the record (an out-of-bounds read, the Heartbleed pattern).

**Matching functions without names.** Diffing tools match functions between the two builds using features that do not depend on addresses: the sequence of instruction mnemonics, the number of basic blocks, call counts and the shape of the call graph. We exported such features with a short Ghidra script and matched them in Python, in three passes: names that survive stripping (`entry`, `_init`, imports) as anchors; identical mnemonic sequences; then the closest remaining function with the same number of calls. The real tools, [BinDiff](https://github.com/google/bindiff) (open-sourced by Google) and [Diaphora](https://github.com/joxeankoret/diaphora) (Greek for 'difference', an open-source diffing plugin for IDA), use many more features, and Ghidra's Version Tracking does the same inside Ghidra.

```
$ cut -d'|' -f1-5 cfg_v1.features | head -4        # entry|name|insns|blocks|calls
004005c8|_init|4|1|0
004005e0|FUN_004005e0|5|1|1
00400680|FUN_00400680|59|13|6
0040076c|entry|17|2|1
$ python3 match.py cfg_v1.features cfg_v2.features
00400940 -> 00400940  CHANGED: insns 22 -> 28, blocks 3 -> 7, calls 1
12 unchanged, 1 changed, 0 only in new
```
*Real output. Of 13 functions Ghidra found, 12 match exactly; one grew by 6 instructions and 4 basic blocks.*

**Animation: Matching 13 functions across two stripped builds**
1. Two stripped builds. Bytes differ in 511 places, so we compare functions, not bytes.
2. Pass 1: names that survive stripping, like _fini and entry, anchor the match. _fini moved from 0x4009c0 to 0x4009d0 because code before it grew.
3. Pass 2: functions with identical instruction sequences match regardless of address. The 8-instruction function after the changed one moved by 16 bytes but is the same code.
4. What is left pairs by call count and size. FUN_00400940 went from 22 to 28 instructions and 3 to 7 blocks: the new blocks are the two added checks.

```
; v1 (vulnerable)                      ; v2 (fixed)
40096c: ldrb  w2, [x3, #1]   ; len       400960: ldrb  w19, [x0, #1]   ; len
400970: strb  w2, [x19, #1]              400964: strb  w19, [x20, #1]
                                         400968: cmp   w19, #0x10      ; len > 16 ?
                                         40096c: b.hi  4009a0          ;   reject
                                         400970: mov   w2, w19
                                         400974: add   x3, x2, #0x2    ; len + 2
                                         400978: cmp   x3, x1          ;   > n ?
                                         40097c: b.hi  4009a0          ;   reject
400974: mov   x20, x2                    400980: add   x1, x0, #0x2
                                         400984: add   x0, x20, #0x2
400978: bl    400610 <memcpy@plt>        400988: bl    400610 <memcpy@plt>
```
*The heart of the diff in the two stripped builds, aligned by hand (v1 set up memcpy's other arguments earlier; registers differ because the compiler allocated them differently). Two compare-and-branch pairs appear before memcpy. 0x4009a0 in v2 returns -1.*

Reading the changed function in the decompiler (lesson 7 showed the full output) gives the same answer at a higher level: version 2 wraps `memcpy` in `if ((bVar1 < 0x10 || uVar3 == 0x10) && ((ulong)uVar3 + 2 <= n))`. From the diff alone you now know the bug class (unchecked length into a fixed buffer), the field (offset 2, 16 bytes) and the input that reaches it (byte 1 of each record). That is enough for a defender to judge severity and write a detection for malformed files, without building any attack.

**Case, advisory level: MS17-010 (2017).** Microsoft's bulletin [MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010), published 14 March 2017, fixed six SMBv1 vulnerabilities (CVE-2017-0143 to CVE-2017-0148) "by correcting how SMBv1 handles specially crafted requests". The EternalBlue exploit, leaked a month later, targeted one of them, CVE-2017-0144. Check Point Research's root-cause write-up (not linked here: it also walks through the exploitation flow and links a public exploit) describes three bugs that EternalBlue combines; the first is in the srv.sys driver: when shrinking a list of file extended attributes, `SrvOs2FeaListSizeToNt` updated only the low 16 bits (a WORD) of a 32-bit (DWORD) size field, so the size could grow instead of shrink. That kind of fix shows up in a binary diff as a single changed store width.

```
struct fea_list { uint32_t size_in_bytes; /* ... entries follow ... */ };

/* VULNERABLE (toy modelled on the bug class): writes 2 of the 4 bytes */
void shrink_v1(struct fea_list *l, uint32_t new_size) {
    *(uint16_t *)&l->size_in_bytes = (uint16_t)new_size;
}
/* FIXED: writes the whole 32-bit field */
void shrink_v2(struct fea_list *l, uint32_t new_size) {
    l->size_in_bytes = new_size;
}

; ARM64:   shrink_v1: strh w1, [x0]          shrink_v2: str w1, [x0]
; x86-64:  shrink_v1: mov WORD PTR [rdi],si  shrink_v2: mov DWORD PTR [rdi],esi
; old size 0x10ff0, new 0xff00:  v1 leaves 0x1ff00 (130816, bigger!)  v2 gives 0xff00
```
*Our own toy, not Microsoft's code. The compiled output (GCC 14.2 -O2) differs by one instruction; the arithmetic in the last line was computed in Python.*

**Case: the Juniper backdoor, found by diffing (2015).** Juniper's advisory named affected ScreenOS versions and shipped rebuilt older releases with a "b" suffix that removed the unauthorised code with minimal other changes. Rapid7 chose those as the comparison point because a minimal diff is easy to read. Comparing 6.3.0r19 with 6.3.0r19b, they found a `strcmp` call in the authentication function that the clean build lacked; its argument was a hardcoded password disguised to look like one of the many debug format strings in the code. Rapid7 also noted that an employee of the security company Fox-IT had identified the password within six hours of the advisory, and that the backdoor was only present in releases from late 2013, not in every version the advisory listed.

**Defender view.** Diffing works for everyone, so the time between a patch and attacks on it is short. Patch internet-facing systems first, use the diff (or a trusted analysis of it) to judge real exposure, and add detections for the malformed input the fix rejects.

**Quiz:** Two builds of a stripped program differ in 2000 bytes. Why is a byte-level diff not enough to find the security fix?
A. Byte diffs only work on text files
B. Adding instructions shifts every later function and changes every address that refers to them, so most differences are noise; matching functions by structure isolates the real change
C. Stripping randomises the bytes
D. The fix is always in .data

*Answer:* B. Adding instructions shifts every later function and changes every address that refers to them, so most differences are noise; matching functions by structure isolates the real change. Code layout shifts after any insertion. Diffing tools match functions by features that survive relocation, then compare only the matched pairs.

**Quiz:** A patched function gained `cmp w19, #0x10; b.hi reject` right before a memcpy whose length is w19. What did the patch most likely fix?
A. An overflow: the length was not limited to the 16-byte destination before copying
B. A null pointer dereference
C. A race condition
D. Integer division by zero

*Answer:* A. An overflow: the length was not limited to the 16-byte destination before copying. A new upper bound on the copy length, using an unsigned comparison, directly before the copy is the signature of a buffer-overflow fix.

## Lesson 16: Putting it together: a workflow, language fingerprints and practice

Every lesson so far answered one question about a binary. In real work you get a file and no context, and the order you ask the questions decides how fast you get answers.

Tiny example: a stripped 1.4 MB ARM64 ELF arrives. In under a minute, `readelf -S` shows a `.gopclntab` section and `strings` shows `runtime.morestack`: it is Go, so you load it in Ghidra expecting full function names and file paths, and you read its build info before reading any code.

A workflow that reuses everything in this course:
1. **Format and CPU**: `file`, `readelf -h` or `otool -hv`. Note bitness, byte order and ABI (System V, Microsoft x64, AAPCS64, Apple ARM64).
2. **Symbols and imports**: `nm`, `nm -D`, `dyld_info`. Stripped? Static? Imports map behaviour.
3. **Language fingerprint**: the table below.
4. **Strings with context**: version strings, paths, panic locations, error and log messages, typeinfo names.
5. **Decompile and retype**: start from interesting strings and imports, rename functions, apply structs and signatures, and confirm anything important in the disassembly.
6. **Automate**: headless scripts for repetitive questions; diff against other versions when you have them.
7. **Write it down**: tool versions, hashes, every hypothesis and how you confirmed it.

**Animation: Which fingerprints appear in our four stripped builds (1 = present)**
1. Rows are our own stripped builds of similar small programs; columns are strings or sections we searched for. The C program shows only libc's startup import.
2. C++ adds the libstdc++ dependency and RTTI typeinfo names such as N3geo4RectE, which survive stripping.
3. Our static musl Rust build has no libc import names; with the default glibc target it would import libc like C does. The reliable signals are the /rustc/ source paths and panic messages like "index out of bounds". The symbol panic_bounds_check itself was stripped.
4. Go has the runtime's own names (runtime.morestack) and the build info marker; it also prints "index out of bounds", so one string alone is not enough. Use combinations.

```
$ for b in hello_arm64_stripped shapes_stripped rs/rmain_stripped gosrc/greeter_trim; do
>   printf "%s: " $b
>   for m in "__libc_start_main" "libstdc++" "N3geo" "/rustc/" "index out of bounds" \
>            "runtime.morestack" "Go buildinf"; do
>     grep -c -a -F "$m" $b | tr '\n' ' '
>   done; echo
> done
hello_arm64_stripped: 1 0 0 0 0 0 0
shapes_stripped: 1 1 1 0 0 0 0
rs/rmain_stripped: 0 0 0 1 1 0 0
gosrc/greeter_trim: 0 0 0 0 1 1 1
```
*Real output. grep -c counts matching lines, so 1 means present. gosrc/greeter_trim is the Go build made with -trimpath.*

**Report what you found, defensively.** A reverse-engineering finding is useful when another person can act on it: the file's hash and the tool versions, the function addresses and their recovered names, the evidence for each claim (the instruction, the decompiled line, the string), and the impact and fix. For a vulnerability, report it to the vendor through its disclosure process, as the security-basics course described, and do not publish working attack details.

**Where to practise legally**, on binaries made for the purpose:
- [Ghidra's own class materials](https://github.com/NationalSecurityAgency/ghidra/tree/master/GhidraDocs/GhidraClass): the beginner, intermediate and advanced courses that ship with Ghidra, with exercise files.
- [OpenSecurityTraining2](https://p.ost2.fyi/): free self-paced courses, starting with Architecture 1001: x86-64 Assembly.
- [pwn.college](https://pwn.college/intro-to-cybersecurity/reverse-engineering/): a free platform whose Intro to Cybersecurity dojo has a Reverse Engineering module.
- [OverTheWire Leviathan](https://overthewire.org/wargames/leviathan/): an 8-level wargame on Linux x86, rated 1 out of 10 for difficulty.
- [CyLab Security Academy](https://cylabacademy.org/): the free practice platform from Carnegie Mellon University's CyLab that picoctf.org now redirects to.

And keep doing what this course did: write small programs, compile them with different compilers, flags and targets, and read the output until the idioms are familiar.

> **key:** Reverse engineering is compiler knowledge applied backwards. Each fingerprint, idiom and convention you learn from compiling your own code is one less guess when the source is gone.

**Quiz:** A stripped binary has no .gopclntab, no /rustc/ paths, imports libstdc++ and contains strings like N7network6ClientE. What is it most likely written in, and what will help you first?
A. Go; use go version -m
B. Rust; follow the panic locations
C. C++; use the typeinfo names and vtables to list classes and their virtual methods
D. Plain C; nothing more to learn

*Answer:* C. C++; use the typeinfo names and vtables to list classes and their virtual methods. libstdc++ plus Itanium typeinfo names (N...E) means C++ with RTTI. Typeinfo leads to vtables, and vtables list each class's virtual functions.

**Quiz:** You found what looks like a buffer overflow in a router's firmware during an authorised assessment. What should the write-up contain?
A. A working exploit so the vendor believes you
B. The affected version and hash, the function and the evidence for the bug, the impact, and the fix, sent through the vendor's disclosure process
C. Only the CVSS score
D. The firmware file itself, posted publicly

*Answer:* B. The affected version and hash, the function and the evidence for the bug, the impact, and the fix, sent through the vendor's disclosure process. Defensive reporting gives the vendor enough to reproduce and fix the issue without publishing attack material, and goes through coordinated disclosure.

## Sources

- [Wired: The NSA Makes Ghidra, a Powerful Cybersecurity Tool, Open Source (2019)](https://www.wired.com/story/nsa-ghidra-open-source-tool/)
- [Ghidra source and documentation (NSA, GitHub)](https://github.com/NationalSecurityAgency/ghidra)
- [System V Application Binary Interface, AMD64 Architecture Processor Supplement](https://gitlab.com/x86-psABIs/x86-64-ABI)
- [Procedure Call Standard for the Arm 64-bit Architecture (AAPCS64)](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst)
- [Apple: Writing ARM64 code for Apple platforms](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms)
- [System V gABI: ELF specification (Linux Foundation refspecs)](https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html)
- [Itanium C++ ABI (vtables, RTTI, name mangling)](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)
- [The rustc book: symbol mangling and the v0 format](https://doc.rust-lang.org/rustc/symbol-mangling/v0.html)
- [Go internal ABI specification](https://github.com/golang/go/blob/master/src/cmd/compile/abi-internal.md)
- [Go runtime source: g struct, pcHeader and pclntab](https://github.com/golang/go/blob/master/src/runtime/runtime2.go)
- [LWN: How the XZ backdoor works (2024)](https://lwn.net/Articles/967192/)
- [CISA alert: supply chain compromise affecting XZ Utils, CVE-2024-3094 (2024)](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094)
- [Kaspersky GReAT: A Bad Luck BlackCat (2022)](https://securelist.com/a-bad-luck-blackcat/106254/)
- [Intezer: Year of the Gopher, 2020 Go malware round-up](https://www.intezer.com/blog/research/year-of-the-gopher-2020-go-malware-round-up/)
- [U-Boot include/image.h (legacy uImage header)](https://github.com/u-boot/u-boot/blob/master/include/image.h)
- [U-Boot FIT signature verification](https://docs.u-boot.org/en/latest/usage/fit/signature.html)
- [Linux kernel docs: SquashFS](https://docs.kernel.org/filesystems/squashfs.html)
- [binwalk (ReFirmLabs)](https://github.com/ReFirmLabs/binwalk)
- [Black Lotus Labs (Lumen): KV-botnet investigation (2023)](https://blog.lumen.com/routers-roasting-on-an-open-firewall-the-kv-botnet-investigation/)
- [CISA AA24-038A: PRC state-sponsored actors and critical infrastructure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)
- [CERT/CC VU#640184: Juniper ScreenOS unauthorized administrative access and VPN decryption](https://www.kb.cert.org/vuls/id/640184)
- [Microsoft Security Bulletin MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)
- [Microsoft Security Response Center: CVE-2017-0144](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2017-0144)
- [BinDiff (Google)](https://github.com/google/bindiff)
