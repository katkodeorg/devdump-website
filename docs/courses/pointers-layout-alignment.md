# Pointers, memory layout, struct padding and alignment

How alignment, struct layout, padding, packed and alignas work, which pointer casts strict aliasing allows, how byte order shapes wire formats, how layout meets the cache, and how Rust's repr differs from C.

Systems foundations · Core · 8 lessons · about 102 minutes · https://devdump.katkode.com/courses/pointers-layout-alignment

Why it matters: Layout and alignment are about C pointers and structs.

Prerequisites: [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Explain what an alignment requirement is and why misaligned pointers are undefined behavior in C
- Compute the offsets, padding and sizeof of any C struct, union or nested struct by hand on a 64-bit target
- Shrink a struct by reordering fields and find holes with -Wpadded or pahole
- Choose between packed, alignas and memcpy for wire formats, cache lines and unaligned buffers
- Explain the strict aliasing rule and reinterpret bytes legally with memcpy, character access or unions
- Encode and decode multi-byte fields in a fixed byte order on any host
- Choose AoS, SoA or hot/cold splitting for an access pattern and avoid false sharing
- Explain how Rust's default repr, repr(C), repr(transparent) and niches affect layout

## Lesson 1: Alignment: which addresses a type is allowed to start at

Recall from the prerequisite: memory is a long array of numbered bytes, a pointer holds the address of an object's first byte, and `sizeof` tells you how many bytes the object spans. This course adds the missing rule: **not every address is a legal starting point** for every type.

The C standard (C11, the 2011 edition of ISO C, section 6.2.8) says complete object types have *alignment requirements*. An alignment is "the number of bytes between successive addresses at which a given object can be allocated". Every valid alignment is a power of two.

So an alignment of 4 means the object's address must be a multiple of 4: 0x1000, 0x1004, 0x1008, and so on. Alignment 1 means any address works.

You can ask for a type's alignment with `_Alignof(T)` (C11, with `alignof` as a macro from `<stdalign.h>`; C23, the 2023 revision of the standard, makes `alignof` a keyword). Rust has `std::mem::align_of::<T>()`.

Two 64-bit CPU families appear throughout: x86-64 (Intel and AMD processors) and arm64 (Apple's M-series chips and most phones). Measured with `alignof` on arm64 macOS (clang) and checked with `_Static_assert` (a compile-time check that stops the build if its condition is false) for x86-64 Linux: `char` 1, `short` 2, `int` 4, `long` 8, `double` 8, and every pointer 8. On these targets each scalar (a type that holds a single value: an integer, a floating-point number or a pointer) is **self-aligned**: its alignment equals its size. That is a property of the platform's application binary interface (ABI), not a law of C. The ABI is a platform's rule book for compiled code: each type's size and alignment, how structs are laid out and how functions pass arguments, so that code compiled separately, even by different compilers, agrees on every byte. `long double`, for example, is 16 bytes with alignment 16 on x86-64 Linux but 8 and 8 on arm64 macOS.

**Animation: Where can an object of each type start?**
1. Simplified, made-up addresses. A char has alignment 1: every one of the 16 addresses is a legal place to put it.
2. A short (2 bytes, alignment 2) may only start at even addresses: 8 of the 16 slots.
3. An int (alignment 4) may start only where the address is a multiple of 4: 0x1000, 0x1004, 0x1008, 0x100c.
4. A double or a pointer (alignment 8) has only two legal starts in this window: 0x1000 and 0x1008.
5. An int at 0x1005 would be misaligned: 0x1005 mod 4 = 1. Reading it with a plain 4-byte load is what the Linux kernel docs call an unaligned access.

Why does hardware care? A CPU moves data in aligned chunks. The Linux kernel's guide to unaligned access lists what can happen when an N-byte access starts at an address with `addr % N != 0`: some CPUs handle it transparently but slower, some trap (the CPU abandons the instruction and jumps into an exception handler in the operating system) and the handler fixes it up at a large cost, some trap and the handler cannot fix it, and some *silently access different bytes* than you asked for.

> **warn:** "x86 handles misaligned loads, so alignment does not matter" is a common misconception. In C the rule is in the language, not just the CPU: converting a pointer to a type whose alignment the address does not satisfy is **undefined behavior** (C11 section 6.3.2.3, paragraph 7). As the prerequisite showed, that means the standard places no requirements on what happens, so a compiler may assume it never occurs. Here that lets it assume every `int *` is 4-aligned, whatever the CPU tolerates.

Rounding an offset up to the next multiple of an alignment $a$ is the one formula you need for the rest of the course. Because $a$ is a power of two, compilers compute it with a mask instead of a division.

$$
\mathrm{align\_up}(x, a) = \left\lceil \frac{x}{a} \right\rceil a = (x + a - 1)\ \&\ \lnot(a - 1)
$$
*In words: divide x by a, round up to a whole number and multiply back by a; or add a minus 1 and clear the low bits with a mask. The padding needed is align_up(x, a) minus x. Example: x = 5, a = 4 gives 8, so 3 bytes of padding.*

Why the mask works: a = 2^k, and a number is a multiple of 2^k exactly when its lowest k bits are zero. `a - 1` has just those k bits set, so its bitwise NOT, `~(a - 1)`, has every bit set except them, and ANDing x with it rounds x *down* to a multiple of a. Adding `a - 1` first turns that into rounding up: if x is not already a multiple, x + a - 1 lands on or past the next multiple but short of the one after, so clearing the low bits gives that next multiple. With x = 5 and a = 4: 5 + 3 = 8, binary 1000, whose low two bits are already zero, so the answer is 8. With x = 4: 4 + 3 = 7, binary 0111, and clearing the low two bits gives 4, so an aligned offset stays put. One addition and one AND replace a division.

**Animation: Rounding an offset up to alignment 2^k**
1. k = 0 (alignment 1): align_up(x) equals x and padding is always 0. A char never needs padding.
2. k = 2 (alignment 4): the staircase rounds up to the next multiple of 4, and padding ranges from 0 to 3 bytes.
3. k = 3 (alignment 8): padding can now be as large as 7 bytes. That worst case is exactly what a char followed by a pointer costs.
4. k = 4 (alignment 16): up to 15 bytes of padding. The bigger the alignment, the more a badly placed field can waste.

The same mask tests and fixes **addresses**, not just offsets. Convert the pointer to `uintptr_t`, the unsigned integer type from `<stdint.h>` that is wide enough to hold a pointer's value (the name reads "unsigned integer, pointer-sized"). The address is a multiple of $a$ exactly when its low $k$ bits are zero, so `((uintptr_t)p & (a - 1)) == 0` is the alignment test, and `align_up` applied to the address gives the next aligned pointer. Allocators, SIMD code (single instruction, multiple data: instructions that process several values at once) and the kernel all use this pattern.

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

#define IS_ALIGNED(p, a)  (((uintptr_t)(p) & ((a) - 1)) == 0)
#define ALIGN_UP(x, a)    (((x) + (a) - 1) & ~(uintptr_t)((a) - 1))

int main(void) {
    char *buf = malloc(64);
    printf("buf     %p aligned to 16? %d\n", (void *)buf, IS_ALIGNED(buf, 16));
    printf("buf + 1 %p aligned to 4?  %d\n", (void *)(buf + 1), IS_ALIGNED(buf + 1, _Alignof(int)));
    uintptr_t up = ALIGN_UP((uintptr_t)(buf + 1), _Alignof(double));
    printf("next 8-aligned address: %p (+%d bytes)\n", (void *)up, (int)(up - (uintptr_t)buf));
    free(buf);
}

/* Output (clang -O2, arm64):
buf     0x10128dd20 aligned to 16? 1
buf + 1 0x10128dd21 aligned to 4?  0
next 8-aligned address: 0x10128dd28 (+8 bytes) */
```
*Testing and rounding real addresses. The address values change from run to run; the low bits are what matter.*

x86 does trap in some places. The SSE and AVX *aligned* move instructions (SSE and AVX are x86's vector instruction sets, whose registers hold 16, 32 or 64 bytes), such as `movaps` (move aligned packed single-precision values), require a 16-byte aligned memory operand (32 for the 256-bit `vmovaps`, 64 for the 512-bit form) or raise a general-protection exception, while `movups` is the unaligned variant. To let compilers use aligned moves on the stack, the x86-64 psABI (the processor-specific ABI document that Linux and most other Unix-like systems follow on x86-64) requires that at function entry `(%rsp + 8)` is a multiple of 16: the stack pointer `rsp` was 16-aligned just before the `call` pushed the 8-byte return address.

**Predict:** `malloc` does not know what type you will store. What alignment must the pointer it returns have?

*Answer:* C11 (7.22.3) requires the result to be suitably aligned for **any** type with a *fundamental alignment*, meaning any alignment up to `_Alignof(max_align_t)`. `max_align_t` is a standard type defined to have the largest alignment the implementation supports for every kind of object, so its alignment is the ceiling. That is 16 on x86-64 Linux and 8 on arm64 macOS (where five test allocations nonetheless all came back 16-aligned). Bigger alignments, like 64, need `aligned_alloc(alignment, size)`, the C11 allocator that takes the alignment as an argument.

**Quiz:** On x86-64 Linux, which of these addresses is a legal start for a `double`?
A. 0x7ffc1012
B. 0x7ffc1018
C. 0x7ffc1004
D. 0x7ffc100c

*Answer:* B. 0x7ffc1018. A double has alignment 8, so the address must be a multiple of 8, meaning the low three bits are zero. 0x18 = 24 is a multiple of 8. 0x04 and 0x0c are only multiples of 4, and 0x12 = 18 is only even.

**Quiz:** A colleague says: "`char buf[8]; int *p = (int *)(buf + 1); *p = 7;` is fine on x86 because x86 allows unaligned loads." What is the best response?
A. The store is fine but the cast itself is a compile error
B. Correct, the cast is only a problem on ARM
C. In C this is undefined behavior regardless of the CPU; copy with memcpy instead
D. It is fine as long as buf is a global

*Answer:* C. In C this is undefined behavior regardless of the CPU; copy with memcpy instead. The C standard makes a misaligned pointer conversion undefined behavior, so the compiler may emit instructions that assume alignment (for example vector loads, single instructions that move 16 or more bytes at once and may require an aligned address). `memcpy` into an `int` is the portable way to read bytes at any address.

## Lesson 2: How the compiler lays out a struct, field by field

A struct is several objects glued together, and each one still has to be aligned. The C standard gives the compiler three constraints (C11 6.7.2.1): members appear at increasing addresses **in declaration order**, the first member is at offset 0 ("there may be unnamed padding within a structure object, but not at its beginning"), and padding may appear between members and at the end.

Exactly how much padding is left to the platform ABI, but the mainstream ABIs (x86-64 System V, the ABI that Linux and most other Unix-like systems use on x86-64, named after AT&T's Unix System V; and arm64) all use the same simple rule. The Rust Reference, the official description of the Rust language, spells it out for `#[repr(C)]`. That is a Rust attribute (repr is short for representation) asking the compiler to lay a type out exactly as C would:

1. Start at offset 0.
2. For each field in declaration order, round the offset up to the field's alignment, place the field, add its size.
3. The struct's alignment is the largest field alignment. Round the final size up to it.

**Animation: The layout rule, run on {char c; void *p; short s;}**
1. Start at offset 0 with alignment 1. The fields are listed with (size, align) for a 64-bit target.
2. Field c: 0 is already a multiple of 1, so no padding. c goes at offset 0.
3. c takes 1 byte, so the next free offset is 1.
4. Field p needs alignment 8. The next multiple of 8 after 1 is 8, so 7 bytes of padding are inserted.
5. p fills offsets 8 to 15. The struct's alignment rises to 8.
6. Field s (alignment 2): 16 is already even, so s goes at 16 and the offset becomes 18.
7. Tail padding: 18 rounded up to the struct alignment 8 is 24. Total size 24 for 11 bytes of data, the same as clang reports.

**Animation: The 24 bytes of struct {char c; void *p; short s;}**
1. An empty 24-byte block, offsets 0 to 23.
2. c sits at offset 0. Offsets 1 to 7 become padding because p must start on a multiple of 8.
3. p occupies offsets 8 to 15.
4. s occupies 16 and 17. Six bytes of tail padding follow so the size, 24, is a multiple of the alignment 8.
5. Tally: 11 bytes of data and 13 bytes of padding (7 inside, 6 at the end). More than half the struct is wasted.

Why is there padding at the *end*, where no later field needs it? Because of arrays. C defines an array as contiguous objects, so element `i` lives at `base + i * sizeof(T)` (in math: $\mathrm{base} + i \cdot \mathrm{sizeof}(T)$). If the struct were 18 bytes, element 1 would start at offset 18 and its `p` would land at 26, which is not a multiple of 8. Rounding the size up to the alignment keeps every element aligned.

> **key:** Two rules give every struct layout: **each field's offset is a multiple of its alignment**, and **the struct's size is a multiple of its own alignment** (the largest field alignment). Everything else, including all the padding, follows from these.

You can check any layout with `offsetof(type, member)` from `<stddef.h>` and `sizeof`. Clang and GCC also have `-Wpadded`, which reports every hole. Naming this struct `struct Bad`, clang printed: `padding struct 'struct Bad' with 7 bytes to align 'p'` and `padding size of 'struct Bad' with 6 bytes to alignment boundary`.

Real headers contain more than flat scalars, but the same two rules cover them. A **nested struct** is placed using the *inner struct's* alignment, which is the largest alignment among its fields, not the alignment of its first field. Take `struct inner { char tag; double v; };` (16 bytes, alignment 8) inside `struct outer { char c; struct inner in; char d; };`.

**Animation: struct outer { char c; struct inner in; char d; }**
1. c sits at 0. The next field is a struct inner, whose alignment is 8 because of its double, so offsets 1 to 7 become padding.
2. in starts at 8 and brings its own layout along: tag at 8, 7 bytes of padding inside the inner struct, then v at 16 to 23.
3. d goes at 24. The outer struct's alignment is 8 (from in), so 7 bytes of tail padding round 25 up to 32. clang and gcc agree on arm64 and x86-64.

An **array inside a struct** has the alignment of its element type, and its size is element count times element size. So in `struct named { char name[13]; int id; };` the array takes offsets 0 to 12 with alignment 1, three bytes of padding follow, `id` lands at 16, and `sizeof` is 20.

A **union** overlaps all its members at offset 0, so only one is meaningful at a time. Its alignment is the largest member alignment and its size is the largest member size rounded up to that alignment (the x86-64 psABI states the alignment rule for structs and unions together). `union { char c; int i; double d; }` is 8 bytes with alignment 8.

A **bit-field** is a struct member declared with a width in bits, like `unsigned a : 3;`, so several small values can share one storage unit. On x86-64 the psABI says bit-fields are allocated from right to left (lowest bits first) and may share a storage unit with other members. Measured on arm64 (clang and gcc agree, and clang for x86-64 Linux too): `struct { unsigned a:3; unsigned b:7; char c; }` is 4 bytes, `a` and `b` share the low 10 bits of the first two bytes, `c` lands at offset 2, and storing `a = 5, b = 100, c = 'x'` gave the bytes `25 03 78 00` with clang.

> **warn:** Which end of a storage unit bit-fields start from, whether they may straddle units, and the signedness of a plain `int` bit-field are all implementation-defined in C (cppreference lists them). Two compilers or two ABIs can lay out the same bit-field struct differently, so never use bit-fields to match a wire format or a hardware register; use shifts and masks on a fixed-width integer instead.

```
#include <stdlib.h>

struct vec {
    size_t n;
    double data[];   /* flexible array member: no size */
};

struct vec *vec_new(size_t n) {
    struct vec *v = malloc(sizeof(struct vec) + n * sizeof(double));
    if (v) v->n = n;
    return v;          /* v->data[0] .. v->data[n - 1] are usable */
}

/* sizeof(struct vec) == 8 and offsetof(struct vec, data) == 8
   on arm64 and x86-64 (measured). */
```
*A flexible array member is a last member declared with empty brackets. sizeof leaves it out, so you allocate the header plus the elements in one block. Such a struct cannot be an array element or a member of another struct.*

**Quiz:** What is `sizeof(union U)` for `union U { char s[13]; int i; };` on x86-64?
A. 13
B. 16
C. 17
D. 20

*Answer:* B. 16. A union's size is its largest member, 13 bytes for s, rounded up to the union's alignment, which is 4 because of i. 13 rounded up to a multiple of 4 is 16. 17 would add the members instead of overlapping them.

**Quiz:** `struct Q { char a; struct { short s; char t; } in; char b; };` on x86-64. What are `offsetof(Q, in)` and `sizeof(Q)`?
A. 1 and 6
B. 2 and 7
C. 2 and 8
D. 4 and 12

*Answer:* C. 2 and 8. The inner struct has s at 0 and t at 2, ends at 3 and rounds up to 4 with alignment 2. In Q, a is at 0 and in needs alignment 2, so it starts at 2 and fills 2 to 5. b sits at 6, the data ends at 7, and the size rounds up to a multiple of 2: 8.

**Quiz:** What is `sizeof(struct T)` for `struct T { int i; char c; };` on x86-64?
A. 8
B. 5
C. 16
D. 6

*Answer:* A. 8. i is at 0 (4 bytes), c at 4, so the data ends at 5. The struct alignment is 4 (from int), so the size rounds up to 8. The 3 bytes of tail padding keep `i` aligned in every element of a `struct T` array.

**Quiz:** `struct S { char a; double d; char b; };` on x86-64. What are `offsetof(S, d)` and `sizeof(S)`?
A. 8 and 17
B. 1 and 10
C. 4 and 16
D. 8 and 24

*Answer:* D. 8 and 24. a at 0, then padding to 8 for d (alignment 8), d fills 8 to 15, b at 16, end at 17, rounded up to a multiple of 8 gives 24.

## Lesson 3: Shrinking a struct by reordering its fields

C never reorders fields: the standard requires increasing addresses in declaration order. So the order *you* write is the order you get, and a careless order can waste a lot of space. The fix, described in Eric Steven Raymond's *The Lost Art of Structure Packing* and illustrated in the Linux kernel's unaligned-access guide, is simple: **declare fields in decreasing order of alignment**.

Take a five-field record: `struct M { char a; int b; char c; double d; short e; };`. It holds 1 + 4 + 1 + 8 + 2 = 16 bytes of data. Run the layout rule on it before looking at the figure.

**Predict:** What is `sizeof(struct M)` on a 64-bit target, and what would it be if you sorted the fields as `double d; int b; short e; char a; char c;`?

*Answer:* **32 bytes**, then **16 bytes**. In declaration order: a at 0, 3 pad, b at 4, c at 8, 7 pad, d at 16, e at 24, 6 tail pad. Sorted by alignment, every field lands right where the previous one ended (d 0, b 8, e 12, a 14, c 15) and 16 is already a multiple of 8. clang on arm64 and x86-64 agree.

**Animation: struct M: declaration order versus sorted by alignment**
1. Declaration order. a (1 byte) forces 3 padding bytes before int b, and c forces 7 more before double d.
2. Six bytes of tail padding round 26 up to 32. Total: 16 bytes of padding for 16 bytes of data.
3. Sorted by decreasing alignment (8, 4, 2, 1, 1). Each field starts exactly where the previous one ended, and the struct needs no padding at all.
4. Result: 16 bytes instead of 32, the same data. The second row is now unused memory you get back.

Why it works: with fields sorted by decreasing alignment, every offset after a field of alignment $a$ is still a multiple of every smaller power of two that follows. That rests on one fact from lesson 2: every type's size is a multiple of its own alignment. So after the fields of alignment 8 the offset is a multiple of 8, which is also a multiple of 4, 2 and 1, and the same holds at each step down. Padding can then only appear at the end. Sorting does not always remove tail padding: our `{void *p; short s; char c;}` still ends at 11 and rounds up to 16, but that beats 24.

**Animation: Memory for one million elements (MB, 1 MB = 10^6 bytes)**
1. Simple model: an array of one million structs costs exactly 10^6 x sizeof bytes. The three-field struct drops from 24 MB to 16 MB.
2. struct M halves, from 32 MB to 16 MB. Same fields, same values, only the declaration order changed.

Smaller structs also mean fewer cache lines touched. A CPU cache does not fetch single bytes from memory: it copies fixed-size, aligned blocks called cache lines, so reading one byte brings in its whole line. As a simplified model with a 64-byte cache line (Apple's M-series chips report 128 via `sysctl hw.cachelinesize`, a macOS command that reads hardware settings from the kernel), a line holds 4 of the 16-byte structs but only 2.67 of the 24-byte ones, so some elements straddle two lines and a scan pulls in 50% more memory, because the whole array is 1.5 times as large (24 bytes per element instead of 16). Lesson 7 measures what layout costs on a real scan.

Finding holes in a large codebase by hand is tedious. `pahole` (from the dwarves tools) reads the debug info of a compiled binary (DWARF, the standard format compilers emit with `-g` that records every struct's fields, types and offsets; the dwarves tools are named after it) and prints every struct with its offsets, holes and cache-line boundaries; `pahole --reorganize` suggests an order that removes holes. `-Wpadded` gives the same information as compiler warnings.

> **warn:** Do not reorder blindly. If a struct's layout is part of a file format, a network protocol, a hardware register map or an ABI shared with other code, changing the order changes the bytes and breaks every reader. Reordering is safe only for structs that are private to one build of your program.

**Quiz:** The kernel docs use `struct foo { u16 field1; u32 field2; u8 field3; };`. (`u16`, `u32` and `u8` are the kernel's unsigned 16-, 32- and 8-bit integers.) What are its size before and after reordering to `u32, u16, u8`?
A. 8 then 8
B. 12 then 8
C. 7 then 7
D. 12 then 7

*Answer:* B. 12 then 8. Original: field1 at 0, 2 pad, field2 at 4, field3 at 8, end at 9, rounded to a multiple of 4 gives 12. Reordered: 0, 4, 6, end at 7, rounded to 8. The 1 trailing byte remains, which is why it is not 7.

**Quiz:** Which change can never shrink a C struct?
A. Moving the char fields to the end
B. Reordering fields so larger alignments come first
C. Moving a pointer field from the end to the front of a struct whose other fields are all pointers
D. Replacing an int field with a short when the values fit

*Answer:* C. Moving a pointer field from the end to the front of a struct whose other fields are all pointers. If every field is a pointer, every offset is already a multiple of 8 and there is no padding to remove, so moving one pointer changes nothing. The other options can each remove padding or bytes.

## Lesson 4: Overriding the rules: packed, alignas and unaligned data

Sometimes the default layout is wrong for the job. Two knobs exist, and they pull in opposite directions:

- **Lower** the alignment to remove padding: GCC and Clang's `__attribute__((packed))`, Rust's `#[repr(packed)]`.
- **Raise** the alignment: C11 `_Alignas` (`alignas` in `<stdalign.h>`, a keyword in C23), GCC's `aligned` attribute, Rust's `#[repr(align(N))]`.

Packing is for data whose byte layout is fixed by something outside your program. Say a wire format (the exact byte layout of a message sent over a network) sends a 1-byte type followed by a 4-byte length. Here `uint8_t` and `uint32_t` are the fixed-width unsigned integers from `<stdint.h>`, exactly 8 and 32 bits. A normal struct `{uint8_t type; uint32_t len;}` is 8 bytes with `len` at offset 4. GCC's docs say `packed` on a struct places each member "to minimize the memory required": now `len` is at offset 1 and the struct is 5 bytes, matching the wire. It matches the byte *positions* only: the wire also fixes the order of the four bytes inside `len`, which lesson 6 deals with.

**Animation: A 1-byte type plus a 4-byte length, normal versus packed**
1. Normal layout: len (alignment 4) starts at offset 4 after 3 bytes of padding. sizeof is 8.
2. Packed: the struct's alignment drops to 1, len starts at offset 1 and sizeof is 5. These are the exact bytes on the wire.
3. The price: len at offset 1 is misaligned. The compiler knows this and emits safe (slower) byte-wise or unaligned loads when you write h.len.

The kernel docs make the key point: the compiler "is aware of the alignment constraints" of a packed struct and generates extra instructions so field accesses are safe, at a performance cost. The danger starts when you take a field's **address**. `uint32_t *q = &h.len;` produces an ordinary `uint32_t *` that the compiler assumes is 4-aligned. Clang warns: `taking address of packed member 'len' ... may result in an unaligned pointer value [-Waddress-of-packed-member]`.

**Animation: Reading a length out of a byte buffer**
1. A parser gets a byte buffer whose bytes 1 to 4 hold a length. Say buf itself is 4-aligned, as stack and malloc buffers usually are.
2. The cast makes a uint32_t pointer to buf + 1. That address is 1 mod 4, so the conversion is already undefined behavior in C.
3. Built with clang -fsanitize=alignment, where UBSan (the undefined behavior sanitizer) checks each access at run time, the load is caught on arm64. A normal optimized (-O2) build happened to return the right value, so this bug survives testing.
4. The fix: memcpy the 4 bytes into a properly aligned local. Byte copies have no alignment requirement, and clang -O2 on arm64 compiles this to a single ldur load (a plain load at byte offset 1; arm64 loads accept unaligned addresses).

> **tip:** To read a multi-byte value from an arbitrary offset in a buffer, use `memcpy` (or the kernel's `get_unaligned()` / `put_unaligned()`). Both are recommended by the kernel's unaligned-access guide. Never cast `buf + k` to a wider pointer type.

Raising alignment goes the other way. `struct Counter { alignas(64) long n; };` has alignment 64, so `sizeof` becomes 64 (clang `-Wpadded`: "padding size of 'struct Counter' with 56 bytes") and each element of an array starts on its own 64-byte boundary, for example to give each thread's counter a separate cache line. That matters because cores keep their caches consistent a whole line at a time: if two threads keep writing counters that share one line, each write takes the line away from the other core, and both slow down even though they never touch the same counter. This is called false sharing, and lesson 7 measures it. GCC's docs note `aligned` can only *increase* a struct's alignment; to decrease it you need `packed`.

Heap memory needs care here. `malloc` only guarantees fundamental alignment (16 on x86-64 Linux), so a 64-aligned struct needs `aligned_alloc(64, size)`. C11 required its `size` to be an integral multiple of the alignment. C17 dropped that rule (defect report 460), and C23 only requires a supported alignment, but some C libraries still refuse other sizes: on macOS, `aligned_alloc(64, 100)` returned a null pointer. Round the size up to a multiple of the alignment and it works everywhere.

**Quiz:** You pack `struct {char c; void *p; short s;}` to 11 bytes and store an array of them. On x86-64, where is `arr[1].p` relative to an 8-aligned array base?
A. Offset 8, because only the first element is packed
B. Offset 12, so loads through `&arr[1].p` passed as a `void **` are misaligned
C. Offset 16, because arrays re-add padding
D. Offset 9, which is aligned because the struct is packed

*Answer:* B. Offset 12, so loads through `&arr[1].p` passed as a `void **` are misaligned. Packing drops the struct alignment to 1 and the size to 11, so arr[1] starts at 11 and its p at 11 + 1 = 12, which is 4 mod 8. Direct field access is compiled safely, but a `void **` taken from it is a misaligned pointer.

**Quiz:** Which is the right tool to give each of 8 per-thread counters its own 64-byte region in a static array?
A. __attribute__((packed)) on the counter struct
B. Casting the array to char *
C. Sorting the fields by alignment
D. alignas(64) on the counter field (or Rust #[repr(align(64))])

*Answer:* D. alignas(64) on the counter field (or Rust #[repr(align(64))]). Raising the alignment to 64 makes sizeof a multiple of 64, so every array element starts on a 64-byte boundary. Packing does the opposite and reordering cannot add space.

## Lesson 5: Strict aliasing: which pointer casts C lets you read through

Here is a tiny job: a `float f = 1.0f;` is stored as 4 bytes, and you want to see them as an integer. The tempting line is `uint32_t u = *(uint32_t *)&f;`. Alignment is not the problem this time, since `float` and `uint32_t` both have alignment 4 on our targets. It is still undefined behavior, because of a second rule about pointer casts. Lesson 1 asked *where* an object may start; this lesson asks *through which types* it may be read.

Two terms first. An **lvalue** is an expression that designates an object, such as `x`, `*p` or `s.f`. C11 explains the name: it comes from the assignment `E1 = E2`, whose left operand must be one, and suggests reading it as "locator value". Two lvalues that designate the same object **alias** each other: the object goes by two names.

Every object has an **effective type** (C11 6.5, paragraph 6). For a declared variable it is the declared type, so `int x;` has effective type `int`. Memory from `malloc` has no declared type; it takes the type of the last non-character store into it, or of the object `memcpy` copied in.

Paragraph 7 then lists the only lvalue types allowed to access an object. Its footnote says the intent is to specify when an object may or may not be aliased:

1. a type compatible with the effective type (for `int`, that is `int`),
2. a qualified version of it (`const int`, `volatile int`),
3. the signed or unsigned variant (`unsigned int`),
4. an aggregate (a struct or array) or union type that contains one of those among its members: a whole-struct copy `t = s` of a real `struct S { int a; }` object may access the int inside it, but casting a lone `int`'s address to `struct S *` is not covered,
5. a character type (`char`, `signed char`, `unsigned char`).

**Animation: Which pointer types may read a declared int**
1. Start with one int object. Its effective type is int because it was declared that way.
2. Rules 1 to 3: the same type, a qualified version and the unsigned variant may all read and write x.
3. Rule 5: any character type may read x. That is how memcpy and byte dumps are allowed to see every object.
4. Everything else is UB: float and long are not on the list, and GCC's manual warns that even casting &x to a union pointer is undefined. Rule 4 is about a real struct S object, whose int member a struct S lvalue (a whole-struct copy) may access.

Why have such a rule? It lets the compiler skip work. If a function receives an `int *` and a `float *`, the rule says they cannot designate the same object, so a store through one cannot change what the other reads. The compiler can then keep a value in a register instead of reloading it from memory after every store. GCC calls this `-fstrict-aliasing` and documents it as "optimizations based on the type of expressions", turned on at `-O2`, `-O3` and `-Os`. C99's `restrict` qualifier is the manual version of the same promise: marking two pointer parameters `restrict` tells the compiler they never point at overlapping objects, even when the types match.

**Predict:** `foo` below stores 1 through an `int *`, stores 0.0f through a `float *`, and returns the int. Called as `foo(&x, (float *)&x)` with both pointers aimed at the same `int x`, what does it return at `-O0`, and at `-O2`?

```
int foo(int *i, float *f) {
    *i = 1;
    *f = 0.0f;
    return *i;
}
```

*Answer:* **0 at -O0, 1 at -O2**, measured with both gcc 14 and Apple clang on arm64. The float 0.0f has all 32 bits zero, so the second store really does set x to 0 in memory. At -O2 the compiler assumed a `float *` cannot point at an `int`, so it never reloaded x and returned the 1 it had just stored. Adding `-fno-strict-aliasing` brings back 0.

**Animation: The same call at -O0 and at -O2**
1. The cast hands foo two pointers to the same 4 bytes. Nothing checks this at run time.
2. Storing 1 through i writes the int 1 into x.
3. Storing 0.0f through f overwrites the same 4 bytes with 00 00 00 00, the bit pattern of 0.0f. In memory, x is now 0.
4. At -O0 the compiler reloads *i from memory before returning, so foo sees the float store and returns 0.
5. At -O2 clang emitted mov w0, #1: it reasoned that a float store cannot change an int and returned the constant. Memory says 0, foo says 1. gcc 14 -O2 does the same.
6. With -O2 -fno-strict-aliasing the reload comes back (ldr w0, [x0]) and foo returns 0 again. The flag hides the bug; it does not make the code valid C.

> **warn:** "It works in my debug build" proves nothing here. Aliasing bugs are invisible at -O0 and appear only when the optimizer uses the rule, often after an unrelated change lets it inline a function. Like the misaligned cast in lesson 4, the bug is in the source, whatever the build happens to do.

So how *do* you look at an object's bytes as another type? There are three legal ways:

- `memcpy` the bytes into a variable of the new type. This is the general answer and works in C and C++.
- Read through `unsigned char *`, one byte at a time (rule 5).
- Write one union member and read another. C11 footnote 95 calls this "type punning" and says the bytes are reinterpreted in the new type. GCC's manual notes that in ISO C++ it is undefined behavior (GCC allows it as an extension). For a float, clang -O2 on arm64 compiles both the `memcpy` and the union version to a single `fmov w0, s0` (move the float register into an integer register).

```
#include <stdint.h>
#include <string.h>

uint32_t float_bits(float f) {
    uint32_t u;
    memcpy(&u, &f, sizeof u);    /* legal in C and C++ */
    return u;
}

uint32_t float_bits_union(float f) {
    union { float f; uint32_t u; } pun = { .f = f };
    return pun.u;                /* legal in C, not in ISO C++ */
}

/* float_bits(1.0f) == 0x3f800000.
   clang -O2, arm64: both functions are   fmov w0, s0 ; ret */
```
*Two legal ways to read a float's bits. Neither costs a real memory copy.*

Look back at lesson 4's `read_len`, which cast `buf + 1` to `const uint32_t *`. That line broke *two* rules. The address was misaligned, and the buffer's effective type is `unsigned char`, which a `uint32_t` lvalue may not read: the character exception runs one way only. A `char *` may read any object, but other types may not read a `char` array. The `memcpy` fix from lesson 4 repairs both at once, which is why it is the standard tool.

Rust gives you the same tools without the trap (lesson 8 covers Rust layout; `f32` is its 32-bit float and `u32` its 32-bit unsigned integer). `f32::to_bits` returns a float's bits as a `u32`, and `u32::from_ne_bytes` (ne: native endian) builds an integer from a byte array. The documentation for the unsafe `std::mem::transmute` (which reinterprets one type's bytes as another type) recommends `from_ne_bytes` and its `from_le_bytes` / `from_be_bytes` siblings instead of transmuting raw bytes.

> **key:** Read an object only through its own type (give or take signedness and qualifiers), a struct or union that really contains it, or a character type. To reinterpret bytes as another type, copy them with `memcpy`; never cast the pointer to read the bytes as another type.

**Quiz:** Which of these reads of `double d = 2.0;` is defined behavior in C?
A. `unsigned char b0 = *(unsigned char *)&d;`
B. `long bits = *(long *)&d;` (both 8 bytes, alignment 8)
C. `int lo = *(int *)&d;`
D. `float f = *(float *)&d;`

*Answer:* A. `unsigned char b0 = *(unsigned char *)&d;`. Character types may read any object, so reading one byte of d through `unsigned char *` is fine. long has the same size and alignment as double here, but size and alignment do not matter to the aliasing rule: only the types on the list in 6.5 paragraph 7 may read a double.

**Quiz:** A packet arrives in `unsigned char pkt[64];`. Which line reads a 32-bit field at offset 8 without undefined behavior?
A. `uint32_t v = *(uint32_t *)(pkt + 8);` since offset 8 is 4-aligned
B. `uint32_t v = *(volatile uint32_t *)(pkt + 8);`
C. `uint32_t v; memcpy(&v, pkt + 8, 4);`
D. `uint32_t v = ((uint32_t *)pkt)[2];`

*Answer:* C. `uint32_t v; memcpy(&v, pkt + 8, 4);`. The array's effective type is unsigned char, and a uint32_t lvalue may not read it, aligned or not; volatile does not change the type rule. memcpy copies the bytes through character access, so it is always allowed and compiles to one load.

## Lesson 6: Byte order: reading and writing multi-byte fields on the wire

Store the 4-byte value `uint32_t x = 0x0A0B0C0D;` and look at its bytes with an `unsigned char *` (legal, as lesson 5 showed). On arm64 the bytes at increasing addresses are `0D 0C 0B 0A`: the byte worth the least comes first. Packing in lesson 4 decided *where* each field sits; nothing so far decided the order of the bytes *inside* a field.

That order is the **byte order**, or **endianness**. A **little-endian** machine stores the least significant byte (LSB, the one worth the least, `0D` here) at the lowest address; a **big-endian** machine stores the most significant byte (MSB, `0A`) there. Danny Cohen borrowed the names in a 1980 note, *On Holy Wars and a Plea for Peace*, from the Big-Endians and Little-Endians of Swift's *Gulliver's Travels*, who went to war over which end of an egg to break.

**Animation: 0x0A0B0C0D in memory, little-endian versus big-endian**
1. Made-up addresses. The value has four bytes: 0A is the most significant, 0D the least.
2. Little-endian (x86-64 and arm64): the least significant byte 0D goes at the lowest address. This is what the arm64 build printed.
3. Big-endian, also called network byte order: the most significant byte 0A comes first, the order you write the number in.
4. Same four bytes, opposite meaning: a little-endian CPU that loads the big-endian row reads 0x0D0C0B0A, a different number. Nothing in the bytes says which order was meant.

Which order does a file or protocol use? Whatever its specification says. Internet protocols send multi-byte numbers most significant byte first, which the byteorder(3) manual page calls **network byte order**, while the CPU's own order is the **host byte order**. x86 and x86-64 are little-endian, and SPARC and older POWER systems are big-endian, though POWER and arm64 can run in either order and today's Linux on POWER mostly runs little-endian (ppc64le). The arm64 build measured above is little-endian too. So on these machines host and network order differ.

**Predict:** Lesson 4's packed header is `struct __attribute__((packed)) hdr { uint8_t type; uint32_t len; };`. The wire carries type 1 and length 300, big-endian: `01 00 00 01 2C`. You `memcpy` those 5 bytes into a `struct hdr` on a little-endian machine. What is `h.len`?

*Answer:* **738263040**, not 300. The struct puts len's bytes in the right place (offsets 1 to 4), but the CPU reads `00 00 01 2C` least significant byte first, giving 0x2C010000 = 738263040. The program printed exactly that, and `ntohl(h.len)` printed 300.

```
#include <arpa/inet.h>   /* ntohl */
#include <stdint.h>
#include <stdio.h>
#include <string.h>

struct __attribute__((packed)) hdr { uint8_t type; uint32_t len; };

int main(void) {
    uint32_t x = 0x0A0B0C0D;
    unsigned char m[4];
    memcpy(m, &x, 4);
    printf("in memory: %02X %02X %02X %02X\n", m[0], m[1], m[2], m[3]);

    unsigned char wire[5] = {0x01, 0x00, 0x00, 0x01, 0x2C}; /* type 1, len 300 */
    struct hdr h;
    memcpy(&h, wire, sizeof h);
    printf("h.len raw  = %u (0x%08X)\n", h.len, h.len);
    printf("ntohl(len) = %u\n", ntohl(h.len));
}

/* Output (clang -O2, arm64):
in memory: 0D 0C 0B 0A
h.len raw  = 738263040 (0x2C010000)
ntohl(len) = 300 */
```
*The packed struct gets the positions right and the value wrong until the byte order is converted.*

The classic fix converts at the boundary. `<arpa/inet.h>` (from POSIX, the standard Unix programming interface) has `htonl`, `htons`, `ntohl` and `ntohs`: h is host, n is network, and the final l or s is the old name of the size, long for the 32-bit and short for the 16-bit version (the prototypes take `uint32_t` and `uint16_t`). On a big-endian host they do nothing; on a little-endian one they reverse the bytes. The `<endian.h>` header of glibc (the GNU C library used by most Linux systems) adds explicit versions for both orders and all three sizes, such as `be32toh`, `htole32` and `be64toh` (the BSDs put them in `<sys/endian.h>`), per endian(3).

A sturdier fix never loads the field as a whole. Read single bytes and **shift** each into place: shifting left by 24 multiplies a byte by $2^{24}$, so it lands in the most significant position. Single-byte reads have no alignment requirement and no byte order, so the same source is correct on every host, at any offset, and needs no packed struct. Compilers recognize the pattern: clang -O2 turned the function below into one 4-byte load plus `rev` on arm64 and `bswapl` on x86-64 (both reverse the bytes of a register), and gcc 14 matched it on arm64.

**Animation: Assembling a big-endian length byte by byte**
1. The length field holds 70000, sent big-endian as 00 01 11 70. Start from 0.
2. b[0] = 00 is the most significant byte. Shifting it left by 24 puts it in the top byte; it contributes nothing here.
3. b[1] = 01 shifted left by 16 is 0x00010000, which is 65536.
4. b[2] = 11 shifted left by 8 adds 0x1100 (4352).
5. b[3] = 70 is the least significant byte and goes in unshifted (112). 65536 + 4352 + 112 = 70000.
6. Returned value 70000 on any host. The code never asked which order the CPU uses.

```
#include <stdint.h>
#include <stdio.h>

/* Wire format, 7 bytes: type u8, len u32 big-endian, flags u16 big-endian */
struct msg { uint8_t type; uint32_t len; uint16_t flags; };  /* 12 bytes in memory */

void put_msg(unsigned char out[7], const struct msg *m) {
    out[0] = m->type;
    out[1] = m->len >> 24; out[2] = m->len >> 16;
    out[3] = m->len >> 8;  out[4] = m->len;
    out[5] = m->flags >> 8; out[6] = m->flags;
}

struct msg get_msg(const unsigned char in[7]) {
    struct msg m;
    m.type  = in[0];
    m.len   = (uint32_t)in[1] << 24 | (uint32_t)in[2] << 16 |
              (uint32_t)in[3] << 8  | in[4];
    m.flags = (uint16_t)(in[5] << 8 | in[6]);
    return m;
}

int main(void) {
    struct msg m = { 2, 70000, 0x8001 };
    unsigned char wire[7];
    put_msg(wire, &m);
    for (int i = 0; i < 7; i++) printf("%02X ", wire[i]);
    struct msg r = get_msg(wire);
    printf("\ntype=%u len=%u flags=0x%04X\n", r.type, r.len, r.flags);
}

/* Output:
02 00 01 11 70 80 01
type=2 len=70000 flags=0x8001 */
```
*A full worked example: the in-memory struct keeps its natural, padded layout (12 bytes), and only the 7 wire bytes have a fixed format.*

Rust builds this into the integer types: `u32::from_be_bytes([0x00, 0x01, 0x11, 0x70])` is 70000, `u16::from_be_bytes` reads the flags, and `to_be_bytes` / `to_le_bytes` go the other way (`0x0A0B0C0Du32.to_le_bytes()` printed `[0d, 0c, 0b, 0a]`). The byte array is copied by value, so there is no alignment or aliasing question at all.

> **key:** Wire formats fix two things: where each field sits and the byte order inside it. Pick the order in the format's specification, then convert at the edge with shifts, `from_be_bytes` or `ntohl`, and keep ordinary structs inside the program.

**Quiz:** A little-endian host reads the big-endian 4-byte field `00 00 01 00` (the value 256) with a plain `memcpy` into a `uint32_t` and no conversion. What value does it get?
A. 256
B. 1
C. 16777216
D. 65536

*Answer:* D. 65536. Little-endian means the first byte is least significant: 0x00 + 0x00 x 2^8 + 0x01 x 2^16 + 0x00 x 2^24 = 65536. The bytes are right; their weights are reversed.

**Quiz:** Which way of reading a big-endian `uint32_t` at offset 3 of a received buffer is correct on both little- and big-endian hosts and at any alignment?
A. Shift and OR the four bytes, most significant first
B. Cast `buf + 3` to `uint32_t *` and call ntohl on the result
C. memcpy into a packed struct and read the field without conversion
D. Declare the field as a bit-field of width 32

*Answer:* A. Shift and OR the four bytes, most significant first. Byte reads have no alignment or byte order, so the shift-and-or decoder is correct everywhere and compiles to a load plus a byte reverse. The cast is misaligned and breaks the aliasing rule; the packed struct gets the order wrong on little-endian hosts; bit-field layout is implementation-defined.

## Lesson 7: Layout for the cache: arrays of structs versus structs of arrays

Lesson 3 said smaller structs touch fewer cache lines. Here is what that means with numbers. A particle system stores one million of these, 64 bytes each (6 x 4 + 4 + 36, no padding), and one loop moves every particle one unit to the right:

```
struct particle { float x, y, z, vx, vy, vz; int id; char name[36]; };
for (i = 0; i < N; i++) p[i].x += 1.0f;
```

The loop uses 4 bytes per particle. Recall the model: the cache moves memory in aligned lines, 64 bytes in our simplified model, so touching one byte costs its whole line.

**Predict:** With N = 1,000,000, how many bytes of memory does that loop pull through the cache? And how many if the x values sat in their own array, `float x[N]`?

*Answer:* **64 MB versus 4 MB.** Each 64-byte particle fills exactly one line, so the loop touches 1,000,000 lines and uses 4 of every 64 bytes. A plain `float x[N]` packs 16 x values per line: 4,000,000 bytes, every byte useful.

**Animation: One 64-byte cache line, in 4-byte slots**
1. Array of structs (AoS): one line holds one whole particle. Six floats, the id, then the 36-byte name in nine slots.
2. The loop reads only x. The other 60 bytes were fetched anyway: 4 / 64 = 6.25 percent of the traffic is useful.
3. Struct of arrays (SoA): each field gets its own array, so a line of the x array holds the x of 16 consecutive particles.
4. Every byte fetched is used: 100 percent. The same loop now touches 62,500 lines instead of 1,000,000.

$$
\text{bytes moved} = N \cdot 64 = 64\ \text{MB (AoS)}, \qquad N \cdot 4 = 4\ \text{MB (SoA)}, \qquad \text{useful fraction} = \tfrac{4}{64} = 6.25\%
$$
*Simple model with 64-byte lines and N = 1,000,000. The ratio is just sizeof(struct particle) divided by sizeof(float).*

**Animation: Moving every x once, N = 1,000,000**
1. The model: 64 MB versus 4 MB of memory traffic for the same 4 MB of useful data.
2. Measured on arm64, best of 20 runs: 0.87 ms versus 0.068 ms, about 13 times faster. Simplified: the 4 MB array also fits in a large on-chip cache, which adds to the gap.

AoS is not wrong: a loop that reads every field of each particle uses the whole line either way, and AoS keeps one particle's fields together. The rule is to group data the way it is *accessed*. Ulrich Drepper's *What Every Programmer Should Know About Memory* gives the same advice for structs: put the field most likely to be needed first (the "critical word"), keep fields used together next to each other, and split off what a hot loop never reads.

That last idea is **hot/cold splitting**. *Hot* fields are read in tight loops; *cold* ones rarely. Drepper's example is an order record where a frequent job sums the payments, so the buyer fields are dragged into the cache for nothing; Drepper suggests splitting the structure in two. Take a 128-byte user record where a scan only checks `flags`. Keep a 16-byte hot part, four per 64-byte line, and move the rest to a parallel cold array found by index:

```
struct user      { uint64_t id; uint32_t flags; uint32_t score;
                   char name[48]; char email[64]; };         /* 128 bytes */

struct user_hot  { uint64_t id; uint32_t flags; uint32_t cold; }; /* 16 bytes */
struct user_cold { uint32_t score; char name[48]; char email[64]; };

/* Scan 1,000,000 records for a flag bit (best of 20, arm64):
   struct user[]      128 MB touched   4.06 ms
   struct user_hot[]   16 MB touched   0.22 ms */
```
*Hot/cold split by index. The cold array is only touched when a match needs the name or email.*

To see where lines break in a real struct, `pahole` prints cache-line markers between fields, using the current CPU's line size unless you pass `--cacheline_size`. This excerpt is from its manual page, run on a Linux kernel struct:

```
struct perf_event * ptrace_bps[4];  /* 0x38 0x20 */
/* --- cacheline 1 boundary (64 bytes) was 24 bytes ago --- */
long unsigned int   debugreg6;      /* 0x58  0x8 */
...
/* size: 4352, cachelines: 68, members: 20 */
```

The array starting at 0x38 (56) runs to 88, straddling the first boundary at 64, which is what the "24 bytes ago" marker tells you.

Layout matters between threads too. Lesson 4 introduced false sharing: two counters in one cache line, written by two cores. A core must own a line exclusively before it writes it, so the line keeps moving between the two cores' caches even though they never touch the same counter. Drepper measures this effect with threads that only increment a memory location. Here is the same experiment, using C11 atomics (`atomic_fetch_add`, an increment that is safe when several threads run it at once).

**Animation: Two counters in one cache line**
1. Simplified coherence model: a core needs the line in an exclusive state before it may write. Core 0 has it and increments a.
2. Core 1 wants to increment b, which lives in the same line. It must take the line, and Core 0's copy is invalidated.
3. Core 0's next a++ needs the line back, and so on for every increment. The line ping-pongs although a and b are independent.
4. With alignas(64) each counter gets its own line. Each core keeps its line and no messages are needed.

```
#include <stdalign.h>
#include <stdatomic.h>

#define ITERS 100000000L
struct same  { atomic_long a; atomic_long b; };                          /* one line */
struct split { alignas(64) atomic_long a; alignas(64) atomic_long b; };  /* two lines */

static void *inc(void *p) {          /* run by two threads, one per counter */
    atomic_long *c = p;
    for (long i = 0; i < ITERS; i++)
        atomic_fetch_add_explicit(c, 1, memory_order_relaxed);
    return 0;
}

/* Wall time for both threads, 3 runs, clang -O2 on arm64:
   same line       0.93 s   1.25 s   0.90 s
   separate lines  0.21 s   0.25 s   0.26 s */
```
*The core of the benchmark (thread creation and timing omitted). `memory_order_relaxed` asks only for an atomic increment, with no ordering promise for other memory accesses. Same work, same instructions; only the addresses differ.*

**Animation: Two threads, 10^8 increments each (median of 3 runs)**
1. Median of 3 runs: 0.93 s sharing a line versus 0.25 s on separate 64-byte slots, about 3.7 times slower for no logical reason. That arm64 chip reports 128-byte lines, yet 64 bytes apart was enough, and alignas(128) gave the same result.

Finally, the `align_up` formula from lesson 1 is all you need to write a **bump allocator**, also called an arena: grab one big block, keep an offset, and for each request round the offset up to the type's alignment and bump it past the object. There is no per-object free; you release the whole arena at once, which makes it popular for parsers and per-request scratch memory.

```
#include <assert.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

struct arena { unsigned char *base; size_t cap, used; };

static void *arena_alloc(struct arena *a, size_t size, size_t align) {
    uintptr_t start = (uintptr_t)a->base + a->used;
    uintptr_t p = (start + align - 1) & ~(uintptr_t)(align - 1); /* align_up */
    size_t need = (p - (uintptr_t)a->base) + size;
    if (need > a->cap) return NULL;           /* out of space */
    a->used = need;
    return (void *)p;
}
#define NEW(a, T) ((T *)arena_alloc((a), sizeof(T), _Alignof(T)))

int main(void) {
    unsigned char *mem = malloc(256);   /* no declared type: any object may live here */
    struct arena a = { mem, 256, 0 };
    char   *c = NEW(&a, char);
    double *d = NEW(&a, double);
    short  *s = NEW(&a, short);
    assert((uintptr_t)d % _Alignof(double) == 0);
    assert((uintptr_t)s % _Alignof(short) == 0);
    printf("c@%td d@%td s@%td used=%zu\n", (unsigned char *)c - mem,
           (unsigned char *)d - mem, (unsigned char *)s - mem, a.used);
    free(mem);
}

/* Output: c@0 d@8 s@16 used=18 */
```
*A complete arena. The char takes offset 0, the double is rounded up to 8 (7 bytes skipped) and the short lands at 16. The asserts pass. Watch out: the block comes from malloc because a declared char array has effective type unsigned char, so storing a double in one is, strictly, outside the rules of lesson 5, even though real allocators do it.*

> **key:** Lay data out the way your hottest loop reads it: fields used together in the same line, fields read alone in their own array, rarely used fields out of the way, and data written by different threads on different lines.

**Quiz:** A physics step reads all six of x, y, z, vx, vy, vz for every particle and ignores id and name. Which layout moves the fewest bytes?
A. The 64-byte AoS struct, since each particle is one line
B. A 24-byte struct of the six floats, with id and name in a separate cold array
C. Keeping AoS but adding alignas(64) to each particle
D. Reordering the fields so name comes first

*Answer:* B. A 24-byte struct of the six floats, with id and name in a separate cold array. The step needs 24 of 64 bytes per particle. Splitting the six floats into their own 24-byte struct (or into six arrays) moves 24 MB instead of 64 MB for a million particles. alignas and reordering do not change the 64 bytes each particle drags in.

**Quiz:** Eight threads each update `counts[t]` in `long counts[8];`, and it runs slower with 8 threads than with 1. What is the likely cause and fix?
A. The array is misaligned; use aligned_alloc(8, ...)
B. long is too small; use int64_t
C. All eight counters share one 64-byte line; give each its own line with alignas(64) or padding
D. The compiler reorders the array; mark it volatile

*Answer:* C. All eight counters share one 64-byte line; give each its own line with alignas(64) or padding. 8 x 8 = 64 bytes, so the counters fit in one 64-byte line, or two if the array straddles a boundary, and every write steals a line from the other cores: false sharing. Padding each counter to its own line removes the traffic, as the measurement in this lesson showed.

## Lesson 8: Rust layout: default repr, repr(C), and niches

Rust follows the same alignment rules (the Reference: a value of alignment n "must only be stored at an address that is a multiple of n", and "the size of a value is always a multiple of its alignment"). What differs is field order. For the default representation, the Reference guarantees only that fields do not overlap, each field's offset is divisible by its alignment, and the struct is at least as aligned as its fields. **The ordering does not have to match the declaration.**

The Rust examples use its primitive types: `u8`, `u16` and `u64` are unsigned integers of 8, 16 and 64 bits, `i32` a signed 32-bit integer, `f32` and `f64` are 32- and 64-bit floats, and `*const u8` is a raw pointer to a `u8`, like C's `const uint8_t *`. `std::mem::size_of` and the `offset_of!` macro report sizes and field offsets, like C's `sizeof` and `offsetof`, and rustc is the Rust compiler.

**Animation: struct D { c: u8, p: *const u8, s: u16 } in Rust**
1. With #[repr(C)], Rust uses the C algorithm from lesson 2: declaration order, 24 bytes, the same as the C struct.
2. Default repr, measured with offset_of! on rustc 1.90: p at 0, s at 8, c at 10, size 16. The compiler sorted the fields for us.
3. That exact order is an implementation detail, not a promise. Code must not depend on it; a future compiler may pick another order.

Our five-field `struct M` from lesson 3 behaves the same way: 16 bytes in Rust's default repr (measured: d at 0, b at 8, e at 12, a at 14, c at 15), with no hand-sorting. In C you must sort; in Rust you get it for free unless you opt out.

You opt out with `#[repr(C)]` whenever the layout must be predictable: passing a struct to C through FFI (foreign function interface: calling code written in another language), mapping a file or hardware buffer, or `transmute` (`std::mem::transmute`, which reinterprets one type's bytes as another type). The modifiers mirror C: `#[repr(C, packed)]` (alignment 1, no inter-field padding) and `#[repr(C, align(64))]`. The Reference adds a safety rule C lacks: references to unaligned fields of a packed struct are not allowed, because a Rust reference (`&T`) is a pointer the compiler always treats as non-null and aligned for `T`, so a misaligned one is undefined behavior. Copy the field (`let x = e.f2;`) or use `ptr.read_unaligned()`, a raw-pointer method that copies the value out from any address.

**Animation: Sharing one struct across the C and Rust boundary**
1. C code lays out struct Bad in declaration order: c at 0, p at 8, s at 16, 24 bytes, and writes it to shared memory.
2. A Rust mirror marked #[repr(C)] goes through the same algorithm, so it agrees on every offset and the size.
3. Forget the attribute and Rust may put p at 0 and shrink the struct to 16 bytes. Its p would read C's c byte plus 7 padding bytes: garbage, with no compile error.

Rust's layout freedom buys one more trick: **niches**. `Option<T>` is Rust's standard "maybe a value" type: it is either `Some(value)` or `None`. To tell the two apart it normally stores a hidden tag, a small extra field saying which one it holds. A niche is a bit pattern that a type can never legally hold, which the compiler can reuse to mean `None` instead of adding a tag. A reference `&T` can never be null, so `Option<&T>` can use the null value to mean `None` and needs no separate tag. The `std::option` docs guarantee that `Option<T>` has the same size, alignment and call ABI as `T` for `&U`, `&mut U` (a reference you can write through), `Box<U>`, `NonNull<U>`, function pointers and the `NonZero` integers. `Box<U>` is Rust's owning pointer to a heap value and `NonNull<U>` a raw pointer promised never to be null; every type on the list has one value it can never hold, zero, and that is the niche. This is the "null pointer optimization".

**Animation: Sizes in bytes on a 64-bit target (rustc 1.90, measured)**
1. A reference is 8 bytes, and Option<&u64> is also 8: None is stored as the null pointer, which a reference can never be.
2. A u64 has no spare bit pattern, so Option<u64> needs a separate tag. With alignment 8, the 1-byte tag costs 8 bytes: total 16.

Enums carry data too. `enum Shape { Circle(f32), Rect(f32, f32), Empty }` needs room for its largest variant plus a tag saying which variant is live, rounded up to the alignment. Measured on rustc 1.90: `Shape` is 12 bytes (8 for `Rect` plus a tag padded to the alignment 4) and `enum Msg { Quit, Move { x: i32, y: i32 }, Write(u64) }` is 16. As with structs, the default layout is not promised.

For FFI, the Reference defines fixed layouts. A field-less enum with a **primitive representation** such as `#[repr(u8)]` has the size and alignment of that integer, so `#[repr(u8)] enum Color { Red = 1, Green = 2, Blue = 4 }` is 1 byte. On an enum with fields, `#[repr(u8)]` or `#[repr(C)]` gives a C-style tag plus a union of the variants.

Two more attributes complete the set. `#[repr(transparent)]` on a struct with one non-zero-sized field gives the struct exactly the layout **and call ABI** of that field, so a newtype (a one-field wrapper struct that gives a value its own type) like `struct Meters(f64)` is passed to C exactly as an `f64`. A `#[repr(C)]` struct keeps the ABI of a C struct, which the Reference notes is different. And Rust allows **zero-sized types**: `()` is guaranteed to have size 0 and alignment 1, a struct with no fields is size 0, and even `[(); 1000]` takes no bytes. C has no such type (an empty struct is not valid ISO C).

**Animation: Enum and wrapper sizes on a 64-bit target (rustc 1.90, measured)**
1. Data-carrying enums: largest variant plus a tag, rounded to the alignment. Shape is 8 + 4 = 12; Msg's u64 forces alignment 8, so its tag costs 8: 16.
2. repr(u8) pins a field-less enum to 1 byte, and repr(transparent) makes Meters exactly the 8 bytes of its f64.
3. Zero-sized types really are 0 bytes. They cost nothing in memory and are useful as markers.

> **key:** C keeps your field order and you are responsible for packing it well. Rust's default repr may reorder fields and use niches to save space, but promises no exact layout. Use `#[repr(C)]` whenever bytes cross a boundary your compiler does not control.

**Quiz:** You pass a Rust `struct Point { x: f32, y: f32, tag: u8 }` to a C function expecting `struct Point { float x; float y; uint8_t tag; }`. What must you add?
A. #[repr(C)]
B. Nothing, Rust always uses declaration order
C. #[repr(packed)]
D. #[repr(align(8))]

*Answer:* A. #[repr(C)]. Only #[repr(C)] guarantees the C algorithm: declaration order and C padding, giving the same 12 bytes. The default repr may reorder; packed would remove the tail padding C expects; align changes alignment but not order.

**Quiz:** Why is `size_of::<Option<Box<u8>>>()` equal to 8 on a 64-bit target?
A. Option is always pointer-sized
B. The compiler stores None in a global table
C. u8 has alignment 1, so the tag fits inside it
D. Box is never null, so null encodes None and no tag byte is needed

*Answer:* D. Box is never null, so null encodes None and no tag byte is needed. Box<U> is in the std::option list of types where Option<T> has the same size as T. Option is not always pointer-sized: Option<u64> is 16 bytes.

**Quiz:** A C library takes `double` arguments in meters. You wrap them in Rust as `struct Meters(f64);`. Which attribute guarantees a `Meters` is passed exactly like an `f64`?
A. #[repr(C)]
B. #[repr(transparent)]
C. #[repr(packed)]
D. None: a one-field struct is always passed like its field

*Answer:* B. #[repr(transparent)]. repr(transparent) gives the struct the layout and ABI of its single non-zero-sized field. repr(C) promises C struct layout, but the Reference notes a C struct's ABI can differ from the bare field's; the default repr promises nothing.

## Sources

- [ISO C11 draft N1570 (6.2.8 Alignment, 6.7.2.1, 7.22.3)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [cppreference: _Alignof / alignof (C)](https://en.cppreference.com/w/c/language/alignof)
- [cppreference: offsetof](https://en.cppreference.com/w/c/types/offsetof)
- [cppreference: aligned_alloc](https://en.cppreference.com/w/c/memory/aligned_alloc)
- [Eric S. Raymond: The Lost Art of Structure Packing](http://www.catb.org/esr/structure-packing/)
- [Linux kernel: Unaligned Memory Accesses](https://docs.kernel.org/core-api/unaligned-memory-access.html)
- [GCC manual: Common attributes (packed, aligned)](https://gcc.gnu.org/onlinedocs/gcc/Common-Attributes.html)
- [Clang: UndefinedBehaviorSanitizer (-fsanitize=alignment)](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [pahole(1) manual page](https://man.archlinux.org/man/pahole.1.en)
- [The Rust Reference: Type layout](https://doc.rust-lang.org/reference/type-layout.html)
- [Rust std::option: Representation](https://doc.rust-lang.org/std/option/index.html)
- [cppreference: Objects, effective type and strict aliasing (C)](https://en.cppreference.com/w/c/language/object)
- [GCC manual: Optimize Options (-fstrict-aliasing)](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [cppreference: Struct declaration (flexible array members)](https://en.cppreference.com/w/c/language/struct)
- [cppreference: Bit-fields (C)](https://en.cppreference.com/w/c/language/bit_field)
- [System V AMD64 psABI (x86-64 ABI)](https://gitlab.com/x86-psabis/x86-64-ABI)
- [Intel SDM via felixcloutier.com: MOVAPS](https://www.felixcloutier.com/x86/movaps)
- [byteorder(3): htonl, htons, ntohl, ntohs](https://man7.org/linux/man-pages/man3/byteorder.3.html)
- [endian(3): htobe32, be32toh and friends](https://man7.org/linux/man-pages/man3/endian.3.html)
- [Danny Cohen: On Holy Wars and a Plea for Peace (IEN 137)](https://www.rfc-editor.org/ien/ien137.txt)
- [Rust std: u32 (from_be_bytes, to_le_bytes)](https://doc.rust-lang.org/std/primitive.u32.html)
- [Rust std: mem::transmute (safer alternatives)](https://doc.rust-lang.org/std/mem/fn.transmute.html)
- [Ulrich Drepper: What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)
