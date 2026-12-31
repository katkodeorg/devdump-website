# C and C++ undefined behavior: what the standard lets the optimizer do

Review C and C++ the way the optimizer reads it: promotions, overflow, shifts, evaluation order, lifetimes, invalidation, races and library contracts, each with real compiler output and a fix.

Systems foundations · Advanced · 24 lessons · about 330 minutes · https://devdump.katkode.com/courses/c-cpp-undefined-behavior

Why it matters: Signed overflow, strict aliasing, unsequenced writes, integer promotions, iterator invalidation and object lifetime rules let the compiler delete checks you wrote; reviewing C and C++ means knowing what the standard actually promises.

Prerequisites: [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md), [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Classify a construct as defined, implementation-defined, unspecified, erroneous or undefined, citing the standard
- Predict where integer promotions, signed overflow, division and shifts make generated arithmetic undefined
- Spot dangling temporaries, iterator invalidation and invalid bool or uninitialized reads in C++ code
- Find object bugs in C++: use after move, memset on classes, non-virtual destructors, static init order
- Explain why compilers may delete code after missing returns, unreachable markers, null dereferences and races
- Check library contracts: comparators, ctype, memcpy, printf, strtol, getchar, realloc and thread-unsafe calls
- Choose overflow checks, casts and range tests that survive -O2 on both clang and gcc
- Set up constexpr tests, sanitizers, clang-tidy and debug standard libraries to catch what review misses

## Lesson 1: What the standard promises, and what UB takes away

Here is a seven-line lookup of the kind an assistant writes in seconds. It scans a four-element table, but the loop test says `i <= 4`, so the last pass reads `table[4]`, one element past the end.

You met *undefined behavior* (UB) in Learn C (pointers, memory, the toolchain), whose lesson 11 showed the optimizer folding the overflow check `x + 1 > x` to true and deleting a null check after a dereference. The C++ lessons assume you can read basic C++ (references, `std::vector`, `std::string`, lambdas, range-for loops). This course covers the rest of the list, one rule per lesson, from the reviewer's side: code that looks right, the rule it breaks, why the compiler is allowed to do what it does, and the fix.

```
int table[4] = {0};

int exists_in_table(int v) {
    for (int i = 0; i <= 4; i++)
        if (table[i] == v)
            return 1;
    return 0;
}
```
*table.c: an off-by-one in a lookup*

**Predict:** gcc-16 at -O2 compiles `exists_in_table` to just two instructions. Which two, and what does `exists_in_table(42)` return when the table holds only zeros?

*Answer:* **`mov w0, 1` then `ret`: it always returns 1.** Apple clang 21 at -O2 does something different: it compares the four elements with vector instructions and then really loads `table[4]`, whatever lies past the array. Neither compiler printed a warning under `-Wall -Wextra`. Same source, two compilers, two different programs, and both are correct translations, because the standard places no requirements on a program that reads out of bounds.

```
$ gcc-16 -O2 -S table.c        # (directives trimmed)
_exists_in_table:
        mov     w0, 1
        ret

$ gcc-16 -O0 table.c table_main.c -o t && ./t
exists_in_table(42) = 0
$ gcc-16 -O2 table.c table_main.c -o t && ./t
exists_in_table(42) = 1

$ clang -O0 -g -fsanitize=address,undefined table.c table_main.c -o t && ./t
table.c:5:13: runtime error: index 4 out of bounds for type 'int[4]'
```
*Real output on arm64 macOS; table_main.c just prints exists_in_table(42). The sanitizer run then aborts with an ASan global-buffer-overflow report (omitted), so it prints no result.*

Why may GCC return 1? Do the case analysis the optimizer does. In passes 0 to 3 the function either finds `v` and returns 1, or moves on. If it reaches pass 4, it reads `table[4]`, which is UB. A program without UB never gets there, so the compiler may assume every call returns 1 in the first four passes, and "return 1" is the cheapest code with that behavior. cppreference uses essentially this function on its [undefined behavior page](https://en.cppreference.com/w/cpp/language/ub#UB_and_optimization).

The lesson for review: the compiler does not "do what the hardware does" with your bug. It reasons backwards from the assumption that the bug cannot happen.

This is not a contrived failure mode. GCC 4.8 introduced "a more aggressive analysis to derive an upper bound for the number of iterations of loops using constraints imposed by language standards", and noted that it may break non-conforming programs "such as SPEC CPU 2006 464.h264ref and 416.gamess" ([GCC 4.8 changes](https://gcc.gnu.org/gcc-4.8/changes.html)): a loop reading one element past an array, the `table[4]` pattern, inside a standard benchmark. PostgreSQL turned the analysis off for its older branches with `-fno-aggressive-loop-optimizations` ([commit](https://www.postgresql.org/message-id/E1VCGwn-0000QY-Qb%40gemulon.postgresql.org)). The STACK study (SOSP 2013) built a checker for code that compilers may discard because of UB and found 160 such bugs, confirmed and fixed, in systems including the Linux kernel, FFmpeg, Kerberos and PostgreSQL. By kind: null dereference 44, pointer overflow 29, signed overflow 23, oversized shift 23, buffer overflow 14 ([Wang et al.](https://people.csail.mit.edu/nickolai/papers/wang-stack.pdf)).

The standards sort every construct into a few classes ([C++ list](https://en.cppreference.com/w/cpp/language/ub), [C list](https://en.cppreference.com/w/c/language/behavior)):

- **Implementation-defined**: varies between compilers, and each must document its choice (the size of `long`, whether `char` is signed).
- **Unspecified**: one of a set of valid results, not documented, and may differ each time (the order in which function arguments are evaluated).
- **Undefined**: "there are no restrictions on the behavior of the program". Compilers are not required to diagnose it.
- **Erroneous** (new in C++26): incorrect code with a bounded result. Reading an uninitialized local gives some value, and the implementation is recommended to diagnose it. Lesson 13 returns to this.
- **Ill-formed**: the compiler must issue a diagnostic (except for rules marked "no diagnostic required").

**Animation: Five answers to "what does the standard say about this?"**
1. Every construct lands in one of these boxes. Reviewing C and C++ means knowing which box the code in front of you is in, not what it printed once.
2. Implementation-defined: sizeof(long) is 8 on 64-bit Linux and 4 on 64-bit Windows. Portable code must not assume either.
3. Unspecified: in f(a(), b()) either call may run first. The program is valid, but its output may change between compilers.
4. Undefined: table[4] in a 4-element array. GCC returned 1, clang read past the end; both are allowed. This box is what the course is about.
5. Erroneous (C++26 only): reading an uninitialized int gives some value and should be diagnosed, but the optimizer may no longer assume the read never happens.

How far does "no requirements" reach? The C++23 standard says that if an execution contains an undefined operation, it places no requirement on the implementation, "not even with regard to operations preceding the first undefined operation" ([N4950 intro.abstract/5](https://timsong-cpp.github.io/cppwp/n4950/intro.abstract#5)). That is why a later UB can change code that runs *before* it, such as a print statement the optimizer moved or merged. The current C++26 draft narrows this with *observable checkpoints* such as `std::observable_checkpoint`: behavior before a checkpoint that precedes the UB must be kept ([intro.abstract/6](https://eel.is/c++draft/intro.abstract#6)).

Why this matters more for generated code: an assistant produces code that matches common patterns, and common C and C++ code is full of UB that happens to work on one compiler at one optimization level. A test suite run at -O0, or on one machine, cannot show you the bug. The review questions this course trains are "which rule could this line break, and for which inputs?" The language-independent half of that checklist lives in Reviewing AI-generated code: the bugs that look right.

> **warn:** Misconception: "UB just means the hardware does whatever it does." The table example shows otherwise: GCC never executed the out-of-bounds load at all. UB lets the optimizer delete, merge or invent code paths, so the result depends on compiler, version, flags and surrounding code.

> **key:** Defined, implementation-defined and unspecified code has a set of allowed results you can reason about. Undefined code has none: the compiler may assume it never executes and optimize everything around it on that assumption.

**Quiz:** An assistant's code prints `a()` and `b()` results via `printf("%d %d", a(), b())`, where both functions print a log line. The log lines come out in a different order on another compiler. Which class is this?
A. Unspecified behavior: the argument order may differ, but each call runs once, fully
B. Undefined behavior, so anything may happen
C. Implementation-defined, so the compiler must document the order
D. Ill-formed, so the compiler must reject it

*Answer:* A. Unspecified behavior: the argument order may differ, but each call runs once, fully. Order of evaluation of function arguments is unspecified: the calls are indeterminately sequenced, so each runs completely, in some order the compiler need not document. It is not UB because the two calls do not modify the same scalar without sequencing.

**Quiz:** Why could GCC compile `exists_in_table` to "return 1" without any warning?
A. GCC has a bug in its loop optimizer
B. Reaching pass 4 reads out of bounds, which is UB, so GCC may assume every call returns during passes 0 to 3
C. The table is all zeros, so 42 is never found and GCC precomputed the answer
D. At -O2 GCC turns off bounds checking

*Answer:* B. Reaching pass 4 reads out of bounds, which is UB, so GCC may assume every call returns during passes 0 to 3. The case analysis: either v is found in passes 0 to 3 (return 1), or pass 4 runs and the behavior is undefined. A UB-free execution therefore always returns 1. C has no bounds checking at any level, and the table contents are not known at compile time (it is a modifiable global).

## Lesson 2: Integer promotions: why uint16_t times uint16_t can overflow

Small unsigned types look like the safe choice. Here `area` multiplies two `uint16_t` values and returns a `uint32_t`, which has room for any product of two 16-bit numbers. Yet the multiplication itself is a signed `int` multiplication, and it can overflow.

Learn C lesson 6 gave the two conversion rules (integer promotions and the usual arithmetic conversions). This lesson is about their sharpest consequence: promotion turns *unsigned* narrow operands into *signed* `int`, so arithmetic on them inherits signed overflow UB.

```
#include <stdint.h>
#include <stdio.h>
#include <limits.h>

uint32_t area(uint16_t w, uint16_t h) {
    return w * h;              /* looks unsigned, is int */
}

uint32_t load_be32(const uint8_t *p) {
    return p[0] << 24 | p[1] << 16 | p[2] << 8 | p[3];
}

int main(void) {
    printf("area(65535, 65535) = %u\n", area(65535, 65535));
    uint8_t buf[4] = {0x80, 0x00, 0x00, 0x01};
    printf("load_be32 = 0x%08x\n", load_be32(buf));
    uint8_t flags = 0xFF;
    printf("~flags == 0 is %d (CHAR_MIN = %d)\n", ~flags == 0, CHAR_MIN);
    return 0;
}
```
*promo.c: three lines that look unsigned*

**Predict:** With `-fsanitize=undefined`, which of the three printed lines get a runtime error report?

*Answer:* **The first two.** `65535 * 65535` overflows `int`, and `p[0] << 24` with `p[0] = 0x80` shifts a 1 into the sign bit of an `int`, which C does not allow. The third line has no UB but is still wrong: `~flags == 0` is false even though every bit of `flags` is set. All three print plausible values without the sanitizer, so tests pass.

```
$ clang -std=c17 -O0 -g -fsanitize=undefined promo.c -o p && ./p
promo.c:6:14: runtime error: signed integer overflow: 65535 * 65535 cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior promo.c:6:14
promo.c:10:17: runtime error: left shift of 128 by 24 places cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior promo.c:10:17
area(65535, 65535) = 4294836225
load_be32 = 0x80000001
~flags == 0 is 0 (CHAR_MIN = -128)
```
*Apple clang 21, arm64*

The rule, from [cppreference's integer promotions](https://en.cppreference.com/w/c/language/conversion#Integer_promotions): a value of any integer type whose *rank* (a ranking of integer types by width, with signed and unsigned versions sharing a rank) is at most that of `int` is converted to `int` if `int` can hold all its values, otherwise to `unsigned int`. On every mainstream platform `int` is 32 bits, which holds every `uint16_t` and `uint8_t` value, so both become signed `int`.

Then $65535 \times 65535 = 4294836225$, but the largest `int` is $2147483647$. Signed overflow is UB ([C arithmetic operators](https://en.cppreference.com/w/c/language/operator_arithmetic#Overflows)). The return type `uint32_t` does not help: the conversion happens after the multiplication.

**Animation: Where the uint16_t multiplication becomes signed**
1. Both parameters are 16-bit unsigned. Nothing in the source says "signed".
2. Integer promotion: each operand is converted to a 32-bit signed int before the multiply. The value is unchanged; the type is now int.
3. The true product is 4294836225, which needs 32 value bits. An int has 31 plus a sign bit, so the multiply overflows: UB.
4. Unoptimized code happens to wrap and the conversion to uint32_t restores 4294836225, so the output looks right. The optimizer is still allowed to assume the product is at most INT_MAX.

The optimizer really uses that assumption. Two non-negative ints multiplied without overflow cannot be negative, so `w * h < 0` may be folded to false. Unoptimized clang computes the wrapped product and says "negative"; gcc-16 folds it even at -O0.

```
#include <stdint.h>
#include <stdio.h>

int product_negative(uint16_t w, uint16_t h) {
    return w * h < 0;
}

int main(void) {
    printf("product_negative(65535, 65535) = %d\n",
           product_negative(65535, 65535));
    return 0;
}

/* $ clang -O0 promo2.c -o p && ./p
   product_negative(65535, 65535) = 1
   $ clang -O2 ...   product_negative(65535, 65535) = 0
   $ gcc-16 -O0 ...  product_negative(65535, 65535) = 0
   $ gcc-16 -O2 ...  product_negative(65535, 65535) = 0 */
```
*promo2.c with its real output*

**Byte assembly.** `p[0] << 24` is the standard way assistants write a big-endian load, and in C it is UB whenever `p[0] >= 0x80`: the promoted `int` value $128 \times 2^{24} = 2^{31}$ is not representable ([C shift operators](https://en.cppreference.com/w/c/language/operator_arithmetic#Shift_operators)). In C++ the same line is defined (since C++14 for this case, and every signed shift since C++20), so code copied between the two languages changes status. The fix is to convert first: `(uint32_t)p[0] << 24`.

**Complement.** `~flags` promotes `flags` to `int` first, so `~0xFF` is $-256$, never 0. gcc-16 warns with `-Wextra` ("promoted bitwise complement of an unsigned value is always nonzero"); clang 21 printed nothing under `-Wall -Wextra`. Compare with `(uint8_t)~flags == 0`.

**Plain char.** Whether `char` is signed is implementation-defined, and platforms really differ. Clang reports the predefined macro `__CHAR_UNSIGNED__` per target:

```
arm64-apple-macos: 0      aarch64-linux-gnu: 1
x86_64-linux-gnu:  0      x86_64-pc-windows-msvc: 0
```

So the same byte 0xE9 in a `char` is $-23$ on macOS and $233$ on 64-bit ARM Linux. Code that compares a `char` with 127, or uses it as an array index, behaves differently per platform. Lesson 18 shows where this meets the C library.

**The same rules in C++ container code.** Learn C (lesson 6) covered `-1 < 0u` being false. In C++ it hides behind `size()`, which returns an unsigned `size_t`. `v.size() - 1` on an empty vector is `SIZE_MAX`, so a loop meant to compare neighbours runs off the end. Two quieter relatives: `std::accumulate(v.begin(), v.end(), 0)` accumulates in the type of the initial value, `int` ([cppreference accumulate](https://en.cppreference.com/w/cpp/algorithm/accumulate)); and `int64_t bytes = w * h * 4;` with `int` operands multiplies in `int` and only then widens, after any overflow. Fixes: start the loop at 1 and compare `v[i - 1]`, use C++20 `std::ssize(v)` or `std::cmp_less(i, v.size())` (which compares signed and unsigned values mathematically, [cppreference](https://en.cppreference.com/w/cpp/utility/intcmp)), pass `0.0` or `0LL` as the initial value, and cast one factor before multiplying.

```
#include <cstdio>
#include <vector>
// "is there any pair of adjacent equal values?"
bool has_adjacent_dup(const std::vector<int> &v) {
    for (int i = 0; i < v.size() - 1; ++i)     // v.size() - 1 wraps when v is empty
        if (v[i] == v[i + 1]) return true;
    return false;
}
int main() { std::setvbuf(stdout, nullptr, _IONBF, 0);
    int balance = -5;
    unsigned limit = 10;
    std::printf("-5 < 10u: %s\n", balance < limit ? "true" : "false");
    std::vector<int> empty;
    std::printf("has_adjacent_dup(empty) = %d\n", has_adjacent_dup(empty));
}

/* g++-16 -O2 -Wall: two -Wsign-compare warnings (lines 5 and 12)
     -5 < 10u: false
     has_adjacent_dup(empty) = 1
   clang++ -O2 -Wall: no warning (clang puts -Wsign-compare in -Wextra);
     -5 < 10u: false, then exit 133: clang inlined the call and emitted a trap
     (brk #0x1) for the out-of-bounds read of the empty vector

   accum.cpp: std::accumulate(prices, 0) over {0.5, 0.25, 1.75}   total = 1
              std::accumulate(bytes, 0) over two 3000000000LL values  sum = 1705032704
              no warning from either compiler, even with -Wconversion */
```
*signcmp.cpp, plus accum.cpp results; real output*

> **warn:** Misconception: "the operands are `uint8_t` or `uint16_t`, so the arithmetic is unsigned and wraps." Every operand narrower than `int` is promoted to signed `int` first. Only `unsigned int` and wider unsigned types do unsigned arithmetic.

> **key:** Before any operator, narrow types become `int`. When you need unsigned arithmetic on small types, convert one operand to the wide unsigned type yourself: `(uint32_t)w * h`, `(uint32_t)p[0] << 24`.

**Quiz:** `uint16_t a = 40000, b = 60000; uint64_t s = a * b;` on a platform with 32-bit int. What does the standard say?
A. s is 2400000000, because uint64_t is wide enough
B. The product wraps modulo 2 to the 16, because the operands are uint16_t
C. Implementation-defined: each compiler documents the result
D. Undefined behavior: a and b promote to int and 2400000000 exceeds INT_MAX

*Answer:* D. Undefined behavior: a and b promote to int and 2400000000 exceeds INT_MAX. Both operands promote to int, the multiply happens in int, and 2400000000 > 2147483647, so it is signed overflow before the result is converted to uint64_t. Write (uint64_t)a * b to multiply in 64 bits.

**Quiz:** A reviewer sees `uint32_t v = buf[0] << 24 | buf[1] << 16 | buf[2] << 8 | buf[3];` with `uint8_t buf[]`, in a C file. What is the right comment?
A. Fine: uint8_t values are unsigned
B. Wrong byte order: big-endian loads need >> instead of <<
C. UB when buf[0] >= 0x80 in C, because buf[0] is promoted to int; cast it to uint32_t before shifting
D. Only a problem on big-endian CPUs

*Answer:* C. UB when buf[0] >= 0x80 in C, because buf[0] is promoted to int; cast it to uint32_t before shifting. buf[0] promotes to int, and 0x80 << 24 equals 2 to the 31, which int cannot represent; C makes that UB. C++ defines it (since C++14), but this is C. The byte order of the expression is correct and independent of the CPU, because it uses arithmetic, not memory layout.

## Lesson 3: Signed overflow in loops, division and abs

The famous signed-overflow bug is the deleted check `if (a + b < a)`, covered in Compilers and optimization levels (-O2, LTO, inlining). Generated code hits the same rule in quieter places: loop counters, division guards and absolute values. Start with a counting loop. `count_upto(n)` should return $n + 1$.

```
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

int count_upto(int n) {
    int c = 0;
    for (int i = 0; i <= n; i++)
        c++;
    return c;
}

int main(int argc, char **argv) {
    int n = atoi(argv[1]);
    printf("count_upto(%d) = %d\n", n, count_upto(n));
    return 0;
}
```
*loopcount.c*

**Predict:** Run with `n = 2147483647` (INT_MAX). What happens at -O0, and what at -O2?

*Answer:* **-O0 never finishes; -O2 instantly prints -2147483648.** At -O0, `i` reaches INT_MAX, `i <= n` is still true, and `i++` overflows; the hardware wraps `i` to INT_MIN and the loop runs forever (the run was killed by `timeout` after 5 s, exit 124). At -O2 both clang and gcc-16 replace the loop with a formula that assumes `i` never overflows.

```
$ clang -O2 loopcount.c -o l2 && ./l2 2147483647
count_upto(2147483647) = -2147483648
$ gcc-16 -O2 loopcount.c -o lg && ./lg 2147483647
count_upto(2147483647) = -2147483648
$ clang -O0 loopcount.c -o l0 && timeout 5 ./l0 2147483647; echo "exit=$?"
exit=124

$ clang -O2 -S loopcount.c      # count_upto, directives trimmed
_count_upto:
        cmn     w0, #1
        csinv   w8, w0, wzr, gt
        add     w0, w8, #1
        ret
```
*Real output, Apple clang 21 and gcc-16 on arm64*

Read the three instructions: compare n with -1, take n if it is greater than -1 and otherwise -1 (`csinv` with the zero register gives $\lnot 0 = -1$), then add 1. That is $\max(n, -1) + 1$, the loop's trip count when `i` cannot overflow. For n = INT_MAX the final add wraps, giving INT_MIN.

Chris Lattner, who started the LLVM project, explains on the LLVM blog why compilers want this: with signed overflow undefined, a loop `for (i = 0; i <= N; ++i)` can be assumed to run exactly N + 1 times, which unlocks loop optimizations ([What Every C Programmer Should Know About Undefined Behavior](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html)). The price is that the boundary input has no meaning at all. GCC calls this family `-faggressive-loop-optimizations`, on by default; its 4.8 porting notes warn that loops which "invoke undefined behavior may now be turned into endless loops" ([porting to GCC 4.8](https://gcc.gnu.org/gcc-4.8/porting_to.html)).

**Animation: The abstract machine versus the -O2 formula**
1. n = INT_MAX. For every i up to n the test i <= n is true, so the loop must run n + 1 = 2147483648 times. That count does not fit in an int.
2. Near the end: i = 2147483647 = n, so the body runs once more and c becomes 2147483647 + 1 ... which is already an overflow of c.
3. Then i++ overflows i as well (the UB already began with c++ in the previous step). The -O0 build wraps i to -2147483648, the test is true again, and the loop never ends.
4. The -O2 build never runs the loop. It computes max(n, -1) + 1 directly, and that add wraps to INT_MIN. Both behaviors are allowed because the input causes UB.

**Division.** Assistants reliably guard `b == 0`. They rarely guard the other UB case of `/` and `%`: if the quotient is not representable, "the behavior of both a/b and a%b is undefined (that means INT_MIN%-1 is undefined on 2's complement systems)" ([cppreference](https://en.cppreference.com/w/c/language/operator_arithmetic#Overflows)). Here is a "safe" division, run on arm64 and, through Apple's Rosetta 2 translation layer, as an x86-64 binary.

```
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

int safe_div(int a, int b) {
    if (b == 0) return 0;      /* "handles" the error case */
    return a / b;
}

int main(int argc, char **argv) {
    int a = atoi(argv[1]), b = atoi(argv[2]);
    printf("%d / %d = %d\n", a, b, safe_div(a, b));
    printf("abs(%d) = %d\n", a, abs(a));
    return 0;
}
```
*divide.c*

```
$ clang -O2 divide.c -o d_arm && ./d_arm -2147483648 -1; echo "exit=$?"
-2147483648 / -1 = -2147483648
abs(-2147483648) = -2147483648
exit=0
$ clang -arch x86_64 -O2 divide.c -o d_x86 && ./d_x86 -2147483648 -1; echo "exit=$?"
exit=136
$ clang -O0 -fsanitize=undefined divide.c -o d_u && ./d_u -2147483648 -1
divide.c:7:14: runtime error: division of -2147483648 by -1 cannot be represented in type 'int'
divide.c:13:37: runtime error: negation of -2147483648 cannot be represented in type 'int'; cast to an unsigned type to negate this value to itself
(SUMMARY lines and the program's own output omitted)
```
*Exit 136 is 128 + 8: the x86-64 process died of SIGFPE.*

So the same source silently returns a wrong answer on one CPU and crashes on another. A server that parses two numbers from a request and divides them can be crashed with this input on x86-64.

**abs.** `abs(INT_MIN)` is UB too: "the behavior is undefined if the result cannot be represented by the return type" ([cppreference abs](https://en.cppreference.com/w/c/numeric/math/abs)). Code that does `abs(x) % n` to get a non-negative index, a common generated idiom, is undefined for INT_MIN, and in practice can still give a negative index. Convert to unsigned first: `(unsigned)x % n`, or reject INT_MIN explicitly.

> **warn:** Misconception: "-fwrapv makes signed overflow safe." It makes wrapping defined, per GCC's manual ("signed arithmetic overflow of addition, subtraction and multiplication wraps around"), so the optimizer stops exploiting it. It does not fix the code: with -fwrapv, count_upto(INT_MAX) hung under gcc-16 -O2 but returned 1 under clang -O2 (C may assume a side-effect-free loop terminates, lesson 14), and abs(INT_MIN) is still negative. Wrapping is rarely the answer the code wanted.

> **key:** Every signed `+`, `-`, `*`, unary minus, `/` and `%` has a UB input. For each one in a review, ask which input reaches the boundary: INT_MAX in a `<=` loop, INT_MIN with -1, INT_MIN in abs or negation.

**Quiz:** A generated helper does `if (b == 0) return 0; return a / b;` on `int`. Which input is still UB?
A. a = 0, b = -1
B. a = INT_MIN, b = -1
C. a = INT_MAX, b = -1
D. a = INT_MIN, b = 1

*Answer:* B. a = INT_MIN, b = -1. INT_MIN / -1 would be INT_MAX + 1, which int cannot represent, so both / and % are undefined. INT_MAX / -1 is -INT_MAX, which fits. On x86-64 the hardware traps (SIGFPE); on arm64 it silently returned INT_MIN.

**Quiz:** Why did clang -O2 return -2147483648 for count_upto(INT_MAX) instead of looping forever?
A. It replaced the loop with max(n, -1) + 1, assuming i never overflows; the final add wrapped
B. Clang detected the infinite loop and stopped it
C. arm64 saturates integer overflow
D. The loop counter was promoted to 64 bits

*Answer:* A. It replaced the loop with max(n, -1) + 1, assuming i never overflows; the final add wrapped. The generated code is cmn, csinv, add: a closed-form trip count. It is valid only for inputs without overflow. At n = INT_MAX the abstract program has UB, so the formula's wrapped result is as allowed as an infinite loop.

## Lesson 4: Overflow checks that survive the optimizer

Knowing which operations can overflow is half the job; the other half is checking for it in a way the compiler cannot delete. Rule one: test *before* you compute, so the overflowing operation never runs. Rule two: let the compiler do the test for you.

GCC and Clang provide `__builtin_add_overflow(a, b, &res)`, with `_sub_` and `_mul_` versions. GCC's manual says they perform the operation as if in infinite precision, store the result wrapped to the type of `*res`, and return true if the stored value differs from the infinite-precision result ([GCC: Integer Overflow Builtins](https://gcc.gnu.org/onlinedocs/gcc/Integer-Overflow-Builtins.html)). The operands may have different types; the check is about the destination.

C23 standardized the same idea in `<stdckdint.h>` as `ckd_add`, `ckd_sub` and `ckd_mul`. cppreference describes `ckd_add(&r, x, y)` as computing $x + y$ "as if both operands were represented in a signed integer type with infinite range", storing the value wrapped to the width of `*r`, and returning true when that value is not the mathematical result ([ckd_add](https://en.cppreference.com/w/c/numeric/ckd_add)). Here it guards a size computation, the most common place generated code multiplies without checking.

```
#include <stdckdint.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

/* returns NULL instead of allocating a wrapped-around size */
int32_t *alloc_grid(size_t rows, size_t cols) {
    size_t n, bytes;
    if (ckd_mul(&n, rows, cols) || ckd_mul(&bytes, n, sizeof(int32_t)))
        return NULL;
    return malloc(bytes);
}

int main(void) {
    int sum;
    bool overflow = ckd_add(&sum, 2147483647, 1);
    printf("ckd_add: overflow=%d sum=%d\n", overflow, sum);
    printf("alloc_grid(1<<31, 1<<31) = %p\n",
           (void *)alloc_grid((size_t)1 << 31, (size_t)1 << 31));
    return 0;
}
```
*ckd.c: checked size math with C23*

```
$ clang -std=c23 -Wall -Wextra ckd.c -o c && ./c
ckd_add: overflow=1 sum=-2147483648
alloc_grid(1<<31, 1<<31) = 0x0
$ gcc-16 -std=c23 -Wall ckd.c -o c && ./c
ckd_add: overflow=1 sum=-2147483648
alloc_grid(1<<31, 1<<31) = 0x0
```
*Both compilers used here ship stdckdint.h*

**Animation: alloc_grid with 2^31 rows and 2^31 columns**
1. rows and cols are each 2^31. A 64-bit size_t can hold up to 2^64 - 1.
2. First ckd_mul: 2^31 x 2^31 = 2^62, which fits, so it returns false and n is exact.
3. Second ckd_mul: 2^62 x 4 = 2^64, one more than size_t can hold. It stores the wrapped value 0 and returns true.
4. The function returns NULL. The unchecked version would have called malloc(0), which may succeed, and then written 2^62 ints into it.

**Predict:** A reviewer is shown `if (a > INT_MAX - b) return ERR; return a + b;` as an overflow-safe add for any two ints. Is it?

*Answer:* **No: it is only correct for b >= 0.** If b is negative, `INT_MAX - b` itself overflows (for b = -1 it is INT_MAX + 1), so the guard has UB. A full pre-check needs both signs:

```
if ((b > 0 && a > INT_MAX - b) || (b < 0 && a < INT_MIN - b))
    return ERR;
```

This is exactly the kind of almost-right check generated code produces. `ckd_add` or `__builtin_add_overflow` avoids writing it by hand.

**Midpoints.** Binary search written as `mid = (lo + hi) / 2` overflows when `lo + hi` exceeds INT_MAX, which happens once arrays pass a billion elements. `lo + (hi - lo) / 2` is safe when $0 \le lo \le hi$. C++20 adds `std::midpoint`, documented as returning half the sum "No overflow occurs." ([cppreference](https://en.cppreference.com/w/cpp/numeric/midpoint)).

**Unsigned is not a cure.** Switching to `size_t` removes the UB but not the bug: unsigned arithmetic wraps silently, and a wrapped size is just as wrong. Clang's `-fsanitize=unsigned-integer-overflow` reports it, and its documentation notes this is "not undefined behavior, but it is often unintentional", so the check is not in `-fsanitize=undefined` ([UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)). The security side of wrapped sizes is covered in Memory safety bugs: overflows, use-after-free and friends.

> **tip:** Test a hand-written check at the boundaries: INT_MAX with 1, INT_MIN with -1, 0 with INT_MIN, and the largest size_t. Build the test with -fsanitize=undefined so a guard that overflows itself is reported.

> **key:** Check before computing, or use `ckd_add`/`ckd_mul` (C23) or `__builtin_*_overflow`, which compute in infinite precision and tell you whether the result fits. Never test the result of an operation that may already have overflowed.

**Quiz:** What does `ckd_add(&r, INT_MAX, 1)` do with `int r`?
A. UB, because INT_MAX + 1 overflows
B. Returns false and stores INT_MAX in r (saturation)
C. Returns true and stores the wrapped value INT_MIN in r
D. Fails to compile because the operands are constants

*Answer:* C. Returns true and stores the wrapped value INT_MIN in r. ckd_add computes the mathematical sum, stores it wrapped to the width of r, and returns true because the stored value is not the mathematical result. The run printed overflow=1 sum=-2147483648. No UB is involved.

**Quiz:** Which binary-search midpoint never overflows for 0 <= lo <= hi <= INT_MAX?
A. (lo + hi) / 2
B. (lo + hi) >> 1
C. lo / 2 + hi / 2
D. lo + (hi - lo) / 2

*Answer:* D. lo + (hi - lo) / 2. hi - lo cannot overflow when both are non-negative and lo <= hi, and adding at most half of it to lo stays within hi. The first two overflow when lo + hi > INT_MAX. lo / 2 + hi / 2 never overflows but is wrong by one when both are odd.

## Lesson 5: Shifts: counts, widths and the sign bit

A mask with the low `n` bits set is a one-liner: `(1u << n) - 1`. It works for n = 0 to 31. Generated code calls it for n = 32 too, meaning "all bits", and the result depends on how you ran it.

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

uint32_t low_mask(unsigned n) {      /* n low bits set, n = 0..32 */
    return (1u << n) - 1;
}

int main(int argc, char **argv) {
    unsigned n = (unsigned)atoi(argv[1]);
    printf("low_mask(%u) = 0x%08x\n", n, low_mask(n));
    printf("low_mask(32) = 0x%08x\n", low_mask(32));
    return 0;
}
```
*shift.c*

**Predict:** The program prints `low_mask(n)` twice for n = 32: once with n read from the command line, once with the constant 32. What do the two lines print in an -O2 build?

*Answer:* **The runtime value is 0x00000000, and the constant one is garbage**: 0x00000020 on arm64 and 0x000120a8 on x86-64 in these runs. Nobody got the intended 0xffffffff. UBSan names the problem: "shift exponent 32 is too large for 32-bit type 'unsigned int'".

```
arm64  -O0: low_mask(32) = 0x00000000 low_mask(32) = 0x00000000
arm64  -O2: low_mask(32) = 0x00000000 low_mask(32) = 0x00000020
x86_64 -O0: low_mask(32) = 0x00000000 low_mask(32) = 0x00000000
x86_64 -O2: low_mask(32) = 0x00000000 low_mask(32) = 0x000120a8

$ clang -O0 -fsanitize=undefined shift.c -o s && ./s 32
shift.c:6:16: runtime error: shift exponent 32 is too large for 32-bit type 'unsigned int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior shift.c:6:16
low_mask(32) = 0x00000000
low_mask(32) = 0x00000000
```
*Each line is ./s 32 for one build (clang -arch arm64 or x86_64; the x86-64 binary ran under Rosetta 2)*

The rule is the same in C and C++: "If the value of rhs is negative or is not less than the number of bits in lhs, the behavior is undefined" ([cppreference](https://en.cppreference.com/w/cpp/language/operator_arithmetic#Bitwise_shift_operators)). Note that it is undefined even for unsigned types, whose other arithmetic always wraps.

The runtime 0 shows what these CPUs do with a variable count: `1u << 32` came out as 1, so the mask was $1 - 1 = 0$. The shift instructions used only the low bits of the count, turning 32 into 0. With a constant 32, the compiler saw the UB at compile time and dropped the computation, so printf printed whatever sat in that argument slot: on arm64 macOS (variadic arguments go on the stack) a stale slot still holding n = 32, hence 0x20; on x86-64 a leftover register.

**Animation: low_mask(n): intended, hardware and optimizer results**
1. n = 31 is fine: 1u << 31 sets bit 31, and subtracting 1 leaves bits 0 to 30 set.
2. n = 32 is what the caller meant as "all bits". Mathematically 2^32 - 1 is 0xffffffff, but that needs a shift the language does not define.
3. At run time both CPUs shifted by 32 mod 32 = 0, so 1u << 32 gave 1 and the mask came out 0: every bit clear, the opposite of the intent.
4. With the constant 32 inlined at -O2, clang dropped the computation and passed nothing, so printf showed a stale argument slot: 0x20 (the n = 32 left on the stack) on arm64 in this run.

**Signed left shifts differ by language and version.** In C, `E1 << E2` on a signed type is defined only when E1 is non-negative and $E1 \times 2^{E2}$ fits in the promoted type ([cppreference C](https://en.cppreference.com/w/c/language/operator_arithmetic#Shift_operators)), so `1 << 31` and `-1 << 3` are both UB. C++14 and C++17 allow `1 << 31` (the value must fit the *unsigned* version of the type) but not a negative left operand. C++20 defines both: the result is the value congruent to $E1 \times 2^{E2}$ modulo $2^N$, and right shift of a negative value is arithmetic. The same file shows all three:

```
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    int x = atoi(argv[1]);
    printf("%d << 3 = %d, 1 << 31 = %d\n", x, x << 3, 1 << atoi(argv[2]));
    return 0;
}

/* $ clang -std=c17 -fsanitize=undefined negshift.c -o n && ./n -1 31
   negshift.c:5:49: runtime error: left shift of negative value -1
   negshift.c:5:57: runtime error: left shift of 1 by 31 places cannot be represented in type 'int'
   -1 << 3 = -8, 1 << 31 = -2147483648
   $ clang++ -x c++ -std=c++17 ...  (only the negative-value report)
   $ clang++ -x c++ -std=c++20 ...  (no reports)
   (SUMMARY lines omitted) */
```
*One source, three verdicts*

Fixes a reviewer can ask for:

- Guard the full-width case: `n >= 32 ? UINT32_MAX : (1u << n) - 1`.
- Do bit work on unsigned types of the final width: `(uint64_t)1 << 40`, not `1 << 40` (an int shifted by 40 is UB everywhere).
- Validate shift counts that come from data (a header's bit width, a user-supplied precision) before using them.
- In C, write `1u << 31` instead of `1 << 31` for the top bit.

> **warn:** Misconception: "unsigned arithmetic never has UB." Unsigned `+`, `-`, `*` wrap by definition, but a shift count at or above the width is undefined for unsigned operands too.

> **key:** A shift is defined only for counts from 0 to width - 1, where width is the bit width of the promoted left operand. Signed left shifts add more conditions in C and before C++20; shift unsigned values of the width you mean.

**Quiz:** Which expression is defined in C17 on a platform with 32-bit int?
A. (uint64_t)1 << 32
B. 1 << 31
C. -1 << 1
D. 1u << 32

*Answer:* A. (uint64_t)1 << 32. A uint64_t has 64 bits, so a count of 32 is in range. 1 << 31 overflows int (UB in C, though defined since C++14), -1 << 1 has a negative left operand (UB in C, defined in C++20), and 1u << 32 uses a count equal to the width.

**Quiz:** A ported C++20 library does `int top = 1 << 31;` and the code is now compiled as C. A reviewer should say:
A. Nothing changes: shifts are identical in C and C++
B. It is UB in C; use 1u << 31 or INT_MIN
C. It is implementation-defined in C
D. It only fails on big-endian CPUs

*Answer:* B. It is UB in C; use 1u << 31 or INT_MIN. C requires the result of a signed left shift to be representable in the promoted type, and 2 to the 31 is not representable in a 32-bit int. C++20 made it defined (and C++14 already allowed this case), so code copied from C++ can become UB in C.

## Lesson 6: Evaluation order: unsequenced, unspecified and C++17

A one-line word index: each new word gets the next number. The line is `index[w] = index.size();`. Is the first word numbered 0 or 1? It depends on the standard version you compile with.

```
#include <cstdio>
#include <map>
#include <string>

int main() {
    std::map<std::string, std::size_t> index;   // word -> first-seen order
    for (const char *w : {"red", "green", "blue"})
        index[w] = index.size();
    for (const auto &kv : index)
        std::printf("%s=%zu ", kv.first.c_str(), kv.second);
    std::printf("\n");
}
```
*mapsize.cpp*

**Predict:** Compiled with g++-16 and with clang++, as C++14 and as C++17. Which builds number the words from 0?

*Answer:* **Three of the four: clang++ as both C++14 and C++17, and g++ as C++17.** g++-16 with `-std=c++14` printed `blue=3 green=2 red=1`: it called `index[w]`, inserting the key, before calling `size()`. Before C++17 both orders were allowed, so neither compiler was wrong.

```
clang++ -std=c++14: blue=2 green=1 red=0
g++-16 -std=c++14: blue=3 green=2 red=1
clang++ -std=c++17: blue=2 green=1 red=0
g++-16 -std=c++17: blue=2 green=1 red=0
```
*Real output, Apple clang 21 and g++-16*

Three terms, from [cppreference's order of evaluation](https://en.cppreference.com/w/cpp/language/eval_order#Rules):

- **Sequenced before**: A completes before B starts.
- **Indeterminately sequenced**: A and B do not overlap, but either may go first. Function calls relative to each other are like this.
- **Unsequenced**: no order at all; the instructions may even interleave.

Before C++17 the two sides of `=` were unsequenced, and the two calls inside were indeterminately sequenced, so the result was unspecified. C++17 added rule 19: "In every simple assignment expression E1 = E2 and every compound assignment expression E1 @= E2, E2 is sequenced before E1." The proposal, [P0145R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0145r3.pdf) "Refining Expression Evaluation Order for Idiomatic C++", was motivated by exactly this kind of chained, idiomatic code that experts got wrong.

**Animation: index[w] = index.size(): two legal orders before C++17**
1. C++14, as g++-16 ran it: index[w] runs first and inserts "red" with value 0, so size() then returns 1. The word is numbered 1.
2. C++14, as clang ran it: size() first returns 0, then index[w] inserts. Same source, different but equally legal order.
3. C++17: the right operand is sequenced before the left one, so every conforming compiler must evaluate size() first. Numbering starts at 0.

**Unsequenced writes are UB, not just unspecified.** cppreference lists the cases: two unsequenced side effects on the same memory location, or a side effect unsequenced with a read of the same location. Examples from that list ([UB section](https://en.cppreference.com/w/cpp/language/eval_order#Undefined_behavior)):

- `i = i++ + 2;` and `a[i] = i++;` are UB until C++17, defined after it.
- `f(++i, ++i);` is UB until C++17 and unspecified after it.
- `n = ++i + i;` and `i = ++i + i++;` are UB in every version.

C never adopted the C++17 rules, so `a[i] = i++` is still UB in C today. Both compilers warn:

```
#include <stdio.h>

static int counter = 0;
static int next_id(void) { return ++counter; }

int main(void) {
    printf("first=%d second=%d\n", next_id(), next_id());
    int a[4] = {0, 0, 0, 0};
    int i = 1;
    a[i] = i++;
    printf("i=%d a={%d,%d,%d,%d}\n", i, a[0], a[1], a[2], a[3]);
    return 0;
}

/* clang:  argorder.c:10:13: warning: unsequenced modification and access to 'i' [-Wunsequenced]
   gcc-16: argorder.c:10:13: warning: operation on 'i' may be undefined [-Wsequence-point]
   both printed:
   first=1 second=2
   i=2 a={0,0,1,0} */
```
*argorder.c: -Wall output from both compilers*

**Argument order is still unspecified in C++17.** Each argument is evaluated completely before the next (no interleaving), but in any order ([rule 14](https://en.cppreference.com/w/cpp/language/eval_order#Rules)). In these runs both compilers went left to right for every call tried, including a C++ version with `std::string` arguments and `std::make_pair(next_id(), next_id())`. That proves nothing: cppreference's own example says "all 6 permutations of output are allowed" for `z(a(), b(), c())`. Code like `make_pair(next_id(), next_id())` or `printf("%d %d", read(), read())` is a latent bug, and no warning flag catches it in general because the calls touch different objects.

> **warn:** Misconception: "C++ evaluates left to right." Associativity (how `a + b + c` is grouped) is not evaluation order. As of C++17 only specific operators order their operands: `<<` and `>>`, `=` and compound assignment (right first), subscript, `.*` and `->*`, the called function before its arguments, plus `&&`, `||`, comma and `?:`, which were always ordered.

> **warn:** Function-like macros repeat their arguments. With `#define MAX(a, b) ((a) > (b) ? (a) : (b))`, `MAX(next++, floor_)` with next = 5 and floor_ = 3 printed `m = 6, next = 7` on both compilers: `next++` ran twice. And `#define SQUARE(x) x * x` turns `SQUARE(2 + 1)` into `2 + 1 * 2 + 1`, which printed 5. Neither compiler warned. Use `inline` functions or `std::max` ([CERT PRE31-C](https://wiki.sei.cmu.edu/confluence/display/c/PRE31-C.+Avoid+side+effects+in+arguments+to+unsafe+macros)).

> **key:** At most one modification of a variable per full expression, and no read of it alongside. When order matters, give each call its own statement: `auto a = next_id(); auto b = next_id();`. In C, apply the pre-C++17 rules.

**Quiz:** Which line is undefined behavior in C but well-defined in C++17?
A. f(a(), b());
B. n = ++i + i;
C. i = ++i + i++;
D. a[i] = i++;

*Answer:* D. a[i] = i++;. C++17 sequences the right operand of = before the left, so a[i] = i++ is defined there; C has no such rule, so it is UB. f(a(), b()) is unspecified in both. n = ++i + i and i = ++i + i++ are UB in every version of both languages.

**Quiz:** An assistant writes `auto p = std::make_pair(read_u32(f), read_u32(f));` to read two fields in order. In C++20:
A. Fine: C++17 made function arguments evaluate left to right
B. UB: two side effects on f are unsequenced
C. The fields may be swapped: argument evaluation order is unspecified, though the calls do not interleave
D. It does not compile

*Answer:* C. The fields may be swapped: argument evaluation order is unspecified, though the calls do not interleave. Function arguments are indeterminately sequenced: each read completes before the other starts, so it is not UB, but either may run first. Read into two named variables in separate statements.

## Lesson 7: Type punning in C++: unions, bit_cast and a constexpr test

A task as old as C: get the 32 bits of a float. Casting `float *` to `uint32_t *` and reading through it breaks the *strict aliasing* rule: an object may be read only through an lvalue of its own (effective) type, a compatible type or a character type ([C object](https://en.cppreference.com/w/c/language/object#Strict_aliasing)). The optimizer may therefore assume a `uint32_t *` and a `float *` never point at the same object and reorder or drop the accesses. In C, `memcpy` or a union is fine (the optional course Pointers, memory layout, struct padding and alignment works through the C side). This lesson is the C++ side, where the union is the trap, and a reviewing trick: ask the compiler to *evaluate* the code at compile time, where UB is an error.

cppreference states the C++ union rule plainly: "It is undefined behavior to read from the member of the union that wasn't most recently written. Many compilers implement, as a non-standard language extension, the ability to read inactive members of a union" ([union declaration](https://en.cppreference.com/w/cpp/language/union)). The member last written is the *active member*. Code copied from C, or generated from C examples, reads the other one.

```
#include <bit>
#include <cstdint>
#include <cstdio>

constexpr std::uint32_t bits_union(float f) {
    union { float f; std::uint32_t u; } p{f};
    return p.u;                       // reads the inactive member
}

constexpr std::uint32_t bits_cast(float f) {
    return std::bit_cast<std::uint32_t>(f);
}

static_assert(bits_cast(1.0f) == 0x3f800000);
static_assert(bits_union(1.0f) == 0x3f800000);

int main() { std::printf("%08x\n", bits_cast(1.0f)); }
```
*pun.cpp: two ways to get the bits, each tested by static_assert*

**Predict:** Both functions are `constexpr`, and each has a `static_assert` evaluated at compile time. Which assertion stops the build?

*Answer:* **Only the union one.** Clang: "read of member 'u' of union with active member 'f' is not allowed in a constant expression". g++-16: "accessing ... member instead of active ... member in constant expression". The `std::bit_cast` version passes, and `1.0f` really is `0x3f800000`. At run time the union version gives the expected bits on these compilers, which is exactly why tests do not catch it.

```
$ clang++ -std=c++20 pun.cpp
pun.cpp:15:15: error: static assertion expression is not an integral constant expression
pun.cpp:7:12: note: read of member 'u' of union with active member 'f' is not allowed in a constant expression
pun.cpp:15:15: note: in call to 'bits_union(1.000000e+00)'
$ g++-16 -std=c++20 pun.cpp
pun.cpp:15:32: error: non-constant condition for static assertion
pun.cpp:7:14: error: accessing 'bits_union(float)::<unnamed union>::u' member instead of active 'bits_union(float)::<unnamed union>::f' member in constant expression
(source excerpts under each message omitted)
```
*Real diagnostics*

Why does this work as a detector? A *core constant expression* may not contain "an expression whose evaluation leads to any form of core language undefined ... behavior" ([cppreference constant expressions](https://en.cppreference.com/w/cpp/language/constant_expression)), so the compiler must check each operation it evaluates. Two limits: it only sees the inputs you give it, and UB inside standard library functions is not guaranteed to be diagnosed. Lesson 23 uses the same trick for overflow and shifts.

`std::bit_cast<To>(from)` (C++20) is the C++ tool for this job. It requires `sizeof(To) == sizeof(From)` and both types trivially copyable, and it is `constexpr` ([cppreference](https://en.cppreference.com/w/cpp/numeric/bit_cast)). `std::memcpy` into a local works too, in every version.

**Animation: Four ways to read a float as bits, by language**
1. One float, four common ways to see its bits. Which ones are allowed depends on the language.
2. Pointer cast: UB in both C and C++ (strict aliasing). At -O2 the compiler may reorder or drop the accesses.
3. Union: allowed in C (the bytes are reinterpreted), UB in ISO C++ because u is not the active member. GCC documents it as an extension; constexpr rejects it.
4. memcpy into a local: defined in both languages and compiles to a single register move at -O2.
5. std::bit_cast (C++20): defined, constexpr, and checks at compile time that the sizes match. The preferred C++ spelling.

**Casting a byte buffer to a struct.** Assistants parse binary formats with `reinterpret_cast<const Header *>(pkt + 1)`. Besides the aliasing question, the address may be misaligned: on this ABI a `uint32_t` must start at an address that is a multiple of 4, and `pkt + 1` is odd. UBSan's `alignment` check (part of `-fsanitize=undefined`) reports it even on arm64, where the load itself happens to work:

```
#include <cstdint>
#include <cstdio>
#include <cstring>

struct Header { std::uint32_t length; std::uint16_t type; };

// packet layout: 1 version byte, then the header
std::uint32_t length_cast(const unsigned char *pkt) {
    return reinterpret_cast<const Header *>(pkt + 1)->length;
}

std::uint32_t length_copy(const unsigned char *pkt) {
    Header h;
    std::memcpy(&h, pkt + 1, sizeof h);
    return h.length;
}

int main() {
    alignas(8) unsigned char pkt[16] = {1, 42, 0, 0, 0, 7, 0};
    std::printf("cast: %u\n", length_cast(pkt));
    std::printf("copy: %u\n", length_copy(pkt));
}

/* $ clang++ -std=c++20 -O0 -g -fsanitize=undefined header.cpp -o h && ./h
   header.cpp:9:55: runtime error: member access within misaligned address 0x00016bb1e211
     for type 'const Header', which requires 4 byte alignment
   header.cpp:9:55: runtime error: load of misaligned address 0x00016bb1e211 for type
     'const std::uint32_t' (aka 'const unsigned int'), which requires 4 byte alignment
   cast: 42
   copy: 42
   (hex dumps and SUMMARY lines omitted; long lines wrapped) */
```
*header.cpp*

One related rule did get friendlier. Before C++20, `static_cast<X *>(std::malloc(sizeof(X)))` technically pointed at no object, because nothing had started an object's lifetime there. The fix P0593R6 says some operations *implicitly create* objects of implicit-lifetime types (such as trivially copyable structs): `std::malloc`, `operator new`, and starting the lifetime of an `unsigned char` or `std::byte` array. cppreference notes it was treated as a defect report, so it applies to earlier standards too ([object](https://en.cppreference.com/w/cpp/language/object)). It does not make the misaligned cast above valid.

> **warn:** Misconception: "-fno-strict-aliasing makes type punning legal." It only turns off one optimization. A misaligned cast and an inactive union read are separate rules, and the flag says nothing about them.

> **key:** To reinterpret bytes in C++, use `std::bit_cast` or `std::memcpy`. Reading an inactive union member is fine in C but UB in C++. A `constexpr` function plus `static_assert` turns core-language UB on a given input into a compile error.

**Quiz:** A C++ code review shows `union { double d; uint64_t u; } x; x.d = v; return x.u;`. What is accurate?
A. Defined: unions exist for type punning
B. UB in ISO C++ because u is not the active member; GCC allows it as an extension, but use std::bit_cast
C. Defined only if v is finite
D. Implementation-defined: depends on endianness

*Answer:* B. UB in ISO C++ because u is not the active member; GCC allows it as an extension, but use std::bit_cast. C++ makes reading a non-active member undefined; many compilers, GCC among them (per its manual), support it as an extension, which is why it seems to work. In C the same code is allowed. std::bit_cast<uint64_t>(v) is the portable, constexpr-friendly replacement.

**Quiz:** Why did `static_assert(bits_union(1.0f) == 0x3f800000)` fail to compile while the program would run fine?
A. Constant evaluation must diagnose core-language UB, and reading the inactive member is UB
B. Unions are not allowed in constexpr functions
C. The value is wrong: 1.0f is not 0x3f800000
D. static_assert does not accept floating-point arguments

*Answer:* A. Constant evaluation must diagnose core-language UB, and reading the inactive member is UB. During constant evaluation an operation with core-language UB makes the expression non-constant, so the compiler reports it. At run time no such check exists. The bit_cast version passed with the same value, so the value is right.

## Lesson 8: Aliasing, restrict and const in C: promises the optimizer relies on

Two pointers *alias* when they refer to the same memory. An assistant asked to speed up a signal-processing loop often adds `restrict` to every pointer parameter, because compiler guides say it helps vectorization. Here is a helper that divides every sample by the first one, and a caller that normalizes a buffer in place.

Lesson 7 covered the C++ side of reading memory as another type. This lesson covers three C promises that the compiler takes at face value: `restrict` (these pointers do not alias), the *effective type* rule (memory written as a float is not read as an int), and `const` on objects (this never changes).

```
#include <stddef.h>
#include <stdio.h>

/* divide every sample by the first one ("restrict for speed") */
__attribute__((noinline))
void normalize(float *restrict out, const float *restrict in, size_t n) {
    for (size_t i = 0; i < n; i++)
        out[i] = in[i] / in[0];
}

int main(void) {
    float a[4] = {2, 4, 6, 8};
    normalize(a, a, 4);                 /* in-place call: out and in alias */
    printf("%g %g %g %g\n", a[0], a[1], a[2], a[3]);
}
```
*restrict.c: the signature promises that out and in never overlap; main breaks the promise*

**Predict:** With `a = {2, 4, 6, 8}`, what does `normalize(a, a, 4)` print when built at -O0, and at -O2?

*Answer:* **-O0 prints `1 4 6 8`; -O2 prints `1 2 3 4`**, the same on Apple clang 21 and gcc-16. At -O0 every pass re-reads `in[0]` from memory. The first pass stored 1 there, so every later sample is divided by 1. At -O2 the compiler loads `in[0]` once before the loop, which `restrict` allows: it promised that no store through `out` changes what `in` reads. Neither output is "the right one". The call is undefined, so the optimization level picked the answer.

```
$ clang -O0 restrict.c -o r && ./r
1 4 6 8
$ clang -O2 restrict.c -o r && ./r
1 2 3 4
$ gcc-16 -O0 restrict.c -o r && ./r
1 4 6 8
$ gcc-16 -O2 restrict.c -o r && ./r
1 2 3 4
$ gcc-16 -O2 -Wall restrict.c
restrict.c:13:15: warning: passing argument 1 to 'restrict'-qualified parameter aliases with argument 2 [-Wrestrict]
$ clang -O2 -Wall -Wextra restrict.c     # no warning
$ clang -O0 -fsanitize=address,undefined restrict.c -o r && ./r
1 4 6 8
```
*Real output, arm64 macOS. Only gcc warned, because the alias is visible at the call; the sanitizers have no restrict check.*

The rule ([cppreference restrict](https://en.cppreference.com/w/c/language/restrict)): if an object reachable through a `restrict` pointer P is modified during the block, then every access to that object in the block, reads included, "must occur through P (directly or indirectly), otherwise the behavior is undefined". `restrict` is a promise made by the function's *callers*, written in the function's signature. Nothing checks it.

The standard library uses it too: `memcpy` declares both pointers `restrict`, which is why an overlapping `memcpy` is UB (lesson 18). When generated code adds `restrict` "for speed", the review question is: does any caller pass overlapping buffers, now or after the next refactor? An in-place call like `scale(buf, buf, n)` is the usual answer.

**Animation: normalize(a, a, 4): what each build computes**
1. out and in both point at a = {2, 4, 6, 8}. The restrict qualifiers promise this never happens.
2. Pass 0 stores 2 / 2 = 1 into out[0], which is also in[0]. Both builds agree so far.
3. -O0 re-reads in[0] on every pass and now sees 1, so a[1] = 4 / 1 = 4. The rest are divided by 1 too.
4. -O2 loaded in[0] = 2 into a register before the loop, trusting restrict. Every sample is divided by 2.
5. The fix states the intent: read the first sample into a local before any store, and drop restrict. Both compilers then print 1 2 3 4 at -O0 and -O2.

**Effective type.** C's version of strict aliasing: an object may be read only through its own type, a compatible or qualified version of it, its signed or unsigned variant, an aggregate or union containing it, or a character type ([cppreference: effective type](https://en.cppreference.com/w/c/language/object#Strict_aliasing)). Compilers and optimization levels (-O2, LTO, inlining) shows the classic int and float example, so here is only the shape assistants write when "zeroing floats fast" through an integer pointer, and what each tool said about it.

```
#include <stdio.h>
#include <stdint.h>
/* "fast" zeroing of a float array through an integer pointer */
__attribute__((noinline)) float clear_and_read(float *f, uint32_t *u) {
    *f = 1.0f;
    *u = 0;              /* the caller passes the same address */
    return *f;           /* compiler may assume *u did not touch *f */
}
int main(void) {
    float x;
    printf("%g\n", clear_and_read(&x, (uint32_t *)&x));
}

/* clang -O0: 0   gcc-16 -O0: 0
   clang -O2: 1   gcc-16 -O2: 1
   clang -O2 -fno-strict-aliasing: 0
   gcc-16 -O2 -Wall: no warning
   gcc-16 -O2 -Wstrict-aliasing=1:
     warning: dereferencing type-punned pointer might break strict-aliasing rules
   clang -Wall -Wextra -Wstrict-aliasing: no warning
   clang -fsanitize=undefined: prints 0, no report
   clang -fsanitize=type: link error, Apple clang 21 ships no TypeSanitizer runtime */
```
*alias.c with real results. At -O2 both compilers return the 1.0f they stored, ignoring the integer store.*

So no default warning and no shipping sanitizer catches it here. Clang has an experimental [TypeSanitizer](https://clang.llvm.org/docs/TypeSanitizer.html) (`-fsanitize=type`) for exactly this, but the Apple toolchain used here could not link it. Review is the defense: any cast between pointer types other than to `char *`/`unsigned char *` needs a reason. The portable fix is `memcpy` (or `memset` for zeroing).

**Const objects.** Casting away `const` is allowed; *modifying* an object that was defined `const` is not: "Modifying a const object through a non-const access path ... results in undefined behavior" ([cppreference const_cast](https://en.cppreference.com/w/cpp/language/const_cast)). C has the same rule for a cast like `(int *)&limit`.

```
#include <cstdio>
const int max_conn = 10;
__attribute__((noinline)) void raise_limit(const int &limit) {
    const_cast<int &>(limit) = 100;      // compiles fine
}
int main() {
    raise_limit(max_conn);
    std::printf("max_conn = %d\n", max_conn);
}

/* constlocal.cpp: the same raise_limit, but max_conn is a local const int:
   std::printf("max_conn = %d, via pointer = %d\n",
               max_conn, *(volatile const int *)&max_conn);  */
```
*constmod.cpp: a global const passed to a helper that "temporarily" raises it*

**Predict:** `raise_limit` writes 100 through the cast. What happens for the global `max_conn`, and what for the local version?

*Answer:* **Global: every build (clang and g++, -O0 and -O2) died with SIGBUS, exit 138.** A const global with a constant initializer is placed in read-only memory, so the store faults. ASan reported "BUS on unknown address ... caused by a WRITE memory access" in `raise_limit`.

**Local: every build printed `max_conn = 10, via pointer = 100`.** The local lives on the writable stack, so the store succeeds, but the compiler had already substituted the constant 10 wherever `max_conn` is named. The program now holds two different values for one variable. No compiler warned in either case.

**String literals** are the same trap in C. A literal's type is `char[N]` in C (`const char[N]` in C++), so `char *level = "warn";` compiles without a cast, and "if a program attempts to modify the static array formed by a string literal, the behavior is undefined" ([C string literal](https://en.cppreference.com/w/c/language/string_literal)).

```
#include <ctype.h>
#include <stdio.h>

static void upcase(char *s) {
    for (; *s; s++) *s = (char)toupper((unsigned char)*s);
}

int main(void) {
    char *level = "warn";      /* type char[5] in C: no cast needed */
    upcase(level);             /* writes into the string literal */
    printf("%s\n", level);
}

/* clang -O0, gcc-16 -O0, gcc-16 -O2: exit 138 (SIGBUS, the literal is read-only)
   clang -O2: printed "warn" and exited 0 (the stores were dropped)
   clang -Wall -Wextra: no warning
   with -Wwrite-strings:
     clang: initializing 'char *' with an expression of type 'const char[5]'
            discards qualifiers
     gcc:   initialization discards 'const' qualifier from pointer target type */
```
*strlit.c: one source, a crash or a silently ignored write*

> **warn:** Misconception: "`restrict` and `const` are documentation." They are promises the optimizer uses. `restrict` lets it cache loads across stores; `const` on a definition lets it put the object in read-only memory and fold its value into every use. Breaking either changes results, not just style.

> **key:** In C review: a `restrict` parameter needs every caller to pass non-overlapping memory (in-place calls break it); a pointer cast to another non-character type needs `memcpy` instead; a cast that removes `const` must never be used to write to an object defined `const` or to a string literal. Build C with `-Wwrite-strings` so literals are `const` to the compiler too.

**Quiz:** Given `void scale(float *restrict out, const float *restrict in, float k, size_t n)` that writes `out[i] = in[i] * k`, which call is undefined behavior?
A. `scale(dst, src, 2.0f, n)` with two separate arrays
B. `scale(buf, buf, 2.0f, n)` to scale in place
C. `scale(buf + n, buf, 2.0f, n)` with a buffer of 2n floats
D. `scale(dst, src, 2.0f, 0)`

*Answer:* B. `scale(buf, buf, 2.0f, n)` to scale in place. In place, `out[i]` and `in[i]` are the same object, modified through out and read through in: exactly what restrict forbids. Option C uses two halves of one array that never overlap, which is fine. With n = 0 nothing is accessed, so there is nothing to violate.

**Quiz:** Which tool reported the integer store into a float object in alias.c in this lesson's runs?
A. UBSan (`-fsanitize=undefined`)
B. ASan (`-fsanitize=address`)
C. clang `-Wall -Wextra`
D. gcc `-Wstrict-aliasing=1`, and only that

*Answer:* D. gcc `-Wstrict-aliasing=1`, and only that. UBSan has no aliasing check and ASan sees only valid memory. Clang printed nothing even with -Wstrict-aliasing. Only gcc's most aggressive level, -Wstrict-aliasing=1, warned. TypeSanitizer targets this bug class but is experimental and was not available in Apple clang 21. Review has to catch it.

## Lesson 9: Dangling references to temporaries

A function returns a `std::string`, and the caller keeps a `std::string_view` of it. The line compiles, reads naturally, and is a use-after-free: the string is a *temporary* (an unnamed object created during an expression), and temporaries die at the end of the full expression that created them ([cppreference lifetime](https://en.cppreference.com/w/cpp/language/lifetime)).

```
#include <cstdio>
#include <string>
#include <string_view>

std::string make_greeting(std::string_view name) {
    return "hello, " + std::string(name) + "! (padded past SSO)";
}

int main() {
    std::string_view greeting = make_greeting("ana");
    std::printf("%.*s\n", (int)greeting.size(), greeting.data());
}
```
*dangle1.cpp: the suffix makes the string longer than libc++'s small-string buffer (SSO, the small string optimization, keeps short strings inside the object), so the characters live on the heap where ASan sees the free*

```
$ clang++ -std=c++20 -Wall -Wextra -g -fsanitize=address dangle1.cpp -o d1 && ./d1
dangle1.cpp:10:33: warning: object backing the pointer will be destroyed at the end of the full-expression [-Wdangling-gsl]
=================================================================
==42955==ERROR: AddressSanitizer: heap-use-after-free on address 0x604000000410 ...
READ of size 1 at 0x604000000410 thread T0
    ...
    #5 0x00010007cf1c in main dangle1.cpp:11
0x604000000410 is located 0 bytes inside of 48-byte region [0x604000000410,0x604000000440)
```
*Clang warns for this simplest form; frames inside printf omitted*

When does a reference keep a temporary alive? Binding a `const T&` or `T&&` *directly* to a temporary, or to a member of one (`make().field`), extends its lifetime to the reference's scope. A function call in between breaks the chain: "a temporary bound to a reference parameter in a function call exists until the end of the full expression containing that function call: if the function returns a reference, which outlives the full expression, it becomes a dangling reference" ([reference initialization](https://en.cppreference.com/w/cpp/language/reference_initialization#Lifetime_of_a_temporary)). A getter that returns `const std::vector<T>&` is such a function.

```
#include <cstdio>
#include <string>
#include <vector>

struct Config {
    std::vector<std::string> hosts{"alpha.internal", "beta.internal"};
    const std::vector<std::string> &host_list() const { return hosts; }
};

Config load_config() { return Config{}; }

int main() {
    const auto &a = load_config().hosts;        // member of a temporary
    std::printf("a[0]=%s\n", a[0].c_str());
    const auto &b = load_config().host_list();  // reference returned by a call
    std::printf("b[0]=%s\n", b[0].c_str());
}
```
*extend.cpp: the same data reached two ways*

**Predict:** Compiled as C++23 with ASan, which of the two prints fails?

*Answer:* **The second.** `load_config().hosts` is member access on a temporary, so the temporary `Config` lives as long as `a`. `load_config().host_list()` returns a reference through a function call; the `Config` dies at the end of line 15, and line 16 reads freed stack memory. ASan: "stack-use-after-scope ... READ of size 8 ... in main extend.cpp:16", pointing at the temporary from line 15. Clang printed no warning for this version; g++-16 did ("possibly dangling reference to a temporary [-Wdangling-reference]").

**Animation: Which temporary outlives its statement**
1. Line 13 binds a to a member of a temporary Config. The binding is direct, so the temporary is extended to the end of main.
2. Line 15 calls host_list() on a new temporary. The returned reference is bound to b, but the temporary itself dies when the statement ends.
3. Line 16 uses b after its object is gone. ASan reports stack-use-after-scope here; without ASan it may print the right host, garbage, or crash.

**std::max and std::min return references.** `const int &cap = std::max(limit, 10);` binds `cap` to whichever argument is larger; if that is the temporary `10`, it is destroyed at the semicolon. In the test program, Apple clang warned ("temporary bound to local reference 'cap' will be destroyed at the end of the full-expression [-Wdangling]"), and ASan reported stack-use-after-scope on the next line. Write `int cap = std::max(limit, 10);`: a copy costs nothing for an int.

**Range-for over a temporary's member.** `for (auto &x : make().items())` was UB until C++23: the loop keeps the returned reference alive but not the temporary it came from. C++23 adopted [P2718R0](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2718r0.html), which extends every temporary in the range initializer to the end of the loop ([cppreference](https://en.cppreference.com/w/cpp/language/range-for#Temporary_range_initializer)). Both compilers here implement it:

```
#include <cstdio>
#include <string>
#include <vector>

struct Config {
    std::vector<std::string> hosts{"alpha.internal", "beta.internal"};
    const std::vector<std::string> &host_list() const { return hosts; }
};

Config load_config() { return Config{}; }

int main() {
    for (const std::string &h : load_config().host_list())
        std::printf("host=%s\n", h.c_str());
}

/* -std=c++20, clang++:  (no warning) ERROR: AddressSanitizer: stack-use-after-scope
   -std=c++20, g++-16:   warning: possibly dangling reference to a temporary [-Wdangling-reference]
                          ERROR: AddressSanitizer: stack-use-after-scope
   -std=c++23, both:     host=alpha.internal
                          host=beta.internal */
```
*rangefor.cpp, built with -Wall -Wextra -fsanitize=address*

**Two more ways to return a dangling reference.** A function that returns one of its `const&` parameters, like `std::max`, dangles when the caller passes a temporary: `const std::string &name = longer(host, std::string("replica-") + host);` made ASan report stack-use-after-scope on the next line, g++ warned (`-Wdangling-reference`), clang did not, and clang-tidy's `bugprone-return-const-ref-from-parameter` flagged the function itself. *Coroutines* (functions that can suspend with `co_await` or `co_return` and resume later) keep reference parameters as references: they "may become dangling, if the coroutine is resumed after the lifetime of referred object ends" ([cppreference coroutines](https://en.cppreference.com/w/cpp/language/coroutines)). Take coroutine parameters by value.

```
#include <coroutine>
#include <cstdio>
#include <string>

struct Task {                                   // minimal lazy task
    struct promise_type {
        Task get_return_object() { return {std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() {}
    };
    std::coroutine_handle<promise_type> h;
    ~Task() { if (h) h.destroy(); }
};

Task upload(const std::string &path) {          // reference parameter
    std::printf("uploading %s\n", path.c_str());
    co_return;
}

int main() {
    std::string dir = "/var/spool/reports";
    Task t = upload(dir + "/q3.csv");           // the temporary dies at the semicolon
    t.h.resume();                               // body runs now: path dangles
}

/* clang++ -std=c++20 -fsanitize=address:  (no compiler warning)
   ERROR: AddressSanitizer: stack-use-after-scope ... READ of size 1
     #4 in upload(std::__1::basic_string<...> const&) (.resume) coro.cpp:18
   g++-16 -std=c++20 -O0:  printed "uploading " followed by a garbage byte
   clang-tidy cppcoreguidelines-avoid-reference-coroutine-parameters:
     coro.cpp:17:13: warning: coroutine parameters should not be references */
```
*coro.cpp: a lazy task whose body runs after the temporary argument is gone*

> **warn:** The C++23 fix covers only the range-for initializer. `const auto &v = make().items();` on its own line still dangles in C++23, and so does a lambda that captures a local by reference (`[&]`) and outlives the function, for example when it is returned or stored as a callback.

> **key:** A reference or view (string_view, span, iterator, reference returned by a getter) must not outlive the object it points into. When the object is a temporary and a function call sits in between, copy the value or name the object in its own variable first.

**Quiz:** Which declaration dangles in C++23?
A. const std::string &s = make_user().name;  (name is a data member)
B. std::string s = make_user().get_name();  (get_name returns const std::string&)
C. const std::string &s = make_user().get_name();
D. for (char c : make_user().get_name()) {}

*Answer:* C. const std::string &s = make_user().get_name();. Option C binds to a reference returned by a member function called on a temporary; the temporary dies at the semicolon. Option A is direct member access, which extends the temporary. Option B copies before the temporary dies. Option D is a range-for initializer, extended since C++23.

**Quiz:** `std::string_view name() const { return first_ + " " + last_; }` What is wrong?
A. Nothing: string_view can hold any string
B. string_view cannot be returned from const member functions
C. It returns a view into a temporary std::string that is destroyed when the function returns
D. It copies the string twice

*Answer:* C. It returns a view into a temporary std::string that is destroyed when the function returns. first_ + " " + last_ builds a temporary std::string; converting it to string_view keeps only a pointer and length. The temporary dies at the end of the return statement, so every caller gets a dangling view. Return std::string.

## Lesson 10: Moves, copies and raw-memory shortcuts on C++ objects

A log collector appends each line to a batch. To avoid a copy, the assistant writes `batch.push_back(std::move(line))`, then logs the line it just moved. `std::move` does not move anything by itself: it is a cast that lets the receiving object take over the source's resources (here, the string's heap buffer). What is left behind is a *moved-from* object.

This lesson collects C++ object bugs that compile cleanly: using moved-from objects, treating class objects as raw bytes, copying an owning pointer, slicing, and four library calls whose names promise more than they do.

```
#include <cstdio>
#include <string>
#include <vector>
int main() {
    std::vector<std::string> batch;
    std::string line = "first record";
    batch.push_back(std::move(line));
    std::printf("logged: '%s' (size %zu)\n", line.c_str(), line.size());   // use after move
    std::vector<int> ids{1, 2, 3};
    auto saved = std::move(ids);
    std::printf("ids.size() after move = %zu\n", ids.size());
}
```
*moved.cpp*

**Predict:** What does the first `printf` print, and what does the standard promise about it?

*Answer:* Both libc++ (clang) and libstdc++ (g++) printed `logged: '' (size 0)` and `ids.size() after move = 0`. For `line`, that emptiness is what these implementations do, not a guarantee: "all standard library objects that have been moved from are placed in a valid but unspecified state, meaning the object's class invariants hold (so functions without preconditions, such as the assignment operator, can be safely used on the object after it was moved from)" ([cppreference std::move](https://en.cppreference.com/w/cpp/utility/move)). Reading `line` is a logic bug; calling a function with a precondition, such as `front()`, on it can be UB.

```
$ clang++ -std=c++20 -Wall -Wextra moved.cpp      # no warning
$ clang-tidy -checks='-*,bugprone-use-after-move' moved.cpp -- -std=c++20
moved.cpp:8:46: warning: 'line' used after it was moved [bugprone-use-after-move]
moved.cpp:7:11: note: move occurred here
moved.cpp:11:50: warning: 'ids' used after it was moved [bugprone-use-after-move]
```
*Real output; clang-tidy from Homebrew LLVM 22 (paths trimmed). Compilers do not warn; the clang-tidy check does.*

Shapes to look for in generated code: a buffer moved into a container inside a loop and reused on the next pass without `clear()`; a variable moved in one function argument and used in another argument of the same call (argument order is unspecified, lesson 6); and `std::move` on a `const` object, which compiles and silently copies, because a const object cannot be modified, so the move constructor does not apply ([clang-tidy performance-move-const-arg](https://clang.llvm.org/extra/clang-tidy/checks/performance/move-const-arg.html)).

**Raw memory on class objects.** In C, `memset(&cfg, 0, sizeof cfg)` is the normal way to clear a struct. In C++ it is UB once the struct holds a non-trivial member such as `std::string`: `memset` requires a *TriviallyCopyable* type, one whose copy, move and destructor operations are all trivial (none user-provided, and every member trivially copyable too), so it can be copied byte by byte ([cppreference memset](https://en.cppreference.com/w/cpp/string/byte/memset)).

```
#include <cstdio>
#include <cstring>
#include <string>
struct Config { int retries; std::string host; double timeout; };
int main() {
    Config cfg;
    std::memset(&cfg, 0, sizeof cfg);   // "zero-initialize" like in C
    cfg.host = "db.internal";
    std::printf("%s %d\n", cfg.host.c_str(), cfg.retries);
}

/* clang++ -Wall -Wextra: warning: first argument in call to 'memset' is a pointer
     to non-trivially copyable type 'Config' [-Wnontrivial-memcall]
   g++-16 -Wall: warning: clearing an object of type 'struct Config' with no
     trivial copy-assignment; use assignment or value-initialization instead
     [-Wclass-memaccess]
   clang++ -O0/-O2 (libc++):  db.internal 0
   g++-16 -O0 (libstdc++):    db.internal 0
   g++-16 -O2 (libstdc++):    exit 133 (SIGTRAP); the whole of main compiled to
                              one instruction:   _main: brk #1000          */
```
*memsetcfg.cpp: three of four builds "work"; g++ -O2 replaced main with a trap*

Both compilers warn, which makes this one easy to catch if warnings are read. The fix is value-initialization, `Config cfg{};`, which zeroes the scalars and default-constructs the string. Wherever generated code does need a raw byte copy, put `static_assert(std::is_trivially_copyable_v<T>);` next to it so a later member change breaks the build instead of the program.

**An owning raw pointer with the default copy.** If a class frees a pointer in its destructor, the copy the compiler generates copies the pointer, not the buffer, and two objects now own one allocation. This is the *rule of three*: a class that needs a user-defined destructor almost certainly needs a user-defined copy constructor and copy assignment too ([cppreference rule of three](https://en.cppreference.com/w/cpp/language/rule_of_three)). The double free itself, and why attackers like it, is covered in Memory safety bugs.

```
#include <cstdio>
#include <cstring>

class Buffer {
    char *data_;
public:
    explicit Buffer(const char *s) : data_(new char[std::strlen(s) + 1]) { std::strcpy(data_, s); }
    ~Buffer() { delete[] data_; }
    const char *c_str() const { return data_; }
};                                   // no copy constructor, no copy assignment

void print(Buffer b) { std::printf("%s\n", b.c_str()); }   // takes a copy

int main() {
    Buffer greeting("hello");
    print(greeting);                 // the copy shares data_, and its destructor frees it
}                                    // greeting's destructor frees it again

/* clang++ -fsanitize=address:
   ERROR: AddressSanitizer: attempting double-free on 0x6020000000d0 in thread T0:
       #1 in Buffer::~Buffer() ruleof3.cpp:8   ... in main ruleof3.cpp:17
   freed by thread T0 here:  ... in main ruleof3.cpp:16
   clang-tidy cppcoreguidelines-special-member-functions:
   warning: class 'Buffer' defines a non-default destructor but does not define a copy
   constructor, a copy assignment operator, a move constructor or a move assignment
   operator */
```
*ruleof3.cpp (ASan output trimmed). Fix: hold a std::string or std::unique_ptr<char[]>, the rule of zero.*

**Animation: What std::remove really does to {1, 0, 2, 0, 3}**
1. The goal is to drop the zeros. The vector has 5 elements.
2. std::remove moves the kept values 1, 2, 3 to the front and returns an iterator to index 3. It cannot change the size: an algorithm only sees iterators, not the container.
3. If the result is ignored, size() is still 5 and the loop prints 1 2 3 0 3. The tail values are only "valid but unspecified"; here they happened to be 0 and 3.
4. v.erase(returned, v.end()) or C++20 std::erase(v, 0) removes the tail. The size becomes 3.

```
#include <algorithm>
#include <cstdio>
#include <vector>
int main() {
    std::vector<int> v{1, 0, 2, 0, 3};
    std::remove(v.begin(), v.end(), 0);           // "remove the zeros"
    std::printf("size=%zu:", v.size()); for (int x : v) std::printf(" %d", x); std::printf("\n");
    std::vector<int> w{1, 0, 2, 0, 3};
    std::erase(w, 0);                              // C++20
    std::printf("size=%zu:", w.size()); for (int x : w) std::printf(" %d", x); std::printf("\n");
}

/* clang++ -O2 -Wall: warning: ignoring return value of function declared with
     'nodiscard' attribute
   g++-16 -O2 -Wall: warning: ignoring return value of 'std::remove(...)',
     declared with attribute 'nodiscard' [-Wunused-result]
   size=5: 1 2 3 0 3
   size=3: 1 2 3 */
```
*removebug.cpp: both libraries mark std::remove [[nodiscard]], so discarding the result warns; storing it and then not erasing does not*

See [cppreference std::remove](https://en.cppreference.com/w/cpp/algorithm/remove) for the remove-then-erase idiom and [std::erase](https://en.cppreference.com/w/cpp/container/vector/erase2) for the C++20 one-call form.

**`std::vector<bool>` is not a container of bools.** It packs bits, so `operator[]` returns a proxy object by value, not a `bool&` ([cppreference](https://en.cppreference.com/w/cpp/container/vector_bool)). `auto first = load_flags()[0];` deduces the proxy, which points into the temporary vector's storage. In the test program ASan reported "heap-use-after-free ... READ of size 8" on the line that read `first`, and a plain clang -O2 build printed `first = 0` although the flag was true. Write `bool first = ...`. The same type also does not let two threads modify different elements concurrently.

```
#include <cstdio>
#include <stdexcept>
#include <string>

struct HttpError : std::runtime_error {
    int status;
    HttpError(int s, const std::string &msg) : std::runtime_error(msg), status(s) {}
};

void fetch() { throw HttpError(503, "upstream unavailable"); }

int main() {
    try { fetch(); }
    catch (std::exception e) {                 // caught by value
        std::printf("error: %s\n", e.what());
    }
    try { fetch(); }
    catch (const std::exception &e) {          // caught by reference
        std::printf("error: %s\n", e.what());
    }
}

/* clang++ and g++-16 both print:
   error: std::exception
   error: upstream unavailable
   g++-16 -Wall: warning: catching polymorphic type 'class std::exception' by value
     [-Wcatch-value=]        (clang: no warning; clang-tidy: catch handler catches
     by value; should catch by reference instead
     [cert-err09-cpp,misc-throw-by-value-catch-by-reference]) */
```
*slicing.cpp: catching by value copies only the base part*

That is *slicing*: copying a derived object into a base-class variable keeps only the base part, so virtual calls such as `what()` answer for the base. It happens with by-value parameters (`void log(Shape s)`) as well as `catch` clauses. Catch by `const&` and pass polymorphic objects by reference or pointer.

**`std::map::operator[]` inserts.** `if (quota[u] > 0)` looks like a lookup, but `operator[]` default-inserts any missing key ([cppreference](https://en.cppreference.com/w/cpp/container/map/operator_at)). Checking three users against a map holding only alice printed `alice may upload` and then `quota.size() = 3`. Use `find`, `contains` (C++20) or `at` for lookups; on `unordered_map` the hidden insertion can also rehash and invalidate iterators (lesson 11).

```
#include <cstdio>
#include <string>
#include <string_view>

// was: void open_report(const std::string &path); changed to string_view "for speed"
void open_report(std::string_view path) {
    std::printf("fopen(\"%s\")\n", path.data());   // expects a NUL-terminated string
}

int main() {
    std::string file = "q3-report.csv.bak";
    std::string_view name = file;
    name.remove_suffix(4);                           // drop ".bak"
    std::printf("view = %.*s\n", (int)name.size(), name.data());
    open_report(name);
}

/* clang++ and g++-16:
   view = q3-report.csv
   fopen("q3-report.csv.bak")
   clang-tidy bugprone-suspicious-stringview-data-usage:
   warning: result of a `data()` call may not be null terminated, provide size
   information to the callee to prevent potential issues */
```
*svdata.cpp: a parameter changed from const std::string& to std::string_view "for performance"*

`string_view::data()` "returns a pointer to a buffer that is not necessarily null-terminated", and passing it to a function that takes only a `const char*` "is typically a mistake" ([cppreference](https://en.cppreference.com/w/cpp/string/basic_string_view/data)). Here the view stops at `.csv` but `printf` (or `fopen`) reads to the terminator of the underlying string, so the wrong file is named. When the view covers a buffer with no terminator at all, the read runs past the end. Before converting a `std::string` parameter to `std::string_view`, check every use of `.data()` and `.c_str()` downstream.

> **warn:** Misconception: "after a move the object is empty." The standard library promises only a valid but unspecified state, and user-defined types promise whatever their authors wrote. After `std::move(x)`, the safe next steps for `x` are assigning a new value, destroying it, or calling functions with no preconditions such as `clear()` or `size()`; never rely on its contents.

> **key:** For C++ object code, ask: is anything used after `std::move`? Is any class object cleared or copied with `memset`/`memcpy`? Does a class with a destructor that frees memory also define or delete copying? Is a polymorphic object copied by value? Does a call named remove, `operator[]` or `data()` do what the name suggests?

**Quiz:** `struct Config { int retries; std::string host; double timeout; };` Generated code clears it with `Config cfg; memset(&cfg, 0, sizeof cfg);`. What is the right fix?
A. Cast the pointer: `memset((void *)&cfg, 0, sizeof cfg)`
B. Use `Config cfg{};` (value-initialization)
C. Call `memset` before the constructor runs, using `malloc`
D. Keep it: g++ and clang both print the right values at -O0

*Answer:* B. Use `Config cfg{};` (value-initialization). Value-initialization zeroes retries and timeout and constructs an empty host string. The cast only silences clang's warning; the behavior is still undefined, and g++ -O2 compiled main to a trap. Raw memory from malloc holds no std::string object at all. Working at -O0 proves nothing.

**Quiz:** A function `void open_report(std::string_view path)` calls `fopen(path.data(), "r")`. A caller passes a view made with `remove_suffix(4)` on `"q3-report.csv.bak"`. What happens?
A. fopen receives "q3-report.csv": data() stops at the view's end
B. It fails to compile: data() is not available on a const view
C. fopen receives "q3-report.csv.bak": data() points into the original buffer, and fopen reads to its terminator
D. It throws std::out_of_range

*Answer:* C. fopen receives "q3-report.csv.bak": data() points into the original buffer, and fopen reads to its terminator. A view is a pointer and a length. data() returns the pointer, and fopen knows nothing about the length, so it reads until the NUL of the underlying string. With a buffer that has no NUL, the read runs out of bounds. Pass std::string (or construct one from the view) to C APIs.

## Lesson 11: Iterator and reference invalidation in standard containers

Generated code often modifies a container while looping over it. Here a retry queue appends a retry task for every task that still has retries left. With three tasks, two of which have retries, the queue should end with 5 tasks.

```
#include <cstdio>
#include <string>
#include <vector>

struct Task { std::string name; int retries; };

// Requeue every failed task once, at the back of the queue.
void requeue_failed(std::vector<Task> &queue) {
    for (Task &t : queue) {
        if (t.retries > 0) {
            queue.push_back({t.name + "-retry", t.retries - 1});
        }
    }
}

int main() {
    std::vector<Task> q = {{"build", 1}, {"test", 0}, {"deploy", 2}};
    requeue_failed(q);
    std::printf("%zu tasks\n", q.size());
}
```
*inval.cpp*

**Predict:** Built normally at -O2 (no sanitizer), what does it print?

*Answer:* **"4 tasks", with exit status 0**, from both clang and g++-16. The retry for "deploy" is silently missing. The first `push_back` grew the vector, which moved the elements to a new buffer; the loop kept walking the freed old buffer and read stale data. ASan and the libstdc++ debug mode both stop it:

```
$ clang++ -std=c++20 -O2 inval.cpp -o iv2 && ./iv2
4 tasks
$ clang++ -std=c++20 -O0 -g -fsanitize=address inval.cpp -o iv && ./iv
==46143==ERROR: AddressSanitizer: heap-use-after-free on address 0x608000000158 ...
READ of size 4 at 0x608000000158 thread T0
    #0 ... in requeue_failed(std::__1::vector<Task, std::__1::allocator<Task>>&) inval.cpp:10
$ g++-16 -std=c++20 -g -D_GLIBCXX_DEBUG inval.cpp -o iv4 && ./iv4
/opt/homebrew/Cellar/gcc/16.2.0/include/c++/16/debug/safe_iterator.h:392:
...
Error: attempt to increment a singular iterator.
$ echo $?
134
```
*134 = 128 + 6, SIGABRT; addresses and some frames trimmed*

The rule for `std::vector::push_back`: "If after the operation the new size() is greater than old capacity() a reallocation takes place, in which case all iterators (including the end() iterator) and all references to the elements are invalidated. Otherwise only the end() iterator is invalidated" ([cppreference](https://en.cppreference.com/w/cpp/container/vector/push_back)). A range-for loop holds a begin and an end iterator for the whole loop, and `t` is a reference into the buffer, so all three dangle after the first reallocation. A *singular* iterator, in libstdc++'s message, is one that no longer refers to any container.

**Animation: What push_back did to the loop variable**
1. Size 3, capacity 3. The loop reference t points at "build", which has retries, so the body calls push_back.
2. No room left: the vector allocates a bigger buffer, moves the three tasks over, appends build-retry and frees the old buffer. Capacity 6 here is illustrative; growth factors vary by library.
3. The loop advances its old iterator into freed memory. What it reads there is whatever the allocator left behind: "deploy" was skipped in the real run.

**Erasing while iterating** is the other classic. `vector::erase` invalidates "iterators (including the end() iterator) and references to the elements at or after the point of the erase" and returns an iterator to the element after the removed one ([cppreference](https://en.cppreference.com/w/cpp/container/vector/erase)). The generated loop ignores that return value:

```
#include <cstdio>
#include <vector>

int main() {
    std::vector<int> v = {1, 2, 4, 5, 6};
    for (auto it = v.begin(); it != v.end(); ++it)
        if (*it % 2 == 0)
            v.erase(it);                 // drop even numbers
    for (int x : v) std::printf("%d ", x);
    std::printf("\n");

    std::vector<int> w = {1, 2, 4, 5, 6};
    std::erase_if(w, [](int x) { return x % 2 == 0; });   // C++20
    for (int x : w) std::printf("%d ", x);
    std::printf("\n");
}

/* $ clang++ -std=c++20 -O2 erase.cpp -o er && ./er; echo "exit=$?"
   exit=138
   $ g++-16 -std=c++20 -g -D_GLIBCXX_DEBUG erase.cpp -o er2 && ./er2
   Error: attempt to increment a singular iterator.
   $ clang++ -std=c++20 -g -fsanitize=address erase.cpp -o er3 && ./er3
   ==47919==ERROR: AddressSanitizer: container-overflow on address 0x603000001c40 ... */
```
*erase.cpp: 138 = 128 + 10, SIGBUS; the erase_if line never ran*

**Animation: Why the erase loop runs off the end**
1. it at index 1 sees 2 and erases it. The elements after it shift left, so index 1 now holds 4.
2. ++it moves to index 2: the 4 that slid into index 1 is never examined. This is the quiet bug, even before UB.
3. At index 3 it erases 6, the last element. Now it equals the new end().
4. ++it steps past end(), so it != v.end() stays true and the loop reads beyond the elements until it crashes (SIGBUS in the real run). Strictly, the erase already invalidated it.

Other containers have other rules; cppreference keeps one [table](https://en.cppreference.com/w/cpp/container#Iterator_invalidation). Worth remembering:

- `std::unordered_map`: an insertion that causes a rehash invalidates iterators but not references, and `operator[]` counts as an insertion because it may add a key.
- `std::map`, `std::set`, `std::list`: insertion invalidates nothing; erasure invalidates only the erased elements.
- `std::deque`: inserting at either end invalidates iterators but not references.

Fixes: loop by index over the original count (`for (size_t i = 0, n = q.size(); i < n; ++i)`) and copy what you need before `push_back`; collect new items in a second vector and append after the loop; use `it = v.erase(it)` without `++it` on that path; or, simplest, C++20 `std::erase_if(v, pred)`.

> **tip:** libstdc++ is GCC's C++ standard library; libc++ is LLVM's, the one Apple clang uses. Run tests once with `-D_GLIBCXX_DEBUG` (libstdc++) and once with `-fsanitize=address`. In these runs libc++'s debug hardening mode did not flag the push_back case: its documentation says iterator checks need bounded iterators enabled in the library ABI ([libc++ hardening](https://libcxx.llvm.org/Hardening.html)).

> **warn:** Misconception: "`v.reserve(n)` first makes it safe." Only if the reserved capacity is never exceeded, a fact a later edit can silently break. And the range-for still stops at the old end(), so newly added items are never visited.

> **key:** Any operation that may reallocate or remove elements can invalidate iterators, references and pointers into the container, including the hidden ones a range-for loop holds. Do not modify a container's size while iterating it unless the container's rules say that is safe.

**Quiz:** `std::unordered_map<std::string, int> m; for (auto &[k, v] : m) if (v < 0) m[k + "_neg"] = -v;` What is the problem?
A. None: references into unordered_map are stable
B. Structured bindings cannot be used with unordered_map
C. Only a performance problem: extra hashing
D. operator[] may insert and trigger a rehash, which invalidates the iterators the loop is using

*Answer:* D. operator[] may insert and trigger a rehash, which invalidates the iterators the loop is using. References survive a rehash, but iterators do not, and the range-for advances an iterator. operator[] inserts the new key, and an insertion can cause a rehash. Collect new entries in a separate vector and insert them after the loop.

**Quiz:** Which fix makes requeue_failed correct?
A. Loop by index up to the original size, copy name and retries, then push_back
B. Add queue.reserve(queue.size() + 1) before the loop
C. Change Task & to auto & in the loop
D. Use queue.emplace_back instead of push_back

*Answer:* A. Loop by index up to the original size, copy name and retries, then push_back. With an index and a saved count, each access re-reads queue[i] from the current buffer, and copying the fields first means nothing dangles during push_back. reserve(size + 1) only helps if at most one task is added. auto & and emplace_back reallocate exactly like the original.

## Lesson 12: Construction, destruction and static initialization order

A plugin framework wants every plugin to register itself, so the base class constructor logs the plugin's name through a virtual function. Each derived class overrides `name()`. It reads like textbook polymorphism.

This lesson is about the moments when an object is only partly there: while its constructors and destructors run, when it is deleted through the wrong pointer type, and before main, when globals in different files are initialized in an order nobody chose.

```
#include <cstdio>
#include <string>
struct Plugin {
    Plugin() { std::printf("registering %s\n", name().c_str()); }
    virtual ~Plugin() = default;
    virtual std::string name() const { return "Plugin"; }
};
struct CsvExporter : Plugin {
    std::string name() const override { return "CsvExporter"; }
};
int main() { CsvExporter e; std::printf("later: %s\n", e.name().c_str()); }
```
*vctor.cpp*

**Predict:** What are the two lines of output?

*Answer:* `registering Plugin` then `later: CsvExporter` (clang and g++ alike). While `Plugin()` runs, the `CsvExporter` part of the object has not been constructed yet, so a virtual call resolves to `Plugin::name`: "during construction or destruction, the more-derived classes do not exist" ([cppreference virtual](https://en.cppreference.com/w/cpp/language/virtual#During_construction_and_destruction)). Here that is merely a wrong log line; if `Plugin::name` were pure virtual, the call would be UB. No compiler warned; the clang analyzer check `clang-analyzer-optin.cplusplus.VirtualCall` did: "Call to virtual method 'Plugin::name' during construction bypasses virtual dispatch".

**Animation: Which name() a call reaches while the object is built and destroyed**
1. Plugin() is running. Only the base part exists, so the object behaves as a Plugin and the call reaches Plugin::name.
2. Both constructors have finished. A call made now (from main) reaches CsvExporter::name, the override.
3. Destruction runs in reverse. ~CsvExporter has finished, so inside ~Plugin the object is a Plugin again: a "flush through a virtual hook" in a base destructor never reaches the derived code.

The fix is to keep virtual calls out of constructors and destructors: pass the data the base needs as a constructor argument (`Plugin(std::string name)`), or construct first and register second, in a factory function.

**Deleting through a base pointer.** "If ptr is a pointer to a base class subobject of the object that was allocated with new, the destructor of the base class must be virtual, otherwise the behavior is undefined" ([cppreference delete](https://en.cppreference.com/w/cpp/language/delete)). `std::unique_ptr<Base>` calls `delete` on a `Base*`, so it inherits the rule. `std::shared_ptr` is different: `make_shared<Poly>()` records a deleter for the real type.

```
#include <cstdio>
#include <memory>

struct Shape {
    virtual double area() const = 0;
    ~Shape() { std::puts("~Shape"); }          // public, non-virtual
};

struct Poly : Shape {
    double area() const override { return 1.0; }
    ~Poly() { std::puts("~Poly"); }            // would free the vertex buffer
};

int main() {
    std::setvbuf(stdout, nullptr, _IONBF, 0);
    { std::shared_ptr<Shape> s = std::make_shared<Poly>(); }
    std::puts("--");
    { std::unique_ptr<Shape> u = std::make_unique<Poly>(); }
}

/* shared_ptr part, all four builds:   ~Poly  ~Shape
   unique_ptr part:
     g++-16 -O0 / -O2:   ~Shape            (no ~Poly; exit 0, no warning with -Wall -Wextra)
     clang++ -O0 / -O2:  exit 133 (SIGTRAP) after "--", nothing printed
   clang++ with no flags:
     .../c++/v1/__memory/unique_ptr.h:75:5: warning: delete called on 'Shape' that is
     abstract but has non-virtual destructor [-Wdelete-abstract-non-virtual-dtor] */
```
*delbase.cpp: the same class pair owned by shared_ptr and by unique_ptr*

So the outcome ranged from a silent partial destruction (g++: `~Poly` never ran, so whatever it frees leaks) to a trap (clang), and only clang warned. Two variants did not trap under clang either: with a defaulted `~Shape()` the binary exited 0 silently, and with a non-abstract base it printed only `~Shape`. Fix: `virtual ~Shape() = default;` in any class meant to be used through a base pointer, or make the base destructor `protected` and non-virtual so deleting through the base does not compile ([C++ Core Guidelines C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rc-dtor-virtual)). clang-tidy `cppcoreguidelines-virtual-class-destructor` flagged both classes here.

**Throwing from a destructor.** Destructors are implicitly `noexcept`, and when an exception reaches the end of a non-throwing function, `std::terminate` is called ([cppreference noexcept](https://en.cppreference.com/w/cpp/language/noexcept_spec)). A destructor that commits and throws on failure ends the process, `catch` or not.

```
#include <cstdio>
#include <stdexcept>

bool commit() { return false; }            // the database said no

struct Transaction {
    ~Transaction() {
        if (!commit())
            throw std::runtime_error("commit failed");   // destructors are noexcept
    }
};

int main() { std::setvbuf(stdout, nullptr, _IONBF, 0);
    try {
        Transaction t;
        std::puts("writing rows");
    } catch (const std::exception &e) {
        std::printf("caught: %s\n", e.what());
    }
}

/* clang++ -O2:  writing rows
                 libc++abi: terminating due to uncaught exception of type
                 std::runtime_error: commit failed          (exit 134)
   g++-16 -O2:   writing rows
                 terminate called after throwing an instance of 'std::runtime_error'
                   what():  commit failed                     (exit 134)
   Warnings by default:
     clang: '~Transaction' has a non-throwing exception specification but can still throw [-Wexceptions]
     g++:   'throw' will always call 'terminate' [-Wterminate] */
```
*dtorthrow.cpp: the catch block never runs. Report the failure from an explicit commit() call instead.*

**Static initialization order.** Globals with dynamic initializers (a constructor call or a function call, not a constant) run before main. Within one translation unit (TU, one .cpp file after preprocessing) they run in order of definition. Across TUs the order is unspecified: "If an object in one translation unit relies on an object in another translation unit already being initialized, a crash can occur if the compiler decides to initialize them in the wrong order" ([cppreference SIOF](https://en.cppreference.com/w/cpp/language/siof)). The usual name is the *static initialization order fiasco*.

```
// registry.cpp
#include <map>
#include <string>
std::map<std::string, int> &codes();
std::map<std::string, int> registry = {{"ok", 200}, {"missing", 404}};
std::map<std::string, int> &codes() { return registry; }

// lookup.cpp
#include <cstdio>
#include <map>
#include <string>
std::map<std::string, int> &codes();
int not_found = codes().at("missing");     // dynamic init in another TU
int main() { std::printf("not_found = %d\n", not_found); }
```
*Two files: an error-code registry and a global looked up from it*

**Predict:** `clang++ registry.cpp lookup.cpp` prints `not_found = 404`. What does `clang++ lookup.cpp registry.cpp` print?

*Answer:* **It never reaches main**: `libc++abi: terminating due to uncaught exception of type std::out_of_range: map::at:  key not found` (exit 134); g++ behaved the same way for the same link order. The initializers ran in link order, so `not_found` was initialized first and called `codes().at("missing")` on a map whose constructor had not run. Using an object before its lifetime starts is UB; here the zero-filled storage looked like an empty map, so `at` threw. Swapping two file names in a build script changed the program.

**Animation: Before main: two link orders and the fix**
1. Link order registry.cpp lookup.cpp: the map is built first, then not_found reads it and gets 404. Correct by luck.
2. Link order lookup.cpp registry.cpp: not_found runs first, at() sees no entries and throws, and the process terminates before the map or main ever run.
3. Fix: make the map a function-local static. The first call to codes() builds it, whichever TU calls first, so both link orders print 404.

```
#include <map>
#include <string>
std::map<std::string, int> &codes() {
    static std::map<std::string, int> registry = {{"ok", 200}, {"missing", 404}};
    return registry;                  // built on first call, from any TU
}

/* clang++ lookup.cpp registry_fixed.cpp && ./a.out    not_found = 404
   g++-16  lookup.cpp registry_fixed.cpp && ./a.out    not_found = 404

   Detecting the original bug with ASan, even in the order that "works":
   $ clang++ -g -fsanitize=address registry.cpp lookup.cpp -o s
   $ ASAN_OPTIONS=check_initialization_order=1:strict_init_order=1 ./s
   ERROR: AddressSanitizer: initialization-order-fiasco on address 0x0001026e0248
       #3 in __cxx_global_var_init lookup.cpp:5
   0x0001026e0248 is located 8 bytes inside of global variable 'registry'
     defined in 'registry.cpp' */
```
*registry_fixed.cpp, and ASan finding the dependency (output trimmed)*

A function-local static is initialized the first time control passes through its declaration, exactly once even when threads race (C++11) ([storage duration](https://en.cppreference.com/w/cpp/language/storage_duration#Static_block_variables)). C++20 `constinit` makes the program ill-formed unless a variable is initialized at compile time, which rules the fiasco out for that variable ([constinit](https://en.cppreference.com/w/cpp/language/constinit)). ASan's init-order checks are "turned off by default"; `check_initialization_order=1` reports only the order that actually broke, and `strict_init_order=1` also flags the lucky one ([ASan wiki](https://github.com/google/sanitizers/wiki/AddressSanitizerInitializationOrderFiasco)).

A relative is the *one definition rule* (ODR): an inline function, class or template defined differently in two TUs, such as a struct whose layout depends on a macro set in one file only. The program is "ill-formed, no diagnostic required" ([definition](https://en.cppreference.com/w/cpp/language/definition#One_Definition_Rule)): no tool is obliged to tell you.

> **warn:** Misconception: "it worked in the test binary, so the init order is fine." The order across files depends on link order, which build systems change when a file is added or renamed. Any global whose initializer calls into another file is a latent crash.

> **key:** Objects are only partly there during construction, destruction and static initialization. In review: no virtual calls from constructors or destructors; a virtual (or protected) destructor in every polymorphic base; no throwing destructors; no global whose initializer reads a global from another file (use a function-local static or `constinit`).

**Quiz:** A `std::unique_ptr<Shape>` owns a `Poly`, and `~Shape` is public and non-virtual. Which statement matches the runs in this lesson?
A. It is undefined behavior; g++ silently skipped ~Poly and clang's binary trapped, and only clang warned
B. It is fine because unique_ptr remembers the real type, like shared_ptr
C. It is fine as long as Poly has no data members
D. It fails to compile in C++20

*Answer:* A. It is undefined behavior; g++ silently skipped ~Poly and clang's binary trapped, and only clang warned. unique_ptr<Shape> deletes a Shape*, so the base destructor must be virtual. g++ ran only ~Shape (exit 0, no warning); clang's binary hit a trap; clang warned with no flags at all. shared_ptr created with make_shared<Poly> stores a deleter for Poly, which is why that half ran ~Poly. The rule does not depend on data members.

**Quiz:** Which change removes the initialization-order bug in registry.cpp and lookup.cpp?
A. Mark `registry` as `static` at namespace scope
B. Link the files in the order registry.cpp lookup.cpp and document it
C. Move the map into `codes()` as a function-local static
D. Mark `not_found` as `volatile`

*Answer:* C. Move the map into `codes()` as a function-local static. A function-local static is built on the first call, from whichever TU calls first. Making registry static only changes its linkage: it is still a global with a dynamic initializer, so the order across files is unchanged. A documented link order breaks at the next build change. volatile has nothing to do with initialization.

## Lesson 13: Uninitialized reads and impossible bool values

A variable that is assigned on one path and read on all of them:

```
#include <stddef.h>

size_t pick(int x) {
    size_t a;
    if (x)
        a = 42;
    return a;
}

/* clang -O2 and gcc-16 -O2 both compile pick to "return 42":
   _pick:   mov w0, #42 ; ret          (clang)
   _pick:   mov x0, 42  ; ret          (gcc-16)
   clang -Wall:  warning: variable 'a' is used uninitialized whenever 'if'
                 condition is false [-Wsometimes-uninitialized]
   gcc-16 -Wall -Wextra, at -O0 and at -O2: no warning */
```
*uninit.c, with real assembly and diagnostics*

Both compilers dropped the test entirely: if x is 0, reading `a` is UB, so they may pick any value, and 42 makes the branch disappear. cppreference shows this same function on its [UB page](https://en.cppreference.com/w/c/language/behavior). In C the rule is that reading an uninitialized automatic variable whose address was never taken is UB ([conversion](https://en.cppreference.com/w/c/language/conversion)). Clang warned; gcc-16 said nothing at either level.

C++26 changes the C++ side. Under [P2795R5](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2795r5.html), "Erroneous behaviour for uninitialized reads", such a read has *erroneous behavior*: the variable holds some implementation-chosen value, diagnosing the read is recommended, and the optimizer may no longer treat it as impossible. The attribute `[[indeterminate]]` opts a variable back into the old rule. GCC's manual says that for C++26, with no `-ftrivial-auto-var-init` option given, automatic variables are zero-initialized ([GCC optimize options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)).

A value can also be *invalid* rather than uninitialized. A `bool` occupies a byte, but only the bit patterns for false and true are valid values; this is the "invalid scalar" case on cppreference's [UB page](https://en.cppreference.com/w/cpp/language/ub#UB_and_optimization). Generated deserialization code copies wire bytes straight into structs with bool fields.

```
#include <cstdio>
#include <cstring>

struct Flags { bool urgent; bool retry; };

__attribute__((noinline)) Flags decode(const unsigned char *wire) {
    Flags f;
    std::memcpy(&f, wire, sizeof f);     // trusts the sender's bytes
    return f;
}

int main() {
    const unsigned char wire[2] = {2, 0};   // sender wrote 2, not 1
    Flags f = decode(wire);
    std::printf("urgent=%d  !urgent=%d  urgent^1=%d\n",
                f.urgent, !f.urgent, f.urgent ^ 1);
}
```
*badbool.cpp*

**Predict:** The sender put the byte 2 in the `urgent` field. What do `f.urgent`, `!f.urgent` and `f.urgent ^ 1` print with clang++, and with g++-16?

*Answer:* **clang++: `urgent=0 !urgent=1 urgent^1=1`. g++-16: `urgent=2 !urgent=3 urgent^1=3`**, at -O0 and at -O2 alike. Under GCC the flag is both "urgent" (2 is non-zero) and "not urgent" (3 is non-zero): any `if (f.urgent)` and `if (!f.urgent)` can both run. Clang kept only the lowest bit, so it called the message not urgent. UBSan reports "load of value 2, which is not a valid value for type 'bool'" for each of the three reads.

**Animation: One byte, two compilers, three contradictions**
1. memcpy put the byte 2 into a bool. Valid bools are 00000000 and 00000001; this pattern is neither.
2. Clang reads a bool by keeping only bit 0, which is 0 here. So urgent is 0 and !urgent is 1: consistent, but the sender meant true.
3. GCC passes the byte through as 2, and computes !b as b XOR 1, a shortcut that is right only for 0 and 1. 2 XOR 1 = 3, which is true.
4. Both compilers were entitled to their shortcuts: loading a bool whose byte is not 0 or 1 is UB, so neither result is wrong.

In C++ the same applies to an unscoped enum without a fixed underlying type loaded from outside (`-fsanitize=enum` checks its range); a fixed underlying type, as every `enum class` has, allows any value of that type, as does C. The fixes are boring and reliable:

- Decode external bytes through `unsigned char` and convert explicitly: `f.urgent = wire[0] != 0;`, or reject values other than 0 and 1.
- Initialize every local at its declaration. In test builds, Clang's `-ftrivial-auto-var-init=pattern` fills locals with a repeated byte (0xAA here), so clang -O2 compiled `pick(0)` to return 0xaaaaaaaaaaaaaaaa, an obviously wrong value. GCC's version (byte 0xFE) does not help here: its manual says GCC still optimizes as if the variable were uninitialized, and gcc-16 -O2 kept `return 42`.
- Use the warning that exists on your compiler (`-Wsometimes-uninitialized` on Clang, `-Wmaybe-uninitialized` on GCC), knowing each misses cases the other finds.

Leaking uninitialized memory to an attacker is a security topic, covered in Memory safety bugs: overflows, use-after-free and friends.

> **warn:** Misconception: "uninitialized locals are zero in debug builds, so it is fine." Whatever the stack held is what you get (taking the address does not make the read safe), and the optimizer may skip the read entirely, as `pick` showed. C++26 makes the read an erroneous value instead of UB, but GCC's manual says GCC still optimizes as if the variable were uninitialized, so g++-16 -std=c++26 -O2 still compiled `pick` to `return 42`. Initialize.

> **key:** A read of an uninitialized local (C, and C++ before C++26) or of a bool (or, in C++, an enum) holding an impossible bit pattern is UB, and compilers really do return constants or contradictory truth values. Initialize at declaration and validate bytes before they become bools or enums.

**Quiz:** In C++26, what does reading an uninitialized `int` local give?
A. Undefined behavior, as before
B. Erroneous behavior: some value, a recommended diagnostic, and no license for the optimizer to assume the read cannot happen
C. Always 0
D. A compile error

*Answer:* B. Erroneous behavior: some value, a recommended diagnostic, and no license for the optimizer to assume the read cannot happen. P2795R5 introduced erroneous behavior for this case. The value is implementation-chosen (GCC zero-initializes by default for C++26, per its manual) but code that depends on it is still incorrect. [[indeterminate]] restores the old undefined behavior for a variable.

**Quiz:** Why did g++ print `!urgent=3`?
A. A GCC bug with memcpy
B. The bool was promoted to a 32-bit int with sign extension
C. printf misread the argument type
D. GCC implements !b as b XOR 1, valid only for 0 and 1; the byte 2 made it 3

*Answer:* D. GCC implements !b as b XOR 1, valid only for 0 and 1; the byte 2 made it 3. For a valid bool, XOR with 1 is the same as logical not, so compilers use it. The invalid byte 2 breaks that assumption, and 2 XOR 1 = 3. Loading a bool with a value other than 0 or 1 is UB, so GCC is not obliged to normalize it.

## Lesson 14: Loops the compiler may assume will end

A brute-force search for a counterexample to Fermat's last theorem for cubes: find positive a, b, c up to 1000 with $a^3 = b^3 + c^3$. None exists, so the loop runs forever. The largest values involved are $1000^3 = 10^9$ and $2 \times 10^9$, both below INT_MAX ($2147483647$), so there is no overflow. This is cppreference's example; we ran it.

```
#include <cstdio>

// Search for a counterexample to Fermat's last theorem for n = 3.
bool fermat() {
    const int max_value = 1000;
    for (int a = 1, b = 1, c = 1; true; ) {
        if (a * a * a == b * b * b + c * c * c)
            return true;
        a++;
        if (a > max_value) { a = 1; b++; }
        if (b > max_value) { b = 1; c++; }
        if (c > max_value) { c = 1; }
    }
    return false;
}

int main() {
    std::puts(fermat() ? "disproved!" : "not disproved");
}
```
*fermat.cpp*

**Predict:** What do the -O0 and -O2 builds print?

*Answer:* **-O0 runs forever** (killed by `timeout` after 10 s, exit 124) **and -O2 prints "disproved!" at once**, with both clang++ and g++-16. The optimizer concluded the loop must end, and the only way out is `return true`.

```
clang++ -O0: exit=124        g++-16 -O0: exit=124
clang++ -O2: disproved!       g++-16 -O2: disproved!
```
*Real results with timeout 10*

The rule is C++'s *forward progress* guarantee. "The implementation may assume that any thread will eventually do one of the following": terminate, call a library I/O function, access a volatile object, perform an atomic or synchronization operation (the draft now excludes atomic modify-write operations), or (both new in C++26) call `std::this_thread::yield` or continue executing a trivial infinite loop ([intro.progress/1](https://eel.is/c++draft/intro.progress#1)). The note says it is "intended to allow compiler transformations such as removal, merging, and reordering of empty loops, even when termination cannot be proven". The search loop does none of those things, so it may be assumed to terminate; since `return true` is its only exit, the compiler returns true.

**Animation: How the optimizer turns an endless search into "true"**
1. The search loop has a body full of arithmetic and an always-true condition.
2. Step 1: nothing in the loop is an observable step: no output, no volatile access, no atomic or synchronization operation.
3. Step 2: C++ lets the implementation assume such a thread eventually terminates or does one of those things.
4. Step 3: the loop can only end through return true, so under that assumption the result is always true and the loop is dead code.

**C has a narrower rule.** A C loop with no observable behavior may be assumed to terminate, but "the only exceptions are the loops where expression is a constant expression; while(true) is always an endless loop" ([cppreference while](https://en.cppreference.com/w/c/language/while#Notes)). Compiled as C, the same search with `true` as its condition loops forever under both compilers. Change the condition to `a > 0`, which is always true but not a constant expression, and clang applies the assumption:

```
$ clang -std=c17 -O2 fermat.c -o fc && timeout 10 ./fc; echo "exit=$?"
exit=124
$ gcc-16 -std=c17 -O2 fermat.c -o fc && timeout 10 ./fc; echo "exit=$?"
exit=124

# fermat2.c: same loop with "a > 0" as the condition
$ clang -std=c17 -O2 fermat2.c -o fc && timeout 10 ./fc; echo "exit=$?"
disproved!
exit=0
$ gcc-16 -std=c17 -O2 fermat2.c -o fc && timeout 10 ./fc; echo "exit=$?"
exit=124
```
*fermat.c is the C translation; real results*

C++26 adopted [P2809R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2809r3.html), "Trivial infinite loops are not Undefined Behavior". A *trivial infinite loop* is an iteration statement with an empty body, such as `while (true);` or `for (;;) {}`, whose condition is a constant expression that evaluates to true ([stmt.iter.general](https://eel.is/c++draft/stmt.iter.general)). Those may no longer be removed. The search loop above has a body, so it is still covered by the old assumption in C++26.

Where it bites in real code: a spin-wait on a plain variable (lesson 16), a polling loop on a hardware register read without `volatile`, or a "retry until it works" loop whose only effect is computing a value.

> **warn:** Misconception: "an infinite loop is always a hang, never a wrong answer." In C++ a side-effect-free loop that never ends is UB, and C lets the compiler assume such a loop ends when its condition is not a constant expression; the observed result can be a wrong value or skipped code.

> **key:** If a loop is meant to wait or run forever, it must do something observable each time around: an atomic load, a volatile access for hardware registers, I/O, or a call to yield or a blocking function. Otherwise C++ compilers may assume it ends.

**Quiz:** Which of these may a C++23 or C++26 compiler assume terminates (and therefore remove if its results are unused)?
A. while (!flag.load()) {}   with std::atomic<bool> flag
B. while (true) { std::puts("tick"); }
C. for (unsigned x = seed; x != 1; x = step(x)) {}   where step is pure arithmetic
D. while (*status_reg == 0) {}   with volatile int *status_reg

*Answer:* C. for (unsigned x = seed; x != 1; x = step(x)) {}   where step is pure arithmetic. The loop over x performs no I/O, volatile access or atomic operation, so it may be assumed to terminate. The others contain an atomic operation, a library I/O call, or a volatile access each iteration, which count as forward progress.

**Quiz:** Compiled as C, a side-effect-free `while (1) { work(); }` with `work` doing pure arithmetic:
A. May be assumed to terminate, like in C++
B. Must be kept as an endless loop, because the controlling expression is a constant expression
C. Is a compile error
D. Is implementation-defined

*Answer:* B. Must be kept as an endless loop, because the controlling expression is a constant expression. C exempts loops whose controlling expression is a constant expression. That is why fermat.c with true kept looping under both compilers, while the a > 0 version was folded by clang.

## Lesson 15: Functions that promise a value: missing returns, unreachable, assert

A scoped enum has two values, and a `switch` handles both, so the function "obviously" always returns. But a `Level` read from a file or a command line can hold any value of its underlying type, `int`. `static_cast<Level>(2)` is a valid `Level` that no case handles, and then control *flows off the end* of a function that promised a value.

This lesson covers four ways code tells the compiler "this path never runs": a missing `return`, `std::unreachable()`, `[[assume]]`, and an `assert` that disappears in release builds.

```
#include <cstdio>
#include <cstdlib>
enum class Level { Low, High };
const char *label(Level l) {
    switch (l) {
        case Level::Low:  return "low";
        case Level::High: return "high";
    }
}   // no return for out-of-range values
int main(int argc, char **argv) {
    Level l = static_cast<Level>(std::atoi(argv[1]));
    std::printf("%s\n", label(l));
}
```
*noreturn.cpp: the level comes from argv, as it would from a config file*

**Predict:** Run as `./label 2`. What do clang and g++ print at -O0 and at -O2?

*Answer:* Four builds, three behaviors:

- **clang -O0**: two garbage bytes (0xE0 0x0F) and a newline, exit 0.
- **g++ -O0**: killed by SIGTRAP, exit 133.
- **clang -O2** and **g++ -O2**: `high`, exit 0.

None of them is an error message you would recognize. At -O2 both compilers treated the end of `label` as unreachable, so the switch needs no test for the last case: anything that is not `Low` is `High`.

**Animation: label(static_cast<Level>(2)) in four builds**
1. l holds 2. It is a valid value of the enum (its underlying type is int) but matches no enumerator.
2. Neither case matches, so control reaches the closing brace. In C++ that alone is undefined, even if the caller ignored the result.
3. clang -O0 returns whatever was in the return register: printf printed two garbage bytes.
4. g++ -O0 plants a trap at the end of the function (GCC enables -funreachable-traps at -O0 and -Og).
5. At -O2 both compilers assume the end is unreachable, so "not Low" means High, and 2 prints high.

The rule: "Flowing off the end of a value-returning function, except the main function and specific coroutines (since C++20), without a return statement is undefined behavior" ([cppreference return](https://en.cppreference.com/w/cpp/language/return)). C is milder: only *using* the missing value is undefined. GCC's manual states the difference under `-Wreturn-type` ([Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)), and GCC 8 made it an optimization: "Flowing off the end of a non-void function is considered unreachable and may be subject to optimization on that basis" ([GCC 8 changes](https://gcc.gnu.org/gcc-8/changes.html)). The -O0 trap comes from `-funreachable-traps`, which "turns calls to __builtin_unreachable into traps" including "any such calls implicitly generated by the compiler" and since GCC 13 is on by default at -O0 and -Og ([Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)).

```
$ g++-16 -std=c++20 -c noreturn.cpp
noreturn.cpp:9:1: warning: control reaches end of non-void function [-Wreturn-type]
$ clang++ -std=c++20 -Wall -Wextra -c noreturn.cpp
noreturn.cpp:10:14: warning: unused parameter 'argc' [-Wunused-parameter]
                    (nothing about the switch: clang treats a switch that covers
                     every enumerator as complete)
$ clang++ -std=c++20 -g -fsanitize=return noreturn.cpp -o nr && ./nr 2
noreturn.cpp:4:13: runtime error: execution reached the end of a value-returning
function without returning a value                                  (exit 134)

# noreturn2.cpp: int parse_sign(int x) { if (x > 0) return 1; if (x < 0) return -1; }
$ ./parse_sign 0      clang -O0: sign=1   g++ -O0: SIGTRAP   clang -O2, g++ -O2: sign=-1
clang: warning: non-void function does not return a value in all control paths
```
*Real output. g++ warns by default; clang stays silent for the enum switch and warns for parse_sign. UBSan has a dedicated check (C++ only).*

**`std::unreachable()`** (C++23, `<utility>`; C23 has `unreachable()` in `<stddef.h>`; GCC and Clang have `__builtin_unreachable()`) "invokes undefined behavior at a given point. An implementation may use this to optimize impossible code branches away (typically, in optimized builds) or to trap them to prevent further execution (typically, in debug builds)" ([cppreference](https://en.cppreference.com/w/cpp/utility/unreachable)). Assistants add it after a switch to silence `-Wreturn-type`. That does not handle the bad value; it turns a missing `default` into a promise that the value can never arrive.

```
#include <cstdio>
#include <cstdlib>
#include <utility>
enum class Op { Add, Sub };
__attribute__((noinline)) int apply(Op op, int a, int b) {
    switch (op) {
        case Op::Add: return a + b;
        case Op::Sub: return a - b;
    }
    std::unreachable();        // "all enum values are handled"
}
int main(int argc, char **argv) {
    Op op = static_cast<Op>(std::atoi(argv[1]));   // value from a config file
    std::printf("apply = %d\n", apply(op, 10, 3));
}

/* ./apply 7      (an op code the config file should never contain)
   clang++ -std=c++23 -O0, g++-16 -O0:  exit 133 (SIGTRAP)
   clang++ -std=c++23 -O2, g++-16 -O2:  apply = 7      (ran the Sub case: 10 - 3)
   clang++ -std=c++23 -fsanitize=undefined:
     .../c++/v1/__utility/unreachable.h:23:3: runtime error: execution reached an
     unreachable program point                                       (exit 134)
   -Wall -Wextra, both compilers: nothing about the switch */
```
*unreach.cpp: debug builds trap, release builds silently compute something*

**`[[assume(expr)]]`** (C++23) tells the optimizer that `expr` is true. The expression "is not evaluated", and if it would be false, "evaluation of the assumption has runtime-undefined behavior" ([cppreference assume](https://en.cppreference.com/w/cpp/language/attributes/assume)). Two consequences show up in generated code. First, an assumption can delete the very check that would catch its violation:

```
#include <cstdio>
#include <cstdlib>

__attribute__((noinline)) int per_item(int total, int n) {
    [[assume(n > 0)]];              // "callers always pass a positive count"
    if (n <= 0) return 0;           // defensive check
    return total / n;
}

int main(int argc, char **argv) {
    std::printf("per_item = %d\n", per_item(100, std::atoi(argv[1])));
}

/* ./per_item -4
   clang++ -std=c++23 -O0, g++-16 -O0:  per_item = 0
   clang++ -std=c++23 -O2, g++-16 -O2:  per_item = -25    (the check was deleted)
   clang++ -std=c++23 -fsanitize=undefined (Apple clang 21):
     assume2.cpp:5:16: runtime error: assumption is violated during execution

   assume.cpp: [[assume(count_check(n))]];  with count_check incrementing a counter
     both compilers print: per_item = 25, checks = 0       (count_check never ran)
     clang warns: assumption is ignored because it contains (potential)
                  side-effects [-Wassume] */
```
*assume2.cpp, plus the side-effect experiment assume.cpp*

Second, an assumption with a function call in it never calls the function. cppreference suggests pairing `assert(x > 0);` with `[[assume(x > 0)]];`, so debug builds check what release builds assume.

**`assert` with side effects.** "If NDEBUG is defined as a macro name at the point in the source code where <assert.h> is included, then assert does nothing" ([cppreference assert](https://en.cppreference.com/w/c/error/assert)), and release build configurations commonly define `NDEBUG`. Any work inside the parentheses disappears with it.

```
#include <assert.h>
#include <stdio.h>
#include <string.h>
static char buf[64];
static int load_config(const char *path) { strcpy(buf, path); return 1; }
int main(void) {
    assert(load_config("app.conf"));      /* the call lives inside assert */
    printf("config: '%s'\n", buf);
}

/* clang -O2:              config: 'app.conf'
   clang -O2 -DNDEBUG:     config: ''        (load_config never ran)
   gcc-16 -O2 -DNDEBUG:    config: ''
   Only hint from either compiler under -DNDEBUG: load_config is unused [-Wunused-function]
   clang-tidy bugprone-assert-side-effect (CheckFunctionCalls: true):
     assertse.c:7:5: warning: side effect in assert() condition discarded in release builds */
```
*assertse.c: the configuration is loaded only in debug builds*

> **warn:** Misconception: "`std::unreachable()` after the switch is the clean way to fix -Wreturn-type." It only moves the UB. When the value comes from outside the program (files, network, argv, a database), validate it where it enters, or end the function with something that is defined for every input: `throw`, `std::abort()`, or a real default.

> **key:** Every non-void function must return on every path, including enum values no case names. Treat `std::unreachable`, `__builtin_unreachable` and `[[assume]]` as claims about all inputs, allowed only where the claim is enforced nearby. Keep side effects out of `assert` and `[[assume]]`: neither one is guaranteed to evaluate its argument.

**Quiz:** `enum class Op { Add, Sub };` arrives as an integer from a config file. Which line is the safest to put after a switch that handles both values?
A. `std::unreachable();`
B. `[[assume(false)]];`
C. `__builtin_unreachable();`
D. `throw std::invalid_argument("unknown op");` (or validate the integer before the cast)

*Answer:* D. `throw std::invalid_argument("unknown op");` (or validate the integer before the cast). A value from a file can be anything, so the end of the switch is reachable. The first three all make reaching it undefined: debug builds may trap, and -O2 builds silently ran the Sub case. A throw (or validation at the boundary) is defined for every input.

**Quiz:** `[[assume((log_call(), n > 0))]];` What does `log_call()` do at run time?
A. Nothing: the expression of an assumption is never evaluated
B. It runs once, before the assumption is checked
C. It runs only in debug builds
D. It runs, and its result is cached for the optimizer

*Answer:* A. Nothing: the expression of an assumption is never evaluated. The assumption's expression is not evaluated, in any build. Clang even warns that an assumption with potential side effects is ignored. In the test, a counter incremented inside the assumed call stayed at 0 on both compilers.

**Quiz:** A pull request contains `assert(sock = open_socket(cfg));` followed by code that uses `sock`. What does a release build do?
A. Opens the socket but skips the check
B. Never calls open_socket, so sock stays unset
C. Fails to compile because assert needs a comparison
D. Calls open_socket and aborts if it returns 0

*Answer:* B. Never calls open_socket, so sock stays unset. With NDEBUG defined, assert expands to nothing, so the assignment and the call vanish together. The code then uses an uninitialized or stale sock. Do the work in a statement of its own and assert on the result: `sock = open_socket(cfg); assert(sock);`, plus a real error path.

## Lesson 16: Data races are undefined behavior

One thread polls a flag; another sets it. Generated code often uses a plain `bool`, because on a single test run it works at -O0.

```
#include <chrono>
#include <cstdio>
#include <thread>

bool stop = false;          // set by main, polled by the worker

void worker(long *iterations) {
    long n = 0;
    while (!stop)
        n++;
    *iterations = n;
}

int main() {
    long n = 0;
    std::thread t(worker, &n);
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    stop = true;
    t.join();
    std::printf("worker stopped, n %s 0\n", n > 0 ? ">" : "==");
}
```
*race.cpp*

**Predict:** At -O2, does the worker stop? Try both compilers.

*Answer:* **No build behaves correctly at -O2.** g++-16 hangs forever (killed by `timeout`): it loaded `stop` once, outside the loop. Clang reports `n == 0`: it deleted the loop and compiled `worker` to "store 0 into *iterations, return", as if the loop had never run. At -O0 both happen to work.

```
clang++ -O0: worker stopped, n > 0
g++-16  -O0: worker stopped, n > 0
clang++ -O2: worker stopped, n == 0
g++-16  -O2: exit=124            (hung, killed by timeout 5)

$ clang++ -std=c++20 -O2 -S race.cpp     # worker(long*)
__Z6workerPl:
        str     xzr, [x0]
        ret
```
*Real results; xzr is the arm64 zero register*

The rule: two actions *conflict* if they touch the same memory location and at least one writes. A program has a *data race* if two conflicting actions in different threads are not both atomic and neither happens before the other, and "any such data race results in undefined behavior" ([intro.races](https://eel.is/c++draft/intro.races)). C has the same rule ([C memory model](https://en.cppreference.com/w/c/language/memory_model)).

So the compiler may optimize `worker` as if no other thread touches `stop`. GCC hoisted the load: `stop` is false on entry, so the loop never exits. Clang went further and combined it with lesson 14's forward-progress rule: a loop that never changes `stop` and has no observable steps can only end if it never starts, so it removed the loop.

**Animation: What each thread sees with a plain bool**
1. The worker starts and reads stop once. With no atomics, the compiler may keep that value in a register for the whole loop.
2. main sleeps 100 ms and stores true. The store reaches memory.
3. The worker never reads memory again, so it never sees the store. This is the gcc-16 -O2 hang.
4. With std::atomic<bool>, every iteration performs an atomic load, which should eventually see main's store, and is also a forward-progress step.

ThreadSanitizer (TSan) finds races at run time by tracking happens-before between memory accesses. Clang's documentation lists Darwin arm64 among supported platforms and gives a typical slowdown of 5x to 15x and memory overhead of 5x to 10x ([ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html)). It must see the racing accesses, so build at -O0 or -O1 with `-g`; at -O1, clang had already deleted the loop and TSan saw nothing to report.

```
$ clang++ -std=c++20 -O0 -g -fsanitize=thread race.cpp -o rt && ./rt
==================
WARNING: ThreadSanitizer: data race (pid=54703)
  Write of size 1 at 0x000102c64000 by main thread:
    #0 main race.cpp:18 (rt:arm64+0x100000874)

  Previous read of size 1 at 0x000102c64000 by thread T1:
    #0 worker(long*) race.cpp:9 (rt:arm64+0x100000790)
    ...
  Location is global 'stop' at 0x000102c64000 (rt+0x10000c000)
```
*Library frames trimmed*

The fix is one type: `std::atomic<bool> stop{false};` (in C, `atomic_bool` from `<stdatomic.h>`). With it both compilers stop the worker at -O2 (`worker stopped, n > 0`) and TSan reports nothing. Which memory order to use, and when `relaxed` is enough, is the subject of Memory ordering (acquire/release, seq_cst) and the C++/Rust model.

Other races generated code writes: a shared counter incremented with `++` from several threads (lost updates), lazy initialization written as `if (!p) p = make();`, and a "done" flag set after filling a result that another thread then reads without synchronization.

> **warn:** Misconception: "make it volatile." cppreference says volatile accesses are visible side effects within one thread, which makes volatile objects "suitable for communication with a signal handler, but not with another thread of execution" ([cv](https://en.cppreference.com/w/cpp/language/cv)). A volatile bool shared between threads is still a data race.

> **key:** Any variable written by one thread and accessed by another needs an atomic type or a lock. Without one, the program has UB, and compilers really do hoist the load (hang) or delete the loop (wrong result).

**Quiz:** Why did clang compile worker() to just `*iterations = 0`?
A. Without a race, stop cannot change inside the loop; a loop with no observable steps that never exits may be assumed not to happen, so it only "runs" when stop is already true
B. Clang noticed the sleep in main and precomputed the result
C. arm64 does not support spinning on memory
D. The thread never started

*Answer:* A. Without a race, stop cannot change inside the loop; a loop with no observable steps that never exits may be assumed not to happen, so it only "runs" when stop is already true. Two rules combine. The data-race rule lets clang assume no other thread changes stop during the loop, so the loop is either skipped or infinite. The forward-progress rule says an infinite loop with no observable steps may be assumed not to happen. What remains is n = 0.

**Quiz:** A reviewer suggests `volatile bool stop` instead of `std::atomic<bool>`. Correct response?
A. Equivalent: volatile forces every read from memory
B. Better: volatile is faster than atomic and equally correct
C. Still a data race and UB; volatile is for signal handlers and hardware registers, not inter-thread communication
D. Only wrong on ARM

*Answer:* C. Still a data race and UB; volatile is for signal handlers and hardware registers, not inter-thread communication. volatile stops the compiler caching the value, so it often appears to work, but it creates no happens-before relationship and the accesses are not atomic. The standard still calls it a data race. std::atomic<bool> is the correct tool and usually costs no more for a flag.

## Lesson 17: Threads beyond data races: joins, condition variables, unsafe libc

Lesson 16 showed that a data race is undefined behavior. Threaded code has other failure modes that need no race at all. Start with the smallest: a request handler starts a background thread to flush metrics, and an error path throws before the `join()`. The caller catches every exception, so the worst case looks like a logged error.

```
#include <cstdio>
#include <stdexcept>
#include <thread>

void flush_metrics() {}

void handle_request(bool fail) {
    std::thread t(flush_metrics);
    if (fail) throw std::runtime_error("bad request");   // t is still joinable here
    t.join();
}

int main() {
    try {
        handle_request(true);
    } catch (const std::exception &e) {
        std::printf("caught: %s\n", e.what());
    }
}
```
*thr.cpp*

**Predict:** Does `caught: bad request` get printed?

*Answer:* **No.** clang printed `libc++abi: terminating` and g++ printed `terminate called without an active exception`, both with exit 134 (SIGABRT). While the exception unwinds `handle_request`, it destroys `t`, which is still *joinable* (it represents a running or finished thread that nobody joined or detached), and "If *this has an associated thread (joinable() == true), std::terminate() is called" ([cppreference ~thread](https://en.cppreference.com/w/cpp/thread/thread/~thread)). The catch block in main never runs.

```
#include <cstdio>
#include <stdexcept>
#include <thread>
void flush_metrics() {}
void handle_request(bool fail) {
    std::jthread t(flush_metrics);           // joins in its destructor
    if (fail) throw std::runtime_error("bad request");
}
int main() {
    try { handle_request(true); } catch (const std::exception &e) { std::printf("caught: %s\n", e.what()); }
}

/* clang++ -std=c++20 and g++-16 -std=c++20:
   caught: bad request          (exit 0) */
```
*thr_fixed.cpp: std::jthread (C++20) joins in its destructor*

`std::jthread` "automatically rejoins on destruction" ([cppreference jthread](https://en.cppreference.com/w/cpp/thread/jthread)), so every exit path waits for the thread. The other way out, `t.detach()`, lets the thread outlive the function, and a detached thread that captured locals by reference (`[&]`) reads a dead stack frame, the lambda case from lesson 9. The C++ Core Guidelines say to prefer joining threads and not to detach ([CP.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-joining_thread), [CP.26](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-detached_thread)).

**Condition variables.** A *condition variable* lets a thread sleep until another thread says something changed. The catch is in the documentation: "wait causes the current thread to block until the condition variable is notified or a spurious wakeup occurs" ([cppreference wait](https://en.cppreference.com/w/cpp/thread/condition_variable/wait)). A *spurious wakeup* is a return from `wait` with no notification at all.

```
#include <condition_variable>
#include <mutex>
#include <queue>
#include <string>

std::mutex m;
std::condition_variable cv;
std::queue<std::string> jobs;

void producer(std::string job) {
    { std::lock_guard<std::mutex> lk(m); jobs.push(std::move(job)); }
    cv.notify_one();
}

std::string consumer() {
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk);                          // no predicate: spurious or missed wakeups
    std::string job = jobs.front();       // may run on an empty queue
    jobs.pop();
    return job;
}

std::string consumer_fixed() {
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [] { return !jobs.empty(); });   // re-checks the state after every wakeup
    std::string job = std::move(jobs.front());
    jobs.pop();
    return job;
}
```
*cvqueue.cpp: a job queue with the generated consumer and the fixed one. It compiles cleanly with -Wall -Wextra on both compilers.*

**Animation: Two ways a wait without a predicate fails**
1. Lost wakeup. The producer pushes a job and calls notify_one while the consumer is still busy elsewhere. Nobody is waiting, so the notification is not stored anywhere.
2. The consumer then calls cv.wait(lk) without looking at the queue. The job is already there, but it sleeps until some later notify, possibly forever.
3. Spurious wakeup. The queue is empty and nobody notified, yet wait returns. The generated consumer goes on to jobs.front() on an empty queue: undefined behavior.
4. With a predicate, wait checks !jobs.empty() under the lock before sleeping and after every wakeup. The early job is taken at once; a spurious wakeup just goes back to sleep.

The predicate overload is equivalent to `while (!pred()) wait(lock);`, which handles both failures: the state (the queue) is checked under the mutex, so a notification sent early is not needed, and a spurious return re-checks and sleeps again. The rule for review is that every `wait` names the condition it waits for, and the producer changes that state while holding the same mutex ([CP.42](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-wait)). clang-tidy has `bugprone-spuriously-wake-up-functions` for this, but it stayed silent on cvqueue.cpp with libc++ in these runs, so do not rely on it.

Hand-written *double-checked locking* (test a flag, lock, test again, initialize) is another pattern to replace on sight: "Do not write your own double-checked locking for initialization" ([CP.110](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#rconc-double)). A function-local static (lesson 12) or `std::call_once` does it correctly; Memory ordering explains why the hand-written version needs atomics.

```
#include <chrono>
#include <cstdio>
#include <future>
#include <thread>

void send(int id) { std::this_thread::sleep_for(std::chrono::milliseconds(100)); (void)id; }

int main() {
    auto t0 = std::chrono::steady_clock::now();
    for (int id = 0; id < 5; ++id)
        std::async(std::launch::async, send, id);    // "fire and forget"
    auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - t0).count();
    std::printf("5 sends took %lld ms\n", (long long)ms);
}

/* clang++ -std=c++20 -O2:  5 sends took 535 ms
   g++-16  -std=c++20 -O2:  5 sends took 537 ms
   clang: warning: ignoring return value of function declared with 'nodiscard'
     attribute;  g++: ignoring return value of 'std::async(...)', declared with
     attribute 'nodiscard' */
```
*async.cpp: five 100 ms sends, meant to run in parallel*

The sends ran one after another. `std::async` returns a `std::future`; when that future is a temporary, "the destructor of the std::future will block at the end of the full expression until the asynchronous operation completes, essentially making code such as the following synchronous" ([cppreference async](https://en.cppreference.com/w/cpp/thread/async)). Keep the futures (for example in a vector) and wait on them after the loop.

**Thread-unsafe C library functions.** Several C functions return pointers to static storage or keep hidden state. `localtime`: "The result is stored in static storage ... may be shared between gmtime, localtime, and ctime and may be overwritten on each invocation" ([cppreference localtime](https://en.cppreference.com/w/c/chrono/localtime)). SEI CERT's list for threaded code includes `rand`/`srand`, `getenv`, `strtok`, `strerror`, `asctime`, `ctime`, `localtime`, `gmtime` and `setlocale` ([CON33-C](https://wiki.sei.cmu.edu/confluence/display/c/CON33-C.+Avoid+race+conditions+when+using+library+functions)). The shared buffer bites even with one thread:

```
#include <stdio.h>
#include <time.h>

int main(void) {
    time_t start = 0;                    /* 1970-01-01 00:00:00 UTC */
    time_t end = 86400 * 365;            /* one year later */
    printf("start: %send:   %s", asctime(gmtime(&start)), asctime(gmtime(&end)));
}

/* clang -O2 and gcc-16 -O2:
   start: Fri Jan  1 00:00:00 1971
   end:   Fri Jan  1 00:00:00 1971
   clang-tidy concurrency-mt-unsafe: asctime.c:7:34: warning: function is not thread
   safe (and the same for the other three calls) */
```
*asctime.c: both arguments point at the same static buffer, so the last call wins*

Fixes: `strftime` with a caller-owned buffer, and the reentrant POSIX variants (`localtime_r`, `gmtime_r`, `strtok_r`, `strerror_r`), which take the buffer as an argument.

**`setenv` and `getenv`.** glibc documents `setenv` as "MT-Unsafe const:env" ([glibc manual](https://sourceware.org/glibc/manual/latest/html_node/Environment-Access.html)), and `getenv`'s pointer may be invalidated by a later `setenv` ([cppreference getenv](https://en.cppreference.com/w/c/program/getenv)). The library itself calls `getenv` inside functions such as `getaddrinfo`, so a `setenv` on one thread can crash a DNS lookup on another; Go hit exactly this ([golang/go#63567](https://github.com/golang/go/issues/63567)). Rust's 2024 edition made `std::env::set_var` an `unsafe` function for this reason ([edition guide](https://doc.rust-lang.org/edition-guide/rust-2024/newly-unsafe-functions.html)). Set the environment before starting threads, or pass configuration explicitly.

> **warn:** Misconception: "`shared_ptr` is thread-safe." Its reference count is. But "if multiple threads of execution access the same shared_ptr object without synchronization and any of those accesses uses a non-const member function of shared_ptr then a data race will occur" ([cppreference](https://en.cppreference.com/w/cpp/memory/shared_ptr)), and the object it points to has no protection at all.

> **key:** For threaded C and C++: every `std::thread` is joined on every path (use `std::jthread`; in C, `pthread_join` on every path); no `detach` with references to locals; every condition-variable wait has a predicate checked under the mutex; futures from `std::async` are kept; no `strtok`, `localtime`, `asctime`, `rand` or `setenv` once threads are running.

**Quiz:** `printf("%s %s", asctime(localtime(&a)), asctime(localtime(&b)));` prints the same time twice even in a single-threaded program. Why?
A. localtime converts both values to the local time zone first
B. printf evaluates its arguments lazily
C. Both asctime calls return a pointer to the same static buffer, so the call evaluated last overwrites the first result before printf reads either
D. asctime is deprecated in C23 and returns a fixed string

*Answer:* C. Both asctime calls return a pointer to the same static buffer, so the call evaluated last overwrites the first result before printf reads either. asctime (like localtime and gmtime) returns a pointer to static storage. Both arguments are evaluated before printf runs, in an unspecified order (lesson 6), and both pointers point at one buffer holding the last result. Use strftime with two buffers, or localtime_r.

**Quiz:** Why did Rust's 2024 edition make `std::env::set_var` unsafe?
A. On platforms such as Linux with glibc, setting the environment while other threads read it (including C library code calling getenv) is a data race that can crash the process
B. Environment variables can contain invalid UTF-8
C. set_var leaks memory on every call
D. Windows does not support changing the environment at run time

*Answer:* A. On platforms such as Linux with glibc, setting the environment while other threads read it (including C library code calling getenv) is a data race that can crash the process. glibc's setenv is MT-Unsafe, and C library functions such as getaddrinfo call getenv internally, so no Rust-side lock can make it safe. Rust's docs say the only sound option in multi-threaded programs on such systems is not to call it; Go's os.Setenv crash (issue 63567) is the same bug. Windows is the exception, where it is always sound.

## Lesson 18: Library preconditions: comparators, ctype, memcpy, printf

Undefined behavior is not only a core-language matter. Standard library functions have preconditions, and breaking one is UB too. For C++ the rule is explicit: when a type or function you supply to the library does not meet its requirements, "the behavior is undefined" ([res.on.functions/2.3](https://eel.is/c++draft/res.on.functions#2.3)). Compilers almost never warn, because the requirement is about runtime behavior. Assistants hit the simplest ones whenever they skip the empty case: `v.front()` on an empty vector, `v[i]` with `i >= v.size()` and `*opt` on an empty `std::optional` are all UB ([front](https://en.cppreference.com/w/cpp/container/vector/front), [optional](https://en.cppreference.com/w/cpp/utility/optional/operator%2A)); lesson 23's library hardening modes check them. The most common subtle case is a sort comparator.

```
#include <algorithm>
#include <cstdio>
#include <vector>

struct Order { int priority; int id; };

int main() {
    std::vector<Order> orders;
    for (int i = 0; i < 100; i++)
        orders.push_back({i % 3 == 0 ? 5 : 1, i});   // many equal priorities

    // "highest priority first, ties stay stable enough"
    std::sort(orders.begin(), orders.end(),
              [](const Order &a, const Order &b) { return a.priority >= b.priority; });

    std::printf("first=%d last=%d\n", orders.front().priority, orders.back().priority);
}
```
*badsort.cpp: sort orders by priority, highest first*

**Predict:** The comparator uses `>=` so that "ties stay together". What happens at -O2?

*Answer:* **Clang's build crashed (exit 138, SIGBUS) and g++'s build printed `first=0 last=1`**, a priority that does not exist in the data: it read outside the vector. The debug modes of both libraries name the cause, as the transcript shows.

```
clang++ -O2: exit=138
g++-16 -O2: first=0 last=1
exit=0

$ clang++ -std=c++20 -O2 -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_DEBUG badsort.cpp -o bs && ./bs
.../c++/v1/__algorithm/sort.h:603: libc++ Hardening assertion __first != __end failed: Would read out of bounds, does your comparator satisfy the strict-weak ordering requirement?

$ g++-16 -std=c++20 -D_GLIBCXX_DEBUG badsort.cpp -o bs && ./bs
/opt/homebrew/Cellar/gcc/16.2.0/include/c++/16/bits/stl_algo.h:4847:
...
Error: comparison doesn't meet irreflexive requirements, assert(!(a < a)).
```
*Real output; SDK path shortened*

`std::sort` requires that "comp shall induce a strict weak ordering on the values" ([alg.sorting.general/3](https://eel.is/c++draft/alg.sorting.general#3)). cppreference spells out the properties ([Compare](https://en.cppreference.com/w/cpp/named_req/Compare)):

1. Irreflexive: `comp(a, a)` is false.
2. Asymmetric: if `comp(a, b)` then not `comp(b, a)`.
3. Transitive: `comp(a, b)` and `comp(b, c)` imply `comp(a, c)`.
4. Equivalence, defined as neither `comp(a, b)` nor `comp(b, a)`, is transitive too.

`>=` and `<=` break rule 1 for every pair of equal elements. Fast sort implementations exploit the rules: an inner loop may scan "while the element compares before the pivot" with no bounds check, trusting that the pivot itself stops the scan, because `comp(pivot, pivot)` is false.

**Animation: Why a non-strict comparator scans past the end (simplified)**
1. Simplified model of an unguarded partition scan: the loop advances while comp(element, pivot) is true and has no bounds check. Pivot = 5; cells 4 and 5 are memory past the range.
2. With a strict comparator (>), comp(5, 5) is false, so the scan stops at the first equal element at the latest. The pivot acts as a sentinel.
3. With >=, comp(5, 5) is true, so equal elements never stop the scan. It walks over every 5 in the range.
4. Nothing stops it at the end of the range: it reads whatever lies beyond. That is the read libc++ debug mode caught and the garbage priority 0 g++ printed.

Fix: `return a.priority > b.priority;`. For several keys compare tuples, `std::tie(b.priority, a.id) < std::tie(a.priority, b.id)`, and if equal elements must keep their input order use `std::stable_sort`, not a looser comparator. Floating-point keys need care too: any comparison with NaN is false, which breaks rule 4 (lesson 20).

The C version of this bug is the subtraction comparator for `qsort`. cppreference's own `qsort` example labels `return arg1 - arg2;` an "erroneous shortcut" ([qsort](https://en.cppreference.com/w/c/algorithm/qsort)):

```
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

static int cmp_int(const void *a, const void *b) {
    return *(const int *)a - *(const int *)b;     /* the classic shortcut */
}

int main(void) {
    int v[] = {3, INT_MIN, 7, INT_MAX, -2};
    qsort(v, 5, sizeof v[0], cmp_int);
    for (int i = 0; i < 5; i++) printf("%d ", v[i]);
    printf("\n");
    return 0;
}

/* $ clang -O2 qsortcmp.c -o q && ./q
   3 7 2147483647 -2147483648 -2
   $ clang -O0 -fsanitize=undefined qsortcmp.c -o q && ./q
   qsortcmp.c:6:28: runtime error: signed integer overflow: 3 - -2147483648 cannot be represented in type 'int' */
```
*qsortcmp.c: the output is not sorted*

`3 - INT_MIN` overflows, the comparator reports the wrong sign, and the result is not sorted. Write `return (x > y) - (x < y);`, which yields -1, 0 or 1 without arithmetic on the values.

**ctype functions.** `isalpha(ch)` and friends take an `int`, and "the behavior is undefined if the value of ch is not representable as unsigned char and is not equal to EOF" ([isalpha](https://en.cppreference.com/w/c/string/byte/isalpha)). Where plain `char` is signed (lesson 2), every byte from 0x80 up is negative. In these runs both versions below counted 3 letters, so tests pass, and the code is still undefined wherever char is signed.

```
#include <ctype.h>
#include <stdio.h>

int count_letters(const char *s) {
    int n = 0;
    for (; *s; s++)
        if (isalpha(*s))          /* *s may be negative */
            n++;
    return n;
}

int count_letters_fixed(const char *s) {
    int n = 0;
    for (; *s; s++)
        if (isalpha((unsigned char)*s))
            n++;
    return n;
}

int main(void) {
    const char *word = "caf\xe9";              /* Latin-1 e-acute byte */
    printf("char value of last byte: %d\n", word[3]);
    printf("count_letters: %d, fixed: %d\n",
           count_letters(word), count_letters_fixed(word));
    return 0;
}

/* $ clang -Wall -Wextra -O2 ctype.c -o ct && ./ct
   char value of last byte: -23
   count_letters: 3, fixed: 3 */
```
*ctype.c: no warning from either compiler*

**memcpy with overlapping ranges** is UB ("If the objects overlap ... the behavior is undefined", [memcpy](https://en.cppreference.com/w/c/string/byte/memcpy)); use `memmove`. **printf with a mismatched format** is UB when an argument "is not the type expected by the corresponding conversion specification" ([printf](https://en.cppreference.com/w/c/io/fprintf)); `%d` with a `size_t` is the common one. Here the shift gave the right answer and only ASan noticed, while `-Wformat` (in `-Wall`) caught the format:

```
#include <stdio.h>
#include <string.h>

/* drop the first element by shifting the rest left */
void drop_first(int *a, size_t n) {
    memcpy(a, a + 1, (n - 1) * sizeof a[0]);
}

int main(void) {
    int a[6] = {10, 20, 30, 40, 50, 60};
    drop_first(a, 6);
    printf("%d %d %d %d %d\n", a[0], a[1], a[2], a[3], a[4]);
    printf("count=%d\n", sizeof a / sizeof a[0]);
    return 0;
}

/* $ clang -Wall -O2 overlap.c -o ov && ./ov
   overlap.c:13:26: warning: format specifies type 'int' but the argument has type 'unsigned long' [-Wformat]
   20 30 40 50 60
   count=6
   $ clang -O0 -g -fsanitize=address overlap.c -o ov && ./ov
   ==59357==ERROR: AddressSanitizer: memcpy-param-overlap: memory ranges [0x00016fc9e160,0x00016fc9e174)
     and [0x00016fc9e164, 0x00016fc9e178) overlap
       #2 0x000100160834 in drop_first overlap.c:6 */
```
*overlap.c (long line wrapped)*

> **warn:** Misconception: "the library will check its inputs." In release builds the C and C++ standard libraries trust you. Checks exist only if you opt in: libc++ hardening modes, libstdc++ debug mode, ASan's interceptors for functions like memcpy.

> **key:** Every library call has a contract. In generated code check four in particular: comparators must be strict weak orderings (use `<` or `>`, never `<=`/`>=` or subtraction), ctype arguments go through `unsigned char`, overlapping copies use `memmove`, printf formats match the promoted argument types. Lesson 19 continues with number parsing, EOF, realloc and sizeof.

**Quiz:** Which comparator is valid for `std::sort` on doubles that may include NaN?
A. [](double a, double b) { return a < b; }
B. [](double a, double b) { return a <= b; }
C. [](double a, double b) { return std::isnan(a) ? false : std::isnan(b) ? true : a < b; }
D. [](double a, double b) { return a - b; }

*Answer:* C. [](double a, double b) { return std::isnan(a) ? false : std::isnan(b) ? true : a < b; }. Plain a < b is irreflexive, but with NaN, "neither less" no longer behaves as an equivalence (1 ~ NaN and NaN ~ 2, yet 1 < 2), which breaks rule 4. Option C orders every NaN after all numbers and treats NaNs as equivalent. <= is not irreflexive, and a - b converts to bool, true for any unequal pair.

**Quiz:** `if (isupper(name[0]))` with `char name[]` holding UTF-8 text. What should a reviewer ask for?
A. Nothing; isupper handles any char
B. Use toupper first
C. Compile with -funsigned-char and leave the code
D. isupper((unsigned char)name[0]), since bytes >= 0x80 are negative where char is signed, which is UB for ctype functions

*Answer:* D. isupper((unsigned char)name[0]), since bytes >= 0x80 are negative where char is signed, which is UB for ctype functions. ctype functions accept only EOF or values representable as unsigned char. A UTF-8 lead byte like 0xC3 is -61 in a signed char. Casting to unsigned char fixes the UB (it still will not classify multi-byte characters, which needs a Unicode library). -funsigned-char only changes this build's choice and leaves the code wrong wherever it is compiled without the flag.

## Lesson 19: C library contracts, part 2: parsing, EOF, realloc and sizeof

Lesson 18 covered comparators, ctype, `memcpy` and `printf`. This lesson covers the C library calls that generated code uses most for input handling: turning text into numbers, reading until end of file, growing buffers, and a few one-character mistakes that compilers catch only if you read their warnings.

First, a port number from a config file. The generated version is one line, `return atoi(s);`. The reviewed version uses `strtol` and checks everything `strtol` reports.

```
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
int parse_port_atoi(const char *s) { return atoi(s); }
/* returns -1 on any error */
int parse_port(const char *s) {
    char *end;
    errno = 0;
    long v = strtol(s, &end, 10);
    if (end == s || *end != '\0') return -1;   /* no digits, or trailing junk */
    if (errno == ERANGE || v < 1 || v > 65535) return -1;
    return (int)v;
}
int main(void) {
    const char *in[] = {"8080", "", "80abc", "70000", "99999999999999999999", "-1"};
    for (int i = 0; i < 6; i++)
        printf("%-22s atoi=%-11d parse_port=%d\n", in[i], parse_port_atoi(in[i]), parse_port(in[i]));
}
```
*parseport.c*

**Predict:** For the inputs `"8080"`, `""`, `"80abc"`, `"70000"`, `"99999999999999999999"` and `"-1"`, which ones does `atoi` handle correctly?

*Answer:* Only `"8080"`. `atoi` returned 0 for the empty string (indistinguishable from a real 0), 80 for `"80abc"` (it stops at the first non-digit and says nothing), 70000 and -1 (valid ints, invalid ports), and -1 for the 20-digit number. That last one is not a documented error value: "If the value of the result cannot be represented, i.e. the converted value falls out of range of the corresponding return type, the behavior is undefined" ([cppreference atoi](https://en.cppreference.com/w/c/string/byte/atoi)). This libc happened to return -1. `parse_port` rejected all five bad inputs.

**Animation: Six inputs: what atoi and parse_port returned**
1. atoi gives a plausible number for every input. Only the first is right; the empty string becomes port 0 and "80abc" becomes port 80, with no error anywhere.
2. The 20-digit input overflows long. For atoi that is undefined behavior; this libc returned -1. strtol instead returns LONG_MAX and sets errno to ERANGE.
3. parse_port checks four things: end == s (no digits), *end != 0 (trailing junk), errno == ERANGE (overflow) and the port range. Every bad input becomes -1.

```
$ clang -O2 -Wall -Wextra parseport.c -o pp && ./pp      # gcc-16: same table
8080                   atoi=8080        parse_port=8080
                       atoi=0           parse_port=-1
80abc                  atoi=80          parse_port=-1
70000                  atoi=70000       parse_port=-1
99999999999999999999   atoi=-1          parse_port=-1
-1                     atoi=-1          parse_port=-1
$ clang-tidy -checks='-*,cert-err34-c' parseport.c
parseport.c:5:45: warning: 'atoi' used to convert a string to an integer value, but
function will not report conversion errors; consider using 'strtol' instead [cert-err34-c]
```
*Real output; neither compiler warned about atoi*

The `strtol` contract: on overflow it returns `LONG_MAX` or `LONG_MIN` and sets `errno` to `ERANGE`; "If no conversion can be performed, 0 is returned" ([cppreference strtol](https://en.cppreference.com/w/c/string/byte/strtol)). It never clears `errno`, so set `errno = 0` first, and pass an end pointer, because only the end pointer distinguishes "0" from "no digits" and "80" from "80abc". A check of `errno` alone misses both.

In C++, `std::stoi` throws on no digits and on overflow but still accepts `"80abc"` as 80 unless you check its `pos` output ([cppreference stoi](https://en.cppreference.com/w/cpp/string/basic_string/stol)). C++17 `std::from_chars` is "locale-independent, non-allocating, and non-throwing" and reports where it stopped ([cppreference from_chars](https://en.cppreference.com/w/cpp/utility/from_chars)).

```
#include <charconv>
#include <cstdio>
#include <string>
#include <string_view>

int parse_port(std::string_view s) {             // -1 on any error
    int v = 0;
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), v);
    if (ec != std::errc{} || ptr != s.data() + s.size() || v < 1 || v > 65535) return -1;
    return v;
}

int main() {
    for (const char *s : {"8080", "80abc", "99999999999999999999"}) {
        std::size_t pos = 0;
        int stoi_val = -2;
        try { stoi_val = std::stoi(s, &pos); } catch (const std::exception &e) { std::printf("%-22s stoi threw %s\n", s, e.what()); }
        if (stoi_val != -2) std::printf("%-22s stoi=%d (pos %zu)\n", s, stoi_val, pos);
        std::printf("%-22s from_chars parse_port=%d\n", s, parse_port(s));
    }
}

/* clang++ -std=c++20 (g++-16 identical except the message "stoi"):
8080                   stoi=8080 (pos 4)
8080                   from_chars parse_port=8080
80abc                  stoi=80 (pos 2)
80abc                  from_chars parse_port=-1
99999999999999999999   stoi threw stoi: out of range
99999999999999999999   from_chars parse_port=-1 */
```
*fromchars.cpp: stoi needs the pos check; from_chars reports ptr and ec*

**Locale.** `strtod` and `atof` use the decimal point "as determined by the current C locale" ([cppreference strtof](https://en.cppreference.com/w/c/string/byte/strtof)). Programs start in the "C" locale, so parsing works until someone adds `setlocale(LC_ALL, "")` or a specific locale to get translated messages. On macOS, `atof("3.14")` printed `before: 3.14` and then, after `setlocale(LC_ALL, "de_DE.UTF-8")`, `after:  3`: the German locale's decimal separator is a comma, so parsing stopped at the dot. Config and protocol parsers should use `from_chars` or a locale-independent parser.

**Reading characters.** `getchar` and `fgetc` return "the obtained character as an unsigned char converted to an int" or `EOF` on failure ([cppreference fgetc](https://en.cppreference.com/w/c/io/fgetc)). The `int` return type is what makes room for one extra value, EOF (a negative value, -1 in practice), beside the 256 byte values.

```
#include <stdio.h>
int main(void) {             /* count bytes on stdin */
    char c; long n = 0;
    while ((c = getchar()) != EOF)
        n++;
    printf("%ld bytes\n", n);
}

/* $ printf 'ab\377cd' | ./count        (5 bytes; the third is 0xFF)
   clang -O2:   2 bytes            gcc-16 -O2:   2 bytes
   -Wall -Wextra: no warning from either compiler
   clang -funsigned-char (char is unsigned on ARM64 Linux, lesson 2):
   warning: result of comparison of constant -1 with expression of type 'char' is
   always true [-Wtautological-constant-out-of-range-compare]           */
```
*getc.c: char c instead of int c*

Where `char` is signed (macOS, x86-64 Linux), the byte 0xFF stored into `c` becomes -1 and compares equal to `EOF`, so the count stops at 2. Where `char` is unsigned, `c` can never equal -1 and the loop never ends; only then does clang warn. Declare `int c`.

**`while (!feof(f))`** is the other classic. End of file is only reported *after* a read has failed, so the loop body runs once more than there are lines. With input `alpha` and `beta` on two lines, the generated loop printed `line 1: alpha`, `line 2: beta`, `line 3: beta`: the third `fgets` failed, left the buffer unchanged, and the code printed it again ([cppreference feof](https://en.cppreference.com/w/c/io/feof)). Loop on the read itself: `while (fgets(line, sizeof line, f) != NULL)`.

```
#include <stdio.h>
#include <stdlib.h>

struct vec { int *data; size_t len, cap; };

/* generated: v->data = realloc(v->data, ...) loses the block if realloc fails */
int push(struct vec *v, int x) {
    if (v->len == v->cap) {
        size_t ncap = v->cap ? v->cap * 2 : 8;
        int *p = realloc(v->data, ncap * sizeof *p);   /* keep the old pointer */
        if (p == NULL) return -1;                       /* v->data is still valid */
        v->data = p;
        v->cap = ncap;
    }
    v->data[v->len++] = x;
    return 0;
}

int main(void) {
    struct vec v = {0};
    for (int i = 0; i < 20; i++)
        if (push(&v, i * i) != 0) return 1;
    printf("len=%zu cap=%zu last=%d\n", v.len, v.cap, v.data[v.len - 1]);
    free(v.data);
}

/* clang -O2 -Wall -Wextra grow.c -o gr && ./gr
   len=20 cap=32 last=361 */
```
*grow.c: the realloc pattern that survives failure*

**`realloc`.** "If there is not enough memory, the old memory block is not freed and null pointer is returned" ([cppreference realloc](https://en.cppreference.com/w/c/memory/realloc)), so the generated one-liner `v->data = realloc(v->data, n)` overwrites the only pointer to a block that is still allocated: a leak, plus a NULL `data` with a non-zero `len`. Assign to a temporary, as `grow.c` does. A size of 0 is worse than it looks: it was implementation-defined and deprecated in C17, and is undefined since C23 (same page).

**`strncpy` and `snprintf`.** If `strncpy` hits its limit first, "the resulting character array is not null-terminated" ([cppreference strncpy](https://en.cppreference.com/w/c/string/byte/strncpy)). `snprintf` returns the length it *would* have written, so `pos += snprintf(buf + pos, size - pos, ...)` can move `pos` past `size` ([fprintf family](https://en.cppreference.com/w/c/io/fprintf)). Both turn into the overflows taught in Memory safety bugs.

```
/* sizeofparam.c */
void reset(int counts[16]) { memset(counts, 0, sizeof(counts)); }
/* clang: warning: sizeof on array function parameter will return size of 'int *'
          instead of 'int[16]' [-Wsizeof-array-argument]
   gcc-16: warning: 'sizeof' on array function parameter 'counts' will return size
          of 'int *' [-Wsizeof-array-argument]
   result: counts[2] = 7, counts[15] = 7     (only 8 bytes were cleared) */

/* absll.c */
long long distance(long long a, long long b) { return abs(a - b); }
/* distance(0, 5000000000) printed 705032704
   clang (default): warning: absolute value function 'abs' given an argument of type
          'long long' but has parameter of type 'int' which may cause truncation of
          value [-Wabsolute-value]          gcc-16: the same warning, with -Wextra */

/* strcmp.c */
int is_admin(const char *role) { return role == "admin"; }
/* is_admin("admin") = 1, is_admin(buf holding "admin") = 0
   clang (default): result of comparison against a string literal is unspecified
   gcc-16 -Wall:    comparison with string literal results in unspecified behavior */
```
*Three one-character bugs, real output. All were warned about; all compiled.*

A parameter declared as `int counts[16]` is adjusted to `int *`, so `sizeof` gives the pointer size ([cppreference sizeof](https://en.cppreference.com/w/c/language/sizeof)); pass the length separately. `abs` takes `int`; use `llabs` in C or `std::abs` in C++ ([abs](https://en.cppreference.com/w/c/numeric/math/abs)). `==` on two `char *` compares addresses; use `strcmp`.

> **warn:** Misconception: "`atoi` is fine for trusted input." Config files, environment variables and command-line arguments are typed by people. `atoi` cannot report an error, accepts trailing junk, and has undefined behavior on overflow. Use `strtol` with all four checks, or `from_chars` in C++.

> **key:** For C input code check: `strtol` with `errno = 0`, an end pointer and a range check (never `atoi`); `int` for `getchar` results; loops on `fgets(...) != NULL`, never `!feof`; `realloc` into a temporary, never with size 0; explicit terminators after `strncpy`; `snprintf` results checked against the buffer size; no `sizeof` on array parameters.

**Quiz:** `errno = 0; long v = strtol(s, &end, 10); if (errno != 0) return -1; return (int)v;` Which input still gets through as a wrong value?
A. "99999999999999999999", because errno is only set for negative numbers
B. "8080"
C. "-5", because strtol rejects negative numbers
D. "80abc" (returns 80) and "" (returns 0), because errno stays 0 for both

*Answer:* D. "80abc" (returns 80) and "" (returns 0), because errno stays 0 for both. strtol sets errno only on overflow. No digits gives 0 with errno untouched, and trailing junk is simply left unparsed, so both pass this check. The missing tests are `end == s` and `*end != '\0'`, plus a range check before the (int) cast.

**Quiz:** What does C23 say about `p = realloc(p, 0);`?
A. It frees p and returns NULL on every implementation
B. The behavior is undefined
C. It returns p unchanged
D. It is implementation-defined, and implementations must document it

*Answer:* B. The behavior is undefined. Zero-size realloc was implementation-defined (and deprecated in C17); implementations really differed, some freeing and returning NULL, some returning a new pointer. C23 made it undefined. Call free(p) when you mean free.

**Quiz:** `void reset(int counts[16]) { memset(counts, 0, sizeof(counts)); }` on a 64-bit target. How many bytes are cleared?
A. 8, the size of an int pointer
B. 64, the size of 16 ints
C. 16
D. It depends on the caller's array size

*Answer:* A. 8, the size of an int pointer. An array parameter is adjusted to a pointer, so sizeof(counts) is sizeof(int *), 8 bytes here: two ints. In the test, counts[2] and counts[15] were still 7 after reset. Both compilers warned by default. Pass the element count as a separate parameter.

## Lesson 20: Floating point: out-of-range conversions and -ffast-math

Converting seconds to milliseconds looks harmless: multiply by 1000, cast to `int`. For a duration of 3,000,000 seconds (about 35 days) the result, $3 \times 10^9$, does not fit in an `int`. Integer-to-integer conversions to a smaller signed type are merely implementation-defined (and fully defined since C++20), so many programmers assume a float-to-int cast is just as tame. It is not.

```
#include <math.h>
#include <stdio.h>
#include <stdlib.h>

/* convert a duration in seconds to whole milliseconds */
int to_millis(double seconds) {
    return (int)(seconds * 1000.0);
}

int main(int argc, char **argv) {
    double s = strtod(argv[1], NULL);
    printf("to_millis(%s) = %d\n", argv[1], to_millis(s));
    printf("(unsigned)-1.5 = %u\n", (unsigned)strtod("-1.5", NULL));
    printf("(int)NAN = %d\n", (int)strtod("nan", NULL));
    return 0;
}
```
*f2i.c*

**Predict:** Run with 3000000 on arm64 and on x86-64. Same answer?

*Answer:* **No.** arm64 printed 2147483647 (saturated at INT_MAX), x86-64 printed -2147483648. For `(unsigned)-1.5` arm64 gave 0 and x86-64 gave 4294967295; for `(int)NAN`, 0 versus -2147483648. UBSan flags all three as outside the range of representable values.

```
== arm64
to_millis(3000000) = 2147483647
(unsigned)-1.5 = 0
(int)NAN = 0
== x86_64                     (clang -arch x86_64, run under Rosetta 2)
to_millis(3000000) = -2147483648
(unsigned)-1.5 = 4294967295
(int)NAN = -2147483648

$ clang -O0 -fsanitize=float-cast-overflow f2i.c -o f && ./f 3000000
f2i.c:7:12: runtime error: 3e+09 is outside the range of representable values of type 'int'
f2i.c:13:37: runtime error: -1.5 is outside the range of representable values of type 'unsigned int'
f2i.c:14:31: runtime error: nan is outside the range of representable values of type 'int'
(SUMMARY lines omitted)
```
*Real output, clang -O2*

The rule ([real floating-integer conversions](https://en.cppreference.com/w/c/language/conversion#Real_floating-integer_conversions)): the fractional part is discarded, truncating toward zero; if the result fits the target type it is used, "otherwise, the behavior is undefined". Unsigned targets get no wraparound either: only values in the open interval $(-1, \text{UINT\_MAX} + 1)$ convert, so `(unsigned)-1.5` is UB even though `(unsigned)-1` from an int is a well-defined 4294967295. Clang's `-fsanitize=float-cast-overflow` check, part of `-fsanitize=undefined`, covers exactly these float-to-integer cases ([UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)).

**Animation: One cast, two instruction sets, two answers**
1. The value 3e9 is bigger than INT_MAX = 2147483647, so the standard gives the cast no meaning.
2. Each compiler emits its CPU's native conversion instruction and lets the hardware decide what happens on overflow.
3. Observed: arm64 clamps to the nearest representable value and maps NaN to 0; x86-64 returns INT_MIN for every out-of-range input, NaN included. A negative duration on one platform, a huge one on the other.

Fix: check the range in floating point first, written so that NaN fails the test, because every comparison with NaN is false. The upper bound is $2^{31}$ written as a double, which is exact in binary; anything below it truncates to at most INT_MAX. The checked version gave identical results on arm64, on x86-64 and under UBSan, with no reports:

```
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#define ERR_RANGE -1
int to_millis_checked(double seconds, int *out) {
    double ms = seconds * 1000.0;
    if (!(ms >= INT_MIN && ms < 2147483648.0)) return ERR_RANGE;
    *out = (int)ms;
    return 0;
}
int main(void) {
    const char *in[] = {"3000000", "2147483.647", "-2147483.648", "nan", "1.5"};
    for (int i = 0; i < 5; i++) { int v = 0; int r = to_millis_checked(strtod(in[i], NULL), &v); printf("%s -> r=%d v=%d\n", in[i], r, v); }
    return 0;
}

/* $ clang -O0 -fsanitize=undefined f2i_fixed.c -o ff && ./ff   (same on arm64 and x86-64 -O2)
   3000000 -> r=-1 v=0
   2147483.647 -> r=0 v=2147483647
   -2147483.648 -> r=0 v=-2147483648
   nan -> r=-1 v=0
   1.5 -> r=0 v=1500 */
```
*f2i_fixed.c*

**-ffast-math deletes NaN checks.** GCC documents that `-ffast-math` turns on `-ffinite-math-only`, which allows "optimizations for floating-point arithmetic that assume that arguments and results are not NaNs or +-Infs", and that no `-O` level enables it except `-Ofast` ([GCC optimize options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)). Under that assumption `std::isnan(x)` is always false. Generated code that filters invalid sensor readings, built with a project-wide `-ffast-math`:

```
#include <cmath>
#include <cstdio>
#include <cstdlib>

// average of the valid readings; sensors report NaN when offline
double mean_valid(const double *x, int n) {
    double sum = 0;
    int k = 0;
    for (int i = 0; i < n; i++)
        if (!std::isnan(x[i])) { sum += x[i]; k++; }
    return k ? sum / k : 0.0;
}

int main(int, char **argv) {
    double r[3] = {20.0, std::strtod(argv[1], nullptr), 22.0};
    std::printf("mean = %g\n", mean_valid(r, 3));
}

/* $ clang++ -std=c++20 -O2 fastmath.cpp -o fm && ./fm nan
   mean = 21
   $ clang++ -std=c++20 -O2 -ffast-math fastmath.cpp -o fm && ./fm nan
   mean = nan
   $ g++-16 -std=c++20 -O2 -ffast-math fastmath.cpp -o fm && ./fm nan
   mean = nan */
```
*fastmath.cpp: the NaN filter vanishes*

Clang can warn, but only sometimes: for `__builtin_isnan(x)` under `-ffast-math` it printed "use of NaN is undefined behavior due to the currently enabled floating-point options [-Wnan-infinity-disabled]" and compiled the function to `mov w0, #0`. It printed nothing for the `std::isnan` program above, and both compilers folded `x != x` to 0 as well. Interestingly, the C version calling the macro `isnan` from macOS's `math.h` kept its check: whether the filter survives depends on how the library implements it, which is not something to rely on.

One more standard-versus-practice gap: floating-point division by zero is UB in the C++ standard, and in C unless the implementation follows C's IEEE annex (Annex F), but Clang defines it as IEEE 754 does (an infinity or NaN), which is why `float-divide-by-zero` is not in `-fsanitize=undefined`.

> **warn:** Misconception: "-ffast-math only makes results slightly less precise." It also lets the compiler assume no NaN or infinity ever occurs, so every isnan, isinf and `x != x` check may become a constant.

> **key:** A float-to-integer cast is UB whenever the truncated value does not fit, NaN included, and real CPUs disagree on the result. Range-check in floating point first. Never combine -ffast-math (or -Ofast) with code that must detect NaN or infinity.

**Quiz:** Which conversion is well-defined in C?
A. (unsigned)-1  (from an int)
B. (int)3e9 with 32-bit int
C. (unsigned)-1.5
D. (int)NAN

*Answer:* A. (unsigned)-1  (from an int). Converting an integer to an unsigned type wraps modulo 2 to the width, so (unsigned)-1 is UINT_MAX. The other three convert floating values that are out of range (or NaN) to an integer type, which is UB.

**Quiz:** A service built with -O2 -ffast-math rejects requests with `if (std::isnan(price)) return 400;`. What can happen?
A. Nothing: -O2 never changes NaN handling
B. The check may be compiled to false, letting NaN prices through
C. isnan will throw an exception
D. The check becomes slower

*Answer:* B. The check may be compiled to false, letting NaN prices through. -ffast-math implies -ffinite-math-only, so the optimizer may assume price is never NaN and fold the check away, as the fastmath.cpp runs showed with both compilers. Remove -ffast-math for this code or validate inputs as integers or strings before they become doubles.

## Lesson 21: Pointer arithmetic: where a pointer may point

A bounds check on a length read from input. It tries to guard against the pointer "wrapping around" the address space before comparing it with the end of the buffer.

```
#include <stddef.h>

/* reject a length that would run past the end of the buffer */
int fits(const char *buf, const char *end, size_t len) {
    if (buf + len < buf)       /* "pointer wrapped around" */
        return 0;
    return buf + len <= end;
}

int fits_fixed(const char *buf, const char *end, size_t len) {
    return len <= (size_t)(end - buf);
}
```
*ptrcheck.c*

**Predict:** What does clang -O2 do with the line `if (buf + len < buf)`?

*Answer:* **It deletes it, with a warning that it "always evaluates to false".** gcc-16 keeps a different test: it checks the top bit of `len`. Called with `len = SIZE_MAX - 7` from another file, the clang -O2 build *accepts* the length (`fits=1`); the -O0 builds and gcc reject it.

```
$ clang -O2 -S ptrcheck.c
ptrcheck.c:5:19: warning: pointer comparison always evaluates to false [-Wtautological-compare]
_fits:
        add     x8, x0, x2
        cmp     x8, x1
        cset    w0, ls
        ret
$ gcc-16 -O2 -S ptrcheck.c
_fits:
        tbnz    x2, #63, L3
        add     x0, x0, x2
        cmp     x1, x0
        cset    w0, cs
        ret

# ptrmain.c calls fits(buf, buf + 16, SIZE_MAX - 7) for a 16-byte buf
clang -O0:  fits=0 fits_fixed=0      gcc-16 -O0: fits=0 fits_fixed=0
clang -O2:  fits=1 fits_fixed=0      gcc-16 -O2: fits=0 fits_fixed=0

$ clang -O0 -fsanitize=pointer-overflow ptrcheck.c ptrmain.c -o pm && ./pm
ptrcheck.c:5:13: runtime error: addition of unsigned offset to 0x00016b022218 overflowed to 0x00016b022210
```
*Real output (directives trimmed)*

The rule: adding an integer to a pointer "is defined only if both the original pointer and the result pointer are pointing at elements of the same array or one past the end of that array" ([C pointer arithmetic](https://en.cppreference.com/w/c/language/operator_arithmetic#Pointer_arithmetic)). A pointer that lands anywhere else, including below the start, is UB the moment it is computed, before any dereference. So in a program without UB, `buf + len` is inside the buffer or one past it, and can never be less than `buf`. Clang folded the test to false; the run with a huge `len` then took the "fits" path.

**Animation: Where buf + len lands for len = SIZE_MAX - 7**
1. A 16-byte buffer. Valid results of buf + n are buf through end (one past the last element).
2. len = SIZE_MAX - 7. In 64-bit address arithmetic, adding it is the same as subtracting 8, so the hardware result is buf - 8: UBSan saw ...218 become ...210.
3. The wrapped pointer is below end, so buf + len <= end is true. The "wrap" test that was meant to catch this was deleted, because a valid pointer sum cannot be below buf.

The fix compares *sizes*, which are plain integers: `len <= (size_t)(end - buf)`. `end - buf` is valid because both point into the same buffer. This is the same move as checking signed overflow before computing.

Related rules reviewers should know:

- A loop that walks backwards with `for (p = end - 1; p >= begin; --p)` computes `begin - 1` on its last step, which is UB; cppreference notes that "executing p-1 when p points at the first element of an array is undefined behavior". Count with an index or test before decrementing.
- In C, `<`, `<=`, `>`, `>=` between pointers to different objects is UB ([comparison operators](https://en.cppreference.com/w/c/language/operator_comparison#Relational_operators)); in C++ the result is only unspecified, and `std::less` gives a total order. Either way "is this pointer inside that buffer?" checks need care.
- GCC's `-fwrapv-pointer` exists, but its manual says it exists "because of the Linux Kernel's view of what C is" and advises: "Do not use this option but rather write conforming C" ([GCC code gen options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)).

How attackers use bad length checks is covered in Memory safety bugs: overflows, use-after-free and friends.

> **warn:** Misconception: "a pointer is just an address, so pointer math wraps like unsigned integers." The language defines pointer arithmetic only within one array (plus one past the end). Outside that range, there is no defined result for the optimizer to preserve.

> **key:** Never test whether pointer arithmetic overflowed; the overflowing computation is already UB. Check lengths and indexes as integers against the remaining size, then form the pointer.

**Quiz:** Which bounds check is correct and cannot be removed by the optimizer?
A. if (p + n < p || p + n > end) fail();
B. if (n > (size_t)(end - p)) fail();
C. if ((uintptr_t)p + n > (uintptr_t)end) fail();
D. if (p + n - end > 0) fail();

*Answer:* B. if (n > (size_t)(end - p)) fail();. Option B compares integers that are always valid. Options A and D form p + n before checking, which is UB when it leaves the buffer. Option C avoids pointer UB, but the integer addition can wrap for huge n and pass the check.

**Quiz:** Why is `for (int *p = a + n - 1; p >= a; --p)` a problem even though it never dereferences a out of range?
A. p >= a compares pointers to different objects
B. It skips the first element
C. Nothing; it is a standard idiom
D. The final --p computes a - 1, which is UB even if never used

*Answer:* D. The final --p computes a - 1, which is UB even if never used. After processing a[0], --p forms a pointer before the start of the array, and pointer arithmetic outside the array (other than one past the end) is UB. Use an index, e.g. for (size_t i = n; i-- > 0; ) as in Learn C lesson 6.

## Lesson 22: Null pointers: unchecked allocations, late checks, empty copies

Learn C (lesson 11) and Compilers and optimization levels showed a null check deleted because a *read* through the pointer came first. Generated code more often has the write-first version: a counter is bumped at the top of a handler, and a defensive check is added below it in a later edit.

A *null pointer* is the value no object has. Dereferencing one is undefined behavior, so after `c->requests++` the compiler may assume `c` is not null for the rest of the function.

```
#include <stddef.h>
struct conn { int fd; int requests; };
void log_closed(void);
int on_request(struct conn *c) {
    c->requests++;            /* use first */
    if (c == NULL) {          /* defensive check added later */
        log_closed();
        return -1;
    }
    return c->fd;
}
```
*nullcheck2.c: use first, check later*

**Predict:** At -O2, which source lines of `on_request` survive in the machine code of clang and gcc-16?

*Answer:* **Only the increment and `return c->fd`.** Both compilers emitted a load, an add, a store and a return; the comparison with NULL, the call to `log_closed` and the `return -1` are gone. With `-fno-delete-null-pointer-checks` both compilers put back the compare-and-branch (`cbz`) and the call, after the increment. Neither compiler warned.

**Animation: on_request at -O2: what the compiler keeps**
1. Line 2 dereferences c. If c were null, the program would already have undefined behavior here.
2. So from line 3 on, the compiler may assume c != NULL. The test is always false in any program without UB.
3. Lines 3 to 6 are dead code under that assumption and are deleted, call to log_closed included.
4. What remains is lines 2 and 7: load, add, store, return c->fd. clang and gcc-16 -O2 both emitted exactly that.
5. With -fno-delete-null-pointer-checks the branch is kept after the increment. The real fix is moving the check above line 2.

```
$ clang -O2 -S nullcheck2.c        # directives trimmed
_on_request:
        ldp     w8, w9, [x0]
        add     w9, w9, #1
        str     w9, [x0, #4]
        mov     x0, x8
        ret
$ gcc-16 -O2 -S nullcheck2.c
_on_request:
        mov     x1, x0
        ldp     w0, w2, [x0]
        add     w2, w2, 1
        str     w2, [x1, 4]
        ret
$ gcc-16 -O2 -fno-delete-null-pointer-checks -S nullcheck2.c
_on_request:
        ldr     w1, [x0, 4]
        add     w1, w1, 1
        str     w1, [x0, 4]
        cbz     x0, L9
        ldr     w0, [x0]
        ret
L9:     ...     bl _log_closed  ...  mov w0, -1  ...  ret
```
*Real assembly, arm64 macOS*

GCC documents `-fdelete-null-pointer-checks` as enabled by default ([Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)). The Linux kernel learned this in 2009 with the read-first version in a network driver (tun.c), where the deleted check became an exploitable bug ([LWN](https://lwn.net/Articles/342330/)); the security side is in Secure code review. In the STACK study of compiler-discarded code, null dereferences were the largest group: 44 of the 160 confirmed bugs ([Wang et al., SOSP 2013](https://people.csail.mit.edu/nickolai/papers/wang-stack.pdf)).

A C++ variant: GCC 6 started assuming that `this` is never null in member functions, which "breaks some non-conforming code-bases (such as Qt-5, Chromium, KDevelop)" that tested `if (this == nullptr)` ([GCC 6 changes](https://gcc.gnu.org/gcc-6/changes.html)).

**Unchecked allocation.** FormAI-v2 ran a model checker (ESBMC) over 331,000 compilable C programs written by LLMs; at least 62.07% had a violation, and the most common one was "Dereference failure: NULL pointer", 289,548 of 765,366 violations, or 37.83% ([Tihanyi et al.](https://arxiv.org/abs/2404.18353)). The checker treats every `malloc` as able to fail, which is why that share is so high, but the shape behind it is real: `malloc` or `calloc` followed by a write with no test. Which static analyzer finds it varies:

```
#include <stdlib.h>

int *make_counts(size_t n) {
    int *counts = malloc(n * sizeof *counts);
    for (size_t i = 0; i < n; i++)
        counts[i] = 0;                 /* counts is NULL when malloc fails */
    return counts;
}

/* clang --analyze mallocbug.c:       no warning
   gcc-16 -fanalyzer -c mallocbug.c:
   mallocbug.c:6:19: warning: dereference of possibly-NULL 'counts' [CWE-690]
     [-Wanalyzer-possible-null-dereference]

   fix:  if (counts == NULL) return NULL;     (and the caller checks too)
   or:   int *counts = calloc(n, sizeof *counts); if (!counts) return NULL; */
```
*mallocbug.c: gcc -fanalyzer flagged it, the clang analyzer did not*

**Null with length zero.** An empty buffer is often represented as `{NULL, 0}`, and then passed to `memcpy` or `memcmp` with length 0. Through C23 that is UB: "The behavior is undefined if either dest or src is an invalid or null pointer", with no exception for a zero count ([cppreference memcpy](https://en.cppreference.com/w/c/string/byte/memcpy)). Compilers can exploit it through the `nonnull` attributes C library headers put on these functions: per the proposal that fixes this, GCC "does respect nonnull attributes on declarations, and will optimize based on them", while Clang deliberately ignores them ([N3322](https://open-std.org/JTC1/sc22/wg14/www/docs/n3322.pdf)). WG14 adopted N3322, for the next C standard (C2y); GCC 15 lists it as implemented on the compiler side, with C library headers still to follow ([GCC 15 changes](https://gcc.gnu.org/gcc-15/changes.html)). In these runs gcc-16 and clang both kept a `dest == NULL` test placed after a `memcpy`, and `buf_equal` on two empty buffers returned 1 with and without UBSan.

```
#include <stdio.h>
#include <string.h>

struct buf { char *data; size_t len; };       /* an empty buf is {NULL, 0} */

int buf_equal(const struct buf *a, const struct buf *b) {
    return a->len == b->len && memcmp(a->data, b->data, a->len) == 0;
}

int main(void) {
    struct buf x = {NULL, 0}, y = {NULL, 0};
    printf("equal: %d\n", buf_equal(&x, &y));
}

/* clang -O2, clang -fsanitize=undefined, gcc-16 -O2: equal: 1
   Defined behavior in C2y; undefined in C23 and earlier. To be portable today:
   return a->len == b->len && (a->len == 0 || memcmp(a->data, b->data, a->len) == 0); */
```
*emptybuf.c: works on current compilers, but only the guarded version is defined C23*

**`std::string` from a null pointer.** Constructing a `std::string` from a null `const char*` is UB. C++23 deleted the constructor from `std::nullptr_t` ([cppreference basic_string](https://en.cppreference.com/w/cpp/string/basic_string/basic_string), proposal [P2166R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2166r1.html)), so `std::string s = nullptr;` no longer compiles. That catches only the literal. A pointer that is null at run time, such as the result of `getenv` for an unset variable, still compiles:

```
#include <cstdio>
#include <cstdlib>
#include <string>

std::string config_dir() {
    std::string home = std::getenv("HOME");     // getenv returns NULL when unset
    return home + "/.config/app";
}

int main() { std::printf("%s\n", config_dir().c_str()); }

/* clang++ -std=c++23 -O2 -Wall -Wextra: no warning
   $ HOME=/home/dev ./ge    /home/dev/.config/app
   $ env -u HOME ./ge       (libc++)     exit 139, SIGSEGV
   $ env -u HOME ./geg      (libstdc++)  terminate called after throwing an instance of
                            'std::logic_error'  what():  basic_string: construction from
                            null is not valid                               (exit 134)
   std::string s = nullptr;   with -std=c++23: error: ... invokes a deleted function */
```
*getenvstr.cpp: the two standard libraries fail differently; neither result is promised*

> **warn:** Misconception: "a null check anywhere in the function protects it." A check placed after a dereference protects nothing: the compiler may delete it, and if it does not, the crash has already happened on the line above. Null checks go before the first use, and allocation results are checked on the line after the call.

> **key:** For pointer-handling code ask: is every `malloc`, `calloc`, `realloc` and `getenv` result checked before use? Is every null check above the first dereference? Can an empty buffer reach `memcpy`, `memcmp` or `memset` as `{NULL, 0}`? Can a `const char*` that may be null reach a `std::string` or `std::string_view` constructor?

**Quiz:** Generated code does `strcpy(user->name, src); if (!user) return;`. The check was added after a crash report. What does an -O2 build do with it?
A. Keeps it, because removing a programmer's check is not allowed
B. Moves it before the strcpy automatically
C. May delete it: after the dereference in strcpy's argument, user is assumed non-null
D. Turns it into a trap instruction

*Answer:* C. May delete it: after the dereference in strcpy's argument, user is assumed non-null. user->name dereferences user, so in a program without UB user is not null afterwards, and GCC and Clang may remove the test (GCC enables -fdelete-null-pointer-checks by default). Compilers never reorder it to protect you. Move the check above the first use.

**Quiz:** `std::string home = getenv("HOME");` compiled as C++23, run with HOME unset. What does the standard say?
A. It fails to compile, because C++23 deleted the nullptr constructor
B. home becomes an empty string
C. std::string throws std::invalid_argument
D. Undefined behavior: the deleted overload only catches the nullptr literal, not a null char pointer at run time

*Answer:* D. Undefined behavior: the deleted overload only catches the nullptr literal, not a null char pointer at run time. getenv returns a `const char*`, so overload resolution picks the `const char*` constructor, which requires a valid string. A null value there is undefined: libc++ crashed with SIGSEGV and libstdc++ threw logic_error, both implementation choices. Check the pointer first.

## Lesson 23: The toolkit: constexpr tests, sanitizers, debug libraries, warnings

Every lesson so far showed a different tool catching a different bug. This lesson puts them in one place, with what each one sees and misses. Start with the cheapest: a `constexpr` test. Lesson 7 showed that constant evaluation must reject core-language UB. That turns `static_assert` into a UB detector for boundary inputs of pure functions, with zero runtime cost:

```
#include <cstdint>

constexpr std::uint32_t area(std::uint16_t w, std::uint16_t h) { return w * h; }
constexpr std::uint32_t low_mask(unsigned n) { return (1u << n) - 1; }

static_assert(area(300, 200) == 60000);           // passes
static_assert(area(65535, 65535) == 4294836225u); // signed overflow
static_assert(low_mask(32) == 0xffffffffu);       // oversized shift

/* $ clang++ -std=c++20 -fsyntax-only cexpr.cpp
   cexpr.cpp:3:75: note: value 4294836225 is outside the range of representable values of type 'int'
   cexpr.cpp:4:59: note: shift count 32 >= width of type 'unsigned int' (32 bits)
   $ g++-16 -std=c++20 -fsyntax-only cexpr.cpp
   cexpr.cpp:3:75: error: overflow in constant expression [-fpermissive]
   cexpr.cpp:4:59: error: right operand of shift expression '(1 << 32)' is greater than or equal
     to the precision 32 of the left operand [-fpermissive]
   (static_assert error lines omitted) */
```
*cexpr.cpp: lessons 2 and 5, caught at compile time*

**UndefinedBehaviorSanitizer** (UBSan) instruments the operations that can be UB. Points from its [documentation](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) worth knowing:

- `-fsanitize=undefined` covers most checks, but not `float-divide-by-zero`, `unsigned-integer-overflow`, `implicit-conversion`, `local-bounds`, `vptr` or the `nullability-*` checks.
- By default it prints a report and continues. `-fno-sanitize-recover=...` makes it exit, which is what a CI job needs.
- `-fsanitize=integer` adds checks for things that are *not* UB but usually bugs, such as unsigned wraparound and lossy implicit conversions.
- `-fsanitize-trap=...` executes a trap instruction instead of printing and "doesn't require UBSan run-time support".

AddressSanitizer (ASan) found the dangling references, the iterator invalidation and the overlapping memcpy; ThreadSanitizer found the race. ASan and TSan cannot share a build (clang: "invalid argument '-fsanitize=address' not allowed with '-fsanitize=thread'"), so CI runs one build per sanitizer.

**Animation: Which tool sees which bug in this course**
1. No single tool covers the list. Each box names a family of detectors; the next scenes attach the bugs from this course that each one caught in the real runs.
2. Compile time. constexpr tests: overflow, shifts, inactive union reads. Warnings: unsequenced writes, ~ on uint8_t (gcc only), uninitialized use (clang only), dangling temporaries (some), printf formats.
3. Test time. UBSan: overflow, division, shifts, bool loads, misalignment, float casts, pointer overflow. ASan: dangling refs, invalidation, memcpy overlap. TSan: the stop-flag race.
4. Debug libraries: libstdc++ debug mode caught both invalidation bugs and the bad comparator; libc++ debug hardening caught the comparator.
5. Only review: unspecified argument order, the forward-progress deletion, -ffast-math NaN folding, ctype with negative chars (worked here), and anything on a path no test runs.

**Debug standard libraries.** libc++ offers hardening modes selected with `-D_LIBCPP_HARDENING_MODE=...`: *fast* (security-critical checks meant for production), *extensive* (adds cheap UB checks), and *debug* (everything, including expensive heuristic checks such as the strict weak ordering test, "not intended to be used in production") ([libc++ hardening](https://libcxx.llvm.org/Hardening.html)). C++26 standardizes the idea: whether an implementation is *hardened* is implementation-defined, and in a hardened one violating a hardened precondition, such as `v[i]` out of range, is a contract violation instead of UB ([intro.compliance](https://eel.is/c++draft/intro.compliance.general), [P3471R4](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3471r4.html)).

libstdc++'s debug mode is enabled with `-D_GLIBCXX_DEBUG` ([libstdc++ manual](https://gcc.gnu.org/onlinedocs/libstdc++/manual/debug_mode_using.html)); the flag "changes the sizes and behavior of standard class templates such as std::vector", so debug and non-debug code may only be mixed if no container instance is passed between them.

**Warnings.** Each compiler missed something the other caught in this course: gcc warned about `~flags == 0` and clang did not; clang warned about the uninitialized `a` and gcc did not; g++ warned about the C++20 range-for dangling and clang did not. Building with both compilers is a cheap second reviewer. The general warning and hardening-flag list is in Secure code review: spot the bug in Python, Go, JS, C and Rust.

**Dialect flags** change the rules instead of finding bugs: `-fwrapv` (signed overflow wraps), `-fno-strict-aliasing`, `-fno-delete-null-pointer-checks`, all covered in Compilers and optimization levels (-O2, LTO, inlining). They are reasonable as defense in depth for large legacy codebases, but code relying on them is not portable C or C++, and they do nothing for lifetimes, races, invalidation or library preconditions.

**clang-tidy** is the LLVM project's linter: it matches AST patterns that compile cleanly but are known bugs. These checks fired on this course's examples (Homebrew LLVM 22):

- `bugprone-use-after-move`, `bugprone-undefined-memory-manipulation` (memset on a class), `bugprone-suspicious-stringview-data-usage`, `cppcoreguidelines-special-member-functions` (lesson 10)
- `cppcoreguidelines-virtual-class-destructor`, `bugprone-exception-escape`, `clang-analyzer-optin.cplusplus.VirtualCall` (lesson 12)
- `bugprone-assert-side-effect` with `CheckFunctionCalls: true` (lesson 15)
- `concurrency-mt-unsafe` (lesson 17), `cert-err34-c` for `atoi` (lesson 19)
- `bugprone-return-const-ref-from-parameter`, `cppcoreguidelines-avoid-reference-coroutine-parameters` (lesson 9)

Not every documented check fired: `bugprone-spuriously-wake-up-functions` stayed silent on the condition-variable example. Treat a clean clang-tidy run like a clean sanitizer run, as evidence, not proof ([clang-tidy checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html)).

**More switches from the new lessons.** `-fsanitize=return` reports flowing off the end of a C++ function (lesson 15); `-fsanitize=undefined` in Apple clang 21 also reported reached `std::unreachable()` calls and violated `[[assume]]` expressions. GCC 13 and later enable `-funreachable-traps` at -O0 and -Og, so debug builds trap where release builds silently fall through. `ASAN_OPTIONS=check_initialization_order=1:strict_init_order=1` finds cross-file initialization dependencies (lesson 12). `gcc -fanalyzer` found the unchecked `malloc` that the clang analyzer missed (lesson 22). Warnings worth reading in both compilers: `-Wreturn-type`, `-Wclass-memaccess` / `-Wnontrivial-memcall`, `-Wdelete-non-virtual-dtor` (clang's family fired with no flags), `-Wrestrict`, `-Wcatch-value`, `-Wsizeof-array-argument`, `-Wabsolute-value`, and `-Wwrite-strings` for C.

**Predict:** A generated parser passes its unit tests under `-fsanitize=address,undefined`. Name two bugs from this course that could still be in it.

*Answer:* Several are invisible to that build: an unspecified evaluation order (`make_pair(read(), read())`) gives a consistent order on one compiler; a loop the optimizer may assume terminates is only wrong at -O2; isalpha on a negative char worked on this libc; a data race needs TSan; and every bug on an input the tests never feed, such as INT_MIN / -1 or a length near SIZE_MAX. Sanitizers check executions, not programs.

> **warn:** A clean sanitizer run is evidence about the inputs you ran, at the optimization level you built, with the compiler you used. It is not a proof. Pair sanitizer builds with boundary-value tests and fuzzing (Fuzzing and vulnerability research covers the fuzzing side).

> **key:** Layer the tools: constexpr tests for pure functions, warnings from two compilers, UBSan and ASan builds in CI (one with TSan for threaded code), a debug standard library in tests, and review for what no tool sees.

**Quiz:** A CI job builds with `-fsanitize=undefined` but never fails, even though logs show "runtime error" lines. What flag is missing?
A. -fsanitize=integer
B. -fsanitize-trap=none
C. -fno-sanitize-recover=undefined (or =all)
D. -O0

*Answer:* C. -fno-sanitize-recover=undefined (or =all). UBSan recovers by default: it prints the report and keeps running, so the exit status stays 0. -fno-sanitize-recover makes the checks fatal, which fails the job.

**Quiz:** Which bug from this course does `-fsanitize=undefined` NOT catch?
A. 65535 * 65535 on promoted uint16_t
B. Reading a vector element after push_back reallocated it
C. Loading the byte 2 as a bool
D. (int)3e9

*Answer:* B. Reading a vector element after push_back reallocated it. Use after reallocation is a memory lifetime error, found by ASan (heap-use-after-free) or a debug standard library. The other three are UBSan checks: signed-integer-overflow, bool, and float-cast-overflow.

## Lesson 24: Reviewing generated C and C++: a worked example and checklist

Time to use everything at once. An assistant was asked for "a function that maps a key to one of 1024 hash buckets". The code compiles with one warning, gives sensible-looking numbers for most keys, and contains four distinct bugs from this course. Find them before reading on.

```
#include <stdint.h>
#include <stdio.h>
#include <string.h>

#define NBUCKETS 1024

/* pick a hash bucket for a key (generated-looking code) */
int bucket_for(const char *key) {
    int h = 0;
    for (int i = 0; i < strlen(key); i++)
        h = h * 31 + key[i];
    return h % NBUCKETS;
}

uint32_t bucket_for_fixed(const char *key) {
    uint32_t h = 0;
    for (size_t i = 0; key[i] != '\0'; i++)
        h = h * 31u + (unsigned char)key[i];
    return h % NBUCKETS;
}

int main(void) {
    const char *k = "session:9c40";
    printf("bucket_for=%d fixed=%u\n", bucket_for(k), bucket_for_fixed(k));
    return 0;
}
```
*bucket.c: bucket_for is the generated version, bucket_for_fixed the reviewed one*

**Predict:** List the problems in `bucket_for`. Hint: one is a warning, one is UB, one is platform-dependent, and one returns an impossible bucket.

*Answer:* 1. **`int i < strlen(key)`** mixes signed and unsigned (clang: -Wsign-compare), and calls `strlen` on every pass, which makes the loop quadratic in the key length.
2. **`h * 31 + key[i]` on `int`** overflows for any key longer than a few characters: signed overflow, UB (lesson 3).
3. **`key[i]` is plain `char`**, signed on macOS and x86-64 Linux, unsigned on ARM64 Linux (lesson 2), so non-ASCII keys hash differently per platform.
4. **`h % NBUCKETS` with negative h** is negative, since C's `/` truncates toward zero. For "session:9c40" the result was -598, an index outside every bucket array.

```
$ clang -Wall -Wextra -O2 bucket.c -o bk && ./bk
bucket.c:10:23: warning: comparison of integers of different signs: 'int' and 'unsigned long' [-Wsign-compare]
bucket_for=-598 fixed=426
$ clang -O0 -fsanitize=undefined bucket.c -o bk && ./bk
bucket.c:11:15: runtime error: signed integer overflow: 109327991 * 31 cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior bucket.c:11:15
bucket_for=-598 fixed=426
$ gcc-16 -O2 bucket.c -o bk && ./bk
bucket_for=-598 fixed=426
```
*Real output; the key was found by a script searching for a negative bucket*

**Animation: bucket_for("session:9c40"), step by step**
1. After "sessi" (5 characters) h = 109327991. Every step so far fits in an int.
2. Next, 'o': the true value 109327991 x 31 + 111 = 3389167832 exceeds INT_MAX. This is the overflow UBSan reported. The hardware wraps it to -905799464.
3. The remaining six characters overflow again and again; values shown are what the wrapping hardware produced, which the standard does not promise.
4. -722181718 % 1024 truncates toward zero and gives -598. Used as bucket[-598], it writes before the array.
5. The fixed version hashes in uint32_t (defined wraparound), reads bytes as unsigned char, and stops at the terminator: 3572785578 % 1024 = 426, the same on every platform.

**Checklist, part 1: arithmetic.**

- Narrow operands (`uint8_t`, `uint16_t`, `char`, `bool`) promote to `int`: can the result exceed INT_MAX? Can a shift reach the sign bit (UB in C)?
- Every signed `+ - *`, negation, `abs`: which input reaches INT_MAX or INT_MIN? Is overflow tested before it happens, or with `ckd_*`/`__builtin_*_overflow`?
- `/` and `%`: guarded for zero *and* for INT_MIN / -1? Can `%` see a negative left operand?
- Shift counts: always below the width of the promoted left operand?
- Float to integer casts: range-checked, NaN included? Any `-ffast-math` or `-Ofast` near NaN checks?
- Mixed signed and unsigned comparisons: what happens to -1?

**Part 2: objects and lifetimes.**

- Does any reference, `string_view`, `span`, iterator or pointer outlive its object, especially a temporary reached through a function call or a lambda capture by reference?
- Is any container modified while being iterated? Check `push_back`, `insert`, `erase`, `operator[]` on unordered maps.
- Is every `front()`, `back()`, `v[i]` and `*opt` guarded against the empty or out-of-range case?
- Is every local initialized on every path before use?
- Do external bytes become `bool` or enum values without validation?
- Is any object read as another type? Use `memcpy` or `std::bit_cast`; inactive union members are UB in C++; casts of byte buffers to structs need alignment and object lifetime.
- Pointer arithmetic: does any pointer leave its array, even temporarily (`p - 1` at the start, `buf + len` before a check)?

**Part 3: order, concurrency, library.**

- Any variable modified twice, or modified and read, in one expression? Remember C never got the C++17 rules.
- Does correctness depend on the order of function arguments or operands? Hoist the calls into statements.
- Could a loop with no I/O, volatile or atomic operations fail to terminate? C++ may assume it ends.
- Is any variable shared between threads without an atomic or a lock? `volatile` does not count.
- Comparators: strict (`<`/`>`), no subtraction, NaN handled? ctype arguments cast to `unsigned char`? `memmove` for overlapping copies? printf formats matching argument types?

**Part 3b: objects and functions (lessons 8 to 15).**

- `restrict` parameters: can any caller pass overlapping buffers? Pointer casts between unrelated types: use `memcpy`. No writes through a cast that removed `const`, and no writes to string literals.
- Nothing used after `std::move`; no `memset`/`memcpy` on non-trivially-copyable objects; classes that free memory in the destructor define or delete copying; polymorphic objects passed and caught by reference.
- `std::remove` followed by `erase`; no `operator[]` on maps for lookups; no `auto x = vec_bool[i]` from a temporary; no `string_view::data()` passed to C APIs.
- No virtual calls in constructors or destructors; a virtual (or protected) destructor in every polymorphic base; no throwing destructors; no global initializer that reads a global from another file.
- Every non-void function returns on every path, including enum values from outside; no `std::unreachable` or `[[assume]]` without validation nearby; no side effects in `assert`.

**Part 3c: threads, input and pointers (lessons 17 to 22).**

- Every `std::thread` joined on every path (prefer `std::jthread`); no `detach` with references to locals; every condition-variable wait has a predicate; `std::async` futures kept.
- No `strtok`, `localtime`, `gmtime`, `asctime`, `rand`, `strerror` or `setenv` in threaded code; use the `_r` variants or `strftime`.
- Numbers parsed with `strtol` (`errno = 0`, end pointer, range) or `from_chars`, never `atoi`; locale-independent parsing for config and protocols.
- `int` for `getchar` results; loops on `fgets(...) != NULL`; `realloc` into a temporary and never with size 0; `sizeof` never applied to an array parameter; `strcmp`, not `==`, for strings.
- Every allocation and `getenv` result checked before use; null checks above the first dereference; no `{NULL, 0}` buffers reaching `memcpy`/`memcmp` in C23 code.

Why boundary inputs matter so much for generated code: EvalPlus added 80 times more tests to HumanEval and pass rates fell by up to 19.3 to 28.9% ([Liu et al.](https://arxiv.org/abs/2305.01210)).

**Part 4: the build that backs the review.**

- Compile with clang and gcc, `-Wall -Wextra`, and read every warning.
- Run tests under `-fsanitize=undefined -fno-sanitize-recover=all`, under ASan, and under TSan for threaded code.
- Use `-D_GLIBCXX_DEBUG` or the libc++ debug hardening mode in tests; consider libc++'s fast mode in production.
- Add `static_assert` tests on `constexpr` helpers for boundary inputs.
- Run clang-tidy with the checks from lesson 23 and gcc -fanalyzer on C code.
- Test boundaries explicitly: 0, -1, INT_MIN, INT_MAX, SIZE_MAX, empty containers, NaN, bytes 0x80 and above.

For the language-independent questions (invented APIs, swallowed errors, tests that test nothing) use the checklist in Reviewing AI-generated code: the bugs that look right.

> **key:** For every line, ask: which rule could this break, and for which input? UB rarely shows in a demo run; it shows on boundary inputs, other compilers, higher optimization levels and other threads, which is exactly where a reviewer has to look.

**Quiz:** Which single change fixes the negative-bucket bug without leaving UB behind?
A. Compute h as uint32_t with unsigned char input, then h % NBUCKETS
B. return abs(h) % NBUCKETS;
C. Build with -fwrapv
D. return (h % NBUCKETS + NBUCKETS) % NBUCKETS;

*Answer:* A. Compute h as uint32_t with unsigned char input, then h % NBUCKETS. Unsigned arithmetic wraps by definition, so the hash has no UB and the remainder is never negative. abs(h) is still UB for INT_MIN and leaves the overflow; -fwrapv and the double-modulo fix the sign but keep the hash platform-dependent (plain char) and, without -fwrapv, keep the overflow UB.

**Quiz:** An assistant changes `for (auto &t : queue)` to `for (size_t i = 0; i < queue.size(); ++i)` in requeue_failed, still calling `queue.push_back({queue[i].name + "-retry", ...})`. Remaining issue?
A. None: indexes are never invalidated
B. queue[i] inside push_back is UB because push_back already reallocated
C. The loop now also visits the newly added retry tasks, so retries of retries get queued (until retries hit 0)
D. size() is evaluated only once

*Answer:* C. The loop now also visits the newly added retry tasks, so retries of retries get queued (until retries hit 0). Indexing removes the dangling reference, and the argument is built before push_back runs, so there is no UB. But i < queue.size() re-reads the growing size, so new tasks are visited too: a behavior change. Save the original size first.

**Quiz:** Which review comment is about unspecified behavior, not undefined behavior?
A. a[i] = i++; in a C file
B. int8_t x = 200; in a C file, checked later with x > 100
C. while (!ready) {} with a plain bool ready set by another thread
D. printf("%d %d", next(), next()); depending on output order

*Answer:* D. printf("%d %d", next(), next()); depending on output order. Argument evaluation order is unspecified: both calls run, in some order. a[i] = i++ is UB in C; the data race is UB. int8_t x = 200 is an out-of-range conversion to a signed type, which is implementation-defined in C (GCC and Clang wrap it to -56; C++20 defines it as -56), and x > 100 is then false.

## Sources

- [cppreference: Undefined behavior (C++)](https://en.cppreference.com/w/cpp/language/ub)
- [cppreference: Undefined behavior (C)](https://en.cppreference.com/w/c/language/behavior)
- [cppreference: Implicit conversions (C)](https://en.cppreference.com/w/c/language/conversion)
- [cppreference: Arithmetic operators (C)](https://en.cppreference.com/w/c/language/operator_arithmetic)
- [cppreference: ckd_add (C23)](https://en.cppreference.com/w/c/numeric/ckd_add)
- [GCC manual: Integer Overflow Builtins](https://gcc.gnu.org/onlinedocs/gcc/Integer-Overflow-Builtins.html)
- [cppreference: Order of evaluation](https://en.cppreference.com/w/cpp/language/eval_order)
- [cppreference: Union declaration](https://en.cppreference.com/w/cpp/language/union)
- [cppreference: Reference initialization (temporary lifetime)](https://en.cppreference.com/w/cpp/language/reference_initialization)
- [cppreference: Containers library (iterator invalidation)](https://en.cppreference.com/w/cpp/container)
- [C++ draft: [intro.progress] Forward progress](https://eel.is/c++draft/intro.progress)
- [C++ draft: [intro.races] Data races](https://eel.is/c++draft/intro.races)
- [cppreference: Compare named requirement](https://en.cppreference.com/w/cpp/named_req/Compare)
- [Clang: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [libc++: Hardening modes](https://libcxx.llvm.org/Hardening.html)
- [GCC manual: Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [cppreference: restrict type qualifier (C)](https://en.cppreference.com/w/c/language/restrict)
- [cppreference: std::move](https://en.cppreference.com/w/cpp/utility/move)
- [cppreference: Static initialization order fiasco](https://en.cppreference.com/w/cpp/language/siof)
- [cppreference: std::unreachable](https://en.cppreference.com/w/cpp/utility/unreachable)
- [cppreference: std::condition_variable::wait](https://en.cppreference.com/w/cpp/thread/condition_variable/wait)
- [cppreference: strtol (C)](https://en.cppreference.com/w/c/string/byte/strtol)
- [cppreference: memcpy (C)](https://en.cppreference.com/w/c/string/byte/memcpy)
- [clang-tidy: list of checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html)
