# Async runtimes (Tokio) and coroutines

How stackless coroutines make waiting cheap: futures as lazy state machines, wakers, a hand-built executor, Tokio's scheduler and timers, Send and Pin, select! cancellation, and how Go and Java differ.

Concurrency and memory · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/async-runtimes-coroutines

Why it matters: Tokio is a Rust runtime built on an epoll-style reactor.

Prerequisites: [epoll and event loops: serving many sockets from one thread](https://devdump.katkode.com/courses/epoll-event-loops.md), [Rust ownership and borrowing: memory safety without free() or a GC](https://devdump.katkode.com/courses/study-learn-rust-ownership-and-borrowing.md)

## What you will learn

- Explain why a waiting async task is cheap, and how goroutines, Java virtual threads and io_uring runtimes trade that off
- Trace how an async fn compiles to a state machine and predict its poll count and what it stores
- Describe the waker contract and how Tokio's I/O and time drivers turn epoll events and timer deadlines into wakeups
- Build a minimal executor with real wakers and a parking block_on in std-only Rust
- Compute Tokio's self-tuned global-queue interval and trace a task's state word through a wake during its poll
- Fix the Send, 'static and Pin errors of tokio::spawn and avoid deadlocks from locks held across an await
- Spot cancellation-unsafe select! branches and structure shutdown with JoinSet, CancellationToken and TaskTracker
- Diagnose blocked workers with a heartbeat, runtime metrics and tokio-console, and choose spawn_blocking or coop budgets

## Lesson 1: Why waiting on threads is expensive and coroutines are cheap

Recall the epoll event loop: one thread asks the kernel which sockets are ready, then services each ready socket without blocking. It is fast, but the code is inside out. Every connection's progress lives in hand-written state ("read the header, now waiting for the body") and every step is a callback.

The simple alternative is **one OS thread per connection**: write straight-line code, call blocking `read`, and let the kernel switch threads. That reads well but it pays for every waiting connection with a whole thread.

What does a waiting thread cost? Each thread needs its own stack. Rust's standard library currently gives spawned threads a **2 MiB** stack on all Tier-1 platforms, the targets the Rust project guarantees to build and test on every change ([std::thread](https://doc.rust-lang.org/std/thread/index.html)). Switching between threads also goes through the kernel scheduler, which you met as a context switch: the kernel saves the running thread's registers, picks another thread, and loads that thread's registers before it can run.

Now compare what a waiting connection actually *needs* to remember: its buffer, a few counters, and where it was in the code. For an echo handler that holds a 1 KiB buffer across its wait, that is about 1 KiB, not megabytes. Lesson 2 measures such a saved state at 1,026 bytes: the 1,024 byte buffer plus the 2 bytes the same future takes without it.

**Animation: Memory set aside for N waiting connections**
1. At 10,000 connections, threads reserve 10,000 x 2 MiB = 20,000 MiB of stack, while 10,000 async tasks of 1,026 bytes each need about 9.78 MiB. The gap is a factor of about 2,044.
2. Shrinking stacks to 0.25 MiB helps, but threads still reserve 2,500 MiB at 10,000 connections. Simplified: a stack is reserved address space and only touched pages become resident, but the per-thread cost stays.
3. Even a fat 16 KiB task state stays far below one small thread stack. The task's size is set by what it holds across a wait, which you control.

A **coroutine** is a function that can **suspend** in the middle and later **resume** where it left off. With coroutines you write straight-line code like the thread version, but a suspended coroutine is just a small saved object, and switching between coroutines happens inside your process without the kernel (for the stackless kind below, it is an ordinary function call and return).

Two designs exist:

- **Stackful** coroutines get their own stack, so they can suspend from any depth of nested calls, but each one still needs stack memory.
- **Stackless** coroutines suspend by *returning* to their caller and keep only the data needed to resume in a separate object. C++20 coroutines are stackless ([cppreference](https://en.cppreference.com/w/cpp/language/coroutines)), and so is Rust's `async fn`.

Lesson 9 compares the stackful designs (Go's goroutines, Java's virtual threads) with Rust's stackless one.

Coroutines alone do not do I/O. Someone must decide which suspended coroutine to resume next, and must learn from the kernel when a socket is ready. That someone is an **async runtime**. In Rust the language provides `async`/`await` and the `Future` trait, and libraries provide the runtime. A widely used one is **Tokio**, which bundles an I/O event loop (it calls this the *driver*), a scheduler that runs tasks, and a timer ([tokio::runtime](https://docs.rs/tokio/latest/tokio/runtime/index.html)).

**Animation: Where the pieces sit**
1. The compiler turns your async function into a Future value. Spawning it hands it to the runtime as a task.
2. The scheduler runs a task by calling its poll method. The task runs until it would have to wait, then returns.
3. Waiting tasks cost no thread. The I/O driver asks the kernel which sockets are ready, the epoll loop you already know.
4. When a socket a task waits on becomes ready, the driver wakes that task and the scheduler polls it again. Lessons 2 to 5 open up each arrow.

> **key:** Async does not make one request faster. It makes **waiting cheap**: a waiting connection costs a small saved object instead of a blocked OS thread with its own stack, so a few threads can serve many thousands of mostly idle connections.

**Quiz:** A service has 20,000 open WebSocket connections that are idle 99% of the time, plus a CPU-heavy image resize per request. Which statement is right?
A. Async makes the image resize itself run faster because tasks switch without the kernel
B. Async lets idle connections cost a small state object each, but the resize still needs real CPU time and must not hog a runtime thread
C. Async only helps if every connection is busy all the time
D. Thread per connection and async use the same memory, since both store a stack per connection

*Answer:* B. Async lets idle connections cost a small state object each, but the resize still needs real CPU time and must not hog a runtime thread. The win is for *waiting*. Idle connections become small suspended futures instead of 20,000 thread stacks. CPU work takes the same CPU time either way, and lesson 7 shows why long CPU work on a runtime thread hurts every other task.

**Quiz:** What makes Rust's `async fn` a *stackless* coroutine?
A. It cannot call other functions
B. It runs on the caller's stack forever and never suspends
C. It suspends by returning to its caller, and the data needed to resume lives in a separate object
D. It is only allowed inside a runtime with one thread

*Answer:* C. It suspends by returning to its caller, and the data needed to resume lives in a separate object. Stackless means no private stack: suspending is a return, and the locals that must survive the suspension are stored in a separate state object (the future). Stackful coroutines instead keep a whole stack per coroutine.

## Lesson 2: Futures: lazy state machines driven by poll

Rust's coroutine type is the `Future` trait. It has one required method:

`fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>`

Read it in words: `poll` receives the future itself through `Pin<&mut Self>`, a mutable reference with a promise that the future will not be moved to another address (explained below), plus a `Context` that carries the task's waker (lesson 3). It returns `Poll<Self::Output>`, where `Output` is the type of the final result each future names, and `Poll` is an enum with two variants.

Calling `poll` asks the future to make as much progress as it can *without blocking*. It returns `Poll::Ready(value)` when finished or `Poll::Pending` when it must wait. Once a future has returned `Ready`, it should not be polled again ([std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)).

Two facts surprise people coming from other languages.

1. **Futures are lazy.** Calling an `async fn` runs none of its body. It just builds a future value. Nothing happens until someone polls it, usually via `.await` or by spawning it.
2. **The future is the computation itself**, not a handle to work happening in the background. As the Tokio tutorial puts it, the owner of the future is responsible for advancing it by calling `poll` ([Async in depth](https://tokio.rs/tokio/tutorial/async)).

**Predict:** `let f = my_async_fn();` where the body starts with `println!("hello")`. Nothing else uses `f` and the function returns. What is printed?

*Answer:* Nothing. `my_async_fn()` only constructs the future. The `println!` runs on the first `poll`, and since `f` is dropped unpolled, the body never runs. The compiler warns that futures do nothing unless you `.await` or poll them.

How does a function become a value that can stop and restart? The compiler rewrites each `async fn` into a **state machine**: an enum (a Rust type whose value is exactly one of several named variants, each with its own fields) with one variant per suspension point (each `.await`), where each variant holds the local variables that are still needed after that point. `poll` runs from the current state until it either finishes or reaches an `.await` whose child future returns `Pending`. Then it saves the state and returns. Below is the shape of that rewrite for a one-await function, following the Tokio tutorial's hand expansion.

**Animation: Polling a compiled async fn twice**
1. The caller wrote `fetch()`. That only built the enum in state `Start`. No code from the body has run yet.
2. First poll. In `Start` the body runs up to the await: it creates the child future and moves into `Waiting`, storing the child inside itself.
3. The loop continues and polls the child. The socket has no data, so the child returns Pending. Fetch returns Pending too, keeping the child in its state.
4. Later the task is woken (lesson 3) and polled again. It resumes directly in `Waiting`: no stack had to be preserved, just this enum.
5. This time the child is ready with 512 bytes. Fetch moves to `Done` and returns Ready(512). A third poll would hit the panic arm.

Notice that `Fetch` **contains** its child future. Futures nest: awaiting a future stores it inside the parent's state, so a whole call chain of async functions becomes one value whose size the compiler knows. When a task runs, the runtime polls the outermost future, which polls its child, and so on down to a leaf such as a socket read.

That is also why `poll` takes `Pin<&mut Self>`. A compiled state can hold a reference to one of its own fields (a borrow that lives across an `.await`), and moving the value would break that reference, so once polled, a future is *pinned* in place ([std::pin](https://doc.rust-lang.org/std/pin/index.html)). Lesson 6 draws this in memory and shows the ways to pin a future.

**Animation: Measured future sizes (bytes, rustc 1.90)**
1. A future that holds nothing across its await is 2 bytes. Holding a 1,024 byte buffer across the await makes it 1,026: the buffer must live in the state.
2. If the buffer is used and dropped *before* the await (inside a block), only a 1 byte result crosses the await, and the future is 3 bytes.
3. Two awaits: a 256 B array still in scope at the second await is stored next to the 512 B one (770 B). Scoping the 256 B array to end before the second await lets them share space: 514 B, 256 B less.

> **tip:** Sizes measured with `std::mem::size_of_val`, which returns a value's size in bytes, on rustc 1.90; exact numbers can change between compiler versions. The rule that holds: a future stores what is **in scope across an await**. Big buffers that live across awaits make every task that holds them bigger, so box them (put them on the heap with `Box`, leaving only a pointer in the future) or end their scope early. A very large future can overflow the stack before memory becomes a problem, because it is built on the stack and moved by value into `spawn` or `block_on`; Clippy's `large_futures` lint flags such futures, and `Box::pin` moves one to the heap.

C++20 coroutines take a similar stackless approach with different defaults. A function becomes a coroutine by using `co_await`, `co_yield` or `co_return`. Its *coroutine state* (parameters, locals that live across suspension, the current suspension point and a *promise* object) is allocated with `operator new` unless the compiler can optimize the allocation out. The **promise** is an object of a type the coroutine's return type names (its `promise_type`); the coroutine hands its result or exception to the promise, and the promise's hooks set policy. One hook, `initial_suspend`, decides whether the body starts eagerly or lazily: if it suspends, the body waits until someone resumes it, like a Rust future waiting for its first poll.

`co_await x` works through an **awaiter**, an object with three methods. `await_ready()` returns true when the result is already available, and then the coroutine does not suspend at all. Otherwise the coroutine suspends and `await_suspend(handle)` is called with a `std::coroutine_handle`, a small pointer-like object whose `resume()` continues the coroutine. When the coroutine resumes, the value of `await_resume()` becomes the value of the `co_await` expression. So `await_suspend` is responsible for arranging the resumption, for example by handing the handle to an I/O callback ([cppreference](https://en.cppreference.com/w/cpp/language/coroutines)). It plays the role that storing a waker plays in Rust.

**Quiz:** `async fn two() { yield_once().await; yield_once().await; }` where `yield_once()` returns Pending on its first poll (after waking itself) and Ready on its second. How many polls does the task need before `two` returns Ready?
A. 1
B. 2
C. 3
D. 4

*Answer:* C. 3. Poll 1 runs to the first await and gets Pending. Poll 2 resumes there, the first child is Ready, the body runs on to the second await and gets Pending. Poll 3 finishes. We confirmed this by polling such a future with a no-op waker (one whose wake does nothing; lesson 3 covers wakers): 2 Pending results, then Ready on poll 3. Lesson 4 counts them again with a real executor.

**Quiz:** A handler does `let mut buf = vec![0u8; 65536]; let n = sock.read(&mut buf).await?;` versus `let mut buf = [0u8; 65536];` with the same read. With 50,000 connections, which is the better choice for memory, and why?
A. The array, because stack memory is free in async code
B. Both are identical, since the compiler always boxes large locals
C. The array, because Vec allocations are not allowed across an await
D. The Vec: the future then stores only a pointer, length and capacity, while the array would make the future itself 64 KiB larger

*Answer:* D. The Vec: the future then stores only a pointer, length and capacity, while the array would make the future itself 64 KiB larger. Anything in scope across an await lives inside the future. A 64 KiB array becomes part of every task's state machine (and is moved when the future is moved before pinning). A Vec stores its bytes on the heap, so the future only holds the small Vec header. Both still use the 64 KiB per connection; the Vec just keeps the future small and the buffer reusable.

## Lesson 3: Wakers: how a Pending task gets polled again

A `Pending` result raises a question: when should the runtime poll this future again? Polling in a loop works but burns a CPU core. The Tokio tutorial's first "mini Tokio" does exactly that: it keeps a queue of tasks, pops one, polls it and pushes it back if `Pending`, forever.

The fix is the **waker**. Every call to `poll` receives a `Context`, and `cx.waker()` returns a `Waker` bound to the current task. Calling `wake()` on it tells the executor (the part of a runtime that polls tasks; in Tokio, the scheduler) "poll this task again". The executor then only polls tasks that were woken.

> **key:** The future contract: **if `poll` returns `Pending`, the future must make sure the waker from that call gets woken later** when progress is possible. Forget it and the task hangs forever, with no error. The Tokio tutorial calls this a common source of bugs.

For sockets, the thing that calls `wake()` is the runtime's **I/O driver**, which sits on top of epoll on Linux through mio (short for Metal I/O), a Rust crate (library) that wraps epoll on Linux, kqueue on BSD and macOS, and the equivalent on Windows behind one interface. Each socket the driver watches has a **registration**: a record, called `ScheduledIo` inside Tokio, that holds the socket's last known readiness and the wakers of tasks waiting on it. Here is the path of one `socket.read(&mut buf).await` in Tokio, simplified from its source:

1. The read checks the socket's cached readiness. If not readable, it stores the task's waker in the socket's registration and returns `Pending`.
2. When the worker has nothing else to run, the driver calls `epoll_wait`.
3. The kernel reports the socket readable. The driver sets the cached readiness and calls the stored waker, which puts the task back in a run queue.
4. The scheduler polls the task. The read runs `read(2)` and gets bytes. (The 2 is the manual section: section 2 lists system calls, so `read(2)` means the kernel's read call.)

**Animation: One socket read: Pending, wake, Ready**
1. The worker polls the task. Inside, the read finds the socket not readable, stores the waker in the socket's registration and returns Pending. No system call blocked.
2. With no runnable tasks left, the worker drives the I/O driver, which sleeps in epoll_wait until some registered socket changes state.
3. Data arrives. epoll reports the socket readable; the driver records the readiness and calls waker.wake(), which queues the task.
4. The worker polls the task again. The read now calls read(2), gets the bytes and returns Ready. The task runs on to its next await.

Two details make this robust.

- **The waker can change.** A future may move to a different task between polls (for example, polled once and then spawned). Only the waker from the *most recent* `poll` must be woken, so a future that stores a waker must compare it on every poll. `will_wake` returns true when two wakers would wake the same task, so the future replaces its stored waker whenever `!stored.will_wake(cx.waker())`.
- **Spurious wakeups are allowed.** A task may be polled when nothing changed, and Tokio's docs say it may schedule tasks that were not woken. A future must simply check again and return `Pending` if still not ready. Tokio's socket read does this: if `read(2)` returns `WouldBlock` (Rust's name for the `EAGAIN` error you met with nonblocking sockets: no data yet), it clears the cached readiness and loops back to wait.

**Predict:** A future checks `if !ready.load() { store(cx.waker().clone()); return Pending }`. The event source sets `ready = true` and then wakes whatever waker is stored. What can go wrong?

*Answer:* A **lost wakeup**. If the event fires *between* the check and the store, the source wakes the old waker (or none), and then the future stores its waker and returns `Pending`. Nobody will ever wake it.

The standard fix is to check again *after* storing the waker. Tokio's `ScheduledIo::poll_readiness` does exactly this: after storing the waker under the waiters lock it re-reads the readiness "in case the readiness was changed while we were taking the waiters lock".

Sockets are one wake source; **timers** are the other. `tokio::time::sleep` returns a `Sleep` future whose first poll registers an entry (the deadline plus the task's waker) with the runtime's **time driver**. The driver keeps a **hierarchical timing wheel**: 6 levels of 64 slots each, with a resolution of 1 millisecond ([wheel/mod.rs](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/time/wheel/mod.rs)). A level-0 slot is 1 ms wide, so level 0 spans 64 ms; a level-1 slot is 64 ms (level 1 spans about 4 s); a level-2 slot is 4,096 ms; and so on up to level 5, which reaches about 2 years. Timing wheels in general, and the heaps and trees they compete with, are covered in epoll-event-loops; here is what Tokio does with one.

$$
\text{level} = \left\lfloor \frac{\lfloor \log_2((\text{now} \oplus \text{when}) \mid 63) \rfloor}{6} \right\rfloor, \qquad \text{slot} = \left\lfloor \frac{\text{when}}{64^{\text{level}}} \right\rfloor \bmod 64
$$
*From level_for and slot_for in Tokio's wheel: XOR finds the highest bit where the deadline differs from the current time (both in ms), and every 6 bits of difference is one level up. OR with 63 keeps anything under 64 ms on level 0.*

**Animation: Three sleeps in Tokio's timing wheel (first slots of 3 levels)**
1. At now = 0 three tasks sleep until 3 ms, 70 ms and 5,000 ms. 3 differs from 0 below bit 6: level 0, slot 3. 70 has bit 6 set: level 1, slot 70 / 64 = 1. 5,000 has bit 12 set: level 2, slot 5000 / 4096 = 1.
2. At 3 ms level-0 slot 3 is due. The entry fires: the driver calls the stored waker and the first task is queued. Simplified: Tokio rounds deadlines up to the next whole millisecond.
3. At 64 ms level-1 slot 1 (64 to 127 ms) is due. Its entry is re-inserted with now = 64: 64 XOR 70 = 6, so it drops to level 0, slot 70 mod 64 = 6. This is the cascade.
4. At 70 ms level-0 slot 6 fires and the second task is woken, on time. The 5,000 ms entry has not been touched once since it was inserted.
5. At 4,096 ms level-2 slot 1 is due. With now = 4096 the entry lands on level 1, slot (5000 / 64) mod 64 = 78 mod 64 = 14, the slot that starts at 78 x 64 = 4,992 ms.
6. At 4,992 ms it cascades once more, to level 0, slot 5000 mod 64 = 8, and fires at 5,000 ms. Two moves in total. The worker slept in epoll_wait with a timeout set by the next due slot each time.

When a slot on level 1 or higher comes due, its entries are not fired. They are re-inserted with the new current time, which lands them on a lower level: a **cascade**. Only level-0 slots fire timers, so every entry ends up within 1 ms of its deadline after at most a few cheap moves.

Before a worker parks, the time driver asks the wheel for its next expiration and passes it as the timeout of the I/O driver's park. So one `epoll_wait` call sleeps until either a socket becomes ready or the nearest timer is due, whichever comes first.

```
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll, Waker};

// The smallest possible executor: poll one future with a waker
// that does nothing. Fine for futures that wake themselves
// immediately; a real runtime parks the thread until woken.
fn block_on<F: Future>(f: F) -> F::Output {
    let mut f = pin!(f);
    let mut cx = Context::from_waker(Waker::noop());
    loop {
        if let Poll::Ready(v) = f.as_mut().poll(&mut cx) {
            return v;
        }
        std::thread::yield_now(); // a real executor would sleep here
    }
}
```
*A busy-polling block_on, which runs one future to completion on the calling thread. It works but spins. Lesson 4 replaces it with one that parks the thread (std::thread::park puts it to sleep) and a waker that unparks it.*

**Quiz:** A custom timer future, when not yet expired, returns `Poll::Pending` without storing or using `cx.waker()`, assuming the runtime will poll it again soon. On Tokio, what happens?
A. It works: Tokio re-polls every pending task every tick
B. It panics with "polled after completion"
C. The task may never be polled again and hangs silently unless something else happens to wake it
D. Tokio detects the missing waker and converts it into a busy loop

*Answer:* C. The task may never be polled again and hangs silently unless something else happens to wake it. Executors only re-poll tasks that are woken (spurious wakeups are possible but never guaranteed). Returning Pending without arranging a wake breaks the Future contract and the task can sleep forever.

**Quiz:** A `Delay` future is polled once in task X, then moved into a new task Y and polled there. Which waker must it wake when the time expires?
A. Both X's and Y's wakers, to be safe
B. Y's waker, from the most recent poll
C. X's waker, from the first poll
D. Neither: wakers are per runtime, not per task

*Answer:* B. Y's waker, from the most recent poll. The Future docs say only the waker from the most recent poll should be scheduled. The Tokio tutorial's fixed Delay compares the stored waker with `will_wake` on every poll and replaces it if the task changed. Waking X would poll the wrong task, and Y would hang.

**Quiz:** A task calls `sleep(100 ms)` when the wheel's current time is 0. Where is the entry inserted, and what happens at 64 ms?
A. Level 0, slot 100 mod 64 = 36; nothing happens at 64 ms
B. Level 1, slot 1; at 64 ms it cascades to level 0, slot 36, and fires at 100 ms
C. Level 2, slot 0; it fires when level 2 is next checked
D. Level 1, slot 1; at 64 ms the timer fires 36 ms early

*Answer:* B. Level 1, slot 1; at 64 ms it cascades to level 0, slot 36, and fires at 100 ms. 100 is 1100100 in binary: bit 6 is set, so (0 XOR 100) OR 63 = 127 and log2 gives 6, which is level 1. The slot is 100 / 64 = 1. Level-1 slot 1 covers 64 to 127 ms; when it comes due at 64 ms the entry is re-inserted with now = 64, 64 XOR 100 = 36, so it lands on level 0, slot 36, and fires at 100 ms. Higher-level slots never fire timers directly.

## Lesson 4: Build it: a tiny executor with real wakers

Lesson 3 showed an executor that spins: it polls, yields the CPU, and polls again, so it keeps asking while nothing has changed. This lesson builds the version a runtime actually uses, in about 100 lines of std-only Rust (no crates), so every arrow from the last two lessons becomes code you can run.

The test is tiny: task A waits 20 ms and task B waits 10 ms, both on one thread. A correct executor polls each task once, sleeps, polls B when B's timer fires and A when A's fires: 4 polls in total, with the thread idle in between.

Three pieces, following the "mini Tokio" in the Tokio tutorial's [Async in depth](https://tokio.rs/tokio/tutorial/async) chapter (which uses a helper from the `futures` crate; std's `Wake` trait does the same job):

- A **ready queue**: an `mpsc` channel (multi-producer, single-consumer: many senders, one receiver) of tasks to poll. `recv` puts the thread to sleep while the channel is empty.
- A **task**: the boxed future plus a sender for the queue. The future sits in a `Mutex` (a lock that lets one thread at a time in) and the task in an `Arc` (an atomically reference-counted pointer, the thread-safe version of `Rc`), because the queue and every waker hold a reference.
- A **waker** whose `wake` sends the task back into the queue.

```
use std::{future::Future, pin::Pin};
use std::sync::mpsc::{channel, Sender};
use std::sync::{atomic::{AtomicUsize, Ordering}, Arc, Mutex};
use std::task::{Context, Poll, Wake, Waker};

type BoxFut = Pin<Box<dyn Future<Output = ()> + Send>>;

struct Task {
    name: &'static str,
    future: Mutex<Option<BoxFut>>, // None once finished
    queue: Sender<Arc<Task>>,
    polls: AtomicUsize,
}

impl Wake for Task {
    fn wake(self: Arc<Self>) {
        // Waking = sending the task back to the ready queue.
        let _ = self.queue.send(self.clone());
    }
}

fn spawn(name: &'static str, f: impl Future<Output = ()> + Send + 'static,
         q: &Sender<Arc<Task>>) {
    let t = Arc::new(Task { name, future: Mutex::new(Some(Box::pin(f))),
                            queue: q.clone(), polls: AtomicUsize::new(0) });
    q.send(t).unwrap(); // a new task starts out ready
}
```
*The task and its waker. std's Wake trait docs: wrap a type that implements Wake in an Arc and call Waker::from on it to get a Waker.*

What does `Wake` hide? A `Waker` is 16 bytes on a 64-bit target (measured with `size_of`): a **data pointer** plus a pointer to a [RawWakerVTable](https://doc.rust-lang.org/std/task/struct.RawWakerVTable.html), a table of four functions. `clone` must keep alive everything the new copy needs; `wake` wakes the task and releases this copy; `wake_by_ref` wakes without consuming the copy; `drop` releases it.

With `Waker::from(Arc<Task>)` the data pointer is the Arc, clone increments its reference count and drop decrements it. That is how a stored waker keeps its task alive: while a timer holds a waker, the `Task` cannot be freed. The std docs note that some executors, especially on embedded systems, cannot use `Arc`, which is why the raw form exists: they fill in the vtable by hand.

```
struct Delay { when: Instant, waker: Option<Arc<Mutex<Waker>>> }

impl Future for Delay {
    type Output = ();
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if Instant::now() >= self.when { return Poll::Ready(()); }
        if let Some(w) = &self.waker {
            // Polled again: keep the waker of the most recent poll.
            let mut w = w.lock().unwrap();
            if !w.will_wake(cx.waker()) { *w = cx.waker().clone(); }
        } else {
            // First poll: start a timer thread that wakes us later.
            let when = self.when;
            let w = Arc::new(Mutex::new(cx.waker().clone()));
            self.waker = Some(w.clone());
            thread::spawn(move || {
                let now = Instant::now();
                if now < when { thread::sleep(when - now); }
                w.lock().unwrap().wake_by_ref();
            });
        }
        Poll::Pending
    }
}

fn delay(ms: u64) -> Delay {
    Delay { when: Instant::now() + Duration::from_millis(ms), waker: None }
}
```
*A leaf future. Simplified: one OS thread per timer is wasteful; Tokio has one time driver with a timing wheel (lesson 3). The will_wake check is lesson 3's rule: wake the waker from the most recent poll.*

```
fn main() {
    let (tx, rx) = channel::<Arc<Task>>();
    spawn("A", async { delay(20).await; println!("A done"); }, &tx);
    spawn("B", async { delay(10).await; println!("B done"); }, &tx);
    spawn("two", async { YieldOnce(false).await; YieldOnce(false).await; }, &tx);
    let (start, mut live) = (Instant::now(), 3);
    while live > 0 {
        let task = rx.recv().unwrap(); // sleeps while the queue is empty
        let mut slot = task.future.lock().unwrap();
        let Some(fut) = slot.as_mut() else { continue }; // stale wake
        let n = task.polls.fetch_add(1, Ordering::Relaxed) + 1;
        let waker = Waker::from(task.clone());
        let r = fut.as_mut().poll(&mut Context::from_waker(&waker));
        println!("{:>5.1} ms  poll {} of {:<3} -> {}",
                 start.elapsed().as_secs_f64() * 1e3, n, task.name,
                 if r.is_ready() { "Ready" } else { "Pending" });
        if r.is_ready() { *slot = None; live -= 1; }
    }
}
// YieldOnce(false): on its first poll sets itself true, calls
// cx.waker().wake_by_ref() and returns Pending; then Ready.
```
*The executor loop. A task can be woken after it finished (a stale wake), so the loop skips tasks whose future slot is already None.*

**Animation: Ready queue and timers while A and B run**
1. spawn sends both new tasks into the channel. Nothing has run yet: futures are lazy (lesson 2). The main loop calls recv and gets A.
2. Poll 1 of A: Delay starts a timer thread for 20 ms holding a clone of A's waker, and returns Pending. Once the executor drops its handle, that waker is the only thing keeping A alive.
3. Poll 1 of B does the same with 10 ms. The queue is empty, so recv blocks and the thread sleeps. No polling happens while both tasks wait.
4. About 10 ms later B's timer thread calls wake_by_ref. Our Wake impl sends B back into the channel, which wakes the main thread from recv.
5. Poll 2 of B: the deadline has passed, Delay returns Ready, the async block prints and finishes. The executor sets the slot to None. The queue is empty again: back to sleep.
6. At about 20 ms A is woken and polled a second time: Ready. Four polls for two timers, as predicted. The real output below shows the same order.

**Predict:** `main` also spawns `two` from lesson 2's quiz: two `YieldOnce` awaits, where each YieldOnce calls `wake_by_ref` and returns Pending once. How many polls will the counter log for `two`, and will the thread ever sleep while running it?

*Answer:* **3 polls, and no sleep.** Each Pending is preceded by `wake_by_ref`, which puts `two` straight back into the channel, so `recv` returns at once. Poll 1 stops at the first await, poll 2 at the second, poll 3 finishes: the count lesson 2's quiz predicted. In the real run below all three polls happen within 0.2 ms, before either timer fires.

```
$ cargo run --release      (rustc 1.90, std only)
  0.1 ms  poll 1 of A   -> Pending
  0.2 ms  poll 1 of B   -> Pending
  0.2 ms  poll 1 of two -> Pending
  0.2 ms  poll 2 of two -> Pending
  0.2 ms  poll 3 of two -> Ready
B done
 15.2 ms  poll 2 of B   -> Ready
A done
 30.0 ms  poll 2 of A   -> Ready
```
*Real output. B's 10 ms and A's 20 ms timers fired late: thread::sleep only promises at least that long, and 4 runs gave 11.6 to 15.2 ms for B and 22.0 to 30.0 ms for A.*

The same idea fixes the simplest executor of all, `block_on`, which runs one future on the calling thread. Give the future a waker that holds the thread's handle and calls `unpark`, and replace `yield_now` with [std::thread::park](https://doc.rust-lang.org/std/thread/fn.park.html), which blocks until another thread unparks this one.

park works with a token: `unpark` makes the token available, and `park` consumes it or sleeps until it appears. An `unpark` that races ahead of the `park` therefore makes the next `park` return at once, so lesson 3's lost wakeup cannot happen here. park may also return spuriously, which the loop handles by simply polling again. This is the block_on example in the std `Wake` docs.

```
use std::thread::{self, Thread};

struct ThreadWaker(Thread);
impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) { self.0.unpark(); }
}

fn block_on<F: Future>(f: F) -> F::Output {
    let mut f = pin!(f);
    let waker = Waker::from(Arc::new(ThreadWaker(thread::current())));
    let mut cx = Context::from_waker(&waker);
    loop {
        if let Poll::Ready(v) = f.as_mut().poll(&mut cx) { return v; }
        thread::park(); // sleep until wake() unparks us (or spuriously)
    }
}
```
*A parking block_on. The std docs add that a production version must also cope with unrelated unpark calls and nested block_on calls. The pollster crate and the futures crate's `block_on` are ready-made versions.*

**Animation: Polls needed to finish block_on(delay(50 ms))**
1. Measured, 3 runs each. Lesson 3's spinning block_on polled the Delay 442,094 to 443,235 times in 50 ms: it never stopped asking.
2. The parking block_on polled exactly 2 times: once to start the timer, once after the wake. It took 55.9 to 60.0 ms because the timer thread's sleep overshoots, and the thread was idle meanwhile.

Every piece has a Tokio counterpart, which the next lessons open up:

- the channel: per-worker run queues plus a global queue (lesson 5);
- a `Task` with a Mutex around its future: a heap cell with an atomic state word, so a wake during a poll needs no lock (lesson 5);
- one thread per Delay: one time driver with a timing wheel (lesson 3);
- sleeping in `recv` or `park`: the worker parks in the I/O driver, an `epoll_wait` whose timeout is the next timer (lesson 3).

> **key:** A waker is "a way to put this task back in the queue" plus a reference that keeps the task alive. Everything an executor does while idle follows: if nobody calls wake, nothing is queued and the thread can sleep, at zero cost.

**Quiz:** In our executor, `Wake::wake` is changed to do nothing (and `wake_by_ref` uses the default, which calls `wake`). What happens when the program runs?
A. A and B still finish, just later, because recv polls them periodically
B. Only `two` finishes, because YieldOnce wakes itself
C. The executor notices the missing wake and falls back to busy polling
D. Each task is polled until its first Pending, then recv sleeps forever: nothing is ever sent back to the queue

*Answer:* D. Each task is polled until its first Pending, then recv sleeps forever: nothing is ever sent back to the queue. The channel is the only way back to poll. With a no-op wake, A and B return Pending once and are never re-sent, and `two`'s wake_by_ref also ends in the empty wake, so it stops after poll 1. recv blocks forever: the silent hang the waker contract warns about. YieldOnce does not wake itself in any special way; it only calls the waker it was given.

**Quiz:** Why does each `Task` live in an `Arc` rather than a `Box`?
A. The queue and every stored waker each need to own a reference, and the task must stay alive until the last one is dropped
B. Box cannot hold a future
C. Arc makes the future run faster by avoiding the Mutex
D. Waker::from only accepts Box

*Answer:* A. The queue and every stored waker each need to own a reference, and the task must stay alive until the last one is dropped. A Box has one owner. Here the channel, the timer thread's waker and the executor's local variable all point to the same task at once, and any of them may be the last to let go. Arc's reference count frees the task exactly when the last waker or queue entry is dropped, which is also what Waker's clone and drop map to.

## Lesson 5: Inside Tokio's scheduler: queues, global-queue checks, the task cell

A Tokio **task** is a spawned top-level future plus bookkeeping, and the docs call tasks green threads: scheduled by the runtime instead of the OS, so switching between them needs no kernel context switch ([tokio::task](https://docs.rs/tokio/latest/tokio/task/index.html)). Tokio offers two schedulers:

- **Current-thread**: all tasks run on the one thread that calls `block_on`.
- **Multi-thread** (the default): a pool of worker threads, by default one per CPU core, using **work stealing**.

Why not one shared queue for all workers? Every push and pop would contend on it. Tokio's 2019 scheduler rewrite ([Making the Tokio scheduler 10x faster](https://tokio.rs/blog/2019-10-scheduler)) instead gives each worker its own **local queue** and adds a shared **global queue**. Today's multi-thread scheduler (the docs warn the details may change):

- A local queue holds at most **256** tasks. If it overflows, half of them move to the global queue.
- A worker takes from its local queue first. It checks the global queue when the local queue is empty, and also every `global_queue_interval` scheduler ticks (worked out below).
- With both empty, a worker **steals half** of another worker's local queue.
- Each worker also has a **LIFO slot**: room for exactly one task that runs next, ahead of the queue.
- It checks for I/O and timer events when nothing is runnable, or after **61** tasks in a row (`event_interval`).

The ring buffer, steal and wake-throttling mechanics are taught in the optional work-stealing-thread-pools course (lessons 5 and 6); this lesson keeps the summary.

**Animation: Inside a multi-thread Tokio runtime**
1. Each worker thread runs tasks from its own local queue. Most pushes and pops touch only that queue, so workers rarely contend.
2. A task woken on a worker thread (here by the driver run on worker 0) goes into that worker's own run queue. A task woken from a thread outside the runtime goes to the global queue.
3. Worker 0 is flooded. When its local queue would exceed 256 tasks, half of them move to the global queue, where any worker can pick them up.
4. Worker 1 ran dry. It checks the global queue, and if that is empty too, steals half of worker 0's local queue. Idle cores pull work to themselves.

The global-queue interval tunes itself. If you do not set it, each worker tunes it from its mean task poll time so that a check happens about every **200 microseconds**, clamped to between 2 and 127 tasks (`TARGET_GLOBAL_QUEUE_INTERVAL` in [stats.rs](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/scheduler/multi_thread/stats.rs)). The `tokio::runtime` module docs still say 10 ms, but the source uses 200 microseconds. The mean is an exponentially weighted moving average (EWMA): each new poll time pulls the average a fixed fraction of the way toward itself, 0.1 per poll here, so recent polls count most.

$$
N = \operatorname{clamp}\!\left(\left\lfloor \frac{200\,\mu s}{\overline{t}_{\text{poll}}} \right\rfloor,\ 2,\ 127\right)
$$
*Example: with a 5 microsecond mean poll, 200 / 5 = 40 tasks between checks. The estimate starts at 200 / 61 microseconds, so a fresh worker begins at the old fixed default of 61.*

**Animation: Tasks between global-queue checks vs mean poll time**
1. Tokio's target of 200 microseconds. Fast polls (under about 1.6 microseconds) hit the cap of 127 tasks; slow polls (over about 67 microseconds) hit the floor of 2, so the global queue is checked every other task.
2. If the target really were the 10 ms the module docs state, the cap of 127 would apply to every mean poll time below about 79 microseconds, almost every service. The source's 200 microseconds is what you get today.

The **LIFO slot** (last in, first out: the newest task runs first) fixes a latency problem of plain FIFO (first in, first out) queues: when task A sends a message to task B and then waits, B runs next while the message is still hot in cache, instead of queuing behind everything else. To stop two tasks ping-ponging forever, a worker uses the slot at most **3** times in a row, and the coop budget (lesson 7) is not reset for LIFO polls. The current-thread scheduler has no LIFO slot; it checks the global queue every **31** local picks by default.

> **warn:** Tokio guarantees fairness only in a weak sense: if the number of tasks is bounded and no task blocks, every woken task is eventually scheduled. It does **not** promise round-robin order. Two ready tasks A and B may see A scheduled five times before B, even if A calls `yield_now`, a future that returns `Pending` once after arranging its own wakeup, so the scheduler may run something else first.

What is a task in memory? `tokio::spawn` allocates one heap **cell** per task ([core.rs](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/task/core.rs)) with three parts:

- a **header**: an atomic **state word**, a pointer to the next task (so the global queue can link tasks without allocating), and a pointer to a vtable of functions specific to this future type (poll, schedule, dealloc, read the output, shutdown);
- the **core**: a handle to the scheduler, the task id, and a stage that holds the future (`Running`), then its output (`Finished`) until the JoinHandle takes it (`Consumed`);
- a **trailer**: the waker of whoever awaits the JoinHandle.

A Tokio waker points at the header, so waking a task is an atomic update of the state word, not a lock as in lesson 4's executor.

The state word ([state.rs](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/task/state.rs)) packs flags into its low bits: RUNNING, COMPLETE, NOTIFIED (the task is in a run queue, or must be put back in one), JOIN_INTEREST (a JoinHandle exists), JOIN_WAKER and CANCELLED. The remaining bits are a reference count. A new task starts with 3 references (the runtime's list of owned tasks, the run queue entry, the JoinHandle) plus JOIN_INTEREST and NOTIFIED. Every change is one atomic read-modify-write. That settles a case lesson 3 did not cover: a wake that arrives while the task is being polled.

**Animation: One task's state word through a wake during its poll**
1. Just spawned: 3 references, JOIN_INTEREST and NOTIFIED set, sitting in a run queue. Simplified: every stored waker also holds a reference, left out of these counts.
2. A worker pops it. One atomic update sets RUNNING and clears NOTIFIED, so any wake from now on is visible.
3. Mid-poll, another thread wakes it (a channel send). The task is RUNNING, so the wake only sets NOTIFIED and pushes nothing: the worker polling it is responsible.
4. Two more wakes arrive. NOTIFIED is already set, so both are no-ops. However many wakes arrive, the task can be queued at most once.
5. The poll returns Pending. Clearing RUNNING finds NOTIFIED set, so the worker itself reschedules the task once, at the back of its local queue (Tokio calls this yield_now).
6. Next poll returns Ready: RUNNING off, COMPLETE on, output stored for the JoinHandle. The owned-task entry and the poller drop their references; the JoinHandle holds the last one.

**Quiz:** While a worker is polling task T, three other threads call `wake()` on wakers for T. How many times does T enter a run queue, and who puts it there?
A. Three times, once by each waking thread
B. Never: wakes that arrive during a poll are dropped
C. Once, by the worker that polled it, after the poll returns
D. Once, immediately, by the first waking thread

*Answer:* C. Once, by the worker that polled it, after the poll returns. The first wake sets NOTIFIED and sees RUNNING, so it pushes nothing; the other two see NOTIFIED already set and do nothing. When the poll returns Pending, the worker's transition to idle finds NOTIFIED and reschedules T once. So T is never polled on two threads at once and never sits in a queue twice.

**Quiz:** Why does Tokio use per-worker local queues plus stealing instead of a single shared run queue?
A. A shared queue cannot hold more than 256 tasks
B. Most pushes and pops then touch only the worker's own queue, avoiding contention on one shared structure, while stealing still balances load
C. Stealing guarantees strict FIFO order across the whole runtime
D. Local queues let the OS preempt long-running tasks

*Answer:* B. Most pushes and pops then touch only the worker's own queue, avoiding contention on one shared structure, while stealing still balances load. A single queue is simple but every worker contends on it. Sharding into local queues removes most contention; work stealing (and the global queue for overflow and outside wakeups) keeps idle workers busy. Ordering becomes looser, which Tokio's docs say explicitly.

## Lesson 6: What spawn demands: Send, 'static, Pin and locks across await

Lesson 5 showed workers stealing tasks from each other. That freedom has a price, written in the signature of [tokio::spawn](https://docs.rs/tokio/latest/tokio/task/fn.spawn.html): `F: Future + Send + 'static`, and the output must be `Send + 'static` too. Start with the first error almost everyone meets.

```
let v = vec![1, 2];
tokio::spawn(async { println!("{:?}", v); io().await; });

error[E0373]: async block may outlive the current function,
              but it borrows `v`, which is owned by the current function
```
*Compiled with rustc 1.90 and Tokio 1.54.1 (io() is an async fn that yields once). Writing async move instead, so the block owns v, compiles.*

**'static** means the future may not borrow anything that could be freed while it still runs (the ownership course's meaning: the type holds no references that can expire). A spawned task can outlive the function that spawned it, so it must own its data: move it in, or share it through an `Arc`.

**Send** means a value may be moved to another thread. A stealing worker may resume the task on a different thread after any `.await`; lesson 8 logs this happening: one spawned future is polled first on thread 3 and then on thread 2. Combine that with lesson 2's rule (a future stores what is in scope across an await): **a future is Send only if everything it holds across an await is Send.**

```
let mut g = m2.lock().unwrap();   // a std::sync::MutexGuard
*g += 1;
do_io().await;
*g += 1;

error: future cannot be sent between threads safely
  = help: within `{async block}`, the trait `Send` is not
          implemented for `std::sync::MutexGuard<'_, i32>`
note: future is not `Send` as this value is used across an await
   |    do_io().await;
   |            ^^^^^ await occurs here, with `mut g` maybe used later
note: required by a bound in `tokio::spawn`
   |        F: Future + Send + 'static,
```
*The second error everyone meets: a std MutexGuard alive across an await. Real compiler output, trimmed.*

The fix is to end the guard's scope before the await: `{ let mut g = m.lock().unwrap(); *g += 1; }` and then `do_io().await`. Surprisingly, calling `drop(g);` before the await is **not** enough: we compiled it and got the same error on rustc 1.90, as the [Tokio tutorial](https://tokio.rs/tokio/tutorial/shared-state) warns, because writing through the guard borrowed it, and the compiler conservatively keeps a borrowed local alive until its scope ends. `Rc` works the same way: an Rc alive across an await makes the future !Send (not Send), one confined to a block between awaits is fine, and `Arc` is the type to use when it must cross. The tutorial's tidiest shape is to lock only inside a non-async method, so a guard never appears in an async function at all.

Why not just make the future not need Send? Because a std mutex held across an await is also a **deadlock** in waiting. Task A locks, reaches an await and returns Pending, still holding the lock. The worker then polls task B, which calls `lock()`, a blocking call (on Linux, std's Mutex sleeps in a futex system call). B now holds the thread while it waits for A, and A can release the lock only when that thread polls it again. Some mutex crates have Send guards, so this compiles, and then hangs.

**Animation: A std mutex held across an await, one thread**
1. Model, current-thread runtime. Task A locks a std Mutex, starts a read and reaches an await: Pending. It returns to the scheduler still holding the lock.
2. The only thread polls task B, which calls lock(). That is a blocking call: B sleeps inside its poll and the thread sleeps with it.
3. A's read completes at 3 ms and its waker queues it, but no thread is free to poll A, so A never reaches the line that unlocks. Deadlock, with no error.

So which mutex? Tokio's own docs: contrary to popular belief, the ordinary std Mutex is fine and often preferred in async code, as long as the lock is held briefly and never across an await; it is cheaper. [tokio::sync::Mutex](https://docs.rs/tokio/latest/tokio/sync/struct.Mutex.html) is an async mutex: `lock().await` returns Pending instead of blocking, and its guard may be held across awaits. Its main use is shared access to an I/O resource such as a database connection; it grants the lock in FIFO order and costs more. When a std mutex is contended, the tutorial suggests a dedicated task that owns the state and receives requests over a channel, or **sharding**: N mutexes, each guarding part of the keys.

Some types are !Send on purpose, such as `Rc` and `RefCell`. To run futures that hold them, Tokio offers a [LocalSet](https://docs.rs/tokio/latest/tokio/task/struct.LocalSet.html): a set of tasks that all run on one thread, spawned with `tokio::task::spawn_local`, which drops the Send bound but keeps 'static. The LocalSet runs on the thread that calls `block_on`, for example through `run_until`. The current-thread runtime also runs everything on one thread, but plain `tokio::spawn` still requires Send there; use spawn_local for !Send tasks. Send also matters in traits: since Rust 1.75 a trait can declare an `async fn`, but generic code cannot require the future it returns to be Send, which `tokio::spawn` needs. The usual workarounds are the `trait-variant` crate, which declares a Send version of the trait, or the older `async-trait` crate, which boxes every returned future; async closures followed in Rust 1.85.

Now the `pin!` that lesson 3 used without explanation. The [std::pin](https://doc.rust-lang.org/std/pin/index.html) docs name the state machines the compiler generates for async fns as a key example of **self-referential** types: values that contain a pointer to another part of themselves. Take `async { let buf = [0u8; 4]; let r = &buf; io().await; use_it(r); }`. The borrow r lives across the await, so the state stores both buf and r, and r holds the address of buf inside the same value.

**Animation: Why a self-referential future must not move**
1. The future's state at address 0x1000 holds buf (4 bytes) and r, a borrow of buf that lives across the await. r stores the address 0x1000.
2. Moving a value in Rust copies its bytes. Copied to 0x2000, r still says 0x1000: it points at the old place, which is now freed or reused. That is a dangling pointer.
3. Pin forbids that move: once the future is pinned and polled, it stays at 0x1000 until it is dropped, so r stays valid. poll takes Pin<&mut Self> to carry that promise.

Pin only restricts types that care. **Unpin** is an auto trait (the compiler implements it for a type when all its fields have it) marking types that are safe to move even when pinned: integers, `Box`, `String` and most hand-written futures. Compiler-generated futures are not Unpin: on rustc 1.90, requiring Unpin of an `async fn` future fails with "cannot be unpinned". Three ways to pin one:

- `std::pin::pin!(fut)` pins it on the current function's stack, so it cannot outlive that call;
- `Box::pin(fut)` pins it on the heap; the resulting `Pin<Box<_>>` is itself Unpin, so the box can be moved freely;
- `tokio::pin!(fut)`, Tokio's macro for the same stack pinning.

You need them when you poll a future by hand, or poll one future from several places, as `&mut fut` in a select! loop (lesson 8).

Four futures passed to `tokio::spawn` (`io()` is an async fn that yields once):

1. `async move { io().await; println!("{:?}", v); }` where v is a local `Vec`
2. `async { let r = Rc::new(5); io().await; println!("{}", r); }`
3. `async move { { let mut g = m.lock().unwrap(); *g += 1; } io().await; }` where m is an `Arc<std::sync::Mutex<i32>>`
4. `async move { let mut g = m.lock().await; *g += 1; io().await; }` where m is an `Arc<tokio::sync::Mutex<i32>>`

**Quiz:** Which of the four snippets above compile? (We compiled all four with rustc 1.90 and Tokio 1.54.1.)
A. Only 1
B. 1 and 4
C. All four: Send is only checked at run time
D. 1, 3 and 4

*Answer:* D. 1, 3 and 4. 1 moves v in, so the future owns it. 2 holds an Rc across the await, so the future is !Send. 3 ends the std guard's scope before the await, so nothing !Send crosses it. 4 holds a Tokio MutexGuard across the await, which is Send because the Tokio mutex is designed for that. Send is a compile-time property of the future's type.

**Quiz:** Request handlers share a cache: a HashMap behind a mutex. Each handler locks it, reads or inserts one entry, and unlocks, with no await while locked. Which is the best default?
A. tokio::sync::Mutex, because any lock used in async code must be async
B. A RefCell inside an Arc
C. std::sync::Mutex (or parking_lot), locked in a short scope with no await inside
D. No lock at all: let each worker thread keep its own copy

*Answer:* C. std::sync::Mutex (or parking_lot), locked in a short scope with no await inside. Tokio's docs say the std mutex is fine and often preferred when the lock is held briefly and not across an await, and it is cheaper than the async one. RefCell is !Sync, so it cannot be shared between threads. Per-thread copies would disagree with each other, because tasks move between workers.

> **key:** tokio::spawn wants a future it can move to another thread and keep for as long as it likes: own your data ('static) and hold only Send values across each await. A std MutexGuard or an Rc alive at an await breaks that, and the fix is a smaller scope, not a different runtime.

## Lesson 7: Cooperative scheduling: blocking, budgets and finding the blocker

Tokio tasks are **cooperatively** scheduled: a task runs until its `poll` returns, which happens only at an `.await` that is not ready. The OS can preempt a *thread*, but Tokio cannot preempt a *task*. Rust's async state machines give an executor no way to inject yield points, as the Tokio team explains in its [preemption post](https://tokio.rs/blog/2020-04-preemption).

So anything that holds a worker thread without reaching a pending `.await` stalls every other task waiting for that thread. Two common culprits: **blocking calls** such as `std::thread::sleep`, synchronous file or database APIs, or a blocking mutex held for long; and **long CPU work** such as hashing a big file or parsing a huge JSON body.

**Animation: One blocking call on a current-thread runtime**
1. Model: B and C have timers that expire at 10 ms and 20 ms and need 1 ms of work each. A calls std::thread::sleep(50 ms) and holds the only thread from 0 to 50 ms.
2. B's timer fired at 10 ms and C's at 20 ms, but nobody could poll them. They run at 50 to 51 and 51 to 52 ms: 40 ms and 31 ms late.
3. With tokio::time::sleep(50 ms).await, A returns Pending and frees the thread. B runs at 10 to 11 ms and C at 20 to 21 ms, right on time; A still finishes at 50 ms.

How long is too long? Alice Ryhl, a Tokio maintainer, gives a rule of thumb of **no more than 10 to 100 microseconds between `.await`s**, depending on the application ([Async: What is blocking?](https://ryhl.io/blog/async-what-is-blocking/)). Ryhl also notes the trap: on a multi-thread runtime with about 8 cores, a few blocking tasks go unnoticed in local tests and then exhaust every worker under real load.

The opposite failure exists too: a task that is **never** pending. Under load, an echo loop's socket may always have more data, so `read().await` is always ready and the task never yields. Since Tokio 0.2.14 every task gets an operation **budget of 128** per scheduling. Each Tokio resource operation (socket, timer, channel) spends one unit. At zero, a Tokio resource returns Pending as if it were not ready, and it also arranges for the task's own waker to be woken (Tokio defers that wake until the worker next checks its driver). That keeps lesson 3's contract: the task yields, goes back into the run queue behind the others, and runs again with a fresh budget instead of hanging. The Tokio post reports tail latencies (the latency of the slowest requests, such as the 99th percentile) dropping by almost 3x in some cases. To measure the budget's effect, Tokio offers `tokio::task::unconstrained`, a wrapper that turns the budget off for one future.

**Animation: Messages task A took before task B first ran**
1. Measured on Tokio 1.53 (the other runs use 1.54.1; coop is unchanged), current-thread runtime: A drains a channel holding 1,000 ready messages, B is waiting. With the budget, A is forced to yield after 128 receives and B runs.
2. Wrapped in unconstrained, A's receives never run out of budget, so A consumed all 1,000 messages before B ran once. Draining 1,000 messages with the budget takes 8 turns (7 x 128 + 104).

> **warn:** The budget only helps tasks that keep awaiting **Tokio** resources. It cannot interrupt a tight CPU loop or a blocking call, and the Tokio team has said it will not detect blocked workers and add threads automatically. Fixing those is your job.

Tools for work that cannot avoid blocking:

- `tokio::task::spawn_blocking(closure)` runs a closure on a separate **blocking pool** and returns a handle you can `.await`. Threads are added on demand up to `max_blocking_threads`, **512** by default, and exit after **10 seconds** idle. Even a current-thread runtime uses this pool.
- Because that limit is large, the docs advise limiting CPU-bound work (for example with a semaphore) or using a CPU pool such as rayon, a Rust data-parallelism library whose default thread pool has one thread per CPU.
- For work that runs indefinitely, use a dedicated `std::thread::spawn` thread instead of occupying a pool thread ([spawn_blocking](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html)).
- `tokio::task::block_in_place(closure)` runs blocking code on the current worker after handing that worker's other tasks to another thread. It works only on the multi-thread runtime and panics on a current-thread one.
- For a computation that should stay on the runtime, split it into chunks and await `tokio::task::yield_now()` between them, every few tens of microseconds; `tokio::task::coop::consume_budget()` yields only once the task's budget is spent.

```
use tokio::task;

async fn handle(path: std::path::PathBuf) -> std::io::Result<u64> {
    // Bad: blocks this worker thread for the whole hash.
    // let digest = hash_file_sync(&path)?;

    // Good: move the blocking work to the blocking pool and await it.
    let digest = task::spawn_blocking(move || hash_file_sync(&path))
        .await
        .expect("blocking task panicked")?;
    Ok(digest)
}
```
*spawn_blocking turns blocking work into something the async task can await. hash_file_sync stands for any synchronous function.*

Cooperative scheduling also defines **cancellation**: a dropped or aborted task stops at the `.await` where it is suspended and never resumes. Lesson 8 shows where that happens without anyone calling abort (select! and timeout) and how it can lose data.

**Finding the blocker** in a running service. A blocked worker shows no error, only latency, so you need a probe. The cheapest is a **heartbeat**: a task that ticks a 10 ms interval and records how late each tick fires. A late tick means no worker was free to poll it. The program below runs that heartbeat on a 2-worker runtime while 0, 1 or 2 tasks make a 200 ms call into a blocking "database driver" (here `std::thread::sleep`).

```
let rt = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(2).enable_all().build().unwrap();
// inside rt.block_on:
let hb = tokio::spawn(async {
    let mut tick = interval(Duration::from_millis(10));
    tick.set_missed_tick_behavior(MissedTickBehavior::Delay);
    tick.tick().await;                     // the first tick is immediate
    let mut worst = Duration::ZERO;
    for _ in 0..50 {
        let before = Instant::now();
        tick.tick().await;
        let late = before.elapsed().saturating_sub(Duration::from_millis(10));
        worst = worst.max(late);
    }
    worst
});
sleep(Duration::from_millis(100)).await;
for _ in 0..blockers {                     // 0, 1 or 2
    tokio::spawn(async { std::thread::sleep(Duration::from_millis(200)) });
}
println!("worst heartbeat lateness {:?}", hb.await.unwrap());
```
*A heartbeat probe (trimmed; full program has the imports and the loop over 0, 1, 2). Real results below.*

**Animation: Worst heartbeat lateness, 2 workers (ms)**
1. Measured with Tokio 1.54.1, 2 runs. With no blocker the 10 ms tick fired at most 1.3 to 2.0 ms late, normal timer slack.
2. One blocked worker went unnoticed: the other worker kept polling the heartbeat (still 2.0 ms). This is Ryhl's trap: a few blocking tasks hide until load reaches the worker count.
3. Two blockers on two workers froze the runtime: the heartbeat fired 199.3 to 199.7 ms late, the length of the blocking call. Every other task waited just as long.

The heartbeat says *that* workers are stuck; two tools say *which* task.

- [RuntimeMetrics](https://docs.rs/tokio/latest/tokio/runtime/struct.RuntimeMetrics.html), from `Handle::current().metrics()`: `num_workers`, `global_queue_depth` (tasks waiting in the global queue) and `worker_total_busy_duration` per worker are stable; a worker busy for a whole sampling window is overloaded or stuck. `worker_mean_poll_time` needs the `tokio_unstable` cfg flag.
- **tokio-console**, a terminal tool that shows what every task is doing ([announcement](https://tokio.rs/blog/2021-12-announcing-tokio-console)): add the console-subscriber crate, build with `RUSTFLAGS="--cfg tokio_unstable"`, and the console lists every task, sortable by total busy time or number of polls, with a histogram of poll durations per task. Its [warnings](https://github.com/tokio-rs/console) include tasks that never yielded and tasks that wake themselves too often. For how a stall like this shows up in p99 and how to measure it without fooling yourself, see the optional tail-latency-coordinated-omission course.

**Predict:** Go back to the 8-core service from the quiz below, whose handlers call a synchronous database driver that takes 200 ms. Under 200 concurrent requests, what would the heartbeat and tokio-console show?

*Answer:* Once 8 queries overlap, every worker is inside one: the heartbeat fires at least 200 ms late, and with hundreds of blocking handlers queued ahead of it, seconds late, which is the multi-second /health spike (our 2-worker run is the start of the same picture), and every worker's busy duration grows by the full sampling window. In tokio-console, sorting by busy time puts the handler tasks at the top, each with polls around 200 ms long instead of microseconds, which names the code that blocks. The fix is in the quiz.

**Quiz:** A Tokio service on 8 cores calls a synchronous database driver directly in each request handler. Load tests with 4 concurrent requests look fine; production with 200 concurrent requests shows multi-second latency spikes even for /health. What is the best fix?
A. Raise event_interval so the I/O driver runs more often
B. Run the driver calls in spawn_blocking (or use an async driver) so worker threads keep polling other tasks
C. Switch to the current-thread runtime to avoid stealing overhead
D. Call tokio::task::yield_now() before each query

*Answer:* B. Run the driver calls in spawn_blocking (or use an async driver) so worker threads keep polling other tasks. Each blocking query pins a worker. With 8 workers, 8 slow queries freeze every other task, including /health. Moving blocking calls to the blocking pool (or an async client) frees the workers. yield_now before the query does not help because the blocking happens after it.

**Quiz:** You wrap a CPU-heavy image resize in spawn_blocking and spawn 2,000 of them at once on an 8-core machine. What is the main risk?
A. Tokio rejects spawn_blocking calls beyond the number of cores
B. The resizes run on the async worker threads and block I/O
C. Up to 512 blocking threads compete for 8 cores, adding memory and switching overhead; a semaphore or a CPU pool like rayon bounds parallelism
D. spawn_blocking tasks are aborted after 10 seconds

*Answer:* C. Up to 512 blocking threads compete for 8 cores, adding memory and switching overhead; a semaphore or a CPU pool like rayon bounds parallelism. The blocking pool grows to max_blocking_threads (512 by default) and queues the rest. That suits blocking I/O but oversubscribes the CPU for compute. The 10 second figure is the idle timeout for pool threads, not a task deadline.

> **key:** Async Rust in one breath: `async fn` compiles to a lazy state machine; `poll` advances it until an await is Pending; the waker plus the epoll-based driver decide when to poll again; Tokio's workers spread tasks with local queues and stealing; and because nothing preempts a task, every task must reach a Pending await often, or move blocking work to `spawn_blocking`.

## Lesson 8: Concurrency inside a task: join!, select! and cancellation safety

There are two ways to run futures at the same time. `tokio::spawn` makes separate tasks: the scheduler runs them independently, possibly in parallel on different workers. `tokio::join!(a, b)` and `tokio::select!` keep **one task** that polls several child futures itself. The [select! docs](https://docs.rs/tokio/latest/tokio/macro.select.html) spell out the consequence: the branches run concurrently but not in parallel, on the same thread, so if one branch blocks the thread, none of the others can continue. For parallelism, spawn each future and join or select on the JoinHandles. The difference is easy to see by logging every poll.

```
// logged(name, t, f) wraps f and prints every poll: time, thread, result.
tokio::join!(logged("a", t, work(10)), logged("b", t, work(30)));
let ha = tokio::spawn(logged("a", t, work(10)));   // work(ms) = sleep(ms)
let hb = tokio::spawn(logged("b", t, work(30)));

join!: a sleeps 10 ms, b sleeps 30 ms
  0.1 ms  a poll 1 on ThreadId(1) -> Pending
  0.1 ms  b poll 1 on ThreadId(1) -> Pending
 12.5 ms  b poll 2 on ThreadId(1) -> Pending
 12.5 ms  a poll 2 on ThreadId(1) -> Ready
 33.5 ms  b poll 3 on ThreadId(1) -> Ready
spawn: same two futures as separate tasks
  0.0 ms  a poll 1 on ThreadId(3) -> Pending
  0.1 ms  b poll 1 on ThreadId(4) -> Pending
 13.0 ms  a poll 2 on ThreadId(2) -> Ready
 32.9 ms  b poll 2 on ThreadId(2) -> Ready
```
*Measured with Tokio 1.54.1, multi-thread runtime with 4 workers. Timers fire a few ms late in this run.*

**Animation: join! versus spawn: who polls what, on which thread**
1. From the measured run. Under join! one task polls both children, all on thread 1 (the main thread, where #[tokio::main] runs its top-level future). Both start and return Pending.
2. a's timer fires and wakes the one task. join! polls both children again: a is Ready, and b gets a poll at 12.5 ms that only returns Pending, a spurious poll from b's point of view.
3. Spawned, each future is its own task: first polled on threads 3 and 4, then resumed on thread 2. Each is polled only when its own timer fires, and the task moved between threads.

Two lessons from that log. Under join!, a's wake woke the whole task, and join! polled **both** children: b got a poll it did not need, which lesson 3 said every future must tolerate. And the spawned futures really did move between threads (a went from thread 3 to thread 2), which is why lesson 6 insisted on Send.

`select!` waits on several branches and returns when the **first** one completes; the docs say it then cancels the remaining branches, which means their futures are dropped. By default it picks a random branch to poll first, for fairness when several are always ready; `biased;` polls them top to bottom instead.

What does cancellation do to a future? Dropping it, or calling `abort` on a task's `JoinHandle` (the handle `tokio::spawn` returns), stops it at the `.await` where it is suspended and runs the destructors of its live locals; it never resumes. That is cheap and clean, but code after that await simply does not run, so a step like "write the record, then update the index" split across two awaits can be cut in half, and Rust has no async destructor that could finish it, so make such steps idempotent or move them into their own spawned task. A `spawn_blocking` closure that has started cannot be aborted at all, because it has no await points. In a select! loop this dropping happens to every losing branch, on every iteration.

Hence **cancellation safety**, defined in the select! docs: if a future has not completed, it must be a no-op to drop it and create it again. The docs list, among others:

- **safe**: `mpsc::Receiver::recv`, `broadcast::Receiver::recv`, `TcpListener::accept`, `AsyncReadExt::read` and `read_buf`, `AsyncWriteExt::write`, `StreamExt::next`;
- **not safe, can lose data**: `read_exact`, `read_to_end`, `read_to_string`, `write_all`;
- **not safe, lose their place in a fair queue**: `Mutex::lock`, `RwLock::read` and `write`, `Semaphore::acquire`, `Notify::notified`.

The rule of thumb from the same docs: cancellation always happens at an `.await`, so check whether your function is still correct if it is restarted while waiting at any of them.

```
let mut tick = interval(Duration::from_millis(20));
let mut buf = [0u8; 8];
loop {
    tokio::select! {
        r = rx.read_exact(&mut buf) => { r?; records.push(buf); }
        _ = tick.tick() => { /* send a heartbeat, check a flag ... */ }
    }
}
// The writer sends AAAA, waits 30 ms, sends BBBB and CCCC together,
// waits 30 ms, sends DDDD (current-thread runtime).
```
*A record reader with a periodic tick in the same loop. Each iteration creates a fresh read_exact future.*

**Predict:** The tick fires every 20 ms, the halves arrive 30 ms apart, so the tick often wins while read_exact holds half a record. What does the reader end up with?

*Answer:* We ran it 5 times and got the same result each time: **one record, `BBBBCCCC`, then an `early eof` error.** Each time the tick won, the read_exact future was dropped together with the 4 bytes it had already taken from the stream. AAAA was lost; the next read started mid-record and glued BBBB to CCCC; the last read got DDDD and then hit the end of the stream. Nothing reported the loss until the stream ended, and on a long-lived connection it would simply be misframed data.

```
loop {
    let read = rx.read_exact(&mut buf);
    tokio::pin!(read);                    // one future per record
    loop {
        tokio::select! {
            r = &mut read => { r?; break; } // poll it, never drop it early
            _ = tick.tick() => { /* heartbeat */ }
        }
    }
    records.push(buf);
}

// Output in 5 of 5 runs: records = ["AAAABBBB", "CCCCDDDD"]
```
*The fix: create the read once per record, pin it, and poll it through &mut inside the loop, so a lost race no longer drops it.*

The other fix is to move the reading into its own task that sends complete records over an mpsc channel, whose `recv` is cancellation safe. [timeout](https://docs.rs/tokio/latest/tokio/time/fn.timeout.html) is the same race in disguise: a select between your future and a `Sleep`. On expiry it returns an error and the future is cancelled, so `timeout(d, sock.read_exact(&mut buf))` can lose a partial record. Cancelling something unsafe is not always wrong: the docs point out that at shutdown you probably do not care about half-read data.

Spawned tasks need managing too. A [JoinHandle](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html) **detaches** its task when dropped: the task keeps running and its output is thrown away. `abort()` cancels it, and a panic inside the task is caught by Tokio and comes back as a `JoinError` when you await the handle. A [JoinSet](https://docs.rs/tokio/latest/tokio/task/struct.JoinSet.html) holds a group of tasks and returns their results in completion order through `join_next`. Dropping the set aborts every task still in it, which ties the group's lifetime to one scope.

```
let mut set = JoinSet::new();
for ms in [30u64, 10, 20] {
    set.spawn(async move { sleep(Duration::from_millis(ms)).await; ms });
}
set.spawn(async { panic!("boom") });
let slow = set.spawn(async { sleep(Duration::from_secs(60)).await; 60 });
slow.abort();                                     // an AbortHandle
while let Some(res) = set.join_next().await {
    match res {
        Ok(ms) => println!("finished: {ms} ms task"),
        Err(e) if e.is_panic() => println!("JoinError: task panicked"),
        Err(e) if e.is_cancelled() => println!("JoinError: task was aborted"),
        Err(e) => println!("other: {e}"),
    }
}

JoinError: task was aborted
JoinError: task panicked
finished: 10 ms task
finished: 20 ms task
finished: 30 ms task
```
*Real output (the panic message Tokio prints to stderr is left out). Results arrive in completion order, not spawn order; the aborted and the panicking task come back as JoinErrors.*

Shutting down a whole service gracefully has three parts in the Tokio guide on [graceful shutdown](https://tokio.rs/tokio/topics/shutdown): decide when (for example on `tokio::signal::ctrl_c`), tell every task, and wait for them. To tell, use tokio-util's `CancellationToken`: clones share one state, `cancel()` resolves every `cancelled()` future, and a child token is cancelled with its parent but not the other way round. To wait, use a `TaskTracker`: after `close()`, `wait()` resolves once every tracked task has exited.

```
let token = CancellationToken::new();          // tokio-util
let tracker = TaskTracker::new();
for id in 0..3u64 {
    let token = token.clone();
    tracker.spawn(async move {
        let mut done = 0;
        loop {
            tokio::select! {
                _ = token.cancelled() => break,
                _ = sleep(Duration::from_millis(10 * (id + 1))) => done += 1,
            }
        }
        sleep(Duration::from_millis(5)).await;    // finish in-flight work
        println!("worker {id} stopped after {done} jobs");
    });
}
sleep(Duration::from_millis(65)).await;          // stands in for ctrl_c()
token.cancel();
tracker.close();
match timeout(Duration::from_secs(1), tracker.wait()).await {
    Ok(()) => println!("all workers drained"),
    Err(_) => println!("deadline hit, exiting anyway"),
}

worker 1 stopped after 3 jobs
worker 2 stopped after 2 jobs
worker 0 stopped after 5 jobs
all workers drained
```
*Real output (Tokio 1.54.1, tokio-util 0.7). Worker 0 did 5 jobs rather than 65 / 10 = 6 because its 10 ms sleeps overshoot slightly.*

**Animation: Graceful shutdown: decide, tell, wait**
1. main spawns the workers through the tracker, and each worker gets a clone of the token. All clones share one cancellation state.
2. Decide, then tell: a signal arrives (ctrl_c in a real service) and main calls cancel(), which resolves every cancelled() future at once.
3. React: in each worker's select! loop the cancelled branch wins, so the job branch is dropped. Workers finish in-flight work and return.
4. Wait: close() then wait() resolves once every tracked task has exited. Wrapping it in timeout means one stuck task cannot keep the process alive forever.

**Quiz:** Which select! loop can silently lose data when the other branch wins?
A. `msg = rx.recv() => handle(msg), _ = token.cancelled() => break`
B. `n = sock.read(&mut buf) => use_bytes(n), _ = tick.tick() => beat()`
C. `r = sock.read_exact(&mut hdr) => parse(hdr), _ = tick.tick() => beat()`
D. None of them: select! lets a started branch finish before cancelling it

*Answer:* C. `r = sock.read_exact(&mut hdr) => parse(hdr), _ = tick.tick() => beat()`. mpsc recv and AsyncReadExt::read are listed as cancellation safe: if dropped, recv loses no message and read has either copied bytes into buf (and completed) or taken nothing. read_exact may have consumed part of the header when the tick wins, and those bytes vanish with the dropped future. select! never waits for losing branches; it drops them.

**Quiz:** A request handler spawns a task to write an audit log entry and immediately drops the JoinHandle. What happens to the task?
A. It keeps running to completion; only its output is discarded
B. It is aborted at its next await
C. It panics with a JoinError
D. It pauses until someone awaits a clone of the handle

*Answer:* A. It keeps running to completion; only its output is discarded. The JoinHandle docs: a JoinHandle detaches the associated task when it is dropped, so the task continues running in the background. A JoinSet, by contrast, aborts its tasks when it is dropped. If the audit write must finish before shutdown, track it, for example with a TaskTracker.

> **warn:** Every select! loop is a cancellation point for every branch that loses. Before putting a future in one, ask: if this is dropped at its await and created again, is anything lost? If yes, pin it outside the loop or move it into its own task.

## Lesson 9: Other answers: goroutines, virtual threads and completion-based I/O

Lesson 1 named two designs: stackful coroutines that keep their own stack, and stackless ones like Rust's futures. Everything since has been the stackless side. Two big runtimes chose differently, and one more question, readiness versus completion I/O, changes what a Rust runtime looks like.

A tiny example to keep in mind: a loop that computes and never awaits. Lesson 7 showed it freezing a Tokio worker. What does Go do?

Go's goroutines are green threads: preemptively scheduled tasks with their own stacks, which many people count as stackful coroutines ([Why async Rust?](https://without.boats/blog/why-async-rust/) discusses the naming). Each starts small: the minimum stack, the runtime constant `stackMin`, is 2048 bytes ([runtime/stack.go](https://github.com/golang/go/blob/master/src/runtime/stack.go)), and since Go 1.19 the runtime may start new goroutines at the historic average stack size instead. When a function needs more, the runtime allocates a stack twice as large and copies the old one over. Copying moves every stack variable, so pointers into the stack must be rewritten; Go can do that because pointers into a goroutine's stack only exist in that same stack. Since [Go 1.14](https://go.dev/doc/go1.14) goroutines are also **asynchronously preemptible**: loops without function calls no longer deadlock the scheduler, at the cost of more signals on Unix. How the G/M/P scheduler queues and steals goroutines is in the optional work-stealing-thread-pools course (lesson 5).

```
package main

import ("fmt"; "runtime"; "time")

func spin(n *uint64) {
    for { *n++ } // no function calls: no cooperative yield point
}

func main() {
    runtime.GOMAXPROCS(1) // one P (Go's slot for running Go code): one thread
    var n uint64
    go spin(&n)
    runtime.Gosched() // let the spinner start
    start := time.Now()
    time.Sleep(10 * time.Millisecond)
    fmt.Printf("main woke after %.1f ms while a tight loop ran\n",
        float64(time.Since(start).Microseconds())/1000)
}

$ ./gop                                 # Go 1.24.2, 3 runs
main woke after 24.7 ms while a tight loop ran
main woke after 24.3 ms while a tight loop ran
main woke after 29.4 ms while a tight loop ran
$ GODEBUG=asyncpreemptoff=1 ./gop       # no output; killed by a 3 s timeout
```
*Built and run with Go 1.24.2. Times include the 10 ms sleep plus the wait for the runtime to preempt the loop.*

**Animation: A tight loop and a 10 ms sleeper on one thread**
1. Go with GOMAXPROCS=1. main sleeps 10 ms while a goroutine spins without any function call. The sleep ends at 10 ms, but the only P is busy.
2. Measured: main woke after 24.3 to 29.4 ms. The runtime preempted the loop asynchronously with a signal and ran main. Late, but it ran; the spinner then continues.
3. With GODEBUG=asyncpreemptoff=1 the loop is never interrupted and main never prints. A Tokio task looping without awaits behaves the same way on its worker (lesson 7): nothing can preempt it.

Because any goroutine can be preempted and any call may block, Go has no **function coloring**, the complaint that an async function must be called in a different way (awaited) from a normal one. There is no async keyword in Go and no spawn_blocking: a goroutine that blocks in a system call gives up its scheduling slot to another OS thread (work-stealing-thread-pools, lesson 7). The costs are a runtime in every binary, stacks the runtime must scan and copy, and expensive calls into C, which must run on an OS thread stack rather than a goroutine's. The cost of cancellation moved too: a goroutine cannot be stopped from outside, so code passes a `context.Context` by hand and checks it, where Rust cancels a future by dropping it at an await.

Java's answer, [JEP 444](https://openjdk.org/jeps/444) (a JDK Enhancement Proposal, final in JDK 21, the Java Development Kit release), is **virtual threads**: ordinary `Thread` objects that the JDK schedules instead of the OS. The scheduler is a work-stealing ForkJoinPool in FIFO mode with, by default, one platform (OS) thread per available processor. Running a virtual thread **mounts** it on a platform thread, its carrier. When it blocks on I/O or a JDK primitive such as `BlockingQueue.take()`, it **unmounts** and frees the carrier, and its stack lives in the garbage-collected heap as stack chunk objects that grow and shrink. Some operations, such as many file system calls, capture the carrier instead, and the scheduler then temporarily adds a platform thread to compensate. The scheduler does not time-slice, so like Tokio it cannot take the carrier away from a CPU loop.

In JDK 21 a virtual thread that blocks inside a `synchronized` block or a native method stays **pinned** to its carrier, which blocks the OS thread too, and the scheduler does not add threads to compensate. [JEP 491](https://openjdk.org/jeps/491) (delivered in JDK 24, and so in the JDK 25 long-term-support release) lets virtual threads block in synchronized code without pinning. A few cases still pin: native code that calls back into Java and blocks, blocking while loading a class or inside a class initializer (both because of a native frame on the stack), and waiting for another thread to initialize a class, which blocks inside the JVM.

Why did Rust go stackless? It once had green threads and removed them in late 2014, before 1.0. Its stacks could not start small and grow by copying like Go's, because Rust lets pointers into a stack live anywhere (the heap, another thread's stack), and tracking them is the job of a garbage collector, which Rust does not have. Segmented stacks, linked lists of stack chunks, cost an allocation whenever a call in a hot loop crossed a chunk boundary. The green-thread abstraction was not zero-cost, and calls into C stayed costly, both at odds with embedding Rust in other programs or running it on small devices. A compiled future avoids all of this: boats (the Rust contributor who writes the without.boats blog, whose Why async Rust? post this paragraph follows) calls it a "perfectly sized stack", exactly as large as the state it holds across awaits, with no runtime in the language. The price is coloring: async functions must be awaited, and blocking code needs spawn_blocking.

Now readiness versus completion, the reactor and proactor patterns from epoll-event-loops (lesson 9), seen from Rust. Tokio, like the epoll loop it wraps, uses a **readiness** API: the kernel says a socket is ready, then the task calls `read(2)` and lends the buffer only for that call. io_uring is a **completion** API: you submit "read into this buffer" and the kernel performs the I/O later and reports when it is done (the rings themselves are in the optional io-uring course). That clashes with how Rust cancels: a future is cancelled by dropping it, but dropping it does not stop the kernel. Blocking in the destructor until the I/O finishes is no fix, because Rust lets any value be leaked without running its destructor. boats's conclusion in [Notes on io-uring](https://without.boats/blog/io-uring/): the kernel must logically **own** the buffer.

**Animation: Readiness, completion, and a cancelled read**
1. Readiness (Tokio on epoll): the kernel only says the socket is readable. The task then calls read(2), lending the buffer just for that call.
2. Cancelling here is free: if the future is dropped before read(2), the kernel never touches the buffer. A readiness event can simply be ignored.
3. Completion (io_uring): the task submits read into this buffer. The kernel keeps the address and will write into it later, whenever the I/O completes.
4. Now the future is dropped, say a select! lost. Dropping it does not stop the kernel, which later writes into memory the program may already reuse: a data race with the kernel.
5. The sound design: the kernel owns the buffer. read_at(buf) moves the Vec into the operation and hands it back with the result, so user code cannot touch it in between.

```
// Linux only and needs a recent kernel.
// From the tokio-uring README.
use tokio_uring::fs::File;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    tokio_uring::start(async {
        let file = File::open("hello.txt").await?;
        let buf = vec![0; 4096];
        // The buffer is passed by ownership and submitted to the kernel.
        // When the operation completes, we get the buffer back.
        let (res, buf) = file.read_at(buf, 0).await;
        let n = res?;
        println!("{:?}", &buf[..n]);
        Ok(())
    })
}
```
*tokio-uring's owned-buffer API: read_at takes the Vec by value and returns it with the result. It runs only on Linux.*

Completion runtimes in Rust therefore take owned buffers, and they are usually **thread-per-core** rather than work-stealing. A tokio-uring runtime is a Tokio current-thread runtime plus an io_uring driver; to use more cores you start more threads, each with its own runtime. [glommio](https://github.com/DataDog/glommio) describes itself as a cooperative thread-per-core crate for Linux based on io_uring, and [monoio](https://github.com/bytedance/monoio) as a thread-per-core runtime where tasks need not be Send, since data never leaves its thread at an await, unlike on work-stealing runtimes such as Tokio. The trade: no Send bounds and no cross-core locking, but also no stealing, so balancing load across cores is your job. glommio and tokio-uring are Linux only, and monoio uses io_uring only on Linux (it falls back to epoll, or kqueue on macOS); [tokio-uring](https://github.com/tokio-rs/tokio-uring)'s README warns it needs a very recent kernel (5.4 does not work, 5.11 does). Tokio itself has an unstable `io-uring` feature (Linux only, behind the `tokio_unstable` flag) that uses io_uring for some `tokio::fs` operations. The tokio-uring crate's last release was 0.5.0 in May 2024, so check its maintenance status; [compio](https://github.com/compio-rs/compio) is another actively developed completion-based runtime.

Other languages sit on the same map. JavaScript, Python, C# and Kotlin, like C++20 and Rust, use stackless coroutines: only the async function's own frame is suspended, while Go goroutines and Java virtual threads are stackful. They differ in when work starts: calling an async function in JavaScript or C# runs its body at once, up to the first await, while a Rust future or a Python coroutine object does nothing until it is awaited or scheduled (Python's `asyncio.create_task` schedules one).

> **key:** Same problem, three answers. A waiting task costs a growable stack (goroutine, 2 KiB minimum), heap stack chunks (virtual thread) or exactly its future's size (Tokio task). Go preempts with signals; virtual threads and Tokio do not time-slice. Blocking calls are fine in Go and, since JDK 24 mostly, in virtual threads; Tokio needs spawn_blocking and pays with async/await and Send rules. Completion I/O adds one more rule for Rust: the kernel must own the buffer.

**Quiz:** On JDK 24, a service runs each request on a virtual thread, and a legacy driver reads from a socket inside a `synchronized` method. What happens to the carrier while the read waits?
A. It stays blocked, because synchronized always pins a virtual thread
B. The JVM time-slices the virtual thread off the carrier after 10 ms
C. The JVM adds a carrier thread for every pinned virtual thread
D. The virtual thread unmounts and the carrier runs other virtual threads; JEP 491 removed pinning in synchronized

*Answer:* D. The virtual thread unmounts and the carrier runs other virtual threads; JEP 491 removed pinning in synchronized. Pinning in synchronized was the JDK 21 behavior from JEP 444, where the scheduler also did not compensate by adding threads. JEP 491, delivered in JDK 24, lets a virtual thread that blocks in synchronized code release its carrier. There is no time-slicing in either version.

**Quiz:** A storage engine on Linux is bound by NVMe I/O, wants io_uring, and already shards its data by core. Which design fits best?
A. A thread-per-core completion runtime such as glommio or monoio, with buffers owned by the operation
B. Tokio's multi-thread runtime, passing borrowed &mut slices to io_uring
C. Go with GODEBUG=asyncpreemptoff=1 to avoid signals
D. Java virtual threads, so the I/O can stay synchronous

*Answer:* A. A thread-per-core completion runtime such as glommio or monoio, with buffers owned by the operation. Per-core sharding matches thread-per-core runtimes, which need no Send and no stealing, and owned buffers are the sound way to hand memory to a completion API. Borrowed slices are exactly what boats shows to be unsound under cancellation. Turning off Go's preemption only removes a safety net, and virtual threads do not give io_uring control.

**Quiz:** Why does a Go service not need an equivalent of Tokio's coop budget or spawn_blocking for a long CPU loop?
A. Go runs every goroutine on its own OS thread
B. Go's compiler inserts an await after every loop iteration
C. The runtime preempts long-running goroutines asynchronously (since Go 1.14), so others still run, as our measurement showed
D. Goroutines cannot run CPU-bound code

*Answer:* C. The runtime preempts long-running goroutines asynchronously (since Go 1.14), so others still run, as our measurement showed. Goroutines are multiplexed on a few threads (GOMAXPROCS of them run Go code), so it is not a thread each. There is no await in Go. What saves the sleeper in our run is asynchronous preemption: main woke after 24 to 29 ms instead of never. In Tokio, a task is only suspended at its own Pending awaits.

## Sources

- [Rust std: trait Future](https://doc.rust-lang.org/std/future/trait.Future.html)
- [Rust std: module pin](https://doc.rust-lang.org/std/pin/index.html)
- [Rust std: module thread (stack size)](https://doc.rust-lang.org/std/thread/index.html)
- [Tokio tutorial: Async in depth](https://tokio.rs/tokio/tutorial/async)
- [tokio::runtime docs (scheduler behavior)](https://docs.rs/tokio/latest/tokio/runtime/index.html)
- [tokio::task::spawn_blocking docs](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html)
- [Tokio blog: Making the Tokio scheduler 10x faster (2019)](https://tokio.rs/blog/2019-10-scheduler)
- [Tokio blog: automatic cooperative task yielding (2020)](https://tokio.rs/blog/2020-04-preemption)
- [Alice Ryhl: Async: What is blocking?](https://ryhl.io/blog/async-what-is-blocking/)
- [cppreference: Coroutines (C++20)](https://en.cppreference.com/w/cpp/language/coroutines)
- [Rust std: trait Wake](https://doc.rust-lang.org/std/task/trait.Wake.html)
- [Tokio tutorial: Shared state (mutexes across await)](https://tokio.rs/tokio/tutorial/shared-state)
- [tokio::select! docs (cancellation safety)](https://docs.rs/tokio/latest/tokio/macro.select.html)
- [Tokio topics: Graceful shutdown](https://tokio.rs/tokio/topics/shutdown)
- [Tokio source: multi_thread/stats.rs (global queue interval)](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/scheduler/multi_thread/stats.rs)
- [Tokio source: task/state.rs (task state word)](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/task/state.rs)
- [Tokio source: time/wheel/mod.rs (timing wheel)](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/time/wheel/mod.rs)
- [Tokio blog: Announcing Tokio Console (2021)](https://tokio.rs/blog/2021-12-announcing-tokio-console)
- [Go 1.14 release notes (asynchronous preemption)](https://go.dev/doc/go1.14)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [without.boats: Why async Rust?](https://without.boats/blog/why-async-rust/)
- [without.boats: Notes on io-uring](https://without.boats/blog/io-uring/)
- [tokio-uring README](https://github.com/tokio-rs/tokio-uring)
