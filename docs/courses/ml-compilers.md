# ML compilers: torch.compile, XLA and MLIR

How torch.compile and JAX/XLA turn Python models into fused kernels. Covers bytecode capture, graph breaks, guards, dynamic shapes, AOTAutograd, Inductor, export, HLO passes and MLIR.

GPU and accelerators · Advanced · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/ml-compilers

Why it matters: Compilers turn model graphs into fused kernels; knowing how they work explains speedups, graph breaks and recompiles.

Prerequisites: [Kernel fusion: moving fewer bytes through HBM](https://devdump.katkode.com/courses/kernel-fusion.md)

## What you will learn

- Explain why eager execution cannot fuse across ops, and when faster calls repay the compile time
- Trace how TorchDynamo captures FX graphs from bytecode, and why graph breaks keep programs correct
- Predict recompiles from guards and dynamic-shape rules (automatic dynamic, 0/1 specialization, limits)
- Read AOTAutograd and TorchInductor output: functionalization, decompositions, loop IR and fusion
- Choose between torch.compile, torch.export with AOTInductor, and JAX with XLA for a deployment
- Follow jax.jit from jaxpr to StableHLO to optimized HLO, and plan bucketing for static shapes
- Describe the ops, regions and dialects of MLIR, and why compilers lower a program in steps
- Debug a compiled model: bisect backends, and read graph-break and recompile logs

## Lesson 1: Why compile a model: the cost of one op at a time

Start with one line of PyTorch: `y = torch.relu(x * w + b) * 0.5 + 1.0`. **Eager mode** is the PyTorch default: each operation runs the moment Python reaches it. In eager mode, this line is five separate operations: multiply, add, ReLU, multiply, add. Each operation is a separate **kernel**. A kernel is a compiled loop that reads its whole input from memory and writes its whole output back.

The Kernel fusion course showed why this design is wasteful. These elementwise ops do almost no math per byte, so the time goes to moving bytes. One loop that does all five steps per element reads `x` once and writes `y` once.

Why can't eager PyTorch do that on its own? Eager PyTorch never sees the line as a whole. The PyTorch 2 paper says it plainly: an eager framework "only has visibility of a single operator at a time, and thus cannot automatically perform optimizations, like fusion or scheduling, that cross operator boundaries."

An **ML compiler** fixes this problem. It gets the whole program as a **graph**: the nodes are operations, and the edges are the tensors that flow between them. A graph is one kind of **IR** (intermediate representation). An IR is the internal program form that a compiler analyzes and rewrites. With the graph, the compiler can fuse ops, simplify them and pick memory layouts. Then it generates a few fast kernels.

Every ML compiler must solve two separate problems:

1. **Capture**: get a graph out of a Python program. The program may print, branch, call NumPy or change globals.
2. **Code generation**: turn the graph into fast kernels for a CPU, GPU or TPU.

This course follows two complete answers. **torch.compile** (PyTorch 2) captures the graph with TorchDynamo, which rewrites Python bytecode. It generates code with TorchInductor. **JAX with XLA** captures the graph by tracing a pure function, and compiles through StableHLO and HLO. After those two, the course covers **MLIR**, the compiler toolkit that many of these systems use to build their IRs.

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
*The five-op chain, eager vs torch.compile. This is real output from one run, and each number is the median of 60 calls.*

**Animation: Same chain, 4096 x 4096 FP32, laptop CPU, 2 threads**
1. Measured medians: 6.32 ms eager vs 2.15 ms compiled, a 2.9x speedup. The compiler made one fused C++ loop out of the five ops.
2. A byte model predicts more: eager moves 5 x 134.2 MB = 671.1 MB, fused moves 134.2 MB, a 5x cut. Real CPUs do not turn every saved byte into saved time, so measure.

**Predict:** The compiled version saves about 4.17 ms per call, but its first call took 4.14 s. About how many calls does compiling need to pay for itself? What do you expect on the next run of the same script, when the compiler's on-disk cache is warm?

*Answer:* About 4.14 s / 4.17 ms = **993 calls**. Compiling is an up-front cost. It pays only when the compiled code runs many times, as in a training loop or a server.

On the second run of the script, the first compiled call took 0.66 to 0.89 s. TorchInductor reused cached results from disk (lesson 9). The steady state of that run was also a little faster (5.35 vs 1.79 ms per call). So the break-even point drops to about 0.66 s / 3.56 ms = 185 calls.

> **key:** An ML compiler = **capture** (get a graph out of Python) + **code generation** (turn the graph into few, fast kernels). Compiling costs time up front. It pays back only over many calls.

> **warn:** Compiled code is not automatically faster. We also tried the tanh-approximate GELU version of this chain on the same machine. It ran in 23.57 ms compiled vs 9.51 ms eager, about 2.5 to 3 times slower across runs. One likely cause: the generated loop calls a vectorized tanh, and that tanh was slower here than the eager GELU kernel. Always time both versions.

The road map:

- Lessons 2 to 10 follow torch.compile. They start with capture (tracing, TorchDynamo, graph breaks, guards, dynamic shapes). Then they cover AOTAutograd, TorchInductor and ahead-of-time export.
- Lessons 11 and 12 do the same for JAX and XLA.
- Lesson 13 covers MLIR.
- Lesson 14 is a field guide to debugging.

**Quiz:** Why can't eager PyTorch fuse `relu(x * w + b)` into one kernel on its own?
A. It runs each op as Python reaches it, and it never sees the ops that follow
B. GPUs cannot run more than one operation per kernel
C. Fused kernels give different numerical results, so PyTorch forbids them
D. ReLU is not an elementwise operation

*Answer:* A. It runs each op as Python reaches it, and it never sees the ops that follow. Eager mode runs one operator at a time and sees nothing of the rest of the program. Fusion needs to know the next ops before the first one runs. A captured graph gives exactly that view.

**Quiz:** A short script calls a model 50 times. Compiling takes 4 s and saves 4 ms per call. What should you expect?
A. A big win: compiled code is about 3x faster
B. No difference, because a background thread hides compile time
C. A net loss: 50 calls save about 0.2 s, far less than the 4 s compile
D. The result depends only on the GPU model

*Answer:* C. A net loss: 50 calls save about 0.2 s, far less than the 4 s compile. 50 x 4 ms = 0.2 s saved, against 4 s spent compiling. The calls amortize the compile cost: each call pays back a small part of it. Short scripts and one-off evaluations often run faster in eager mode.

## Lesson 2: Capturing a graph: tracing and why it breaks

The simplest way to capture a graph is **tracing**. Tracing runs the function once with stand-in objects as inputs. Each stand-in records every operation done to it, instead of (or as well as) computing it.

PyTorch's **FX** library does this with `torch.fx.symbolic_trace`. Each input becomes a **Proxy**. Every op on a Proxy adds a node to a graph and returns a new Proxy. The result is an **FX graph**: a list of nodes. Each node is a `placeholder` (an input), a `call_function` (an op) or an `output`. torch.compile also uses FX graphs to pass programs between its stages.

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
*Real output (PyTorch 2.16). The graph has three inputs, three ops and one output: the whole function as data.*

Tracing has one deep limit: a trace records only the path that the program took. Try a branch that depends on the *value* of a tensor:

```
def g(x):
    if x.sum() > 0:
        return x * 2
    return x - 1
```

A Proxy has no value, so the `if` cannot decide. FX refuses to continue. Running `symbolic_trace(g)` printed `TraceError : symbolically traced variables cannot be used as inputs to control flow`. This error is the honest failure. The dangerous failure is a tracer that silently picks one branch.

The PyTorch 2 paper reviews four capture systems that PyTorch tried before torch.compile:

- **torch.jit.trace** records ops at the C++ dispatcher (the layer that sends every tensor op to its kernel), with example inputs. It cannot see Python control flow. So it silently bakes in the branch that the example took, and it drops prints and side effects.
- **torch.jit.script** parses Python source into TorchScript. It is sound, but all or nothing: one unsupported Python feature rejects the whole program. It worked on about half of the models in TorchBench, a benchmark suite of real PyTorch models. PyTorch 2.5 deprecated TorchScript. Current releases no longer expose `torch.jit.script` or `torch.jit.trace` as public functions. torch.compile and torch.export replace them.
- **Lazy Tensors** (from PyTorch/XLA) defer every op and build a graph each iteration. Then they hash the graph to reuse compiled code. This approach is sound, but slow (next figure).
- **torch.fx.symbolic_trace**, shown above, works at the Python level. But it is still unsound in places.

**Animation: Graph capture overhead vs eager (PyTorch 2 paper, Table 2)**
1. Inference: capture overhead as a percentage of eager time, using eager's own kernels so only capture is measured (TorchBench, V100). Dynamo adds 5 percent; Lazy Tensors 38 percent.
2. Training: Dynamo adds 1 percent, Lazy Tensors 90 percent, because rebuilding and hashing the graph every iteration delays the first kernel and serializes host and device work.

**Predict:** FX traces this function: `def example3(x): global call_count; call_count += 1; return torch.rand(10) + x`. What does the captured graph contain?

*Answer:* The paper shows the result: a graph equivalent to `return _tensor_constant0 + x`. The `torch.rand(10)` call did not touch the Proxy. So it ran once during tracing, and FX **burned in its result as a constant**. Every later call reuses the same "random" numbers. The graph also loses the `call_count` increment, because the increment never touched a Proxy. Nothing warns you.

**JAX** takes tracing and makes it the rule. `jax.jit` wraps each argument in a **tracer**. A tracer is an object that carries only an abstract value: shape and dtype, no numbers. The function runs once on tracers. The recorded operations become a **jaxpr**, the graph IR of JAX.

The JAX docs state the contract:

- Traced values can affect control flow only through static attributes such as shape or dtype, not through their values.
- Functions should be pure (no side effects). Side effects run only during tracing, and they are not part of the jaxpr.

**Animation: jax.make_jaxpr(f) on shapes (4, 8), (8,), (8,)**
1. Tracing starts: x, w, b are tracers holding only shapes and dtypes. The jaxpr renames them a, b, c, so jaxpr b is w and c is the bias. No arithmetic happens yet.
2. x * w with shapes (4,8) and (8,) needs broadcasting, so the jaxpr gets two equations: broadcast_in_dim of w to (1,8), then mul.
3. Adding b broadcasts again and adds: two more equations. Every op on a tracer is recorded, never executed.
4. relu is recorded as a custom_jvp_call (it carries its own derivative rule) whose body is max(i, 0.0). The jaxpr returns h. The output below is condensed from the real make_jaxpr output.

> **key:** Tracing records **one path** through the program. Tracing is safe only when the tracer can find every place where the path depends on runtime values. At those places it must refuse (FX's TraceError, JAX's TracerBoolConversionError) and not silently guess (torch.jit.trace).

**Quiz:** In an older PyTorch release, you run `torch.jit.trace(model, example)` with an all-zeros example. The model contains `if len(torch.nonzero(x)) > 1:`. What happens on an input with many nonzeros?
A. It raises an error at call time
B. It silently runs the branch that the all-zeros example took, so the result is wrong
C. It traces again automatically for the new input
D. It runs both branches and picks the right one

*Answer:* B. It silently runs the branch that the all-zeros example took, so the result is wrong. torch.jit.trace records at the C++ dispatcher, and it cannot see Python control flow. The paper's example1 shows exactly this case. The trace contains only the else branch, so other inputs get incorrect results with no warning.

**Quiz:** Why did Lazy Tensors add 90 percent overhead in training, while TorchDynamo added 1 percent?
A. Lazy Tensors used slower kernels than eager
B. TorchDynamo skips the backward pass
C. TorchDynamo runs on a separate GPU
D. Lazy Tensors rebuilt and hashed the graph on every iteration, and delayed the first kernel until the whole step was recorded

*Answer:* D. Lazy Tensors rebuilt and hashed the graph on every iteration, and delayed the first kernel until the whole step was recorded. The experiment used the eager kernels for every system, so the difference is the capture cost alone. Lazy Tensors pay for graph construction on each step. They also cannot overlap host work with device work. Dynamo captures once, and after that it only checks guards (cheap checks that its assumptions still hold, lesson 5).

## Lesson 3: TorchDynamo: capturing graphs from Python bytecode

TorchDynamo takes a different route. It does not trace with proxies, and it does not parse source. It works on **bytecode**. CPython (the standard Python interpreter) compiles each function into bytecode instructions, then runs them one by one. Python's `dis` module prints them:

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
*Real dis output. The middle number is the byte offset of each instruction. Lesson 4 uses offset 64.*

**PEP 523** is the hook that makes Dynamo possible. PEP 523 added a frame evaluation API to CPython. A **frame** is the CPython record of one function call.

PEP 523 put an `eval_frame` function pointer in the interpreter state. Normally `eval_frame` points at `_PyEval_EvalFrameDefault`, the main interpreter loop. A JIT (just-in-time) compiler compiles code while the program runs. A JIT compiler can put its own function in `eval_frame`. Then it decides, call by call, what to run.

PEP 523 also added `_PyCode_SetExtra`, which attaches private data to a code object. Dynamo uses it to store its compiled versions and their guards.

**Animation: One call to a torch.compile'd function**
1. CPython creates a frame for the call and, because Dynamo replaced eval_frame, hands the frame to Dynamo instead of interpreting it directly.
2. Dynamo looks up earlier compiled versions of this code object and runs each one's guard function. First call: nothing cached.
3. Dynamo symbolically evaluates the bytecode, building an FX graph plus guards, and hands the graph to the backend (TorchInductor by default) to compile.
4. It generates new bytecode that calls the compiled graph, stores bytecode and guard function in the cache, and lets CPython run the new bytecode.
5. Next call with compatible inputs: the guards pass, and CPython runs the cached bytecode immediately. No analysis, no compile.

**Symbolic evaluation** is the core of Dynamo. Dynamo has a handler for every type of bytecode instruction. It keeps a symbolic stack and symbolic local variables. Each slot holds a **VariableTracker**, the model that Dynamo uses for one Python value. The value can be a constant, a list, a module, a user function or a tensor.

A tensor is a `TensorVariable`. A TensorVariable stores no data. It holds an FX Proxy that points into the graph under construction. It also holds a **fake tensor**: an object that carries the metadata of a tensor (shape, dtype, device, strides) without its storage. Fake tensors let Dynamo compute output shapes without any real math.

**Animation: Dynamo's symbolic stack, from TORCH_LOGS=trace_bytecode**
1. LOAD_FAST x pushes a lazy tracker for the tensor argument x. Lazy means Dynamo has not inspected it yet; it will only guard on what the code actually uses.
2. LOAD_FAST w pushes the second argument.
3. BINARY_OP 5 is multiply. Both operands are tensors, so the handler adds a mul node to the FX graph and pushes a TensorVariable for the result.
4. STORE_FAST y moves that symbolic tensor into the symbolic local y. Nothing is computed.
5. LOAD_GLOBAL and LOAD_ATTR resolve torch.relu to a known in-graph function.
6. CALL 1 on torch.relu with a TensorVariable adds a relu node. RETURN_VALUE ends the frame: the graph is complete and goes to the backend.

The paper describes three more parts that complete the picture.

- **Inlining**: on a call to a user function, Dynamo saves a checkpoint of its state. Then it symbolically evaluates the called function too, so one graph can span many functions. The called function may reach something unsupported. Then Dynamo goes back to the checkpoint and breaks the graph at the call.
- **Control flow by specialization**: Dynamo unrolls a loop over a Python list of modules, with a guard that the list did not change. It decides branches on types, shapes or constants at compile time, and guards them. The only branches that Dynamo cannot remove are branches on tensor *values*.
- **Deferred side effects**: during analysis, Dynamo records writes to globals, attributes, lists and dicts. The generated bytecode replays these writes after the graph runs. So the program still behaves exactly like Python.

> **key:** TorchDynamo is a JIT that turns Python bytecode into new Python bytecode. It runs the instructions of your function symbolically and collects the tensor ops into an FX graph. Then it emits new bytecode. The new bytecode calls the compiled graph and replays everything else.

**Quiz:** What does a TensorVariable hold during Dynamo's symbolic evaluation?
A. The real tensor data, copied for safety
B. A pointer to the CUDA kernel that will compute it
C. An FX Proxy into the graph being built, plus a fake tensor with shape, dtype and device but no data
D. The Python source line that created it

*Answer:* C. An FX Proxy into the graph being built, plus a fake tensor with shape, dtype and device but no data. Dynamo never runs real tensor math during analysis. The Proxy records where the value comes from in the graph. The fake tensor answers metadata questions such as size(0). So Dynamo can evaluate and guard the shape logic.

**Quiz:** Which CPython mechanism lets Dynamo take over a function call without a change to the interpreter's source?
A. PEP 523's replaceable eval_frame function
B. The sys.settrace debugging hook
C. Monkey-patching every torch function
D. Compiling the module with Cython

*Answer:* A. PEP 523's replaceable eval_frame function. PEP 523 added an eval_frame pointer to the interpreter state, for JIT compilers and debuggers. Dynamo installs its own function there. _PyCode_SetExtra lets Dynamo attach cached bytecode and guards to each code object.

## Lesson 4: Graph breaks: when Dynamo hands control back to Python

Symbolic evaluation can reach an instruction that Dynamo cannot model. Dynamo then does not give up on the whole function, as torch.jit.script would. It makes a **graph break**:

1. Dynamo compiles the partial graph that it collected so far.
2. Normal Python runs the unsupported instruction.
3. Dynamo starts a new capture for the rest of the function.

Our function `h` has one graph break: `print("hello")` between `sin` and `cos`. We ran `h` with `TORCH_LOGS="graph_breaks"`, and the log printed the reason:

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
*Real log, trimmed. torch._dynamo.explain counts graphs and breaks, so you do not have to read logs.*

How does the program continue after the print? Dynamo generates **continuation functions** (the paper calls them `resume_at_X`). A continuation is a copy of the original function. Its arguments are the variables still live after the break, and it jumps to the instruction after the break. A continuation is an ordinary Python function. So a call to it triggers Dynamo again through PEP 523, and Dynamo captures its tensor code as a second graph.

`TORCH_LOGS="bytecode"` shows the steps. The modified bytecode of `h` calls `__compiled_fn_2` (the sin graph). Then it runs the print and calls `__resume_at_64_3`. 64 is the byte offset of `POP_TOP`, the instruction right after the CALL for `print` in the dis listing. The continuation appears as a new function named `torch_dynamo_resume_in_h_at_4` (line 4 is the print). Its graph takes `a` as input.

**Animation: How a graph break splits h**
1. Dynamo captures sin(x) as graph 1 and stops at print, which it cannot trace.
2. The modified bytecode runs graph 1, then executes print in plain CPython. The result a must be materialized as a real tensor because Python needs it to exist.
3. It then calls the continuation with the live variable a. Dynamo sees a new frame and captures cos(a) as graph 2.
4. Cost: no fusion across the break (sin and cos become separate kernels with a in memory between them), plus per-graph call overhead and guard checks. One break is cheap; hundreds add up.

Data-dependent control flow also breaks graphs. For `if x.sum() > 0:` the log said **Data-dependent branching**. Dynamo cannot know the branch without real data. So the comparison runs in a graph, and Python evaluates the `if`. Dynamo generates a continuation for each branch (the paper notes that control-flow bytecodes have exactly two branches).

The hints in the log suggest two fixes:

- Make the code branchless with `torch.where`, `torch.clamp` or `torch.nan_to_num`.
- Write the branch with `torch.cond`.

**Predict:** `cg = torch.compile(g)`, where `g` returns `x * 2` if `x.sum() > 0`, else `x - 1`. What do `cg(torch.ones(3))` and `cg(-torch.ones(3))` return?

*Answer:* They return `tensor([2., 2., 2.])` and `tensor([-2., -2., -2.])`. Both results are correct. The graph break makes CPython evaluate the `if` on the real value at each call, and the right continuation runs.

Compare torch.jit.trace. It would bake in one branch and silently return a wrong answer for the other input. A graph break costs speed by design, not correctness.

How common are graph breaks? The PyTorch 2 paper measured float32 inference on an A100:

- TorchBench (80 models from diverse projects): 70 percent of working models had zero graph breaks, and 22 percent had 10 or more. The average was 21.1 graphs per model.
- HuggingFace models averaged 7.7 graphs.
- TIMM vision models had exactly 1.

The most common causes were non-PyTorch libraries such as NumPy, conversions to Python types such as `.tolist()`, and data-dependent control flow.

`torch.compile(fn, fullgraph=True)` turns any break into an error. Use it to insist on one graph.

> **key:** A graph break is the escape path that Dynamo uses. Dynamo compiles what it has, runs the unsupported bytecode in CPython, and resumes in a continuation function. Graph breaks keep programs correct. But every break is a fusion boundary and a round trip through memory.

> **tip:** `print` and logging calls in a hot path cause graph breaks. To avoid them, do one of these:
> 
> - Move the calls out of the hot path.
> - Guard the calls behind a flag that is off during compiled runs.
> - For logging functions, use the `reorderable_logging_functions` option that the log suggests.
> - Mark a helper with `@torch.compiler.disable`. Dynamo then skips the helper and runs it eagerly.

**Quiz:** A model compiled with default settings shows 40 graphs per call. What is the most likely result?
A. Wrong results, because the graphs disagree with each other
B. Correct results but less speedup: no fusion across the 39 breaks, and extra Python work between graphs
C. A crash, because torch.compile requires one graph
D. Faster code, because small graphs compile faster

*Answer:* B. Correct results but less speedup: no fusion across the 39 breaks, and extra Python work between graphs. Graph breaks are sound by design: Python runs the unsupported parts. The price is speed. Tensors that cross a break become real tensors in memory, and kernels on the two sides cannot fuse. Each graph also adds call overhead and guard overhead.

**Quiz:** Which change removes the graph break in `if x.sum() > 0: x = x.clamp(max=1.0)`?
A. Wrap the if in try/except
B. Replace x.sum() with x.sum().item()
C. Call torch._dynamo.reset() before the if
D. Always apply the transform, for example `x = torch.where(x.sum() > 0, x.clamp(max=1.0), x)`

*Answer:* D. Always apply the transform, for example `x = torch.where(x.sum() > 0, x.clamp(max=1.0), x)`. torch.where computes both values and selects per element inside the graph. So no Python-level branch on tensor data remains. A call to .item() makes things worse. It converts the tensor to a Python number, and that conversion is itself a common break.

## Lesson 5: Guards: when Dynamo may reuse a compiled graph

Dynamo built its graph under assumptions: `x` was a float32 CPU tensor of size 4, `scale` was the int 2, and grad mode was on. The compiled code is correct only when those assumptions still hold. A **guard** is one such assumption, written as a cheap boolean check.

Dynamo generates one **guard function** per compiled version of a code object. It runs the guard function on every call before it reuses that version. The paper notes that guards can come from any layer: Dynamo, AOTAutograd or Inductor. It also notes that there were about 30 guard types at the time of writing.

Here is a tiny function, and the guards that Dynamo printed for it with `TORCH_LOGS="guards"`:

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
*Real output, trimmed. The tensor guard pins dtype, device, requires_grad, size and stride. The int guard pins the exact value.*

**Animation: Four calls, three cache entries**
1. Call 1: empty cache, so Dynamo compiles entry 0/0 with guards size [4], float32, scale == 2.
2. Call 2: same dtype, same size, scale still 2. Every guard of 0/0 passes, so the cached code runs. This is the fast path.
3. Call 3: scale is 3. The log says guard failure 0/0: scale == 2, so Dynamo recompiles. Automatic dynamic now treats scale as a symbol: entry 0/1 only guards that scale is an int.
4. Call 4: float64. Both entries fail with tensor 'x' dtype mismatch, expected Float, actual Double. A third entry is compiled. Any change a guard checks costs a full compile.

Call 3 shows a useful policy. The first compile treats Python ints and floats as constants, and guards on their exact value. Sometimes a guard on a value fails. Then **automatic dynamic** recompiles with that value as a symbolic input, so a fourth distinct int would hit entry 0/1.

We saw the same result with a float argument. Five different floats produced 2 graphs. Passing `torch.tensor(0.5 + i)` instead produced 1, because Dynamo never guards the value of a tensor. The PyTorch docs on recompilation recommend exactly this for learning rates in optimizers and LR schedulers.

PyTorch caps recompiles. `torch._dynamo.config.recompile_limit` defaults to 8 (alias `cache_size_limit`), with an overall `accumulated_recompile_limit` of 256. A function can hit the limit. Then, the docs say, PyTorch skips all future compilation attempts for that function and runs it eagerly. Cached entries whose guards pass are still in use.

A loop called `f(x, tag)` with ten different strings. It printed:

```
torch._dynamo hit config.recompile_limit (8)
   function: 'f' (e16.py:2)
   last reason: 0/7: tag == 'tttttttt'
```

The loop stopped at 8 graphs. Dynamo guards strings by exact value, so each new string caused a new compile.

**Predict:** A training step reads `self.step` inside a compiled `forward`. `self.step` is an int attribute, and each call increments it. What happens over the first few hundred steps?

*Answer:* The docs on recompilation describe this case. By default, Dynamo specializes on integer attributes of an `nn.Module`. So each new `self.step` value fails a guard and causes a recompile. After 8 recompiles, Dynamo hits the limit and `forward` falls back to eager. You pay for 8 compiles and then lose the speedup.

The documented fix is `torch._dynamo.config.allow_unspec_int_on_nn_module = True`. You can also keep the counter in a tensor.

> **key:** Guards make reuse safe. A compiled version runs only when every assumption behind it still holds. Each guard failure causes a full recompile. After 8 recompiles, the function runs eagerly. Read `TORCH_LOGS="recompiles"` to see which guard failed.

> **tip:** In steady-state serving or training, you usually want zero recompiles. `torch.compiler.set_stance("fail_on_recompile")` raises an error on any recompile. So a silent slowdown becomes a visible bug.

**Quiz:** Which change between two calls does NOT cause a recompile, given the guards printed above?
A. Pass x with different random values but the same shape and dtype
B. Pass x as float64 instead of float32
C. Turn off grad mode with torch.no_grad()
D. Pass x with size 8 instead of 4

*Answer:* A. Pass x with different random values but the same shape and dtype. Guards check metadata and global state, never tensor contents. dtype is in TENSOR_MATCH, and grad mode is in GLOBAL_STATE. The first compile pins the size. But new values in a tensor of the same shape and dtype reuse the cached code.

**Quiz:** You call a compiled function with 20 different string tags. What do you see by default?
A. 20 compiles, each slower than the last
B. 1 compile, because strings become dynamic automatically
C. 8 compiles, a recompile_limit warning, then eager execution for new tags
D. An exception on the 9th call

*Answer:* C. 8 compiles, a recompile_limit warning, then eager execution for new tags. Each tag fails an exact-value guard. After recompile_limit (8), the function stops compiling and runs new inputs eagerly. It raises an exception only if you set fail_on_recompile_limit_hit.

## Lesson 6: Dynamic shapes: symbolic sizes, specialization and 0/1

XLA-style compilers specialize to **static shapes**. The compiled program works for one exact set of input sizes. Any other set of sizes needs a new compile.

Static shapes are fine for a fixed-size image model. But batch size and sequence length often change from call to call. torch.compile can instead compile with **symbolic sizes**. A dimension becomes a symbol such as `s77`. The generated code works for any value of that symbol.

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

Why do sizes 0 and 1 get special treatment? The paper explains **0/1 specialization**. PyTorch code constantly asks whether a size is 0 or 1. A zero-element tensor is always contiguous, and size 1 decides broadcasting.

Dynamo does not reason about those questions symbolically on every trace. Instead, Dynamo treats an input size of 0 or 1 as a constant with a guard. In exchange, Dynamo knows that every symbol is at least 2. So a test like `s77 == 1` simplifies to false with no new guard.

Note the other guard in the log: `s77 <= 4096`. Inductor's C++ code generator added this guard, not your code. So a batch of 5000 would fail the guard and recompile. Any layer can add guards on symbols, and each guard narrows where the compiled version applies.

Symbolic tracing still takes one path. In the paper's design, every symbol keeps a **size hint**: its concrete value from the input that triggered the compile. When code branches on a shape, Dynamo checks the hint, takes that branch and adds a guard. For

```
z = torch.cat([x, y])
if z.size(0) > 2: ...
```

the guard must use the inputs: `x.size(0) + y.size(0) > 2`. Computing that guard needs **meta functions**. A meta function is a shape-only version of an operator: it gives output sizes from input sizes. At the time of the paper, meta functions covered 2657 of 3028 PyTorch ops, counting overloads.

PyTorch's dynamic shapes docs list these controls:

- **Automatic dynamic** (the default, `dynamic=None`): compile static first. On a shape-related recompile, mark the dimensions that changed as dynamic.
- `torch._dynamo.mark_dynamic(x, 0, min=..., max=...)`: call it on the input *before* the compiled function. The dimension is dynamic from the first compile, and you get an error if the dimension gets specialized. `maybe_mark_dynamic` is the same without the error.
- `dynamic=True`: make every size dynamic from the start. The docs call it not recommended and error prone.
- `dynamic=False`: never dynamic. Every new shape causes a recompile.
- `torch.compiler.set_stance("eager_then_compile")`: run the first call eagerly. Dynamo then infers dynamism from the first two calls, instead of wasting a static compile.

Some sizes have no hint at all. `x.nonzero()` or `t.item()` produce numbers that depend on tensor data. For these numbers, Dynamo creates an **unbacked** symbol (written `u0`) with no concrete value. Dynamo cannot branch on an unbacked symbol at compile time. torch.compile graph breaks there. `fullgraph=True` and export raise `GuardOnDataDependentSymNode` instead (lesson 10 shows the message).

The paper lists the mitigations that PyTorch built:

- Avoid recomputing tensor properties that would need guards.
- Compute those properties lazily.
- Let users bound the range of a value.

**Predict:** You call the same `f` with sizes 4, 8, 3, 1, 0, in that order. How many compiled versions exist at the end?

*Answer:* **Four.**

- Size 4 compiles the static version 0/0.
- Size 8 triggers automatic dynamic, which gives 0/1 for sizes 2 to 4096.
- Size 3 uses 0/1.
- Size 1 needs a static size-1 version.
- Size 0 needs a static size-0 version.

Sizes 1 and 0 need their own versions because symbols exclude both 0 and 1.

If 0 and 1 really occur in production, the docs suggest `torch._dynamo.decorators.mark_unbacked`. It keeps a dimension symbolic without 0/1 specialization. The cost is that code cannot branch on that dimension.

> **key:** A dynamic dimension becomes a symbol with a size hint. A branch on the symbol takes one path and adds a guard. Sizes 0 and 1 stay static. Data-dependent sizes are unbacked, and code cannot branch on them. By default you get one static compile, then one dynamic compile when a size changes.

**Quiz:** A server calls a compiled model with batch sizes 1 to 64. Which setup avoids most recompiles without making every dimension dynamic?
A. dynamic=True on torch.compile
B. torch._dynamo.mark_dynamic(x, 0, min=2, max=64) on the first input, plus accepting one static compile for batch 1
C. dynamic=False
D. Raising recompile_limit to 64

*Answer:* B. torch._dynamo.mark_dynamic(x, 0, min=2, max=64) on the first input, plus accepting one static compile for batch 1. Marking only the batch dimension avoids the wasted static first compile. It also keeps the other dimensions static. Batch 1 gets 0/1 specialization either way. dynamic=True makes everything symbolic, and the docs warn that this can be slower and buggier. Raising the limit only pays for 64 compiles.

**Quiz:** Why does a dynamic-shape version compiled at size 8 not serve size 1?
A. Size 1 tensors cannot be compiled
B. Its size hint is 8, so it only serves multiples of 8
C. Size 1 changes the dtype
D. Symbols are assumed to be at least 2 (0/1 specialization), so its guard requires size >= 2

*Answer:* D. Symbols are assumed to be at least 2 (0/1 specialization), so its guard requires size >= 2. Dynamo excludes 0 and 1 from symbolic ranges on purpose. Dynamo can then answer is-it-0-or-1 questions statically. The cost is that sizes 0 and 1 get their own static versions.

## Lesson 7: AOTAutograd: functional graphs, decompositions and backward

Dynamo hands over a forward graph made of Python-level torch calls. The graph can contain in-place ops, and it has no backward pass. Training needs gradients. Autograd, PyTorch's automatic differentiation engine, replays the forward ops in reverse. The tensors that the forward pass saves for autograd decide memory use. Code generators also want a small, clean set of operators.

**AOTAutograd** (ahead-of-time autograd) sits between Dynamo and the backend. The PyTorch 2 paper lists its three jobs:

1. Run PyTorch's eager autograd engine on fake tensors to record a **joint graph** that contains forward and backward.
2. Make the graph **purely functional** (no mutation) and **decompose** big operators into a smaller set.
3. **Partition** the joint graph into separate forward and backward graphs, and choose what the forward saves for the backward.

A small example shows all three jobs. It has an in-place add and SiLU (x times sigmoid of x):

```
def f(x, w):
    h = x @ w
    h.add_(1.0)            # in-place mutation
    return F.silu(h).sum()
```

With `TORCH_LOGS="graph_code,aot_graphs"`, Dynamo's graph still contains `h.add_(1.0)` and `torch.nn.functional.silu(h)`. The forward graph from AOTAutograd is different:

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
*A real AOTAutograd forward graph (comments and stride annotations trimmed). The ops are now ATen operators: torch.ops.aten.*.*

**Functionalization**: `h.add_(1.0)` became `aten.add.Tensor(mm, 1.0)`. The graph now creates a new tensor instead of an in-place write. A functional graph has no aliasing (two names for the same memory), so every later pass can reorder and fuse freely. Mutations of *graph inputs* that the program really needs still happen: AOTAutograd re-applies them at the end.

**Decomposition**: `silu` became `neg`, `exp`, `add`, `div`. That sequence is $x / (1 + e^{-x})$, which equals $x \cdot \sigma(x)$. Decompositions are Python functions that rewrite one operator in terms of others. The paper's example is `log2(x) = log(x) * (1 / ln 2)`. The paper counted 191 decompositions (387 with overloads) that TorchInductor uses.

Decompositions target defined operator sets. PyTorch's IR docs describe two:

- **Core ATen IR**: a subset of ATen operators (ATen is PyTorch's C++ tensor library). You can compose the other operators from this subset. It is fully functional, with no in-place or `_out` variants. The docs' table lists 193 entries, counting overloads.
- **Prims IR**: a lower level (123 entries in the table). Prims IR makes type promotion and broadcasting explicit through `prims.convert_element_type` and `prims.broadcast_in_dim`.

A backend that implements Core ATen can run essentially any PyTorch model. The backend does not need the thousands of operators that eager PyTorch has.

**Animation: Partitioning the joint graph: what crosses to backward**
1. The joint graph: forward ops (blue) and backward ops in one graph, recorded by running autograd on fake tensors.
2. The partitioner cuts it in two. Only two tensors cross the cut: mm and permute(x). Everything else the backward needs is recomputed from them.
3. The real backward graph recomputes add(mm, 1.0) and sigmoid instead of saving add, exp or the SiLU output. Cheap pointwise work is redone so that fewer tensors stay alive between forward and backward.
4. It ends with mm(permute(x), grad), the weight gradient. x needs no gradient, so its output slot is None.

The partitioner is a **min-cut**. Among all ways to split the joint graph, it chooses the set of saved tensors that costs the fewest bytes. It also lets backends mark cheap ops for **rematerialization** (recomputation in backward). The Kernel fusion course (lesson 6) covered the idea. Here you can see it in a real graph. The forward returns `(sum_1, mm, permute)`: the loss plus exactly the two saved tensors.

A practical detail: data-dependent operations cannot run on fake tensors, because fake tensors have no data. The missing data is one more reason that Dynamo graph breaks on such operations before AOTAutograd sees the graph.

**Predict:** Eager autograd would save the input of SiLU to compute its gradient later. Which tensors did the compiled backward graph receive from forward, and what did it recompute?

*Answer:* The backward graph received `mm`, `permute` (x transposed, for the weight gradient) and `tangents_1` (the incoming gradient of the loss). From `mm`, it recomputed `add = mm + 1.0` and `sigmoid(add)`. Then it applied the derivative of SiLU, $\sigma(a)(1 + a(1 - \sigma(a)))$, as `mul`, `sub`, `mul`, `add`, `mul`. The recompute costs a few elementwise ops. Inductor fuses these ops into one backward kernel anyway.

> **key:** AOTAutograd turns the forward graph from Dynamo into clean forward and backward graphs of functional Core ATen ops. The graphs have no mutation, and AOTAutograd decomposes big ops. A min-cut decides which activations (intermediate tensors of the forward pass) to save and which to recompute.

**Quiz:** Why does AOTAutograd replace `h.add_(1.0)` with `add = aten.add(mm, 1.0)`?
A. In-place ops are slower on GPUs
B. Because autograd cannot differentiate in-place ops at all
C. A functional graph has no aliasing or mutation, so later passes can reorder, fuse and partition without alias analysis
D. To save memory

*Answer:* C. A functional graph has no aliasing or mutation, so later passes can reorder, fuse and partition without alias analysis. Mutation forces every pass to reason about which tensors share storage. Functionalization removes that problem. AOTAutograd applies the input mutations that matter once, at the end. Inductor can still reuse buffers during memory planning.

**Quiz:** A new accelerator vendor wants torch.compile support with the least work. Which operator set should their backend implement?
A. Core ATen IR, letting decompositions rewrite everything else
B. Every operator in eager PyTorch, including in-place and out variants
C. Only Python-level torch functions like torch.nn.functional.silu
D. CUDA kernels

*Answer:* A. Core ATen IR, letting decompositions rewrite everything else. PyTorch designed Core ATen as the functional interface for backends. Decompositions reduce other operators to Core ATen. Prims IR is an even smaller option at a lower level, with explicit broadcasting and type promotion.

## Lesson 8: TorchInductor: loop-level IR, scheduling and code generation

TorchInductor is the default backend of torch.compile. It turns the ATen graph into code in three phases (PyTorch 2 paper, section 4):

1. **Lowering** into its own loop-level IR.
2. **Scheduling**: fusion, kernel order and memory planning.
3. **Code generation**: Triton for GPUs, and C++ with OpenMP for CPUs, plus a wrapper that calls the kernels. OpenMP is a set of compiler directives that split loops across CPU threads.

Lowering translates each ATen op into IR nodes. The paper counted lowerings for 433 operators (1605 with overloads). An operator without a lowering becomes a **fallback kernel** that calls the original PyTorch implementation.

The IR is **define-by-run**: the body of each loop is ordinary Python. A `Pointwise` node describes an elementwise op, such as add or relu. The node stores an `inner_fn(index)` that says how to compute one element. `inner_fn` calls primitive operations in the `ops` namespace: `ops.load`, `ops.store`, `ops.reduction`, math ops, masking and random numbers. There were 54 primitives at the time of the paper.

The key idea is that `ops` is **virtualized**: Inductor can point it at different implementations. Point `ops` at an analysis handler, and a call to `inner_fn` records which buffers and indices it reads. Point `ops` at a code printer, and the same call writes Triton or C++. Here is the real loop body that Inductor logged for `torch.relu(x * w + b)` on shapes (4, 8), (8,), (8,):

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
*Real TORCH_LOGS="ir_pre_fusion" output (comments added). Indices are SymPy (a Python symbolic math library) expressions. The kernel reads x at 8*p0 + p1, and w and b at p1, which is broadcasting.*

This loop body is already one node *before* fusion. When one pointwise op feeds another, lowering calls the producer's `inner_fn` inside the consumer's `inner_fn`. So chains of pointwise ops collapse during lowering. The scheduler's fusion handles the harder cases, such as reductions.

For example, `torch.softmax(x, -1)` on a 4 x 8 input lowered to four nodes:

- a max reduction (buf0)
- subtract and exp (buf1)
- a sum reduction (buf2)
- a divide (buf3)

After fusion, the log showed one `OuterLoopFusedSchedulerNode(SchedulerNode, SchedulerNode, SchedulerNode, SchedulerNode)` and one C++ kernel, `cpp_fused__softmax_0`. The Kernel fusion course (lesson 6) explains how the scheduler scores fusions and checks that they are legal.

**Animation: Softmax: buffers before and after scheduling**
1. Before fusion: four scheduler nodes, each writing its own buffer. As four kernels, the 4x8 exp buffer would be written and read back.
2. After fusion: one kernel per row computes max, exp, sum and divide. The wrapper allocates buf0, buf2 and buf3 only: buf1 lives inside the kernel and is never allocated.

**Code generation.** For GPUs, Inductor writes Triton. The paper's example for `log2` is a pointwise kernel over blocks of `XBLOCK` elements. The kernel has these parts:

- `xindex = xoffset + tl.arange(0, XBLOCK)`
- a mask for the partial block at the end
- `tl.load` and `tl.log`
- a multiply by 1.4426950408889634 (1/ln 2)
- `tl.store`

Small reductions become **persistent reductions**, which keep a whole row in registers. Large reductions loop with an accumulator. Matmuls and convolutions come from templates of handwritten Triton, which Inductor fills in with the Jinja templating library.

For CPUs, Inductor writes C++ with OpenMP. The vectorized variant maps math to the `at::vec::Vectorized` class of PyTorch. The kernel generated on a laptop CPU for the GELU chain shows both:

- `#pragma omp parallel num_threads(2)`
- an outer `#pragma omp for` loop over rows
- an inner loop that steps 4 floats at a time, with `at::vec::Vectorized<float>::loadu(...)` and `tmp16.tanh()`

**Animation: The generated wrapper: call() for relu(x * w + b)**
1. The wrapper is generated Python (a C++ wrapper also exists, with lower overhead). It unpacks inputs and clears the list so inputs can be freed early.
2. It checks sizes and strides match what the kernel was specialized for: (4, 8) with strides (8, 1), and two vectors of 8.
3. Memory planning: exactly one output buffer is allocated. No intermediate for x * w or for the add exists anywhere.
4. One launch of the fused C++ kernel named after the ops it absorbed: add, mul, relu.
5. Inputs are released as soon as they are dead and the output is returned. This file is cached on disk and reused by later runs.

> **key:** Inductor combines these parts:
> 
> - Lowering into a define-by-run loop IR (inner functions over symbolic indices).
> - A scheduler that fuses and plans memory.
> - Code generators for Triton and C++/OpenMP.
> - A generated wrapper that joins everything together: it allocates buffers and launches kernels.

> **tip:** To read what Inductor produced, run with `TORCH_LOGS="output_code"`. It prints the whole generated module (kernels and wrapper) and the path of the cached file. Count the kernel calls in `call()` to see how many kernels a graph became.

**Quiz:** Why does TorchInductor make its loop IR 'define-by-run' Python functions over an `ops` namespace?
A. Because Python is faster than C++ for code generation
B. Inductor can analyze the same inner function (record memory accesses) or print it as Triton or C++, only by swapping what `ops` points to
C. To let users edit the generated kernels by hand
D. Because Triton requires Python input

*Answer:* B. Inductor can analyze the same inner function (record memory accesses) or print it as Triton or C++, only by swapping what `ops` points to. Virtualized ops let one representation serve many purposes. Analysis, dependency tracking and every code generator reuse the same lowering code. So adding a new operator stays cheap.

**Quiz:** In the softmax example, which buffer disappears after fusion and why?
A. buf0, the row max, because the kernel recomputes maxima
B. buf3, the output, because the kernel computes softmax in place
C. None: fusion only reduces kernel launches, never buffers
D. buf1, the exp values, because the fused kernel keeps them on chip within one row

*Answer:* D. buf1, the exp values, because the fused kernel keeps them on chip within one row. Only the sum and the divide used buf1, and they are now in the same kernel. The wrapper still allocates the small row statistics buf0 and buf2, and buf3 is the output.

## Lesson 9: Compile modes, caches and paying for compile time

`torch.compile` takes a `mode` string. The API docs list four modes:

- **default**: a balance between performance and overhead.
- **reduce-overhead**: uses CUDA Graphs to cut Python and launch overhead, which is useful for small batches. The docs warn that this mode can use more memory, because it caches the workspace memory that each invocation needs.
- **max-autotune**: uses Triton or template-based matmuls on supported devices and Triton-based convolutions on GPU. It enables CUDA Graphs by default on GPU.
- **max-autotune-no-cudagraphs**: max-autotune without CUDA Graphs.

`torch._inductor.list_mode_options()` prints the exact settings that each mode turns on.

Two other courses cover the machinery behind these modes. **CUDA Graphs** record a sequence of kernel launches once, then replay the sequence with one call. The course "CPU and GPU co-scheduling: streams, pinned memory and overlap" teaches CUDA Graphs. The PyTorch 2 paper adds that Inductor only uses CUDA Graphs when safety requirements are met. Inductor disables them in some cases, for example with dynamic shapes or non-CUDA tensors. Current releases instead record one graph per distinct shape, which costs memory.

max-autotune searches over tile sizes and kernel templates. The course "Kernel autotuning and configuration search" covers that search.

Now the cost side. The first compiled call in lesson 1 took 4.14 s. When we ran the same script again, the first compiled call took 0.66 to 0.89 s. The local on-disk caches of the compiler explain the difference. PyTorch's caching tutorial lists them:

- **FXGraphCache** (graph-based IR components used in compilation)
- **AOTAutogradCache** (joint graph artifacts)
- the Triton cache

All three caches live in `TORCHINDUCTOR_CACHE_DIR`, which defaults to a folder like `/tmp/torchinductor_myusername`. We pointed it at a scratch folder. After one run, the folder held generated `.py` and compiled `.so` files plus `fxgraph` and `aotautograd` subfolders.

A warm cache does not make the first call free: the remaining 0.66 s is work that the caches did not skip. Caching does not change steady-state speed.

Two more tools cut compile time.

**Regional compilation**: most models repeat one block (such as a transformer layer) many times. PyTorch's recipe compiles that block instead of the whole model, for example with `torch.compile(Layer())` inside the `ModuleList`. Dynamo and Inductor then compile one small graph and reuse it for every copy of the layer. They do not inline all the copies into one huge graph.

**Mega-Cache**: the on-disk caches above are local to one machine. `torch.compiler.save_cache_artifacts()` returns the compiled artifacts in a portable form. `torch.compiler.load_cache_artifacts()` fills the caches on another machine in advance. So the servers in a fleet do not each pay the cold compile.

**Animation: Total time vs number of calls: eager vs compiled**
1. Cold cache, measured on a laptop CPU: 4.14 s compile, 6.32 vs 2.15 ms per call. The lines cross at 4.14 s / 4.17 ms, about 993 calls.
2. Warm cache: the first call took 0.66 s and steady state was 5.35 vs 1.79 ms. Break-even falls to about 185 calls.
3. If compiled code were no faster per call (as with the GELU chain on this CPU, where it was slower), the lines never cross: compiling only costs. Drag K above E to see it.

The measured steady-state speedup was about 3x:

- 2.9x in the cold run (6.32 to 2.15 ms)
- 3.0x in the warm run (5.35 to 1.79 ms)

The byte model from lesson 1 predicted 5x: 671.1 MB of memory traffic eager vs 134.2 MB fused. A laptop CPU has large caches, and its memory system does not deliver its peak to every loop. On such a CPU, saved bytes are an upper bound on saved time, not a forecast.

**Predict:** Recall from lesson 1: the tanh-approximate GELU version of the chain ran at 9.51 ms eager and 23.57 ms compiled on the same machine. The compiled kernel moves fewer bytes. How can it be about 2.5x slower?

*Answer:* Fusion cuts bytes, so fusion only helps when bytes limit the loop. Here the generated loop computes tanh with PyTorch's vectorized `tanh()`, 4 floats at a time. On this CPU, that math cost more than the eager GELU kernel. So arithmetic, not memory, likely limited the fused loop. We did not profile further. The lesson: time both versions on the hardware that you deploy to.

> **key:** Compile time is a real cost: seconds per graph with a cold cache, and much less with a warm on-disk cache. Compiling wins when the number of calls times the saved time per call exceeds the compile time. Compiling wins only when the compiled code is actually faster per call.

**Quiz:** A notebook user compiles a model and runs it 30 times on a laptop CPU. Then they restart the kernel and do the same again. Which statement is most accurate?
A. The second session compiles faster thanks to the on-disk caches, but 30 calls may still not repay compiling
B. Both sessions pay the full cold compile time
C. The second session starts with zero compile cost
D. Compile time is the same, but kernels run faster the second time

*Answer:* A. The second session compiles faster thanks to the on-disk caches, but 30 calls may still not repay compiling. The FXGraphCache and AOTAutogradCache live on disk, so they survive restarts. They cut the compile (4.14 s to about 0.7 s in one run), but not to zero. With few calls, even a warm compile may cost more than it saves.

**Quiz:** When is mode="reduce-overhead" most likely to help?
A. Large-batch training where every kernel runs for milliseconds
B. CPU inference with dynamic shapes
C. Small-batch inference on a GPU where per-kernel launch and Python overhead dominate
D. Any model, since it only removes overhead and has no cost

*Answer:* C. Small-batch inference on a GPU where per-kernel launch and Python overhead dominate. The mode replays launches with CUDA Graphs, which matters when kernels are short. The mode costs extra memory. Inductor disables it in unsafe cases such as non-CUDA tensors. With dynamic shapes, current releases record one graph per distinct shape.

## Lesson 10: torch.export and AOTInductor: compiling ahead of time

torch.compile is a JIT. It needs Python at run time, compiles on the first call, and graph breaks when it must. Deployment often needs the opposite: one artifact, built ahead of time, that runs without Python. **torch.export** produces that graph.

`torch.export.export(module, example_args)` returns an **ExportedProgram**. Its docs list these invariants:

- **Sound**: it is a faithful representation of the original program.
- **Normalized**: no Python semantics are left, and submodules are inlined into one flat graph.
- It carries metadata such as stack traces.

By default, export traces the module in non-strict mode: it runs your Python with fake tensors. `strict=True` uses Dynamo, as torch.compile does. Either way, AOTAutograd lowers the result to ATen. Where torch.compile would graph break, export raises an error.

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
*Real output. Parameters become explicit inputs. The batch dimension is a symbol with range 1 to 1024, and a call outside that range fails.*

The output shows two details.

First, the graph keeps `aten.linear`. By default, an exported graph may contain non-functional or composite ops. `ep.run_decompositions()` lowers the graph to the Core ATen set. For this model, it printed `aten.permute` of the weight, followed by `aten.addmm(bias, x, permute)`.

Second, the dynamic dimension has a declared range. Export records the range as a **range constraint**, and the exported module checks it on every call. The 2000-row input failed this check.

Here `min=1` was allowed, unlike with automatic dynamic. You declared the range, so export does not specialize size 1 as a static case.

What about data-dependent branches? Calling `export` on the module with `if x.sum() > 0:` failed with `GuardOnDataDependentSymNode : Could not guard on data-dependent expression Eq(u0, 1)`. Here `u0` is the unbacked symbol from lesson 6: the value of the condition, which has no hint. The fix is to put the branch in the graph with **torch.cond**:

```
return torch.cond(x.sum() > 0, lambda x: x * 2, lambda x: x - 1, (x,))
```

That version exported cleanly. Its graph holds `torch.ops.higher_order.cond(gt, true_graph_0, false_graph_0, (x,))`, with both branches as subgraphs. On `-torch.ones(3)`, it returned `tensor([-2., -2., -2.])`.

**Animation: From nn.Module to a deployable artifact**
1. Export traces the whole module with example inputs and declared dynamic dimensions.
2. Untraceable code (data-dependent branches, unsupported Python) is an error to fix, not a break: the artifact must be one complete graph.
3. The ExportedProgram is a full ATen-level graph with parameters as inputs and range constraints. It can be saved, loaded and run elsewhere.
4. From there: decompose to Core ATen for backends that want a small op set, or compile with AOTInductor into a self-contained package.

**AOTInductor** is TorchInductor run ahead of time on an ExportedProgram. Its docs describe the output as shared libraries and other artifacts for deployment in non-Python environments, packaged in the PT2 archive format. In one run on a laptop CPU, `torch._inductor.aoti_compile_and_package(ep, package_path=...)` took 4.2 s and wrote a 350,791-byte `m.pt2`. The archive listing showed the parts:

- a `wrapper.cpp` (43,465 bytes)
- a `kernel.cpp` (7,529 bytes)
- the compiled `wrapper.so` (296,976 bytes)

`torch._inductor.aoti_load_package(path)` loaded the package, and the package ran a batch of 5 rows correctly. So the symbolic batch dimension survived into the compiled library. The docs also show how to load the same package from C++.

> **key:** - **torch.compile** is a JIT. It allows partial graphs and needs Python at run time.
> - **torch.export** works ahead of time. It gives one full sound graph or an error, with declared dynamic ranges.
> - **AOTInductor** compiles an ExportedProgram into a package that runs without the Python interpreter.

**Quiz:** Why does torch.export raise an error where torch.compile would graph break?
A. Export uses a weaker tracer than Dynamo
B. An exported artifact must run without Python, so no fallback exists for the untraceable part
C. Errors are faster than graph breaks
D. Export only supports inference

*Answer:* B. An exported artifact must run without Python, so no fallback exists for the untraceable part. A graph break works by handing control to CPython in the middle of a function. An artifact for a non-Python runtime has no CPython to receive control. So export must capture the whole program, with tools like torch.cond and declared Dims.

**Quiz:** An exported model declared `Dim("batch", min=1, max=1024)`. A production request arrives with batch 4096. What happens?
A. It runs correctly, since dynamic shapes are unbounded
B. It silently truncates to 1024 rows
C. It recompiles for 4096
D. The range check fails: the exported module raises a guard error for size > 1024

*Answer:* D. The range check fails: the exported module raises a guard error for size > 1024. The declared range is part of the contract of the program, and the module checks the range at call time. There is no JIT to recompile. If you expect larger batches, export again with a wider range.

## Lesson 11: JAX and XLA: tracing to a jaxpr, lowering to StableHLO

The JAX authors designed JAX around a compiler from the start. Its 2018 SysML paper has the title "Compiling machine learning programs via high-level tracing", and every `jax.jit` call goes through XLA. The PyTorch 2 paper explains the contrast. JAX's design grew upward from XLA, so JAX uses a simpler capture mechanism and expects programs to fit it. Programs must have no data-dependent Python control flow, and the code must be functionally pure.

JAX's ahead-of-time docs list what happens when you call a jitted function `f = jax.jit(F)`:

1. **Trace**: stage out a version of `F` specialized to the shapes and dtypes of the arguments, as a **jaxpr**.
2. **Lower** the jaxpr to **StableHLO**, the input language of XLA.
3. **Compile** the StableHLO into an optimized executable for the target device (CPU, GPU or TPU).
4. **Execute** the executable on the arguments.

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
*Real StableHLO for the same function that lessons 1 and 2 used. The types fix every shape: tensor<4x8xf32>.*

**Animation: The four stages of jax.jit**
1. Trace: run F on tracers holding shapes and dtypes; record a jaxpr. Python code such as print runs now, once, and never again.
2. Lower: translate the jaxpr into StableHLO, an MLIR-based, versioned op set with all shapes in its types.
3. Compile: XLA optimizes HLO (fusion, layouts, buffer assignment) and generates device code. Execute: run it on the real arrays.
4. Later calls with the same abstract signature skip all three stages through the cache. A new shape, dtype or static value misses and repeats them.

The cache key is the function plus the *abstract* signature of its arguments. A test that prints from inside the function makes the cache visible, because print runs only while JAX traces:

```
@jax.jit
def g(x):
    print("tracing g with", x)
    return jnp.sum(x * 2)
g(jnp.ones(4)); g(jnp.ones(4) * 3); g(jnp.ones(8)); g(jnp.ones(4, dtype=jnp.int32))
```

The test printed three lines: `JitTracer(float32[4])`, `JitTracer(float32[8])` and `JitTracer(int32[4])`. `g._cache_size()` was 3. New values with the same shape and dtype reused the compiled code. A new shape or a new dtype caused a new trace and a new compile. With `jax.config.update("jax_explain_cache_misses", True)`, JAX explains each miss, for example `different input types: at x, now f32[8] and before f32[4]`.

**Animation: Four calls to the jitted g**
1. First call: cache miss. JAX traces (the print fires with a JitTracer), lowers, compiles and runs.
2. Different values, same shape and dtype: cache hit. The print does not fire, because Python code inside g does not run at all.
3. New shape f32[8]: miss. Trace, lower and compile again. XLA programs are specialized to exact shapes.
4. New dtype int32: another miss. The cache now holds three executables; g._cache_size() returned 3.

Tracing also decides how control flow works. Inside a jitted function, `if x.sum() > 0:` raised `TracerBoolConversionError: Attempted boolean conversion of traced array with shape bool[]`. The tracer has no value to branch on.

JAX has no graph break to use as a fallback. Instead, JAX offers structured control flow that lives inside the program. For example, `jax.lax.cond(x.sum() > 0, lambda v: v * 2, lambda v: v - 1, x)` returned `[-2. -2. -2.]` for `-ones(3)`. For loops, JAX has `lax.while_loop`, `lax.fori_loop` and `lax.scan`.

The other escape is `static_argnums`. A static argument is a normal Python value during tracing, and it is part of the cache key. For example, a `for _ in range(n)` loop with static `n = 3` produced a jaxpr with three `sin` equations. JAX unrolled the loop at trace time, so each new `n` is a new compile.

**Predict:** Take the gradient of an 8-layer MLP (512 x 512 weights, batch 64) on a laptop CPU. Guess how the first call's time splits between tracing, lowering and compiling. Compare each part with one steady-state call.

*Answer:* The AOT API timed `trace`, `lower` and `compile` separately: **trace 17.9 ms, lower 4.7 ms, compile 27.3 ms**. The first execution took 18.0 ms. After that, each call took **2.40 ms**.

The jaxpr had 233 equations. The optimized HLO from XLA had 53 fusions and 23 dot (matmul) ops. The compile step alone cost about 11 steady-state calls. The whole first-call overhead (67.9 - 2.40 ms) cost about 27 steady-state calls. XLA is quick on a small CPU program, and big models on accelerators compile for much longer.

> **key:** `jax.jit` traces to a jaxpr (once per abstract signature), lowers to StableHLO and compiles with XLA. It caches the result by shapes, dtypes and static arguments. Python side effects happen only at trace time. Value-dependent branches must use `lax.cond` and similar functions.

**Quiz:** A jitted function contains `print(x.shape)` and `print(x)`. You call the function 100 times with inputs of the same shape. What do you see?
A. 100 shapes and 100 arrays
B. Nothing: XLA removes print
C. One shape and one tracer, printed only during the first (tracing) call
D. An error, because print is impure

*Answer:* C. One shape and one tracer, printed only during the first (tracing) call. Python statements run only while JAX traces. The first call prints the shape and a JitTracer object. Later calls hit the cache and execute compiled XLA code, and that code contains no print. To print runtime values, use jax.debug.print.

**Quiz:** A JAX training loop pads every batch to a fixed size, except the last batch of each epoch. What is the cost?
A. One extra trace and compile for the shape of the last batch (cached after the first epoch)
B. None: XLA handles any shape with one executable
C. A recompile on every step
D. JAX silently drops the last batch

*Answer:* A. One extra trace and compile for the shape of the last batch (cached after the first epoch). The cache uses shapes as its key. The odd-sized last batch misses once and compiles. JAX then caches it for later epochs. That cost is usually acceptable. But shapes that vary on every step would cause constant recompiles.

## Lesson 12: Inside XLA: HLO passes, fusion and the static-shape bargain

XLA's architecture page describes the pipeline after StableHLO arrives:

1. **Target-independent passes** run on the graph. One example is CSE (common subexpression elimination: compute a repeated expression once). Others are target-independent fusion and buffer analysis to allocate run-time memory. At this stage, XLA converts StableHLO to its internal **HLO** (high level operations).
2. **Backend passes** use knowledge of the target. For example, the GPU backend performs fusions suited to the GPU programming model. The backend may also pattern-match ops into optimized library calls.
3. **Code generation**: the CPU and GPU backends emit LLVM IR, and LLVM produces native code. For NVIDIA GPUs, LLVM uses its NVPTX backend.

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
*Real optimized HLO (XLA CPU). The whole function is one loop fusion. {1,0} is the layout: row major.*

How to read HLO: each line is `%name = shape{layout} opcode(operands)`. The `{1,0}` is the **layout**: the order of the dimensions in memory, from minor to major. `{1,0}` is row major, and `{0,1}` is column major. HLO keeps the logical shape and the physical layout separate, so a pass can choose layouts.

The XLA:GPU architecture page names the key HLO passes on GPU:

- **SPMD partitioner** (SPMD: single program, multiple data): turns HLO with sharding annotations into a program for each device, with collectives. The page cites GSPMD. JAX now always uses Shardy, the MLIR-based successor of GSPMD. How to split models is the topic of the Distributed training course.
- **Layout assignment**: picks a layout for each op and inserts copies where layouts conflict. An example is NHWC for a convolution on Ampere. User transposes can become layout changes.
- **Fusion**: "XLA's single most important optimization". A fusion compiles to exactly one GPU kernel. The kernel never materializes its intermediates in HBM (high bandwidth memory, the main memory of the GPU). The Kernel fusion course explains why.
- **Buffer assignment and scheduling**: XLA knows the whole program, so it can "look into the future" to minimize intermediate memory.

For each instruction, XLA:GPU then picks one of three strategies:

- Call a library (cuBLAS, cuDNN, NCCL). Libraries are fast, but they "often preclude complex fusion opportunities".
- Generate LLVM IR directly (reductions, transposes).
- For fusions that include a matmul or softmax, emit **Triton IR**. Triton then generates the kernel with chosen tile sizes.

Backends do differ. On a CPU backend, `jax.nn.softmax` on a 4 x 8 input compiled to **four** `kLoop` fusions. The fusions were a max reduce, subtract-exp, a sum reduce and a divide. TorchInductor's CPU backend made **one** kernel for the same softmax (lesson 8). Neither result tells you what a GPU backend does. Read the optimized HLO or the generated code for your target.

**Predict:** XLA compiles `f(x) = sin(x) * 2.0 + sin(x) * 2.0 + 0.0`. What does the optimized HLO compute? Second question: for `x = -0.0`, eager `x + 0.0` gives `0.0`. What does `jax.jit(lambda v: v + 0.0)` return for `-0.0`?

*Answer:* The optimized HLO was a single fusion that computes `multiply(add(sin, sin), 2)`. Three rewrites made it:

- **CSE** merged the two `sin(x)`.
- The algebraic simplifier rewrote `A*C + B*C` as `(A+B)*C`.
- The `+ 0.0` vanished.

Both simplifier rules are in XLA's `algebraic_simplifier.cc`, as the comments `A*C + B*C => (A+B)*C` and `A + 0 => A`.

The last rule is not exact in IEEE floats: `-0.0 + 0.0` is `+0.0`. The jitted version returned **-0.** but eager returned **0.** Compilers make such trades for speed. Tiny differences from reassociation and simplification are normal. They are the reason we compare compiled and eager results with tolerances.

Now we come to the bargain behind all of this. XLA's GPU docs describe StableHLO as a set of about 100 **statically shaped** instructions. XLA's architecture page also lists an objective: specialize known shapes for aggressive constant propagation. Every new input shape means a new compile. So programs with variable sizes usually **pad** inputs up to a few fixed **buckets**. Buckets give fewer compiles, but the padding wastes work.

A script counted both costs for sequence lengths spread evenly from 1 to 512:

**Animation: Bucketing lengths 1 to 512 (uniform): compiles vs wasted work**
1. Number of distinct shapes, so compiles: 512 exact, 10 for powers of two (1, 2, 4, ..., 512), 8 for multiples of 64, 4 for multiples of 128.
2. Percent of computed positions that are padding: 0, 24.9, 10.9 and 19.8. Multiples of 64 here give fewer compiles than powers of two and less than half their waste.

The StableHLO format can still carry unknown sizes, even though XLA compiles only fixed ones. The StableHLO spec allows dynamic dimensions in types like `tensor<?x2xf64>`, and `jax.export` can export with symbolic shapes. An export of `sum(tanh(x), axis=1)` with shape `(b, 8)` gave `func.func public @main(%arg0: tensor<?x8xf32>)`. The deserialized export ran on 3 and 5 rows.

But JAX's shape polymorphism docs are explicit: JAX still recompiles such functions on demand for each concrete input shape. The export saves only the tracing and lowering work. Compare TorchInductor (lesson 6), which generates one kernel that loops over a symbolic size.

> **key:** XLA optimizes HLO with knowledge of the whole program. Its passes include CSE, algebraic simplification, layout assignment, fusion (one kernel per fusion) and buffer assignment. Then XLA generates code through library calls, LLVM or Triton. XLA specializes its executables to exact shapes, so programs handle variable sizes by padding to buckets.

**Quiz:** A JAX service gets request lengths spread evenly over 1 to 512. By the numbers above, which bucketing gives the fewest compiles and wastes under 15 percent of compute?
A. Exact shapes
B. Multiples of 64
C. Powers of two
D. Multiples of 128

*Answer:* B. Multiples of 64. Multiples of 64 need 8 compiles with 10.9 percent padding. Powers of two need 10 compiles and waste 24.9 percent, because the large buckets are far apart. Multiples of 128 waste 19.8 percent. Exact shapes need 512 compiles.

**Quiz:** Why might XLA:GPU generate a Triton kernel for a matmul followed by elementwise ops, instead of a call to cuBLAS?
A. cuBLAS cannot multiply matrices of that size
B. Triton kernels are always faster than cuBLAS
C. cuBLAS does not support bfloat16
D. When XLA generates the matmul itself, it can fuse the elementwise epilogue into the same kernel, which a library call often precludes

*Answer:* D. When XLA generates the matmul itself, it can fuse the elementwise epilogue into the same kernel, which a library call often precludes. XLA's docs note that libraries are fast and verified, but often preclude complex fusion. When XLA owns the code of the matmul, it can fuse converts, scaling and other ops around the matmul. The docs give an example: an int8 convert, dot, multiply and negate in one Triton fusion.

## Lesson 13: MLIR: one infrastructure for many levels of IR

Count the IRs so far: FX graphs, ATen, Inductor's loop IR, jaxprs, StableHLO, HLO, Triton's IRs and LLVM IR. Before MLIR, each compiler built its own IR infrastructure from nothing: data structures, parsers, printers, pass managers and verifiers. The MLIR paper (Lattner and colleagues, 2020) starts from that cost. Its Figure 1 shows one TensorFlow model that passes through several separate systems, each with its own IR. Examples are the TensorFlow graph, XLA HLO and TensorFlow Lite.

**MLIR** (Multi-Level Intermediate Representation) is reusable infrastructure for building such IRs. MLIR does not fix one level of abstraction. It does three things:

- It standardizes SSA-based IR data structures.
- It gives a declarative way to define **dialects**.
- It provides common infrastructure (parsing, printing, verification, passes) that every dialect gets at no extra cost.

The core concepts come from the paper and the MLIR language reference:

- **Operation (op)**: the unit of everything. An op name has the form `dialect.opname`, such as `stablehlo.add` or `func.return`. An op takes operands and produces results.
- **SSA values**: each value (`%0`, `%arg1`) has exactly one definition and has a type such as `tensor<4x8xf32>`. **SSA** (static single assignment) is the same form that LLVM uses. The course Compilers and optimization levels (-O2, LTO, inlining) explains SSA.
- **Attributes**: compile-time constant data on an op, such as `dims = [1]` or the value of a constant.

- **Regions and blocks**: an op can hold regions. A region holds blocks. A block holds a list of ops that ends in a terminator. LLVM uses phi nodes to merge values that arrive from different predecessor blocks. A phi node picks a value by where control came from. MLIR blocks take **block arguments** instead.

  This nesting lets a loop or a function body stay a structured unit.
- **Dialect**: a namespace of ops, types and attributes. `stablehlo`, `linalg`, `scf`, `arith`, `func` and `llvm` are all dialects. One module can mix several dialects.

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
*StableHLO that JAX printed for `sin(x) * 2.0 + sin(x) * 2.0 + 0.0`. `module` and `func.func` are ops with regions. The `stablehlo.*` ops live in their body block.*

StableHLO is an MLIR dialect, so generic MLIR passes run on it unchanged. jaxlib ships the Python bindings of MLIR. We used them to parse the module above. Then we ran two upstream passes: first `PassManager.parse("builtin.module(cse)")`, then `canonicalize`. After CSE, the second `stablehlo.sine` and its multiply had disappeared. The add became `stablehlo.add %2, %2`. One generic pass, written once for every dialect, deduplicated StableHLO ops.

The add of `0.0` survived canonicalization, because `x + 0.0` is not an identity for `x = -0.0`. XLA's own HLO simplifier removed the add (lesson 12). Different layers have different rules about which rewrites they allow.

**Animation: Progressive lowering through MLIR dialects (simplified)**
1. Start high: whole-tensor ops with exact shapes. Graph-level rewrites (CSE, simplification) are easy here, because an add is still an add of tensors.
2. StableHLO ships a stablehlo-legalize-to-linalg pass. Linalg ops describe loops over tensors in a structured way, which is where tiling and tile-and-fuse transformations run.
3. Linalg's docs list lowering to loops (affine, generic and parallel) or to library calls. Once loops are explicit, the high-level meaning is gone, so the paper says structure should be dropped only when no longer needed.
4. Finally the llvm dialect maps one to one onto LLVM IR, and LLVM generates machine code. Each step is a small pass between dialects that can coexist in one module.

**Progressive lowering** is the design principle in that figure. The idea: lower in small steps across many levels, instead of a few rigid jumps. The paper argues that a compiler should keep high-level semantics as long as they are useful. The reason: raising them back from low-level code is fragile. The paper also sorts passes into four roles: optimizing transformations, enabling transformations, lowering and cleanup.

Here is where MLIR shows up in the stack of this course:

- StableHLO is an MLIR dialect. Its compatibility doc promises 5 years of backward and 2 years of forward compatibility for serialized artifacts.
- Triton's compiler uses MLIR as its base. The Triton kernels course, lesson 8, covers its ttir and ttgir stages.
- XLA:GPU feeds fusions to Triton as TritonIR, "an MLIR dialect".
- The PyTorch 2 paper also names IREE among the compilers built in the MLIR ecosystem. The paper calls IREE part of OpenXLA. IREE has since joined the LF AI & Data Foundation.

> **key:** MLIR is not one IR but a kit for building IRs. The kit has ops, SSA values, attributes, regions and blocks, grouped into dialects, plus shared passes and tooling. ML compilers use MLIR to lower progressively from tensor graphs to loops to LLVM. Along the way, they mix dialects in one module.

**Quiz:** Why could MLIR's generic CSE pass remove a duplicated `stablehlo.sine` without knowing anything about StableHLO?
A. Because ops describe their memory side effects through a generic interface, and CSE removes duplicates of any side-effect-free op with identical operands and attributes
B. Because StableHLO is hard-coded into MLIR's core
C. Because CSE converts the module to LLVM IR first
D. It could not; XLA did it

*Answer:* A. Because ops describe their memory side effects through a generic interface, and CSE removes duplicates of any side-effect-free op with identical operands and attributes. MLIR's docs say that the cse pass relies on the Memory SideEffect interface to decide when elimination is safe. Take a side-effect-free op with the same name, operands and attributes as an earlier op. CSE can replace that op with the earlier result, whatever its dialect.

**Quiz:** A compiler lowers a matmul to explicit nested loops early. Then the compiler wants to tile the matmul for the cache. What does the MLIR paper's 'maintain higher-level semantics' principle predict?
A. Tiling is easier on explicit loops
B. Lowering order does not matter
C. Tiling is harder: the compiler must re-derive the matmul from loops, which is fragile, so tile at the linalg level before lowering
D. MLIR cannot tile matmuls

*Answer:* C. Tiling is harder: the compiler must re-derive the matmul from loops, which is fragile, so tile at the linalg level before lowering. Once an operation becomes generic loops, recognizing it again is fragile. Progressive lowering keeps structured ops (such as linalg) until the transformations that need that structure, like tiling and fusion, have run.

## Lesson 14: Debugging compiled models: a field guide

Compiled models fail in four typical ways:

- They are slow because of **graph breaks**.
- They are slow because of **recompiles**.
- They **crash or miscompile** inside one stage of the stack.
- Their **numbers differ** from eager.

Each failure has a standard tool. You have already seen all of these tools in this course. Start every investigation the way PyTorch's troubleshooting guide recommends: first get an overview, then look at the details.

**1. The overview.** Run with `TORCH_TRACE=/tmp/tracedir`. Then run `pip install tlparse` and `tlparse /tmp/tracedir`. For large models, the troubleshooting docs suggest that you start with tlparse. tlparse renders a report of every graph, graph break, recompile and compile time. `TORCH_LOGS` gives the same information as text.

**2. Graph breaks.** Use `TORCH_LOGS="graph_breaks"` or `torch._dynamo.explain(fn)(*args)`, which reports the graph count, the break count and the reasons. `fullgraph=True` makes every break an error. Each break message links to an explanation page, such as the `gb0170` page for data-dependent branching.

**3. Recompiles.** `TORCH_LOGS="recompiles"` names the failed guard. `TORCH_LOGS="guards"` shows which values the guards pin. `torch.compiler.set_stance("fail_on_recompile")` makes any recompile an error in steady state. The `dynamic` controls from lesson 6 fix recompiles that shapes cause.

**Animation: Bisecting a failure with the backend= option**
1. backend="eager" runs only Dynamo: capture, then execute the FX graph with ordinary PyTorch ops. If this fails or gives wrong answers, the problem is in capture.
2. If eager passes, aot_eager adds AOTAutograd, which builds the backward graph. A failure here points at autograd tracing or functionalization.
3. aot_eager_decomp_partition also applies decompositions and the partitioner, still running ATen ops eagerly.
4. Only if all of those pass is Inductor's code generation at fault. Then try its modes (default, reduce-overhead, max-autotune) and dynamic shapes on or off to narrow it down.

**4. Wrong numbers.** First decide whether the numbers are wrong or only rounded differently. Compiled code reassociates, fuses away intermediate roundings and simplifies (see the `-0.0` in lesson 12). So compare compiled and eager against a higher-precision reference with tolerances, not bit for bit. The lab in the Kernel fusion course shows `emulate_precision_casts`, an Inductor option to match the low-precision rounding of eager. The course Deterministic inference: bitwise equivalence and reproducibility covers bitwise equality.

**5. Slow but correct.** Read the generated code (`TORCH_LOGS="output_code"`) and count kernels. Then profile (see GPU profiling and speed-of-light analysis with Nsight). Check that the run amortizes the compile time (lesson 9).

JAX has matching tools:

- `jax.make_jaxpr(f)(*args)` shows what JAX traced.
- `jax.jit(f).lower(*args).as_text()` shows the StableHLO. `.compile().as_text()` shows the optimized HLO with its fusions.
- `jax.config.update("jax_explain_cache_misses", True)` explains why a call retraced.
- `XLA_FLAGS=--xla_dump_to=DIR` dumps HLO modules. In one run, the dump had files for each module, such as `before_optimizations.txt`, `cpu_after_optimizations.txt`, a buffer assignment and a memory usage report.

How to choose a path:

- **torch.compile**: you want speed in a PyTorch training or serving loop and can tolerate warm-up. Partial graphs are fine.
- **torch.export plus AOTInductor**: you need an artifact that runs without Python. Or you need a guarantee of one complete graph with declared dynamic ranges.
- **JAX with XLA**: your code is already pure and shape-static, or you need XLA backends such as TPUs. Expect per-shape compiles and design around them.

> **key:** Debug from coarse to fine. Start with tlparse for the overview. Then check graph breaks, then recompiles. Then bisect the stages with backend="eager", "aot_eager", "aot_eager_decomp_partition" and "inductor". Judge numbers against a high-precision reference, never by bitwise equality with eager.

**Quiz:** A model gives wrong outputs under torch.compile. With backend="eager" and backend="aot_eager" the outputs are correct. With aot_eager_decomp_partition they are wrong. Where is the bug most likely?
A. In TorchDynamo's bytecode capture
B. In a decomposition or the partitioner
C. In Inductor's Triton code generation
D. In the model's own Python code

*Answer:* B. In a decomposition or the partitioner. Each backend adds one stage. eager (capture) and aot_eager (plus AOTAutograd) pass. So the first failing stage is the one that adds decompositions and partitioning. Inductor never ran in that configuration, so Inductor cannot be the cause.

**Quiz:** A run resumes from a step-500 checkpoint. Within a few steps it becomes slow, and TORCH_LOGS="recompiles" shows `0/7: self.step == 507`. What is the best fix?
A. Raise recompile_limit to 10,000
B. Set fullgraph=True
C. Switch to mode="max-autotune"
D. Stop specialization of the module's int attribute (keep the counter in a tensor or enable allow_unspec_int_on_nn_module)

*Answer:* D. Stop specialization of the module's int attribute (keep the counter in a tensor or enable allow_unspec_int_on_nn_module). The guard pins an int attribute that changes every step. So each step recompiles until the limit pushes forward to eager. If you make the value dynamic or a tensor, the guard goes away. A higher limit only pays for more compiles.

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
