# Learn C: pointers, memory and the toolchain

C from the ground up: the core language, how files become a program with make, what pointers store, strings and integer conversions, memory lifetimes, structs, callbacks, files and errors, and debugging.

Systems foundations · Foundation · 12 lessons · about 158 minutes · https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain

Why it matters: C makes sense once you know how a CPU executes instructions and uses memory.

Prerequisites: [How a computer runs a program](https://devdump.katkode.com/courses/study-how-a-computer-runs-a-program.md)

## What you will learn

- Write and run small C programs using its types, operators, control flow, functions and printf formats
- Explain the four toolchain stages, tell compile from link errors, and build multi-file programs with headers and make
- Trace how &, * and pointer arithmetic read and write specific bytes in memory
- Explain array decay and C strings, and why a C function needs a buffer's length passed in
- Predict integer promotions and signed to unsigned conversions, and catch them with warnings
- Manage lifetimes with malloc, realloc and free, and build linked structures from structs
- Write generic code with void * and function pointers, and handle files and errors with return codes and errno
- Recognize undefined behavior and find bugs with warnings, sanitizers, gdb and Valgrind

## Lesson 1: C in one sitting: types, operators, control flow and functions

Every later lesson reads and writes small C programs, so start with the language itself. Here is a complete one:

```
#include <stdio.h>

int main(void) {
    int apples = 7;
    printf("%d apples\n", apples);
    return 0;
}
```

It prints `7 apples`. Every piece of it is explained below.

- `#include <stdio.h>` pastes in the declarations of the standard input/output library (stdio is short for standard input/output), so the compiler knows what `printf` is.
- `int main(void)` defines the function where the program starts. `void` in the parentheses means it takes no arguments, and `int` before the name means it returns an integer.
- `int apples = 7;` declares a variable: a named object of type `int` with the initial value 7. Every statement ends with `;`, and braces `{ }` group statements into a block.
- `return 0;` ends main. The returned value becomes the process's *exit status*, the number the shell shows with `echo $?`: 0 means success, anything else signals failure.
- Comments are written `/* like this */` or `// to the end of the line`.

```
cc apples.c -o apples    # compile and link in one step
./apples
# 7 apples
echo $?                   # exit status of the last command
# 0
```
*cc runs the system's C compiler (clang on macOS, usually gcc on Linux). The next lesson takes this one command apart into its four stages.*

**Types.** The basic ones you will meet constantly:

- `char`: one byte, holding a character code such as `'A'` (65) or a small integer.
- `int`: a whole number. The standard only promises at least 16 bits, but every mainstream desktop and server platform uses 32.
- `long`: a whole number of at least 32 bits (8 bytes on 64-bit Linux and macOS).
- `double`: a floating-point number, for values with a fractional part such as 38.5.
- `bool`: true or false, from `<stdbool.h>` (C23 makes `bool`, `true` and `false` built-in keywords).

A local (non-static) variable declared without an initializer holds an *indeterminate* (garbage) value until you assign one, so initialize as you declare. Lesson 6 covers exact integer widths.

**Operators.** `+ - * /` work as expected, with one trap: when both operands are integers, `/` is *integer division*. Since C99 (the 1999 revision of the C standard) it truncates toward zero, so `7 / 2` is 3 and `-7 / 2` is -3. `%` gives the remainder, chosen so that `(a/b)*b + a%b` equals `a`: `7 % 2` is 1 and `-7 % 2` is -1. If either operand is a `double`, you get real division: `7.0 / 2` is 3.5.

`x += 3` is short for `x = x + 3` (likewise `-=`, `*=`, `/=`). `x++` adds 1 to x; used inside a larger expression, `x++` yields the old value and `++x` the new one, so after `int y = x++;` y holds what x was before.

**Quiz:** `int a = -7, b = 2;` What are `a / b` and `a % b` in C99 and later?
A. -4 and 1
B. -3.5 and 0
C. -3 and 1
D. -3 and -1

*Answer:* D. -3 and -1. Both operands are int, so this is integer division, which truncates toward zero: -3.5 becomes -3, not -4. The remainder must satisfy (a/b)*b + a%b == a, that is -6 + a%b == -7, so a%b is -1. The remainder takes the sign of the left operand.

**Truth and logic.** C has no separate true/false in conditions: any nonzero value counts as true and 0 as false. Comparisons such as `a < b` and `a == b` produce the int 1 or 0. So `if (n)` means `if (n != 0)`, and `!p` is 1 exactly when p is 0; later lessons use `if (!p)` to test for a null pointer.

`&&` (and), `||` (or) and `!` (not) are *logical* operators. They *short-circuit*: in `a && b`, b is not evaluated at all if a is false. `&`, `|`, `^` and `~` are *bitwise*: they combine each pair of bits, so `6 & 3` is 2 (binary 110 and 011 share only 010) while `6 && 3` is 1. The *ternary* operator `c ? x : y` is an expression worth x if c is true, otherwise y.

```
#include <stdio.h>
int main(void) {
    printf("%d %d %d %d\n", 7 / 2, -7 / 2, 7 % 2, -7 % 2);
    int x = 5;
    x += 3;  x *= 2;
    int y = x++;            /* y gets the old value */
    printf("x=%d y=%d\n", x, y);
    printf("%s\n", x > 10 ? "big" : "small");
    int n = 2;
    switch (n) {
    case 1: printf("one\n");
    case 2: printf("two\n");
    case 3: printf("three\n"); break;
    default: printf("other\n");
    }
    for (int i = 0; i < 3; i++) printf("for %d\n", i);
    int k = 3;
    while (k > 0) k--;      /* test first, then run the body */
    do { k++; } while (k < 2);  /* body runs at least once */
    printf("k=%d\n", k);
    return 3;
}
/* Output:
3 -3 1 -1
x=17 y=16
big
two
three
for 0
for 1
for 2
k=2
and the exit status (echo $?) is 3 */
```
*Real output, built with clang -Wall -Wextra (flags that turn on the common and extra compiler warnings). x goes 5, 8, 16, then x++ stores 17 after handing the old 16 to y.*

**Control flow.** `if (cond) { ... } else { ... }` picks a branch. `for (init; cond; step) body` runs init once, then repeats: test cond, run body, run step. `while (cond) body` tests before each pass, and `do body while (cond);` tests after, so its body runs at least once. `break` leaves the innermost loop or switch, and `continue` skips to the next pass.

`switch (n)` jumps to the `case` label equal to n, or to `default`. The labels are only jump targets: after a match, execution *falls through* into the following cases until a `break`. That is why n = 2 above printed both two and three.

**Functions.** `int square(int n) { return n * n; }` is a *definition*: return type, name, parameters and a body. A function must be declared before it is called; a *prototype* such as `int square(int n);` declares it without a body, so its definition can come later or live in another file. Arguments are passed *by value*: the function receives copies, so assigning to n inside square cannot change the caller's variable (lesson 4 shows how pointers get around this). A function that returns nothing has return type `void`.

**printf formats.** The first argument is a format string; each `%` conversion consumes the next argument and must match its type:

- `%d` int, `%ld` long, `%zu` size_t (the unsigned type that `sizeof` produces), `%u` unsigned int
- `%f` double, `%c` char, `%s` string, `%p` pointer (passed as `void *`), `%%` a literal percent sign

A mismatch is not a type error the language catches: cppreference states that if an argument is not the correct type for its conversion, the behavior is undefined. Clang does warn (`format specifies type 'int' but the argument has type 'double'`); built anyway, `printf("%d\n", 38.5)` printed 0 in one run.

```
#include <stdio.h>

int square(int n);              /* prototype: declared before use */

int main(void) {
    int sq[10];
    int sum = 0;
    for (int i = 0; i < 10; i++) {
        sq[i] = square(i + 1);
        sum += sq[i];
    }
    double avg = (double)sum / 10;
    printf("sum=%d avg=%f int avg=%d\n", sum, avg, sum / 10);
    printf("size of sq: %zu bytes\n", sizeof sq);
    return 0;
}

int square(int n) { return n * n; }
```
*The worked example: fill an array with the first 10 squares, then print their sum and average. `int sq[10]` declares an array of 10 ints, indexed sq[0] to sq[9] (lesson 5 explains arrays fully).*

**Animation: Filling the array of squares, one loop pass at a time**
1. Declarations first: sq is an array of 10 ints, not yet filled, and sum starts at 0.
2. First pass: i is 0, so square(1) runs and returns 1. sq[0] = 1 and sum += 1 makes sum 1.
3. i++ makes i 1. The condition i < 10 still holds, so the body runs again: sq[1] = 4, sum = 5.
4. Third pass: sq[2] = 9, sum = 14. Each pass adds the next square.
5. Last pass: i is 9, sq[9] = 100, sum = 385. Then i becomes 10, i < 10 is false, and the loop ends.
6. (double)sum converts 385 to 385.0 before dividing, so avg is 38.5. The plain int division sum / 10 drops the fraction and gives 38.
7. printf fills each % slot with the next argument. %f prints a double with 6 decimals by default. sizeof sq is 10 ints x 4 bytes.

> **warn:** `sum / 10` with an int sum is integer division: 38, not 38.5. Convert one operand first, `(double)sum / 10`. A *cast* `(type)expr` converts a value to the named type.

> **key:** C is small: a handful of types, operators that work on bits and integers as directly as the CPU does, and `if`, `for`, `while`, `switch` and functions. What makes it hard is not syntax but the rules for memory, which the rest of this course is about.

**Quiz:** What does this print?
```
int n = 2;
switch (n) {
case 1: printf("one ");
case 2: printf("two ");
case 3: printf("three "); break;
default: printf("other ");
}
```
A. two three
B. two
C. one two three
D. two three other

*Answer:* A. two three. switch jumps to case 2, then falls through into case 3 because nothing stops it, and the break after three leaves the switch before default. Forgetting break is a classic bug; when fallthrough is intended, write a comment saying so.

## Lesson 2: From main.c to a running program: the four toolchain stages

Recall from the prerequisite: `gcc` turns C source into a program in four stages, **preprocessing, compilation proper, assembly and linking**, and three flags stop early: `gcc -E main.c` prints the preprocessed C, `-S` writes assembly to main.s, and `-c` writes the object file main.o. Clang, the other widely used C compiler (the default on macOS), accepts the same flags.

This lesson zooms in on what matters once a program has more than one .c file: what each stage can see, and why a missing function is reported by the linker rather than the compiler. Every error message comes from one stage, and knowing which tells you what to fix.

```
/* square.h */
#define SQUARE(x) ((x) * (x))
int area(int w, int h);      /* a declaration: no body */

/* area.c */
int area(int w, int h) { return w * h; }   /* the definition */

/* main.c */
#include <stdio.h>
#include "square.h"
int main(void) {
    printf("%d %d\n", SQUARE(3), area(2, 5));   /* prints 9 10 */
    return 0;
}
```
*Three files. `#define` makes SQUARE a *macro*: a name the preprocessor replaces with its body text, putting the argument text wherever x appears. The header only promises that area exists; area.c actually provides it.*

**Animation: One source file's trip from main.c to an executable**
1. Inputs: main.c, which you wrote, and square.h, a header it includes. Nothing here is machine code yet; it is all text.
2. Stage 1, preprocessing: #include pastes square.h into the text and macros such as SQUARE(3) are expanded. The result, main.i, is plain C with no directives left, only # line markers recording which file each line came from.
3. Stage 2, compilation proper: the compiler type-checks main.i and translates it into assembly for one CPU (main.s). Syntax and type errors stop the build here.
4. Stage 3, assembly: main.s becomes main.o, an object file with machine code plus a symbol table: the function and global names it defines or uses. It defines main but only refers to area and printf, so nm (a tool that lists symbols) marks them U, undefined.
5. Stage 4, linking: the linker takes main.o, area.o (compiled separately from area.c) and the C library, matches each undefined symbol to a definition, and writes the executable.
6. Forget area.o on the command line and stages 1 to 3 still succeed. Only the linker notices that nobody defines area: "undefined reference to area" is a link error, not a compile error.

After `gcc -E main.c`, the call in `main` reads `printf("%d %d\n", ((3) * (3)), area(2, 5));`. The preprocessor is pure text substitution: it knows nothing about types or values. The header's declaration of `area` is pasted in too, which is all the compiler needs to type-check the call.

Each `.c` file is compiled on its own as a *translation unit*: the source file plus everything it includes. When compiling `main.c`, the compiler never sees `area.c`. It emits a call to a symbol named `area` and leaves the address blank for the linker to fill in.

This rests on the difference between a *declaration* and a *definition*. A declaration tells the compiler a name and its type, such as `int area(int w, int h);`. A definition also creates the thing; for a function, that means its body. A name may be declared many times: every file that includes square.h declares area. But the C standard requires that a program contain exactly one external definition of each function or global variable it uses. Zero definitions is the undefined-reference error below; two is a duplicate-symbol error, which the next lesson shows.

```
gcc -c main.c          # makes main.o
gcc -c area.c          # makes area.o
nm main.o
#                  U area      (used here, defined elsewhere)
# 0000000000000000 T main      (defined here; T means code)
#                  U printf
gcc main.o -o app      # link error: area is never defined
gcc main.o area.o -o app && ./app
# 9 10
```
*nm lists an object file's symbols. Checked with clang on macOS, which also prefixes each name with an underscore; GNU ld on Linux reports the failure as an undefined reference to area.*

**Predict:** Suppose the header instead said `#define SQUARE(x) x * x` (no parentheses). What does `SQUARE(1 + 2)` evaluate to?

*Answer:* **5**, not 9. The preprocessor pastes the argument text unchanged, so the compiler sees `1 + 2 * 1 + 2`, and multiplication binds tighter than addition. That is why macro bodies wrap every parameter, and the whole expression, in parentheses, and why many C programmers prefer small `static inline` functions: real functions whose body the compiler may copy into each call site (inlining), so they cost about as little as a macro but evaluate their argument once with normal C rules.

> **warn:** A header declaring a function is not the same as the function existing. `#include` only pastes a promise into your file. If the definition lives in `area.c` (or a library), it must also reach the linker, or the build fails at link time with an undefined symbol error even though every file compiled cleanly.

> **key:** Compile each `.c` file separately into a `.o`, then link them. The preprocessor pastes text, the compiler checks one translation unit at a time, and the linker joins units together by symbol name.

**Quiz:** Your build fails with an undefined reference to `area`. `main.c` already has `#include "square.h"`, which declares `area`. What is the most likely fix?
A. Add another #include "square.h" to area.c
B. Pass area.c (or area.o) to the link command
C. Compile main.c with -O2 so the call is inlined
D. Add the -E flag so the macro is expanded

*Answer:* B. Pass area.c (or area.o) to the link command. This message comes from the linker: main.o refers to the symbol area but no object file or library on the command line defines it. Headers only declare. -O2 (optimization level 2) cannot help: the compiler can only inline a body it can see, and main.c never sees area.c. The fix is to give the linker the definition, for example `gcc main.c area.c -o app`.

**Quiz:** What does `gcc -c main.c` produce?
A. An executable called a.out
B. Preprocessed C text on standard output
C. An object file main.o with unresolved references to area and printf
D. Assembly code in main.s

*Answer:* C. An object file main.o with unresolved references to area and printf. -c stops after the assembler: the result is an object file. It is not runnable because the linker has not yet resolved area and printf. -E gives preprocessed text and -S gives assembly.

## Lesson 3: Multi-file C: headers, include guards, static, extern and make

The last lesson's program shared one function between files. Real programs also share variables, keep private helpers, and rebuild with one command instead of a list of `gcc` lines. Take a small change: area.c should count how many times `area` is called, and main.c should print that count. Where does the counter live, and how does main.c refer to it?

Variables follow the same declaration and definition rule as functions:

- `int area_calls = 0;` at file scope (outside any function) is a *definition*: it creates the object. It goes in exactly one .c file.
- `extern int area_calls;` is only a *declaration*: it says an int with that name exists somewhere. It goes in the header, so every file that includes it can use the variable.

Both names have *external linkage*: the same name in every translation unit refers to the same object, and the linker connects them. The opposite is `static` at file scope, which gives *internal linkage*: the name is private to its own .c file, invisible to the linker, so two files can each have a helper called `checked` without clashing. (Inside a function, `static` means something else: a local that keeps its value between calls, lesson 7.)

```
/* square.h */
#ifndef SQUARE_H
#define SQUARE_H
#define SQUARE(x) ((x) * (x))
int area(int w, int h);     /* function declaration */
extern int area_calls;      /* variable declaration */
#endif

/* area.c */
#include "square.h"
int area_calls = 0;                       /* the one definition */
static int checked(int v) { return v < 0 ? 0 : v; }   /* private */
int area(int w, int h) {
    area_calls++;
    return checked(w) * checked(h);
}

/* main.c */
#include <stdio.h>
#include "square.h"
int main(void) {
    printf("%d %d\n", SQUARE(3), area(2, 5));
    printf("area called %d time(s)\n", area_calls);
    return 0;
}
/* Output:
9 10
area called 1 time(s) */
```
*The same three files as before, grown: a shared counter, a private helper and an include guard (the #ifndef lines, explained below).*

```
nm area.o
# 0000000000000000 T _area
# 0000000000000050 t _checked
# (plus area_calls and a few compiler-internal labels)
```
*Real nm output on macOS, trimmed. Uppercase T marks a global symbol in the code section; lowercase t marks a local one. static made checked local, so no other file can link to it.*

**Predict:** Suppose the header instead said `int count = 0;` (a definition, not `extern int count;`), and two .c files include it. Each compiles cleanly. What happens at link time?

*Answer:* **A link error.** Each translation unit gets its own definition, and the linker refuses two. Clang on macOS reported `duplicate symbol '_count' in: b.o a.o`; GNU ld (Linux) reported a multiple definition of `count`, first defined in a.o. The C standard requires exactly one external definition for a name that is used, so the header holds the `extern` declaration and one .c file holds the definition.

**Include guards.** `#include` pastes text, so a header can arrive twice: if geom.h and solid.h both include sq.h, and main.c includes both, main.c contains sq.h twice. Repeated declarations are harmless, but repeated *definitions* are errors, for example a `static inline` function body, or a struct definition (lesson 8; C23 accepts an identical repeat, earlier standards reject it).

The guard `#ifndef SQUARE_H` / `#define SQUARE_H` / ... / `#endif` fixes this. `#ifndef` means 'if this macro is not defined'. The first time, SQUARE_H is undefined, so the preprocessor keeps the body and defines the macro. The second time it is defined, so the whole body is skipped. The macro name only has to be unique per header.

```
/* sq.h, no guard */
static inline int sq(int x) { return x * x; }
/* geom.h and solid.h both #include "sq.h"; main.c includes both */

cc -c m.c
# In file included from ./solid.h:1:
# ./sq.h:1:19: error: redefinition of 'sq'
# ./sq.h:1:19: note: previous definition is here
```
*Real clang output. With a guard around sq.h, the second copy disappears in the preprocessor and m.c compiles.*

**make.** Typing every compile command by hand stops scaling, and recompiling everything on each change is slow. `make` reads a file named `Makefile` of rules:

```
target: prerequisites
<tab>recipe
```

The recipe lines must start with a tab character, not spaces. The POSIX standard for make specifies that it uses the modification times of files to decide whether a target is out of date: a target is rebuilt if it does not exist or any prerequisite is newer than it, after first bringing the prerequisites themselves up to date. `CC` and `CFLAGS` are variables, written `$(CC)` when used.

```
CC = cc
CFLAGS = -Wall -Wextra -g

app: main.o area.o
	$(CC) main.o area.o -o app

main.o: main.c square.h
	$(CC) $(CFLAGS) -c main.c

area.o: area.c square.h
	$(CC) $(CFLAGS) -c area.c

clean:
	rm -f app main.o area.o
```
*A complete Makefile for the three files. `make` builds the first target (app); `make clean` deletes the build outputs.*

**Animation: What make rebuilds after each change**
1. The Makefile as a graph: each arrow points from a prerequisite to the target built from it. app needs main.o and area.o; each .o needs its .c file and square.h.
2. First make: no .o files exist yet, so make runs all three recipes: compile main.c, compile area.c, then link app.
3. make again with no edits: every target is newer than its prerequisites, so make prints that app is up to date and runs nothing.
4. Edit (or just touch) area.c: it is now newer than area.o. make recompiles area.c only, then relinks app because area.o changed. main.o is untouched.
5. Edit square.h: both object files list it, so both recompile and app relinks. This is why headers belong in the prerequisite lists.
6. The bug: if the rule says main.o: main.c and forgets square.h, editing the header rebuilds only area.o. main.o keeps the old macro, and app silently mixes old and new code.

```
make
# cc -Wall -Wextra -g -c main.c
# cc -Wall -Wextra -g -c area.c
# cc main.o area.o -o app
make
# make: `app' is up to date.
touch area.c          # update the file's modification time
make
# cc -Wall -Wextra -g -c area.c
# cc main.o area.o -o app
```
*Real output from GNU make. Only the target whose prerequisite changed, and the targets that depend on it, are rebuilt.*

> **warn:** A missing header in a prerequisite list gives silent stale builds. With `main.o: main.c` only, changing SQUARE to a cube in square.h rebuilt area.o alone, and app still printed 9 instead of 27. List every header, or let the compiler do it: `-MMD` makes GCC and Clang write a .d file of each source's user-header dependencies for the Makefile to include.

**Static libraries.** `ar rcs libarea.a area.o` bundles object files into an *archive*, a static library. Link against it with `cc main.o -L. -larea -o app`: `-L.` adds the current directory to the linker's search path, and `-larea` means 'find libarea.a' (the `lib` prefix and suffix are implied). The GCC manual notes that if a shared library (libarea.so on Linux, libarea.dylib on macOS) is also found, the linker prefers it unless `-static` is given, and that the position of `-l` on the command line matters: put it after the object files that use the library.

> **key:** Headers hold declarations (`extern` variables, prototypes) behind an include guard; exactly one .c file holds each definition; `static` keeps helpers private. A Makefile lists what each file depends on, and make rebuilds only what is older than its inputs.

**Quiz:** With the Makefile above, you edit only area.c and run make. What does make do?
A. Recompiles area.c, then relinks app
B. Recompiles main.c and area.c, then relinks app
C. Only relinks app
D. Nothing, because app already exists

*Answer:* A. Recompiles area.c, then relinks app. area.o depends on area.c, which is now newer, so area.o is rebuilt. app depends on area.o, which just changed, so app is relinked. main.o's prerequisites (main.c, square.h) did not change, so main.c is not recompiled.

**Quiz:** util.c defines `static int helper(void) { ... }`. main.c declares `int helper(void);` and calls it. What happens?
A. It builds and runs, because the prototype matches
B. Compile error in util.c
C. Compile error in main.c, because helper is static
D. Link error: no definition of helper is visible to main.o

*Answer:* D. Link error: no definition of helper is visible to main.o. Each file compiles: main.c only needs the declaration. But static gives util.c's helper internal linkage, so it is not exported to the linker, and main.o's reference to helper finds no definition. Clang on macOS reported `Undefined symbols ... "_helper", referenced from: _main in m.o`.

## Lesson 4: Addresses and pointers: what int *p actually stores

Recall from the prerequisite: memory is a huge array of bytes, each with a numeric address. In C, every variable names an *object*, which the standard defines as a region of data storage. The object's address is the address of its first byte, and its *type* says how many bytes it spans and how to read them.

Two operators connect the two views. `&x` gives the address of the object `x`. If `p` holds an address, `*p` (dereference) means 'the object at that address'.

Sizes are set by the platform, not by the language. Measured with `sizeof` (an operator that gives the size in bytes of a type or object, as a value of `size_t`, the unsigned integer type C uses for sizes) on 64-bit macOS (clang, arm64), which matches 64-bit Linux on x86-64: `char` 1 byte, `int` 4, `long` 8, `double` 8, and **every object pointer 8**, whatever it points to. A pointer's *type* (`int *`, `char *`) does not change its size. It tells the compiler how many bytes `*p` reads or writes and how to interpret them.

Recall from the prerequisite: when a value spans several bytes, the CPU fixes their order. x86-64 and arm64 are *little-endian*: the least significant byte goes at the lowest address, so the int 42 (hex 0x0000002a) is stored as the bytes 2a 00 00 00. *Big-endian* machines store the most significant byte first. The figure below relies on this; the later course on memory layout covers byte order in depth.

**Animation: Bytes in memory: an int, then a pointer to it**
1. Simplified, made-up addresses. Memory is a long run of numbered bytes. Before anything runs, the bytes the compiler set aside for x and p hold leftover garbage.
2. int x = 42; writes 4 bytes starting at 0x1000. 42 is 0x2a. On little-endian CPUs (x86-64 and arm64) the lowest byte is stored first.
3. int *p = &x; stores the address 0x1000 in p's own 8 bytes at 0x1008. A pointer is just an object whose value is an address. Here &x means 'the address of x'.
4. `*p = 7;` follows p: read the address 0x1000 out of p, then write an int there. Because p has type `int *`, exactly 4 bytes are written. x is now 7 although the statement never named x.

Why do pointers exist at all? Because C passes every function argument **by value**: the function gets a copy. A function that receives an `int` can change its copy but never the caller's variable. Hand it the variable's address instead, and it can reach back into the caller's memory. The classic example is `swap`.

**Animation: swap: changing the caller's variables through pointers**
1. main creates two ints. Suppose (made-up addresses) x lives at 0x1000 and y at 0x1004.
2. C passes every argument by value. Here the values copied into swap are the addresses &x and &y, so a and b are new pointer variables holding 0x1000 and 0x1004.
3. t = *a reads the int that a points to, which is x.
4. `*a = *b` copies y's value into x, through the pointers.
5. `*b = t` finishes the swap. When swap returns, a, b and t disappear, but the writes went to main's x and y.
6. Back in main the values really are swapped.

**Predict:** Rewrite swap as `void swap(int a, int b) { int t = a; a = b; b = t; }` and call `swap(x, y)` with x = 1, y = 2. What does main print?

*Answer:* **1 2**. The function swapped its own copies, which vanished when it returned. Nothing it did could touch main's x and y because it never knew where they lived. This is the single most common reason a C function takes a pointer parameter: to modify, or avoid copying, the caller's object.

```
int x = 5;
int *p = &x;     /* p holds x's address           */
int **pp = &p;   /* pp holds p's address          */
**pp = 9;        /* *pp is p, **pp is x: x is now 9 */

int *a, b;       /* careful: a is int *, b is plain int */
int *q = NULL;   /* null pointer: points to no object  */
```
*The star binds to each declarator (each name being declared), not to the type: in `int *a, b;` only a is a pointer and b is a plain int, so write one declaration per line. NULL gives a null pointer: a value guaranteed to compare unequal to the address of every object, so it means 'points nowhere'.*

> **warn:** A null pointer or an uninitialized pointer does not point to any object, and dereferencing it is *undefined behavior*: the C standard places no requirements on what happens. Often you get a crash (a segmentation fault on Linux: the process touched an address with no memory mapped there, so the operating system kills it), but the compiler is allowed to assume it never happens, so do not rely on a crash to tell you.

> **key:** A pointer is a variable whose value is an address. `&` takes an address, `*` follows one, and the pointer's type decides how many bytes are read or written at that address.

**Quiz:** Given `int x = 5; int *p = &x; int **pp = &p; **pp = 9;`, what is the value of x?
A. 5, because only pp was assigned
B. It is undefined behavior
C. 9
D. The address of p

*Answer:* C. 9. `*pp` is the object pp points to, which is p. `**pp` follows p one more step, reaching x. Assigning 9 through it writes into x. All of this is well defined because every pointer points to a live object of the right type.

**Quiz:** On a 64-bit Linux or macOS machine, `char *c;` What are `sizeof c` and `sizeof *c`?
A. 1 and 1
B. 8 and 8
C. 8 and 1
D. 1 and 8

*Answer:* C. 8 and 1. c is a pointer, and object pointers are 8 bytes on these platforms. *c is the char it would point to, which is 1 byte by definition. sizeof only looks at types, so it is fine to apply it even though c is uninitialized.

## Lesson 5: Arrays, pointer arithmetic and strings

An array in C is a fixed number of elements of one type stored *contiguously*: element i starts exactly i element-sizes after element 0. That layout is what makes indexing cheap, one multiply and one add, and it is also why C can hand you an array as a bare pointer.

Two rules from the standard explain almost everything:

1. **Decay.** An expression of array type is converted to a pointer to its first element, *except* when it is the operand of `sizeof`, the operand of unary `&`, or a string literal (text in double quotes, such as `"hi"`) used to initialize an array.
2. **Subscripting is pointer arithmetic.** `E1[E2]` is defined to be identical to `*((E1) + (E2))`, that is, to index E1 by E2, add E2 to E1 and follow the resulting pointer. Adding n to a pointer moves it n *elements*, not n bytes.

$$
\text{address}(p + n) = \text{address}(p) + n \times \texttt{sizeof}(\ast p)
$$
*In words: the address of p + n is the address of p plus n times the size of the element p points to. For `int *p` with 4-byte ints: p + 2 is 8 bytes past p. For `char *` it would be 2 bytes.*

**Animation: int a[5]: pointer arithmetic counts elements, not bytes**
1. int a[5] = {10, 20, 30, 40, 50}; five ints back to back, 4 bytes each (made-up start address 0x1000). Slot 5 is not part of the array; it is shown only to mark where the array ends.
2. int *q = a; In most expressions an array name converts ('decays') to a pointer to its first element, so q holds 0x1000, the address of a[0].
3. q + 2 is 0x1008, not 0x1002: adding n to an `int *` moves n ints, that is n x 4 bytes. So `*(q + 2)` is 30, and `a[2]` is literally defined as `*(a + 2)`.
4. int *r = &a[3]; r - q is 3, the number of elements between them, not 12 bytes. That difference has type ptrdiff_t, a signed integer type from stddef.h made to hold pointer differences.
5. a + 5 points one past the last element (0x1014). The standard allows you to form and compare this pointer, which is how loops like it != a + 5 stop. You may not dereference it.
6. Reading a[5] does dereference it: undefined behavior. Nothing checks the bound at run time; the CPU just reads whatever bytes sit at 0x1014, which belong to some other object or to nothing.

**Predict:** main declares `int a[5];` and prints `sizeof a`, then passes a to `void f(int a[])`, which also prints `sizeof a`. What are the two numbers on a 64-bit machine?

*Answer:* **20 and 8.** In main, a is a real array of five 4-byte ints. A parameter written `int a[]` is adjusted to `int *a`, so inside f, `sizeof a` is the size of a pointer. The array's length did not travel with it. Clang even warns: `sizeof on array function parameter will return size of 'int *' instead of 'int[]'`. That is why C APIs pass a length next to every buffer, like `f(a, 5)`.

A *string* in C is not a separate type. It is an array of `char` holding the characters followed by a byte with value 0 (written `'\0'`), which the compiler appends to every string literal. Functions like `strlen` and `printf("%s")` simply walk forward until they find that zero.

So `char s[] = "hi";` occupies 3 bytes: `sizeof s` is 3 while `strlen(s)` is 2. And `const char *t = "hello";` is a pointer (`const` means the chars may not be changed through t; the compiler rejects such writes): `sizeof t` is 8 while `strlen(t)` is 5.

**Predict:** Two lines that look alike: `char s[] = "hello"; s[0] = 'H';` and `char *t = "hello"; t[0] = 'H';`. Printing each afterwards, what happens?

*Answer:* s prints **Hello**: `char s[]` is an array initialized with a copy of the literal's characters, and the array is yours to change. t points at the **string literal itself**, and modifying a string literal is undefined behavior; cppreference notes literals may be placed in read-only memory. Built with clang on arm64 macOS, `-Wall -Wextra` gave no warning and the process was killed at the write to t (exit status 138, a bus error signal), so t was never printed. Declare such pointers `const char *t`, and clang then rejects the write: `read-only variable is not assignable`.

**Animation: A C string is bytes ending in 0, and nothing stops an overflow**
1. Simplified layout: suppose the compiler placed char name[4] at 0x2000 and char code[4] = "OK" right after it. code holds 'O', 'K' and the terminating zero byte that ends every C string.
2. strcpy(name, "hello") copies until it has copied the zero byte: 6 bytes into a 4-byte array. strcpy is never told how big name is, so it keeps writing.
3. Now printing code gives "o" instead of "OK": a variable the code never touched has changed. This is undefined behavior; with other layouts the same bug can corrupt a return address instead.
4. The fix: tell the copy how big the destination is. snprintf(name, sizeof name, "%s", "hello") writes at most 3 characters plus the zero byte, so name is "hel" and code is untouched.

**Bounded copies.** `snprintf(buf, size, format, ...)` formats like printf (lesson 1) but into `buf`: it writes at most `size - 1` characters and always ends them with a zero byte (when size is not 0). Its return value is the length the full result *would* have had, so truncation is easy to detect: `snprintf(name, sizeof name, "%s", "hello")` with a 4-byte name stores "hel" and returns 5, and `n >= sizeof name` means the output was cut.

Beware `strncpy`, which looks like the safe strcpy but is not: if the source is at least as long as the count, it copies exactly count characters and writes **no** terminating zero byte. After `strncpy(d, "hello", 4)`, d holds h e l l and no terminator, so printing it reads past the end.

> **warn:** Off by one is the classic C bug: `for (int i = 0; i <= n; i++) a[i] = 0;` writes a[n], one element past the end. The loop condition for an n-element array is `i < n`. Neither the compiler nor the CPU checks array bounds for you.

> **key:** A pointer does not know how many elements it points to. Whoever passes a buffer must also pass its length (or rely on a terminator such as the zero byte), and every write must be checked against that length.

**Quiz:** `int a[4] = {1, 2, 3, 4}; int *p = a + 1;` What is `p[2]`?
A. 3
B. 4
C. Undefined, p[2] is past the end
D. The address of a[3]

*Answer:* B. 4. p[2] means *(p + 2). p points to a[1], so p + 2 points to a[3], which holds 4. It stays in bounds: the last valid element is a[3].

**Quiz:** A function `void clear(char *buf)` does `memset(buf, 0, sizeof buf);` (memset sets that many bytes to 0) and callers pass a `char buf[256]`. What goes wrong?
A. Nothing, sizeof buf is 256
B. It clears only 8 bytes, because buf is a pointer inside the function
C. It clears 257 bytes including the terminator
D. It fails to compile because arrays cannot be passed

*Answer:* B. It clears only 8 bytes, because buf is a pointer inside the function. Inside clear, buf is a `char *`, so `sizeof buf` is the pointer size (8 on 64-bit platforms), not 256. The array's size is lost at the call. The fix is `void clear(char *buf, size_t n)` and `memset(buf, 0, n)`.

**Quiz:** `char a[] = "cat", b[] = "cat";` Does `if (a == b)` take the branch?
A. Yes, the two strings hold the same characters
B. It does not compile
C. Only if the compiler merges identical strings
D. No: == compares the addresses of two different arrays; use strcmp(a, b) == 0

*Answer:* D. No: == compares the addresses of two different arrays; use strcmp(a, b) == 0. Both arrays decay to pointers to their first elements, and two distinct arrays never share an address, so the comparison is false; clang even warns `array comparison always evaluates to false`. strcmp compares the characters and returns 0 when they match.

## Lesson 6: Integer types and conversions: where -1 > 0u

A puzzle to start: `if (-1 < 0u) puts("less");` prints nothing. The `u` suffix makes 0 an `unsigned int`, and comparing a signed int with an unsigned one converts the -1 to unsigned first. Most real integer bugs in C come from conversions like this one that happen silently, so this lesson lays out the rules.

**Widths are set by the platform.** The standard sets only minimums: `int` at least 16 bits, `long` at least 32. Platforms pick a *data model*. 64-bit Linux and macOS use LP64 (long and pointers 64-bit, int 32-bit); 64-bit Windows uses LLP64, where `long` stays 32-bit. Checked with cross-compilers: `sizeof(long)` is 8 for x86-64 Linux and 4 for 64-bit Windows.

When the width matters, include `<stdint.h>`: `int32_t`, `uint8_t`, `int64_t` and friends have exactly that many bits. `size_t` (from lesson 4) is the unsigned type of `sizeof` and of object sizes; use it for lengths and indexes, printed with `%zu`.

**Two's complement.** Recall from the prerequisite that signed integers are stored in *two's complement*: the top bit counts as minus 2 to the power (width - 1) instead of plus. In 8 bits, 11111111 is -128 + 127 = -1. Older standards also allowed other representations, but cppreference notes that all popular data models use two's complement and that C23 made it the only one allowed. The same bit pattern therefore means different numbers to signed and unsigned readers, which the figure shows.

**Animation: Same bits, different values: signed, unsigned and promotion**
1. int8_t m = -1; In two's complement, -1 is every bit set. Read as signed 8-bit, 11111111 means -1.
2. (uint8_t)m: the bits stay the same, but an unsigned reader gives the top bit weight +128 instead of -128. The value is 255. The 32-bit version of this is (unsigned)-1, which is 4294967295.
3. unsigned char c = 200; is 11001000. Stored into a signed char instead, the same pattern reads as -56: this out-of-range conversion is implementation-defined, and clang gave -56, the same bits read as signed.
4. c + c: integer promotion first converts each unsigned char to int, so the sum is computed in int. 400 needs 9 bits and fits easily: the result is 400, not 144.
5. unsigned char d = c + c; narrows the int back to 8 bits. For an unsigned target the value is taken modulo 256, which keeps the low 8 bits: 10010000, that is 144.

Two rules produce every surprise in this lesson:

1. **Integer promotions.** Before arithmetic, any type narrower than `int` (`char`, `short`, `unsigned char`, `bool`) is converted to `int`. So `c + c` with `unsigned char c = 200` is computed in int and equals 400.
2. **Usual arithmetic conversions.** When a binary operator such as `+` or `<` gets two different integer types, both are converted to a common type. Roughly: the narrower type converts to the wider one, and if a signed and an unsigned type of the same width meet, the signed value converts to unsigned.

Converting an integer to an unsigned type always takes the value modulo 2 to the width, so -1 becomes UINT_MAX (4294967295 for 32 bits). Converting an out-of-range value to a *signed* type is implementation-defined: each compiler documents what it does.

```
#include <stdio.h>
#include <stdint.h>
#include <limits.h>

int main(void) {
    printf("-1 < 0u is %d\n", -1 < 0u);
    printf("(unsigned)-1 = %u, UINT_MAX = %u\n", (unsigned)-1, UINT_MAX);
    unsigned char c = 200;
    printf("c + c = %d\n", c + c);
    unsigned char d = c + c;
    printf("d = %d\n", d);
    signed char s = 200;          /* clang warns: changes value to -56 */
    printf("s = %d\n", s);
    int8_t m = -1;
    printf("as uint8_t: %d\n", (uint8_t)m);
    return 0;
}
/* Output:
-1 < 0u is 0
(unsigned)-1 = 4294967295, UINT_MAX = 4294967295
c + c = 400
d = 144
s = -56
as uint8_t: 255 */
```
*Real output (clang, arm64). `-1 < 0u` is evaluated as 4294967295 < 0, which is false.*

**Predict:** This function should print an array backwards. With n = 3, what happens?
```
for (size_t i = n - 1; i >= 0; i--)
    printf("%d\n", a[i]);
```

*Answer:* **It never stops.** `i >= 0` is always true for an unsigned type. After i = 0, `i--` wraps to the largest size_t value; a test build that printed i showed `2, 1, 0, 18446744073709551615, ...`. Here it would then read a[18446744073709551615], undefined behavior. One fix counts down with the test before the body:
```
for (size_t i = n; i-- > 0; )
```
which printed 3 2 1 for {1, 2, 3}.

**Let the compiler catch them.** These warnings exist for exactly these bugs:

- `-Wsign-compare` (enabled by `-Wextra` in C) warns when a comparison mixes signed and unsigned operands.
- GCC's `-Wtype-limits` (also in `-Wextra`) warns when an unsigned value is compared against zero with `<` or `>=`. Clang did not flag the loop above under `-Wall -Wextra`; it needs `-Wtautological-unsigned-zero-compare`.
- `-Wconversion` warns about implicit conversions that may change a value, such as storing an int into a char.

The overflow of *signed* arithmetic is a different matter: it is undefined behavior, covered in lesson 11.

```
clang -Wall -Wextra -Wtautological-unsigned-zero-compare -c loop.c
# loop.c:3:30: warning: result of comparison of unsigned expression >= 0
#   is always true [-Wtautological-unsigned-zero-compare]
# loop.c:9:18: warning: comparison of integers of different signs:
#   'const int' and 'unsigned int' [-Wsign-compare]
```
*Real warnings for the backwards loop and for `if (a[i] < limit)` with an int element and an unsigned limit.*

> **warn:** Never compare a signed value with an unsigned one without thinking about negatives. `if (len < cap)` with `int len = -1` and `size_t cap = 16` is false on LP64 systems: len converts to a huge size_t. Keep lengths and indexes in size_t throughout, or check for negatives before comparing.

> **key:** Narrow types promote to int before arithmetic; mixed signed and unsigned operands usually become unsigned; conversion to unsigned wraps modulo 2 to the width. Compile with `-Wall -Wextra` and read every sign warning.

**Quiz:** `unsigned char a = 250, b = 10; int s = a + b;` What is s?
A. 260
B. 4
C. Undefined behavior, because the sum overflows unsigned char
D. -6

*Answer:* A. 260. Integer promotion converts a and b to int before adding, so the sum is computed as int and 260 fits. It would become 4 only if stored back into an unsigned char (260 modulo 256).

**Quiz:** On 64-bit Linux, `int len = -1; size_t cap = 16;` Is `len < cap` true?
A. Yes, because -1 is less than 16
B. It does not compile
C. No, because len converts to a huge unsigned value
D. It is undefined behavior

*Answer:* C. No, because len converts to a huge unsigned value. size_t is unsigned long here, which is wider than int, so len converts to size_t: -1 becomes 18446744073709551615, and the comparison is false. A test program printed 0 for it, and clang warned with -Wsign-compare.

## Lesson 7: Object lifetimes: automatic, static and malloc'd memory

A pointer is only useful while the object it points to exists. The C standard calls that window the object's *lifetime* and gives every object one of four *storage durations*: **static**, **thread**, **automatic** and **allocated**. Referring to an object outside its lifetime is undefined behavior, and a pointer to it becomes *indeterminate* (a dangling pointer) the moment the lifetime ends.

- **Automatic**: locals declared inside a function or block. They live from entry into the block until it ends.
- **Static**: globals and locals marked `static`. They live for the whole run and are initialized once, before the program starts.
- **Thread**: declared `_Thread_local` (`thread_local` since C23); one copy per thread.
- **Allocated**: memory from `malloc`, `calloc` or `realloc`. It lives until you pass it to `free`.

The standard never says 'stack' or 'heap'. On mainstream compilers, though, automatic objects live in the function's frame on the call stack, which is reused as soon as the function returns, and allocated objects come from the heap managed by the C library's *allocator*: the code inside malloc and free that keeps bookkeeping records of which heap bytes are in use.

**Animation: Returning the address of a local: a dangling pointer**
1. main calls int *make(void) { int n = 5; return &n; }. While make runs, its automatic variable n lives in make's stack frame below main's frame.
2. Inside make, &n is the valid address of a live int. return hands that value back, and main stores it in p.
3. make has returned, so n's lifetime is over. The standard says p's value becomes indeterminate. The bytes are still there, but they now belong to whatever runs next.
4. main calls another function, which reuses the same stack space for its own locals. Reading *p now may give 5, 99 or anything: undefined behavior. Clang and GCC both warn about returning a local's address.
5. One fix: allocate with malloc. Allocated storage lives until free is called, no matter which function returns, so the caller can safely use it and must later free it.

The allocation functions are small, and their rules matter. All three allocators return `void *`, a pointer to memory of no particular type, which C converts to your pointer type on assignment (lesson 9 explains `void *`):

- `malloc(n)` returns a pointer to n bytes with indeterminate contents, or a null pointer on failure. Always check.
- `calloc(count, size)` does the same but sets every byte to zero.
- `realloc(p, n)` returns a block of n bytes holding the old contents (up to the smaller size). It may move the data. `realloc(NULL, n)` behaves like `malloc(n)`. If it fails it returns NULL and **the old block is left untouched**.
- `free(p)` releases a block. `free(NULL)` does nothing; freeing the same block twice, or a pointer that malloc never returned, is undefined behavior.

```
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *v = NULL;
    size_t len = 0, cap = 0;
    for (int i = 1; i <= 5; i++) {
        if (len == cap) {
            size_t ncap = cap ? cap * 2 : 2;
            int *nv = realloc(v, ncap * sizeof *nv);
            if (!nv) { free(v); return 1; }
            v = nv;
            cap = ncap;
        }
        v[len++] = i * 10;
    }
    printf("len=%zu cap=%zu last=%d\n", len, cap, v[len - 1]);
    free(v);
    return 0;
}
```
*A growable int array. `sizeof *nv` is the size of one element, taken from nv's type at compile time, so it stays right if the element type changes; `v[len++]` stores at index len, then increments len. It prints len=5 cap=8 last=50; the figure below follows its heap.*

**Animation: A growable array on the heap: realloc may move the block**
1. Simplified heap, one cell per int, with two cells (2 and 7) used by other allocations. i = 1: v is NULL and cap is 0, so realloc(NULL, 2 ints) acts like malloc. Push 10.
2. i = 2: len 1 is less than cap 2, so 20 goes into the existing block with no allocation.
3. i = 3: len equals cap, so cap doubles to 4. The block cannot grow in place (cell 2 is taken), so realloc allocates elsewhere, copies 10 and 20, frees the old block and returns the new address. Push 30.
4. i = 4: 40 fits. len 4, cap 4.
5. i = 5: full again, cap doubles to 8 and the data moves a second time. Any other pointer still holding the old address would now dangle. Final state: len 5, cap 8, three allocations in total.
6. free(v) returns the block. v still holds the old address, so using it now is a use after free. Setting v = NULL afterwards makes an accidental second free(v) harmless, since free(NULL) does nothing.

**Predict:** Many people write `v = realloc(v, ncap * sizeof *v);` in one line instead of using the temporary nv. What goes wrong when realloc fails?

*Answer:* realloc returns NULL but **does not free the old block**. Assigning straight to v overwrites the only pointer to that block, so it can never be freed: a memory leak, plus v is now NULL and the next `v[len++]` dereferences a null pointer. Keeping the result in a temporary lets you still free (or keep using) the old data.

> **warn:** Every malloc needs exactly one matching free, on every path out of the function. Missing it leaks memory; doing it twice, or touching the block afterwards, is undefined behavior that can corrupt the allocator's own bookkeeping.

> **key:** Before you keep a pointer, ask how long the object behind it lives. Locals die when their function returns, malloc'd memory dies at free, and realloc can retire the old address at any call.

**Quiz:** Which of these functions returns a pointer that the caller can safely use after the function returns?
A. `int *f(void) { int n = 1; return &n; }`
B. `int *g(void) { int a[3] = {0}; return a; }`
C. `int *h(void) { int *p = malloc(sizeof *p); if (p) *p = 1; return p; }`
D. All three, because the bytes are still in memory

*Answer:* C. `int *h(void) { int *p = malloc(sizeof *p); if (p) *p = 1; return p; }`. f and g return the address of automatic objects (g's array decays to a pointer to a[0]), whose lifetime ends at return. h returns allocated storage, which lives until free, so the caller may use it and is responsible for freeing it.

**Quiz:** After `free(p);` the program later runs `free(p);` again. What does the C standard say happens?
A. The second call does nothing, like free(NULL)
B. The behavior is undefined
C. free returns an error code
D. The memory is freed twice, which is harmless

*Answer:* B. The behavior is undefined. free on a block that has already been deallocated is explicitly undefined behavior. Only a null pointer is a guaranteed no-op, which is why some code writes `free(p); p = NULL;`.

## Lesson 8: Structs and linked data: ->, typedef and a linked list

A point on a screen has two coordinates. Passing x and y around as separate ints works until you have a hundred points. A *struct* groups named members into one type:

```
struct point { int x; int y; };
struct point a = { 1, 2 };
```

Now `a.x` is 1 and `a.y` is 2. The dot operator `.` selects a member. Structs are how C builds every record and every data structure.

```
#include <stdio.h>

struct point { int x; int y; };
typedef struct point point;      /* point now means struct point */

void move_copy(point p) { p.x += 10; }
void move_ptr(point *p) { p->x += 10; }   /* same as (*p).x += 10 */

int main(void) {
    point a = { .x = 1, .y = 2 };
    point b = a;                 /* copies every member */
    b.y = 99;
    move_copy(a);
    printf("after move_copy: a = (%d, %d)\n", a.x, a.y);
    move_ptr(&a);
    printf("after move_ptr:  a = (%d, %d), b = (%d, %d)\n", a.x, a.y, b.x, b.y);
    point z = { .y = 5 };        /* members not named are zero */
    printf("z = (%d, %d)\n", z.x, z.y);
    return 0;
}
/* Output:
after move_copy: a = (1, 2)
after move_ptr:  a = (11, 2), b = (1, 99)
z = (0, 5) */
```
*Real output. move_copy changed only its copy; move_ptr changed a itself.*

What the example shows:

- **Designated initializers** (C99): `{ .x = 1, .y = 2 }` names each member. Members you leave out are initialized to zero, so z.x is 0.
- **typedef** creates an alias for a type. After `typedef struct point point;` you can write `point` instead of `struct point`.
- **Copies.** Assigning one struct to another copies every member, and so does passing a struct to a function by value: move_copy got its own copy.
- **`->`.** Pass a pointer to change the original. `p->x` is shorthand for `(*p).x`: follow p, then take member x. The parentheses matter because `.` binds tighter than `*`.

> **tip:** How the compiler places members in memory, including the invisible padding bytes between them, is the subject of the later course on pointers, memory layout and alignment. Here, only names and values matter.

A struct can contain a pointer to its own type, which is how linked data structures are built. In a *singly linked list*, each *node* is a separately allocated struct holding a value and a pointer to the next node. The last node's next is NULL, and a variable called head points at the first node (head is NULL for an empty list).

Compared with lesson 7's growable array, inserting at the front never moves existing elements, so pointers to nodes stay valid. The price: reaching the k-th element means following k links, one pointer read each.

```
#include <stdio.h>
#include <stdlib.h>

typedef struct node {
    int value;
    struct node *next;          /* NULL in the last node */
} node;

int push_front(node **head, int value) {
    node *n = malloc(sizeof *n);
    if (!n) return -1;
    n->value = value;
    n->next = *head;            /* new node points at the old first */
    *head = n;                  /* caller's head now points at it */
    return 0;
}

void print_list(const node *head) {
    for (const node *n = head; n; n = n->next)
        printf("%d ", n->value);
    printf("\n");
}

void free_list(node *head) {
    while (head) {
        node *next = head->next;   /* save the link first */
        free(head);
        head = next;
    }
}
```
*The list type and three operations. `struct node *next` must use the struct tag because the typedef name does not exist yet inside its own definition. push_front takes `node **head` for the same reason swap took `int *`: it has to change the caller's head variable.*

**Animation: A linked list on the heap: nodes stay put, links get rewired**
1. Simplified, made-up addresses, one column per 16-byte node. push_front(&head, 10): malloc a node, set its value, point its next at the old head (NULL), then make head point at it.
2. push_front(&head, 20): the new node at 1010 gets next = 1000, the old first node. Nothing moved; only head changed.
3. push_front(&head, 30): node 1020 links to 1010. Walking from head reads 30, 20, 10: the list is in reverse order of insertion.
4. remove_value(&head, 20): pp walks the links. When `*pp` is the node at 1010, `*pp = dead->next` rewrites node 1020's next from 1010 to 1000.
5. free(dead) returns node 1010 to the allocator. The list is now 30 then 10, and no pointer in it refers to the freed node.
6. free_list: save head->next (1000), free node 1020, move on; then free node 1000 and stop at NULL. Every node freed exactly once.

**Pointer to a pointer.** To delete a node, the link that points at it must be redirected, and that link is either head itself or some node's next field. remove_value keeps `node **pp`, a pointer to the current link: it starts at `&head` and advances to `&(*pp)->next`, the address of the current node's next field. When `*pp` is the node to delete, `*pp = dead->next` rewires whichever link that is. One loop handles the first node and middle nodes alike, with no special case.

```
void remove_value(node **head, int value) {
    for (node **pp = head; *pp; pp = &(*pp)->next) {
        if ((*pp)->value == value) {
            node *dead = *pp;
            *pp = dead->next;      /* the link that pointed at dead skips it */
            free(dead);
            return;
        }
    }
}

int main(void) {
    node *head = NULL;
    for (int v = 1; v <= 3; v++)
        if (push_front(&head, v * 10) != 0) return 1;
    print_list(head);            /* 30 20 10 */
    remove_value(&head, 20);
    print_list(head);            /* 30 10 */
    remove_value(&head, 30);     /* removing the first node: no special case */
    print_list(head);            /* 10 */
    free_list(head);
    return 0;
}
```
*Real output with the code above: 30 20 10, then 30 10, then 10. Built with -fsanitize=address (AddressSanitizer, or ASan: the compiler adds a check before every memory access; lesson 11 covers it), it reported no errors.*

**Predict:** A shorter free_list: `for (node *n = head; n; n = n->next) free(n);` What is wrong with it?

*Answer:* The loop step `n = n->next` runs **after** `free(n)` in each pass, so it reads the next field out of a node that was just freed: a use after free, undefined behavior. It often seems to work because freed memory usually still holds the old bytes for a moment. The fix is the version above: copy `head->next` into a local before calling free.

**Animation: Freeing a list the wrong way: reading next after free**
1. Three nodes are built with values 3, 2, 1 from head. So far, so good.
2. The loop's first pass frees the node n points at. Its memory now belongs to the allocator again.
3. Then the loop step n = n->next runs. It reads the next field out of the node it just freed: a use after free.
4. Built with -g -fsanitize=address, the program stops at that read. Without ASan, in one run, the program aborted (exit status 134); nothing guarantees even that.

> **warn:** Never touch a node after freeing it, and that includes reading its next field to continue a loop. Save every pointer you still need from a block before you free the block.

> **key:** A struct is a named group of members; `.` selects a member and `->` selects one through a pointer. A linked list is nodes on the heap connected by pointers, and changing a list means rewriting the right link, which is why functions that change it take `node **`.

**Quiz:** Which loop frees every node of a list exactly once without touching freed memory?
A. `for (node *n = head; n; n = n->next) free(n);`
B. `while (head) { free(head); head = head->next; }`
C. `free(head);  /* free releases the whole list */`
D. `while (head) { node *nx = head->next; free(head); head = nx; }`

*Answer:* D. `while (head) { node *nx = head->next; free(head); head = nx; }`. Only the last saves the next pointer before freeing. The first two read head->next or n->next from a freed node. A single free(head) releases only the first node; malloc knows nothing about the links inside your structs, so the other nodes leak.

**Quiz:** `point a = { .x = 1, .y = 2 }; point b = a; b.x = 9;` What is a.x now?
A. 1
B. 9
C. Undefined behavior
D. It does not compile, because structs cannot be assigned

*Answer:* A. 1. Struct assignment copies every member, so b is an independent copy. Changing b.x leaves a.x at 1. To share one object, you would use a pointer: `point *p = &a; p->x = 9;` would change a.

## Lesson 9: Function pointers and void *: writing generic code like qsort

The C library has one sorting function, `qsort`, and it sorts arrays of anything: ints, doubles, the structs from the last lesson. Yet C has no generics or templates. Two features make it possible: `void *`, a pointer that does not say what it points to, and *function pointers*, which let the caller hand qsort the code that compares two elements.

`void *` is a pointer to memory of unknown type. Any object pointer converts to `void *` and back again implicitly, without a cast, which is why the malloc and realloc calls in lesson 7 needed none: they return `void *`.

What you cannot do in standard C is use the bytes through a `void *` directly. `*p` is not allowed (what type would it have?), and neither is `p + 1`, because pointer arithmetic counts elements and a void has no size. GCC and Clang accept `void *` arithmetic as a GNU extension that treats the size as 1; `-Wpointer-arith` warns about it. So qsort takes the array as `void *base`, plus the element count and the element size in bytes, and computes element addresses itself.

**Function pointers.** A function's name, used as a value, converts to its address, just as an array name decays to a pointer. A variable can hold that address:

```
int (*cmp)(const void *, const void *) = by_stock;
```

Read it from the name outward: cmp is a pointer `(*cmp)` to a function taking two `const void *` and returning `int`. The parentheses matter: `int *cmp(const void *, const void *);` would declare a function returning `int *`. Call through the pointer like a function, `cmp(a, b)` (writing `(*cmp)(a, b)` is equivalent).

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { const char *name; int stock; } item;

int by_stock(const void *a, const void *b) {
    const item *x = a, *y = b;          /* void * converts back */
    return (x->stock > y->stock) - (x->stock < y->stock);
}

int by_name(const void *a, const void *b) {
    const item *x = a, *y = b;
    return strcmp(x->name, y->name);
}

void show(const item *v, size_t n) {
    for (size_t i = 0; i < n; i++) printf("%s:%d ", v[i].name, v[i].stock);
    printf("\n");
}

int main(void) {
    item v[] = { {"pear", 7}, {"fig", 42}, {"kiwi", 3}, {"plum", 19} };
    size_t n = sizeof v / sizeof v[0];
    int (*cmp)(const void *, const void *) = by_stock;
    qsort(v, n, sizeof v[0], cmp);
    show(v, n);                    /* kiwi:3 pear:7 plum:19 fig:42 */
    cmp = by_name;
    qsort(v, n, sizeof v[0], cmp);
    show(v, n);                    /* fig:42 kiwi:3 pear:7 plum:19 */
    return 0;
}
```
*Real output in the comments. The same qsort sorted the same array two ways because the caller passed a different comparator each time.*

**The comparator contract.** qsort calls `comp(a, b)` with pointers to two elements of the array, and the comparator must return a negative value if the first sorts before the second, zero if they are equivalent, and a positive value if it sorts after. Each comparator converts its `const void *` arguments back to the element type, here `const item *`, before reading members. If two elements compare equal, the standard leaves their final order unspecified: qsort is not guaranteed to be *stable* (to keep equal elements in their original order).

**Animation: qsort calling your comparator: a real call log**
1. main hands qsort the array, the count, the element size and a pointer to cmp. qsort never sees the type int; it only moves 4-byte elements around.
2. Call 1: qsort passes pointers to two elements. cmp converts each `const void *` back to `const int *`, reads 7 and 42, and returns -1: already in order.
3. Calls 2 and 3: 3 is compared with 42 and then with 7. Both return 1 (greater), so 3 moves to the front.
4. Calls 4 and 5: 19 is compared with 42 (move it left) and then with 7 (stop). Five calls in total for four elements.
5. Sorted. This is the real call order from one run with the macOS C library (plain build; ASan adds checking calls of its own). The standard does not specify it, and another C library may call cmp differently.

**Predict:** A tempting shortcut: `int cmp(const void *a, const void *b) { return *(const int *)a - *(const int *)b; }`. What goes wrong when sorting {2000000000, -2000000000, 0}?

*Answer:* **The subtraction overflows.** 2000000000 - (-2000000000) is 4000000000, which does not fit in a 32-bit int: signed overflow, undefined behavior. In one run it came out as -294967296, a negative number claiming the larger value is smaller, and qsort left the array as `2000000000 -2000000000 0`, unsorted. The safe form `(x > y) - (x < y)` only compares, so it cannot overflow; it sorted the array correctly to `-2000000000 0 2000000000`.

```
clang -g -fsanitize=undefined subcmp.c -o subu && ./subu
# subcmp.c:5:14: runtime error: signed integer overflow:
#   2000000000 - -2000000000 cannot be represented in type 'int'
```
*Real report from UBSan (UndefinedBehaviorSanitizer, turned on by -fsanitize=undefined; lesson 11 covers it) for the subtraction comparator. cppreference's own qsort example marks `return arg1 - arg2;` as an erroneous shortcut, for the same reason.*

**Callbacks.** Passing a function for a library to call later is how C passes behavior around: qsort and bsearch take comparators, `atexit` takes a function to run when the program exits, and event-driven libraries take a function pointer plus a `void *` for your own data, so one callback type works with any data.

> **warn:** qsort passes pointers **to elements**, not the elements. For an array of `item`, each argument is really an `item *`. For an array of strings declared `const char *words[]`, each element is itself a pointer, so the argument is a pointer to a pointer: `strcmp(*(const char * const *)a, *(const char * const *)b)`. Casting to the wrong type compiles silently and compares garbage.

> **key:** `void *` carries an address without a type; the code that receives it must convert it back to the right type. A function pointer carries code. Together they let one function such as qsort work on any data, with the caller supplying the type-specific part.

**Quiz:** `const char *w[] = {"pear", "fig", "kiwi"};` is sorted with `qsort(w, 3, sizeof w[0], cmp)`. Which cmp is correct?
A. `return strcmp(a, b);`
B. `return strcmp(*(const char * const *)a, *(const char * const *)b);`
C. `return strcmp((const char *)a, (const char *)b);`
D. `return *(const char *)a - *(const char *)b;`

*Answer:* B. `return strcmp(*(const char * const *)a, *(const char * const *)b);`. Each element of w is a `const char *`, so qsort passes a pointer to one: a `const char * const *`. Dereferencing it gives the string. Options A and C treat the address of the pointer as if it were the characters. Option D compares the first bytes of the pointers themselves, not the strings. A test sort with option B gave fig kiwi pear.

**Quiz:** What does `int *f(int);` declare, compared with `int (*f)(int);`?
A. Both declare a pointer to a function returning int
B. The first is a pointer to an int, the second a function
C. Both declare a function returning a pointer
D. The first declares a function returning int *; the second, a pointer to a function returning int

*Answer:* D. The first declares a function returning int *; the second, a pointer to a function returning int. Without parentheses, `()` binds to f first, so f is a function (taking int) that returns `int *`. With `(*f)`, f is first a pointer, and what it points to is a function taking int and returning int.

## Lesson 10: Files and errors: stdio, return codes and errno

Run `./lines notes.txt` and the shell passes the words of the command to main. Declare main as `int main(int argc, char *argv[])` to receive them: `argc` (argument count) is 2, `argv` (argument vector) is an array of strings with `argv[0]` the program name `"./lines"` and `argv[1]` `"notes.txt"`, and the standard guarantees `argv[argc]` is a null pointer. This lesson builds that program: count the lines in a file and find the longest, handling every error on the way.

**Streams.** stdio reads and writes files through a `FILE *`, a pointer to a stream object that the library manages, including an in-memory buffer so that small reads and writes do not each cost a system call. Three are open when main starts: `stdin`, `stdout` and `stderr`, which on Unix-like systems are file descriptors 0, 1 and 2 from the prerequisite course. Write errors and usage messages to stderr so they do not mix with real output.

- `fopen(path, mode)` opens a file: mode `"r"` reads, `"w"` truncates or creates and writes, `"a"` appends; add `b` for binary. It returns NULL on failure.
- `fgets(buf, n, f)` reads at most n - 1 characters, stops after a newline (which it keeps), and adds the zero byte after the characters it read. It returns NULL at end of file or on error.
- `fprintf(f, ...)` is printf to any stream; `fclose(f)` flushes the buffer and closes the file.
- `fread(buf, 1, n, f)` and `fwrite(buf, 1, n, f)` move up to n raw bytes and return how many they moved. `ferror(f)` says whether a NULL or short result was an error, not end of file.

**errno.** Library calls report failure through their return value: NULL, -1 or EOF (a negative constant meaning end of file or error). Many also store a code in `errno`, an int from `<errno.h>`, saying why: `ENOENT` for no such file, `EACCES` for permission denied. `perror(s)` prints s, a colon and the message for the current errno to stderr, and `strerror(errno)` returns the message as a string.

The Linux errno manual is explicit that the value is significant only right after a call indicated an error, and that a call that succeeds is allowed to change errno. So check the return value first and read errno only when it says the call failed. (The C standard does not require fopen to set errno; POSIX does.)

```
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s FILE\n", argv[0]);
        return 2;
    }
    FILE *f = fopen(argv[1], "r");
    if (!f) {
        perror(argv[1]);
        return 1;
    }
    char buf[8];
    size_t lines = 0, cur = 0, longest = 0;
    while (fgets(buf, sizeof buf, f)) {
        size_t k = strlen(buf);
        int ended = k > 0 && buf[k - 1] == '\n';
        cur += ended ? k - 1 : k;
        if (ended) {
            lines++;
            if (cur > longest) longest = cur;
            cur = 0;
        }
    }
    if (cur > 0) {                  /* last line had no newline */
        lines++;
        if (cur > longest) longest = cur;
    }
    int failed = ferror(f);
    fclose(f);
    if (failed) {
        fprintf(stderr, "%s: read error\n", argv[1]);
        return 1;
    }
    printf("%zu lines, longest %zu chars\n", lines, longest);
    return 0;
}
```
*The full program. Exit status 2 means wrong usage, 1 means an error, 0 success. A buffer of 8 is deliberately tiny to show long lines arriving in pieces; real code would use something like 4096.*

**Animation: Reading lines through an 8-byte buffer**
1. Input file: "hi", "a much longer line" and "end" (no final newline). buf holds 8 bytes, so fgets reads at most 7 characters and adds the zero byte.
2. First call: fgets stops after the newline and returns "hi" plus the newline. It ends in a newline, so the line is complete: 2 characters.
3. Second call: the long line does not fit. fgets returns the first 7 characters, "a much ", with no newline, which tells us the line continues.
4. Third call returns the next 7, "longer "; still no newline, so cur grows to 14.
5. Fourth call returns "line" plus the newline: 4 more characters, total 18. The line is complete and becomes the longest.
6. Fifth call returns "end" with no newline; the sixth returns NULL at end of file. The leftover cur = 3 counts as a final line.
7. ferror reports no read error, the file is closed, and the result is printed. Exit status 0.

```
printf 'hi\na much longer line\nend' > in.txt
./lines in.txt;  echo "exit $?"
# 3 lines, longest 18 chars
# exit 0
./lines nope.txt;  echo "exit $?"
# nope.txt: No such file or directory
# exit 1
./lines;  echo "exit $?"
# usage: ./lines FILE
# exit 2
```
*Real runs. The second message came from perror: the file name, a colon, then the text for ENOENT.*

**The C error-handling idiom.** C has no exceptions, so a function signals failure in its return value: commonly 0 for success and -1 for failure, with real results written through pointer parameters. A function that acquires several resources (memory, two files) can fail at any step and must release exactly what it has acquired so far. Writing that cleanup before each early `return` duplicates code, and a forgotten copy is a leak.

The usual answer is a single cleanup label at the end, reached with `goto` from every failure point. Every resource starts as NULL, so the cleanup can release whatever is non-null in the reverse order of acquisition, which works no matter which step failed.

```
/* Returns 0 on success, -1 on failure; *copied gets the byte count. */
int copy_file(const char *from, const char *to, size_t *copied) {
    int status = -1;
    FILE *in = NULL, *out = NULL;
    size_t n, total = 0;
    char *buf = malloc(4096);
    if (!buf) goto done;
    in = fopen(from, "rb");
    if (!in) { fprintf(stderr, "%s: %s\n", from, strerror(errno)); goto done; }
    out = fopen(to, "wb");
    if (!out) { fprintf(stderr, "%s: %s\n", to, strerror(errno)); goto done; }
    while ((n = fread(buf, 1, 4096, in)) > 0) {
        if (fwrite(buf, 1, n, out) != n) goto done;
        total += n;
    }
    if (ferror(in)) goto done;
    *copied = total;
    status = 0;
done:                                  /* undo in reverse order */
    if (out && fclose(out) != 0) status = -1;
    if (in) fclose(in);
    free(buf);
    return status;
}
```
*Real code (with stdio.h, stdlib.h, string.h and errno.h included), tested under ASan: a 25-byte file copied fine, and a destination in a missing directory printed `/nonexistent/x: No such file or directory` and returned -1. fclose on an output can fail while flushing, so it is checked too.*

> **warn:** Do not test errno to find out whether a call failed. A successful call may leave errno nonzero from some earlier, unrelated failure, or even set it itself. Test the return value; consult errno only after the return value reports failure.

> **key:** Check every return value from a library call. On failure, errno says why; perror and strerror turn it into text. Release resources on every path, typically through one cleanup label, and report the outcome through the exit status.

**Quiz:** What is wrong with this check?
```
FILE *f = fopen("data.txt", "r");
if (errno != 0) { perror("fopen"); return 1; }
```
A. It tests errno instead of f: errno may be nonzero even though fopen succeeded
B. Nothing; errno is 0 whenever fopen succeeds
C. perror needs errno passed as an argument
D. fopen never sets errno, so the check never fires

*Answer:* A. It tests errno instead of f: errno may be nonzero even though fopen succeeded. errno is meaningful only after a call reports failure, and a successful call is allowed to change it. Test `if (!f)` and only then use errno (through perror). The library never sets errno back to zero for you.

**Quiz:** `char buf[8];` A file's first line is `abcdefghij` followed by a newline. What does the first `fgets(buf, sizeof buf, f)` store?
A. abcdefgh with no zero byte
B. The whole line, writing past the end of buf
C. abcdefg plus a zero byte; the next call continues with hij and the newline
D. Nothing: it returns NULL because the line does not fit

*Answer:* C. abcdefg plus a zero byte; the next call continues with hij and the newline. fgets reads at most sizeof buf - 1 = 7 characters, then adds the zero byte, so buf is "abcdefg". No newline in buf tells you the line continues; the next call returns "hij" and the newline.

## Lesson 11: Undefined behavior, and the tools that catch it

Every memory bug in this course so far had the same label: **undefined behavior** (UB). The standard defines it as behavior, on use of an erroneous construct or erroneous data, for which it imposes *no requirements*. The note lists the range: ignoring the situation with unpredictable results, behaving in some documented way, or stopping with a diagnostic. 'It crashed' and 'it printed the right answer' are both allowed outcomes.

Common sources of UB in everyday C:

- reading or writing outside an array (including one past the end);
- using memory after `free`, or freeing it twice;
- dereferencing a null, uninitialized or dangling pointer;
- **signed** integer overflow, such as `INT_MAX + 1` (`INT_MAX`, from limits.h, is the largest int: 2147483647 for a 32-bit int).

Contrast unsigned arithmetic, which the standard defines to wrap around modulo 2 to the power of the bit width. `UINT_MAX + 1u` is exactly 0, with no UB: the `u` suffix makes 1 unsigned, a 32-bit `UINT_MAX` is 4294967295 (all 32 bits set), and adding 1 gives 4294967296, which is 2 to the 32: the carry falls off the top bit, and 2 to the 32 modulo 2 to the 32 is 0.

**Predict:** The program below writes one int past a 16-byte malloc'd block (`i <= 4` instead of `i < 4`). Compiled normally with `clang -Wall -Wextra` and run, what do you expect to see?

*Answer:* **Nothing at all.** In one build it compiled without a single warning, ran, and exited with status 0. The extra 4 bytes landed in memory the program did not own, and nothing noticed. That is the danger of UB: the program can look correct in every test you run and fail later, elsewhere, or only on another compiler or optimization level. AddressSanitizer (ASan for short), built into Clang and GCC, attacks exactly this: it surrounds each block with unusable guard bytes and inserts a check before every memory access, so the first stray access stops the program.

**Animation: An off-by-one write, without and with AddressSanitizer**
1. malloc returns 16 bytes: room for 4 ints, a[0] to a[3].
2. The loop condition is i <= 4, so it runs 5 times. The first four writes are fine.
3. i = 4 writes a[4]: 4 bytes just past the end of the block. Undefined behavior.
4. Built with plain clang -Wall -Wextra: no warning, no crash, exit status 0. The bug is silently there; it may corrupt allocator metadata or another object later.
5. Built with -g -fsanitize=address: the program stops at the first bad write, names the bug, the exact line, and where the block came from. (Real output, trimmed.)

UB is not just 'whatever the hardware does'. Because correct programs never contain UB, optimizers are allowed to assume it never happens and reason from that. The example from cppreference.com, a widely used C and C++ reference site: `int foo(int x) { return x + 1 > x; }`. If x + 1 overflowed it would be UB, so the compiler may treat the comparison as always true. Clang at `-O2` (optimization level 2, the usual setting for release builds) compiles the whole function to 'return 1', so a check written this way to detect overflow silently disappears.

**Predict:** This function reads through p and only afterwards checks it:
```
int read_flag(int *p) {
    int v = *p;
    if (p == 0) return -1;
    return v;
}
```
Compiled with clang -O2, what happens to the null check?

*Answer:* **It is deleted.** `*p` already ran, and dereferencing a null pointer is undefined behavior, so the optimizer concludes p cannot be null at the check and removes it as dead code. The function becomes 'load the int at p, return it'. A null p no longer returns -1; it crashes, or worse. The UB did not just give a wrong value: it removed a safety check you wrote.

```
# clang -O0 -S: the check is there (cbnz tests x8, which holds p)
_read_flag:
	sub	sp, sp, #32
	str	x0, [sp, #16]
	ldr	x8, [sp, #16]
	ldr	w8, [x8]
	str	w8, [sp, #12]
	ldr	x8, [sp, #16]
	cbnz	x8, LBB0_2
	...

# clang -O2 -S: load and return, no check at all
_read_flag:
	ldr	w0, [x0]
	ret

# clang -O2 -fno-delete-null-pointer-checks -S: the check survives
_read_flag:
	cbz	x0, LBB0_2
	ldr	w0, [x0]
	ret
```
*Real arm64 assembly from clang on macOS, trimmed. cbnz and cbz mean compare and branch if nonzero or zero; ldr loads from memory.*

GCC documents this optimization as `-fdelete-null-pointer-checks`, enabled by default on most targets: its passes assume that if a pointer is checked after it has already been dereferenced, it cannot be null. `-fno-delete-null-pointer-checks` turns that off for systems where address 0 really is accessible, and Clang accepts the same flag, as the third listing shows. In normal code the fix is simply to check before you dereference.

```
# Development build: warnings + debug info + sanitizers
gcc -Wall -Wextra -g -fsanitize=address,undefined main.c area.c -o app
./app            # any detected error prints a report with file:line

# Release build: optimized, no sanitizer overhead
gcc -Wall -Wextra -O2 main.c area.c -o app
```
*The same flags work with clang. -g records source lines so reports and debuggers such as gdb (the GNU debugger, covered in the next lesson) can point at file:line.*

**Animation: Which tool catches which memory bug**
1. Five bugs from this course. All are undefined behavior, and none is guaranteed to crash.
2. Some bugs are visible in the source alone. Returning a local's address triggers a warning from both GCC and Clang; turn on -Wall -Wextra and treat warnings as bugs.
3. Out-of-bounds accesses, use after free and double free depend on run-time values. AddressSanitizer instruments every memory access; Clang's docs put its typical slowdown at 2x.
4. UndefinedBehaviorSanitizer adds checks for non-memory UB such as signed overflow: INT_MAX + 1 reports "signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'".
5. Sanitizers only see code paths that actually run. A clean run proves the tested inputs were fine, not the program. Use them in debug builds and tests, and ship the -O2 build without them.

> **warn:** 'It runs fine' is not evidence that C code is correct. A clean run without sanitizers says almost nothing about memory safety; even a clean sanitizer run covers only the paths your inputs exercised.

> **key:** Develop C with `-Wall -Wextra -g -fsanitize=address,undefined` on, and fix every warning. Most of the pointer and lifetime bugs from this course then fail loudly at the exact line instead of corrupting memory silently.

**Quiz:** Which of these operations has fully defined behavior in standard C?
A. int x = INT_MAX; x = x + 1;
B. unsigned u = UINT_MAX; u = u + 1;
C. int a[5]; int y = a[5];
D. free(p); free(p);

*Answer:* B. unsigned u = UINT_MAX; u = u + 1;. Unsigned arithmetic wraps modulo 2 to the power of the bit width, so u becomes 0. Signed overflow, reading one past the end of an array, and freeing twice are all undefined behavior.

**Quiz:** An ASan report says `heap-use-after-free ... READ of size 4 ... in main uaf.c:7` and `freed by thread T0 here: ... in main uaf.c:6`. What is the bug?
A. Line 7 reads through a pointer whose block was freed on line 6
B. Line 6 frees a pointer that malloc never returned
C. Line 7 reads an uninitialized local variable on the stack
D. The program ran out of heap memory

*Answer:* A. Line 7 reads through a pointer whose block was freed on line 6. ASan reports the bad access (line 7), plus where the block was freed (line 6) and allocated. Reading 4 bytes after free is a use after free. The fix is to finish using the data before freeing it, or not to free it yet.

**Quiz:** A teammate says: 'Our test suite passes under AddressSanitizer, so the parser has no buffer overflows.' What is the right response?
A. Correct, ASan proves the absence of memory errors
B. ASan only checks stack memory, so heap overflows could remain
C. ASan only reports errors on paths the tests executed; untested inputs can still overflow
D. ASan cannot detect overflows, only leaks

*Answer:* C. ASan only reports errors on paths the tests executed; untested inputs can still overflow. ASan checks accesses that actually happen at run time, on heap, stack and globals. It does not reason about inputs you never ran. Combine it with broad tests or fuzzing (running the code on huge numbers of generated inputs) to cover more paths.

## Lesson 12: Debugging C: gdb and Valgrind on a real crash

Sanitizers explain memory errors, but many bugs are not memory errors: a wrong sum, a loop that runs once too often, a crash whose cause is several calls away. For those you need a *debugger*: a program that runs yours under its control, stops it where you ask, and lets you read its variables and stack. gdb is the GNU debugger, standard on Linux. LLDB, from the LLVM project, is the default on macOS and has nearly the same commands (see its [GDB to LLDB command map](https://lldb.llvm.org/use/map.html)).

```
#include <stdio.h>
#include <stdlib.h>

typedef struct node { int value; struct node *next; } node;

node *push_front(node *head, int value) {
    node *n = malloc(sizeof *n);
    if (!n) exit(1);
    n->value = value;
    n->next = head;
    return n;
}

int nth(const node *head, int k) {
    const node *n = head;
    for (int i = 0; i < k; i++)
        n = n->next;
    return n->value;
}

int main(void) {
    node *head = NULL;
    for (int v = 1; v <= 3; v++)
        head = push_front(head, v * 10);
    int sum = 0;
    for (int k = 1; k <= 3; k++)
        sum += nth(head, k);
    printf("sum = %d\n", sum);
    return 0;
}
```
*A small program with a bug: it should sum the list's three values, but it crashes. Lesson 8's linked list, with push_front returning the new head; exit(1) ends the whole program with exit status 1.*

```
clang -g -O0 crash.c -o crash && ./crash;  echo "exit $?"
# exit 139        (killed by signal 11, SIGSEGV)

clang -g -O0 -fsanitize=address crash.c -o crash_asan && ./crash_asan
# ERROR: AddressSanitizer: SEGV on unknown address 0x000000000000
# The signal is caused by a READ memory access.
# Hint: address points to the zero page.
#     #0 0x000100a3ca08 in nth crash.c:18
#     #1 0x000100a3caa4 in main crash.c:27
```
*Real output. A plain build just dies; exit status 139 is 128 + 11, the shell's way of saying signal 11, a segmentation fault. ASan names the read of address 0, a null pointer, and prints a backtrace.*

**Reading a backtrace.** A *backtrace* lists the active function calls, one *frame* per call, innermost first. Frame #0 is where the program stopped: `nth` at line 18, `return n->value;`. Frame #1 is its caller: `main` at line 27, the call `nth(head, k)`. Read down until you reach code you wrote; frames below main (here `start`, in the system's loader) are rarely interesting.

The backtrace says *where*. It does not say why n was null. For that, stop the program and look at its state.

**Build for debugging.** Compile with `-g`, which records debug information: the map from machine instructions back to source lines and variable names. Add `-O0` (no optimization) so the machine code follows your source line by line and every variable stays visible; optimized code reorders and removes work, which makes stepping confusing. The Valgrind manual gives the same advice for its tool.

```
gdb ./crash
(gdb) run             # run until it stops: here, at the SIGSEGV
(gdb) bt              # backtrace: frame #0 nth, frame #1 main
(gdb) print n         # the null pointer
(gdb) print k         # 3
(gdb) frame 1         # select main's frame
(gdb) info locals     # main's variables: head, sum, k
(gdb) break nth       # stop every time nth is entered
(gdb) run             # start over
(gdb) next            # run one source line, stepping over calls
(gdb) step            # like next, but enter called functions
(gdb) finish          # run until this function returns; print its value
(gdb) watch sum       # stop whenever sum changes
(gdb) continue        # run until the next stop
```
*Commands from the gdb manual, not run for this course. In LLDB, bt, print, next, step, finish and continue are the same; break nth is b nth, frame 1 is f 1, info locals is frame variable, watch sum is watchpoint set variable sum.*

**Animation: Walking to the crash with a breakpoint on nth**
1. break nth, then run. The list is built (30, 20, 10 from head) and the debugger stops on entry to nth for k = 1. Values here are worked out from the code; a debugger prints them in its own format.
2. finish runs nth to its return and prints the value: 20, the element at index 1. Fine so far, but index 0 (30) was skipped. A first clue.
3. continue: stops in nth again with k = 2. next steps one line at a time through the loop; n moves 30, then 20, then 10.
4. Third stop: k = 3. The loop follows three links from 30: 20, 10, then the last node's next, which is NULL.
5. next executes line 18: n->value reads through a null pointer and the process gets SIGSEGV. print n shows 0x0; the real bug is in main, which asks for k = 1 to 3 on a 3-node list whose indexes are 0 to 2.

The session points at main, not nth: list indexes run from 0 to 2, but the loop asks for k = 1, 2, 3. The first call already returned 20 instead of 30, and the third walked off the end. The fix is `for (int k = 0; k < 3; k++)`, after which the program prints `sum = 60`. That is lesson 5's off-by-one again, which no sanitizer can call wrong until it finally touches bad memory.

**Watchpoints.** `break` stops at a place in the code; `watch expr` stops when the program writes a new value to it, wherever in the code that happens. It answers 'who keeps overwriting this variable?', the question behind many memory-corruption hunts. The gdb manual notes that on many targets, such as most x86-based ones, gdb uses hardware watchpoints, which do not slow the program down; without them gdb single-steps the program and checks the value each time, which the manual calls hundreds of times slower.

**Valgrind.** Valgrind's Memcheck tool finds many of the same errors as ASan by a different route: it runs your unmodified executable on a synthetic CPU and checks every memory access, so nothing needs to be recompiled (though `-g` gives line numbers). Run it as `valgrind --leak-check=yes ./prog args`. The cost is speed, around 20 to 30 times slower according to its quick-start guide, against about 2x for ASan. Its manual also notes a gap: it cannot detect out-of-range reads or writes to static or stack arrays, which ASan can.

Valgrind's supported platforms are Linux on many CPUs, FreeBSD, Solaris, Android and older Intel Macs. There is no Apple Silicon macOS port, so the output below is the example from Valgrind's own guide.

```
==19182== Invalid write of size 4
==19182==    at 0x804838F: f (example.c:6)
==19182==    by 0x80483AB: main (example.c:11)
==19182==  Address 0x1BA45050 is 0 bytes after a block of size 40 alloc'd
==19182==    at 0x1B8FF5CD: malloc (vg_replace_malloc.c:130)
==19182==    by 0x8048385: f (example.c:5)
==19182==    by 0x80483AB: main (example.c:11)

==19182== 40 bytes in 1 blocks are definitely lost in loss record 1 of 1
==19182==    at 0x1B8FF5CD: malloc (vg_replace_malloc.c:130)
==19182==    by 0x8048385: f (a.c:5)
==19182==    by 0x80483AB: main (a.c:11)
```
*From the Valgrind Quick Start Guide (not run here). The program mallocs 10 ints, writes x[10] and never frees x. 19182 is the process ID.*

How to read it: the first line names the error (an *invalid write* of 4 bytes, one int); the `at`/`by` lines are a backtrace, innermost first; the `Address ... is 0 bytes after a block of size 40` part says the write landed just past the end of a 40-byte block, and where that block was allocated. That is the same information ASan gave you in lesson 11, in a different layout.

The leak report says where the leaked block was allocated, not why it leaked. *Definitely lost* means no pointer to the block remains anywhere: fix it. The guide also suggests fixing errors in the order they are reported, since later errors can be caused by earlier ones.

**Animation: Which tool for which C bug**
1. A crash, a wrong answer or a suspected leak. Start with the cheapest tool and move down.
2. Warnings cost nothing and catch whole classes of bugs before the program runs: format mismatches, sign comparisons, returning a local's address.
3. Memory errors and UB on the paths you run: rebuild with sanitizers. Clang's docs give ASan's typical slowdown as 2x. On Linux, ASan also reports leaks at exit.
4. Valgrind memcheck runs the existing binary on a synthetic CPU, so no rebuild is needed (use -g for line numbers), at about 20 to 30 times slower. It runs on Linux and some other systems, not on Apple Silicon Macs.
5. Logic bugs and crashes you need to understand: a debugger. Stop at the crash or a breakpoint, read the backtrace and the variables, step forward, and watch values change.

> **warn:** On Apple Silicon macOS, the ASan runtime in Apple's clang refused leak detection: running with `ASAN_OPTIONS=detect_leaks=1` printed `detect_leaks is not supported on this platform`. On Linux, ASan's leak check is on by default. Check leaks where your tools support them, for example in Linux CI.

> **key:** Build with `-g -O0` when debugging. Read a backtrace from frame #0 down to your own code, then use breakpoints, next, step, finish and print to see why the state went wrong. Use watchpoints for 'who changed this', and Valgrind when you cannot rebuild.

**Quiz:** A crash report shows `#0 nth crash.c:18` and `#1 main crash.c:27`. Which statement is right?
A. main crashed, and nth was the last function it called
B. The bug must be on line 18, because frame #0 is always the culprit
C. Line 27 ran after line 18
D. The crash happened in nth at line 18, called from main at line 27; the cause may be in either

*Answer:* D. The crash happened in nth at line 18, called from main at line 27; the cause may be in either. Frame #0 is where execution stopped and #1 is its caller. The faulting line is where the bad pointer was used, not necessarily where the mistake was made: here main passed an index that was out of range.

**Quiz:** A third-party library, shipped only as a compiled binary, seems to corrupt the heap in your Linux service. You cannot recompile it. Which tool fits first?
A. AddressSanitizer, by adding -fsanitize=address to your own build
B. Valgrind memcheck on the existing binary
C. -Wall -Wextra on your own code
D. gdb with a breakpoint on main

*Answer:* B. Valgrind memcheck on the existing binary. Valgrind instruments the program at run time, including code in libraries you did not compile, so no rebuild is needed. ASan only instruments code compiled with the flag, and warnings only see your source. A debugger helps once you know where to look.

## Sources

- [ISO C11 committee draft N1570 (WG14)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [GCC manual: Options Controlling the Kind of Output](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)
- [GCC manual: Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
- [GCC manual: Program Instrumentation Options (sanitizers)](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
- [Clang: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Clang: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [cppreference: Undefined behavior (C)](https://en.cppreference.com/w/c/language/behavior)
- [cppreference: Pointer declaration (C)](https://en.cppreference.com/w/c/language/pointer)
- [cppreference: Array declaration (C)](https://en.cppreference.com/w/c/language/array)
- [cppreference: malloc (C)](https://en.cppreference.com/w/c/memory/malloc)
- [cppreference: Statements (C)](https://en.cppreference.com/w/c/language/statements)
- [cppreference: Arithmetic types (C)](https://en.cppreference.com/w/c/language/arithmetic_types)
- [cppreference: printf, fprintf, snprintf (C)](https://en.cppreference.com/w/c/io/fprintf)
- [cppreference: Implicit conversions (C)](https://en.cppreference.com/w/c/language/conversion)
- [cppreference: Storage-class specifiers (C)](https://en.cppreference.com/w/c/language/storage_class_specifiers)
- [cppreference: Struct declaration (C)](https://en.cppreference.com/w/c/language/struct)
- [cppreference: qsort (C)](https://en.cppreference.com/w/c/algorithm/qsort)
- [cppreference: File input/output (C)](https://en.cppreference.com/w/c/io)
- [Linux man-pages: errno(3)](https://man7.org/linux/man-pages/man3/errno.3.html)
- [POSIX make(1p) via Linux man-pages](https://man7.org/linux/man-pages/man1/make.1p.html)
- [GCC manual: Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [Debugging with GDB (GDB manual)](https://sourceware.org/gdb/current/onlinedocs/gdb/)
- [Valgrind Quick Start Guide](https://valgrind.org/docs/manual/quick-start.html)
- [Valgrind: Supported Platforms](https://valgrind.org/info/platforms.html)
