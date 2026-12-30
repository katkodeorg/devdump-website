# Interpreters and JIT compilers: bytecode, inline caches, tiers, deopt

How Python, JavaScript, Java and Lua VMs run code: bytecode designs, dispatch costs, value tagging, inline caches and shapes, quickening, tiering, OSR, speculation, deoptimization, tracing and code generation.

Systems foundations · Core · 15 lessons · about 165 minutes · https://devdump.katkode.com/courses/interpreters-jit-compilers

Why it matters: Python, JavaScript, Java and Lua performance is decided by the VM: dispatch loops, inline caches and when code gets compiled or thrown away.

Prerequisites: [Compilers and optimization levels (-O2, LTO, inlining)](https://devdump.katkode.com/courses/compiler-optimization-levels.md)

## What you will learn

- Explain why bytecode interpreters beat tree-walkers and why register bytecode executes fewer instructions than stack bytecode
- Explain how inline caches and object shapes turn dynamic property lookups into one compare and a fixed-offset load
- Predict when a call site becomes polymorphic or megamorphic and estimate the cost from measurements
- Read CPython adaptive bytecode, V8 trace flags, HotSpot PrintCompilation logs and LuaJIT trace dumps
- Compute when compiling pays off and explain how tier thresholds and on-stack replacement decide what gets compiled
- Explain how guards, dependencies and deoptimization make speculative optimization safe
- Compare method JITs, tracing JITs, template compilers and copy-and-patch, and the OS rules for executable memory
- Design benchmarks and code that account for warm-up, type stability and deoptimization

## Lesson 1: Three ways to run code: tree-walkers, bytecode and JITs

Plain idea: a CPU only runs machine code, so a program written in Python, JavaScript, Java or Lua needs another program to carry it out. That program is the language's **virtual machine** (VM), and how it works decides most of the speed you see.

Tiny example: the expression `a + b * 2` with `a = 3` and `b = 4`. The answer is 11. There are three classic ways a VM can get there, and real VMs use all three at once.

**1. Tree-walking interpreter.** An **interpreter** is a program that executes another program directly instead of first translating it to machine code. The parser turns the source into an **abstract syntax tree** (AST): here an `add` node whose children are `a` and a `mul` node, whose children are `b` and `2`. A tree-walker visits the nodes recursively and computes each one from its children.

It is the simplest design, but Robert Nystrom's *Crafting Interpreters* explains its cost: every node is a separate heap object with pointers and object headers, scattered across memory, so each step to a child may miss the CPU cache. Add a function call per node and the walker spends most of its time on bookkeeping.

**2. Bytecode interpreter.** A small compiler first flattens the tree into **bytecode**: a dense array of simple instructions for an imaginary machine. Each instruction starts with an **opcode**, the number that says which operation it is, often followed by an operand. For a stack machine our expression becomes five instructions: push `a`, push `b`, push `2`, multiply, add.

The interpreter is then one loop: fetch the next instruction, jump to the code for its opcode (its **handler**), run it, repeat. That loop is the **dispatch loop**. The array is read in order, so it is cache-friendly, and there is no recursion per node.

```
# a + b * 2 as a tree, then as stack bytecode (toy.py)
tree = ("add", ("var", "a"), ("mul", ("var", "b"), ("const", 2)))

def walk(n, env):                      # tree-walking interpreter
    op = n[0]
    if op == "const": return n[1]
    if op == "var":   return env[n[1]]
    l, r = walk(n[1], env), walk(n[2], env)
    return l + r if op == "add" else l * r

def compile_(n, code):                 # emit stack bytecode, post-order
    op = n[0]
    if op in ("const", "var"): code.append(("PUSH_" + op.upper(), n[1]))
    else:
        compile_(n[1], code); compile_(n[2], code)
        code.append((op.upper(), None))
    return code

def run(code, env):                    # the dispatch loop
    stack = []
    for op, arg in code:
        if op == "PUSH_CONST": stack.append(arg)
        elif op == "PUSH_VAR": stack.append(env[arg])
        elif op == "ADD": r = stack.pop(); stack.append(stack.pop() + r)
        elif op == "MUL": r = stack.pop(); stack.append(stack.pop() * r)
    return stack.pop()

env = {"a": 3, "b": 4}
code = compile_(tree, [])
print(code)
print(walk(tree, env), run(code, env))
# Output (Python 3.15):
# [('PUSH_VAR', 'a'), ('PUSH_VAR', 'b'), ('PUSH_CONST', 2), ('MUL', None), ('ADD', None)]
# 11 11
```
*Both interpreters agree. The compiler emits children before parents (post-order), which is exactly the order a stack machine needs.*

**Animation: The dispatch loop running a + b times 2**
1. The loop starts with an empty operand stack. Every instruction will pass through the same chain of opcode tests: that shared work is the dispatch cost.
2. PUSH_VAR a: the opcode test reaches the PUSH_VAR handler, which looks up a and pushes 3.
3. PUSH_VAR b pushes 4. Operands are implicit: nothing in the instruction says where the value goes, it simply lands on top.
4. PUSH_CONST 2 pushes the constant.
5. MUL pops 2 and 4 and pushes 8. The handler did one multiply, but the loop did a fetch, several compares and two pops around it.
6. ADD pops 8 and 3 and pushes 11; the loop ends and run returns the top of the stack.

**3. Just-in-time (JIT) compiler.** A **JIT compiler** generates real machine code while the program runs, just before it is needed, for the parts that run often. The prereq course compiled C *ahead of time* (AOT): all machine code exists before the program starts. A JIT can do something an AOT compiler cannot: it can look at the values flowing through this very run, compile code specialized for them, and throw that code away if they change.

Real VMs layer these. V8 runs every function in its **Ignition** interpreter first and compiles hot ones; HotSpot (the main Java VM) interprets and then compiles with its C1 and C2 compilers; LuaJIT interprets and compiles hot loops; CPython interprets a specializing bytecode and has an experimental JIT that is off by default (lesson 14).

**Animation: The pipeline inside a modern language VM**
1. Every VM starts by parsing source into an AST.
2. The simplest VMs stop here and walk the tree. Easy to write, slow to run.
3. Most VMs compile the AST to bytecode and run it in a dispatch loop. While interpreting, they count executions and record the types they see: that record is the profile.
4. Hot code goes to a JIT with its profile, which produces machine code specialized for what the profile saw.
5. If the specialization turns out wrong (a new type shows up), the VM throws that machine code away and continues in the interpreter. That return path, deoptimization, is what makes speculation safe.

> **key:** A fast VM is not one technique but a pipeline: compact bytecode, a cheap interpreter that also gathers a profile, a compiler that bets on that profile, and a safe way back when a bet loses. The rest of this course takes each stage in turn.

**What this course assumes and where it goes.** From *Compilers and optimization levels (-O2, LTO, inlining)* you know intermediate representation (IR), static single assignment (SSA) form, inlining and profile-guided optimization; a JIT reuses all of them, so we only recall them. Lessons 2 to 4 cover bytecode design, interpreter costs and how values carry their types. Lessons 5 to 8 cover inline caches, object shapes and CPython's specializing interpreter. Lessons 9 to 13 cover when to compile, entering compiled code mid-loop, speculation, deoptimization and tracing JITs. Lesson 14 shows how machine code is emitted and lesson 15 how to live with all of this as a programmer.

**Quiz:** For the same language, why does a bytecode interpreter usually beat a tree-walking interpreter?
A. Bytecode is machine code, so the CPU runs it directly
B. Bytecode is a dense array read in order, with no pointer chasing or recursive call per node
C. Bytecode interpreters skip type checks because the compiler checked types
D. Tree-walkers cannot execute loops without rebuilding the tree

*Answer:* B. Bytecode is a dense array read in order, with no pointer chasing or recursive call per node. Bytecode is still interpreted, and dynamic languages still check types at run time. The win is representation: a flat array the loop reads sequentially, instead of heap nodes linked by pointers that each cost a call and possibly a cache miss.

**Quiz:** What can a JIT compiler do that an ahead-of-time compiler like the one behind -O2 cannot?
A. Use SSA form and inlining
B. Produce machine code for the target CPU
C. Specialize code for the types and values observed in the current run, and recompile if they change
D. Remove the need for an interpreter entirely

*Answer:* C. Specialize code for the types and values observed in the current run, and recompile if they change. SSA, inlining and native code are standard in AOT compilers too. The JIT's unique input is the running program's profile. Profile-guided AOT builds use a profile from an earlier training run, but cannot recompile when the program's behavior changes. Most JIT VMs still keep an interpreter for cold code and as the fallback after deoptimization.

## Lesson 2: Stack, register and accumulator bytecode

Plain idea: bytecode is a design choice. Where do an instruction's inputs come from and where does its result go? Three answers dominate, and you can see all three by compiling the same tiny function in three real VMs: `f(a, b) = a + b * 2`.

A **stack machine** keeps temporary values on an operand stack: instructions pop their inputs and push their result, so operands are implicit. A **register machine** gives each function a numbered set of slots (virtual registers, which live in memory, not in CPU registers) and each instruction names its source and destination slots. An **accumulator machine** is a register machine with one special implicit register that most instructions read and write.

```
>>> import dis
>>> def f(a, b):
...     return a + b * 2
>>> dis.dis(f)
  2           RESUME                   0
  3           LOAD_FAST_BORROW_LOAD_FAST_BORROW 1 (a, b)
              LOAD_SMALL_INT           2
              BINARY_OP                5 (*)
              BINARY_OP                0 (+)
              RETURN_VALUE
```
*CPython 3.15, a stack machine. RESUME is function-entry bookkeeping. The first real instruction pushes both locals at once; BINARY_OP pops two values and pushes one.*

**Animation: CPython operand stack while f(3, 4) runs**
1. Before the body runs the operand stack is empty. Locals a = 3 and b = 4 live in separate slots of the frame.
2. LOAD_FAST_BORROW_LOAD_FAST_BORROW 1 (a, b) pushes a and then b: two pushes from one instruction.
3. LOAD_SMALL_INT 2 pushes the constant 2 without a trip to the constants table.
4. BINARY_OP 5, the multiply, pops 2 and 4 and pushes 8.
5. BINARY_OP 0, the add, pops 8 and 3 and pushes 11; RETURN_VALUE pops it. Every value passed through the stack, costing memory writes and reads.

```
$ luajit -bl f.lua
-- BYTECODE -- f.lua:1-3
0001    MULVN    2   1   0  ; 2
0002    ADDVV    2   0   2
0003    RET1     2   2

$ node --print-bytecode --print-bytecode-filter=f bc.js
   19 S> @    0 : 0b 04             Ldar a1
   32 E> @    2 : 49 02 01          MulSmi [2], [1]
   28 E> @    5 : 3b 03 00          Add a0, [0]
   36 S> @    8 : ae                Return
```
*LuaJIT 2.1 (register machine) and V8 12.4 in Node 22 (accumulator machine), same function. V8 addresses trimmed.*

**Reading LuaJIT.** Slots 0 and 1 hold `a` and `b`. `MULVN 2 1 0` means slot 2 = slot 1 times number constant 0 (which is 2); per LuaJIT's `lj_bc.h`, the suffix letters give the operand kinds, V for a variable slot and N for a number constant. `ADDVV 2 0 2` means slot 2 = slot 0 + slot 2, and `RET1` returns slot 2. Three instructions, no pushes or pops. Each LuaJIT instruction is 32 bits wide: an 8-bit opcode plus 8- or 16-bit operand fields.

**Reading V8.** Ignition's write-up calls it a register machine with "a special accumulator register" that is an implicit input and output. `Ldar a1` loads argument `b` into the accumulator, `MulSmi [2]` multiplies it by the small integer 2, `Add a0` adds argument `a`, and `Return` returns the accumulator. The other bracketed operands point to slots where the VM records the types it sees (lesson 5).

**Animation: Instructions executed for f(a, b) = a + b times 2**
1. Counting real instructions, excluding CPython's RESUME: 5 for CPython, 4 for V8, 3 for LuaJIT. Fewer instructions means fewer trips through the dispatch loop.

**The tradeoff, measured.** Fewer instructions is not free: each register instruction must carry operand fields, so it is bigger. Shi, Gregg, Beatty and Ertl ("Virtual Machine Showdown: Stack Versus Registers", VEE 2005) translated Java's stack bytecode into register code. They eliminated on average more than 47% of executed VM instructions while the register bytecode was only 25% larger, and on a Pentium 4 the register VM needed 32.3% less time with switch dispatch and about 26.5% less with the faster threaded dispatch.

Lua made the same move in practice. Ierusalimschy, de Figueiredo and Celes ("The Implementation of Lua 5.0") report that Lua used a stack VM from 1993 and switched to registers in Lua 5.0 (2003). Pushes and pops were especially expensive in Lua because each one copies a tagged value, and Lua's 4-byte instructions replaced stack instructions of one or two bytes without making total code much larger, because there are fewer of them.

> **warn:** Misconception: "register VMs use the CPU's registers." Virtual registers are slots in the function's frame in memory. The win is fewer instructions to dispatch and fewer copies, not register-speed access. Mapping virtual slots to real CPU registers is a compiler's job (lesson 11).

> **key:** Stack bytecode is compact and trivial to generate; register bytecode executes fewer, larger instructions. Because every instruction pays a dispatch cost, cutting instruction count usually wins for interpreters, which is why Lua, LuaJIT and V8's Ignition use registers.

**Quiz:** A stack VM and a register VM run the same program. The register version executes 47% fewer instructions but its bytecode is 25% larger. Why does the register VM still tend to be faster?
A. Larger bytecode always fits better in the instruction cache
B. Stack VMs must allocate a new stack on every instruction
C. Register VMs do not need to check types
D. Each executed instruction costs a fetch and a dispatch, so removing nearly half of them saves more than the extra operand bytes cost

*Answer:* D. Each executed instruction costs a fetch and a dispatch, so removing nearly half of them saves more than the extra operand bytes cost. Interpreter time scales with instructions executed, because each one pays for fetching, decoding and an indirect jump. Decoding a few more operand bits is cheap by comparison. The paper measured 32.3% less time with switch dispatch.

**Quiz:** In V8's bytecode `Add a0, [0]`, where does the other input to the addition come from?
A. From the top of an operand stack
B. From register a1, which is implicit
C. From the accumulator, which also receives the result
D. From feedback slot 0

*Answer:* C. From the accumulator, which also receives the result. Ignition is a register machine with an accumulator: an implicit input and output for most bytecodes. The bracketed operand is a feedback slot where the VM records types, not a data input.

## Lesson 3: Where an interpreter spends its time

Plain idea: for one line like `s += i % 7`, an interpreter does far more work than the machine code a C compiler would emit. To see how much, we ran the same loop in five runtimes on one machine: sum `i % 7` for i from 0 to 20 million, timing only the loop.

Each runtime was run in its pure interpreter mode and in its normal mode with the JIT on (CPython 3.15 here has no JIT, so it appears once). These are single-loop measurements on an ARM laptop CPU, the faster of two runs, not a general ranking of languages.

**Animation: Same loop, nanoseconds per iteration (lower is faster)**
1. Interpreters only. Python took 30.5 ns per iteration, V8 with its JIT disabled 12.5, HotSpot's interpreter 7.6 and LuaJIT's interpreter 4.8. All four run the same algorithm.
2. Turn the JITs on: LuaJIT 1.74, Node 1.22, Java 1.19 ns, against 0.94 for C compiled ahead of time. The JIT closes most of the gap to C; the interpreters are 5 to 32 times slower than C.

Where does the interpreter's extra time go? V8's Sparkplug write-up names two costs that are "an intrinsic part of an interpreter's functionality", dispatch and operand decoding; a dynamic language adds two more:

- **Dispatch.** After every instruction the loop jumps to the next handler through an indirect jump whose target depends on the data, so the CPU must predict it.
- **Operand decoding.** "Static operands are dynamically read from memory by the interpreter": a slot number that would be baked into a machine instruction must be loaded and decoded each time.
- **Value traffic.** Stack and register-file values live in memory, so every instruction loads and stores them.
- **Generic operations.** `+` must ask what its operands are (int, float, string) every time it runs, and the result may need a new heap object (lesson 4).

**Animation: One trip around the dispatch loop for BINARY_OP (+)**
1. Fetch and decode: read the opcode and operand bytes from the bytecode array.
2. Dispatch: an indirect jump to the handler. If the branch predictor guesses wrong, the CPU throws away a pipeline full of work.
3. Inside the handler: load operands from memory, then check their types, because Python's + means something different for ints, floats and strings.
4. The useful work, one add, is a tiny part of the trip. Then the result may need boxing into a heap object and storing back.

**Dispatch has its own course.** How a `switch`-based loop compares with *threaded code* (each handler ending in its own indirect jump, written with GNU C's labels-as-values), and how modern indirect branch predictors learn interpreter patterns, is covered with measurements in *Branch prediction and branchless code*, lesson 4 (indirect branches, virtual calls and interpreters). Here we only need its conclusion: dispatch is a per-instruction tax, so anything that executes fewer instructions helps.

**Superinstructions** are one such trick: an instruction that does the work of a common sequence, so one dispatch replaces two. CPython's `LOAD_FAST_BORROW_LOAD_FAST_BORROW` in lesson 2 is one: it pushes two locals. PEP 659, the design document of CPython's specializing interpreter, lists "super-instructions" among the smaller sources of its speedup. CPython 3.14 also added an optional [tail-calling interpreter](https://docs.python.org/3/whatsnew/3.14.html) (a build option for recent Clang): small C functions per opcode that tail-call each other instead of one large computed-goto loop.

**Predict:** LuaJIT's interpreter is hand-written assembly with register bytecode; CPython's is C with stack bytecode and arbitrary-size integers. Before looking back at the chart: which do you expect to be faster per iteration, and by roughly how much?

*Answer:* LuaJIT's interpreter: 4.8 ns against Python's 30.5 ns, about 6 times faster on this loop.

Several effects stack up. [LuaJIT's site](https://luajit.org/luajit.html) describes its interpreter as "written in assembler"; 3-operand register instructions mean fewer dispatches; LuaJIT keeps numbers unboxed inside its tagged values (lesson 4), while each Python int result outside the small-int cache is a new object; and Python's `%` and `+` handle arbitrary-size integers. Interpreter design matters before any JIT is involved.

> **warn:** Misconception: "an interpreter is slow because it re-parses the source each time." No mainstream VM re-parses inside a loop: the source is parsed once to bytecode. The slowness is per-instruction overhead (dispatch, decoding, memory traffic and type checks) multiplied by millions of instructions.

> **key:** Interpreter time is roughly (instructions executed) times (overhead per instruction). Better bytecode reduces the first factor; superinstructions, specialization and finally compilation to machine code reduce the second.

**Quiz:** An interpreter's profile shows most time in the dispatch jump and operand loads, very little in the arithmetic itself. Which change attacks that directly?
A. Using a faster big-integer library for the arithmetic
B. Fusing common instruction pairs into superinstructions so the loop dispatches less often
C. Adding more type checks so the handlers are safer
D. Increasing the size of the operand stack

*Answer:* B. Fusing common instruction pairs into superinstructions so the loop dispatches less often. The arithmetic is not the bottleneck. Superinstructions cut the number of dispatches and operand decodes per unit of work. A JIT goes further by removing dispatch completely.

## Lesson 4: How a dynamic value carries its type: boxing, tagging, NaN-boxing

Plain idea: in `x = 3` followed later by `x = "hi"`, the variable has no fixed type, so the *value* must say what it is. Every add, compare and property load in a dynamic language starts by asking "what kind of value is this?". How a VM encodes the answer decides how expensive that question is, and whether simple numbers need memory allocation at all.

There are three common answers: **boxing**, **pointer tagging** and **NaN-boxing**.

**Boxing.** Every value is a pointer to a heap object whose header records its type. Simple and uniform, but each new number may be an allocation. CPython works this way: an `int` is a full object. On our Python 3.15, `sys.getsizeof(1)` is 28 bytes and `sys.getsizeof(1.5)` is 24. The C API docs note that CPython keeps a preallocated array of integer objects from -5 to 1024 (older versions stopped at 256), so small ints are shared rather than allocated; we checked that `int("1024") is int("1024")` is True and the same test for 1025 is False.

The cost shows in lesson 3's loop: each `s += i % 7` result outside the cached range is a fresh object, and the garbage collector (see *Garbage collection: tracing, generational and concurrent collectors*) must eventually reclaim it.

**Pointer tagging.** Heap objects are aligned to at least 4 bytes, so the low bits of a real pointer are always zero. A VM can use those bits as a tag. V8's pointer compression write-up describes its scheme: a low bit of 1 means "heap pointer", a low bit of 0 means **Smi** (small integer) stored directly in the word, no allocation. On 64-bit builds without pointer compression the Smi payload is 32 bits in the upper half; with pointer compression, which Chrome uses (the post reports it cut V8 heap size by up to 43%), values are 32 bits wide and a Smi carries 31 bits.

We probed the Node 22 build on our machine, which reports pointer compression off: after optimizing `a + 1` on small ints, calling it with 1,073,741,823 (the 31-bit maximum) caused no deoptimization, but calling it with 2,147,483,647 (the 32-bit maximum) did, with reason `overflow`. So here Smis are 32-bit.

**Animation: One 64-bit word: V8's pointer tags**
1. V8 heap pointer (64-bit, no compression): an address whose bit 0 is set to 1. Code that wants the object clears the tag first.
2. V8 Smi on the same build: the integer sits in the upper 32 bits and the low half is zero, so bit 0 = 0 says "integer". Smi 42 is 0x2a00000000.
3. With pointer compression (Chrome): 32-bit values, a Smi is the integer shifted left by one, so 42 becomes 0x54, and the payload is 31 bits.

**NaN-boxing.** A 64-bit IEEE double has a huge family of bit patterns that all mean "not a number" (NaN). LuaJIT's `lj_obj.h` explains that real arithmetic only ever produces one canonical NaN, so the others are free to encode non-numbers. In LuaJIT's 64-bit layout the top 13 bits are all ones (a special NaN), the next 4 bits hold a type tag, and the low 47 bits hold a pointer or other payload. Any other bit pattern is simply a double.

The payoff: floating-point numbers need no allocation and no unboxing, and checking for "is this a table?" is a shift and a compare. We computed the encoding of a table pointer 0x123456789ab0: the table tag is `~11` (-12 as a signed value), which gives the word 0xfffa123456789ab0. Shifting that word right by 47 with sign extension gives exactly -12.

```
---- TRACE 1 mcode 104   (luajit -jdump on a loop over a table)
1033bff84  ldr   x4, [x19]              ; load the tagged value of t
1033bff88  asr   x30, x4, #47           ; keep the top 17 bits (sign-extended)
1033bff8c  cmn   x30, #12               ; is it -12, the table tag?
1033bff90  bne   0x1033bfff0  ->0       ; no: leave compiled code (exit 0)
1033bff94  and   x4, x4, #0x7fffffffffff  ; yes: low 47 bits are the pointer
```
*Real ARM64 code LuaJIT generated on our machine (comments added). The type check on a NaN-boxed value costs three instructions.*

**Predict:** In LuaJIT's layout, what bit pattern does the number 1.5 have, and does LuaJIT need to do anything to "unbox" it before a floating-point add?

*Answer:* 1.5 is the ordinary IEEE double 0x3ff8000000000000. Its top 13 bits are not all ones, so it is not one of the special NaNs: it is simply a number, and the CPU can add it as is. That is the point of NaN-boxing: doubles are stored in their native form and only the non-numbers pay for decoding. (We computed the bit patterns with Python's `struct` module.)

> **warn:** Misconception: "dynamic languages must allocate every number." CPython does for most ints, but V8 stores small integers inline as Smis and LuaJIT stores every double inline. Allocation shows up when a value leaves the cheap encoding: a V8 integer that overflows the Smi range becomes a heap number, which is exactly what the `overflow` deoptimization above reported.

> **key:** Every dynamic operation begins with a type check, so VMs choose encodings that make the check one or two instructions and keep the commonest values (small ints, doubles) out of the heap. A JIT goes further: once it knows a value's type it can keep it untagged in a CPU register.

**Quiz:** A V8 function has been optimized for Smi arithmetic. On a pointer-compressed build, which call is most likely to force a deoptimization?
A. add(5, 7)
B. add(-1000, 1000)
C. add(1073741823, 1)
D. add(0, 0)

*Answer:* C. add(1073741823, 1). With pointer compression a Smi carries 31 bits, so the largest Smi is 1,073,741,823. Adding 1 overflows the Smi range; the result must become a heap number, which optimized Smi-only code cannot produce, so it deoptimizes.

**Quiz:** Why can NaN-boxing hide pointers inside doubles without confusing real NaN results?
A. Hardware arithmetic produces a single canonical NaN pattern, leaving all other NaN patterns free for tags and payloads
B. Doubles are never NaN in dynamic languages
C. The VM converts all NaNs to zero before storing them
D. Pointers are stored in the exponent field, which NaNs never use

*Answer:* A. Hardware arithmetic produces a single canonical NaN pattern, leaving all other NaN patterns free for tags and payloads. As LuaJIT's lj_obj.h notes, the FPU only generates one kind of NaN, so the many other NaN bit patterns are unused by arithmetic and can carry a type tag plus a 47-bit payload.

## Lesson 5: Inline caches: remembering the last lookup at each call site

Plain idea: `shape.area()` in a dynamic language means "find the method named area for whatever this object is, then call it". Finding it can mean searching a class, its parents and their method tables, every single time. But at any one place in the code, the object is almost always the same kind as last time. So remember the answer **at that place**.

That place is a **call site** (or, for property reads, an access site): one specific spot in the code where a lookup happens. A cache attached to a site is an **inline cache** (IC).

The idea comes from Smalltalk-80. Hölzle, Chambers and Ungar (ECOOP 1991) summarize its history: early Smalltalks interpreted bytecode, Deutsch and Schiffman (1984) doubled performance by compiling to machine code, and a global lookup cache keyed by (class, message name) helped further, but still had to be probed on every send.

Deutsch and Schiffman's **inline caching** goes one step more: after the first lookup, overwrite the call instruction itself so it calls the found method directly. Because the receiver's type could change, the called method's prologue checks it, and on a mismatch calls the full lookup, which re-patches the site. The 1991 paper reports a hit ratio of 95% for Smalltalk code, and that SOAR, a Smalltalk for a RISC chip, would be 33% slower without inline caches.

**Animation: An inline cache at one call site: miss, patch, hit**
1. First execution: the site calls the generic lookup routine, which searches the receiver's class for display.
2. The lookup finds Rect.display and patches the call instruction to point straight at it. Then it calls it.
3. Next time with a rect: a direct call. The method prologue checks "is the receiver a Rect?" and it is, so there is no lookup at all.
4. A circle arrives. The prologue check fails, so the method calls the lookup routine (a miss), which re-patches the site to Circle.display.

**Inline caches today.** Modern VMs keep the cache in data next to the bytecode instead of patching machine code, but the principle is unchanged. In lesson 2, V8's `Add a0, [0]` carried a bracketed slot; for a property read, `function getX(o) { return o.x; }` compiles to `GetNamedProperty a0, [0], [0]`, whose last operand is a **feedback slot**. Ignition records there which object layouts (lesson 6) it has seen at this site and where `x` was found, so the next execution can check the layout and load from a known offset.

CPython 3.11 and later do the same with **inline cache entries**: 16-bit words stored right after an instruction in the bytecode. `dis` shows them with `show_caches=True`.

```
import dis
class P:
    def __init__(self, x): self.x = x
def getx(p):
    return p.x
for i in range(10): getx(P(i))
dis.dis(getx, adaptive=True, show_caches=True)

  5           LOAD_FAST_BORROW         0 (p)
              LOAD_ATTR_INSTANCE_VALUE 0 (x)
              CACHE                    0 (counter: 416)
              CACHE                    0 (version: 131155)
              CACHE                    0
              CACHE                    0 (keys_version: 24)
              CACHE                    0
              CACHE                    0 (descr: 0)
              ...
              RETURN_VALUE
```
*Python 3.15, output trimmed. LOAD_ATTR became LOAD_ATTR_INSTANCE_VALUE, and its cache records the version tag of class P that it was specialized for.*

The `version` entry is CPython's version of the inline-cache type check: the specialized instruction compares the object's type version with the cached one and, if they match, reads the attribute from a known position in the instance. If someone modifies class `P` its version changes, and the cached fast path stops matching. Lesson 8 follows these instructions through their whole life cycle.

**Predict:** An inline cache costs a type check on every execution, even on a hit. A global (class, name) lookup cache also costs one probe per call. Why is the inline cache still faster on a hit?

*Answer:* The global cache must hash the class and the message name and compare both on every send. The inline cache already knows the name (it is fixed at that site) and stores a single expected type, so a hit is one compare against a constant, followed by a direct call or a load at a known offset. It also never collides with other sites' entries. That is why the 1991 paper calls it the step beyond lookup caches.

> **warn:** Misconception: "inline caching means inlining the method." They are different. An inline cache stores the *lookup result* at the call site; the call still happens. Inlining copies the callee's body into the caller and is done later by an optimizing compiler, often using the types that the inline cache recorded (lesson 11).

> **key:** Inline caches exploit **type locality**: at a given site, the receiver is usually the same kind as last time. Each site remembers its last answer, guarded by a cheap type check. As a bonus, the caches record which types each site saw, which becomes the profile an optimizing compiler uses.

**Quiz:** A call site sees receivers of type A 99 times, then one B, then A again. With a classic one-entry inline cache that re-patches on every miss, how many misses happen in those 101 calls?
A. 1: only the first B misses
B. 3: the very first call, the B, and the A right after it
C. 2: the first call and the B
D. 0: the prologue check prevents all misses

*Answer:* B. 3: the very first call, the B, and the A right after it. The first call misses (empty cache) and patches to A. The B misses and re-patches to B. The next A then misses again and re-patches to A. A single-entry cache that flips back and forth is exactly the problem polymorphic inline caches solve (lesson 7).

## Lesson 6: Shapes: giving classless objects a fixed layout

Plain idea: an inline cache needs something cheap to compare. In Java every object has a class, so the check is "same class pointer?". But a JavaScript object is, by the language specification, a dictionary from property names to values, and you can add properties at any time. Comparing whole dictionaries would be hopeless. So engines invent a hidden "class" for objects that happen to have the same properties added in the same order.

Tiny example: `{x: 1, y: 2}` and `{x: 3, y: 4}` have the same keys in the same order. Store the key list and each key's position *once*, in a shared descriptor, and let each object hold only its values.

This descriptor was invented for Self, a prototype-based language with no classes. Chambers, Ungar and Lee ("An Efficient Implementation of SELF") introduced **maps**: an object's map records each slot's name and where it lives, and is shared by all objects cloned from the same prototype. Maps are immutable, so changing an object's format gives it a new map. They "look much like classes" to the implementation, while staying invisible to the programmer.

Every JavaScript engine does this under a different name. Mathias Bynens and Benedikt Meurer's "Shapes and Inline Caches" lists them: V8 calls them Maps (also called **hidden classes**), JavaScriptCore Structures, SpiderMonkey Shapes. We will say **shape**.

**Animation: Shape transitions as properties are added**
1. const o1 = {} starts at the empty shape.
2. o1.x = 1 transitions to a new shape that adds x at offset 0. The value 1 goes into the object's first slot.
3. o1.y = 2 transitions again: y at offset 1. Each shape only stores what it added and links back to its parent, forming a transition chain.
4. Any later object that adds x then y follows the same transitions and shares the shape. An inline cache can then check one shape pointer and load y from offset 1.
5. o2 adds y first, then x. The chain branches into a transition tree: same keys, different order, different shape, and x lives at a different offset.

```
// node --allow-natives-syntax shapes.js   (Node 22, V8 12.4)
const a = {x: 1, y: 2}, b = {x: 3, y: 4}, c = {y: 5, x: 6};
console.log(%HaveSameMap(a, b), %HaveSameMap(a, c));  // true false
const d = {}; d.x = 1; d.y = 2;
console.log(%HaveSameMap(a, d));                       // false
```
*Real output. %HaveSameMap is a V8 internal function exposed for debugging by the --allow-natives-syntax flag; never use it in production code.*

**Predict:** a = {x: 1, y: 2} and d = {} followed by d.x = 1; d.y = 2 have the same keys in the same order. The output says their maps differ. Why might that be?

*Answer:* Object literals get special treatment. Bynens and Meurer describe how V8 and SpiderMonkey give a literal like `{x: 1, y: 2}` a shape that already contains its properties, skipping the empty shape, so creating literals is fast. `d` instead walked the transition chain from the empty shape. Both shapes list x then y, but they are different shape objects, so an inline cache sees two kinds. Building objects the same way everywhere (one constructor or one literal form) keeps sites monomorphic.

**Why order and construction matter.** A shape check is a pointer comparison, so "same keys" is not enough: objects must have literally the same shape. Adding properties in different orders, adding them conditionally, or deleting them all create extra shapes. V8's write-up on fast properties adds that objects with many added and deleted properties can fall back to a slower **dictionary mode**, with no shared shape at all.

The security side, where an engine keeps using a shape after page code has changed it, is covered in *Browser security internals: architecture, sandboxes and patch gaps*, lesson 8. Here the point is performance: shapes turn a dictionary lookup into "compare one pointer, load at a fixed offset".

> **key:** A shape (map, hidden class) is a shared, immutable description of an object's layout. Objects built the same way share one, so an inline cache can guard on a single pointer compare and then read a field at a fixed offset, just as compiled code reads a C struct.

**Quiz:** Which constructor keeps a property-read site on `p.x` monomorphic across all points it creates?
A. function P(a) { if (a > 0) { this.x = a; this.y = 0 } else { this.y = 0; this.x = a } }
B. function P(a) { this.x = a; if (a > 0) this.big = true; this.y = 0 }
C. function P(a) { this.x = a; this.y = 0 }
D. function P(a) { this.x = a; if (a > 0) this.y = 0 }

*Answer:* C. function P(a) { this.x = a; this.y = 0 }. Only the third always adds the same properties in the same order. The first adds x and y in two orders, the second sometimes inserts big before y, and the fourth adds y only when a is positive, so points end up with two different shapes.

## Lesson 7: Polymorphic and megamorphic sites, measured

Plain idea: a one-entry inline cache is perfect while a site sees one shape and terrible when two shapes alternate, because every switch is a miss and a full lookup. The fix is to let the cache hold a few entries.

Hölzle, Chambers and Ungar named the cases in 1991. A site is **monomorphic** if it sees one receiver type, **polymorphic** if it sees a few, and **megamorphic** if it sees very many. Their informal look at Self found the degree of polymorphism is usually small, typically under ten, with this three-way split.

Their **polymorphic inline cache** (PIC): on a second miss, instead of re-patching the call, build a small stub routine and point the call at it. The stub tests "is it a Rect? jump to Rect.display; is it a Circle? jump to Circle.display; otherwise call the lookup", and each further miss extends the stub with one more case. In their Self system the stub had a fixed cost of 8 cycles plus 4 per type test, a site counted as megamorphic beyond ten types, and PICs gave a median speedup of 11% over plain inline caching (52% on the Richards benchmark).

For megamorphic sites, growing a stub forever wastes time and space, so the paper advises marking the site megamorphic and falling back to a generic strategy.

**Animation: One property-read site moving through IC states**
1. Uninitialized: the site has never run. The first execution does a full lookup.
2. Monomorphic: one shape S1 cached with its offset. Every hit is one compare and one load.
3. Polymorphic: a second shape arrives, so the cache keeps both and checks them in turn. Still fast, but each extra entry is one more compare.
4. V8 allows up to 4 shapes in the polymorphic state; this is the --max-valid-polymorphic-map-count flag, default 4 in our Node 22.
5. A fifth shape tips the site into megamorphic: it stops tracking shapes and uses a slower generic lookup. The optimizing compiler also loses the type list it would have specialized on.

**Measuring it.** We wrote one function, `for (i...) t += arr[i].x`, and fed it an array of 4096 objects drawn round-robin from k different shapes (each shape has a different number of properties added before `x`). After warming up, we timed 20,000 passes and took the best of three trials per k, in Node 22 with the JIT on.

**Animation: Cost of one o.x load vs number of shapes at the site (Node 22)**
1. Monomorphic: 0.54 ns per load, including the loop and array read around it.
2. Polymorphic, 2 and 4 shapes: 0.87 and 0.96 ns. The compiled code tests a few shapes in sequence, which costs a little more.
3. Past V8's limit of 4, the site goes megamorphic: about 2.7 ns from 5 shapes up, roughly 5 times the monomorphic cost, and flat after that because the generic path does not care how many shapes there are.

A second run on a busier machine gave 0.71, 0.99, 0.98, 3.27, 3.29 and 3.30 ns: the absolute values moved, the cliff between 4 and 5 shapes did not. For comparison, the same benchmark with `node --jitless` took 15 to 19 ns per load at every k: without the optimizing compiler even the monomorphic case pays interpreter overhead, so IC states matter most inside JIT-compiled code.

> **warn:** Misconception: "polymorphism is slow, so avoid interfaces and inheritance." The cost is per *site*, not per program. A site that sees 2 to 4 shapes was within 2 times of monomorphic here. The cliff is megamorphism, typically in generic helpers (a `get(obj, key)` used across a whole codebase) that see every shape in the program.

> **key:** Inline caches have states: uninitialized, monomorphic, polymorphic (a few entries, 4 in V8) and megamorphic (generic and much slower). Keep hot sites to a few shapes; megamorphic sites cost both a slower lookup and the type information the optimizer needs.

**Quiz:** A hot utility `function readId(o) { return o.id }` is called with request objects, user objects, order objects, cart objects, session objects and log objects, each built differently. What happens at the `o.id` site and what is a reasonable fix?
A. It stays monomorphic because the property name is always id
B. It goes polymorphic with 6 entries, which is as fast as monomorphic
C. It goes megamorphic in V8 (more than 4 shapes); give these objects a common shape for id, or read id at call sites that each see one type
D. It throws an exception after 4 shapes

*Answer:* C. It goes megamorphic in V8 (more than 4 shapes); give these objects a common shape for id, or read id at call sites that each see one type. Inline caches key on shape, not on property name. Six shapes exceed V8's polymorphic limit of 4, so the site becomes megamorphic. Either make the objects share a layout for the hot fields or move the read to sites that each see only one kind of object.

**Quiz:** In the 1991 PIC design, why does the stub jump straight to each method's body, skipping its prologue type check?
A. The prologue check is removed from all methods once PICs exist
B. The stub has just tested the receiver's type, so checking it again would be redundant
C. Methods called from stubs are compiled without prologues
D. Skipping the prologue avoids a stack overflow

*Answer:* B. The stub has just tested the receiver's type, so checking it again would be redundant. The stub tests "if type = rectangle, jump to method", so the type is already verified. Methods keep their prologue check because monomorphic sites with ordinary inline caches still call them through it.

## Lesson 8: Quickening: CPython's specializing adaptive interpreter

Plain idea: you can get much of a JIT's benefit without generating any machine code, by letting bytecode **rewrite itself** into versions specialized for the types it actually sees. `BINARY_OP (+)` that keeps seeing two ints can become `BINARY_OP_ADD_INT`, a handler with no type dispatch at all, and change back if floats start showing up.

Replacing slow instructions with faster variants at run time is called **quickening**. CPython adopted it in 3.11 through PEP 659, "Specializing Adaptive Interpreter", which states the goal: specialize "aggressively, but over a very small region", and adjust to mis-specialization "rapidly and at low cost".

```
import dis
def f(a, b):
    return a + b * 2
for i in range(1000): f(i, 3)
dis.dis(f, adaptive=True)          # after 1000 int calls
  3           LOAD_FAST_BORROW_LOAD_FAST_BORROW 1 (a, b)
              LOAD_SMALL_INT           2
              BINARY_OP_MULTIPLY_INT   5 (*)
              BINARY_OP_ADD_INT        0 (+)
              RETURN_VALUE
for i in range(1000): f(float(i), 3.0)
dis.dis(f, adaptive=True)          # after 1000 float calls
  3           LOAD_FAST_BORROW_LOAD_FAST_BORROW 1 (a, b)
              LOAD_SMALL_INT           2
              BINARY_OP_EXTEND         5 (*)
              BINARY_OP_ADD_FLOAT      0 (+)
              RETURN_VALUE
```
*Python 3.15, output trimmed (RESUME lines removed). The same code object re-specialized: float times int became BINARY_OP_EXTEND (it calls a helper for that type pair, stored in its cache), float plus float BINARY_OP_ADD_FLOAT.*

**How it works.** PEP 659 groups instructions into **families**: a generic instruction, an **adaptive** form that counts executions and tries to specialize, and several **specialized** forms such as `BINARY_OP_ADD_INT`. A specialized instruction first checks its assumption (are both operands exact ints?). If yes, it does the fast work; if not, it **deoptimizes** locally: it runs the generic operation this time and counts a miss.

The counters live in the inline cache entries of lesson 5. CPython's source (`pycore_code.h`) sets the warm-up so that an instruction tries to specialize "the *second* time" it executes, because "most types stabilize by the second execution", and lets a specialized instruction re-specialize "after 53 misses (a prime number, useful for avoiding artifacts if every nth value is a different type)".

```
# warm.py: call a fresh f(a, b) = a + b k times, then print
# the specialized name of its BINARY_OP
for k in range(0, 6): print(k, first_spec(k))
0 BINARY_OP
1 BINARY_OP
2 BINARY_OP_ADD_INT
3 BINARY_OP_ADD_INT
4 BINARY_OP_ADD_INT
5 BINARY_OP_ADD_INT

# respec.py: specialize for ints, then call with floats
after 10 int calls: BINARY_OP_ADD_INT
float call 53: BINARY_OP_ADD_FLOAT
```
*Real output from two small scripts on Python 3.15: specialization on the second execution, re-specialization on the 53rd miss, matching the constants in the source.*

**Animation: Life cycle of one BINARY_OP (+) site**
1. Every BINARY_OP starts adaptive, with a small warm-up counter in its inline cache.
2. On its second execution with two ints it rewrites itself in place to BINARY_OP_ADD_INT. From now on, a hit costs one type check and an int add.
3. A float pair arrives: the guard fails, the generic add runs for this call, and the miss counter ticks. No machine code to throw away, so a miss is cheap.
4. After 53 misses the instruction gives up on ints and returns to the adaptive form, which re-specializes for what it sees now: floats.

**Why per-instruction is a clever size.** The PEP's rationale: specializing regions larger than one instruction requires handling deoptimization in the middle of a region, but "specialization at the level of individual bytecodes makes de-optimization trivial, as it cannot occur in the middle of a region." A specialized instruction that misses simply does the generic thing. Compare this with a JIT, which must rebuild an interpreter frame from optimized machine state (lesson 12).

The PEP estimated speedups of 10% to 60%, mostly from attribute loads, global variable loads and calls; the instruction format stays 16 bits (an 8-bit opcode and an 8-bit operand) so tools that read bytecode keep working. The cost is memory: our two-line `f` takes 34 bytes of bytecode, six instructions plus eleven 16-bit cache entries.

**Exponential backoff.** If an instruction keeps failing to specialize (say a site sees ints and strings mixed), retrying every time would waste effort. CPython's `pycore_backoff.h` uses 16-bit counters with a 13-bit value and a 3-bit backoff field; each failure waits longer before the next attempt, using values one below primes near powers of two: 1, 6, 30, 126, 508, 2052, then 8190. The source notes the same counter type is used by CPython's optional tier-2 optimizer to decide when to build a trace for hot code (lesson 14).

> **warn:** Misconception: "specialized bytecode is unsafe if the types change." Every specialized instruction checks its assumption each time it runs and falls back to the generic behavior on a miss. Specialization changes speed, never results.

> **key:** Quickening rewrites each bytecode instruction into a type-specialized form after it has seen its operands, guards the assumption on every execution, and reverts cheaply after repeated misses. It is speculation and deoptimization at the scale of one instruction, with no machine code.

**Quiz:** A site alternates int and float operands on every call, forever. What will CPython 3.15's specializer do over time?
A. Specialize, accumulate misses, revert after 53, re-specialize for whatever it sees next, and repeat; failing attempts back off exponentially
B. Specialize once for ints and stay there, missing on every float
C. Compile the site to machine code to handle both types
D. Raise a TypeError when the types change

*Answer:* A. Specialize, accumulate misses, revert after 53, re-specialize for whatever it sees next, and repeat; failing attempts back off exponentially. A specialized form tolerates misses but reverts after 53 of them. The adaptive form then re-specializes for the type it sees, which may flip again. Backoff limits how often failing attempts are retried, so the overhead stays small even when the site never settles.

## Lesson 9: When to compile: counters, tiers and the price of waiting

Plain idea: compiling costs time up front and saves time on every later run. Compile a function that runs once and you lose; leave a function that runs a billion times in the interpreter and you lose more. The VM cannot see the future, so it guesses from the past: code that has run often will probably keep running.

Tiny model with lesson 3's numbers: HotSpot's interpreter ran the loop body in 7.60 ns and C2's code in 1.19 ns, a saving of 6.41 ns per iteration. If compiling costs C microseconds, compiling pays off after C / 6.41 ns iterations: about 78,000 iterations if C is 500 microseconds.

$$
n^{*} = \frac{C}{t_{\text{interp}} - t_{\text{compiled}}} = \frac{500\,\mu\text{s}}{7.60\,\text{ns} - 1.19\,\text{ns}} \approx 78{,}000 \text{ iterations}
$$
*Break-even point for one compile. The compile cost C here is an illustrative value, not a measurement; the per-iteration times are lesson 3's.*

**Animation: Interpret forever, or pay to compile? (simplified model)**
1. With a 500 microsecond compile, the compiled line starts higher but is flatter; they cross at about 78,000 iterations. Code that runs less than that should stay interpreted.
2. A cheap compiler (100 microseconds) breaks even after about 15,600 iterations. This is why VMs add fast, lightly optimizing tiers: they pay off for lukewarm code.
3. An expensive optimizing compile (1000 microseconds) needs about 156,000 iterations. Simplified: real compilers run on background threads, and code quality differs per tier.

**Tiers.** Because no single compiler is right for both lukewarm and scorching code, VMs stack several. HotSpot's source (`compilationPolicy.hpp`) defines five levels: level 0 is the interpreter, level 1 is C1 (the fast compiler) with full optimization and no profiling, level 2 is C1 with invocation and backedge counters, level 3 is C1 with full profiling, and level 4 is C2 (the optimizing compiler) "with full profile guided optimization". The usual path is 0, 3, 4: interpret, then run C1 code that keeps collecting a profile, then let C2 use that profile.

A **backedge** is a jump back to the start of a loop, so counting backedges counts loop iterations. The policy compiles a method from level 0 to level 3 when this predicate holds, where i counts invocations, b counts backedges and s is a scale factor that grows when the compile queue is long:

$$
i > 200\,s \;\lor\; \bigl(i > 100\,s \;\land\; i + b > 2000\,s\bigr)
$$
*Level 0 to 3 with this JVM's defaults (Tier3InvocationThreshold 200, Tier3MinInvocationThreshold 100, Tier3CompileThreshold 2000). Level 3 to 4 uses 5000, 600 and 15000.*

We read the defaults from our JDK 27 with `java -XX:+PrintFlagsFinal`. The comment explains the shape of the rule: it tries "to equalize the time that is spent profiling each method", so a method with a big loop qualifies after fewer calls. The source also notes level 3 code is about 30% slower than level 2 because of its profiling, so when C2's queue is long the policy may go 0 to 2 first to avoid lingering in slow profiled code.

To see the tiers in action, we timed each call of a Java method that sums `area()` over 1000 objects, 20,000 calls in a fresh JVM, and took the median time per bucket of calls.

**Animation: Java warm-up: median time per call of total() (JDK 27)**
1. Interpreter: about 22 to 24 microseconds per call (the first call, 40, also pays for class loading and first-time setup).
2. C1 with profiling: about 3.5 microseconds. With s = 1 the rule fires after about 100 calls (i > 100 and i + b > 2000, since each call adds 1000 backedges), and the loop itself is compiled for on-stack replacement during call 61 (lesson 10).
3. C2: about 1.0 microsecond, 23 times faster than the interpreter. Level 4 needs more than 600 profiled calls, so it arrives inside the 201 to 1000 bucket. Two runs gave the same medians within 1 microsecond.

**V8's tiers.** V8's Maglev announcement (December 2023) describes four: the **Ignition** interpreter, the **Sparkplug** baseline compiler added in 2021, which compiles bytecode to machine code "almost instantaneously", the **Maglev** optimizing compiler, which aims for "good enough code, fast enough", and **TurboFan**, the optimizing compiler for peak speed. Measured with Chrome 117: TurboFan runs the JetStream suite 4.35 times as fast as Ignition alone; Sparkplug improves JetStream by 45% over Ignition and Speedometer (simulated web-app interactions) by 41%. Short-running page code benefits most from the cheap tiers, exactly as the break-even plot predicts.

Embedders choose their own settings: the V8 in our Node 22 reports `--maglev` off by default, and in our `--trace-opt` runs, every optimizing compile it logged targeted TurboFan, while the V8 in Node 24 reports it on. TurboFan's back end has since moved to a control-flow-graph IR, [Turboshaft](https://v8.dev/blog/leaving-the-sea-of-nodes).

> **warn:** Misconception: "the JIT compiles everything the first time it runs." Every mainstream VM starts in an interpreter or a cheap baseline tier and promotes code only after counters say it is hot. Compiling everything with the top tier would waste time on code that runs once and would lack the profile the optimizer needs.

> **key:** Tiering is an economic decision: promote code when the expected future savings exceed the compile cost. Counters of calls and loop backedges are the VM's evidence; cheap tiers serve lukewarm code, and the expensive optimizer waits for code that is hot and has a stable profile.

**Quiz:** A command-line tool runs for 40 ms and spends its time in many functions that each run a few hundred times. Which tier is most likely to pay off?
A. The top optimizing compiler, because it produces the fastest code
B. Ahead-of-time compilation of every function at startup
C. No tier matters for short programs
D. A fast baseline compiler or the interpreter, because an expensive compile cannot be repaid in so few executions

*Answer:* D. A fast baseline compiler or the interpreter, because an expensive compile cannot be repaid in so few executions. Break-even needs enough executions to repay the compile. A few hundred runs per function rarely repay an optimizing compile, while a cheap tier (Sparkplug-style) pays off quickly. V8's Maglev post reports that Sparkplug alone lifts Speedometer, which is mostly short-running page code, by 41% over Ignition, while TurboFan makes it more than 1.5 times as fast.

**Quiz:** Under HotSpot's level 0 to 3 rule with s = 1, which method is compiled first: method A, called 150 times with no loops, or method B, called 101 times with a 50-iteration loop inside?
A. A, because it has more invocations
B. B, because i > 100 and i + b = 101 + 5050 > 2000
C. Neither, both need more than 200 calls
D. Both at the same moment

*Answer:* B. B, because i > 100 and i + b = 101 + 5050 > 2000. A has i = 150: not above 200, and i + b = 150 is below 2000. B has i = 101 > 100 and i + b = 101 + 101 x 50 = 5151 > 2000, so B qualifies. Loops count toward hotness.

## Lesson 10: On-stack replacement: switching to compiled code mid-loop

Plain idea: tiering by call counts has a blind spot. A function called once that loops a billion times never gets a second call, so it never reaches the compiled version through the normal entrance. The VM must switch it to compiled code *while it is running*, in the middle of the loop.

That switch is **on-stack replacement** (OSR). HotSpot's glossary defines it: the interpreter "discovers that a method is looping, requests the compiler to generate a special nmethod with an entry point somewhere in the loop (specifically, at a backward branch), and transfers control to that nmethod". An **nmethod** is HotSpot's name for a compiled method in its code cache.

```
static long f(int n) { long s = 0; for (int i = 0; i < n; i++) s += i % 7; return s; }

$ javap -c Loop        (bytecode of f, trimmed)
   4: iload_3            // loop head: i
   5: iload_0            // n
   6: if_icmpge  23      // exit when i >= n
   ...
  17: iinc       3, 1
  20: goto       4       // the backedge

$ java -XX:+PrintCompilation Loop 20000000   (lines for f)
28    8 %     3       Loop::f @ 4 (25 bytes)
28    9       3       Loop::f (25 bytes)
28   10 %     4       Loop::f @ 4 (25 bytes)
30    8 %     3       Loop::f @ 4 (25 bytes)   made not entrant: OSR invalidation of lower level
52   10 %     4       Loop::f @ 4 (25 bytes)   made not entrant: uncommon trap
```
*JDK 27, real output. Columns: milliseconds since start, compile id, % marks an OSR compile, tier level, method, and @ 4 is the bytecode index of the OSR entry: the loop head that the goto at index 20 jumps back to.*

Reading the log: the loop's backedge counter passed the OSR threshold (the source says OSR transitions use `b > TierXBackEdgeThreshold * s`; 60,000 for level 3 and 40,000 for level 4 here), so HotSpot compiled `f` from the loop head at level 3, then again at level 4. Once the level 4 OSR code existed, the level 3 OSR code was retired ("made not entrant" means new executions may no longer enter it). The whole 20-million-iteration loop then ran in C2 code entered through the side door at bytecode 4.

The OSR code must start from the interpreter's state: the current values of `s`, `i` and `n` sitting in the interpreter frame. So an OSR entry first copies those values into the registers and stack slots the compiled code expects, then jumps into the compiled loop.

**Animation: Which code runs Loop::f over time (simplified from the log)**
1. The JVM starts and f begins its loop in the interpreter, counting backedges as it goes.
2. Around 28 ms the counters cross the thresholds: level 3 OSR code is compiled and entered at bytecode 4, and C2 starts compiling its own OSR version from the profile.
3. By 30 ms the level 4 OSR code runs the loop and the level 3 version is retired. Timestamps are when each log line was printed, at 1 ms resolution.
4. At 52 ms the loop finally exits, and the C2 code is made not entrant with reason "uncommon trap". Execution of f finishes back in the interpreter.

**Predict:** The C2 OSR code was thrown away with "uncommon trap" at the exact moment the loop ended. What do you think C2 assumed about the loop exit branch?

*Answer:* That it never happens. Running with `-Xlog:deoptimization=debug` printed `trap_bci=6 osr_bci=4 unstable_if`: bytecode 6 is the `if_icmpge` loop exit. When C2 compiled, the profile showed that branch had never been taken, so instead of compiling the code after the loop it compiled a trap that returns to the interpreter. HotSpot's glossary describes this: "C2 typically compiles for the common case". The trap fired once, at the very end, which costs almost nothing here. Lessons 11 and 12 explain this pattern in general.

**OSR elsewhere.** V8 does the same: our `node --trace-opt` run of a script with one long top-level loop printed `compiling method ... (target TURBOFAN) OSR`. V8's Sparkplug post explains a design choice that makes this easy: Sparkplug keeps "interpreter-compatible stack frames", the same layout Ignition uses, so "any OSR logic that works for the interpreter will work for Sparkplug" and the VM can swap between the two "with almost zero frame translation overhead".

The idea of switching only at certain points goes back to Self: Hölzle, Chambers and Ungar (PLDI 1992) let optimized code be interrupted only at **interrupt points**: method prologues and "the end of loop bodies (backward branches)", so that the state to translate is well defined there. Loop backedges are still where VMs check counters and enter OSR code.

> **key:** OSR lets a running activation move from the interpreter into compiled code at a loop backedge. The compiled OSR entry takes the interpreter frame's live values as input. It is the reverse direction of deoptimization, which moves an activation from compiled code back to the interpreter.

**Quiz:** Why can call-count thresholds alone never compile `main()` that contains a single long-running loop?
A. main() runs once, so its invocation counter never reaches the threshold; only backedge counting plus OSR can move the running loop to compiled code
B. main() is always interpreted by law of the JVM specification
C. Loops cannot be compiled, only straight-line code
D. The JIT only compiles methods with arguments

*Answer:* A. main() runs once, so its invocation counter never reaches the threshold; only backedge counting plus OSR can move the running loop to compiled code. Invocation counters measure calls. A method entered once and looping forever is hot but rarely called, so the VM counts backedges and compiles an OSR version entered mid-loop at a backward branch.

**Quiz:** In PrintCompilation output, what does `10 %     4       Loop::f @ 4` tell you?
A. Compile number 10 is a level 4 (C2) on-stack-replacement compile of Loop::f, entered at bytecode index 4
B. Loop::f took 10% of run time at level 4
C. Loop::f was deoptimized 4 times
D. Line 4 of the source was compiled 10 times

*Answer:* A. Compile number 10 is a level 4 (C2) on-stack-replacement compile of Loop::f, entered at bytecode index 4. The columns are compile id, flags (% marks OSR), tier level, method and, for OSR compiles, the bytecode index of the entry point. HotSpot's compileTask.cpp prints % when the method is an OSR compile.

## Lesson 11: Speculative optimization: type feedback, guards and inlining

Plain idea: an optimizing JIT compiles for the program it has *seen*, not for every program the language allows. If the profile says `x.area()` has only ever called `Sq.area`, the compiler bets it will stay that way: it inlines `Sq.area`'s body and protects the bet with a cheap check called a **guard**. If the guard ever fails, the code bails out (lesson 12). That is **speculative optimization**.

The profile comes from the interpreter's inline caches and counters (lessons 5 to 8). Hölzle and Ungar ("Optimizing Dynamically-Dispatched Calls with Run-Time Type Feedback", PLDI 1994) named this **type feedback**: feed the receiver types recorded at run time back to the compiler so it can inline "any dynamically-dispatched call". For large Self programs it cut call frequency by a factor of 3.6 and ran 1.7 times faster.

```
static double total(Shape[] a) { double t = 0; for (Shape x : a) t += x.area(); return t; }
// phase 1: 20,000 calls with only Sq objects; phase 2: half Sq, half Circ

$ java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining -XX:+PrintCompilation Tiers
91   22       4       Tiers::total (42 bytes)
          @ 27   Tiers$Sq::area (10 bytes)   inline (hot)
                 \-> TypeProfile (1154788/1154788 counts) = Tiers$Sq
phase 1 done 2.5954E8
162   22       4       Tiers::total (42 bytes)   made not entrant: uncommon trap
162   53       4       Tiers::total (42 bytes)
          @ 27   Tiers$Sq::area (10 bytes)   inline (hot)
          @ 27   Tiers$Circ::area (14 bytes)   inline (hot)
                 \-> TypeProfile (1500/1740323 counts) = Tiers$Circ
                 \-> TypeProfile (1738823/1740323 counts) = Tiers$Sq
```
*JDK 27, real output reformatted onto separate lines and trimmed. Bytecode 27 is the invokeinterface call to area(). After phase 2 began, the recompiled code inlines both receivers.*

**What C2 did.** The type profile at bytecode 27 said 1,154,788 out of 1,154,788 receivers were `Sq`, so C2 inlined `Sq.area` (`s * s`) straight into the loop behind a class check. No call, no lookup: only the class check and the inlined multiply remain on the fast path. When phase 2 fed `Circ` objects, the check failed; `-Xlog:deoptimization=debug` reported `trap_bci=27 class_check`. HotSpot threw the code away, profiled a little more, and recompiled with both classes inlined: a two-way type test, like a polymorphic inline cache compiled into the loop.

The same pattern appears in V8's Maglev post: when Maglev sees `o.x` and "knows from the runtime feedback that o always has one specific shape, it will generate an SSA node to check at runtime that o still has the expected shape, followed by a cheap LoadField node".

**Animation: Speculating on one receiver type inside total()**
1. Compiled loop for phase 1: load the element and test its class against the one class the profile saw.
2. Guard passes: the inlined body runs. No virtual call, no inline cache probe, and the multiply can stay in registers. This is the fast path every iteration in phase 1.
3. A Circ arrives: the guard fails and control goes to an uncommon trap, which hands the activation back to the interpreter.

**Guards are not the only kind of bet.** Maglev's post distinguishes facts that need a run-time check from facts the compiler can rely on by **registering a dependency** with the runtime instead. A global that has never changed can be embedded as a constant; "if the runtime ever mutates that global, it'll also take care to invalidate and deoptimize that machine code". A shape no object has ever transitioned away from is "stable", so the compiler need not even recheck it. HotSpot's glossary gives the Java version: a dependency such as "a given class has no subclasses" lets the compiler bind calls directly, and loading a new class that breaks it forces dependent code to be discarded.

Once guards and dependencies pin down types, the classic optimizations from the prereq course apply to a dynamic language: inlining, constant folding, dead-code elimination, keeping untagged numbers in registers, removing redundant checks, and escape analysis (on by default in HotSpot's C2), which lets objects that never leave compiled code skip heap allocation.

> **warn:** Misconception: "a guard that never fails is wasted work." It is the price of being allowed to optimize at all. One compare and a well-predicted branch replace a lookup, a call and generic type dispatch. The danger is the opposite case: a guard that fails often, which causes repeated deoptimization (lesson 12).

> **key:** An optimizing JIT turns observed types into assumptions. Each assumption is protected either by a guard in the code (checked every time) or by a dependency registered with the runtime (checked when the world changes). Both lead to the same exit when they fail: deoptimization.

**Quiz:** A JIT compiles a function that reads the global CONFIG.debug, which has been false ever since startup. Which approach avoids any per-call check while staying correct?
A. Embed false as a constant and never look at CONFIG again
B. Ask the programmer to declare CONFIG constant
C. Insert a guard that reloads and compares CONFIG.debug on every call
D. Embed false as a constant and register a dependency, so that writing CONFIG.debug invalidates and deoptimizes the code

*Answer:* D. Embed false as a constant and register a dependency, so that writing CONFIG.debug invalidates and deoptimizes the code. Embedding without a dependency is unsound: a later write would be ignored. A guard is correct but costs a check per call. A registered dependency costs nothing on the fast path and invalidates the code only if the value ever changes, as Maglev's post describes.

**Quiz:** Why did HotSpot's recompiled total() inline both Sq.area and Circ.area instead of making the call fully virtual?
A. C2 always inlines every implementation of an interface
B. Circ.area is shorter than Sq.area
C. The new type profile at that call site showed exactly two receiver classes, so a two-way type test with both bodies inlined was still cheap
D. Virtual calls are not allowed inside loops

*Answer:* C. The new type profile at that call site showed exactly two receiver classes, so a two-way type test with both bodies inlined was still cheap. The second PrintInlining block lists two TypeProfile entries at bytecode 27. With a small number of receiver types the compiler can test each and inline each, the compiled analogue of a polymorphic inline cache.

## Lesson 12: Deoptimization: bailing out without losing your place

Plain idea: when a guard fails, the optimized code is in the middle of doing something, with values in CPU registers, some variables optimized away and several functions inlined into one. The VM must continue the *same* computation in the interpreter, exactly where it left off, as if the optimized code had never existed. Rebuilding that interpreter state is **deoptimization**.

HotSpot's glossary defines it as converting a compiled (or more optimized) stack frame into an interpreted (or less optimized) one, and also discarding compiled code "whose dependencies (or other assumptions) have been broken".

**The original design.** Hölzle, Chambers and Ungar introduced dynamic deoptimization in Self (PLDI 1992), first to debug optimized code. Their compiler emits debugging information at each **interrupt point**: **scope descriptors** for the method and every method inlined into it, recording for each argument, local and pending expression either a constant or the location (register or stack slot) holding its value, plus a mapping from each machine-code address to a source position in a scope.

With that metadata the transformation is mechanical: save and remove the optimized frame, work out the source-level activations inside it, create an unoptimized frame for each, and copy every value into its unique slot. One optimized frame that had `B` and `C` inlined into `A` becomes three interpreter frames.

**Animation: One optimized frame becomes three interpreter frames**
1. A guard fails inside code where B and C were inlined into A. Physically there is one frame; logically three calls are in progress.
2. The deoptimizer looks up the failing PC in metadata the compiler saved: which inlined scopes are active, which bytecode each was at, and where each variable lives (a register, a stack slot or a known constant).
3. It builds one interpreter frame per scope, fills in every value and bytecode position, and resumes the innermost one in the interpreter. Execution continues as if it had never been optimized.

**Modern VMs still do exactly this.** V8's Maglev post: Maglev "attaches abstract interpreter frame state to nodes that can deoptimize"; that state "maps interpreter registers to SSA values" and becomes metadata during code generation. "The deoptimizer interprets this data, reading values from the interpreter frame and machine registers and putting them into the required places for interpretation."

**Eager and lazy.** If a guard fails in running code, the frame is deoptimized immediately: V8 logs this as `deopt-eager`. If instead a dependency breaks while the code sits lower on the stack, the Self paper describes doing it **lazily**: change the return address of the function it called, so the frame is transformed only when that callee returns to it, which avoids rewriting frames in the middle of the stack.

```
function add(a, b) { return a + b; }
let s = 0;
for (let i = 0; i < 1e6; i++) s = add(s, i);
console.log("ints done", s);
let t = "";
for (let i = 0; i < 10; i++) t = add(t, "x");

$ node --trace-deopt deopt.js        (Node 22, addresses removed)
[bailout (kind: deopt-eager, reason: overflow): ... deoptimizing <JSFunction add>
[bailout (kind: deopt-eager, reason: not a Smi): ... deoptimizing <JSFunction (sfi = ...)>
[bailout (kind: deopt-eager, reason: Insufficient type feedback for generic named access): ...
ints done 499999500000
[bailout (kind: deopt-eager, reason: not a Number or Oddball): ... deoptimizing <JSFunction add>
```
*Four real bailouts. The unnamed function is the top-level script, optimized through OSR.*

**Reading the bailouts.** (1) `add` was optimized for Smi addition; once the running sum passed 2,147,483,647 (around i = 65,536 by our calculation) the add overflowed the Smi range. (2) The OSR-compiled loop had assumed `s` was a Smi; now it is a heap number. (3) Code after the loop, most likely the `console.log` property access, had never run, so it had no feedback; reaching it deoptimizes. (4) `add` was re-optimized for numbers, and a string arrived. Each time V8 rebuilt an Ignition frame and continued; the program's output is correct.

HotSpot reports the same events with `-Xlog:deoptimization=debug`, for example `trap_bci=27 class_check maybe_recompile` from lesson 11.

**Predict:** What would happen if a function's assumptions failed every time it was recompiled: optimize, deoptimize, optimize again, forever?

*Answer:* That is a **deoptimization loop**, and it can be slower than never optimizing, since each round pays a compile and a deopt. VMs cap it. This JDK's flags include `PerMethodRecompilationCutoff = 400` ("After recompiling N times, stay in the interpreter"), `PerMethodTrapLimit = 100` and `PerBytecodeTrapLimit = 4`; HotSpot also recompiles without the failed speculation, which is why lesson 11's second compile handled both classes. In V8 the visible symptom is the same function appearing again and again in `--trace-deopt`.

> **warn:** Misconception: "deoptimization means the program had a bug." It is a normal, expected event: the optimizer bet on a pattern and the program changed. A handful of deopts during warm-up is healthy. Only repeated deopts of the same hot function, or a hot path that stays deoptimized, are a performance problem.

> **key:** Deoptimization makes speculation safe. The compiler records, for every point where a guard can fail, how to rebuild the interpreter frames from machine state; the deoptimizer uses that map to resume in the interpreter at the right bytecode with the right values. Its cost is metadata size and a slow transition, paid only when a bet loses.

**Quiz:** Why must optimized code keep deopt metadata even for variables it optimized away entirely?
A. The garbage collector needs it to find dead objects
B. If a guard fails, the interpreter frame must hold every source-level variable, so the metadata must say how to recover each one (for example, as a known constant)
C. Debuggers are not allowed to attach to optimized code
D. Optimized code cannot use CPU registers without it

*Answer:* B. If a guard fails, the interpreter frame must hold every source-level variable, so the metadata must say how to recover each one (for example, as a known constant). The interpreter expects a complete frame. The Self paper's scope descriptors record either a run-time location or a compile-time constant for each variable, so even an eliminated variable can be materialized when the code bails out.

**Quiz:** In the trace, why did code after the loop deoptimize with "Insufficient type feedback"?
A. console.log is not allowed in optimized code
B. The loop variable overflowed
C. Strings cannot be logged from TurboFan code
D. The optimizing compiler compiled code that had never run in the interpreter, so there was no profile, and it planted a bailout there instead of guessing

*Answer:* D. The optimizing compiler compiled code that had never run in the interpreter, so there was no profile, and it planted a bailout there instead of guessing. When the OSR compile happened, the statements after the loop had never executed and their feedback slots were empty. Rather than compiling slow generic code for them, the compiler inserted a deopt point, the same "compile for the common case" idea as HotSpot's uncommon traps.

## Lesson 13: Tracing JITs: compiling the path a loop actually takes

Plain idea: instead of compiling whole functions, record what the program *does* during one trip around a hot loop, including inside any calls, and compile that straight-line recording. The recording is a **trace**. Every `if` along the way becomes a guard that leaves the trace if the program goes the other way.

Bolz, Cuni, Fijalkowski and Rigo ("Tracing the Meta-Level: PyPy's Tracing JIT Compiler", 2009) give the two assumptions behind it: "programs spend most of their runtime in loops" and "several iterations of the same loop are likely to take similar code paths". They trace the idea back to the Dynamo project, which optimized machine code at run time, and later Java and JavaScript VMs, including Mozilla's TraceMonkey.

**The phases** (from the same paper): interpret and profile, counting backward jumps to find hot loops; trace, recording every operation with its actual operands for one iteration until execution returns to the same position (the **position key**, such as function plus program counter); compile the trace, which is a loop with no internal branches; run it until a guard fails, then fall back to the interpreter. Calls are inlined into the trace for free, because the recorder simply follows execution into them.

LuaJIT, Mike Pall's JIT for Lua, is the best-known production tracing JIT. Its documentation lists the knobs: a loop or call is hot after **hotloop = 56** iterations, and a side exit that is taken **hotexit = 10** times gets its own **side trace**.

```
local s = 0
for i = 1, 1000 do
  if i % 4 == 0 then s = s + 1000 else s = s + i end
end
print(s)

$ luajit -jv side.lua
[TRACE   1 side.lua:2 loop]
[TRACE   2 (1/5) side.lua:3 -> 1]
625000
```
*LuaJIT 2.1, real output. Trace 1 is the loop. Trace 2 is a side trace attached to exit 5 of trace 1, at line 3, which jumps back to trace 1 when it ends.*

```
$ luajit -jdump=bitsx side.lua      (trace 1, colors removed, trimmed)
---- TRACE 1 start side.lua:2
0006  MODVN    5   4   0  ; 4
0007  ISNEN    5   1      ; 0
0008  JMP      5 => 0011
0011  ADDVV    0   0   4
0012  FORL     1 => 0006
---- TRACE 1 IR
0008 ------ LOOP ------------
0009    int BAND   0006  +3
0010 >  int NE     0009  +0          <- guard: i % 4 ~= 0 (this is exit 5)
0011 >+ int ADDOV  0006  0005        <- s = s + i, guard: no overflow
0012  + int ADD    0006  +1
0013 >  int LE     0012  +1000       <- guard: loop continues
---- TRACE 1 stop -> loop
---- TRACE 1 exit 5                 (printed 10 times, then:)
---- TRACE 2 start 1/5 side.lua:3
```
*Real output, colors and snapshot lines removed, annotations added. Lines marked > are guards. The recorder saw an iteration where i % 4 was not 0, so the else branch is the trace and the then branch is a guard exit.*

**Reading the trace.** The recorded iteration took the `else` path, so trace 1 contains only `s = s + i`. The `i % 4 == 0` test became a guard, `NE`, and LuaJIT even replaced the modulo with `BAND +3` (bitwise and with 3), which is equal for a non-negative integer counter. `ADDOV` is an add with an overflow guard: LuaJIT is using integers here and must leave if the sum would not fit.

Every fourth iteration, guard 0010 fails and the trace exits to the interpreter through exit 5. After 10 such exits (hotexit), LuaJIT recorded trace 2 for the `then` path, starting at that exit and linking back into trace 1. Now both paths run as machine code; the guard failure becomes a jump between traces instead of a trip through the interpreter.

**Animation: A root trace, a hot exit and its side trace**
1. The interpreter counts loop iterations; once hot, LuaJIT records one iteration and compiles it as trace 1.
2. Three iterations in four pass the guard and loop inside trace 1 without leaving machine code.
3. Every fourth iteration the guard fails: exit 5 restores the interpreter state from a snapshot (LuaJIT's deopt metadata: where each interpreter slot's value lives at that exit) and the interpreter runs that iteration.
4. After the exit has been taken 10 times, LuaJIT records a side trace from it. Exits now jump to trace 2, which jumps back to trace 1: the whole loop runs compiled.

**Meta-tracing.** PyPy applies tracing "one level down": it traces the *interpreter* while it runs the user's program. Naively that traces one iteration of the interpreter's dispatch loop, which is useless, so the interpreter author adds two hints, notably `jit_merge_point` at the top of the dispatch loop, telling the tracer that the user program's position (not the interpreter's) is the position key. The tracer then unrolls the dispatch loop and constant-folds the bytecode away, so writing an interpreter yields a JIT.

**Tradeoffs.** Traces are excellent for loop-heavy code with stable paths and give inlining for free. Code with many unpredictable branches creates many side traces and repeated recording, so tracing VMs bound the work: LuaJIT's documented limits include at most 1000 traces and 100 side traces per root trace. A different route from interpreter to JIT is [GraalVM Truffle](https://www.graalvm.org/latest/graalvm-as-a-platform/language-implementation-framework/), which derives compiled code from an interpreter by partial evaluation instead of tracing.

> **warn:** Misconception: "a trace compiles the code the programmer wrote." It compiles one *execution*: whichever iteration was recorded. In our example the recorded path was the common one, but the recorder takes whatever iteration it lands on; a rare path becomes the main trace if it happens to be recorded, and the common path then runs through a side trace.

> **key:** A tracing JIT records one iteration of a hot loop across calls and compiles it as straight-line code with guards; hot guard exits grow side traces. Method JITs compile functions with all their branches. Both speculate, both need a way back to the interpreter.

**Quiz:** A tracing JIT compiles a loop whose body calls a small helper. Where does the helper's code end up?
A. Inlined into the loop trace, because the recorder followed execution into the call
B. In a separate trace that is called from the loop trace
C. It stays interpreted, because traces cannot contain calls
D. It is compiled by a separate method JIT

*Answer:* A. Inlined into the loop trace, because the recorder followed execution into the call. The recorder logs every operation executed during the iteration, including those inside calls, so the trace naturally contains the helper's body. The PyPy paper's example shows exactly this: "The call to f is inlined into the trace".

**Quiz:** In LuaJIT's default settings, what turns a frequently failing guard into machine code?
A. Nothing: failing guards always return to the interpreter
B. After 10 exits through it (hotexit), LuaJIT records a side trace starting at that exit
C. The whole root trace is discarded and recompiled after 56 exits
D. The guard is removed after it fails once

*Answer:* B. After 10 exits through it (hotexit), LuaJIT records a side trace starting at that exit. hotexit = 10 is the "Number of taken exits to start a side trace". Our -jdump output shows exactly 10 "TRACE 1 exit 5" lines before "TRACE 2 start 1/5".

## Lesson 14: Emitting machine code: templates, copy-and-patch, executable memory

Plain idea: the last step of any JIT is writing machine-code bytes into memory and jumping to them. The cheapest compilers barely "compile" at all: for each bytecode they paste a pre-made chunk of machine code, filling in the operands. Optimizing compilers build an IR, optimize it and select instructions, like the AOT compilers of the prereq course. In between sits an elegant trick called copy-and-patch.

And the operating system must agree to run code that did not come from a file on disk, which is harder than it sounds.

**Template (baseline) compilers.** V8's Sparkplug post describes Sparkplug as compiling "directly to machine code in a single linear pass over the bytecode"; "the entire compiler is a switch statement inside a for loop". It builds no IR, so it can only do "very local peephole optimisations". Most of what it emits are calls to the same **builtins** (pre-compiled machine-code snippets) the interpreter's handlers use: "Sparkplug is 'just' a serialization of interpreter execution". The gain is that it removes "operand decoding and next-bytecode dispatch". HotSpot's glossary describes C1 similarly as using "a template-style code generator", though C1 also builds SSA IRs and does some inlining.

**Copy-and-patch.** Xu and Kjolstad ("Copy-and-Patch Compilation", 2021, arXiv 2011.13127) precompile a library of binary code fragments called **stencils**, "because they have holes where missing values must be inserted during code generation". Compiling is then: copy the right stencils into place and patch each hole with a constant, a stack offset or the address of the next stencil.

Their paper reports code generated two orders of magnitude faster than LLVM -O0, running 14% faster than LLVM -O0 code on TPC-H queries, and a WebAssembly compiler that generates code 4.9 to 6.5 times faster than Liftoff, Chrome's WebAssembly baseline compiler, with 39% to 63% faster code on its benchmarks.

**Animation: Copy-and-patch: filling a stencil's holes (schematic)**
1. A stencil is real machine code compiled ahead of time from a C template, with holes left in place of operands. This picture is schematic; real holes are relocation fields inside instructions.
2. Copy: the JIT copies the stencil bytes into executable memory unchanged. No instruction selection, no register allocation at JIT time.
3. Patch: each hole receives its value, here the frame offsets of the two inputs and the result. Values that an interpreter would decode on every run are now burned into the code.
4. The last hole is the jump to the next stencil. Patching it chains stencils into straight-line code with no dispatch between them.

**CPython's JIT** (PEP 744) uses copy-and-patch. Since 3.13 CPython can translate hot bytecode into smaller **micro-ops**, optimize sequences of them, and interpret them, but the PEP explains that interpreting micro-ops is "just too large" an overhead for most code. Compiling the optimized traces removes the dispatch between micro-ops, "burns" arguments and cached values into instructions, and moves data from frames into registers.

The stencils are produced at *build* time by Clang and LLVM from a C template, so the runtime has no LLVM dependency, and "by merely editing the bytecode definitions" maintainers update the JIT for all platforms. The PEP keeps it experimental until it meets conditions such as a meaningful speedup (on the order of 5%) on a popular platform. Since 3.14 official macOS and Windows installers include it, off unless `PYTHON_JIT=1` is set, and 3.15's notes report geometric-mean speedups of 7 to 8% over the default interpreter on x86-64 Linux and 11 to 12% over the tail-calling one on AArch64 macOS. Our Homebrew 3.15 lacks it (`sys._jit.is_available()` is False).

```
// A minimal JIT on Apple silicon: write add x0, x0, x1; ret and call it
#include <libkern/OSCacheControl.h>
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>

typedef long (*fn2)(long, long);

int main(void) {
    uint32_t code[] = { 0x8b010000,    // add x0, x0, x1
                        0xd65f03c0 };  // ret
    void *mem = mmap(NULL, 16384, PROT_READ | PROT_WRITE | PROT_EXEC,
                     MAP_PRIVATE | MAP_ANON | MAP_JIT, -1, 0);
    if (mem == MAP_FAILED) { perror("mmap"); return 1; }
    pthread_jit_write_protect_np(0);          // this thread may write, not execute
    memcpy(mem, code, sizeof code);
    pthread_jit_write_protect_np(1);          // back to execute, not write
    sys_icache_invalidate(mem, sizeof code);  // drop stale instruction-cache lines
    fn2 f = (fn2)mem;
    printf("f(40, 2) = %ld\n", f(40, 2));
    return 0;
}
// $ clang -O2 -o jit jit.c && ./jit
// f(40, 2) = 42
```
*Real output on macOS on an ARM64 CPU, unsigned command-line build. Two instructions of hand-assembled machine code, executed from memory the program filled itself.*

**Executable memory rules.** Apple's guide "Porting just-in-time compilers to Apple silicon" explains each line. JIT memory is requested with `MAP_JIT`. On Apple silicon "a thread cannot write to a memory region and run instructions in that region at the same time", so the thread flips the region between writable and executable; this is the **W^X** (write xor execute) policy that makes injected code harder to run. Apps with the Hardened Runtime need the `com.apple.security.cs.allow-jit` entitlement, and Apple's newer API wraps writes in an allow-listed callback (`pthread_jit_write_with_callback_np`).

Finally: "Always call sys_icache_invalidate" before running freshly written instructions, because on Apple silicon "the instruction caches aren't coherent with data caches". The bytes went in through the data cache; the CPU fetches instructions through a separate one that may hold stale contents.

**Predict:** Our JIT forgot nothing, but suppose you removed the sys_icache_invalidate call. Would the program always crash?

*Answer:* Not necessarily, which is what makes the bug nasty. The fresh mapping may have no stale lines in the instruction cache, so the run can print 42 by luck. A real JIT that reuses memory, rewriting code where old code used to be, could then execute a mix of old and new instructions. Apple's doc only says "unexpected results might occur", and that is the right level of fear: a missing invalidate is an intermittent, hardware-dependent bug.

> **warn:** Misconception: "a JIT needs memory that is writable and executable at the same time." Modern platforms forbid or discourage it: W^X switches a region (or one thread's view of it) between the two states. Browser engines add further containment around JIT code, covered in *Browser security internals: architecture, sandboxes and patch gaps*, lesson 10.

> **key:** Code generation ranges from template pasting (Sparkplug, copy-and-patch) to full optimizing back ends (TurboFan, C2). Whatever the strategy, the bytes must land in memory the OS lets you execute, written under W^X rules and followed by an instruction-cache flush where the hardware requires one.

**Quiz:** Why is copy-and-patch so much faster at generating code than running LLVM at -O0?
A. It skips register allocation and instruction selection at JIT time, because the stencils were already compiled by Clang ahead of time; it only copies bytes and fills holes
B. It generates interpreted bytecode instead of machine code
C. It runs LLVM on a GPU
D. It caches the whole program's machine code on disk between runs

*Answer:* A. It skips register allocation and instruction selection at JIT time, because the stencils were already compiled by Clang ahead of time; it only copies bytes and fills holes. All the expensive compiler work happened when the stencil library was built. At run time the compiler is essentially memcpy plus patching relocations, which is why the paper measures code generation two orders of magnitude faster than LLVM -O0.

## Lesson 15: Living with a JIT: warm-up, measurement and tradeoffs

Plain idea: everything in this course changes how you should write and measure code on these runtimes. A JIT makes performance depend on *history*: what has run, how often, and with which types. The same function can be 23 times faster on call 5000 than on call 20 (lesson 9), or 5 times slower per load once one extra shape reaches a hot site (lesson 7).

This lesson turns that into practice: what to keep stable, how to see what the VM is doing, how to benchmark, and what a JIT costs besides speed.

**Write code the JIT can predict.**

- Build objects of one kind the same way (one constructor or literal form, same property order), and avoid deleting properties on hot objects (lesson 6).
- Keep hot sites to a few types; watch generic helpers that see every shape (lesson 7).
- Keep a variable's type stable: an int that sometimes becomes a float or a string forces generic code or deopts (lessons 4, 8 and 12).
- Do not fear small functions: the optimizer inlines them using type feedback (lesson 11). V8's `--max-inlined-bytecode-size` defaults to 460 bytes of bytecode in our Node 22.

**See what the VM is doing.** Every runtime in this course will tell you, with flags we used:

- CPython: `dis.dis(f, adaptive=True)` shows specialized instructions; `show_caches=True` shows their caches.
- V8 and Node: `--trace-opt` and `--trace-deopt` list optimizations and bailouts with reasons; `--print-bytecode` shows Ignition bytecode.
- HotSpot: `-XX:+PrintCompilation` shows tiers and OSR; `-Xlog:deoptimization=debug` shows each trap and its bytecode; `-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining` shows inlining decisions with type profiles.
- LuaJIT: `-jv` lists traces and side traces; `-jdump` shows bytecode, IR and machine code.

**Animation: The same o.x load with the JIT on and off (Node 22, ns per load)**
1. From lesson 7's benchmark: monomorphic with the JIT, 0.54 ns; with --jitless, 16.6 ns. That is about 31 times.
2. Megamorphic: 2.7 ns with the JIT against 15.9 without. Even the JIT's slow path beats the interpreter, but most of the JIT's advantage on this loop comes from monomorphic speculation.

**Benchmark with warm-up in mind.** A measurement taken during the first calls measures the interpreter and the compiler, not your code's steady state; one taken only after warm-up hides start-up cost that a short-lived process actually pays. Decide which one you care about. Profiles also leak between benchmarks in one process: *Microbenchmarking pitfalls: when the number lies*, lesson 7, shows a JMH example where one benchmark's types slow the next, and why harnesses run each benchmark in a fresh JVM fork. Warm-up itself can be shortened: since JDK 25, [AOT method profiling](https://openjdk.org/jeps/515) stores profiles from a training run in an AOT cache so the JIT can compile hot methods right after start-up.

**What a JIT costs besides speed.** Memory: V8 built Ignition because baseline machine code was large; its bytecode is "between 50% to 25% the size of the equivalent baseline machine code". HotSpot reserves a code cache for compiled code: 251,674,624 bytes (about 240 MiB) on our machine. Start-up time: compiles compete for CPU at the start. Security: the compiler's assumptions are an attack surface, which is why V8 offers `--jitless` and browsers can restrict JIT use; see *Browser security internals: architecture, sandboxes and patch gaps*, lesson 10, and *Advanced memory exploitation concepts: ROP, heap and kernel*, lesson 9.

**Predict:** A teammate benchmarks a Node function by timing its first 10 calls and concludes it takes 20 microseconds per call. Production calls it millions of times. What is wrong with the measurement, and what would you expect to see after warm-up?

*Answer:* The first 10 calls run in Ignition (and maybe Sparkplug), and may include compile work, so they measure the interpreter, not the code production runs. After warm-up the function is optimized, often several times faster; lesson 9's Java example went from about 23 microseconds per call to 1. Measure after a warm-up phase, check with `--trace-opt` that the function was optimized and `--trace-deopt` that it stayed optimized, and report start-up separately if it matters.

> **warn:** Misconception: "a JIT makes performance automatic." It makes the *typical* case fast and the atypical case unpredictable. Shape changes, type instability and megamorphic sites silently move code off the fast path, and nothing in the program's output tells you. The tools above are how you find out.

> **key:** JIT performance is a function of history. Keep types and shapes stable at hot sites, measure steady state and start-up separately, and use the VM's own tracing flags to confirm that the code you care about is compiled, specialized and staying that way.

**Quiz:** After a refactor, a Node service is 3 times slower in one endpoint. `--trace-deopt` shows the same hot function deoptimizing with "wrong map" again and again. What is the most likely cause?
A. The garbage collector is running too often
B. Node disabled the JIT after the refactor
C. The function became too small to inline
D. Objects reaching that function now come in more shapes than before (for example, built in a different order), so its speculative shape checks keep failing

*Answer:* D. Objects reaching that function now come in more shapes than before (for example, built in a different order), so its speculative shape checks keep failing. A map is V8's shape. Repeated "wrong map" bailouts mean the optimized code's shape guard keeps failing, typically because objects are now constructed differently. Making construction uniform restores a single shape.

**Quiz:** Which measurement plan answers "how fast is this function in a long-running server"?
A. Time the first call only, since that is the honest cost
B. Run with the JIT disabled for a stable number
C. Run the function in a fresh process, discard a warm-up phase, then time many calls, and confirm with VM flags that it is compiled and not deoptimizing
D. Time all calls including the first and report the average

*Answer:* C. Run the function in a fresh process, discard a warm-up phase, then time many calls, and confirm with VM flags that it is compiled and not deoptimizing. A long-running server lives in steady state. Discarding warm-up isolates that state, a fresh process avoids profile pollution from other code, and the VM's tracing flags confirm the measured code is the optimized code.

## Sources

- [Hölzle, Chambers, Ungar: Optimizing Dynamically-Typed OO Languages with Polymorphic Inline Caches (ECOOP 1991)](https://bibliography.selflanguage.org/pics.html)
- [Hölzle, Chambers, Ungar: Debugging Optimized Code with Dynamic Deoptimization (PLDI 1992)](https://bibliography.selflanguage.org/dynamic-deoptimization.html)
- [Hölzle, Ungar: Optimizing Dynamically-Dispatched Calls with Run-Time Type Feedback (PLDI 1994)](https://bibliography.selflanguage.org/type-feedback.html)
- [Chambers, Ungar, Lee: An Efficient Implementation of SELF (maps)](https://bibliography.selflanguage.org/implementation.html)
- [Shi, Gregg, Beatty, Ertl: Virtual Machine Showdown: Stack Versus Registers (VEE 2005)](https://www.usenix.org/legacy/events/vee05/full_papers/p153-yunhe.pdf)
- [Ierusalimschy, de Figueiredo, Celes: The Implementation of Lua 5.0](https://www.lua.org/doc/jucs05.pdf)
- [Nystrom: Crafting Interpreters, Chunks of Bytecode](https://craftinginterpreters.com/chunks-of-bytecode.html)
- [PEP 659: Specializing Adaptive Interpreter](https://peps.python.org/pep-0659/)
- [PEP 744: JIT Compilation](https://peps.python.org/pep-0744/)
- [CPython source: pycore_code.h (adaptive counters)](https://github.com/python/cpython/blob/main/Include/internal/pycore_code.h)
- [Python docs: dis module](https://docs.python.org/3/library/dis.html)
- [V8 blog: Firing up the Ignition interpreter](https://v8.dev/blog/ignition-interpreter)
- [V8 blog: Sparkplug, a non-optimizing JavaScript compiler](https://v8.dev/blog/sparkplug)
- [V8 blog: Maglev, V8's fastest optimizing JIT](https://v8.dev/blog/maglev)
- [V8 blog: Fast properties in V8](https://v8.dev/blog/fast-properties)
- [V8 blog: Pointer compression in V8](https://v8.dev/blog/pointer-compression)
- [Bynens, Meurer: JavaScript engine fundamentals: Shapes and Inline Caches](https://mathiasbynens.be/notes/shapes-ics)
- [OpenJDK source: compilationPolicy.hpp (tiered compilation)](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compilationPolicy.hpp)
- [OpenJDK: HotSpot glossary of terms](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)
- [Bolz, Cuni, Fijalkowski, Rigo: Tracing the Meta-Level: PyPy's Tracing JIT Compiler (2009)](https://www3.hhu.de/stups/downloads/pdf/BoCuFiRi09_246.pdf)
- [LuaJIT: Running LuaJIT (JIT options and defaults)](https://luajit.org/running.html)
- [LuaJIT source: lj_obj.h (NaN-tagged values)](https://github.com/LuaJIT/LuaJIT/blob/v2.1/src/lj_obj.h)
- [Xu, Kjolstad: Copy-and-Patch Compilation (arXiv 2011.13127)](https://arxiv.org/abs/2011.13127)
- [Apple: Porting just-in-time compilers to Apple silicon](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)
