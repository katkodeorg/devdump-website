# Formal verification of systems code (TLA+, Verus)

Find design bugs that tests miss with TLA+ and TLC, model networks, refinement and inductive invariants, then prove Rust code with Verus: quantifiers, triggers, ghost permissions and token protocols.

Systems foundations · Advanced · 11 lessons · about 160 minutes · https://devdump.katkode.com/courses/formal-verification-systems

Why it matters: TLA+ is taught mostly through specifying consensus protocols.

Prerequisites: [Raft and Paxos consensus](https://devdump.katkode.com/courses/raft-paxos-consensus.md)

## What you will learn

- Explain why testing samples interleavings while model checking explores every reachable state of a bounded model
- Write a TLA+ spec with Init, Next and an invariant, and read a TLC counterexample trace
- Distinguish safety from liveness and choose weak or strong fairness so a liveness check means something
- Model a network as a set of messages and add duplication, crashes and loss where they matter
- Find an inductive invariant with TLC, check it with Apalache and prove it for every size with TLAPS
- Check that a detailed spec refines an abstract one through a refinement mapping, and read the counterexample
- Write Verus specs with loop invariants and quantifiers, and fix proofs that fail on triggers or arithmetic
- Explain how ghost tokens, refinement and trace validation tie proofs to real code, and what each still trusts

## Lesson 1: Why tests miss bugs that hide in rare interleavings

Take the smallest concurrency bug there is. Two threads each run `x = x + 1` on a shared counter that starts at 0. At the machine level the increment is two steps: **read** x into a private register `tmp`, then **write** `tmp + 1` back. An **interleaving** is one global order in which the steps of all threads happen.

If one thread finishes before the other starts, x ends at 2. If both read before either writes, both compute 1 and one update is lost.

**Animation: Two orders of the same four steps**
1. Serial order: A reads 0 and writes 1, then B reads 1 and writes 2. Every test that happens to schedule threads this way passes.
2. Interleaved order: B reads before A writes, so both hold tmp=0. Both write 1, and the final value is 1 instead of 2. Nothing crashed; an update silently vanished.

**Predict:** Each thread has 2 steps, and each thread's own steps stay in order. How many distinct interleavings are there for 2 threads, and in how many does x end at 2?

*Answer:* There are 6 interleavings (choose which 2 of the 4 slots belong to A: $\binom{4}{2}=6$). Only 2 of them, A-then-B and B-then-A, give x = 2; the other 4 lose an update.

With 3 threads there are 90 interleavings and only 6 end correctly (one per serial order), computed by enumerating all of them.

The number of interleavings explodes. With $n$ threads of $k$ steps each, it is the multinomial coefficient below. Where it comes from: line up all $nk$ steps in every possible order, which is $(nk)!$ ways. Each thread's own $k$ steps must stay in program order, and only 1 of their $k!$ orderings does, so divide by $k!$ once per thread. Check it on the tiny case: $4!/(2!)^2 = 24/4 = 6$, the count from the prediction. Two threads of 10 steps already give 184,756 orders; three threads of 10 steps give about $5.6 \times 10^{12}$.

$$
\#\text{interleavings} = \frac{(nk)!}{(k!)^{n}}, \qquad n=2,\,k=10:\ \frac{20!}{(10!)^2} = 184{,}756
$$
*In words: the number of interleavings is (n times k) factorial divided by k factorial to the power n. Computed exactly with a script. Real code also has message loss, crashes and retries, which multiply the count further.*

A test run samples one interleaving, chosen by the OS scheduler or the network, not by you. Suppose a bug needs one specific order out of $M$ and each run picks an order uniformly at random (a generous, simplified model: real schedulers are far from uniform and usually keep repeating the common orders). The chance of seeing the bug at least once in $t$ runs is $1-(1-1/M)^t$: each run misses it with probability $1-1/M$, and $t$ independent runs all miss it with that probability to the power $t$. Setting the chance to one half and solving gives $t = \ln 2 / (-\ln(1-1/M))$, which is about $0.69\,M$ runs. So the testing needed to catch the bug grows in step with the number of orders.

**Animation: Chance a random test run ever hits the one bad order**
1. M = 90 (3 threads, 2 steps each, one specific bad order): about 62 runs give a 50% chance. Tiny examples like this are why toy races look easy to catch.
2. M = 2,520 (4 threads, 2 steps each): about 1,746 runs for a coin-flip chance of seeing it once.
3. M = 184,756 (2 threads, 10 steps each): 10,000 runs find it only 5.3% of the time, and you need about 128,063 runs for 50%. Simplified model: uniform random scheduling, one bad order.

Amazon Web Services reported the same effect in production designs. In the replication and fault-tolerance design of DynamoDB (AWS's managed key-value database), the TLC model checker found a data-loss bug whose shortest error trace (the sequence of steps from a start state to the bad state) was 35 high-level steps. It had passed extensive design reviews, code reviews and testing. The authors wrote that testing code is inadequate for subtle design errors because "the number of reachable states of the code is astronomical" ([Newcombe et al., Communications of the ACM (CACM), 2015](https://ilyasergey.net/CS6213/_static/01-intro/aws.pdf)).

This course covers two tools that attack the problem from opposite ends:

- **TLA+** (Temporal Logic of Actions, plus set theory for data) describes a *design* (a protocol or algorithm) as math. Its model checker **TLC** visits *every* reachable state (every state the design can get to from its start) of a small instance, so no interleaving is skipped.
- **Verus** proves that *Rust code* meets a specification for *all* inputs and executions, by turning the code into logical formulas that the **Z3** SMT solver checks.

SMT stands for satisfiability modulo theories: an SMT solver decides whether a logical formula over integers, arrays and other built-in theories has any solution. To prove a claim, Verus asks Z3 (from Microsoft Research) whether the claim's negation has a solution; "none" means the claim holds for every input.

Neither runs your program. Both reason about all behaviors at once.

> **key:** Testing samples behaviors; verification covers all of them. Model checking covers every behavior of a bounded model of the design. Proof covers every behavior of the code, but only for the properties you wrote down.

**Quiz:** A race fires in 1 of every 184,756 equally likely orders. Your CI runs the test 1,000 times a day, each run picking an order at random. Which statement is closest to right?
A. Over a week you have roughly a 4% chance of having seen the bug even once
B. After a week of green runs the code is very likely correct
C. The bug is impossible in practice because its probability is so small
D. Running the test on more cores makes the bug certain to appear

*Answer:* A. Over a week you have roughly a 4% chance of having seen the bug even once. 7,000 runs give $1-(1-1/184756)^{7000} \approx 3.7\%$. Green CI says little here. Rare orders still happen in production, where the same code runs billions of times; AWS noted that improbability is not a defense against such bugs.

**Quiz:** Which bug is TLA+ with TLC best placed to find?
A. An off-by-one in a Rust parsing function
B. A slow SQL query
C. A replication protocol that loses committed data if a node crashes during a membership change
D. A typo in a configuration file

*Answer:* C. A replication protocol that loses committed data if a node crashes during a membership change. TLA+ checks the design: every interleaving of protocol steps and failures in a small model. Code-level slips like an off-by-one in a Rust function are what Verus-style code proofs (or tests) target.

## Lesson 2: TLA+ basics: a system is states plus allowed steps

TLA+ is a specification language by Leslie Lamport, built on ordinary set theory and logic. It models any system the same way:

- A **state** assigns a value to every variable.
- A **behavior** is an infinite sequence of states, one possible run of the system.
- An **action** is a formula about two adjacent states. Unprimed `x` means x in the current state; primed `x'` means x in the next state.

The spec is a formula that is true of exactly the allowed behaviors. Correctness properties are formulas too, so checking means asking whether every behavior of the spec satisfies the property.

```
---- MODULE Counter ----
EXTENDS Naturals
CONSTANT N
Procs == 1..N
VARIABLES x, pc, tmp
vars == <<x, pc, tmp>>

Init == /\ x = 0
        /\ pc = [p \in Procs |-> "read"]
        /\ tmp = [p \in Procs |-> 0]

Read(p) == /\ pc[p] = "read"
           /\ tmp' = [tmp EXCEPT ![p] = x]
           /\ pc' = [pc EXCEPT ![p] = "write"]
           /\ UNCHANGED x

Write(p) == /\ pc[p] = "write"
            /\ x' = tmp[p] + 1
            /\ pc' = [pc EXCEPT ![p] = "done"]
            /\ UNCHANGED tmp

Next == \E p \in Procs : Read(p) \/ Write(p)
Spec == Init /\ [][Next]_vars
FairSpec == Spec /\ WF_vars(Next)

AllDone == \A p \in Procs : pc[p] = "done"
Correct == AllDone => x = N
Termination == <>AllDone
====
```
*The racy counter as a TLA+ module, checked with TLC. N processes each do a Read step then a Write step.*

Reading it line by line:

- The symbols are plain-text forms of logic: slash-backslash is and, backslash-slash is or, equals-greater-than is implies, backslash E is there exists, backslash A is for all, and double equals defines a name.
- `Init` is a predicate (a true-or-false formula) on one state: x is 0, every process is at "read", and every `tmp` is 0.
- `[p \in Procs |-> v]` builds a **function**, like a map from each process id to a value. `pc[p]` applies it. `[pc EXCEPT ![p] = v]` is a new function equal to pc everywhere except at p, where it is v; inside EXCEPT, `@` means the old value at that point.

Here is a worked example for 3 processes, as TLC evaluates it.

**Animation: Building pc and applying one EXCEPT (3 processes)**
1. pc maps each p in 1..3 to "read". TLC prints it as the tuple <<"read", "read", "read">>: a function whose domain is 1..3 is the same thing as a sequence of length 3.
2. [pc EXCEPT ![2] = "write"] gives <<"read", "write", "read">>. Only the entry for process 2 differs.
3. Nothing was overwritten: pc[2] is still "read", while the new function maps 2 to "write". In an action, pc' = [pc EXCEPT ![p] = ...] relates the old function to the new one.

Now the actions:

- `pc` is the program counter: for each process, the step it will take next. An action is **enabled** in a state when some next state would satisfy it. `Read(p)` is enabled only when `pc[p] = "read"`. It sets the next `tmp[p]` to the current x and moves pc[p] to "write". `UNCHANGED x` says x' = x.
- `Write(p)` stores `tmp[p] + 1` into x and moves pc[p] to "done".
- `Next` says one step is a Read or Write by *some* process. That existential is where every interleaving comes from: TLC tries every choice of p in every state.

$$
\mathit{Spec} \;\triangleq\; \mathit{Init} \,\wedge\, \Box[\mathit{Next}]_{\mathit{vars}}
$$
*vars is the tuple of all variables, x, pc and tmp. Read: the first state satisfies Init, and always (box) every step either satisfies Next or leaves vars unchanged. The unchanged steps are called stuttering steps.*

Stuttering steps matter because a spec of one component should not forbid other parts of the world from taking steps. A consequence: this spec only says which steps are allowed, never that any step must happen (it is a safety spec), so it allows a behavior that stops forever. Lesson 3 shows how fairness rules that out.

The correctness property is an **invariant**, a state predicate that must hold in every reachable state: `Correct == AllDone => x = N`, read "if every process is done, then x equals N".

**Animation: One behavior of the spec, state by state (N = 2)**
1. State 1 satisfies Init: x = 0, both processes at "read", both tmp values 0. TLC computes every initial state from this predicate.
2. Step 1 is Read(1): pc[1] was "read", so the action is enabled. tmp[1] becomes the current x, 0. x is unchanged.
3. Step 2 is Read(2). Next allowed it because the existential picks any process with an enabled action. Both processes now hold tmp = 0.
4. Step 3 is Write(1): x' = tmp[1] + 1 = 1.
5. Step 4 is Write(2): x' = tmp[2] + 1 = 1 again. Both processes are done but x = 1, so Correct is false in this state. This is exactly the 5-state trace TLC prints.

> **warn:** A primed equation is not an assignment; an action is a true-or-false formula about a pair of states. If an action says nothing about a variable, the next value is unconstrained. TLC refuses such a spec: dropping `UNCHANGED tmp` from Write makes it stop with "Successor state is not completely specified by action Write".

Many engineers start with **PlusCal**, a pseudo-code-like language that translates mechanically into TLA+. Labels mark atomic steps: everything between two labels happens in one step. AWS engineers called TLA+ "exhaustively testable pseudo-code" when introducing it internally, and several found PlusCal more productive for their first specs.

```
(* --algorithm inc
variables x = 0;
process worker \in 1..N
variables tmp = 0;
begin
  Read:  tmp := x;
  Write: x := tmp + 1;
end process;
end algorithm; *)

Correct == (\A p \in 1..N : pc[p] = "Done") => x = N
```
*The same algorithm in PlusCal. The translator (java -cp tla2tools.jar pcal.trans) generates Init, Next and pc; TLC finds the same 5-state violation.*

**Quiz:** You fix the race by making the increment one atomic step (and remove tmp from the spec): `Inc(p) == pc[p] = "inc" /\ x' = x + 1 /\ pc' = [pc EXCEPT ![p] = "done"]`. What does TLC report for N = 2?
A. Still a violation, because two processes can run Inc in the same step
B. No error: every step increments x by 1, so x = 2 once both are done
C. A deadlock error, because Inc can never be enabled
D. It cannot check it, since x' = x + 1 is an assignment

*Answer:* B. No error: every step increments x by 1, so x = 2 once both are done. Next allows exactly one process to take one step at a time, so nothing interleaves inside Inc. TLC confirms it: 4 distinct states, no error (8 states for N = 3). In PlusCal the fix is to put the read and write under one label.

**Quiz:** Why does the spec use `\E p \in Procs : Read(p) \/ Write(p)` rather than a fixed schedule like A, B, A, B?
A. A fixed schedule would run faster in TLC
B. TLA+ has no way to express sequences
C. It makes the processes run in parallel within one step
D. The existential lets any enabled process move next, so the spec includes every interleaving, not just one

*Answer:* D. The existential lets any enabled process move next, so the spec includes every interleaving, not just one. A spec should allow every behavior the real system could have. The existential makes the scheduler nondeterministic, and TLC explores every resolution of that choice.

## Lesson 3: TLC: breadth-first search over every reachable state

TLC is the explicit-state model checker for TLA+: it builds and stores the individual states one by one, unlike symbolic checkers that represent whole sets of states as formulas. It needs a **model**: concrete values for the constants (here N = 2) and the properties to check. Then, as described in Lamport's *Specifying Systems* (chapter 14), it runs a breadth-first search:

1. Compute all initial states from Init; check the invariant in each.
2. Take a state off the queue and compute **all** its successors under Next.
3. Check the invariant in each successor. Add any state not seen before to the queue.
4. Repeat until the queue is empty or an invariant fails.

"Seen before" is tested with a 64-bit **fingerprint** (hash) of each state, so memory holds hashes, not whole states.

**Animation: The counter's state graph, explored level by level**
1. Simplified: states are shown up to swapping the two processes (8 classes; the full graph has 13 states). TLC starts with the single initial state.
2. Depth 1: either process can read. Up to symmetry that is one state: x = 0, one process holding tmp = 0.
3. Depth 2: from that state, the reader can write (x becomes 1) or the other process can read. The branch is where the race begins.
4. Depth 3: on the top branch the second process reads 1; on the bottom branch one process writes 1 while the other still holds the stale tmp = 0.
5. Depth 4: TLC evaluates Correct in each new state. x = 2 passes; x = 1 with both done fails, and TLC stops and prints the path from the initial state.
6. The printed trace is the path s0, s1, s3, s5, s7: four steps. Breadth-first order is why short traces come out first; this one is the shortest possible.

```
$ java -cp tla2tools.jar tlc2.TLC -deadlock -workers 1 Counter
Error: Invariant Correct is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>
/\ x = 0
/\ pc = <<"read", "read">>
/\ tmp = <<0, 0>>
State 2: <Read line 12, col 12 to line 15, col 25 of module Counter>
/\ x = 0
/\ pc = <<"write", "read">>
...
State 5: <Write line 17, col 13 to line 20, col 28 of module Counter>
/\ x = 1
/\ pc = <<"done", "done">>
/\ tmp = <<0, 0>>
13 states generated, 12 distinct states found, 3 states left on queue.
```
*Real TLC output for N = 2 (abridged). The counts at the bottom are what TLC had explored when it stopped.*

**Predict:** Without the invariant, TLC explores the whole graph. For N = 2 it reports 13 distinct states. How do you expect distinct states to grow compared to interleavings as N goes to 6?

*Answer:* Both grow fast, but interleavings grow much faster. Many different orders lead to the same state (for example, it does not matter which finished process finished first if they wrote the same value), and TLC visits each state once. At N = 6: 7,484,400 interleavings, 118,509 distinct states, and only 539 with symmetry reduction.

**Animation: Interleavings vs states TLC must visit (racy counter)**
1. N = 2: 6 interleavings, 13 distinct states, 8 with symmetry. Counting states includes the partial ones, so small N looks worse.
2. N = 3: 90 interleavings, 84 distinct states, 22 with symmetry.
3. N = 4: 2,520 interleavings, 755 distinct states, 63 with symmetry.
4. N = 5: 113,400 interleavings, 8,638 distinct states, 184 with symmetry.
5. N = 6: 7,484,400 interleavings vs 118,509 distinct states, and 539 with symmetry. The state count still grows exponentially: that is the state-explosion problem.

Numbers come from running TLC on the module above with its deadlock check turned off (`-deadlock`). By default TLC reports a deadlock error when it reaches a state with no enabled step, and here every finished run ends in such a state. **Symmetry reduction** (a `SYMMETRY` statement naming the permutations of the process set, which must then be model values: names that TLC treats as distinct from every other value and that mean nothing else) treats states that differ only by renaming processes as one. *Specifying Systems* warns that it is sound (it never hides a real violation) for invariants only if the spec really is symmetric, and that TLC may check temporal properties (properties of whole behaviors, such as liveness below) incorrectly under symmetry.

Because the state space explodes, you check **small instances**: 2 or 3 processes, 2 values, a few messages. A pass means "no violation in this bounded model", not a proof for every N. AWS reported that distributed TLC on 10 EC2 machines (rented virtual machines in AWS's Elastic Compute Cloud) verified a small, complicated part of DynamoDB's algorithm "for a sufficiently large instance of the system to give high confidence". For models too big to exhaust, TLC also has a simulation mode (`-simulate`) that checks invariants along many random behaviors: faster, but not exhaustive.

Invariants express **safety**: nothing bad ever happens. **Liveness** says something good eventually happens, for example `Termination == <>AllDone` (diamond means eventually). Check it against the plain Spec and TLC objects:

```
PROPERTY Termination      \* Termination == <>AllDone

Error: Temporal properties were violated.
State 1: <Initial predicate>  x = 0, pc = <<"read", "read">>
State 2: <Read ...>           x = 0, pc = <<"read", "write">>
State 3: <Read ...>           x = 0, pc = <<"write", "write">>
State 4: <Write ...>          x = 1, pc = <<"write", "done">>
State 5: Stuttering
```
*Real TLC output, abridged. "Stuttering" means the behavior takes stuttering steps forever: process 1 never writes.*

The safety spec allows a process to simply stop, which is realistic for crashes but not what we want to assume here. **Weak fairness** adds the assumption that an action that stays enabled eventually happens. With `FairSpec == Spec /\ WF_vars(Next)`, TLC verifies Termination over all 13 states.

$$
\mathrm{WF}_{v}(A) \;\triangleq\; \Box\big(\Box\,\mathrm{ENABLED}\,\langle A\rangle_{v} \Rightarrow \Diamond\langle A\rangle_{v}\big)
$$
*Specifying Systems, formula 8.7. Angle brackets A sub v means an A step that changes v. Read: always, if from some point on such a step stays enabled forever, then one eventually occurs. So a ready action cannot be ignored forever.*

**Predict:** Process 1 can flip a flag forever. Process 2 has one step that stays enabled until it is taken. Spec A adds weak fairness on Next as a whole; spec B adds weak fairness on each process's action separately. Which spec guarantees that process 2 eventually takes its step?

*Answer:* Only B. Under A, the behavior in which process 1 flips the flag forever satisfies weak fairness of Next, because Next steps keep happening. TLC reports "Temporal property Progress was violated" with a loop between flag = 0 and flag = 1.

Under B, process 2's action is enabled continuously, so its own weak fairness forces it: TLC reports no error over 4 states. That is the per-process form, `\A p \in Procs : WF_vars(Read(p) \/ Write(p))`.

Weak fairness only helps an action that stays enabled *continuously*. **Strong fairness**, `SF_vars(A)`, requires an A step to happen eventually if A is enabled *infinitely often*, even with gaps in between. In the spec below, process 2 needs the lock to be free, and process 1 takes and releases it forever, so process 2's action keeps flickering between enabled and disabled.

```
---- MODULE Fair ----
VARIABLES lock, done2
vars == <<lock, done2>>
Init == lock = 0 /\ done2 = FALSE
\* Process 1 takes and releases the lock forever
Acq1 == lock = 0 /\ lock' = 1 /\ UNCHANGED done2
Rel1 == lock = 1 /\ lock' = 0 /\ UNCHANGED done2
\* Process 2 needs the lock to be free for one step
Go2  == lock = 0 /\ ~done2 /\ done2' = TRUE /\ UNCHANGED lock
Next == Acq1 \/ Rel1 \/ Go2
P1 == Acq1 \/ Rel1
WFNext == Init /\ [][Next]_vars /\ WF_vars(Next)
WFEach == Init /\ [][Next]_vars /\ WF_vars(P1) /\ WF_vars(Go2)
SF2    == Init /\ [][Next]_vars /\ WF_vars(P1) /\ SF_vars(Go2)
Progress == <>done2
====

\* SPECIFICATION WFEach, PROPERTY Progress:
\*   Error: Temporal property Progress was violated.  (Acq1, Rel1, back to state 1)
\* SPECIFICATION SF2, PROPERTY Progress:
\*   Model checking completed. No error has been found.
```
*Real TLC results. Weak fairness on each action is not enough, because Go2 is disabled in every state where the lock is held; strong fairness on Go2 is.*

> **warn:** Liveness is only checked if you ask. In the CACM paper's table of results, a lock-free data structure spec "improved confidence" but missed a liveness bug because liveness was not checked. Also remember the bounded model: no error at N = 3 says nothing about N = 4.

**Quiz:** TLC reports "Model checking completed. No error has been found" for the counter fixed with an atomic increment, with N = 3. What have you established?
A. Every behavior of the 3-process model satisfies Correct; larger N is unchecked
B. The fixed algorithm is correct for every number of processes
C. The Rust implementation of the counter is race-free
D. The algorithm terminates under every scheduler

*Answer:* A. Every behavior of the 3-process model satisfies Correct; larger N is unchecked. TLC is exhaustive only for the finite model you gave it, and only for the properties you listed. It says nothing about code, and termination was not checked (and without fairness it would fail). Proving all N needs a proof, for example with TLAPS, the TLA+ Proof System (the inductive-invariants lesson).

**Quiz:** A liveness check fails with a trace ending in "Stuttering" while a process is still enabled to take a step. What is the most likely fix to the spec?
A. Remove the stuttering subscript from the box formula
B. Add an invariant that the process is enabled
C. Add a fairness condition such as WF_vars(Next) or per-process WF
D. Increase N until the trace disappears

*Answer:* C. Add a fairness condition such as WF_vars(Next) or per-process WF. The safety formula $\Box[\mathit{Next}]_{\mathit{vars}}$ allows stopping forever. Liveness needs an explicit fairness assumption. Choosing the right one matters: weak fairness on each process models a scheduler that never starves a ready process.

## Lesson 4: Model checking a consensus core: votes, quorums and restarts

TLA+ earns its keep on distributed protocols. Recall from Raft and Paxos: a value is chosen when a **quorum** (here, a majority) of acceptors votes for it, and any two majorities share at least one acceptor. Raft adds that a server votes for at most one candidate per term and stores `votedFor` on stable storage before replying (Raft paper, Figure 2).

Here is a deliberately small spec of that core. It has one round, acceptors that vote once, and a `Restart` action that models a server that kept its vote only in memory. The constants are `Acceptors`, `Values`, `QSize` (the quorum size) and `AllowRestart`. The variable `votes` records every vote ever cast, so `chosen` can never forget a value. It is a history variable: it only records the past for checking and no action reads it. `chosen` is the set of values that every member of some quorum has voted for, and the safety property **OneValue** says chosen never holds two different values.

```
---- MODULE Voting ----
EXTENDS Naturals, FiniteSets
CONSTANTS Acceptors, Values, QSize, AllowRestart
VARIABLES voted, votes
vars == <<voted, votes>>
Quorums == {Q \in SUBSET Acceptors : Cardinality(Q) = QSize}

Init == /\ voted = [a \in Acceptors |-> FALSE]
        /\ votes = [a \in Acceptors |-> {}]

Vote(a, v) == /\ ~voted[a]
              /\ voted' = [voted EXCEPT ![a] = TRUE]
              /\ votes' = [votes EXCEPT ![a] = @ \cup {v}]

\* Bug model: votedFor lives only in memory, so a restart forgets it.
Restart(a) == /\ AllowRestart
              /\ voted[a]
              /\ voted' = [voted EXCEPT ![a] = FALSE]
              /\ UNCHANGED votes

Next == \E a \in Acceptors : Restart(a) \/ \E v \in Values : Vote(a, v)
Spec == Init /\ [][Next]_vars

chosen == {v \in Values : \E Q \in Quorums : \A a \in Q : v \in votes[a]}
OneValue == \A v, w \in chosen : v = w
====
```
*Simplified model: one term or ballot (ballot is the Paxos word for what Raft calls a term), no messages, no logs. Constants pick the acceptors, the quorum size and whether the restart bug exists.*

**Predict:** Configure 3 acceptors, values {v1, v2}, quorum size 2, and AllowRestart = FALSE. How many distinct states will TLC find, and will OneValue hold?

*Answer:* Each acceptor is in one of 3 situations: not voted, voted v1, voted v2. So there are $3^3 = 27$ reachable states, which is what TLC reports, and OneValue holds: two disjoint quorums of size 2 would need 4 acceptors. With 5 acceptors and quorum size 3 it is $3^5 = 243$ states, also safe.

Now turn on `AllowRestart = TRUE`. TLC finds a 5-step counterexample. The sequence below shows it as an election with two candidates, but every step is one TLA+ action in TLC's trace.

**Animation: The restart counterexample as an election**
1. Step 1 is Vote(a1, v1). a1 grants its vote but records votedFor only in memory.
2. Step 2 is Restart(a1). The process restarts and loses votedFor. The vote it already sent still counts: it cannot be recalled.
3. Step 3 is Vote(a1, v2). a1 believes it has not voted, so it grants a second vote in the same round.
4. Step 4 is Vote(a2, v1). Candidate v1 now holds {a1, a2}, a majority of 3, so v1 is chosen.
5. Step 5 is Vote(a3, v2). Candidate v2 holds {a1, a3}, also a majority. The quorums intersect at a1, but a1 voted twice, so intersection no longer helps: OneValue is violated.

**Animation: The same trace as TLC prints it**
1. State 1 (Init): nobody has voted, nothing is chosen.
2. State 2 after Vote(a1, v1).
3. State 3 after Restart(a1): voted resets to F, but votes still holds v1. The history variable is how the spec remembers what was actually sent.
4. State 4 after Vote(a1, v2): a1 has now cast votes for both values.
5. State 5 after Vote(a2, v1): {a1, a2} all voted v1, so v1 is chosen.
6. State 6 after Vote(a3, v2): {a1, a3} all voted v2, so chosen = {v1, v2} and OneValue fails. TLC had seen 118 distinct states when it stopped.

Ongaro's TLA+ spec of Raft, [raft.tla](https://github.com/ongardie/raft.tla), models exactly this boundary. Its `Restart(i)` action is commented "It loses everything but its currentTerm, votedFor, and log": the spec makes the durable state explicit, so a design that forgets to persist something cannot hide.

Two more configurations show how cheap what-if questions are. With 4 acceptors and quorum size 2 (half, not a majority), TLC finds a 4-step trace: a1 and a2 vote v1, a3 and a4 vote v2. With 3 acceptors and quorum size 1, a 2-step trace.

> **tip:** Write the environment as actions: Restart, message loss, duplication, reordering. AWS described specifying "network errors and repairs, disk errors, process crashes and restarts" so the checker explores every interleaving of failures with normal processing.

TLC checks finite models. To show OneValue for *every* number of acceptors, you prove it with the **TLA+ Proof System (TLAPS)**, which checks hierarchical proofs using backend provers (automatic provers, such as SMT solvers, that TLAPS calls on each small step). It is used mostly for safety properties; liveness proofs are possible (it has a temporal logic backend) but take much more effort. The core of such a proof is an **inductive invariant**: a predicate that holds initially and is preserved by every action, and that implies the property. The next lesson finds that invariant step by step, checks it with TLC and Apalache, and proves OneValue for every number of acceptors with TLAPS.

**Quiz:** Which configuration makes TLC report a OneValue violation even with AllowRestart = FALSE?
A. 3 acceptors, quorum size 2
B. 5 acceptors, quorum size 3
C. 5 acceptors, quorum size 4
D. 4 acceptors, quorum size 2

*Answer:* D. 4 acceptors, quorum size 2. Two quorums can be disjoint when 2 x QSize <= number of acceptors. With 4 acceptors and size 2, {a1, a2} and {a3, a4} share no one, so each can choose a different value. TLC's trace is 4 votes long.

**Quiz:** Your team proposes a Raft optimization: reply to RequestVote first and write votedFor to disk asynchronously. How would you use the spec?
A. Skip modeling; the change only affects latency
B. Model the reply and the disk write as separate actions, with a crash that can fall between them, and rerun TLC
C. Increase the number of values to 10 and check again unchanged
D. Prove it with Verus because TLA+ cannot model disks

*Answer:* B. Model the reply and the disk write as separate actions, with a crash that can fall between them, and rerun TLC. Splitting one atomic step into two creates new interleavings, here a crash after the reply but before the write. That window is exactly the Restart bug, and TLC will find it. AWS describes using specs this way to check that deep changes are safe before shipping.

## Lesson 5: Inductive invariants: from bounded checks to every N

TLC showed that OneValue holds for 3 acceptors and for 5. What about 7, or 1,001? No model checker can enumerate every size. A proof can, and almost every invariant proof follows one pattern from Lamport's note [Using TLC to Check Inductive Invariance](https://lamport.azurewebsites.net/tla/inductive-invariant.pdf): find a predicate Inv that holds in every initial state, is preserved by every step, and implies the property you care about.

Such an Inv is called an **inductive invariant**, because the first two conditions are the base case and the inductive step of a proof by induction on the number of steps taken.

$$
\text{(1)}\ \mathit{Init} \Rightarrow \mathit{Inv} \qquad \text{(2)}\ \mathit{Inv} \wedge \mathit{Next} \Rightarrow \mathit{Inv}' \qquad \text{(3)}\ \mathit{Inv} \Rightarrow \mathit{OneValue}
$$
*Lamport's three conditions. (1) and (2) give Inv in every reachable state by induction; (3) carries that over to the property. Fairness plays no part, because invariance is a safety question.*

The catch is condition (2). It talks about *every* state that satisfies Inv, reachable or not. So a predicate can be a true invariant without being inductive.

Tiny example: x starts at 0 and every step does x' = x + 2. The invariant x # 1 (x is never 1) is true, since x stays even. It is not inductive: the unreachable state x = -1 satisfies it and steps to x = 1. Strengthen it to "x is even" and condition (2) holds. Finding an inductive invariant is mostly this: adding facts the system really maintains until no unreachable state can step out.

TLC can check condition (2) directly. Lamport's trick: Inv is inductive exactly when it is an ordinary invariant of the spec `ISpec == Inv /\ [][Next]_vars`, whose *initial* states are all the states satisfying Inv. Any violation then appears after one step.

TLC can only start from Inv if it can enumerate it, so Inv begins with a **type invariant** `TypeOK` (each variable ranges over a finite set). Below, three candidates for the Voting spec of the previous lesson (with AllowRestart = FALSE): plain OneValue, then two strengthenings.

```
---- MODULE VInd ----
EXTENDS Voting
TypeOK == /\ voted \in [Acceptors -> BOOLEAN]
          /\ votes \in [Acceptors -> SUBSET Values]
AtMostOne == \A a \in Acceptors : Cardinality(votes[a]) <= 1
VotedIff  == \A a \in Acceptors : voted[a] = (votes[a] # {})
Inv0 == TypeOK /\ OneValue
Inv1 == TypeOK /\ OneValue /\ AtMostOne
Inv2 == TypeOK /\ OneValue /\ AtMostOne /\ VotedIff
ISpec0 == Inv0 /\ [][Next]_vars
ISpec1 == Inv1 /\ [][Next]_vars
ISpec2 == Inv2 /\ [][Next]_vars
====
```
*Checked with TLC on 3 acceptors, values {v1, v2}, quorum size 2. For each k: SPECIFICATION ISpeck, INVARIANT Invk. TypeOK alone allows 2^3 x 4^3 = 512 states.*

**Predict:** Start TLC from every state satisfying `Inv0 == TypeOK /\ OneValue` and take one step. OneValue holds in all 27 reachable states. Will Inv0 survive one step from every state that satisfies it?

*Answer:* No. TLC computes 384 initial states and finds a violation after one step. Its start state has a3 holding votes for both v1 and v2 and a2 holding v1. Only v1 is chosen there (by {a2, a3}), so OneValue holds, but Vote(a1, v2) makes {a1, a3} choose v2 as well.

The start state is unreachable: no acceptor can vote twice without Restart. That is what a counterexample to induction looks like: a state you must rule out with a stronger invariant.

**Animation: Counterexamples to induction, as TLC prints them**
1. Inv0, start state. OneValue holds (only v1 is chosen, by {a2, a3}), but a3 holds two votes, which no reachable state allows.
2. Inv0, after Vote(a1, v2): {a1, a3} now also chose v2, so OneValue fails. Fix: add AtMostOne, at most one value per acceptor.
3. Inv1, start state found by TLC from 216 candidates: a3 has a vote recorded but voted[a3] = F. AtMostOne holds, yet the memory flag and the history disagree.
4. Inv1, after Vote(a3, v2): a3 now has two votes, breaking AtMostOne. Fix: add VotedIff, voted[a] is TRUE exactly when votes[a] is non-empty.
5. Inv2: 27 initial states, every successor satisfies Inv2, no error. Here the inductive invariant describes exactly the 27 reachable states.

**Animation: Initial states TLC enumerates for each candidate (3 acceptors)**
1. Every extra conjunct prunes the starting set: 512 type-correct states, 384 satisfy Inv0, 216 satisfy Inv1, 27 satisfy Inv2.
2. 5 acceptors, quorum size 3 (Inv0 and Inv1 not counted here, shown empty): TypeOK allows 32,768 states, 243 satisfy Inv2, and TLC confirms it is inductive. Lamport's note: a 3-process bakery spec had about 1.6 x 10^13 type-correct states.

For models too large to enumerate, Lamport's note suggests starting TLC from random subsets of the type-correct states; that finds bad candidates quickly but proves nothing when it finds no error.

**Apalache** is a symbolic model checker for TLA+: it translates the spec into formulas for the Z3 SMT solver instead of listing states. Its manual checks an inductive invariant with two runs, one with zero steps from Init and one with a single step from the invariant itself. Apalache needs type annotations, written as comments such as `@type: Str -> Set(Str);` on each variable.

```
$ apalache-mc check --init=Init --inv=Inv2 --length=0 VotingA.tla
The outcome is: NoError
Checker reports no error up to computation length 0

$ apalache-mc check --init=Inv2 --inv=Inv2 --length=1 VotingA.tla
The outcome is: NoError
Checker reports no error up to computation length 1

$ apalache-mc check --init=Inv0 --inv=Inv0 --length=1 VotingA.tla
State 1: state invariant 2 violated.
Found 1 error(s)
(* violation1.tla *)
State0 == ... votes = SetAsFun({ <<"a1", {"v1"}>>, <<"a2", {}>>,
                                <<"a3", { "v1", "v2" }>> })
State1 == ... votes = SetAsFun({ <<"a1", {"v1"}>>, <<"a2", {"v2"}>>,
                                <<"a3", { "v1", "v2" }>> })
```
*Apalache 0.63.0 on a typed copy of Voting (3 acceptors), output abridged. The counterexample differs from TLC's but shows the same missing fact: a3 starts with two votes, then a2 votes v2, so {a1, a3} chose v1 and {a2, a3} chose v2.*

Both checks still fix the number of acceptors. To cover every size, you prove the three conditions in TLAPS. A TLAPS proof is a numbered tree of steps; each leaf says which facts and definitions to use (`BY ... DEF ...`), and the tool sends each leaf as an **obligation** to backend provers such as SMT solvers. The proof below replaces the arithmetic on quorum sizes with one assumption: any two quorums intersect.

```
---- MODULE VotingProof ----
EXTENDS Voting, TLAPS
ASSUME NoRestart == AllowRestart = FALSE
ASSUME QuorumsMeet == \A Q1, Q2 \in Quorums : Q1 \cap Q2 # {}
TypeOK == /\ voted \in [Acceptors -> BOOLEAN]
          /\ votes \in [Acceptors -> SUBSET Values]
AtMostOne == \A a \in Acceptors : \A v, w \in votes[a] : v = w
VotedIff == \A a \in Acceptors : voted[a] = (votes[a] # {})
Inv == TypeOK /\ AtMostOne /\ VotedIff

THEOREM Safety == Spec => []OneValue
<1>1. Init => Inv
  BY DEF Init, Inv, TypeOK, AtMostOne, VotedIff
<1>2. Inv /\ [Next]_vars => Inv'
  <2> SUFFICES ASSUME Inv, [Next]_vars PROVE Inv'
    OBVIOUS
  <2>1. ASSUME NEW a \in Acceptors, NEW v \in Values, Vote(a, v) PROVE Inv'
    BY <2>1 DEF Inv, TypeOK, AtMostOne, VotedIff, Vote
  <2>2. ASSUME NEW a \in Acceptors, Restart(a) PROVE Inv'
    BY <2>2, NoRestart DEF Restart
  <2>3. CASE UNCHANGED vars
    BY <2>3 DEF vars, Inv, TypeOK, AtMostOne, VotedIff
  <2> QED BY <2>1, <2>2, <2>3 DEF Next
<1>3. Inv => OneValue
  <2> SUFFICES ASSUME Inv, NEW v \in chosen, NEW w \in chosen PROVE v = w
    BY DEF OneValue
  <2>1. PICK Q1 \in Quorums : \A a \in Q1 : v \in votes[a]  BY DEF chosen
  <2>2. PICK Q2 \in Quorums : \A a \in Q2 : w \in votes[a]  BY DEF chosen
  <2>3. PICK a \in Q1 \cap Q2 : TRUE  BY QuorumsMeet
  <2> QED BY <2>1, <2>2, <2>3 DEF Inv, AtMostOne, Quorums
<1>4. QED
  BY <1>1, <1>2, <1>3, PTL DEF Spec
====
```
*Checked with tlapm 1.6.0-pre: "All 27 obligations proved." AtMostOne is stated as "any two values in votes[a] are equal", which means the same as having at most one element. No bound on the number of acceptors appears anywhere.*

What each step obligates:

- `<1>1` is condition (1): the initial state satisfies Inv.
- `<1>2` is condition (2), split into cases: a Vote step, a Restart step (impossible here, because of NoRestart) and a stuttering step. Each case must show all three conjuncts in the next state.
- `<1>3` is condition (3), the quorum argument: pick a quorum for each chosen value, pick an acceptor in both, and AtMostOne forces the values to be equal.
- `<1>4` combines them with `PTL`, the propositional temporal logic backend, into the theorem about all behaviors.

Deleting `VotedIff` from Inv makes tlapm report 1 of 27 obligations failed, in the Vote case of `<1>2`: the same gap TLC showed.

> **key:** An invariant is true in reachable states; an inductive invariant is preserved from *any* state that satisfies it. Model checking finds the first; proofs need the second. Use TLC or Apalache to debug a candidate before you try to prove it. Verus loop invariants, later in the course, carry the same three obligations.

> **warn:** Checking ISpec with TLC is complete only for the model you configured. A passing inductive check at 3 acceptors is strong evidence, not a proof for 7; the TLAPS proof is what removes the bound.

**Quiz:** Inv passes TLC's normal invariant check, but checking Inv as an invariant of `Inv /\ [][Next]_vars` fails after one step from a state that is not reachable. What should you conclude?
A. The protocol has a bug that the normal check missed
B. TLC is unsound for inductive checks
C. Inv is true but not inductive; strengthen it with a fact that rules out the start state
D. Remove TypeOK from Inv so fewer start states are tried

*Answer:* C. Inv is true but not inductive; strengthen it with a fact that rules out the start state. The start state is unreachable, so no real run hits the violation. The trace is a counterexample to induction: it shows a fact the system maintains but Inv does not state. Dropping TypeOK would only make Inv weaker and harder for TLC to enumerate.

**Quiz:** In the TLAPS proof, which assumption lets the same proof cover 3, 5 or 1,001 acceptors?
A. AllowRestart = FALSE
B. Any two quorums intersect
C. Values has exactly two elements
D. TypeOK

*Answer:* B. Any two quorums intersect. Step <1>3 needs one acceptor in both quorums, and QuorumsMeet supplies it for any size. NoRestart is needed too, but it is about the environment, not the size. The proof never mentions how many acceptors or values exist.

## Lesson 6: Modeling a distributed protocol: messages, loss and duplication

The Voting spec had no network: a vote simply happened. Real protocols are processes exchanging messages over a network that can delay, reorder, duplicate and drop them. This lesson uses Lamport's spec of **two-phase commit**, `TwoPhase.tla` from the [tlaplus/Examples](https://github.com/tlaplus/Examples/blob/master/specifications/transaction_commit/TwoPhase.tla) repository.

The setting: a **transaction manager** (TM) and several **resource managers** (RMs, for example database shards) must all commit a transaction or all abort it. Each RM that can commit enters the *prepared* state and sends Prepared to the TM. Once the TM has Prepared from every RM, it may commit and broadcast Commit. Until it decides, it may instead abort and broadcast Abort. An RM that is still working may also abort on its own.

The standard TLA+ pattern for a network is one variable, `msgs`, holding the **set of every message ever sent**:

- **Send** adds a record to `msgs`.
- **Receive** is an action enabled when a matching message is in `msgs`. It does not remove it.

That one choice models a messy network for free. Any message in the set can be received at any time, so delivery order is arbitrary (reordering). It can be received again (duplication). And no action is ever forced to receive it. The spec's own comment explains why loss needs no action: "There's no difference between a process not being able to receive a message because the message was lost and a process simply ignoring the message."

```
---- MODULE TwoPhase ----   \* excerpt from tlaplus/Examples
CONSTANT RM
VARIABLES rmState, tmState, tmPrepared, msgs
Message == [type : {"Prepared"}, rm : RM] \cup [type : {"Commit", "Abort"}]

TPInit == /\ rmState = [rm \in RM |-> "working"]
          /\ tmState = "init" /\ tmPrepared = {} /\ msgs = {}

RMPrepare(rm) ==                      \* send: add to the set
  /\ rmState[rm] = "working"
  /\ rmState' = [rmState EXCEPT ![rm] = "prepared"]
  /\ msgs' = msgs \cup {[type |-> "Prepared", rm |-> rm]}
  /\ UNCHANGED <<tmState, tmPrepared>>

TMRcvPrepared(rm) ==                  \* receive: enabled by membership
  /\ tmState = "init"
  /\ [type |-> "Prepared", rm |-> rm] \in msgs
  /\ tmPrepared' = tmPrepared \cup {rm}
  /\ UNCHANGED <<rmState, tmState, msgs>>   \* message stays in msgs

TMCommit == /\ tmState = "init" /\ tmPrepared = RM
            /\ tmState' = "committed"
            /\ msgs' = msgs \cup {[type |-> "Commit"]}
            /\ UNCHANGED <<rmState, tmPrepared>>

RMRcvCommitMsg(rm) == /\ [type |-> "Commit"] \in msgs
                      /\ rmState' = [rmState EXCEPT ![rm] = "committed"]
                      /\ UNCHANGED <<tmState, tmPrepared, msgs>>
\* also TMAbort, RMChooseToAbort, RMRcvAbortMsg; TPNext is their disjunction
====
```
*Abridged from TwoPhase.tla (comments shortened). A record lists field names with values; the Message line builds the set of all records whose fields range over the given sets.*

**Animation: One commit behavior of TwoPhase with 3 RMs**
1. RMPrepare(r1) and RMPrepare(r2): each RM enters prepared and adds a Prepared record to msgs. Sending is just set union; nothing is delivered yet.
2. RMPrepare(r3), then TMRcvPrepared for all three, in any order TLC likes. Each receive copies the sender into tmPrepared and leaves msgs unchanged.
3. TMCommit is now enabled. It adds one Commit record; the spec treats it as a broadcast that every RM may read.
4. r2 has not received Commit yet. That is allowed forever in a safety spec: it is indistinguishable from a lost message. Receiving it twice would change nothing.

```
\* MCTP.tla: EXTENDS TwoPhase
\*   Consistent == TC!TCConsistent   (no RM aborted while another committed)
$ java -cp tla2tools.jar tlc2.TLC -config inv.cfg MCTP
   \* RM = {r1, r2, r3}  INVARIANTS TPTypeOK Consistent
Model checking completed. No error has been found.
1146 states generated, 288 distinct states found, 0 states left on queue.
The depth of the complete state graph search is 11.
```
*Real TLC output. Consistent is TCConsistent from TCommit.tla, the abstract spec the next lesson relates to TwoPhase; TwoPhase.tla imports it as module TC, and TC!TCConsistent names a definition inside TC. With 6 RMs TLC finds 50,816 distinct states, as TwoPhase.tla's own comment says.*

**Predict:** An implementation shortcut: the TM keeps a counter of Prepared messages received instead of the set of RMs that sent them, and commits when the counter reaches 3. Model it by replacing TMRcvPrepared with tmCount' = tmCount + 1. Does TLC find a problem with 3 RMs?

*Answer:* Yes, a 7-step trace. Only r1 prepares. Because receiving does not remove the message, the TM receives r1's Prepared three times, the counter reaches 3 and it commits. r1 then commits while r2, still working, aborts: Consistent fails.

In a real system the duplicates come from retransmission after a timeout. Cirstea et al. describe exactly this counter shortcut as a bug that their trace validation reliably detects (final lesson).

**Animation: The counting shortcut, state by state**
1. State 1: everyone working, the TM's counter is 0, msgs is empty.
2. State 2: r1 prepares and sends Prepared r1.
3. States 3 to 5: the TM receives the same Prepared r1 three times. Each receive is legal because the record stays in msgs.
4. State 6: count = 3 = number of RMs, so the TM commits, though r2 and r3 never prepared.
5. States 7 and 8: r1 receives Commit, and r2 decides to abort on its own. One RM committed and one aborted: Consistent is violated.

Loss does matter for **liveness**. TwoPhase.tla specifies only safety, so give it the fairness assumption from the TLC lesson, `WF_vars(Next)`, and ask for `Termination == <>(\A rm \in RM : rmState[rm] \in {"committed", "aborted"})`. TLC verifies it over the same 288 states.

Now add a crash of the TM, after which it never acts again. A crashed TM is equivalent, for the RMs, to every one of its future messages being lost.

```
TMCrash == /\ AllowCrash
           /\ tmState = "init"
           /\ tmState' = "crashed"
           /\ UNCHANGED <<rmState, tmPrepared, msgs>>

$ tlc -config e.cfg TPExt     \* FairSpec2, PROPERTY Termination
Error: Temporal property Termination was violated.
State 2: <RMChooseToAbort(r2)>  rmState = r2 :> "aborted"
State 3: <RMChooseToAbort(r1)>  rmState = r1 :> "aborted"
State 4: <RMPrepare(r3)>        rmState = r3 :> "prepared"
State 5: <TMRcvPrepared(r3)>    tmPrepared = {r3}
State 6: <TMCrash>              tmState = "crashed"
State 7: Stuttering
```
*Real TLC output, abridged (352 distinct states). Fairness cannot help: after the crash no action of r3 is enabled. tlc here is short for java -cp tla2tools.jar tlc2.TLC; FairSpec2 is the spec with TMCrash added, under WF_vars(Next).*

The trace ends with r3 **blocked**: prepared, with no decision message and none coming. Its only legal exits are receiving Commit or Abort, and in the protocol a prepared RM may not decide alone: the TM might already have committed, so aborting would be wrong, or aborted, so committing would be wrong. Safety still holds in every state. This is the classic weakness of two-phase commit, and it is why the same Examples folder contains PaxosCommit.tla, in which a set of acceptors runs Paxos (one instance per RM) so that no single coordinator holds the decision.

A set is the most abstract channel, not the only one. Two alternatives:

- **Per-pair FIFO channels**: a sequence per sender and receiver. Send uses `Append`; receive reads `Head` and removes it with `Tail`. Delivery is ordered and exactly once, so loss and duplication must be added as explicit actions.
- **Bags** (multisets, the standard `Bags` module) keep a count per message when the number of copies matters.

Each choice changes the state space. The counts below are TLC runs of TwoPhase rewritten with FIFO channels (one per RM in each direction), first reliable, then with Lose and Duplicate actions and at most 2 messages per channel.

**Animation: Distinct states for three ways to model the network**
1. 2 RMs: 56, 84 and 1,909 distinct states. All three satisfy Consistent.
2. 3 RMs: 288, 584 and 65,663.
3. 4 RMs: 1,568, 4,368 and 2,422,513. Explicit fault actions on ordered channels multiply the states by about 550 over the reliable FIFO model; the set already covered loss, reordering and duplication.

> **tip:** Pick the most abstract network that can still show the bugs you care about. A set of messages gives reordering, duplication and (for safety) loss with the fewest states. Switch to sequences only when the protocol relies on ordered delivery.

> **warn:** A set holds one copy of each message. That is harmless while Receive leaves the message in place, as in TwoPhase. Specs that remove a message on receipt lose duplication: a second identical send merges with the first, and one receive consumes both. If correctness depends on how many copies arrive (counters, sequence numbers, retransmission windows), use a bag or an explicit Duplicate action; otherwise the spec can hide exactly the bug you are looking for.

**Quiz:** Why does TwoPhase.tla need no Lose action to check safety?
A. TLC assumes a reliable network unless told otherwise
B. Message loss cannot break safety in any protocol
C. Sets automatically drop messages at random
D. No action is ever forced to receive a message, so a lost message looks the same as one that is never received

*Answer:* D. No action is ever forced to receive a message, so a lost message looks the same as one that is never received. Safety specs only allow steps, they never require them. A behavior in which nobody reads a message is already included, and that is exactly what loss looks like. Loss matters for liveness, where fairness would otherwise force the receive.

**Quiz:** With WF_vars(Next) and a TMCrash action, Termination fails with r3 stuck in prepared. Which change makes Termination hold while keeping crashes in the model?
A. Let the TM recover with its durable state (tmPrepared survives the crash), or replace the single TM with a replicated coordinator
B. Add strong fairness on TMCommit
C. Remove the Consistent invariant
D. Switch msgs to FIFO sequences

*Answer:* A. Let the TM recover with its durable state (tmPrepared survives the crash), or replace the single TM with a replicated coordinator. Nothing is enabled for r3 after a permanent crash, so no fairness condition can force progress. Progress needs the decision maker to come back or to be replicated, the idea behind Paxos Commit. TLC confirms the first fix for a TM that may crash once and then recovers: Termination holds over 640 states. FIFO channels change ordering, not the missing decision.

## Lesson 7: Refinement: proving a detailed design implements an abstract one

Go back to the racy counter from the start of the course. The *intended* design is simpler: each process increments x in one atomic step. Call that AtomicCounter. The question "does Counter implement AtomicCounter?" has a precise answer in TLA+, because both specs are formulas.

Counter **implements** (or **refines**) AtomicCounter when every behavior allowed by Counter is also allowed by AtomicCounter. As logic, that is an implication between the two specs, which TLC can check like any other property.

$$
\mathit{Spec}_{\text{low}} \;\Rightarrow\; \overline{\mathit{Spec}_{\text{high}}}
$$
*The bar means: Spec high with each of its variables replaced by an expression over the low-level variables. That substitution is the refinement mapping.*

The two specs have different variables: Counter has `tmp` and a pc with values read, write and done; AtomicCounter has a pc with start and done. A **refinement mapping** says how to compute each high-level variable from the low-level state. Here x maps to x, and pc maps to "done" if the process is done and "start" otherwise. `tmp` is not mentioned: it is an implementation detail the abstract spec never sees. In TLA+ the mapping is written with `INSTANCE ... WITH`.

```
---- MODULE AtomicCounter ----     \* the abstract design
EXTENDS Naturals
CONSTANT N
Procs == 1..N
VARIABLES x, pc
Init == x = 0 /\ pc = [p \in Procs |-> "start"]
Inc(p) == /\ pc[p] = "start"
          /\ pc' = [pc EXCEPT ![p] = "done"]
          /\ x' = x + 1
Spec == Init /\ [][\E p \in Procs : Inc(p)]_<<x, pc>>
====
---- MODULE CounterRef ----        \* checks the racy Counter against it
EXTENDS Counter
A == INSTANCE AtomicCounter
       WITH x  <- x,
            pc <- [p \in Procs |-> IF pc[p] = "done" THEN "done" ELSE "start"]
Refines == A!Spec               \* checked as: PROPERTY Refines
====
```
*Real modules checked with TLC (N = 2). The mapping is the WITH clause. Counter is the module from the TLA+ basics lesson.*

Step through what the mapping does. A Read step changes only `tmp` and moves pc from read to write. Under the mapping, x is unchanged and pc stays "start": the abstract spec sees a **stuttering step**, which `[...]_<<x, pc>>` allows. This is why TLA+ specs permit stuttering (TLA+ basics lesson): a low-level spec takes extra internal steps, and each one must look like no step at all from above.

A Write step moves pc to done, which maps to start-to-done, so it must be an Inc step: x' must equal x + 1.

**Animation: The racy behavior seen through the mapping**
1. State 0 maps to x = 0 with both processes at start (s): exactly AtomicCounter's Init.
2. Read(1) and Read(2) change only tmp and the low-level pc. Mapped, nothing changes: two stuttering steps, which the abstract spec allows.
3. Write(1): mapped pc of process 1 goes from s to d (done) and x goes from 0 to 1. That is Inc(1).
4. Write(2): mapped pc of process 2 goes to d, so the step must be Inc(2), which requires x' = 2. But x stays 1. No abstract step matches: refinement fails here.

```
$ tlc -config c.cfg CounterRef        \* PROPERTY Refines, N = 2
Error: Action property line 10, col 17 to line 10, col 53 of module AtomicCounter is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>          x = 0, pc = <<"read", "read">>
State 2: <Read(1) ...>               x = 0, pc = <<"write", "read">>
State 3: <Read(2) ...>               x = 0, pc = <<"write", "write">>
State 4: <Write(1) ...>              x = 1, pc = <<"done", "write">>
State 5: <Write(2) ...>              x = 1, pc = <<"done", "done">>
```
*Real TLC output, abridged. "Action property" means the box-Next part of AtomicCounter's Spec: some step of Counter is not an allowed step of the abstract spec.*

The same idea scales to the two-phase commit protocol. `TCommit.tla` is the abstract spec: only the RMs exist, with one variable `rmState`, and two actions. An RM may move from working to prepared, and it may *decide*: commit when every RM is prepared or committed, or abort while nobody has committed. Its invariant `TCConsistent` says no RM aborted while another committed.

`TwoPhase.tla` ends with `TC == INSTANCE TCommit` and the theorem `TPSpec => TC!TCSpec`. No WITH clause is needed: when names match, INSTANCE maps rmState to rmState. The TM's variables and `msgs` are hidden, so every TM step and every send is a stutter for TCommit.

```
\* MCTP.tla: EXTENDS TwoPhase
\*   TCRefine == TC!TCSpec
$ tlc -config ref.cfg MCTP      \* RM = {r1, r2, r3}, PROPERTY TCRefine
Model checking completed. No error has been found.
1146 states generated, 288 distinct states found, 0 states left on queue.

\* same check with 6 RMs
402306 states generated, 50816 distinct states found, 0 states left on queue.
```
*Real TLC output. The comment in TwoPhase.tla reports the same 50,816 reachable states for six RMs.*

**Predict:** Add a bug to TwoPhase: `RMForget(rm)` lets a prepared RM restart and fall back to working (it forgot that it prepared). Check both INVARIANT Consistent and PROPERTY TCRefine. Which fails, and with how many steps?

*Answer:* Both fail, but very differently. The invariant needs a 10-step trace: all three RMs prepare and the TM receives each Prepared, the TM commits, r1 commits, r2 forgets, r2 chooses to abort, and only then does a committed RM coexist with an aborted one.

Refinement fails after 2 steps: r1 prepares, then forgets. TCommit has no step from prepared back to working, so the very first bad step is caught, long before it causes visible damage.

**Animation: RMForget bug: invariant check vs refinement check**
1. Trace length: 10 steps to break Consistent, 2 steps to break TCRefine.
2. Distinct states explored when TLC stopped: 1,017 for the invariant, 20 for refinement. Refinement checks every step against the design, so it points at the first wrong step rather than at its eventual symptom.

Why bother with an abstract spec at all? If the low-level spec refines the high-level one, every safety property of the high-level spec holds for the low-level spec too: you prove `TCConsistent` once on a 1-variable spec and inherit it for TwoPhase and for anything that refines TwoPhase. Liveness carries over only if the check also shows that the detailed spec, with its own fairness, implies the abstract spec's fairness under the mapping, since an implementation that never takes a step still meets every safety property ([Hillel Wayne, Specification Refinement](https://www.hillelwayne.com/post/refinement/)). The converse does not hold: refinement does not promise that every abstract behavior is possible in the implementation.

Refinement is also how proofs reach code. **IronFleet** (2015) verified distributed systems, among them a key-value store called **IronKV**, in **Dafny**, a verification language from Microsoft Research. The Verus port of IronKV (a 2024 paper at SOSP, the Symposium on Operating Systems Principles) took IronFleet's protocol-level description of each host as the goal spec, implemented the host in Rust, and proved that the Rust code matches it. **seL4**, a small operating-system kernel, has a functional correctness proof stating that its C code is a refinement of an abstract model written in higher-order logic (a logic that can quantify over functions and predicates, not just values). The pattern is a chain: abstract spec, protocol, implementation, each step checked or proved to refine the one above.

**Animation: A refinement chain from intent to code**
1. Top level: TCommit states only what must hold, consistency among RMs, with no messages or coordinator.
2. TwoPhase adds a TM and a network. TLC checks that it refines TCommit for a few RMs. TwoPhase_proof.tla in the same folder proves TCConsistent with TLAPS for any set of RMs.
3. Code refines the protocol. A Verus or Dafny proof covers every execution (IronKV); trace validation only checks the runs you log, but is far cheaper.

> **key:** Implementation is implication: the detailed spec, seen through a refinement mapping, must allow only behaviors the abstract spec allows. Extra internal steps are fine because they map to stuttering steps.

> **warn:** Refinement says nothing about the steps the mapping hides. If the mapping ignores a variable that matters (say, durable state on disk), a wrong design can still refine the spec. Review the mapping as carefully as the spec.

**Quiz:** In TwoPhase, the TM receives a Prepared message, which changes only tmPrepared. What does TCommit see under the refinement mapping?
A. A Prepare step by that RM
B. A stuttering step, because rmState is unchanged
C. A violation, since TCommit has no TM
D. Nothing: refinement checking skips steps that change hidden variables

*Answer:* B. A stuttering step, because rmState is unchanged. The mapping exposes only rmState. A step that leaves rmState unchanged maps to a stuttering step, which every TLA+ spec allows. TLC does not skip it; it checks that it is a stutter.

**Quiz:** TLC confirms that Impl refines Abstract. Which statement follows?
A. Every behavior of Abstract can happen in Impl
B. Every invariant of Abstract, written in Abstract's variables, holds for Impl under the mapping
C. Impl and Abstract have the same number of states
D. Impl needs no invariants of its own

*Answer:* B. Every invariant of Abstract, written in Abstract's variables, holds for Impl under the mapping. Refinement is an implication from Impl to Abstract, so Abstract's properties carry down. It does not go the other way: Impl may allow only a subset of Abstract's behaviors, and it can have extra properties about its own variables.

## Lesson 8: Verus: proving Rust functions with requires, ensures and invariants

TLA+ checks a design; it says nothing about whether your code implements it (the AWS paper answers that question with "we do not know"). **Verus** works on the code side, for Rust. You annotate ordinary Rust functions with specifications, and Verus proves, for every possible input, that the code meets them. Nothing is executed; the proof is static.

Note what is proved: each function against its *own* requires and ensures. Linking code to a TLA+-style design takes those ensures clauses to say that each operation performs a step of the protocol spec, which is refinement again, as in the IronKV port.

Verus sorts all code into three **modes**:

- **exec**: normal Rust, compiled and run.
- **spec**: pure mathematical functions used in specifications, with unbounded `int` and `nat` (the non-negative integers).
- **proof**: lemmas that guide the prover; they are checked but never run.

Spec and proof code are **ghost code**: erased before compilation, so they cost nothing at run time.

A specification is written as clauses on the function. `requires` lists preconditions: facts every caller must guarantee before the call. `ensures` lists postconditions: facts the function guarantees when it returns.

How does code become a formula? Verus works backwards from each postcondition using **weakest preconditions** (Dijkstra, 1975). The weakest precondition of a statement for a goal Q is the least you must know before the statement so that Q is true after it. For an assignment you substitute: before the assignment that sets y to x plus 1, with the goal y greater than 0, you need x plus 1 greater than 0. Repeating this through the whole body yields one formula, "if requires holds, ensures holds after the body". That formula is a **verification condition**: if Z3 shows it is true for every input, the function meets its specification.

Branches combine by cases. Take two statements, `y = if x < 0 { -x } else { x }` followed by `z = y + 1`, with the goal z > 1, and treat x as a mathematical integer. Work backwards:

1. Through the assignment: substitute y + 1 for z, so the goal before it is y + 1 > 1, that is y > 0.
2. Through the if: each branch must establish y > 0 under its own condition. The then-branch needs -x > 0, which x < 0 already gives. The else-branch needs x > 0 given x >= 0, which holds exactly when x != 0.

So the weakest precondition is x != 0. Verus agrees: with `requires x != 0` the function verifies, and without it Verus reports "postcondition not satisfied" (the Verus version also bounds x so that -x and y + 1 cannot overflow an i64).

$$
wp(\textbf{if } c \textbf{ then } S_1 \textbf{ else } S_2,\ Q) = (c \Rightarrow wp(S_1, Q)) \wedge (\neg c \Rightarrow wp(S_2, Q))
$$
*Here: (x < 0 implies -x > 0) and (x >= 0 implies x > 0). The first conjunct is always true, the second reduces to x != 0.*

**Animation: What happens when you run verus on a file**
1. Verus extends the Rust compiler. Specs and proofs are Rust syntax, parsed and type checked by rustc. Exec and proof code also go through the borrow checker.
2. From each function's requires, ensures, asserts and loop invariants, Verus generates verification conditions using weakest-precondition reasoning, and sends them to Z3.
3. Z3 either proves every condition or Verus reports which one failed, at a source line: a postcondition, an invariant, or a possible overflow.
4. Separately, all ghost code is erased and ordinary rustc compiles what is left. Verified code runs exactly as fast as the same unverified code.

Start with a classic bug. Binary search computes a midpoint, and `(lo + hi) / 2` can overflow when both are large. In Verus, arithmetic on `u64` in exec code must be *proved* not to overflow, and specifications use mathematical integers where `+` never wraps.

```
use vstd::prelude::*;
verus! {
fn mid_bad(lo: u64, hi: u64) -> (m: u64)
    requires lo <= hi,
    ensures lo <= m <= hi,
{
    (lo + hi) / 2          // error: possible arithmetic underflow/overflow
}
fn mid_good(lo: u64, hi: u64) -> (m: u64)
    requires lo <= hi,
    ensures lo <= m <= hi,
{
    lo + (hi - lo) / 2     // verified
}
fn main() {}
}
```
*Checked with Verus. Output: 2 verified, 1 errors, pointing at the addition in mid_bad.*

**Predict:** Verus rejects mid_bad. Give a concrete pair lo, hi that satisfies lo <= hi but breaks it, and say what a wrapping add would return.

*Answer:* Take $lo = 2^{63}$ and $hi = 2^{63}+2$. Then $lo + hi = 2^{64}+2$, which does not fit in 64 bits. With wrapping arithmetic it becomes 2, and the function returns 1, far below lo. (Rust panics on overflow in debug builds and wraps in release builds by default.) `lo + (hi - lo) / 2` returns $2^{63}+1$, inside the range, and Verus proves that for all inputs.

Now a function with a loop. `triangle(n)` is a spec function, $0 + 1 + \dots + n$ defined by recursion. `loop_triangle` computes it with a `u32` loop. This example is taken from the Verus guide.

```
use vstd::prelude::*;
verus! {
spec fn triangle(n: nat) -> nat
    decreases n,
{
    if n == 0 { 0 } else { n + triangle((n - 1) as nat) }
}

proof fn triangle_is_monotonic(i: nat, j: nat)
    ensures i <= j ==> triangle(i) <= triangle(j),
    decreases j,
{
    if j > 0 { triangle_is_monotonic(i, (j - 1) as nat); }
}
// fn loop_triangle(...) as traced below
fn main() {}
}
```
*The spec function and an inductive lemma. decreases names a measure that can never go below zero and must strictly shrink at every recursive call, so the recursion cannot go on forever; the lemma is proved by calling itself on j - 1, which is induction.*

A loop is verified separately from its function, using only its **invariant**: facts true before and after every iteration. Verus checks three things: the invariant holds on entry; if it holds and the condition is true, it still holds after the body; and the invariant plus a false condition gives the postcondition. Facts not in the invariant are forgotten inside the loop. This is the inductive-invariant pattern from the inductive-invariants lesson, applied to one loop: entry is the base case, the body is the inductive step.

$$
\{P\}\ \text{init}\ \{I\}, \qquad \{I \wedge c\}\ \text{body}\ \{I\}, \qquad I \wedge \neg c \Rightarrow Q
$$
*Obligations for a loop with condition c, invariant I, precondition P and postcondition Q. A Hoare triple (Tony Hoare, 1969), P in braces, then S, then Q in braces, means: if P holds before S runs, Q holds after. Read: init makes I true; body keeps I while c is true; I with c false gives Q.*

**Animation: What Verus proves about loop_triangle, shown at n = 4**
1. Verus never runs this. It proves the checks for an arbitrary n; here we show them holding for n = 4. The precondition says triangle(4) = 10 fits in u32.
2. Entry check: with idx = 0 and sum = 0, idx <= n holds and sum == triangle(0) = 0. The invariant is established before the first iteration.
3. Iteration 1: idx becomes 1. The assert needs the lemma: triangle(1) <= triangle(4), so sum + idx fits. Then sum = 1 = triangle(1): the invariant is preserved.
4. Iteration 2: sum = 1 + 2 = 3 = triangle(2). The decreases measure n - idx dropped from 3 to 2, which proves the loop terminates.
5. Iteration 3: sum = 6 = triangle(3).
6. Iteration 4: sum = 10 = triangle(4), idx = 4. idx <= n still holds, with equality.
7. Exit: the condition idx < n is false and the invariant gives idx <= n, so idx == n. Then sum == triangle(idx) becomes sum == triangle(n): the ensures clause.

> **warn:** Writing the invariant as `idx < n` looks natural but is wrong twice. Verus reports "invariant not satisfied before loop" (n can be 0) and "invariant not satisfied at end of loop body" (the last iteration makes idx == n).

Functions compose the same way. At a call site Verus checks the callee's `requires` and then assumes its `ensures`, without looking at the body. That modularity keeps each query small. The flip side: `assume(expr)` makes Z3 accept a fact without proof, and `assume(false)` proves anything, so a finished proof should contain none.

**Quiz:** You delete the invariant line `triangle(n as nat) <= u32::MAX`, since the function's requires already says it. What does Verus report?
A. The assert sum + idx <= u32::MAX fails, because the loop no longer knows the bound
B. Nothing changes; loops inherit the function's preconditions
C. A termination error on the decreases clause
D. A borrow-checker error

*Answer:* A. The assert sum + idx <= u32::MAX fails, because the loop no longer knows the bound. By default Verus verifies a loop in isolation, knowing only its invariant, so the precondition is forgotten inside the loop. Running it gives "assertion failed" (4 verified, 1 errors). The attribute #[verifier::loop_isolation(false)] opts out.

**Quiz:** Which statement about Verus ghost code is true?
A. Spec functions can use u32 overflow semantics to match the code
B. Proof functions run at startup to check the lemmas
C. Spec and proof code are erased before compilation, so they add no run-time cost
D. Exec code may call spec functions to compute values at run time

*Answer:* C. Spec and proof code are erased before compilation, so they add no run-time cost. Ghost code exists only for verification. Spec functions use mathematical int and nat, proof functions are checked statically, and exec code cannot call either to compute run-time values.

## Lesson 9: Verus on real data: views, quantifiers, triggers and failed proofs

The last lesson proved facts about single integers. Systems code works on collections: buffers, logs, sorted indexes. Take a `Vec<u64>` holding 0, 10, 20, 30, 40. To say anything about it in a spec, Verus gives every such type a mathematical **view**: `v@` is a `Seq<u64>`, a spec-level sequence with a length and indexing, but no capacity, no allocation and no overflow. Specs talk about the view; exec code works on the Vec. (Inside specs Verus also lets you write `v[i]` for `v@[i]`.)

```
use vstd::prelude::*;
verus! {
spec fn sorted(s: Seq<u64>) -> bool {
    forall|i: int, j: int| 0 <= i <= j < s.len() ==> s[i] <= s[j]
}
fn test() {
    let mut v: Vec<u64> = Vec::new();
    v.push(0); v.push(10); v.push(20); v.push(30); v.push(40);
    assert(v@ =~= seq![0, 10, 20, 30, 40]);
    assert(v@.len() == 5 && v@[3] == 30);
    assert(sorted(v@));
}
fn main() {}
}
```
*Checked with Verus: "2 verified, 0 errors". =~= is extensional equality: same length and same element at every index. sorted is a spec function using forall over pairs of indices.*

`sorted` uses a **quantifier**. `forall|i: int| P(i)` is an infinite and: P(0) and P(1) and P(-1) and so on; `exists` is an infinite or. Deciding formulas that mix quantifiers, functions and arithmetic is impossible in general, so Z3 does not try every i. It uses **triggers** (also called patterns): a trigger is an expression in the quantifier, and Z3 instantiates the forall only for values where a matching expression already appears in the proof. The Verus guide's example shows the effect.

**Animation: Same fact, different trigger, different verdict**
1. The precondition says every element is even, with trigger is_even(s[i]). Z3 will use it only for an i where the term is_even(s[i]) occurs.
2. The assert mentions s[3] but never is_even(s[3]). No term matches the trigger, the forall is never instantiated, and the assert fails although it is true.
3. Fix 1: assert is_even(s[3]) first. That term matches, Z3 instantiates i = 3, and the next line follows.
4. Fix 2: move the trigger to s[i], which matches the s[3] inside the assert. Result for the file: 3 verified, 1 errors (only the first function fails).

Now a real function. The guide's binary search takes a sorted `Vec<u64>` and a key k known to be present, and returns its index. Both facts are quantified preconditions: sortedness as a forall over pairs (i, j), and presence as an exists. The loop keeps the answer inside the window from i1 to i2, written as an exists in the invariant. The midpoint uses the overflow-safe form from the last lesson.

**Animation: binary_search on 0, 10, 20, 30, 40 with k = 30**
1. Preconditions: sorted, and some index holds k. The caller must prove the exists; for k = 30 the witness is index 3.
2. Entry: i1 = 0, i2 = 4. The invariant holds: 4 < 5, and the witness 3 lies in the window 0 to 4.
3. Iteration 1: ix = 0 + (4 - 0) / 2 = 2. v[2] = 20 < 30, so i1 = 3. The witness 3 is still in the window 3 to 4.
4. Iteration 2: ix = 3 + (4 - 3) / 2 = 3. v[3] = 30 is not < 30, so i2 = 3. The decreases measure i2 - i1 fell from 4 to 1 to 0.
5. Exit: i1 == i2, so the only index in the window is 3 and the exists gives k == v[3]. Verus proves this for every sorted vector and every present key: 3 verified, 0 errors.

Notice that the binary search's quantifiers carry no `#[trigger]`. When none is written, Verus chooses triggers itself (`verus --triggers` lists them). For sortedness it picks one trigger made of two terms, v[i] and v[j], so the forall fires for a pair of indices only when both elements appear in the proof.

How does Z3 prove that the window still contains k after `i1 = ix + 1`? The guide walks through it. The old invariant's exists gives a witness index w with v[w] == k. The terms v[w] and v[ix] together match that two-term trigger, so Z3 instantiates i = w, j = ix and learns: if w <= ix then v[w] <= v[ix], that is k <= v[ix]. But the branch condition says v[ix] < k, so w <= ix is false, hence ix < w and w stays inside the new window. The proof needed no hand-written step because the triggers produced exactly the instance it needed.

**Predict:** Sortedness is often written for neighbors only: `forall|i: int| 0 <= i < v.len() - 1 ==> #[trigger] v[i] <= v[i + 1]`. Mathematically it is equivalent. What happens if you use it in both the requires and the loop invariant?

*Answer:* Verification of the loop fails:

```
error: while loop: resource limit (rlimit) exceeded
13 |     while i1 != i2
```

Two problems. The trigger v[i] matches the v[i + 1] the instance itself creates, which matches again: a **matching loop** that keeps Z3 busy until its resource limit. And even without the loop, getting from w to ix needs a chain of neighbor steps of unknown length, which is a proof by induction. The pairs form lets one instance relate any two indices.

```
// off-by-one: else branch writes i2 = ix - 1
error: invariant not satisfied at end of loop body
16 |             exists|i: int| i1 <= i <= i2 && k == v[i],
error: possible arithmetic underflow/overflow
24 |             i2 = ix - 1;

// caller deletes assert(v[3] == 30) before the call
error: precondition not satisfied
 6 |         exists|i: int| 0 <= i < v.len() && k == v[i],
   |         -------------------------------------------- failed precondition
37 |     let r = binary_search(&v, 30);
```
*Real Verus output for two more mistakes, abridged. Each error names the clause that failed and the line where it was needed. The caller's assert is what creates the term v[3] that lets Z3 pick the witness for the exists.*

A practical way to debug a failing proof is to **localize** it. Add `assert(...)` statements for the intermediate facts you believe hold, from the top down. The first assert that fails marks the step Z3 cannot make; the asserts before it now act as extra facts for what follows. Then supply what is missing: a term that fires a trigger, a better trigger, a lemma call, or a different definition. The guide's advice for a long manual proof is to step back and restructure the definitions, as with the pairs form of sortedness, rather than push the automation by hand.

Some failures are about arithmetic, not quantifiers. Z3 handles *linear* integer arithmetic well (adding, comparing, multiplying by constants), but Verus turns off its *nonlinear* reasoning by default because it is unpredictable, so even x * y <= 100 from x, y <= 10 fails. Bitwise operators such as & are treated as unknown functions. Two specialized modes fix this: `by(nonlinear_arith)` and `by(bit_vector)`. Each runs a separate Z3 query that sees no surrounding facts, so you pass the needed facts in a `requires` on the assert.

```
use vstd::prelude::*;
verus! {
proof fn no_hint(x: u32, y: u32)
    requires x <= 10, y <= 10,
{
    assert(x * y <= 100);
}
proof fn with_hint(x: u32, y: u32)
    requires x <= 10, y <= 10,
{
    assert(x * y <= 100) by (nonlinear_arith)
        requires x <= 10, y <= 10;
}
fn bits(b: u32) {
    assert(b & 7 == b % 8) by (bit_vector);
}
fn bits_default(b: u32) {
    assert(b & 7 == b % 8);
}
fn main() {}
}

// verification results:: 5 verified, 2 errors
// error: assertion failed   nl.rs:6   assert(x * y <= 100);
// error: assertion failed   nl.rs:18  assert(b & 7 == b % 8);
```
*Checked with Verus. The two plain asserts fail; the same facts with by(nonlinear_arith) and by(bit_vector) verify.*

> **warn:** A failing assert does not mean the fact is false. With quantifiers it often means no trigger fired. Before weakening the spec, check whether the needed term ever appears in the proof.

> **key:** Write quantified specs so that the terms your proof naturally mentions match the triggers. Relate arbitrary pairs (v[i] <= v[j]) rather than neighbors when the code jumps around, and keep nonlinear or bitwise facts in small by(...) queries.

**Quiz:** A requires clause says `forall|i: int| 0 <= i < s.len() ==> #[trigger] is_even(s[i])`. Which assert verifies with no other help, given s.len() >= 5?
A. assert(s[3] % 2 == 0)
B. assert(s[3] + s[4] == s[4] + s[3] && s[3] % 2 == 0)
C. None; quantifiers in requires are never used
D. assert(is_even(s[3]))

*Answer:* D. assert(is_even(s[3])). Only is_even(s[3]) contains a term matching the trigger is_even(s[_]), so Z3 instantiates i = 3. The other asserts mention s[3] but never is_even(s[3]), so the forall stays unused.

**Quiz:** Inside a function with `requires x <= 10, y <= 10`, you write `assert(x * y <= 100) by(nonlinear_arith);` with no requires on the assert. What does Verus report?
A. Verified, because the function's requires are in scope
B. A syntax error
C. The assert fails, because the nonlinear query does not see the function's requires
D. Verified, because x and y are u32

*Answer:* C. The assert fails, because the nonlinear query does not see the function's requires. by(nonlinear_arith) builds a separate query with only type ranges and the facts passed in its own requires clause. Without x <= 10 and y <= 10 the bound cannot be shown. Adding `requires x <= 10, y <= 10;` to the assert fixes it, as in the code above.

## Lesson 10: Ghost permissions, VerusSync and what a proof trusts

Systems code needs pointers, shared mutable state and concurrency, exactly where Rust's normal ownership rules force `unsafe`. Verus's key idea (Lattuada et al., 2023) is **linear ghost permissions**. A permission is a **tracked** ghost value: erased at compile time like other ghost code, but checked by the borrow checker like a real value, so it cannot be copied. That is what **linear** means here: the permission behaves like a resource that can be moved or borrowed but never duplicated.

The `PPtr<V>` ("permissioned pointer") library is the simplest example. A `PPtr` is just an address. To read through it you must show a `PointsTo<V>` permission for that address; to write you need `&mut` access to it; to free it you must give it up entirely.

**Animation: A ghost permission catching a use-after-free**
1. new allocates a cell holding 5 and returns two things: the pointer p (exec, compiled) and perm (tracked ghost, erased). Its spec says perm.pptr() == p and the contents are Init(5).
2. read requires a shared borrow of a permission for p whose contents are initialized, and ensures the result equals the tracked value. So Verus proves x == 5.
3. into_inner takes the permission by value: it reads the value and frees the memory. After this line perm has been moved, just like a moved Vec.
4. Reading again needs &perm, which no longer exists. The ordinary Rust borrow checker rejects the program before any SMT query runs.

Because permissions are linear, two threads cannot both hold write permission to one cell, and freed memory cannot be touched. This gives separation-logic-style reasoning while Z3 only sees simple values. Separation logic, from John Reynolds and Peter O'Hearn, is a program logic in which each fact owns a separate piece of memory ("p points to 5" and "q points to 7" cover different cells), so changing one cell cannot silently break a fact about another.

For concurrency, the later Verus paper (SOSP 2024) adds **VerusSync**. You write the shared state as a state machine, and each field is **sharded**: split into ghost **tokens**, each owned by one thread at a time like a PointsTo. Each transition becomes a function that takes and returns tokens, so a thread can only change the fields whose tokens it holds.

The [VerusSync tutorial](https://verus-lang.github.io/verus/state_machines/) starts with the course's opening problem done right: two threads each atomically increment a shared counter once, and the main thread must prove that it then reads 2. Each thread gets a ticket; incrementing stamps the ticket.

```
tokenized_state_machine!{ X {
    fields {
        #[sharding(variable)] pub counter: int,
        #[sharding(variable)] pub ticket_a: bool,
        #[sharding(variable)] pub ticket_b: bool,
    }
    init!{ initialize() {
        init counter = 0; init ticket_a = false; init ticket_b = false;
    } }
    transition!{ do_increment_a() {
        require(!pre.ticket_a);             // an unstamped ticket
        update counter = pre.counter + 1;
        update ticket_a = true;             // stamp it
    } }
    // do_increment_b is the same with ticket_b
    readonly!{ finalize() {
        require(pre.ticket_a); require(pre.ticket_b);
        assert(pre.counter == 2);
    } }
    #[invariant]
    pub fn main_inv(&self) -> bool {
        self.counter == (if self.ticket_a { 1 as int } else { 0 })
                      + (if self.ticket_b { 1 as int } else { 0 })
    }
    #[inductive(do_increment_a)]
    fn inc_a_preserves(pre: Self, post: Self) { }
    // plus the same lemma for initialize and do_increment_b
} }
```
*The tutorial's "counting to 2" protocol, condensed. The full file verifies with Verus: 5 verified, 0 errors.*

Verus checks the protocol itself, like an inductive invariant in TLA+. Without `main_inv` it reports "unable to prove assertion safety condition" at `assert(pre.counter == 2)`: nothing rules out a state with both tickets stamped and counter 1. With it, each transition must preserve the invariant; changing do_increment_b to add 2 gives "could not show invariant main_inv on the post state".

From the protocol, Verus generates token types (`X::counter`, `X::ticket_a`, `X::ticket_b`) and exchange functions such as `do_increment_a(&mut counter, &mut ticket_a)`. The executable code ties the counter token to the real `AtomicU32` with an invariant, so every fetch_add must perform a transition with a ticket. Tickets are linear, so none can be used twice.

Case studies in the SOSP paper include a page table, a concurrent memory allocator based on mimalloc (Microsoft's allocator) and a NUMA-aware replication library (on NUMA machines, memory attached to another processor socket is slower to reach). IronKV is the port of IronFleet's Dafny key-value store from the refinement lesson.

**Animation: Verus case studies (SOSP 2024): proof ratio, then code size**
1. Proof-to-code ratio from the paper's Figure 9. Across all case studies: about 31K lines of proof for 6.1K lines of implementation, a ratio of 5.1. The page table (13.3) was the team's first large Verus project.
2. Lines of executable code in each system for scale. IronKV was ported from IronFleet's Dafny version, which needed 8,070 proof lines for 1,923 code lines.

A proof is only as good as what it trusts. The SOSP paper lists Verus's **trusted computing base** (TCB), the parts that must be correct for the proof to mean anything but are not themselves verified: "the top-level specifications, the Verus verifier, the solvers it relies on, and the Rust compiler". Anything you mark trusted joins it, such as a spec for an external crate or for an OS call: the verified allocator relies on 245 lines of trusted spec for mmap and thread utilities. A wrong top-level spec gives a valid proof of the wrong thing. A tool is **sound** if everything it accepts is actually true; soundness of Verus and Z3 is part of what you trust.

**Animation: Size of TLA+ and PlusCal specs at AWS (CACM 2015)**
1. Spec sizes excluding comments. S3 is AWS's object store and EBS (Elastic Block Store) its network disks for virtual machines. The designs are huge systems, but each spec is a few hundred lines because it keeps only the algorithm.
2. Results: S3 network algorithm 2 bugs, then more in proposed optimizations, redistribution 1 bug plus one in the first fix, DynamoDB 3 bugs (traces up to 35 steps), EBS 3 bugs, the replication spec 1 bug. The lock-free spec found none: liveness was not checked.

How the pieces fit in practice:

- **Model checking a design (TLA+ and TLC)**: cheap relative to its payoff. AWS engineers from entry level to principal learned it in 2 to 3 weeks and got useful results. It covers designs, not code, and only bounded instances.
- **Proving a design (TLAPS)**: removes the bound, mostly used for safety properties, but you write the proof steps yourself.
- **Proving code (Verus)**: covers the actual Rust implementation for all inputs, at several lines of proof per line of code.
- **Testing**: still needed, for performance, for the environment, and to check that the specs match reality. The final lesson turns that last check into a method (trace validation) and maps the other tools.

AWS also notes it knows no feasible way to model sustained emergent slowdowns such as retry storms (clients retry timed-out requests, the extra load causes more timeouts and more retries), so these need other techniques, such as load testing.

> **key:** Verification moves trust from "we tested enough" to "the spec says the right thing". Spend your review effort on the spec: the invariants, the environment actions you modeled, and every assumption or trusted function.

**Quiz:** A Verus project verifies cleanly, yet in production the service corrupts data. Which explanation is NOT possible if Verus, Z3 and the Rust compiler are all correct and no unverified code touches this memory?
A. The top-level ensures clause did not state the property that matters
B. The verified exec function returned a value violating its ensures clause on some input
C. A trusted spec of an external crate was wrong
D. The code contains assume(...) that is false

*Answer:* B. The verified exec function returned a value violating its ensures clause on some input. If the tools and the compiler are correct and nothing false is assumed, every verified function satisfies its ensures on every input. Failures come from what was assumed or trusted, or from specs that say the wrong thing. A miscompilation or unverified unsafe code could still break it; that is why the compiler is in the trusted base.

**Quiz:** Your team is designing a new lease-based leader handoff for a replicated store and has two weeks. Where should formal effort go first?
A. A TLA+ spec of the handoff protocol with crashes and message loss, model checked with 3 nodes
B. Verus proofs of every Rust function in the storage engine
C. TLAPS proofs of liveness
D. Nothing formal; add more integration tests

*Answer:* A. A TLA+ spec of the handoff protocol with crashes and message loss, model checked with 3 nodes. Design bugs in protocols are the cheapest to find with a model checker, and a wrong design makes correct code pointless. AWS's experience: specs of a few hundred lines found bugs in weeks. Code proofs cost several proof lines per code line, and TLAPS liveness proofs need hand-written fairness and temporal reasoning, far more effort than a model check.

## Lesson 11: Connecting specs to running code, and the wider tool map

A TLA+ spec that TLC has checked says nothing about a Java or C++ program written later from it. The two drift: someone adds an optimization, someone else misreads the spec. A full refinement proof down to code would close the gap, but the authors of the trace validation paper call proving such a chain "a daunting task", partly because ordinary languages do not mark which groups of statements execute as one atomic step.

**Trace validation** ([Cirstea, Kuppe, Loillier and Merz, 2024](https://arxiv.org/abs/2404.16075)) is the cheap middle road: instrument the program to log events and variable updates while it runs (tests, fuzzing, staging), then let TLC check that the log is a possible behavior of the spec.

**Animation: Trace validation: TLC searches for the log inside the spec**
1. The program logs each step it takes, such as {"event": "RMPrepare"} with a logical clock value, and optionally the variables it changed. Logs from all nodes are merged into one ordered trace.
2. A trace spec extends the real spec. Its next-state relation allows step i only if it is a Next step of the spec that matches log line i. Unlogged variables are left free, and TLC fills them in.
3. TLC searches for one path through the spec's state space that matches the whole log. Found: the run is a behavior of the spec.
4. Not found: TLC reports how far it got. Either the code has a bug, the spec is too strict, or the logging point does not match the spec's atomic steps.

Two details make this practical. First, the check is that the trace and the spec share *some* behavior, so you may log only a few variables and let TLC fill in the rest. Less logging means a larger search, and too little can even let a wrong run through, because TLC may invent values the real run never had. Second, implementation steps need not match spec steps one for one. A retransmitted Prepared message is a stuttering step of TwoPhase (the message is already in `msgs`), so the code should log no RMPrepare action for it. When the code merges two spec actions into one, the trace spec can use TLA+ action composition, which TLC recently gained support for.

In every case study (two-phase commit, a key-value store, a termination detection algorithm, two Raft implementations and CCF), trace validation found executions the spec could not match. The authors also report that the counting shortcut from the messages lesson is reliably detected this way.

The largest case is Microsoft's **Confidential Consortium Framework** (CCF), which runs Azure Confidential Ledger. Its consensus protocol started from Raft but had changed enough to be an unproven algorithm. The team calls their method **smart casual verification** ([Howard et al., 2024](https://arxiv.org/abs/2406.17455)): a TLA+ spec checked by TLC (exhaustively and by random simulation), tied to the C++ code by trace validation in continuous integration, with counterexamples turned into ordinary tests. They report six subtle bugs (five safety, one liveness) found before they reached production.

**Animation: One CCF bug, from discrepancy to failing test**
1. Trace validation flags a mismatch: the spec kept a leader's matchIndex unchanged after a negative append reply (AE-NACK), but the implementation let it decrease, an aggressive version of an optimization from the Raft paper.
2. The team changes one line of the spec to match the code. Random simulation then finds a 34-state counterexample that breaks one of the spec's main correctness properties.
3. The trace becomes a 150-line functional test, which confirms that the real implementation could wrongly advance its commit index. The bug is fixed before reaching users.

> **warn:** Trace validation is testing, not proof: it checks only the runs you logged, and its verdict depends on choosing the right points in the code to log each atomic step. The paper says plainly that it does not provide formal correctness guarantees. Its strength is that it keeps a spec honest at the cost of logging.

Beyond TLA+ and Verus, four tools come up constantly:

- **Kani** ([docs](https://model-checking.github.io/kani/)) model checks Rust code itself. You write a *proof harness*, like a test where `kani::any()` stands for every possible value, and Kani proves assertions, overflow freedom and absence of panics or reports a counterexample. Loops are usually bounded with `#[kani::unwind(n)]`, so results hold up to that bound. Concurrency is not supported.
- **Dafny** ([dafny.org](https://dafny.org/)) is a verification-aware language with requires, ensures and loop invariants checked by an SMT-based verifier, compiled to C#, Java, Go, Python and JavaScript. IronFleet was written in it.
- **P** ([p-org.github.io/P](https://p-org.github.io/P/)) models a design as communicating state machines in a programming-language syntax and systematically explores message and failure interleavings. AWS teams across S3, EBS, DynamoDB, Aurora and EC2 use it.
- **seL4** is a microkernel with a machine-checked functional correctness proof in Isabelle/HOL.

seL4 shows the far end of the scale ([seL4 whitepaper](https://sel4.systems/About/seL4-whitepaper.pdf)). Its 2009 proof showed that the C code of a kernel of about ten thousand lines refines an abstract model; it was 200,000 lines of proof script then and has grown to well over a million lines, maintained as the kernel changes. A further proof shows that the compiled binary is a correct translation of the C. The proofs still rest on three stated assumptions: the hardware behaves as expected, the spec matches expectations, and the theorem prover is correct.

**Animation: What each tool checks, and how far**
1. Left: tools for designs. TLC, Apalache and the P checker explore every interleaving of a small model automatically.
2. Below them, TLAPS proves a design for all sizes, with hand-written proof steps.
3. Right: tools for code. Kani checks real Rust automatically up to loop bounds. Verus, Dafny and Isabelle prove code for all inputs, at the cost of proof text several times the size of the code.
4. In between, trace validation checks that the code's logged runs are behaviors of the design spec. Simplified layout: real projects combine several of these.

This map leaves out many good tools: Quint, a programmer-friendly syntax for TLA+-style specs; Ivy, for proving protocols; Stateright, a model checker for Rust; Prusti, Creusot and Aeneas, for proofs about Rust code; Lean, Rocq and Isabelle, general proof assistants; and deterministic simulation testing and Jepsen on the testing side. Amazon's 2025 follow-up to its 2015 paper, [Systems Correctness Practices at Amazon Web Services](https://cacm.acm.org/practice/systems-correctness-practices-at-amazon-web-services/) by Brooker and Desai, describes how its teams now combine TLA+, P, deterministic simulation and checking production logs against P specs.

> **key:** Match the tool to the question. Is the design right? Model check it. Must it hold for every size? Prove the design. Does the code do what the design says? Prove refinement, or validate traces. Is this function free of panics and overflow? Model check or prove the code. Each answer covers only what it was asked.

**Quiz:** You maintain a Go service that implements a TLA+ spec of a leader-lease protocol. The spec passes TLC, but you suspect the code has drifted from it. What is the cheapest step that would detect drift?
A. Rewrite the service in Rust and verify it with Verus
B. Prove the spec with TLAPS
C. Log the service's protocol events in integration tests and check the traces against the spec with TLC
D. Increase the model size in TLC

*Answer:* C. Log the service's protocol events in integration tests and check the traces against the spec with TLC. Drift is a code-versus-spec question. Trace validation answers it using tests you already run, as the etcd and CCF projects do. TLAPS and bigger models only say more about the spec; a Verus rewrite would work but costs far more.

**Quiz:** A small Rust function parses a length-prefixed packet using unsafe pointer arithmetic, with inputs up to 64 bytes. You want a counterexample if any input can cause out-of-bounds access, with minimal annotation. Which fits best?
A. TLA+ with TLC
B. P
C. TLAPS
D. Kani with a harness over any 64-byte input

*Answer:* D. Kani with a harness over any 64-byte input. This is a code-level, bounded question about one function: exactly what Kani's harnesses and kani::any() are for, and Kani checks for undefined behavior in unsafe code. TLA+, P and TLAPS work on design models, not on the Rust code.

**Quiz:** Which statement about seL4's verification is accurate?
A. It proves the C code refines an abstract spec and the binary matches the C, assuming correct hardware, a spec that matches expectations and a correct prover
B. It proves that seL4 is correct on any hardware
C. It was checked by testing every system call
D. It covers timing behavior as well as functional behavior

*Answer:* A. It proves the C code refines an abstract spec and the binary matches the C, assuming correct hardware, a spec that matches expectations and a correct prover. The whitepaper lists exactly those three assumptions, and notes that the abstract spec captures everything about the kernel's behavior other than timing. Hardware bugs remain outside the proof.

## Sources

- [Newcombe et al., How Amazon Web Services Uses Formal Methods (CACM 2015)](https://ilyasergey.net/CS6213/_static/01-intro/aws.pdf)
- [Lamport, Specifying Systems (TLA+ book, incl. TLC chapter)](https://lamport.azurewebsites.net/tla/book.html)
- [The TLA+ Home Page (Lamport)](https://lamport.azurewebsites.net/tla/tla.html)
- [tlaplus/tlaplus: TLC model checker and PlusCal translator](https://github.com/tlaplus/tlaplus)
- [TLA+ Proof System (TLAPS)](https://github.com/tlaplus/tlapm)
- [Ongaro, TLA+ specification of Raft (raft.tla)](https://github.com/ongardie/raft.tla)
- [Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)
- [Lattuada et al., Verus: Verifying Rust Programs using Linear Ghost Types](https://arxiv.org/abs/2303.05491)
- [Lattuada et al., Verus: A Practical Foundation for Systems Verification (SOSP 2024)](https://www.andrew.cmu.edu/user/bparno/papers/verus-sys.pdf)
- [Verus tutorial and reference (guide)](https://verus-lang.github.io/verus/guide/)
- [vstd simple_pptr.rs: PPtr and PointsTo source](https://github.com/verus-lang/verus/blob/main/source/vstd/simple_pptr.rs)
- [Verus repository](https://github.com/verus-lang/verus)
- [Lamport, TwoPhase.tla (TCommit.tla and PaxosCommit.tla in the same folder), tlaplus/Examples](https://github.com/tlaplus/Examples/blob/master/specifications/transaction_commit/TwoPhase.tla)
- [Lamport, Using TLC to Check Inductive Invariance (2018)](https://lamport.azurewebsites.net/tla/inductive-invariant.pdf)
- [Apalache manual: running the tool, checking an inductive invariant](https://apalache-mc.org/docs/apalache/running.html)
- [Hillel Wayne, Specification Refinement (2021)](https://www.hillelwayne.com/post/refinement/)
- [Verus guide: forall and triggers](https://verus-lang.github.io/verus/guide/forall.html)
- [VerusSync tutorial: tokenized state machines](https://verus-lang.github.io/verus/state_machines/)
- [Cirstea, Kuppe, Loillier, Merz, Validating Traces of Distributed Programs Against TLA+ Specifications](https://arxiv.org/abs/2404.16075)
- [Howard et al., Smart Casual Verification of the Confidential Consortium Framework](https://arxiv.org/abs/2406.17455)
- [The Kani Rust Verifier](https://model-checking.github.io/kani/)
- [Dafny](https://dafny.org/)
- [P: formal modeling and analysis of distributed systems](https://p-org.github.io/P/)
- [The seL4 whitepaper](https://sel4.systems/About/seL4-whitepaper.pdf)
