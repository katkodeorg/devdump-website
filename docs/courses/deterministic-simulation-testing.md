# Deterministic simulation testing: replayable chaos in distributed code

Run a whole cluster's real code in one deterministic process with simulated network, disk and time, inject aggressive faults, check invariants, then shrink and replay any failure from its seed.

Storage, I/O and distributed · Advanced · 9 lessons · about 165 minutes · https://devdump.katkode.com/courses/deterministic-simulation-testing

Why it matters: DST is mostly used to find bugs in consensus and replication code.

Prerequisites: [Raft and Paxos consensus](https://devdump.katkode.com/courses/raft-paxos-consensus.md)

## What you will learn

- Explain why timing-dependent distributed bugs are hard to reproduce and how a seeded simulation makes a run a pure function of code and seed
- Trace a discrete-event simulator loop and a seeded task executor, and compute how often a seed reorders messages or loses an update
- Restructure node code behind seams (sans-IO step functions or a deterministic runtime) and check determinism across processes
- Model a simulated disk with unsynced-write loss, torn and misdirected writes, and state which recovered logs are legal
- Compute BUGGIFY firing probabilities and judge when swarm testing beats or loses to one tuned configuration
- Design safety, liveness and history oracles and use them to catch planted bugs in a simulated Raft
- Shrink a failing fault schedule, triage failures by signature, and keep reproductions valid with targeted tests
- Judge when DST fits a system and what it cannot catch

## Lesson 1: Why distributed bugs refuse to reproduce

From the consensus course you know that Raft and Paxos are only correct if they survive crashes, lost messages, reordered messages and slow nodes. The protocol on paper may be proven safe, but the code that implements it is not. Its bugs typically need a specific *combination* of events: a message delayed past a timeout, a crash right after a write, a partition that heals at an awkward moment.

Those combinations are driven by **nondeterminism**: inputs to the program that are not fixed by the test itself. In a real cluster the main sources are:

- **Scheduling**: which thread or task runs next.
- **Network**: when each message arrives, in what order, and whether it arrives at all.
- **Time**: what the clock reads when a timeout is checked.
- **Randomness**: random numbers seeded from the operating system.
- **Disk**: how long each write takes and what survives a power loss.

Because each run sees different values for all of these, a failure you saw once may never come back. Suppose a bug fires in a fraction $p$ of runs. Each run misses the bug with probability $1-p$, so all $n$ independent runs miss it with probability $(1-p)^n$, because chances of independent events multiply. The chance of seeing it at least once in $n$ runs is therefore $1-(1-p)^n$, and the chance of seeing it *again* when you try to debug it is exactly the same, no better. To find how many runs give a 95% chance, set $(1-p)^n = 0.05$ and take the natural log of both sides: $n = \ln 0.05 / \ln(1-p)$.

**Animation: Chance of hitting a rare bug at least once**
1. With $p$ = 0.001 you need about 2,994 runs to have a 95% chance of seeing the bug once (computed as ln 0.05 / ln(1 - p)).
2. At $p$ = 0.0001 it takes about 29,956 runs. And after you see it once, reproducing it under a debugger costs the same number of runs all over again.
3. Rarer bugs push the curve right. Drag the slider: every factor of 10 in rarity costs a factor of 10 in runs, for finding and again for reproducing.

**Predict:** Your CI saw a test fail once in 30,000 runs with an unreadable log. You put the test in a loop overnight to catch it again with full tracing. If the real rate is 1 in 10,000, how many runs do you need for a 95% chance of one more failure?

*Answer:* About **29,956** runs, the same as before. Past runs give you no head start, because each run draws fresh timing from the machine. This is why distributed bugs get closed as "cannot reproduce". Deterministic simulation changes the cost of reproducing from tens of thousands of runs to **one** run: re-run the same seed.

Classic approaches each give up something. Unit tests are reproducible but walk one path and inject no faults. Fault injection on a real cluster runs the real code under partitions and crashes. The best-known example is Jepsen, Kyle Kingsbury's testing project: it runs a database on real machines, cuts the network and kills processes while clients issue operations, then checks the recorded history of results for consistency violations. But the FoundationDB paper notes that all such approaches *lack deterministic reproducibility*. FoundationDB is a distributed transactional key-value database, now open source and maintained by Apple; its simulator is the one this course follows most closely, and its design paper appeared at SIGMOD 2021.

**Model checking** explores exhaustively: a model checker (TLC, for the TLA+ specification language, is a common one) takes a small formal description of the protocol, called a specification, and visits every state it can reach, checking a property in each. But it verifies a model of the protocol rather than the implementation you ship.

**Deterministic simulation testing** (DST) combines the strengths. You run the *real* code of every node, all inside one process (FoundationDB uses a single thread), and route every source of nondeterminism through interfaces that a simulator implements. The simulator draws every random choice (latency, drops, crashes, which task runs next) from one pseudo-random number generator started from a **seed**. A pseudo-random number generator is a deterministic formula: each output is computed from its internal state, and the seed is the number that sets that state at the start, so the same seed always produces the same sequence of numbers. Same code plus same seed gives exactly the same run. In other words the run is a *pure function* of (code, seed): its outcome depends on those two inputs and nothing else.

**Animation: Same node code, two worlds behind the interfaces**
1. The node code talks to the world through four interfaces. In production each one is a thin shim over the real system call.
2. In simulation the same code runs unchanged, but each interface is a fake: a simulated network, disk, clock and random source.
3. Every fake draws its choices from one seeded generator. Seed 42 always yields the same latencies, drops, crashes and clock readings, so the whole run is a pure function of (code, seed).

> **key:** DST makes a run a pure function of (code, seed). Faults can then be as aggressive and random as you like, because any failure they provoke can be replayed exactly by re-running one seed.

**Quiz:** Jepsen-style fault injection and DST both inject partitions and crashes into real code. What does DST add that changes day-to-day debugging most?
A. It tests a formal model instead of the code, so it is exhaustive
B. Any failing run can be replayed exactly from its seed
C. It needs no changes to how the system does I/O
D. It runs on real hardware, so timing is realistic

*Answer:* B. Any failing run can be replayed exactly from its seed. Determinism is the key addition: a failure becomes a seed you can replay, step through and add logging to. DST does test the real code (not a model), it usually *does* require routing I/O through simulated interfaces, and its timing is simulated, not real.

**Quiz:** A team wants maximal certainty that their *protocol design* has no safety bug for 3 nodes and up to 2 crashes, before writing any code. Which tool fits that goal best?
A. Deterministic simulation testing of the implementation
B. Running the cluster in production with extra logging
C. Model checking a specification of the protocol

*Answer:* C. Model checking a specification of the protocol. Before code exists there is nothing to simulate. Model checking can exhaustively explore a small specification. The FoundationDB paper's tradeoff: model checking can be more exhaustive, but it checks a model; DST checks the real implementation and is reproducible. Many teams use both.

## Lesson 2: Inside the simulator: one thread, one seed, simulated time

At its core a deterministic simulator is a **discrete-event simulation**. There is a queue of future events, each stamped with a simulated time. The main loop repeatedly pops the earliest event, sets the simulated clock to its time, and runs its handler. Handlers may schedule more events (a message sent now is delivered at now plus a latency). Nothing ever sleeps: the clock jumps straight to the next event.

Here is a complete toy simulator in Python. Node A sends two messages to node B, *set x = 1* at time 0 and *set x = 2* at time 1. The network delays each message by a latency between 1 and 10 ms, drawn from a generator seeded with the run's seed. B keeps whatever value arrived last. The invariant, a property every correct run must satisfy whatever the schedule, is that B ends with 2, the value A sent last.

```
import heapq, random

class Sim:
    def __init__(self, seed):
        self.rng = random.Random(seed)   # the ONLY randomness
        self.now = 0                     # simulated ms
        self.queue, self.seq = [], 0

    def at(self, t, event):
        heapq.heappush(self.queue, (t, self.seq, event))
        self.seq += 1                    # breaks ties deterministically

    def run(self):
        x = 0                            # node B's register
        while self.queue:
            t, _, (kind, val) = heapq.heappop(self.queue)
            self.now = t                 # jump, never sleep
            if kind == "send":           # A sends "set x = val"
                latency = self.rng.randint(1, 10)
                self.at(self.now + latency, ("deliver", val))
            else:                        # B applies the last message seen
                x = val
        return x

sim = Sim(seed=5)
sim.at(0, ("send", 1))
sim.at(1, ("send", 2))
assert sim.run() == 2, "B ended with a stale value"
```
*A whole simulator in about 25 lines. The event tuple is (time, sequence, event); the sequence number makes equal times deterministic.*

**Animation: Running seed 5 step by step**
1. Before running, the queue holds the two send events. The clock is at 0 and B's register is 0.
2. Pop (0, send 1). The generator for seed 5 draws latency 10, so delivery of 1 is scheduled at time 10.
3. Pop (1, send 2). The next draw is latency 5, so delivery of 2 lands at time 6, before the delivery of 1.
4. The clock jumps from 1 to 6 with no waiting. B applies set x = 2.
5. The clock jumps to 10 and the stale set x = 1 overwrites it. The run returns 1 and the assertion fails. Running seed 5 again reproduces this exactly.

**Animation: Three seeds, three schedules**
1. Seed 4: latencies 4 and 5. Message 1 lands at 4, message 2 at 6, so B ends with 2. Pass.
2. Seed 5: latencies 10 and 5. Message 2 overtakes message 1, so B ends with the stale 1. Fail.
3. Seed 7: latencies 6 and 3. Message 2 lands at 4, message 1 at 6. Fail again, through a different schedule.

**Predict:** Latencies are independent and uniform on 1 to 10 ms, and ties go to the event scheduled first. What fraction of seeds should fail?

*Answer:* Message 1 is delivered at $l_1$ and message 2 at $1+l_2$. B is stale when $l_1 > 1 + l_2$, i.e. $l_1 - l_2 \geq 2$. Counting the 100 equally likely pairs gives $8+7+\dots+1 = 36$, so **36%**. Running the script over seeds 0 to 999 found 346 failing seeds, close to that. A tie ($l_1 = 1 + l_2$) passes because message 1 got the smaller sequence number, so the outcome is still fixed by the seed.

Network latency is one source of nondeterminism. **Scheduling** is another: when several tasks are ready to run, which goes first? In an async program a task runs until it reaches an `await` (a point where it waits for I/O or a timer), then hands control back to the executor, the loop that picks the next ready task. A deterministic simulator makes that pick with the seeded generator too. Here two tasks each read a shared counter, await once, then write back the value they read plus one.

```
import random

def worker(store):
    v = store["x"]              # read the shared counter
    yield                       # await: control returns to the executor
    store["x"] = v + 1          # write back

def run(seed):
    rng = random.Random(seed)   # the executor's only randomness
    store = {"x": 0}
    ready = {"A": worker(store), "B": worker(store)}
    order = []
    while ready:
        name = rng.choice(sorted(ready))   # seeded pick of a ready task
        order.append(name)
        try:
            next(ready[name])              # run it to its next await
        except StopIteration:
            del ready[name]
    return store["x"], "".join(order)

for seed in range(4):
    print(seed, run(seed))
bad = sum(run(s)[0] != 2 for s in range(10000))
print("lost update in", bad, "of 10000 seeds")
```
*Python generators stand in for async tasks: each `yield` is an await. The executor picks a ready task with the seeded generator, so the interleaving is a function of the seed.*

**Animation: Two tasks, two seeds, two interleavings**
1. Seed 1 picks A, A, B, B. A reads 0 and writes 1 before B runs, so B reads 1 and writes 2. Both increments survive.
2. Seed 4 picks A, B, A, B. Both tasks read 0 before either writes, so both write 1. One increment is lost: a lost update.
3. Rerunning seed 4 picks A, B, A, B again, every time. The race that a real thread scheduler shows once in a while is now a seed you can replay.

**Predict:** Each pick is uniform over the ready tasks. What fraction of seeds should lose an update?

*Answer:* **One half.** The first pick does not matter. The second pick either chooses the same task again, which then writes before the other task reads (safe), or the other task, so both have read the old value (lost update). Each happens with probability 1/2. The script printed 5018 lost updates in 10,000 seeds.

This is the same trick as the network toy: one seeded generator decides everything the operating system would normally decide. Real deterministic runtimes work this way. FoundationDB's Flow, the asynchronous runtime its C++ code is written on (the 2021 paper describes it as a syntactic extension to C++ with actors; current docs describe standard C++ coroutines on Flow futures), schedules all of a process's async tasks itself, and the Rust simulators in lesson 3 replace the async executor. Exploring the interleavings of real OS threads at the level of individual atomic operations is a different tool with its own guarantees (randomized schedulers such as PCT, Probabilistic Concurrency Testing, and the Rust tool shuttle, or the Rust tool loom, which explores them exhaustively); the concurrency-testing course covers it.

**Simulated time is cheap time.** Wall-clock cost depends only on how many events are processed, not on how much simulated time passes. A 1.5 second election timeout with nothing else happening costs one event. The FoundationDB paper makes this point: discrete-event simulation can run arbitrarily faster than real time when CPU utilization in the simulation is low, because the simulator fast-forwards the clock to the next event.

Where the speedup in the next plot comes from: each simulated second contains some number of events, and each event costs a fixed amount of real CPU time to process. So one simulated second takes (events per simulated second) x (CPU seconds per event) of wall-clock time, and the speedup, simulated time divided by wall-clock time, is one over that product. Three nodes each sending 10 heartbeats a second (one every 100 ms) make 30 events per simulated second. At 20 microseconds of CPU per event that is 0.0006 seconds of work per simulated second, a speedup of about 1,667. The plot also quotes TigerBeetle, a database built for financial transactions, whose deterministic simulator is called the VOPR, short for Viewstamped Operation Replicator.

**Animation: Speedup over real time, from a simple cost model**
1. Model (simplified): speedup = 1 / (events per simulated second x CPU seconds per event). Three nodes heart-beating every 100 ms give 30 events/s; at 20 microseconds each, 10 simulated minutes (18,000 events) take 0.36 s, about 1,667x.
2. A busy simulation at 100,000 events per simulated second runs at 0.5x: slower than real time. Speed comes from idle stretches, not magic.
3. Cheaper events shift the line up (the two marked points assume 20 microseconds per event). Real reports vary: TigerBeetle describes its VOPR as running at about 1000x speed; FoundationDB's docs report about 10x more simulated time than wall time.

> **warn:** Determinism leaks are easy to write. Reading the real clock, spawning an OS thread, seeding from OS entropy, or iterating a hash map whose order is randomized (Rust's default `HashMap` varies per map, even within one process) all make the same seed produce different runs. FoundationDB avoids multithreaded concurrency entirely and deploys one node per core instead. Lesson 3 turns these leaks into a checklist and a test that catches them.

**Quiz:** A replica computes its election deadline as `time.time() + random_timeout()`, using Python's real clock, while everything else goes through the simulator. What breaks?
A. Nothing: the timeout value still comes from the seeded generator
B. Replay: the deadline now depends on wall-clock time, so the same seed can schedule different events
C. Only performance: real clock reads are slower than simulated ones
D. Safety of the protocol in production

*Answer:* B. Replay: the deadline now depends on wall-clock time, so the same seed can schedule different events. Wall-clock time differs between runs and is unrelated to simulated time, so the deadline, and every event that depends on it, changes from run to run. One leak like this destroys reproducibility for the whole simulation. All time must come from the simulated clock.

**Quiz:** Why does the toy simulator put a sequence number between the time and the event in each queue entry?
A. So events at the same simulated time pop in a fixed order on every run
B. To make the heap faster
C. To count how many messages were lost
D. So that later events can be cancelled

*Answer:* A. So events at the same simulated time pop in a fixed order on every run. Two events can share a timestamp. Without a deterministic tie-breaker their order would depend on incidental details (here, Python would even try to compare the event payloads). The sequence number makes the order a function of the order of scheduling, which is itself determined by the seed.

**Quiz:** A simulated two-task program fails on seed 4. You add a log line inside task A, between its read and its await, and rerun seed 4. What happens?
A. The failure may vanish, because logging changes the timing of the tasks
B. It fails exactly as before: the log line draws no random numbers and creates no new await, so the executor makes the same picks
C. It fails, but at a different step, because the clock moved
D. It passes, because the log line flushes the counter

*Answer:* B. It fails exactly as before: the log line draws no random numbers and creates no new await, so the executor makes the same picks. The executor's choices depend only on the seed and on the sequence of picks it is asked to make. A log line adds neither a random draw nor a scheduling point. This is why the FoundationDB paper can say extra logging generally does not affect the deterministic order of events. An extra `await`, in contrast, would add a pick and change the schedule.

## Lesson 3: Designing a system for simulation: the seams

The toy simulators so far owned everything: they were the network, the clock and the scheduler. Real node code was written to call the operating system directly. Take a Raft follower's vote handler that writes its vote to a file with `os.fsync`, reads `time.monotonic()` to set its next election deadline, draws the timeout from `random.uniform` and replies with `sock.sendto`. Every one of those calls escapes the simulator, so none of its choices are replayable. Making the code simulatable means cutting **seams**: places where the code stops doing I/O itself and lets something else, real or simulated, do it.

The cleanest seam is the **sans-IO** style (also called I/O-free). The sans-IO documentation, written for Python network protocols, defines it as an implementation that contains no code that does any form of network I/O or asynchronous flow control: only synchronous functions that take inputs and return results. Applied to a distributed node, the node becomes a **step function**: given its state and one input event (a message, a timer firing, a client request) it updates its state and returns a list of outputs (messages to send, data to persist, timers to set). A separate **runtime** performs the outputs.

```
import random
from collections import namedtuple
Req = namedtuple("Req", "term cand")

class Follower:
    def __init__(self, rng): self.term, self.voted_for, self.rng = 0, None, rng
    def on_vote_request(self, now, req):        # sans-IO: decisions returned as data
        out = []
        if req.term > self.term:
            self.term, self.voted_for = req.term, None
            out.append(("persist", (self.term, self.voted_for)))
        grant = req.term == self.term and self.voted_for in (None, req.cand)
        if grant:
            self.voted_for = req.cand
            out.append(("persist", (self.term, self.voted_for)))
            out.append(("timer", now + self.rng.randint(150, 300)))
        out.append(("send", req.cand, ("vote", self.term, grant)))
        return out

f = Follower(random.Random(42))
print(f.on_vote_request(1000, Req(term=3, cand="n1")))
print(f.on_vote_request(1005, Req(term=3, cand="n2")))
```
*The vote handler rewritten sans-IO. Real output: the first request returns two persists, `('timer', 1178)` and a granted vote; the second, from n2 in the same term, returns only `('send', 'n2', ('vote', 3, False))`. The randomness comes from a generator passed in.*

**Animation: One step function, two runtimes**
1. The node's logic is a step function. It never touches a socket, a file or the clock; it only maps (state, event) to (new state, outputs).
2. In production a thin driver performs each output with real system calls and turns real arrivals and real timer expiries into the next events.
3. In simulation the simulator performs the same outputs against a seeded disk, network and clock, and decides which event comes next. The step function cannot tell the difference.

This is the shape of the simulation guide written for sled, an embedded database in Rust, which proposes exactly two entry points: `receive(msg, at)` returning outgoing messages, and `tick(at)` for periodic work such as elections. Polar Signals built a Rust database as a set of such state machines with a `receive` and a `tick` method; in tests a single-threaded message bus delivers every message, so it alone controls scheduling, time, randomness and fault injection. A useful side effect is that a fault only has to be implemented once, in the bus: a disk write is just a message to a storage state machine, which the bus can fail, delay or drop.

The order in which the runtime performs outputs is part of correctness. Raft requires that current term, vote and log be updated on stable storage before responding to RPCs, so a runtime must persist (and fsync) a step's state before sending that step's replies. In a sans-IO design that rule lives in one place, the runtime, instead of in every handler.

**The async alternative.** Much existing code is written with `async` and `await` on a runtime such as Tokio. Rewriting it as step functions is costly, so the other option is a deterministic replacement for the runtime itself: a single-threaded executor whose spawn, sleep, network and file calls go to the simulator, picking the next ready task with the seeded generator as in lesson 2. FoundationDB was built this way from the start on Flow, whose production implementation is a simple shim to the relevant system calls. In Rust, MadSim is an async runtime similar to Tokio that you switch on with `RUSTFLAGS="--cfg madsim"`, with drop-in replacement crates for Tokio and several clients; turmoil runs many simulated hosts within a single thread and injects latency, drops, partitions, crashes and torn writes into a simulated network and filesystem.

**Determinism hygiene.** Whichever seam you pick, a single leak breaks replay. The checklist from these systems:

- **No wall clock.** All time comes from the simulated clock.
- **No OS threads** in simulated code, and no runtime that spawns its own.
- **No unseeded randomness**, including inside libraries (UUIDs, random backoff).
- **No iteration order that varies per process**: hash maps with randomized seeds, sets of strings in Python.
- **No real I/O** in any library the node calls.

S2, a streaming storage service, adopted turmoil and still found runs that differed between CI and laptops: timestamps inside HTTP packets, Rust's randomized `HashMap`, and dependencies reading time and entropy. They added overrides of the libc calls for entropy and the clock, borrowing MadSim's approach.

```
import hashlib, random, sys

def broadcast_trace(seed, peers):
    rng = random.Random(seed)
    trace = []
    for p in peers:                       # iteration order matters
        trace.append((p, rng.randint(1, 10)))   # latency drawn per peer
    return trace

def fingerprint(trace):
    return hashlib.sha256(repr(trace).encode()).hexdigest()[:12]

leaky = lambda: {"node-a", "node-b", "node-c"}         # a set of str
fixed = lambda: sorted({"node-a", "node-b", "node-c"})  # fixed order
for name, peers in (("set", leaky), ("sorted", fixed)):
    t1, t2 = broadcast_trace(7, peers()), broadcast_trace(7, peers())
    print(name, fingerprint(t1), fingerprint(t2), t1)
```
*Run three times with PYTHONHASHSEED set to 1, 2 and 3 (output below). Python seeds the hash of str objects randomly per process unless PYTHONHASHSEED is set, so the order of a set of strings changes between processes.*

Real output of the three runs:

```
PYTHONHASHSEED=1
set eba1d04f1dea eba1d04f1dea [('node-b', 6), ('node-c', 3), ('node-a', 7)]
sorted 194b42bfde6f 194b42bfde6f [('node-a', 6), ('node-b', 3), ('node-c', 7)]
PYTHONHASHSEED=2
set 10389a340c34 10389a340c34 [('node-a', 6), ('node-c', 3), ('node-b', 7)]
sorted 194b42bfde6f 194b42bfde6f [('node-a', 6), ('node-b', 3), ('node-c', 7)]
PYTHONHASHSEED=3
set 194b42bfde6f 194b42bfde6f [('node-a', 6), ('node-b', 3), ('node-c', 7)]
sorted 194b42bfde6f 194b42bfde6f [('node-a', 6), ('node-b', 3), ('node-c', 7)]
```

With the set, the same seed gives three different latency assignments; sorted iteration gives one. Both runs inside one process always agree.

**Predict:** A team's determinism check runs each seed twice in the same process and compares trace hashes. It has never failed. Why might it still miss the leak above?

*Answer:* Because the leak is **per process**: the string hash seed is chosen once when the interpreter starts, so two runs in one process share it and agree. The check has to rerun the seed in a **fresh process**, ideally on another machine, as a CI job would. That is what the checks in real systems do. FoundationDB's test harness reruns a random 5% of simulation tests (its `unseed_check_ratio` is 0.05) and compares the *unseed*, a random number drawn at the very end of the run; a different value is reported as an `UnseedMismatch` error. S2's "meta test" reruns a seed and compares TRACE-level logs byte for byte.

Why does one number at the end catch so much? Every random draw advances the generator's state, so if the second run makes even one extra or missing draw anywhere, the final draw almost certainly differs. A hash of the whole event trace is stronger still, since it also catches divergence that consumes no randomness, and it tells you *where* the runs split if you hash in windows.

**What it costs.** Everything that decides behavior must sit behind a seam, and code outside it is untested by the simulator. Polar Signals reports the main drawbacks of the state-machine style: a real cognitive overhead for developers, logic that leaks into the untested production driver because that is the path of least resistance, and dependencies that must be mocked or wrapped. Their advice for an existing codebase is to lean on a third-party deterministic runtime rather than a rewrite. For software that cannot be changed at all there is the outside-in route, a deterministic hypervisor, covered in lesson 8.

> **key:** A simulatable node is one whose every decision is a function of its inputs: messages, timer events and a seeded generator. Put the I/O in a thin runtime, persist before replying, and check determinism by rerunning seeds in fresh processes.

**Quiz:** Which line in a simulated node's message handler breaks replay?
A. `for peer in sorted(self.peers): self.send(peer, msg)`
B. `deadline = now + self.rng.randint(150, 300)`
C. `self.inflight[msg_id] = msg` on a Python dict, later iterated
D. `msg_id = uuid.uuid4().hex`, placed in the outgoing message

*Answer:* D. `msg_id = uuid.uuid4().hex`, placed in the outgoing message. `uuid4` draws from the operating system's randomness, so every run puts different ids on the wire, and anything that sorts, hashes or compares them diverges. Sorted iteration is deterministic, the deadline uses the seeded generator and simulated time, and Python dicts iterate in insertion order. Derive ids from the seeded generator or from (node id, counter).

**Quiz:** Why should the runtime, not each handler, perform a step's persist outputs before its send outputs?
A. Raft requires persistent state to reach stable storage before replying, and one runtime rule enforces that for every handler
B. Sends are slower than disk writes, so ordering them last improves throughput
C. The simulator cannot model a persist that happens after a send
D. Persisting first makes the step function pure

*Answer:* A. Raft requires persistent state to reach stable storage before replying, and one runtime rule enforces that for every handler. The Raft paper marks currentTerm, votedFor and the log as updated on stable storage before responding to RPCs. If a vote left before it was durable, a crash could let the node vote again in the same term. Centralizing the ordering in the runtime means a new handler cannot forget it, and the simulator can still crash between the two.

## Lesson 4: Making rare states common: faults, BUGGIFY and swarm testing

A deterministic simulator with polite defaults would be a slow, reproducible version of a normal test. Its power comes from being **hostile**. The FoundationDB simulator injects machine, rack and datacenter failures and reboots, network faults, partitions and latency, and disk misbehavior such as corrupting unsynchronized writes (writes the program issued but had not yet forced onto the disk with fsync) when a machine reboots. It also randomizes event times. TigerBeetle's VOPR drops and reorders packets, partitions the network, and corrupts reads and writes to its simulated disk. Lesson 5 builds the disk fault model in detail.

Hostile does not mean maximal. The FoundationDB paper warns that fault distributions are tuned to avoid driving the system into a *small* state space through an excessive fault rate. If every node crashes every second, the cluster never gets far enough to reach the interesting states, such as a leader change during a long recovery. TigerBeetle runs Viewstamped Replication, a leader-based consensus protocol published by Oki and Liskov in 1988 that works much like Raft; it calls each leader's period in office a *view*, so a leader change there is a *view change*.

FoundationDB engineers once held an informal competition for the most effective fault pattern. The winner is **swizzle-clogging**: pick a random subset of nodes, *clog* (stop) their network connections one by one over a few seconds, then unclog them one by one in a random order. The docs say this pattern is particularly good at finding deep issues.

**Animation: Swizzle-clogging a five-node cluster**
1. Healthy cluster. The simulator picks a random subset to swizzle: here n2, n3 and n5.
2. Clog n2 first. Its connections stop delivering, but the others keep running and react to a slow peer.
3. A moment later clog n3, then n5. The cluster now passes through a sequence of partial partitions, not one clean split.
4. Unclog in a random order, n5 first. n5 rejoins with stale state while n2 and n3 are still silent.
5. Then n2, then n3. Each step creates a new combination of who can hear whom, which is where recovery and leader-change code tends to break.

Network and disk faults come from outside the code. FoundationDB also lets the code **cooperate** in its own torture through *buggification*. At many places the code asks the simulator for permission to do something unusual but still within its contract: return an error from an operation that usually succeeds, add a delay to something usually fast, or pick an odd value for a tuning parameter. Randomizing tuning parameters also ensures a particular tuning value never silently becomes necessary for correctness.

In FoundationDB the hook is a macro called BUGGIFY, and each place in the code that uses it is a buggify *site*. A site makes two kinds of random decision. Once per run, the first time it is reached, it decides whether it is *activated* for the whole run. Then, only if it is active, every time execution reaches it, it decides again whether to *fire*, that is, to take the unusual branch this time.

```
// Simplified from flow/include/flow/Buggify.h in FoundationDB
const double P_ACTIVATED = 0.25;  // per site, decided once per run
const double P_FIRES     = 0.25;  // per evaluation, if active
std::unordered_map<Site, bool> active;

bool buggify(Site site) {
  if (!simulationEnabled) return false;      // always off in production
  if (!active.count(site))
    active[site] = rng.random01() < P_ACTIVATED;
  return active[site] && rng.random01() < P_FIRES;
}

// At a call site in server code:
if (buggify(HERE)) {
  co_await delay(rng.random01() * 5.0);      // unusual but legal: a slow reply
}
```
*The two probabilities are the defaults in FoundationDB's Buggify.h. Production builds never take the branch.*

**Predict:** A buggified site is evaluated 10 times during a run. In what fraction of runs does it fire at least once? Why might FoundationDB want most runs to never fire it?

*Answer:* The site must be activated (probability 0.25), and then at least one of its 10 evaluations must fire; each misses with probability 0.75, so all 10 miss with probability $0.75^{10} \approx 0.056$. $P = 0.25 \times (1 - 0.75^{10}) \approx 0.236$. In 75% of runs the site is inactive and in another 1.4% it is active but never fires, so about **76%** of runs take the normal path there. That is deliberate: if every site fired constantly, every run would look the same (always slow, always erroring) and some behaviors would never happen. Randomly switching sites on and off per run produces many *different* mixtures.

**Animation: P(a buggified site fires at least once in a run)**
1. With FoundationDB's defaults (0.25 and 0.25), one evaluation fires with probability 0.0625, ten with 0.236.
2. However often the site is reached, the curve saturates at 0.25: in three runs out of four this site is simply switched off for the whole run.
3. Raising the per-evaluation probability only makes the curve climb faster. The activation probability sets how many runs see this behavior at all.

This idea has a name: **swarm testing** (Groce et al., ISSTA 2012, the International Symposium on Software Testing and Analysis). Instead of one tuned random-test configuration that enables every feature, you run a *swarm* of configurations that each omit features at random. Their example: a stack with a capacity bug that crashes above 32 items. A generator that mixes pushes and pops evenly almost never gets that deep, because pops keep the stack shallow. FoundationDB applies the same idea: each run gets a random cluster size, workloads, fault parameters, tuning parameters, and a random subset of enabled buggify sites.

**Animation: Stack overflow bug: one config vs a swarm (64-op tests)**
1. Computed exactly by dynamic programming for 64-operation tests (simplified: the paper uses varying lengths). The default config overflows past 32 items in only 0.004% of tests.
2. The swarm gives each test one of {push only, pop only, both} with equal chance. Push-only tests always overflow, so 33.3% of all tests hit the bug, about 8,300x more often.

> **key:** To find rare bugs, maximize the *diversity* of runs, not the intensity of each one. Random per-run choices of faults, features and buggify sites cover far more distinct states than one heavily tuned configuration.

**Quiz:** Using FoundationDB's defaults, what is the probability that two specific buggify sites are *both* activated in the same run?
A. 0.25
B. 0.5
C. 0.0625
D. 0.0039

*Answer:* C. 0.0625. Each site is activated independently with probability 0.25 once per run, so both are active with $0.25 \times 0.25 = 0.0625$, about 1 run in 16. Rare pairs still happen often across tens of thousands of runs per night.

**Quiz:** A teammate sets the network drop rate to 50% in every simulation run to "find more bugs". What is the likely effect?
A. More bugs found, since more faults always means more coverage
B. The cluster rarely makes progress, so the run explores a small, repetitive set of states
C. Determinism breaks, because drops are random
D. Nothing, because consensus tolerates any drop rate

*Answer:* B. The cluster rarely makes progress, so the run explores a small, repetitive set of states. The FoundationDB paper explicitly tunes fault distributions to avoid an excessive fault rate that drives the system into a small state space. At 50% loss on every run the cluster mostly retries and times out; deep states such as long recoveries under load are rarely reached. Vary the rate per run instead.

## Lesson 5: Simulating disks: crash consistency and storage faults

A tiny example first. A node appends three records to its write-ahead log: A, then B, calls fsync, then appends C and crashes before the next fsync. Which logs may it find when it restarts? From the fsync-wal-group-commit course, recall that `write()` returning only means the data reached a volatile cache, while `fsync` returns once it is durable. So A and B must survive. C may be absent, present, or, if it spans several disk sectors, partly present.

A simulated disk makes that precise with two maps. The **durable image** holds what has been fsynced. The **pending buffer** holds sectors written since the last fsync. Reads see pending data (the cache), fsync moves pending into durable, and a **crash** keeps an arbitrary *subset* of the pending sectors and discards the rest. A more forgiving model keeps only a *prefix* (writes land in order), but a disk that reorders writes can keep any subset. When a multi-sector write survives only in part, that is a **torn write**. The usual assumption, which this model makes, is that a single sector is written atomically.

Crashes are not the only storage fault. A **latent sector error** is a read that fails although the write once succeeded. **Bit rot** is silent corruption: the read succeeds but returns wrong bytes. A **misdirected write** puts correct data at the wrong place, overwriting something else. TigerBeetle's safety page cites per-disk annual rates for silent corruption and misdirected I/O, and a comment in its simulated storage notes that misdirected writes are an order of magnitude rarer than bit rot, which is an order of magnitude rarer than latent sector errors. A simulator should inject all of them, because recovery code for each is rarely exercised otherwise.

```
import zlib
SECTOR = 8  # tiny sectors, on purpose

class SimDisk:
    def __init__(self): self.durable, self.pending = {}, {}
    def write(self, off, data):             # lands in the volatile cache
        for i in range(0, len(data), SECTOR):
            self.pending[(off + i) // SECTOR] = data[i:i + SECTOR]
    def fsync(self): self.durable.update(self.pending); self.pending.clear()
    def crash(self, keep, where={}):        # keep: pending sectors that survive
        for s in keep: self.durable[where.get(s, s)] = self.pending[s]
        self.pending.clear()
    def read(self, s): return self.pending.get(s, self.durable.get(s, bytes(SECTOR)))

def record(p):                              # [len][crc32][payload], padded
    b = bytes([len(p)]) + zlib.crc32(p).to_bytes(4, "big") + p
    return b + bytes(-len(b) % SECTOR)

def recover(disk, check_crc=True):
    raw = b"".join(disk.read(s) for s in range(8)); out, off = [], 0
    while raw[off] != 0:
        crc, p = raw[off+1:off+5], raw[off+5:off+5+raw[off]]
        if check_crc and zlib.crc32(p).to_bytes(4, "big") != crc: break
        out.append(p.rstrip(b"\0").decode()); off += len(record(p))
    return out

def run(keep, where={}, crc=True):
    d = SimDisk(); d.write(0, record(b"A=1")); d.write(8, record(b"B=2")); d.fsync()
    d.write(16, record(b"C=345678"))  # no fsync for C
    d.crash(keep, where); return recover(d, crc)

for keep in [(), (2,), (3,), (2, 3)]:
    print("kept", keep, run(keep), "no crc:", run(keep, crc=False))
print("misdirected", run((3,), {3: 1}))
```
*A 34-line simulated disk with 8-byte sectors. A and B fill one sector each, C two. Each crash case keeps a different subset of C's sectors; the last case also misdirects sector 3 onto sector 1.*

Real output:

```
kept () ['A=1', 'B=2'] no crc: ['A=1', 'B=2']
kept (2,) ['A=1', 'B=2'] no crc: ['A=1', 'B=2', 'C=3']
kept (3,) ['A=1', 'B=2'] no crc: ['A=1', 'B=2']
kept (2, 3) ['A=1', 'B=2', 'C=345678'] no crc: ['A=1', 'B=2', 'C=345678']
misdirected ['A=1']
```

With its checksum check, recovery always returns A and B plus C whole or not at all. Without it, the torn case returns `C=3`: half a record, accepted as if it were complete.

**Animation: Four sectors of a log through a crash**
1. A and B are fsynced (durable). C was written to sectors 2 and 3 but not fsynced, so both sectors are only pending.
2. Crash keeps neither of C's sectors. Recovery finds A and B, then an empty sector, and stops. Legal: C was never acknowledged as durable.
3. Crash keeps only sector 2: a torn write. The checksum over C's payload fails, so recovery stops after B. Legal. Without the check, recovery would accept the truncated record C=3.
4. Crash keeps both sectors. C's checksum matches and recovery returns A, B, C. Also legal: unsynced data is allowed to survive.
5. Misdirected write: C's second sector lands on sector 1 and overwrites B. B's checksum fails, so recovery returns only A, although B was fsynced and acknowledged.

The **recovery oracle** writes those rules down. After every simulated crash and restart, check that the recovered log contains every record that was acknowledged as durable, in order, followed by zero or more whole unsynced records, and nothing else: no partial record, no record that was never written. The torn case without checksums violates the last rule. The misdirected case violates the first, and on a single disk nothing can prevent that; what the oracle then demands is that the corruption be *detected* and reported or repaired, never silently treated as the end of the log.

**Predict:** In the misdirected case, recovery returned only A and stopped at B's bad checksum, exactly as it does for a torn tail. Why is treating the two the same a bug in a replicated log?

*Answer:* A torn record at the *tail* is an unacknowledged write, so truncating it is correct. A bad record in the *middle*, followed by valid data or covering an acknowledged write, is corruption of committed data. Truncating there silently drops a write the cluster acknowledged. A replica should instead mark the entry as faulty and fetch it from a peer. TigerBeetle implements Protocol-Aware Recovery (Alagappan et al., FAST 2018) and states that it remains available unless the data is corrupted on every replica.

TigerBeetle's simulated storage is a worked design of this model. It keeps a pristine in-memory copy of what was written plus a bitset of faulty sectors, and its options name each fault: `read_fault_probability`, `write_fault_probability`, `write_misdirect_probability`, and `crash_fault_probability`, the chance that a crash corrupts a sector of a write that was still in flight. In the VOPR's swarm options each seed draws its own rates: read, write and misdirect faults each between 0 and 10%, crash faults between 80 and 100% (values in the source at the time of writing).

Random corruption has a trap: corrupt the same data on every replica and the cluster *cannot* recover, so the failure tells you nothing. TigerBeetle's storage only injects faults that a fully connected cluster should be able to recover from. Its **ClusterFaultAtlas** decides in advance, for each chunk of storage (a WAL header sector, a client reply slot, a grid block), which replicas may be faulty there. For every chunk it marks exactly *replication quorum minus 1* replicas, and it never marks every chunk of one replica. With 3 replicas the replication quorum is 2, so each chunk can be faulty on one replica and stays intact on the other two.

**Animation: A fault atlas for 3 replicas and 8 chunks**
1. Simplified re-creation of TigerBeetle's atlas rule with Python's generator (1 = faults may be injected there). Each column has exactly one faulty replica.
2. Look down any column: two replicas always hold an intact copy of that chunk, so a correct repair protocol can always fetch it from a peer.
3. Look along a row: replica 0 may be faulty in 4 of 8 chunks but never in all of them. Any failure the simulator reports is a recovery bug, not an impossible scenario.

> **warn:** A fault model can be wrong in both directions. Too gentle (no lost unsynced writes, no torn sectors) and crash recovery is never tested. Too harsh (corrupting every copy) and the simulator reports failures no design could survive, which trains the team to ignore it.

**Quiz:** After the crash above (A, B fsynced; C written, not fsynced), which recovered log reveals a bug?
A. A, B
B. A, B, C=345678
C. A, B, and an error flagging C's checksum
D. A, B, C=3

*Answer:* D. A, B, C=3. C=3 is half of record C (the first sector survived, the second did not) accepted as a complete record: recovery skipped or lacked the checksum check. Losing C entirely, keeping it whole, or detecting the torn tail are all legal outcomes for data that was never fsynced.

**Quiz:** Why does TigerBeetle's fault atlas never mark the same chunk faulty on a replication quorum of replicas?
A. To keep simulation runs fast
B. Because real disks never fail together
C. So that at least one intact copy always exists, making every reported failure a bug the cluster should have survived
D. Because checksums cannot detect faults on more than one replica

*Answer:* C. So that at least one intact copy always exists, making every reported failure a bug the cluster should have survived. If every copy of committed data is destroyed, no protocol can recover it, and the failure would be noise. Limiting faults per chunk to the replication quorum minus 1 guarantees a clean copy, so a stuck or lossy recovery is a real bug in repair logic.

## Lesson 6: Knowing a run went wrong: invariants, oracles and liveness

A simulator only finds the bugs it can *detect*. The check that decides whether a run is correct is called a **test oracle**. Real DST systems layer several kinds:

- **Assertions in the code**. TigerBeetle has thousands of assertions and keeps them on in production, on the theory that stopping is better than continuing in an incorrect state.
- **Workload invariants**, properties of the data that only hold if transactions behave correctly.
- **Cross-checks**, for example TigerBeetle's checkers that caught-up replicas have byte-for-byte identical checkpointed storage.
- **Recovery checks**, which ask whether the system comes back once the environment heals.

FoundationDB's **cycle test** is a beautiful workload invariant. It stores $N$ keys that form a ring: key $n$ holds the pointer $(n+1) \bmod N$. Here $\text{next}(k)$ means the value stored at key $k$, which is the key it points to. Each transaction picks a random key $r$, reads $r_2 = \text{next}(r)$, $r_3 = \text{next}(r_2)$, $r_4 = \text{next}(r_3)$, then writes $r \to r_3$, $r_2 \to r_4$, $r_3 \to r_2$. That swaps two neighbors and keeps a single ring. The property under test is *isolation*: each transaction must behave as if it ran alone, with no other transaction's writes slipping in between its reads and its writes. The check walks the pointers from key 0 and expects to visit all $N$ keys before returning.

**Animation: The cycle test on 5 keys**
1. Start: key n points to n+1, and key 4 points back to 0. Walking from 0 visits 0, 1, 2, 3, 4: one ring of length 5.
2. Transaction A picks r = 1 and reads keys 1, 2, 3: r2 = 2, r3 = 3, r4 = 4.
3. A writes 1 to 3, 2 to 4, 3 to 2. Keys 2 and 3 swap places in the ring. The walk is 0, 1, 3, 2, 4: still all 5 keys.
4. Transaction B picked r = 2 but read the ring *before* A committed: r2 = 3, r3 = 4, r4 = 0. If isolation is broken and B commits anyway, it writes 2 to 4, 3 to 0, 4 to 3.
5. Result: 0 to 1 to 3 to 0. The walk closes after 3 keys and keys 2 and 4 are orphaned. The check fails, exposing the isolation bug no matter which component caused it.
6. Correct behavior: the database aborts B (it read keys A wrote) and B retries on the new ring. Then it writes 2 to 0, 4 to 1, 0 to 4, and the walk is 0, 4, 1, 3, 2: intact.

> **tip:** Good invariants are cheap to check and impossible to satisfy by accident. The cycle test does not care *how* isolation broke (a bug in a commit proxy, the server role that batches and commits transactions, a lost conflict check, a bad recovery). Any lost or interleaved write corrupts the ring.

Invariants like these check **safety**: nothing bad ever happens. **Liveness** means something good eventually happens, for example the cluster keeps committing whenever a majority is healthy. Liveness is harder to test, because uniformly random faults eventually *heal*. TigerBeetle found that its VOPR, which crashed, restarted and partitioned replicas uniformly at random, could not catch liveness bugs that a later fault would accidentally fix.

Their fix was a second phase they call **liveness mode**. After a period of normal random faults, the simulator:

1. picks a quorum of replicas to be the healthy *core*,
2. restarts any core replica that is down,
3. heals all partitions between core replicas,
4. makes every fault involving non-core replicas **permanent**.

Then it runs for a while and requires the core to process all transactions. FoundationDB's paper describes the same shape: return the environment to a state where recovery should be possible, then verify the cluster eventually recovers.

TigerBeetle's post on liveness mode walks through one bug it found, which the team called a *resonance bug*: two mechanisms that are each fine alone fell into step, so they lined up the same bad way every round. Each replica's log is a sequence of numbered operations, called ops, and a replica that falls behind repairs missing ops by asking its peers for them.

**Animation: A liveness bug found by TigerBeetle's liveness mode**
1. Setup from the TigerBeetle post: A is missing ops 5 and 6. B has op 6 but not 5; C has op 5 but not 6. Together B and C hold everything A needs.
2. A repairs both ops in parallel and spreads requests round-robin with a counter. Request 1 goes to B for op 5, request 2 goes to C for op 6. Both lack what was asked.
3. Next round, the same pairing. In the post's words A perfectly alternated between B and C, so op 5 always went to B and op 6 always to C, the most unfortunate way.
4. This repeats forever. In safety mode a random restart of A reset the counter and hid the bug; in liveness mode nothing heals it, so the simulator reports a replica still missing entries after a timeout.

How do you know the simulator actually reaches a scenario you care about? FoundationDB uses **conditional coverage macros**: a developer worried about the full-buffer case adds `TEST( buffer.is_full() );` (`TEST()`, now called `CODE_PROBE`), and the simulation results report how many distinct runs hit that condition. If the count is zero or tiny, they add buggification, workloads or faults until it is not.

One more oracle checks what clients *saw*. The workload records every operation's invocation and completion, stamped with simulated time, into a **history**; at the end of the run a checker asks whether some single sequential order of those operations, consistent with their real-time order and the object's specification, explains every result. That is a linearizability check, and for transactions Elle, Jepsen's checker for transactional histories, looks for isolation anomalies. The sled simulation guide suggests exactly this oracle. In a simulator the history is cheap to record, timestamps come from one global clock, and a failing history can be replayed. How the checkers work belongs to the jepsen-fault-testing course.

**Quiz:** Your DST suite injects only crashes that always restart within 2 simulated seconds and partitions that always heal within 5. Which bug is it most likely to miss?
A. Two leaders committing different values in the same term
B. A follower that never catches up while one peer stays permanently down
C. A torn write corrupting the log
D. An off-by-one in log index comparison

*Answer:* B. A follower that never catches up while one peer stays permanently down. That is a liveness bug, and it hides whenever faults heal on their own, exactly as in TigerBeetle's resonance bug. The other options are safety violations that can show up under transient faults. To catch liveness bugs, make some faults permanent and require a healthy quorum to keep making progress.

**Quiz:** Why is the cycle test's check (walk from key 0, expect N distinct keys) a stronger oracle than checking that each transaction returned success?
A. It runs faster than checking return codes
B. It never needs to read the database
C. It catches lost or interleaved writes even when every transaction reported success
D. It tests liveness instead of safety

*Answer:* C. It catches lost or interleaved writes even when every transaction reported success. Isolation bugs typically return success while corrupting data. The ring property can only survive if every committed transaction behaved as if it ran alone, so it detects silent corruption that per-call results cannot. It is still a safety check.

## Lesson 7: Build it: simulate a Raft cluster and catch two planted bugs

Time to assemble everything. This lab runs a small Raft, the protocol from the consensus course, under a deterministic simulator: three nodes, a seeded network, crashes, partitions, oracles after every event and a liveness phase. Recall from that course: a candidate wins with a majority of votes in a term, a node votes at most once per term, and a leader may only commit an entry from its *own* term by counting replicas. Two planted bugs, switched on by name, break those rules. The consensus course's build-it lab (lesson 6) planted the same two: its 200 random seeds caught the commit bug but never the vote bug, which needed a scripted schedule. Here the node is sans-IO and a seeded swarm must find both.

Parts 1 to 11 below are the whole lab file, `dst_raft.py` (about 330 lines); paste them in order into one file. Every number in this lesson and lesson 9 comes from this code. Not shown: the print statements of the Step 5 replay and lesson 9's small driver scripts.

```
# dst_raft.py, part 1 of 11: a sans-IO Raft node, its state and helpers
import hashlib, heapq, itertools, random

ELECTION_MIN, ELECTION_MAX, HEARTBEAT = 150, 300, 50     # ms

class Node:
    def __init__(self, nid, ids, durable, rng, bugs):
        self.id, self.ids, self.rng, self.bugs = nid, ids, rng, bugs
        self.term, self.voted_for, log = durable            # persistent
        self.log = list(log)                                # [(term, cmd)]
        self.role, self.commit, self.applied = "follower", 0, 0   # volatile
        self.votes, self.next, self.match = set(), {}, {}
        self.timer_gen, self.cov = 0, set()

    def last(self):                                         # (index, term)
        return len(self.log), (self.log[-1][0] if self.log else 0)

    def term_at(self, i):
        return self.log[i - 1][0] if 1 <= i <= len(self.log) else 0

    def persist(self):
        voted = None if "votedFor" in self.bugs else self.voted_for   # BUG 1
        return ("persist", (self.term, voted, tuple(self.log)))

    def reset_timer(self, now, out):
        self.timer_gen += 1                     # any older timer is now stale
        if self.role == "leader":
            wait = HEARTBEAT
        else:
            wait = self.rng.randint(ELECTION_MIN, ELECTION_MAX)
        out.append(("timer", now + wait, self.timer_gen))

    def become_follower(self, term, out):
        if term > self.term:
            self.term, self.voted_for = term, None
            out.append(self.persist())
        self.role = "follower"
```
*Part 1 of `dst_raft.py`. `Node` is sans-IO: it never touches a socket, a file or the clock, and its only randomness is the generator passed in. Bug 1 lives in `persist`: with `votedFor` switched on, the vote never reaches durable state.*

```
    # dst_raft.py, part 2 of 11 (inside Node): the step function
    def step(self, now, ev):                    # (state, event) -> outputs
        out, kind = [], ev[0]
        if kind == "start":
            self.reset_timer(now, out)
        elif kind == "timer":
            if ev[1] != self.timer_gen:
                return out                      # stale timer: ignore
            if self.role == "leader":
                self.broadcast_append(out)      # heartbeat
            else:                               # start an election
                self.role, self.term, self.voted_for = "candidate", self.term + 1, self.id
                self.votes = {self.id}
                out.append(self.persist())
                li, lt = self.last()
                for p in self.ids:
                    if p != self.id:
                        out.append(("send", p, ("vote_req", self.term, self.id, li, lt)))
            self.reset_timer(now, out)
        elif kind == "client":
            if self.role == "leader":           # followers drop client commands
                self.log.append((self.term, ev[1]))
                out.append(self.persist())
                self.match[self.id] = len(self.log)
                self.broadcast_append(out)
        elif kind == "msg":
            self.on_msg(now, ev[1], out)
        return out
```
*Part 2: the step function maps (state, event) to outputs. Each timer carries a generation number, so setting a new timer makes every older one stale. A follower that times out becomes a candidate in a new term, votes for itself and persists that before asking.*

```
    # dst_raft.py, part 3 of 11 (inside Node): votes and becoming leader
    def on_msg(self, now, m, out):
        if m[1] > self.term:                    # a newer term: step down first
            self.become_follower(m[1], out)
        if m[0] == "vote_req":
            _, t, cand, li, lt = m
            my_li, my_lt = self.last()
            up_to_date = (lt, li) >= (my_lt, my_li)
            grant = t == self.term and self.voted_for in (None, cand) and up_to_date
            if grant:
                self.voted_for = cand
                out.append(self.persist())
                self.reset_timer(now, out)
            out.append(("send", cand, ("vote", self.term, self.id, grant)))
        elif m[0] == "vote":
            _, t, frm, granted = m
            if self.role == "candidate" and t == self.term and granted:
                self.votes.add(frm)
                if len(self.votes) * 2 > len(self.ids):
                    self.role = "leader"
                    self.next = {p: len(self.log) + 1 for p in self.ids}
                    self.match = {p: 0 for p in self.ids}
                    self.match[self.id] = len(self.log)
                    out.append(("leader", self.term))
                    self.broadcast_append(out)
                    self.reset_timer(now, out)
        elif m[0] == "append":
            self.on_append(now, m, out)
        elif m[0] == "append_resp":
            self.on_append_resp(m, out)
```
*Part 3: the vote rule from the consensus course (same term, no other vote this term, a log at least as up to date) and becoming leader on a strict majority. The `leader` output exists so the runtime can check Election Safety.*

```
    # dst_raft.py, part 4 of 11 (inside Node): AppendEntries on the follower
    def on_append(self, now, m, out):         
        _, t, leader, prev, prev_t, entries, lcommit = m
        def reply(ok, index):
            out.append(("send", leader, ("append_resp", self.term, self.id, ok, index)))
        if t < self.term:
            return reply(False, 0)              # stale leader
        self.role = "follower"
        self.reset_timer(now, out)
        if prev > len(self.log) or self.term_at(prev) != prev_t:
            return reply(False, 0)              # no match at prev
        changed = False
        for k, e in enumerate(entries):
            i = prev + 1 + k
            if i <= len(self.log) and self.log[i - 1][0] != e[0]:
                self.cov.add("truncate")        # coverage counter (lesson 9)
                del self.log[i - 1:]            # conflict: truncate
                changed = True
            if i > len(self.log):
                self.log.append(e)
                changed = True
        if changed:
            out.append(self.persist())
        last_new = prev + len(entries)
        if lcommit > self.commit:
            self.commit = max(self.commit, min(lcommit, last_new))
            self.apply(out)
        reply(True, last_new)
```
*Part 4: the follower side of AppendEntries. It rejects a stale leader or a log that does not match at `prev`, truncates only at a real conflict, and moves its commit index to min(leaderCommit, last new index). `cov` is a coverage counter that lesson 9 reads.*

```
    # dst_raft.py, part 5 of 11 (inside Node): the leader, replication and commit
    def send_append(self, peer, out):
        prev = self.next[peer] - 1
        out.append(("send", peer, ("append", self.term, self.id, prev,
                    self.term_at(prev), tuple(self.log[prev:]), self.commit)))

    def broadcast_append(self, out):
        for p in self.ids:
            if p != self.id:
                self.send_append(p, out)

    def on_append_resp(self, m, out):
        _, t, frm, ok, index = m
        if self.role != "leader" or t != self.term:
            return
        if ok:
            self.match[frm] = max(self.match.get(frm, 0), index)
            self.next[frm] = max(self.next[frm], index + 1)
            self.advance_commit(out)
        else:                                   # back up one entry and retry
            self.next[frm] = max(1, self.next[frm] - 1)
            self.send_append(frm, out)

    def advance_commit(self, out):
        for n in range(len(self.log), self.commit, -1):
            count = sum(1 for p in self.ids if self.match.get(p, 0) >= n)
            if count * 2 > len(self.ids) and (
                    self.term_at(n) == self.term or "oldTermCommit" in self.bugs):  # BUG 2
                self.commit = n
                break
        self.apply(out)

    def apply(self, out):
        while self.applied < self.commit:
            self.applied += 1
            out.append(("apply", self.applied, self.log[self.applied - 1][1]))
```
*Part 5: the leader side. A rejected append backs `next` up one entry and retries. Bug 2 lives in `advance_commit`: with `oldTermCommit` on, a majority count alone commits an entry from an older term, the Figure 8 trap from the consensus course.*

**Step 1: wire it to a simulated world** (parts 6 to 9). Each message is dropped with probability `p_drop`, duplicated with `p_dup`, and otherwise delivered after a latency drawn uniformly between `lat_min` and `lat_max`, which reorders messages. A partition splits the nodes into two sides that cannot talk. A **crash** stops all events to a node, so its volatile state (role, commit index, next and match indexes) is gone; a **restart** builds a new node from durable state only (term, vote, log). Because the runtime applies a step's persist outputs before its sends, a crash between steps loses nothing that was promised.

**Step 2: oracles after every event**, from the Raft paper's guarantees. **Election Safety**: at most one leader per term. **Log Matching**: if two logs hold an entry with the same index and term, they are identical up to that index. **State Machine Safety**: no two nodes apply different commands at the same index. A **liveness phase** (part 10) follows the faults.

```
# dst_raft.py, part 6 of 11: the simulator (runtime, world and oracles)
class Violation(Exception):
    pass

class Sim:                                      # the runtime and the world
    def __init__(self, seed, bugs=(), cfg=None, n=3, schedule=None):
        self.seed, self.bugs, self.n, self.ids = seed, set(bugs), n, list(range(n))
        self.rng = random.Random(seed)          # network and client targets
        self.cfg = cfg or swarm_config(random.Random(seed ^ 0x5EED))
        self.q, self.seq, self.now, self.events = [], 0, 0, 0
        self.durable = {i: (0, None, ()) for i in self.ids}   # survives crashes
        self.up, self.nodes, self.incarnation = {}, {}, {i: 0 for i in self.ids}
        self.partition, self.leaders, self.committed = None, {}, {}
        self.coverage, self.next_cmd, self.trace = set(), 1, hashlib.sha256()
        self.schedule = self.make_schedule() if schedule is None else schedule
        for i in self.ids:
            self.boot(i)
        for f in self.schedule:
            self.at(f[0], ("fault",) + tuple(f[1:]))
        crng, t = random.Random(seed ^ 0xC11E), 0    # client request times
        while t < self.cfg["fault_ms"]:
            t += crng.randint(20, 200)
            self.at(t, ("client_req",))

    def at(self, t, ev):                        # seq breaks time ties
        heapq.heappush(self.q, (t, self.seq, ev))
        self.seq += 1

    def cut(self, a, b):                        # does the partition separate a, b?
        return self.partition is not None and (a in self.partition) != (b in self.partition)
```
*Part 6: `Sim` holds the world. Each kind of decision has its own generator: network and client targets (`rng`), the swarm configuration, the fault schedule, client request times, and one per node incarnation (part 7). `seq` breaks time ties as in lesson 2.*

```
    # dst_raft.py, part 7 of 11 (inside Sim): boot, and performing outputs
    def boot(self, i):                          # a node from durable state only
        self.incarnation[i] += 1
        rng = random.Random(f"{self.seed}-{i}-{self.incarnation[i]}")
        self.nodes[i] = Node(i, self.ids, self.durable[i], rng, self.bugs)
        self.nodes[i].cov = self.coverage
        if self.durable[i][1] is not None:
            self.coverage.add("reboot_holding_vote")
        self.up[i] = True
        self.deliver(i, ("start",))

    def deliver(self, i, ev):
        if not self.up[i]:
            return
        outs = self.nodes[i].step(self.now, ev)
        for o in outs:                          # persist first (fsync before reply)
            if o[0] == "persist":
                self.durable[i] = o[1]
        for o in outs:
            if o[0] == "send":
                self.net_send(i, o[1], o[2])
            elif o[0] == "timer":               # tagged with the incarnation
                self.at(o[1], ("timer", i, self.incarnation[i], o[2]))
            elif o[0] == "apply":               # State Machine Safety
                if self.committed.setdefault(o[1], o[2]) != o[2]:
                    raise Violation("StateMachineSafety")
            elif o[0] == "leader":              # Election Safety
                if self.leaders.setdefault(o[1], i) != i:
                    raise Violation("ElectionSafety")
```
*Part 7: a restart builds a new `Node` from durable state alone, with a fresh generator. `deliver` performs a step's outputs in a fixed order, persists before sends, and holds two oracles: the first leader seen per term and the first command applied per index.*

```
    # dst_raft.py, part 8 of 11 (inside Sim): network, Log Matching, fault schedule
    def net_send(self, src, dst, msg):
        c = self.cfg
        if self.cut(src, dst) or self.rng.random() < c["p_drop"]:
            return
        copies = 2 if self.rng.random() < c["p_dup"] else 1
        for _ in range(copies):                 # random latency reorders messages
            lat = self.rng.randint(c["lat_min"], c["lat_max"])
            self.at(self.now + lat, ("net", src, dst, msg))

    def check_log_matching(self):               # same (index, term): same prefix
        for a, b in itertools.combinations(self.nodes.values(), 2):
            for k in range(min(len(a.log), len(b.log)) - 1, -1, -1):
                if a.log[k][0] == b.log[k][0]:
                    if a.log[:k + 1] != b.log[:k + 1]:
                        raise Violation("LogMatching")
                    break

    def make_schedule(self):                    # faults as plain data, shrinkable
        frng, c, sched, t = random.Random(self.seed ^ 0xFA17), self.cfg, [], 0
        while (t := t + frng.randint(50, 600)) < c["fault_ms"]:
            r = frng.random()
            if r < c["p_crash"]:
                node = frng.randrange(self.n)
                sched += [(t, "crash", node), (t + frng.randint(10, 800), "restart", node)]
            elif r < c["p_crash"] + c["p_partition"]:
                side = tuple(sorted(frng.sample(self.ids, frng.randint(1, self.n - 1))))
                sched += [(t, "partition", side), (t + frng.randint(50, 1500), "heal")]
        return sched
```
*Part 8: the seeded network, the Log Matching oracle, and the fault schedule, drawn up front as plain data such as `(139, 'crash', 1)` so lesson 9 can rerun any subset of it. The `:=` operator needs Python 3.8 or later.*

```
    # dst_raft.py, part 9 of 11 (inside Sim): one event
    def handle(self, ev):
        k = ev[0]
        if k == "net" and not self.cut(ev[1], ev[2]):   # partitions hit in-flight too
            self.deliver(ev[2], ("msg", ev[3]))
        elif k == "timer":
            _, i, inc, gen = ev
            if self.up[i] and self.incarnation[i] == inc:   # timers die in a crash
                self.deliver(i, ("timer", gen))
        elif k == "client_req":
            self.deliver(self.rng.randrange(self.n), ("client", self.next_cmd))
            self.next_cmd += 1
        elif k == "fault" and ev[1] == "crash":
            self.up[ev[2]] = False              # volatile state is gone
        elif k == "fault" and ev[1] == "restart" and not self.up[ev[2]]:
            self.boot(ev[2])
        elif k == "fault" and ev[1] in ("partition", "heal"):
            self.partition = set(ev[2]) if ev[1] == "partition" else None
        elif k == "liveness_cmd":
            for i in self.ids:
                self.deliver(i, ("client", ev[1]))
```
*Part 9: one event. A crash only marks the node down: it gets no more events, and its pending timers die because they carry the old incarnation. Its last in-memory log stays visible to the Log Matching check.*

```
    # dst_raft.py, part 10 of 11 (inside Sim): the fault phase, then liveness
    def loop(self, until, probe=None):
        while self.q and self.q[0][0] <= until:
            self.now, _, ev = heapq.heappop(self.q)
            self.events += 1
            self.trace.update(repr((self.now, ev)).encode())   # lesson 3
            if probe and ev[0] in ("fault", "client_req"):
                continue                        # phase 2: no new faults or traffic
            self.handle(ev)
            self.check_log_matching()           # after every event
            if probe and sum(any(c == probe for _, c in n.log[:n.commit])
                             for n in self.nodes.values()) * 2 > self.n:
                return "ok"                     # probe committed on a majority
        if probe:
            raise Violation("Liveness")
        return "ok"

    def run(self, liveness=True):
        end = self.cfg["fault_ms"]
        self.loop(end)                          # phase 1: faults
        if not liveness:
            return "ok"
        self.partition, self.now = None, end    # phase 2: heal, restart, no loss
        self.cfg = dict(self.cfg, p_drop=0.0, p_dup=0.0)
        for i in self.ids:
            if not self.up[i]:
                self.boot(i)
        for k in range(20):
            self.at(end + 200 + 100 * k, ("liveness_cmd", 10 ** 6))
        return self.loop(end + 5000, probe=10 ** 6)
```
*Part 10: the run loop. Phase 1 runs the fault schedule, checking Log Matching after every event. Phase 2 tests liveness: it heals the partition, restarts every crashed node, turns drops and duplicates off, ignores further faults and client requests, and sends a probe command every 100 ms; if a majority has not committed it within 5 simulated seconds, the run fails with a Liveness violation. This is the simple heal-everything kind of liveness check; TigerBeetle's liveness mode (lesson 6), which keeps some faults permanent, is stronger.*

```
# dst_raft.py, part 11 of 11: configurations and the seed loop
def swarm_config(r):                            # one random configuration per seed
    lat_min = r.randint(1, 30)
    return dict(fault_ms=6000,                  # 6 s of faults, then liveness
                p_crash=r.choice([0.0, r.uniform(0.2, 1.0)]),
                p_partition=r.choice([0.0, r.uniform(0.0, 0.8)]),
                p_drop=r.choice([0.0, r.uniform(0.0, 0.3)]),
                p_dup=r.choice([0.0, r.uniform(0.0, 0.2)]),
                lat_min=lat_min, lat_max=lat_min + r.randint(0, 120))

def fixed_config():
    return dict(fault_ms=6000, p_crash=0.5, p_partition=0.5, p_drop=0.05,
                p_dup=0.02, lat_min=1, lat_max=20)

def run_seed(seed, bugs=(), cfg=None, schedule=None, liveness=True):
    s = Sim(seed, bugs, cfg=cfg, schedule=schedule)
    try:
        return s.run(liveness), s
    except Violation as v:
        return str(v), s

if __name__ == "__main__":                      # python3 dst_raft.py votedFor
    import collections, sys, time
    bugs, fails, t0 = tuple(sys.argv[1:]), collections.defaultdict(list), time.time()
    for seed in range(10000):
        res, _ = run_seed(seed, bugs)
        if res != "ok":
            fails[res].append(seed)
    passed = 10000 - sum(len(v) for v in fails.values())
    print(f"bugs {bugs}: {passed} of 10000 seeds pass, {10000 / (time.time() - t0):.0f} seeds/s")
    for sig, seeds in fails.items():
        print(f"  {sig}: {len(seeds)} seeds, first {seeds[:3]}")
```
*Part 11, Step 3, the swarm runner: each fault type is off with probability 1/2 or gets a random rate. Real output of `python3 dst_raft.py votedFor`: `9966 of 10000 seeds pass, 628 seeds/s` and `ElectionSafety: 34 seeds, first [476, 1118, 1512]`.*

**Step 4: results.** With no bugs, all 10,000 seeds passed every safety oracle and the liveness phase. With bug 1 on, 34 seeds failed Election Safety, the first at seed 476. With bug 2 on, 3 seeds failed State Machine Safety: 2171, 4241 and 8827. In one run the runner did about 600 seeds per second on one core, roughly 810 events per seed. Each seed covers about 6.35 simulated seconds, so that is about 3,800 times faster than real time, matching lesson 2's cost model: about 128 events per simulated second at 2 microseconds each.

**Animation: Seed 476 replayed: two leaders in term 1**
1. t = 139 ms: n1 crashes. t = 204: n2 times out and becomes a candidate in term 1, voting for itself, which is persisted except for the vote (bug 1).
2. t = 216: n0 grants. With its own vote n2 has 2 of 3, so at t = 231 n2 is leader of term 1, and the oracle records it.
3. t = 522: n2 crashes; n0 then runs for term 2 alone and crashes at 937. t = 865: n1 restarts at term 0. t = 905: n2 restarts with term 1 but votedFor empty, because the vote was never persisted.
4. t = 1022: n1 times out and asks for votes in term 1. n2 believes it has not voted in term 1 and grants.
5. t = 1029: n1 becomes leader of term 1, a second leader for the same term. Election Safety fires at event 49 of the run.

**Step 5: replay with logging.** That story was read off a replay: rerunning seed 476 with print statements wrapped around `deliver` and `handle` (they draw no random numbers, so the run is identical) printed each fault, candidacy, vote and leadership change with its simulated time. Bug 2 is a longer story. Seed 2171 fails at simulated time 4,204 ms after 341 events and 30 scheduled faults: n2, leader in term 8, commits index 3 (a command written in term 1) by counting replicas; later n0, holding a term-7 entry at index 3, wins term 10 and overwrites it, so index 3 is applied as command 12 on one node and command 22 on another. Lesson 9 shrinks that run.

**Predict:** Bug 1 can only fire after a crash and restart. A fixed configuration makes every fault slot a crash or a partition, with 5% drops, 2% duplicates and 1 to 20 ms latency. Will it find more or fewer failing seeds than the swarm?

*Answer:* **More**, for both bugs. Over 10,000 seeds each, the fixed configuration found bug 1 in 76 seeds and bug 2 in 47, against 34 and 3 for the swarm. The swarm switches crashes off in half its runs and partitions off in half. Variants of the fixed configuration show which faults matter: without partitions bug 2 never fired (0 seeds), and without drops and duplicates both counts rose, to 92 and 62. Drops passively suppress both bugs here.

**Animation: Failing seeds out of 10,000, per configuration**
1. Bug 1 (votedFor not persisted). The no-drops and no-partitions bars are the fixed configuration with that fault removed. All find bug 1; fixed finds it about twice as often as the swarm.
2. Bug 2 (old-term commit). The swarm found 3 seeds, the fixed configuration 47. Without partitions, none: in this simulator bug 2 never fired without them.
3. Removing drops helped both bugs: a fault can suppress the very behavior another fault needs. Measured on this lab's simulator only; other systems and bugs differ.

So did swarm testing fail? Not quite. A fixed configuration wins when someone already knows which faults a bug needs, and here the lab's author did. The swarm paper's argument is about the bugs nobody has anticipated: features are almost certain both to suppress some behaviors and to be required for others, and you cannot know in advance which. A swarm keeps every combination, including the ones a hand-tuned configuration rules out. In practice teams run both, and TigerBeetle's own VOPR source carries a note to test long-and-few crashes separately from short-and-many.

> **key:** Assembling the lab took four pieces: a sans-IO node, a runtime that orders persists before sends, oracles taken from the protocol's own guarantees, and a seed loop. Each bug became a seed you can replay in milliseconds.

**Quiz:** With bug 1, why is Election Safety the oracle that fires, rather than State Machine Safety?
A. Two leaders in one term is itself a violation, detected the moment the second leader is elected, before any conflicting command has to be applied
B. State Machine Safety only checks the leader's log
C. Because bug 1 never causes two leaders
D. Because Log Matching runs first and masks it

*Answer:* A. Two leaders in one term is itself a violation, detected the moment the second leader is elected, before any conflicting command has to be applied. Election Safety is checked when a node becomes leader, so the second leader of term 1 is caught at once (event 49 of seed 476). Two leaders could later write different entries and break State Machine Safety too, but the earlier, more specific oracle points straight at the cause.

**Quiz:** The lab runs about 600 seeds per second on one core. A nightly job gets 64 cores for 8 hours. Roughly how many seeds is that, and how many bug-2 failures should the swarm expect at its measured rate of 3 per 10,000?
A. About 11 million seeds and 3,300 failures
B. About 1.1 billion seeds and 330,000 failures
C. About 110 million seeds and 33,000 failures
D. About 600 seeds and no failures

*Answer:* B. About 1.1 billion seeds and 330,000 failures. 600 seeds per second x 64 cores x 28,800 seconds is about 1.1 billion seeds. At 3 per 10,000 that is about 330,000 failing seeds, mostly duplicates of one bug, which is why triage (lesson 9) matters. Randomized simulation is embarrassingly parallel, which is why the real systems run it around the clock.

## Lesson 8: Replaying failures, the limits of DST, and who uses it

When a simulation fails, the output is tiny: a seed and the code version. TigerBeetle's docs say the seed plus the Git commit is enough to replay the exact simulation and bug locally. From there debugging is ordinary single-process debugging: set breakpoints, add logging, re-run as often as you like.

Adding logs is safe for the reason lesson 2's last quiz gave: a log line consumes no random numbers and schedules no events, so, as the FoundationDB paper notes, extra logging generally does not affect the deterministic order of events. The paper adds that when a bug was first found in production, the team's first step was usually to improve the simulation until it reproduced the bug there, and only then to debug it.

**Animation: From a nightly failure to a fix**
1. The swarm runs many seeds in parallel. Randomized testing is embarrassingly parallel (every seed runs on its own, with no communication between runs), so FoundationDB developers burst extra capacity before major releases.
2. A failing run reports only its seed and commit. Replaying them reproduces the failure exactly, every time.
3. Iterate: add logging, re-run, inspect. Logging does not change event order, so the bug cannot vanish while you watch it.
4. After the fix, the specific scenario becomes a targeted test, and the random swarm keeps exploring new seeds against the new code.

**Predict:** You fix the bug, re-run the failing seed, and it passes. Does that prove the fix works?

*Answer:* Not by itself. The seed replays exactly only on the **same code**. Your fix may change how many random numbers are drawn or which events are scheduled, so the same seed can now drive a completely different execution that never reaches the old scenario. This is why TigerBeetle pairs the seed with the commit. Confirm a fix by reasoning about the replayed trace, by a targeted test that forces the scenario (TigerBeetle keeps such specific cases in its `replica_test.zig`), and by many new seeds. Lesson 9 measures how fragile a seed is and what to keep instead.

**Animation: What each testing approach gives you**
1. Simplified summary, building on the FoundationDB paper's related-work discussion (1 = yes). Real-cluster fault injection runs real code under faults but lacks deterministic reproducibility.
2. Model checking can be more exhaustive than simulation, but it verifies a model rather than the actual implementation.
3. DST gives real code, faults and reproducibility together. It is still a random search: it can never prove the absence of bugs, only make finding them cheap.

The FoundationDB paper is frank about limits:

- Simulation cannot reliably detect **performance** problems, such as an imperfect load-balancing algorithm.
- It cannot test **third-party libraries** or any code not written against the simulated interfaces. FoundationDB therefore avoided external dependencies; it replaced Apache ZooKeeper (a widely used coordination service that keeps small, strongly consistent cluster metadata) with its own Paxos after real-world fault injection found two bugs in ZooKeeper.
- Bugs in the **filesystem or OS**, or a misunderstanding of their contract, still bite. Several FoundationDB bugs came from the real OS contract being weaker than the team believed: the simulation can only be as harsh as the team's understanding of the real contract.

> **warn:** A passing simulation is only as good as its fault model and its oracles. If your simulated disk never loses unsynced writes, you have not tested crash recovery; if no oracle checks liveness, a stuck cluster passes.

There are two ways to get determinism, as the docs of Antithesis put it (Antithesis is a company that sells deterministic simulation testing as a service). **Design it in**: write the system so every nondeterministic component is pluggable. FoundationDB built its Flow runtime for this (lesson 2: its scheduler, network and clock can be swapped for simulated ones), TigerBeetle stubs out clock, network and disk for its VOPR, and Rust libraries such as turmoil and MadSim provide simulated runtimes, networks and filesystems. This is generally impractical for systems already in production.

**Or impose it from outside**: run ordinary software inside a deterministic hypervisor. A hypervisor is the layer that runs virtual machines; a deterministic one makes everything the guest software can observe, including time and the order its threads run, repeat exactly from run to run, which is Antithesis's approach.

The payoff is documented. FoundationDB's docs report tens of thousands of simulations every night and an estimated equivalent of about one trillion CPU-hours of simulation overall; the paper credits simulation for letting a small team attempt ground-up rewrites of major subsystems. TigerBeetle runs its simulator 24/7 on 1024 cores against the latest version.

> **key:** DST turns rare, timing-dependent bugs into seeds. The engineering cost is up front (every source of nondeterminism behind an interface, plus good oracles), and the return is that every bug found is a bug you can replay and fix.

**Quiz:** Which system is the *weakest* fit for designing DST in from the start?
A. A new replicated log written in-house with its own network and disk layer
B. A large existing service built on many third-party clients, thread pools and direct system calls
C. A consensus library whose I/O already goes through small traits
D. A storage engine with a single-threaded event loop

*Answer:* B. A large existing service built on many third-party clients, thread pools and direct system calls. Designing DST in requires every source of nondeterminism to be pluggable, which is hard to retrofit across many dependencies and threads. The Antithesis docs call it generally impractical for systems already in production; that is the case a deterministic hypervisor targets. The other three are close to the FoundationDB and TigerBeetle shape.

**Quiz:** Your simulation suite has been green for months, yet production suffers a throughput collapse under a skewed workload. What is the most likely explanation?
A. The simulator is not deterministic
B. The seeds were reused
C. Simulation does not reliably detect performance issues such as poor load balancing
D. The cycle test has a bug

*Answer:* C. Simulation does not reliably detect performance issues such as poor load balancing. The FoundationDB paper lists this exact limitation: simulated time and simulated hardware do not model real performance well enough to catch problems like imperfect load balancing. Performance needs separate testing on real hardware, which FoundationDB does nightly in an environment called Circus.

## Lesson 9: From failing seed to fix: shrinking, triage and keeping reproductions

Seed 476 from the lab fails, and replaying it is easy. But its fault schedule holds 42 faults (21 crashes with their restarts), and only some of them matter. Reading a run with 42 faults to find the 4 that cause the bug is slow work. This lesson covers the part of DST that starts after the red light: making the failure small, grouping thousands of failures by cause, and keeping a reproduction that survives the next commit.

**Shrinking** needs the run's inputs to be data. In the lab the fault schedule is drawn up front from its own generator as a plain list such as `(139, 'crash', 1)`, so the simulator can be rerun with any subset of it while everything else still comes from the seed. The search is **delta debugging** (Zeller and Hildebrandt, 2002), whose minimizing algorithm is called *ddmin*: split the list into $n$ chunks and test each chunk on its own and each complement (the list minus one chunk); if the failure persists, keep the smaller list; if no removal works, double $n$ and try finer chunks. It stops at a **1-minimal** list, one where removing any single fault makes the failure disappear. Their paper reduced a Mozilla crash from 95 user actions to 3 in 82 test runs.

```
from dst_raft import Sim, run_seed

def fails(seed, bugs, sched, want):            # rerun with this schedule only
    return run_seed(seed, bugs, schedule=sched)[0] == want

def ddmin(seed, bugs, sched, want, log):
    n = 2
    while len(sched) >= 2:
        size = len(sched) // n
        chunks = [sched[i*size:(i+1)*size] if i < n-1 else sched[i*size:] for i in range(n)]
        reduced = False
        for i in range(n):                         # try each complement
            cand = [f for j, c in enumerate(chunks) if j != i for f in c]
            ok = fails(seed, bugs, cand, want); log.append((len(cand), ok))
            if ok:
                sched, n, reduced = cand, max(n - 1, 2), True
                break
        if not reduced:
            if n >= len(sched): break
            n = min(len(sched), 2 * n)
    return sched

full, log = Sim(476, ("votedFor",)).schedule, []
small = ddmin(476, ("votedFor",), list(full), "ElectionSafety", log)
print(len(full), "faults ->", len(small), "in", len(log), "runs:", small)
```
*The lab's shrinker, a compact version of ddmin that tries complements only. `fails` reruns the seed with a candidate schedule and checks for the same oracle failure. Real output: `42 faults -> 4 in 21 runs:` and the 4 faults listed below.*

**Animation: Shrinking seed 476's fault schedule**
1. The full schedule: 42 faults. Run 1 removed the first half and the failure vanished; run 2 removed the second half and it still failed.
2. Halving again: 21 to 10 at run 4, then 10 to 5 at run 6. Each accepted step kept the ElectionSafety failure.
3. Finer chunks: removing 1 of the 5 faults still failed at run 17. Four more runs removed each remaining fault in turn and the failure vanished every time, so 4 faults are 1-minimal. 21 runs in total.

The 4 survivors read like the bug report: crash n1 at 139 ms, crash n2 at 522 ms, restart n1 at 865 ms, restart n2 at 905 ms. That is the story from the lab, with nothing else in the way. Seed 2171 (bug 2) shrank far less: from 30 faults to 16 in 128 runs, and that 16 is still 1-minimal. The likely reason is that removing a fault changes every later random draw. The network's drops and latencies come from one shared generator, so a run with one crash fewer draws different latencies for every later message, and the precise schedule bug 2 needs usually falls apart. Shrinking works best when each class of decision draws from its own stream, which is why the lab already draws the fault schedule, client request times and each node's timers from separate generators; only the network and the choice of which node receives each client command still share one.

**Triage.** One bug can fail thousands of seeds, and a real suite has several bugs at once. Running the lab's 10,000 seeds with both bugs on (`python3 dst_raft.py votedFor oldTermCommit`) gave 37 failures in two buckets, keyed by the failing oracle: `ElectionSafety`, 34 seeds starting at 476, and `StateMachineSafety`, 3 seeds starting at 2171. Bucket by a **failure signature** (which oracle or assertion fired, and where), investigate one small, early seed per bucket, and count the rest. Signatures are a starting point, not proof: one bug can trip several oracles, and two bugs can trip the same one.

**Animation: From a night of failures to regression tests**
1. 37 of 10,000 seeds fail. Grouping by the oracle that fired gives two buckets, so two investigations, not 37.
2. Shrink the smallest seed in each bucket: seed 476's 42 faults become 4.
3. Keep the seed and commit for exact replay, and the shrunk schedule as data. Neither survives code changes well, as the next experiment shows.
4. The durable artifact is a targeted test that builds the scenario directly through the step function and checks the invariant, independent of timing.

**Keeping reproductions alive.** Lesson 8 showed that a seed replays exactly only on the code that produced it. How fragile is that? In the lab, change the leader's heartbeat interval from 50 ms to 60 ms, leave both bugs in, and rerun the same 10,000 seeds. Bug 1 now fails 42 seeds, but only 7 of the original 34 still fail. Bug 2 fails 3 seeds, none of them the original three. Seed 476 happened to survive the change, but its 4-fault shrunk schedule passed under the new heartbeat. An unrelated tuning change made almost every stored reproduction stop reproducing, with the bugs still present.

```
import random
from dst_raft import Node

def test_vote_survives_restart(bugs):
    ids = [0, 1, 2]
    n2 = Node(2, ids, (0, None, ()), random.Random(0), bugs)
    n2.step(0, ("start",))
    outs = n2.step(300, ("timer", n2.timer_gen))      # n2 times out: term 1, votes for itself
    durable = [o[1] for o in outs if o[0] == "persist"][-1]
    n2 = Node(2, ids, durable, random.Random(1), bugs)  # crash, then reboot from disk
    outs = n2.step(400, ("msg", ("vote_req", 1, 1, 0, 0)))  # n1 asks for a vote in term 1
    granted = [o[2][3] for o in outs if o[0] == "send"][0]
    return "FAIL: voted twice in term 1" if granted else "pass"

print("fixed code:", test_vote_survives_restart(set()))
print("votedFor bug:", test_vote_survives_restart({"votedFor"}))
```
*A targeted regression test for bug 1, written against the sans-IO step function. Real output: `fixed code: pass` and `votedFor bug: FAIL: voted twice in term 1`.*

That test does not depend on timing, latency or the random stream. It builds the exact situation (vote, crash, reboot from durable state, a second request in the same term) and checks the invariant. It fails on the buggy code and passes on the fix, and it will keep meaning the same thing after the heartbeat changes. The sans-IO seam made it a dozen lines. TigerBeetle keeps such cases in `replica_test.zig`, using the same simulation infrastructure for specific cases that are hard or slow to reach at random.

**Quiz:** ddmin shrank seed 476's 42 faults to 4 and reported the result 1-minimal. What does that guarantee?
A. No schedule with fewer than 4 faults can make this seed fail
B. Removing any one of the 4 faults makes this failure disappear on this code
C. All 4 faults are needed to trigger bug 1 under any seed
D. The 4-fault schedule will keep reproducing the bug after unrelated code changes

*Answer:* B. Removing any one of the 4 faults makes this failure disappear on this code. 1-minimal is a local guarantee: ddmin checked that dropping each single remaining fault loses the failure. A different, smaller schedule could still fail, the result says nothing about other seeds, and the heartbeat experiment showed this exact 4-fault schedule passing after a 50 to 60 ms change while bug 1 was still present.

**Is the search reaching anything?** Conditional coverage counters, FoundationDB's `TEST()` macro (now called `CODE_PROBE`) from lesson 6, answer that. The lab counted two conditions over 10,000 swarm seeds. *A follower truncated conflicting log entries* happened in 2,317 seeds with the correct code. *A node rebooted while holding a vote for its current term* happened in 5,021 seeds with the correct code and in **zero** with bug 1, because the bug erases the very state the counter looks for. A counter stuck at zero means either the simulation never drives the system there, or the code cannot get there; both deserve a look.

Antithesis pushes this further. Its documentation describes treating each event in a run, every committed transaction and every injected fault, as a point where a new timeline can start, so one test run becomes a branching tree of timelines it calls a multiverse. Coverage instrumentation sends continuous feedback, and a guidance component steers the search toward new and interesting states instead of starting every run from scratch. Because the environment is deterministic, any branch that finds a bug can be replayed.

> **key:** A failing seed is the start of the work. Record faults as data so you can shrink them, bucket failures by signature, and turn each diagnosed bug into a targeted test, because a seed stops meaning the same thing as soon as the code changes.

**Quiz:** Shrinking seed 2171 stopped at 16 of 30 faults even though most of them look irrelevant. What change to the simulator would most help the shrinker?
A. Draw each class of decision (each node's network traffic, each fault, client requests) from its own generator, so removing one fault perturbs fewer later draws
B. Raise the drop rate so failures become more common
C. Stop checking Log Matching, so runs are faster
D. Use a cryptographic random number generator

*Answer:* A. Draw each class of decision (each node's network traffic, each fault, client requests) from its own generator, so removing one fault perturbs fewer later draws. ddmin assumes that removing an irrelevant fault leaves the rest of the run alone. With one shared generator, removing a crash shifts every later latency and drop, so the failure often vanishes for reasons unrelated to that crash. Separate streams localize the effect. Speed or randomness quality do not address the cause.

## Sources

- [FoundationDB docs: Simulation and Testing](https://apple.github.io/foundationdb/testing.html)
- [Zhou et al., FoundationDB: A Distributed Unbundled Transactional Key Value Store (SIGMOD 2021)](https://www.foundationdb.org/files/fdb-paper.pdf)
- [FoundationDB source: Buggify.h](https://github.com/apple/foundationdb/blob/main/flow/include/flow/Buggify.h)
- [FoundationDB source: Cycle workload](https://github.com/apple/foundationdb/blob/main/fdbserver/workloads/Cycle.cpp)
- [TigerBeetle docs: Safety](https://docs.tigerbeetle.com/concepts/safety/)
- [TigerBeetle: VOPR internals](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/internals/vopr.md)
- [TigerBeetle blog: Simulation Testing For Liveness](https://tigerbeetle.com/blog/2023-07-06-simulation-testing-for-liveness)
- [Groce et al., Swarm Testing (ISSTA 2012)](https://users.cs.utah.edu/~regehr/papers/swarm12.pdf)
- [Antithesis docs: How Antithesis works](https://antithesis.com/docs/introduction/how_antithesis_works/)
- [Antithesis docs: Deterministic simulation testing](https://antithesis.com/docs/resources/deterministic_simulation_testing/)
- [turmoil (tokio-rs)](https://github.com/tokio-rs/turmoil)
- [MadSim](https://github.com/madsim-rs/madsim)
- [Sans I/O: Writing I/O-Free (Sans-I/O) Protocol Implementations](https://sans-io.readthedocs.io/how-to-sans-io.html)
- [sled simulation guide (jepsen-proof engineering)](https://sled.rs/simulation.html)
- [Polar Signals: Deterministic Simulation Testing in Rust, A Theater Of State Machines](https://www.polarsignals.com/blog/posts/2025/07/08/dst-rust)
- [S2: Deterministic simulation testing for async Rust](https://s2.dev/blog/dst)
- [FoundationDB TestHarness2: determinism (unseed) check](https://github.com/apple/foundationdb/blob/main/contrib/TestHarness2/test_harness/run.py)
- [Python docs: PYTHONHASHSEED and hash randomization](https://docs.python.org/3/using/cmdline.html)
- [TigerBeetle source: simulated storage and ClusterFaultAtlas (storage.zig)](https://github.com/tigerbeetle/tigerbeetle/blob/main/src/testing/storage.zig)
- [TigerBeetle source: VOPR swarm options (vopr.zig)](https://github.com/tigerbeetle/tigerbeetle/blob/main/src/vopr.zig)
- [Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf)
- [Zeller and Hildebrandt, Simplifying and Isolating Failure-Inducing Input (TSE 2002)](https://www.st.cs.uni-saarland.de/papers/tse2002/tse2002.pdf)
- [Antithesis docs: Coverage instrumentation](https://antithesis.com/docs/instrumentation/)
