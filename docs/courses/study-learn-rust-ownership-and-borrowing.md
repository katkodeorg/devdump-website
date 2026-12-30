# Rust ownership and borrowing: memory safety without free() or a GC

From a C programmer's first Rust to ownership: moves, borrows, methods and loops, slices, lifetimes, borrowing structs, Box, Rc, Weak and RefCell, and moving values into threads safely.

Systems foundations · Foundation · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/study-learn-rust-ownership-and-borrowing

Why it matters: Ownership rules are easier once you have managed memory by hand in C.

Prerequisites: [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md)

## What you will learn

- Read basic Rust: let and mut, structs with impl, enums with match, Option, and Result with the ? operator
- Explain how single ownership and scope-based drop replace malloc/free without a garbage collector
- Predict whether an assignment or call moves, copies or borrows a value, and the E0382 it can cause
- Apply the shared XOR mutable rule and non-lexical borrow scopes to decide if code compiles
- Fix borrow errors in methods and loops: self receivers, the three for-loop forms and E0507
- Explain why a lifetime parameter like 'a ties a returned reference or a borrowing struct to its data
- Choose between borrowing, clone, Box, Rc, Weak and RefCell for a given ownership pattern
- Move values into threads with move closures, channels and join, and explain why borrowing locals fails

## Lesson 1: Rust for C programmers: cargo, let, structs, enums and match

This course is about Rust's answer to C's hardest question, *who frees this memory?* First you need enough Rust to read the examples, and that is what this lesson covers. The tiny start: `cargo new hello` creates a project and `cargo run` builds and runs it. **Cargo** is Rust's build tool and package manager. A project is a **package**: a `Cargo.toml` file (the manifest, listing the name, version, Rust edition and a `[dependencies]` section; an edition, such as 2024, is the revision of the language the code is written for) plus the source in `src/main.rs`. In Rust, packages of code are called **crates**, so a library you depend on is a crate.

```
$ cargo new hello
$ cd hello
$ cargo run
     Running `target/debug/hello`
Hello, world!
```
*Real output, abbreviated. cargo run compiles a debug build into target/debug and runs it; cargo build --release compiles with optimizations into target/release.*

A variable is declared with `let`, and it is **immutable** by default: `let x = 5;` followed by `x = 6;` is error E0384 (cannot assign twice to immutable variable). rustc, the Rust compiler, gives most error kinds a numbered code like this. You opt in to change with `let mut y = 10;`, the reverse of C, where everything is writable unless marked `const`. Writing `let x = ...` again declares a new variable that hides the old one; this is called **shadowing**. Types are usually inferred, or written after a colon: `let n: u8 = 255;`.

The scalar types are named by sign and width: `i32` is a signed 32-bit integer (the default integer type), `u8` an unsigned byte, `i64` and `u64` the 64-bit pair, and `usize` an unsigned integer as wide as a pointer, used for lengths and indexes. `f64` is a 64-bit float (the default), `bool` is true or false, and `char` is a 4-byte Unicode scalar value, not C's 1-byte char. Integer overflow is not silent undefined behavior: a debug build checks it and **panics** (stops the thread with an error message), a `--release` build wraps around in two's complement, and the Rust Book says relying on that wrapping is an error. Methods such as `wrapping_add` and `checked_add` say what you mean.

```
fn add(a: i32, b: i32) -> i32 {
    a + b // no semicolon: this expression is the return value
}

fn main() {
    let x = 5;               // immutable
    let mut y = 10;          // mutable
    y += x;
    let x = add(x, x);       // shadowing: a new x, 10
    println!("{x} {y}");     // 10 15

    let n: u8 = "255".parse().unwrap();   // 255, only known at run time
    println!("{:?}", n.checked_add(1));   // None: would overflow
    println!("{}", n.wrapping_add(1));    // 0
    let m = n + 1;   // debug build: panic, attempt to add with overflow
    println!("{m}"); // release build: wraps and prints 0
}
```
*Run as a debug build, it prints 10 15, None and 0, then panics on line 15. Built with optimizations it prints 0 instead. `{x}` prints a variable inside the format string; `{:?}` uses the debug format. `.unwrap()` is explained below.*

Functions declare a type for every parameter and the return type after `->`. Rust is expression-based: a **statement** performs an action and produces no value (`let y = 6;` is one), while an **expression** evaluates to a value. The last expression of a block, written without a semicolon, is the block's value, so `add` returns `a + b` with no `return`. `if` is an expression too: `let max = if a > b { a } else { b };`. Loops use ranges: `for i in 0..3` runs with i = 0, 1, 2, because a range includes its start and stops before its end.

A **struct** groups named fields, as in C. Functions that belong to a type go in an `impl` block and are called **associated functions**. One without a `self` parameter is called as `Type::name(...)`; `new` is the conventional name for one that builds a value, not a keyword (Rust has no constructors). One whose first parameter is `self` is a **method**, called with a dot as `p.manhattan()`; lesson 5 shows what `&self` means for ownership. Inside the `impl`, `Self` is an alias for the type. A **trait** is a named set of methods a type can implement, like an interface, and `#[derive(Debug)]` asks the compiler to write the `Debug` trait for you, which is what `{:?}` printing uses.

```
#[derive(Debug)]
struct Point {
    x: i32,
    y: i32,
}

impl Point {
    fn new(x: i32, y: i32) -> Self {   // associated function
        Point { x, y }                  // no semicolon: the return value
    }
    fn manhattan(&self) -> i32 {        // method: called as p.manhattan()
        self.x.abs() + self.y.abs()
    }
}

fn main() {
    let p = Point::new(3, -4);
    println!("{:?} {}", p, p.manhattan()); // Point { x: 3, y: -4 } 7
    for i in 0..3 {
        print!("{i} ");                    // 0 1 2
    }
    println!();
}
```
*Output: Point { x: 3, y: -4 } 7, then 0 1 2. `p.manhattan()` is |3| + |-4| = 7.*

A Rust **enum** lists the variants a value can be, and unlike a C enum each variant can carry its own data. In C you would write a tagged union (a tag field next to a union) and nothing would stop you reading the wrong member. **match** compares a value against patterns in order, runs the arm of the first one that fits and binds the variant's data to names. Matches are **exhaustive**: if any variant is not covered, rustc rejects the program with E0004. The pattern `_` matches anything and serves as a catch-all arm.

**Animation: match picks the first pattern that fits**
1. `main` builds the `Rect` variant carrying w 2.0 and h 3.5 and passes it to `area`.
2. `match` tries the arms top to bottom. `Square(a)` does not fit a Rect, so that arm is skipped.
3. `Rect { w, h }` fits and binds w = 2.0 and h = 3.5. The arm's value 7 becomes the value of the match, which is the last expression of `area`, so it is returned.
4. `Square(3.0)` fits the first arm, binding a = 3.0, and returns 9.
5. `Empty` carries no data and matches the third arm. An f64 of 0.0 prints as 0.
6. Delete the `Empty` arm and the program no longer compiles: rustc reports E0004 because one variant is not covered. A forgotten case is a compile error, not a run-time surprise.

C signals *no value* with NULL or a sentinel such as -1, and nothing forces the caller to check. Rust has no null. Its standard library enum `Option<T>` has two variants: `Some(T)`, holding a value of type `T`, and `None`, holding nothing. `T` is a **type parameter**, a placeholder filled in at use: `Option<usize>` is an optional index, `Option<String>` an optional string. Because `Option<usize>` is a different type from `usize`, you cannot use the index without first handling `None`. The Book quotes Tony Hoare, who invented null references, calling them a billion-dollar mistake.

```
// &[i32] is a borrowed view of some i32 values (lesson 6)
fn find(xs: &[i32], target: i32) -> Option<usize> {
    for i in 0..xs.len() {
        if xs[i] == target {
            return Some(i);
        }
    }
    None
}

fn main() {
    let xs = [7, 3, 9];
    match find(&xs, 9) {
        Some(i) => println!("found at {i}"), // found at 2
        None => println!("not found"),
    }
    println!("{:?}", find(&xs, 4));         // None
}
```
*The function returns `Some(i)` or `None`, and the caller's match must handle both.*

Errors work the same way. Where a C function returns -1 and sets `errno`, a Rust function returns `Result<T, E>`, an enum with `Ok(T)` for success and `Err(E)` for failure. The `?` operator after a Result unwraps an `Ok` and carries on, or returns the `Err` from the whole function at once, as if you had written `return Err(e)` (converting the error type through the `From` trait if needed). `?` works only inside a function that itself returns a `Result`, an `Option`, or another type that supports `?`.

```
use std::num::ParseIntError;

fn parse_port(s: &str) -> Result<u16, ParseIntError> {
    let n: u16 = s.trim().parse()?;   // on Err: return it to the caller now
    Ok(n)
}

fn main() {
    println!("{:?}", parse_port("8080"));  // Ok(8080)
    println!("{:?}", parse_port("80x"));   // Err(ParseIntError { kind: InvalidDigit })
    println!("{:?}", parse_port("70000")); // Err(ParseIntError { kind: PosOverflow })
    match parse_port("443") {
        Ok(p) => println!("port {p}"),     // port 443
        Err(e) => println!("bad port: {e}"),
    }
}
```
*Real output in the comments. "70000" is a valid number but does not fit in a u16 (max 65535), so it is an error too.*

Some failures are bugs rather than conditions to handle, such as an index past the end of an array. For those Rust **panics**, either from a failed check or from an explicit `panic!`. A name ending in `!`, like `println!` or `panic!`, is a **macro**: code the compiler expands before checking. `unwrap()` on an `Option` or `Result` means *give me the value or panic*; it is fine in examples and tests, and a crash waiting to happen on real input. Every later lesson is about ownership, which builds on everything here.

> **key:** Rust's types carry what C leaves to convention: `Option<T>` instead of NULL, `Result<T, E>` instead of -1 and errno, exhaustive `match` so no case is forgotten, and `let` immutable unless you write `mut`. Ownership, next, does the same for *who frees this*.

**Quiz:** You add a variant `Triangle { b: f64, h: f64 }` to `Shape` but do not touch `area`. What happens?
A. `area` returns 0.0 for a triangle, the default for an unmatched value
B. It compiles with a warning and panics when a triangle reaches the match
C. The match falls through to the next arm, as a C switch without break does
D. rustc rejects the program with E0004, because the match no longer covers every variant

*Answer:* D. rustc rejects the program with E0004, because the match no longer covers every variant. Matches are exhaustive and checked at compile time. Adding a variant makes every match on the type that lacks it (and lacks a `_` arm) a compile error, which points you at each place that needs a decision. There is no default value and no fall-through.

**Quiz:** `parse_port("80x")` runs `let n: u16 = s.trim().parse()?;` and the parse fails. What happens next?
A. `parse_port` returns `Err(...)` to its caller immediately, and `Ok(n)` is never reached
B. `n` is set to 0 and the function continues
C. The program panics with an InvalidDigit message
D. `?` skips the bad character and parses "80"

*Answer:* A. `parse_port` returns `Err(...)` to its caller immediately, and `Ok(n)` is never reached. `?` on an `Err` returns that error from the enclosing function at once, like `return Err(e)`. The caller decides what to do; in the example it prints the debug form of the error. Panicking is what `unwrap()` would do instead.

## Lesson 2: Who frees this memory? Ownership and drop

In C you call `malloc` to get heap memory and `free` to give it back, and the compiler checks neither. Three classic bugs follow: a **leak** (never calling `free`), a **double free** (calling `free` twice on the same pointer), and a **use after free** (reading through a pointer whose memory was already freed). All three come from one question C leaves to the programmer: *who is responsible for freeing this block, and when?*

Garbage-collected languages such as Java and Go answer it at run time: a garbage collector (GC for short) periodically traces which objects can still be reached from the program's variables and frees the rest. Rust answers it at **compile time** with a small set of rules called **ownership**, so there is no collector running and no manual `free`. The Rust Book (The Rust Programming Language, the official Rust tutorial) states the rules in three lines:

1. Each value in Rust has an **owner** (a variable or field that holds it).
2. There can only be one owner at a time.
3. When the owner goes out of scope, the value will be **dropped** (its cleanup code runs and its memory is released).

Take the running example of this course, a growable string. `String` is a small fixed-size header plus a heap buffer. The header has three machine words (a word is the size of a pointer, 8 bytes on a 64-bit target): a **pointer** to the heap buffer, a **length** (bytes in use) and a **capacity** (bytes reserved in the buffer). The standard library function `std::mem::size_of::<String>()` reports a type's size in bytes, and on a 64-bit target it gives 24, i.e. 3 x 8 bytes. The header lives wherever the variable lives (here, on the stack); the text lives on the heap.

```
fn main() {
    let mut s = String::with_capacity(8); // heap block of 8 bytes
    s.push_str("hello");                  // len 5, cap 8
    println!("{} {}", s.len(), s.capacity());
} // s goes out of scope: Rust calls drop, the heap block is freed
```
*Prints 5 8. There is no free call: the compiler inserts the drop at the closing brace.*

**Animation: One owner, one heap block, freed exactly once**
1. Before `s` exists there is no header and no heap block. Simplified picture: the allocator's own bookkeeping is not shown.
2. `String::with_capacity(8)` asks the allocator for 8 bytes. The stack header now holds ptr, len 0, cap 8; `s` is the owner of the heap block.
3. `push_str("hello")` writes 5 bytes into the existing block. Length becomes 5; capacity stays 8 because the text still fits.
4. At the closing brace the owner goes out of scope. Rust runs `drop` for the String, which returns the 8-byte block to the allocator. Exactly one free, at a point the compiler chose.

This is the same idea C++ calls RAII, short for Resource Acquisition Is Initialization: an object acquires its resource when it is created and releases it in its destructor, so the release is tied to the end of the object's scope. The difference in Rust is rule 2. Because a value has exactly one owner, there is exactly one place where it gets dropped, so a double free cannot be written in safe code. Safe code means ordinary Rust without the `unsafe` keyword; inside an `unsafe` block you may do things the compiler cannot check, such as dereferencing raw pointers, and the compiler trusts you there. The next lesson shows what the compiler does to keep rule 2 true when you assign a String to another variable.

When several owners leave scope together, Rust drops local variables in **reverse order of declaration** (as the Rust Reference, the official document that specifies the language's rules, says in its Destructors section). You can run your own code at that moment by implementing the `Drop` trait (traits were introduced in lesson 1), which is how files close and locks release automatically. In the figure below, `struct Noisy(&'static str);` is a **tuple struct**: its fields have no names and are read by position, as `self.0`. `&'static str` is the type of a string literal (lesson 6). `impl Drop for Noisy` is how a type implements a trait: the block supplies the trait's methods, here `drop`.

**Animation: Drop order at the end of a scope**
1. Three owners are created in order a, b, c. Nothing has been dropped yet.
2. At the closing brace the last declared value goes first: `_c` is dropped.
3. Then `_b`, then `_a`. Reverse order means a value declared later (which might refer to earlier ones) is always cleaned up first.

> **key:** Ownership answers C's question *who frees this, and when?* statically: the single owner frees it, at the end of the owner's scope. No `free` calls, no collector.

> **warn:** Ownership is not about the stack versus the heap as such. A `String` header can live on the stack, in a `Vec` (Rust's growable array), or inside a struct field; wherever it lives, that location is the owner, and the heap block is freed when that owner is dropped.

**Quiz:** A function creates `let s = String::from("hi");` and returns normally without doing anything else with `s`. What happens to the heap bytes?
A. They are freed when the function returns, because `s` (the owner) goes out of scope and is dropped
B. They leak, because there is no explicit free
C. They are freed later when the garbage collector runs
D. They stay allocated until the program exits

*Answer:* A. They are freed when the function returns, because `s` (the owner) goes out of scope and is dropped. Rule 3: when the owner goes out of scope the value is dropped, and dropping a String frees its heap buffer. Rust has no tracing garbage collector, and nothing waits until exit.

**Quiz:** Three local variables `x`, `y`, `z` (declared in that order) all implement `Drop`. In what order do their `drop` methods run at the end of the block?
A. x, y, z
B. Unspecified; it depends on the optimizer
C. z, y, x

*Answer:* C. z, y, x. Locals are dropped in reverse order of declaration, as specified in the Rust Reference. This is deterministic, not up to the optimizer.

## Lesson 3: Moves, Copy and clone: why let s2 = s1 kills s1

Ownership says one owner at a time. So what should `let s2 = s1;` do when `s1` is a String? Copying the 24-byte header would leave two headers pointing at the same heap block, and both owners would free it at scope end: the double free from C. Copying the heap bytes too (a **deep copy**) would be safe but could be very expensive, and it would happen silently on every assignment.

**Predict:** In C, `char *a = malloc(8); char *b = a; free(a); free(b);` is a double free. Rust compiles `let s1 = String::from("hi"); let s2 = s1;`. What does it do to avoid the same bug?

*Answer:* It copies only the 24-byte header (pointer, length, capacity) and then treats **`s1` as no longer valid**. This is called a **move**: ownership of the heap block transfers to `s2`. Only `s2` will drop it, so there is one free. Any later use of `s1` is a compile error. rustc reports it as `E0382` (borrow of moved value).

**Animation: let s2 = s1 moves ownership; clone allocates**
1. `let s1 = String::from("hi")`: s1 owns heap block A (len 2, cap 2).
2. `let s2 = s1`: the 3 header words are copied (24 bytes). For a moment two headers point at block A, which is exactly the double-free setup.
3. So the compiler marks s1 as moved-from. It is never read again and never dropped. Only s2 owns block A, so it is freed once. No heap bytes were copied.
4. To get two independent strings, write `let s3 = s2.clone();` (the top row now shows s3's header): it allocates block B and copies the bytes. Two owners, two blocks, two frees, all correct.

In the last scene read the top header as `s3`, the result of `let s3 = s2.clone();`. Moves happen in three places, not just `let`: assigning (`let b = a;`), **passing an argument** by value (`take(s)`), and **returning** a value from a function. After `take(s)`, the function parameter owns the string, and it is dropped when `take` returns unless `take` hands it back.

```
fn take(s: String) { println!("{s}"); } // s dropped here

fn main() {
    let s = String::from("hi");
    take(s);                 // ownership moves into take
    println!("{}", s.len()); // error[E0382]: borrow of moved value: `s`
}
```
*Checked with rustc: the last line is rejected with E0382.*

Why not just deep-copy every time? Cost. A move always copies the fixed-size header, 24 bytes for a String, whatever the text length. A clone copies the header and then allocates and copies every byte of the buffer. For a 1000-byte string that is 24 header bytes plus 1000 buffer bytes, 1024 bytes copied in all, plus one allocation.

**Animation: Bytes copied: move vs clone of a String**
1. Small strings: move copies the 24-byte header, clone copies the header plus 5 heap bytes (29 B) and also makes an allocation.
2. Large strings: a move still copies only 24 bytes, while a clone copies 1024. This is why Rust makes moves implicit and cheap and makes clones explicit and visible. Simplified: counts header and payload bytes, not allocator overhead.

Some types never need this machinery. An `i32` (lesson 1's signed 32-bit integer) is just 4 bytes with no heap part, so copying it is complete and harmless. Such types implement the **`Copy`** trait: assignment duplicates the bits and the original stays usable. Integers, floats, `bool`, `char`, shared references `&T` (a read-only pointer to a value of any type `T`; next lesson), and tuples or structs made only of `Copy` parts can be `Copy`. The standard library docs give the limit: any type that implements `Drop` cannot be `Copy`, because it manages a resource beyond its own bytes, and `&mut T` is not `Copy` because a copy would alias a mutable reference (two live pointers to the same memory that can both write).

```
let x = 5;
let y = x;               // i32 is Copy: bits duplicated
println!("{x} {y}");     // fine, prints 5 5

let s1 = String::from("hi");
let s2 = s1.clone();     // explicit deep copy
println!("{s1} {s2}");   // fine, prints hi hi
```

> **warn:** A move is not a deep copy and not a pointer trick at run time. It is a shallow copy of the value's bytes **plus** a compile-time rule that the source is dead. The heap block never moves.

> **key:** Assigning, passing, or returning a non-`Copy` value moves it. To keep using the original, either `clone()` it (pay for a copy) or lend it out with a reference (next lesson).

You opt your own type into `Copy` with `#[derive(Clone, Copy)]` above its definition, the same `derive` as `Debug` in lesson 1. It only works when every field is itself `Copy`, and `Copy` requires `Clone`, so every copyable type also offers the explicit `clone()`. One type that is never `Copy` is `Box<T>`: a pointer that owns a single value of type `T` on the heap and frees it when the box is dropped, so copying its bits would create two owners of one heap value.

**Quiz:** Which line fails to compile?

```
let s = String::from("hi");
for _ in 0..2 {
    drop(s);
}
```
A. None; `drop` is special and can be called twice
B. `drop(s)`, because the first iteration moves `s` into `drop` and the second iteration uses a moved value
C. `for _ in 0..2`, because loops cannot capture Strings

*Answer:* B. `drop(s)`, because the first iteration moves `s` into `drop` and the second iteration uses a moved value. `drop` is an ordinary function taking its argument by value, so the first call moves `s`. The compiler sees the loop can run again and reports E0382 (use of moved value). This is a double free the compiler caught.

**Quiz:** You define `struct Meters(f64);` and want `let b = a;` to leave `a` usable. What is the cleanest fix?
A. Add `#[derive(Clone, Copy)]` to `Meters`, since its only field is `Copy`
B. Implement `Drop` for `Meters` so it is cleaned up properly
C. Wrap it as `Box<Meters>` so assignment copies the box

*Answer:* A. Add `#[derive(Clone, Copy)]` to `Meters`, since its only field is `Copy`. A type can be `Copy` when all its components are `Copy`, and `f64` is. `Copy` requires `Clone`, hence both derives. Implementing `Drop` would make `Copy` impossible, and `Box` is never `Copy`.

## Lesson 4: Borrowing: many readers or one writer

Moving a String into every function that only wants to read it would be painful: you would have to return it back each time. Rust instead lets you **borrow**. `&s` creates a **shared reference** (also called an immutable borrow): a pointer that lets you read `s` without owning it. `&mut s` creates a **mutable reference**: a pointer that lets you modify `s` without owning it. When a reference goes out of scope nothing is dropped, because it never owned the value.

```
fn calc_len(s: &String) -> usize { s.len() }      // reads only
fn change(s: &mut String) { s.push_str(", world"); } // modifies

fn main() {
    let mut s = String::from("hello");
    let n = calc_len(&s);  // borrow, s still owned by main
    change(&mut s);        // mutable borrow
    println!("{s} {n}");   // hello, world 5
}
```
*A reference is one pointer wide (8 bytes on 64-bit), smaller than the 24-byte String it points to.*

Borrowing comes with one rule, quoted from the Rust Book: **at any given time, you can have either one mutable reference or any number of immutable references.** Many readers, or exactly one writer, never both. Rust programmers shorten this to **shared XOR mutable**, where XOR (exclusive or) means one or the other but not both. The part of the compiler that enforces it is called the **borrow checker**. The Book's motivation is the **data race**, which happens when two or more pointers access the same data at the same time, at least one of them writes, and nothing synchronizes the accesses. The rule makes the first two conditions impossible to combine. Lesson 10 shows the rule at work across threads.

The rule also stops a single-threaded bug that C programmers know well. A `Vec` stores its elements contiguously. You build one with the `vec!` macro, as in `vec![1, 2, 3]`. When `push` finds the vector full (length equals capacity), it needs a bigger block: the allocator may grow it in place, or allocate a new block, copy the elements over, and free the old one. In the second case any pointer into the old block now dangles. rustc reports the borrow conflict below as `E0502`: cannot borrow `v` as mutable because it is also borrowed as immutable.

**Animation: Why a reference into a Vec blocks push**
1. `let mut v = vec![1, 2, 3];` gives length 3 and capacity 3 (measured). `let first = &v[0];` points into the old block.
2. `v.push(4)` finds the block full, so it allocates a larger one (capacity 6 here; the growth strategy is not guaranteed) and copies the elements.
3. The old block is freed. In C, reading `*first` now is a use after free. In Rust the program never gets here: `push` needs `&mut v` while `first` (a shared borrow) is still used, so the compiler reports E0502.

```
let mut v = vec![1, 2, 3];
let first = &v[0];
v.push(4);            // error[E0502]: cannot borrow `v` as mutable
                      // because it is also borrowed as immutable
println!("{first}");
```
*Rejected by rustc. The Book (ch. 8.1) explains it with exactly this reallocation argument.*

How long does a borrow last? Not until the closing brace. A reference's scope runs **from where it is created to the last place it is used**. This is the **non-lexical lifetimes** (NLL) design from RFC 2094 (an RFC, Request for Comments, is a numbered design proposal the Rust project accepts before changing the language). Lexical means following the source text's brace-delimited blocks, which is how borrows used to be scoped; here lifetime just means how long a borrow is live, covered fully in lesson 7. NLL made the borrow checker reason over the control-flow graph (which statement can run after which) instead. In the example below, the shared borrows end at the first `println!`, so the later `&mut` borrow does not overlap them.

```
let mut s = String::from("hi");   // line 1
let r1 = &s;                       // line 2
let r2 = &s;                       // line 3
println!("{r1} {r2}");             // line 4: last use of r1, r2
let r3 = &mut s;                   // line 5
r3.push_str("!");                  // line 6
println!("{r3}");                  // line 7: prints hi!
```

**Animation: Borrows live from creation to last use**
1. Time axis is source lines. The owner `s` is live for the whole block. r1 and r2 are live from lines 2 and 3 through their last use on line 4.
2. r3 is created on line 5, after both shared borrows have ended. One writer, no readers at the same time: the program compiles and prints hi!.
3. Add `println!("{r1}")` on a new line 8. Now r1 stays live through line 8, overlapping r3 from line 5: a reader and a writer at once, so rustc reports E0502 at line 5.

> **key:** Shared XOR mutable: any number of `&T`, or exactly one `&mut T`, never both at the same point in the program. A borrow is live from creation to last use.

> **warn:** The rule is not "only one reference to a variable per function". Sequential borrows are fine, as are many shared ones. The error only appears when a `&mut` borrow overlaps any other live borrow of the same value.

**Quiz:** Which snippet compiles?
A. `let a = &mut s; let b = &mut s; a.push('x'); b.push('y');`
B. `let a = &s; s.push('x'); println!("{a}");`
C. `let a = &mut s; a.push('x'); let b = &mut s; b.push('y');`
D. `let a = &s; let b = &mut s; println!("{a}{b}");`

*Answer:* C. `let a = &mut s; a.push('x'); let b = &mut s; b.push('y');`. In option 3, `a` is last used before `b` is created, so the two mutable borrows do not overlap. Option 1 is E0499 (two live `&mut`). Options 2 and 4 are E0502 (a shared borrow is still used after a mutable one starts).

**Quiz:** A colleague says the Vec error is pointless in single-threaded code because no other thread can touch `v`. What is the best reply?
A. They are right; the check only matters with threads
B. `push` may reallocate and free the old buffer, so `first` could dangle even with one thread
C. `push` always copies the vector, so `first` becomes stale but still safe to read

*Answer:* B. `push` may reallocate and free the old buffer, so `first` could dangle even with one thread. Reallocation frees the old block, so the shared reference could point at freed memory: a use after free with no threads involved. `push` only reallocates when length equals capacity, which is exactly why the danger is easy to miss in testing.

## Lesson 5: Ownership in methods and loops: self, &self, &mut self and for

The last lesson's rules appeared on free functions (functions not attached to a type) taking `&String` or `&mut String`. Most borrow errors in real code come from methods and loops instead, and they follow exactly the same rules. A method's first parameter is `self` (lesson 1), and its three forms are the three ways to take any parameter: `&self` borrows the value to read it, `&mut self` borrows it to modify it, and plain `self` takes ownership, so the method **consumes** the value. The Book notes that taking `self` is rare and mostly used when a method turns the value into something else.

```
struct Inventory {
    items: Vec<String>,
}

impl Inventory {
    fn new() -> Self { Inventory { items: Vec::new() } }
    fn add(&mut self, item: String) { self.items.push(item); } // modify
    fn count(&self) -> usize { self.items.len() }              // read
    fn into_items(self) -> Vec<String> { self.items }          // consume
}

fn main() {
    let mut inv = Inventory::new();
    inv.add(String::from("rope"));
    inv.add(String::from("lamp"));
    println!("{}", inv.count());   // 2
    let items = inv.into_items();  // inv is moved into the method
    println!("{:?}", items);       // ["rope", "lamp"]
    // inv.count();                // error[E0382]: borrow of moved value: `inv`
}
```
*Checked with rustc: uncommenting the last line gives E0382, because `into_items` took ownership of `inv`.*

At the call site all three forms look the same. When you write `inv.add(...)`, Rust adds the `&mut` for you (the Book calls this automatic referencing): it reads the receiver type from the signature and borrows `inv` accordingly. So the signature, not the call, tells you what happens. After `inv.into_items()` the variable `inv` is moved-from, just as after passing a String to a function by value.

**Predict:** `v` is a `Vec<String>`. After `for s in v { println!("{s}"); }` the next line is `println!("{}", v.len());`. Does it compile?

*Answer:* **No**: E0382, borrow of moved value `v`. rustc's note says why: `v` moved due to this implicit call to `.into_iter()`. A `for` loop turns its target into an **iterator** (an object that hands out items one at a time), and `into_iter` takes `self`, so the loop owns the Vec. Each String is moved out to `s` and dropped at the end of its pass. rustc suggests `for s in &v` instead.

So there are three loop forms, one per kind of access. `for s in &v` yields `&String`: read each element while `v` keeps ownership. `for s in &mut v` yields `&mut String`: change each element in place. `for s in v` yields `String`: the loop consumes the Vec and owns each element in turn. Pick the form by what the body needs, the same way you would pick a parameter type.

```
let mut v = vec![String::from("a"), String::from("b")];
for s in &mut v { s.push('!'); }        // s: &mut String
for s in &v { print!("{s} "); }         // s: &String, prints a! b!
for s in v { print!("{} ", s.len()); }  // s: String, prints 2 2
// v.len();  // error[E0382]: borrow of moved value: `v`
```
*Inside main, checked with rustc. The first loop appends to each String in place, the second reads, the third consumes.*

**Animation: Who owns each String in the three loop forms**
1. `v` owns two Strings, "a" and "b". No loop has started.
2. `for s in &mut v`, first pass: `s` is a `&mut String` pointing at v[0], and `push('!')` changes that String in place. `v` still owns it.
3. Second pass: `s` now points at v[1]. When the loop ends the mutable borrow ends too, and both Strings are still owned by `v`.
4. `for s in &v`: `s` is a shared reference to each element in turn. Reading only, so any number of such borrows could coexist.
5. `for s in v`: the whole Vec moves into the loop's hidden iterator, which moves v[0] out into `s`. Now `s` owns "a!" and drops it when this pass ends.
6. Second pass: "a!" was already dropped, and `s` owns "b!". After the loop every String has been dropped once, and `v` is moved-from: any later use is E0382.

Indexing never moves an element out. For a `Vec<String>`, `let s = v[0];` is E0507, cannot move out of index of `Vec<String>`: moving the String out would leave a hole that the Vec would later drop as if it still owned it. (For a `Copy` element such as `i32`, the same line just copies the bits.) Four fixes, by what you need: borrow it with `&v[0]`; copy it with `v[0].clone()`; take it with [`std::mem::take`](https://doc.rust-lang.org/std/mem/fn.take.html), which replaces it with the type's default value, an empty String; or remove it with `v.remove(0)`, which shifts every later element left, costing time proportional to their number.

```
let mut v = vec![String::from("ann"), String::from("bo"), String::from("cy")];
// let s = v[0];  // error[E0507]: cannot move out of index of `Vec<String>`
let r = &v[0];                      // 1. borrow it
println!("{r}");                    // ann
let c = v[0].clone();               // 2. copy it
let t = std::mem::take(&mut v[1]);  // 3. take it, leave an empty String
let x = v.remove(0);                // 4. remove it, shift the rest left
println!("{c} {t} {x} {:?}", v);    // ann bo ann ["", "cy"]
```
*Inside main, checked with rustc. After `take` the Vec holds ["ann", "", "cy"]; after `remove(0)` it holds ["", "cy"].*

Struct fields can move one at a time. `let n = u.name;` moves only the `name` field out of `u`, which Rust by Example calls a **partial move**. The fields that did not move, like `u.age`, stay usable, but `u` as a whole does not (E0382, borrow of partially moved value). A type that implements `Drop` cannot be partially moved from, because its `drop` method would later need the whole value.

```
#[derive(Debug)]
struct User { name: String, age: u8 }

fn main() {
    let u = User { name: String::from("ana"), age: 30 };
    let n = u.name;              // moves just the name field
    println!("{n} {}", u.age);   // fine: age was not moved, prints ana 30
    println!("{:?}", u);         // error[E0382]: borrow of partially moved value: `u`
}
```
*The last line is rejected; delete it and the program prints ana 30.*

The last classic is changing a Vec while a loop reads it: `for x in &v { if *x == 2 { v.push(20); } }` is E0502. The loop holds a shared borrow of `v` for its whole run, and `push` needs `&mut v`; this is lesson 4's reallocation bug, since a push could move the buffer the loop is walking. One fix loops over indexes, so each `v[i]` and each `push` is a separate short borrow. Another states the change as one call, such as `retain`, which keeps only the elements a test accepts. The test is a **closure**, a small inline function written `|x| ...` (lesson 10).

```
let mut v = vec![1, 2, 3];
// for x in &v { if *x == 2 { v.push(20); } }  // error[E0502]

let n = v.len();
for i in 0..n {                  // indexes: no borrow held across iterations
    if v[i] == 2 { v.push(20); }
}
println!("{:?}", v);             // [1, 2, 3, 20]
v.retain(|x| x % 2 == 1);        // keep only the odd numbers
println!("{:?}", v);             // [1, 3]
```
*Inside main, checked with rustc. The index loop runs to the original length n = 3, so the pushed 20 is not visited.*

> **key:** A method signature is an ownership contract: `&self` reads, `&mut self` modifies, `self` consumes. A `for` loop over `v` consumes it; over `&v` or `&mut v` it borrows.

> **warn:** `.clone()` makes most of these errors disappear, but for E0507 a borrow (`&v[0]`) is usually what you meant. Clone only when you need an independent String that outlives the Vec or changes separately from it.

**Quiz:** `v` is a `Vec<String>` with three elements. Which line compiles on its own?
A. `let s = v[1];`
B. `for s in v {}` followed by `println!("{}", v.len());`
C. `let s: &String = &v[1];`
D. `let first = &v[0]; v.push(String::new()); println!("{first}");`

*Answer:* C. `let s: &String = &v[1];`. Borrowing an element is fine. Option 1 is E0507 (cannot move out of an index). Option 2 is E0382, because the loop consumed `v`. Option 4 is E0502: `first` is still used after `push` needs `&mut v`.

**Quiz:** A builder type has `fn finish(self) -> Report`, and you call `let r = builder.finish();`. What can you do with `builder` afterwards?
A. Nothing: it was moved into `finish`, so any later use is E0382
B. Read its fields, since only its methods are consumed
C. Call `finish` again, because methods can always be called repeatedly
D. Use it until the end of the scope, where it is dropped

*Answer:* A. Nothing: it was moved into `finish`, so any later use is E0382. A `self` receiver takes ownership, exactly like passing the value to a function by value. `builder` is moved-from after the call, and the method decided what happened to its contents (here, turning them into a `Report`).

## Lesson 6: Slices and why references cannot dangle

A **slice** is a reference to a contiguous part of a collection instead of the whole thing. A string slice has type `&str`. Its pointer is a **fat pointer**: two words, a pointer to the first byte and a length, so `size_of::<&str>()` is 16 on 64-bit, compared to 8 for `&String`. Range syntax `&s[start..end]` includes `start` and stops before `end`, so the length is `end - start`.

**Predict:** A function `first_word(s: &String) -> usize` returns the index where the first word ends (5 for "hello world"). The caller then calls `s.clear()` and later uses the 5 to slice `s`. What goes wrong, and would the compiler notice?

*Answer:* The index 5 is just a number with no connection to `s`. After `s.clear()` the string is empty and slicing `0..5` would panic at run time, and the compiler cannot notice because a `usize` does not borrow anything. Returning a **slice** `&str` instead ties the result to `s` through a borrow, so the same mistake becomes a compile error.

**Animation: first_word returns a slice that borrows s**
1. `s = String::from("hello world")`: 11 bytes. The underscore marks the space. `first_word` scans for byte 32 (space) and finds it at index 5.
2. It returns `&s[0..5]`: a fat pointer (ptr to index 0, len 5). No bytes are copied; the slice points into the String's own buffer.
3. Calling `s.clear()` needs `&mut s` while `word` (a shared borrow) is still used later. Rust rejects this with E0502, so the slice can never outlive the data it views.

```
fn first_word(s: &str) -> &str {
    for (i, &b) in s.as_bytes().iter().enumerate() {
        if b == b' ' { return &s[..i]; }
    }
    &s[..]
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);
    s.clear();            // error[E0502]: cannot borrow `s` as mutable
    println!("{word}");   // ...because `word` still borrows it
}
```
*Taking `&str` (not `&String`) lets the function accept both String slices and string literals.*

The loop in `first_word` packs several pieces of syntax together. `s.as_bytes()` views the text as a byte slice, `.iter()` yields a reference to each byte in turn, and `.enumerate()` pairs each one with its index, producing tuples `(index, &byte)`. The pattern `(i, &b)` takes the tuple apart, and its `&b` copies the byte out of the reference. `b' '` is a byte literal, the `u8` value 32 for a space. `&s[..i]` omits the start of the range, so it means `&s[0..i]`, and `&s[..]` is the whole string.

A string literal like `"hello"` is also a `&str`: a slice pointing into the program binary, valid for the whole run. Its full type is `&'static str`, where `'static` is the lifetime meaning "lives for the entire program". A lifetime is the stretch of the program during which a reference must stay valid, and a lifetime name starts with an apostrophe; lesson 7 covers them, and lesson 8 shows what `'static` means as a bound.

The opposite mistake is returning a reference to something that dies at the end of the function. In C, returning the address of a local array compiles and dangles. Rust refuses with E0106, missing lifetime specifier: the returned reference has no input it could borrow from.

```
fn dangle() -> &String {      // error[E0106]: missing lifetime specifier
    let s = String::from("hi");
    &s                          // s is dropped at the end of dangle
}

fn no_dangle() -> String {      // fix: return the owned value (a move)
    String::from("hi")
}
```

**Animation: Owned versus borrowed return values**
1. `dangle` creates a local String and tries to hand back a reference to it.
2. At the closing brace the owner `s` is dropped, so the reference would point at freed memory. The compiler has nothing that outlives the call to tie the reference to, so it stops with E0106.
3. The fix is to return the owned value. Returning moves ownership to the caller, so nothing is dropped at the end of `no_dangle`.

> **tip:** Prefer `&str` over `&String` and `&[T]` (a slice of `T` values) over `&Vec<T>` in parameters. A `&String` coerces to `&str` automatically, so the function becomes strictly more general at no cost.

**Quiz:** `let s = String::from("hello world"); let w = &s[6..11];` What does `w` hold?
A. A new heap allocation containing "world"
B. A pointer to byte 6 and length 11
C. A copy of the whole String header
D. A pointer to byte 6 of `s`'s buffer and length 5

*Answer:* D. A pointer to byte 6 of `s`'s buffer and length 5. Slices never copy data. The range 6..11 starts at index 6 and stops before 11, so the length is 11 - 6 = 5, which is "world".

**Quiz:** Why does returning `&s[0..5]` from `first_word` prevent the clear-then-use bug, when returning the index 5 did not?
A. Slices are copied, so clearing `s` does not affect them
B. The slice is a borrow of `s`, so any `&mut s` (like `clear`) while it is still used is a compile error
C. `clear` checks at run time whether slices exist

*Answer:* B. The slice is a borrow of `s`, so any `&mut s` (like `clear`) while it is still used is a compile error. The borrow checker tracks the slice as a shared borrow of `s`. `clear` needs a mutable borrow, and shared XOR mutable makes the overlap illegal. There is no run-time check involved.

## Lesson 7: Lifetimes: tying a returned reference to its inputs

Every reference has a **lifetime**: the region of the program during which it must stay valid. Inside one function the compiler infers lifetimes. Across a function boundary it sometimes cannot, because it does not see the caller. The Book's example is `longest`, which returns whichever of two string slices is longer:

```
fn longest(x: &str, y: &str) -> &str {   // error[E0106]: missing lifetime specifier
    if x.len() > y.len() { x } else { y }
}
```

The returned reference comes from `x` or from `y` depending on run-time data, so the signature must say how its validity relates to the inputs. A **lifetime parameter** names that relationship. Writing `<'a>` and annotating all three references with `'a` says: the result is valid for a region in which *both* inputs are valid. When the caller passes concrete references, `'a` becomes the **smaller** (overlapping part) of their two lifetimes.

```
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

> **key:** Lifetime annotations do not change how long anything lives. They describe relationships between references so the borrow checker can verify each call site. The function body is checked against the signature, and callers are checked against the signature alone.

Now use it with two strings of different scopes. `s1` is "long string is long" (19 bytes) and lives for all of `main`. `s2` is "xyz" (3 bytes) and lives only inside an inner block.

```
let s1 = String::from("long string is long");  // line 1
let result;                                     // line 2
{                                               // line 3
    let s2 = String::from("xyz");               // line 4
    result = longest(s1.as_str(), s2.as_str()); // line 5
}                                               // line 6: s2 dropped
println!("{result}");                           // line 7
```

**Predict:** At run time `longest` would return `s1` (19 > 3), and `s1` is still alive on line 7. Does this compile?

*Answer:* **No.** rustc reports E0597: `s2` does not live long enough. The compiler does not run `len()`; it only knows from the signature that `result` is valid for `'a`, the smaller of the two input lifetimes. That is `s2`'s, which ends on line 6, but `result` is used on line 7. Moving the `println!` inside the inner block makes it compile and print the long string.

**Animation: 'a is the overlap of the input lifetimes**
1. Axis is source lines. `s1` is valid from line 1 to the end; `s2` only from line 4 until it is dropped at line 6.
2. At the call on line 5, `'a` must fit inside both input lifetimes, so it can extend at most to line 6, where `s2` dies.
3. `result` is used on line 7, outside `'a`. The use is not covered, so rustc reports E0597 even though the value actually returned is s1.
4. Fix: move the `println!` into the inner block (line 5.5 here). The use now lies inside `'a`, and the program compiles and prints the long string.

Most signatures need no annotations thanks to **lifetime elision** (elided means left out), three rules from the Rust Reference that the compiler applies to fill in lifetimes:

1. Each elided lifetime in the parameters becomes a distinct lifetime parameter.
2. If there is exactly one input lifetime, it is assigned to all elided output lifetimes.
3. In methods, if the receiver is `&self` or `&mut self`, its lifetime is assigned to all elided output lifetimes.

The receiver is a method's `self` parameter (lesson 5). `first_word(s: &str) -> &str` has one input, so rule 2 fills in the output. `longest` has two inputs and no `self`, so no rule applies and you must annotate.

**Quiz:** Which signature compiles **without** explicit lifetime annotations?
A. `fn pick(a: &str, b: &str) -> &str`
B. `fn make() -> &str`
C. `fn get(&self, key: &str) -> &str` (a method)
D. `fn both(a: &[u8], b: &[u8]) -> &[u8]`

*Answer:* C. `fn get(&self, key: &str) -> &str` (a method). Rule 3: the output takes the lifetime of `&self`. Options 1 and 4 have two input lifetimes and no receiver, and option 2 has no input lifetime at all, so elision cannot fill in the output in any of them (E0106).

**Quiz:** Change the signature to `fn first<'a>(x: &'a str, y: &str) -> &'a str { x }` and call `result = first(s1.as_str(), s2.as_str());` in the same program, still printing `result` on line 7 after `s2` is dropped. What happens?
A. E0597: `s2` does not live long enough, exactly as with `longest`
B. E0106: the output lifetime is ambiguous with two inputs
C. It compiles only if `y` is annotated with `'a` as well
D. It compiles and prints the long string, because `'a` ties the result to `x` alone

*Answer:* D. It compiles and prints the long string, because `'a` ties the result to `x` alone. The signature promises the result borrows only from `x`, so `'a` needs to cover just `s1`, which lives through line 7; `y` gets its own lifetime and may die early. The body is checked against that promise: returning `y` from this function would be E0621 (explicit lifetime required in the type of `y`). Both checked with rustc.

## Lesson 8: Structs that borrow: lifetimes in types and what 'static means

Every struct so far owned its fields. A struct can also hold a reference, for example a tokenizer that walks over a string without copying it. Then the struct needs a lifetime parameter, written like a type parameter: `struct Parser<'a> { input: &'a str }` reads *a Parser that borrows a str for some region 'a*. The Book's rule for such a struct: an instance cannot outlive the reference it holds. Methods go in `impl<'a> Parser<'a>`, where the first `<'a>` declares the name before it is used.

```
struct Parser<'a> {
    input: &'a str, // borrowed: a Parser cannot outlive this text
    pos: usize,     // byte offset of the next unread character
}

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self {
        Parser { input, pos: 0 }
    }

    // The token borrows the text ('a), not the parser (&mut self).
    fn next_token(&mut self) -> Option<&'a str> {
        let rest = self.input[self.pos..].trim_start();
        if rest.is_empty() {
            return None;
        }
        let len = rest.find(' ').unwrap_or(rest.len());
        self.pos = self.input.len() - rest.len() + len;
        Some(&rest[..len])
    }
}

fn main() {
    let text = String::from("let x = 5");
    let first;
    {
        let mut p = Parser::new(&text);
        first = p.next_token().unwrap();
        println!("{:?}", p.next_token());
    } // p is dropped here
    println!("{first}"); // fine: first borrows text, not p
}
```
*Prints Some("x") inside the block, then let after it. `unwrap_or(rest.len())` means: the index of the next space, or the rest's length if there is none.*

**Predict:** `next_token` returns `Option<&'a str>`. Suppose you drop the `'a` and write `Option<&str>`. Does `main` still compile?

*Answer:* **No**, two errors. With no annotation, elision rule 3 (lesson 7) ties the output to `&mut self`, so each token now borrows the *parser* mutably. rustc reports E0597 (`p` does not live long enough, since `first` is used after `p` is dropped) and E0499 (the second `next_token` needs `&mut p` while `first` still holds the first borrow). Writing `'a` says the token borrows the text, which outlives the parser.

**Animation: The token borrows the text, not the parser**
1. Axis is source lines of the program above. `text` lives from line 24 to the end of main; the parser `p` only from line 27 until it is dropped at line 30.
2. With `Option<&'a str>`, the token `first` (line 28) borrows `text`. Its last use on line 31 lies inside text's lifetime, so the program compiles.
3. With the elided signature, `first` borrows `p` instead. Its use on line 31 comes after `p` is dropped on line 30 (E0597), and it overlaps the second `&mut p` call on line 29 (E0499).

The struct itself is held to the same rule. If the `String` it views is dropped first, any later use of the struct is rejected, with the same E0597 you saw for `longest`:

```
struct Parser<'a> { input: &'a str }

fn main() {
    let p;
    {
        let text = String::from("let x = 5");
        p = Parser { input: &text }; // error[E0597]: `text` does not live long enough
    } // text dropped here
    println!("{}", p.input);
}
```
*Rejected by rustc. In C the struct would hold a dangling pointer to freed memory.*

Borrowed or owned fields is a design choice. A borrowed `&'a str` field makes the struct cheap to create, with no allocation or copy, but ties it to its source: it cannot be returned past the source's scope or kept after the source is gone. An owned `String` field costs an allocation and a copy, and the struct is self-contained. The Book's `User` struct uses owned `String` fields on purpose, so that each instance owns all its data and that data stays valid as long as the struct does. Borrowed fields suit short-lived views over data someone else owns, such as a parser or an iterator.

**Animation: A borrowing struct versus an owning struct**
1. The Parser holds a reference into text's buffer. Creating it copied nothing, but its lifetime `'a` must fit inside text's.
2. If `text` is dropped while the Parser is still used, the reference would dangle. The checker turns that into E0597 at compile time.
3. An owning struct allocates its own copy of the text. It costs an allocation, but the struct can be stored, returned or sent anywhere without lifetime parameters.

Lesson 6 met `'static` on string literals: `&'static str` is a reference valid for the whole program, because the text sits in the binary. The same name also appears as a **bound** on a type, `T: 'static`, and there it means something weaker. In `fn keep<T: 'static>(t: T)`, `T` is a type parameter that the caller fills in (the function is **generic**), and the bound restricts it to types holding no borrows shorter than the whole program. Rust by Example puts it this way: any owned data always passes a `'static` bound, but a reference to that owned data generally does not.

```
fn keep<T: 'static>(_t: T) {}

fn main() {
    let owned = String::from("hi");
    keep(String::from("x")); // owned String, no borrows inside: ok
    keep("literal");         // &'static str: ok
    keep(5);                 // i32: ok
    keep(&owned);            // error[E0597]: `owned` does not live long enough
}                            //   argument requires that `owned` is borrowed for `'static`
```
*Checked with rustc: only the last call is rejected.*

> **warn:** `T: 'static` does not mean the value lives forever. An owned `String` satisfies the bound and is still dropped at the end of its owner's scope. The bound only says the receiver may keep the value as long as it likes, because nothing inside it can dangle. `thread::spawn` puts this bound on its closure (lesson 10).

> **key:** A lifetime parameter on a struct marks it as a view into data it does not own, and the checker keeps every use of the view inside the data's lifetime. Return `&'a T` from a method to tie the result to the data rather than to the struct.

**Quiz:** Does `String` satisfy the bound `T: 'static`?
A. No: only string literals are `'static`
B. Yes: it owns its data and holds no borrows, even though it is dropped at the end of its scope
C. Only if it is created at the top of `main`
D. Only after it is wrapped in a `Box`

*Answer:* B. Yes: it owns its data and holds no borrows, even though it is dropped at the end of its scope. A `'static` bound asks that the type contain no short-lived references. Owned data always passes it. Being `'static` as a bound says nothing about how long a particular value lives; the String is still dropped by its owner.

**Quiz:** A struct holds a borrowed field: `struct Parser<'a> { input: &'a str }`. What does the `'a` promise?
A. The `Parser` lives for the whole program
B. The `input` string is copied into the `Parser`
C. A `Parser` value cannot outlive the string data that `input` borrows
D. The `Parser` owns the string and will drop it

*Answer:* C. A `Parser` value cannot outlive the string data that `input` borrows. A lifetime parameter on a struct ties the struct's validity to the borrowed data. The struct does not own the string, and nothing is copied. The checker rejects any use of the `Parser` after the borrowed string is dropped.

## Lesson 9: When the checker says no: clone, Rc and RefCell

The borrow checker is **conservative**: it accepts only programs it can prove safe, so some correct programs are rejected (the `longest` example showed one). Rust gives you three kinds of escape route, each trading something away. Knowing which one to reach for is most of everyday Rust.

**Animation: Choosing a tool when the borrow checker says no**
1. First choice: borrow. If the user of the value finishes before the owner is dropped, a reference costs nothing at run time and the compiler proves it safe.
2. If the data is cheap to copy or the copy must outlive the original, `clone()` gives an independent owner. Cost: an allocation and a byte copy.
3. If several parts of the program must keep the value alive and none is clearly the owner, `Rc<T>` counts owners and drops the value when the count reaches zero. Single-threaded only; values behind it are read-only.
4. To mutate through shared ownership, put a `RefCell<T>` inside. It enforces shared XOR mutable at run time and panics on a violation instead of refusing to compile.

Before sharing, one more single-owner pointer: `Box<T>` from lesson 3, which owns one value on the heap. Besides moving large values off the stack, its main job is **recursive types**. Take a **cons list** (a linked list from Lisp: each node holds a value and the rest of the list). Written as `enum List { Cons(i32, List), Nil }` it is rejected with E0072, recursive type has infinite size: to size a `Cons`, the compiler needs the size of a `List`, which may be a `Cons` again, forever. A Box is a pointer whose size does not depend on what it points to, so `Cons(i32, Box<List>)` breaks the chain.

```
// enum List { Cons(i32, List), Nil }
// error[E0072]: recursive type `List` has infinite size

enum List {
    Cons(i32, Box<List>),
    Nil,
}
use List::{Cons, Nil};

fn sum(l: &List) -> i32 {
    match l {
        Cons(v, rest) => v + sum(rest),
        Nil => 0,
    }
}

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("{} {}", sum(&list), std::mem::size_of::<List>()); // 6 16
}
```
*Checked with rustc: prints 6 16. The 16 bytes measured here are a 4-byte i32, padding, and an 8-byte pointer on a 64-bit target; Rust does not promise this layout.*

`Rc<T>` (reference counted) is the Book's tool for values with several owners, such as nodes in a graph. `Rc::clone(&a)` does not deep-copy; it increments a count, and the value is dropped only when the count reaches zero. The Book notes it is for single-threaded scenarios only (the thread-safe version is `Arc<T>`, atomically reference counted, which updates its count with atomic instructions so threads can share it). `Rc` only hands out shared access.

The Book's counting example shares one list between two others: `a` is 5 then 10, while `b` (3 then a) and `c` (4 then a) both point at `a` instead of copying it. With a `Box` this is impossible, since `b` would move `a` and leave nothing for `c`. With `Rc`, each `Rc::clone` adds an owner, and `Rc::strong_count` reports how many there are. You never call anything to decrease it: `Rc`'s `Drop` implementation does that when an owner goes out of scope.

```
use std::rc::Rc;

enum List {
    Cons(i32, Rc<List>),
    Nil,
}
use List::{Cons, Nil};

fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    println!("after a: {}", Rc::strong_count(&a));     // 1
    let _b = Cons(3, Rc::clone(&a));
    println!("after b: {}", Rc::strong_count(&a));     // 2
    {
        let _c = Cons(4, Rc::clone(&a));
        println!("after c: {}", Rc::strong_count(&a)); // 3
    }
    println!("c gone:  {}", Rc::strong_count(&a));     // 2
}
```
*The Book's listing 15-19, shortened; output checked with rustc. The leading underscore in `_b` tells the compiler the variable is deliberately unused.*

**Animation: Rc counts the owners of one shared list**
1. `Rc::new` puts the list on the heap with a strong count of 1: `a` is its only owner.
2. `b` holds `Rc::clone(&a)`. Nothing is copied but a pointer; the count becomes 2.
3. Inside the inner block, `c` adds a third owner: count 3.
4. At the end of the block `c` is dropped, and Rc's Drop lowers the count to 2. The list stays alive because others still own it.
5. At the end of `main`, `b` and then `a` are dropped. The count reaches 0 and only then is the shared list freed, exactly once.

`RefCell<T>` provides **interior mutability**: you can mutate the inner value through a shared reference. The rules are the same (one mutable borrow or many shared ones) but they are checked at run time; you call `c.borrow()` for a shared borrow and `c.borrow_mut()` for a mutable one, RefCell keeps a count of the borrows currently active, and per the Book, if you break the rules the program panics. The Book's summary: `Box<T>` allows shared or mutable borrows checked at compile time, `Rc<T>` allows only shared borrows checked at compile time, and `RefCell<T>` allows shared or mutable borrows checked at run time.

```
use std::cell::RefCell;

fn main() {
    let c = RefCell::new(vec![1, 2, 3]);
    let r = c.borrow();          // run-time shared borrow
    c.borrow_mut().push(4);      // compiles, but panics: already borrowed
    println!("{:?}", r);
}
```
*The same aliasing bug as the Vec example, moved from a compile error to a run-time panic.*

> **warn:** `clone()` everywhere and `Rc<RefCell<T>>` everywhere make errors go away but give up what ownership buys you: clones cost time and memory, and `RefCell` turns compile-time guarantees into run-time panics. Reach for them when the data really has no single owner, not to silence the checker.

`Rc` has one failure mode. Two `Rc` values that point at each other never reach a count of zero, so neither is dropped: a leak. The Book's fix is `Weak<T>`, made with `Rc::downgrade(&rc)`: a pointer that refers to the value without owning it. Downgrading raises the value's **weak count** instead of its strong count, and only the strong count decides when the value is dropped. To use a `Weak` you call `upgrade()`, which returns an `Option<Rc<T>>` (lesson 1's Option): `Some` while the value exists, `None` once it was dropped. The Book's tree uses this: a parent owns its children through `Rc`, and each child points back to its parent through a `Weak`.

```
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,      // does not own the parent
    children: RefCell<Vec<Rc<Node>>>, // owns the children
}

fn counts(name: &str, n: &Rc<Node>) {
    println!("{name} strong = {}, weak = {}", Rc::strong_count(n), Rc::weak_count(n));
}

fn main() {
    let leaf = Rc::new(Node { value: 3, parent: RefCell::new(Weak::new()),
                              children: RefCell::new(vec![]) });
    counts("leaf", &leaf);                                  // 1, 0
    {
        let branch = Rc::new(Node { value: 5, parent: RefCell::new(Weak::new()),
                                    children: RefCell::new(vec![Rc::clone(&leaf)]) });
        *leaf.parent.borrow_mut() = Rc::downgrade(&branch);
        counts("branch", &branch);                          // 1, 1
        counts("leaf", &leaf);                              // 2, 0
        let p = leaf.parent.borrow().upgrade();
        println!("parent alive: {}", p.is_some());          // true
    } // branch dropped: its strong count reaches 0
    println!("parent alive: {}", leaf.parent.borrow().upgrade().is_some()); // false
    counts("leaf", &leaf);                                  // 1, 0
}
```
*Adapted from the Book's listing 15-29; output checked with rustc. `RefCell` lets the code set `leaf.parent` after both nodes exist.*

**Animation: Strong and weak counts in a parent and child**
1. `leaf` is created: strong count 1 (the variable `leaf`), weak count 0. Its parent field holds an empty `Weak`.
2. `branch` is created with `Rc::clone(&leaf)` in its children, so leaf now has 2 strong owners. `Rc::downgrade(&branch)` stored in leaf.parent adds 1 weak count to branch.
3. `upgrade()` returns `Some` because branch is still alive. The `Rc` it returns, `p`, is one more strong owner, so branch's strong count is 2 until `p` is dropped at the end of the block.
4. The inner block ends. branch's strong count reaches 0, so it is dropped even though a weak pointer remains; dropping its children Vec lowers leaf's count to 1. `upgrade()` now returns `None`, and nothing leaked.

Where this matters in practice: because the compiler knows each value's single owner and every live borrow, safe Rust has no use after free, no double free and no data races, with no garbage collector (lesson 10 shows the threads side). The rules also shape API design: functions take `&str` or `&[T]` when they only read, `&mut T` when they modify, and an owned `T` when they keep the value. A signature therefore documents what a function does with its arguments.

> **key:** Default to borrowing; move when the callee should keep the value; clone when copies are cheap or necessary; use `Rc`/`RefCell` only for data with genuinely shared ownership.

**Quiz:** A tree where each child needs a pointer back to its parent, and nodes are created and removed while the program runs. Which choice fits best?
A. Plain `&Node` references stored in each child
B. `Rc` from parent to children and `Weak` from child to parent (with `RefCell` where nodes must change)
C. Clone the parent into each child

*Answer:* B. `Rc` from parent to children and `Weak` from child to parent (with `RefCell` where nodes must change). Nodes have no single owner whose scope covers every use, which is what plain references need. Cloning would give each child a separate copy rather than the real parent. `Rc` counts owners; a `Weak` back-pointer does not count, so parent and child do not keep each other alive in a cycle that leaks. `RefCell` allows mutation, checked at run time. This is the Book's tree design.

**Quiz:** In the RefCell snippet from earlier in this lesson, `r = c.borrow()` is still alive when `c.borrow_mut().push(4)` runs. What happens?
A. A compile error, E0502
B. It runs and prints [1, 2, 3, 4]
C. It compiles, then panics at `borrow_mut` because a shared borrow `r` is still alive

*Answer:* C. It compiles, then panics at `borrow_mut` because a shared borrow `r` is still alive. `RefCell` moves the check to run time. `r` is a live shared borrow, so `borrow_mut` fails and panics. The compiler accepted it because both calls only take `&c`.

## Lesson 10: Closures and threads: moving ownership to another thread

Lesson 4 justified shared XOR mutable with data races, yet every example so far ran on one thread. This lesson starts threads and shows ownership deciding what each one may touch. First the tool a thread runs: a **closure**, an anonymous function that can use variables from the scope where it is written. `|x: i32| x + 1` takes `x` and returns `x + 1`; parameters go between the bars, and the body follows.

When a closure mentions a local variable it **captures** it. The Book lists three ways, matching the three ways a function can take a parameter: borrowing immutably, borrowing mutably, and taking ownership. The compiler picks the weakest one the body needs. Writing `move` before the bars forces ownership: every captured variable is moved into the closure (or copied, for `Copy` types). A captured borrow is an ordinary borrow, so while `grow` below still holds `&mut list` and will be called again, printing `list` is E0502.

```
let add_one = |x: i32| x + 1;        // captures nothing
println!("{}", add_one(4));          // 5

let mut list = vec![1, 2, 3];
let show = || println!("{list:?}");  // captures &list
show();                              // [1, 2, 3]
let mut grow = || list.push(7);      // captures &mut list
grow();
println!("{list:?}");                // [1, 2, 3, 7]

let owns = move || list.len();       // move: list is moved in
println!("{}", owns());              // 4
```
*Inside main, output checked with rustc.*

**Animation: Three ways a closure captures list**
1. `show` only reads `list`, so it captures a shared reference. Any number of readers could coexist with it.
2. `grow` calls `push`, which needs `&mut list`, so the closure captures a mutable borrow. While `grow` may still be called, nothing else may use `list`.
3. `move` makes `owns` take the Vec itself. Main no longer owns `list`, and the Vec is dropped when the closure is.

[`std::thread::spawn`](https://doc.rust-lang.org/std/thread/fn.spawn.html) starts an operating system thread running a closure and returns a `JoinHandle`; calling `join()` on the handle waits for the thread to finish. The Book notes that when the main thread ends, all spawned threads are shut down whether or not they have finished. Here is the ownership catch: the new thread may run longer than the function that spawned it, so `spawn` requires its closure to be `'static`, lesson 8's bound. The closure may not hold borrows of local variables.

```
use std::thread;

fn main() {
    let v = vec![1, 2, 3];
    let handle = thread::spawn(|| {
        println!("{v:?}");
    });
    handle.join().unwrap();
}
// error[E0373]: closure may outlive the current function, but it borrows `v`,
//               which is owned by the current function
// note: function requires argument type to outlive `'static`
// help: to force the closure to take ownership of `v` (and any other
//       referenced variables), use the `move` keyword
```
*Real rustc output, abbreviated. Inside main the closure only reads `v`, so it captures `&v`, and that borrow could outlive `v`.*

**Predict:** Follow rustc's help and write `thread::spawn(move || { println!("{v:?}"); })`. It compiles. What happens if main then prints `v` before joining?

*Answer:* **E0382**, borrow of moved value. `move` transferred the Vec into the closure and with it into the new thread, so main no longer owns it. That is the whole idea: a value has one owner, so if the thread owns it, no other thread can reach it, and there is nothing to race on.

Ownership can travel back, too. The closure's return value comes out of `join()`, which returns a `Result`: `Ok` with the value, or `Err` if the thread panicked. Here the thread takes the Vec, adds up its elements with `v.iter().sum()`, and returns both the Vec and the sum as a tuple:

```
use std::thread;

fn main() {
    let v = vec![1, 2, 3];
    let handle = thread::spawn(move || {   // v moves into the thread
        let total: i32 = v.iter().sum();   // add up the elements
        (v, total)                         // hand v back, plus a result
    });
    // println!("{v:?}");                  // error[E0382]: v was moved
    let (v, total) = handle.join().unwrap();
    println!("{v:?} {total}");             // [1, 2, 3] 6
}
```
*Checked with rustc. Uncommenting the println! line gives E0382.*

For a stream of values between threads, the standard library has **channels**. `mpsc::channel()` returns a sending end `tx` and a receiving end `rx`; mpsc stands for multiple producer, single consumer. `send` takes ownership of the value, and `recv` hands it to the receiving thread, so the sender cannot touch a message once it has gone. Using `msg` after `tx.send(msg)` is E0382, a concurrency mistake the Book shows being caught at compile time.

```
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    thread::spawn(move || {
        let msg = String::from("hi");
        tx.send(msg).unwrap();      // msg moves into the channel
        // println!("{msg}");       // error[E0382]: borrow of moved value: `msg`
    });
    let got: String = rx.recv().unwrap(); // main now owns the String
    println!("got {got}");                // got hi
}
```
*Output checked with rustc. `tx` itself is moved into the spawned thread, and `recv()` blocks until a message arrives.*

**Animation: A String changes owner through a channel**
1. Main creates the channel and spawns the worker with a `move` closure, so the worker owns `tx`. Main keeps `rx`.
2. The worker builds `msg` and owns it. `tx.send(msg)` moves the String into the channel; the worker's `msg` is now moved-from.
3. `rx.recv()` hands the same String to main, which now owns it and prints got hi. One owner at every moment, so no lock was needed.
4. If the worker used `msg` after sending, the two threads could reach the same String at once. The compiler refuses it with E0382 instead.

And two threads changing the same value, the data race from lesson 4? The rules you know refuse it. A plain spawned closure cannot borrow a local at all (E0373 above). `std::thread::scope` can, because it joins every thread it started before it returns, and there shared XOR mutable applies across threads exactly as on one:

```
let mut counter = 0;
thread::scope(|s| {
    s.spawn(|| counter += 1);
    s.spawn(|| counter += 1); // error[E0499]
});
```

Both closures need `&mut counter` while both threads may run: two live mutable borrows, so rustc reports E0499. Sharing needs types built for it: `Arc<T>` (lesson 9's thread-safe Rc) for several owners and `Mutex<T>` for one writer at a time. The compiler tracks which types may cross threads with two marker traits, `Send` and `Sync`, which is why an `Rc` moved into a thread is rejected (E0277). Those types are the subject of a later course that builds on this one (*C and Rust*).

> **key:** A thread gets values by ownership: `move` them into its closure, `send` them through a channel, get them back from `join`. Since every value has one owner, two threads cannot both reach it unless a type built for sharing is in between.

> **warn:** Adding `move` fixes E0373 by handing the value over, not by sharing it: the spawning function loses access. If both sides need the data, clone it before the spawn, or share it with `Arc`.

**Quiz:** Why is `thread::spawn(|| println!("{v:?}"))` rejected when `v` is a local Vec, while calling the same closure directly in `main` works?
A. Closures cannot capture a Vec
B. `println!` is not thread safe
C. Vec cannot be used from more than one thread
D. The new thread may outlive main's local `v`, and `spawn` requires a `'static` closure, which cannot borrow locals

*Answer:* D. The new thread may outlive main's local `v`, and `spawn` requires a `'static` closure, which cannot borrow locals. The closure captures `&v`. Called directly, the borrow ends before `v` is dropped. Passed to `spawn`, the thread could still be running after `v` is gone, so the `'static` bound rejects the borrow with E0373. `move` fixes it by giving the thread its own Vec.

**Quiz:** After `tx.send(msg).unwrap();` where `msg` is a String, which statement is true?
A. `msg` was moved into the channel; using it again on the sending thread is E0382
B. `msg` can still be read on the sending thread until the receiver calls `recv`
C. `send` copied the String, so both threads now have one
D. The String is dropped as soon as `send` returns

*Answer:* A. `msg` was moved into the channel; using it again on the sending thread is E0382. `send` takes its argument by value. The String now belongs to the channel, and `recv` hands it to the receiver; it is dropped when its new owner on the receiving side goes out of scope. Nothing is copied, and the compiler forbids any further use on the sending side.

## Sources

- [The Rust Programming Language, ch. 4.1 What Is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
- [The Rust Programming Language, ch. 4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
- [The Rust Programming Language, ch. 4.3 The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html)
- [The Rust Programming Language, ch. 8.1 Storing Lists of Values with Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html)
- [The Rust Programming Language, ch. 10.3 Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)
- [The Rust Programming Language, ch. 15.4 Rc<T>, the Reference Counted Smart Pointer](https://doc.rust-lang.org/book/ch15-04-rc.html)
- [The Rust Programming Language, ch. 15.5 RefCell<T> and Interior Mutability](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)
- [RFC 2094: Non-lexical lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html)
- [The Rust Reference: Lifetime elision](https://doc.rust-lang.org/reference/lifetime-elision.html)
- [The Rust Reference: Destructors (drop order)](https://doc.rust-lang.org/reference/destructors.html)
- [std::marker::Copy documentation](https://doc.rust-lang.org/std/marker/trait.Copy.html)
- [std::vec::Vec documentation (capacity and reallocation)](https://doc.rust-lang.org/std/vec/struct.Vec.html)
- [The Rust Programming Language, ch. 1.3 Hello, Cargo!](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)
- [The Rust Programming Language, ch. 3.2 Data Types (integer overflow)](https://doc.rust-lang.org/book/ch03-02-data-types.html)
- [The Rust Programming Language, ch. 5.3 Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)
- [The Rust Programming Language, ch. 6.2 The match Control Flow Construct](https://doc.rust-lang.org/book/ch06-02-match.html)
- [The Rust Programming Language, ch. 9.2 Recoverable Errors with Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)
- [Rust by Example: Partial moves](https://doc.rust-lang.org/rust-by-example/scope/move/partial_move.html)
- [Rust by Example: Static (reference lifetime and trait bound)](https://doc.rust-lang.org/rust-by-example/scope/lifetime/static_lifetime.html)
- [The Rust Programming Language, ch. 15.1 Using Box<T> to Point to Data on the Heap](https://doc.rust-lang.org/book/ch15-01-box.html)
- [The Rust Programming Language, ch. 15.6 Reference Cycles Can Leak Memory](https://doc.rust-lang.org/book/ch15-06-reference-cycles.html)
- [The Rust Programming Language, ch. 13.1 Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)
- [The Rust Programming Language, ch. 16.1 Using Threads to Run Code Simultaneously](https://doc.rust-lang.org/book/ch16-01-threads.html)
- [The Rust Programming Language, ch. 16.2 Using Message Passing to Transfer Data Between Threads](https://doc.rust-lang.org/book/ch16-02-message-passing.html)
