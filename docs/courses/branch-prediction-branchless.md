# Branch prediction and branchless code

Why CPUs guess branches, how counters, history, TAGE and perceptrons learn, how indirect jumps and returns are predicted, and when cmov, tables and Eytzinger search beat branches.

Performance · Core · 7 lessons · about 100 minutes · https://devdump.katkode.com/courses/branch-prediction-branchless

Why it matters: Branchless code needs pipeline basics and reading compiler output.

Prerequisites: [How a computer runs a program](https://devdump.katkode.com/courses/study-how-a-computer-runs-a-program.md), [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md)

## What you will learn

- Explain why a pipelined CPU predicts branches and estimate the cost of mispredictions with a CPI model
- Trace a 2-bit counter and a two-level history predictor on a loop branch and predict which patterns they learn
- Describe how gshare, TAGE and perceptron predictors use global history, and why random branches stay unpredictable
- Explain how indirect calls, switch dispatch and returns are predicted, and why sorting objects by type helps
- Rewrite a branch with cmov, a mask or a lookup table, and read compiler output to see whether it already did
- Steer if-conversion with builtins and flags, then verify the result with timings and branch-miss counts
- Decide between branchy, branchless and prefetching code using accuracy, dependency chains and cache size

## Lesson 1: Why a pipelined CPU has to guess at every branch

From the prerequisite course you know the pipeline story. A **conditional branch** (an `if`, a loop condition, a short-circuit `&&`) only learns its direction several stages after Fetch, so the CPU **predicts** the direction and keeps fetching and executing down the guessed path (*speculative execution*); on a wrong guess, a **misprediction**, it flushes that work and restarts on the right path.

This course is about the predictor itself: how it guesses, what a wrong guess costs on average, which kinds of branches it can and cannot learn, and how software can avoid needing a guess at all.

> **key:** A correctly predicted branch is nearly free. A mispredicted one costs about as many cycles as the pipeline is deep. Agner Fog, whose optimization manuals measure these costs on real chips, gives roughly 0 to 2 cycles for a predicted branch and about 15 to 25 cycles for a misprediction on modern x86 cores.

Prediction actually has two parts. The **direction** (taken or not taken) is the hard part and the subject of most of this course. The **target** (where a taken branch goes) is cached in a *branch target buffer* (BTB) keyed by the branch's address, so fetch can redirect before the branch is even decoded. Lesson 4 returns to targets, for branches that can go to many places.

How much does accuracy matter? Use a cartoon model from Dan Luu's talk: 20 percent of instructions are branches, everything else takes 1 cycle, a correctly predicted branch takes 1 cycle and a miss takes 20. Build the average term by term. Call the fraction of branches $f$ and the accuracy $a$. The non-branch share, $1-f$, costs 1 cycle each. Of the branch share $f$, a part $a$ is predicted right and costs 1 cycle, and the rest, $1-a$, pays the penalty $P$. Adding the pieces gives the average cycles per instruction (CPI):

$$
\text{CPI} = (1-f)\cdot 1 + f\,\big(a\cdot 1 + (1-a)\,P\big)
$$
*f = fraction of branches (0.2), a = prediction accuracy, P = cycles for a mispredicted or unpredicted branch (20).*

**Predict:** With no prediction at all (every branch pays 20 cycles), what is the CPI in this model? And what is it at 90 percent accuracy?

*Answer:* No prediction: $0.8 + 0.2 \cdot 20 = 4.8$ cycles per instruction, nearly 5x slower than the ideal 1.0.

At 90 percent: $0.8 + 0.2(0.9 + 0.1 \cdot 20) = 1.38$. Even 90 percent accuracy leaves 38 percent overhead, which is why designers chase the last few percent: 97 percent gives 1.114, 99 percent gives 1.038.

**Animation: Average CPI vs prediction accuracy**
1. Dan Luu's cartoon numbers: f = 0.2, P = 20. Going from 70 to 90 percent accuracy cuts CPI from 2.14 to 1.38.
2. A deeper pipeline (P = 30) makes every miss costlier, so the same accuracy hurts more. Deep pipelines and good predictors evolved together.
3. Simplified: real cores issue several instructions per cycle, so a 20-cycle flush throws away even more potential work than this 1-instruction-per-cycle model shows.

> **warn:** Speculation is not a correctness risk for your program: wrong-path results never reach registers or memory. It is only a time cost. (It can leak information through caches, which is the Spectre family of attacks; lesson 7 touches on that.)

**Quiz:** A pipeline resolves its branches at the end of Execute, two stages after Fetch. If a redesign moves branch resolution one stage later, what happens?
A. Correct predictions get slower too
B. The misprediction penalty grows by about 1 cycle
C. Nothing changes, since the flush is instantaneous
D. The BTB has to get bigger

*Answer:* B. The misprediction penalty grows by about 1 cycle. The penalty is the number of cycles of wrong-path work that must be discarded and refilled, which is roughly the distance from Fetch to the stage where the branch resolves. Correct predictions still flow without bubbles.

**Quiz:** A loop runs 1000 iterations and its loop-condition branch is mispredicted only on the final exit. Roughly what fraction of the loop's branches cost the penalty?
A. About 50 percent
B. About 10 percent
C. About 0.1 percent
D. None, loop branches are never predicted

*Answer:* C. About 0.1 percent. One miss in 1000 executions is 0.1 percent. Agner Fog notes exactly this: a loop with a high repeat count is mispredicted only when it exits, which is a negligible cost.

## Lesson 2: Counters and history: how a predictor learns a pattern

A *static* predictor uses a fixed rule, such as backward taken, forward not taken: loops jump backward and are usually taken. Modern cores rely on *dynamic* predictors that learn from what each branch actually did.

The simplest dynamic scheme keeps one bit per branch, in a table indexed by low bits of the branch address: predict whatever happened last time. Its flaw shows up on every loop: the exit is missed, and then the next run's first iteration is missed too, because the bit now says not taken.

The classic fix is a **2-bit saturating counter** per table entry, with 4 states: strongly not taken (SN, 0), weakly not taken (WN, 1), weakly taken (WT, 2), strongly taken (ST, 3). Taken moves the counter up one step, not taken moves it down, and it saturates at 0 and 3: it stays there instead of wrapping around. States 2 and 3 predict taken. A branch must deviate twice before the prediction flips. In the traces below, T means taken and N means not taken.

**Animation: A 2-bit counter on a 4-iteration loop branch**
1. The loop-back branch of a 4-iteration loop goes T, T, T, then N (exit). The counter starts in strongly taken (ST), so it predicts T. Correct.
2. Three taken branches in a row: the counter is already saturated at ST and stays there. Three correct predictions.
3. The exit (N) arrives while the counter says ST: one misprediction. The counter only drops one step, to weakly taken (WT).
4. Next time the loop runs, WT still predicts T, which is right. A 1-bit predictor would have flipped to N here and missed twice per loop run.
5. Steady state: exactly 1 miss per 4 branches (75 percent accuracy). The counter can learn a bias but not the fact that every 4th outcome is N.

> **warn:** A 2-bit counter can be fooled by alternation. For a branch that goes T, N, T, N, a counter starting at WN bounces between WN and WT and is wrong every single time (100 percent misses in our simulation). From the other start states it gets 50 percent. Agner Fog's manual describes this same worst case.

To learn *patterns*, Yeh and Patt's **two-level adaptive predictor** adds a second level. Level 1 is a *history register*: the last $n$ outcomes of the branch as $n$ bits. Level 2 is a *pattern history table* of $2^n$ two-bit counters, one per possible history. The history picks which counter predicts. Each counter then learns *what follows that particular history*.

**Animation: Two-level predictor: 3 history bits pick a counter**
1. Same TTTN loop branch. The last 3 outcomes (1 = taken) form an index into 8 two-bit counters, all starting at 1 (weakly not taken). History 000 is warm-up noise.
2. History 111 (three takens) is the moment before the exit. Counter 7 predicts N because it started at 1, and the actual is N: correct, and it moves to 0.
3. Second loop run: history 011 uses counter 3, which was trained once and now reads 2 (taken). It predicts T. Correct.
4. History 111 again: counter 7 reads 0 and predicts N. The exit is now predicted, which a single counter could never do.
5. From the third run on, the 4 histories 110, 101, 011, 111 each map to their own counter: 0 misses per period. Total warm-up cost was 5 misses.

Agner Fog states the general rule for an $n$-bit history: any repeating pattern with period $n+1$ or less is predicted perfectly after a short warm-up. The period is the length of the repeating unit: TTTN repeats every 4 outcomes, so its period is 4. Why $n+1$? Any $n$ consecutive outcomes of a period-$(n+1)$ pattern are one full period with exactly one outcome missing, the next one. Every full period holds the same number of T outcomes, so counting the Ts in the window tells you whether the missing one is T or N. So the history determines the next outcome, and its counter learns it. Our TTTN loop has period 4, so $n = 3$ works. With $n = 2$ the history TT is followed sometimes by T and sometimes by N, and our simulation shows 2 misses per period, worse than the plain counter.

**Predict:** A loop always runs exactly 8 iterations, so its branch pattern is TTTTTTTN repeating. How many history bits does a per-branch two-level predictor need to predict it perfectly?

*Answer:* Period 8, so by the $n+1$ rule $n = 7$ bits is enough: then the 7 bits before each outcome are different for every position, and only TTTTTTT is followed by N.

That is why real cores use long histories and, in some designs, dedicated *loop predictors* (a small unit that counts a loop branch's iterations and predicts the exit when the count reaches the trip count it saw before): Agner reports that AMD's Zen 3 and 4 cores predict loops with a repeat count of up to 64 very well, and Zen 5 up to 128.

History cannot help with data that is truly random. If a branch is taken with independent probability $p$, the best any predictor can do is always guess the more common side, missing a fraction $\min(p, 1-p)$ of the time. Real pattern-hunting predictors do slightly worse, because they keep chasing patterns that are not there:

**Animation: Random branches: no history can beat the bias**
1. Points: Agner Fog's measured misprediction rates for a truly random branch. The line is the best any predictor can do: always guess the common side. A 50/50 random branch is missed half the time.

> **key:** Predictors learn *regularity*: biased branches, periodic patterns, and (next lesson) correlations with other branches. A branch on random data with a 50/50 split is mispredicted about half the time on every CPU, no matter how clever the predictor.

**Quiz:** A branch goes N, N, T repeating forever. Which predictor gets it right after warm-up?
A. A 2-bit counter, because it is biased toward N
B. A 1-bit last-outcome predictor
C. None, period-3 patterns are unpredictable
D. A two-level predictor with 2 bits of the branch's own history

*Answer:* D. A two-level predictor with 2 bits of the branch's own history. Period 3 is at most n + 1 with n = 2, and the three 2-bit histories NN, NT, TN are all different, so each gets its own counter. The 2-bit counter only learns the N bias and misses every T (33 percent misses).

**Quiz:** Your hot loop has `if (x[i] > threshold)` where x is random noise and the condition is true 50 percent of the time. A teammate suggests buying a CPU with a better branch predictor. Expected effect on this branch?
A. Big win, newer predictors use longer history
B. Small win, perceptrons can learn noise
C. About nothing, it will still miss about 50 percent of the time
D. It gets worse, longer history adds noise

*Answer:* C. About nothing, it will still miss about 50 percent of the time. With independent 50/50 outcomes there is no pattern to learn. Agner's measurements for a random 50/50 branch give a 0.500 misprediction rate. Removing the branch (lesson 5) is the fix, not a better predictor.

## Lesson 3: Global history, gshare, TAGE and perceptron predictors

Branches are often correlated with *other* branches. In the snippet below, suppose x and y are never negative. If either of the first two branches finds its value already at 0, the third test cannot pass. A per-branch history never sees that; a **global history** register, which shifts in the outcome of every branch the core executes, does.

```
if (x > 0) x -= 1;
if (y > 0) y -= 1;
if (x * y > 0) foo();   // outcome depends on the two branches above
```
*Correlated branches (example from Dan Luu's talk).*

With a single global history register, the pattern table is shared by all branches. The question is how to build the index. Using only history makes unrelated branches collide; concatenating a few address bits with a few history bits wastes bits: a 4-bit index split 2 and 2 sees only 2 bits of each. The branch address is the value of the program counter (PC), the register holding the address of the instruction being fetched, so we call its low bits the PC bits. McFarling's **gshare** XORs the branch address with the global history so both can use all the index bits. The g stands for global history; share means the address and the history share the same index bits.

**Animation: gshare: XOR the branch address with global history**
1. Branch at an address ending in 1010. The global history register holds the last 4 outcomes of all branches: 0110 (1 = taken).
2. gshare XORs them bit by bit: 1010 XOR 0110 = 1100, counter 12. All 4 history bits and all 4 address bits influence the index.
3. Same branch, different history (1001): 1010 XOR 1001 = 0011, counter 3. One branch gets a separate counter for each recent path, so it can learn path-dependent behavior.
4. A different branch at 1100 with history 0000 also lands on 1100 = 12. That is aliasing: two unrelated situations share one counter and can fight over it.

Real programs have branches that need only a couple of history bits and a few that need hundreds. One long history for everyone makes the table huge and slow to train. Seznec and Michaud's **TAGE** (TAgged GEometric history length) predictor keeps several tables, each indexed by a different history length forming a geometric series: each length is a fixed multiple of the previous one, so a handful of tables covers both a few bits and over a hundred. *Tagged* means every entry also stores a tag, a few bits computed from the PC and the history, which is checked on lookup so an entry is only used by the branch and history that wrote it. The tag is *partial* (only some bits) to save space, so a rare false match is tolerated. The lengths follow:

$$
L(i) = \left\lfloor \alpha^{\,i-1} L(1) + 0.5 \right\rfloor
$$
*Each length is alpha times the previous one; adding 0.5 and taking the floor rounds to the nearest whole number. With alpha = 2 and L(1) = 2, an 8-component TAGE uses history lengths 0 (the base table), 2, 4, 8, 16, 32, 64, 128.*

**Animation: TAGE: the longest matching history wins**
1. Each tagged table Ti is indexed by a hash of the PC and the most recent L(i) history bits, with lengths growing geometrically. T0 is a plain PC-indexed 2-bit counter table.
2. Every entry stores a partial tag. An entry only counts if its tag matches this branch and history. Here T2 and T4 hit, T1 and T3 miss.
3. The hit with the longest history, T4, is the provider and its 3-bit counter gives the prediction. T2 is the alternate prediction (altpred) if T4 had missed.
4. On a misprediction by T4, TAGE allocates an entry in a longer table if one exists, so branches that need more history get it. Most branches stay in short tables.

The TAGE paper's rules, in short: tagged entries hold a 3-bit prediction counter, a partial tag and a 2-bit *useful* counter. Prediction comes from the hitting table with the longest history (the *provider*), or from the base table if nothing hits. After a misprediction the predictor tries to allocate a new entry in a longer-history table, preferring entries whose useful counter is zero. The useful counter goes up when the entry's prediction was right and the alternate prediction from a shorter history would have been wrong, and down in the opposite case, so 0 marks an entry that has not earned its place and is safe to replace; TAGE also resets the useful counters periodically, so entries that stopped being useful become replaceable again.

A different idea came from Jiménez and Lin: replace counters with a **perceptron**, the simplest neural network: it multiplies each input by a weight, adds the products, and answers yes when the sum is at least zero. Each branch gets a vector of small signed integer weights. History bits are encoded as $x_i = +1$ (taken) or $-1$ (not taken), with $x_0 = 1$ as a bias input. The output $y$ is the bias weight $w_0$ plus the sum, over every history bit, of $x_i$ times $w_i$, and the branch is predicted taken when $y$ is 0 or more:

$$
y = w_0 + \sum_{i=1}^{n} x_i w_i, \qquad \text{predict taken if } y \ge 0
$$
*Training: if the prediction was wrong, or |y| is at most the threshold theta, set w_i to w_i + t x_i for every i, where t = +1 if taken, -1 if not.*

Read the training rule bit by bit: when history bit $i$ agreed with the outcome, $t x_i = +1$ and $w_i$ grows; when it disagreed, $w_i$ shrinks. So a weight's size measures how strongly that bit correlates with this branch, and its sign says in which direction. The threshold $\theta$ decides when enough training has been done: once the output's magnitude is above it, a correct prediction no longer changes the weights. Storage grows linearly with history length (one weight per bit) instead of exponentially ($2^n$ counters), so perceptrons can use long histories. The paper found by experiment that the best threshold was $\theta = \lfloor 1.93h + 14 \rfloor$ for history length $h$. Watch one learn, with $h = 4$: $1.93 \times 4 + 14 = 21.72$, rounded down, so $\theta = 21$:

**Animation: A perceptron learns which history bit matters**
1. Branch B copies branch A, which ran 2 branches earlier (x2). Other history bits are random. All 5 weights start at 0.
2. Each training step adds t times x to every weight (t, x are +1 or -1). Early on, the random bits push weights up and down by 1.
3. Only x2 agrees with the outcome every time, so w2 climbs steadily while the others random-walk around 0.
4. After 100 executions w2 = 26 and the rest are 0. Then the output magnitude 26 is above the threshold 21, so training stops. Only 2 of the first 300 predictions were wrong.

> **warn:** A perceptron can only learn *linearly separable* functions of history: those where one weighted sum with a cutoff, a single straight line or flat plane through the space of histories, separates taken from not-taken histories. A branch that is taken when exactly one of two earlier branches was taken (an XOR) cannot be learned perfectly, while a table of counters indexed by history can learn any function given enough entries. That is why the paper also evaluated a gshare plus perceptron hybrid.

What do shipping CPUs use? Vendors rarely document it. Agner Fog reports that AMD's Zen 1 to 4 cores (its designs from 2017 to 2022) use perceptron-based prediction (AMD's own Zen 2 disclosure adds a TAGE predictor as a second level behind the perceptron), with Zen 5 not documented in detail, and that Intel's design since Haswell (its 2013 core generation) is undocumented, with reverse engineering pointing to several tables of global and local histories. Dan Luu notes that Haswell has been argued to use a TAGE variant. The safe takeaway: modern predictors combine long global history, multiple tables and special cases such as loop predictors.

**Quiz:** In TAGE, tables T1 and T3 hit and T2 and T4 miss for some branch. Which entry provides the prediction?
A. T0, the base predictor, because not all tables hit
B. T1, because shorter histories train faster
C. T3, the hit with the longest history
D. A majority vote of T1 and T3

*Answer:* C. T3, the hit with the longest history. TAGE uses the hitting tagged component with the longest history as the provider. The next longest hit (T1 here) is the alternate prediction. T0 is used only when no tagged table hits.

**Quiz:** Why does gshare XOR the address and history instead of just using the history bits as the index?
A. Using only history would make every branch with the same recent history share one counter
B. XOR is faster to compute than concatenation
C. XOR removes the need for 2-bit counters
D. It lets the predictor guess branch targets

*Answer:* A. Using only history would make every branch with the same recent history share one counter. With history alone, all branches that just saw the same outcomes collide on one counter. Mixing in address bits spreads different branches across the table while still letting every history bit affect the index.

**Quiz:** A perceptron with weights w0 = 0, w1 = 0, w2 = 26, w3 = 0, w4 = 0 sees history x1..x4 = +1, -1, +1, +1. What does it predict?
A. Taken, y = 26
B. Not taken, y = -26
C. Taken, y = 0
D. Not taken, y = -2

*Answer:* B. Not taken, y = -26. y = w0 + sum of x_i w_i = 0 + 26 times x2 = 26 times -1 = -26 < 0, so it predicts not taken. It has learned to copy the branch 2 positions back in history.

## Lesson 4: Indirect branches and returns: switch, virtual calls and interpreters

Every branch so far had two possible directions. Now look at this loop: each shape carries a function pointer, so the single call instruction in the loop jumps to `circle`, `square`, `rect` or `triangle` depending on the data. That is an **indirect branch**: its target comes from a register or memory instead of being written into the instruction. The question is no longer *whether* it jumps but *where*.

Agner Fog lists the three everyday C and C++ sources: a `switch` compiled to a jump table (an array of code addresses indexed by the case value), a call through a function pointer, and a virtual function call.

```
typedef struct Shape { long (*area)(const struct Shape *); long w, h; } Shape;

long total = 0;
for (long i = 0; i < n; i++)
    total += shapes[i].area(&shapes[i]);   /* one indirect call site, many targets */
```
*The loop we will time. The compiler emits one indirect call (blr x8 on arm64) for every shape.*

Lesson 1 met the branch target buffer, which caches where a branch went. Agner Fog describes two generations of indirect prediction. Older processors keep one BTB entry per indirect jump, so it is always predicted to go where it went last time. Newer ones allocate a new BTB entry for every new target and use branch history to choose among them: the two-level idea of lesson 2, with targets in place of taken or not taken.

**Animation: One call site, two ways to guess its target**
1. Shapes alternate circle (circ), square (sq). A last-target predictor guesses whatever this call did last time, which is always the other shape: 12 misses in 12 calls.
2. Simplified history predictor: a table keyed by the previous target, falling back to the last target when it has no entry. It learns that circ is followed by sq and back: 3 warm-up misses, then none.
3. The same four kinds shuffled: last target misses 11 of 12, history 10 of 12. With 4 equally likely random targets even the best possible guess is right only 1 time in 4.
4. Sorted by kind: both miss only on the cold first call and the 3 boundaries between kinds, 4 of 12. With thousands of shapes per kind, those few misses vanish in the average.

How long a pattern can history learn? Lesson 2's rule was that $n$ bits of history learn any period up to $n+1$. For an indirect jump with $m$ different targets, each history step holds one of $m$ values, so Agner gives the theoretical maximum period as $m^n$: there are that many different $n$-long sequences of targets. That is a best case, reached only by patterns in which every $n$-long window of targets is different; any pattern with period up to $n+1$ is still learned.

$$
\text{longest learnable period} \le m^{\,n}
$$
*m = targets per indirect jump, n = history steps. Agner Fog notes the limit is not reached when m^n exceeds the size of the BTB or the pattern table, which is the real cap.*

We timed the shape loop on an arm64 CPU (Apple clang 21, `-O2`, 65536 shapes, 100 passes), checking with `objdump -d` that it really is one `blr` indirect call per shape. Four orders of the same shapes, same work:

```
circle,square alternating    0.708 ns per call
4 kinds in a fixed cycle     0.708 ns per call
4 kinds shuffled             4.472 ns per call
same 4 kinds sorted by kind  0.714 ns per call
```
*Medians of six runs, measured on a shared machine: patterned and sorted orders 0.71 to 0.73 ns, shuffled 4.46 to 4.49 ns. An earlier batch of five runs gave 0.65 to 1.2 and 4.2 to 5.9 ns, the high values on its first, cold run.*

**Animation: Measured: one indirect call site, four orders**
1. Both repeating orders cost about 0.71 ns per call (medians of six runs on an arm64 CPU, measured on a shared machine). This core's indirect predictor learned the period-2 and period-4 target patterns.
2. Shuffle the same shapes and each call costs about 4.47 ns, about 6.3x more, for exactly the same work. Most calls now go to a target no history could foresee.
3. Sort the shuffled shapes by kind and the speed comes back: 0.71 ns. Sorting made the targets predictable, the same effect sorting had on the prerequisite's if. Miss counts were not run here.

**Returns** are indirect jumps too: `ret` goes wherever the function was called from, and a popular function is called from many places, so a last-target guess would fail whenever the caller changes. Instead cores keep a **return stack buffer** (RSB): a small last-in, first-out stack that pushes the return address on every call and pops it to predict each return. Agner Fog gives 16 entries on Intel Haswell to Skylake, 22 on Ice Lake and Tiger Lake, 32 on AMD Zen 1 to 4 and 52 on Zen 5. That is usually enough because only the innermost calls matter for time, but deep recursion can exhaust it, and Agner warns never to leave a function without a return or use a return as a jump, which desynchronizes it.

**Animation: A 4-entry return stack buffer**
1. main calls log() from call site A. The call pushes return address A; when log returns, the RSB pops A and the return is predicted correctly.
2. Later main calls log() from site B: push B, pop B, correct again. A last-target guess would have said A and missed.
3. Now rec() is called from main at site M and calls itself. Simplified 4-entry circular buffer (real ones hold 16 to 52): it fills with M, then r, r, r, where r is the return point inside rec.
4. A fifth nested call has no free slot, so in this model it overwrites the oldest entry, M. The buffer has overflowed.
5. Unwinding: 4 returns pop r and are right. The last return goes to M, but M was overwritten: a mispredict. Cores that stop predicting once the buffer runs dry (Agner saw this on AMD K8 and K10) miss every return past its depth.

Interpreters are the classic indirect-branch workload. A bytecode interpreter reads an opcode and jumps to its handler, once per virtual instruction. Ertl and Gregg measured efficient interpreters executing indirect branches as 3.2 to 13 percent of all instructions, and in several simulated configurations those branches consumed more than half the run time.

They compared two ways to dispatch. A **switch** in a loop has one shared indirect jump for all opcodes. **Direct threaded code**, written in GNU C with *labels as values* (`&&label` takes a label's address, `goto *p` jumps to it), ends every handler with its own indirect jump.

```
for (;;) switch (*ip++) {            /* switch: one shared jump */
    case ADD: acc += 3; break;
    case SUB: acc -= 1; break;
    /* ... 16 opcodes, then HALT */
}

static void *labels[] = { &&op_add, &&op_sub, /* ... */ };
#define NEXT goto *labels[*ip++]       /* threaded: a jump per handler */
NEXT;
op_add: acc += 3; NEXT;
op_sub: acc -= 1; NEXT;
```
*Both dispatch styles, cut down from the 16-opcode test interpreter timed below.*

With a BTB that predicts the last target, Ertl and Gregg found switch dispatch mispredicted about 98 percent of dispatches for Ocaml and Scheme48 and threaded code 57 to 63 percent: a separate jump per handler gives the predictor a kind of one-deep history (where we came from). Two-level predictors kept the interpreters typically under 10 percent.

Modern cores have history-based indirect predictors (Agner reports Intel's since Haswell predict indirect jumps well), and our test agrees. On the same arm64 CPU, a 4096-opcode program cycling through all 16 opcodes ran at about 0.43 to 0.46 ns per opcode with the switch and about 0.24 to 0.25 with threading: the shared jump learned a period-16 pattern. On random opcodes both took about 5 ns. The threaded version stayed slightly faster, consistent with the other costs Ertl and Gregg list for switch: a range check and a jump back to the loop top.

```
pattern            switch       threaded    (ns per opcode, median of six runs)
ADD, SUB, ADD ...  0.459        0.238
16-opcode cycle    0.430        0.252
random opcodes     5.345        4.904
```
*Apple clang 21 -O2, arm64, measured on a shared machine. Spread over six runs: random 5.2 to 5.9 (switch) and 4.7 to 5.0 (threaded). objdump shows 1 indirect jump in the switch engine and 23 in the threaded one.*

Two related topics live in other courses. The cheapest indirect call is one the compiler removes: GCC's `-fdevirtualize`, on at `-O2`, turns virtual calls into direct calls when it can prove the target, and `-fdevirtualize-speculatively` adds a test for the likely target so that call can be inlined (see compiler-optimization-levels, lessons on inlining and PGO). GCC's development manual (for the release after GCC 16) adds `-fduplicate-switch-dispatch`, which gives an interpreter's switch a copy of its jump per predecessor, exactly the threaded-code effect. And because the BTB is shared state, it can be attacked: Spectre variant 2 (branch target injection) is covered in hardware-side-channels.

> **key:** An indirect branch is predicted by *target*. History-based predictors learn repeating target patterns, a return stack buffer predicts returns, but random targets stay unpredictable. Grouping objects by type, like sorting data for an `if`, turns random targets into long runs.

**Quiz:** A bytecode loop dispatches with one switch jump. The program's opcodes go ADD, LOAD, ADD, LOAD, and the CPU predicts each indirect jump's last target. What happens, and what does threaded code change?
A. Every dispatch is predicted, since the pattern is regular
B. The switch predicts the opcode itself, not the target, so nothing changes
C. Every dispatch misses because the last target is always the other handler; with threading, ADD's jump always goes to LOAD and LOAD's to ADD, so both predict
D. Threading makes it worse, because there are now two jumps to predict

*Answer:* C. Every dispatch misses because the last target is always the other handler; with threading, ADD's jump always goes to LOAD and LOAD's to ADD, so both predict. The shared jump alternates targets, so last time is always wrong: 100 percent misses. With threaded code each handler has its own jump and each one always goes to the same next handler, so the last-target guess is right after warm-up. This is Ertl and Gregg's one-deep history effect.

**Quiz:** A function recurses 100 levels deep on a core whose return stack buffer has 32 entries, and each level calls the next from one of two call sites (the left or the right child), depending on the data. Roughly which returns are at risk of misprediction?
A. The outer ones, about the first 68 calls made, whose return addresses were overwritten
B. All 100, because the buffer is full
C. None, returns are always predicted
D. Only the innermost 32

*Answer:* A. The outer ones, about the first 68 calls made, whose return addresses were overwritten. The buffer keeps the 32 most recent return addresses. The innermost 32 returns pop correct entries; the older return addresses were overwritten by deeper calls, so the remaining outer returns are predicted right only when the stale entry happens to come from the same call site. (With a single call site every stale entry would hold the same address, and only the final return to the caller would miss.) Agner Fog's tests on AMD K8 and K10 found returns always mispredicted once the buffer was exhausted.

**Quiz:** A call site has 3 possible targets and the predictor uses 2 steps of target history. By Agner Fog's rule, what is the longest repeating target pattern it could learn perfectly, in theory?
A. 3
B. 6
C. 8
D. 9

*Answer:* D. 9. m^n = 3^2 = 9 distinct 2-step histories, so a period of up to 9 can be learned if the tables are big enough and every 2-step window in the pattern is different. 6 would be m times n; 8 is 2^3.

## Lesson 5: Branchless code: cmov, masks and lookup tables

The prerequisite course measured the classic case: summing the elements that are at least 128 ran several times slower on shuffled data than on sorted data when the compiler kept the `if` as a jump, and the same in either order once GCC used a conditional move. This lesson is about removing the jump on purpose. Here is that loop again, as our running example:

```
long sum_big(const int *a, long n) {
    long s = 0;
    for (long i = 0; i < n; i++)
        if (a[i] >= 128)      // random data: taken about half the time
            s += a[i];
    return s;
}
```

**Branchless** code removes the conditional jump and computes the result with data flow instead, so there is nothing to predict. The main tools:

- **Conditional move / select**: x86 `cmov` (conditional move) and Arm `csel` (conditional select) pick one of two registers based on a condition such as less than or equal, which they read from the condition flags, bits that the preceding compare instruction set. Both inputs are computed; only the choice depends on the condition.
- **Masks**: turn a 0/1 condition into all-zeros or all-ones and use AND/OR.
- **Lookup tables**: index a small array with the condition.
- **SIMD compares**: vector compares turn many conditions into masks at once; the simd course owns this (lesson "Masks instead of branches").

**Animation: Selecting without a jump: the mask trick**
1. Call select(1, 7, 9). The condition is already a 0 or 1 integer, for example the result of a comparison.
2. Negating 1 in two's complement gives -1, which is all 32 bits set.
3. AND with all ones keeps a; AND with the inverted mask (all zeros) clears b.
4. OR combines them: 7. No instruction depended on predicting anything.
5. Now select(0, 7, 9): mask = 0, keep_a = 0, keep_b = 9, result 9. Same instructions, same time, whatever c is, as long as the compiler keeps it branch-free (lesson 6 shows one turning a select back into a jump).

```
s += a[i] & -(a[i] >= 128);    // mask: 200 & 0xffffffff = 200, 50 & 0 = 0

const float table[2] = {2.6f, 1.5f};
float v = table[b];             // b must be exactly 0 or 1 (Agner Fog's example)
```
*The filter-sum with a mask, and a lookup table replacing b ? 1.5f : 2.6f.*

A second example, with a choice the prerequisite did not cover: a shipping fee that depends on two yes or no fields of an order, express and international, so there are four outcomes. Written as nested `if`s, each order passes two branches, and on random orders each is a coin flip.

Packing the fields into an index removes both: `express * 2 + intl` is a number from 0 to 3, and one load from a 4-entry table gives the fee. It is the same table-lookup trick as above with a 4-way choice instead of a 2-way one, and it needs each field to be exactly 0 or 1.

```
typedef struct { unsigned char express, intl; } Order;   /* each 0 or 1 */

long fees_branchy(const Order *o, long n) {
    long total = 0;
    for (long i = 0; i < n; i++) {
        if (o[i].express) { if (o[i].intl) total += 40; else total += 15; }
        else              { if (o[i].intl) total += 25; else total += 5;  }
    }
    return total;
}

static const int fee_table[4] = { 5, 25, 15, 40 };   /* index = express * 2 + intl */

long fees_table(const Order *o, long n) {
    long total = 0;
    for (long i = 0; i < n; i++)
        total += fee_table[o[i].express * 2 + o[i].intl];
    return total;
}
```
*Two branches per order versus one table load. The test program fills 2^20 orders with random 0 or 1 fields and checks that both totals agree.*

**Predict:** Orders are random, each field 0 or 1 with probability one half. If the compiler keeps both `if`s as jumps, about how many mispredictions per order should you expect, and how many for the table version?

*Answer:* **About one per order.** Each order goes through two coin-flip branches (the express test, then one of the two intl tests), and a coin flip is missed about half the time: 0.5 + 0.5. The table version has no data-dependent branch at all, only the loop branch.

Measured below with a GCC build that keeps both `if`s as `cbz` jumps (Arm's compare and branch if zero): the branchy loop took about 4.7 ns per order and the table version 0.27 ns, roughly 17x, with identical totals.

```
$ gcc-14 -isysroot "$(xcrun --show-sdk-path)" -O1 -fno-if-conversion -fno-if-conversion2 fee.c -o fee
$ ./fee
branchy 4.914 ns/order, table 0.272 ns/order, same total: yes
$ ./fee
branchy 4.731 ns/order, table 0.272 ns/order, same total: yes
$ ./fee
branchy 4.705 ns/order, table 0.271 ns/order, same total: yes
```
*arm64 CPU (macOS), GCC 14.3, measured on a shared machine. Six runs in all: branchy 4.69 to 4.91 ns, table 0.271 to 0.272 ns. The -fno-if-conversion flags stand in for a compiler that chose to keep the jumps.*

You often do not need to write these by hand. GCC's `-fif-conversion` pass (if-conversion: converting an if into straight-line code), on at `-O1` and above, tries to turn conditional jumps into branch-free code using conditional moves, min, max, set-flag and abs instructions. We compiled the `sum_big` loop above with a recent clang at `-O2`: for x86-64 the main loop became SIMD compares and ANDs (`pcmpgtd`, packed compare greater than on 32-bit integers, and `pand`, packed AND) and the leftover elements use `cmovle`, a conditional move if less or equal; for AArch64, the 64-bit Arm instruction set, it used `cmgt` vector compare masks and `csel`. The compiler can go further than you expect: Apple clang 21 at `-O2` vectorized even the nested fee loop for arm64 (vector compares and `bsl` bit selects), which is why the measurement above needed a GCC build that keeps the jumps. Lesson 6 shows how to steer and check this.

```
pick:                    ; int pick(int b,int c,int d,int e){ return b > c ? d : e; }
    movl    %edx, %eax   ; result = d
    cmpl    %esi, %edi   ; compare b with c
    cmovlel %ecx, %eax   ; if b <= c, result = e
    retq
```
*clang -O2 output for x86-64: no jump at all.*

> **warn:** `cmov` with a memory operand always reads memory, even when the condition is false (the Intel pseudocode does `temp := SRC` first and lists page faults as possible). So a compiler cannot turn `p ? *p : 0` into a cmov from `*p`: it would fault on a null pointer. C's `?:` only evaluates the chosen side; branchless code evaluates both.

> **key:** Branchless code trades a *possible* misprediction for *always* doing the work of both sides plus the select. Always check the compiler output (Compiler Explorer, the godbolt.org website that shows the assembly a compiler produces, or the `-S` flag, which makes the compiler write assembly instead of an object file) before hand-rewriting: the optimizer may already have done it, or may have a good reason not to.

**Quiz:** Which lookup replaces `y = (k == 0) ? 1.0f : 2.5f` with `table[2] = {1.0f, 2.5f}`, stays in bounds for any int k from untrusted input, and gives the same result as the original for every k?
A. `table[k]`
B. `table[k != 0]`
C. `table[k - 1]`
D. `table[k & 1]`

*Answer:* B. `table[k != 0]`. `k != 0` is always 0 or 1 and is exactly the original condition, so every nonzero k gives 2.5f. `k & 1` is also in bounds (Agner Fog uses it when b is known to be 0 or 1) but maps k = 2 to 1.0f, a different function. `table[k]` reads out of bounds for k = 7, and `table[k - 1]` for k = 0.

**Quiz:** You replace a well-predicted branch (99.9 percent accuracy) that skips an expensive computation with a branchless select that always does the computation. Most likely result?
A. Faster, branches are always slow
B. Same speed, the select is free
C. Slower, because the expensive side now runs every time
D. Undefined behavior

*Answer:* C. Slower, because the expensive side now runs every time. A well-predicted branch costs almost nothing, and it lets the CPU skip the expensive side entirely. Agner Fog: a conditional jump is preferred when it lets you avoid a lengthy calculation of the side that is not chosen.

**Quiz:** The same orders now arrive grouped: all domestic standard orders first, then each of the other three kinds in one run. The branchy jumps are kept. Compared with the table version, what should you expect?
A. Still about 17x slower, since it executes the same branches
B. Much closer to the table version, because each branch goes the same way for long runs and is predicted
C. Faster than both, because grouped data skips the loads
D. Wrong totals, because grouping changes which branch runs

*Answer:* B. Much closer to the table version, because each branch goes the same way for long runs and is predicted. Grouping turns each coin flip into long runs that the predictor learns, so only a few predictions around the 3 boundaries between groups miss. The totals are the same. Whether it beats the table then depends on instruction counts, so measure; the misprediction penalty is gone either way.

## Lesson 6: Lab: control what the compiler emits, then verify the result

Lesson 5 gave you the techniques. This lab uses them the way you would in a real codebase: decide what the compiler should emit, make it emit that, then confirm it. A naive reproduction of the sorted versus shuffled experiment usually shows *no* difference, because at `-O2` modern compilers remove the branch for you.

So before timing anything, we built `sum_big` from lesson 5 five ways for arm64 and read each listing with `-S`:

```
# Apple clang 21 -O2: vectorized, 16 elements per loop iteration
    cmgt.4s  v21, v17, v1      ; 4 compares at once give 4 lane masks
    and.16b  v17, v21, v17     ; keep a[i] where the mask is set
# Apple clang 21 -O1 (same with -O2 -fno-vectorize -fno-slp-vectorize)
    cmp   w9, #127
    csel  w9, w9, wzr, gt      ; w9 = a[i] > 127 ? a[i] : 0
    add   x8, x8, x9           ; s += w9
# GCC 14 -O1: also a select, but placed on the running sum
    add   x3, x0, w1, sxtw     ; candidate = s + a[i]
    cmp   w1, 127
    csel  x0, x3, x0, gt       ; s = a[i] > 127 ? candidate : s
# GCC 14 -O1 -fno-if-conversion -fno-if-conversion2: the jump survives
    cmp   w1, 127
    ble   L4                   ; skip the add when a[i] <= 127
    add   x0, x0, w1, sxtw
```
*Inner-loop excerpts from the real -S output; loop counters and labels trimmed.*

The fifth build keeps the jump with clang. We put an empty `__asm__ volatile("")` statement inside the `if`. An asm statement is opaque to the optimizer, and in our build clang kept the `if` as a `b.lt` jump over the add instead of a select. That is a lab trick for forcing the slow case, not something to ship.

Notice the vector build: clang compares 4 ints per `cmgt` and handles 16 per iteration, the vectorization the prerequisite compiler course explained.

**Predict:** Which of the five builds will run slower on shuffled data than on sorted data? And of the order-insensitive ones, which will be fastest, and will the two `csel` builds tie?

*Answer:* Only the two builds with a real jump care about order: about **10x slower shuffled**. The vector build is fastest, about 3x faster than clang's select, because it does 16 elements per iteration.

The surprise: the two select builds do **not** tie. GCC's is about 1.9x slower although it never mispredicts and both loops are six instructions per element. Its `csel` sits on the running sum, so each element waits for an add and then a select, two steps of the loop-carried dependency chain instead of one. Lesson 7 returns to dependency chains.

```
build (arm64)                          random   sorted   (ns per element)
clang -O2           vector compares    0.080    0.080
clang -O1           csel               0.249    0.248
gcc-14 -O1          csel on the sum    0.472    0.473
gcc-14 -O1 -fno-if-conversion   jump   2.665    0.260
clang -O2, asm in the if        jump   2.688    0.264
```
*Medians of six runs, 2^20 ints, 50 timed passes, measured on a shared machine. The jump builds were 9.5 to 10.5x slower shuffled (an earlier three-run batch reached 12.7x). Other builds stayed within 8 percent between orders, apart from the first, cold run of each binary.*

**Animation: Measured: sum_big, five builds, two orders**
1. Builds without a data-dependent branch (medians of six runs, ns per element, arm64, measured on a shared machine). Order makes no difference to any of them.
2. Keep the jump (GCC with -fno-if-conversion shown; clang with an asm statement in the if gave 0.264 and 2.688): sorted is as fast as a select, shuffled is about 10x slower.

Forcing a build by flags is for experiments. In real code you state your intent and let the compiler choose:

- clang's `__builtin_unpredictable(cond)` says the condition cannot be predicted by the hardware, which favors a select (Rust's `core::hint::select_unpredictable`, stable since Rust 1.88, is a select with the same hint).
- GCC's `__builtin_expect_with_probability(exp, c, p)` gives the probability that `exp == c` explicitly, instead of the 90 percent that a plain `__builtin_expect` implies by default.
- Going the other way, LLVM's x86 **cmov-conversion** pass turns cmovs in innermost loops back into branches. Its source says it converts only when the condition costs more than the average of the two values by 25 percent of the misprediction penalty, so the change cannot lose even at 25 percent mispredictions. That is why a hand-written ternary can come out as a jump.

```
// base = (base[half] < x) ? base + half : base;   clang -O2 for x86-64
    shrq   %rax                    # half = n / 2
    cmpl   %edx, (%rdi,%rax,4)     # compare base[half] with x
    jge    .LBB0_3                 # the ternary became a jump
    leaq   (%rdi,%rax,4), %rdi
    jmp    .LBB0_3

// same line with __builtin_unpredictable(base[half] < x)
    leaq   (%rdi,%rax,4), %rcx
    cmpl   %edx, (%rdi,%rax,4)
    cmovlq %rcx, %rdi              # a cmov, as written
```
*Apple clang 21 with --target=x86_64-unknown-linux-gnu -S. With -mllvm -x86-cmov-converter=false the plain version keeps its cmovlq too, so the pass made the jump; the pass skips cmovs marked unpredictable. For arm64 both versions gave csel.*

> **warn:** A hint is an input to a heuristic, not a command. Read the listing after adding one, and again after a compiler upgrade. And do not assume the jump in that binary search is a mistake: lesson 7 shows when a predicted branch beats cmov there.

Timing says *that* something changed; hardware performance counters, registers in the CPU that count events such as branches and branch misses, say *why*. On Linux, run `perf stat` once per build and input order, then divide by the number of elements processed. Per element is the useful unit: perf's percentage of all branches misleads here, because the builds execute different numbers of branches per element (the vector build runs one loop branch per 16 elements).

Also read `cycles` and `instructions`. They separate the two kinds of slow in this lab: the jump build on shuffled data loses cycles to misses, while the GCC select build has about as many instructions as clang's yet more cycles, a dependency chain. The hardware-performance-counters lab measured the first case on this same arm64 CPU, reading instructions and cycles with macOS `proc_pid_rusage`: a kept branch on 16 KiB of random bytes ran 6.5 instructions per byte at IPC 1.32, and the same instructions on sorted bytes at IPC 6.43.

```
# Linux only. Not run here: this lab ran on macOS, which has no perf
# (hardware-performance-counters reads cycles there via proc_pid_rusage).
perf stat -e branches,branch-misses,cycles,instructions ./sum_big shuffled
perf stat -e branches,branch-misses,cycles,instructions ./sum_big sorted

# misses per element = branch-misses / (passes x elements)
# then find the instruction responsible:
perf record -e branch-misses ./sum_big shuffled
perf report
```
*A version of the test program that takes the input order as an argument, so each run measures one order.*

**Animation: Model: branch misses per element to expect**
1. Model, not measured: a 2-bit counter on the lab's sorted array misses 4 times per pass, 2 where values cross 128 and 2 when the next pass restarts at small values (a cold first pass may miss only 2). About 0.000004 per element.
2. On shuffled data the same simulation on the lab's rand() % 256 array misses 523,496 times, 0.50 per element. Select and vector builds have no data-dependent branch, so only loop exits can miss: about 0 in either order.

Compare the counters with the break-even rule in lesson 7: a jump wins only when its miss rate is below (c minus 1) over P, where c is the branchless cost per element in cycles and P the miss penalty, so measured misses per element tell you directly which side of the line a build is on. Two cautions belong to other courses. Harness rigor (warm-up, repetitions, keeping the optimizer from deleting the loop) is in microbenchmarking-pitfalls. Counter events, multiplexing and perf record's *skid*, which can blame an instruction a little after the one that missed, are in hardware-performance-counters.

**Quiz:** `perf stat` on the shuffled run of an `-O2` build of `if (a[i] >= 128) s += a[i];` reports 0.02 branch misses per element. What did the compiler most likely do?
A. Kept the jump, and the predictor learned the shuffled data
B. Removed the data-dependent branch (a select or vector compares), so only loop and other branches remain
C. Sorted the array before the loop
D. Inserted a __builtin_expect hint

*Answer:* B. Removed the data-dependent branch (a select or vector compares), so only loop and other branches remain. A kept jump on shuffled data would show about 0.5 misses per element, since random data cannot be learned (lesson 2). A count near 0 means the branch is gone (the few misses left come from the loop and the timing harness): check the listing and you will find csel, cmov or vector compares. Compilers do not reorder your data.

**Quiz:** You add `__builtin_unpredictable` to a condition in an x86 innermost loop, rebuild with clang, and the listing is unchanged: it already had a cmov. What did the builtin still buy you?
A. Nothing, since the code is identical
B. It makes the CPU predict the branch as taken
C. It turns off vectorization for the loop
D. It marks the select so LLVM's cmov-conversion pass will not turn it back into a branch in later builds or other contexts

*Answer:* D. It marks the select so LLVM's cmov-conversion pass will not turn it back into a branch in later builds or other contexts. The cmov-conversion pass skips cmovs flagged unpredictable, so the hint protects the select if the heuristic would otherwise change its mind, for example after inlining into a different loop. It has no effect on the hardware predictor or on vectorization.

## Lesson 7: When branchless loses, and how to measure it

Branchless is not a free win. A `cmov` is an ordinary data-dependent instruction: it waits for the condition *and* both inputs. A correctly predicted branch waits for neither. A *dependency chain* is a sequence of instructions where each needs the previous one's result, so they cannot overlap and the chain's length sets the minimum time. Agner Fog puts it as: a predicted branch breaks the dependency chain, while a conditional move adds to it.

Binary search makes this concrete. Each probe's address depends on the previous comparison. With cmov, the next load cannot start until the current load, compare and select finish. With a branch, the CPU *guesses* the direction and starts the next load immediately; when guesses are good, several loads overlap. Those overlapping loads are issued speculatively down the guessed path, so the memory system works on several misses at once, called memory-level parallelism; the prefetching-bandwidth-latency course explains how many must be in flight in its lesson "Little's law".

**Animation: Binary search: cmov chain vs predicted branch**
1. Simplified model: a load takes 4 cycles. With cmov, step k+1 cannot even compute its address until step k's compare and cmov finish. 3 steps take 18 cycles.
2. Branchy and predicted right: the CPU guesses the direction, so the next probe address is known at once. Loads overlap and 3 steps finish at cycle 8.
3. Branchy with step 0 mispredicted (penalty modeled as 15 cycles): the 2 wrong-path loads are discarded and the real chain restarts late. Done at cycle 23, worse than cmov.

Which wins depends on accuracy. In a simple per-step model, a predicted branch costs about 1 cycle and a fraction $m$ of steps, the miss rate, also pay the penalty $P$, so branchy averages $1 + mP$ cycles. Branchless costs a constant $c$. Branchy wins when

$$
1 + mP < c \quad\Longleftrightarrow\quad m < \frac{c-1}{P}
$$
*Subtract 1 from both sides and divide by P: branchy wins when the miss rate is below (c minus 1) over P. Simplified model: real costs also depend on how much wrong-path work overlaps and on cache behavior.*

**Animation: Branchy vs branchless as accuracy changes**
1. Binary search model: cmov costs 6 cycles per step, a predicted branch about 1, and each miss adds P = 15. Break-even at a miss rate of 5/15 = 0.33, so about 67 percent accuracy.
2. Filter-sum model: suppose branchless costs 2 cycles per element and P = 20. Break-even at 1/20 = 0.05: the branch must be right 95 percent of the time to win.
3. Drag the sliders: the cheaper the branchless version, the more predictable a branch must be to beat it. Agner Fog's rule of thumb for code on a dependency chain: branch wins above about 75 percent accuracy.

> **key:** Agner Fog's rule of thumb: a conditional jump beats a conditional move when the code is part of a dependency chain and prediction is better than about 75 percent. For random binary-search keys (about 50 percent) on an array that fits in cache, cmov wins; for keys that cluster, the branch wins.

Khuong and Morin timed binary search layouts on many processors and saw both sides of this lesson. For arrays that fit in the L2 cache, branch-free binary search (the first loop below, which their compiler turned into a cmov; lesson 6 showed clang for x86 can turn it back into a jump unless the condition is marked unpredictable) beat everything else they tried. For arrays larger than L3 it was among the worst: the branchy version won, because every correct guess starts the next iteration's cache miss early, a prefetch by accident.

Their fix keeps the branch-free loop and adds that prefetch back on purpose, using the **Eytzinger** layout: keys stored in breadth-first order, as in a binary heap, so node $i$'s children sit at $2i+1$ and $2i+2$.

```
/* Branch-free lower bound on a sorted array (Khuong and Morin, Listing 2) */
const int *lower_bound(const int *base, long n, int x) {
    while (n > 1) {
        long half = n / 2;
        base = (base[half] < x) ? base + half : base;   /* cmov or csel */
        n -= half;
    }
    return base + (*base < x);
}

/* Eytzinger search with prefetch (their Listing 6): index of first key >= x, or n */
long eytzinger_search(const int *a, long n, int x) {
    long i = 0;
    while (i < n) {
        __builtin_prefetch(a + 16 * i + 23);    /* 16 ints per 64-byte line: 4 levels ahead */
        i = (x <= a[i]) ? 2 * i + 1 : 2 * i + 2;
    }
    long j = (i + 1) >> __builtin_ffsl(~(i + 1));  /* undo the final right turns */
    return j == 0 ? n : j - 1;
}
```
*Our C versions of the paper's C++ listings. We checked eytzinger_search against a linear scan for every key from -5 to 95 on a 10-key array (0 mismatches); clang -O2 compiles its loop to prfm (prefetch) and csinc (a select that can add 1) with no data-dependent branch.*

Why the layout helps: the 16 descendants four levels below node $i$ occupy the consecutive indices $16i+15$ to $16i+30$. With 4-byte keys and 64-byte lines, 15 of them share one cache line when the array starts on a line boundary, and all 16 when it starts one element into a line (their alignment trick). So one prefetch per step requests the line the search needs four steps later, overlapping four misses without any guessing. Their summary: for large arrays, Eytzinger order with a branch-free, prefetching search was the fastest general-purpose combination. The price is the layout itself: Sergey Slotin's Algorithmica chapter notes an Eytzinger array practically has to be rebuilt to insert a key.

There is a third option besides predicting a branch and removing it: **make it predictable**. Sorting, partitioning (moving the items that take one side to the front) or processing items in per-type batches turns a coin flip into long runs, as the sorted shapes did for targets in lesson 4. Sorting costs time itself, so it pays when the same data is scanned many times or already arrives nearly grouped. The design pattern, keeping items in per-state arrays so the state is never tested (existential processing), belongs to the data-oriented-design-soa-aos course; this course owns why the predictor rewards it.

So measure, do not guess; lesson 6 showed which counters to read with `perf stat` and how to turn them into misses per element. One caution when reading the summary line `perf stat` prints:

```
$ perf stat -- make
    69,704,684,856      branches:u
     2,078,861,393      branch-misses:u    #    2.98% of all branches
```
*Two counter lines copied from the perf-stat man page example, which profiled a make build; filter_sum's run prints the same format. A few percent overall can still hide one hot branch missing half the time; use perf record on branch-misses to find it.*

**Hints are not predictions.** GCC's `__builtin_expect(cond, 1)` and C++20's `[[likely]]` tell the *compiler* which path is common, mainly so it lays out the likely path as straight-line fall-through code, the path that runs on without a jump. GCC's docs say to prefer real profile feedback (branch counts measured on a real run and fed back to the compiler), because programmers are notoriously bad at predicting their programs, and that an expect hint is treated as 90 percent likely by default. They do not program the hardware predictor; Agner Fog reports that x86 branch hint prefixes have no useful effect on the Pentium M and Core 2 and no effect on AMD. Newer Intel cores changed this a little: Intel's optimization manual says that from Redwood Cove on, a 3EH prefix acts as a taken hint, used only for a branch the predictor has no information about.

Branchless code also matters for **security**. Spectre attacks exploit the fact that a mispredicted bounds check still lets the wrong-path load run speculatively and leave traces in the cache. The Linux kernel's `array_index_nospec(index, size)` clamps an index after the bounds check with branch-free arithmetic (the generic version in `include/linux/nospec.h` builds an all-ones or all-zeros mask), so even under misprediction the speculative load stays in bounds. The hardware-side-channels course covers Spectre and its mitigations in depth.

**Quiz:** A database's hot loop does a binary search over a sorted array, and the lookup keys arrive in sorted order (each key is close to the previous one). Which implementation is likely faster?
A. The branchy version, because successive searches take nearly the same path and are predicted well
B. cmov, because branchless is always faster for binary search
C. They are identical, since the compiler generates the same code
D. cmov, because it avoids loading from memory

*Answer:* A. The branchy version, because successive searches take nearly the same path and are predicted well. Agner Fog's binary search example: random keys give close to 50 percent prediction, where cmov wins, but keys close to each other make the branches predictable, and then a correct prediction breaks the dependency chain and overlaps loads.

**Quiz:** A service runs lower-bound lookups with random keys on a sorted array of 2^28 ints, far larger than L3. Per Khuong and Morin, which choice is fastest?
A. Branch-free binary search on the sorted array, since random keys defeat the predictor
B. Branchy binary search on the sorted array, since it never mispredicts
C. The Eytzinger layout with a branch-free search and explicit prefetching
D. All the same, since memory latency dominates every version

*Answer:* C. The Eytzinger layout with a branch-free search and explicit prefetching. Beyond L3, plain branch-free search is among the worst because nothing overlaps its cache misses. Branchy search wins over it only through accidental prefetch on correct guesses, and still mispredicts about half the time. Eytzinger plus explicit prefetching gets the overlap with no mispredictions.

**Quiz:** `perf stat` reports 0.4 percent branch misses for your program, yet a profiler shows one loop is slow. Could a branch still be the problem?
A. No, under 1 percent misses means branches are irrelevant
B. Yes, the overall rate averages over billions of easy branches and can hide one hot branch that misses often
C. No, perf stat counts every misprediction twice
D. Only if the program is multi-threaded

*Answer:* B. Yes, the overall rate averages over billions of easy branches and can hide one hot branch that misses often. The aggregate rate is a ratio over all branches. A single unpredictable branch in the hot loop can dominate time while barely moving the total. Profile where the misses happen (for example `perf record -e branch-misses`).

**Quiz:** Adding `__builtin_expect(x > 0, 1)` to a branch that is truly 50/50 random will:
A. Make the hardware predictor guess taken, fixing the misses
B. Turn the branch into a cmov
C. Cause a compile error for non-constant expressions
D. Change code layout at most; the branch still misses about half the time

*Answer:* D. Change code layout at most; the branch still misses about half the time. The hint informs the compiler's code layout and optimization decisions. The hardware's dynamic predictor still sees a random sequence and misses about 50 percent. To fix a random branch, remove it with a select, mask or table.

## Sources

- [Agner Fog: The microarchitecture of Intel, AMD and VIA CPUs (ch. 3, branch prediction)](https://www.agner.org/optimize/microarchitecture.pdf)
- [Agner Fog: Optimizing software in C++ (7.12 Branches, 15 Table lookup)](https://www.agner.org/optimize/optimizing_cpp.pdf)
- [Agner Fog: Optimizing subroutines in assembly language (conditional moves)](https://www.agner.org/optimize/optimizing_assembly.pdf)
- [Dan Luu: Branch prediction (talk transcript)](https://danluu.com/branch-prediction/)
- [Seznec and Michaud: A case for (partially) TAgged GEometric history length branch prediction (JILP 2006)](https://jilp.org/vol8/v8paper1.pdf)
- [Jimenez and Lin: Dynamic Branch Prediction with Perceptrons (HPCA 2001)](https://www.cs.utexas.edu/~lin/papers/hpca01.pdf)
- [GCC: Optimize Options, development manual (-fif-conversion, -fdevirtualize, -fduplicate-switch-dispatch)](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [GCC: Other Built-in Functions (__builtin_expect, __builtin_expect_with_probability)](https://gcc.gnu.org/onlinedocs/gcc/Other-Builtins.html)
- [Intel CMOVcc instruction reference (felixcloutier.com)](https://www.felixcloutier.com/x86/cmovcc)
- [perf-stat(1) Linux manual page](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
- [Linux kernel docs: Speculation (array_index_nospec)](https://docs.kernel.org/staging/speculation.html)
- [Kocher et al.: Spectre Attacks: Exploiting Speculative Execution](https://arxiv.org/abs/1801.01203)
- [Ertl and Gregg: The Structure and Performance of Efficient Interpreters (JILP 2003)](https://www.jilp.org/vol5/v5paper12.pdf)
- [Khuong and Morin: Array Layouts for Comparison-Based Searching](https://arxiv.org/abs/1509.05053)
- [Algorithmica (Sergey Slotin): Binary search, branchless and Eytzinger](https://en.algorithmica.org/hpc/data-structures/binary-search/)
- [Algorithmica (Sergey Slotin): Indirect branching](https://en.algorithmica.org/hpc/architecture/indirect/)
- [Clang Language Extensions (__builtin_unpredictable, __builtin_expect)](https://clang.llvm.org/docs/LanguageExtensions.html)
- [LLVM source: X86CmovConversion.cpp (cmov to branch pass)](https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/lib/Target/X86/X86CmovConversion.cpp)
