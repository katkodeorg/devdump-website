# ML compilers: torch.compile, XLA and MLIR

How torch.compile and JAX/XLA turn Python models into fused kernels: bytecode capture, graph breaks, guards, dynamic shapes, AOTAutograd, Inductor, export, HLO passes and MLIR.

GPU and accelerators · Advanced · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/ml-compilers

Why it matters: Compilers turn model graphs into fused kernels; knowing how they work explains speedups, graph breaks and recompiles.

Prerequisites: [Kernel fusion: moving fewer bytes through HBM](https://devdump.katkode.com/courses/kernel-fusion.md)

## What you will learn

- Explain why eager execution cannot fuse across ops and when compile time is repaid by faster calls
- Trace how TorchDynamo captures FX graphs from bytecode, and why graph breaks keep programs correct
- Predict recompiles from guards and dynamic-shape rules (automatic dynamic, 0/1 specialization, limits)
- Read AOTAutograd and TorchInductor output: functionalization, decompositions, loop IR and fusion
- Choose between torch.compile, torch.export with AOTInductor, and JAX with XLA for a deployment
- Follow jax.jit from jaxpr to StableHLO to optimized HLO, and plan bucketing for static shapes
- Describe MLIR's ops, regions and dialects, and why compilers lower progressively
- Debug a compiled model by bisecting backends and reading graph-break and recompile logs

## Lesson 1: Why compile a model: the cost of one op at a time

Start with one line of PyTorch: `y = torch.relu(x * w + b) * 0.5 + 1.0`. In **eager mode** (PyTorch's default, where each operation runs the moment Python reaches it) this line is five separate operations: multiply, add, ReLU, multiply, add. Each one is a separate **kernel**, a compiled loop that reads its whole input from memory and writes its whole output back.

The Kernel fusion course showed why that is wasteful: these elementwise ops do almost no math per byte, so time goes to moving bytes. One loop that does all five steps per element reads `x` once and writes `y` once.

Why can't eager PyTorch just do that? Because it never sees the line as a whole. The PyTorch 2 paper puts it plainly: an eager framework "only has visibility of a single operator at a time, and thus cannot automatically perform optimizations, like fusion or scheduling, that cross operator boundaries."

An **ML compiler** fixes this by getting the whole program as a **graph**: nodes are operations, edges are the tensors flowing between them. A graph is one kind of **IR** (intermediate representation), the internal program form a compiler analyzes and rewrites. With the graph in hand, the compiler can fuse, simplify and pick memory layouts, then generate a few fast kernels.

Every ML compiler has to solve two separate problems:

1. **Capture**: get a graph out of a Python program that may print, branch, call NumPy or mutate globals.
2. **Code generation**: turn that graph into fast kernels for a CPU, GPU or TPU.

This course follows two complete answers. **torch.compile** (PyTorch 2) captures by rewriting Python bytecode with TorchDynamo, and generates code with TorchInductor. **JAX with XLA** captures by tracing a pure function, and compiles through StableHLO and HLO. Then it opens **MLIR**, the compiler toolkit many of these systems build their IRs on.

**Animation: The shape of every ML compiler**
1. Generic pipeline: capture a graph from Python, optimize it as a graph, lower it toward the hardware, emit kernels. Capture is the frontend problem; the rest is code generation.
2. torch.compile: TorchDynamo captures an FX graph from bytecode, AOTAutograd adds the backward pass and simplifies ops, TorchInductor fuses and writes Triton (GPU) or C++ (CPU).
3. JAX: tracing records a jaxpr, which is lowered to StableHLO; XLA optimizes HLO (fusion, layouts) and emits code through LLVM.

```
# Run on a laptop CPU, PyTorch 2.16 CPU build, 2 threads.
import torch, time, statistics as st
torch.set_num_threads(2)
def chain(x, w, b):
    return torch.relu(x * w + b) * 0.5 + 1.0
x = torch.randn(4096, 4096); w = torch.randn(4096); b = torch.randn(4096)
def bench(fn, n=60):
    ts = []
    for _ in range(n):
        t = time.perf_counter(); fn(x, w, b); ts.append(time.perf_counter() - t)
    return st.median(ts) * 1e3
print("eager median ms: %.2f" % bench(chain))
cf = torch.compile(chain)
t = time.perf_counter(); cf(x, w, b)
print("first compiled call s: %.2f" % (time.perf_counter() - t))
print("compiled median ms: %.2f" % bench(cf))
# Output, first run (empty compile cache):
# eager median ms: 6.32
# first compiled call s: 4.14
# compiled median ms: 2.15
```
*The five-op chain, eager vs torch.compile. Real output from one run; medians of 60 calls.*

**Animation: Same chain, 4096 x 4096 FP32, laptop CPU, 2 threads**
1. Measured medians: 6.32 ms eager vs 2.15 ms compiled, a 2.9x speedup. The compiler made one fused C++ loop out of the five ops.
2. A byte model predicts more: eager moves 5 x 134.2 MB = 671.1 MB, fused moves 134.2 MB, a 5x cut. Real CPUs do not turn every saved byte into saved time, so measure.

**Predict:** The compiled version saves about 4.17 ms per call, but its first call took 4.14 s. Roughly how many calls does it take before compiling pays off? And what do you expect on the next run of the same script, when the compiler's on-disk cache is warm?

*Answer:* About 4.14 s / 4.17 ms = **993 calls**. Compiling is an up-front cost that only pays when the compiled code runs many times, as in a training loop or a server.

On the second run of the script the first compiled call took 0.66 to 0.89 s, because TorchInductor reuses cached results from disk (lesson 9). That run's steady state was also a little faster (5.35 vs 1.79 ms per call), so break-even drops to about 0.66 s / 3.56 ms = 185 calls.

> **key:** An ML compiler = **capture** (get a graph out of Python) + **code generation** (turn the graph into few, fast kernels). It costs time up front and pays back only over many calls.

> **warn:** Compiled is not automatically faster. On the same machine, the tanh-approximate GELU version of this chain ran in 23.57 ms compiled vs 9.51 ms eager, about 2.5 to 3 times slower across runs. One likely cause: the generated loop calls a vectorized tanh that was slower here than eager's GELU kernel. Always time both.

The road map: lessons 2 to 10 follow torch.compile from capture (tracing, TorchDynamo, graph breaks, guards, dynamic shapes) through AOTAutograd and TorchInductor to ahead-of-time export. Lessons 11 and 12 do the same for JAX and XLA, lesson 13 covers MLIR, and lesson 14 is a debugging field guide.

**Quiz:** Why can't eager PyTorch fuse `relu(x * w + b)` into one kernel on its own?
A. Because it runs each op as Python reaches it and never sees the ops that follow
B. Because GPUs cannot run more than one operation per kernel
C. Because fused kernels give different numerical results, so PyTorch forbids them
D. Because ReLU is not an elementwise operation

*Answer:* A. Because it runs each op as Python reaches it and never sees the ops that follow. Eager mode executes one operator at a time with no view of the rest of the program. Fusion needs to know the next ops before running the first one, which is exactly what a captured graph provides.

**Quiz:** A model will be called 50 times in a short script. Compiling takes 4 s and saves 4 ms per call. What should you expect?
A. A big win: compiled code is about 3x faster
B. No difference, because compile time is hidden in a background thread
C. A net loss: 50 calls save about 0.2 s, far less than the 4 s compile
D. It depends only on the GPU model

*Answer:* C. A net loss: 50 calls save about 0.2 s, far less than the 4 s compile. 50 x 4 ms = 0.2 s saved against 4 s spent compiling. Compilation is amortized over calls; short scripts and one-off evaluations often run faster in eager mode.

## Lesson 2: Capturing a graph: tracing and why it breaks

The simplest way to capture a graph is **tracing**: run the function once, but pass in stand-in objects that record every operation done to them instead of (or as well as) computing it.

PyTorch's **FX** library does this with `torch.fx.symbolic_trace`. Each input becomes a **Proxy**; every op on a Proxy adds a node to a graph and returns a new Proxy. The result is an **FX graph**: a list of nodes, each a `placeholder` (an input), a `call_function` (an op) or an `output`. FX graphs are the format torch.compile passes between its stages too.

```
import torch, torch.fx
def f(x, w, b):
    return torch.relu(x * w + b)
gm = torch.fx.symbolic_trace(f)
print(gm.graph)
# Output:
# graph():
#     %x : [num_users=1] = placeholder[target=x]
#     %w : [num_users=1] = placeholder[target=w]
#     %b : [num_users=1] = placeholder[target=b]
#     %mul : [num_users=1] = call_function[target=operator.mul](args = (%x, %w), kwargs = {})
#     %add : [num_users=1] = call_function[target=operator.add](args = (%mul, %b), kwargs = {})
#     %relu : [num_users=1] = call_function[target=torch.relu](args = (%add,), kwargs = {})
#     return relu
```
*Real output (PyTorch 2.16). Three inputs, three ops, one output: the whole function as data.*

Tracing has one deep limit: a trace records the path the program actually took. Try a branch that depends on a tensor's *value*:

```
def g(x):
    if x.sum() > 0:
        return x * 2
    return x - 1
```

A Proxy has no value, so `if` cannot decide. FX refuses: running `symbolic_trace(g)` printed `TraceError : symbolically traced variables cannot be used as inputs to control flow`. That is the honest failure. The dangerous failure is a tracer that silently picks one branch.

The PyTorch 2 paper reviews four capture systems PyTorch tried before torch.compile:

- **torch.jit.trace** records ops at the C++ dispatcher (the layer that routes every tensor op to its kernel) with example inputs. It cannot see Python control flow, so it silently bakes in whichever branch the example took and drops prints and side effects.
- **torch.jit.script** parses Python source into TorchScript. It is sound, but all or nothing: one unsupported Python feature rejects the whole program, and it worked on about half of the models in TorchBench, a benchmark suite of real PyTorch models. TorchScript was deprecated in PyTorch 2.5, and current releases no longer expose `torch.jit.script` or `torch.jit.trace` as public functions; torch.compile and torch.export replace them.
- **Lazy Tensors** (from PyTorch/XLA) defer every op, build a graph each iteration, and hash it to reuse compiled code. Sound, but slow (next figure).
- **torch.fx.symbolic_trace**, above: Python level, but still unsound in places.

**Animation: Graph capture overhead vs eager (PyTorch 2 paper, Table 2)**
1. Inference: capture overhead as a percentage of eager time, using eager's own kernels so only capture is measured (TorchBench, V100). Dynamo adds 5 percent; Lazy Tensors 38 percent.
2. Training: Dynamo adds 1 percent, Lazy Tensors 90 percent, because rebuilding and hashing the graph every iteration delays the first kernel and serializes host and device work.

**Predict:** FX traces this function: `def example3(x): global call_count; call_count += 1; return torch.rand(10) + x`. What ends up in the captured graph?

*Answer:* The paper shows the result: a graph equivalent to `return _tensor_constant0 + x`. The `torch.rand(10)` call did not touch the Proxy, so it ran once during tracing and its result was **burned in as a constant**: every later call reuses the same "random" numbers. The `call_count` increment is lost too, because it never interacted with a Proxy. Nothing warns you.

**JAX** takes tracing and makes it the rule. `jax.jit` wraps each argument in a **tracer**, an object that carries only an abstract value: shape and dtype, no numbers. The function runs once on tracers and the recorded operations become a **jaxpr**, JAX's own graph IR. JAX's docs state the contract: traced values can affect control flow only through static attributes such as shape or dtype, not their values, and functions should be pure (no side effects), because side effects run only during tracing and are not part of the jaxpr.

**Animation: jax.make_jaxpr(f) on shapes (4, 8), (8,), (8,)**
1. Tracing starts: x, w, b are tracers holding only shapes and dtypes. The jaxpr renames them a, b, c, so jaxpr b is w and c is the bias. No arithmetic happens yet.
2. x * w with shapes (4,8) and (8,) needs broadcasting, so the jaxpr gets two equations: broadcast_in_dim of w to (1,8), then mul.
3. Adding b broadcasts again and adds: two more equations. Every op on a tracer is recorded, never executed.
4. relu is recorded as a custom_jvp_call (it carries its own derivative rule) whose body is max(i, 0.0). The jaxpr returns h. The output below is condensed from the real make_jaxpr output.

> **key:** Tracing records **one path** through the program. It is safe only when the tracer can detect every place where the path depends on runtime values and refuses (FX's TraceError, JAX's TracerBoolConversionError) instead of silently guessing (torch.jit.trace).

**Quiz:** In an older PyTorch release, `torch.jit.trace(model, example)` is run on a model with `if len(torch.nonzero(x)) > 1:` inside, using an all-zeros example. What happens on an input with many nonzeros?
A. It raises an error at call time
B. It silently runs the branch the all-zeros example took, giving a wrong result
C. It retraces automatically for the new input
D. It runs both branches and picks the right one

*Answer:* B. It silently runs the branch the all-zeros example took, giving a wrong result. torch.jit.trace records at the C++ dispatcher and cannot see Python control flow. The paper's example1 shows exactly this: the trace contains only the else branch, so other inputs get incorrect results with no warning.

**Quiz:** Why did Lazy Tensors add 90 percent overhead in training while TorchDynamo added 1 percent?
A. Lazy Tensors used slower kernels than eager
B. TorchDynamo skips the backward pass
C. TorchDynamo runs on a separate GPU
D. Lazy Tensors rebuilt and hashed the graph on every iteration and delayed the first kernel until the whole step was recorded

*Answer:* D. Lazy Tensors rebuilt and hashed the graph on every iteration and delayed the first kernel until the whole step was recorded. The experiment used eager's kernels for every system, so the difference is capture cost alone. Lazy Tensors pay graph construction each step and cannot overlap host work with device work; Dynamo captures once and then only checks guards.

## Lesson 3: TorchDynamo: capturing graphs from Python bytecode

TorchDynamo takes a different route: it does not trace with proxies and does not parse source. It works on **bytecode**, the instructions CPython (the standard Python interpreter) compiles each function into and then executes one by one. Python's `dis` module prints them:

```
import dis, torch
def h(x):
    a = torch.sin(x)
    print("hello")
    return torch.cos(a)
dis.dis(h)
# Output (Python 3.12):
#   2   0 RESUME          0
#   3   2 LOAD_GLOBAL     1 (NULL + torch)
#      12 LOAD_ATTR       2 (sin)
#      32 LOAD_FAST       0 (x)
#      34 CALL            1
#      42 STORE_FAST      1 (a)
#   4  44 LOAD_GLOBAL     5 (NULL + print)
#      54 LOAD_CONST      1 ('hello')
#      56 CALL            1
#      64 POP_TOP
#   5  66 LOAD_GLOBAL     1 (NULL + torch)
#      76 LOAD_ATTR       6 (cos)
#      96 LOAD_FAST       1 (a)
#      98 CALL            1
#     106 RETURN_VALUE
```
*Real dis output. The middle number is the byte offset of each instruction; lesson 4 uses offset 64.*

The hook that makes Dynamo possible is **PEP 523**, which added a frame evaluation API to CPython. A **frame** is CPython's record of one function call. PEP 523 put an `eval_frame` function pointer in the interpreter state; normally it points at `_PyEval_EvalFrameDefault`, the main interpreter loop. A JIT (just-in-time) compiler, one that compiles code while the program runs, can swap in its own function and decide, call by call, what to run. PEP 523 also added `_PyCode_SetExtra`, a way to attach private data to a code object, which Dynamo uses to store its compiled versions and their guards.

**Animation: One call to a torch.compile'd function**
1. CPython creates a frame for the call and, because Dynamo replaced eval_frame, hands the frame to Dynamo instead of interpreting it directly.
2. Dynamo looks up earlier compiled versions of this code object and runs each one's guard function. First call: nothing cached.
3. Dynamo symbolically evaluates the bytecode, building an FX graph plus guards, and hands the graph to the backend (TorchInductor by default) to compile.
4. It generates new bytecode that calls the compiled graph, stores bytecode and guard function in the cache, and lets CPython run the new bytecode.
5. Next call with compatible inputs: the guards pass, and CPython runs the cached bytecode immediately. No analysis, no compile.

**Symbolic evaluation** is the core. Dynamo has a handler for every bytecode instruction type, and keeps a symbolic stack and symbolic local variables. Each slot holds a **VariableTracker**, Dynamo's model of a Python value: a constant, a list, a module, a user function, or a tensor.

A tensor is a `TensorVariable`. It stores no data; it holds an FX Proxy pointing into the graph under construction and a **fake tensor**, an object that carries a tensor's metadata (shape, dtype, device, strides) without its storage. Fake tensors let Dynamo compute output shapes without running any real math.

**Animation: Dynamo's symbolic stack, from TORCH_LOGS=trace_bytecode**
1. LOAD_FAST x pushes a lazy tracker for the tensor argument x. Lazy means Dynamo has not inspected it yet; it will only guard on what the code actually uses.
2. LOAD_FAST w pushes the second argument.
3. BINARY_OP 5 is multiply. Both operands are tensors, so the handler adds a mul node to the FX graph and pushes a TensorVariable for the result.
4. STORE_FAST y moves that symbolic tensor into the symbolic local y. Nothing is computed.
5. LOAD_GLOBAL and LOAD_ATTR resolve torch.relu to a known in-graph function.
6. CALL 1 on torch.relu with a TensorVariable adds a relu node. RETURN_VALUE ends the frame: the graph is complete and goes to the backend.

Three more pieces from the paper complete the picture:

- **Inlining**: on a call to a user function, Dynamo checkpoints its state and symbolically evaluates the callee too, so graphs span many functions. If the callee hits something unsupported, Dynamo rolls back and breaks the graph at the call instead.
- **Control flow by specialization**: a loop over a Python list of modules is unrolled (with a guard that the list did not change), and branches on types, shapes or constants are decided at compile time and guarded. Only branches on tensor *values* cannot be removed.
- **Deferred side effects**: writes to globals, attributes, lists and dicts are recorded during analysis and replayed by the generated bytecode after the graph runs, so the program still behaves exactly like Python.

> **key:** TorchDynamo is a Python-bytecode-to-Python-bytecode JIT. It runs your function's instructions symbolically, collects tensor ops into an FX graph, and emits new bytecode that calls the compiled graph and replays everything else.

**Quiz:** What does a TensorVariable hold during Dynamo's symbolic evaluation?
A. The real tensor data, copied for safety
B. A pointer to the CUDA kernel that will compute it
C. An FX Proxy into the graph being built plus a fake tensor with shape, dtype and device but no data
D. The Python source line that created it

*Answer:* C. An FX Proxy into the graph being built plus a fake tensor with shape, dtype and device but no data. Dynamo never runs real tensor math during analysis. The Proxy records where the value comes from in the graph, and the fake tensor answers metadata questions such as size(0) so shape logic can be evaluated and guarded.

**Quiz:** Which CPython mechanism lets Dynamo take over a function call without changing the interpreter's source?
A. PEP 523's replaceable eval_frame function
B. The sys.settrace debugging hook
C. Monkey-patching every torch function
D. Compiling the module with Cython

*Answer:* A. PEP 523's replaceable eval_frame function. PEP 523 added an eval_frame pointer to the interpreter state for JIT compilers and debuggers. Dynamo installs its own function there, and _PyCode_SetExtra lets it attach cached bytecode and guards to each code object.

## Lesson 4: Graph breaks: when Dynamo hands control back to Python

When symbolic evaluation reaches an instruction it cannot model, Dynamo does not give up on the whole function, the way torch.jit.script would. It makes a **graph break**: it compiles the partial graph collected so far, lets normal Python run the unsupported instruction, and then starts a fresh capture for the rest of the function.

Our function `h` has one: `print("hello")` between `sin` and `cos`. Running it with `TORCH_LOGS="graph_breaks"` printed the reason:

```
Graph break in user code at e3.py:10
Graph Break Reason: Encountered graph break when attempting to trace CALL:
  a function call, e.g. f(x, y):
Failed to trace builtin operator
  Explanation: Dynamo does not know how to trace builtin operator `print`
  with argument types ['str'] (has_kwargs False)
  Hint: If you are attempting to call a logging function (e.g. `print`),
  you can try adding it to `torch._dynamo.config.reorderable_logging_functions`.

>>> ex = torch._dynamo.explain(h)(torch.randn(3))
>>> print(ex.graph_count, ex.graph_break_count)
2 1
```
*Real log, trimmed. torch._dynamo.explain counts graphs and breaks without reading logs.*

How does execution continue after the print? Dynamo generates **continuation functions** (the paper calls them `resume_at_X`): a copy of the original function whose arguments are the variables still live after the break, with a jump to the instruction after it. Because a continuation is an ordinary Python function, calling it triggers Dynamo again through PEP 523, and its tensor code is captured as a second graph.

`TORCH_LOGS="bytecode"` shows it. The modified bytecode of `h` calls `__compiled_fn_2` (the sin graph), runs the print, then calls `__resume_at_64_3`. 64 is the byte offset of `POP_TOP`, the instruction right after `print`'s CALL in the dis listing. The continuation appears as a new function named `torch_dynamo_resume_in_h_at_4` (line 4 is the print), and its graph takes `a` as input.

**Animation: How a graph break splits h**
1. Dynamo captures sin(x) as graph 1 and stops at print, which it cannot trace.
2. The modified bytecode runs graph 1, then executes print in plain CPython. The result a must be materialized as a real tensor because Python needs it to exist.
3. It then calls the continuation with the live variable a. Dynamo sees a new frame and captures cos(a) as graph 2.
4. Cost: no fusion across the break (sin and cos become separate kernels with a in memory between them), plus per-graph call overhead and guard checks. One break is cheap; hundreds add up.

Data-dependent control flow breaks graphs too. For `if x.sum() > 0:` the log said **Data-dependent branching**: Dynamo cannot know the branch without real data, so the comparison runs in a graph, Python evaluates the `if`, and a continuation is generated for each branch (the paper notes control-flow bytecodes have exactly two branches). The log's hints suggest the fixes: make the code branchless with `torch.where`, `torch.clamp` or `torch.nan_to_num`, or express the branch with `torch.cond`.

**Predict:** `cg = torch.compile(g)` where `g` returns `x * 2` if `x.sum() > 0`, else `x - 1`. What do `cg(torch.ones(3))` and `cg(-torch.ones(3))` return?

*Answer:* They return `tensor([2., 2., 2.])` and `tensor([-2., -2., -2.])`: both correct. The graph break makes CPython evaluate the `if` on the real value each call, and the right continuation runs.

Compare torch.jit.trace, which would have baked in one branch and silently returned a wrong answer for the other input. A graph break is designed to cost speed, not correctness.

How common are breaks? The PyTorch 2 paper measured float32 inference on an A100. TorchBench (80 models from diverse projects): 70 percent of working models had zero graph breaks, 22 percent had 10 or more, and there were 21.1 graphs per model on average. HuggingFace models averaged 7.7 graphs, TIMM vision models exactly 1. The most common causes were non-PyTorch libraries such as NumPy, conversions to Python types such as `.tolist()`, and data-dependent control flow.

`torch.compile(fn, fullgraph=True)` turns any break into an error, which is how you insist on one graph.

> **key:** A graph break is Dynamo's escape hatch: compile what you have, run the unsupported bytecode in CPython, resume in a continuation function. It keeps programs correct, but every break is a fusion boundary and a memory round trip.

> **tip:** `print` and logging calls in a hot path cost graph breaks. Move them out, guard them behind a flag that is off during compiled runs, use the `reorderable_logging_functions` option the log suggests (for logging functions), or mark a helper with `@torch.compiler.disable` so Dynamo skips it and runs it eagerly.

**Quiz:** A model compiled with default settings shows 40 graphs per call. What is the most likely consequence?
A. Wrong results, because graphs disagree with each other
B. Correct results but less speedup: no fusion across the 39 breaks and extra Python work between graphs
C. A crash, because torch.compile requires one graph
D. Faster code, because small graphs compile faster

*Answer:* B. Correct results but less speedup: no fusion across the 39 breaks and extra Python work between graphs. Graph breaks are designed to be sound: Python runs the unsupported parts. The price is performance. Tensors crossing a break are materialized, kernels on either side cannot fuse, and each graph adds call and guard overhead.

**Quiz:** Which change removes the graph break in `if x.sum() > 0: x = x.clamp(max=1.0)`?
A. Wrap the if in try/except
B. Replace x.sum() with x.sum().item()
C. Call torch._dynamo.reset() before the if
D. Always apply the transform, e.g. `x = torch.where(x.sum() > 0, x.clamp(max=1.0), x)`

*Answer:* D. Always apply the transform, e.g. `x = torch.where(x.sum() > 0, x.clamp(max=1.0), x)`. torch.where computes both values and selects per element inside the graph, so no Python-level branch on tensor data remains. Calling .item() makes things worse: it converts the tensor to a Python number, which is itself a common break.

## Lesson 5: Guards: when a compiled graph may be reused

Dynamo's graph was built under assumptions: `x` was a float32 CPU tensor of size 4, `scale` was the int 2, grad mode was on. The compiled code is only correct when those still hold. A **guard** is one such assumption written as a cheap boolean check. Dynamo generates one **guard function** per compiled version of a code object, and runs it on every call before reusing that version. The paper notes that guards can come from any layer, Dynamo, AOTAutograd or Inductor, and that there were about 30 guard types at the time of writing.

Here is a tiny function and the guards Dynamo printed for it with `TORCH_LOGS="guards"`:

```
@torch.compile
def f(x, scale):
    return x * scale
f(torch.randn(4), 2)
# Guards for the first compile (trimmed):
# GLOBAL_STATE: ___check_global_state() against {"grad_mode":true,
#     "default_dtype":6, "num_threads":2, "allow_tf32":false, ...}
# DEFAULT_DEVICE: utils_device.CURRENT_DEVICE == None
# GuardManager: source=L['x'], type=<class 'torch.Tensor'>
#   TENSOR_MATCH: check_tensor(L['x'], Tensor, DispatchKeySet(CPU, ...),
#       torch.float32, device=None, requires_grad=False, size=[4], stride=[1])
# GuardManager: source=L['scale'], type=<class 'int'>
#   EQUALS_MATCH: L['scale'] == 2
# Guard eval latency = 29.42 us
```
*Real output, trimmed. The tensor guard pins dtype, device, requires_grad, size and stride; the int is pinned to its exact value.*

**Animation: Four calls, three cache entries**
1. Call 1: empty cache, so Dynamo compiles entry 0/0 with guards size [4], float32, scale == 2.
2. Call 2: same dtype, same size, scale still 2. Every guard of 0/0 passes, so the cached code runs. This is the fast path.
3. Call 3: scale is 3. The log says guard failure 0/0: scale == 2, so Dynamo recompiles. Automatic dynamic now treats scale as a symbol: entry 0/1 only guards that scale is an int.
4. Call 4: float64. Both entries fail with tensor 'x' dtype mismatch, expected Float, actual Double. A third entry is compiled. Any change a guard checks costs a full compile.

Call 3 shows a policy worth knowing. The first compile treats Python ints and floats as constants and guards on their exact value. When a guard on a value fails, **automatic dynamic** recompiles with that value as a symbolic input, so a fourth distinct int would hit entry 0/1. We saw the same with a float argument: five different floats produced 2 graphs, and passing `torch.tensor(0.5 + i)` instead produced 1, because a tensor's value is never guarded. PyTorch's recompilation docs recommend exactly this for learning rates in optimizers and LR schedulers.

Recompiles are capped. `torch._dynamo.config.recompile_limit` defaults to 8 (alias `cache_size_limit`), with an overall `accumulated_recompile_limit` of 256. When a function hits the limit, the docs say all future compilation attempts for it are skipped and it runs eagerly, while cached entries whose guards pass are still used. A loop that called `f(x, tag)` with ten different strings printed:

```
torch._dynamo hit config.recompile_limit (8)
   function: 'f' (e16.py:2)
   last reason: 0/7: tag == 'tttttttt'
```

and stopped at 8 graphs. Strings are guarded by exact value, so each new string was a new compile.

**Predict:** A training step reads `self.step` (an int attribute incremented on every call) inside a compiled `forward`. What happens over the first few hundred steps?

*Answer:* The recompilation docs describe this case: Dynamo specializes on integer attributes of an `nn.Module` by default, so each new `self.step` value fails a guard and recompiles. After 8 recompiles the limit is hit and `forward` falls back to eager: you pay 8 compiles and then lose the speedup.

The documented fix is `torch._dynamo.config.allow_unspec_int_on_nn_module = True`, or keep the counter in a tensor.

> **key:** Guards make reuse safe: a compiled version runs only when every assumption it was built on still holds. Each guard failure is a full recompile, and after 8 of them the function runs eagerly. Read `TORCH_LOGS="recompiles"` to see which guard failed.

> **tip:** In steady-state serving or training you usually want zero recompiles. `torch.compiler.set_stance("fail_on_recompile")` raises an error on any recompile, which turns a silent slowdown into a visible bug.

**Quiz:** Which change between two calls does NOT cause a recompile, given the guards printed above?
A. Passing x with different random values but the same shape and dtype
B. Passing x as float64 instead of float32
C. Turning off grad mode with torch.no_grad()
D. Passing x with size 8 instead of 4

*Answer:* A. Passing x with different random values but the same shape and dtype. Guards check metadata and global state, never tensor contents. dtype is in TENSOR_MATCH, grad mode is in GLOBAL_STATE, and size is pinned on the first compile, but new values in the same tensor reuse the cached code.

**Quiz:** A compiled function is called with 20 different string tags. What does a user observe by default?
A. 20 compiles, each slower than the last
B. 1 compile, because strings are made dynamic automatically
C. 8 compiles, a recompile_limit warning, then eager execution for new tags
D. An exception on the 9th call

*Answer:* C. 8 compiles, a recompile_limit warning, then eager execution for new tags. Each tag fails an exact-value guard. After recompile_limit (8) the function stops compiling and new inputs run eagerly; it raises only if fail_on_recompile_limit_hit is set.

## Lesson 6: Dynamic shapes: symbolic sizes, specialization and 0/1

XLA-style compilers specialize to **static shapes**: the compiled program works for one exact set of input sizes and must be recompiled for any other. That is fine for a fixed-size image model, but batch size and sequence length often vary from call to call. torch.compile can instead compile with **symbolic sizes**: a dimension becomes a symbol such as `s77`, and the generated code works for any value of it.

Here is what happened when one function saw five batch sizes in a row:

```
@torch.compile
def f(x):
    return (x * 2).sum(0)
for n in [4, 8, 16, 32, 1]:
    f(torch.randn(n, 3))
# TORCH_LOGS="recompiles,dynamic" (trimmed):
# Recompiling function f ... triggered by the following guard failure(s):
#   - 0/0: tensor 'x' size mismatch at index 0. expected 4, actual 8
# marking L['x'] as dynamic (from automatic dynamic/PGO)
# create_symbol s77 = 8 for L['x'].size()[0] [2, int_oo]
# eval s77 <= 4096 [guard added] (_inductor/codegen/cpp.py:2405)
# Recompiling function f ... triggered by the following guard failure(s):
#   - 0/1: 2 <= x.size()[0] <= 4096  ... due to 0/1 specialization
#   - 0/0: tensor 'x' size mismatch at index 0. expected 4, actual 1
# frames compiled: 3
```
*Real output, PyTorch 2.16 on CPU. Five sizes, three compiles.*

**Animation: Which compiled version serves each batch size**
1. n = 4: the first compile is fully static (assume_static_by_default is True). Entry 0/0 guards size(0) == 4.
2. n = 8 fails the size guard. Automatic dynamic marks dim 0 dynamic and compiles 0/1 with symbol s77, range [2, infinity), size hint 8.
3. n = 16 and n = 32 pass 0/1's guard 2 <= s77 <= 4096 and reuse it: no compile. One generic kernel loops s77 times.
4. n = 1 is outside [2, ...] because symbols never take the values 0 or 1. It recompiles as a static size-1 version, 0/2.

Why do sizes 0 and 1 get special treatment? The paper explains **0/1 specialization**. PyTorch code constantly asks whether a size is 0 or 1: a zero-element tensor is always contiguous, and size 1 decides broadcasting. Rather than reason about those questions symbolically on every trace, Dynamo treats an input size of 0 or 1 as a constant with a guard. In exchange, every symbol is known to be at least 2, so a test like `s77 == 1` simplifies to false with no new guard.

Note the other guard in the log: `s77 <= 4096` was added by Inductor's C++ code generator, not by your code, so a batch of 5000 would fail it and recompile. Any layer can add guards on symbols, and each one narrows where the compiled version applies.

Symbolic tracing still takes one path. The paper's design: every symbol keeps a **size hint**, its concrete value from the input that triggered the compile. When code branches on a shape, Dynamo consults the hint, takes that branch, and adds a guard. For

```
z = torch.cat([x, y])
if z.size(0) > 2: ...
```

the guard must be written in terms of inputs: `x.size(0) + y.size(0) > 2`. Computing that needs **meta functions**, shape-only versions of operators that give output sizes from input sizes. At the time of the paper they covered 2657 of 3028 PyTorch ops counting overloads.

The controls, from PyTorch's dynamic shapes docs:

- **Automatic dynamic** (the default, `dynamic=None`): compile static first, and on a shape-related recompile mark the dimensions that changed as dynamic.
- `torch._dynamo.mark_dynamic(x, 0, min=..., max=...)`, called on the input *before* the compiled function: dynamic from the first compile, and an error if the dimension gets specialized. `maybe_mark_dynamic` is the same without the error.
- `dynamic=True`: make every size dynamic up front. The docs call it not recommended and error prone.
- `dynamic=False`: never dynamic; every new shape is a recompile.
- `torch.compiler.set_stance("eager_then_compile")`: run the first call eagerly, so dynamism is inferred from the first two calls instead of wasting a static compile.

Some sizes have no hint at all. `x.nonzero()` or `t.item()` produce numbers that depend on tensor data, so Dynamo creates an **unbacked** symbol (written `u0`) with no concrete value. Branching on an unbacked symbol is impossible at compile time; torch.compile graph breaks there, and `fullgraph=True` or export raise `GuardOnDataDependentSymNode` instead (lesson 10 shows the message). The paper lists the mitigations PyTorch built: avoid recomputing tensor properties that would need guards, compute them lazily, and let users bound a value's range.

**Predict:** Using the same `f`, you call it with sizes 4, 8, 3, 1, 0 in that order. How many compiled versions exist at the end?

*Answer:* **Four.** 4 compiles static 0/0. 8 triggers automatic dynamic, giving 0/1 for sizes 2 to 4096. 3 hits 0/1. 1 needs a static size-1 version, and 0 needs a static size-0 version, because symbols exclude both 0 and 1.

If 0 and 1 really occur in production, the docs suggest `torch._dynamo.decorators.mark_unbacked`, which keeps a dimension symbolic without 0/1 specialization (at the cost that code cannot branch on it).

> **key:** A dynamic dimension becomes a symbol with a size hint. Branches on it take one path and add guards; sizes 0 and 1 stay static; data-dependent sizes are unbacked and cannot be branched on. By default you get one static compile, then one dynamic compile when a size changes.

**Quiz:** A server calls a compiled model with batch sizes 1 to 64. Which setup avoids most recompiles without forcing every dimension dynamic?
A. dynamic=True on torch.compile
B. torch._dynamo.mark_dynamic(x, 0, min=2, max=64) on the first input, plus accepting one static compile for batch 1
C. dynamic=False
D. Raising recompile_limit to 64

*Answer:* B. torch._dynamo.mark_dynamic(x, 0, min=2, max=64) on the first input, plus accepting one static compile for batch 1. Marking only the batch dimension avoids the wasted static first compile and keeps other dimensions static. Batch 1 is 0/1 specialized either way. dynamic=True makes everything symbolic, which the docs warn can be slower and buggier; raising the limit just pays for 64 compiles.

**Quiz:** Why does a dynamic-shape version compiled at size 8 not serve size 1?
A. Size 1 tensors cannot be compiled
B. Its size hint is 8, so it only serves multiples of 8
C. Size 1 changes the dtype
D. Symbols are assumed to be at least 2 (0/1 specialization), so its guard requires size >= 2

*Answer:* D. Symbols are assumed to be at least 2 (0/1 specialization), so its guard requires size >= 2. Dynamo deliberately excludes 0 and 1 from symbolic ranges. That lets it answer is-it-0-or-1 questions statically, but sizes 0 and 1 then get their own static versions.

## Lesson 7: AOTAutograd: functional graphs, decompositions and backward

Dynamo hands over a forward graph in terms of Python-level torch calls, possibly with in-place ops, and with no backward pass. Training needs gradients: autograd, PyTorch's automatic differentiation engine, replays the forward ops in reverse, and the tensors the forward pass saves for that decide memory use. Code generators also want a small, clean set of operators. **AOTAutograd** (ahead-of-time autograd) sits between Dynamo and the backend and does three jobs, per the PyTorch 2 paper:

1. Run PyTorch's eager autograd engine on fake tensors to record a **joint graph** containing forward and backward.
2. Make the graph **purely functional** (no mutation) and **decompose** big operators into a smaller set.
3. **Partition** the joint graph into separate forward and backward graphs, choosing what the forward saves for the backward.

A small example shows all three. It has an in-place add and SiLU (x times sigmoid of x):

```
def f(x, w):
    h = x @ w
    h.add_(1.0)            # in-place mutation
    return F.silu(h).sum()
```

With `TORCH_LOGS="graph_code,aot_graphs"`, Dynamo's graph still contains `h.add_(1.0)` and `torch.nn.functional.silu(h)`. The forward graph AOTAutograd produced is different:

```
def forward(self, primals_1: "f32[4, 8]", primals_2: "f32[8, 8]"):
    mm: "f32[4, 8]" = torch.ops.aten.mm.default(primals_1, primals_2)
    add: "f32[4, 8]" = torch.ops.aten.add.Tensor(mm, 1.0)
    neg: "f32[4, 8]" = torch.ops.aten.neg.default(add)
    exp: "f32[4, 8]" = torch.ops.aten.exp.default(neg)
    add_1: "f32[4, 8]" = torch.ops.aten.add.Tensor(exp, 1)
    div: "f32[4, 8]" = torch.ops.aten.div.Tensor(add, add_1)
    sum_1: "f32[]" = torch.ops.aten.sum.default(div)
    permute: "f32[8, 4]" = torch.ops.aten.permute.default(primals_1, [1, 0])
    return (sum_1, mm, permute)
```
*Real AOTAutograd forward graph (comments and stride annotations trimmed). Ops are now ATen operators: torch.ops.aten.*.*

**Functionalization**: `h.add_(1.0)` became `aten.add.Tensor(mm, 1.0)`, a new tensor instead of an in-place write. A functional graph has no aliasing, so every later pass can reorder and fuse freely. Mutations of *graph inputs* that the program really needs are re-applied at the end.

**Decomposition**: `silu` became `neg`, `exp`, `add`, `div`, that is $x / (1 + e^{-x})$, which equals $x \cdot \sigma(x)$. Decompositions are Python functions that rewrite one operator in terms of others; the paper's example is `log2(x) = log(x) * (1 / ln 2)`, and it counted 191 decompositions (387 with overloads) used by TorchInductor.

Decompositions target defined operator sets. PyTorch's IR docs describe two:

- **Core ATen IR**: a subset of ATen operators (ATen is PyTorch's C++ tensor library) from which the others can be composed. It is fully functional, with no in-place or `_out` variants. The docs' table lists 193 entries, counting overloads.
- **Prims IR**: lower still (123 entries in the table), with type promotion and broadcasting made explicit through `prims.convert_element_type` and `prims.broadcast_in_dim`.

A backend that implements Core ATen can run essentially any PyTorch model, instead of the thousands of operators eager PyTorch has.

**Animation: Partitioning the joint graph: what crosses to backward**
1. The joint graph: forward ops (blue) and backward ops in one graph, recorded by running autograd on fake tensors.
2. The partitioner cuts it in two. Only two tensors cross the cut: mm and permute(x). Everything else the backward needs is recomputed from them.
3. The real backward graph recomputes add(mm, 1.0) and sigmoid instead of saving add, exp or the SiLU output. Cheap pointwise work is redone so that fewer tensors stay alive between forward and backward.
4. It ends with mm(permute(x), grad), the weight gradient. x needs no gradient, so its output slot is None.

The partitioner is a **min-cut**: among all ways to split the joint graph, it chooses the set of saved tensors that costs the fewest bytes, and lets backends mark cheap ops for **rematerialization** (recomputation in backward). The Kernel fusion course (lesson 6) covered the idea; here you can see it in a real graph. The forward returns `(sum_1, mm, permute)`: the loss plus exactly the two saved tensors.

A practical detail: data-dependent operations cannot run on fake tensors (there is no data), which is one more reason Dynamo graph breaks on them before AOTAutograd sees the graph.

**Predict:** Eager autograd would save SiLU's input to compute its gradient later. Which tensors did the compiled backward graph receive from forward, and what did it recompute?

*Answer:* It received `mm`, `permute` (x transposed, for the weight gradient) and `tangents_1` (the incoming gradient of the loss). From `mm` it recomputed `add = mm + 1.0` and `sigmoid(add)`, then applied SiLU's derivative $\sigma(a)(1 + a(1 - \sigma(a)))$ as `mul`, `sub`, `mul`, `add`, `mul`. The recompute costs a few elementwise ops that Inductor fuses into one backward kernel anyway.

> **key:** AOTAutograd turns Dynamo's forward graph into clean forward and backward graphs of functional Core ATen ops: no mutation, big ops decomposed, and a min-cut deciding which activations to save and which to recompute.

**Quiz:** Why does AOTAutograd replace `h.add_(1.0)` with `add = aten.add(mm, 1.0)`?
A. In-place ops are slower on GPUs
B. Because autograd cannot differentiate in-place ops at all
C. A functional graph has no aliasing or mutation, so later passes can reorder, fuse and partition without alias analysis
D. To save memory

*Answer:* C. A functional graph has no aliasing or mutation, so later passes can reorder, fuse and partition without alias analysis. Mutation forces every pass to reason about which tensors share storage. Functionalization removes that problem. Input mutations that matter are applied once at the end, and Inductor can still reuse buffers during memory planning.

**Quiz:** A new accelerator vendor wants torch.compile support with the least work. Which operator set should their backend implement?
A. Core ATen IR, letting decompositions rewrite everything else
B. Every operator in eager PyTorch, including in-place and out variants
C. Only Python-level torch functions like torch.nn.functional.silu
D. CUDA kernels

*Answer:* A. Core ATen IR, letting decompositions rewrite everything else. Core ATen is designed as the functional interface for backends; decompositions reduce other operators to it. Prims IR is an even smaller, lower-level option with explicit broadcasting and type promotion.

## Lesson 8: TorchInductor: loop-level IR, scheduling and code generation

TorchInductor, torch.compile's default backend, turns the ATen graph into code in three phases (PyTorch 2 paper, section 4): **lowering** into its own loop-level IR, **scheduling** (fusion, kernel order, memory planning) and **code generation** (Triton for GPUs, C++ with OpenMP, compiler directives that split loops across CPU threads, for CPUs, plus a wrapper that calls the kernels).

Lowering translates each ATen op into IR nodes. The paper counted lowerings for 433 operators (1605 with overloads); an operator without one becomes a **fallback kernel** that calls the original PyTorch implementation.

The IR is **define-by-run**: the body of each loop is ordinary Python. A `Pointwise` node stores an `inner_fn(index)` that says how to compute one element by calling primitive operations in the `ops` namespace: `ops.load`, `ops.store`, `ops.reduction`, math ops, masking and random numbers (54 primitives at the time of the paper).

The trick is that `ops` is **virtualized**: it can be pointed at different implementations. Point it at an analysis handler and calling `inner_fn` records which buffers and indices it reads. Point it at a code printer and the same call writes Triton or C++. Here is the real loop body Inductor logged for `torch.relu(x * w + b)` on shapes (4, 8), (8,), (8,):

```
class op0_loop_body:
    var_ranges = {p0: 4, p1: 8}
    index0 = 8*p0 + p1
    index1 = p1
    def body(self, ops):
        get_index = self.get_index('index0')
        load = ops.load('arg0_1', get_index)       # x[p0, p1]
        get_index_1 = self.get_index('index1')
        load_1 = ops.load('arg1_1', get_index_1)   # w[p1]
        mul = ops.mul(load, load_1)
        get_index_2 = self.get_index('index1')
        load_2 = ops.load('arg2_1', get_index_2)   # b[p1]
        add = ops.add(mul, load_2)
        relu = ops.relu(add)
        get_index_3 = self.get_index('index0')
        store = ops.store('buf0', get_index_3, relu, None)
        return store
```
*Real TORCH_LOGS="ir_pre_fusion" output (comments added). Indices are SymPy (a Python symbolic math library) expressions: x is read at 8*p0 + p1, w and b at p1, which is broadcasting.*

Notice this is already one node *before* fusion: when one pointwise op feeds another, lowering simply calls the producer's `inner_fn` inside the consumer's, so chains of pointwise ops collapse during lowering. The scheduler's fusion handles the harder cases, such as reductions. `torch.softmax(x, -1)` on a 4 x 8 input lowered to four nodes: a max reduction (buf0), subtract and exp (buf1), a sum reduction (buf2) and a divide (buf3). After fusion the log showed one `OuterLoopFusedSchedulerNode(SchedulerNode, SchedulerNode, SchedulerNode, SchedulerNode)` and one C++ kernel, `cpp_fused__softmax_0`. How the scheduler scores and legality-checks fusions is the Kernel fusion course's lesson 6.

**Animation: Softmax: buffers before and after scheduling**
1. Before fusion: four scheduler nodes, each writing its own buffer. As four kernels, the 4x8 exp buffer would be written and read back.
2. After fusion: one kernel per row computes max, exp, sum and divide. The wrapper allocates buf0, buf2 and buf3 only: buf1 lives inside the kernel and is never allocated.

**Code generation.** For GPUs Inductor writes Triton. The paper's example for `log2` is a pointwise kernel over blocks of `XBLOCK` elements: `xindex = xoffset + tl.arange(0, XBLOCK)`, a mask for the ragged end, `tl.load`, `tl.log`, a multiply by 1.4426950408889634 (1/ln 2), `tl.store`. Small reductions become **persistent reductions** that keep a whole row in registers; large ones loop with an accumulator. Matmuls and convolutions come from templates of handwritten Triton, filled in with the Jinja templating library.

For CPUs it writes C++ with OpenMP. The vectorized variant maps math to PyTorch's `at::vec::Vectorized` class. The kernel generated on a laptop CPU for the GELU chain shows both: `#pragma omp parallel num_threads(2)`, an outer `#pragma omp for` loop over rows, and an inner loop stepping 4 floats at a time with `at::vec::Vectorized<float>::loadu(...)` and `tmp16.tanh()`.

**Animation: The generated wrapper: call() for relu(x * w + b)**
1. The wrapper is generated Python (a C++ wrapper also exists, with lower overhead). It unpacks inputs and clears the list so inputs can be freed early.
2. It checks sizes and strides match what the kernel was specialized for: (4, 8) with strides (8, 1), and two vectors of 8.
3. Memory planning: exactly one output buffer is allocated. No intermediate for x * w or for the add exists anywhere.
4. One launch of the fused C++ kernel named after the ops it absorbed: add, mul, relu.
5. Inputs are released as soon as they are dead and the output is returned. This file is cached on disk and reused by later runs.

> **key:** Inductor = lowering into a define-by-run loop IR (inner functions over symbolic indices), a scheduler that fuses and plans memory, and code generators for Triton and C++/OpenMP, glued together by a generated wrapper that allocates buffers and launches kernels.

> **tip:** To read what Inductor produced, run with `TORCH_LOGS="output_code"`: it prints the whole generated module, kernels and wrapper, and the path of the cached file. Counting the kernel calls in `call()` tells you how many kernels a graph became.

**Quiz:** Why does TorchInductor make its loop IR 'define-by-run' Python functions over an `ops` namespace?
A. Because Python is faster than C++ for code generation
B. The same inner function can be analyzed (record memory accesses) or printed as Triton or C++ just by swapping what `ops` points to
C. To let users edit the generated kernels by hand
D. Because Triton requires Python input

*Answer:* B. The same inner function can be analyzed (record memory accesses) or printed as Triton or C++ just by swapping what `ops` points to. Virtualized ops make one representation serve many purposes. Analysis, dependency tracking, and every code generator reuse the same lowering code, which keeps adding a new operator cheap.

**Quiz:** In the softmax example, which buffer disappears after fusion and why?
A. buf0, the row max, because maxima are recomputed
B. buf3, the output, because softmax is computed in place
C. None: fusion only reduces kernel launches, never buffers
D. buf1, the exp values, because the fused kernel keeps them on chip within one row

*Answer:* D. buf1, the exp values, because the fused kernel keeps them on chip within one row. buf1 was only consumed by the sum and the divide, which are now in the same kernel. The small row statistics buf0 and buf2 are still allocated by the wrapper, and buf3 is the output.

## Lesson 9: Compile modes, caches and paying for compile time

`torch.compile` takes a `mode` string. The API docs list four:

- **default**: a balance between performance and overhead.
- **reduce-overhead**: uses CUDA Graphs to cut Python and launch overhead, useful for small batches. The docs warn it can use more memory, because it caches the workspace memory each invocation needs.
- **max-autotune**: uses Triton or template-based matmuls on supported devices and Triton-based convolutions on GPU, and enables CUDA Graphs by default on GPU.
- **max-autotune-no-cudagraphs**: max-autotune without CUDA Graphs.

`torch._inductor.list_mode_options()` prints the exact settings each mode turns on.

Two other courses own the machinery behind these modes. **CUDA Graphs** (record a sequence of kernel launches once, replay it with one call) is taught in CPU and GPU co-scheduling: streams, pinned memory and overlap. The PyTorch 2 paper adds that Inductor only uses them when safety requirements are met, and disables them in some cases, for example with dynamic shapes or non-CUDA tensors. Current releases instead record one graph per distinct shape, which costs memory. The search over tile sizes and kernel templates that max-autotune performs is Kernel autotuning and configuration search.

Now the cost side. The first compiled call in lesson 1 took 4.14 s. Running the same script again, the first compiled call took 0.66 to 0.89 s. The difference is the compiler's local on-disk caches. PyTorch's caching tutorial lists them: **FXGraphCache** (graph-based IR components used in compilation), **AOTAutogradCache** (joint graph artifacts) and the Triton cache, all written to `TORCHINDUCTOR_CACHE_DIR`, which defaults to a folder like `/tmp/torchinductor_myusername`. We pointed it at a scratch folder; after one run it held generated `.py` and compiled `.so` files plus `fxgraph` and `aotautograd` subfolders.

A warm cache does not make the first call free: the remaining 0.66 s is work the caches did not skip. Steady-state speed is unchanged by caching.

Two more tools cut compile time. **Regional compilation**: most models repeat one block (a transformer layer) many times, so PyTorch's recipe compiles that block, for example `torch.compile(Layer())` inside the `ModuleList`, instead of the whole model. Dynamo and Inductor then compile one small graph and reuse it for every copy of the layer, rather than inlining all of them into one huge graph.

**Mega-Cache**: the on-disk caches above are local to one machine. `torch.compiler.save_cache_artifacts()` returns the compiled artifacts in a portable form, and `torch.compiler.load_cache_artifacts()` pre-populates the caches on another machine, so a fleet of servers does not each pay the cold compile.

**Animation: Total time vs number of calls: eager vs compiled**
1. Cold cache, measured on a laptop CPU: 4.14 s compile, 6.32 vs 2.15 ms per call. The lines cross at 4.14 s / 4.17 ms, about 993 calls.
2. Warm cache: the first call took 0.66 s and steady state was 5.35 vs 1.79 ms. Break-even falls to about 185 calls.
3. If compiled code were no faster per call (as with the GELU chain on this CPU, where it was slower), the lines never cross: compiling only costs. Drag K above E to see it.

The measured steady-state speedup was about 3x (2.9x in the cold run, 6.32 to 2.15 ms; 3.0x in the warm run, 5.35 to 1.79 ms). The byte model from lesson 1 predicted 5x: 671.1 MB of memory traffic eager vs 134.2 MB fused. On a laptop CPU with large caches and a memory system that does not deliver its peak to every loop, saved bytes are an upper bound on saved time, not a forecast.

**Predict:** Recall from lesson 1: the tanh-approximate GELU version of the chain ran at 9.51 ms eager and 23.57 ms compiled on the same machine. The compiled kernel moves fewer bytes. How can it be about 2.5x slower?

*Answer:* Fusion cuts bytes, so it only helps when the loop is limited by bytes. Here the generated loop computes tanh with PyTorch's vectorized `tanh()` 4 floats at a time, and on this CPU that math cost more than eager's GELU kernel, so the fused loop was likely limited by arithmetic, not memory. We did not profile further: the lesson is to time both versions on the hardware you deploy to.

> **key:** Compile time is a real cost: seconds per graph cold, much less with a warm on-disk cache. Compiling wins when calls times saved time per call exceeds compile time, and only when the compiled code is actually faster per call.

**Quiz:** A notebook user compiles a model, runs it 30 times on a laptop CPU, restarts the kernel, and does it again. Which statement is most accurate?
A. The second session compiles faster thanks to the on-disk caches, but 30 calls may still not repay compiling
B. Both sessions pay the full cold compile time
C. The second session starts with zero compile cost
D. Compile time is the same, but kernels run faster the second time

*Answer:* A. The second session compiles faster thanks to the on-disk caches, but 30 calls may still not repay compiling. The FXGraphCache and AOTAutogradCache live on disk, so they survive restarts and cut the compile (4.14 s to about 0.7 s in one run), but not to zero. With few calls, even a warm compile may cost more than it saves.

**Quiz:** When is mode="reduce-overhead" most likely to help?
A. Large-batch training where every kernel runs for milliseconds
B. CPU inference with dynamic shapes
C. Small-batch inference on a GPU where per-kernel launch and Python overhead dominate
D. Any model, since it only removes overhead and has no cost

*Answer:* C. Small-batch inference on a GPU where per-kernel launch and Python overhead dominate. It replays launches with CUDA Graphs, which matters when kernels are short. It costs extra memory, Inductor disables it in unsafe cases such as non-CUDA tensors, and with dynamic shapes current releases record one graph per distinct shape.

## Lesson 10: torch.export and AOTInductor: compiling ahead of time

torch.compile is a JIT: it needs Python at run time, compiles on the first call, and graph breaks when it must. Deployment often needs the opposite: one artifact, built ahead of time, that runs without Python. **torch.export** produces that graph.

`torch.export.export(module, example_args)` returns an **ExportedProgram**. Its docs list the invariants: it is **sound** (a faithful representation of the original program), **normalized** (no Python semantics left, submodules inlined into one flat graph), and it carries metadata such as stack traces. By default it traces the module in non-strict mode, running your Python with fake tensors; `strict=True` uses Dynamo, as torch.compile does. Either way AOTAutograd lowers the result to ATen, and where torch.compile would graph break, export raises an error.

```
import torch
from torch.export import export, Dim
class M(torch.nn.Module):
    def __init__(self):
        super().__init__(); self.lin = torch.nn.Linear(8, 4)
    def forward(self, x):
        return torch.relu(self.lin(x))
batch = Dim("batch", min=1, max=1024)
ep = export(M(), (torch.randn(2, 8),), dynamic_shapes={"x": {0: batch}})
print(ep.graph_module.code)
print(ep.range_constraints)
ep.module()(torch.randn(2000, 8))
# Output:
# def forward(self, p_lin_weight, p_lin_bias, x):
#     linear = torch.ops.aten.linear.default(x, p_lin_weight, p_lin_bias)
#     relu = torch.ops.aten.relu.default(linear)
#     return (relu,)
# {s77: VR[1, 1024]}
# AssertionError : Guard failed: x.size()[0] <= 1024
```
*Real output. Parameters become explicit inputs, the batch dimension is a symbol with range 1 to 1024, and calling outside that range fails.*

Two details in that output. The graph keeps `aten.linear`: by default an exported graph may contain non-functional or composite ops. `ep.run_decompositions()` lowers it to the Core ATen set; for this model it printed `aten.permute` of the weight followed by `aten.addmm(bias, x, permute)`. And the dynamic dimension has a declared range: export records it as a **range constraint**, and the exported module checks it on every call, which is what the 2000-row input tripped.

Here `min=1` was allowed, unlike automatic dynamic: you declared the range, so export does not specialize size 1 away.

What about data-dependent branches? `export` of the module with `if x.sum() > 0:` failed with `GuardOnDataDependentSymNode : Could not guard on data-dependent expression Eq(u0, 1)`: `u0` is the unbacked symbol from lesson 6, the value of the condition, which has no hint. The fix is to put the branch in the graph with **torch.cond**:

```
return torch.cond(x.sum() > 0, lambda x: x * 2, lambda x: x - 1, (x,))
```

That exported cleanly. Its graph holds `torch.ops.higher_order.cond(gt, true_graph_0, false_graph_0, (x,))` with both branches as subgraphs, and running it on `-torch.ones(3)` returned `tensor([-2., -2., -2.])`.

**Animation: From nn.Module to a deployable artifact**
1. Export traces the whole module with example inputs and declared dynamic dimensions.
2. Untraceable code (data-dependent branches, unsupported Python) is an error to fix, not a break: the artifact must be one complete graph.
3. The ExportedProgram is a full ATen-level graph with parameters as inputs and range constraints. It can be saved, loaded and run elsewhere.
4. From there: decompose to Core ATen for backends that want a small op set, or compile with AOTInductor into a self-contained package.

**AOTInductor** is TorchInductor run ahead of time on an ExportedProgram. Its docs describe the output as shared libraries and other artifacts for deployment in non-Python environments, packaged in the PT2 archive format. In one run on a laptop CPU, `torch._inductor.aoti_compile_and_package(ep, package_path=...)` took 4.2 s and wrote a 350,791-byte `m.pt2`. Listing the archive showed the parts: a `wrapper.cpp` (43,465 bytes), a `kernel.cpp` (7,529 bytes) and the compiled `wrapper.so` (296,976 bytes). `torch._inductor.aoti_load_package(path)` loaded it, and it ran a batch of 5 rows correctly: the symbolic batch dimension survived into the compiled library. The docs also show loading the same package from C++.

> **key:** torch.compile: JIT, partial graphs allowed, Python required at run time. torch.export: ahead of time, one full sound graph or an error, with declared dynamic ranges. AOTInductor compiles an ExportedProgram into a package that runs without the Python interpreter.

**Quiz:** Why does torch.export raise an error where torch.compile would graph break?
A. Export uses a weaker tracer than Dynamo
B. An exported artifact must run without Python, so there is nowhere to fall back to for the untraceable part
C. Errors are faster than graph breaks
D. Export only supports inference

*Answer:* B. An exported artifact must run without Python, so there is nowhere to fall back to for the untraceable part. A graph break works by handing control to CPython mid-function. An artifact meant for a non-Python runtime has no CPython to hand it to, so the program must be fully captured, using tools like torch.cond and declared Dims.

**Quiz:** An exported model declared `Dim("batch", min=1, max=1024)`. A production request arrives with batch 4096. What happens?
A. It runs correctly, since dynamic shapes are unbounded
B. It silently truncates to 1024 rows
C. It recompiles for 4096
D. The range check fails: the exported module raises a guard error for size > 1024

*Answer:* D. The range check fails: the exported module raises a guard error for size > 1024. The declared range is part of the program's contract and is checked at call time. There is no JIT to recompile with; re-export with a wider range if larger batches are expected.

## Lesson 11: JAX and XLA: tracing to a jaxpr, lowering to StableHLO

JAX was designed around a compiler from the start: its 2018 SysML paper is titled "Compiling machine learning programs via high-level tracing", and every `jax.jit` call goes through XLA. The PyTorch 2 paper draws the contrast: because JAX's design came up the stack from XLA, it uses a simpler capture mechanism and expects programs to fit it, with no data-dependent Python control flow and functionally pure code.

JAX's ahead-of-time docs list what happens when a jitted function `f = jax.jit(F)` is called:

1. **Trace**: stage out a version of `F` specialized to the arguments' shapes and dtypes, as a **jaxpr**.
2. **Lower** the jaxpr to **StableHLO**, XLA's input language.
3. **Compile** it into an optimized executable for the target device (CPU, GPU or TPU).
4. **Execute** it on the arguments.

```
import jax, jax.numpy as jnp
def f(x, w, b):
    return jax.nn.relu(x * w + b)
x = jnp.ones((4, 8)); w = jnp.ones(8); b = jnp.ones(8)
lowered = jax.jit(f).lower(x, w, b)
print(lowered.as_text())
# Output (trimmed):
# module @jit_f attributes {mhlo.num_partitions = 1 : i32, ...} {
#   func.func public @main(%arg0: tensor<4x8xf32>, %arg1: tensor<8xf32>,
#                          %arg2: tensor<8xf32>) -> (tensor<4x8xf32> ...) {
#     %0 = stablehlo.broadcast_in_dim %arg1, dims = [1] : (tensor<8xf32>) -> tensor<1x8xf32>
#     %1 = stablehlo.broadcast_in_dim %0, dims = [0, 1] : (tensor<1x8xf32>) -> tensor<4x8xf32>
#     %2 = stablehlo.multiply %arg0, %1 : tensor<4x8xf32>
#     %3 = stablehlo.broadcast_in_dim %arg2, dims = [1] : ...
#     %4 = stablehlo.broadcast_in_dim %3, dims = [0, 1] : ...
#     %5 = stablehlo.add %2, %4 : tensor<4x8xf32>
#     %6 = call @relu(%5) : (tensor<4x8xf32>) -> tensor<4x8xf32>
#     return %6 : tensor<4x8xf32>
#   }
#   func.func private @relu(...) { ... stablehlo.maximum ... }
# }
```
*Real StableHLO for the same function lessons 1 and 2 used. Every shape is fixed in the types: tensor<4x8xf32>.*

**Animation: The four stages of jax.jit**
1. Trace: run F on tracers holding shapes and dtypes; record a jaxpr. Python code such as print runs now, once, and never again.
2. Lower: translate the jaxpr into StableHLO, an MLIR-based, versioned op set with all shapes in its types.
3. Compile: XLA optimizes HLO (fusion, layouts, buffer assignment) and generates device code. Execute: run it on the real arrays.
4. Later calls with the same abstract signature skip all three stages through the cache. A new shape, dtype or static value misses and repeats them.

The cache key is the function plus the *abstract* signature of its arguments. A test that prints from inside the function makes it visible, because print runs only while tracing:

```
@jax.jit
def g(x):
    print("tracing g with", x)
    return jnp.sum(x * 2)
g(jnp.ones(4)); g(jnp.ones(4) * 3); g(jnp.ones(8)); g(jnp.ones(4, dtype=jnp.int32))
```

printed three lines, `JitTracer(float32[4])`, `JitTracer(float32[8])`, `JitTracer(int32[4])`, and `g._cache_size()` was 3. New values with the same shape and dtype reused the compiled code; a new shape or a new dtype traced and compiled again. With `jax.config.update("jax_explain_cache_misses", True)`, JAX explains each miss, for example `different input types: at x, now f32[8] and before f32[4]`.

**Animation: Four calls to the jitted g**
1. First call: cache miss. JAX traces (the print fires with a JitTracer), lowers, compiles and runs.
2. Different values, same shape and dtype: cache hit. The print does not fire, because Python code inside g does not run at all.
3. New shape f32[8]: miss. Trace, lower and compile again. XLA programs are specialized to exact shapes.
4. New dtype int32: another miss. The cache now holds three executables; g._cache_size() returned 3.

Control flow follows from tracing. `if x.sum() > 0:` inside a jitted function raised `TracerBoolConversionError: Attempted boolean conversion of traced array with shape bool[]`: the tracer has no value to branch on. JAX has no graph break to fall back to; instead it offers structured control flow that lives inside the program: `jax.lax.cond(x.sum() > 0, lambda v: v * 2, lambda v: v - 1, x)` returned `[-2. -2. -2.]` for `-ones(3)`, and `lax.while_loop`, `lax.fori_loop` and `lax.scan` cover loops.

The other escape is `static_argnums`: a static argument is a normal Python value during tracing and part of the cache key. A `for _ in range(n)` loop with static `n = 3` produced a jaxpr with three `sin` equations: the loop was unrolled at trace time, and each new `n` is a new compile.

**Predict:** For the gradient of an 8-layer MLP (512 x 512 weights, batch 64) on a laptop CPU, guess how the first call's time splits between tracing, lowering and compiling, compared with one steady-state call.

*Answer:* Measured with the AOT API (`trace`, `lower`, `compile` timed separately): **trace 17.9 ms, lower 4.7 ms, compile 27.3 ms**, first execution 18.0 ms, then **2.40 ms** per call. The jaxpr had 233 equations; XLA's optimized HLO had 53 fusions and 23 dot (matmul) ops. The compile step alone cost about 11 steady-state calls, and the whole first-call overhead (67.9 - 2.40 ms) about 27: XLA on a small CPU program is quick, and big models on accelerators compile for much longer.

> **key:** `jax.jit` = trace to a jaxpr (once per abstract signature), lower to StableHLO, compile with XLA, cache by shapes, dtypes and static arguments. Python side effects happen only at trace time, and value-dependent branches must use `lax.cond` and friends.

**Quiz:** A jitted function contains `print(x.shape)` and `print(x)`. You call it 100 times with same-shaped inputs. What do you see?
A. 100 shapes and 100 arrays
B. Nothing: print is removed by XLA
C. One shape and one tracer printed, during the first (tracing) call only
D. An error, because print is impure

*Answer:* C. One shape and one tracer printed, during the first (tracing) call only. Python statements run only while tracing. The first call prints the shape and a JitTracer object; later calls hit the cache and execute compiled XLA code that contains no print. Use jax.debug.print to print runtime values.

**Quiz:** A JAX training loop pads every batch to a fixed size except the last one of each epoch. What is the cost?
A. One extra trace and compile for the last batch's shape (cached after the first epoch)
B. None: XLA handles any shape with one executable
C. A recompile on every step
D. The last batch is silently dropped

*Answer:* A. One extra trace and compile for the last batch's shape (cached after the first epoch). The cache is keyed by shapes. The odd-sized last batch misses once, compiles, and is cached for later epochs. That is usually acceptable, but varying shapes on every step would recompile constantly.

## Lesson 12: Inside XLA: HLO passes, fusion and the static-shape bargain

XLA's architecture page describes the pipeline after StableHLO arrives:

1. **Target-independent passes** on the graph, such as CSE (common subexpression elimination: compute a repeated expression once), target-independent fusion, and buffer analysis for allocating run-time memory. Here StableHLO is converted to XLA's internal **HLO** (high level operations).
2. **Backend passes** with target knowledge: for example, the GPU backend performs fusions suited to the GPU programming model, and may pattern-match ops into optimized library calls.
3. **Code generation**: the CPU and GPU backends emit LLVM IR and let LLVM produce native code (NVIDIA GPUs through LLVM's NVPTX backend).

```
# jax.jit(f).lower(x, w, b).compile().as_text() for f = relu(x * w + b), trimmed:
%fused_computation (param_0.2: f32[8], param_1.4: f32[4,8], param_2.1: f32[8]) -> f32[4,8] {
  %mul.1 = f32[4,8]{1,0} broadcast(%param_2.1), dimensions={1}
  %mul.0 = f32[4,8]{1,0} multiply(%param_1.4, %mul.1)
  %add.1 = f32[4,8]{1,0} broadcast(%param_0.2), dimensions={1}
  %add.0 = f32[4,8]{1,0} add(%mul.0, %add.1)
  %constant.2 = f32[] constant(0)
  %max.5 = f32[4,8]{1,0} broadcast(%constant.2), dimensions={}
  ROOT %max.4 = f32[4,8]{1,0} maximum(%add.0, %max.5)
}
ENTRY %main.2 (x.1: f32[4,8], w.1: f32[8], b.1: f32[8]) -> f32[4,8] {
  ROOT %broadcast_maximum_fusion = f32[4,8]{1,0}
      fusion(%b.1, %x.1, %w.1), kind=kLoop, calls=%fused_computation
}
```
*Real optimized HLO (XLA CPU). The whole function is one loop fusion; {1,0} is the layout, row major.*

Reading HLO: each line is `%name = shape{layout} opcode(operands)`. The `{1,0}` is the **layout**, the order dimensions are laid out in memory, minor to major: `{1,0}` is row major, `{0,1}` column major. HLO keeps logical shape and physical layout separate, so a pass can choose layouts.

The XLA:GPU architecture page names the key HLO passes on GPU:

- **SPMD partitioner**: turns HLO with sharding annotations into a per-device program with collectives. The page cites GSPMD; JAX now always uses Shardy, its MLIR-based successor. Splitting models is the Distributed training course's topic.
- **Layout assignment**: picks a layout per op (for example NHWC for a convolution on Ampere) and inserts copies where layouts conflict; user transposes can become layout changes.
- **Fusion**: "XLA's single most important optimization". A fusion compiles to exactly one GPU kernel and never materializes its intermediates in HBM (the Kernel fusion course explains why).
- **Buffer assignment and scheduling**: with the whole program known, XLA can "look into the future" to minimize intermediate memory.

For each instruction, XLA:GPU then picks a strategy: call a library (cuBLAS, cuDNN, NCCL; fast, but they "often preclude complex fusion opportunities"), generate LLVM IR directly (reductions, transposes), or, for fusions that include a matmul or softmax, emit **Triton IR** and let Triton generate the kernel with chosen tile sizes.

Backends really differ. On a CPU backend, `jax.nn.softmax` on a 4 x 8 input compiled to **four** `kLoop` fusions: a max reduce, subtract-exp, a sum reduce and a divide. TorchInductor's CPU backend made **one** kernel for the same softmax (lesson 8). Neither result tells you what a GPU backend does; read the optimized HLO or generated code for your target.

**Predict:** XLA compiles `f(x) = sin(x) * 2.0 + sin(x) * 2.0 + 0.0`. What does the optimized HLO compute? And for `x = -0.0`, eager `x + 0.0` gives `0.0`. What does `jax.jit(lambda v: v + 0.0)` return for `-0.0`?

*Answer:* The optimized HLO was a single fusion computing `multiply(add(sin, sin), 2)`: **CSE** merged the two `sin(x)`, the algebraic simplifier rewrote `A*C + B*C` as `(A+B)*C`, and the `+ 0.0` vanished. Both rules are in XLA's `algebraic_simplifier.cc`, as comments `A*C + B*C => (A+B)*C` and `A + 0 => A`.

That last rule is not exact in IEEE floats: `-0.0 + 0.0` is `+0.0`. The jitted version returned **-0.** while eager returned **0.** Compilers make such trades for speed; tiny differences from reassociation and simplification are normal and are why compiled and eager results are compared with tolerances.

Now the bargain behind all of this. XLA's GPU docs describe StableHLO as a set of about 100 **statically shaped** instructions, and XLA's architecture page lists specializing known shapes for aggressive constant propagation as an objective. Every new input shape means a new compile. Programs with variable sizes usually **pad** inputs up to a few fixed **buckets**: fewer compiles, but wasted work on padding.

For sequence lengths spread evenly from 1 to 512, a script counted both sides:

**Animation: Bucketing lengths 1 to 512 (uniform): compiles vs wasted work**
1. Number of distinct shapes, so compiles: 512 exact, 10 for powers of two (1, 2, 4, ..., 512), 8 for multiples of 64, 4 for multiples of 128.
2. Percent of computed positions that are padding: 0, 24.9, 10.9 and 19.8. Multiples of 64 here give fewer compiles than powers of two and less than half their waste.

The format can still carry unknown sizes, even though XLA compiles only fixed ones: StableHLO can express dynamic dimensions (its spec allows types like `tensor<?x2xf64>`), and `jax.export` can export with symbolic shapes. Exporting `sum(tanh(x), axis=1)` with shape `(b, 8)` gave `func.func public @main(%arg0: tensor<?x8xf32>)`, and the deserialized export ran on 3 and 5 rows. But JAX's shape polymorphism docs are explicit: such functions are still recompiled on demand for each concrete input shape; only tracing and lowering are saved. Contrast TorchInductor (lesson 6), which generates one kernel that loops over a symbolic size.

> **key:** XLA optimizes HLO with whole-program knowledge: CSE, algebraic simplification, layout assignment, fusion into one kernel per fusion, buffer assignment, then library calls, LLVM or Triton codegen. Its executables are specialized to exact shapes, so variable sizes are handled by padding to buckets.

**Quiz:** A JAX service sees request lengths spread evenly over 1 to 512. Which bucketing gives the fewest compiles while wasting under 15 percent of compute, by the numbers above?
A. Exact shapes
B. Multiples of 64
C. Powers of two
D. Multiples of 128

*Answer:* B. Multiples of 64. Multiples of 64 need 8 compiles with 10.9 percent padding. Powers of two need 10 compiles and waste 24.9 percent because the large buckets are far apart; multiples of 128 waste 19.8 percent; exact shapes need 512 compiles.

**Quiz:** Why might XLA:GPU choose to generate a Triton kernel for a matmul followed by elementwise ops instead of calling cuBLAS?
A. cuBLAS cannot multiply matrices of that size
B. Triton kernels are always faster than cuBLAS
C. cuBLAS does not support bfloat16
D. Generating the matmul itself lets the elementwise epilogue be fused into the same kernel, which a library call often precludes

*Answer:* D. Generating the matmul itself lets the elementwise epilogue be fused into the same kernel, which a library call often precludes. XLA's docs note libraries are fast and verified but often preclude complex fusion. Owning the matmul's code lets XLA fuse converts, scaling and other ops around it, as in the docs' example of an int8 convert, dot, multiply and negate in one Triton fusion.

## Lesson 13: MLIR: one infrastructure for many levels of IR

Count the IRs so far: FX graphs, ATen, Inductor's loop IR, jaxprs, StableHLO, HLO, Triton's IRs, LLVM IR. Before MLIR, each compiler built its IR infrastructure from scratch: data structures, parsers, printers, pass managers, verifiers. The MLIR paper (Lattner and colleagues, 2020) starts from that cost. Its Figure 1 shows one TensorFlow model passing through several separate systems, such as the TensorFlow graph, XLA HLO and TensorFlow Lite, each with its own IR.

**MLIR** (Multi-Level Intermediate Representation) is reusable infrastructure for building such IRs. It does not fix one level of abstraction. It standardizes SSA-based IR data structures, gives a declarative way to define **dialects**, and provides common infrastructure (parsing, printing, verification, passes) that every dialect gets for free.

The core concepts, from the paper and the MLIR language reference:

- **Operation (op)**: the unit of everything. Its name is `dialect.opname`, such as `stablehlo.add` or `func.return`. An op takes operands and produces results.
- **SSA values**: each value (`%0`, `%arg1`) is defined exactly once and has a type such as `tensor<4x8xf32>`. **SSA** (static single assignment) is the same form LLVM uses; Compilers and optimization levels (-O2, LTO, inlining) explains it.
- **Attributes**: compile-time constant data on an op, such as `dims = [1]` or a constant's value.
- **Regions and blocks**: an op can hold regions; a region holds blocks; a block holds a list of ops ending in a terminator. Where LLVM merges values arriving from different predecessor blocks with phi nodes (which pick a value by where control came from), MLIR blocks take **block arguments**. This nesting lets a loop or a function body stay a structured unit.
- **Dialect**: a namespace of ops, types and attributes. `stablehlo`, `linalg`, `scf`, `arith`, `func` and `llvm` are all dialects, and one module can mix several.

```
module @jit_f attributes {mhlo.num_partitions = 1 : i32, mhlo.num_replicas = 1 : i32} {
  func.func public @main(%arg0: tensor<4xf32>) -> (tensor<4xf32> {jax.result_info = "result"}) {
    %0 = stablehlo.sine %arg0 : tensor<4xf32>
    %cst = stablehlo.constant dense<2.000000e+00> : tensor<f32>
    %1 = stablehlo.broadcast_in_dim %cst, dims = [] : (tensor<f32>) -> tensor<4xf32>
    %2 = stablehlo.multiply %0, %1 : tensor<4xf32>
    %3 = stablehlo.sine %arg0 : tensor<4xf32>
    ...
    return %8 : tensor<4xf32>
  }
}
```
*StableHLO printed by JAX for `sin(x) * 2.0 + sin(x) * 2.0 + 0.0`. `module` and `func.func` are ops with regions; the `stablehlo.*` ops live in their body block.*

Because StableHLO is an MLIR dialect, generic MLIR passes run on it unchanged. jaxlib ships MLIR's Python bindings, so we parsed the module above and ran two upstream passes with `PassManager.parse("builtin.module(cse)")` and then `canonicalize`. After CSE, the second `stablehlo.sine` and its multiply were gone and the add became `stablehlo.add %2, %2`: one generic pass, written once for every dialect, deduplicated StableHLO ops.

The add of `0.0` survived canonicalization, because `x + 0.0` is not an identity for `x = -0.0`. XLA's own HLO simplifier removed it (lesson 12). Different layers, different rules about what is allowed.

**Animation: Progressive lowering through MLIR dialects (simplified)**
1. Start high: whole-tensor ops with exact shapes. Graph-level rewrites (CSE, simplification) are easy here, because an add is still an add of tensors.
2. StableHLO ships a stablehlo-legalize-to-linalg pass. Linalg ops describe loops over tensors in a structured way, which is where tiling and tile-and-fuse transformations run.
3. Linalg's docs list lowering to loops (affine, generic and parallel) or to library calls. Once loops are explicit, the high-level meaning is gone, so the paper says structure should be dropped only when no longer needed.
4. Finally the llvm dialect maps one to one onto LLVM IR, and LLVM generates machine code. Each step is a small pass between dialects that can coexist in one module.

**Progressive lowering** is the design principle in that figure: lower in small steps across many levels, instead of a few rigid jumps. The paper argues for keeping high-level semantics as long as they are useful, because raising them back from low-level code is fragile, and it sorts passes into four roles: optimizing transformations, enabling transformations, lowering, and cleanup.

Where MLIR shows up in this course's stack: StableHLO is an MLIR dialect, and its compatibility doc promises 5 years of backward and 2 years of forward compatibility for serialized artifacts. Triton's compiler is built on MLIR (its ttir and ttgir stages are covered in the Triton kernels course, lesson 8). XLA:GPU feeds fusions to Triton as TritonIR, "an MLIR dialect". The PyTorch 2 paper also names IREE (which it calls part of OpenXLA; IREE has since joined the LF AI & Data Foundation) among the compilers built in the MLIR ecosystem.

> **key:** MLIR is not one IR but a kit for building IRs: ops, SSA values, attributes, regions and blocks, grouped into dialects, plus shared passes and tooling. ML compilers use it to lower progressively from tensor graphs to loops to LLVM, mixing dialects in one module along the way.

**Quiz:** Why could MLIR's generic CSE pass remove a duplicated `stablehlo.sine` without knowing anything about StableHLO?
A. Because ops describe their memory side effects through a generic interface, and CSE removes duplicates of any side-effect-free op with identical operands and attributes
B. Because StableHLO is hard-coded into MLIR's core
C. Because CSE converts the module to LLVM IR first
D. It could not; XLA did it

*Answer:* A. Because ops describe their memory side effects through a generic interface, and CSE removes duplicates of any side-effect-free op with identical operands and attributes. MLIR's docs say the cse pass relies on the Memory SideEffect interface to decide when elimination is safe. A side-effect-free op with the same name, operands and attributes as an earlier one can be replaced by the earlier result, whatever its dialect.

**Quiz:** A compiler lowers a matmul to explicit nested loops early, then wants to tile it for the cache. What does the MLIR paper's 'maintain higher-level semantics' principle predict?
A. Tiling is easier on explicit loops
B. Lowering order does not matter
C. Tiling is harder: the fact that it is a matmul must be re-derived from loops, which is fragile, so tile at the linalg level before lowering
D. Matmuls cannot be tiled in MLIR

*Answer:* C. Tiling is harder: the fact that it is a matmul must be re-derived from loops, which is fragile, so tile at the linalg level before lowering. Once an operation becomes generic loops, recognizing it again is fragile. Progressive lowering keeps structured ops (such as linalg) until transformations that need that structure, like tiling and fusion, have run.

## Lesson 14: Debugging compiled models: a field guide

Compiled models fail in four typical ways: they are slow because of **graph breaks**, slow because of **recompiles**, they **crash or miscompile** inside one stage of the stack, or their **numbers differ** from eager. Each has a standard tool, and all of them are things you have already seen in this course. Start every investigation the way PyTorch's troubleshooting guide recommends: get the big picture first, then zoom in.

**1. The big picture.** Run with `TORCH_TRACE=/tmp/tracedir`, then `pip install tlparse` and `tlparse /tmp/tracedir`. The troubleshooting docs suggest starting with tlparse for large models: it renders a report of every graph, graph break, recompile and compile time. `TORCH_LOGS` is the source of the same information, in text.

**2. Graph breaks.** `TORCH_LOGS="graph_breaks"` or `torch._dynamo.explain(fn)(*args)` (graph count, break count, reasons). `fullgraph=True` turns breaks into errors. Each break message links to an explanation page, such as the `gb0170` page for data-dependent branching.

**3. Recompiles.** `TORCH_LOGS="recompiles"` names the failed guard. `TORCH_LOGS="guards"` shows what is pinned. `torch.compiler.set_stance("fail_on_recompile")` makes any recompile an error in steady state, and `dynamic` controls from lesson 6 fix shape-driven ones.

**Animation: Bisecting a failure with the backend= option**
1. backend="eager" runs only Dynamo: capture, then execute the FX graph with ordinary PyTorch ops. If this fails or gives wrong answers, the problem is in capture.
2. If eager passes, aot_eager adds AOTAutograd, which builds the backward graph. A failure here points at autograd tracing or functionalization.
3. aot_eager_decomp_partition also applies decompositions and the partitioner, still running ATen ops eagerly.
4. Only if all of those pass is Inductor's code generation at fault. Then try its modes (default, reduce-overhead, max-autotune) and dynamic shapes on or off to narrow it down.

**4. Wrong numbers.** First decide whether they are wrong or just rounded differently. Compiled code reassociates, fuses away intermediate roundings and simplifies (lesson 12's `-0.0`), so compare compiled and eager against a higher-precision reference with tolerances, not bit for bit. The Kernel fusion course's lab shows Inductor's `emulate_precision_casts` for matching eager's low-precision rounding, and Deterministic inference: bitwise equivalence and reproducibility covers bitwise equality.

**5. Slow but correct.** Read the generated code (`TORCH_LOGS="output_code"`) and count kernels, then profile (GPU profiling and speed-of-light analysis with Nsight). Check that compile time is amortized (lesson 9).

JAX has matching tools:

- `jax.make_jaxpr(f)(*args)`: what was traced.
- `jax.jit(f).lower(*args).as_text()`: the StableHLO; `.compile().as_text()`: the optimized HLO with its fusions.
- `jax.config.update("jax_explain_cache_misses", True)`: why a call retraced.
- `XLA_FLAGS=--xla_dump_to=DIR`: dumps HLO modules. In one run it wrote files per module such as `before_optimizations.txt`, `cpu_after_optimizations.txt`, a buffer assignment and a memory usage report.

Choosing a path:

- **torch.compile**: you want speed in a PyTorch training or serving loop and can tolerate warm-up. Partial graphs are fine.
- **torch.export plus AOTInductor**: you need an artifact that runs without Python, or a guarantee of one complete graph with declared dynamic ranges.
- **JAX with XLA**: your code is already pure and shape-static, or you need XLA backends such as TPUs. Expect per-shape compiles and design around them.

> **key:** Debug from coarse to fine: tlparse for the overview, then graph breaks, then recompiles, then bisect stages with backend="eager", "aot_eager", "aot_eager_decomp_partition", "inductor". Judge numbers against a high-precision reference, never by bitwise equality with eager.

**Quiz:** A model gives wrong outputs under torch.compile. With backend="eager" and backend="aot_eager" it is correct; with aot_eager_decomp_partition it is wrong. Where is the bug most likely?
A. In TorchDynamo's bytecode capture
B. In a decomposition or the partitioner
C. In Inductor's Triton code generation
D. In the model's own Python code

*Answer:* B. In a decomposition or the partitioner. Each backend adds one stage. eager (capture) and aot_eager (plus AOTAutograd) pass, so the first failing stage adds decompositions and partitioning. Inductor never ran in that configuration, so it cannot be the cause.

**Quiz:** A run resumed from a step-500 checkpoint slows down within a few steps, and TORCH_LOGS="recompiles" shows `0/7: self.step == 507`. What is the best fix?
A. Raise recompile_limit to 10,000
B. Set fullgraph=True
C. Switch to mode="max-autotune"
D. Stop the module's int attribute from being specialized (keep the counter in a tensor or enable allow_unspec_int_on_nn_module)

*Answer:* D. Stop the module's int attribute from being specialized (keep the counter in a tensor or enable allow_unspec_int_on_nn_module). The guard pins an int attribute that changes every step, so each step recompiles until the limit pushes forward to eager. Making the value dynamic or a tensor removes the guard; raising the limit only pays for more compiles.

**Quiz:** Compiled and eager outputs differ by about 1e-7 in float32 on a few elements. What should you do first?
A. File a compiler bug immediately
B. Disable all fusion
C. Compare both against a float64 reference with torch.testing.assert_close-style tolerances; small differences from fusion and reassociation are expected
D. Switch to dynamic=True

*Answer:* C. Compare both against a float64 reference with torch.testing.assert_close-style tolerances; small differences from fusion and reassociation are expected. Fused and simplified code rounds differently. In one run on a laptop CPU, the compiled GELU chain differed from eager by at most 2.38e-07. Only differences that exceed sensible tolerances against a higher-precision reference indicate a real bug.

## Sources

- [Ansel et al.: PyTorch 2, TorchDynamo and TorchInductor (ASPLOS 2024)](https://pytorch.org/assets/pytorch2-2.pdf)
- [PEP 523: Adding a frame evaluation API to CPython](https://peps.python.org/pep-0523/)
- [PyTorch docs: torch.compile API and modes](https://docs.pytorch.org/docs/stable/generated/torch.compile.html)
- [PyTorch docs: Dynamic Shapes](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_dynamic_shapes.html)
- [PyTorch docs: Dealing with Recompilations](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/compile/programming_model.recompilation.html)
- [PyTorch docs: torch.compile Troubleshooting](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_troubleshooting.html)
- [PyTorch docs: IRs (Core ATen and Prims)](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_ir.html)
- [PyTorch docs: torch.export](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/export.html)
- [PyTorch docs: AOTInductor](https://docs.pytorch.org/docs/stable/user_guide/torch_compiler/torch.compiler_aot_inductor.html)
- [PyTorch tutorial: Compile Time Caching in torch.compile](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_tutorial.html)
- [PyTorch source: torch/_dynamo/config.py](https://github.com/pytorch/pytorch/blob/main/torch/_dynamo/config.py)
- [JAX docs: Just-in-time compilation](https://docs.jax.dev/en/latest/jit-compilation.html)
- [JAX docs: Ahead-of-time lowering and compilation](https://docs.jax.dev/en/latest/aot.html)
- [JAX docs: Shape polymorphism](https://docs.jax.dev/en/latest/export/shape_poly.html)
- [Frostig, Johnson and Leary: Compiling machine learning programs via high-level tracing (SysML 2018)](https://mlsys.org/Conferences/doc/2018/146.pdf)
- [OpenXLA: XLA architecture](https://openxla.org/xla/architecture)
- [OpenXLA: XLA:GPU architecture overview](https://openxla.org/xla/gpu_architecture)
- [XLA source: algebraic_simplifier.cc](https://github.com/openxla/xla/blob/main/xla/hlo/transforms/simplifiers/algebraic_simplifier.cc)
- [StableHLO specification](https://openxla.org/stablehlo/spec)
- [StableHLO compatibility guarantees](https://openxla.org/stablehlo/compatibility)
- [Lattner et al.: MLIR, A Compiler Infrastructure for the End of Moore's Law](https://arxiv.org/abs/2002.11054)
- [MLIR Language Reference](https://mlir.llvm.org/docs/LangRef/)
- [MLIR docs: Passes (cse, canonicalize)](https://mlir.llvm.org/docs/Passes/)
- [MLIR docs: Linalg dialect rationale and lowering](https://mlir.llvm.org/docs/Dialects/Linalg/)
