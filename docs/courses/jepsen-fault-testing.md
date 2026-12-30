# Jepsen-style fault testing: nemeses, histories and checkers

How Jepsen tests real databases: clients record ok, fail and info histories while a nemesis injects partitions, pauses, clock and disk faults, then Knossos and Elle check the claims.

Storage, I/O and distributed · Advanced · 9 lessons · about 150 minutes · https://devdump.katkode.com/courses/jepsen-fault-testing

Why it matters: Jepsen checks consensus systems against consistency models.

Prerequisites: [Raft and Paxos consensus](https://devdump.katkode.com/courses/raft-paxos-consensus.md)

## What you will learn

- Explain why consistency bugs hide on healthy clusters and how a Jepsen test's control node, clients, nemesis and checker fit together
- Record operations as ok, fail or info correctly and explain why a mislabeled timeout creates false alarms
- Trace how a WGL-style search decides whether a small register history is linearizable, and why cost grows with concurrency
- Build and run a toy client, nemesis and checker harness that catches stale reads and explain its output
- Choose faults (partition shapes, pauses, clock bumps, lost un-fsynced writes) that target a given mechanism
- Explain how Elle infers ww, wr and rw edges and incompatible orders from list-append reads, and read its output
- Pick a workload (register, set, bank, queue, list-append) that can expose a given claimed guarantee
- Read a Jepsen test and a published analysis: setup, generator, store output, claims, faults and findings

## Lesson 1: Why a healthy cluster hides consistency bugs

From the consensus course you know that Raft and Paxos keep replicas agreeing on a log as long as a majority can talk. Databases built on top of them make promises to their users: *linearizable* keys, *serializable* transactions, writes that are never lost once acknowledged. *Linearizable* means each operation on a key seems to happen at one instant between when it was sent and when it was answered, as if a single copy did all the work. *Serializable* means a group of reads and writes (a transaction) behaves as if the transactions ran one at a time in some order. Each such promise is a **consistency model**: a rule for which results clients are allowed to see. Lessons 3 and 7 make both precise. This course is about checking those promises from the outside, the way Jepsen does.

The trouble is that most of the dangerous code paths only run when something goes wrong: a leader is cut off by the network, a process freezes for a few seconds, a clock jumps. On a healthy cluster every replica agrees, so a test suite that never breaks anything will pass even when the failure handling is wrong. Unit tests also tend to test one component with mocks, while the bug lives in how many real processes interact.

**Jepsen** is a Clojure library (Clojure is a Lisp dialect that runs on the Java virtual machine) by Kyle Kingsbury for *opaque-box* testing: it runs the real database binaries on a real cluster, talks to them only through their normal client API, and judges them only by what clients observe. It never peeks at internal state, so whatever it reports is something a real user could have seen.

**Animation: One Jepsen test: control node, five DB nodes, one history**
1. Everything on the left runs as one Clojure program on the control node. It logs into the DB nodes n1 to n5 over SSH and installs the real database binaries there.
2. The generator, the test's schedule of operations, hands invocations (requests to start one) to logically single-threaded processes. Each process owns a client that talks to the database over its normal network API.
3. The same generator also schedules fault operations for the nemesis, a special process bound to no node. Here it cuts n4 and n5 off from the others while clients keep working.
4. Every operation's start (invoke) and end (completion) is appended to the history, including the nemesis's own operations, so faults can be lined up against client results later.
5. After the run the checker reads the whole history and asks one question: is there any way this history could have come from a system that keeps the promised consistency model?

A few terms you will use throughout:

- **Process**: a logically single-threaded actor that performs one operation at a time through its own client.
- **Generator**: the schedule of operations (reads, writes, faults) and their timing.
- **Nemesis**: the process that injects faults such as partitions, crashes, pauses and clock changes.
- **History**: the list of every invocation and completion, in the order they happened.
- **Checker**: code that decides whether the history is consistent with a model of correct behavior.

> **key:** Jepsen judges a system only by its history: what clients asked for and what they were told. A violation is reported only when **no** legal execution of the claimed model could explain that history, so, as long as the client records outcomes honestly, a failure is a real bug, not a guess.

Results land on the control node under `store/<test-name>/<date>/`, with the history, logs and the checker's verdict. The method has an honest limit that every Jepsen report repeats: testing can prove the presence of bugs, never their absence. A clean run means this workload with these faults found nothing. Lesson 4 assembles these parts into a runnable toy harness, and lesson 9 walks through a complete Jepsen test against a real database: how it installs the binaries, which command runs it, and how to read what it writes.

**Quiz:** Why does Jepsen insist on talking to the database only through its client API instead of reading each replica's internal state?
A. The promise being tested is about what clients observe, so a violation in the client-visible history is exactly a broken promise
B. Internal state is too large to copy over SSH quickly
C. Opaque-box tests run faster because no instrumentation is needed
D. Most databases encrypt their on-disk state

*Answer:* A. The promise being tested is about what clients observe, so a violation in the client-visible history is exactly a broken promise. Consistency models are defined over the operations clients perform and the results they get back. If the client-visible history is impossible under the claimed model, the system broke its promise, whatever the internals look like. Speed and encryption are not the reason.

**Quiz:** A team runs its integration tests 10,000 times on a five-node cluster with no faults and never sees a lost write. What does that tell you about lost writes during a leader change?
A. They cannot happen, because 10,000 runs is statistically enough
B. They are impossible because Raft guarantees committed entries survive
C. Very little: leader changes never happened in those runs, so the code that handles them was barely exercised
D. They can only happen if the disk is corrupted

*Answer:* C. Very little: leader changes never happened in those runs, so the code that handles them was barely exercised. Without injected faults the failure-handling paths rarely run at all. Raft's guarantee covers committed log entries; bugs often live around it, in reads served outside the log, client retries, or leases (time-limited grants that expire unless renewed). Repetition of a run that never triggers the path proves nothing about it.

## Lesson 2: Histories: invoke, ok, fail, and the indeterminate info

A Jepsen *operation* is a small map: a set of key and value pairs, where names starting with a colon are Clojure *keywords*, used as labels. The generator emits an invocation such as `{:type :invoke, :f :write, :value 3}`; `:f` names the function and `:value` its argument. Jepsen does not interpret `:f` or `:value` at all. Only your client and your checker give them meaning.

The client's `invoke!` function applies the operation to the database and returns a *completion* with one of three types:

- `:ok`: the operation definitely happened, with this result.
- `:fail`: the operation definitely did **not** happen.
- `:info`: we do not know. It may have happened, may not, or may still happen later.

If `invoke!` throws an exception, Jepsen converts it into an `:info` completion automatically, which is always the safe default.

The running example tests a **register**: a single cell that holds one value and supports read, write and *cas* (compare-and-set: write a new value only if the cell currently holds an expected value, otherwise fail). The register is a key in etcd, a key-value store built on Raft (Kubernetes keeps its cluster state in it).

```
(invoke! [_ test op]
  (try+
    (case (:f op)
      :read  (assoc op :type :ok,
                    :value (parse-long-nil (v/get conn "foo" {:quorum? true})))
      :write (do (v/reset! conn "foo" (:value op))
                 (assoc op :type :ok))
      :cas   (let [[old new] (:value op)]
               (assoc op :type (if (v/cas! conn "foo" old new) :ok :fail))))
    (catch java.net.SocketTimeoutException e
      (assoc op :type (if (= :read (:f op)) :fail :info), :error :timeout))
    (catch [:errorCode 100] e
      (assoc op :type :fail, :error :not-found))))
```
*The etcd register client from the Jepsen tutorial. A timed-out read becomes fail, a timed-out write or cas becomes info, and etcd's key-not-found error on cas is a definite fail.*

**Predict:** A write times out after 5 seconds during a partition. A tidy engineer changes the client so every timeout returns `:fail`, to keep the history clean. What happens when a later read returns the value of that write?

*Answer:* The checker now believes the write never happened, so a read of its value looks like a value appearing from nowhere. It reports a consistency violation that is **not real**: the database applied the write and simply could not acknowledge it in time. Mislabeling an unknown outcome as `:fail` produces false alarms (and wastes days of debugging). Only report `:fail` when you know the operation had no effect.

**Animation: A timed-out write stays concurrent with everything after it**
1. Healthy cluster. Each operation is a bar from its invocation to its completion: write 1 ok, read returns 1, compare-and-set from 1 to 2 ok.
2. At 3 s the nemesis partitions the network. Process 0 invokes write 3 at 3.5 s and waits. The client's request timeout is 5 s (the value used in the Jepsen tutorial).
3. At 8.5 s the timeout fires. Did the write happen? Nobody knows, so the completion is info. The checker must treat it as possibly taking effect at any time from now to the end of the test.
4. Process 0 counts as crashed: it may still have a request in flight, so it never runs again. Jepsen gives the worker thread a fresh process id, and the new process reads 3. The info write really did happen.

Why can a timed-out operation stay "open" forever? The request may sit in a queue, in a replica's log, or in a retry loop, and be applied seconds later. So the checker treats every `:info` operation as **concurrent with everything that happens after its invocation**. And because the original request may still be in flight, the process that issued it is considered crashed and never performs another operation; its thread continues under a new process id.

Reads are the exception the tutorial points out: a read does not change state, so whether a timed-out read happened or not makes no difference to anyone else. Turning crashed reads into `:fail` is safe, and it matters for speed, as the next lesson shows.

> **warn:** Misconception: "a timeout means the request failed." A timeout means *you stopped waiting*. Writes, compare-and-sets and transaction commits that time out must be recorded as `:info` unless the error proves nothing was applied (for example, the request was rejected before it was sent).

**Quiz:** Which completion in a client is a bug?
A. A read that timed out is recorded as fail
B. A write whose commit request was sent but whose socket then closed is recorded as fail
C. A cas that got etcd's key-not-found error is recorded as fail
D. A write that threw an unexpected exception is recorded as info

*Answer:* B. A write whose commit request was sent but whose socket then closed is recorded as fail. Once the request has been sent, the database may have applied it, so the outcome is unknown and must be info. The read case is safe because reads have no effect, the key-not-found error proves the cas did not apply, and exceptions becoming info is Jepsen's default.

**Quiz:** A test with 5 client processes runs for 10 minutes and 40 writes end as info. Roughly how many operations can be concurrent near the end of the history?
A. At most 5, because there are only 5 processes
B. Exactly 40, the info writes alone
C. Zero, because the test is over
D. Up to about 45: the 5 live processes plus 40 writes that might still take effect

*Answer:* D. Up to about 45: the 5 live processes plus 40 writes that might still take effect. Each info write stays open until the end of the history, and the crashed processes were replaced by fresh ones that keep issuing operations. So concurrency near the end is the live processes plus every unresolved info op, which is what makes checking expensive.

## Lesson 3: Checking linearizability: searching for a legal order

For a single key, the strongest common promise is **linearizability** (Herlihy and Wing, 1990): every operation appears to take effect atomically at some instant between its invocation and its completion, and the results match a sequential execution in that order. That instant is the operation's *linearization point*. Because the point must lie inside the operation's window, real time constrains the order: if A completes before B is invoked, A must come first.

To check a history, you also need the sequential behavior of the object, called the **model**. Jepsen's Knossos library defines models as pure step functions: given a state and an operation, return the next state, or an *inconsistent* marker if the operation is impossible from that state.

```
(defrecord CASRegister [value]
  Model
  (step [r op]
    (condp = (:f op)
      :write (CASRegister. (:value op))
      :cas   (let [[cur new] (:value op)]
               (if (= cur value)
                 (CASRegister. new)
                 (inconsistent (str "can't CAS " value " from " cur " to " new))))
      :read  (if (or (nil? (:value op)) (= value (:value op)))
               r
               (inconsistent (str "can't read " (:value op) " from register " value))))))
```
*The compare-and-set register model from Knossos, as shown in the Jepsen tutorial. A read of nil always passes, which covers reads that never returned a value.*

The checker's job is a search: is there **some** order of operations that respects every real-time constraint and that the model accepts step by step? Let us run it by hand on a tiny history. Every count below comes from a brute-force script that tries all 24 orders. (The definition and brute-force checking belong to the consistency-models course; here the point is how real checkers avoid trying every order.)

**Predict:** Process 2's read (rA) returns 2 and the later read rB returns 1. Both writes acknowledged ok. Before playing scene 4, decide: is there any legal order?

*Answer:* No. After rA reads 2, the register must hold 1 again before rB, so write 1 must take effect after rA. But write 1 completed at 2 ms and rA was invoked at 3 ms, so write 1's point must be before rA's. The brute-force search confirms 0 legal orders out of the 3 that respect real time. Knossos would report something like *can't read 1 from register 2*: a **stale read**.

**Animation: Finding linearization points in a four-operation history**
1. A register starting empty. write 1 and write 2 overlap, so either may take effect first. rA overlaps write 2. rB starts after everything else has finished.
2. Real time forces three orderings: write 1 before rA, rA before rB, write 2 before rB. Of the 4! = 24 orders of these operations, only 3 respect them.
3. One of the 3 is legal for a register: write 1, rA reads 1, write 2, rB reads 2. Each point sits inside its own bar, so the history is linearizable.
4. Swap the read results. Now none of the 3 real-time orders works: once rA has seen 2, write 1 would have to land after rA, but write 1 finished before rA began. Not linearizable.
5. Same reads, but write 1 timed out as info, so its bar runs to the end and process 0 is crashed (rB now runs on process 1). 8 of 24 orders respect real time and write 2, rA, write 1, rB is legal. Uncertainty lets the history pass.

Scene 5 is the price of uncertainty. An info operation's window never closes, so it can be placed almost anywhere, and histories that would fail with a definite `:ok` now pass. The checker stays *sound* (it never reports a fake violation) but becomes less sensitive. That is another reason to return `:fail` whenever you truly know an operation did not happen.

**Animation: Orders to consider for c concurrent operations (c!)**
1. With c operations all overlapping, any of the c! orders could be the real one. Up to 5 it is tiny: 6, 24, 120.
2. Each extra concurrent operation multiplies the count: 720, 5040, 40320 at c = 8. Every info op adds one to c for the rest of the history.

Checking linearizability is NP-complete in general: no known algorithm avoids trying exponentially many candidate orders in the worst case, and Knossos's cost grows explosively with concurrency. Knossos ships a graph search (`knossos.linear`, from Lowe's paper) and a tree search (`knossos.wgl`, named for Wing, Gong and Lowe), plus a `competition` mode that runs both in parallel. The core idea, from Wing and Gong's algorithm as Lowe describes it: an operation is *minimal* if no other operation returned before it was called, so it could be linearized first. Pick a minimal operation, apply it to the model, and recurse on the rest. If the model rejects it, try the next minimal operation instead; once the search reaches the return of an operation that is still unplaced, nothing is left to try, so undo the last placed operation and try the one after it (*backtracking*).

**Animation: WGL search on the non-linearizable history (rA reads 2, rB reads 1)**
1. Events sorted by time: w1 call, w2 call, w1 return, rA call, w2 return, rA return, rB call, rB return. rA is not minimal yet (w1 returned before rA was called). The search places w1: state 1.
2. Next alive call is w2. The model accepts it: state 2. Now rA's call is the first alive event and it is minimal.
3. rA reads 2 on state 2: accepted. Then rB, which reads 1, is tried on state 2 and rejected, so the search moves on to the next event, rB's own return.
4. Reaching a return of an unplaced operation means this prefix cannot be extended. Pop rA (state back to 2). The next event after rA's call is rA's return, so pop again: undo w2, state 1.
5. With only w1 placed, try rA directly: reading 2 on state 1 is rejected. The next event is w2's return, so w1 must be undone too.
6. Second branch: w2 first (state 2), then w1 (state 1). rA reads 2 on state 1: rejected. rA's return then forces undoing w1, and w1's return forces undoing w2.
7. A return event with an empty stack: no order works. The search tried the model 8 times instead of listing all 24 orders. The cache matters on bigger histories, where commuting operations reach the same configuration.

Lowe's paper explains why the cache matters: two operations that commute (two reads, or operations on different keys) reach the same *configuration*, the same model state with the same operations placed, in either order, and a tree search without memory explores both copies of what follows. Lowe's fix, the `cache` in the trace above, keeps a hash set of configurations already explored; Lowe calls this the Wing and Gong graph search, and it needs an immutable model state. [Porcupine](https://github.com/anishathalye/porcupine), a Go checker, implements an optimization of Lowe's algorithm based on *P-compositionality* (splitting a history into independent parts, such as one per key, and checking each alone). Its README reports it 1,000x to 10,000x faster than Knossos on the Jepsen test histories it ships with, and names the MIT 6.5840 Raft key-value lab as its original motivation.

The practical fix is to keep each checked history small. Operations on different keys linearize independently, so Jepsen's `independent` namespace lifts a single-key test to many keys: values become `[key value]` pairs, each key gets a bounded run (the tutorial uses 10 processes per key and 100 operations per key), and the checker analyzes every key's sub-history separately.

> **key:** Linearizability checking is a search for one legal order inside the real-time constraints. Its cost is driven by how many operations overlap, so you control it by limiting operations per key and by turning known non-effects (like timed-out reads) into `:fail`.

**Quiz:** Your Knossos check runs out of memory on a 20-minute register test. Which change helps most without weakening what the test can detect?
A. Split the workload across many independent keys with a bounded number of operations per key
B. Lower the number of nemesis faults to zero
C. Record every timeout, including writes, as fail
D. Remove all reads so only writes are checked

*Answer:* A. Split the workload across many independent keys with a bounded number of operations per key. Independent keys bound concurrency and length per checked history, which is what drives the search cost. Removing faults removes the bugs you were looking for, recording write timeouts as fail creates false alarms, and without reads there is nothing to contradict.

**Quiz:** A history contains write 5 (ok, 0 to 1 ms), then read (ok, 2 to 3 ms) returning 5, then write 6 (info, from 4 ms), then read (ok, 9 to 10 ms) returning 5. Is it linearizable?
A. No: write 6 was invoked, so the later read must see 6
B. Yes: the info write 6 may never have taken effect, or may take effect after 10 ms
C. No: two reads can never return the same value
D. It cannot be decided without the server logs

*Answer:* B. Yes: the info write 6 may never have taken effect, or may take effect after 10 ms. An info operation may or may not take effect, and if it does, its point can lie anywhere after its invocation, including after the final read. So write 5, read 5, read 5 (with write 6 omitted or last) is a legal order.

## Lesson 4: Build it: break a toy replicated store and catch the bug

Time to assemble the parts. Jepsen's own on-ramp is **Maelstrom**, a workbench that runs your node program as local processes, routes their messages over a simulated network, drives them with Jepsen's clients and nemesis, and checks the history with Jepsen's checkers, so no cluster is needed. Maelstrom itself is a Clojure program on the Java virtual machine, and it was not run for this course. So this lesson shows Maelstrom code and commands labelled *not run here*, then runs the same experiment in a small Python harness whose output is real.

Maelstrom's protocol is plain JSON lines. A node reads messages on standard input, writes messages to standard output and logs to standard error. Each message has `src`, `dest` and a `body`; a body has a `type`, an optional `msg_id`, and `in_reply_to` on replies. At start every node gets an `init` message with its `node_id` and the list `node_ids`, and must answer `init_ok`. The `lin-kv` workload then sends `read`, `write` and `cas` (with `from` and `to`) and expects `read_ok`, `write_ok` and `cas_ok`; cas returns error 20 if the key does not exist and 22 if `from` does not match.

```
#!/usr/bin/env python3
import json, sys
node_id, kv, next_id = None, {}, 0

def send(dest, body):
    global next_id
    next_id += 1
    body["msg_id"] = next_id
    print(json.dumps({"src": node_id, "dest": dest, "body": body}), flush=True)

for line in sys.stdin:
    msg = json.loads(line)
    body = msg["body"]
    reply = {"in_reply_to": body.get("msg_id")}
    t = body["type"]
    if t == "init":
        node_id = body["node_id"]
        reply["type"] = "init_ok"
    elif t == "read":
        if body["key"] in kv:
            reply.update(type="read_ok", value=kv[body["key"]])
        else:
            reply.update(type="error", code=20, text="key does not exist")
    elif t == "write":
        kv[body["key"]] = body["value"]
        reply["type"] = "write_ok"
    elif t == "cas":
        k = body["key"]
        if k not in kv:
            reply.update(type="error", code=20, text="key does not exist")
        elif kv[k] != body["from"]:
            reply.update(type="error", code=22, text="precondition failed")
        else:
            kv[k] = body["to"]
            reply["type"] = "cas_ok"
    send(msg["src"], reply)
```
*A complete lin-kv node that answers every request from its own dictionary. Not run under Maelstrom here; fed four hand-written messages (init, write 3, cas from 2 to 4, read) it printed init_ok, write_ok, error 22, and read_ok with value 3.*

The Maelstrom commands, not run here: `./maelstrom test -w lin-kv --bin node.py --node-count 1 --time-limit 10 --rate 10 --concurrency 2n` passes, because one node is one copy. Maelstrom's Raft chapter shows that the same single-node store fails with `--node-count 2`: the history contained a write of 2 followed by a read of 4, and each key's sub-history gets its own folder with a `linear.svg` plot of the impossible step. Adding `--nemesis partition` (or `kill`, `pause`) injects faults.

**Predict:** You run that node with `--node-count 3` and no nemesis at all. Will the lin-kv check pass?

*Answer:* No. Each node keeps an independent dictionary, so a write through n1 is invisible to a read through n2, and Maelstrom checks all operations on a key as if they hit one copy. No fault is needed: there is simply no replication. The Raft chapter makes this failure the starting point for building leader election and log replication.

Maelstrom also makes lesson 2's labels part of the protocol. Its errors are *definite* (the operation certainly did not happen: 11 temporarily-unavailable, 14 abort, 20, 22) or *indefinite* (it may have happened: 0 timeout, 13 crash, and every custom code). The docs say never to return a definite error under indefinite conditions, and that when in doubt, indefinite is always safe. Maelstrom turns these into `:fail` and `:info` in the history.

Now the version that runs here: a harness of about 460 lines of Python (sim.py, wgl.py, run.py, matrix.py), simplified from Raft. Three nodes elect one leader per term after 150 to 250 ms without hearing from one; the leader ships its whole map to followers and a write commits when 2 of 3 hold it. Links are first-in-first-out with 1 to 5 ms latency. Five client processes issue random reads, writes and cas over 8 keys and give up after 300 ms. Every other second (at 1 s, 3 s, 5 s and so on) the nemesis isolates the current leader for one second, or *pauses* it for 600 ms: the process freezes, alive but silent, as with `SIGSTOP` (lesson 5). Each run lasts 10 simulated seconds.

The next four blocks are the harness's own code (comments edited, the driver's print cut to the columns shown): the clients, the network and nemesis, the store's request path, and the driver that calls the checker. Abridged: elections, heartbeats and replication rounds (one round is shown in lesson 6), and the checker itself, which is lesson 3's search run once per key.

```
# class Sim, part 1: clients, one operation at a time per process
def client_next(self, c, process=None):
    if self.now > self.duration:
        return
    if process is None:
        process = c
    k = self.rng.randrange(self.keys)
    f = self.rng.choice(["read", "read", "write", "cas"])
    v = None if f == "read" else self.rng.randrange(5)
    if f == "cas":
        v = (self.rng.randrange(5), self.rng.randrange(5))
    op = {"process": process, "f": f, "key": k, "value": v, "type": None,
          "invoke": self.now, "complete": None, "client": c}
    self.history.append(op)  # the invocation
    node = self.rng.choice(NODES)
    op["node"] = node
    self.send("c%d" % c, node, {"t": "req", "op": op, "reply_to": "c%d" % c})
    self.at(self.now + CLIENT_TIMEOUT, self.client_timeout, op)

def client_reply(self, msg):  # completion: ok or fail
    op = msg["op"]
    if op["type"] is not None:
        return
    op["type"] = msg["type"]
    op["complete"] = self.now
    if op["f"] == "read" and msg["type"] == "ok":
        op["value"] = msg["value"]
    self.at(self.now + self.rng.uniform(5, 20), self.client_next,
            op["client"], op["process"])

def client_timeout(self, op):  # 300 ms with no reply
    if op["type"] is not None:
        return
    op["complete"] = self.now
    if op["f"] == "read" or self.timeout_as == "fail":
        op["type"] = "fail"
        nxt = op["process"]
    else:
        op["type"] = "info"
        nxt = op["process"] + 100  # crashed: new process id
    self.at(self.now + 5, self.client_next, op["client"], nxt)
```
*The clients (methods of class Sim). Each operation enters the history at invocation and is completed once: by the store's reply (ok or fail) or by the timeout, which records a read as fail and a write or cas as info, and gives the thread a new process id.*

```
# class Sim, part 2: the network and the nemesis
def send(self, src, dst, msg):
    if (src, dst) in self.blocked:
        return  # partitioned: dropped
    lat = self.rng.uniform(1, 5)
    t = max(self.now + lat, self.link_free.get((src, dst), 0))  # FIFO
    self.link_free[(src, dst)] = t
    if dst in self.nodes:
        self.at(t, self.nodes[dst].deliver, src, msg)
    else:
        self.at(t, self.client_reply, msg)

def nemesis_tick(self, i):  # first call at 1000 ms
    if self.now > self.duration:  # final generator: heal all
        self.blocked.clear()
        for n in self.nodes.values():
            n.clock_offset = 0
        return
    if i % 2 == 0:  # start faults on the leader
        victim = self.leader()
        self.victim = victim
        if "partition" in self.nemesis:
            for o in NODES:
                if o != victim:
                    self.blocked |= {(victim, o), (o, victim)}
        if "clock" in self.nemesis:
            self.nodes[victim].clock_offset -= 400  # bump the clock back
        if "pause" in self.nemesis:
            self.nodes[victim].pause_until = self.now + 600
    else:  # heal partitions
        self.blocked.clear()
    self.at(self.now + 1000, self.nemesis_tick, i + 1)

# class Node: a paused node handles messages only after it resumes
def deliver(self, src, msg):
    if self.sim.now < self.pause_until:
        self.sim.at(self.pause_until, self.deliver, src, msg)
        return
    getattr(self, "on_" + msg["t"])(src, msg)
```
*The network and the nemesis (class Sim; deliver is on Node). A partition is a set of blocked links whose packets vanish, a pause defers every message until the node resumes, and the clock fault moves the leader's clock back 400 ms. After the run everything is healed.*

```
# class Node: how a request is served (elections and replication not shown)
def on_req(self, src, m):
    op = m["op"]
    if self.sim.read_mode == "local" and op["f"] == "read":
        return self.reply(m, "ok", self.committed.get(op["key"]))
    if self.role != "leader":
        if self.leader and self.leader != self.name:
            return self.sim.send(self.name, self.leader, m)  # forward
        return self.reply(m, "fail")  # definitely not applied
    if op["f"] == "read":
        if not self.ready:
            return self.reply(m, "fail")
        if self.sim.read_mode == "lease":
            if self.clock() < self.lease_until:
                return self.reply(m, "ok", self.committed.get(op["key"]))
            return self.reply(m, "fail")
        return self.start_round({"kind": "read", "req": m})  # quorum read
    self.pending.append(m)  # writes and cas: replicate
    if self.inflight is None:
        self.next_write()

def next_write(self):  # one write in flight at a time
    while self.pending and self.inflight is None:
        m = self.pending.pop(0)
        op = m["op"]
        cur = self.data.get(op["key"])
        if op["f"] == "cas":
            if cur != op["value"][0]:
                self.reply(m, "fail")  # precondition failed
                continue
            newv = op["value"][1]
        else:
            newv = op["value"]
        self.data[op["key"]] = newv
        self.version = (self.term, self.version[1] + 1)
        self.inflight = m
        self.start_round({"kind": "write", "req": m})  # ok once 2 of 3 ack
```
*The store's request path (class Node). Three read modes: local answers from any node's copy, quorum confirms leadership with a majority round first, lease answers on the leader while its lease lasts (lesson 6). The store replies fail only when the operation certainly did not apply.*

```
# run.py: one seeded run, then the checker
def run(seed, mode, nem, timeout_as="info", duration=20_000, keys=4):
    h = Sim(seed, mode, nem, timeout_as, duration, keys=keys).run()
    for o in h:
        if o["type"] is None:                  # still pending at the end
            o["type"] = "info"; o["complete"] = float("inf")
    c = collections.Counter(o["type"] for o in h)
    r = check(h)        # wgl.py: lesson 3's search, once per key
    return h, c, r

# matrix.py: 10 seeds x 10 s per configuration
for mode, nem, tas in CONFIGS:      # e.g. ("quorum", ("pause",), "fail")
    bad = badkeys = 0
    for seed in range(10):
        h, c, r = run(seed, mode, nem, tas, 10_000, keys=8)
        bad += (r["valid"] is False)
        badkeys += len(r["bad_keys"])
    print(f"{mode:6} {'+'.join(nem) or 'none':11} timeouts-as={tas}",
          f"invalid runs {f'{bad}/10':5} bad keys {badkeys}/80")
```
*The driver (run.py, and the loop of matrix.py; CONFIGS lists nine configurations). Operations still pending at the end become info with no completion, then check, from wgl.py, splits the history by key and searches each key.*

**Animation: Runs the checker rejects, out of 10 seeds**
1. Local reads without faults: 0 of 10 runs rejected. Replication is fast enough that the bug never shows. With the leader partitioned every other second: 10 of 10 rejected, 56 of 80 keys bad.
2. The fix: reads go to the leader, which answers only after a majority confirms it still leads. Same partitions, 0 of 10 runs rejected; pausing the leader for 600 ms instead also passes.
3. Same correct store, same pauses, but the client now labels timed-out writes as fail: 9 of 10 runs rejected. Every one of those reports is a false alarm caused by the client, not the store.

```
$ python3 matrix.py      # 10 seeds x 10 s simulated, 8 keys
local  none        timeouts-as=info invalid runs 0/10  bad keys 0/80
local  partition   timeouts-as=info invalid runs 10/10 bad keys 56/80
quorum partition   timeouts-as=info invalid runs 0/10  bad keys 0/80
quorum pause       timeouts-as=info invalid runs 0/10  bad keys 0/80
quorum pause       timeouts-as=fail invalid runs 9/10  bad keys 17/80
```
*Real output of the driver above: the first five of nine configurations (the other four are in lesson 6). The counts depend on every random draw, including those in the abridged code, so a rebuild reproduces the pattern, not these exact numbers.*

To read a failure, shrink it. A helper (not shown) binary-searches for the shortest prefix of a bad key's history that the same checker already rejects, then prints the operations around its end. Here, n2 had been leader in term 3 when the nemesis isolated it at 5000 ms; n1 and n3 elected a new leader and kept committing. One client process wrote 4 through n1, then read through n2 and got 0.

```
$ python3 example.py local partition info 300
False bad keys [0, 1, 2, 3, 5, 6]
key 0 first failing prefix ends at 5558.0
  p500  read  0       ok     5467.8   5474.8 via n2
  p500  write 4       ok     5484.3   5503.9 via n1
  p500  cas   (1, 3)  fail   5531.6   5538.0 via n3
  p500  read  0       ok     5552.3   5558.0 via n2
```
*Real output for seed 0. Columns: process, function, value, type, invoke ms, complete ms, node contacted. The failed cas did not happen and is ignored.*

**Animation: The minimal stale read, from the harness's history**
1. Time 0 here is 5460 ms into the run. n2, the term 3 leader, has been cut off since 5000 ms but still answers local reads. The client reads key 0 through n2 and gets 0.
2. The same process writes 4 through n1. The new leader on the majority side commits it and acknowledges at 43.9 ms.
3. Its next read goes to n2 again and returns 0. The write's point must lie before 43.9 ms and the read's after 92.3 ms, so the read must see 4. No legal order exists: a stale read.

The false alarm has a cause you can name. With pauses and `timeout=fail`, one run's minimal failure was a write of 2 sent through n1 at 994.5 ms. The nemesis paused n1, the leader, at 1000 ms for 600 ms; the client gave up at 1294.5 ms and recorded `fail`. The replication message had already reached the followers, so the new leader's copy held 2, and a read at 1622.1 ms returned 2. The checker was told the write never happened, so it concludes that 2 came from nowhere.

> **key:** A test is only as trustworthy as its client. The same store passed 0 of 10 or failed 9 of 10 depending on one line in the timeout handler. Return fail only when you know nothing was applied; otherwise return info and let the checker consider both outcomes.

> **tip:** Next steps outside this course: Maelstrom's chapter 6 builds a Raft-replicated lin-kv store step by step, and raft-paxos-consensus has its own build-it Raft lab. Seeded simulation of whole programs (one thread, one seed, replayable) is a separate technique covered in deterministic-simulation-testing; this harness only borrows the idea to make runs repeatable.

**Quiz:** A Maelstrom node forwards a client's write to the leader, and the leader's reply never arrives before the node gives up. Which error should the node return to the client?
A. 11 temporarily-unavailable, because the leader could not be reached
B. 0 timeout or 13 crash, because the leader may have applied the write
C. 22 precondition-failed, because the write could not be confirmed
D. 14 abort, because the operation did not finish

*Answer:* B. 0 timeout or 13 crash, because the leader may have applied the write. The write was sent to the leader, so it may have been applied, and only an indefinite error is honest. 11, 14 and 22 are definite: they tell the checker the write certainly did not happen, which produces exactly the false alarms seen with timeout=fail.

**Quiz:** The toy store with local reads passed 10 of 10 runs without faults. What does that justify?
A. Local reads are linearizable when the network is healthy
B. Nothing general: the bug needs a node to fall behind, and this schedule never made one fall behind long enough
C. The checker cannot detect stale reads
D. Partitions create the bug, so it is the nemesis that is wrong

*Answer:* B. Nothing general: the bug needs a node to fall behind, and this schedule never made one fall behind long enough. Local reads are unsafe by design; healthy runs just rarely expose it because replication finishes within a few milliseconds. The same code failed every run once the nemesis isolated a leader. A passing run only says this workload with these faults found nothing.

## Lesson 5: The nemesis: partitions, crashes and pauses

The **nemesis** is a special client, not bound to any node, that injects faults. Like other processes it takes operations from the generator, typically pairs like `{:type :info, :f :start}` and `{:f :stop}`, so faults are scheduled in the same timeline as client operations and are recorded in the same history.

```
(->> (gen/mix [r w cas])
     (gen/stagger 1/50)
     (gen/nemesis
       (cycle [(gen/sleep 5)
               {:type :info, :f :start}
               (gen/sleep 5)
               {:type :info, :f :stop}]))
     (gen/time-limit 30))
```
*Adapted from the tutorial (which takes the time limit from the command line): clients issue a random mix of reads, writes and cas about every 1/50 s, while the nemesis waits 5 s, starts a partition, waits 5 s, heals. With a 30 s limit that gives partitions over 5 to 10, 15 to 20 and 25 to 30 s.*

Jepsen's basic faults, all applied to the real nodes over SSH:

- **Partitions**: a *grudge* maps each node to the nodes it must ignore, and each node gets `iptables` (the Linux firewall) `-A INPUT -s <peer> -j DROP` rules. Healing flushes the rules.
- **Kill**: kill the database process and restart it later.
- **Pause**: `SIGSTOP` the process, later `SIGCONT`. A paused node is alive but silent, like a long garbage collection pause.

Clock changes, packet faults, file corruption and lost un-fsynced writes each target a different mechanism; lesson 6 takes them one at a time.

**Animation: Who can talk to whom under each partition spec**
1. Healthy five-node cluster: 1 means the two nodes can exchange packets, 0 means the nemesis drops them.
2. :one isolates a single random node (here n1). The other four still form a majority of 3 or more and can elect a leader.
3. :majority shuffles the nodes and bisects them, smaller half first: here n1 and n2 against n3, n4 and n5. Only the side with 3 nodes has a majority.
4. :majorities-ring (ring order n1 to n5 here; Jepsen shuffles it). Every node sees exactly 3 nodes, a majority, but no two nodes see the same majority. Connectivity is not transitive.

The partition *specs* in Jepsen's combined nemesis choose shapes that stress quorum logic differently. `:one` and `:majority` are clean splits. `:minority-third` cuts off fewer than a third of nodes (1 of 5), useful for Byzantine-tolerant systems. A Byzantine fault is a node that lies or acts arbitrarily; such protocols need at least 3f + 1 nodes to survive f faulty ones, so with 5 nodes they promise to survive 1 bad node, and cutting off fewer than a third stays inside that promise. `:majorities-ring` is the nasty one: every node can see a majority, so every node may think it can make progress. `:primaries` isolates nodes that the test believes are leaders.

**Predict:** Lesson 4's toy store served stale reads from an isolated leader. A real Raft store never commits two different entries at the same log index, so how can it return a stale value during the `:majority` partition above?

*Answer:* By answering reads **outside** the log. A deposed leader in the minority does not know it lost leadership until it hears a higher term. If it serves reads from local state, it returns values that a newer leader has already overwritten. Raft's log safety is intact; the read path skipped it. This is exactly what Jepsen found in etcd in 2014, and why etcd added quorum reads (etcd v3 makes linearizable reads the default, with serializable local reads as an opt-in).

**Animation: A stale read from a deposed leader**
1. n1 leads and the register holds 3. The nemesis splits n1 and n2 from n3, n4 and n5. n1 has not heard anything yet, so it still believes it is leader. (Simplified to four actors.)
2. The majority side times out and elects n3 in term 2, exactly as Raft prescribes. Two nodes now believe they lead, in different terms.
3. Client A writes 4 through n3. n3 replicates it to n4 and n5, a majority, and acknowledges. The write is committed.
4. Client B reads from n1, which answers from its local state without consulting a majority. B gets 3 after the write of 4 completed: not linearizable.
5. With a quorum read the request must go through consensus. n1 cannot reach a majority, so the read times out instead of lying. Unavailable, but correct.

Pauses expose a different class of bug: anything that relies on time-based leases. A *lease* is a grant, of a lock or of leadership, that expires after a fixed time unless its holder renews it, so a crashed holder cannot block everyone forever. In the etcd 3.4.3 analysis, Jepsen protected updates to a shared set with etcd locks, as the etcd docs suggested. With two-second lease TTLs (time to live: how long a lease lasts without renewal), five concurrent processes and process pauses every five seconds, it could reliably induce the loss of about 18% of acknowledged updates. A paused lock holder resumes after its lease expired and someone else took the lock, then writes as if it still held it.

> **warn:** A distributed lock alone cannot guarantee mutual exclusion: a holder can be paused or delayed past its lease. The etcd report recommends fencing: pass a monotonically increasing token (such as the lock key's revision, a counter etcd increases on every change to its data, so a later lock holder always gets a larger one) with every protected operation, and have the protected resource reject tokens older than the newest it has seen (replication-quorums covers fencing in depth).

> **tip:** Start broad, then narrow. Jepsen's combined nemesis package is meant for throwing many simple faults (partition, packet, kill, pause, clock, file corruption) at the system to see what sticks. Once something fails, restrict the faults and targets to reproduce it faster.

**Quiz:** A coordination service hands out locks that expire if the holder misses heartbeats for 2 s. Which nemesis is most likely to show two clients holding the same lock?
A. Process pauses with SIGSTOP and SIGCONT lasting longer than the lease
B. A partition that isolates one follower that holds no locks
C. Bit flips in a log file on a single node
D. Packet duplication on a client link

*Answer:* A. Process pauses with SIGSTOP and SIGCONT lasting longer than the lease. A paused holder cannot notice its lease expiring, so another client acquires the lock, and the first resumes believing it still holds it. Isolating an uninvolved follower or flipping bits does not target the lease mechanism.

**Quiz:** In the `:majorities-ring` partition on five nodes, what does each node see?
A. Only itself
B. Exactly two neighbors plus itself, a majority, and a different majority from every other node
C. All four other nodes, but with delay
D. Two nodes in the minority and three in the majority, cleanly split

*Answer:* B. Exactly two neighbors plus itself, a majority, and a different majority from every other node. Each node keeps links to its two ring neighbors, so it sees 3 of 5 nodes. That is a majority, but the majorities overlap rather than coincide, so connectivity is not transitive, a case that clean splits never exercise.

## Lesson 6: Beyond clean partitions: lost fsyncs, clocks and partial networks

A tiny experiment first. A store appends each insert to its log with `write()`, acknowledges it, and calls `fsync()` in the background every 300 ms. The nemesis runs `kill -9` on it and restarts it. Are acknowledged inserts lost? No: `write()` put the bytes in the operating system's page cache, which belongs to the kernel, not to the killed process, so the restarted store replays them. A power cut would have dropped them. Recall from fsync-wal-group-commit that only `fsync` makes data durable: **kill tests restart logic, not durability.**

**LazyFS** closes that gap. It is a FUSE file system (a file system implemented by an ordinary user process) with its own page cache that only flushes data when the application explicitly asks, which its README describes as useful for simulating power failures and losing unsynced data. Jepsen's `jepsen.lazyfs` namespace mounts a database's data directory on LazyFS; its docstring suggests calling `lose-unfsynced-writes!` as part of the database's kill, after killing the process. It also offers `checkpoint!` (write all unsynced data through to the underlying file system, without an fsync) and a small nemesis whose `:f` is `:lose-unfsynced-writes`. LazyFS itself can also tear writes: persist only some parts of one `write`, or some writes of a sequence, then crash.

```
(defn lose-unfsynced-writes!
  "Takes a lazyfs map or a lazyfs DB. Asks the local node to lose any writes to
  the given lazyfs map which have not been fsynced yet."
  [db-or-lazyfs-map]
  (if (instance? DB db-or-lazyfs-map)
    (recur (:lazyfs db-or-lazyfs-map))
    (do (info "Losing un-fsynced writes to" (:dir db-or-lazyfs-map))
        (fifo! db-or-lazyfs-map "lazyfs::clear-cache")
        :done)))
```
*From jepsen/src/jepsen/lazyfs.clj (not run here): the fault is one command, written to LazyFS's control FIFO (a named pipe).*

```
def run(seed, fsync_before_ack, fault, duration=10_000):
    rng = random.Random(seed)
    disk, cache, mem = [], [], set()  # disk, page cache, RAM
    up, restart_at, hist, inflight = True, None, [], []
    t, next_flush, next_fault, elem = 0.0, 300, 1000, 0
    while t < duration:
        t += rng.uniform(0.5, 4)
        if restart_at and t >= restart_at:
            mem = set(disk) | set(cache)  # restart: replay
            up, restart_at = True, None
        if t >= next_flush and up:
            disk += cache; cache = []  # background fsync
            next_flush += 300
        if t >= next_fault:  # nemesis, every second
            next_fault += 1000
            if up:
                for op in inflight:
                    op["type"] = "info"  # unknown
                inflight = []
                if fault == "lose-unfsynced":
                    cache = []  # LazyFS clear-cache
                mem, up = set(), False  # kill -9
                restart_at = t + 300
        for op in [o for o in inflight if t - o["t"] >= 2]:
            op["type"] = "ok"; inflight.remove(op)  # acked
        if not up:
            hist.append({"f": "add", "value": elem, "type": "fail"})
            elem += 1; continue
        op = {"f": "add", "value": elem, "type": None, "t": t}; elem += 1
        cache.append(op["value"]); mem.add(op["value"])  # write()
        if fsync_before_ack:
            disk += cache; cache = []
        hist.append(op); inflight.append(op)
    for op in inflight:
        op["type"] = "ok"
    return hist, sorted(mem if up else set(disk) | set(cache))
```
*The toy store and its nemesis (lazy.py). write() lands in a page cache, a background fsync every 300 ms moves it to disk, and once a second the nemesis kills the process (and, under lose-unfsynced, drops the page cache too, like LazyFS's clear-cache); it restarts 300 ms later.*

**Predict:** Run the toy store above under two nemeses: `kill` alone, and `lose-unfsynced` (kill, then drop the un-fsynced data). A fault fires every second of a 10 second run. Roughly how many acknowledged inserts does each lose, out of about 3,200?

*Answer:* Kill loses none. Losing un-fsynced writes loses, at every fault, everything acknowledged since the last background fsync: 435, 432 and 421 in three seeds. Acknowledging only after fsync makes both nemeses lose nothing.

**Animation: Acknowledged inserts lost in one 10 s run (seed 0)**
1. kill -9 only: nothing lost even though the store acknowledges before fsync, because the kernel still holds the written pages. This test would pass a store that is not durable.
2. LazyFS-style fault: kill, then drop every un-fsynced page. 435 of 3,218 acknowledged inserts vanish. Same store, same workload, different fault.
3. Acknowledging only after fsync: 0 lost under both faults. The set checker counts the unacknowledged inserts that survived as recovered (16 in this seed), which is allowed.

```
def check_set(hist, final):        # the classification of jepsen.checker/set
    final = set(final)
    attempts = {o["value"] for o in hist}
    adds = {o["value"] for o in hist if o["type"] == "ok"}
    return {"valid": not (adds - final) and not (final - attempts),
            "acknowledged": len(adds), "lost": len(adds - final),
            "unexpected": len(final - attempts),
            "recovered": len(final & attempts - adds)}

for fsync in (False, True):
    for fault in ("kill", "lose-unfsynced"):
        r = [check_set(*run(s, fsync, fault)) for s in range(3)]
        print(f"fsync_before_ack={fsync!s:5} fault={fault:15}",
              "acked", [x["acknowledged"] for x in r],
              "lost", [x["lost"] for x in r],
              "recovered", [x["recovered"] for x in r],
              "valid", [x["valid"] for x in r])
```
*The checker, the same classification as jepsen.checker/set (lesson 8), and the loop over three seeds. Adds attempted while the store is down are recorded as fail.*

```
$ python3 lazy.py     # 3 seeds x 10 s, a fault every second
fsync_before_ack=False fault=kill            acked [3218, 3239, 3219] lost [0, 0, 0] recovered [16, 15, 14] valid [True, True, True]
fsync_before_ack=False fault=lose-unfsynced  acked [3218, 3239, 3219] lost [435, 432, 421] recovered [4, 4, 3] valid [False, False, False]
fsync_before_ack=True  fault=kill            acked [3218, 3239, 3219] lost [0, 0, 0] recovered [16, 15, 14] valid [True, True, True]
fsync_before_ack=True  fault=lose-unfsynced  acked [3218, 3239, 3219] lost [0, 0, 0] recovered [16, 15, 14] valid [True, True, True]
```
*Real output of the two blocks above, which are lazy.py with its defaults inlined and comments trimmed (prepend import random). acked: acknowledged adds; lost: acknowledged but missing from the final read; recovered: info adds that survived. Simplified: one node, a modeled page cache.*

**Clock faults** matter wherever code trusts local time: leases and lock TTLs, timeouts, timestamp ordering, and the maximum clock offset that hybrid logical clock databases assume (lamport-hybrid-logical-clocks covers HLCs and uncertainty). Jepsen's clock nemesis disables NTP (the Network Time Protocol service that keeps clocks in sync) and then *bumps* a clock (a one-time jump; its generator picks offsets from about -288 to +288 seconds, exponentially distributed), *strobes* it (flipping back and forth by 4 ms to 262 s, every 1 ms to 1 s, for up to 32 s), or *resets* it. Jepsen's analysis of CockroachDB, a distributed SQL database, kept offsets below CockroachDB's default threshold at the time, 250 ms, and saw linearizable keys; it notes that stale reads can occur when the offset exceeds that threshold.

The lesson 4 harness has a third read mode that shows this. In *lease* mode the leader answers reads locally while its own clock says its lease is valid: 100 ms from the start of the last heartbeat round a majority acknowledged. Followers wait at least 150 ms without hearing from a leader before electing a new one, so with honest clocks the old lease always expires first. Now add a clock fault: at the moment the nemesis isolates the leader, it also bumps that leader's clock back by 400 ms.

```
# class Node: a replication round (heartbeats, writes and quorum reads)
def start_round(self, purpose):
    self.round_id += 1
    r = {"acks": {self.name}, "purpose": purpose, "start_clock": self.clock(),
         "data": dict(self.data), "version": self.version}
    self.rounds[self.round_id] = r
    for o in NODES:
        if o != self.name:
            self.sim.send(self.name, o, {"t": "append", "term": self.term,
                                         "round": self.round_id, "data": r["data"],
                                         "version": r["version"]})

def on_ack(self, src, m):
    if self.role != "leader" or m["term"] != self.term:
        return
    r = self.rounds.get(m["round"])
    if r is None or len(r["acks"]) >= MAJ:
        return
    r["acks"].add(src)
    if len(r["acks"]) >= MAJ:  # 2 of 3 hold this state
        self.ready = True
        self.committed = dict(r["data"])
        self.lease_until = max(self.lease_until, r["start_clock"] + LEASE)
        p = r["purpose"]
        if p and p["kind"] == "write":
            self.inflight = None
            self.reply(p["req"], "ok")
            self.next_write()
        elif p and p["kind"] == "read":
            self.reply(p["req"], "ok", self.data.get(p["req"]["op"]["key"]))
```
*One replication round in the lesson 4 harness (class Node), used for heartbeats every 10 ms, writes and quorum reads. When 2 of 3 nodes hold the round's state, the leader extends its lease to the round's start on its own clock plus 100 ms: the line a clock bump breaks.*

**Animation: A lease outlives its leader after a clock bump (seed 0)**
1. Time 0 is 3000 ms into the run. The nemesis isolates n2, the leader, and moves its clock back 400 ms. n2's lease really ended at 84.3 ms, but on its clock, now 400 ms behind, the lease looks valid until 484.3 ms.
2. n2 believes its lease runs to 484.3 ms. Meanwhile n1 and n3, hearing nothing, elect n1 at 188.9 ms in term 3. This is legal: the old lease has really expired.
3. A client writes 3 through n3; the new leader commits it by 323.3 ms. At 340.9 ms another client reads the key through n2 and gets 4, the old value. Stale read; it happens again at 444.8 ms.

Across 10 seeds, the lease store passed every run with partitions alone and every run with pauses alone, and failed 9 of 10 with partitions plus clock bumps. Pauses did not break it because the lease check reads the clock when each request is handled: a paused process wakes up with real time, and its clock, already past the lease. A lock lease is different: the holder checks it and acts later, elsewhere, so a pause in between does break it. The clock fault breaks exactly the assumption the lease rests on, bounded clock error. Quorum reads, which use no clock at all, passed even with all three faults.

```
$ python3 matrix.py      # the last four configurations
lease  partition   timeouts-as=info invalid runs 0/10  bad keys 0/80
lease  pause       timeouts-as=info invalid runs 0/10  bad keys 0/80
lease  partition+clock timeouts-as=info invalid runs 9/10  bad keys 22/80
quorum partition+clock+pause timeouts-as=info invalid runs 0/10  bad keys 0/80
```
*Real output of lesson 4's driver, the last four of its nine configurations.*

**Partial partitions.** Alquraan and colleagues (OSDI 2018) studied 136 network-partitioning failures from 25 systems: 80% had catastrophic effects such as data loss or stale reads, and 29% were caused by *partial* partitions, which isolate some nodes from some but not all others, so nodes disagree about who is up. A further 2.2% came from *simplex* partitions, where traffic flows in only one direction. Jepsen's `:majorities-ring` (lesson 5) is a partial partition, and because a grudge lists for each node the peers whose packets it drops on input, it can also express one-way cuts.

**Packets and files.** The packet nemesis uses `tc` (Linux traffic control) and netem, its network emulator, to delay, drop, corrupt, duplicate, reorder or rate-limit packets: it targets retry logic, idempotence and timeouts. File corruption flips bits with a given probability or truncates data files: it targets checksums and the code that decides where a damaged log ends (fsync-wal-group-commit covers record framing and CRCs).

**Scheduling and healing.** The combined nemesis waits about 10 seconds (randomized) between fault operations by default, and every fault package that can be undone carries a *final generator* that undoes it: heal partitions, reset clocks, resume paused and restart killed processes. Tests then wait and read everything once more. Without that healed phase, missing data and unavailability look the same. Jepsen's analysis of Redpanda, a Kafka-compatible streaming log, made the healing phase last up to an hour of repeated polling, and still found a run where 9,988 of 11,225 acknowledged messages never appeared.

> **warn:** Match the fault to the mechanism you distrust: kill for restart and recovery code, LazyFS for durability, pauses and clocks for leases and timeouts, partial partitions for failure detectors and leader election, packet faults for retries. A fault that never touches a mechanism cannot test it.

**Quiz:** A store acknowledges writes after `write()` but before `fsync()`. Which nemesis is designed to expose the lost acknowledged writes?
A. kill -9 and restart the database process
B. Pause the process with SIGSTOP for longer than the election timeout
C. Killing the process, then having LazyFS lose un-fsynced writes
D. A :majority network partition during writes

*Answer:* C. Killing the process, then having LazyFS lose un-fsynced writes. Only dropping the un-fsynced data simulates power loss. A plain kill leaves the page cache intact, so the restarted process finds every acknowledged write; in the toy, kill lost 0 while lose-unfsynced lost 435. Pauses and partitions do not touch the page cache at all.

**Quiz:** In the harness, lease reads survived 600 ms leader pauses but failed with clock bumps. Why the difference?
A. The lease is checked against the leader's clock at each request, and a pause advances that clock along with real time while a bump does not
B. Pauses never isolate a leader, so no new leader is elected
C. Clock bumps also drop packets
D. The checker skips reads that happen during pauses

*Answer:* A. The lease is checked against the leader's clock at each request, and a pause advances that clock along with real time while a bump does not. During a pause followers do elect a new leader, but when the old leader resumes, its clock shows the lease expired and it refuses to answer. A clock moved back 400 ms makes the expired lease look valid, so the old leader serves stale reads, which is what the lease design assumes cannot happen.

## Lesson 7: Elle: catching isolation anomalies in transactions

Registers are fine for single keys, but databases sell multi-key **transactions** with isolation levels like serializable or snapshot isolation. You could treat the whole database as one object and run a linearizability search, but that explodes even faster, and serializability checking is NP-complete in general with no real-time order to prune the search. The Elle paper reports that Knossos often timed out or ran out of memory after a few hundred transactions.

*Serializable* means the outcome matches some one-at-a-time order of the transactions. *Snapshot isolation* (SI) means each transaction reads from a consistent snapshot taken when it starts and commits only if no concurrent transaction wrote the same keys.

Elle (Kingsbury and Alvaro, PVLDB 2021) builds Atul Adya's **direct serialization graph**: one vertex per transaction and an edge from Ti to Tj when Ti must come before Tj, labelled **ww** (Tj overwrote Ti's version), **wr** (Tj read Ti's version) or **rw** (Ti read a version that Tj then overwrote). A cycle means no serial order exists, and its edge types name the anomaly: **G0** has only ww edges, **G1c** only ww and wr, **G-single** exactly one rw, **G2** at least one rw. G1a (aborted read) and G1b (intermediate read) are checked directly. The definitions, with SQL examples, belong to the mvcc-isolation-levels course (not a prerequisite, so this recall is all you need here); this lesson is about how Elle infers those edges from what clients saw.

In Elle's reports, G-single is read skew (seeing some of a transaction's effects but not others), a G2 cycle of two adjacent rw edges is write skew, and **G2-item** means the cycle runs through individual keys rather than through predicate reads such as a WHERE clause.

The catch: clients never see the database's version order. With blind register writes, two transactions that set x to 1 and 2 leave no trace of which came first. Elle's trick is to choose a workload whose reads reveal history. Each object is a list, each write appends a value unique across the test, and each read returns the whole list. That gives **traceability** (a read of [1, 2, 3] implies versions [], [1], [1, 2], [1, 2, 3] in order) and **recoverability** (every value maps to the one transaction that appended it).

```
; one completed transaction in the history: micro-ops over keys
{:type :ok, :f :txn,
 :value [[:r 34 [2 1]] [:append 36 5] [:append 34 4]]}

; check a whole history against a claimed model
(elle.list-append/check {:consistency-models [:serializable]
                         :directory "out"}
                        history)
```
*Elle's list-append shape: reads return the full list, appends add a unique element. In SQL databases the list can be a TEXT column updated with CONCAT.*

Here is a real case from the paper's study of TiDB, an open-source distributed SQL database (TiDB claimed snapshot isolation). Three transactions, observed by clients:

- T1: read key 34 as [2, 1], append 5 to key 36, append 4 to key 34
- T2: append 5 to key 34
- T3: read key 34 as [2, 1, 5, 4]

**Animation: Key 34 as an append-only list reveals its own history**
1. T3 read key 34 as [2, 1, 5, 4]. Because every append adds a unique value at the end, that one read tells us the versions went [], [2], [2, 1], [2, 1, 5], [2, 1, 5, 4] in exactly that order.
2. Recoverability: each value was appended by exactly one transaction, so 5 maps to T2 and 4 maps to T1.
3. T1 read key 34 as [2, 1]. The next version after [2, 1] was installed by T2's append of 5, so T1 did not see T2: T1 rw T2 (anti-dependency).
4. T1 also appended 4, directly after T2's 5. So T2's version came first: T2 ww T1. T1 must be both before and after T2.

**Animation: The inferred dependency graph and its cycle**
1. T1 read [2, 1] and missed T2's append of 5, so T1 must be ordered before T2. That is an rw (anti-dependency) edge from T1 to T2.
2. T3 read the version T1 installed, [2, 1, 5, 4], so T3 comes after T1: a wr edge. Harmless on its own.
3. T1's append of 4 directly follows T2's 5, so T2 is also before T1: a ww edge from T2 to T1. Together with the rw edge that is a cycle.
4. The cycle T1 to T2 to T1 has exactly one rw edge: G-single (read skew). No serial order can explain it, and snapshot isolation forbids it too, so a database claiming SI is caught.

Every step is a fast inference. Index who appended which value. For each key, sort all reads by length and check that each is a **prefix** of the next: reads of [1, 2] and [1, 3, 2] cannot both come from one order of appends, and Elle reports that as an *incompatible-order* anomaly before building any graph. When the reads agree, the longest one is the key's version order (when they disagree, Elle merges them and drops the conflicting elements; appends that no read ever saw stay unordered). Then derive edges and find cycles. A *strongly connected component* is a group of vertices that can all reach each other, and every cycle lies inside one; Tarjan's algorithm finds them all in O(V + E) time, for V transactions and E edges. The paper reports Elle checking histories of hundreds of thousands of transactions in tens of seconds, where Knossos often stalled after a few hundred.

```
def analyze(txns):                     # excerpt of elle_lite.py
    ...
    for k, rs in reads.items():          # 1. reads of a key must nest
        vals = sorted((r for _, r in rs), key=len)
        for a, b in zip(vals, vals[1:]):
            if b[:len(a)] != a:
                anomalies["incompatible-order"].append((k, a, b))
        order[k] = vals[-1]              # 2. longest read = version order
    for k, seq in order.items():         # 3. consecutive appends: ww
        for x, y in zip(seq, seq[1:]):
            a, b = writer.get((k, x)), writer.get((k, y))
            if a is not None and b is not None and a != b:
                edges[(a, b)].add("ww")
    for k, rs in reads.items():
        seq = order[k]
        for tid, r in rs:
            if r:                        # read ends with w's append: wr
                w = writer.get((k, r[-1]))
                if w is not None and w != tid:
                    edges[(w, tid)].add("wr")
            if len(r) < len(seq) and seq[:len(r)] == r:
                w = writer.get((k, seq[len(r)]))   # next append: rw
                if w is not None and w != tid:
                    edges[(tid, w)].add("rw")
    return anomalies, edges
```
*The three inference steps in a miniature Elle-style checker written for this course (not Elle itself). Cycles are then found with Tarjan's algorithm and a breadth-first search inside each component.*

```
$ python3 test_elle.py
== tidb
  cycle T1 -rw-> T2 -ww-> T1 => G-single
== readme
  cycle T0 -ww-> T1 -wr-> T0 => G1c
== incompatible
  anomaly incompatible-order [('x', [1, 2], [1, 3, 2])]
== write-skew
  cycle T1 -rw-> T2 -rw-> T1 => G2
== timeout-as-fail
  anomaly G1a [('T2', 'x', 7)]
== timeout-as-info
  T1 -> T2: wr
```
*Real output (edge lists trimmed). It reproduces the paper's TiDB G-single and the G1c from Elle's README demo, flags the non-prefix reads, and finds write skew as a two-rw G2.*

**Predict:** An append of 7 times out and the client records it as `fail`. A later transaction reads x as [7]. What does an Elle-style checker report, and what if the client had recorded `info`?

*Answer:* With `fail`, the checker must believe the append never happened, so a committed read of 7 is **G1a, an aborted read**: a false alarm if the append really landed. With `info`, the append may have committed, so the read simply adds a wr edge and nothing is reported (the last two runs above). Lesson 2's rule applies to transactions too: a commit that timed out is indeterminate.

Not every system can store lists. With **read-write registers**, blind writes destroy history (the paper's phrase), so Elle falls back on weaker version-order rules: the initial version comes before every write; within one transaction, a read of version xi followed by a write of xj implies xi before xj; and if the database claims per-key linearizability, real-time order between operations on a key orders their versions. Testing Dgraph, a graph database, this way, Elle found T2 failing to observe a write to key 540 that T1 had finished a full three seconds before T2 began.

Elle can also add edges that come from the test rather than the data: **process** edges (each client's transactions in order, for session guarantees) and **real-time** edges (T1 completed before T2 began). With real-time edges a cycle can violate *strict serializability* (serializability plus real-time order: a transaction that finished before another began comes first) while every data-only cycle check passes. In the output, `:anomaly-types` lists what was found, `:not` the weakest models ruled out, and `:also-not` the stronger ones that fall with them; with a `:directory`, Elle writes a text explanation and a graph for each cycle and a plot per strongly connected component.

```
; From the Elle README (not run here)
=> (pprint (a/check {:consistency-models [:serializable], :directory "out"} h))
{:valid? false,
 :anomaly-types (:G1c),
 ...
 :not #{:read-committed},
 :also-not #{:consistent-view :cursor-stability ... :serializable
             :snapshot-isolation :strong-serializable ...}}

$ cat out/G1c.txt
G1c #0
Let:
  T1 = {:index 1, ... :value [[:append :x 2] [:append :y 1]]}
  T2 = {:index 0, ... :value [[:append :x 1] [:r :y [1]]]}

Then:
  - T1 < T2, because T2 observed T1's append of 1 to key :y.
  - However, T2 < T1, because T1 appended 2 after T2 appended 1 to :x: a contradiction!
```
*Elle's own explanation of the README's three-transaction history. The README recommends checking reported anomalies by hand.*

The TiDB anomalies came from an automatic retry mechanism, enabled by default, that re-applied a conflicting transaction's writes without re-checking; disabling it revealed a second, undocumented retry mechanism. In the same paper Elle found G2-item cycles in YugaByte DB (another distributed SQL database) when its master servers, which hold cluster metadata, crashed or paused, and transactions in the FaunaDB database that failed to observe their own prior writes.

> **key:** Elle never solves for a transaction order. It designs the workload so reads expose the version order, then turns the history into a dependency graph and looks for cycles. A cycle is a concrete, explainable counterexample, and its edge types name the anomaly.

> **warn:** Elle is sound but not complete: everything it reports is real, but it can miss anomalies. A cycle found is real, yet missing cycles prove nothing: appends never observed by a later read leave gaps in the version order, and predicate anomalies (like phantoms, rows matching a WHERE clause that appear or vanish between two reads in one transaction) are outside its analysis.

**Quiz:** Why does Elle prefer append-only lists over read-write registers?
A. Lists are cheaper to store than integers
B. A read of a list reveals the whole sequence of prior versions, so the version order (and ww and rw edges) can be inferred from client observations alone
C. Registers cannot be read inside transactions
D. Lists make every transaction commit, so there are no aborts to analyze

*Answer:* B. A read of a list reveals the whole sequence of prior versions, so the version order (and ww and rw edges) can be inferred from client observations alone. A blind register write destroys history: you cannot tell which of two writes came first. A list read like [1, 2, 3] traces every version in order, and unique values recover who wrote each one.

**Quiz:** Elle reports a cycle T1 wr T2, T2 rw T3, T3 rw T1. How is it classified?
A. G0, because it is a cycle
B. G1c, because it contains a wr edge
C. G2, because it has two rw edges
D. G-single, because it has exactly one rw edge

*Answer:* C. G2, because it has two rw edges. The cycle has two anti-dependency (rw) edges, so it is G2 but not G-single. G1c cycles contain only ww and wr edges; G0 only ww. Two rw edges is the shape of write skew, which snapshot isolation allows but serializability forbids.

**Quiz:** A snapshot-isolated database is tested with Elle and the report shows only G2 cycles in which two rw edges sit next to each other (like write skew): no G-single, no G1. What should you conclude?
A. The database violates snapshot isolation
B. The history is consistent with snapshot isolation, though not with serializability
C. Elle failed, because a real system always shows G0
D. Nothing, because Elle cannot classify cycles

*Answer:* B. The history is consistent with snapshot isolation, though not with serializability. Snapshot isolation forbids G0, G1 and G-single and allows G2 cycles whose rw edges are adjacent, like write skew. If two rw edges were never adjacent (Elle calls this G-nonadjacent), SI would be violated. Only a claim of serializability makes adjacent-rw G2 a violation, and a clean run never proves SI holds in general.

## Lesson 8: Choosing a workload: register, set, bank, queue and list-append

A checker can only catch what the workload lets clients see. Suppose the suspected bug is that acknowledged inserts vanish after a failover. A register test that overwrites one value every 50 ms will rarely notice, because the next write hides the loss. A **set** test will: add every element exactly once, and read the whole set at the end. Each promise a database makes needs a workload whose observations can contradict it.

Jepsen's `set` checker uses three sets of elements: *attempts* (every add invoked), *adds* (every add acknowledged ok) and the *final read*. Then **lost** = adds minus final read, **unexpected** = final read minus attempts, **recovered** = elements of the final read that were attempted but not acknowledged (info adds that turned out to happen). The history is valid when nothing is lost and nothing unexpected appears. A stricter `set-full` checker follows each element through every read over time and classifies it as stable, lost or never read, and can flag stale reads.

**Animation: Classifying ten adds with the set checker**
1. Ten adds: seven acknowledged, two timed out (info), one definitely failed. After healing, the final read returns 0, 1, 2, 3, 5, 6, 7.
2. Element 4 was acknowledged but is missing: lost. One lost element is enough to make the history invalid.
3. Element 6 timed out but is present: recovered, which is allowed. 8 timed out and is absent, also allowed. 9 failed and is absent, as it must be. Result: lost 1, recovered 1, unexpected 0.

The **bank** workload checks a multi-key invariant without solving for any order. Accounts start with a fixed total; clients run transfers `{:from :to :amount}` between two different accounts and reads of all balances at once. Jepsen's bank checker flags each read whose keys are unexpected, whose balances include nil, whose sum differs from the total, or (unless allowed) which shows a negative balance. Under snapshot isolation every read sees one consistent snapshot, so the total must hold. The test was first written for Galera: in the CockroachDB analysis it is described as revealing that neither MariaDB with Galera (a synchronous multi-primary replication layer) nor Percona XtraDB Cluster (a MySQL distribution built on Galera) offered snapshot isolation, while CockroachDB passed it.

**Animation: Read skew caught by the bank invariant**
1. Total is 100: A holds 60 and B holds 40. A read transaction that does not use one snapshot reads A first and sees 60.
2. Between the two reads, a transfer of 10 from A to B commits atomically. A now holds 50 and B 50; the total is still 100.
3. The read then sees B = 50. It reports 60 + 50 = 110, and the checker flags wrong-total. Each value was real; together they never existed at one moment: read skew.

**Queues and logs** need their own checks. In the Redpanda analysis, a send returns the offset where a message landed and a poll returns offset and value pairs. The checker builds, per partition, a map from offsets to values and reports *inconsistent offsets* (two values at one offset), *duplicates* (one value at several offsets), non-monotonic or skipped offsets between consecutive polls or sends, *aborted reads* (a value from a failed send), *lost writes* (gaps below the highest offset read) and *unseen* messages (acknowledged but never polled after healing). With idempotence explicitly enabled, pauses alone produced 5 duplicates out of 2,922 attempts.

**rw-register versus list-append.** Both give Elle transactions over keys, but a blind register write carries no information about the version it replaced, so Elle must lean on extra assumptions (lesson 7) and sees fewer edges. A list read reveals a full prefix of the version order. Prefer list-append whenever the database can store a list or an appendable string; fall back on rw-register when it cannot. Maelstrom offers both as `txn-list-append` and `txn-rw-register`.

**Sessions and order.** Some promises are about order rather than values. The CockroachDB analysis added a *sequential* test (does every client observe a series of inserts in the order one process made them?), reworked Cockroach Labs' own *monotonic* test (do transaction timestamps agree with the order values were derived in?), and its new *comments* test showed inserts on disjoint keys becoming visible out of real-time order, which is allowed under serializability but not strict serializability.

A map from claim to test:

- Linearizable single keys: register (read, write, cas) with Knossos or Porcupine.
- Acknowledged writes are durable: set, ideally with LazyFS (lesson 6).
- Multi-key snapshot reads or invariants: bank.
- Serializable or snapshot isolation transactions: list-append (or rw-register) with Elle.
- Streams never lose, duplicate or reorder: queue.
- Session or ordering guarantees: Elle with process or real-time edges, or sequential and monotonic tests.

Jepsen's consistency map at [jepsen.io/consistency](https://jepsen.io/consistency) relates these models to each other.

> **key:** Design the workload backwards from the promise: ask what a client would see if the promise broke, then make sure your operations can produce and record that observation. Unique values, final reads after healing and full-list reads are the usual tricks.

**Quiz:** A vendor claims that once a message is acknowledged it survives any single-node power loss. Which test targets that claim most directly?
A. A register test with Knossos under clock strobes
B. A bank test under majority partitions
C. A list-append test checked by Elle for G-single
D. A set or queue test with LazyFS losing un-fsynced writes, then a healed final read of everything

*Answer:* D. A set or queue test with LazyFS losing un-fsynced writes, then a healed final read of everything. The claim is about durability of acknowledged writes, so you need unique elements, a fault that simulates power loss, and a final read that can show an acknowledged element missing. Registers overwrite their evidence, and bank and Elle look at isolation, not loss.

**Quiz:** Why does the bank test catch read skew without any search over orders?
A. Transfers are always serialized by the client
B. A single read's balances must sum to the fixed total in every consistent snapshot, so one bad read is a self-contained counterexample
C. The checker solves for the order of transfers
D. Bank tests only run on a single node

*Answer:* B. A single read's balances must sum to the fixed total in every consistent snapshot, so one bad read is a self-contained counterexample. The invariant holds in every state a correct database can expose, so a read that violates it proves the read mixed different moments. No ordering needs to be inferred, which keeps the check linear in history length.

**Quiz:** During a partition, a Kafka-style consumer's polls return nothing for a minute. How should the test tell lost messages from delayed ones?
A. Count any message not polled within 10 seconds as lost
B. Ignore messages sent during the partition
C. Heal every fault, keep polling for a long time without new sends, and only then report acknowledged messages that never appeared
D. Use a register test instead

*Answer:* C. Heal every fault, keep polling for a long time without new sends, and only then report acknowledged messages that never appeared. Polls may legally fall behind, so absence during faults proves nothing. Redpanda's analysis healed the cluster, recreated clients and polled for up to an hour before calling acknowledged messages unseen.

## Lesson 9: Anatomy of a real Jepsen test and report

A Jepsen test is one Clojure map, the *test map*, and one command that runs it, `lein run test` (Leiningen is Clojure's build tool). The tutorial's etcd test starts from `tests/noop-test`, merges in the command-line options, and adds `:os` (how to prepare each node's operating system), `:db` (how to install and run the database), `:client`, `:nemesis`, `:checker` and `:generator`. Everything in this lesson's code is from the Jepsen tutorial and was not run here: it needs a control node and five Linux database nodes reachable over SSH.

```
(defn db
  "Etcd DB for a particular version."
  [version]
  (reify db/DB
    (setup! [_ test node]
      (info node "installing etcd" version)
      (c/su
        (let [url (str "https://storage.googleapis.com/etcd/" version
                       "/etcd-" version "-linux-amd64.tar.gz")]
          (cu/install-archive! url dir))
        (cu/start-daemon!
          {:logfile logfile :pidfile pidfile :chdir dir}
          binary
          :--name                (name node)
          :--listen-peer-urls    (peer-url node)
          :--listen-client-urls  (client-url node)
          ...
          :--initial-cluster     (initial-cluster test))
        (Thread/sleep 10000)))
    (teardown! [_ test node]
      (info node "tearing down etcd")
      (cu/stop-daemon! binary pidfile)
      (c/su (c/exec :rm :-rf dir)))
    db/LogFiles
    (log-files [_ test node]
      [logfile])))
```
*The tutorial's etcd db (not run here; some flags elided). setup! downloads and starts the real binary on each node, teardown! stops it and deletes its data, log-files names what to copy back.*

Jepsen runs `teardown!` at the start of a test, before `setup!`, so a crashed earlier run cannot leak state into this one, and again at the end; both run concurrently on all nodes. Log files land in `store/latest/<node>/`. Clients follow a five-step lifecycle: `open!` binds a copy of the client to one node, `setup!` creates whatever tables or keys the test needs, `invoke!` turns operations into completions (lesson 2), `teardown!` cleans up, and `close!` drops the connection.

```
(merge tests/noop-test
       opts
       {:name      (str "etcd q=" quorum)
        :os        debian/os
        :db        (db "v3.1.5")
        :client    (Client. nil)
        :nemesis   (nemesis/partition-random-halves)
        :checker   (checker/compose
                     {:perf  (checker/perf)
                      :indep (independent/checker
                               (checker/compose
                                 {:linear   (checker/linearizable
                                              {:model     (model/cas-register)
                                               :algorithm :linear})
                                  :timeline (timeline/html)}))})
        :generator (->> (independent/concurrent-generator
                          10 (range)
                          (fn [k] (->> (gen/mix [r w cas])
                                       (gen/stagger (/ (:rate opts)))
                                       (gen/limit (:ops-per-key opts)))))
                        (gen/nemesis (->> [(gen/sleep 5) {:type :info, :f :start}
                                           (gen/sleep 5) {:type :info, :f :stop}]
                                          cycle))
                        (gen/time-limit (:time-limit opts)))})
```
*The tutorial's test map after its parameters chapter (abridged; not run here): one register per key, 10 processes per key, a bounded number of operations per key, a 5 s partition after every 5 s of healthy running, and three checkers composed.*

The command line supplies the rest. Built-in options include `--node` or `--nodes-file`, `--concurrency` (default `1n`, one worker per node; `3n` means three per node), `--test-count` and `--time-limit` (default 60 s). Tests add their own: the tutorial adds `-q`/`--quorum` for quorum reads, `--rate` per thread and `--ops-per-key`. The tutorial warns that checking difficulty grows like n! in the number of concurrent processes, and that a couple of crashed processes can make the difference between seconds and days.

```
$ lein run test --time-limit 60 --concurrency 100 -q
...
Everything looks good!

$ lein run test --time-limit 60 --concurrency 100
...
Analysis invalid!

$ ls store/latest/     # main files, per jepsen.store
history.edn  history.txt  jepsen.log  results.edn  test.jepsen
```
*Commands and verdicts from the tutorial's parameters chapter (not run here; the closing emoticons are trimmed): with quorum reads the history checks out; without them the same test finds the stale reads. File names from jepsen.store; every run gets a fresh directory under store/.*

**Animation: One run of the tutorial's set test, from its log**
1. Time 0 is the first add in the tutorial's log. Clients add unique integers while the nemesis partitions and heals the cluster (setup and teardown are not shown).
2. At 13.8 s the healing phase heals the network (done at 14.1 s), then Jepsen waits for recovery: the next client operation is the final read, 10 s later.
3. The final read returns all 56 elements in under 10 ms. The result, valid with nothing lost, is printed at 36.5 s. Simplified: times rounded from the log excerpt in the tutorial.

The store directory holds `history.txt` (the operations), `jepsen.log` (the console log), `results.edn` (the checker's verdict), `history.edn` (the operations as data) and `test.jepsen` (the whole test, history and results in Jepsen's own binary format; older releases wrote `test.fressian`), plus `timeline.html` and latency and rate graphs when those checkers are composed in; `lein run serve` browses them on port 8080. Every result has `:valid?`: true, false, or `:unknown` when the checker could not decide (Knossos returns it when, for example, it runs out of memory).

```
{:valid? true,
 :lost "#{}",
 :recovered "#{}",
 :ok "#{0..55}",
 :recovered-frac 0,
 :unexpected-frac 0,
 :unexpected "#{}",
 :lost-frac 0,
 :ok-frac 1}
```
*The set checker's result from the tutorial (not run here): 56 acknowledged adds (0 to 55), none lost, none unexpected, none recovered.*

Now read a published report the same way. **etcd 3.4.3** (Jepsen, 2020): the docs claimed sequential consistency was the strongest model achievable, claimed serializable isolation, and defined linearizability by a loosely synchronized clock. Jepsen tested five-node Debian clusters with partitions isolating single nodes, majority and minority splits, non-transitive overlapping partitions, process pauses, crashes, clock skew and membership changes. Workloads matched claims: a register checked by Knossos, a set to measure stale reads, list-append transactions checked for dependency cycles (the method Elle automates), locks (checked as a linearizable mutex, and used to guard a set), and watches.

**Animation: etcd 3.4.3: each claim, the test that probed it, and the result**
1. Key-value operations: Jepsen saw only strict serializable behavior under every fault it tried, and concluded the docs understated etcd's guarantee.
2. Locks: with 2 s lease TTLs, five processes and pauses every 5 s, about 18% of acknowledged updates to the lock-guarded set were lost. Short TTLs failed even on healthy clusters.
3. Watches deliver every change in order, but asking for revision 0 starts at the current revision plus one; revision 1 yields all changes. Undocumented, and judged unlikely to bite in production.

Each finding became an issue with a status: watches at revision 0 (11496), locks returning after blocking without re-checking ownership (11456, fixed in master), and locks not documented as unsafe (11457). The recommendation was a *fencing token*, such as the lock key's revision, checked by the protected resource; replication-quorums covers fencing tokens in depth. The report ends, as all do, by noting that testing proves the presence of bugs, not their absence.

Other reports reward the same reading. [MongoDB 4.2.6](https://jepsen.io/analyses/mongodb-4.2.6): even at the strongest read and write concerns, transactions failed snapshot isolation with read skew, cyclic information flow, duplicate writes and internal inconsistency; MongoDB later identified a transaction retry bug that it believes caused them (a fix was scheduled for 4.2.8). [PostgreSQL 12.3](https://jepsen.io/analyses/postgresql-12.3): Elle found G2-item under serializable on a single node in normal operation (fixed in 12.4), and confirmed that repeatable read is snapshot isolation. [Redis-Raft](https://jepsen.io/analyses/redis-raft-1b3fbf6): twenty-one issues in development builds, including split-brain with lost updates and total data loss on failover. The full list is at [jepsen.io/analyses](https://jepsen.io/analyses).

> **key:** Read a report as a test plan: the claims, the workload chosen for each claim, the faults that exposed each bug, and the smallest history that proves it. If you can name all four, you can reproduce the finding, and you can tell what the report did not test.

**Quiz:** A run finishes with `:valid? :unknown` from the linearizability checker. What is the right reading?
A. The history is linearizable but slow
B. The checker could not decide, for example because the search ran out of memory; reduce operations per key or concurrency and rerun
C. The database crashed during the test
D. At least one operation returned info

*Answer:* B. The checker could not decide, for example because the search ran out of memory; reduce operations per key or concurrency and rerun. Unknown means no verdict. Knossos returns it when it cannot finish the search. The usual fix is to bound the work per checked history (more independent keys, fewer operations per key, lower concurrency), not to treat it as a pass.

**Quiz:** A report says: register and set workloads under partitions and pauses found no violations. Which statement does that support?
A. Under that workload, those faults and that run length, Jepsen observed no violations; untested faults like clock skew or power loss are not covered
B. The database is linearizable
C. The database never loses data
D. The database's transactions are serializable

*Answer:* A. Under that workload, those faults and that run length, Jepsen observed no violations; untested faults like clock skew or power loss are not covered. Testing proves the presence of bugs, never their absence, and each conclusion is limited to the claims, workloads and faults actually exercised. Registers say nothing about transactions, and no fault simulated power loss.

**Quiz:** Your service holds an etcd lock and writes to an external file store while holding it. What does the etcd report recommend so a paused former holder cannot corrupt the file?
A. Use a longer lease TTL
B. Retry the lock acquisition until it succeeds twice
C. Run etcd with quorum reads
D. Pass a monotonic fencing token, such as the lock key's revision, with each write and have the store reject older tokens

*Answer:* D. Pass a monotonic fencing token, such as the lock key's revision, with each write and have the store reject older tokens. No TTL makes a lock safe in an asynchronous system, because a holder can be paused past any lease. The store itself must reject writes carrying a token older than the newest it has seen; the revision of the lock key works as that token.

## Sources

- [Jepsen library and README (GitHub)](https://github.com/jepsen-io/jepsen)
- [Jepsen tutorial: writing a test for etcd](https://github.com/jepsen-io/jepsen/blob/main/doc/tutorial/index.md)
- [Jepsen tutorial: database automation](https://github.com/jepsen-io/jepsen/blob/main/doc/tutorial/02-db.md)
- [Jepsen tutorial: introducing faults](https://github.com/jepsen-io/jepsen/blob/main/doc/tutorial/05-nemesis.md)
- [Jepsen tutorial: refining tests](https://github.com/jepsen-io/jepsen/blob/main/doc/tutorial/06-refining.md)
- [Jepsen tutorial: tuning with parameters](https://github.com/jepsen-io/jepsen/blob/main/doc/tutorial/07-parameters.md)
- [jepsen.nemesis.combined source](https://github.com/jepsen-io/jepsen/blob/main/jepsen/src/jepsen/nemesis/combined.clj)
- [jepsen.lazyfs source](https://github.com/jepsen-io/jepsen/blob/main/jepsen/src/jepsen/lazyfs.clj)
- [jepsen.tests.bank source](https://github.com/jepsen-io/jepsen/blob/main/jepsen/src/jepsen/tests/bank.clj)
- [LazyFS: a FUSE file system for losing unsynced data (GitHub)](https://github.com/dsrhaslab/lazyfs)
- [Maelstrom workbench (GitHub)](https://github.com/jepsen-io/maelstrom)
- [Maelstrom protocol and error codes](https://github.com/jepsen-io/maelstrom/blob/main/doc/protocol.md)
- [Maelstrom chapter 6: Raft](https://github.com/jepsen-io/maelstrom/blob/main/doc/06-raft/index.md)
- [Knossos linearizability checker (GitHub)](https://github.com/jepsen-io/knossos)
- [Lowe, Testing for Linearizability](https://www.cs.ox.ac.uk/people/gavin.lowe/LinearizabiltyTesting/paper.pdf)
- [Porcupine linearizability checker (GitHub)](https://github.com/anishathalye/porcupine)
- [Herlihy and Wing, Linearizability: A Correctness Condition for Concurrent Objects (1990)](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
- [Kingsbury and Alvaro, Elle: Inferring Isolation Anomalies from Experimental Observations (PVLDB 14(3), 2021)](https://www.vldb.org/pvldb/vol14/p268-alvaro.pdf)
- [Elle checker (GitHub)](https://github.com/jepsen-io/elle)
- [Jepsen consistency models: linearizable](https://jepsen.io/consistency/models/linearizable)
- [Alquraan et al., An Analysis of Network-Partitioning Failures in Cloud Systems (OSDI 2018)](https://www.usenix.org/system/files/osdi18-alquraan.pdf)
- [Jepsen analysis: etcd 3.4.3](https://jepsen.io/analyses/etcd-3.4.3)
- [Jepsen analysis: Redpanda 21.10.1](https://jepsen.io/analyses/redpanda-21.10.1)
- [Jepsen analysis: CockroachDB beta-20160829](https://jepsen.io/analyses/cockroachdb-beta-20160829)
