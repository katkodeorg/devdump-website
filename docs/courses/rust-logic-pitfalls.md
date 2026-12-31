# Rust pitfalls the borrow checker does not catch

Safe Rust still wraps integers in release, truncates with as, panics on bytes and unwrap, holds locks too long, loses errors, short reads, clones and serde fields, and passes tests that should fail. Learn to spot each.

Systems foundations · Advanced · 24 lessons · about 240 minutes · https://devdump.katkode.com/courses/rust-logic-pitfalls

Why it matters: Safe Rust still allows integer wraparound in release builds, panics from unwrap and indexing, lock guards held longer than you think, RefCell borrow panics, lossy as casts, async cancellation bugs and unsound unsafe blocks.

Prerequisites: [Rust ownership and borrowing: memory safety without free() or a GC](https://devdump.katkode.com/courses/study-learn-rust-ownership-and-borrowing.md), [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Predict how integer arithmetic, as casts and usize subtraction behave in debug and release builds, and choose checked alternatives
- Find hidden panics from UTF-8 slicing, indexing, unwrap and std preconditions, and trace where a panic goes, including mutex poisoning
- Explain how long lock guards and other temporaries live in match, if let and while let, including the Rust 2024 changes
- Spot logic bugs in match patterns, discarded errors, lazy iterators and sort comparators that compile without warnings
- Check Hash, Eq and Ord implementations against their contracts and explain why violations give wrong answers, not UB
- Identify check-then-act races, lock-order deadlocks, un-awaited futures and lost task panics in safe Rust
- Review unsafe blocks for set_len, aliasing and fake Send bugs, and confirm them with Miri
- Spot short reads, OS and clock defaults, lost copies, serde, reqwest and sqlx defaults, and tests that pass for the wrong reason

## Lesson 1: What the compiler proves, and what it leaves to the reviewer

Here is a function an assistant might write when asked for "the average response time". It compiles with no warnings, Clippy (Rust's official linter) has nothing to say, and the obvious test, `average_ms(&[120, 80, 100])`, prints 100.

All programs in this course were compiled with **rustc 1.90.0, edition 2024**, for 64-bit macOS on Arm (aarch64-apple-darwin). A *debug* build means plain `rustc` or `cargo run`; a *release* build means `rustc -O` or `cargo run --release`. Every output shown was copied from a real run. From Rust 1.91 a panic message also prints the thread ID, as in `thread 'main' (85829733) panicked at`; otherwise the messages were the same when we reran them on 1.99.1.

```
/// Average response time in milliseconds.
fn average_ms(samples: &[u32]) -> u32 {
    let total: u32 = samples.iter().sum();
    total / samples.len() as u32
}

fn main() {
    println!("{}", average_ms(&[120, 80, 100]));
    println!("{}", average_ms(&[3_000_000_000, 2_000_000_000]));
    println!("{}", average_ms(&[]));
}
```
*Looks finished. The borrow checker accepts it because every reference is valid.*

**Predict:** The second call sums to 5,000,000,000, which does not fit in a u32 (maximum 4,294,967,295). The third passes an empty slice. What does each build print for the last two calls?

*Answer:* **Debug**: the second call panics inside `sum` with `attempt to add with overflow`; the third never runs.

**Release**: the second call prints **352516352**, a silently wrong answer: the sum wrapped to 5,000,000,000 minus 2^32 = 705,032,704, then was divided by 2. The third call panics with `attempt to divide by zero`.

Three bugs in two lines, and none of them involve memory safety. The same code behaves differently depending on a build flag, which is exactly why a test run in debug mode is not enough.

Recall from *Rust ownership and borrowing: memory safety without free() or a GC*: the borrow checker proves that every reference points to live data and that no value is mutated while it is shared. Together with the `Send` and `Sync` traits, safe Rust therefore has no use after free, no double free and no data races.

That promise is narrower than "no bugs". The Rust Reference has a page called [Behavior not considered unsafe](https://doc.rust-lang.org/reference/behavior-not-considered-unsafe.html) that lists, among others, **deadlocks**, **leaks of memory and other resources**, **exiting without calling destructors** and **integer overflow**. Safe code is allowed to do all of these. Panics are also allowed: a panic is a defined way to stop, not undefined behavior.

**Animation: Three kinds of guarantee in safe Rust**
1. The borrow checker and the Send/Sync traits rule out memory errors and data races before the program runs. This is what the prerequisite course covered.
2. Some mistakes can only be seen with real values. Rust checks them while running and turns them into a panic: defined, but still a crash.
3. Everything else compiles and runs quietly. This column is where review time goes, and it is the subject of this course.
4. average_ms lands in two columns at once: the sum is an overflow (checked in debug, wrapped in release) and the empty slice is a division by zero (always checked).

Why does this matter more for generated code? An assistant writes the common path fluently and tests it with the input from the prompt. The bugs that survive are the ones that need an unusual input to show up: an empty list, a value near a type's maximum, a non-ASCII name, two threads at once, a release build. The language-independent version of that checklist is in *Reviewing AI-generated code: the bugs that look right*; this course is the Rust-specific half.

Each lesson shows code that looks right, asks you to find the bug, explains the language rule behind it with a link to the official documentation, and shows the fix. Security bug classes (injection, unsafe deserialization, memory corruption in C) are covered in *Secure code review: spot the bug in Python, Go, JS, C and Rust* and *Memory safety bugs: overflows, use-after-free and friends*; here the topic is correctness.

> **key:** Safe Rust rules out undefined behavior, not wrong answers. When you review Rust, the borrow checker has already done the memory-safety part; your job is arithmetic, conversions, panics, ordering, locks and lost errors.

**Quiz:** Which of these can happen in a program that contains no `unsafe` code at all?
A. A deadlock between two threads that lock two mutexes in opposite orders
B. A use after free caused by holding a reference to a Vec element across a push
C. Two threads incrementing a plain `u64` at the same time without any lock
D. Reading past the end of a slice with `v[i]` and getting a neighbouring value

*Answer:* A. A deadlock between two threads that lock two mutexes in opposite orders. Deadlocks are listed in the Reference as behavior not considered unsafe: safe code may deadlock. The borrow checker rejects the Vec case, Send/Sync reject unsynchronized sharing of a plain u64, and slice indexing is bounds-checked, so it panics instead of reading a neighbour.

**Quiz:** average_ms passed its unit test in debug mode. Which extra test would have exposed the most bugs?
A. Running the same test 1,000 times to check it is stable
B. A test with more samples, such as 10 typical values
C. A test with an empty slice and one with values near u32::MAX, run in both debug and release
D. Running the test under the borrow checker with stricter lifetimes

*Answer:* C. A test with an empty slice and one with values near u32::MAX, run in both debug and release. The bugs depend on edge inputs (empty, near the maximum) and on the build mode (overflow checks are off in release). Repeating the same input, or more typical inputs, never reaches them, and the borrow checker has nothing to say about arithmetic.

## Lesson 2: Integer overflow: debug panics, release wraps, some always panic

A `u8` holds 0 to 255. What is 250 + 10? Mathematically 260, but 260 needs 9 bits. In Rust the answer depends on how the program was built. The [Rust Reference on overflow](https://doc.rust-lang.org/reference/expressions/operator-expr.html#overflow) says integer operators panic on overflow in debug mode and that the `-C overflow-checks` flag controls this directly. When checks are off, the result **wraps**: only the low 8 bits are kept, so 260 becomes 4.

**Two's complement** is the bit encoding Rust uses for signed integers: the top bit has negative weight, so in an `i8` the bits `11111111` mean -1. Wrapping arithmetic is the same bit-level operation for signed and unsigned types; only the interpretation of the top bit differs.

**Animation: 250u8 + 10 in a release build: the ninth bit is dropped**
1. 250 in 8 bits is 11111010.
2. 10 is 00001010.
3. The true sum 260 is 1|00000100: nine bits. With overflow checks off, the carry out of bit 7 is thrown away.
4. The stored value is the low 8 bits, 00000100 = 4. In a debug build the same line panics with: attempt to add with overflow.

The Reference's page on behavior not considered unsafe explains the design: overflow is always a programmer error, and debug builds must insert checks that panic, while other builds may panic or wrap "at the implementation's discretion". Cargo's [release profile](https://doc.rust-lang.org/cargo/reference/profiles.html#overflow-checks) defaults to `overflow-checks = false`, so in practice release builds wrap.

Here is the kind of code where that matters: a token-bucket refill that multiplies two small counters.

```
// A rate limiter an assistant might write: tokens refill per elapsed second.
fn refill(tokens: u8, elapsed_secs: u8, per_sec: u8) -> u8 {
    let added = elapsed_secs * per_sec;      // can exceed 255
    std::cmp::min(tokens + added, 100)       // cap at 100
}
// refill(10, 30, 10)

$ rustc --edition 2024 refill.rs && ./refill
thread 'main' panicked at refill.rs:3:17:
attempt to multiply with overflow

$ rustc --edition 2024 -O refill.rs && ./refill
refill(10, 30, 10) = 54
```
*After 30 seconds the bucket should be full (100). Release prints 54: 30 x 10 = 300 wrapped to 44, plus 10.*

**Predict:** Which of these panic even in a release build: `250u8 + 10`, `i32::MIN.abs()`, `1u32 << 33`, `i32::MIN / -1`, `7 / 0`, `[200u8, 100].iter().sum::<u8>()`?

*Answer:* Only the two divisions. Our release run printed `4`, `-2147483648`, `2`, PANIC, PANIC, `44`.

The Reference lists division and remainder of the smallest signed value by -1 as overflow, and adds that these checks occur even when `-C overflow-checks` is disabled, "for legacy reasons". Division by zero always panics for integers. Shifts by at least the bit width are overflow too; in our release run `1u32 << 33` gave 2, the same as `1 << (33 % 32)`. `Iterator::sum` panics on overflow only when overflow checks are enabled, as its docs say, and wraps otherwise.

```
// Debug and release side by side (rustc 1.90.0). Values pass through
// std::hint::black_box so the optimizer cannot precompute them.
                            debug     release
250u8 + 10                = PANIC     4
i32::MIN.abs()            = PANIC     -2147483648
-i32::MIN                 = PANIC     -2147483648
1u32 << 33                = PANIC     2
i32::MIN / -1             = PANIC     PANIC
7 / 0                     = PANIC     PANIC
[200u8,100].sum()         = PANIC     44
2u32.pow(40)              = PANIC     0
250u8.checked_add(10)     = None      None
250u8.wrapping_add(10)    = 4         4
250u8.saturating_add(10)  = 255       255
250u8.overflowing_add(10) = (4, true) (4, true)
```
*The method families at the bottom behave the same in every build. That is the point of them.*

Every integer type has four method families that say what you mean, documented on each primitive (for example [u32](https://doc.rust-lang.org/std/primitive.u32.html)):

- `checked_add` and friends return `Option`: `None` on overflow. Use when overflow means bad input.
- `saturating_add` clamps at the type's minimum or maximum. Use for counters and budgets that should stick at a limit.
- `wrapping_add` wraps on purpose. Use for hashes, checksums and sequence numbers, where wrapping is the specification.
- `overflowing_add` returns the wrapped value and a `bool`.

`strict_add` and friends, which panic on overflow in every build, were stabilized in **Rust 1.91**; on our 1.90 toolchain they still fail with E0658 (unstable feature). A literal overflow such as `let x: u8 = 255 + 1;` is caught at compile time by the deny-by-default `arithmetic_overflow` lint, so the risky cases are always values computed at run time.

Two more arithmetic surprises compile without a warning. Atomic integers do not follow the build mode at all: [AtomicU32::fetch_add](https://doc.rust-lang.org/1.90.0/std/sync/atomic/struct.AtomicU32.html#method.fetch_add) and its siblings document that the operation "wraps around on overflow", in debug builds too. A connection counter that should never pass a limit needs `fetch_update` with `checked_add`, or a `compare_exchange` loop.

And unary minus binds more loosely than a method call, per the Reference's [precedence table](https://doc.rust-lang.org/reference/expressions.html#expression-precedence), so `-x.pow(2)` means `-(x.pow(2))`. Clippy's default groups did not flag either line.

```
let in_flight = AtomicU8::new(254);
in_flight.fetch_add(1, Ordering::Relaxed);
let before = in_flight.fetch_add(1, Ordering::Relaxed);
println!("fetch_add: {before} + 1 = {}", in_flight.load(Ordering::Relaxed));
let x = black_box(2i32);
println!("-x.pow(2) = {}, (-x).pow(2) = {}", -x.pow(2), (-x).pow(2));

fetch_add: 255 + 1 = 0
-x.pow(2) = -4, (-x).pow(2) = 4
```
*Debug build, rustc 1.90.0: no overflow panic for the atomic.*

> **warn:** Misconception: "Rust checks overflow." It checks in debug builds. Release builds, which is what runs in production, wrap silently unless the project sets `overflow-checks = true` in `[profile.release]`. A test suite that only runs `cargo test` (debug) never sees the release behavior.

> **tip:** Review rule: for every `+`, `-`, `*`, `<<` and `.pow()` on values that come from input, time or counters, ask what happens at the type maximum. If the answer is "it cannot", the code should say so with `checked_*` and an error, not rely on the build mode.

**Quiz:** A packet parser computes `let end = offset + len;` with two `u32` values read from the wire, then checks `if end <= buf.len() as u32`. What does a release build do with offset = 4,294,967,290 and len = 10?
A. It panics with attempt to add with overflow
B. The compiler rejects the code because the addition might overflow
C. end saturates at u32::MAX, so the bounds check fails safely
D. end wraps to 4, the bounds check passes, and the parser reads the wrong range

*Answer:* D. end wraps to 4, the bounds check passes, and the parser reads the wrong range. With overflow checks off, 4,294,967,290 + 10 wraps to 4. The check compares the wrapped value, so it passes. The fix is `offset.checked_add(len)` and treating `None` as malformed input. Rust only rejects overflow at compile time for constant expressions.

## Lesson 3: as casts: truncation, sign flips and saturating floats

The `as` keyword converts between numeric types and never fails. That sounds convenient until you notice that "never fails" means it always produces *some* number, whether or not that number is the one you meant. The [Reference's numeric cast rules](https://doc.rust-lang.org/reference/expressions/operator-expr.html#numeric-cast) spell out exactly which number:

- Same size, different sign (`i32` to `u32`): a no-op on the bits. -1 becomes 4,294,967,295.
- Larger to smaller integer: **truncate**, keeping the low bits.
- Smaller to larger: zero-extend if the source is unsigned, sign-extend if signed.
- Float to integer: round toward zero, NaN becomes 0, out-of-range values saturate to the minimum or maximum.
- Integer to float: the closest representable float, ties to even.

**Animation: Three casts, bit by bit**
1. 300 is 1 0010 1100 in binary. Truncating to u8 keeps the low 8 bits, 0010 1100 = 44.
2. Same 32 bits, read as unsigned: the top bit is now worth +2^31 instead of -2^31, so -1 becomes 4,294,967,295.
3. A signed source widens by copying its sign bit, so -1i8 becomes 64 ones: 18,446,744,073,709,551,615 as a u64.
4. Floats round toward zero: 2.9 becomes 2, and -2.9 as u8 would saturate to 0. No error is reported in either case.

Before Rust 1.45, casting an out-of-range float to an integer was undefined behavior even in safe code; the [Rust 1.45 announcement](https://blog.rust-lang.org/2020/07/16/Rust-1.45.0/) describes the soundness bug and the fix, which made `as` saturate. So float casts are now defined, but defined is not the same as correct.

Two realistic examples: a length-prefixed frame encoder and a price converter.

```
/// Length-prefixed frame: 2-byte big-endian length, then the payload.
fn encode_frame(payload: &[u8]) -> Vec<u8> {
    let mut out = Vec::with_capacity(2 + payload.len());
    out.extend_from_slice(&(payload.len() as u16).to_be_bytes());
    out.extend_from_slice(payload);
    out
}

/// Price in dollars to integer cents.
fn to_cents(price: f64) -> u64 {
    (price * 100.0) as u64
}
```
*Both compile cleanly and pass a test with small, positive, round inputs.*

**Predict:** What is the declared length in a frame built from a 70,000-byte payload? What do `to_cents(0.29)` and `to_cents(-5.0)` return?

*Answer:* Our run printed:

```
payload 70000 bytes, header says 4464
to_cents(0.29) = 28
to_cents(-5.0) = 0
0.29 * 100.0   = 28.999999999999996
```

70,000 does not fit in 16 bits; truncation keeps 70,000 minus 65,536 = 4,464, so the receiver reads 4,464 bytes and treats the rest as the next frame. 0.29 has no exact binary representation, the product is just below 29, and the cast rounds toward zero. A negative refund saturates to 0 cents.

```
$ cargo clippy                      # default lints: no warnings at all
$ cargo clippy -- -W clippy::cast_possible_truncation -W clippy::cast_sign_loss
warning: casting `usize` to `u16` may truncate the value
 --> src/main.rs:4:28
  |
4 |     out.extend_from_slice(&(payload.len() as u16).to_be_bytes());
  |                            ^^^^^^^^^^^^^^^^^^^^^^
warning: casting `f64` to `u64` may truncate the value
  --> src/main.rs:11:5
warning: casting `f64` to `u64` may lose the sign of the value
  --> src/main.rs:11:5
```
*The cast lints are in Clippy's pedantic group, which is allowed (off) by default. Output trimmed to the warning lines.*

The fixes use conversions that can fail, from the [TryFrom](https://doc.rust-lang.org/std/convert/trait.TryFrom.html) trait: `u16::try_from(payload.len())` returns `Err(TryFromIntError(()))` for 70,000, which the encoder can turn into an error. Lossless widenings have `From` implementations (`u64::from(x_u32)`), which document that nothing can be lost. For money, use integer cents end to end, or round explicitly with `(price * 100.0).round()` after validating the range; never let a cast do the rounding.

Integer to float is lossy too. An `f64` has a 53-bit significand, so `9_007_199_254_740_993u64 as f64 as u64` printed **9007199254740992** in our run: 2^53 + 1 is not representable, and the nearest float is 2^53. IDs and nanosecond timestamps above 2^53 silently change when they pass through a float, which is common when JSON numbers are parsed as `f64`.

> **tip:** Review rule: treat every `as` between numeric types as a question. Widening an unsigned value is fine (prefer `From` to make it obvious). Narrowing, sign changes and float-to-int need `try_from`, an explicit range check, or a comment explaining why the value always fits.

**Quiz:** A function takes `count: i64` from a request and does `let n = count as usize; vec.truncate(n);`. A client sends count = -1. What happens on a 64-bit target?
A. The cast panics because -1 is out of range for usize
B. n becomes 18,446,744,073,709,551,615 and truncate keeps everything
C. n becomes 0 and the vector is emptied
D. The compiler rejects casting a signed type to an unsigned one

*Answer:* B. n becomes 18,446,744,073,709,551,615 and truncate keeps everything. i64 to usize is a same-size cast on a 64-bit target, so the bits are reinterpreted: -1 becomes usize::MAX. truncate with a length larger than the vector does nothing, so the request silently skips the limit. `usize::try_from(count)` would return an error instead.

**Quiz:** Which conversion can never lose information, so `as` and `From` agree on every input?
A. u32 to f32
B. i64 to f64
C. u16 to i32
D. usize to u32

*Answer:* C. u16 to i32. Every u16 value (0 to 65,535) fits in an i32, and std implements `From<u16> for i32`. f32 has a 24-bit significand, so large u32 values round; f64 has 53 bits, so large i64 values round; usize is 64 bits on a 64-bit target, so it truncates to u32.

## Lesson 4: usize underflow: len() - 1, binary search and Duration math

Rust uses `usize`, an unsigned integer as wide as a pointer, for lengths and indices. Unsigned means it cannot be negative, so `0 - 1` is overflow. That makes one expression the most common arithmetic bug in Rust code: `v.len() - 1` when `v` might be empty.

C programmers often write the classic closed-interval binary search with `int` bounds, where `hi = mid - 1` can go to -1 and end the loop. Translated to `usize` by an assistant, the same algorithm has two underflows.

```
fn search(v: &[i32], target: i32) -> Option<usize> {
    let (mut lo, mut hi) = (0usize, v.len() - 1);
    while lo <= hi {
        let mid = (lo + hi) / 2;
        if v[mid] == target {
            return Some(mid);
        } else if v[mid] < target {
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    None
}
```
*search(&[5, 7, 9], 7) returns Some(1). The test passes.*

**Predict:** What happens for `search(&[5, 7], 1)`, where the target is smaller than every element? Think about debug and release separately.

*Answer:* The first probe is `mid = 0`, `v[0] = 5 > 1`, so `hi = 0 - 1`.

**Debug**: `attempt to subtract with overflow` at that line.

**Release**: `hi` wraps to 18,446,744,073,709,551,615. The loop condition `lo <= hi` is still true, the next `mid` is 9,223,372,036,854,775,807, and indexing panics: `index out of bounds: the len is 2 but the index is 9223372036854775807`. The empty slice fails the same way one line earlier, at `v.len() - 1`. Safe Rust stopped both before memory was read, but the function crashes on ordinary input.

**Animation: search(&[5, 7], 1) in a release build**
1. v has 2 elements, so hi = 1. The interval is closed: both ends are candidates.
2. mid = (0 + 1) / 2 = 0, and v[0] = 5 is larger than the target 1.
3. hi = 0 - 1. Debug panics here. Release wraps to usize::MAX.
4. lo <= hi is still true, so the loop continues with an absurd midpoint and the index check panics. The bug is the closed interval, not the arithmetic method.

The robust fix is a **half-open interval**: `hi = v.len()` (one past the last candidate), loop `while lo < hi`, and set `hi = mid` instead of `mid - 1`. No subtraction ever happens, and the empty slice simply skips the loop. Better still, use [slice::binary_search](https://doc.rust-lang.org/std/primitive.slice.html#method.binary_search), which returns `Ok(index)` or `Err(insertion_point)`.

The same shape shows up in other places: `for i in 0..v.len() - 1` to compare neighbours (use `v.windows(2)`), `&s[..s.len() - 1]` to drop a trailing character (use `strip_suffix` or `split_last`), and `v[v.len() - 1]` (use `v.last()`, which returns an `Option`).

Signed index arithmetic has a cousin: `%` is a remainder, not a modulo. The [Reference](https://doc.rust-lang.org/reference/expressions/operator-expr.html#arithmetic-and-logical-binary-operators) defines it with truncating division, so the result takes the sign of the dividend: `-7 % 3` printed **-1** in our run, so a ring buffer stepping back with `(i - 1) % n` yields a negative index. `(-7i32).rem_euclid(3)` gave 2.

```
fn percent(done: u32, total: u32) -> u32 { done / total * 100 }

percent(37, 120)                 = 0
37 * 100 / 120                   = 30
-7 / 2                           = -3
(-7).div_euclid(2)               = -4
10 items, 4 per page: 10 / 4     = 2 pages
10u32.div_ceil(4)                = 3 pages
(n..0) with n = 3                = []
(0..n).rev()                     = [2, 1, 0]
```
*Values passed through black_box; rustc 1.90.0, debug and release alike.*

Integer division has the same truncating rule as `%`: the Reference defines `/` on integers as rounding toward zero. So `done / total * 100` is 0 for every `done < total`, a progress bar that jumps from 0 to 100. Multiply first (checking that the product cannot overflow) or compute in `f64`. Page counts need rounding up: [div_ceil](https://doc.rust-lang.org/std/primitive.u32.html#method.div_ceil) on unsigned integers, or `div_euclid` when negative values must round down.

Ranges only count up: `10..0` is empty, not a countdown. Clippy's `reversed_empty_ranges` (correctness, deny) rejected a literal `for i in 10..0` but said nothing about `(n..0)` with a variable; write `(0..n).rev()`. And on unsigned types, `if n < 0` is always false: rustc's `unused_comparisons` warns and Clippy's `absurd_extreme_comparisons` denies it, which usually reveals that a subtraction already wrapped one line earlier.

Time arithmetic hides the same trap. [Duration](https://doc.rust-lang.org/std/time/struct.Duration.html) is unsigned too, and its `-` operator panics on underflow **in every build**, because the standard library checks it in its own code rather than relying on overflow checks. [Instant::duration_since](https://doc.rust-lang.org/std/time/struct.Instant.html#method.duration_since) is different: its docs say earlier versions panicked when the argument was later, that it currently saturates to zero, and that future versions may reintroduce the panic in some circumstances.

```
let timeout = Duration::from_millis(500);
let elapsed = Duration::from_millis(750);
println!("checked_sub    = {:?}", timeout.checked_sub(elapsed));
println!("saturating_sub = {:?}", timeout.saturating_sub(elapsed));
println!("earlier - later = {:?}", earlier - later);   // two Instants
let remaining = timeout - elapsed;    // the line an assistant writes

checked_sub    = None
saturating_sub = 0ns
earlier - later = 0ns
thread 'main' panicked at .../library/core/src/time.rs:1126:31:
overflow when subtracting durations
```
*Same output in debug and release (rustc 1.90.0). The toolchain path in the panic message is shortened.*

> **warn:** A request handler that computes `deadline - elapsed` works until the first slow request, then panics in production. Any subtraction of lengths, indices or durations needs an answer to "what if the right side is bigger?" in the code: `checked_sub`, `saturating_sub`, or a comparison first.

**Quiz:** Which rewrite of `for i in 0..v.len() - 1 { if v[i] > v[i + 1] { return false; } }` is correct for every input, including an empty `v`?
A. `for i in 0..v.len().saturating_sub(1)` with the same body
B. `for i in 0..v.len() { if v[i] > v[i + 1] ... }`
C. `for i in 1..v.len() - 1` with the same body
D. `for i in 0..(v.len() - 1) as isize as usize`

*Answer:* A. `for i in 0..v.len().saturating_sub(1)` with the same body. saturating_sub(1) gives 0 for an empty vector, so the loop runs zero times, and v.len() - 1 iterations otherwise. Option B indexes v[len] on the last iteration. Option C still underflows on empty input. Option D underflows before the casts happen. `v.windows(2).all(|w| w[0] <= w[1])` is the idiomatic version.

## Lesson 5: Strings are UTF-8 bytes: len, slicing and case mapping

A Rust `String` or `&str` is a sequence of bytes that is guaranteed to be valid **UTF-8**, the encoding in which each Unicode character (a *Unicode scalar value*: a code point that is not a surrogate; Rust's `char`) takes 1 to 4 bytes. ASCII letters take 1 byte; "ë" takes 2; "東" takes 3.

The [str docs](https://doc.rust-lang.org/std/primitive.str.html) are explicit that `len()` is "in bytes, not chars or graphemes". Slicing with `&s[a..b]` also uses byte offsets, and it panics if either offset falls inside a character. Code written and tested with ASCII names works perfectly until the first user called Zoë.

```
/// Shorten a display name to at most `max` characters, adding "..." when cut.
fn truncate(name: &str, max: usize) -> String {
    if name.len() <= max {
        name.to_string()
    } else {
        format!("{}...", &name[..max])
    }
}

// "Ana": len = 3, chars = 3
// "Zoë Ramírez": len = 13, chars = 11
// "東京タワー": len = 15, chars = 5
```
*The doc comment says characters; the code counts bytes.*

**Predict:** `truncate("Ana Lopez", 3)` prints "Ana...". What does `truncate("Zoë Ramírez", 9)` do?

*Answer:* It panics:

```
byte index 9 is not a char boundary; it is inside 'í' (bytes 8..10) of `Zoë Ramírez`
```

The string has 11 characters but 13 bytes. Byte 9 is the second byte of "í", and the [str slicing rules](https://doc.rust-lang.org/std/primitive.str.html) say slicing panics if begin or end "does not point to the starting byte offset of a character". Even when it does not panic, the function cuts by bytes: a limit of 9 would show fewer characters for accented names than for ASCII ones.

**Animation: The 13 bytes of "Zoë Ramírez"**
1. ASCII characters are one byte each. "ë" and "í" are two bytes each (C3 AB and C3 AD), so 11 characters occupy 13 bytes.
2. &name[..3] would end at byte 3, inside "ë": a panic for a 3-character limit too.
3. &name[..9] ends at byte 9, the second byte of "í". Rust refuses to produce a str that is not valid UTF-8, so it panics.
4. char_indices().nth(9) returns the byte offset where the 10th character (the "e") starts: 11. Slicing at 11 keeps exactly 9 characters, "Zoë Ramír".

```
fn truncate(name: &str, max: usize) -> String {
    match name.char_indices().nth(max) {
        None => name.to_string(),                       // max chars or fewer
        Some((byte_idx, _)) => format!("{}...", &name[..byte_idx]),
    }
}

truncate("Zoë Ramírez", 9)   =>  Zoë Ramír...
truncate("Zoë Ramírez", 3)   =>  Zoë...
"Zoë".get(..3)               =>  None      (non-panicking slice)
```
*`char_indices` yields (byte offset, char) pairs; `str::get` returns None instead of panicking.*

Counting `char`s is still not what a person sees. A user-perceived character (a **grapheme cluster**) can be several code points: "é" may be stored as "e" plus U+0301 COMBINING ACUTE ACCENT. Our run of `"Zoe\u{301}"` printed 4 chars for what displays as "Zoé", and `truncate(.., 3)` cut off the accent. Reversing with `chars().rev()` moved the accent to the front. The standard library has no grapheme segmentation; that needs a crate such as unicode-segmentation. Normalization and look-alike characters are covered in *Encodings, parsers and Unicode attacks*.

Case mapping changes lengths too. `str::to_uppercase` follows the Unicode standard and its docs warn that some characters expand into several: `"straße".to_uppercase()` gave "STRASSE" (6 chars to 7), and `"İ".to_lowercase()` gave "i" plus U+0307, 2 chars from 1. `eq_ignore_ascii_case` only folds A to Z, so `"ÉTÉ".eq_ignore_ascii_case("été")` is **false**.

```
"Zoë Ramírez".find('R')            = Some(5)    (4 chars come before it)
String::from("Zoë").truncate(3)    PANIC: assertion failed: self.is_char_boundary(new_len)

" 42".parse::<u32>()               = Err(ParseIntError { kind: InvalidDigit })
"42\n".parse::<u32>()              = Err(ParseIntError { kind: InvalidDigit })
"+42".parse::<u32>()               = Ok(42)
"NaN".parse::<f64>()               = Ok(NaN)
"1e400".parse::<f64>()             = Ok(inf)
'½'.is_numeric()                   = true,  to_digit(10) = None
'٣'.is_numeric()                   = true,  is_ascii_digit() = false
"".split(',')                      = [""]
"a,b,".split(',')                  = ["a", "b", ""]
"a  b".split(' ')                  = ["a", "", "b"]
```
*rustc 1.90.0. The truncate panic was caught with catch_unwind so the run could continue.*

The byte rule reaches beyond slicing. `find` and `char_indices` return **byte** offsets, and the `String` methods that take one, `truncate`, `insert`, `remove` and `split_off`, panic when it is not on a character boundary, as their **Panics** sections say.

Parsing input has its own surprises, all documented. Integer [from_str_radix](https://doc.rust-lang.org/std/primitive.u32.html#method.from_str_radix) accepts "an optional + sign followed by only digits", so a leading space or the newline from `read_line` is an error (lesson 12). [f64 parsing](https://doc.rust-lang.org/std/primitive.f64.html#impl-FromStr-for-f64) accepts `NaN` and `inf`, and an out-of-range value becomes infinity rather than an error, so a parsed price or limit needs an `is_finite()` check. `char::is_numeric` means any Unicode number, including fractions and Arabic-Indic digits; ASCII input formats need `is_ascii_digit`. `split` keeps empty fields (use `split_whitespace` for words). Clippy's `match_str_case_mismatch` (deny) catches `match s.to_lowercase().as_str() { "Post" => .. }`, an arm that can never match.

> **tip:** Review rule: any `&s[a..b]`, `s.len()` compared with a character limit, or index arithmetic on a string is a bug until shown otherwise. Ask which unit is meant (bytes for storage limits, chars or graphemes for display) and use `char_indices`, `str::get`, `split_at_checked` or a grapheme crate accordingly.

**Quiz:** A database column holds at most 255 **bytes**. Which check correctly rejects names that do not fit?
A. `name.len() <= 255`
B. `name.chars().count() <= 255`
C. `name.to_uppercase().len() <= 255`
D. `name.chars().rev().count() <= 255`

*Answer:* A. `name.len() <= 255`. Here the limit really is in bytes, so `len()` is the right measure. Counting chars would accept a 200-character Japanese name that needs 600 bytes. The lesson is not "never use len()" but "know which unit the limit is in".

**Quiz:** Why does `&"Zoë"[..3]` panic instead of returning "Zo" plus half of "ë"?
A. Because str slicing counts characters and "Zoë" has only 3
B. Because the optimizer detected an out-of-bounds read
C. Because "ë" is stored as a separate heap allocation
D. Because a &str must always be valid UTF-8, and a slice ending mid-character would not be

*Answer:* D. Because a &str must always be valid UTF-8, and a slice ending mid-character would not be. The str type guarantees valid UTF-8, and safe code relies on that guarantee (for example when decoding chars). A slice ending at byte 3 would cut C3 AB in half, so the bounds check also checks the character boundary and panics.

## Lesson 6: Hidden panics: unwrap, indexing and API preconditions

A **panic** is Rust's response to a bug detected at run time: it prints a message and, by default, **unwinds** the thread, running every destructor on the way up the stack (the [Rust Book chapter on panic](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html) explains unwinding versus aborting). `unwrap()` and `expect()` are the visible panics. The ones reviewers miss are inside ordinary-looking standard library calls whose documentation has a **Panics** section.

Here is a pagination helper. Can you see the panic?

```
/// Items on page `page` (0-based), `size` items per page.
fn page<T: Clone>(items: &[T], size: usize, page: usize) -> Vec<T> {
    items
        .chunks(size)
        .nth(page)
        .map(|c| c.to_vec())
        .unwrap_or_default()
}

// GET /items?page=0&size=0
```
*No unwrap, no indexing, an out-of-range page returns an empty Vec. It looks panic-free.*

**Predict:** A client sends size=0. What happens?

*Answer:* The handler panics with `chunk size must be non-zero`. The [slice::chunks](https://doc.rust-lang.org/std/primitive.slice.html#method.chunks) docs list it under Panics: "Panics if chunk_size is zero." A chunk size of zero would mean an infinite sequence of empty chunks, so the standard library refuses. The fix is to validate at the boundary: parse `size` into a type that cannot be zero, such as `NonZeroUsize`, or clamp it to a range like 1 to 100 before calling.

```
// Each call wrapped in catch_unwind; the payload message is printed.
v.chunks(0)                        PANIC: chunk size must be non-zero
(0..10).step_by(0)                 PANIC: assertion failed: step != 0
v.split_at(5)                      PANIC: mid > len
v.clone().remove(3)                PANIC: removal index (is 3) should be < len (is 3)
v.clone().drain(1..5)              PANIC: range end index 5 out of range for slice of length 3
m["b"]                             PANIC: no entry found for key
Duration::from_secs_f64(-1.0)      PANIC: cannot convert float seconds to Duration: value is negative
char::from_digit(5, 40)            PANIC: from_digit: radix is too high (maximum 36)
"12a".parse::<u32>().unwrap()      PANIC: called `Result::unwrap()` on an `Err` value: ParseIntError { kind: InvalidDigit }
v.get(5)                           ok: None
m.get("b")                         ok: None
```
*v = vec![1, 2, 3], m = a HashMap with only the key "a". rustc 1.90.0, debug; release prints the same.*

Each panicking call has a non-panicking sibling that returns `Option` or `Result`: `get` for indexing, `HashMap::get` for `map[key]`, `split_at_checked` for `split_at`, `Duration::try_from_secs_f64` for `from_secs_f64`, `checked_div` for division. Indexing a `HashMap` with `[]` is easy to miss because it looks like a lookup; the [HashMap docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html) state that it panics if the key is not present.

What happens after a panic depends on where it happens.

```
Vec::with_capacity(4) then v[0] = 1     PANIC: index out of bounds: the len is 0 but the index is 0
dst.copy_from_slice(&[1, 2])  (len 4)   PANIC: copy_from_slice: source slice length (2) does not match destination slice length (4)
7.clamp(10, 5)                          PANIC: assertion failed: min <= max
1.0f64.clamp(0.0, f64::NAN)             PANIC: min > max, or either was NaN. min = 0.0, max = NaN
vec![1, 2, 3].insert(5, 9)              PANIC: insertion index (is 5) should be <= len (is 3)
0u32.ilog2()                            PANIC: argument of integer logarithm must be positive
```
*More preconditions from the same kind of run (arguments through black_box, debug; release printed the same messages).*

Two of these come up constantly in generated code. [Vec::with_capacity](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.with_capacity) reserves memory, but "the vector will have a zero length", so indexing it panics; use `vec![0; n]`, `resize`, or `push`. And `copy_from_slice` requires both slices to have exactly the same length, so copying a short input into a fixed header panics; check the length or copy into `dst[..src.len()]`. `clamp` panics if its bounds are reversed: validate the pair once, when the configuration is loaded.

**Animation: Where a panic goes**
1. A panic starts in one thread. Nothing has been cleaned up yet.
2. By default the thread unwinds: each frame's locals are dropped, so files close and mutex guards release (and poison, next lesson).
3. In main, the process exits with status 101. In a spawned thread, only that thread dies; the rest of the program keeps running unless someone checks join().
4. With panic = "abort" in the Cargo profile, there is no unwinding: the whole process stops at once (our run exited with status 134, SIGABRT on macOS) and no destructors run.

So a panic in a web server's worker thread or async task usually kills one request or one task, and the server carries on, which hides it. A panic in a library called from `main` kills the process. And a panic in a program built with `panic = "abort"` cannot be caught at all. That is why "it can't fail" deserves proof, not an `unwrap`.

`unwrap` is fine where failure really is a bug in *this* program, for example parsing a string literal, or a lock that is never poisoned by design. It is wrong on anything that comes from outside: user input, files, the network, environment variables, the clock. Panics triggered on purpose by attackers are covered as denial of service in *Secure code review: spot the bug in Python, Go, JS, C and Rust*.

A real example of the cost: on 18 November 2025 a large part of Cloudflare's network returned errors for hours. A database permissions change made a generated "feature file" for bot management double in size. The Rust proxy that loads it preallocates room for a fixed limit of 200 features; the oversized file made that code return an error, and the caller handled it with `unwrap()`. The [postmortem](https://blog.cloudflare.com/18-november-2025-outage/) quotes the panic, `called Result::unwrap() on an Err value`; failures began at 11:20 UTC and all systems were functioning as normal at 17:06. The input was internal and "could not" be too large, until it was.

One panic cannot be caught at all: **stack overflow**. Rust aborts the whole process, without unwinding, whichever thread overflowed. The [std::thread docs](https://doc.rust-lang.org/std/thread/index.html#stack-size) give spawned threads 2 MiB by default and add that "the stack size of the main thread is not determined by Rust". Our recursive function with a 512-byte frame reached depth 5,000 on the main thread, then aborted on a spawned thread: `thread '<unknown>' has overflowed its stack`, exit status 134. Recursion on input depth (JSON nesting, tree walks, a long linked list's recursive drop) needs an explicit limit or a loop.

> **tip:** Review rule: search the diff for `unwrap`, `expect`, `[`, `split_at`, `remove(`, `chunks(`, `step_by(`, `from_secs_f64` and `/`. For each, find where the argument comes from. If it can come from outside the program, ask for the Option-returning sibling or a validated type such as NonZeroUsize.

**Quiz:** Which call can panic on valid-looking input?
A. `v.get(i)` on a Vec
B. `items.chunks(n)` on a slice
C. `map.get(&key)` on a HashMap
D. `s.parse::<u16>()` on a string

*Answer:* B. `items.chunks(n)` on a slice. `chunks` panics if n is zero. The other three return Option or Result: they report the problem as a value and leave the decision to the caller.

**Quiz:** A background thread in a long-running service hits `unwrap()` on a None and panics. Nobody calls join() on its handle. What happens?
A. The panic message is printed and that thread ends; the rest of the service keeps running without it
B. The whole process exits with status 101
C. The panic is silently ignored and the thread continues from the next line
D. The compiler would have rejected an unwrap in a spawned thread

*Answer:* A. The panic message is printed and that thread ends; the rest of the service keeps running without it. A panic unwinds only the thread it happens in. The default panic hook prints the message to stderr, the thread ends, and its JoinHandle would report Err if anyone joined it. The service now silently lacks whatever that thread did (flushing metrics, renewing a lease).

## Lesson 7: Panics across threads: mutex poisoning and half-done updates

A `Mutex<T>` lets only one thread at a time reach the data inside: `lock()` returns a *guard*, and dropping the guard unlocks. Unwinding releases locks, which sounds like good news: a panicking thread cannot leave a mutex locked forever. But think about *when* it releases it. If the panic happens halfway through an update, the next thread to lock the mutex sees data in a state no correct code path would ever produce.

The standard library's answer is **poisoning**. The [Mutex docs](https://doc.rust-lang.org/std/sync/struct.Mutex.html#poisoning) say a mutex becomes poisoned when the thread holding it panics, and from then on `lock()` returns an `Err(PoisonError)` because the data "is likely tainted (some invariant is not being upheld)". An **invariant** is a property the code promises always holds between operations, such as "the balances add up to the same total".

```
fn transfer(accts: &Mutex<Vec<i64>>, from: usize, to: usize, amount: &str) {
    let mut g = accts.lock().unwrap();
    g[from] -= 50;                                // debit first
    let amount: i64 = amount.parse().unwrap();    // panics on bad input
    g[to] += amount;                              // credit never happens
}

fn main() {
    let accts = Arc::new(Mutex::new(vec![100i64, 0]));
    let a = Arc::clone(&accts);
    let h = thread::spawn(move || transfer(&a, 0, 1, "fifty"));
    println!("worker join is_err: {}", h.join().is_err());
    match accts.lock() {
        Ok(g) => println!("ok: {:?}", *g),
        Err(p) => println!("poisoned, data inside: {:?}", *p.into_inner()),
    }
    let a2 = Arc::clone(&accts);
    let h2 = thread::spawn(move || transfer(&a2, 0, 1, "10"));
    println!("second worker join is_err: {}", h2.join().is_err());
    println!("main still running");
}
```
*Two bugs an assistant combines easily: a hard-coded debit and parsing after the first write. Imports omitted.*

**Predict:** The first worker panics on "fifty". What does main print about the data, and what happens to the second, valid transfer?

*Answer:* ```
worker join is_err: true
poisoned, data inside: [50, 0]
second worker join is_err: true
main still running
```

The total went from 100 to 50: the debit happened, the credit did not. The mutex is poisoned, so the second worker's `accts.lock().unwrap()` panics with `called Result::unwrap() on an Err value: PoisonError { .. }`. One bad request now fails every later transfer, and the process keeps running with exit status 0.

**Animation: A panic while holding the lock**
1. Worker 1 locks and debits account 0. The data is now mid-update: 50 and 0.
2. parse() fails and unwrap panics. Unwinding drops the guard, which unlocks the mutex and, because the thread is panicking, marks it poisoned.
3. Worker 2 locks a valid transfer. lock() returns Err(PoisonError) and unwrap turns it into a second panic.
4. main chooses to look inside with into_inner() and sees the broken invariant. Whether to repair, reset or stop is a decision only the program can make.

What should the code do instead? Three changes, in order of importance:

1. **Validate before mutating.** Parse `amount` before taking the lock, so the only code inside the critical section cannot fail. This is the same "update bookkeeping before the operation that can panic" rule that *Secure code review* applies to unsafe code.
2. **Decide what poisoning means.** `lock().unwrap()` says "a poisoned lock is a bug, crash this thread too". That is a reasonable default. If the data can be checked or rebuilt, match on the error, repair the state through `into_inner()` on the `PoisonError`, then call [Mutex::clear_poison](https://doc.rust-lang.org/std/sync/struct.Mutex.html), stable since Rust 1.77.
3. **Join your threads.** `join()` returning `Err` is the only signal that a worker died.

Not every mutex poisons. `tokio::sync::Mutex` and the parking_lot crate's mutex do not, so with them a panic mid-update leaves the half-done data silently available. Under those types, rule 1 is the only protection.

> **warn:** Misconception: "unwinding cleans up, so a panic is safe". Unwinding frees memory and releases locks. It does not undo writes. Any panic between two related writes inside a critical section leaves the shared state inconsistent for whoever locks next.

**Quiz:** Which change best prevents the [50, 0] state in `transfer`?
A. Replace `lock().unwrap()` with `lock().unwrap_or_else(|e| e.into_inner())`
B. Switch to `parking_lot::Mutex`, which does not poison
C. Parse `amount` before locking, then do both writes inside the lock
D. Build with `panic = "abort"` so the update never becomes visible

*Answer:* C. Parse `amount` before locking, then do both writes inside the lock. With parsing moved out, nothing inside the critical section can panic, so both writes always happen together. Ignoring poison or using a non-poisoning mutex hides the broken state instead of preventing it. Abort does stop the process, but it also kills every other request and still loses the debit.

**Quiz:** In the run above, why did the second, valid transfer fail?
A. The first worker still held the lock because unwinding does not drop guards
B. Arc::clone failed because the first thread panicked while holding a clone
C. The vector had been deallocated by the first thread's unwinding
D. The mutex was poisoned, and the second worker called unwrap() on the Err that lock() returned

*Answer:* D. The mutex was poisoned, and the second worker called unwrap() on the Err that lock() returned. Unwinding did drop the guard, so the lock was free. But a mutex released by a panicking thread is poisoned, lock() returns Err(PoisonError), and unwrap() on that Err panics. The Arc and the vector are still alive; main read [50, 0] from them afterwards.

## Lesson 8: Patterns that match more than you think

In a `match`, a bare lowercase name in a pattern is not a comparison. The Reference's section on [identifier patterns](https://doc.rust-lang.org/reference/patterns.html#identifier-patterns) explains that an identifier pattern **binds** the matched value to a new variable, and it matches anything. Only a path that names a constant or an enum variant compares.

So `match x { limit => .. }` does not test whether `x == limit`. It creates a new variable called `limit`, shadowing the old one, and always takes that arm. This is a favourite mistake in generated code because it reads naturally in English.

```
const ROOT_UID: u32 = 0;

fn role(uid: u32, owner_uid: u32) -> &'static str {
    match uid {
        ROOT_UID => "root",
        owner_uid => "owner", // intended: "is uid equal to owner_uid?"
        _ => "guest",
    }
}

fn main() {
    for uid in [0, 1000, 4242] {
        println!("uid {uid}: {}", role(uid, 1000));
    }
}
```
*ROOT_UID is a constant, so that arm compares. owner_uid is a variable.*

**Predict:** Does this compile? If so, what does it print for uids 0, 1000 and 4242?

*Answer:* It compiles, with three **warnings**: `unreachable pattern` on the `_` arm, and `unused variable: owner_uid` twice (once for the parameter, once for the new binding). Then it prints:

```
uid 0: root
uid 1000: owner
uid 4242: owner
```

Every non-root user is the owner. In a code base where warnings scroll past by the hundred, this ships. The fix is a guard: `u if u == owner_uid => "owner"`.

**Animation: match uid with uid = 4242**
1. The scrutinee (the value being matched) is 4242. Arms are tried top to bottom.
2. ROOT_UID resolves to a constant, so this arm compares: 4242 == 0 is false.
3. owner_uid is not a constant in scope, so it is a binding pattern: it always matches and creates a new owner_uid = 4242, hiding the parameter (1000).
4. The function returns "owner". The `_` arm can never run, which is what the unreachable_patterns warning was saying.

The same trap with an enum variant is now caught. If `Status` is not imported and you write `match s { Active => true, _ => false }`, rustc 1.90 stops with **error[E0170]**: pattern binding `Active` is named the same as one of the variants of the type `Status`, from the deny-by-default `bindings_with_variant_name` lint, and suggests `Status::Active`. Constants get no such protection: a typo such as `ROOT_UIDD` silently becomes a binding, with only the unreachable-pattern and naming warnings to give it away.

A second pattern trap is the **wildcard arm**. Rust's exhaustiveness check forces a `match` to cover every enum variant, which is the best refactoring tool the language has. `_ =>` switches it off.

```
enum Status { Active, Suspended, Deleted, PendingReview } // PendingReview added later

fn billable_wild(s: &Status) -> bool {
    match s {
        Status::Suspended | Status::Deleted => false,
        _ => true, // PendingReview silently becomes billable
    }
}

fn billable_exhaustive(s: &Status) -> bool {
    match s {
        Status::Active => true,
        Status::Suspended | Status::Deleted => false,
    }
}

error[E0004]: non-exhaustive patterns: `&Status::PendingReview` not covered
  --> l8_wild.rs:11:11
   |
11 |     match s {
   |           ^ pattern `&Status::PendingReview` not covered
```
*Adding a variant breaks the exhaustive match at compile time, which is what you want. The wildcard version compiles and bills accounts under review.*

> **tip:** Review rule: in every `match`, check that each lowercase name in a pattern is meant to bind, not compare; read compiler warnings about unreachable patterns as errors. On enums the project owns, prefer listing variants to `_`, so a new variant forces every match to be revisited. Clippy's restriction lint `wildcard_enum_match_arm` can enforce that.

**Quiz:** Which arm compares the scrutinee with the local variable `expected` instead of binding a new variable?
A. `expected => ...`
B. `x if x == expected => ...`
C. `ref expected => ...`
D. `expected @ _ => ...`

*Answer:* B. `x if x == expected => ...`. A match guard (`if` after the pattern) is ordinary code, so `x == expected` compares with the local. The other three are all binding patterns: each matches any value and introduces a new name.

**Quiz:** Your team adds a `PendingReview` variant to its own `Status` enum. Which existing code keeps compiling but may now give the wrong answer for the new variant, without anyone being asked to decide?
A. A match that lists every variant explicitly
B. A match with a `_ => true` arm meaning "billable"
C. A function that only ever constructs `Status::Active`
D. A `Display` impl whose match names every variant

*Answer:* B. A match with a `_ => true` arm meaning "billable". The wildcard arm silently absorbs the new variant, so accounts under review are billed. Matches that list every variant stop compiling with E0004 and force a decision, and code that only builds `Status::Active` never meets the new variant. `matches!` and `if let` also answer "no" for a new variant, so read them with the same question.

## Lesson 9: How long does a lock live? Guards, temporaries and Rust 2024

`m.lock().unwrap()` returns a `MutexGuard`, and the mutex stays locked until that guard is dropped. When you bind it with `let g = ...`, it is dropped at the end of the block. When you do not bind it, as in `m.lock().unwrap().len()`, the guard is a **temporary** value, and the question becomes: when is a temporary dropped?

The Reference's section on [temporary scopes](https://doc.rust-lang.org/reference/destructors.html#temporary-scopes) answers it. A temporary lives until the end of the smallest enclosing scope from a list, which includes a whole statement, the condition of an `if` or `while`, and an `if let` or `while let` condition **together with its body**. It also notes that the scrutinee of a `match` is *not* a temporary scope, so temporaries there live until the end of the whole `match` statement.

```
fn get_or_load(cache: &Mutex<HashMap<String, String>>, k: &str) -> String {
    match cache.lock().unwrap().get(k) {
        Some(v) => v.clone(),
        None => {
            let v = format!("value-for-{k}");
            cache.lock().unwrap().insert(k.to_string(), v.clone());
            v
        }
    }
}

fn main() {
    let cache = Mutex::new(HashMap::new());
    println!("start");
    println!("{}", get_or_load(&cache, "a"));
    println!("done");
}
```
*A cache-aside helper. Each lock() looks short-lived.*

**Predict:** What does this program print?

*Answer:* Only `start`. Then it hangs; we stopped it with `timeout 3`, which reported exit status 124.

The guard from the first `lock()` is a temporary in the match scrutinee, so it lives until the end of the `match`, including the `None` arm. The second `lock()` on the same thread then waits for itself. The [Mutex::lock docs](https://doc.rust-lang.org/std/sync/struct.Mutex.html) say that locking a mutex the current thread already holds is unspecified, but "this function will not return on the second call (it might panic or deadlock, for example)". On macOS it deadlocked.

The **2024 edition** (Rust 1.85 and later) narrowed two of these scopes, as the Reference notes. First, the [edition guide on if let temporary scope](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-if-let-scope.html) says temporaries from an `if let` scrutinee are now dropped **before** the `else` branch runs, instead of after. `match` did not change. We compiled the same cache helper written both ways, using `try_lock` so the program reports instead of hanging:

```
## edition 2021
if let: else branch finds the lock STILL HELD
match: None arm finds the lock STILL HELD
## edition 2024
if let: else branch got the lock
match: None arm finds the lock STILL HELD
```

So the same `if let` code is a deadlock or not depending on the `edition` line. Second, temporaries in a block's tail expression now drop right after it is evaluated, before the block's locals ([edition guide](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-tail-expr-scope.html)): a function ending in `c.borrow().len()` on a local RefCell compiled in 2024 and failed with E0597 in 2021.

`while let` keeps its scrutinee temporaries for the whole loop body, in every edition. That turns a common worker-pool loop into a hidden serialization point: the queue stays locked while each job runs, so only one worker can work at a time. We ran 4 worker threads over 16 jobs of 50 ms each (release build):

```
while let:          908.507083ms
pop, then process:  227.95ms
```

16 jobs x 50 ms = 800 ms if they run one at a time; 4 workers in parallel need 4 rounds x 50 ms = 200 ms. The measured times sit just above those bounds because `sleep` overshoots slightly. No deadlock, no warning, just a pool that is 4 times slower than it looks.

**Animation: 4 workers, 16 jobs of 50 ms**
1. while let Some(job) = q.lock().unwrap().pop() { process(job) }: the guard lives through process(), so workers take turns. Simplified: real hand-off order is up to the OS; the total is 16 x 50 = 800 ms.
2. let next = q.lock().unwrap().pop(); ends the statement, so the guard drops at the semicolon. Workers hold the lock for microseconds and run jobs side by side: 4 rounds, 200 ms.

```
// Fixed worker loop: the guard is a temporary of a let statement
loop {
    let next = q.lock().unwrap().pop(); // guard dropped at the ;
    let Some(job) = next else { break };
    process(job);
}

// Fixed cache helper: decide under the lock, act after it
let cached = cache.lock().unwrap().get(k).cloned(); // guard dropped at the ;
if let Some(v) = cached { return v; }
let v = load(k);                                     // slow work, no lock held
cache.lock().unwrap().entry(k.to_string()).or_insert(v).clone()
```
*Pull the locked expression into its own let statement. Using entry() also handles another thread inserting the key while load() ran.*

What do the tools catch? We ran Clippy 0.1.90 with the nursery lint `significant_drop_in_scrutinee` enabled. It flagged the `while let` worker loop ("temporary with significant Drop in while let scrutinee will live until the end of the while let expression") but **not** the deadlocking `match`, presumably because the arm borrows from the guard. And `let _ = m.lock().unwrap();`, written to "hold the lock for this section", is a hard error from rustc's deny-by-default `let_underscore_lock` lint, because `_` does not bind and the guard is dropped immediately; `let _guard = ...` keeps it.

> **key:** A guard you did not name lives as long as its temporary scope: the whole statement, the whole `match`, the whole `while let` loop body, and in editions before 2024 the `else` of an `if let` and the rest of the block after a tail expression. When a line both locks and branches, move the lock into its own `let` statement.

**Quiz:** Which line releases the mutex before `slow_io()` runs, in every edition?
A. `if let Some(x) = m.lock().unwrap().pop() { slow_io(x) }`
B. `match m.lock().unwrap().pop() { Some(x) => slow_io(x), None => {} }`
C. `let x = m.lock().unwrap().pop(); if let Some(x) = x { slow_io(x) }`
D. `while let Some(x) = m.lock().unwrap().pop() { slow_io(x) }`

*Answer:* C. `let x = m.lock().unwrap().pop(); if let Some(x) = x { slow_io(x) }`. In option C the guard is a temporary of the `let` statement and is dropped at its semicolon. In `if let` the scrutinee temporaries live through the consequent body (the 2024 change only moved the drop before `else`), the `match` keeps them to the end of the match, and `while let` keeps them through each loop body.

**Quiz:** Why did `let _ = log.lock().unwrap();` fail to compile in our test?
A. The deny-by-default let_underscore_lock lint: `_` drops the guard at once, so the lock would not be held
B. MutexGuard cannot be assigned to a pattern
C. The 2024 edition forbids discarding a Result
D. Clippy rejects every unused variable in release builds

*Answer:* A. The deny-by-default let_underscore_lock lint: `_` drops the guard at once, so the lock would not be held. The `_` pattern never binds, so the guard is dropped at the end of the statement and the "critical section" below it runs unlocked. rustc turns this into an error (let_underscore_lock) and suggests `let _unused = ...` or an explicit `drop(...)`.

## Lesson 10: Drop order, leaks and destructors that never run

RAII (resource acquisition is initialization) is the pattern where a value's destructor releases what it owns: files close, buffers flush, locks unlock, threads get joined. In Rust the destructor is the `Drop` trait. Reviewing RAII code means knowing two things: the **order** in which drops run, and the cases where they **do not run at all**.

The order is fixed by the [Reference on destructors](https://doc.rust-lang.org/reference/destructors.html): local variables are dropped in reverse order of declaration; a struct's fields are dropped in declaration order, after the struct's own `drop` method; temporaries at the end of their temporary scope; and `let _ = Noisy(..)` drops a newly created value at the end of that statement because `_` does not bind. (On an existing variable, `let _ = x;` neither moves nor drops `x`.)

**Animation: Who is dropped when**
1. `_a` is a real binding (a name starting with underscore still binds). It lives to the end of main.
2. `_` is a wildcard pattern, not a name, so the value is dropped at the end of this statement.
3. The temporary Noisy lives until the end of the println! statement, after its length is printed.
4. At the closing brace, locals drop in reverse order: _p first (its fields in declaration order), then _b, then _a.

Order matters most when one value's destructor waits for another's. The [Rust Book's thread pool chapter](https://doc.rust-lang.org/book/ch21-03-graceful-shutdown-and-cleanup.html) hits exactly this. Here is the small version an assistant produces for "a background worker that is joined on drop":

```
struct Worker {
    handle: Option<JoinHandle<()>>,
    tx: Sender<String>,
}

impl Worker {
    fn new() -> Self {
        let (tx, rx) = channel::<String>();
        let handle = thread::spawn(move || {
            for job in rx {               // ends when every Sender is dropped
                println!("worker: {job}");
            }
            println!("worker: channel closed, exiting");
        });
        Worker { handle: Some(handle), tx }
    }
}

impl Drop for Worker {
    fn drop(&mut self) {
        println!("drop: joining worker");
        if let Some(h) = self.handle.take() {
            h.join().unwrap();           // waits for the loop above to end
        }
        println!("drop: done");
    }
}
```
*main creates a Worker, submits two jobs, and returns.*

**Predict:** main submits "resize image 1" and "resize image 2" and leaves scope. What is the last line printed?

*Answer:* ```
main: leaving scope
drop: joining worker
worker: resize image 1
worker: resize image 2
```

and then nothing: the program hangs (our `timeout 3` run exited with 124, and three runs printed the same lines). `Drop::drop` runs **before** the fields are dropped, so `self.tx` is still alive while `drop` waits in `join()`. The worker's `for job in rx` loop only ends when every `Sender` is gone. Each side waits for the other.

**Animation: Join in Drop while still holding the Sender**
1. Two jobs go through the channel and the worker prints them.
2. main's scope ends. Rust calls Worker::drop first; the fields, including tx, are dropped only after it returns.
3. drop calls join() and waits for the thread. The thread waits in recv for a message or a closed channel. Neither can happen: a deadlock.
4. Fix, as in the Rust Book: store Option<Sender>, and in drop call drop(self.tx.take()) before join(). The channel closes, the loop ends, join returns.

Now the cases where destructors do not run. The Reference lists "exiting without calling destructors" as safe behavior, and [mem::forget](https://doc.rust-lang.org/std/mem/fn.forget.html) explains why it is not `unsafe`: Rust's safety guarantees "do not include a guarantee that destructors will always run", since an `Rc` cycle or `process::exit` can skip them anyway. The [process::exit docs](https://doc.rust-lang.org/std/process/fn.exit.html) say no destructors on the current stack or any other thread's stack will be run.

That bites buffered output. [BufWriter](https://doc.rust-lang.org/std/io/struct.BufWriter.html) collects writes in memory and writes them out when full or on drop. A CLI that writes a report and then calls `std::process::exit(1)` because some rows failed left us with a **0-byte report.csv**: the three rows never left the buffer. Its docs add a second trap: "It is critical to call flush before BufWriter<W> is dropped", because errors during the flush in `drop` are ignored. A full disk is then silent data loss.

Crates use the same Drop-based design for effects you might not expect, and a missing line changes behavior with no error. An sqlx `Transaction` that is dropped without `commit()` rolls back, so a handler can return `Ok` with nothing written. A `tempfile::TempDir` deletes its directory when dropped, so `tempdir()?.path().to_owned()` keeps a path to a directory that is already gone. Both are demonstrated in lesson 21.

> **tip:** Review rule: for every type with a Drop that waits (join, flush, network close), check what else it still owns while it waits. For every process::exit, ask what is still buffered. Prefer returning `ExitCode` or `Result` from main, and call `flush()` explicitly, handling its error, before a BufWriter goes out of scope.

**Quiz:** Which statement about destructors in safe Rust is true?
A. Drop always runs eventually, so leaking a value requires unsafe code
B. A struct's fields are dropped before its own Drop::drop method runs
C. `let _x = make();` and `let _ = make();` both keep the new value alive until the end of the scope
D. `mem::forget` and `Rc` cycles can prevent Drop from running, and both are safe

*Answer:* D. `mem::forget` and `Rc` cycles can prevent Drop from running, and both are safe. Leaks are safe: mem::forget is a safe function and its docs say destructors are not guaranteed to run. Drop::drop runs first and the fields afterwards (which is why the Worker deadlocked). `_x` binds, `_` does not, so only `_x` keeps the value.

## Lesson 11: Errors that vanish: let _, .ok() and silent defaults

Rust's `Result` type makes errors values that must be handled. The compiler backs this up with `#[must_use]`: the [Reference on the must_use attribute](https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-must_use-attribute) describes the `unused_must_use` lint, which warns when such a value is discarded. `Result` is marked `must_use`.

But there are many ways to *handle* an error that amount to throwing it away, and generated code reaches for them when the prompt only described the happy path. Here is a config reader for a list of ports, one per line.

```
const INPUT: &str = "8080\n80 80\n443\n-1\n";

fn ports_lenient(s: &str) -> Vec<u16> {
    s.lines().filter_map(|l| l.parse().ok()).collect() // bad lines vanish
}

fn ports_strict(s: &str) -> Result<Vec<u16>, ParseIntError> {
    s.lines().map(|l| l.parse::<u16>()).collect() // stops at the first error
}

fn port_or_default(s: &str) -> u16 {
    s.parse().unwrap_or_default() // "80 80" becomes port 0
}

fn send(n: u16) -> Result<(), String> {
    if n == 0 { Err("port 0".into()) } else { Ok(()) }
}

fn main() {
    println!("lenient: {:?}", ports_lenient(INPUT));
    println!("strict:  {:?}", ports_strict(INPUT));
    println!("default: {}", port_or_default("80 80"));
    send(0);          // warning: unused Result
    let _ = send(0);  // silent
}
```
*Four ways to deal with a parse error. Only one tells anyone.*

**Predict:** The input has two bad lines ("80 80" and "-1"). What do the three println! lines show, and which of the two send(0) calls does the compiler warn about?

*Answer:* ```
lenient: [8080, 443]
strict:  Err(ParseIntError { kind: InvalidDigit })
default: 0
```

The lenient reader dropped two of four lines without a trace. The default reader turned a typo into port 0. Only `send(0);` gets a warning (`unused Result that must be used`), and the warning's own help text suggests: *use `let _ = ...` to ignore the resulting value*. That suggestion silences it, which is how the second call came to exist.

**Animation: Four input lines, three readers**
1. Two lines are not valid u16 values: "80 80" has a space and "-1" is negative.
2. filter_map(|l| l.parse().ok()) converts each Err to None and skips it. The output is shorter, and nothing records why.
3. Collecting an iterator of Result into Result<Vec<_>, _> stops at the first Err and returns it. The caller must deal with it.
4. unwrap_or_default (row or_default) replaces each error with 0, a valid-looking value that flows on into the program.

The patterns to look for, all of which compile without warnings:

- `let _ = fallible();` discards a Result on purpose. Sometimes right (best-effort cleanup), often not.
- `.ok()`, `filter_map(Result::ok)`, `.flatten()` over Results: errors become `None` and disappear.
- `unwrap_or_default()`, `unwrap_or(0)`: the error becomes a plausible value.
- `if let Ok(x) = r { .. }` with no `else`: the Err path does nothing.
- `.map_err(|_| MyError::Failed)`: the error survives but its cause is thrown away.

The fix is not "never ignore errors". It is to make each choice visible: return the error with `?`, log it with context, or write a comment saying why ignoring it is correct. Clippy's `let_underscore_must_use` (restriction group) flags every `let _ =` on a must_use value if a project wants to forbid the pattern.

> **warn:** Following the compiler's suggestion is not always fixing the problem. The unused_must_use help text offers `let _ = ...` because it cannot know your intent. An assistant that "fixes all warnings" will apply it mechanically, turning a visible warning into an invisible lost error.

**Quiz:** Which line keeps the information that something went wrong?
A. `let n: u16 = s.parse().unwrap_or(8080);`
B. `let ports: Vec<u16> = lines.map(|l| l.parse()).collect::<Result<_, _>>()?;`
C. `let ports: Vec<u16> = lines.filter_map(|l| l.parse().ok()).collect();`
D. `if let Ok(n) = s.parse::<u16>() { use_port(n); }`

*Answer:* B. `let ports: Vec<u16> = lines.map(|l| l.parse()).collect::<Result<_, _>>()?;`. Collecting into Result and applying `?` returns the first parse error to the caller. The other three replace, skip or ignore the error, so the caller sees a normal-looking result.

## Lesson 12: File and socket I/O: short reads, kept newlines and endless loops

File and socket I/O is where generated code meets the operating system, and the [std::io](https://doc.rust-lang.org/std/io/index.html) traits are precise about what they do **not** promise. Three methods cause most of the bugs: `read_line`, which keeps more than you expect; `read`, which may return less than you asked for; and `lines()`, whose errors are easy to skip. None of the examples below gets a rustc warning.

Start with something small: a file of limits, one number per line, `10`, `20` and `30`. Here is the loader an assistant writes for it. The examples read from an in-memory `Cursor`, which implements the same `BufRead` trait as a buffered file.

```
use std::io::{BufRead, Cursor};

// Reads one limit per line.
fn read_limits(mut r: impl BufRead) -> Vec<Result<u32, String>> {
    let mut line = String::new();
    let mut out = Vec::new();
    while r.read_line(&mut line).unwrap() > 0 {
        out.push(line.parse::<u32>().map_err(|e| format!("{line:?}: {e}")));
    }
    out
}

fn main() {
    for r in read_limits(Cursor::new("10\n20\n30\n")) {
        println!("{r:?}");
    }
}
```
*The loop stops when read_line returns Ok(0), which means end of input. That part is right.*

**Predict:** The input has three valid numbers. How many of them does `read_limits` parse?

*Answer:* None of them. Our run (rustc 1.90.0) printed:

```
Err("\"10\\n\": invalid digit found in string")
Err("\"10\\n20\\n\": invalid digit found in string")
Err("\"10\\n20\\n30\\n\": invalid digit found in string")
```

Two separate mistakes. `read_line` keeps the newline, and `"10\n"` is not a number. And it **appends** to the buffer, so the second call leaves `"10\n20\n"` in `line`. Even with the newline trimmed, the second and third lines would fail.

**Animation: The String buffer after each read_line call**
1. The buffer starts empty. Each call to read_line appends one line to it, including the newline byte (shown as the two characters backslash and n).
2. First call: both versions hold 10 plus a newline. parse rejects the newline, so even this first line fails in the original.
3. Second call. The original appends 20 to the old content. The fixed loop called line.clear() first, so it holds only the new line.
4. Third call: the original buffer now holds all three lines. The fixed version parses line.trim_end(), which drops the newline (muted), and gets 30.

Both behaviors are documented in [BufRead::read_line](https://doc.rust-lang.org/std/io/trait.BufRead.html#method.read_line): it appends bytes "up to, and including, the delimiter", and "Previous content of the buffer will be preserved. To avoid appending to the buffer, you need to clear it first." It returns `Ok(0)` at end of input.

The fix is `line.clear()` at the top of each iteration and `line.trim_end()` before parsing. Simpler still, iterate `r.lines()`, which yields each line without its trailing `\n` or `\r\n` as a fresh `String`. With that fix the same input gives `Ok(10)`, `Ok(20)`, `Ok(30)`.

Clippy has a deny-by-default lint for part of this, `read_line_without_trim` (correctness group): it rejects `std::io::stdin().read_line(&mut s)` followed by `s.parse()`. In our run it did **not** fire on the generic `impl BufRead` version above, so do not count on it.

The second trap is `read`. [Read::read](https://doc.rust-lang.org/std/io/trait.Read.html#method.read) fills *some* of the buffer and returns how many bytes it wrote: "It is not an error if the returned value n is smaller than the buffer size, even when the reader is not at the end of the stream yet." TCP and Unix sockets are byte streams, so one `read` is not one message. `Write::write` has the mirror rule: its docs say "It is not considered an error if the entire buffer could not be written". We simulated a peer that sends a 16-byte header in two pieces, as a network may deliver it:

```
let (mut client, mut server) = UnixStream::pair()?;
let t = thread::spawn(move || {
    client.write_all(b"HDR1").unwrap();
    thread::sleep(Duration::from_millis(50));
    client.write_all(b"len=00000042").unwrap();
    client
});
let mut header = [0u8; 16];
let n = server.read(&mut header)?;            // looks like "read the header"
println!("read returned {n}: {:?}", String::from_utf8_lossy(&header));
let mut rest = [0u8; 12];
server.read_exact(&mut rest)?;                // waits until all 12 arrive
println!("read_exact got: {:?}", String::from_utf8_lossy(&rest));
let mut client = t.join().unwrap();

client.set_nonblocking(true)?;
let frame = vec![7u8; 1 << 20];               // 1 MiB
println!("write returned {} of {}", client.write(&frame)?, frame.len());

read returned 4: "HDR1\0\0\0\0\0\0\0\0\0\0\0\0"
read_exact got: "len=00000042"
write returned 8192 of 1048576
```
*macOS, rustc 1.90.0. The write count is what the socket buffer had room for; one run printed 8191. A blocking socket may also return a short count.*

The code that checked `?` on `read` treated 4 bytes as a full header, and the 12 zero bytes after them are not data. The fixes are the methods that loop for you: `read_exact` (returns an `UnexpectedEof` error if the stream ends first), `read_to_end`, and `write_all`. They also retry `ErrorKind::Interrupted`, which the `read` docs call "non-fatal". For messages on a stream, add a length prefix or a delimiter.

This one has a good default lint. Clippy's `unused_io_amount` (correctness, **deny**) rejected both `sock.read(&mut h)?;` and `sock.write(frame)?;` in our run: `read amount is not handled` and `written amount is not handled`. Its documentation notes the same rule for Tokio's async read and write.

```
fn count_lines(path: &str) -> std::io::Result<usize> {
    let f = File::open(path)?;                        // Ok, even for a directory
    Ok(BufReader::new(f).lines().flatten().count())  // skips every Err
}

fn count_lines_fixed(path: &str) -> std::io::Result<usize> {
    let mut n = 0;
    for line in BufReader::new(File::open(path)?).lines() {
        line?;                                        // first error ends the loop
        n += 1;
    }
    Ok(n)
}

$ timeout 10 ./count tmp        # tmp is a directory
fixed: Err(Os { code: 21, kind: IsADirectory, message: "Is a directory" })
map_while: 0
$ echo $?
124
```
*main prints count_lines_fixed, then lines().map_while(Result::ok).count(), then count_lines. The third never returned: timeout killed it after 10 seconds (exit 124).*

[Lines](https://doc.rust-lang.org/std/io/struct.Lines.html) yields `io::Result<String>`, one item per line or per failed read. `flatten()` and `filter_map(Result::ok)` silently skip the errors and ask for the next item. When every read fails the same way, as reading from a directory does, the iterator produces errors forever and the loop never ends. On macOS and Linux, `File::open` on a directory succeeds; that is the operating system's behavior, which the std docs do not describe.

Clippy flags it by default: `flatten() will run forever if the iterator repeatedly produces an Err` (`lines_filter_map_ok`, suspicious, warn). `map_while(Result::ok)` stops at the first error but still hides it; the `line?` loop reports it to the caller.

```
fn save(path: &str, json: &str) -> std::io::Result<()> {
    let mut f = OpenOptions::new().write(true).create(true).open(path)?;
    f.write_all(json.as_bytes())
}

save("tmp/state.json", r#"{"count":12345}"#)?;
save("tmp/state.json", r#"{"count":7}"#)?;
println!("file now: {}", fs::read_to_string("tmp/state.json")?);
fs::set_permissions("tmp/state.json", Permissions::from_mode(644))?;
println!("mode: {:o}", fs::metadata("tmp/state.json")?.permissions().mode() & 0o7777);

file now: {"count":7}345}
mode: 1204
$ ls -l tmp/state.json
--w----r-T  ...
```
*Two file-system calls that look complete. Clippy flagged both: suspicious_open_options (warn) and non_octal_unix_permissions (deny).*

Four file-system defaults to check in review:

- **create without truncate.** [OpenOptions::truncate](https://doc.rust-lang.org/std/fs/struct.OpenOptions.html#method.truncate) is off unless set, so a shorter write leaves the old tail: `{"count":7}345}` is no longer valid JSON. Use `File::create` or add `.truncate(true)`.
- **Decimal permissions.** `644` is decimal, which is octal 1204: write-only for the owner, read-only for others, plus the sticky bit. Write `0o644`.
- **Not atomic.** `fs::write` truncates and then writes, so a crash in between leaves a torn file. Write a temporary file in the same directory, call `sync_all()`, then [fs::rename](https://doc.rust-lang.org/std/fs/fn.rename.html), which replaces the target but "will not work if the new name is on a different mount point".
- **Unordered directories.** The [read_dir docs](https://doc.rust-lang.org/std/fs/fn.read_dir.html): "The order in which read_dir returns entries can change between calls." Sort the entries when output or a hash depends on them.

> **tip:** Review rule: search the diff for `read_line`, `.read(`, `.write(`, `lines().flatten()`, `filter_map(Result::ok)`, `OpenOptions`, `from_mode(` and `read_dir`. Each one has a documented case the happy path never exercises: an appended buffer, a short count, an endless error, a stale tail, a decimal mode or a different order. Run Clippy: it rejects or warns on most of them by default.

**Quiz:** `let n = file.read(&mut header)?;` returned `Ok` for a 16-byte `header`, and the code ignores `n`. What do you know about `header`?
A. All 16 bytes were filled, because read only returns Ok when the buffer is full
B. Between 0 and 16 bytes were filled; n says how many, and 0 means end of file (or an empty buffer)
C. Either all 16 bytes were filled or the call returned an UnexpectedEof error
D. The header is complete unless the file is shorter than 16 bytes, in which case read pads it with zeros

*Answer:* B. Between 0 and 16 bytes were filled; n says how many, and 0 means end of file (or an empty buffer). Read::read may return fewer bytes than the buffer holds even before end of file, and Ok(0) means end of input. Option C describes read_exact, which is the method this code wanted. The zeros in a short read are just whatever the buffer held before.

**Quiz:** `path` turns out to be a directory, and `File::open(path)` succeeded. Which loop over `BufReader::new(f).lines()` ends and **reports** the problem to the caller?
A. `for l in lines.flatten() { .. }`
B. `for l in lines.filter_map(Result::ok) { .. }`
C. `for l in lines.map_while(Result::ok) { .. }`
D. `for l in lines { let l = l?; .. }`

*Answer:* D. `for l in lines { let l = l?; .. }`. The first two skip every Err and never end, because a directory makes every read fail. map_while stops at the first Err but discards it, so the caller sees an empty file. Only the `?` version returns the IsADirectory error.

## Lesson 13: Paths, processes, arguments and clocks: where the OS disagrees

The standard library wraps operating system concepts in friendly types: `Path`, `Command`, `std::env::args`, `SystemTime`. Each wrapper keeps the OS semantics, and those are not always the ones the method name suggests. Generated code tends to use each wrapper in its happy-path sense.

Take a small "archive uploads" tool. It joins a user-supplied file name onto an upload directory and picks a handler by file extension.

```
use std::path::Path;

fn main() {
    let base = Path::new("/srv/uploads");
    for name in ["report.pdf", "/etc/passwd"] {
        println!("join({name:?}) = {:?}", base.join(name));
    }
    for f in ["archive.tar.gz", ".bashrc", "notes."] {
        let p = Path::new(f);
        println!("{f:?}: extension = {:?}, file_stem = {:?}", p.extension(), p.file_stem());
    }
    println!("{}", Path::new("/srv/uploads/a").starts_with("/srv/up"));
}
```
*The extension decides between the gzip handler and a plain copy.*

**Predict:** What does `base.join("/etc/passwd")` return? What is the extension of `archive.tar.gz`, and does `.bashrc` have one?

*Answer:* ```
join("report.pdf") = "/srv/uploads/report.pdf"
join("/etc/passwd") = "/etc/passwd"
"archive.tar.gz": extension = Some("gz"), file_stem = Some("archive.tar")
".bashrc": extension = None, file_stem = Some(".bashrc")
"notes.": extension = Some(""), file_stem = Some("notes")
false
```

Joining an absolute path **replaces** the base. The extension is only the text after the last dot, a name that starts with its only dot has none, and `starts_with` compares whole path components, so `/srv/uploads/a` does not start with `/srv/up`.

Each result is in the [Path docs](https://doc.rust-lang.org/std/path/struct.Path.html#method.join): for `join`, "If path is absolute, it replaces the current path" (Windows adds rules for prefixes like `C:`). `extension` and `file_stem` split at the final dot; `starts_with` "Only considers whole path components to match". `join` also keeps `..` components as they are, so `/srv/uploads/../../etc` still passes a `starts_with("/srv/uploads")` check. Turning that into an attack, and the canonicalize-then-check defense, is taught in *Secure code review: spot the bug in Python, Go, JS, C and Rust*; here the point is that the code is wrong even for honest input.

Clippy's `join_absolute_paths` (suspicious, warn) catches only a literal argument such as `.join("/tmp/x")`; a name from a request is invisible to it. Compare multi-part extensions on the whole file name (`name.ends_with(".tar.gz")`) instead of `extension()`.

```
// "Copy the backup; ? handles errors."
let out = Command::new("cp").args(["no-such-backup.tar", "/tmp/"]).output()?;
println!("output() returned Ok; status = {}, success = {}", out.status, out.status.success());
println!("stderr: {}", String::from_utf8_lossy(&out.stderr).trim());

match Command::new("ls -l").output() {
    Ok(_) => println!("ran"),
    Err(e) => println!("Command::new(\"ls -l\"): {e}"),
}

let child = Command::new("true").spawn()?;    // never waited on
let pid = child.id();
drop(child);
thread::sleep(Duration::from_millis(200));
// then print the output of: ps -o pid=,stat=,comm= -p <pid>

output() returned Ok; status = exit status: 1, success = false
stderr: cp: no-such-backup.tar: No such file or directory
Command::new("ls -l"): No such file or directory (os error 2)
ps after drop: 32619 Z    <defunct>
```
*macOS, rustc 1.90.0. Z in the ps output is a zombie: a finished process whose exit status nobody collected.*

The [Command docs](https://doc.rust-lang.org/std/process/struct.Command.html#method.output) are explicit: `output` "does not return an error if the child runs and then exits unsuccessfully, or is terminated by a signal. In those cases it still returns Ok". The `?` only covers failing to start the program. Check `out.status.success()` and put `stderr` in the error. `status()` behaves the same way.

`Command::new("ls -l")` "will try to search for ls -l literally": pass each argument with `arg` or `args`. And [Child](https://doc.rust-lang.org/std/process/struct.Child.html) has no destructor that waits: "There is no implementation of Drop for child processes", and the library does not wait "not even if the Child is dropped". Keep the handle and call `wait()` or `try_wait()`. Clippy's `zombie_processes` (suspicious, warn) caught `let _child = Command::new("worker").spawn().unwrap();` in our run, but not the same line written with `?`. Building a command line from user input is command injection, covered in *Injection: when data becomes code*.

```
$ ./report | head -1                 # prints 100,000 lines with println!
line 0

thread 'main' panicked at library/std/src/io/stdio.rs:1165:9:
failed printing to stdout: Broken pipe (os error 32)
$ echo ${PIPESTATUS[0]}
101

$ ./files report.txt $'caf\xe9.txt'   # collects std::env::args() into Vec<String>
thread 'main' panicked at library/std/src/env.rs:879:51:
called `Result::unwrap()` on an `Err` value: "caf\xE9.txt"
$ echo $?
101
```
*Two command-line tools run the way users run them: piped into head, and given a file name that is not valid UTF-8 (byte E9 is é in Latin-1). The backtrace hint lines are omitted.*

Both panics are documented. [println!](https://doc.rust-lang.org/std/macro.println.html): "Panics if writing to io::stdout fails." Rust programs ignore the SIGPIPE signal, so when `head` exits the next write fails with `BrokenPipe` and the tool dies with status 101, where a C tool would end quietly ([rust-lang/rust#46016](https://github.com/rust-lang/rust/issues/46016) has tracked this since 2017). A CLI should write with `writeln!(out, ..)` on a locked stdout and treat `ErrorKind::BrokenPipe` as a normal exit. [env::args](https://doc.rust-lang.org/std/env/fn.args.html) "will panic during iteration if any argument to the process is not valid Unicode"; file names are not guaranteed to be Unicode on Unix, so use `args_os` and `PathBuf`. And `print!` without a newline may sit in the buffer: call `io::stdout().flush()` after a prompt.

The last OS concept is time. A computer has two clocks, and code that mixes them up works until the wall clock is corrected.

**Animation: Wall clock versus monotonic clock during one request**
1. A request starts at real time 2 s. Both clocks are read: Instant (monotonic) and SystemTime, which reads 12:00:02.
2. At 4 s, time synchronization (NTP) or an operator steps the wall clock back 5 s. The monotonic clock is not affected.
3. The request ends at 6 s. start.elapsed() on the Instant is 4 s, the right answer.
4. The wall clock now reads 12:00:01, earlier than the start. now.duration_since(start) returns Err, and the .unwrap() on it panics.

```
// A job record written by a host whose clock runs 5 s ahead of ours.
let created_at = SystemTime::now() + Duration::from_secs(5);
println!("duration_since: {:?}", SystemTime::now().duration_since(created_at));

let d = Duration::from_millis(1999);
println!("as_secs = {}, as_millis = {}, as_secs_f64 = {}", d.as_secs(), d.as_millis(), d.as_secs_f64());

let never = Duration::MAX;                          // "no timeout"
println!("checked_add: {:?}", Instant::now().checked_add(never));
let deadline = Instant::now() + never;

duration_since: Err(SystemTimeError(5s))
as_secs = 1, as_millis = 1999, as_secs_f64 = 1.999
checked_add: None

thread 'main' panicked at library/std/src/time.rs:430:33:
overflow when adding duration to instant
```
*Debug and release printed the same (rustc 1.90.0). Clock skew between hosts has the same effect as a clock stepped back.*

[SystemTime](https://doc.rust-lang.org/std/time/struct.SystemTime.html) is the wall clock, and its docs say it "is not monotonic": a later event can have an earlier timestamp. `duration_since` then returns `Err`; the docs say `Instant` "can be used to measure elapsed time without this risk of failure". So `SystemTime::now().duration_since(t).unwrap()` is a panic that waits for the first clock correction or the first timestamp from another machine. Use `Instant` for timeouts and latencies, `SystemTime` for timestamps, and handle the `Err`.

[Instant](https://doc.rust-lang.org/std/time/struct.Instant.html) has its own trap: adding a duration "may panic if the resulting point in time cannot be represented", so `Duration::MAX` as "never" panics. Model "no deadline" as `Option<Instant>` or use `checked_add`. Finally, `as_secs` drops the fraction (1.999 s is 1), so `d.as_secs() * 1000` is not milliseconds; use `as_millis()`, which returns `u128`, or `as_secs_f64()`. Time zones and calendar math are covered in the dates lesson of *Reviewing AI-generated code: the bugs that look right*.

> **tip:** Review rule: for every `join` on outside input, `extension()`, `Command` call, `println!` in a CLI, `env::args()` and `SystemTime` subtraction, ask what the OS does in the unhappy case. A path can be absolute, a command can fail with status 1, a pipe can close, a file name can be invalid UTF-8, and the wall clock can go backwards.

**Quiz:** What does `Path::new("/srv/uploads").join("/etc/cron.d/job")` return on Linux?
A. `/srv/uploads/etc/cron.d/job`
B. `/etc/cron.d/job`
C. An Err, because joining an absolute path is invalid
D. `/srv/uploads//etc/cron.d/job`

*Answer:* B. `/etc/cron.d/job`. Path::join documents that an absolute argument replaces the current path. The upload directory is gone and nothing reports it. Reject absolute paths and parent-directory components before joining.

**Quiz:** `Command::new("git").args(["push", "origin", "main"]).output()?` returned `Ok(out)`. What do you know?
A. The push succeeded, because a failed git command makes output() return Err
B. The push succeeded unless out.stderr is non-empty
C. Only that git started and exited; out.status.success() says whether the push worked
D. Nothing: output() returns Ok before the child exits

*Answer:* C. Only that git started and exited; out.status.success() says whether the push worked. output() returns Err only when the child cannot be started or waited on. A git that exits with status 1 still gives Ok. Many tools print warnings to stderr on success, so stderr is not the signal either. output() waits for the child to exit before returning.

**Quiz:** A handler logs how long each request took. Which code is correct even if the server's clock is adjusted during the request?
A. `let t = Instant::now(); ..; log(t.elapsed())`
B. `let t = SystemTime::now(); ..; log(t.elapsed().unwrap())`
C. `let t = SystemTime::now(); ..; log(SystemTime::now().duration_since(t).unwrap())`
D. `let t = SystemTime::now(); ..; log(SystemTime::now().duration_since(t).unwrap_or(Duration::MAX))`

*Answer:* A. `let t = Instant::now(); ..; log(t.elapsed())`. Instant is monotonic, so elapsed() measures real elapsed time. The SystemTime versions read the wall clock, which can step backwards: two of them panic on the Err, and the last one logs a nonsense duration.

## Lesson 14: Lazy iterators, eager arguments and silent truncation

Rust iterators are **lazy**: `map`, `filter` and friends build a description of work, and nothing runs until a consumer such as `for`, `collect`, `sum` or `for_each` pulls items through. Arguments to ordinary methods are the opposite, **eager**: `opt.unwrap_or(f())` calls `f()` before `unwrap_or` even looks at `opt`. Mixing up the two produces code that does too little or too much.

```
let ids = vec![1, 2, 3];
// 1. adapters are lazy: nothing runs without a consumer
ids.iter().map(|id| println!("notify {id}"));

// 2. zip stops at the shorter input, silently
let names = ["ana", "bo"];
let pairs: Vec<_> = ids.iter().zip(names.iter()).collect();
println!("zip: {pairs:?}");

// 3. take_while consumes the first element that fails the test
let mut it = [1, 2, 10, 3, 4].into_iter();
let small: Vec<_> = it.by_ref().take_while(|&x| x < 5).collect();
let rest: Vec<_> = it.collect();
println!("take_while: {small:?}, rest: {rest:?}");

// 4. unwrap_or evaluates its argument even when not needed
let user = Some("ana".to_string());
println!("unwrap_or:      {}", user.clone().unwrap_or(expensive_default()));
println!("unwrap_or_else: {}", user.unwrap_or_else(expensive_default));
```
*expensive_default() prints "(expensive_default ran)" and returns "guest".*

**Predict:** How many "notify" lines print? What are `pairs`, `small` and `rest`? How many times does "(expensive_default ran)" appear?

*Answer:* ```
zip: [(1, "ana"), (2, "bo")]
take_while: [1, 2], rest: [3, 4]
  (expensive_default ran)
unwrap_or:      ana
unwrap_or_else: ana
```

Zero notify lines: the `map` was never consumed (rustc warned twice: `unused Map that must be used` with the note *iterators are lazy and do nothing unless consumed*, and `map_unit_fn` suggesting `for_each`). zip dropped id 3 without complaint. The 10 is in neither list. And `expensive_default` ran once, for `unwrap_or`, even though `user` was `Some`.

**Animation: take_while has to look at the element that stops it**
1. take_while pulls 1 from the source and tests it: 1 < 5, so it yields 1.
2. 2 < 5, yielded.
3. To know it should stop, take_while must call next() and get 10. The test fails, so 10 is not yielded, but it has already been taken out of the source. It is gone.
4. The rest of the source starts at 3. Code that splits a stream into "header lines" and "body" this way silently loses the first body line.

Each of these is documented. [Iterator::zip](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.zip): "If either iterator returns None, next from the zipped iterator will return None", so unequal lengths are truncated, not reported. [take_while](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.take_while): after the predicate returns false "the rest of the elements are ignored", and the docs show the consumed element in their "stopping after an initial false" example. When you need the element back, use `Peekable::next_if` or split a slice with `position`.

Two collection methods have the same "almost what the name says" quality:

- [Vec::dedup](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.dedup) removes **consecutive** repeated elements. On `["rust", "go", "rust", "c", "go"]` our run removed nothing; only after `sort()` did it give `["c", "go", "rust"]`.
- Collecting pairs into a `HashMap` keeps the **last** value for a duplicate key: `[("ana", 10), ("bo", 20), ("ana", 30)]` became 2 entries with `ana = 30`, and the 10 vanished.

```
let lines = ["id,name", "", "1,ana", "2,bo"];
lines.iter().filter(|l| !l.is_empty()).enumerate()   // numbers 0, 1, 2
lines.iter().enumerate().filter(|(_, l)| !l.is_empty()) // numbers 0, 2, 3

[1u8, 2, 3, 4, 5, 6, 7].chunks_exact(3)   // sums [6, 15], remainder() = [7]
```
*Output from rustc 1.90.0. An error message that says "line 2" for the row "2,bo" points at the wrong line of the file.*

Adapter **order** changes meaning. `filter(..).enumerate()` numbers the items that survived the filter, so after skipping a blank line every reported line number is off by one; `enumerate()` before `filter` keeps the original positions. [chunks_exact](https://doc.rust-lang.org/std/primitive.slice.html#method.chunks_exact) yields only full chunks: the last up to `chunk_size - 1` elements "will be omitted and can be retrieved from the remainder function", so a checksum over 3-byte groups silently ignored the final byte. Check `remainder().is_empty()`, or use `chunks`, which yields the short last chunk.

> **tip:** Review rule: a `map` whose closure has side effects and whose result is unused is dead code; use `for` or `for_each`. A `zip` over inputs that should have equal lengths needs a length check first. `unwrap_or`, `ok_or` and `map_or` arguments always run; use the `_else` forms when the default is costly or has side effects (Clippy's `or_fun_call` lint, in the nursery group and off by default, points these out).

**Quiz:** A function zips `prices` and `quantities` (both read from a CSV) and sums `p * q`. The CSV has one row with a missing quantity, so `quantities` is one shorter. What happens?
A. The total silently omits the last price
B. zip panics because the lengths differ
C. The missing quantity is treated as 0 but the price is still counted
D. The compiler rejects zip on iterators of unknown length

*Answer:* A. The total silently omits the last price. zip stops as soon as either side ends, so the last price has no partner and is dropped from the sum. Worse, if the missing value was in the middle, every later quantity is paired with the wrong price. Check `prices.len() == quantities.len()` first.

**Quiz:** Which call does NOT run `load_default()` when `cfg` is `Some`?
A. `cfg.unwrap_or(load_default())`
B. `cfg.ok_or(load_default())`
C. `cfg.unwrap_or_else(load_default)`
D. `cfg.map_or(load_default(), |c| c)`

*Answer:* C. `cfg.unwrap_or_else(load_default)`. Only unwrap_or_else takes a function and calls it when needed. In the other three, load_default() is an ordinary argument, evaluated before the method is called, whatever cfg holds.

## Lesson 15: Floats, NaN and sort comparators that break the rules

`f64` follows IEEE 754, the floating-point standard, which includes a special value **NaN** (not a number) for results like 0.0 / 0.0. Every ordered comparison and `==` with NaN is false, even against itself (`!=` is true). That is why `f64` implements `PartialOrd` (comparison may have no answer) but not `Ord` (comparison always has an answer), and why `v.sort()` does not compile on a `Vec<f64>`.

The usual workaround, `v.sort_by(|a, b| a.partial_cmp(b).unwrap())`, appears in a huge amount of generated code. `partial_cmp` returns `None` when either side is NaN.

```
let scores = vec![0.7, f64::NAN, 0.2, 0.9];

a.sort_by(|x, y| x.partial_cmp(y).unwrap());
// panic: called `Option::unwrap()` on a `None` value

b.sort_by(|x, y| x.partial_cmp(y).unwrap_or(Ordering::Equal));
// unwrap_or(Equal):       [0.7, NaN, 0.2, 0.9]

c.sort_by(f64::total_cmp);
// total_cmp:              [0.2, 0.7, 0.9, NaN]
```
*a, b and c are clones of scores. Output from rustc 1.90.0.*

**Predict:** Why did the `unwrap_or(Ordering::Equal)` version leave the four values completely unsorted, without panicking?

*Answer:* Treating NaN as equal to everything breaks **transitivity**: 0.7 "equals" NaN and NaN "equals" 0.2, yet 0.7 > 0.2. In the rustc 1.90 standard library source, a stable sort of 20 or fewer elements is a plain insertion sort, which only moves an element left past neighbours that compare as greater. Every neighbour pair here involves the NaN or is already in order relative to it, so nothing moves.

A comparator is required to be a **total order**: for any a, b, c, exactly one of less, equal, greater holds, and the relation is transitive. NaN with "equal" violates that, and the result is unspecified.

**Animation: Insertion sort with a comparator that calls NaN equal**
1. Insertion sort takes each element in turn and moves it left while it is less than its left neighbour.
2. NaN vs 0.7: partial_cmp is None, mapped to Equal. Not less, so NaN stays at index 1.
3. 0.2 vs NaN: Equal again. 0.2 stops here and never meets 0.7, although 0.2 < 0.7.
4. 0.9 vs 0.2: greater, so it stays. The sort finished and returned the input unchanged. One NaN walled off the values on each side of it.
5. With f64::total_cmp every pair has an answer, NaN sorts after positive infinity, and the result is [0.2, 0.7, 0.9, NaN].

Since **Rust 1.81**, both standard sort algorithms were replaced, and the [1.81 release announcement](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/) says they "try to detect incorrect implementations of Ord" and "will now panic on such cases rather than returning effectively randomly arranged data". The [sort_by docs](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_by) now say that a comparator that is not a total order may panic, and that even if the function exits normally the order is unspecified.

We measured how often this happens: 10,000 sorts of 64 random values with about one in eight replaced by NaN, using the `unwrap_or(Equal)` comparator, release build.

**Animation: 10,000 sorts with a NaN-as-Equal comparator (rustc 1.90.0)**
1. The 4-element example returned without panicking. At 64 elements, 9,975 of 10,000 sorts panicked with: user-provided comparison function does not correctly implement a total order.

So code that "worked" with occasional garbage before 1.81 now crashes in production after a toolchain upgrade, which is arguably better, but surprising. The fix is [f64::total_cmp](https://doc.rust-lang.org/std/primitive.f64.html#method.total_cmp), stable since 1.62, which implements IEEE 754's totalOrder predicate: negative NaN, negative infinity, negative numbers, -0.0, +0.0, positive numbers, positive infinity, positive NaN. Or filter NaN out first and decide what a NaN score means. The [release notes](https://doc.rust-lang.org/stable/releases.html) for Rust 1.96 add that an optimized `BTreeMap::append` may now also panic for types with incorrect `Ord` implementations.

Other float and ordering traps from the same run:

- `f64::NAN.max(1.0)` and `1.0.max(f64::NAN)` are both **1**: `max` ignores NaN, so a NaN in a "maximum latency" fold disappears.
- `-0.0 == 0.0` is true, but `total_cmp` says -0.0 is `Less`.
- [binary_search](https://doc.rust-lang.org/std/primitive.slice.html#method.binary_search) on unsorted `[10, 30, 20, 40]` for 30 returned `Err(3)`, "not found", although 30 is at index 1. Its docs: on an unsorted slice "the returned result is unspecified and meaningless".
- [max_by_key](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.max_by_key) returns the **last** of several equal maxima, `min_by_key` the first: on `["bb", "aa", "cc"]` by length they gave "cc" and "bb".

```
x == f64::NAN (x is NaN)                = false   (x.is_nan() = true)
(1.0 - 5.0) < f64::EPSILON              = true
|(1e9 + 0.1) - (1e9 + 0.2)| < EPSILON   = false   (difference 1.0000002384185791e-1)
format!("{:.1} {:.1}", 0.25, 0.35)      = 0.2 0.3
format!("{:.0} {:.0} {:.0}", 0.5, 1.5, 2.5) = 0 2 2
2.5.round(), 2.5.round_ties_even()      = 3, 2
```
*rustc 1.90.0. The NaN comparison needed #[allow(invalid_nan_comparisons)] to compile without a warning.*

Four more float checks. `x == f64::NAN` is always false; rustc's `invalid_nan_comparisons` lint warns about it (it was moved into rustc from Clippy's `cmp_nan` in 1.72, per the [release notes](https://doc.rust-lang.org/stable/releases.html)); use `is_nan()`. An epsilon test without `abs()` passes for any `a` much smaller than `b` (Clippy `float_equality_without_abs`, warn), and `f64::EPSILON` is the gap between 1.0 and the next float, far too small an absolute tolerance once values are large: use a tolerance relative to the magnitudes.

Formatting rounds the exact binary value, and exact ties go to even: since 1.67 "0.5 now rounds to 0 when formatted to 0 decimal places". 0.25 is exact, so `{:.1}` gives 0.2, while 0.35 is stored slightly below 0.35. `round()` instead goes "away from 0.0" on ties; `round_ties_even` exists for banker's rounding. Money belongs in integers anyway, as the overview course explains.

> **tip:** Review rule: `partial_cmp(..).unwrap()` and `unwrap_or(Ordering::Equal)` in a sort or max are bugs waiting for a NaN. Use `total_cmp`, or validate that values are finite. Any hand-written `Ord` or comparator must be a total order; since 1.81 a broken one can panic.

**Quiz:** A leaderboard sorts `Vec<(String, f64)>` with `sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap())`. One player's score is computed as 0.0 / 0.0. What happens?
A. The NaN score is placed last and everything else is sorted
B. The compiler rejects partial_cmp on f64
C. NaN is converted to 0.0 before comparing
D. The sort panics on unwrap when it compares the NaN score

*Answer:* D. The sort panics on unwrap when it compares the NaN score. partial_cmp returns None as soon as one side is NaN, and unwrap panics. Use `b.1.total_cmp(&a.1)`, which puts NaN at one end instead of panicking, or reject NaN scores when they are computed.

**Quiz:** Which comparator is a valid total order on `f64` values that may include NaN?
A. `|a, b| a.partial_cmp(b).unwrap_or(Ordering::Equal)`
B. `|a, b| a.partial_cmp(b).unwrap_or(Ordering::Less)`
C. `|a, b| a.total_cmp(b)`
D. `|a, b| if a < b { Ordering::Less } else { Ordering::Greater }`

*Answer:* C. `|a, b| a.total_cmp(b)`. total_cmp is defined for every pair, including NaN, and is transitive. Mapping None to Equal or Less breaks transitivity or antisymmetry (NaN would be less than everything and everything less than NaN), and the last one never returns Equal, so a value is "greater" than itself.

## Lesson 16: Hash, Eq and Ord contracts: wrong answers without undefined behavior

A `HashMap` finds a key in two steps: hash the key to pick a slot, then compare with `==` to confirm. That only works if equal keys always produce equal hashes. The [Hash trait docs](https://doc.rust-lang.org/std/hash/trait.Hash.html#hash-and-eq) state the rule as k1 == k2 implies hash(k1) == hash(k2), and call violating it a **logic error**. Deriving all three of `PartialEq`, `Eq` and `Hash` keeps them consistent automatically. Writing one by hand and deriving the other does not.

```
/// Usernames compare case-insensitively.
#[derive(Debug, Eq, Hash)]
struct Username(String);

impl PartialEq for Username {
    fn eq(&self, other: &Self) -> bool {
        self.0.eq_ignore_ascii_case(&other.0)
    }
}

let mut users = HashSet::new();
users.insert(Username("Ana".into()));
users.insert(Username("ana".into()));
println!("Ana == ana: {}", Username("Ana".into()) == Username("ana".into()));
println!("set size: {}, contains ANA: {}", users.len(),
         users.contains(&Username("ANA".into())));
```
*A reasonable request ("usernames are case-insensitive") and a reasonable-looking implementation.*

**Predict:** Ana == ana is true. How many entries does the set hold after both inserts, and does it contain "ANA"?

*Answer:* On five runs we got the same answer:

```
Ana == ana: true
set size: 2, contains ANA: false
```

The derived `Hash` hashes the exact bytes, so "Ana", "ana" and "ANA" hash differently and land in different slots; `==` is never even asked. The [HashMap docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html) say the behavior after such a logic error "is not specified, but will be encapsulated to the HashMap that observed the logic error and not result in undefined behavior", and list panics, incorrect results, aborts, memory leaks and non-termination as possibilities. Because the default hasher is randomly seeded, the exact outcome can even change between runs.

**Animation: Which slot each spelling hashes to (16 slots)**
1. Derived Hash: "Ana" hashes to slot 2. Simplified model: SipHash (the algorithm behind Rust's default hasher) with fixed zero keys (DefaultHasher::new), hash mod 16; a real HashMap uses a random seed and its own slot layout.
2. "ana" hashes to slot 10. The set never compares it with "Ana", so it is inserted as a second, "different" user.
3. contains("ANA") looks in slot 3, finds nothing, and answers false, although ANA == Ana.
4. Fixed Hash, hashing the lowercased bytes: all three spellings now feed the hasher the same bytes and land in one slot (14 in this model), == confirms the match, and the set holds one user.

```
impl Hash for Username {
    // hash exactly what eq compares: the ASCII-lowercased bytes
    fn hash<H: Hasher>(&self, state: &mut H) {
        for b in self.0.bytes() { b.to_ascii_lowercase().hash(state); }
    }
}
// set size: 1, contains ANA: true

$ cargo clippy        # on the original version
error: you are deriving `Hash` but have implemented `PartialEq` explicitly
 --> src/main.rs:4:21
  = note: `#[deny(clippy::derived_hash_with_manual_eq)]` on by default
```
*Clippy catches this one by default (correctness group, deny level), but only if the project runs Clippy. cargo build accepted the original.*

The same "logic error, not UB" rule covers a key that changes while it is in the map, which the HashMap docs say is normally only possible through `Cell`, `RefCell`, global state, I/O or unsafe code. Clippy's default `mutable_key_type` lint warns about key types with interior mutability.

Ordering has its own derive trap. The [PartialOrd docs](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html#derivable) say a derived ordering on a struct is lexicographic in the **top-to-bottom declaration order** of the fields, and enum variants are ordered by their discriminants, top to bottom. An assistant that declares `struct Version { patch: u32, minor: u32, major: u32 }` and derives `Ord` gets a type where our run printed `1.9.5 > 2.0.1 ? true`, because patch is compared first. With derived `Ord`, reordering fields changes behavior.

Finally, `HashMap` iteration order is not stable: our five runs printed the same four keys in four different orders. Code that iterates a map to build output, a hash, a signature or a test expectation needs a `BTreeMap` or an explicit sort.

```
// Deadlines in seconds; None = this job has no deadline.
let deadlines = [Some(30), None, Some(10)];
deadlines.iter().min()             // Some(None)
deadlines.iter().max()             // Some(Some(30))
deadlines.iter().flatten().min()   // Some(10)

impl fmt::Display for UserId {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "user-{}", self.to_string())   // meant self.0
    }
}
println!("{}", UserId(7));
// thread 'main' has overflowed its stack
// fatal runtime error: stack overflow, aborting   (exit status 134)
```
*rustc 1.90.0. Clippy rejected the Display impl by default: recursive_format_impl (correctness, deny).*

Derived orderings on standard types follow rules too. The [Option docs](https://doc.rust-lang.org/std/option/index.html#comparison-operators) say "None compares as less than any Some", so the earliest deadline among jobs where `None` means "no deadline" is `None`. Decide what `None` means and use `flatten()` or `min_by_key`. The `Display` impl calls `to_string()`, which calls `Display`: infinite recursion, and a stack overflow aborts the process.

Contracts extend to [Borrow](https://doc.rust-lang.org/std/borrow/trait.Borrow.html): "Eq, Ord and Hash must be equivalent for borrowed and owned values", because `HashMap::get(&str)` hashes the `str`. The docs' own case-insensitive string "must not, in fact, implement Borrow<str>". A hand-written `PartialOrd` next to `Ord` must agree with it (Clippy `non_canonical_partial_ord_impl`, warn). The release notes show why: Rust 1.98 added a fast path for derived `PartialOrd` that "can break crates in practice where a type's PartialOrd and Ord impls were inconsistent", the same upgrade-exposes-the-bug story as the 1.81 sorts.

> **key:** Hash must agree with Eq, Ord must agree with Eq and be a total order, and keys must not change while stored. Rust will not stop you breaking these contracts in safe code; the containers then return wrong answers. Derive all of them together, or write all of them by hand from the same normalized value.

**Quiz:** A `Point { x: f64, y: f64 }` type needs to be a HashMap key. An assistant writes a manual `impl Hash` that hashes `x.to_bits()` and `y.to_bits()`, and `PartialEq` with `==` on the fields. Which input breaks the Hash/Eq contract?
A. Two points with x = 1.0 and x = 1.0
B. Points with x = 0.0 and x = -0.0
C. A point with very large coordinates
D. A point with x = y

*Answer:* B. Points with x = 0.0 and x = -0.0. 0.0 == -0.0 is true, so the points are equal, but their bit patterns differ, so their hashes differ: equal keys with unequal hashes. (NaN breaks it the other way: equal bits but NaN != NaN, so it can never be found.) Normalize -0.0 and reject NaN, or use an integer representation.

**Quiz:** Why does `#[derive(PartialOrd, Ord)]` on `struct Version { patch: u32, minor: u32, major: u32 }` sort versions wrongly?
A. Derived Ord compares fields in alphabetical order of their names
B. Derived Ord only compares the first field
C. Derived Ord compares fields in declaration order, so patch is compared first
D. Derived Ord is undefined for structs with more than two fields

*Answer:* C. Derived Ord compares fields in declaration order, so patch is compared first. The PartialOrd docs define the derived order as lexicographic in top-to-bottom declaration order. Declare major, minor, patch in that order, or implement Ord by hand.

## Lesson 17: Interior mutability: RefCell re-entrancy and clones that share

Recall from the ownership course: `RefCell<T>` moves the "one writer or many readers" rule from compile time to run time. `borrow()` and `borrow_mut()` update a counter inside the cell, and the [borrow_mut docs](https://doc.rust-lang.org/std/cell/struct.RefCell.html#method.borrow_mut) say it "Panics if the value is currently borrowed".

The single-function example from that course is easy to spot. The real-world version is **re-entrancy**: a borrow is held in one function while it calls code that, several calls later, borrows the same cell again. Event buses, observers, GUI callbacks and caches with load hooks are the usual places.

```
type Handler = Rc<dyn Fn(&Bus, &str)>;

#[derive(Default)]
struct Bus { handlers: RefCell<Vec<Handler>> }

impl Bus {
    fn subscribe(&self, h: impl Fn(&Bus, &str) + 'static) {
        self.handlers.borrow_mut().push(Rc::new(h));
    }
    fn emit(&self, event: &str) {
        for h in self.handlers.borrow().iter() {   // shared borrow lives for the loop
            h(self, event);
        }
    }
}

fn main() {
    let bus = Bus::default();
    bus.subscribe(|bus, ev| {
        println!("got {ev}");
        if ev == "login" {
            bus.subscribe(|_, ev| println!("audit {ev}")); // subscribe from a handler
        }
    });
    bus.emit("login");
}
```
*A handler that subscribes another handler: perfectly reasonable in an event system. Imports omitted.*

**Predict:** What does `bus.emit("login")` do?

*Answer:* ```
got login

thread 'main' panicked at l17_bus.rs:11:23:
RefCell already borrowed
```

`emit` holds a shared borrow of `handlers` for the whole `for` loop (the iterator borrows from the `Ref` guard). The handler calls `subscribe`, which asks for `borrow_mut()` on the same cell: one reader is active, so the writer is refused with a panic. Nothing in either function looks wrong on its own.

**Animation: The RefCell borrow counter during emit("login")**
1. Before emit: no borrows. RefCell tracks one signed count: 0 means free, a positive number counts readers, and a negative number marks a writer.
2. borrow() succeeds and returns a Ref guard. The loop iterates through it, so the guard lives until the loop ends.
3. Handler 1 runs and prints. It is still inside the loop, so the reader is still active.
4. The handler calls subscribe, which calls borrow_mut(). A writer cannot coexist with a reader, so RefCell panics.

```
fn emit_fixed(&self, event: &str) {
    let snapshot: Vec<Handler> = self.handlers.borrow().clone(); // borrow ends here
    for h in snapshot {
        h(self, event);
    }
}
// emit_fixed("login"); emit_fixed("logout");
got login
got logout
audit logout
```
*Clone the list of Rc handlers (cheap: only reference counts change), drop the borrow, then call out. A handler added during an event sees the next event, which is also the behavior most event systems document.*

The general rule: never call unknown code (a callback, a trait object, a closure passed in) while holding a `RefCell` borrow, a `Mutex` guard or any other guard. Copy what you need out first. `try_borrow_mut` returns a `Result` instead of panicking, which helps for diagnostics but does not make the design correct.

A second sharing surprise has nothing to do with borrows. `vec![x; n]` builds a vector by **cloning** `x`, and cloning an `Rc` or `Arc` copies the pointer, not the value. Likewise, `#[derive(Clone)]` on a struct that contains an `Arc<Mutex<..>>` produces copies that share that mutex. Python programmers know this bug as `[[]] * 3`.

**Animation: vec![Rc::new(RefCell::new(vec![])); 3]**
1. vec![x; 3] creates x once and clones it twice. Rc::clone only increments a count, so all three slots point at one RefCell.
2. rows[0].borrow_mut().push(1) changes the shared vector. Our run printed rows: [[1], [1], [1]].
3. Building each element separately, (0..3).map(|_| Rc::new(RefCell::new(vec![]))).collect(), gives three cells: fixed rows: [[1], [], []].

> **warn:** With derived Clone, `let mut test = base.clone(); *test.retries.lock().unwrap() = 0;` also changed `base`: our run printed `base: base retries = 0`, because the `Arc<Mutex<u32>>` field was shared, while the `String` field was copied. When a struct mixes owned fields and Arc fields, "clone" means partly copy, partly share. Say which one in the type's docs.

**Quiz:** Which change makes `emit` safe when handlers subscribe or unsubscribe during an event?
A. Clone the Vec of Rc handlers inside a short borrow, then iterate the clone
B. Replace `borrow()` with `try_borrow()` in emit
C. Wrap the whole Bus in another RefCell
D. Mark the handler closures as `move`

*Answer:* A. Clone the Vec of Rc handlers inside a short borrow, then iterate the clone. Cloning a Vec<Rc<..>> only bumps reference counts, and the borrow ends at the end of that statement, so handlers can freely borrow_mut later. try_borrow in emit does not help (the conflicting borrow_mut is in subscribe). An extra RefCell layer has the same re-entrancy problem.

## Lesson 18: Copies that swallow updates: clones, Copy captures and ..Default

The previous lesson ended with clones that share too much: `vec![Rc::new(..); n]` and a derived `Clone` that copies a pointer to the same data. This lesson is the opposite failure: a copy that shares **nothing**, so writes to it are lost when it is dropped.

Generated code makes this mistake for a specific reason. When the borrow checker rejects a mutation (`cannot assign to t.done, which is behind a & reference`), adding `.clone()` makes the error go away. The code compiles, and the mutation now goes to a temporary copy.

```
#[derive(Debug, Clone)]
struct Task { name: String, done: bool }

struct Board { tasks: Vec<Task> }

impl Board {
    fn mark_all_done(&self) {
        // `for t in &self.tasks { t.done = true }` did not compile,
        // so the loop iterates over a clone instead.
        for mut t in self.tasks.clone() {
            t.done = true;
        }
    }
}

fn main() {
    let board = Board { tasks: vec![Task { name: "build".into(), done: false }] };
    board.mark_all_done();
    println!("{:?}", board.tasks);
}
```
*The method takes &self, so it cannot change the board. The clone made the compiler stop saying so.*

**Predict:** What does `main` print? Which warnings do rustc and Clippy give for `mark_all_done`?

*Answer:* ```
[Task { name: "build", done: false }]
```

Nothing was marked done. rustc's only warning was `dead_code` for the `name` field, which this small `main` never reads. About `mark_all_done` itself there was **nothing**: not from rustc, not from Clippy's default groups, and not with `-W clippy::pedantic -W clippy::nursery`. Every line is valid Rust. The loop builds a new `Vec<Task>`, sets `done` on each element of that copy, and drops the copy at the end of the loop.

**Animation: Where the writes go when the loop iterates over a clone**
1. The board owns the original Vec. mark_all_done only has &self, a shared borrow, so it may not change it.
2. self.tasks.clone() allocates a second, independent Vec with copies of every Task.
3. Every t.done = true lands on an element of the clone. The original is never touched.
4. At the end of the loop the clone is dropped, and the writes go with it. The caller sees done = false.
5. The fix changes the signature: &mut self and iter_mut() give the loop mutable references into the original.

`Clone` produces an independent value; that is its job. The bug is not the clone but the mutation of something that is about to be dropped. The fix is to say what the method really does: `fn mark_all_done(&mut self)` with `for t in self.tasks.iter_mut() { t.done = true; }`. If the caller only has a shared reference, that is a design question, not something a clone can answer.

No lint flags the lost write, so this is a reading check: a `.clone()`, `.cloned()`, `.to_owned()` or `.to_vec()` followed by mutation of the copy in the same scope, with the copy then dropped or never returned.

The same shape appears with values that are copied implicitly. Types that implement `Copy` (integers, `bool`, `char`, `Option<u32>` and other small plain values) are duplicated on every move, without a visible `.clone()`.

```
let mut count = 0u32;
let mut on_event = move || { count += 1; println!("handler saw {count}"); };
on_event();
on_event();
println!("count = {count}");

struct Stats { hits: Option<u32> }
let mut s = Stats { hits: Some(1) };
if let Some(mut h) = s.hits { h += 1; println!("h = {h}"); }
println!("hits = {:?}", s.hits);
if let Some(h) = s.hits.as_mut() { *h += 1; }
println!("hits with as_mut = {:?}", s.hits);

handler saw 1
handler saw 2
count = 0
h = 2
hits = Some(1)
hits with as_mut = Some(2)
```
*rustc 1.90.0 printed no warning for either lost update, because each copy is read (by the println!) after it is changed.*

The [Reference on closure capture](https://doc.rust-lang.org/reference/types/closure.html) explains the first case: with `move`, "all captures are by move or, for Copy types, by copy". The closure owns its own `count`, which reaches 2, while the outer `count` stays 0. `move` is often added to satisfy a `'static` bound for a thread or a task, and then a counter or a flag that is meant to be shared silently stops being shared. Share it explicitly with an `Arc<AtomicU32>` (or an `Rc<Cell<u32>>` on one thread) cloned into the closure, or return the new value.

In `if let Some(mut h) = s.hits`, the identifier pattern `mut h` binds **by value**, so it copies the `u32` out of the `Option`. Increment `*h` through `s.hits.as_mut()` or `if let Some(h) = &mut s.hits` instead.

rustc does warn when the copy is never read again (`unused_assignments`, "value assigned to h is never read"). The moment the code logs the value, as generated code often does, the warning disappears.

```
#[derive(Debug, Default)]
struct ClientConfig {
    retries: u32,
    timeout_ms: u64,
    verify_tls: bool,   // added in a later commit
}

fn production() -> ClientConfig {
    ClientConfig { retries: 3, ..Default::default() } // written before verify_tls existed
}

ClientConfig { retries: 3, timeout_ms: 0, verify_tls: false }

// The same constructor without ..Default::default():
error[E0063]: missing field `verify_tls` in initializer of `ClientConfig`
```
*main prints production(). The only warning was dead_code, because main never reads the fields.*

The last copy is the quietest. In a struct expression, `..base` is **functional update syntax**: the [Reference](https://doc.rust-lang.org/reference/expressions/struct-expr.html#functional-update-syntax) says it "moves or copies the remaining fields from the base expression". With `..Default::default()`, every field not named takes the type's default, now and for every field added in the future. A derived `Default` uses each field type's default: 0 for numbers, `false`, and the empty string. Here that means a timeout of 0 (which some clients treat as "no timeout") and TLS verification switched off, without anyone deciding either.

Without the `..`, adding the field breaks every constructor with E0063, which is exactly the review prompt you want. For configuration and security-relevant types, list every field, or do not derive `Default` at all and use a constructor or builder that requires the important ones. serde's `#[serde(default)]` attribute is the same pattern for deserialized data (lesson 21).

> **warn:** A wildcard match arm (lesson 8), `..Default::default()`, and a `.clone()` added to silence the borrow checker have the same effect: they turn a decision the compiler would have forced on you into one that happens silently. When a diff adds one, ask what decision it skipped.

**Quiz:** `tasks: Vec<Task>` is owned by the function. Which loop actually leaves every task in `tasks` marked done?
A. `for mut t in tasks.clone() { t.done = true; }`
B. `for mut t in tasks.iter().cloned() { t.done = true; }`
C. `for t in tasks.iter_mut() { t.done = true; }`
D. `for mut t in tasks.clone().into_iter() { t.done = true; }`

*Answer:* C. `for t in tasks.iter_mut() { t.done = true; }`. iter_mut yields `&mut Task` pointing into the original vector. The other three iterate over copies: a cloned Vec, cloned elements, or a cloned Vec consumed by into_iter. Each copy is changed and then dropped.

**Quiz:** A struct with `#[derive(Default)]`, built everywhere with `Cfg { retries: 3, ..Default::default() }`, gets a new field `max_body_bytes: usize`. What does the compiler report at those call sites?
A. E0063, missing field max_body_bytes
B. A warning that the new field is never initialized
C. Nothing: the new field silently becomes 0
D. An error, because Default cannot be derived for usize

*Answer:* C. Nothing: the new field silently becomes 0. Functional update syntax fills every unnamed field from the base expression, so the new field takes Default::default(), which is 0 for usize. Only constructors that name every field get E0063 and force a decision.

## Lesson 19: Concurrency bugs safe Rust allows: check-then-act and lock order

Safe Rust has no **data races**: two threads can never access the same memory at the same time with at least one write and no synchronization. But a program free of data races can still have **race conditions**: results that depend on the timing of threads. The difference is the size of the unit that must be atomic. A data race is about one memory access; a race condition is about a sequence of operations that must happen together.

The most common form in generated code is **check-then-act** with the lock taken twice.

```
fn reserve(stock: &Mutex<u32>) -> bool {
    if *stock.lock().unwrap() > 0 {                // lock taken and released here
        thread::sleep(Duration::from_millis(1));   // any delay: logging, a DB call
        *stock.lock().unwrap() -= 1;               // lock taken again
        true
    } else {
        false
    }
}

fn reserve_fixed(stock: &Mutex<u32>) -> bool {
    let mut s = stock.lock().unwrap();             // one guard for check and act
    if *s > 0 { *s -= 1; true } else { false }
}

// main: stock = 5, 8 threads each call reserve() once,
// count successes, then read the stock.
```
*The guard in the if condition is dropped when the condition ends: the Reference lists the condition of an if as its own temporary scope.*

**Predict:** Stock is 5 and 8 buyers try at once. What does a release build report? What changes in a debug build?

*Answer:* Release, three runs, all identical:

```
stock 5, 8 buyers: sold 8, stock left 4294967293, threads panicked 0
```

All 8 saw stock > 0 before anyone decremented. 5 - 8 wrapped to 4,294,967,293. **Debug** printed `sold 5, stock left 0, threads panicked 3`: the sixth decrement panicked with `attempt to subtract with overflow`, which poisoned the mutex, and the next two panicked on `PoisonError`. Debug looks almost correct; release oversells silently. `reserve_fixed` printed `sold 5, stock left 0, threads panicked 0`.

**Animation: Check-then-act with stock = 1**
1. A locks, reads 1, and the guard is dropped at the end of the if condition. Simplified to one item and two buyers.
2. Before A comes back, B does the same check and also reads 1. Each step was properly locked; there is no data race.
3. A locks again and decrements to 0. Correct so far.
4. B decrements a stock it checked when it was 1. Release: 0 - 1 wraps to 4,294,967,295. Debug: overflow panic. In release, both buyers were told they got the item.
5. Fix: one guard for the check and the act, so no other thread can run between them.

Atomics have the same trap. An atomic type such as `AtomicU32` is an integer whose individual operations (`load`, `store`, `fetch_add`, `compare_exchange`) each happen indivisibly, without a lock. `if count.load(Relaxed) < MAX { count.fetch_add(1, Relaxed); }` is two atomic operations with a gap between them, so many threads can pass the check. A single read-modify-write fixes it: `compare_exchange` in a loop, or `fetch_update`. Choosing memory orderings (`Relaxed` versus `Acquire`/`Release`) is a separate question, taught in *Memory ordering (acquire/release, seq_cst) and the C++/Rust model*; the bug here exists even with `SeqCst`.

The second classic is **lock-order deadlock**: thread 1 locks A then B, thread 2 locks B then A. We ran 100,000 transfers in each direction between two accounts with `from` locked first: three runs out of three hung until `timeout 5` killed them. Locking the account with the lower id first, whichever way the money moves, finished with both balances at 100.

**Animation: Lock-order deadlock: a cycle in the wait-for graph**
1. Thread 1 locks x (its from account). At the same moment thread 2 locks y (its from account).
2. Each now asks for the other lock. Thread 1 waits for y, held by thread 2, which waits for x, held by thread 1: a cycle, so neither ever proceeds.
3. Global order (lower id first): both threads ask for x first. Whoever gets it also gets y, finishes, and releases both. A cycle cannot form.

```
let (lock, cvar) = &*state;
let mut q = lock.lock().unwrap();
// Buggy shape: if q.is_empty() { q = cvar.wait(q).unwrap(); }  then q.remove(0)
q = cvar.wait_while(q, |q| q.is_empty()).unwrap();   // re-checks after every wakeup
let job = q.remove(0);

consumer got 42
```
*A consumer thread waiting for a producer. The fixed version ran as shown; spurious wakeups cannot be forced, so the buggy shape is described, not demonstrated.*

Waiting has its own check-then-act rule. [Condvar::wait](https://doc.rust-lang.org/std/sync/struct.Condvar.html#method.wait) "is susceptible to spurious wakeups", returning when nobody notified, so "the predicate must always be checked each time this function returns". An `if` around `wait` lets the consumer run on an empty queue; `remove(0)` then panics. Use a `while` loop or `wait_while`, which loops for you.

Three more lock contracts from the std docs. [RwLock](https://doc.rust-lang.org/std/sync/struct.RwLock.html): the priority policy "is dependent on the underlying operating system's implementation", and a thread that takes `read()` twice while a writer waits "may deadlock"; only a panic while holding the write lock poisons it. `OnceLock::get_or_init` called again from inside its own initializer: "Current implementation deadlocks, but this may be changed to a panic in the future". And re-locking a `Mutex` the thread already holds never returns (lesson 9).

> **tip:** Review rule: find every place a function locks the same mutex twice, or reads an atomic and then writes it. Ask what another thread could do in between. Where a function holds two locks, check that every caller takes them in one global order. Business-logic races across requests and databases are covered in *Race conditions and business logic flaws*.

**Quiz:** Which version of "increment the counter unless it has reached 10" is free of the check-then-act race?
A. `if c.load(SeqCst) < 10 { c.fetch_add(1, SeqCst); }`
B. `if *m.lock().unwrap() < 10 { *m.lock().unwrap() += 1; }`
C. `let v = c.load(SeqCst); if v < 10 { c.store(v + 1, SeqCst); }`
D. `let _ = c.fetch_update(SeqCst, SeqCst, |v| if v < 10 { Some(v + 1) } else { None });`

*Answer:* D. `let _ = c.fetch_update(SeqCst, SeqCst, |v| if v < 10 { Some(v + 1) } else { None });`. fetch_update retries a compare-and-exchange until it applies the closure atomically, so the check and the increment act on the same value. The others all have a gap between check and act, whatever ordering they use. Here ignoring the Result is deliberate: Err only means the limit was reached.

**Quiz:** Why is the deadlocking `transfer` not caught by the compiler?
A. Because Mutex<i64> is not Send
B. Because deadlocks are not undefined behavior, and the Reference lists them as allowed in safe code
C. Because the borrow checker only runs in debug builds
D. Because the threads use Arc instead of references

*Answer:* B. Because deadlocks are not undefined behavior, and the Reference lists them as allowed in safe code. Rust's guarantees are about memory safety and data races. A deadlock leaves memory perfectly consistent; it just stops progress. The Reference lists deadlocks under behavior not considered unsafe, so finding them is the reviewer's job (or a tool such as a lock-order checker).

## Lesson 20: Async review: lazy futures, lost panics and accidental sequencing

Async Rust has its own course, *Async runtimes (Tokio) and coroutines* (not a prerequisite here), which covers how futures are polled, why a std mutex must not be held across `.await`, why blocking calls stall a worker, and why `select!` can cancel a future halfway. This lesson needs only three terms. **Tokio** is a widely used async runtime: a library that runs many async tasks on a few threads. `.await` pauses the current task until a future finishes. `tokio::spawn` hands a future to the runtime as an independent task and returns a `JoinHandle` for its result. This lesson adds the async bugs that show up most in generated code and that compile with at most a warning. Examples use Tokio 1.55.1.

The root fact: calling an `async fn` does not run it. It returns a **future**, a value describing the work, and nothing happens until something polls it, usually by `.await` or by handing it to `tokio::spawn`.

```
async fn record(event: &str) {
    sleep(Duration::from_millis(10)).await; // stands in for a DB write
    println!("recorded: {event}");
}

#[tokio::main]
async fn main() {
    record("account deleted");               // never runs
    let _ = record("password changed");      // never runs either
    record("login").await;

    // a spawned task that panics; its JoinHandle is dropped
    tokio::spawn(async { let v: Vec<u32> = vec![]; println!("{}", v[0]); });
    sleep(Duration::from_millis(20)).await;
    println!("main still running");
}
```
*Audit logging written by someone who thinks of async functions as functions.*

**Predict:** Which events get recorded, and what does the process report about the panicking task?

*Answer:* ```
recorded: login

thread 'tokio-rt-worker' panicked at src/main.rs:21:68:
index out of bounds: the len is 0 but the index is 0
main still running
```

Exit status 0. The deletion and password change were never recorded. rustc warned only about the first (`unused implementer of Future that must be used`, *futures do nothing unless you .await or poll them*); `let _ =` silenced it. Clippy's default `let_underscore_future` lint did flag the second: `non-binding let on a future`. The panicking task printed its message, died, and nobody was told, because Tokio catches task panics and reports them only through the `JoinHandle`.

Tokio's [JoinHandle docs](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html) show both halves: awaiting a handle of a panicked task gives an error for which `is_panic()` is true, and a task whose handle is dropped is **detached** and keeps running with nobody watching. That is fine for fire-and-forget work only if failure really does not matter. For anything else, keep the handles (a `JoinSet` does this for a group) and check the results.

The opposite mistake is awaiting in a loop when the calls are independent. Each `.await` waits for the previous call to finish, so the loop is sequential even though it is async.

```
async fn fetch(id: u32) -> u32 {
    sleep(Duration::from_millis(100)).await; // stands in for an HTTP call
    id * 10
}

let mut out = vec![];
for id in 1..=5 { out.push(fetch(id).await); }          // one after another
// sequential: [10, 20, 30, 40, 50] in 512 ms

let hs: Vec<_> = (1..=5).map(|id| tokio::spawn(fetch(id))).collect();
let mut out = vec![];
for h in hs { out.push(h.await.unwrap()); }
// spawned:    [10, 20, 30, 40, 50] in 102 ms
```
*Same results, same order. Spawning first starts all five timers before waiting on any of them.*

**Animation: Awaiting in a loop versus spawning first**
1. for id in 1..=5 { fetch(id).await }: each future is created only when the previous one is done. Measured 512 ms for five 100 ms calls.
2. Spawn all five, then await the handles in order: the waits overlap. Measured 102 ms. Results still come back in id order because the handles are awaited in order.

Concurrency is not always wanted: when step 2 depends on step 1 (create the account, then send the welcome email), sequential awaits are correct and running both at once with `tokio::join!` (which polls several futures concurrently and waits for all of them) would be a bug. The review question is whether the order is required by the logic or only by the way the loop was written.

For the async checklist, combine this lesson with the async course: every future is awaited or deliberately spawned; every spawned task's result is observed; no std `MutexGuard` or `RefCell` borrow lives across an `.await`; no blocking call (`std::thread::sleep`, `std::fs`, heavy CPU) runs on a runtime worker without `spawn_blocking`; and every future inside `select!` or `timeout` is cancellation safe.

```
// timeout around spawn_blocking: 5 steps of 100 ms
let work = tokio::task::spawn_blocking(|| { /* sleep 100 ms, count a step, 5 times */ });
let r = tokio::time::timeout(Duration::from_millis(150), work).await;
timeout fired: true, steps done so far: 1
steps done 0.5 s later: 5

// a sync helper called from async code
fn load_config_sync() -> String {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async { "cfg".to_string() })
}
thread 'main' panicked at .../tokio-1.55.1/src/runtime/scheduler/multi_thread/mod.rs:89:9:
Cannot start a runtime from within a runtime. This happens because a function (like
`block_on`) attempted to block the current thread while the thread is being used to
drive asynchronous tasks.
```
*Tokio 1.55.1, #[tokio::main]. The panic message is shortened at its last sentence and the registry path elided.*

Three runtime contracts from the Tokio docs, shown above. A timeout around `spawn_blocking` stops the **waiting**, not the work: such tasks ["cannot be aborted because they are not async"](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html), and runtime shutdown waits for them. [Runtime::block_on](https://docs.rs/tokio/latest/tokio/runtime/struct.Runtime.html#method.block_on) panics "if called within an asynchronous execution context", which is where a sync helper that builds its own runtime ends up once async code calls it. And with tracing, holding the guard from [Span::enter](https://docs.rs/tracing/latest/tracing/struct.Span.html#method.enter) across an `.await` "will result in incorrect traces"; use `.instrument(span)`.

**Futurelock**, named in Oxide's engineering [RFD 609](https://rfd.shared.oxide.computer/rfd/0609), is "a type of deadlock where a resource owned by Future A is required for another Future B to proceed" while the task has stopped polling A. The minimal case is a `select!` over `&mut fut`, where `fut` waits on an async mutex, and a branch body that then awaits the same mutex. The cancellation side of `select!` is taught in the async course.

> **key:** An async function call is a value, not an action. Nothing runs until it is awaited or spawned, a spawned task's panic is only visible through its JoinHandle, and awaiting inside a loop runs the iterations one after another.

**Quiz:** A handler calls `tokio::spawn(send_welcome_email(user))` and returns immediately. The email function panics on users without an email address. What does the caller observe?
A. Nothing: the task panics in the background, its message goes to stderr, and the dropped handle means nobody checks
B. The handler returns an error, because spawn propagates panics
C. The whole Tokio runtime shuts down
D. The compiler refuses to spawn a future that can panic

*Answer:* A. Nothing: the task panics in the background, its message goes to stderr, and the dropped handle means nobody checks. tokio::spawn returns immediately with a JoinHandle. Tokio catches a task's panic and stores it for the handle; with the handle dropped, the task is detached and the failure is only a line on stderr. Keep the handle (or a JoinSet) and handle JoinError if the email matters.

**Quiz:** Which line actually performs the write?
A. `save(record);`
B. `let _ = save(record);`
C. `let fut = save(record);`
D. `save(record).await?;`

*Answer:* D. `save(record).await?;`. Only awaiting (or spawning) polls the future. The first three create a future and drop it or leave it unused, so the body of `save` never runs. rustc warns about the first, Clippy about the second, and the third is silent until `fut` goes unused.

## Lesson 21: Crate defaults: serde fields, HTTP status, transactions, regex

Most Rust services lean on a handful of crates: serde for JSON, reqwest for HTTP, sqlx for SQL, regex, tempfile. Each has defaults that are documented, reasonable for its authors, and different from what a quick reading of the call suggests. The compiler checks that the methods exist and the types fit; it cannot check that a default matches your intent.

Crate behavior is not a language guarantee, so versions matter here. We ran serde 1.0.230 with serde_json 1.0.157, reqwest 0.13.5, sqlx 0.8.6 against PostgreSQL 17, regex 1.13.2, tempfile 3.27.0 and Tokio 1.55.1, and checked each claim against the crate's current docs.

Start with deserialization. A client sends JSON for a retry policy and upload options:

```
#[derive(Debug, Deserialize)]
struct RetryCfg { max_retries: Option<u32>, timeout_ms: Option<u64> }

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase", default)]
struct UploadOpts { max_retries: u32, verify_tls: bool }
impl Default for UploadOpts {
    fn default() -> Self { UploadOpts { max_retries: 3, verify_tls: true } }
}

#[derive(Debug, Deserialize)]
#[serde(untagged)]
enum Event { Login { user: String }, Logout { user: String, reason: Option<String> } }

serde_json::from_str::<RetryCfg>(r#"{"maxRetries": 5, "timeout_ms": 250}"#)
serde_json::from_str::<UploadOpts>(r#"{"max_retries": 10, "verify_tls": false}"#)
serde_json::from_str::<Event>(r#"{"user": "ana", "reason": "idle timeout"}"#)
```
*Three inputs that each contain a small mismatch: a camelCase key, snake_case keys, and an event with a reason field.*

**Predict:** Each call returns `Ok`. What values come back?

*Answer:* ```
Ok(RetryCfg { max_retries: None, timeout_ms: Some(250) })
Ok(UploadOpts { max_retries: 3, verify_tls: true })
Ok(Login { user: "ana" })
```

The `maxRetries` key matched no field and was ignored, so the client's 5 became `None`. The second case is the worst: the client explicitly asked for 10 retries and **no** TLS verification, and got 3 and `true`, because `rename_all = "camelCase"` made serde look for `maxRetries` and `verifyTls`, and the container `default` filled both from `Default`. The logout event became a `Login` and lost its reason.

**Animation: How serde matched the UploadOpts keys**
1. The client sent two snake_case keys. rename_all = camelCase makes serde expect maxRetries and verifyTls instead.
2. No key matches a field name. By default serde ignores unknown keys in self-describing formats like JSON, so both keys are dropped without an error.
3. The container attribute default fills every missing field from UploadOpts::default(): 3 retries and verify_tls true.
4. The result is Ok, with values the client never sent. Nothing in the logs says the request was misread.
5. With #[serde(deny_unknown_fields)] the first unknown key is an error instead, and the mismatch surfaces in the first test.

All three are documented serde behavior. The [container attributes page](https://serde.rs/container-attrs.html#deny_unknown_fields) says that without `deny_unknown_fields`, "by default unknown fields are ignored for self-describing formats like JSON"; with it, deserialization will "Always error ... when encountering unknown fields". Container `default` means "any missing fields should be filled in from the struct's implementation of Default". For [untagged enums](https://serde.rs/enum-representations.html#untagged), serde tries each variant in order and "the first one that deserializes successfully is the one returned"; `Login` only needs `user`, and the extra `reason` was ignored as unknown.

The fixes, from our runs: with `deny_unknown_fields`, case 1 became `Err("unknown field maxRetries, expected max_retries or timeout_ms")`. An internally tagged enum, `#[serde(tag = "type")]`, with `"type": "Logout"` in the input, returned `Logout { user: "ana", reason: Some("idle timeout") }`. Two smaller traps: an explicit `null` and a missing key both become `None` in an `Option` (use `Option<Option<T>>` if they must differ), and a duplicate key into a `HashMap` keeps the last value (`{"a": 2}`) while a struct rejects it (`duplicate field id`).

```
async fn get_quote(url: &str) -> Result<Quote, reqwest::Error> {
    reqwest::get(url).await?.json::<Quote>().await
}

async fn get_quote_checked(url: &str) -> Result<Quote, reqwest::Error> {
    reqwest::get(url).await?.error_for_status()?.json::<Quote>().await
}

// A local test server answers every request with
// "503 Service Unavailable" and an HTML body.
let r = reqwest::get(&url).await;
println!("send(): is_ok = {}, status = {:?}", r.is_ok(), r.as_ref().map(|r| r.status()));

send(): is_ok = true, status = Ok(503)
get_quote: error decoding response body for url (http://127.0.0.1:52381/quote)
get_quote_checked: HTTP status server error (503 Service Unavailable) for url (http://127.0.0.1:52381/quote)
```
*reqwest 0.13.5 with default features off and the json feature on, against a local Tokio TCP server.*

An HTTP response with status 503 is a **successful** request at the transport level, so `send()` (and `reqwest::get`) return `Ok`. The first version then tried to parse the HTML error page as JSON and reported a decode error, which sends whoever reads the log looking for a schema bug. If the error body happened to be valid JSON with optional fields, it would have been accepted as data. [Response::error_for_status](https://docs.rs/reqwest/latest/reqwest/struct.Response.html#method.error_for_status) is the documented way to "Turn a response into an error if the server returned an error".

The second default is time. [ClientBuilder::timeout](https://docs.rs/reqwest/latest/reqwest/struct.ClientBuilder.html#method.timeout) is a total deadline for the request, and its docs say "Default is no timeout". A `reqwest::get` to a server that stops responding waits indefinitely. Build one `Client` with a timeout and reuse it. Why missing timeouts take down whole services is covered in the overview course.

```
async fn record_upload(pool: &PgPool, name: &str) -> Result<(), sqlx::Error> {
    let mut tx = pool.begin().await?;
    sqlx::query("INSERT INTO uploads (name) VALUES ($1)").bind(name).execute(&mut *tx).await?;
    sqlx::query("UPDATE quota SET used = used + 1").execute(&mut *tx).await?;
    Ok(())                                   // tx dropped here
}

record_upload: Ok(())
rows in uploads = 0, quota.used = 0
record_upload_fixed: Ok(())                  // same body, ending in tx.commit().await
rows in uploads = 1
fetch_one, no row: Err(RowNotFound)
fetch_optional, no row: None
```
*sqlx 0.8.6, PostgreSQL 17, a throwaway database. The counts are read with a separate query after each call.*

The handler returned `Ok(())`, every query succeeded, and nothing was stored. The [Transaction docs](https://docs.rs/sqlx/latest/sqlx/struct.Transaction.html) say that if neither `commit` nor `rollback` is called "before the transaction goes out-of-scope, rollback is called". That is the right default (an early return on `?` should not commit half the work), and it is the same Drop-based design as lesson 10: the side effect happens when a value is dropped, so a missing line changes behavior without any error. Every `begin()` in a diff needs a `commit()` on the success path, and a test that reads the data back through a different connection.

The query methods differ the same way: `fetch_one` returns `Err(RowNotFound)` when no row matches, where code that means "maybe there is one" wants `fetch_optional` and `None`.

```
let pin = Regex::new(r"\d{4}").unwrap();
println!("is_match(\"ab12345\") = {}", pin.is_match("ab12345"));
let pin = Regex::new(r"^\d{4}$").unwrap();
println!("anchored: {}, {}", pin.is_match("ab12345"), pin.is_match("1234"));
println!("{:?}", Regex::new(r"^(?=.*\d)\w{8,}$").map(|_| ()));

let dir = tempfile::tempdir().unwrap().path().to_owned();
println!("exists: {}", dir.exists());

is_match("ab12345") = true
anchored: false, true
Err(Syntax(
regex parse error:
    ^(?=.*\d)\w{8,}$
     ^^^
error: look-around, including look-ahead and look-behind, is not supported
))
exists: false
```
*regex 1.13.2 and tempfile 3.27.0. The error's decorative lines of tildes are omitted.*

The [regex crate docs](https://docs.rs/regex/latest/regex/) explain the first result: every search runs as if the pattern began with an implicit `(?s:.)*?`, "which allows the regex to match anywhere". `is_match` is a search, not a validation, so a validator needs `^` and `$`. The crate also has no look-around and no backreferences, which are common in patterns copied from PCRE or JavaScript; then `Regex::new` returns `Err`, and the usual `.unwrap()` panics the first time the code runs. Clippy's `invalid_regex` (correctness, deny) checks literal patterns at lint time. Compile a regex once (for example in a `LazyLock`), not inside a loop: the docs call that an anti-pattern.

The tempfile line drops the [TempDir](https://docs.rs/tempfile/latest/tempfile/struct.TempDir.html) at the end of the statement, because it is a temporary (lesson 9), and "Once the TempDir value is dropped, the directory at the path will be deleted". Bind the `TempDir` to a variable that lives as long as the path is used.

Why do the bugs in this lesson survive when invented method names do not? Rust's type checker rejects APIs that do not exist. The rand 0.9 [migration guide](https://rust-random.github.io/book/update-0.9.html) renamed `gen` to `random` and `thread_rng()` to `rng()` because "In the 2024 edition, gen is a reserved keyword": code with stale names fails to build, and the error names the problem. Changes in **behavior** compile. The [RustEvo² benchmark](https://arxiv.org/abs/2503.16922) (2025) measured this for Rust API evolution: models averaged 65.8% on stabilized APIs but 38.0% on behavioral changes, and 56.1% on APIs from before their training cutoff versus 32.5% after. axum 0.8 is an example: route paths moved from `/:id` to `/{id}`, and its [Router docs](https://docs.rs/axum/latest/axum/routing/struct.Router.html#method.without_v07_checks) say adding old-style routes "will panic", at startup, not at build time.

Crate names that do not exist at all are the supply-chain side of the same problem; see *Software supply chain security* and the overview course's lesson on invented APIs.

> **tip:** Review rule: on every serde input type, look for `deny_unknown_fields`, a container `default`, `rename_all` and `untagged`. On every HTTP call, look for `error_for_status` and a client timeout. On every `begin()`, find the `commit()`. On every `is_match` used as validation, find `^` and `$`. On every `tempdir()`, check who owns the TempDir.

**Quiz:** `RetryCfg` silently ignored the key `maxRetries`. Which change makes the same input an error?
A. `#[serde(deny_unknown_fields)]` on the struct
B. `#[serde(default)]` on the struct
C. Changing the fields from `Option<u32>` to `u32` with `#[serde(default)]`
D. `#[serde(untagged)]` on the struct

*Answer:* A. `#[serde(deny_unknown_fields)]` on the struct. deny_unknown_fields makes any key without a matching field an error, which is what turns a typo or a naming mismatch into a visible failure. default hides it further by filling the missing field, and untagged applies to enums. Making the field non-optional without default would also error, but on the missing field, not the unknown key.

**Quiz:** A handler calls `pool.begin()`, runs two successful `execute` calls on the transaction, and returns `Ok(())` without calling `commit()`. What is in the database afterwards?
A. Both writes, because sqlx commits automatically when the transaction is dropped
B. The first write only, because the second is still pending
C. Both writes, but only until the connection is returned to the pool
D. Neither write: dropping an uncommitted Transaction rolls it back

*Answer:* D. Neither write: dropping an uncommitted Transaction rolls it back. sqlx documents rollback on drop when neither commit nor rollback was called. The handler reports success while the database is unchanged, which is why each begin needs a commit on the success path and a test that reads the data back.

**Quiz:** Does `Regex::new(r"\d{4}")?.is_match(input)` check that `input` is a 4-digit PIN?
A. Yes, because is_match requires the whole input to match
B. No: it is true for any input that contains four digits anywhere, such as ab12345
C. Yes for ASCII input; it fails only for non-ASCII digits
D. No: `\d` is not supported by the regex crate, so it returns Err

*Answer:* B. No: it is true for any input that contains four digits anywhere, such as ab12345. regex searches are unanchored: the crate behaves as if the pattern starts with (?s:.)*?, so any substring may match. Validation needs `^\d{4}$`. The regex crate does support `\d`.

## Lesson 22: unsafe that passes its tests: set_len, aliasing and fake Send

*C and Rust: from malloc and free to ownership and unsafe* and *Secure code review* both teach the core rule for `unsafe`: an unsafe block is **sound** only if no safe caller can make it break its preconditions, and each block should carry a `// SAFETY:` comment saying why. This lesson adds three patterns that assistants produce when asked to make Rust "faster" or "just compile", all of which **pass their unit tests** natively.

The tool that finds them is **Miri**, an interpreter for Rust's mid-level intermediate representation (MIR), which its [README](https://github.com/rust-lang/miri) describes as an undefined behavior detection tool. It detects out-of-bounds accesses, use after free, invalid use of uninitialized data, aliasing violations and data races in the code paths a test actually executes. We ran `cargo +nightly miri test` with the nightly toolchain from 2026-10-27; it is a rustup component (`rustup +nightly component add miri`).

```
/// Read `n` bytes from a source into a fresh buffer (fast path: skip zeroing).
pub fn read_exact_fast(src: &[u8], n: usize) -> Vec<u8> {
    let mut buf = Vec::with_capacity(n);
    unsafe { buf.set_len(n) }; // bytes are uninitialized until copied
    let k = src.len().min(n);
    buf[..k].copy_from_slice(&src[..k]);
    buf // if src is shorter than n, the tail was never written
}

/// Swap the first and last elements.
pub fn swap_ends(v: &mut [i32]) {
    let len = v.len();
    let p = v.as_mut_ptr();
    unsafe {
        let first = &mut *p;
        let last = &mut *p.add(len - 1);
        std::mem::swap(first, last); // two &mut to the same i32 when len == 1
    }
}

/// Share an Rc across threads "because we only read it".
pub struct SendRc(pub std::rc::Rc<Vec<u8>>);
unsafe impl Send for SendRc {}
```
*Tests: read_exact_fast(&[1, 2], 4), swap_ends on a 1-element array, and cloning the Rc in a spawned thread. All three pass with cargo test.*

**Predict:** The native test of `read_exact_fast(&[1, 2], 4)` printed `[1, 2, 0, 0]`. Why is that output not evidence that the function is correct?

*Answer:* Because bytes 2 and 3 were never written. [Vec::set_len](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.set_len) requires that "the elements at old_len..new_len must be initialized"; here they are not, so reading them is undefined behavior. The zeros are whatever the allocator happened to return for a fresh small block. Miri reports it:

```
error: Undefined Behavior: reading memory at alloc42038[0x2..0x3], but memory
is uninitialized at [0x2..0x3], and this operation requires initialized memory
```

The safe fix is `vec![0u8; n]` (allocators often hand back zeroed pages cheaply) or reading into `Vec::with_capacity` with `extend_from_slice`, which tracks the length itself.

**Animation: read_exact_fast(&[1, 2], 4): what set_len promises**
1. with_capacity(4) allocates 4 bytes and sets len = 0. The bytes hold no value yet: "uninitialized" is a real state in Rust's abstract machine, not "some old number".
2. set_len(4) tells the Vec that all 4 elements are valid u8 values. Nothing checks this; it is the caller's promise.
3. copy_from_slice writes the 2 source bytes. Elements 2 and 3 are still uninitialized, but safe code can now read them.
4. Printing reads every element. Natively we saw 0, 0; Miri stops at byte 2 with "memory is uninitialized". A different allocator, size or optimization level can print anything.

**swap_ends** is wrong for two lengths. At length 1, `first` and `last` are two `&mut` to the same `i32`; at length 0, `len - 1` underflows (a panic in debug, and in release `p.add(usize::MAX)`, an out-of-bounds pointer and undefined behavior). A `&mut` promises exclusive access, and the optimizer is allowed to rely on that. Miri (using its default Stacked Borrows aliasing model, which its message calls "still experimental") reported: `trying to retag from <134285> for SharedReadWrite permission ... but that tag does not exist in the borrow stack`, with a note that the tag was created at `let first = &mut *p;` and invalidated by `let last = &mut *p.add(len - 1);`. The fix is safe code: `if let [first, .., last] = v { std::mem::swap(first, last) }`. The slice pattern only matches 2 or more elements and the borrow checker proves the two references disjoint; our run left `[7]` unchanged, turned `[1, 2, 3]` into `[3, 2, 1]` and accepted an empty slice.

**SendRc** asserts `Send` for a type containing an `Rc`. The [Rustonomicon on Send and Sync](https://doc.rust-lang.org/nomicon/send-and-sync.html) explains why Rc is neither: "the refcount is shared and unsynchronized". Cloning on two threads updates that count without atomics, which Miri reported as `Data race detected between (1) non-atomic write on thread tests::rc_threads and (2) non-atomic read on thread unnamed-2`, pointing at `Rc::clone`. The fix is `Arc`.

The 2024 edition turned two old footguns into compile errors, so a diff that adds `#[allow]` or downgrades the edition to silence them deserves a hard look. Taking a reference to a `static mut` is now rejected by the deny-by-default `static_mut_refs` lint ([edition guide](https://doc.rust-lang.org/edition-guide/rust-2024/static-mut-references.html)); our build failed with `creating a shared reference to mutable static`. And `std::env::set_var` and `remove_var` became `unsafe` functions ([edition guide](https://doc.rust-lang.org/edition-guide/rust-2024/newly-unsafe-functions.html)) because calling them in a multithreaded program can be unsound on some platforms; our build failed with E0133. Use an atomic or a `Mutex` instead of `static mut`, and set environment variables before spawning threads, or pass configuration explicitly.

Miri has limits that matter for review. Its README says it tests one of many possible executions, so it "will miss bugs that only occur in a different possible execution", and it cannot run most FFI or platform-specific code. It only checks paths the tests execute: the `swap_ends` bug needs a test with exactly one element. Clippy catches part of this lesson first: its default deny-level `uninit_vec` lint rejected read_exact_fast ("calling `set_len()` immediately after reserving a buffer creates uninitialized values"), and the nursery lint `non_send_fields_in_send_ty` flagged SendRc. Neither sees the swap_ends aliasing bug.

```
let p = CString::new("report.pdf").unwrap().as_ptr();   // CString freed at the ';'
unsafe { strlen(p) }
// warning: a dangling pointer will be produced because the temporary `CString` will be dropped
// strlen = 1   (the string has 10 bytes)

/// C passes (NULL, 0) for "no data".
fn bytes_from_c(ptr: *const u8, len: usize) -> usize {
    unsafe { std::slice::from_raw_parts(ptr, len) }.len()
}
// debug:   unsafe precondition(s) violated: slice::from_raw_parts requires the pointer
//          to be aligned and non-null ... (abort, exit 134)
// release: len 0, exit 0

let v = unsafe { *(packet.as_ptr().add(1) as *const u32) };
// debug:   misaligned pointer dereference: address must be a multiple of 0x4 (abort)
// release: 704643072

extern "C" fn on_value(x: i32) -> i32 { if x < 0 { panic!("negative value") } x }
// panic in a function that cannot unwind (abort, exit 134, even inside catch_unwind)
```
*rustc 1.90.0, aarch64-apple-darwin. Outputs condensed to one comment per build.*

At the C boundary, debug builds catch some undefined behavior; release builds hide it. [CString::as_ptr](https://doc.rust-lang.org/std/ffi/struct.CString.html#method.as_ptr) warns that the pointer "does not carry any lifetime information": the temporary is freed at the end of the statement (lesson 9), and rustc's `dangling_pointers_from_temporaries` lint warns. Bind the `CString` to a variable. [from_raw_parts](https://doc.rust-lang.org/std/slice/fn.from_raw_parts.html) requires a pointer that is "non-null and aligned even for zero-length slices", so map `NULL` to an empty slice yourself. Unaligned reads need `ptr::read_unaligned`.

The checks that caught these in debug are recent: alignment checks arrived in 1.70, unsafe precondition checks for user code in 1.78, and since [1.81](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/) a panic escaping an `extern "C"` function aborts. The precondition message itself says the check "cannot be relied on for safety", and Miri cannot run most FFI code, so run the FFI tests in a debug build and keep every `extern "C"` body panic-free.

> **warn:** Passing tests prove nothing about unsafe code. Undefined behavior often produces the expected output today and something else after a compiler upgrade. For every unsafe block in a diff, require a SAFETY comment naming the precondition, a test that reaches the edge case (empty, length 1, two threads), and a Miri run of those tests.

**Quiz:** An assistant "fixes" a compile error by adding `unsafe impl Sync for Cache {}` to a struct holding a `RefCell<HashMap<..>>`. What is the review finding?
A. Fine, as long as the cache is only read from multiple threads
B. Fine, because RefCell panics on conflicting borrows
C. Unsound: RefCell's borrow counter is not thread-safe, so two threads borrowing at once is a data race; use a Mutex or RwLock
D. Only a style issue: prefer deriving Sync

*Answer:* C. Unsound: RefCell's borrow counter is not thread-safe, so two threads borrowing at once is a data race; use a Mutex or RwLock. RefCell is !Sync because its borrow flag is updated without synchronization; even two concurrent borrow() calls race on it. The panic-on-conflict check itself is racy. Sync cannot be derived; the compiler was right to refuse, and the fix is a thread-safe lock.

## Lesson 23: Tests that pass for the wrong reason: should_panic, threads, debug

A generated change usually arrives with generated tests, and a green test run is the strongest signal a reviewer gets. The overview course's lesson *Tests that pass while the code is wrong* covers the language-independent forms (asserting on the mock, testing the implementation against itself). Rust's test harness adds its own, because of three facts: `#[should_panic]` accepts any panic, tests run in parallel threads of one process, and `cargo test` builds in a different configuration from the one you ship.

Here is a small library with the tests an assistant wrote for it. Read the tests as a reviewer: does each one test what its name says?

```
pub fn parse_kv(s: &str) -> (String, u16) {
    let (k, v) = s.split_once('=').expect("missing '='");
    (k.to_string(), v.parse().expect("invalid port"))
}

pub fn withdraw(balance: &mut u64, amount: u64) {
    debug_assert!(amount <= *balance, "overdraft");   // the only overdraft check
    *balance -= amount.min(*balance);
}

pub fn take_job(queue: &mut Vec<u32>) -> usize {      // returns jobs left
    debug_assert!(queue.pop().is_some(), "queue was empty");
    queue.len()
}

pub fn log_dir() -> String {
    std::env::var("APP_LOG_DIR").unwrap_or_else(|_| "/var/log/app".into())
}

#[test] #[should_panic]
fn rejects_empty_port() { parse_kv("port"); }        // meant "port="

#[test] #[should_panic]
fn overdraft_panics() { let mut b = 10; withdraw(&mut b, 50); }

#[test]
fn take_job_removes_one() { let mut q = vec![1, 2, 3]; assert_eq!(take_job(&mut q), 2); }

// log_dir_default removes APP_LOG_DIR, log_dir_from_env sets it to /tmp/logs;
// each sleeps 20 ms (standing in for real work), then checks log_dir().
```
*Condensed: the tests live in a #[cfg(test)] module, and the two log_dir tests are summarized in the comment.*

**Predict:** `cargo test` prints `4 passed; 1 failed`, and the failure is `log_dir_default`. The assistant reruns with `cargo test -- --test-threads=1` and gets `5 passed`. How many of the five tests actually test what their names say?

*Answer:* One: `log_dir_from_env`, and even it depends on its neighbour's timing. `rejects_empty_port` passes because `"port"` has no `=` at all, so the panic is `missing '='`; the "invalid port" path is never reached. `overdraft_panics` and `take_job_removes_one` only pass because `cargo test` keeps debug assertions on; `cargo test --release` printed:

```
test tests::overdraft_panics - should panic ... FAILED
note: test did not panic as expected at src/lib.rs:35:8
test tests::take_job_removes_one ... FAILED
  left: 3
 right: 2
```

And `--test-threads=1` did not fix `log_dir_default`; it hid a real race on the process environment.

**should_panic accepts any panic.** The [Reference](https://doc.rust-lang.org/reference/attributes/testing.html#the-should_panic-attribute) says the attribute makes a test pass "only if the test function ... panics", whatever the cause. With `expected`, "the given string must appear somewhere within the panic message". Adding `#[should_panic(expected = "invalid port")]` made the mistyped test fail, which is the point:

```
note: panic did not contain expected string
      panic message: "missing '='"
 expected substring: "invalid port"
```

and the corrected input, `parse_kv("port=")`, passed. Better still, return `Result` from the parser and assert on the error value. Clippy's `should_panic_without_expect` lint exists but is in the pedantic group, off by default.

**debug_assert! disappears in release.** Its [docs](https://doc.rust-lang.org/std/macro.debug_assert.html): "debug_assert! statements are only enabled in non optimized builds by default. An optimized build will not execute debug_assert! statements". `cargo test` uses the `test` profile, which [inherits from dev](https://doc.rust-lang.org/cargo/reference/profiles.html#test), so tests always see the checks and production never does. In the code above, the overdraft check is not a check at all in release (the balance is clamped at 0 silently), and `take_job` never pops a job in release, because the `pop()` call itself is inside the macro. The docs advise using it in place of `assert!` "only in safe code!" Use `assert!` or a returned error for anything that protects money, data or memory, and keep side effects out of assertions (Clippy's `debug_assert_with_mut_call`, nursery group, flags calls like `pop()`).

This is the same debug-versus-release gap as integer overflow in lesson 2, and the same fix applies: run `cargo test --release` in CI.

**Tests share one process.** The test harness runs tests on several threads at once, and the [Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html) warns that they must not "depend on each other or on any shared state, including a shared environment, such as the current working directory or environment variables". Our two `log_dir` tests overlapped on every run: `log_dir_default` read `/tmp/logs`, set by the other test. `--test-threads=1` makes such a suite pass by running one test at a time; that is useful as a diagnostic (if it changes the result, tests share state) and wrong as a fix. Pass configuration into the function, give each test its own temporary directory, and remember that `set_var` became `unsafe` in the 2024 edition for exactly this kind of sharing (lesson 22).

Async tests hide a different class of bug:

**Animation: Final counter after 4 tasks x 100,000 load-then-store increments**
1. #[tokio::test] with the default flavor: three runs, all 400,000. The test passes every time.
2. The same test with flavor = "multi_thread", worker_threads = 2: three runs, three failures, each losing over 40% of the increments.

Each task did `let v = c.load(Relaxed); c.store(v + 1, Relaxed);`, the load-then-store race from lesson 19. The [tokio::test docs](https://docs.rs/tokio/latest/tokio/attr.test.html) explain why the default test passed: "The default test runtime is single-threaded." On one thread, a task only gives way at an `.await`, and this loop has none, so the tasks never interleave. With `#[tokio::test(flavor = "multi_thread", worker_threads = 2)]` they ran in parallel and the test failed on all three runs (Tokio 1.55.1). A concurrency test needs the multi-threaded flavor, and even then it only samples schedules; model checkers such as loom explore them systematically, as taught in *Concurrency testing (loom, ThreadSanitizer)*.

Two more configuration gaps. Spawned threads, including the harness's test threads, get a 2 MiB stack by default while the [main thread's size](https://doc.rust-lang.org/std/thread/index.html#stack-size) "is not determined by Rust", so recursion can pass in `main` and abort in a test, or the reverse (lesson 6). And Cargo [unifies features](https://doc.rust-lang.org/cargo/reference/features.html#feature-unification): dev-dependencies can enable features of a shared dependency when building tests that the release binary does not get.

Tools that test the tests, each documented by its own project:

- `cargo test --release` (or a `[profile.test]` that matches release) to run without debug assertions and with overflow wrapping.
- [cargo-mutants](https://mutants.rs/) changes the code, for example replacing a function body or flipping a comparison, and reports every change that the tests still pass. A surviving mutant is a test that checks nothing.
- [proptest](https://proptest-rs.github.io/proptest/intro.html) generates inputs from a strategy and shrinks a failing case to a minimal one: empty strings, maximum integers and non-ASCII text, the inputs this course keeps returning to.
- [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) runs a fuzzer against a parser for as long as you let it.
- Miri (lesson 22) for unsafe code.

> **key:** A passing Rust test proves the code works in the configuration the test ran in: debug assertions on, overflow checks on, tests in parallel threads, a single-threaded async runtime, any panic accepted. For every new test, ask what would make it fail; if the answer is "nothing realistic", it is not testing the code.

**Quiz:** `#[should_panic] fn rejects_empty_port() { parse_kv("port"); }` passes, but the panic comes from a missing `=`, not from the port check. Which change makes this test fail until the input is corrected?
A. Running it with `cargo test --release`
B. Adding `#[should_panic(expected = "invalid port")]`
C. Running it with `-- --test-threads=1`
D. Replacing `expect` with `unwrap` in parse_kv

*Answer:* B. Adding `#[should_panic(expected = "invalid port")]`. With expected, the test passes only if that substring appears in the panic message, so a panic from the wrong place fails it. The other changes leave "any panic passes" in place: release and thread count do not affect this panic, and unwrap would still panic on the missing =.

**Quiz:** `withdraw` checks for overdrafts only with `debug_assert!`, and its test `overdraft_panics` passes in CI, which runs `cargo test`. What happens in the release build when a customer withdraws more than the balance?
A. It panics with overdraft, the same as in the test
B. The compiler rejects debug_assert! in release builds
C. The balance underflows and wraps to a huge number
D. No check runs: the balance is set to 0 and the call returns normally

*Answer:* D. No check runs: the balance is set to 0 and the call returns normally. debug_assert! is compiled out of optimized builds by default, so only the clamp `amount.min(*balance)` remains and the overdraft goes through as a withdrawal of the whole balance. cargo test uses the test profile, which inherits dev, so the test only ever saw the debug behavior.

**Quiz:** An async test spawns four tasks that each increment a shared counter with `load` then `store`, and asserts the total. It passes every time. Which change gives it a chance to expose the lost updates?
A. `#[tokio::test(flavor = "multi_thread", worker_threads = 2)]`
B. Running it 100 times with the default `#[tokio::test]`
C. Adding `-- --test-threads=8` to cargo test
D. Using `Ordering::SeqCst` instead of `Relaxed`

*Answer:* A. `#[tokio::test(flavor = "multi_thread", worker_threads = 2)]`. The default #[tokio::test] runtime is single-threaded, and these tasks never await inside the loop, so they never interleave and the test can never fail. The multi-threaded flavor runs them in parallel. More harness threads run more tests at once, not more tasks in this test, and SeqCst does not make load-then-store atomic.

## Lesson 24: The Rust review checklist: what to grep, what to run

You now have the bug classes. This lesson turns them into a procedure you can run on any Rust diff, generated or not, in about the order that finds the most for the least effort: read with specific questions, let the compiler and linters do what they can, then run the tests in the configurations where these bugs show up.

Start with the build configuration, because two settings change what tests can see. Cargo's release profile defaults to `overflow-checks = false` and the [profiles reference](https://doc.rust-lang.org/cargo/reference/profiles.html#overflow-checks) documents how to turn it on. And lints can be configured for the whole project in Cargo.toml's [`[lints]` section](https://doc.rust-lang.org/cargo/reference/manifest.html#the-lints-section), so the choices are reviewed like code instead of living in someone's shell history.

```
# Cargo.toml
[profile.release]
overflow-checks = true        # panic on overflow in production too (costs a little speed)

[lints.clippy]
unwrap_used = "warn"
indexing_slicing = "warn"
arithmetic_side_effects = "warn"
cast_possible_truncation = "warn"
cast_sign_loss = "warn"
significant_drop_in_scrutinee = "warn"

$ cargo clippy        # on a 10-line header parser
warning: indexing may panic                            --> src/main.rs:2:35
warning: indexing may panic                            --> src/main.rs:2:43
warning: arithmetic operation that can potentially result in unexpected side-effects
                                                       --> src/main.rs:3:15
warning: used `unwrap()` on a `Result` value           --> src/main.rs:8:18
warning: used `unwrap()` on an `Option` value          --> src/main.rs:8:18
warning: casting `u32` to `u8` may truncate the value  --> src/main.rs:10:32
```
*All of these lints are allowed (off) by default: unwrap_used, indexing_slicing and arithmetic_side_effects are in the restriction group, the casts in pedantic, significant_drop_in_scrutinee in nursery. Output condensed to one line per warning.*

Restriction lints are noisy on purpose; [Clippy's README](https://github.com/rust-lang/rust-clippy) describes the groups and their default levels. A practical setup is to enable them in the modules that parse input or handle money and leave them off elsewhere. Even without changing any configuration, the default levels already catch several bugs from this course: `derived_hash_with_manual_eq` and `uninit_vec` (deny), `let_underscore_future` and `mutable_key_type` (warn), and rustc's own `let_underscore_lock` (deny), `unused_must_use` and `unreachable_patterns` (warn).

Then the questions only a human can answer, grouped by what to search the diff for:

**Animation: Review pass for a Rust diff**
1. Reading first: the grep list (as, unwrap, [, -, lock, _ =>, let _, unsafe) points at the lines where this course's bugs live.
2. Linters catch the mechanical cases: casts, unwraps, indexing, derived Hash with manual Eq, discarded futures.
3. Run the tests twice. Debug panics on overflow; release wraps and has different timing. A bug that only one of them shows is still a bug.
4. Most bugs here need an unusual input. If the diff has no test with an empty input, a maximum value or a non-ASCII string, ask for one.
5. Unsafe changes get a Miri run of tests that reach their edge cases. Only then approve.

**Numbers.** Every `+ - * << pow sum` on input, counters or time: what happens at the maximum, and in release? Atomic counters wrap in every build (lesson 2). Every `as` between numeric types: can it truncate, change sign or round (lesson 3)? Every `len() - 1`, `a - b` on usize or Duration: what if the right side is bigger? `%` on signed values: should it be `rem_euclid`? `a / b * c` on integers: should the multiplication come first? `n..0`: should it be `(0..n).rev()` (lesson 4)?

**Text.** Every `&s[a..b]`, `truncate` or `find` offset, and `len()` used as a character count; `parse` on untrimmed input, `is_numeric` for ASCII formats, float parses without `is_finite` (lesson 5).

**Panics.** Every `unwrap`, `expect`, `[i]`, `map[k]`, `chunks`, `split_at`, `/`, `copy_from_slice`, `clamp`, indexing after `with_capacity`, and unbounded recursion: can the argument come from outside? Where does the panic go (lessons 6 and 7)?

**Control flow.** Lowercase names in match patterns; `_ =>` on enums the project owns (lesson 8).

**Locks and drops.** A `lock()` or `borrow()` inside a `match`, `if let` or `while let` header; the `edition` in Cargo.toml; a Drop that joins or flushes while still owning a sender; `process::exit` with buffered output (lessons 9, 10 and 17).

**Errors and iterators.** `let _ =`, `.ok()`, `filter_map(Result::ok)`, `unwrap_or_default`, `zip` over inputs that should match, `take_while` on a shared iterator, `filter` before `enumerate`, `chunks_exact` without `remainder`, `dedup` without sort, `collect` into a map with duplicate keys (lessons 11 and 14).

**Ordering and hashing.** `partial_cmp(..).unwrap()` or `unwrap_or(Equal)`; `== f64::NAN`; manual `PartialEq` with derived `Hash`; derived `Ord` on fields in the wrong order; `min()` over `Option`; output built by iterating a HashMap (lessons 15 and 16).

**Concurrency and async.** The same mutex locked twice in one function; two locks without a global order; `if` around `Condvar::wait`; un-awaited futures, dropped JoinHandles, awaits in loops; `block_on` in sync helpers; timeouts around `spawn_blocking` (lessons 19 and 20).

**Unsafe.** A SAFETY comment per block, `set_len`, raw-pointer `&mut`, `unsafe impl Send/Sync`, `as_ptr()` on a temporary `CString`, raw slices from C pointers, and Miri (lesson 22).

**I/O and the OS.** `read_line` without `clear` and `trim_end`; `.read(` or `.write(` whose count is ignored; `lines().flatten()`; `OpenOptions` with `create` but no `truncate`; `from_mode(644)`; `fs::write` for files that must not tear; unsorted `read_dir`. `Path::join` on outside input and `extension()` for `.tar.gz`; `.output()?` without `status.success()`; a `Child` never waited on; `println!` in a CLI that may be piped; `env::args()` for file names; `SystemTime` differences with `unwrap`, `Instant + Duration::MAX`, `as_secs() * 1000` (lessons 12 and 13).

**Copies.** `.clone()`, `.cloned()` or `.to_vec()` followed by mutation; `move` closures that update a captured counter; `if let Some(mut x) = self.field`; `..Default::default()` in config constructors (lesson 18).

**Crates.** serde input types without `deny_unknown_fields`, or with `rename_all` plus container `default`, or `untagged`; `send().await?` without `error_for_status` and clients without a timeout; `begin()` without `commit()`; `is_match` validators without `^` and `$`; `tempdir()?.path()` (lesson 21).

**Tests.** `#[should_panic]` without `expected`; checks or side effects inside `debug_assert!`; tests that set environment variables or change directory; a suite that only passes with `--test-threads=1`; `#[tokio::test]` on a concurrency test (lesson 23).

Then run the tests in the configurations where these bugs show up: `cargo test` and `cargo test --release`, a multi-threaded runtime for async concurrency tests, and `-- --test-threads=1` only as a diagnostic: if it changes the result, tests share state. For a module that matters, [cargo-mutants](https://mutants.rs/) shows which changes the tests fail to notice.

> **key:** The borrow checker took memory safety off your list. What remains is a short set of questions with known answers: overflow in release, lossy casts, empty and maximum inputs, byte versus char, panics from outside data, guard lifetimes, lost errors, broken comparators and contracts, check-then-act, lazy futures, unsafe preconditions, short reads and OS defaults, copies that swallow writes, crate defaults, and tests that pass for the wrong reason.

**Quiz:** A diff adds `let idx = (hash as usize) % buckets.len();` where `buckets` can be empty, and all tests pass under `cargo test`. Which finding is correct?
A. No issue: `%` cannot overflow
B. It wraps silently in release builds, so only `cargo test --release` would catch it
C. The cast from u64 to usize is undefined behavior on 32-bit targets
D. It panics with remainder by zero when buckets is empty, in every build; ask for an empty-table test and a guard

*Answer:* D. It panics with remainder by zero when buckets is empty, in every build; ask for an empty-table test and a guard. Integer `%` by zero always panics, debug or release. The tests passed only because none used an empty table. The u64 to usize cast truncates on 32-bit targets, which changes the distribution but is defined behavior.

**Quiz:** Which single setting makes release builds panic on integer overflow, like debug builds?
A. `opt-level = 0` in `[profile.release]`
B. `overflow-checks = true` in `[profile.release]`
C. `panic = "abort"` in `[profile.release]`
D. `#![deny(arithmetic_overflow)]` in main.rs

*Answer:* B. `overflow-checks = true` in `[profile.release]`. overflow-checks controls rustc's -C overflow-checks flag, and the Cargo docs state that with it enabled a panic occurs on overflow. arithmetic_overflow only catches overflow the compiler can see in constants, panic = "abort" changes what a panic does, and opt-level does not control the checks.

**Quiz:** For which change is a Miri run the most valuable addition to the review?
A. A new `match` with a `_ =>` arm
B. A switch from `std::sync::Mutex` to `tokio::sync::Mutex`
C. A rewrite of a parser loop that replaces `v[i]` with `get_unchecked(i)`
D. Adding `#[derive(Hash)]` to a struct

*Answer:* C. A rewrite of a parser loop that replaces `v[i]` with `get_unchecked(i)`. get_unchecked is unsafe: an out-of-range index is undefined behavior that a native test may not notice. Miri checks every access on the executed paths and reports it. The other changes are safe code, where linters, tests and reading are the right tools.

**Quiz:** A diff adds `let opts: UploadOpts = serde_json::from_slice(&body)?;` where `UploadOpts` has `#[serde(rename_all = "camelCase", default)]`, and a test that sends `{}` and checks the defaults. What is the most important question for the author?
A. Whether `from_slice` is faster than `from_str` for this body size
B. Whether a request with snake_case keys or a typo should be rejected, since this type silently ignores unknown keys and fills defaults
C. Whether `UploadOpts` should derive `Clone`
D. Whether `?` will convert serde_json::Error into the handler's error type

*Answer:* B. Whether a request with snake_case keys or a typo should be rejected, since this type silently ignores unknown keys and fills defaults. With container default and no deny_unknown_fields, any key that does not match the camelCase names is ignored and replaced by the default, so explicit client settings can vanish with an Ok result (lesson 21). The test with `{}` cannot catch it. The other questions are about speed, style or a compile-time check.

## Sources

- [Rust Reference: arithmetic overflow](https://doc.rust-lang.org/reference/expressions/operator-expr.html#overflow)
- [Rust Reference: numeric cast semantics](https://doc.rust-lang.org/reference/expressions/operator-expr.html#numeric-cast)
- [Rust Reference: behavior not considered unsafe](https://doc.rust-lang.org/reference/behavior-not-considered-unsafe.html)
- [Rust Reference: destructors and temporary scopes](https://doc.rust-lang.org/reference/destructors.html#temporary-scopes)
- [Rust Reference: identifier patterns](https://doc.rust-lang.org/reference/patterns.html#identifier-patterns)
- [Rust Edition Guide: if let temporary scope (2024)](https://doc.rust-lang.org/edition-guide/rust-2024/temporary-if-let-scope.html)
- [The Cargo Book: profiles, overflow-checks](https://doc.rust-lang.org/cargo/reference/profiles.html#overflow-checks)
- [The Cargo Book: the [lints] section](https://doc.rust-lang.org/cargo/reference/manifest.html#the-lints-section)
- [std primitive str (len, slicing panics)](https://doc.rust-lang.org/std/primitive.str.html)
- [Announcing Rust 1.81.0 (new sort implementations)](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/)
- [std primitive f64: total_cmp](https://doc.rust-lang.org/std/primitive.f64.html#method.total_cmp)
- [std::hash::Hash: Hash and Eq](https://doc.rust-lang.org/std/hash/trait.Hash.html#hash-and-eq)
- [std::collections::HashMap (logic errors)](https://doc.rust-lang.org/std/collections/struct.HashMap.html)
- [The Rustonomicon: Send and Sync](https://doc.rust-lang.org/nomicon/send-and-sync.html)
- [Miri: undefined behavior detection for Rust](https://github.com/rust-lang/miri)
- [std::io::BufRead: read_line](https://doc.rust-lang.org/std/io/trait.BufRead.html#method.read_line)
- [std::io::Read: read (short reads)](https://doc.rust-lang.org/std/io/trait.Read.html#method.read)
- [std::path::Path: join](https://doc.rust-lang.org/std/path/struct.Path.html#method.join)
- [std::process::Command: output](https://doc.rust-lang.org/std/process/struct.Command.html#method.output)
- [std::time::SystemTime (not monotonic)](https://doc.rust-lang.org/std/time/struct.SystemTime.html)
- [Rust Reference: functional update syntax](https://doc.rust-lang.org/reference/expressions/struct-expr.html#functional-update-syntax)
- [serde: container attributes](https://serde.rs/container-attrs.html)
- [sqlx: Transaction (rollback on drop)](https://docs.rs/sqlx/latest/sqlx/struct.Transaction.html)
- [Rust Reference: the should_panic attribute](https://doc.rust-lang.org/reference/attributes/testing.html#the-should_panic-attribute)
