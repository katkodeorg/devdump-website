# Rust in the Linux kernel: safe abstractions over unsafe C

How kernel Rust wraps C APIs: layers and bindings, building and testing modules, Result for errno, locks, ARef and RCU, pinning, lists and work items, C to Rust vtables, bus drivers with Devres, and the limits.

Systems foundations · Advanced · 10 lessons · about 148 minutes · https://devdump.katkode.com/courses/rust-in-linux-kernel

Why it matters: Kernel Rust wraps unsafe C kernel APIs.

Prerequisites: [C and Rust: from malloc and free to ownership and unsafe](https://devdump.katkode.com/courses/c-and-rust.md), [System calls and mmap](https://devdump.katkode.com/courses/system-calls-mmap.md)

## What you will learn

- Explain why drivers call only safe abstractions, and what bindgen, rust/helpers and the module! macro each generate
- Build, load and test a Rust module, and read KUnit results from doctests and #[kunit_tests] suites
- Compute which values IS_ERR() treats as errors and trace how to_result and from_err_ptr map C returns to Result
- Choose between Mutex, SpinLock and SpinLockIrq, and between Arc, ARef and an RCU guard for an object
- Explain why kernel objects must be pinned and read pin_init! code for lists, work items and condition variables
- Trace a misc device ioctl from userspace through a Rust trampoline and avoid double fetches with UserSliceReader
- Explain how probe, unbind, Devres and Revocable keep a PCI driver from touching device memory after unbind
- Identify bugs Rust does not prevent, using the Rust Binder CVE and klint's atomic-context lint as examples

## Lesson 1: Bindings, helpers, abstractions: the layers under a Rust driver

The C kernel API is full of rules that only humans enforce: take the lock before touching the data, unlock it exactly once on every exit path, never touch an object after dropping its last reference, check `IS_ERR()` (the test for an error code hidden inside a pointer, lesson 3) before dereferencing a returned pointer. Break one and the code still compiles. The bug shows up later as a crash or a security hole.

You know from the C and Rust course that safe Rust turns many of these rules into compile errors. Rust for Linux applies that idea to the kernel. Support was merged in **v6.1** (2022) explicitly as an experiment: was Rust worth its technical, procedural and social cost? At the 2025 Maintainers Summit the experiment was declared concluded, and the patch removing the "experimental" wording says it plainly: Rust is here to stay.

Kernel Rust is `#![no_std]`: it links only `core`, not the standard library. `core` is the part of Rust's library that needs no operating system underneath (basic types, `Option`, `Result`, iterators); `std` adds collections, threads and files that assume one, and inside the kernel there is no operating system below you. There is no `std::vec::Vec` that aborts on allocation failure and no `std::sync::Mutex` built on a userspace futex (fast userspace mutex: the Linux system call that user-space locks sleep on).

The `kernel` crate provides kernel versions instead: `KVec` (a vector) and `KBox` (one heap-owned value, like `Box`), `Arc`, `Mutex`, `SpinLock` (a lock that spins in a loop instead of sleeping while it waits), and `pr_info!` (print to the kernel log).

Every allocating call takes GFP flags and returns a `Result`. GFP stands for "get free pages", the kernel's underlying allocation function, and the flags tell the allocator what it may do to find memory: `GFP_KERNEL` may sleep while memory is reclaimed, `GFP_ATOMIC` must not sleep. When an allocation fails, the `Result` carries the error `ENOMEM` ("error: no memory"), which C code sees as -12.

The interesting design question is where `unsafe` lives. The answer is a strict layering, with one shortcut the kernel docs explicitly forbid.

**Animation: Who may call what: the Rust layers in the kernel tree**
1. Start at the bottom. The C kernel exposes its API through headers in include/. Nothing here knows about Rust.
2. At build time bindgen reads the headers listed in rust/bindings/bindings_helper.h and emits Rust declarations for their functions and types: the bindings crate. Every call into it is unsafe.
3. bindgen cannot turn C inline functions or non-trivial macros into callable symbols. A tiny C wrapper in rust/helpers/ (for example rust_helper_mutex_lock) fills the gap.
4. Subsystem abstractions in rust/kernel/ call the bindings inside unsafe blocks, each with a SAFETY comment (why this call cannot cause undefined behavior), and expose a safe API such as Mutex, Arc, KVec or MiscDevice.
5. A driver (a leaf module) uses only the safe API. If the abstractions are sound, nothing the driver writes in safe code can cause undefined behavior.
6. The kernel docs mark the shortcut from a driver straight to bindings as forbidden. If an abstraction is missing, the fix is to add it to the subsystem, where it gets reviewed once for everyone.

Two terms from the kernel docs:

- **Bindings** are Rust declarations of C functions and types, generated by `bindgen` from headers. They are raw: pointers, C integers, no lifetimes. Calling them is `unsafe`.
- **Abstractions** are hand-written Rust in `rust/kernel/` that wrap bindings into an "as safe as possible" API. The docs give the two standard moves: turn C acquire and release into constructors and destructors (`Drop`), and turn C integer error codes into `Result`.

Why helpers? lockdep is the kernel's lock dependency validator: at runtime it records the order in which locks are taken and warns about any order that could deadlock. With lockdep enabled, `include/linux/mutex.h` has `#define mutex_lock(lock) mutex_lock_nested(lock, 0)`. A macro is not a symbol, so `bindgen` has nothing to bind. `rust/helpers/mutex.c` defines a real function `rust_helper_mutex_lock()` that just calls `mutex_lock()`.

> **key:** Unsafe code is concentrated in reviewed subsystem abstractions. A driver written only against those abstractions cannot cause undefined behavior, *provided the abstractions are sound* and every `unsafe` block honours its contract. That proviso is the whole game; lesson 10 shows what happens when it fails.

Here is the in-tree minimal module, `samples/rust/rust_minimal.rs` (module parameters and three extra log lines trimmed; lesson 2 runs the full version). Watch for three kernel-specific details: `module!` instead of `module_init()` and `module_exit()` (the C macros that register a module's load and unload functions), fallible allocation with GFP flags, and `Drop` as the exit function, which runs when the module is unloaded (for example by the `rmmod` command).

**Animation: Loading and unloading rust_minimal**
1. module! generates the module's init and exit glue and its metadata (name, license, authors). On load, the kernel calls into the generated init, which calls RustMinimal::init.
2. KVec is the kernel's vector. Every growth takes allocation flags (GFP_KERNEL may sleep) and returns a Result, because a kernel allocation can fail and must not abort the machine.
3. Each ? either unwraps Ok and continues or returns the error to the caller. On success all three values are in place.
4. Ok(RustMinimal) hands the module state to the kernel. It lives until the module is unloaded.
5. Suppose instead the allocation for 200 failed. The third ? returns Err(ENOMEM); the local KVec is dropped (freeing its buffer) and the load fails with -12. No exit code is needed for the half-built state.
6. Back on the success path, rmmod drops the module state. Drop is the exit function: it runs exactly once, and the KVec frees its buffer afterwards automatically.

`module!` is the first place in this course where C calls Rust. When a module is loaded, the kernel calls a C-ABI function (one using the C calling convention) named `init_module` that the `.ko` provides, and `cleanup_module` when it is unloaded. The macro generates both, plus a `static` slot for the module state.

`__init` builds `RustMinimal` *in place* in that static through pin-init (lesson 6) and turns an `Err` into a negative errno with `to_errno()` (lesson 3). `__exit` drops the value in the slot, which is what runs your `Drop`. For a module built into the kernel image, the macro instead places a pointer to its init function in an initcall section that the kernel runs at boot.

```
// Generated by module! for a loadable module (trimmed).
static mut __MOD: MaybeUninit<RustMinimal> = MaybeUninit::uninit();

#[no_mangle]
#[link_section = ".init.text"]
pub unsafe extern "C" fn init_module() -> c_int {
    // SAFETY: called exactly once by the C side via its unique name.
    unsafe { __init() }
}

#[no_mangle]
#[link_section = ".exit.text"]
pub extern "C" fn cleanup_module() {
    // SAFETY: called once, and only after init_module returned 0.
    unsafe { __exit() }
}

unsafe fn __init() -> c_int {
    let initer = <RustMinimal as InPlaceModule>::init(this_module());
    match unsafe { pin_init::raw_try_init(__MOD.as_mut_ptr(), initer) } {
        Ok(_) => 0,
        Err(e) => e.to_errno(),
    }
}

unsafe fn __exit() {
    // Invokes drop() on __MOD: this is where RustMinimal::drop runs.
    unsafe { __MOD.assume_init_drop() };
}
```
*Trimmed from the quote! template in rust/macros/module.rs. The real output wraps these items in two nested private modules so nothing else can call them, which is what the SAFETY comments rely on.*

> **warn:** Misconception: "Rust drivers do not need cleanup code." They need exactly as much cleanup as C drivers. The difference is that it lives once in a `Drop` impl (yours or an abstraction's) and runs on every path automatically, including early returns from `?`.

**Quiz:** You are writing a Rust driver and need a C function from a subsystem that has no Rust abstraction yet. What does kernel policy expect?
A. Call it through `bindings::` inside an `unsafe` block in the driver, with a SAFETY comment
B. Add (or extend) a safe abstraction for it in the subsystem's Rust code, and use that from the driver
C. Rewrite the C function in Rust inside the driver so no FFI is needed
D. Use `extern "C"` to declare the function by hand in the driver

*Answer:* B. Add (or extend) a safe abstraction for it in the subsystem's Rust code, and use that from the driver. The general-information doc says leaf modules such as drivers should not use the C bindings directly; subsystems provide as-safe-as-possible abstractions. Declaring the symbol yourself is the same forbidden shortcut with less checking. Duplicating the C logic would create a second implementation to maintain.

**Quiz:** A colleague's build fails: `bindings::spin_lock` does not exist even though `spin_lock()` is used all over the C code. Most likely cause?
A. The bindings crate only includes headers listed in `rust/helpers/`
B. Rust code may not take spinlocks
C. `spin_lock` is a macro or inline function in C, so bindgen emits no callable symbol; a `rust/helpers/` wrapper is needed
D. bindgen only runs when `CLIPPY=1` is set

*Answer:* C. `spin_lock` is a macro or inline function in C, so bindgen emits no callable symbol; a `rust/helpers/` wrapper is needed. bindgen generates declarations for real functions and types it finds in the headers included from `rust/bindings/bindings_helper.h`. For C inline functions and non-trivial macros the docs say to add a small wrapper to `rust/helpers/`, exactly like `rust_helper_mutex_lock`.

## Lesson 2: Build, load and test a Rust module

Reading `rust_minimal` is one thing; running it is another. The tiny goal of this lesson: get the line `Rust minimal sample (init)` into a kernel log, then make a test fail on purpose and read what the kernel reports.

A note on what you see here: the build and boot commands below come from the kernel's own documentation. No build log or `dmesg` output is invented. The only output shown is either quoted from the kernel docs (and labelled so) or produced by a real userspace Rust program.

First, the toolchain. Building kernel Rust needs `rustc`, the Rust standard library *source* (the build cross-compiles `core` for the kernel target), `bindgen`, and libclang, which bindgen uses to parse C headers. `LLVM=1` tells the kernel build to use the Clang and LLVM tools instead of GCC; the Quick Start calls this the best supported setup and GCC "very experimental".

`make LLVM=1 rustavailable` runs the same check Kconfig (the kernel's configuration system) uses to decide `RUST_IS_AVAILABLE`, and if the answer is no, it says why. Until it passes, `CONFIG_RUST` ("Rust support" under General setup) does not even appear in the menu.

**Animation: From source tree to a loaded Rust module**
1. Step 1: rustavailable checks rustc, the Rust library source, bindgen and libclang. If any is missing or unsuitable it prints the reason, and CONFIG_RUST stays hidden.
2. Step 2: enable Rust support, then Kernel hacking, Sample kernel code, Rust samples, and set the minimal sample to m so it is built as a loadable module.
3. Step 3: one make builds the kernel image, generates the bindings with bindgen, compiles the kernel crate and the sample, and links rust_minimal.ko.
4. Step 4: boot that kernel somewhere disposable. virtme-ng (the vng command) boots a freshly built kernel in QEMU (a machine emulator that runs it as a virtual machine) over a copy-on-write view of your own filesystem, so a crash costs nothing.
5. Step 5: inside the guest, insmod runs the generated init_module; the pr_info! lines go to the kernel log, which dmesg prints. rmmod runs cleanup_module and so the Drop impl.

```
# 1. Can this toolchain build kernel Rust? (explains why not)
make LLVM=1 rustavailable

# 2. Configure: start from a default config, then switch on
#    Rust, the samples menu, and rust_minimal as a module
make LLVM=1 defconfig
scripts/config -e RUST -e SAMPLES -e SAMPLES_RUST -m SAMPLE_RUST_MINIMAL
make LLVM=1 olddefconfig
scripts/config -s RUST        # y if Rust support survived

# 3. Build
make LLVM=1 -j"$(nproc)"

# 4. Developer extras
make LLVM=1 rust-analyzer     # rust-project.json for your editor
make LLVM=1 rustdoc           # HTML docs for the kernel crate

# 5. In the booted test kernel: load, read the log, unload
sudo insmod samples/rust/rust_minimal.ko test_parameter=5
sudo dmesg | tail
sudo rmmod rust_minimal

# Alternative to 2, 3 and booting: virtme-ng makes a minimal
# config plus these items, builds, and boots it in QEMU
vng --kconfig LLVM=1 --configitem CONFIG_RUST=y \
    --configitem CONFIG_SAMPLES=y --configitem CONFIG_SAMPLES_RUST=y \
    --configitem CONFIG_SAMPLE_RUST_MINIMAL=m
vng --build LLVM=1
vng
```
*Commands as documented. Steps 1 to 4 follow the Rust Quick Start and general-information docs (which use menuconfig; scripts/config is the kernel's .config editor); vng follows the virtme-ng README. olddefconfig silently turns RUST off if a dependency fails (RANDSTRUCT enabled, for example), hence the check.*

**Predict:** Built with `SAMPLE_RUST_MINIMAL=m` and loaded with `insmod rust_minimal.ko test_parameter=5`, the full sample's `init` prints four lines before the numbers are pushed. Its second line is `pr_info!("Am I built-in? {}\n", !cfg!(MODULE))`. What do the four lines say?

*Answer:* Read straight from the source (not a captured log):

1. `Rust minimal sample (init)`
2. `Am I built-in? false`: the build sets the `MODULE` cfg for code compiled into a `.ko`, so `!cfg!(MODULE)` is false. Built with `=y` instead, it prints true.
3. `test_parameter: 5`: the `params:` section of `module!` declared it with default 1; the insmod argument overrides that.
4. `test_bool_parameter: false`: not given on the command line, so its default.

The printing happens at load time; on `rmmod` the `Drop` impl prints the numbers and the exit line.

**Testing.** The kernel's Rust testing doc covers these kinds of tests:

- **KUnit tests.** KUnit is the kernel's in-kernel unit test framework. Every example in a `///` doc comment of the `kernel` crate is compiled into a KUnit test case (a *doctest*), and modules marked `#[kunit_tests(suite_name)]` turn their `#[test]` functions into KUnit cases too (the doc lists these `#[test]` tests as a separate kind).
- **`make LLVM=1 rusttest`.** Host-side tests that run in userspace on the build machine; today mostly for the `macros` crate's examples. They need the kernel `.config`.
- **kselftests** in `tools/testing/selftests/rust`, run on a booted kernel built from the same tree.

Doctests need `CONFIG_KUNIT` and `CONFIG_RUST_KERNEL_DOCTESTS`. Inside them `assert!` and `assert_eq!` report to KUnit instead of panicking, and examples should use `?` rather than `unwrap()`, because they are meant to read like real kernel code.

```
/// Sums two numbers.
///
/// ```
/// assert_eq!(mymod::f(10, 20), 30);
/// ```
pub fn f(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(CONFIG_RUST_MYMOD_KUNIT_TEST)]
#[kunit_tests(rust_kernel_mymod)]
mod tests {
    use super::*;

    #[test]
    fn test_f() {
        assert_eq!(f(10, 20), 30);
    }
}

// Run every Rust KUnit test (from Documentation/rust/testing.rst):
// ./tools/testing/kunit/kunit.py run --make_options LLVM=1 \
//     --arch x86_64 --kconfig_add CONFIG_RUST=y
```
*Both test styles, from Documentation/rust/testing.rst. kunit.py builds a kernel with the tests enabled, runs it for the chosen architecture, and parses the results. Each #[kunit_tests] suite should be guarded by its own option in rust/kernel/Kconfig.test.*

**Animation: How a doc example becomes a kernel test**
1. In userspace, rustdoc collects and runs doc examples. For the kernel the same examples are collected but turned into KUnit test cases, so they run against a real kernel.
2. All doctests of the kernel crate form one suite, rust_doctests_kernel. Each case is named after its file and position, such as rust_doctest_kernel_types_rs_2.
3. The suite is compiled into the test kernel and runs when KUnit runs. Results go to the kernel log in KTAP, a line-based test result format: ok N name or not ok N name.
4. Before each result KUnit prints a location line with the original file and line of the example, not the generated file, so a failure points straight at the doc comment you wrote.

```
/// Number of 4096-byte pages needed to hold `bytes` bytes.
///
/// ```
/// assert_eq!(pages::pages_for(0), 0);
/// assert_eq!(pages::pages_for(4096), 1);
/// assert_eq!(pages::pages_for(4097), 2);
/// ```
pub fn pages_for(bytes: usize) -> usize {
    bytes.div_ceil(4096)
}
```
*A doctest is ordinary Rust test machinery, so the loop can be felt on any machine. This userspace crate (src/lib.rs of a crate named pages) was run with cargo test --doc and Rust 1.90.*

Output with the correct body:

```
test src/lib.rs - pages_for (line 3) ... ok
test result: ok. 1 passed; 0 failed
```

Now introduce a bug: change the body to `bytes / 4096`, forgetting to round up. The same command prints (trimmed):

```
test src/lib.rs - pages_for (line 3) ... FAILED
assertion `left == right` failed
  left: 1
 right: 2
```

Read it as: the example at line 3 of the file failed, and the assertion got 1 where the doc promised 2. 4097 bytes need two pages; integer division says one. In the kernel, the same doc example would be a KUnit case instead, as the next block shows.

In the kernel the failure reads differently, because assertions go to KUnit. The testing doc shows a `#[test]` function `test_g` whose call `g()?` failed:

```
# test_g: ASSERTION FAILED at rust/kernel/lib.rs:335
Expected is_test_result_ok(test_g()) to be true, but is false
not ok 1 test_g
not ok 1 rust_kernel_mymod
```

Read it bottom up: the suite failed because case `test_g` failed, and that case failed because the test returned an `Err` (the `?` propagated it), which the harness checks with `is_test_result_ok`. One documented limit: KUnit cannot catch assertions in other tasks, so an assertion that fails on, say, a work item thread is only printed to the log.

> **warn:** Misconception: "an `assert!` in a kernel doctest panics the kernel." In doctests and `#[kunit_tests]` modules the assert macros are replaced with versions that report to KUnit and do not panic. That is also why tests should use `?` instead of `unwrap()`: an `unwrap()` on `Err` is a real panic, and the kernel's panic handler calls `BUG()`, which reports a fatal kernel error (more in lesson 3).

**Quiz:** `CONFIG_RUST` does not appear anywhere in `make LLVM=1 menuconfig`, although `rustc` is installed. What is the right first step?
A. Add `CONFIG_RUST=y` to `.config` by hand and rebuild
B. Rebuild the kernel with GCC instead of LLVM
C. Enable `SAMPLES_RUST` first, which makes `CONFIG_RUST` visible
D. Run `make LLVM=1 rustavailable`, which runs Kconfig's availability check and prints what is missing

*Answer:* D. Run `make LLVM=1 rustavailable`, which runs Kconfig's availability check and prints what is missing. The option is shown only when RUST_IS_AVAILABLE is true. Editing .config by hand does not help: the next olddefconfig drops an option whose dependencies fail. GCC support is very experimental, and SAMPLES_RUST itself depends on RUST. rustavailable explains the failure, for example a missing rust-src component or a bindgen that cannot find libclang.

**Quiz:** A KUnit run shows `# rust_doctest_kernel_types_rs_2.location: rust/kernel/types.rs:150` followed by `not ok 59 rust_doctest_kernel_types_rs_2`. Where do you look?
A. At the doc comment example that starts at line 150 of rust/kernel/types.rs
B. At line 150 of the generated test file, which holds the 59th test
C. At the third function defined in types.rs, since the suffix _2 counts functions
D. At KUnit itself: doctests cannot fail unless the test harness is broken

*Answer:* A. At the doc comment example that starts at line 150 of rust/kernel/types.rs. The location line exists exactly so that failures map to the original source file and line rather than the generated code. The suffix counts doc examples within the file, and 59 is only the case's position in the suite.

## Lesson 3: From -ENOMEM and ERR_PTR to Result

C kernel functions report failure in two encodings. Functions returning `int` return 0 (or a non-negative value) on success and a **negative errno** on failure: `-ENOMEM` (out of memory) is -12, `-EINVAL` (invalid argument) is -22. Functions returning a pointer cannot spare a separate error value, so [include/linux/err.h](https://github.com/torvalds/linux/blob/master/include/linux/err.h) packs the errno *into* the pointer with `ERR_PTR()` and lets the caller test it with `IS_ERR()`.

Both encodings share a weakness: nothing forces the caller to check. Dereference an unchecked `ERR_PTR(-ENOMEM)` and you fault at address 0xfffffffffffffff4. That is -12 read as an unsigned 64-bit number: two's complement stores -12 as $2^{64} - 12$, and since 0xf4 is 244, which is 256 minus 12, the bytes are 0xff everywhere except the last one, 0xf4.

$$
\texttt{IS}\_\texttt{ERR}(p) \text{ is true when } (\text{unsigned long})\,p \ge (\text{unsigned long})(-4095)
$$
*4095 is MAX_ERRNO, the largest error code the kernel allows. On a 64-bit kernel, -4095 cast to unsigned is 2^64 minus 4095, which is 0xfffffffffffff001, so exactly the top 4095 pointer values are reserved for errors.*

**Animation: Which 64-bit pointer values does IS_ERR() treat as errors?**
1. Seven values a C function returning `void *` might hand back. ptr is a normal kernel address such as 0xffff888012345000. The others are small negative numbers cast to pointers by ERR_PTR().
2. As unsigned 64-bit values, -1 is 0xffffffffffffffff and -4095 is 0xfffffffffffff001. IS_ERR(p) is true when p is at or above that threshold: the top 4095 addresses, which never hold a real object.
3. -4096 is 0xfffffffffffff000, one below the threshold, so it is not an error pointer. ERR_PTR(-ENOMEM) is 0xfffffffffffffff4 and ERR_PTR(-EINVAL) is 0xffffffffffffffea, both inside the range.
4. NULL and normal addresses are below the threshold. Note that NULL is *not* an error pointer: some C APIs return NULL, some ERR_PTR, some either, and the caller must know which.
5. Rust's from_err_ptr() performs this check once: error pointers become Err(Error), while NULL and real pointers come back as Ok(ptr). The abstraction then turns Ok(ptr) into a typed reference or owner.

The Rust side models a kernel error as `pub struct Error(NonZeroI32)` (`NonZeroI32` is a 32-bit signed integer type from `core` that can never hold 0) with a documented invariant: the value is in $[-4095, -1]$. Three small functions in `rust/kernel/error.rs` cross the boundary:

- `to_result(c_int) -> Result`: negative becomes `Err`, anything else `Ok(())`.
- `from_err_ptr(*mut T) -> Result<*mut T>`: the `IS_ERR` check, done once.
- `from_result(closure) -> T`: the reverse direction, for Rust functions called *by* C that must return an int: `Ok(v)` becomes `v`, `Err(e)` becomes `e.to_errno()`.

**Animation: to_result() on four C return values**
1. A C call returned 0. Not negative, so the result is Ok(()). This is the common success case for kernel functions returning int.
2. A C call returned 5 (say, a count). Still Ok(()). to_result keeps only success or failure; the 5 is gone, so it is the wrong helper for functions that return useful positive values.
3. A C call returned -12. It is in range [-4095, -1], so try_from_errno wraps it in Error, whose invariant is a valid negative errno.
4. A buggy C path returned -4096, outside the errno range. Error cannot hold it, so from_errno logs a warning (message shortened here) and substitutes EINVAL instead of building an invalid Error.

**Predict:** `Result<(), Error>` is an enum with an `Ok(())` variant and an `Err(Error)` variant. How many bytes does it take, compared with a C `int` (4 bytes)?

*Answer:* **4 bytes, the same as `int`.** Because `Error` wraps `NonZeroI32`, the value 0 can never be a valid `Error`, so the compiler uses 0 to represent `Ok(())`. Measured with `size_of` (rustc, a 64-bit target): `Result<(), Error>` is 4 bytes, `Option<Error>` is 4 bytes, and `Result<i32, Error>` is 8 bytes because it needs a separate tag.

So the type-safe version costs nothing in size for the most common kernel return type.

Inside Rust, `?` propagates errors and converts them with `From`, the standard conversion trait: implementing `From<A>` for `B` says how to turn an `A` into a `B`. The kernel defines the conversions in `error.rs`: an `AllocError` (a failed allocation) becomes `ENOMEM`, a `TryFromIntError` (an integer that does not fit the target type) or `Utf8Error` (bytes that are not valid UTF-8 text) becomes `EINVAL`. That is why `numbers.push(72, GFP_KERNEL)?` in a function returning `Result` just works.

The doc comment on `kernel::error::Result` also lays out the policy for the escape hatches: `unwrap()` and `expect()` are *heavily discouraged* because a panic may destabilize or break the system, like C's `BUG()`. `BUG()` is the C macro for "this must never happen": it reports a fatal kernel error (an oops, with registers and a stack trace) and kills the current task, or the whole machine if the kernel is configured to panic on an oops. The kernel's panic handler prints the message with `pr_emerg!` (print at the emergency log level) and then calls `BUG()`.

> **warn:** `to_result` is not a general converter. For a C function that returns a byte count or an index on success, use the raw value: check `< 0` yourself or write a small wrapper that returns `Result<usize>`. Otherwise the success value silently disappears.

**Quiz:** A C helper returns the number of bytes copied (>= 0) or a negative errno. An abstraction wraps it as `to_result(unsafe { bindings::copy_thing(...) })?; Ok(len)` where `len` is the requested length. What is wrong?
A. Nothing; `to_result` returns the byte count inside `Ok`
B. `to_result` panics on positive inputs
C. Short copies are reported as full copies: `to_result` maps every non-negative value to `Ok(())`, so the real count is discarded
D. The `?` operator cannot be used on a `Result` returned by `to_result`

*Answer:* C. Short copies are reported as full copies: `to_result` maps every non-negative value to `Ok(())`, so the real count is discarded. `to_result` only distinguishes negative from non-negative. A partial copy of 3 out of 8 bytes returns 3, which becomes `Ok(())`, and the code then claims 8 bytes. Keep the raw return value and convert it to `Result<usize>` by hand.

**Quiz:** Rust code calls `from_err_ptr(p)` where the C function returned NULL. What comes back?
A. `Err(ENOMEM)`, because NULL means allocation failed
B. `Ok(null pointer)`, because NULL is below the IS_ERR threshold and is not an error pointer
C. `Err(EINVAL)`, because NULL is outside the errno range
D. A panic, because the abstraction dereferences the pointer

*Answer:* B. `Ok(null pointer)`, because NULL is below the IS_ERR threshold and is not an error pointer. IS_ERR only covers the top 4095 addresses. NULL is 0, so `from_err_ptr` returns `Ok(ptr)` with a null pointer, exactly as its doc comment says. The abstraction must still handle NULL separately if the C API can return it.

## Lesson 4: Locks and refcounts as types: Guard, Opaque and Arc

In C, a `struct mutex` sits next to the data it protects and a comment says which fields it covers. The compiler does not know about that relationship, so it accepts both touching the data without the lock and returning on an error path while still holding it.

The kernel's Rust `Lock<T, B>` (in `rust/kernel/sync/lock.rs`) changes the shape: the lock *contains* the data `T`, and the only way to reach `T` is through a `Guard` returned by `lock()`. `B` is a **backend**, an `unsafe trait` implemented once per C primitive: `MutexBackend` calls `mutex_lock`/`mutex_unlock`, `SpinLockBackend` calls the spinlock functions. `Mutex<T>` is just `Lock<T, MutexBackend>`.

```
use kernel::sync::Mutex;

struct Example {
    a: u32,
    b: u32,
}

fn example(m: &Mutex<Example>) {
    let mut guard = m.lock();
    guard.a += 10;
    guard.b += 20;
} // guard dropped here: mutex_unlock()
```
*From the doc comment on kernel::sync::Mutex: interior mutability through a shared reference, unlocked by Drop.*

**Animation: Three ways out of a locked region, one unlock each**
1. Illustrative function in the style of the kernel samples; r reads user memory (lesson 8). m.lock() calls mutex_lock() on the C struct mutex and returns a Guard. The Counter is reachable only through g.
2. Path 1: reading from user memory fails with EFAULT (bad address). ? returns early. Leaving the function drops g, and Guard::drop calls mutex_unlock(). In C this is the classic forgotten goto out_unlock.
3. Path 2: value is 4294967290 and delta is 10. The sum passes the u32 maximum 4294967295, so checked_add returns None and ok_or turns that into EOVERFLOW (value too large); ? returns. Same automatic unlock.
4. Path 3: value is 7 and delta is 10. The write goes through the guard (DerefMut), then Ok(()) is returned and g is dropped: one unlock again.

**Animation: What Mutex<T> does on the C side**
1. Creation: new_mutex!(value) builds an initializer; when it runs in place it calls __mutex_init() with a name and a static lock class key for lockdep.
2. lock(): the backend calls mutex_lock(), which may sleep. The returned Guard first asserts with lockdep that the lock is held.
3. While the guard lives, Deref and DerefMut hand out references to the data inside an UnsafeCell. No C call is involved.
4. Dropping the guard (end of scope, ?, or an explicit drop(g)) calls mutex_unlock(). There is no unlock method to forget or to call twice.
5. try_lock(): mutex_trylock() returns 0 when the lock is busy, and the Rust side turns that into None, so there is no guard and no access.

Two more pieces make this sound.

**Opaque.** The C `struct mutex` is stored as `Opaque<bindings::mutex>`. Rust normally assumes a value behind `&T` does not change and that `&mut T` is unique. C code can change a mutex at any time, so `Opaque<T>` switches those assumptions off. Inside is an `UnsafeCell<MaybeUninit<T>>` (`MaybeUninit` marks memory that may not hold a valid value yet) plus a `PhantomPinned` marker, so once an `Opaque` is pinned (the kernel builds it in place, already pinned) it stays at one address, because C code keeps pointers into it. For example, tasks waiting for a mutex sit on a list whose head lives inside the mutex; lesson 6 explains how Rust builds such values without moving them. The docs require `Opaque` for every value the C side can access.

**Send and Sync.** `Lock<T, B>` is `Sync` (shareable across threads) when `T: Send` (safe to move to another thread), because the lock hands `&mut T` to one thread at a time. The `Guard` holds a `NotThreadSafe` marker, so it cannot be sent to another thread. That encodes a C rule from `mutex_types.h`: only the owner can unlock the mutex.

**Which lock?** All three kernel locks are `Lock<T, B>` with a different backend, so every Guard rule above applies unchanged. What differs is where you may use them.

- `Mutex<T>` calls `mutex_lock()`, which may sleep while it waits. Use it only in process context (code running for a task that is allowed to sleep), never in an interrupt handler or while holding a spinlock.
- `SpinLock<T>` calls `spin_lock()`: waiters spin, and the holder must not sleep. Use it for short critical sections or code that cannot sleep.
- `SpinLockIrq<T>` calls `spin_lock_irq_disable()`, which also keeps interrupts off on this CPU while any such guard exists (the last guard dropped turns them back on). You need it when an interrupt handler touches the same data: otherwise the handler can interrupt the lock holder on the same CPU and spin forever on a lock that will never be released.

**Animation: Arc<T>: one refcount_t in front of the data**
1. Arc::new(x, GFP_KERNEL) allocates ArcInner { refcount, data } and sets the C refcount_t to 1.
2. clone() calls refcount_inc(). No new allocation: both handles point to the same ArcInner.
3. Another clone, for example handed to a work item (a function queued to run later on a kernel worker thread) on another CPU.
4. Two handles are dropped. Each drop calls dec_and_test(), which reports false while the count stays above zero.
5. The last drop sees the count hit 0: dec_and_test() returns true, T is dropped in place and the memory is freed. Exactly one handle performs the free.

Kernel `Arc<T>` points to `ArcInner { refcount: Refcount, data: T }`, and `Refcount` wraps the C `refcount_t`. The C type **saturates**: on overflow it parks at 0xc0000000 (-1073741824 as signed) and stays there, leaking the object instead of wrapping around to a small count and freeing it while still in use. Rust inherits that protection for free by reusing the C primitive instead of a plain atomic integer.

Why that value? The header defines it as `INT_MIN / 2`. Read as an unsigned 32-bit number, it sits halfway between `INT_MAX` (0x7fffffff, where overflow begins) and the wrap back to 0, leaving 0x40000000 steps of margin on each side. Threads racing to increment or decrement a saturated count therefore stay inside the saturated range instead of drifting back to a small count.

> **key:** The pattern is always the same: an `unsafe` C protocol (lock and unlock, get and put, register and unregister) becomes a value whose constructor does the first half and whose `Drop` does the second. The type system then tracks the protocol for every caller.

**Quiz:** Why does the kernel make `Guard` impossible to send to another thread?
A. Moving the guard would copy the protected data and break the lock
B. A kernel mutex must be unlocked by the task that locked it, and the guard's drop is that unlock
C. Guards are allocated on the stack, and stacks cannot be shared
D. Sending would require the data `T` to be `Copy`

*Answer:* B. A kernel mutex must be unlocked by the task that locked it, and the guard's drop is that unlock. Dropping a Guard calls `mutex_unlock()`. If the guard could cross to another thread, the unlock would run there, violating the C rule that only the owner may unlock. The `NotThreadSafe` marker makes the compiler reject that.

**Quiz:** In C, a driver function takes a spinlock, calls a helper that returns an error, and returns early without unlocking. Which part of the Rust version prevents the equivalent bug?
A. The borrow checker forbids early returns while a lock is held
B. lockdep runs at compile time in Rust
C. The guard returned by `lock()` is dropped on every exit path, and its `Drop` calls the backend's unlock
D. Rust spinlocks are released automatically by the scheduler

*Answer:* C. The guard returned by `lock()` is dropped on every exit path, and its `Drop` calls the backend's unlock. Early returns are allowed; they simply run destructors for live locals. `Guard::drop` calls `B::unlock`. lockdep still runs at runtime as in C; the Guard constructor even asserts the lock is held.

**Quiz:** A driver's interrupt handler appends to a buffer that ordinary process-context code also reads. Which lock should protect the buffer?
A. `Mutex<T>`, because the reader runs in process context
B. `SpinLock<T>`, because interrupt handlers must not sleep
C. No lock: the handler and the reader never run at the same time
D. `SpinLockIrq<T>`, so the reader's critical section cannot be interrupted by the handler on the same CPU

*Answer:* D. `SpinLockIrq<T>`, so the reader's critical section cannot be interrupted by the handler on the same CPU. A mutex may sleep, which an interrupt handler must never do. A plain spinlock is not enough either: if the handler fires on the CPU that holds it, the handler spins on a lock whose holder cannot run again until the handler returns. Disabling local interrupts while the guard lives removes that case; other CPUs simply spin until the holder is done.

## Lesson 5: Objects the C side owns: ARef, AlwaysRefCounted and RCU

A tiny example: your driver's `open()` wants to remember *which device* the file belongs to, and use it again when the file is read hours later. The device is a C `struct device`. C allocated it, C frees it, and it already carries its own reference count. C code follows a get and put rule: `get_device()` adds a reference before you keep a pointer, and `put_device()` drops it when you are done; forget the put and the object leaks, call it twice and it is freed while still in use.

`Arc<T>` from lesson 4 cannot help: `Arc::new` allocates a new object with its *own* count in front of it. You need a handle that uses the count the C object already has. Most of what drivers touch works like this: tasks, files, devices, namespaces.

The kernel crate splits this into a trait and a pointer, in `rust/kernel/sync/aref.rs`:

- `unsafe trait AlwaysRefCounted` has `inc_ref(&self)` and `unsafe fn dec_ref(obj: NonNull<Self>)`. Implementing it is a promise (hence `unsafe trait`): an increment keeps the object alive until the matching decrement, and *every* instance of the type is refcounted.
- `ARef<T>` is an owned handle that holds exactly one increment. `ARef::from(&T)` and `clone()` call `inc_ref`; dropping calls `dec_ref`. It dereferences to `&T`.

The Rust type for the C object is a thin wrapper: `Task` is `#[repr(transparent)]` (same layout as its one field) over `Opaque<bindings::task_struct>`, so a `&Task` is just a pointer to the C `task_struct`, the kernel's per-thread descriptor.

```
// rust/kernel/task.rs
unsafe impl AlwaysRefCounted for Task {
    fn inc_ref(&self) {
        // SAFETY: a shared reference means the refcount is nonzero.
        unsafe { bindings::get_task_struct(self.as_ptr()) };
    }
    unsafe fn dec_ref(obj: NonNull<Self>) {
        // SAFETY: the caller owns an increment.
        unsafe { bindings::put_task_struct(obj.cast().as_ptr()) }
    }
}

// rust/kernel/device.rs: same shape over get_device/put_device
unsafe impl AlwaysRefCounted for Device { /* ... */ }

// rust/kernel/sync/aref.rs
impl<T: AlwaysRefCounted> From<&T> for ARef<T> {
    fn from(b: &T) -> Self {
        b.inc_ref();
        // SAFETY: we just incremented the refcount above.
        unsafe { Self::from_raw(NonNull::from(b)) }
    }
}
impl<T: AlwaysRefCounted> Drop for ARef<T> {
    fn drop(&mut self) {
        // SAFETY: the ARef owns the reference we decrement.
        unsafe { T::dec_ref(self.ptr) };
    }
}
```
*Excerpts, comments shortened. Each C get and put pair is written once, in an unsafe impl reviewers check; every user then gets the protocol from the types.*

**Animation: Keeping a task past the call that lent it to you**
1. The State struct is the example from the Task docs. current!() gives a borrowed &CurrentTask for the running thread. Borrowing costs nothing: the task's usage count is unchanged (call it n).
2. ARef::from calls inc_ref, which calls get_task_struct. The ARef now owns one increment, so the task_struct cannot be freed while State exists, even after the thread exits.
3. The borrowed &CurrentTask could not be stored in State: its lifetime ends with this scope, and the compiler rejects a field that outlives it. The ARef has no lifetime parameter, so it can.
4. Later, possibly on another thread, the ARef derefs to &Task. ARef<Task> is Send because Task is Send and Sync, so it may cross threads.
5. When the State is dropped, ARef::drop calls dec_ref, that is put_task_struct. Exactly one put for the one get, on every path.

The same dance in a userspace model, run with rustc 1.90. A `Cell<u32>` stands in for the task's usage count and the two functions just print instead of calling C:

```
fn remember(t: &Task) -> State {        // borrowed for this call only
    State { creator: ARef::from(t) }    // keep it past the call
}
// main: usage starts at 1 (the C side's own reference)
```

Output:

```
get_task_struct  usage=2
stored creator pid=42
put_task_struct  usage=1
final usage=1
```

The real sample in lesson 8 does exactly this: its `open()` stores `dev: ARef<Device>` built with `ARef::from(misc.device())`, so each open file keeps the device alive.

**Quiz:** A callback receives `t: &Task`. You want a work item to log that task's pid a few seconds later. What do you store in the work item?
A. `ARef::from(t)`: it takes a reference with get_task_struct and drops it with put_task_struct when the work item is dropped
B. `t` itself, as a `&'static Task` obtained with `core::mem::transmute`
C. `Arc::new(t)`, which shares the task between the callback and the work item
D. A bitwise copy of the C `task_struct`

*Answer:* A. `ARef::from(t)`: it takes a reference with get_task_struct and drops it with put_task_struct when the work item is dropped. Only the ARef owns an increment of the task's real count. The transmuted reference compiles but nothing keeps the task alive: a use-after-free waiting to happen. `Arc::new(t)` would allocate a new object holding a borrowed `&Task` whose lifetime still ends with the callback, so it does not extend anything. Copying a task_struct copies pointers it does not own.

Some kernel data is not refcounted on every access, because touching a shared counter from every CPU on every read is too slow. **RCU** (read-copy-update) splits an update into two phases. *Removal*: the writer replaces the pointer to the old version with a pointer to a new one; readers see either the old or the new version, never a mix. *Reclamation*: the writer frees the old version only after a **grace period**, the time until every reader that might still hold the old pointer has finished.

Readers mark their region with `rcu_read_lock()` and `rcu_read_unlock()`, which are very cheap, and must not block in between. Readers that start after the removal can only find the new version, so only readers already inside need to be waited for.

**Animation: One RCU update: remove, wait for old readers, reclaim**
1. Reader 1 enters a read-side critical section at step 0 and follows the global pointer to the old version.
2. At step 2 the writer publishes a pointer to a new version (rcu_assign_pointer in C). That is the removal phase: from now on the old version is unreachable for newcomers.
3. Reader 2 starts at step 4, after the publish, so it can only find the new version. The writer does not need to wait for it.
4. synchronize_rcu() blocks the writer for a grace period: until every reader that was inside at step 3, here Reader 1, has left. Reader 1 leaves at step 6.
5. Reclamation: now no reader can hold the old pointer, so the writer frees it at step 6, while Reader 2 is still happily reading the new version.

The C rule "do not use an RCU-protected pointer after `rcu_read_unlock()`" is exactly the kind of rule lifetimes can carry. In `rust/kernel/sync/rcu.rs`, `rcu::read_lock()` returns a `Guard` whose constructor calls `rcu_read_lock()` and whose `Drop` calls `rcu_read_unlock()`. Like the lock guard, it holds a `NotThreadSafe` marker, because being inside a read-side section is a property of the current thread and CPU.

APIs that hand out RCU-protected data then *borrow the guard*. `Revocable` (used for device resources in lesson 9) has

`fn try_access_with_guard<'a>(&'a self, _guard: &'a rcu::Guard) -> Option<&'a T>`

The returned `&'a T` lives no longer than the borrow of the guard, so the reference cannot outlive the critical section.

```
fn add_two(v: &Revocable<Example>) -> Option<u32> {
    let guard = rcu::read_lock();
    let e = v.try_access_with_guard(&guard)?;
    Some(e.a + e.b)
}   // guard dropped here: rcu_read_unlock()

fn leak(v: &Revocable<Example>) -> u32 {
    let guard = rcu::read_lock();
    let e = v.try_access_with_guard(&guard).unwrap();
    drop(guard);            // leave the read-side critical section
    e.a                     // ...then use the reference
}

// rustc 1.90 on a userspace mock with the same signatures:
// error[E0505]: cannot move out of `guard` because it is borrowed
//   |     let e = v.try_access_with_guard(&guard).unwrap();
//   |                                     ------ borrow of `guard` occurs here
//   |     drop(guard);
//   |          ^^^^^ move out of `guard` occurs here
//   |     e.a
//   |     --- borrow later used here
```
*add_two is the doc example from rust/kernel/revocable.rs. leak is the bug C would accept; the error is real compiler output from a userspace mock with the same function signatures (trimmed to the key lines).*

> **key:** Two ways to use an object you did not allocate: hold an `ARef<T>` when you need it to stay alive *across time* (stored in a struct, sent to another thread), or borrow it under an `rcu::Guard` when you only need it *briefly* and the data is RCU-protected. The first costs a refcount increment; the second costs almost nothing but forbids sleeping until the guard is dropped.

**Quiz:** Inside the scope of an `rcu::Guard`, code calls `m.lock()` on a `Mutex`. What does the Rust compiler do?
A. Accepts it. Sleeping inside an RCU read-side section is illegal, but nothing in the types tracks it; that rule needs review or a tool like klint (lesson 10)
B. Rejects it, because the guard borrows the mutex
C. Rejects it, because `Guard` is not `Send`
D. Accepts it, and the RCU guard is released automatically before the mutex sleeps

*Answer:* A. Accepts it. Sleeping inside an RCU read-side section is illegal, but nothing in the types tracks it; that rule needs review or a tool like klint (lesson 10). The guard makes sure the RCU-protected *reference* does not outlive the section, but neither guard type knows about sleeping. Being `!Send` only stops the guard from moving to another thread. The kernel docs say it is illegal to block inside an RCU read-side critical section, and checking that is the job of runtime debugging or klint's atomic-context lint.

## Lesson 6: Pinning: building kernel objects where they will live

Rust moves values freely: returning from a function, pushing into a vector, or assigning to a field copies the bytes to a new address. That is fine for ordinary data and fatal for many kernel objects, which store pointers to *themselves* or are pointed to by others.

Two concrete C examples: `INIT_LIST_HEAD()` sets an empty `list_head`'s (the kernel's doubly linked list node) `next` and `prev` to its own address. With `CONFIG_DEBUG_MUTEXES` (the build option that adds mutex debugging checks), mutex initialization stores `lock->magic = lock` and later warns if `lock->magic != lock`. `lock.rs` therefore requires every `Lock` to be pinned, conservatively, even for backends that are not self-referential today.

**Animation: Moving a self-referential list head (simplified addresses)**
1. An empty C list_head after INIT_LIST_HEAD: next and prev both point to the head itself. Here the head lives at 0x1000, for example in a local variable built by a new() function.
2. Ordinary Rust returns the value from new() and moves it into its final home at 0x2000, say inside a KBox. A move is a bitwise copy, so the pointers are copied unchanged.
3. The old slot is reused or freed. The list at 0x2000 now points into memory it does not own; the next list_add writes there. Same story for struct mutex under CONFIG_DEBUG_MUTEXES, whose magic field stores the mutex's own address.
4. pin-init instead allocates the final slot first and runs the initializer there, so the self pointers are the final address. Pin then promises the value never moves until it is dropped.

**Pinning** is Rust's way to say "this value will not move again". A `Pin<KBox<T>>` lets you read `T` and hands out only `Pin<&mut T>`, never a plain `&mut T` you could pass to `mem::swap` (which exchanges two values, moving both), unless `T` is `Unpin` (has no pinning requirements). The pinning guarantee also covers the end of life: a pinned value must be dropped before its memory is freed or reused.

That creates a chicken-and-egg problem. Normal Rust initialization builds a value first and moves it to its final place afterwards, but a list head needs its final address *during* initialization. The kernel's answer is the **pin-init** library: initialize in place, through an initializer that receives the destination slot.

**Animation: In-place construction with pin_init! and KBox::pin_init**
1. Example::new() does not build an Example. It returns an initializer: a recipe that, given a slot address, writes a valid Example into it. Nothing is allocated yet.
2. KBox::pin_init allocates uninitialized memory for Example with GFP_KERNEL. If that fails, ? returns ENOMEM and the initializer never runs.
3. Field c uses a colon: an ordinary value written into the slot.
4. Field d uses <-: its own initializer runs with a pointer to slot.d, so __mutex_init() receives the mutex's final address, and the Inner data is written next to it.
5. All fields are initialized, so the box becomes Pin<KBox<Example>>. Example contains a pinned field, so it is not Unpin, and behind Pin safe code cannot obtain the &mut Example needed to move it.

The syntax rules, from the pin-init README:

- Mark the struct `#[pin_data]` and each structurally pinned field `#[pin]`. A structurally pinned field is one that stays pinned whenever the struct containing it is pinned.
- In `pin_init!`, write `field: value` for ordinary values and `field <- initializer` for fields constructed in place.
- Run the initializer with any smart pointer that supports it: `KBox::pin_init`, `Arc::pin_init`, or `stack_pin_init!` for a local.

If an initializer fails midway, the fields that were already initialized are dropped and the caller may free the slot, so a fallible constructor (`try_pin_init!`) cleans up correctly without a manual goto chain.

**Predict:** `Guard` implements `DerefMut` only when `T: Unpin`. For `Mutex<Data>` where `Data` contains `PhantomPinned`, what does `let mut g = m.lock(); let d = &mut *g;` do?

*Answer:* **It does not compile.** `PhantomPinned` is a zero-size marker whose only job is to make a type not `Unpin`. Without `DerefMut`, the only mutable access is `g.as_mut()`, which returns `Pin<&mut Data>`. A plain `&mut Data` would let safe code `mem::swap` the data out of the mutex, moving a value that promised never to move. The pin guarantee therefore extends through the lock to the data it protects.

> **tip:** When you see `<-` in kernel Rust, read it as "construct this field in place, at its final address". Anything containing a lock, a list head, a wait queue or a registration usually needs it.

**Quiz:** Which struct field must be declared with `#[pin]` and initialized with `<-`?
A. `count: u64`
B. `name: &'static CStr`
C. `state: Mutex<State>`
D. `buf: KVec<u8>` (the vector's heap buffer may be reallocated)

*Answer:* C. `state: Mutex<State>`. The `Mutex` wraps a C `struct mutex` that the kernel requires to stay at the address it was initialized at, so it is pinned and built in place with `new_mutex!`. A `KVec` may move its *buffer* on growth, but the KVec struct itself (pointer, length, capacity) can be moved freely.

**Quiz:** A developer writes `fn new() -> Mutex<u32>` that builds the mutex on the stack and returns it. Why does the kernel API not offer this?
A. Returning moves the value, so `__mutex_init` would have run at the old address and the C object would move afterwards
B. Kernel stacks are too small to hold a mutex
C. Mutexes can only be global statics in the kernel
D. Rust functions cannot return generic types in no_std

*Answer:* A. Returning moves the value, so `__mutex_init` would have run at the old address and the C object would move afterwards. Return by value is a move. The C mutex would be initialized at one address and used at another, breaking self pointers such as the debug `magic` field. `Mutex::new` therefore returns `impl PinInit<Self>` (an initializer, like the one `Example::new` returned), and the caller chooses where it lives before it is initialized.

## Lesson 7: Intrusive lists, work items and condition variables

A tiny scenario: a process hands your driver a buffer through an ioctl. Your driver should process it later on a kernel worker thread, and the calling thread should sleep until the result is ready. That needs three kernel tools: a **list** to queue pending items, a **workqueue** to run a function later on a worker thread, and a **wait queue** (a condition variable) to sleep until something happens.

All three are built from C structs that point into themselves or are pointed to from outside: `list_head`, `work_struct` and `wait_queue_head` (which contains a `list_head`). So all three are pinned and constructed with `<-` (lesson 6).

The kernel's lists are **intrusive**: the prev and next pointers live in a field *inside* each element instead of in separately allocated list nodes. That saves an allocation per insertion and lets one object sit in several lists through several link fields. It also creates the danger: if two lists ever think they own the same link field, both rewrite its pointers.

Rust's `kernel::list::List<T>` closes that hole with ownership. The element type has a `ListLinks` field, and the list stores **`ListArc<T>`** handles. A `ListArc` is an `Arc` with one extra invariant: for each link field (each list ID) at most one `ListArc` exists. Owning it means owning the right to touch that prev and next. `push_back` takes the `ListArc` by value, and `pop_front` gives it back.

```
use kernel::list::*;

#[pin_data]
struct BasicItem {
    value: i32,
    #[pin]
    links: ListLinks,
}

impl BasicItem {
    fn new(value: i32) -> Result<ListArc<Self>> {
        ListArc::pin_init(try_pin_init!(Self {
            value,
            links <- ListLinks::new(),
        }), GFP_KERNEL)
    }
}

impl_list_arc_safe! {
    impl ListArcSafe<0> for BasicItem { untracked; }
}
impl_list_item! {
    impl ListItem<0> for BasicItem { using ListLinks { self.links }; }
}

let mut list = List::new();
list.push_back(BasicItem::new(15)?);
list.push_back(BasicItem::new(10)?);
list.push_back(BasicItem::new(30)?);
assert_eq!(list.pop_front().ok_or(EINVAL)?.value, 15);
```
*Adapted from the doc example in rust/kernel/list.rs (last line added). impl_list_item! names the ListLinks field list ID 0 uses. untracked means the type keeps no runtime flag: a ListArc can then only be made when no other Arc exists, here straight from the allocation.*

**Animation: Who owns each item's links**
1. BasicItem::new returns the single ListArc of each new item. Your code holds all three; no list touches their links yet.
2. push_back moves each ListArc into list A. Your code may still hold ordinary Arc clones to read the values, but no handle that allows touching prev and next.
3. To put item 10 into list B, push_back needs its ListArc, and list A owns it. There is no safe way to get a second one, so the double insertion does not compile.
4. pop_front hands item 15's ListArc back. Now it is in no list, and you hold the only permission to link it.
5. push_back into list B. Moving between lists is always pop, then push; at no moment are an item's links claimed by two lists.
6. The exception: List::remove(&mut self, item: &T) takes a plain reference, so the list cannot check where the item really is. It is unsafe, and its contract is that the item is not in a different list. Lesson 10's CVE broke exactly that.

**Work items.** A workqueue runs queued functions later on kernel worker threads. In Rust, a struct gets a `Work<Self>` field (wrapping the C `work_struct`) and implements `WorkItem`, whose `run` receives the pointer type you chose, usually `Arc<Self>`. `workqueue::system_dfl()` is the system's default queue, not bound to any CPU.

Ownership crosses into C as a raw pointer: `enqueue` turns your `Arc` into a raw pointer with `Arc::into_raw` and gives it to `queue_work_on()`. From then on **the queue owns that reference**, so the object cannot be freed while it waits. When the worker runs it, the C callback rebuilds the `Arc` with `Arc::from_raw` and passes it to your `run`, which drops it at the end. If the item was already queued, `enqueue` returns `Err(arc)`, handing your reference back instead of leaking it.

```
use kernel::sync::Arc;
use kernel::workqueue::{self, impl_has_work, new_work, Work, WorkItem};

#[pin_data]
struct MyStruct {
    value: i32,
    #[pin]
    work: Work<MyStruct>,
}

impl_has_work! {
    impl HasWork<Self> for MyStruct { self.work }
}

impl MyStruct {
    fn new(value: i32) -> Result<Arc<Self>> {
        Arc::pin_init(pin_init!(MyStruct {
            value,
            work <- new_work!("MyStruct::work"),
        }), GFP_KERNEL)
    }
}

impl WorkItem for MyStruct {
    type Pointer = Arc<MyStruct>;

    fn run(this: Arc<MyStruct>) {
        pr_info!("The value is: {}\n", this.value);
    }   // the queue's reference is dropped here
}

fn print_later(val: Arc<MyStruct>) {
    let _ = workqueue::system_dfl().enqueue(val);
}
```
*The doc example from rust/kernel/workqueue.rs (one comment added). impl_has_work! tells the queue where the Work field sits in MyStruct, so the C callback can get from the work_struct back to MyStruct. `let _ =` discards the Err(arc) that enqueue returns when the item is already queued.*

**Waiting.** `CondVar` wraps the C `wait_queue_head`. `wait(&mut guard)` takes the guard of the lock that protects your condition: it puts the thread on the wait queue, *then* releases the lock and sleeps, and re-takes the lock before returning. Because the thread is queued before the lock is released, a `notify_all()` that happens right after cannot be missed. The doc warns that a wait may also end spuriously (with nothing having changed), so always wait in a loop that re-checks the condition.

`wait_interruptible` lets a signal (such as Ctrl-C on the waiting process) end the sleep and returns whether a signal is pending. It is marked `#[must_use]`, so ignoring that answer is a compiler warning; the caller normally stops waiting and returns an error.

**Animation: Worked example: queue a job, sleep, wake when done**
1. The ioctl thread copies the user buffer into a pinned Job (in an Arc), then enqueues a clone of the Arc. The queue now owns one reference.
2. It locks job.result, sees no result yet, and calls wait_interruptible(&mut guard): queued on the wait queue, lock released, asleep.
3. A worker thread runs Job::run(arc). It processes the buffer without the lock, then takes the lock just long enough to store the result.
4. notify_all wakes the sleeper. run returns, which drops the queue's Arc. The Job lives on, because the ioctl thread still holds its own Arc.
5. The ioctl thread wakes with the lock re-taken, re-checks the condition in its loop, finds the result and returns it. Its guard and its Arc drop on the way out.

```
#[pin_data]
struct Job {
    buf: KVec<u8>,
    #[pin]
    result: Mutex<Option<u32>>,
    #[pin]
    done: CondVar,
    #[pin]
    work: Work<Job>,
}
// impl_has_work! as in the doc example above

impl WorkItem for Job {
    type Pointer = Arc<Job>;
    fn run(this: Arc<Job>) {
        let sum = this.buf.iter().map(|&b| u32::from(b)).sum();
        *this.result.lock() = Some(sum);
        this.done.notify_all();
    }
}

fn submit_and_wait(job: Arc<Job>) -> Result<u32> {
    workqueue::system_dfl().enqueue(job.clone()).map_err(|_| EBUSY)?;
    let mut g = job.result.lock();
    while g.is_none() {
        if job.done.wait_interruptible(&mut g) {
            return Err(EINTR);           // a signal is pending
        }
    }
    Ok(g.unwrap_or(0))
}
```
*Illustrative: assembled from the Work and CondVar doc examples in workqueue.rs and condvar.rs. The Job would be created with Arc::pin_init and new_mutex!, new_condvar! and new_work! for the pinned fields.*

> **warn:** Misconception: "`wait` returns only after `notify`, so an `if` is enough." The CondVar docs say a wait may also wake spuriously, and with `notify_all` another waiter may have consumed the result first. Re-check the condition in a `while` loop every time `wait` returns.

**Quiz:** Why is `List::remove(&mut self, item: &T)` unsafe while `List::pop_front()` is safe?
A. Because `remove` may sleep while walking the list
B. Because `remove` frees the item, and freeing is always unsafe
C. Because `remove` returns an `Option` that callers might ignore
D. Because `remove` gets only a plain `&T`, so the list cannot know whether the item is in this list, another list or none; `pop_front` only touches an item this list owns

*Answer:* D. Because `remove` gets only a plain `&T`, so the list cannot know whether the item is in this list, another list or none; `pop_front` only touches an item this list owns. Removing an item edits its prev and next and its neighbours'. If the item is actually in another list with the same ID, that edits a list you do not hold the lock for, which is how the Rust Binder CVE corrupted memory. pop_front starts from the list's own head, so the ownership invariant is enough.

**Quiz:** `workqueue::system_dfl().enqueue(arc)` returns `Err(arc)`. What happened, and what should the driver do with the returned value?
A. The work item was already queued; the Arc that comes back is the reference the queue did not take, and dropping it is correct
B. The queue is full; retry in a loop until it returns Ok
C. The work item ran and failed; the returned Arc holds its error
D. Memory allocation failed inside the queue; the driver must free the Arc's memory by hand

*Answer:* A. The work item was already queued; the Arc that comes back is the reference the queue did not take, and dropping it is correct. `queue_work_on` returns false when the work_struct is already pending, and the Rust wrapper then rebuilds the Arc from its raw pointer and returns it, so the reference count stays balanced. Enqueueing allocates nothing, and nothing has run yet.

## Lesson 8: C calls Rust: a misc device from open() to ioctl()

So far Rust called C. Most driver code runs the other way: the C core calls *into* the driver through tables of function pointers such as `struct file_operations` (often called fops), which holds one pointer per file operation: open, read, release and so on. Recall from the system calls course that a system call traps into the kernel. `ioctl(fd, cmd, arg)` (input/output control) is the catch-all system call for device-specific commands: `fd` is an open file, `cmd` a number naming the command, `arg` its argument. The VFS (virtual file system, the layer that dispatches file system calls to the right driver) finds the file and calls its `unlocked_ioctl` pointer (named for no longer running under the old global big kernel lock).

In Rust, a C vtable (short for virtual table, a table of function pointers like `file_operations`) becomes a trait marked `#[vtable]`.

`MiscDevice` is the abstraction for a misc device, Linux's simplest kind of character device: one `/dev` node registered under the shared misc major number, 10. The driver implements `open` (required) and any optional methods such as `read_iter` (its read handler) or `ioctl`. The macro generates a `HAS_*` constant per method, so methods the driver did not implement become NULL entries in the C table, as C expects. Their default bodies are `build_error!`, so accidentally calling one is a build failure, not a runtime surprise.

```
const VTABLE: bindings::file_operations = bindings::file_operations {
    open: Some(Self::open),
    release: Some(Self::release),
    read_iter: if T::HAS_READ_ITER { Some(Self::read_iter) } else { None },
    unlocked_ioctl: if T::HAS_IOCTL { Some(Self::ioctl) } else { None },
    // ...more optional entries...
    owner: this_module::<T::OwnerModule>().as_ptr(),
    ..pin_init::zeroed()
};

unsafe extern "C" fn open(inode: *mut bindings::inode, raw_file: *mut bindings::file) -> c_int {
    // ...generic_file_open, recover &MiscDeviceRegistration<T> from private_data...
    let ptr = match T::open(file, misc) {
        Ok(ptr) => ptr,
        Err(err) => return err.to_errno(),
    };
    // SAFETY: The open call of a file can access the private data.
    unsafe { (*raw_file).private_data = ptr.into_foreign() };
    0
}
```
*Excerpt of rust/kernel/miscdevice.rs, lightly trimmed. The abstraction, not the driver, contains every extern "C" function and every unsafe block.*

The `extern "C"` functions are **trampolines**: they receive raw C pointers, rebuild safe Rust views (`&File`, the registration), call the driver's safe method, and convert the `Result` back to a C integer with `to_errno()`.

The per-file state crosses the boundary through `ForeignOwnable`: `into_foreign()` turns an owned `Pin<KBox<T>>` into a `void *` for `file->private_data` (a spare pointer slot each open file gives its driver); callbacks such as `ioctl` use `borrow()`; only `release` calls `from_foreign()` to take ownership back, so the drop runs exactly once.

```
pub unsafe trait ForeignOwnable: Sized {
    type Borrowed<'a>;
    type BorrowedMut<'a>;

    /// Rust-owned to foreign-owned: a non-null void pointer.
    fn into_foreign(self) -> *mut c_void;

    /// # Safety
    /// `ptr` must come from a previous call to `into_foreign`,
    /// and must not be passed to `from_foreign` more than once.
    unsafe fn from_foreign(ptr: *mut c_void) -> Self;

    /// # Safety
    /// `ptr` must come from `into_foreign`, and if it is ever
    /// passed to `from_foreign`, that call must happen after
    /// the lifetime 'a ends.
    unsafe fn borrow<'a>(ptr: *mut c_void) -> Self::Borrowed<'a>;

    // ...plus FOREIGN_ALIGN, try_from_foreign and borrow_mut
}
```
*Trimmed from rust/kernel/types.rs. `into_foreign` is safe: it only gives ownership away. The two ways back are unsafe because the compiler cannot see that the pointer in private_data still holds exactly one owner.*

**Animation: open, ioctl, close on /dev/rust-misc-device**
1. open(): the misc core stores the struct miscdevice pointer in file->private_data and calls the fops open entry, which is Rust's extern "C" trampoline.
2. The trampoline calls the driver's safe open(). It returns the per-file state, a Pin<KBox<RustMiscDeviceFile>>, which into_foreign() turns into a raw pointer stored in private_data. Ownership now sits with the file.
3. ioctl GET_VALUE (0x80047c81): the trampoline only borrows private_data, so the per-file state stays owned by the file. The driver copies an i32 to user memory and returns Ok(0).
4. An unknown command (0x00007c00) hits the match's default arm: Err(ENOTTY), the errno meaning inappropriate ioctl for device. The trampoline returns err.to_errno() = -25; the C library turns that into -1 with errno 25.
5. close(): release calls from_foreign(private_data), taking ownership back. The KBox is dropped once, which runs PinnedDrop (the drop hook for pinned types) and then frees the memory.

$$
\text{cmd} = \text{dir}\cdot 2^{30} + \text{size}\cdot 2^{16} + \text{type}\cdot 2^{8} + \text{nr}
$$
*Bit layout from include/uapi/asm-generic/ioctl.h: 8 bit nr, 8 bit type, 14 bit size, 2 bit dir. The header shifts each field left by 30, 16 and 8 bits and ORs them; a left shift by k multiplies by 2 to the k, and the fields do not overlap, so that is this sum. Some architectures change the widths.*

**Animation: Decoding the sample's ioctl numbers (asm-generic layout)**
1. An ioctl command is a 32-bit number split into direction (2 bits), argument size (14 bits), type (8 bits) and number (8 bits), from the most significant end down.
2. _IOR('|', 0x81, i32) = 0x80047c81: direction 2 (read: kernel writes to user), size 4 bytes, type 0x7c (the '|' character), number 0x81. The driver reads size back with _IOC_SIZE(cmd).
3. _IOW('|', 0x82, i32) = 0x40047c82: direction 1 (write: user to kernel), same size and type.
4. _IO('|', 0x80) = 0x00007c80 carries no argument: direction 0, size 0. The userspace test's FAIL command _IO('|', 0) = 0x00007c00 matches no arm.

```
fn ioctl(me: Pin<&RustMiscDeviceFile>, _file: &File, cmd: u32, arg: usize) -> Result<isize> {
    let arg = UserPtr::from_addr(arg);
    let size = _IOC_SIZE(cmd);
    match cmd {
        RUST_MISC_DEV_GET_VALUE => me.get_value(UserSlice::new(arg, size).writer())?,
        RUST_MISC_DEV_SET_VALUE => me.set_value(UserSlice::new(arg, size).reader())?,
        RUST_MISC_DEV_HELLO => me.hello()?,
        _ => return Err(ENOTTY),
    };
    Ok(0)
}
```
*The driver side, from samples/rust/rust_misc_device.rs (logging removed). User memory is reached only through UserSlice (a checked range of user-space memory) readers and writers, never by dereferencing arg.*

The ioctl above never dereferences `arg`. A `UserSlice` is an address plus a length in the calling process; turning it into a `UserSliceReader` or `UserSliceWriter` consumes it. Each read calls `copy_from_user()` underneath, which checks that the range lies in user space and returns `EFAULT` instead of faulting on a bad address.

The reader also *advances*: after `read::<u32>()` its position moves 4 bytes on, so the same user bytes cannot be read twice by accident. That matters because user memory can change between two reads: another thread of the same process can rewrite it. Reading a value, checking it, and then reading it *again* to use it is a **double fetch**, a kind of TOCTOU (time-of-check to time-of-use) bug.

```
/* Illustrative C double fetch (not from the kernel tree). */
struct req { u32 len; u8 data[64]; };

long set_req(struct req __user *u)
{
    struct req r;
    u32 len;

    if (get_user(len, &u->len))           /* fetch 1 */
        return -EFAULT;
    if (len > sizeof(r.data))             /* check  */
        return -EINVAL;
    if (copy_from_user(&r, u, sizeof(r))) /* fetch 2: len read again */
        return -EFAULT;
    memcpy(dev_buf, r.data, r.len);       /* use: r.len may now be 4096 */
    return 0;
}
```
*A second thread changes len between fetch 1 and fetch 2, so the check passes on 16 and the copy uses 4096. The fix is to use only the copy you checked, which is the habit UserSliceReader enforces.*

```
fn set_req(&self, mut r: UserSliceReader) -> Result {
    let len = r.read::<u32>()? as usize;  // one fetch, into a kernel value
    let mut data = [0u8; 64];
    let dst = data.get_mut(..len).ok_or(EINVAL)?;  // check that copy
    r.read_slice(dst)?;                   // the next bytes, not len again
    // ...use len and dst only; the user's len is never read again...
    Ok(())
}
```
*Illustrative Rust counterpart, written against the UserSliceReader API in rust/kernel/uaccess.rs. To read len a second time you would have to create a second reader on purpose (clone_reader), which reviewers can spot.*

**Animation: A UserSliceReader only moves forward**
1. Simplified: len is one 4-byte cell, each data cell one byte. The process passes a request with len 3 and data 7 8 9; the reader starts at index 0.
2. r.read::<u32>() copies len into a kernel variable with one copy_from_user and moves pos past it. Every later decision uses this copy.
3. Another user thread rewrites len to 4096. The kernel copy is still 3, and the reader cannot go back to index 0 to pick up the new value.
4. read_slice fills the 3 checked bytes from the current position. Bytes are read once each; a racing write could change their values, but never the length the kernel trusted.
5. Asking for more than remains in the slice, here 2 bytes when 1 is left, returns EFAULT before any copy, so a reader can never run past the range userspace passed in.

> **key:** Direction matters at the boundary: Rust calling C uses `to_result`/`from_err_ptr`; C calling Rust uses a trampoline that returns `err.to_errno()`. Ownership crossing the boundary goes through `into_foreign` once and `from_foreign` once.

**Quiz:** The sample's ioctl returns `Err(ENOTTY)` for an unknown command. What does the userspace `ioctl()` call return?
A. 0, because the Rust error is swallowed by the trampoline
B. -25 directly as the return value
C. -1, with errno set to 25 (ENOTTY)
D. The process receives SIGSEGV

*Answer:* C. -1, with errno set to 25 (ENOTTY). `ENOTTY` is 25. The trampoline returns `err.to_errno()` = -25 to the VFS (virtual file system, the layer that dispatched the call to the driver). The system call returns -25 to the C library, which stores 25 in `errno` and returns -1. The userspace test in the sample prints this with `perror`.

**Quiz:** A refactor changes the `ioctl` trampoline to call `from_foreign(private_data)` instead of `borrow(private_data)`. What happens on the first ioctl?
A. Nothing changes; both just convert the pointer
B. The device state is dropped and freed at the end of the ioctl while the file still points to it, so the next call is a use-after-free
C. The compiler rejects it because `from_foreign` is safe
D. The mutex inside the device deadlocks

*Answer:* B. The device state is dropped and freed at the end of the ioctl while the file still points to it, so the next call is a use-after-free. `from_foreign` reclaims ownership, so the returned box is dropped when the trampoline returns. `private_data` still holds the old pointer, and the next ioctl or release touches freed memory. This is why the safety rules for `ForeignOwnable` live in unsafe code that abstraction reviewers check carefully.

**Quiz:** Code under review creates `UserSlice::new(arg, size).reader()` once to read and validate a header, then creates a second `UserSlice::new(arg, size).reader()` to read the whole request and use it. What is the problem?
A. It is a double fetch: user memory can change between the two readers, so the validated header is not the one being used
B. Nothing: `copy_from_user` re-validates the data on every call
C. It cannot compile, because a `UserSlice` can only be created once per address
D. The second reader starts where the first one stopped, so it misses the header

*Answer:* A. It is a double fetch: user memory can change between the two readers, so the validated header is not the one being used. Each reader consumes its own UserSlice and advances independently, so the second one starts at the beginning again. `copy_from_user` checks the *address range*, not the contents. The uaccess.rs docs show exactly this pattern labelled as a TOCTOU bug and advise one UserSlice per user memory block.

## Lesson 9: Real device drivers: probe, remove, Devres and Revocable

The misc device in lesson 8 had no hardware. A real driver binds to a device that a **bus** found: the PCI (Peripheral Component Interconnect, the standard bus for expansion cards and on-board devices) core enumerates devices, compares each vendor and device ID with the ID table of every registered driver, and on a match calls the driver's **probe**. When the device goes away (hot-unplug, `rmmod`, or a manual unbind through sysfs, the /sys file system that exposes devices and drivers as files) the core calls **remove**.

Tiny example: `samples/rust/rust_driver_pci.rs` drives QEMU's `pci-testdev`, a fake PCI device. Its ID table has one entry, vendor Red Hat and device 0x5, and the sample's header says QEMU must be started with `-device pci-testdev` for it to probe.

In Rust a PCI driver implements `pci::Driver`:

- `type IdInfo` is per-entry data from the ID table, and `const ID_TABLE` the table itself.
- `type Data<'bound>` is the driver's private data for one device.
- `fn probe<'bound>(dev: &'bound pci::Device<Core<'_>>, info: Option<&'bound IdInfo>) -> impl PinInit<Data<'bound>, Error>` returns an initializer; the bus adapter runs it and stores the result in the device (through `ForeignOwnable`, as with the misc device).
- `fn unbind` is optional: it runs while the device is still bound and is the place for I/O that tears the device down. Releasing resources belongs in `Drop`.

The parameter in `Device<Ctx>` is a **device context**: `Core` means "inside a bus callback", `Bound` means "guaranteed bound to a driver for as long as this reference lives", and `Normal` promises nothing.

```
impl pci::Driver for SampleDriver {
    type IdInfo = TestIndex;
    type Data<'bound> = SampleDriverData<'bound>;
    const ID_TABLE: pci::IdTable<Self::IdInfo> = &PCI_TABLE;

    fn probe<'bound>(
        pdev: &'bound pci::Device<Core<'_>>,
        info: Option<&'bound Self::IdInfo>,
    ) -> impl PinInit<Self::Data<'bound>, Error> + 'bound {
        let info = info.ok_or(ENODEV)?;
        pdev.enable_device_mem()?;
        pdev.set_master();
        let bar = pdev.iomap_region_sized::<{ regs::END }>(0, c"rust_driver_pci")?;
        // ...run the test device once, log config space...
        Ok(SampleDriverData { pdev, bar, index: *info })
    }

    fn unbind<'bound>(_pdev: &'bound pci::Device<Core<'_>>, this: Pin<&Self::Data<'bound>>) {
        this.bar.write_reg(regs::TEST::zeroed().with_index(this.index));
    }
}

impl Drop for SampleDriverData<'_> {
    fn drop(&mut self) {
        dev_dbg!(self.pdev, "Remove Rust PCI driver sample.\n");
    }   // then `bar` drops: pci_iounmap + pci_release_region
}

kernel::module_pci_driver! { type: SampleDriver, name: "rust_driver_pci", /* ... */ }
```
*Trimmed from samples/rust/rust_driver_pci.rs in the current tree. The comment on the last line of Drop describes what pci::Bar's own Drop does, from rust/kernel/pci/io.rs.*

**Animation: Probe and remove through the Rust PCI adapter**
1. The core finds a device matching ID_TABLE and calls the probe pointer, which is the adapter's extern "C" probe_callback, a trampoline like those in lesson 8.
2. probe maps BAR 0 and returns an initializer. The adapter runs it in place in a new allocation and stores the pointer with set_drvdata. Any error becomes a negative errno through from_result.
3. Unplug or unbind: the core calls remove_callback. The adapter borrows the stored data and calls T::unbind while the BAR is still mapped, so the sample can still write its TEST register.
4. Right after, the driver core calls post_unbind_rust: the adapter takes the data back from the device and drops it. Drop runs, then the Bar inside unmaps the region.
5. Only then does the driver core release every remaining device-managed resource with devres_release_all. That is where any Devres objects are revoked, as the next figures show.

The central problem in real drivers is **device memory after unbind**. MMIO (memory-mapped I/O) means the device's registers appear at addresses the CPU reads and writes; a PCI **BAR** (base address register) describes one such region, and `iomap` maps it into the kernel's address space. After unbind the mapping is gone and the device may be physically unplugged. Touching it is a use-after-free on hardware.

The current sample handles the common case with a lifetime. `iomap_region_sized` returns a `pci::Bar<'bound>`, which holds a `&'bound Device<Bound>`. The data containing it is `Data<'bound>`, so the compiler refuses to let the BAR escape into anything that could outlive the binding, and the adapter drops the data before the device is released.

Sometimes the resource *must* escape: for example, a work item or a second thread that may still be running when the device is unbound. For that, `bar.into_devres()` turns the BAR into a `DevresBar`, built on `Devres<T>` and `Revocable<T>`.

`Revocable<T>` is a value plus an `is_available` flag. `try_access()` takes the RCU read lock (lesson 5), checks the flag, and returns either `None` or a guard that keeps the value alive. `revoke()` swaps the flag to false, calls `synchronize_rcu()` to wait for every reader that already got a guard, and only then drops the value. `Devres<T>` registers a C devres node on the device whose release callback calls `revoke()`, so revocation always completes before unbinding finishes. Because a guard holds the RCU read lock, its holder must not sleep.

**Animation: Hot-unplug while a worker is using the BAR**
1. A work item holds an Arc to state containing a DevresBar. try_access() takes the RCU read lock, sees is_available true, and returns a guard; the worker starts writing registers.
2. The device is unplugged. devres_release_all runs the Devres callback, which calls revoke(): is_available becomes false at once, so no new guard can be handed out.
3. revoke() now waits in synchronize_rcu() for the grace period. The worker's guard was taken before the flag flipped, so the mapping must stay until that guard drops at step 4.
4. With no readers left, revoke() drops the Bar: pci_iounmap and pci_release_region. The window between flag and unmap contained only readers that started earlier and have now finished.

**Predict:** At step 6 the same work item runs again and calls `devres.try_access().ok_or(ENXIO)?` before writing a register. What happens, and what would the equivalent C driver have done if it had kept a raw `void __iomem *` pointer?

*Answer:* **Rust:** `try_access()` sees `is_available == false` and returns `None`; `ok_or(ENXIO)` turns that into `Err(ENXIO)` ("no such device or address", the error the Devres doc example uses), and `?` returns it. No register is touched.

**C with a raw pointer:** the write goes to an address that `pci_iounmap` already released. Depending on what the mapping is reused for, that can fault or silently corrupt something else. C drivers avoid it with careful ordering (cancel or flush the work before unmapping), which is exactly the kind of rule a reviewer has to check by hand.

Inside a bus callback there is a faster path: `devres.access(dev)` takes a `&Device<Bound>` and returns the `&T` with no RCU at all (or an error if `dev` is a different device), because holding that reference already proves the device is bound.

This is how large Rust drivers are being built. **nova-core** ([kernel docs](https://docs.kernel.org/gpu/nova/index.html)) is the core driver for NVIDIA GPUs based on the GSP (GPU System Processor); together with nova-drm it is meant to supersede nouveau (the existing open-source C driver for NVIDIA GPUs) for those GPUs; its Rust code lives in `drivers/gpu/nova-core/`. Its [project page](https://rust-for-linux.com/nova-gpu-driver) argues that GPU drivers, being highly concurrent and asynchronous, benefit especially from Rust's ownership and lifetime model.

> **warn:** What remains unchecked. The adapters trust that the C bus core calls probe, remove and post-unbind in the documented order. `Revocable::revoke_nosync` and `DevresLt::new` are `unsafe`, with contracts ("no concurrent users", "valid for the full bound scope") that the compiler cannot verify. And a `RevocableGuard` held across a sleeping call compiles: its docs simply say callers are not allowed to sleep. These are the places to review.

**Quiz:** Your driver data holds `bar: pci::Bar<'bound>`. You now want a work item, which might still run after the device is unbound, to write a register. What is the sound change?
A. Store `&this.bar` in the work item; the borrow checker will extend the BAR's lifetime
B. Clone the `Bar` into the work item so each has its own mapping
C. Convert it with `bar.into_devres()` and have the work item use `try_access()`, handling `None` as an error
D. `transmute` the Bar to `Bar<'static>` and cancel the work item in `Drop`

*Answer:* C. Convert it with `bar.into_devres()` and have the work item use `try_access()`, handling `None` as an error. A work item must be `'static`, so a `&Bar<'bound>` cannot be stored in it: the borrow checker rejects it rather than extending anything. Bar is not Clone. The transmute compiles, but then soundness rests on a manual ordering rule again. A DevresBar can outlive the binding safely because every access goes through the revocation check.

**Quiz:** Where should the PCI sample put a final register write that tells the device to stop?
A. In `Drop for SampleDriverData`, after the Bar has been dropped
B. In `unbind`, which runs while the device is still bound and the BAR is mapped
C. In `probe`, before returning the data
D. In `post_unbind_rust`, which drivers implement themselves

*Answer:* B. In `unbind`, which runs while the device is still bound and the BAR is mapped. The pci::Driver docs say unbind is for teardown that needs the device, such as I/O; resource release belongs in Drop. Fields are dropped after Drop::drop returns, so the Bar is still mapped inside Drop's body too, but unbind is the documented place and it also receives the &Device<Core> needed for bus-specific calls. post_unbind_rust is the adapter's internal callback, not a driver method.

## Lesson 10: What Rust in the kernel does not prevent, and what it costs

Every guarantee in this course is conditional: safe code is safe *if* the unsafe code beneath it is sound. The kernel coding guidelines make that reasoning visible. Every `unsafe` block must be preceded by a `// SAFETY:` comment explaining why it cannot cause undefined behavior, and every `unsafe fn` documents its contract in a `# Safety` section.

The comment is an argument, not a proof. CVE-2025-68260, published in December 2025 against the Rust Binder driver, is a clean example of the argument being wrong. CVE stands for Common Vulnerabilities and Exposures, the public catalogue that gives each known security bug an ID like this one. Binder is Android's inter-process communication driver, and Rust Binder is its rewrite in Rust.

The unsafe operation in Rust Binder was:

`unsafe { node_inner.death_list.remove(self) };`

with the justification that a `NodeDeath` (a process's request to be told when a Binder object owned by another process dies) is only ever in its owner's death list or in no list. This is the unsafe `List::remove` from lesson 7, whose contract is that the item is not in a *different* list: it takes a plain reference to the item, not its `ListArc`, so the list cannot check that itself. The NVD (National Vulnerability Database, the US government's CVE database) description lays out the failing interleaving, animated below.

**Animation: CVE-2025-68260: a race behind a wrong SAFETY comment (simplified)**
1. Thread A runs Node::release: it takes the node's lock and moves every death notification from death_list into a local list on its stack.
2. A drops the lock and iterates the local list without it. The entries are no longer in death_list, but they are still linked through their prev and next pointers.
3. Thread B takes the lock and calls the unsafe death_list.remove(entry). The SAFETY comment assumed the entry is in this list or in no list. It is in A's local list, so B edits prev and next while A walks them.
4. Result: a data race on the list pointers, memory corruption and a kernel paging fault on an Android device. The fix changed Node::release to pop items directly off the original list, making the SAFETY claim true again.

> **warn:** Misconception: "written in Rust" means "free of memory corruption". A soundness bug in one `unsafe` block can corrupt memory exactly like C. What changes is *where to look*: the search starts from an unsafe block with a written, checkable claim, then covers every line that can break the invariant that claim relies on, as safe code in `Node::release` did.

Other kernel rules sit outside what `rustc` checks today:

- **Sleeping in atomic context.** Atomic context is code that must not sleep, such as code holding a spinlock or handling an interrupt. Calling something that may sleep (`mutex_lock`, `GFP_KERNEL` allocation) while holding a spinlock is a kernel bug that ordinary Rust types do not catch. The [klint](https://rust-for-linux.com/klint) tool adds compile-time lints; its atomic-context lint tracks the preemption count (which the kernel raises while a spinlock is held; non-zero means sleeping is forbidden) to check locking rules. An example follows below.
- **Deadlocks and lock ordering.** Guards guarantee unlocking, not ordering. lockdep still does that at runtime.
- **Panics.** The panic handler calls `BUG()`, so `unwrap()` on a recoverable error is a reliability bug.
- **Logic errors.** A wrong state machine compiles fine in any language.

```
// klint's documented example (doc/atomic_context.md)
let guard = spinlock.lock();   // #[klint::preempt_count(adjust = 1)]
sleep();                       // #[klint::preempt_count(expect = 0)]

// The diagnostic shown in that document:
error: this call expects the preemption count to be 0
 --> example.rs:2:1
  |
2 | sleep();
  | ^^^^^^^
  |
  = note: but the possible preemption count at this point is 1..
```
*Quoted from klint's docs (klint is pinned to a specific nightly rustc). Annotations say how a function changes the preemption count and what count it expects; klint follows the count through calls. Its README says the lint is opt-in because the kernel tree is not yet clean under it.*

And there are real costs:

- **Toolchain.** Every build needs the extra tools from lesson 2 (`rustc`, the library source, `bindgen`, libclang) in versions the kernel supports, and `make LLVM=1 rustavailable` is the first check when something is missing.
- **Unstable features.** The kernel still uses some unstable Rust features, ones the Rust project has not yet declared stable and may still change; most are confined to the `kernel` crate. Two that `rust/kernel/lib.rs` lists as "expected to become stable": `arbitrary_self_types`, which lets methods take kernel smart pointers as `self` (for example `self: ArcBorrow<'_, Self>`), and `derive_coerce_pointee`, which lets the kernel's `Arc<T>` convert to `Arc<dyn Trait>` the way the standard `Arc` does. Drivers may use only the short list in `rust_allowed_features` in `scripts/Makefile.build`, while the project works with upstream Rust to reach stable.

- **Maintenance across two languages.** By default a C change must not break the Rust build, but a subsystem may temporarily allow it, and each subsystem decides whether it accepts Rust at all.
- **No duplicate drivers, with an exception.** [Rust reference drivers](https://rust-for-linux.com/rust-reference-drivers) may sit next to the C driver to bootstrap abstractions; the first was the ASIX PHY driver (a PHY is the physical-layer chip that puts Ethernet signals on the wire; ASIX is the chip maker), merged in v6.8.

> **key:** Rust in the kernel moves a large class of bugs (forgotten unlocks, unchecked errors, use-after-free through ownership mistakes) from runtime to compile time, and concentrates the rest into small, documented `unsafe` regions. It does not remove the need for review, lockdep, or testing.

**Quiz:** Which of these bugs does the safe `Mutex`/`Guard` API rule out at compile time in a driver that uses no `unsafe`?
A. Taking lock A then B in one path and B then A in another (ABBA deadlock)
B. Returning from an error path while the mutex is still held
C. Calling a sleeping function while holding a spinlock
D. Holding the lock for too long and hurting latency

*Answer:* B. Returning from an error path while the mutex is still held. The guard's `Drop` unlocks on every exit path. Lock ordering is still checked at runtime by lockdep, sleeping in atomic context needs extra tooling such as klint, and latency is a design question no type system answers.

**Quiz:** You review a 4,000-line Rust driver whose author says it is "memory safe because it is Rust". It contains 6 `unsafe` blocks. Where should memory-safety review effort go first?
A. Evenly across all 4,000 lines, since Rust does not change the risk
B. Nowhere: the compiler already proved it safe
C. The 6 unsafe blocks: check that each SAFETY argument holds under every interleaving, including concurrent callers
D. Only the `module!` invocation

*Answer:* C. The 6 unsafe blocks: check that each SAFETY argument holds under every interleaving, including concurrent callers. Undefined behavior can only originate in unsafe code (assuming the abstractions it uses are sound), but the mistake that causes it can sit in safe code next to it. The Binder CVE was an unsafe block whose SAFETY claim missed a concurrent path through the safe code in Node::release. Start from the 6 unsafe blocks, then review the safe code that keeps the invariants their SAFETY comments rely on.

## Sources

- [Kernel docs: Rust general information (bindings vs abstractions)](https://docs.kernel.org/rust/general-information.html)
- [Kernel docs: Rust coding guidelines (SAFETY comments)](https://docs.kernel.org/rust/coding-guidelines.html)
- [rust/kernel/error.rs (Error, to_result, from_err_ptr)](https://github.com/torvalds/linux/blob/master/rust/kernel/error.rs)
- [rust/kernel/sync/lock.rs (Lock, Backend, Guard)](https://github.com/torvalds/linux/blob/master/rust/kernel/sync/lock.rs)
- [pin-init README (in-place pinned initialization)](https://github.com/torvalds/linux/blob/master/rust/pin-init/README.md)
- [samples/rust/rust_misc_device.rs](https://github.com/torvalds/linux/blob/master/samples/rust/rust_misc_device.rs)
- [samples/rust/rust_minimal.rs](https://github.com/torvalds/linux/blob/master/samples/rust/rust_minimal.rs)
- [LKML: reply quoting Miguel Ojeda's patch "rust: conclude the Rust experiment"](https://lkml.iu.edu/2512.1/06000.html)
- [LWN: The (successful) end of the kernel Rust experiment](https://lwn.net/Articles/1049831/)
- [NVD: CVE-2025-68260 (rust_binder death_list race)](https://nvd.nist.gov/vuln/detail/CVE-2025-68260)
- [Rust for Linux: Rust kernel policy](https://rust-for-linux.com/rust-kernel-policy)
- [Rust for Linux: Android Binder driver](https://rust-for-linux.com/android-binder-driver)
- [Kernel docs: Rust Quick Start (toolchain, configuration, building)](https://docs.kernel.org/rust/quick-start.html)
- [Kernel docs: Rust testing (KUnit doctests, #[kunit_tests], rusttest)](https://docs.kernel.org/rust/testing.html)
- [rust/kernel/sync/aref.rs (AlwaysRefCounted, ARef)](https://github.com/torvalds/linux/blob/master/rust/kernel/sync/aref.rs)
- [Kernel docs: What is RCU?](https://docs.kernel.org/RCU/whatisRCU.html)
- [rust/kernel/list.rs (List, ListArc, ListLinks)](https://github.com/torvalds/linux/blob/master/rust/kernel/list.rs)
- [rust/kernel/workqueue.rs (Work, WorkItem, enqueue)](https://github.com/torvalds/linux/blob/master/rust/kernel/workqueue.rs)
- [rust/kernel/sync/condvar.rs (CondVar)](https://github.com/torvalds/linux/blob/master/rust/kernel/sync/condvar.rs)
- [rust/kernel/uaccess.rs (UserSlice, UserSliceReader)](https://github.com/torvalds/linux/blob/master/rust/kernel/uaccess.rs)
- [samples/rust/rust_driver_pci.rs](https://github.com/torvalds/linux/blob/master/samples/rust/rust_driver_pci.rs)
- [rust/kernel/devres.rs (Devres)](https://github.com/torvalds/linux/blob/master/rust/kernel/devres.rs)
- [rust/kernel/revocable.rs (Revocable)](https://github.com/torvalds/linux/blob/master/rust/kernel/revocable.rs)
- [klint: atomic context lint documentation](https://github.com/Rust-for-Linux/klint/blob/trunk/doc/atomic_context.md)
