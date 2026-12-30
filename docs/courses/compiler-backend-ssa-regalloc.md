# Compiler back ends: SSA, dataflow, instruction selection, regalloc

How a compiler turns SSA IR into machine code: CFGs, dominators and SSA construction, dataflow analysis, instruction selection by tiling, scheduling, and register allocation by graph coloring and linear scan.

Systems foundations · Core · 18 lessons · about 225 minutes · https://devdump.katkode.com/courses/compiler-backend-ssa-regalloc

Why it matters: Reading compiler output, writing a pass for LLVM or understanding why code spills needs the IR and back-end model every modern compiler shares.

Prerequisites: [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md)

## What you will learn

- Compute dominators and dominance frontiers for a CFG and place phis for minimal and pruned SSA
- Solve liveness and other dataflow problems to a fixed point and explain why SCCP finds more constants
- Write and run an LLVM new-pass-manager plugin that reads phis and the dominator tree
- Translate out of SSA correctly, handling critical edges and the swap problem with parallel copies
- Compare greedy and dynamic-programming instruction selection and trace LLVM SelectionDAG and GlobalISel output
- Explain interference, MaxLive and why SSA interference graphs color with MaxLive registers
- Run Chaitin-Briggs coloring, conservative coalescing and linear scan by hand on small examples
- Read spill remarks and MIR dumps to explain register pressure on AArch64 and x86-64

## Lesson 1: What a back end decides: one IR, two very different instructions

Start with a one-line C function: `int f(int a, int b) { return a * b + a; }`. Clang 22 at -O2 first rewrites it in LLVM IR as `(b + 1) * a`: an `add` then a `mul`. Then the two targets part ways:

- On AArch64 (64-bit Arm) the whole function becomes one instruction, `madd w0, w0, w1, w0` (multiply-add: w0 times w1, plus w0).
- On x86-64 it becomes `lea eax, [rsi + 1]` then `imul eax, edi`: the address unit adds the 1, then a multiply.

Same IR, different machine code. Picking the instructions, ordering them and deciding which register holds each value is the job of the compiler **back end**, and that is what this course is about.

In *Compilers and optimization levels (-O2, LTO, inlining)* you met the three parts of a compiler: a front end that parses C into an **intermediate representation (IR)**, a middle end that optimizes the IR with passes, and a back end that turns IR into assembly. You also met **SSA form** (static single assignment: every value is assigned once) and **phi** instructions that merge values where control flow joins. That course named the back end's jobs in one paragraph. This course opens each box.

The three big decisions are:

1. **Instruction selection**: which machine instructions implement each IR operation (madd, or mul then add?).
2. **Instruction scheduling**: in what order to emit them, so the CPU is not left waiting.
3. **Register allocation**: which of the CPU's few registers holds each of the IR's unlimited values, and what to keep in memory (**spill**) when they run out.

```
$ clang -O2 -S --target=aarch64-linux-gnu f.c -o -
f:
	madd	w0, w0, w1, w0
	ret

$ clang -O2 -S --target=x86_64-linux-gnu -masm=intel f.c -o -
f:
	lea	eax, [rsi + 1]
	imul	eax, edi
	ret
```
*Real output of Homebrew Clang 22.1.5 (directives and comments removed). Arguments arrive in w0/w1 on AArch64 and edi/esi on x86-64; the result goes back in w0 or eax.*

LLVM's back end is a long chain of passes. Running `llc -O2 -debug-pass=Structure` on this function for AArch64 lists more than a hundred; the figure keeps the ones this course explains, under their real names. Two representations matter:

- **LLVM IR** until instruction selection.
- **Machine IR (MIR)** after it: real target instructions (`MADDWrrr` is AArch64's 32-bit multiply-add) whose operands are still **virtual registers**, an unlimited supply of names like `%3`, still in SSA form. Register allocation is the step that replaces every virtual register with a physical one such as `w8`.

**Animation: LLVM back-end pipeline at -O2 (AArch64, pass names from llc)**
1. The whole chain. Everything left of instruction selection is LLVM IR; everything after it is Machine IR for one target.
2. Instruction selection turns target-independent IR into AArch64 instructions on virtual registers. Lessons 10 and 11.
3. Machine IR is still in SSA form, so SSA-based cleanups (loop-invariant code motion, common subexpression elimination) run again on real instructions.
4. Real machines have no phi instruction. PHI elimination replaces phis with copies and the coalescer deletes the copies it can. Lessons 9 and 15.
5. The pre-RA scheduler orders instructions to hide latency (lesson 12); the greedy allocator assigns physical registers and inserts spills (lessons 13 to 17).
6. Only after allocation is the stack frame size known, so prologue and epilogue (saving registers, adjusting sp) come last, then final scheduling and layout.

Before the back end can make any of these decisions, it needs to understand the shape of the program: which blocks can follow which, which values are alive where, and which definition reaches each use. Lessons 2 to 8 build that toolkit (control-flow graphs, dominators, SSA construction, dataflow analysis) on one small loop and finish with you writing an LLVM pass that reads it. Lessons 9 to 18 then walk down the pipeline above.

You can watch every stage yourself:

- `clang -O2 -S -emit-llvm f.c` prints the IR the back end receives.
- `llc -O2 -stop-after=finalize-isel f.ll -o -` prints MIR right after instruction selection; any pass name from `-debug-pass=Structure` works with `-stop-after`.
- `llc -print-after-all` dumps the function after every pass (long, but searchable).

> **warn:** Misconception: "the optimizer already decided the instructions; the back end just prints them." The IR says `add` then `mul`. Whether that becomes one `madd`, a `lea` plus an `imul`, or a call to a library routine (a 32-bit RISC-V core without a divide instruction calls `__udivsi3` for division) is decided entirely in the back end.

> **key:** The back end makes three coupled decisions on Machine IR: instruction selection, scheduling and register allocation. They interact: a bigger instruction can save a register, and an aggressive schedule can cost one.

**Quiz:** The same LLVM IR (`add` then `mul`) became one `madd` on AArch64 but `lea` plus `imul` on x86-64. Which back-end stage made that difference?
A. Instruction selection, because each target matches IR operations against its own instruction set
B. Instruction scheduling, because x86-64 needs the add first
C. The middle-end optimizer, which knows the target
D. Register allocation, because AArch64 has more registers

*Answer:* A. Instruction selection, because each target matches IR operations against its own instruction set. Instruction selection maps IR operations onto the instructions a target actually has. AArch64 has a fused multiply-add for integers; x86-64 does not, but its `lea` can add a constant through the address unit. The middle end produced the same IR for both.

**Quiz:** Why does prologue and epilogue insertion run after register allocation, not before?
A. It does not matter; LLVM could run it anywhere
B. Because the prologue must be scheduled last for speed
C. Because only after allocation does the compiler know which callee-saved registers were used and how many spill slots the stack frame needs
D. Because instruction selection cannot emit stack instructions

*Answer:* C. Because only after allocation does the compiler know which callee-saved registers were used and how many spill slots the stack frame needs. The prologue saves the callee-saved registers the function uses and reserves stack space for spill slots. Both are outputs of register allocation, so the frame can only be laid out afterwards.

## Lesson 2: Basic blocks and the control-flow graph

Every analysis in a back end starts by cutting the function into **basic blocks**: straight runs of instructions with one way in (the first instruction) and one way out (the last). If the first instruction runs, all of them run, in order. In LLVM IR this is enforced: every block ends in exactly one **terminator** (`br`, `ret`, `switch`), and branches may only target the start of a block.

To find the blocks in a flat list of instructions, mark the **leaders**: the first instruction, every branch target, and every instruction right after a branch. Each leader starts a block that runs up to the next leader.

```
int f(int n) {
    int s = 0, i = 0;
    while (i < n) {
        if (i & 1)
            s = s + i;
        else
            s = s - 1;
        i = i + 1;
    }
    return s;
}
```
*The running example for lessons 2 to 9 (loop.c). Clang at -O0 produces exactly the seven blocks in the figure, named entry, while.cond, while.body, if.then, if.else, if.end and while.end; the figure shortens the names.*

The **control-flow graph (CFG)** has one node per block and an edge from block A to block B when B can run right after A. A's **successors** are the blocks it can jump to; B's **predecessors** are the blocks that can jump to it. The **entry** block has no predecessors.

Two kinds of edge get special treatment later:

- A **back edge** closes a loop: here `end` jumps back to `cond`. Lesson 3 gives the exact rule.
- A **critical edge** goes from a block with several successors to a block with several predecessors. Code cannot be placed on such an edge without creating a new block, which matters when leaving SSA in lesson 9. This CFG has none: the two-successor blocks (cond, body) only lead to one-predecessor blocks.

**Animation: The CFG of loop.c**
1. Seven basic blocks. Each box runs straight through; all decisions happen at the ends of blocks.
2. cond and body each have two successors: the loop test and the if test.
3. end and cond each have two predecessors. These join points are where values from different paths meet, so they are where phis will go.
4. The dashed edge end to cond is the back edge that makes the loop.
5. One reverse postorder: every block gets a number lower than its successors, except along the back edge. Iterative analyses visit blocks in this order.

Many analyses visit the blocks in **reverse postorder (RPO)**. Run a depth-first search from entry and record each block when the search finishes with it (postorder); reverse that list. The result lists every block before its successors, except when following a back edge. A depth-first search that tries `body` before `exit` and `then` before `else` finishes in the order end, then, else, body, exit, cond, entry, so one RPO is entry, cond, exit, body, else, then, end. A forward analysis visited in this order sees each block's predecessors first, so information travels through the graph in few passes.

Note that the CFG is about *possible* paths. The compiler does not know `n`, so both the loop exit and the loop body are possible; both branches of the if are possible.

**Predict:** Add a statement to `then` only: `if (s > 100) break;`. How many basic blocks does the function have now, and which edge, if any, is critical?

*Answer:* Eight, in the hand-drawn CFG. The test `s > 100` ends `then` with a two-way branch, so the old then block splits into two: `then` (s = s + i; test) and a new block for the code after the test that jumps to `end`. The break jumps to `exit`, which now has two predecessors (cond and then). That makes two edges critical: **then to exit** (then now has two successors) and **cond to exit** (cond already had two successors, and exit now has two predecessors). Any copy that must run only on one of those edges needs a new block inserted on it.

> **warn:** Misconception: "a basic block is a line or a statement of C." A block can hold many statements (entry holds both assignments) and one C statement can span several blocks (the `while` header and the loop body). Blocks are defined by where control can enter and leave.

> **key:** Basic blocks are straight-line runs with one entry and one exit; the CFG connects them by possible jumps. Join blocks (several predecessors) are where values merge, back edges make loops, and critical edges need a new block before code can be put on them.

**Quiz:** Which edge is critical? Block A ends with `br %c, label %B, label %C`. B has predecessors A and D. C has only predecessor A. D has one successor, B.
A. D to B
B. A to B
C. None of them
D. A to C

*Answer:* B. A to B. A critical edge leaves a block with more than one successor (A has two) and enters a block with more than one predecessor (B has A and D). A to C enters a single-predecessor block; D to B leaves a single-successor block.

## Lesson 3: Dominators: the blocks every path must pass through

Look at the CFG again and ask: to reach `end`, which blocks must you have gone through? Every path from entry to end passes entry, cond and body. It may or may not pass then (it could go through else instead). So entry, cond and body **dominate** end; then and else do not.

Formally, block A **dominates** block B if every path from the entry to B goes through A. Every block dominates itself. A **strictly dominates** B if A dominates B and A is not B. The **immediate dominator** of B, written idom(B), is the strict dominator closest to B; for end it is body.

Dominance is the backbone of SSA. A value defined in A can be used in B without any merging only if A dominates B: on every path to B, the definition already ran.

Because every block except entry has exactly one immediate dominator, the immediate-dominator links form a tree, the **dominator tree**. LLVM prints it with `opt -passes='print<domtree>'`. For our function it prints entry at the root, while.cond below it, then while.body and while.end below cond, and if.then, if.end and if.else below body.

Notice that end hangs under body, not under then or else: neither branch alone dominates the join.

Dominators also define loops precisely. An edge from B to H is a **back edge** when H dominates B. The edge end to cond qualifies, because cond dominates end. The loop it closes, its **natural loop**, is H plus every block that can reach B without going through H: here cond, body, then, else and end.

$$
\mathrm{Dom}(\text{entry}) = \{\text{entry}\}, \qquad \mathrm{Dom}(b) = \{b\} \;\cup \bigcap_{p \,\in\, \mathrm{preds}(b)} \mathrm{Dom}(p)
$$
*A block is dominated by itself plus whatever dominates all of its predecessors. Start every other set at "all blocks" and iterate until nothing changes.*

The equation is a **dataflow problem** (lesson 6 makes the idea general). Start every set except entry's at "all blocks", then sweep the blocks in reverse postorder, recomputing each set from its predecessors' sets, until a sweep changes nothing. Hecht and Ullman showed that for reducible CFGs (ones whose loops each have a single entry, which covers structured code like this) one sweep in reverse postorder already reaches the answer; a second sweep confirms it.

In the matrix, a 1 in row B, column A means A dominates B.

**Animation: Dominator sets: row = block, 1 = the column block dominates it**
1. Start: entry is dominated only by itself; every other block starts at "everything", the safe top value that intersections can only shrink.
2. Sweep 1 in reverse postorder. cond has predecessors entry and end; end is still "everything", so the intersection is entry. cond = {entry, cond}.
3. exit, body, else and then each have one predecessor, so each gets its predecessor's set plus itself.
4. end joins then and else. Their intersection is {entry, cond, body}, so end is dominated by those three and itself, not by then or else.
5. Sweep 2 recomputes cond using end's real set: still {entry, cond}. Nothing changes, so the sets are final.
6. The immediate dominator is the closest strict dominator: cond for exit and body, body for then, else and end, entry for cond.

Storing full sets is wasteful. Cooper, Harvey and Kennedy's paper *A Simple, Fast Dominance Algorithm* keeps only one number per block, its current idom guess, and replaces set intersection with a walk up the tree: start two "fingers" at the two predecessors and repeatedly move whichever has the larger reverse-postorder number to its idom until they meet. The meeting point is the nearest common dominator. Their measurements found this simple iterative algorithm faster than the classic Lengauer-Tarjan algorithm on graphs of the size compilers see.

The script below is their algorithm on our CFG, with the output it printed. LLVM's own implementation (GenericDomTreeConstruction.h) uses a different algorithm, Semi-NCA, which also supports updating the tree incrementally when passes edit the CFG.

```
preds = {"entry": [], "cond": ["entry", "end"], "body": ["cond"],
         "then": ["body"], "else": ["body"], "end": ["then", "else"],
         "exit": ["cond"]}
rpo = ["entry", "cond", "exit", "body", "else", "then", "end"]
num = {b: i for i, b in enumerate(rpo)}
idom = {"entry": "entry"}

def intersect(a, b):           # walk up the tree until the fingers meet
    while a != b:
        while num[a] > num[b]: a = idom[a]
        while num[b] > num[a]: b = idom[b]
    return a

changed, passes = True, 0
while changed:
    changed, passes = False, passes + 1
    for b in rpo[1:]:
        done = [p for p in preds[b] if p in idom]
        new = done[0]
        for p in done[1:]:
            new = intersect(p, new)
        if idom.get(b) != new:
            idom[b], changed = new, True
print("passes:", passes)
print({b: idom[b] for b in rpo[1:]})

# Output:
# passes: 2
# {'cond': 'entry', 'exit': 'cond', 'body': 'cond', 'else': 'body', 'then': 'body', 'end': 'body'}
```
*Cooper-Harvey-Kennedy iterative dominators. On the first visit to cond, end has no idom yet, so only processed predecessors are intersected.*

**Predict:** Suppose `else` also had an edge straight to `exit` (an early return). Does `body` still dominate `end`? Does `cond` still dominate `exit`?

*Answer:* **Both still hold.** body still dominates end: every path into end comes from then or else, and both are only reachable through body. cond still dominates exit: exit is now reached either straight from cond or from else, and else is itself only reachable through cond.

An extra edge removes a dominance relation only when it opens a path that avoids the dominator, and every new path here still starts entry, cond. What the edge does change is exit's predecessor list (cond and else); their nearest common dominator is cond, so idom(exit) stays cond and the frontier of else now includes exit.

> **key:** A dominates B when every path from entry to B passes A. Immediate dominators form a tree; a back edge is an edge into a block that dominates its source. Dominators are a forward dataflow problem, solved in a couple of reverse-postorder sweeps.

**Quiz:** In the loop CFG, what is idom(end), and why is it not `then`?
A. cond, because cond is the loop header
B. entry, because entry dominates everything
C. then, because then runs right before end on the odd path
D. body, because end can be reached through either then or else, and body is the closest block on all paths

*Answer:* D. body, because end can be reached through either then or else, and body is the closest block on all paths. Dominance is about all paths. The even path reaches end without passing then, so then does not dominate end. The closest block that every path passes is body.

## Lesson 4: Where phis go: dominance frontiers and iterated frontiers

Converting our loop to SSA, the variable `s` is assigned in three places: entry (s = 0), then (s = s + i) and else (s = s - 1). Each assignment becomes a new value. Where must a phi merge them?

Not at every join block for every variable: that "maximal" placement is correct but bloated. A phi for s is needed exactly where two different definitions of s first meet. The tool that finds those blocks is the **dominance frontier**, introduced by Cytron, Ferrante, Rosen, Wegman and Zadeck in *Efficiently Computing Static Single Assignment Form and the Control Dependence Graph* (1991).

The **dominance frontier** of block X, DF(X), is the set of blocks Y where X's dominance stops: X dominates a predecessor of Y, but X does not strictly dominate Y. Intuitively, Y is the first place where a path that went through X can meet a path that did not.

For the loop:

- DF(then) = DF(else) = {end}: then dominates itself, a predecessor of end, but not end.
- DF(end) = {cond}: end is a predecessor of cond, and end does not dominate cond.
- DF(body) = {cond} and DF(cond) = {cond}: a block can be in its own frontier when it heads a loop.
- DF(entry) and DF(exit) are empty.

If a variable is defined in X, then at every block in DF(X) that definition may meet a different one, so a phi is needed there.

Cooper, Harvey and Kennedy give a short way to compute frontiers from the dominator tree. Only join blocks (two or more predecessors) can be in a frontier. For each join block b and each predecessor p of b, walk up the dominator tree from p until reaching idom(b), adding b to the frontier of every block passed:

1. b = end, idom(end) = body. From then: add end to DF(then), move to body, stop. From else: add end to DF(else), stop.
2. b = cond, idom(cond) = entry. From entry: already at idom, nothing. From end: add cond to DF(end), move to body, add cond to DF(body), move to cond, add cond to DF(cond), move to entry, stop.

That reproduces the list above in a handful of steps.

**Animation: Dominance frontiers, then phi placement for s and i**
1. The loop CFG. Join blocks are end (from then and else) and cond (from entry and end).
2. Each block's dominance frontier, computed by walking up the dominator tree from each predecessor of each join block.
3. s is defined in entry, then and else. Start the worklist with those three blocks.
4. DF(then) and DF(else) give end: place a phi for s in end. That phi is a new definition of s, so end joins the worklist.
5. DF(end) gives cond: place a second phi for s in cond. DF(cond) is cond itself, already done. Result: phis for s in end and cond.
6. i is defined in entry and end. DF(end) gives cond, so i needs one phi, in cond. Total: 3 phis, exactly what LLVM's mem2reg produced.

The placement rule iterates because a phi is itself a definition. The set of blocks that need a phi for a variable is the **iterated dominance frontier** of its definition blocks, written DF+: take the frontier of the definition blocks, add those blocks to the set of definitions, take their frontier, and repeat until nothing new appears. That is the worklist the figure followed.

Compare with LLVM. Running `opt -passes=mem2reg` on the -O0 IR of loop.c (compiled with `-Xclang -disable-O0-optnone`, or opt skips the function) gives exactly this:

- `while.cond`: `%s.0 = phi i32 [ 0, %entry ], [ %s.1, %if.end ]` and `%i.0 = phi i32 [ 0, %entry ], [ %add1, %if.end ]`
- `if.end`: `%s.1 = phi i32 [ %add, %if.then ], [ %sub, %if.else ]`

LLVM's mem2reg (PromoteMemoryToRegister.cpp) computes these blocks with an iterated-dominance-frontier calculator.

One refinement: **minimal SSA** (what the frontier rule alone gives) can still place a phi where the variable is dead. Suppose the C code had `int t = i & 1;` in body and used t only there. t is defined only in body, DF(body) = {cond}, so minimal SSA puts a phi for t in cond, but no path from cond reads t before body redefines it. That phi is useless.

**Pruned SSA** places a phi only where the variable is live on entry (lesson 6 defines liveness). LLVM's mem2reg does this: it tells the frontier calculator which blocks have the variable live-in, and skips the rest. Braun et al., who build SSA another way (next lesson), note that Cytron-style construction needs a liveness analysis or dead code elimination to avoid such dead phis.

> **warn:** Misconception: "a phi is needed at every block with several predecessors." A join block needs a phi only for variables that have different definitions arriving along different edges and are live there. In loop.c, `n` is never reassigned, so no join block needs a phi for n.

> **key:** Phis for a variable go at the iterated dominance frontier of the blocks that define it. DF(X) is where X's dominance ends; a phi is a new definition, so the rule repeats. Pruned SSA also requires the variable to be live there.

**Quiz:** A variable `v` is assigned in entry and in else only. Where does SSA construction (minimal, frontier-based) place phis for v in the loop CFG?
A. Only in end
B. In end and in cond
C. Only in cond
D. In then and else

*Answer:* B. In end and in cond. DF(else) = {end}, so end gets a phi. That phi defines v, and DF(end) = {cond}, so cond gets one too. DF(cond) is cond itself, already covered. The definition in entry adds nothing, because DF(entry) is empty.

## Lesson 5: Renaming values, and building SSA on the fly

Placing phis decides *where* merges happen. The second half of SSA construction, **renaming**, gives every definition its own name and points every use at the right one.

Cytron et al. do it with one walk over the dominator tree. Keep a stack of names per variable. In each block, in order: a phi or assignment for v pushes a fresh name (s1, s2, ...); a use of v reads the name on top of the stack. At the end of the block, for each CFG successor, fill in that successor's phi operand for the edge from this block with the current top name. Then visit the block's children in the dominator tree, and on the way back out pop every name this block pushed.

Why does the top of the stack give the right name? Because the walk follows the dominator tree, the definitions on the stack are exactly those in blocks that dominate the current one, and the top is the most recent.

**Animation: Renaming s and i in the loop, walking the dominator tree**
1. entry defines s0 and i0. Fill cond's phi operands for the edge from entry: phi(s0, ?), phi(i0, ?).
2. The phis are definitions: s1 = phi(s0, ?), i1 = phi(i0, ?). The use i < n reads i1.
3. body reads i1. No definitions. Its dominator-tree children are then, else and end; the walk visits them in that order.
4. s2 = s1 + i1. Fill end's phi for the edge from then: phi(s2, ?). Leaving then pops s2.
5. s3 = s1 - 1. Fill end's phi for the edge from else: phi(s2, s3). Leaving else pops s3.
6. s4 = phi(s2, s3) and i2 = i1 + 1. Fill cond's back-edge operands: s1 = phi(s0, s4), i1 = phi(i0, i2). Leaving end pops s4 and i2.
7. exit is a child of cond, so the top of s is s1: return s1. Every operand is filled; this matches LLVM's %s.0, %s.1 and %i.0.

That is the classic route: build a CFG with ordinary mutable variables first, then compute dominators, frontiers and (for pruned form) liveness, then rename. LLVM takes this route in a disguised way. Clang emits every local variable as a stack slot (`alloca`, `load`, `store`), which is not SSA, and mem2reg later promotes the slots to SSA values.

Braun, Buchwald, Hack, Leissa, Mallon and Zwinkau's *Simple and Efficient Construction of Static Single Assignment Form* (CC 2013) builds SSA directly while translating an abstract syntax tree or bytecode, with no prior analysis. Their key operation is reading a variable:

- If the current block already assigned it, use that value.
- If the block has one predecessor, read the variable there (recursively).
- Otherwise create a phi in this block, record it as the variable's value (this breaks cycles through loops), and fill its operands by reading the variable in each predecessor.

Loops create a complication: while translating a loop header, its back edge does not exist yet. Braun et al. call a block **sealed** once all its predecessors are known. Reading a variable in an unsealed block creates an *incomplete* phi; when the block is sealed (after the loop body is translated), the missing operands are filled in.

This eagerly creates some phis that turn out to be unnecessary, so after filling a phi they try to remove it. A phi is **trivial** if its operands are only itself and one other value v, any number of times: `p = phi(n, p)` just means n. Replace every use of p by v, then recheck the phis that used p, because they may have become trivial too. The paper proves the result is pruned SSA for every program and minimal SSA for reducible control flow. Cranelift, the code generator in Wasmtime, builds its SSA with this algorithm (its `cranelift-frontend` crate cites the paper).

**Animation: Braun et al.: reading n in the loop makes a phi that proves trivial**
1. entry assigns n0.
2. cond is not sealed, so reading n creates an incomplete phi p and records p as n's value in cond.
3. In this smaller loop, end has one predecessor, cond, so reading n in end would give p. end jumps back to cond.
4. Sealing cond fills p's operands by reading n in each predecessor: n0 from entry, p itself from end.
5. p = phi(n0, p) is trivial: apart from itself it has one value. Every use of p becomes n0 and the phi is deleted.

> **warn:** Misconception: "SSA construction needs a CFG and dominator tree first." Cytron et al.'s algorithm does, but Braun et al. construct SSA in a single pass during translation, which is why bytecode compilers and JITs favour it. On reducible code both give minimal SSA; Braun's is also pruned, while Cytron's needs liveness (lesson 4) to drop dead phis.

> **key:** Renaming walks the dominator tree with a stack per variable, filling phi operands from each predecessor. Braun et al. skip the analyses: read variables recursively through predecessors, create phis at joins, fill them when a block is sealed, and delete trivial phis.

**Quiz:** Which phi is trivial and can be replaced?
A. `b = phi(x, b, x)`
B. `c = phi(b, d)` where d = b + 1
C. `d = phi(0, 1)`
D. `a = phi(x, y)` with x and y different values

*Answer:* A. `b = phi(x, b, x)`. A phi is trivial when, apart from references to itself, it merges a single value. `phi(x, b, x)` merges only x (b is itself), so every use of b can be replaced by x. The others merge two genuinely different values.

## Lesson 6: Dataflow analysis: liveness as a fixed point

Register allocation needs one fact above all: at each point in the program, which values will still be read later? A variable is **live** at a point if some path from that point reaches a use of it without passing a new assignment first. If x is dead at a point, its register can be reused there.

Tiny example: in `a = 1; b = a + 2; a = 5; return a + b;`, the first value of a is live from its assignment until `b = a + 2`, then dead, because the next thing that happens to a is a new assignment. A register holding the first a is free after line 2.

Liveness is computed per block from two local facts:

- **use[b]**: variables read in b before any assignment in b.
- **def[b]**: variables assigned in b.

Then two equations tie blocks together. What is live leaving b is whatever is live entering any successor. What is live entering b is what b uses, plus what is live leaving b that b does not overwrite. Information flows *backward*, from uses toward definitions, and merges with *union*, because live on *some* path is enough.

For loop.c (with the if test written as `t = i & 1`): entry defines s and i; cond uses i and n; body uses i and defines t; then uses s and i and defines s; else uses and defines s; end uses and defines i; exit uses s.

$$
\mathrm{OUT}[b] = \bigcup_{s \,\in\, \mathrm{succ}(b)} \mathrm{IN}[s], \qquad \mathrm{IN}[b] = \mathrm{use}[b] \,\cup\, \big(\mathrm{OUT}[b] \setminus \mathrm{def}[b]\big)
$$
*The liveness equations. Start every set empty and recompute blocks until no set changes.*

**Animation: Liveness of loop.c, visiting blocks in reverse order (exit first)**
1. All sets start empty: the least possible answer. Each step can only add variables.
2. Pass 1 runs exit, end, else, then, body, cond, entry. exit uses s. end's successor cond has not been computed yet, so end only sees its own use of i.
3. Still pass 1: then and else see end's IN = {i} and add s from their own uses. body adds nothing new, but carries s and i up.
4. End of pass 1: cond adds n from its own use; entry kills s and i (it defines them), leaving only n live on entry.
5. Pass 2: now end sees cond's IN = {i, n, s}, and that flows back around the loop. n is live everywhere inside the loop because the test reads it every trip.
6. Pass 3 changes nothing: fixed point. Note t never appears: it is defined and used inside body, so it never crosses a block boundary.

```
succ = {"entry": ["cond"], "cond": ["body", "exit"], "body": ["then", "else"],
        "then": ["end"], "else": ["end"], "end": ["cond"], "exit": []}
use = {"entry": "", "cond": "in", "body": "i", "then": "si",
       "else": "s", "end": "i", "exit": "s"}
defs = {"entry": "si", "cond": "", "body": "t", "then": "s",
        "else": "s", "end": "i", "exit": ""}
order = ["exit", "end", "else", "then", "body", "cond", "entry"]  # reverse
IN = {b: set() for b in succ}; OUT = {b: set() for b in succ}
changed, passes = True, 0
while changed:
    changed, passes = False, passes + 1
    for b in order:
        out = set().union(*(IN[s] for s in succ[b]))
        inn = set(use[b]) | (out - set(defs[b]))
        if (inn, out) != (IN[b], OUT[b]):
            IN[b], OUT[b], changed = inn, out, True
print("passes:", passes)
for b in reversed(order):
    print(f"{b:6} in={''.join(sorted(IN[b])):4} out={''.join(sorted(OUT[b]))}")

# Output:
# passes: 3
# entry  in=n    out=ins
# cond   in=ins  out=ins
# body   in=ins  out=ins
# then   in=ins  out=ins
# else   in=ins  out=ins
# end    in=ins  out=ins
# exit   in=s    out=
```
*Round-robin liveness. Visiting in forward order (entry first) instead needed 5 passes on the same CFG: a backward problem converges fastest when blocks come after their successors, as in this order or in postorder (also 3 passes).*

This is one instance of a general recipe, the **dataflow framework**:

- A set of facts per program point, ordered so that "more" is less precise (here: more live variables).
- A **transfer function** per block that maps facts on one side to facts on the other (here: use plus OUT minus def). It must be **monotone**: more input facts never give fewer output facts.
- A **meet** that combines facts where paths join (union or intersection).
- Iterate from the starting value until nothing changes, the **fixed point**. With finitely many facts and monotone functions each set can only grow (or only shrink) a bounded number of times, so the loop terminates.

Choose the direction and the meet, and the same loop computes many analyses: **liveness** (backward, union), **reaching definitions**, which definitions may reach a point (forward, union), **available expressions**, which computations are already done on every path (forward, intersection), and lesson 3's dominators (forward, intersection). Real compilers use a **worklist**: only blocks whose inputs changed are recomputed.

**Predict:** In SSA form, a value has exactly one definition. Where can an SSA value be live? Can it be live in a block its definition does not dominate?

*Answer:* It can only be live at points its definition dominates (apart from phi operands). Every use of an SSA value must be dominated by its definition, and a phi operand counts as used at the end of the matching predecessor: LLVM's reference manual says the use of each incoming value is deemed to occur on the edge from that predecessor. So the live range of an SSA value is a connected region hanging below its definition in the dominator tree. Lesson 13 shows why this shape makes register allocation easier.

> **warn:** Misconception: "liveness is about whether a variable has a value." It is about the future: will this value be read again before being overwritten? A variable can hold a perfectly good value and be dead, which is exactly when its register can be reused.

> **key:** Dataflow analysis = facts + monotone transfer functions + a meet at joins, iterated to a fixed point. Liveness is backward with union: OUT is the union of successors' IN, and IN = use plus (OUT minus def).

**Quiz:** Why is n live on entry to entry, even though n is never assigned in the function?
A. It is a mistake; n should be dead in entry
B. Because every parameter is always live everywhere
C. Because a path from entry reaches cond, which reads n, with no assignment to n in between
D. Because n is used in exit

*Answer:* C. Because a path from entry reaches cond, which reads n, with no assignment to n in between. Liveness only asks whether some path reaches a use before a redefinition. entry flows to cond, which reads n, and nothing on that path assigns n. A parameter that is never read would be dead everywhere.

**Quiz:** Available expressions asks: has `x + y` been computed on every path to this point, with no later change to x or y? Which combination is right?
A. Forward analysis, intersection at joins
B. Forward analysis, union at joins
C. Backward analysis, intersection at joins
D. Backward analysis, union at joins

*Answer:* A. Forward analysis, intersection at joins. Facts flow from earlier computations to later points, so it is forward. "On every path" means a fact survives a join only if it holds on all incoming edges: intersection. Liveness, by contrast, is backward and uses union ("on some path").

## Lesson 7: Constant propagation on SSA: lattices and optimistic SCCP

Here is a function where every value of x is 1, but proving it takes a little courage:

```
int g(int n) {
    int x = 1;
    for (int i = 0; i < n; i++)
        if (x != 1) x = 2;
    return x;
}
```

x starts at 1. The only assignment that could change it runs when x != 1, which never happens, so g always returns 1. But in SSA form, the loop header has `%x.0 = phi [1, entry], [%x.1, latch]`, and `%x.1` might be 2 if the if body ran. A compiler that only folds what it already knows to be constant is stuck in a circle: it cannot prove the branch never runs until it knows x is 1, and it cannot know x is 1 until it proves the branch never runs.

Constant propagation tracks, for each SSA value, an element of a small **lattice** (a set of facts ordered by precision, with a rule for combining two facts):

- **top**: no information yet, "might still turn out to be any single constant".
- **a constant c**: every execution seen so far gives c.
- **bottom** (LLVM calls it *overdefined*): the value can differ between executions.

Combining two facts at a phi (the **meet**) moves down: top meet c = c; c meet c = c; c meet d (d different) = bottom; anything meet bottom = bottom. Values only ever move downward, at most two steps, which is why the iteration terminates.

$$
\top \;\sqcap\; c = c, \qquad c \sqcap c = c, \qquad c \sqcap d = \bot \;(c \ne d), \qquad x \sqcap \bot = \bot
$$
*The meet for constant propagation: top is "unknown so far", bottom is "not a constant".*

**Sparse conditional constant propagation (SCCP)**, published by Wegman and Zadeck in 1991, breaks the circle by being optimistic about both values and code. The header comment of LLVM's SCCP pass summarizes its behaviour in four lines: it assumes values are constant unless proven otherwise, assumes basic blocks are dead unless proven otherwise, proves values to be constant and replaces them with constants, and proves conditional branches to be unconditional.

Two worklists drive it. A **CFG worklist** of edges that have become executable, and an **SSA worklist** of values whose lattice element changed, so only their users are revisited (that is the *sparse* part: it follows SSA def-use links instead of re-sweeping every block). Crucially, a phi meets only the operands that arrive along *executable* edges.

**Animation: SCCP on g(): optimistic values and optimistic reachability**
1. Start: only entry is executable; every value is top.
2. Only the edge from entry is executable, so x.0 = meet(1) = 1. The back edge from for.inc is not executable yet and is ignored.
3. n is a parameter, so cmp is bottom and both successors, for.body and for.end, become executable.
4. cmp1 = (1 != 1) = false, a constant. Only the false edge, to if.end, becomes executable. if.then stays dead.
5. x.1 meets only executable operands: the for.body edge, giving x.0 = 1. The 2 from if.then never counts.
6. for.inc makes the back edge executable; x.0 = meet(1, 1) = 1. Nothing else changes: fixed point. ret %x.0 becomes ret 1.

```
$ opt -S -passes=sccp g.ll        # g.ll = mem2reg output of g()
for.body:
  br label %if.end
if.end:
  br label %for.inc
...
for.end:
  ret i32 1

$ opt -S -passes=instcombine g.ll
for.cond:
  %x.0 = phi i32 [ 1, %entry ], [ %x.1, %for.inc ]
...
for.end:
  ret i32 %x.0
```
*Real LLVM 22 output, trimmed. sccp proves the return value is 1 and turns the conditional branch into an unconditional one; instcombine, which simplifies instruction by instruction without the optimistic assumption, keeps the phi and returns %x.0.*

Why does optimism win? A **pessimistic** analysis starts every value at bottom ("could be anything") and tries to raise it; at the loop header it sees `phi(1, unknown)`, gives up, and never revisits. An **optimistic** analysis starts at top and only moves down when forced. It assumes the back edge brings nothing new until it does, so a loop that merely preserves a constant stays constant. Both answers are safe fixed points; the optimistic one is the more precise of the two.

The cost of optimism is that you must run to the fixed point before using any result: midway, a value marked constant may still drop to bottom. A pessimistic analysis can stop early and still be correct.

> **warn:** Misconception: "constant propagation and dead code elimination done one after the other find the same constants." Separately, neither can start: the branch looks live because x might be 2, and x might be 2 because the branch looks live. SCCP decides reachability and constants together, which is strictly more powerful than alternating the two.

> **key:** SCCP tracks top, constant or bottom per SSA value and executable or not per CFG edge, starting optimistic on both. Phis meet only operands from executable edges. That finds constants that survive loops, which separate passes miss.

**Quiz:** A loop header has `%v = phi [5, %entry], [%w, %latch]` and the latch computes `%w = add %v, 0`. What does SCCP conclude for %v?
A. It depends on the trip count
B. bottom, because of the loop
C. 5, because %w = 5 + 0 = 5 keeps the phi's operands equal
D. top, because %w is never computed

*Answer:* C. 5, because %w = 5 + 0 = 5 keeps the phi's operands equal. Start: %v = meet(5) = 5 (back edge not yet executable). Then %w = 5 + 0 = 5. When the back edge becomes executable, %v = meet(5, 5) = 5. Nothing drops, so %v is the constant 5.

## Lesson 8: Writing an LLVM pass that reads phis and the dominator tree

Everything so far you can now see from inside the compiler. LLVM is built from passes, and you can write one, load it into `opt` as a plugin, and run it on any IR without rebuilding LLVM.

A pass under LLVM's **new pass manager** is a class with a `run` method. A function pass receives the `Function` and a `FunctionAnalysisManager`, which hands out **analyses** on request: `FAM.getResult<DominatorTreeAnalysis>(F)` computes the dominator tree the first time anyone asks and returns the cached copy afterwards. The pass returns a `PreservedAnalyses` object saying which cached analyses are still valid after it ran.

Our pass changes nothing; for each block it prints how many phis it has and its immediate dominator.

```
#include "llvm/IR/Dominators.h"
#include "llvm/IR/Instructions.h"
#include "llvm/IR/PassManager.h"
#include "llvm/Passes/PassBuilder.h"
#include "llvm/Plugins/PassPlugin.h"  // llvm/Passes/ before LLVM 22
#include "llvm/Support/raw_ostream.h"
using namespace llvm;

struct CountPhis : PassInfoMixin<CountPhis> {
  PreservedAnalyses run(Function &F, FunctionAnalysisManager &FAM) {
    auto &DT = FAM.getResult<DominatorTreeAnalysis>(F);
    for (BasicBlock &BB : F) {
      unsigned Phis = 0;
      for (PHINode &P : BB.phis()) { (void)P; ++Phis; }
      auto *IDom = DT.getNode(&BB)->getIDom();
      errs() << F.getName() << " " << BB.getName() << ": " << Phis
             << " phi, idom "
             << (IDom ? IDom->getBlock()->getName() : "none") << "\n";
    }
    return PreservedAnalyses::all();   // we changed nothing
  }
};

extern "C" LLVM_ATTRIBUTE_WEAK PassPluginLibraryInfo
llvmGetPassPluginInfo() {
  return {LLVM_PLUGIN_API_VERSION, "CountPhis", "0.1",
          [](PassBuilder &PB) {
    PB.registerPipelineParsingCallback(
        [](StringRef Name, FunctionPassManager &FPM,
           ArrayRef<PassBuilder::PipelineElement>) {
          if (Name != "count-phis") return false;
          FPM.addPass(CountPhis());
          return true;
        });
  }};
}
```
*CountPhis.cpp, built against Homebrew LLVM 22.1.5. The plugin entry point registers the name count-phis so it can appear in a -passes pipeline.*

```
$ clang++ -shared -fPIC -std=c++17 -fno-rtti $(llvm-config --cxxflags) \
    -undefined dynamic_lookup CountPhis.cpp -o CountPhis.dylib   # macOS
$ clang -O0 -Xclang -disable-O0-optnone -fno-discard-value-names \
    -S -emit-llvm loop.c -o loop0.ll
$ opt -load-pass-plugin=./CountPhis.dylib -passes='mem2reg,count-phis' \
    -disable-output loop0.ll
f entry: 0 phi, idom none
f while.cond: 2 phi, idom entry
f while.body: 0 phi, idom while.cond
f if.then: 0 phi, idom while.body
f if.else: 0 phi, idom while.body
f if.end: 1 phi, idom while.body
f while.end: 0 phi, idom while.cond
```
*Real build and run. The output confirms lessons 3 and 4: phis only in while.cond (s and i) and if.end (s), and the same immediate dominators. On Linux, drop -undefined dynamic_lookup and name the output .so.*

**Animation: How opt runs the pipeline mem2reg,count-phis**
1. opt loads the plugin, which registers the pipeline name count-phis through a callback.
2. mem2reg runs first. It needs the dominator tree too (to place phis), so the analysis manager computes and caches it.
3. mem2reg rewrites instructions but leaves the CFG alone, and declares that it preserves the CFG analyses, so the cached tree stays valid.
4. CountPhis asks for the dominator tree and gets the cached copy. It returns PreservedAnalyses::all(): nothing needs recomputing.

The `PreservedAnalyses` contract is where real passes go wrong. If your pass deletes a block or redirects a branch and still returns `all()`, the manager keeps the stale dominator tree, and the next pass that asks for it gets wrong answers, typically surfacing much later as a crash or a miscompile far from your code. A pass that changes the IR returns `PreservedAnalyses::none()`, or a set listing only what it kept intact (for example, everything that depends only on the CFG, when it touched instructions but no edges).

Useful next steps from here: `F.getEntryBlock()`, `DT.dominates(A, B)` for dominance queries, `I.users()` to walk SSA def-use chains (the sparse edges SCCP follows), and `opt -passes='print<domtree>'` to compare against your own output. The LLVM guide *Writing an LLVM Pass* builds the same kind of pass inside the LLVM tree, and its FAQ section covers registering it as a plugin.

> **warn:** Misconception: "my pass can keep pointers to analysis results across runs." Analysis results belong to the manager and are invalidated whenever a pass reports it did not preserve them. Ask for the result inside run each time; the cache makes that cheap.

> **key:** A new-pass-manager function pass is a run(Function&, FunctionAnalysisManager&) method. Analyses come from the manager on demand and are cached; your return value tells the manager which cached results are still true.

**Quiz:** Your pass merges two basic blocks (removing one CFG edge) and returns `PreservedAnalyses::all()`. What is the most likely consequence?
A. Nothing; the manager recomputes analyses after every pass anyway
B. Later passes receive a stale cached dominator tree that still contains the deleted block, leading to wrong results or crashes
C. opt refuses to run the pass
D. The verifier fixes the dominator tree automatically

*Answer:* B. Later passes receive a stale cached dominator tree that still contains the deleted block, leading to wrong results or crashes. Caching is the point of the analysis manager: it trusts your PreservedAnalyses. Returning all() after editing the CFG leaves a dominator tree describing a CFG that no longer exists.

## Lesson 9: Leaving SSA: phi copies, critical edges, lost copies and swaps

Machines have no phi instruction. Before registers are assigned, every `x = phi(a from P1, b from P2)` must become ordinary copies. The obvious translation: put `x = a` at the end of P1 and `x = b` at the end of P2, then delete the phi. Whichever way control arrives, x holds the right value.

That works for loop.c's `if.end` phi. It fails in two classic situations, named by Briggs and colleagues and described in the SSA book's chapter on SSA destruction (*SSA-based Compiler Design*): the **lost-copy problem** and the **swap problem**.

**Critical edges and the lost copy.** A copy at the end of P1 runs on *every* edge leaving P1. If P1 has two successors and only one of them holds the phi, the copy also runs on the other path. Usually harmless, but if optimization has made the phi's own result live along that other path (the lost-copy problem: the old x is used in a successor reached from P1 by a different edge), the copy overwrites it.

The general fix is to place copies *on the edge*: when the edge is critical (lesson 2), split it by inserting a new empty block that holds the copies. Splitting adds a jump, so compilers prefer alternatives when they can. The SSA book describes **isolating** each phi instead: copy each argument into a fresh name at the end of its predecessor, and copy the phi result into the original name at the top of the block, so no long-lived name crosses the edge.

```
int h(int n) {
    int a = 1, b = 2;
    for (int i = 0; i < n; i++) {
        int t = a;  a = b;  b = t;     // swap every trip
    }
    return a - b;
}

; after mem2reg: t disappears, the swap is two phis
for.cond:
  %b.0 = phi i32 [ 2, %entry ], [ %a.0, %for.inc ]
  %a.0 = phi i32 [ 1, %entry ], [ %b.0, %for.inc ]
```
*The swap problem in real LLVM 22 output. In SSA a copy is not an instruction, so the temporary t is gone and each phi names the other as its back-edge operand.*

**The swap problem.** Translate those two phis naively: at the end of for.inc emit `b.0 = a.0` then `a.0 = b.0`. The second copy reads b.0 after the first overwrote it, so both end up with the old a. The phis were never sequential. All phis at the top of a block read their operands *simultaneously*, on the incoming edge, and then write. The correct reading is a **parallel copy**: (b.0, a.0) = (a.0, b.0).

A parallel copy becomes sequential copies by ordering them so no value is overwritten before it is read; when the copies form a cycle (a swap is a cycle of length 2), one temporary breaks it.

**Animation: Two phis on the back edge: naive copies versus a parallel copy**
1. Before the back edge: a.0 = 1, b.0 = 2. After the swap they should be a.0 = 2, b.0 = 1.
2. Naive first copy: b.0 = a.0. The old b.0 (2) is gone.
3. Naive second copy reads the new b.0. Result a.0 = 1, b.0 = 1: wrong, the swap was lost.
4. Parallel copy, sequentialized: the cycle a.0 to b.0 to a.0 needs one temporary. Save a.0 first.
5. Now overwrite a.0 from b.0, then b.0 from tmp. Correct: a.0 = 2, b.0 = 1.

LLVM's **PHIElimination** pass (its header: it "eliminates machine instruction PHI nodes by inserting copy instructions", destroying SSA) works on MIR after instruction selection and mostly does the isolating version (it also splits some critical edges). Stopping llc right after it on h shows, for the back edge, fresh virtual registers (one per phi: %14 and %15 for the swap; the counter's %16 is omitted below) filled at the end of for.inc and copied into the phi results at the top of for.cond:

```
bb.2.for.inc:
    %14:gpr32 = COPY killed %1
    %15:gpr32 = COPY killed %0
bb.1.for.cond:
    %1:gpr32 = COPY killed %15
    %0:gpr32 = COPY killed %14
```

The fresh names make every copy safe in any order. That leaves many copies, so the **register coalescer** runs next and merges the ones whose two sides never interfere (lesson 15). The final AArch64 loop keeps exactly what the swap needs: `mov w11, w10` in the header, then `mov w10, w9` and `mov w9, w11` in the latch, with w11 as the temporary (on aarch64-linux-gnu; for Apple targets clang prints the same copies as x-register moves).

> **warn:** Misconception: "phis in a block run one after another, top to bottom." They all read on the incoming edge and write together. A phi may even use another phi of the same block as its back-edge operand, as in the swap. Any translation that sequentializes them must respect that.

> **key:** Leaving SSA turns each phi into copies on the incoming edges. Copies on critical edges need a split block or phi isolation; copies for several phis form a parallel copy that is sequentialized carefully, using a temporary for cycles. The coalescer then removes most copies.

**Quiz:** Three phis at the top of a block get these operands on one edge: x = y, y = z, z = x (a cycle of three). What is the minimum number of extra temporaries needed to sequentialize the copies correctly?
A. Two
B. Three
C. Zero, any order works
D. One

*Answer:* D. One. One temporary breaks any single cycle: tmp = x; x = y; y = z; z = tmp. Each copy then reads a value that has not been overwritten yet. Some machines can also swap registers directly (x86 has xchg), avoiding even that temporary.

## Lesson 10: Instruction selection as tree tiling: greedy versus optimal

Write the computation `load(a * b + c)`, read the word at address a times b plus c, as a tree: LOAD at the root, ADD below it, MUL and c below that. A machine instruction covers a small piece of such a tree. A plain load covers just LOAD. A load with register-plus-register addressing (AArch64 `ldr w0, [x1, x2]`) covers LOAD and the ADD under it. A multiply-add covers ADD with a MUL as one operand.

**Instruction selection** is then **tiling**: choose instruction patterns (tiles) that cover every operation node exactly once, so that each tile's inputs are produced by the tiles below it. Different tilings give different instruction sequences, and the goal is the cheapest.

To compare tilings we need costs. This lesson uses a **toy cost model** (cycles, made-up but plausible):

- `add`: ADD of two registers, cost 1
- `mul`: MUL, cost 3
- `madd`: ADD(MUL(x, y), z), cost 3
- `ldr`: LOAD(x), cost 4
- `ldr+reg`: LOAD(ADD(x, y)), cost 5 (pretend the indexed form is one cycle slower)

Real costs depend on the CPU core and are richer than one number per instruction; the point is the method.

**Animation: Tiling load(a * b + c): greedy picks the biggest tile first**
1. The expression tree. a, b and c are already in registers; the three operation nodes need tiles.
2. Greedy (maximal munch): at the root, take the largest tile that matches. ldr+reg covers LOAD and ADD, two nodes.
3. What is left is the MUL, which needs its own mul: cost 3. Greedy total: 5 + 3 = 8.
4. Dynamic programming, bottom-up. MUL: the only tile is mul, best cost 3.
5. ADD: either add (1, plus 3 for MUL below) = 4, or madd covering ADD and MUL = 3. Best 3 via madd.
6. LOAD: ldr (4) on top of ADD's best (3) = 7, or ldr+reg (5) on top of MUL's best (3) = 8. Best 7.
7. The optimal tiling is madd then ldr, cost 7, one cheaper than greedy. Grabbing the big tile at the root hid the better grouping below it.

The greedy method, often called **maximal munch**, works top-down: at each node take the biggest tile that matches, then recurse into the subtrees the tile leaves uncovered. It is fast and gives tilings where no two neighbouring tiles could be merged into a single tile, but, as the figure shows, not always the cheapest.

The **dynamic programming (DP)** method works bottom-up. For every node it records the cheapest cost of computing that node into a register, trying every tile that matches there: the tile's cost plus the best costs already recorded for the subtrees at the tile's leaves. A second, top-down pass emits the winning tiles. Fraser, Hanson and Proebsting's iburg paper (1992) describes code-generator generators built this way: they read tree patterns with costs and generate a matcher that makes one bottom-up pass to find a minimum-cost cover and a second pass to emit code.

```
TILES = [("add",  ("ADD", "_", "_"), 1), ("mul", ("MUL", "_", "_"), 3),
         ("madd", ("ADD", ("MUL", "_", "_"), "_"), 3),
         ("ldr",  ("LOAD", "_"), 4), ("ldr+reg", ("LOAD", ("ADD", "_", "_")), 5)]

def match(p, t, holes):            # "_" matches any subtree
    if p == "_": holes.append(t); return True
    if t[0] != p[0] or len(t) != len(p): return False
    return all(match(pc, tc, holes) for pc, tc in zip(p[1:], t[1:]))

def best(t):                       # min cost to compute t into a register
    if t[0] == "REG": return 0, []
    out = None
    for name, pat, cost in TILES:
        holes = []
        if match(pat, t, holes):
            subs = [best(h) for h in holes]
            c = cost + sum(s[0] for s in subs)
            if out is None or c < out[0]:
                out = (c, [x for s in subs for x in s[1]] + [name])
    return out

R = lambda n: ("REG", n)
tree = ("LOAD", ("ADD", ("MUL", R("a"), R("b")), R("c")))
print(best(tree))
# Output: (7, ['madd', 'ldr'])
```
*The dynamic-programming tiler on the toy cost table (a trimmed version of the script used for the figure; it also printed 8 for greedy). A real generator memoizes best() per node so each node is solved once.*

Where does LLVM stand? Its SelectionDAG selector is generated by TableGen (LLVM's tool that turns declarative target descriptions into C++ tables and code) from patterns in each target's .td files (lesson 11). The emitter (DAGISelEmitter.cpp) sorts candidate patterns so that, in its own comment, "we want to match maximal patterns first and lowest cost within a particular complexity": a greedy, biggest-first rule like maximal munch, applied while walking the DAG. Targets compensate for greedy's blind spots with combines that run before and after selection, which is how lesson 1's `madd` arose (lesson 11 traces it).

Two more practical wrinkles. Real IR is a **directed acyclic graph (DAG)**, not a tree: a value used twice (a common subexpression) is one node with two parents, and tiling must decide whether to compute it once into a register or duplicate it into both tiles. Finding the cheapest tiling of a DAG is NP-complete, one reason production selectors use greedy rules. And selection works one basic block at a time in SelectionDAG, so patterns cannot span a branch.

> **warn:** Misconception: "the biggest instruction is always best." A big tile can force expensive tiles underneath, as ldr+reg did here. Only comparing whole tilings, which dynamic programming does efficiently, guarantees the minimum under the cost model.

> **key:** Instruction selection covers the IR tree with instruction patterns. Maximal munch takes the biggest tile top-down; dynamic programming computes the cheapest cover bottom-up and is optimal for trees under its cost model.

**Quiz:** Change the toy model so `ldr+reg` costs 4, the same as `ldr`. What do greedy and dynamic programming now pick for load(a * b + c), and what do they cost?
A. DP picks madd then ldr at cost 6
B. Greedy: ldr+reg then mul, 7. DP: madd then ldr, 7, a tie
C. Greedy: madd then ldr, 7. DP: ldr+reg then mul, 7
D. Both pick ldr+reg then mul at cost 8

*Answer:* B. Greedy: ldr+reg then mul, 7. DP: madd then ldr, 7, a tie. Greedy still grabs ldr+reg (4) and adds mul (3): 7. DP compares ldr (4) plus best(ADD) (3) = 7 against ldr+reg (4) plus best(MUL) (3) = 7. Equal costs: both are optimal under this model.

## Lesson 11: Instruction selection in LLVM: SelectionDAG, legalizing, GlobalISel

LLVM has two instruction selection frameworks. **SelectionDAG** is the long-standing one and the default at -O2 on x86-64 and AArch64. **GlobalISel** is the newer one, which AArch64 already uses at -O0 (llc's pass list there shows IRTranslator, Legalizer, RegBankSelect and InstructionSelect). A third, **FastISel**, is a quick selector for unoptimized builds; GlobalISel's documentation describes itself as intended to replace both SelectionDAG and FastISel.

LLVM's code generator documentation lists the SelectionDAG steps for each basic block:

1. **Build** an initial DAG from the block's IR.
2. **Optimize** (the DAG combiner).
3. **Legalize types**: remove types the target does not support.
4. Optimize again.
5. **Legalize operations**: remove operations the target does not support.
6. Optimize again.
7. **Select** target instructions by pattern matching.
8. **Schedule** the selected DAG into a linear order of machine instructions.

**Animation: SelectionDAG pipeline for one basic block**
1. One DAG per basic block: nodes are operations, edges are data (and ordering) dependences.
2. Legalize types: a 64-bit add on 32-bit RISC-V is split into 32-bit halves, with the carry computed by sltu, since RISC-V has no flags.
3. Legalize operations: a divide on a core without a divide instruction becomes a library call.
4. The combiner runs between steps, rewriting patterns into cheaper ones, such as divide-by-constant into multiply-and-shift.
5. Select matches target patterns and produces MIR on virtual registers, still in SSA form.

```
; add i64 on riscv32 (32-bit registers): legalize types
add64:
	add	a1, a1, a3        # high halves
	add	a2, a0, a2        # low halves
	sltu	a0, a2, a0        # carry = (low sum < low a), unsigned
	add	a1, a1, a0        # add carry into high half
	mv	a0, a2
	ret

; udiv i32 on riscv32 without the M extension: legalize ops
div7:
	li	a1, 7
	tail	__udivsi3          # runtime library routine

; udiv i32 %x, 7 on AArch64: DAG combine, no divide at all
div7:
	mov	w8, #18725
	movk	w8, #9362, lsl #16     # w8 = 0x24924925
	umull	x8, w0, w8
	lsr	x8, x8, #32            # t = high 32 bits of x * magic
	sub	w9, w0, w8
	add	w8, w8, w9, lsr #1
	lsr	w0, w8, #2             # (t + (x - t) / 2) / 4
```
*Real llc 22 output (comments added). A script checked the AArch64 sequence against x / 7 on 100,000 random 32-bit inputs plus edge cases, with no mismatch. The RISC-V M extension is the optional integer multiply and divide instruction set.*

Now lesson 1's `madd`. The IR was `%t = add i32 %b, 1`, `%r = mul i32 %t, %a`. Stopping llc at each pass shows three steps:

- After `finalize-isel` the MIR is `%2:gpr32 = MADDWrrr %0, %1, $wzr` and `%3:gpr32 = ADDWrr %0, killed %2`. The DAG combiner had distributed (b + 1) times a into a times b plus a. AArch64 has no separate integer multiply encoding: `mul` is an alias of `madd` with the zero register `wzr` as the addend, which is why the multiply already appears as MADDWrrr.
- Several Machine IR passes later, the **Machine InstCombiner** (`-stop-after=machine-combiner`) fuses the pair into `%3:gpr32 = MADDWrrr %0, %1, %0`.
- After allocation that prints as `madd w0, w0, w1, w0`.

So "instruction selection" in practice is a team: DAG combines before matching, greedy pattern matching, and machine-level combiners after it.

```
# llc -O0 -global-isel -stop-after=<pass>, same IR, AArch64
irtranslator:   %2:_(s32) = G_CONSTANT i32 1
                %3:_(s32) = G_ADD %1, %2
                %4:_(s32) = G_MUL %3, %0
legalizer:      (unchanged: s32 add and mul are legal on AArch64)
regbankselect:  %3:gpr(s32) = G_ADD %1, %2
                %4:gpr(s32) = G_MUL %3, %0
instruction-select:
                %3:gpr32common = ADDWri %1, 1, 0
                %4:gpr32 = MADDWrrr %3, %0, $wzr
final asm:      add w8, w1, #1
                mul w0, w8, w0
```
*GlobalISel step by step (real output, trimmed). Generic opcodes (G_ADD) with plain bit-width types (s32) are refined in place: legal, then assigned to a register bank (gpr versus floating point), then selected. At -O0 nothing fuses the pair.*

GlobalISel's documentation gives three reasons for its existence. **Performance**: SelectionDAG builds a separate graph IR per block, which costs compile time, while GlobalISel works directly on MIR. **Granularity**: SelectionDAG and FastISel see one basic block at a time; GlobalISel works on the whole function. **Modularity**: the fast and optimizing selectors share one core pipeline instead of two unrelated code bases.

The cost of "one block at a time" is real: SelectionDAG cannot match a pattern whose pieces sit in different blocks, which is why LLVM runs IR-level preparation passes such as CodeGenPrepare to sink address computations next to their uses before selection.

> **warn:** Misconception: "legalization means checking that the program is valid." It means rewriting operations and types the target cannot execute natively into ones it can: splitting wide integers, expanding unsupported operations into sequences, or calling runtime library routines.

> **key:** SelectionDAG builds a DAG per block, legalizes types and operations for the target, combines, then pattern-matches TableGen patterns into MIR. GlobalISel does the same jobs as passes over whole-function generic MIR. Combines before and after matching do much of the real work.

**Quiz:** On a 32-bit RISC-V core without the M extension, why does `udiv i32 %x, 7` become `tail __udivsi3`, while on AArch64 it becomes a multiply and shifts?
A. The RISC-V target cannot divide in hardware, so legalization expands the operation to a library call; on AArch64 the DAG combiner replaces division by a constant with a cheaper multiply-high sequence
B. AArch64 has no divide instruction
C. Clang chooses the runtime library based on the operating system
D. RISC-V lacks a 32-bit register file

*Answer:* A. The RISC-V target cannot divide in hardware, so legalization expands the operation to a library call; on AArch64 the DAG combiner replaces division by a constant with a cheaper multiply-high sequence. Legalize operations turns operations the target lacks into something it has; here, a call to the compiler runtime. AArch64 does have udiv, but the combiner knows a multiply by a magic constant plus shifts is faster than a hardware divide when the divisor is a known constant.

## Lesson 12: Instruction scheduling: list scheduling and register pressure

Instructions take time to produce results. In this lesson's toy machine a load result is ready 4 cycles after the load starts, a multiply after 3, an add after 1. The machine is **in-order** and **single-issue**: it starts at most one instruction per cycle, in program order, and an instruction waits until its inputs are ready.

Take six instructions: `a = load [p]`, `b = load [p+8]`, `c = a * b`, `d = load [q]`, `e = d + 1`, `f = c + e`. In this order, the multiply waits for b until cycle 5, then the third load cannot start until 6, and its add waits until 10. Everything is done at cycle 12. Yet the load of d does not depend on a, b or c at all.

A scheduler builds the **dependence DAG**: an edge from each instruction to each instruction that reads its result, labelled with the latency. Here: a and b feed c, d feeds e, c and e feed f. Any order that respects the edges computes the same values.

**List scheduling**, the standard algorithm, fills cycles one at a time from a list of *ready* instructions (all of whose predecessors are scheduled). When several are ready, a **priority** picks one. The classic priority is the **critical path**: the longest latency-weighted path from the instruction to the end of the DAG. Here a and b have priority 8 (load 4, mul 3, add 1), d has 6, c has 4, e has 2, f has 1. So the scheduler issues a, b, then d before c, overlapping the third load with the first two.

**Animation: Source order versus list-scheduled order (toy in-order machine)**
1. Source order: a, b start in cycles 0 and 1. c must wait for b, ready at 5.
2. The load of d is stuck behind c in program order, starts at 6, and e waits for it until 10. Done at 12.
3. List scheduling by critical path issues a, b, d in cycles 0, 1, 2: three loads in flight at once.
4. c starts at 5, e at 6 (d ready), f at 8 when c is ready. Done at 9 instead of 12, with the same instructions.

The speedup has a price in registers. Count the values alive between instructions. In source order the most at any moment is 2 (after the second load: a and b; later c and d, then c and e). In the scheduled order, after the third load a, b and d are all waiting: 3 at once. Starting work early means holding more results at the same time.

That is the central tension of the back end. Schedule before register allocation and you can raise **register pressure** (the number of simultaneously live values) beyond the register count, forcing spills that cost far more than the stall you removed. Allocate first and the register assignment adds false dependences (two unrelated values that happen to share a register must stay in order), which limits scheduling. LLVM schedules twice: the **Machine Instruction Scheduler** before allocation, whose strategy weighs latency against register pressure, and the **PostRA Machine Instruction Scheduler** after it, on physical registers.

**Predict:** An out-of-order core (most desktop and server CPUs) reorders instructions in hardware, within a window of upcoming instructions. Does that make compiler scheduling useless on such cores?

*Answer:* Not useless, but less decisive. Hardware sees a window of instructions and renames registers, so it hides many stalls a static schedule would leave, and it adapts to latencies (like cache misses) the compiler cannot know. Compiler scheduling still matters for in-order cores (many embedded and efficiency cores), for keeping register pressure low so fewer spills occur, and for long dependence chains that exceed the hardware window. This is one reason LLVM's pre-RA scheduler tracks register pressure and not only latency.

> **warn:** Misconception: "scheduling only changes speed, so more aggressive is always better." Aggressive scheduling stretches live ranges. On a register-starved target that can turn a few saved cycles into spill stores and reloads inside a loop.

> **key:** List scheduling repeatedly issues the highest-priority ready instruction, usually by critical path, to overlap latencies. Doing so lengthens live ranges and raises register pressure, so schedulers must balance latency against spills.

**Quiz:** In the toy example, why did the list scheduler issue `d = load [q]` before `c = a * b`?
A. Because c needs fewer registers
B. Because loads always go first
C. Because d has a longer remaining critical path (6) than c (4), and c could not start until cycle 5 anyway
D. Because d appears earlier in the source

*Answer:* C. Because d has a longer remaining critical path (6) than c (4), and c could not start until cycle 5 anyway. At cycle 2 both c (not ready: waits for b until 5) and d (ready) are candidates by dependence. d is ready now and has priority 6 against c's 4, so it fills the otherwise idle cycle.

## Lesson 13: Live ranges, interference and MaxLive

Register allocation starts from liveness (lesson 6). The **live range** of a value is the set of program points where it is live. Two values **interfere** if their live ranges overlap: at some point both will still be read, so they cannot share a register. Values that never interfere can share one.

The **register pressure** at a point is how many values are live there; the maximum over the function is called **MaxLive**. You need at least MaxLive registers to avoid touching memory. The surprise of this lesson is that MaxLive registers are not always enough, and that SSA form fixes this.

```
p = ...
a = ...
b = ...
if (...) {
    x = 12;          // left
    y = b;
} else {
    x = 42 + b;      // right
    y = a;
}
return x + y + p;
```
*The example from the register allocation chapter of the SSA book (Bouchez, Hack and Rastello). The interferences and counts in this lesson were recomputed with a liveness script.*

Work out what is live. Entering the if: p, a and b. On the left, after `x = 12`: p, b (still needed by `y = b`) and x. On the right, after `x = 42 + b`: p, a (still needed by `y = a`) and x. At the return: p, x and y. At no point are more than **3** values live, so MaxLive = 3.

The interference graph, though, contains a **clique** (a set of nodes all connected to each other) of four: a, b, p and x. a and b interfere at the branch; both interfere with p; x interferes with b on the left and with a on the right. A clique of four needs four different registers. The problem is that the single name x stands for two separate values, one per branch, glued together into one live range.

**Animation: Interference before and after SSA splits x and y**
1. Non-SSA interference graph: 5 values, 8 edges. Every node also interferes with p (p is live throughout).
2. a, b, p and x are pairwise connected: a 4-clique, so 4 registers are needed even though at most 3 values are ever live at once.
3. In SSA, each branch defines its own x1 or x2 (and y1, y2), merged by phis into x3 and y3 at the return. x1 only meets b; x2 only meets a. (Edges to p are omitted for clarity.)
4. A 3-coloring found by the simplify-and-select method of the next lesson: p in r1; a, x1, y2 and y3 in r0; b, y1, x2 and x3 in r2. No clique larger than 3 remains.

Why does SSA help? In SSA every use is dominated by its single definition, so a live range is a connected region hanging below its definition in the dominator tree: it can branch downward but never merge two roots. The SSA book puts it this way: live ranges become tree-shaped. Their interference graphs are **chordal** (every cycle of four or more nodes has a shortcut edge), and chordal graphs can always be colored with as many colors as their largest clique, which here equals MaxLive. The SSA book states it as a theorem: with k = MaxLive, the interference graph of SSA code can always be emptied by the simplify step of the next lesson, so the plain greedy coloring never fails.

Consequences: the **spill test becomes exact**: if MaxLive is at most the number of registers R, a spill-free coloring of the SSA program exists, and the simple greedy coloring finds it. Spilling and assignment also separate: first lower MaxLive to R, then color. The price is paid at the phis: x3 lives in r2 but x1 in r0, so leaving SSA needs a copy on the left edge. Splitting trades spills for moves.

Linear-scan allocators (lesson 16) view the function as one long straight line, with each value occupying one interval from its first to last appearance. Numbering its nine statements in order (p, a, b, the branch, x = 12, y = b, x = 42 + b, y = a, return as 1 to 9) gives intervals p [1, 9], a [2, 8], b [3, 7], x [5, 9] and y [6, 9]. At lines 6 and 7 all five intervals overlap, so linear scan would believe it needs **5** registers: a is treated as live through the whole left branch although it is never used there. The SSA book's comparison is exactly this: 5 registers for linear scan, 4 for graph coloring, and MaxLive = 3 once live ranges are split.

**Predict:** In the SSA version, x1 sits in r0 and x2 sits in r2, but the phi x3 = phi(x1, x2) got r2. Which edge needs a copy instruction when leaving SSA, and what is it?

*Answer:* Only the left edge. On the right, x2 is already in r2, where x3 lives, so no instruction is needed. On the left, x1 is in r0, so the end of the left branch needs `r2 = r0` before jumping to the return. Similarly y3 is in r0: y2 is already in r0 (right edge free) but y1 is in r2, so the left edge also needs `r0 = r2`. Those two copies on the same edge form a parallel copy (r2, r0) = (r0, r2): a swap, lesson 9's problem again, needing a temporary or a swap instruction. With p in r1, all three registers are busy, so no register is free for that temporary. A coalescing-aware assignment tries to give phi operands the same register as the phi to avoid such copies.

> **warn:** Misconception: "if at most k values are live at once, k registers always suffice." True for straight-line code and for SSA form, but not for arbitrary non-SSA programs: one variable assigned in two branches glues two values into a single live range, as x shows, raising the colors needed above MaxLive.

> **key:** Two values interfere when their live ranges overlap. MaxLive is a lower bound on registers. Under SSA, live ranges are tree-shaped, the interference graph is chordal, and MaxLive registers always suffice; leaving SSA may then need copies. SSA makes the coloring step easy, not the whole problem: choosing what to spill and which copies to coalesce stay NP-hard.

**Quiz:** A function in SSA form has MaxLive = 6 and the target has 8 usable registers. What can you conclude?
A. A spill-free register assignment exists (copies may be needed when leaving SSA)
B. Exactly 6 registers will be used, no more
C. Nothing, MaxLive says nothing about colorability
D. Spills may still be needed because graph coloring is NP-complete

*Answer:* A. A spill-free register assignment exists (copies may be needed when leaving SSA). For SSA programs the interference graph is chordal and colorable with MaxLive colors, so 6 registers suffice and 8 certainly do. NP-completeness of coloring applies to general graphs, not to these.

## Lesson 14: Graph coloring allocation: simplify, spill and select

Treat registers as colors: a register assignment is a coloring of the interference graph in which neighbours get different colors. Chaitin and colleagues built the first allocator on this idea in the PL.8 compiler, and Briggs, Cooper and Torczon's *Improvements to Graph Coloring Register Allocation* (1994) describes the resulting design in detail. Finding a k-coloring of a general graph is NP-complete, so the allocator uses a heuristic built on one observation.

**A node with fewer than k neighbours can always be colored**, whatever colors its neighbours get: at most k minus 1 colors are taken, so one is free. So remove it from the graph, color the rest, and put it back last.

That gives the two core phases:

- **Simplify**: repeatedly remove a node with fewer than k neighbours and push it on a stack. Each removal lowers its neighbours' degrees, which may make them removable too.
- **Select**: pop nodes one by one, put each back into the graph, and give it a color different from its already-colored neighbours. Each node was removable when pushed, so a color is guaranteed.

If simplify gets stuck (every remaining node has k or more neighbours), Chaitin's allocator picks a node to **spill**: keep that value in memory, inserting a store after each definition and a load before each use, then rebuild the graph and start again. Briggs et al. note that in practice the allocator rarely needs more than three trips through this loop.

**Animation: Simplify and select with k = 3 on a small graph**
1. Two triangles sharing d. Degrees: d has 4, the others 2. With k = 3, every node except d is removable right away.
2. Simplify pushes a, then c. Removing them drops d to degree 2.
3. Now d has fewer than 3 neighbours: push d, then b and e. Stack, bottom to top: a, c, d, b, e.
4. Select pops e (r0), then b (r1, since e holds r0), then d (r2, since b and e hold r0 and r1).
5. Then c (r0: only d is colored among its neighbours, with r2) and a (r1: c and d take r0 and r2). 3 colors, no spill.

Which node to spill when stuck? Spilling is paid at run time, so the allocator estimates a **spill cost** per live range: the loads and stores spilling it would add, each weighted by c times 10 to the power d, where c is the operation's cost and d its loop-nesting depth (a memory access inside a doubly nested loop counts 100 times one outside). Chaitin's rule picks the node with the smallest spill cost divided by its current degree: cheap to spill, and removing it frees many neighbours.

Briggs et al. also extended **rematerialization**: when a spilled value is cheap to recompute, such as a constant or an address, reload it by recomputing it (a load-immediate) instead of storing and reloading it from the stack.

**Animation: The diamond: Chaitin spills, optimistic coloring does not**
1. Briggs et al.'s diamond graph, k = 2. It is clearly 2-colorable (w and z share one color, x and y the other), but every node has degree 2, which is not fewer than 2.
2. Chaitin: simplify is stuck at once, so it marks a node for spilling (here w) and removes it. The rest simplifies, but a spill was already decided.
3. Optimistic (Briggs): push w on the stack anyway, as a potential spill, and keep simplifying. x, y, z follow.
4. Select pops z (r0), y (r1), x (r1), and finally w: its neighbours x and y both hold r1, so r0 is free. No spill at all.

The fix shown in the second figure is Briggs, Cooper and Torczon's **optimistic coloring**. When simplify gets stuck, the chosen node is not spilled yet; it is pushed like any other node. Only if select later finds no free color for it does it become an actual spill. Having several high-degree neighbours does not mean they all use different colors, as x and y show.

Their paper shows the optimistic allocator spills a subset of what the pessimistic one spills, given the same spill choices, and reports it removing spill code on real Fortran routines; on the SVD routine that motivated the work, the old allocator had spilled loop indices even though registers were free in those loops.

> **warn:** Misconception: "a node with k or more neighbours must be spilled." Degree is only a sufficient test for colorability, not a necessary one. Neighbours may share colors among themselves, which is exactly what optimistic coloring bets on.

> **key:** Simplify removes nodes with fewer than k neighbours (always colorable) onto a stack; select pops and colors them. When stuck, Chaitin spills the cheapest-per-degree node; Briggs pushes it optimistically and spills only if no color is left at select time.

**Quiz:** Simplify with k = 3 is stuck: the remaining nodes are p (spill cost 40, degree 4), q (spill cost 36, degree 3) and r (spill cost 200, degree 5). Which does Chaitin's cost/degree heuristic pick?
A. None; it spills all three
B. q, because it has the lowest spill cost
C. p, because 40 / 4 = 10 is the smallest ratio
D. r, because it has the most neighbours

*Answer:* C. p, because 40 / 4 = 10 is the smallest ratio. Ratios: p 40/4 = 10, q 36/3 = 12, r 200/5 = 40. p wins although q is cheaper to spill, because removing p also frees four neighbours. The heuristic weighs cost against how much the removal helps.

## Lesson 15: Coalescing copies without causing spills

Leaving SSA (lesson 9) and the calling convention (arguments arrive in fixed registers) fill the code with copies: `b = a`. If a and b get the same register, the copy does nothing and can be deleted. **Coalescing** makes that happen by merging the two nodes of the interference graph into one, which then gets a single color.

Merging is allowed only if a and b do not interfere: their live ranges may touch at the copy itself but must not overlap elsewhere. In lesson 9's swap example, PHI elimination produced copies such as `%15 = COPY %0`; the register coalescer merged most of them away, leaving the three `mov` instructions the swap genuinely needs.

The danger: a merged node has the union of both nodes' neighbours, so its degree can jump above k and make a colorable graph uncolorable. George and Appel's *Iterated Register Coalescing* puts it bluntly: Chaitin's coalescing heuristic could make a graph uncolorable, that is, introduce spills.

**Conservative coalescing** merges only when it provably cannot hurt. **Briggs's test**: merge a and b if the combined node would have fewer than k neighbours of *significant degree* (k or more neighbours). The argument: simplify will remove all the insignificant neighbours first, after which the merged node has fewer than k neighbours left and is removable too.

**George's test** (from George and Appel): merge a into b if every neighbour t of a either already interferes with b or has fewer than k neighbours. Then merging adds no new significant constraint to b.

**Animation: Briggs's test with k = 3 on a copy b = a**
1. a and b are related by a copy (dashed: not an interference). Neighbours: a has c and d; b has d and e.
2. Merged node ab would neighbour c, d and e. d neighbours both a and b, so after the merge it loses one edge: degree 2.
3. None of c, d, e has 3 or more neighbours, so ab has 0 significant neighbours, fewer than k = 3. Briggs says merge; the copy disappears.

The test is conservative: it can refuse merges that would have been fine. A case from a script: k = 3, a copy between a and b, where the merged node would neighbour c, d, e and g, each with 3 neighbours. Four significant neighbours, so Briggs refuses, and so does George. Yet brute force finds a 3-coloring of the merged graph: ab gets one color, c and e share a second, d and g share the third. The test only promises safety, not completeness.

Coalescing too timidly leaves copies; too eagerly causes spills. George and Appel's answer is to **interleave** the phases: simplify removes low-degree nodes that are not involved in copies; then conservative coalescing is tried again, because simplification has lowered degrees and may now let merges pass; if neither applies, **freeze** a low-degree copy-related node (give up on coalescing its copies) so it can be simplified. They report that interleaving Chaitin-style simplification with Briggs-style coalescing removes many more copies while still guaranteeing no new spills.

LLVM separates the jobs differently. Its **Register Coalescer** pass runs before allocation, right after PHI elimination and the two-address pass (which rewrites `a = b + c` into `a = b; a += c` for x86-style instructions whose destination is also a source), and joins copy-related live intervals that do not overlap. Unlike the Briggs and George tests, it applies no degree check: it relies on the greedy allocator to split ranges again if a merge raises pressure too far. Copies it cannot remove become **hints**: the greedy allocator tries to give both sides of a copy the same register, and a copy whose source and destination end up equal is deleted when virtual registers are rewritten. The greedy allocator's write-up calls these register preferences; for instance, arguments arrive in fixed ABI registers, and the allocator tries to assign the corresponding virtual registers to those same physical registers so the copies vanish.

> **warn:** Misconception: "coalescing is a pure win because it deletes instructions." Every merge enlarges a live range and adds its neighbours to one node. Aggressive merging is how a colorable graph becomes uncolorable; a spilled value in a loop costs far more than the copy it saved.

> **key:** Coalescing merges copy-related, non-interfering nodes so the copy disappears. Conservative tests (Briggs: fewer than k significant neighbours; George: every neighbour of a already conflicts with b or is low-degree) guarantee no new spills; iterated coalescing interleaves them with simplify.

**Quiz:** k = 4. A copy relates a and b. The merged node would have neighbours with these degrees after merging: 6, 5, 2, 2, 1. Does Briggs's test allow the merge?
A. No, the merged node has 5 neighbours, more than k
B. Yes, only 2 neighbours have significant degree (4 or more), and 2 is fewer than 4
C. No, two neighbours have degree above k
D. Yes, but only if George's test also passes

*Answer:* B. Yes, only 2 neighbours have significant degree (4 or more), and 2 is fewer than 4. Briggs counts only significant neighbours, those with degree of at least k = 4: the ones with 6 and 5. Two is fewer than four, so after simplify removes the three low-degree neighbours the merged node is removable. Total degree does not matter.

## Lesson 16: Linear scan: one pass over live intervals

Building an interference graph costs time and memory: in the worst case it has an edge for every pair of values. For just-in-time compilers, which compile while the program waits, that is too slow. Poletto and Sarkar's *Linear Scan Register Allocation* (1999) gives up on the graph.

Number the instructions in one linear order. Each value gets one **live interval** from its first to its last live point. Two intervals interfere if they overlap. Sort intervals by start point and sweep once, keeping an **active** list of intervals currently in registers, sorted by end point.

```
LinearScan(intervals sorted by start, R registers):
  active = {}                          # sorted by increasing end point
  for each interval i:
      ExpireOld(i)                      # free registers of intervals that ended
      if len(active) == R:
          SpillAtInterval(i)
      else:
          register[i] = a free register; add i to active

ExpireOld(i):
  for j in active, by increasing end:
      if end[j] >= start[i]: return
      remove j from active; free register[j]

SpillAtInterval(i):
  spill = interval in active with the latest end
  if end[spill] > end[i]:
      register[i] = register[spill]     # i takes its register
      location[spill] = new stack slot; replace spill by i in active
  else:
      location[i] = new stack slot
```
*Poletto and Sarkar's algorithm, transcribed from the paper's pseudocode with comments added.*

The spill rule is the heart of it: when all R registers are busy, spill whichever interval, among the active ones and the new one, **ends last**. That keeps the most registers free for the longest time. It descends from Belady's optimal page replacement policy for virtual memory (evict the page used furthest in the future), which the paper cites as the inspiration for this family of local allocators.

Example with R = 2 and five intervals on instruction numbers 0 to 10: A [0, 10], B [1, 4], C [2, 6], D [5, 8], E [7, 9]. At most three overlap at any point (points 2 to 8), so at least one interval must live in memory.

**Animation: Linear scan with 2 registers (computed by a script)**
1. At 0, A starts and takes r0. At 1, B takes r1. Both registers are now busy.
2. At 2, C starts and nothing has expired. Of A (ends 10), B (ends 4) and C (ends 6), A ends last: spill A to the stack and give r0 to C.
3. At 5, D starts. B ended at 4, so its r1 is free again: D takes r1.
4. At 7, C has ended (6), so E takes r0. Result: one spilled interval, the minimum possible here, since three intervals overlap.

How good is it? Poletto and Sarkar compared against a graph-coloring allocator with iterated register coalescing: linear scan was up to several times faster to run than even a fast coloring allocator without coalescing, and the generated code was within 12% of the coloring allocator's speed on all but two benchmarks. That trade made it popular in JITs and fast compilers; *Interpreters and JIT compilers: bytecode, inline caches, tiers, deopt* covers why a JIT's compile time is paid by the waiting program.

Its weakness is the interval itself. Flattening the CFG into a line pretends a value is live over everything between its first and last appearance, including whole branches where it is not used (lesson 13's example needed 5 registers by intervals against MaxLive 3). Refinements track **lifetime holes** inside intervals and split intervals so a value can live in a register in one part and in memory in another; Traub et al.'s second-chance binpacking, which the paper also measures, does this.

Linear-scan ideas are everywhere:

- **Go**'s compiler: the comment at the top of its regalloc.go says it uses "a version of a linear scan register allocator", treats the function as one long basic block, and spills "the value whose next use is farthest in the future"; merge edges then get fixup moves.
- **LLVM's fast allocator** (RegAllocFast.cpp), used for -O0, is even simpler and block-local: no virtual register stays in a register across a block boundary, values live across blocks get a stack slot, and there is no liveness analysis, interference graph or coalescer.
- **LLVM** itself used linear scan as its default optimizing allocator from 2004 until LLVM 3.0, when the greedy allocator replaced it (next lesson).

**Predict:** Rerun the example with R = 2, but shorten A to [0, 3]. Which interval, if any, gets spilled now?

*Answer:* C. At 2, C arrives while A [0,3] and B [1,4] hold both registers. The active interval ending last is B (4), which ends before C (6) does, so the rule spills C itself. That is the only spill: at 5, A and B have expired, so D takes a register; at 7, C's slot is in memory anyway and D holds one register, so E takes the other. Shortening A changed *which* interval is spilled (C instead of A), not how many: three intervals still overlap at point 2 (A, B, C), so one spill is unavoidable with 2 registers.

> **warn:** Misconception: "linear scan is only for toy compilers." It and its descendants run in production JITs and in Go's optimizing compiler, because compile time is part of the user's wait. The trade is predictable speed for somewhat worse code on branchy functions.

> **key:** Linear scan sorts live intervals by start and sweeps once with an active list; when registers run out it spills the interval that ends last. It skips the interference graph, so it is fast, at the cost of treating values as live across whole intervals.

**Quiz:** Linear scan reaches an interval i = [12, 15] with all registers busy; the active intervals end at 14, 20 and 30. What does Poletto and Sarkar's rule do?
A. Spill the interval ending at 14, because it ends soonest
B. Wait until 14 and then assign i
C. Spill i, because it is the newest
D. Spill the interval ending at 30 and give its register to i

*Answer:* D. Spill the interval ending at 30 and give its register to i. Compare the latest-ending active interval (30) with i (15). 30 ends later, so it is spilled and i takes its register; this keeps registers for the intervals that need them soonest. Only if i ended last would i itself be spilled.

## Lesson 17: LLVM's greedy allocator: eviction, splitting and calling conventions

Jakob Stoklund Olesen's 2011 post *Greedy Register Allocation in LLVM 3.0* explains why LLVM replaced linear scan, its default since 2004. LLVM's linear scan, once out of registers, spilled a whole live range; splitting it into pieces would have needed backtracking, which its single sweep could not afford. Its messes were cleaned up by a rewriter that, the post says, took about half of linear scan's compile time.

The replacement keeps two ideas from the previous lessons and drops the sweep:

- Live ranges are visited from a **priority queue**, not in program order.
- Interference with already-assigned ranges is checked against a **live interval union** per physical register (a B+ tree of the ranges assigned to it), so any visiting order works.

The greedy allocator's loop, per the post:

1. Take the next live range from the queue. Large ranges go first, so they get the full register class instead of fighting over leftovers.
2. If a register is free for its whole range, assign it.
3. Otherwise, try **eviction**: if the interfering ranges assigned to some register have a lower **spill weight** (a use-density estimate of how costly they would be to spill), unassign them, take the register, and put them back in the queue for a second chance.
4. Otherwise, try **splitting**: cut the range into smaller pieces, for example one covering a hot loop where it is used heavily and others where it is idle, and requeue the pieces.
5. Spill only when splitting will not help.

Splitting and eviction refine each other: split pieces are busier, so they get higher spill weights, so they can evict less busy ranges, which are then split in turn. The post reports code 1 to 2% smaller and up to 10% faster than linear scan, with a rewriter of 85 lines instead of 2,600.

**Animation: Splitting a long live range around a hot loop (simplified)**
1. v is live for the whole function but used mostly inside a loop. Other ranges crowd the registers outside the loop.
2. No register is free for all of v, and the other ranges outweigh v. Linear scan would spill v entirely, so every use in the loop reloads from memory.
3. Greedy splits v at the loop boundaries into three pieces joined by copies. The loop piece is short and busy, so it gets a register.

Calling conventions are a second source of constraints. The ABI (the platform's binary calling rules) fixes which registers carry arguments and results and splits the rest into two groups:

- **Caller-saved** registers may be overwritten by any call; a value that must survive a call cannot stay in one unless the caller saves it around the call.
- **Callee-saved** registers must hold the same value after a call returns; a function that uses one must save it on entry and restore it on exit.

On AArch64 the AAPCS64 standard makes r19 to r29 and sp callee-saved (x19 to x28 for general use; x29 is the frame pointer). On x86-64 the System V ABI makes rbx, rbp and r12 to r15 callee-saved; Windows x64 uses a different list, and AArch64 also preserves the low 64 bits of the vector registers v8 to v15. A value live across a call therefore wants a callee-saved register: one save and restore in the prologue and epilogue, instead of a save and reload around every call.

```
long g(long);
long f(long a, long b) {
    long x = g(a);
    return x + b;          // b must survive the call to g
}

f:                         // AArch64, clang -O2 -fomit-frame-pointer
	stp	x30, x19, [sp, #-16]!   // save return address and x19
	mov	x19, x1                 // b into callee-saved x19
	bl	g
	add	x0, x0, x19
	ldp	x30, x19, [sp], #16     // restore
	ret

f:                         // x86-64, clang -O2
	push	rbx                     // save callee-saved rbx
	mov	rbx, rsi                // b into rbx
	call	g@PLT
	add	rax, rbx
	pop	rbx
	ret
```
*Real Clang 22 output. b arrives in a caller-saved argument register (x1, rsi) that g may overwrite, so the allocator moves it into a callee-saved register, and prologue/epilogue insertion saves and restores that register.*

The greedy post lists more tricks that come from being able to evict and requeue at any time: honouring **register preferences** from ABI copies, preferring registers with **smaller encodings** on x86-64 and Thumb-2 (some registers need longer instructions), deleting code made dead by **rematerialization**, and **register class inflation** (a split piece freed of a constraint may move to a larger register class).

Other production allocators made similar choices. GCC's [IRA](https://gcc.gnu.org/onlinedocs/gccint/RTL-passes.html) (integrated register allocator) is a regional allocator that becomes a Chaitin-Briggs allocator when there is one region, and does coalescing, live-range splitting and register preferencing during coloring. Cranelift's regalloc2 started, in its README's words, as a port of IonMonkey's backtracking allocator (Firefox's JavaScript JIT) to Rust; it groups live ranges into **bundles**, splits them, and ships fuzzing harnesses and a checker that can verify the allocations it produces.

> **warn:** Misconception: "spilling means the whole variable lives in memory." Modern allocators spill pieces. After splitting, a value can sit in a register through a hot loop and on the stack around it, with copies, stores and reloads only at the boundaries.

> **key:** LLVM's greedy allocator visits live ranges by priority, assigns free registers, evicts lighter ranges, splits ranges around busy regions, and spills last. Callee-saved registers hold values across calls at the cost of a save and restore in the prologue and epilogue.

**Quiz:** In `f`, why did the compiler move `b` into x19 instead of leaving it in x1 and reloading after the call?
A. x1 is reserved for the stack pointer
B. x1 is a caller-saved argument register that g may overwrite; x19 is callee-saved, so g must preserve it, costing one save and restore in f's prologue and epilogue
C. x19 is faster than x1
D. AArch64 forbids using x1 after a call

*Answer:* B. x1 is a caller-saved argument register that g may overwrite; x19 is callee-saved, so g must preserve it, costing one save and restore in f's prologue and epilogue. Under AAPCS64, argument registers like x1 are not preserved across calls. Keeping b in callee-saved x19 makes g responsible for preserving it; f pays once, by saving and restoring x19 (paired with x30 in one stp/ldp).

## Lesson 18: Lab: reading spills and comparing allocators

Time to use the toolkit on real compiler output. The test function keeps 20 running sums alive across a loop (`s0` to `s9` and `t0` to `t9`, each updated from `x = a[i]` with a different operation) and stores them at the end. Every sum is live for the whole loop, so register pressure in the loop is at least 20 plus the loop's own pointer, counter and limit.

AArch64 has 31 general-purpose registers; x86-64 has 16 (slightly fewer are free for values, since the frame pointer and, on x86-64, the stack pointer are reserved). Compiled with `clang -O2 -fno-vectorize -fno-slp-vectorize` (vectorization off, to keep one sum per register), Clang 22's regalloc remark (`-Rpass-missed=regalloc`) reports what the allocator had to do. First the source, then the remarks.

```
/* 20 running sums live across the whole loop */
void sums(const int *a, int n, int *out) {
    int s0=0,s1=0,s2=0,s3=0,s4=0,s5=0,s6=0,s7=0,s8=0,s9=0;
    int t0=0,t1=0,t2=0,t3=0,t4=0,t5=0,t6=0,t7=0,t8=0,t9=0;
    for (int i = 0; i < n; i++) {
        int x = a[i];
        s0+=x; s1^=x; s2+=x*3; s3-=x; s4+=x>>1; s5|=x; s6+=x*5; s7&=x; s8+=x<<2; s9^=x*7;
        t0+=x*9; t1^=x+1; t2+=x*11; t3-=x*2; t4+=x>>2; t5|=x+3; t6+=x*13; t7&=x+5; t8+=x<<3; t9^=x*15;
    }
    out[0]=s0; out[1]=s1; out[2]=s2; out[3]=s3; out[4]=s4; out[5]=s5; out[6]=s6; out[7]=s7; out[8]=s8; out[9]=s9;
    out[10]=t0; out[11]=t1; out[12]=t2; out[13]=t3; out[14]=t4; out[15]=t5; out[16]=t6; out[17]=t7; out[18]=t8; out[19]=t9;
}
```
*press.c: 20 sums updated from the same element every trip, all stored after the loop.*

```
$ clang --target=aarch64-linux-gnu -O2 -fno-vectorize -fno-slp-vectorize \
    -S press.c -Rpass-missed=regalloc
press.c:2:1: remark: 36 virtual registers copies 1.800000e+01 total copies
  cost generated in function

$ clang --target=x86_64-linux-gnu -O2 -fno-vectorize -fno-slp-vectorize \
    -S press.c -Rpass-missed=regalloc
press.c:5:5: remark: 6 spills 1.200000e+02 total spills cost 5 folded spills
  ... 6 reloads ... 1 folded reloads ... 18 virtual registers copies ...
  generated in loop
press.c:2:1: remark: 8 spills ... 17 folded spills ... 13 reloads ...
  1 folded reloads ... 19 virtual registers copies ... generated in function
```
*Real remarks, wrapped and trimmed. AArch64 fits everything in registers; x86-64 needs 6 spills, 5 folded spills, 6 reloads and 1 folded reload inside the loop.*

Reading the remark:

- A **spill** is a store of a register to its stack slot; a **reload** loads it back.
- A **folded** spill or reload has no instruction of its own: x86-64 can use a memory operand directly, so `addl %r11d, -60(%rsp)` updates a sum that lives on the stack in one instruction (the code generator documentation calls this instruction folding).
- The **cost** numbers weight each instruction by estimated execution frequency, so code in the loop counts more.
- **Copies** are register-to-register moves the allocator could not coalesce away.

In the x86-64 listing, the comments `# 4-byte Spill`, `# 4-byte Reload` and `# 4-byte Folded Spill` mark each one, so you can find them with grep.

Next, compare LLVM's allocators on the same x86-64 IR with `llc -O2 -regalloc=<name>`: **fast** (lesson 16), **basic** (a simpler sibling of greedy: a priority queue too, but no splitting), **pbqp** (solves a Partitioned Boolean Quadratic Programming model) and **greedy**, counting instructions in the loop body and how many of them touch the stack (by counting `rsp` operands with a script). These are **static** counts from one compiler version on one function, not timings. The interesting result is that greedy did *not* win here:

- fast: 79 instructions in the loop, 42 touching the stack
- basic: 41 instructions, 11 touching the stack
- pbqp: 41 instructions, 11 touching the stack
- greedy: 61 instructions, 18 touching the stack

Greedy's loop is full of register-to-register shuffles: when it splits live ranges, values move between registers at split points, and here those moves landed inside the loop. Heuristics are heuristics. Production allocators are tuned on large benchmark suites, and any single function can be an outlier, so when one loop matters, look at its assembly.

**Animation: x86-64 loop body by allocator (static counts, LLVM 22, press.c)**
1. Instructions in the loop body. fast reloads and spills around nearly every use, because it keeps nothing in registers across blocks.
2. Instructions that read or write the stack (rsp operands), including folded spills. basic and pbqp fold most stack accesses into the arithmetic (8 folded operands); greedy folds 6, so it needs more separate loads and stores, plus 12 register shuffles.

The same comparison on the small loop.c function (AArch64, from the mem2reg IR) shows what the fast allocator costs on ordinary code. With `-regalloc=greedy` the loop is 7 instructions with no memory access. With `-regalloc=fast` it is 13, including 4 stack accesses (`ldr`, `str`, `ldp`, `str`): s and i are reloaded at the top of each block and stored back before each branch, exactly as RegAllocFast's description says.

Working habits for reading back-end output:

- `-Rpass-missed=regalloc` (or `llc -pass-remarks-missed=regalloc`) to count spills per loop.
- `llc -stop-after=<pass>` and `-print-after=<pass>` to see MIR around a suspicious stage, with pass names from `-debug-pass=Structure`.
- Compiler Explorer (godbolt.org) to compare targets, compilers and flags side by side.
- Before blaming the allocator, check pressure: fewer live values (smaller loops, fewer simultaneous accumulators, or vectorizing a loop whose sums can share vector registers) helps every allocator.

**Predict:** Turn vectorization back on (plain -O2) for press.c on x86-64. What do you expect to happen to the spills, and why?

*Answer:* They do not go away. With Clang 22 the remark still reports spills in the vectorized loop (4 spills, 5 folded spills, 5 reloads) and in the scalar loop kept for leftover elements (7 spills), and the function as a whole reports 21 spills. Each sum now becomes a vector of four partial sums (one per lane) in a 128-bit xmm register, so the loop still needs 20 vector registers, and baseline x86-64 has only 16 xmm registers; the remainder loop has the same pressure as before. The lesson: re-read the output rather than assume. The *SIMD: AVX2, AVX-512, Arm Neon and SVE from the lanes up* course covers the vector side.

> **warn:** Misconception: "the default allocator is always the best choice for every function." It is the best choice on average over the benchmarks it was tuned on. Individual functions, like this lab's 20-accumulator loop, can come out better under another heuristic, which is why measuring and reading the output beats assuming.

> **key:** Spill remarks, stack-slot comments and -stop-after dumps make the back end's decisions visible. Register pressure is the root cause of spills: compare it with the register count of the target before tuning anything else.

**Quiz:** The same C loop compiles without spills for AArch64 but with spills for x86-64. What is the most likely reason?
A. AArch64 has 31 general-purpose registers against x86-64's 16, so 20 live sums fit only on AArch64
B. x86-64 cannot keep loop counters in registers
C. The front end emits different IR for each target
D. x86-64 has a worse register allocator

*Answer:* A. AArch64 has 31 general-purpose registers against x86-64's 16, so 20 live sums fit only on AArch64. Both targets used LLVM's greedy allocator. The difference is register supply: with at least 23 values live through the loop, 31 registers suffice and 16 do not, so x86-64 must keep some sums on the stack (often as folded memory operands).

**Quiz:** A remark says "5 folded spills ... generated in loop" on x86-64. What does a folded spill look like in the assembly?
A. A `push` instruction at the top of the loop
B. A `mov` to the stack followed by an `add`
C. An arithmetic instruction with the stack slot as its memory operand, such as `addl %r11d, -60(%rsp)`, with no separate store
D. A call to a spill routine

*Answer:* C. An arithmetic instruction with the stack slot as its memory operand, such as `addl %r11d, -60(%rsp)`, with no separate store. Folding merges the spill (or reload) into the instruction that uses the value. x86-64 arithmetic instructions accept a memory operand, so the value lives on the stack and is updated in place. On AArch64, which has no such memory operands for arithmetic, spills are always separate loads and stores.

## Sources

- [Cytron et al., Efficiently Computing Static Single Assignment Form and the Control Dependence Graph (TOPLAS 1991)](https://www.cs.utexas.edu/~pingali/CS380C/2010/papers/ssaCytron.pdf)
- [Cooper, Harvey and Kennedy, A Simple, Fast Dominance Algorithm](https://www.cs.tufts.edu/~nr/cs257/archive/keith-cooper/dom14.pdf)
- [Braun et al., Simple and Efficient Construction of Static Single Assignment Form (CC 2013)](https://c9x.me/compile/bib/braun13cc.pdf)
- [SSA-based Compiler Design (the SSA book), chapters on SSA destruction and register allocation](https://pfalcon.github.io/ssabook/latest/book-full.pdf)
- [Briggs, Cooper and Torczon, Improvements to Graph Coloring Register Allocation (TOPLAS 1994)](https://www.rw.cdl.uni-saarland.de/people/phlucas/private/Lehre/reg.pdf)
- [George and Appel, Iterated Register Coalescing (Princeton TR-498-95)](https://www.cs.princeton.edu/research/techreps/198)
- [Poletto and Sarkar, Linear Scan Register Allocation (TOPLAS 1999)](http://web.cs.ucla.edu/~palsberg/course/cs132/linearscan.pdf)
- [Fraser, Hanson and Proebsting, Engineering a Simple, Efficient Code-Generator Generator (iburg)](https://cwf.github.io/pro/Fraser,%20Hanson,%20and%20Proebsting.%20Engineering%20a%20simple,%20efficient%20code-generator%20generator.pdf)
- [LLVM: The LLVM Target-Independent Code Generator](https://llvm.org/docs/CodeGenerator.html)
- [LLVM: Global Instruction Selection](https://llvm.org/docs/GlobalISel/index.html)
- [LLVM Language Reference Manual (phi instruction)](https://llvm.org/docs/LangRef.html)
- [LLVM: Machine IR (MIR) format reference](https://llvm.org/docs/MIRLangRef.html)
- [LLVM: Writing an LLVM Pass (new pass manager)](https://llvm.org/docs/WritingAnLLVMNewPMPass.html)
- [LLVM: Using the New Pass Manager](https://llvm.org/docs/NewPassManager.html)
- [Olesen, Greedy Register Allocation in LLVM 3.0 (LLVM blog, 2011)](https://blog.llvm.org/2011/09/greedy-register-allocation-in-llvm-30.html)
- [LLVM source: SCCP.cpp (sparse conditional constant propagation)](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/SCCP.cpp)
- [LLVM source: PHIElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/PHIElimination.cpp)
- [LLVM source: RegAllocFast.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocFast.cpp)
- [LLVM source: DAGISelEmitter.cpp (pattern ordering)](https://github.com/llvm/llvm-project/blob/main/llvm/utils/TableGen/DAGISelEmitter.cpp)
- [Go compiler source: ssa/regalloc.go](https://github.com/golang/go/blob/master/src/cmd/compile/internal/ssa/regalloc.go)
- [Cranelift frontend source: ssa.rs (Braun et al. construction)](https://github.com/bytecodealliance/wasmtime/blob/main/cranelift/frontend/src/ssa.rs)
- [regalloc2 (Cranelift register allocator)](https://github.com/bytecodealliance/regalloc2)
- [Arm: Procedure Call Standard for the Arm 64-bit Architecture (AAPCS64)](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst)
- [System V Application Binary Interface, AMD64 supplement](https://gitlab.com/x86-psABIs/x86-64-ABI)
