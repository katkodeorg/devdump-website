# Garbage collection: tracing, generational and concurrent collectors

How runtimes free memory for you: reference counting, mark-sweep, copying and compaction, generations and write barriers, then concurrent collectors in Go, CPython, G1 and ZGC.

Concurrency and memory · Core · 15 lessons · about 185 minutes · https://devdump.katkode.com/courses/garbage-collection

Why it matters: Most code runs on a garbage-collected runtime; pause times and memory overhead come from collector design.

Prerequisites: [Stack vs heap, virtual memory, paging and TLB](https://devdump.katkode.com/courses/stack-heap-virtual-memory.md)

## What you will learn

- Explain reachability from roots, and why a GC cannot free memory the program still references
- Trace reference counting, CPython's cycle detector, mark-sweep, Cheney copying and sliding compaction on a small heap
- Compute GC cost per allocated byte from heap headroom, and Go's heap target from GOGC
- Explain the generational hypothesis and how write barriers and card tables track old-to-young pointers
- Explain the tri-color invariant and how insertion, deletion and Go's hybrid barrier keep concurrent marking safe
- Describe how G1, ZGC and Go's collector trade pause time, throughput and memory, and read their GC logs
- Diagnose a GC problem as a leak, too little headroom, too much allocation or long pauses, and pick a fix

## Lesson 1: Garbage is whatever no root can reach

In C you call `free` yourself, as in the heap lesson of *Stack vs heap, virtual memory, paging and TLB*. Free too early and you get a use-after-free; forget and you leak. A **garbage collector** (GC) is the part of a language runtime that finds heap memory the program can no longer use and frees it for you. Java, Go, Python, JavaScript and C# all have one.

How can a runtime know what you can no longer use? It cannot read your mind, but it can read your pointers.

A tiny example. A program has one local variable `x` on its stack and one global variable `g`. The heap holds seven objects, A to G:

- `x` points to A, and `g` points to D.
- A points to B and C. C points to E. D points to C.
- F and G point to each other, and nothing else points to them.

The program can only touch an object by following pointers, starting from a variable it holds. From `x` and `g` it can reach A, B, C, D and E. No chain of pointers leads to F or G, so the program can never read them again. They are **garbage**, even though each one is still pointed to (by the other).

**Animation: Seven objects, two roots: who can the program still reach?**
1. The heap as a graph: objects are nodes, pointer fields are edges. `x` and `g` are the variables the program holds directly.
2. The roots are `x` and `g`: pointers the program can use without first going through another heap object.
3. Follow every pointer from the roots: A, B, C, D and E are reachable. These must be kept.
4. F and G point at each other, but no path from a root reaches them. They are garbage, a cycle the program can never touch again.
5. Now the program runs `x = nil`. A loses its only incoming pointer, so A and B become garbage too. C survives because D still points to it.

The vocabulary every GC paper uses:

- **Roots**: pointers the program can use directly. Local variables and temporaries in each thread's stack frames and CPU registers, global variables, and references held inside the runtime itself.
- **Reachable**: an object is reachable if some chain of pointers leads to it from a root.
- **Mutator**: the GC literature's name for your program, because from the collector's point of view all it does is mutate the object graph. The **collector** is the GC.

Reachable is not the same as **live**, meaning the program will actually use the object again. Liveness depends on the program's future, which cannot be computed in general, so collectors use reachability as a safe stand-in: every live object is reachable, but a reachable object may never be used again.

That gap is where leaks in garbage-collected languages come from. A global map used as a cache that only ever grows, a listener list nobody removes from, a debug log of every request: all reachable, so the collector must keep all of it.

> **warn:** "Garbage collection means no memory leaks" is false. A GC removes use-after-free and double free, and it frees anything unreachable. It cannot free memory you still point to. In a GC language a leak is a reference you forgot to drop.

The idea is as old as LISP. John McCarthy's 1960 paper describes a "reclamation cycle" for LISP's list cells. Nothing happens until the free-storage list runs out. Then the program finds every cell reachable from the base registers and marks it by flipping its sign bit, sweeps the whole list area putting every unmarked cell back on the free list, and resets the signs. The system had roughly 15,000 cells. McCarthy also noted that efficiency depends on not coming close to exhausting memory with reachable lists, a point lesson 7 turns into a formula.

Every collector in this course belongs to one of two families (Paul Wilson's survey *Uniprocessor Garbage Collection Techniques* uses the same split):

1. **Reference counting**: each object counts the pointers to it and is freed when the count reaches zero. Lessons 2 and 3.
2. **Tracing**: start from the roots, follow pointers, and treat everything not reached as garbage. McCarthy's cycle is tracing; so are the collectors in Java, Go and JavaScript engines. Lessons 4 to 15.

> **key:** A garbage collector frees what no root can reach, not what the program will not use again. Roots are the stacks, registers and globals; everything else is kept only if a chain of pointers leads to it.

**Quiz:** In the seven-object heap, the program runs `g = nil` (and `x` still points to A). Which objects are garbage now?
A. Only D, plus F and G
B. D and C, plus F and G
C. D, C and E, plus F and G
D. Only F and G: D still points to C, so D stays alive

*Answer:* A. Only D, plus F and G. D had one incoming pointer, from `g`, so D becomes unreachable. C is still reachable through `x` then A then C, so C and E stay. F and G were already garbage. Note that losing the root to D does not affect objects that have another path from a root.

**Quiz:** A server appends every request object to a global list "for debugging" and never removes them. Memory grows without bound. What will the garbage collector do about it?
A. Free the oldest requests once memory is tight
B. Nothing: every request is reachable from a global, so it must be kept
C. Free requests the program has not read for a while
D. Crash with a use-after-free

*Answer:* B. Nothing: every request is reachable from a global, so it must be kept. Collectors free unreachable objects only. The global list is a root's referent, and every request in it is reachable, so none can be freed. Whether the program will read them again does not matter. The fix is in the code: bound the list or drop the references.

## Lesson 2: Reference counting: free at zero, blind to cycles

The most direct way to know an object is garbage: count the pointers to it. Every object carries a **reference count**. Copying a pointer to an object increments its count; overwriting or dropping a pointer decrements the count of the object it used to point to. When a count reaches zero nothing can reach the object, so it is freed on the spot, and everything it pointed to has its count decremented in turn. George Collins described the method for list structures in 1960, and CPython, the standard Python interpreter, still frees most objects this way.

If you took *Rust ownership and borrowing*, this is `Rc<T>`: `Rc::clone` increments a count and dropping an `Rc` decrements it.

Back to the seven-object heap of lesson 1. Count the incoming pointers, including those from roots: A has 1 (from `x`), B has 1, C has 2 (from A and D), D has 1 (from `g`), E has 1, and F and G have 1 each (from each other).

**Animation: Reference counts in the seven-object heap**
1. Initial counts. Every reachable object has at least 1; so do F and G, because each points to the other.
2. The program runs `x = nil`. A's count drops to 0, so A is freed at once.
3. Freeing A decrements what A pointed to. B drops to 0 and is freed in the same cascade; C drops from 2 to 1 and survives because D still holds it.
4. F and G are unreachable, but each still has count 1 from the other. No decrement will ever arrive, so reference counting alone never frees them.

What reference counting does well:

- **Prompt freeing.** Memory comes back the moment the last pointer goes, so resources tied to objects (an open file, a socket) are released at a predictable point.
- **No whole-heap pause for tracing.** The work is spread over the program's own pointer operations.

What it costs:

- **Every pointer copy writes memory.** Passing an object to a function, storing it in a field or a local: each touches two counts.
- **Threads make it worse.** Shared counts need atomic read-modify-write instructions; Rust's `Arc` (atomically reference counted) exists for exactly this, and its counts bounce between cores' caches under contention.
- **Cascades are pauses too.** Dropping the head of a million-node list frees a million nodes right there.
- **Cycles leak**, as the figure shows.

**Predict:** CPython uses reference counting. Two objects `x` and `y` each hold a pointer to the other, and then the program deletes both variables. What does each count drop to, and when is the memory freed?

*Answer:* Each count drops from 2 to 1: the variable's reference is gone but the other object's reference remains. Neither reaches zero, so reference counting never frees them.

CPython therefore runs a second mechanism, a **cycle collector**, that periodically looks for groups of objects referenced only by each other. The program below shows both behaviours. The next lesson shows how that collector finds the cycle.

```
import gc, sys

class Node:
    def __init__(self, name):
        self.name = name
        self.other = None
    def __del__(self):
        print("freed", self.name)

print("threshold:", gc.get_threshold())
a = Node("a")
print("refcount of a:", sys.getrefcount(a) - 1)  # minus the argument
b = a
print("after b = a:", sys.getrefcount(a) - 1)
del b
print("after del b:", sys.getrefcount(a) - 1)
del a                      # count hits zero: freed at once
print("--- cycle ---")
x, y = Node("x"), Node("y")
x.other, y.other = y, x    # x and y point at each other
del x, y                   # counts drop to 1, not 0
print("after del: nothing freed yet")
print("gc.collect() found", gc.collect(), "unreachable objects")
```
*Reference counting frees `a` immediately; the `x`/`y` cycle survives until the cycle collector runs. `sys.getrefcount` counts its own argument too, so the code subtracts 1.*

```
threshold: (2000, 10, 10)
refcount of a: 1
after b = a: 2
after del b: 1
freed a
--- cycle ---
after del: nothing freed yet
freed x
freed y
gc.collect() found 2 unreachable objects
```
*Real output on CPython 3.15. `__del__` runs when an object is actually freed: `a` at `del a`, the cycle only inside `gc.collect()`.*

There are two standard answers to cycles. One is to make back-pointers not count: Rust's `Weak<T>` (from `Rc::downgrade`) points at a value without keeping it alive, so a parent-child tree with weak parent links has no counted cycle. The other is to keep reference counting for the common case and add a tracing step for cycles, which is what CPython does.

> **key:** Reference counting frees an object the moment its count reaches zero, at the price of work on every pointer copy. It cannot free a cycle, because members of a cycle keep each other's counts above zero.

**Quiz:** A CPython function creates a dict `d` and a list `L`, runs `L.append(d)` and `d['owner'] = L`, and returns without storing either anywhere. When is their memory freed?
A. As soon as the function returns, by reference counting
B. Never: CPython leaks all cycles
C. Later, when the cycle collector runs and finds that the pair is referenced only by each other
D. When the program exits, because dicts are never collected

*Answer:* C. Later, when the cycle collector runs and finds that the pair is referenced only by each other. At return each object loses the reference from the local variable but keeps one from the other, so both counts stay at 1. Reference counting cannot free them. CPython's cycle collector finds such groups (dicts and lists are tracked containers) and frees them on its next run.

**Quiz:** A multithreaded program shares one reference-counted config object across 32 threads, and each request clones and drops a reference to it. Why can this be slow even though no request changes the config?
A. Every clone and drop is an atomic write to the same count, so the cache line holding it moves between cores constantly
B. Reference counts must be scanned by a background thread
C. The count overflows after 32 references
D. Each clone deep-copies the config

*Answer:* A. Every clone and drop is an atomic write to the same count, so the cache line holding it moves between cores constantly. The object is read-only, but its count is not: every clone increments and every drop decrements it with an atomic instruction. All 32 threads write the same cache line, which then has to travel between cores on every operation. Borrowing instead of cloning, or per-thread copies, avoids the shared writes.

## Lesson 3: Finding cycles by subtraction: CPython's cycle collector

A tracing collector starts from the roots. CPython cannot do that: C extension modules hold references in their own C variables, and the interpreter has no list of them. So CPython's cycle collector works from the inside instead. It looks only at **tracked** objects, the containers that can take part in cycles (lists, dicts, class instances and so on), and asks for each one: are all the references to it coming from other tracked objects?

The algorithm, from CPython's own `InternalDocs/garbage_collector.md`:

1. For every tracked object, copy its reference count into a scratch field, `gc_ref`. The real count is left alone.
2. For every reference from one tracked object to another, subtract 1 from the target's `gc_ref`.
3. Whatever remains counts references from outside the set: stack frames, C code, untracked places. An object with `gc_ref > 0` is definitely reachable.
4. Objects with `gc_ref == 0` are only tentatively unreachable. Everything reachable from an object with `gc_ref > 0` is moved back to the reachable side. What is left is garbage.

Run it on lesson 1's heap, where `x` and `g` are references from outside the set.

**Animation: Trial deletion on the seven-object heap**
1. Step 1: copy each reference count into `gc_ref`. The counts include the two references from outside, `x` to A and `g` to D.
2. Step 2: subtract one for each reference between tracked objects (A to B, A to C, C to E, D to C, F to G, G to F).
3. Step 3: A and D keep `gc_ref` 1. Something outside the set holds them, so they are definitely reachable.
4. Step 4: traverse from A and D. B, C and E had `gc_ref` 0 but are reachable from A, so they move back. Zero did not mean unreachable.
5. Only F and G remain: referenced solely by each other. They are freed.

> **warn:** `gc_ref == 0` after the subtraction does not mean garbage. B, C and E all reached zero because their only references come from other tracked objects, yet they are reachable from A. CPython's notes say it directly: having `gc_ref == 0` does not imply that the object is unreachable.

Which objects are tracked matters for cost. Atoms such as integers and strings cannot point to anything, so they are never tracked; containers are. Tuples are tracked when created, and the collector untracks a tuple once everything inside it is untracked.

CPython's default build also makes the cycle collector **generational** (lesson 8 explains why): three generations, new objects start in generation 0, and survivors move up. A collection starts when allocations minus deallocations of tracked objects exceed `threshold0`. Generation 1 is examined too once generation 0 has been examined more than `threshold1` times, and a full collection of the oldest generation runs only when long-lived objects awaiting a full pass exceed 25 percent of all long-lived objects.

```
import gc
print(gc.get_threshold())          # generation thresholds
print(gc.is_tracked(42), gc.is_tracked("a"))       # atoms: not tracked
print(gc.is_tracked([]), gc.is_tracked({}))        # containers: tracked
class Node: pass
print(gc.is_tracked(Node()))                       # instances: tracked
```
*Checking thresholds and tracking from Python.*

```
(2000, 10, 10)
False False
True True
True
```
*Real output on CPython 3.15. Threshold values differ between versions, so read yours with `gc.get_threshold()`.*

The free-threaded build (no global interpreter lock) works differently, per the same notes: it pauses the other threads during a collection, is not generational, and each collection scans the whole heap by walking the heaps of mimalloc, the memory allocator CPython embeds, rather than a linked list of objects.

Two practical controls from the `gc` module documentation. `gc.disable()` turns off automatic cycle collection; that is only safe if you are sure your program creates no reference cycles. `gc.freeze()` moves every tracked object into a permanent generation the collector ignores; servers that `fork()` worker processes call it just before forking so the collector's writes to object headers do not trigger copy-on-write of shared pages in every child. The docs' full recipe: `gc.disable()` early in the parent, `gc.freeze()` right before `fork()`, `gc.enable()` early in each child.

> **key:** CPython frees most objects by reference counting and uses a cycle collector for the rest. The collector subtracts internal references from copied counts to find which tracked objects are held from outside, then keeps everything reachable from those.

**Quiz:** During trial deletion, tracked object X has refcount 3, and three references to it come from other tracked objects. What can the collector conclude?
A. X is garbage and can be freed immediately
B. Nothing yet: X has `gc_ref` 0, and it survives if some object with `gc_ref > 0` can reach it
C. X is held from outside the set
D. X must be an untracked atom

*Answer:* B. Nothing yet: X has `gc_ref` 0, and it survives if some object with `gc_ref > 0` can reach it. All three references come from inside the set, so `gc_ref` drops to 0. That only means nothing outside holds X directly. If any externally held object reaches X through the graph, X is moved back to the reachable side in step 4.

**Quiz:** When is it safe to call `gc.disable()` in a long-running CPython service?
A. Never; reference counting stops too
B. Always; reference counting frees everything
C. Only when the service is single-threaded
D. When you are sure it creates no reference cycles, because reference counting still frees everything else

*Answer:* D. When you are sure it creates no reference cycles, because reference counting still frees everything else. `gc.disable()` turns off only the cycle collector. Reference counting keeps running and frees every object whose count reaches zero. What would leak is cycles, so the documentation limits disabling to programs you are sure create none.

## Lesson 4: Mark-sweep: trace from the roots, sweep the rest

Tracing collectors skip counting. When memory runs low they stop and work out what is reachable right now, as McCarthy's 1960 reclamation cycle did. The simplest form has two phases:

1. **Mark**: start at the roots, follow every pointer, and set a **mark bit** on each object reached.
2. **Sweep**: walk the whole heap in address order. Every object without a mark bit is garbage: put its memory on a free list. Clear the marks for next time.

Cycles are no problem. F and G point at each other, but marking never reaches them, so the sweep frees them.

Marking needs a to-do list of objects found but not yet scanned. Writing it as a recursive function is tempting, but a linked list a million nodes long would need a million nested calls, which overflows a thread's bounded stack. Real collectors keep an explicit stack (or queue) of pending objects in the heap. Step through it on the seven-object heap, roots A and D:

**Animation: Marking with an explicit stack**
1. Shade the roots: A and D are marked and pushed.
2. Pop D (last in, first out). Its child C is unmarked: mark and push it.
3. Pop C. Its child E is unmarked: mark and push.
4. Pop E: no children.
5. Pop A. Child B is new: push it. Child C is already marked, so it is skipped. The mark bit is what stops cycles and shared objects from being scanned twice.
6. Pop B: no children. The stack is empty, so marking is done. F and G were never reached.

```
# Mark-sweep over a 7-object heap. Roots: x -> A, g -> D.
heap = ["A", "F", "B", "G", "C", "D", "E"]   # address order
edges = {"A": ["B", "C"], "B": [], "C": ["E"], "D": ["C"],
         "E": [], "F": ["G"], "G": ["F"]}
roots = ["A", "D"]

def mark(roots):
    marked, stack = set(), []
    for r in roots:                  # shade the roots
        if r not in marked:
            marked.add(r); stack.append(r)
    while stack:                     # explicit stack: no recursion
        obj = stack.pop()
        for child in edges[obj]:
            if child not in marked:
                marked.add(child); stack.append(child)
    return marked

def sweep(marked):
    free_list = []
    for addr, obj in enumerate(heap):  # visits EVERY object
        if obj not in marked:
            free_list.append(addr)
    return free_list

live = mark(roots)
print("live:", sorted(live))
print("free slots:", sweep(live))
```
*A complete toy mark-sweep. The heap list is in address order, so the sweep reports free addresses.*

```
live: ['A', 'B', 'C', 'D', 'E']
free slots: [1, 3]
```
*Real output: addresses 1 and 3 held F and G.*

Where do mark bits live? Either in each object's header, or in a separate bitmap with one bit per possible object slot. A side bitmap keeps the collector from writing to every live object's memory, and clearing it for the next cycle is one fast bulk operation. Go's runtime keeps its mark bits in per-span bitmaps beside the heap (a span is a run of pages holding objects of one size class).

The cost of the two phases is different. Marking does work proportional to the **live** data: every reachable object and pointer is visited once. Sweeping visits **every** object, live or dead, so it is proportional to the heap size.

**Predict:** A heap of 1 GB holds 10 MB of live data in small objects. Which phase of a naive mark-sweep does more work, and what could a runtime do about it?

*Answer:* The sweep. Marking touches 10 MB of live objects; a naive sweep walks all 1 GB.

Runtimes shrink that cost in two ways. A mark bitmap lets the sweep skip over runs of dead slots by scanning bits rather than objects. And sweeping can be made **lazy**: Go's runtime sweeps the heap span by span when a goroutine needs memory from a span, plus in a background goroutine, so no single pause pays for the whole heap.

Mark-sweep never moves an object. Two consequences:

- **Pointers never change.** C code can hold a pointer into the heap, and the collector does not need to find and rewrite every reference. Lesson 10 shows why that also makes it the natural choice when the collector cannot tell pointers from integers.
- **Fragmentation.** Free memory ends up as holes between survivors, exactly the external fragmentation of the allocator lessons in *Stack vs heap, virtual memory, paging and TLB*. Allocation must search free lists or use size classes.

Go's collector is a modern mark-sweep. Its source describes it as a concurrent mark and sweep collector that is non-generational and non-compacting, and fights fragmentation the allocator's way: size-segregated allocation areas per processor.

> **key:** Mark-sweep marks everything reachable from the roots, then sweeps the heap and frees whatever is unmarked. Marking costs time proportional to live data, sweeping proportional to the heap, and since nothing moves, the heap fragments.

**Quiz:** Why does a production collector mark with an explicit work stack instead of a recursive `mark(child)` call?
A. Recursion is slower than a loop in every language
B. A long chain of objects such as a big linked list would need one stack frame per node and overflow the thread's stack
C. The explicit stack visits objects in address order
D. Recursive marking cannot handle cycles

*Answer:* B. A long chain of objects such as a big linked list would need one stack frame per node and overflow the thread's stack. Recursion depth equals the longest pointer chain, which the program controls: a million-node list needs a million frames. An explicit work list lives in heap memory the collector manages. Cycles are handled by the mark bit either way, and neither version visits in address order.

**Quiz:** Which statement about a non-moving mark-sweep collector is true?
A. It needs twice the heap size, because live objects are copied
B. Garbage cycles survive until a second pass
C. Its sweep is proportional to live data only
D. It never has to update pointers, but freed memory is scattered in holes between live objects

*Answer:* D. It never has to update pointers, but freed memory is scattered in holes between live objects. Nothing moves, so no pointer needs rewriting, which is why C code and conservative stack scanning work with it. The price is fragmentation. Copying is the algorithm that needs two spaces; the sweep is proportional to the whole heap; and cycles are freed in one pass since marking never reaches them.

## Lesson 5: Copying collection: Cheney's scan pointer and forwarding addresses

Mark-sweep finds the garbage and frees it. A **copying collector** never looks at garbage at all: it copies the reachable objects into a fresh area and abandons the old one wholesale.

The classic layout, the **semispace** collector (Fenichel and Yochelson, 1969), splits the heap into two equal halves. The program allocates in one half, **from-space**, by bumping a pointer. When it is full, the collector copies every reachable object into the other half, **to-space**, and the two swap roles. Whatever was not copied is gone, without ever being visited.

Cheney's 1970 algorithm does the copy breadth-first and needs no stack, because to-space itself is the work queue. It keeps two pointers into to-space:

- **free**: where the next copied object goes.
- **scan**: the next copied object whose pointer fields have not been processed yet.

First copy the objects the roots point to. Then, while scan is behind free, take the object at scan and look at each pointer field. If the target has not been copied, copy it to free. Either way, rewrite the field to the target's new address. When an object is copied, a **forwarding address** (its new location) is written into the old copy, so a second pointer to the same object finds it already moved and is simply redirected.

**Animation: Cheney's algorithm on the seven-object heap**
1. From-space in address order, roots `x` to A and `g` to D. To-space is empty; scan and free both sit at 0.
2. Copy the roots' targets: A goes to 0, D to 1. Their old copies now hold forwarding addresses, and the roots are rewritten to 0 and 1.
3. Scan A: its children B and C have not moved, so they are copied to 2 and 3. A's fields are rewritten to point there.
4. Scan D: its child C was already copied, and C's old copy holds forwarding address 3. D's field is simply redirected; nothing is copied twice.
5. Scan B (no children), then C: C's child E is copied to 4.
6. Scan E (no children). Scan has caught up with free, so the copy is complete. F and G were never touched; all of from-space is now free.

```
# Cheney's copying collector: breadth-first, no stack, no recursion.
edges = {"A": ["B", "C"], "B": [], "C": ["E"], "D": ["C"],
         "E": [], "F": ["G"], "G": ["F"]}
roots = {"x": "A", "g": "D"}

to_space = []        # objects copied so far, in to-space order
forward = {}         # from-space object -> to-space address

def copy(obj):
    if obj not in forward:           # first visit: copy, leave forwarding
        forward[obj] = len(to_space) # address = old value of free
        to_space.append(obj)         # free pointer advances
    return forward[obj]              # later visits just follow it

for name in roots:                   # step 1: copy what roots point to
    roots[name] = copy(roots[name])

scan = 0
while scan < len(to_space):          # step 2: scan chases free
    obj = to_space[scan]
    edges[obj] = [copy(c) for c in edges[obj]]  # fix each pointer
    scan += 1

print("to-space:", to_space)
print("roots now:", roots)
print("F and G copied?", "F" in forward or "G" in forward)
```
*Cheney's algorithm in miniature: `forward` plays the role of the forwarding addresses left in from-space.*

```
to-space: ['A', 'D', 'B', 'C', 'E']
roots now: {'x': 0, 'g': 1}
F and G copied? False
```
*Real output. To-space order is breadth-first from the roots.*

Three properties follow.

**Work is proportional to live data only.** As Andrew Appel put it in 1987, the copying collector never visits a garbage cell. With 10 MB live in a 1 GB semispace, a collection copies 10 MB, whatever the garbage.

**Allocation becomes a pointer bump.** After a collection all free space is one contiguous block, so allocating is a bounds check plus an add (the bump allocator of *Slab, bump/arena and buddy allocators*, an optional course). The glossary of HotSpot, the Java virtual machine in OpenJDK, describes its thread-local allocation buffers (TLABs) exactly this way: a few instructions bump a high-water mark in the thread's own buffer.

**The costs**: half the heap sits empty at all times, long-lived objects are copied again at every collection, and every pointer to a moved object must be found and rewritten, so the collector needs to know exactly which words are pointers (lesson 10).

**Predict:** Before running the collector, the from-space order was A F B G C D E. In what order do the survivors end up in to-space, and why might that order matter?

*Answer:* A D B C E. Cheney copies the roots' targets first, then each scanned object's children in turn, which is a breadth-first order.

The order affects cache and page locality afterwards: objects copied next to each other are used together only if the program walks the graph in a similar order. Wilson's survey reports that studies found depth-first copying somewhat better than breadth-first for locality, though not by a large margin.

> **warn:** "Copying is slow because it copies" is backwards when most objects die. Mark-sweep visits every dead object during the sweep; a copying collector does nothing at all for them. Copying loses when most of the heap survives, because then it copies nearly everything every time.

> **key:** A copying collector moves reachable objects to empty space and abandons the rest. Its cost depends only on live data, it compacts for free so allocation is a pointer bump, and it pays with idle space and with having to update every pointer.

**Quiz:** A semispace collector has two 1 GB halves. At collection time 10 MB of objects are reachable and 990 MB are garbage. Roughly how much work does the collection do?
A. Work proportional to 10 MB: it copies and scans only the reachable objects
B. Work proportional to 1 GB: it must scan all of from-space
C. Work proportional to 990 MB: it must free each dead object
D. Work proportional to 2 GB: both halves are scanned

*Answer:* A. Work proportional to 10 MB: it copies and scans only the reachable objects. Cheney's traversal starts at the roots and only ever touches objects it copies. The 990 MB of garbage is never visited; from-space is reused wholesale. That is why copying suits heaps where most objects are dead at collection time.

**Quiz:** Why does Cheney's algorithm leave a forwarding address in the old copy of each object?
A. So the program can keep using the old copy
B. So the sweep phase knows which slots are free
C. So a later pointer to an already-copied object is redirected to the existing copy instead of making a second one
D. To mark the object as garbage

*Answer:* C. So a later pointer to an already-copied object is redirected to the existing copy instead of making a second one. Objects can have several incoming pointers, like C (from A and D). The first time C is reached it is copied and its old location records the new address. When D's field is processed, the collector sees the forwarding address and just rewrites the field. Without it, C would be copied twice and the graph would split.

## Lesson 6: Mark-compact: sliding live objects together in place

Copying compacts the heap but needs a second, empty half. **Mark-compact** gets compaction without the spare half: mark the live objects as in mark-sweep, then slide them toward the start of the heap, keeping their original order, so all free space ends up as one block at the end.

The difficulty is pointers. When an object moves, every pointer to it must change, and the collector cannot overwrite an object's old location until nothing still needs to read it.

The classic **Lisp 2** style compactor solves this with three passes over the heap after marking (Wilson's survey: sliding compactors make two or three more passes over the live objects):

1. **Compute addresses.** Walk the heap in address order, keeping a running "next free" address. Each live object gets the current value as its forwarding address, stored in its header; then the running address advances by the object's size.
2. **Update pointers.** Rewrite every root and every pointer field to the target's forwarding address.
3. **Move.** Walk the heap again in address order and copy each live object down to its forwarding address. Because objects only move toward lower addresses and in order, a move never overwrites an object not yet moved.

Here is the seven-object heap again, now with sizes in words: A is 2 words, F 1, B 1, G 2, C 1, D 2, E 1.

**Animation: Sliding compaction of a 10-word heap**
1. After marking: A, B, C, D and E are live; F (word 2) and G (words 4 and 5) are garbage.
2. Pass 1: walk in address order. A keeps 0. B, the next live object, gets 2. C gets 3, D gets 4, E gets 6. Free space will start at word 7.
3. Pass 2: rewrite pointers. Root `g` becomes 4, A's fields become 2 and 3, C's field becomes 6, D's field becomes 3. Objects have not moved yet.
4. Pass 3: slide each live object down to its forwarding address, in address order. The live data is now contiguous and in its original order.

```
# Lisp2-style sliding compaction after marking (sizes in words).
order = ["A", "F", "B", "G", "C", "D", "E"]          # address order
size  = {"A": 2, "F": 1, "B": 1, "G": 2, "C": 1, "D": 2, "E": 1}
edges = {"A": ["B", "C"], "C": ["E"], "D": ["C"]}
live  = {"A", "B", "C", "D", "E"}                    # from the mark phase
roots = {"x": "A", "g": "D"}

addr, a = {}, 0
for o in order:
    addr[o] = a; a += size[o]

# Pass 1: walk the heap in address order, give each live object
# the next free address (stored in its header as a forwarding address).
new, free = {}, 0
for o in order:
    if o in live:
        new[o] = free; free += size[o]

# Pass 2: rewrite every pointer (roots and fields) to the new address.
roots = {r: new[o] for r, o in roots.items()}
fields = {o: [new[c] for c in edges.get(o, [])] for o in live}

# Pass 3: slide each live object down to its new address.
for o in order:
    if o in live:
        print(f"{o}: {addr[o]} -> {new[o]}  fields {fields[o]}")
print("roots:", roots, "| free space starts at word", free)
```
*The three passes in code. A real compactor stores the forwarding address in each object's header instead of a dictionary.*

```
A: 0 -> 0  fields [2, 3]
B: 3 -> 2  fields []
C: 6 -> 3  fields [6]
D: 7 -> 4  fields [3]
E: 9 -> 6  fields []
roots: {'x': 0, 'g': 4} | free space starts at word 7
```
*Real output: the same addresses as the figure.*

Now the three tracing algorithms side by side:

- **Mark-sweep**: no objects move; work is marking (live) plus sweeping (whole heap); the heap fragments; allocation uses free lists or size classes.
- **Copying**: work proportional to live data only; needs a spare space as large as the survivors; bump allocation; order becomes traversal order.
- **Mark-compact**: no spare space; bump allocation afterwards; keeps allocation order, which tends to match later access order; but several passes over the heap, so it can be significantly slower than mark-sweep when much of the data survives.

Real systems combine them. HotSpot's G1, for example, normally reclaims space by copying (evacuating) selected regions, and falls back to an in-place, stop-the-world compaction of the entire heap, a mark-compact, when it runs out of room to copy into (lesson 14).

> **key:** Mark-compact slides live objects together in their original order using forwarding addresses: compute new addresses, update pointers, then move. It compacts without a spare half, at the cost of extra passes over the heap.

**Quiz:** A heap holds 3 GB of live data in a 4 GB memory budget, most objects survive each collection, and fragmentation is causing allocation failures for large objects. Which algorithm fits best for its full collections?
A. A semispace copying collector
B. Plain mark-sweep with a better free list
C. Mark-compact
D. Reference counting

*Answer:* C. Mark-compact. Copying would need room for 3 GB of survivors on top of the 3 GB being copied, which the budget lacks. Mark-sweep cannot fix fragmentation because it never moves anything. Reference counting does not move objects either. Mark-compact removes fragmentation in place, at the cost of extra heap passes.

**Quiz:** In pass 3, why is it safe to copy each live object to its forwarding address in increasing address order without overwriting an object that has not moved yet?
A. Forwarding addresses are never below the original address
B. Each forwarding address is at or below the object's current address, and objects are moved in order, so the destination only covers space already vacated or dead
C. The collector copies into a separate buffer first
D. Objects are moved in decreasing address order

*Answer:* B. Each forwarding address is at or below the object's current address, and objects are moved in order, so the destination only covers space already vacated or dead. Pass 1 assigned addresses by packing live objects in their original order, so every object moves down or stays. Moving them lowest-first means a destination can only overlap garbage or the old space of objects already moved. That is why sliding needs no second buffer.

## Lesson 7: More heap, less GC work: the space-time tradeoff

Lessons 4 to 6 showed that the expensive part of tracing, marking or copying, scales with the **live** data, not the garbage. That has a surprising consequence: you can make a collector cheaper by giving it more memory.

A tiny example. A program keeps 100 MB live and allocates continuously. In a 200 MB heap, each collection traces 100 MB and frees 100 MB, so the program gets 100 MB of allocation per 100 MB traced. In a 500 MB heap each collection still traces about 100 MB but frees 400 MB: four times as much allocation per unit of tracing.

The general rule, for a non-moving collector. Let $L$ be the live data, $H$ the heap size, and $c$ the tracing cost per live byte. Each collection costs $cL$ and frees $H - L$, which the program then allocates before the next one. Spread over those bytes:

$$
g = \frac{c\,L}{H - L} = \frac{c}{k - 1}, \qquad k = \frac{H}{L}
$$
*GC cost per allocated byte for a heap k times the live data. A semispace collector uses only half the heap at a time, so its cost is c / (k/2 - 1).*

**Animation: GC cost per allocated byte vs heap size**
1. At k = 2 a non-moving collector pays c per allocated byte; a semispace collector cannot run at all, because one half must hold all the live data.
2. At k = 5: non-moving 0.25c, semispace about 0.67c. Going from k = 2 to 3 halves the cost; the curve flattens after that.
3. Doubling the tracing cost c (a slower collector, or more pointers per byte) doubles every point. Memory is the cheaper lever.

Appel's 1987 paper *Garbage Collection Can Be Faster Than Stack Allocation* derives the same shape for a semispace collector, $g = (c_1 + c_2 s)A / (M/s - A)$ with $A$ reachable cells of size $s$ and semispace size $M$, and argues that with enough memory, collecting a cell costs less than explicitly freeing it. It also measured the effect: the Edinburgh Standard ML compiler on a VAX, run with 4, 8, 16 and 64 MB of memory.

**Animation: Appel 1987: GC time for the same compilation**
1. GC seconds (CPU time minus the 64 MB run, which never collected): 232, 36, 8 and 0. At 4 MB, 35 percent of the 663-second run was GC.

The best-known modern measurement is Hertz and Berger's *Quantifying the Performance of Garbage Collection vs. Explicit Memory Management* (OOPSLA 2005). They ran unmodified Java programs with an oracle that inserted a `free` as soon as each object became unreachable, and compared against real collectors. Their result for a generational collector with a mark-sweep old space: with five times as much memory as needed, it matched explicit memory management; with three times, it ran 17 percent slower on average; with twice, nearly 70 percent slower. When physical memory ran short and the heap paged, garbage collection ran an order of magnitude slower.

**Predict:** A Go program keeps 64 MiB live and allocates 780 MiB of short-lived buffers. Its `GOGC` setting (lesson 12) sets how far the heap may grow past live data: 100 allows about 2x live, 200 about 3x. What happens to the number of collections when GOGC goes from 100 to 200?

*Answer:* It roughly halves. In one run of that program (`GODEBUG=gctrace=1` prints one line per collection), the counts were:

- `GOGC=50`: 33 collections
- `GOGC=100`: 17
- `GOGC=200`: 9
- `GOGC=400`: 5

Each collection traces about the same 64 MiB of live data, so total GC work falls in proportion, while the peak heap grows from about 96 MiB (GOGC=50) to about 320 MiB (GOGC=400).

> **key:** Tracing cost per collection follows live data, and the number of collections follows how much free space each one leaves. More headroom means fewer collections and less GC work in total: memory buys CPU time.

**Quiz:** A non-moving collector runs with a heap twice the live data (k = 2). The team doubles the heap to k = 4. By the model above, what happens to GC work per allocated byte?
A. It halves
B. It drops to one third
C. It drops to one quarter
D. It does not change, because live data is the same

*Answer:* B. It drops to one third. Cost per allocated byte is c/(k - 1). At k = 2 that is c; at k = 4 it is c/3. Doubling the heap triples the free space left after each collection (from L to 3L), so collections happen a third as often while each costs the same.

## Lesson 8: Most objects die young: generations and minor collections

Think of a web server handling one request. It parses the request into objects, builds a few strings, fills a response buffer, and five milliseconds later all of it is garbage. Meanwhile the server's configuration and its connection pool live for hours. Tracing the long-lived objects again at every collection is wasted work: they were alive last time and almost certainly still are.

The **weak generational hypothesis** names the pattern. In the words of JEP 439, the OpenJDK proposal that made ZGC generational: young objects tend to die young, while old objects tend to stick around. Lieberman and Hewitt built a collector around object lifetimes in 1983, and David Ungar's *Generation Scavenging* (1984) applied it to Smalltalk.

A **generational collector** splits the heap by age:

- **Young generation** (the **nursery**): every new object is allocated here, by bumping a pointer. HotSpot calls the allocation area **eden** and keeps **survivor** spaces for objects that have lived through a collection or two.
- **Old generation**: objects that survived several young collections are **promoted** (or **tenured**) here.

A **minor collection** collects only the young generation, usually by copying. Lesson 5 showed that copying costs depend only on what survives, and in the nursery very little does. A **major** (full) collection also covers the old generation and runs far less often. V8, the JavaScript engine in Chrome and Node.js, uses a semispace copying nursery: survivors of one collection move to an intermediate area, and objects that survive a second collection are moved to the old generation.

**Animation: Two minor collections: copy the few survivors, promote the steady ones**
1. Eden fills with eight new objects. The old generation already holds long-lived objects such as the config and the connection pool.
2. Eden is full: minor collection. Only c and f are still reachable. The six dead objects cost nothing to collect.
3. c and f are copied into a survivor space with age 1. Eden is empty again and allocation restarts at its beginning. The old generation was not traced.
4. The program allocates eight more objects. At the next minor collection f has died, c is still alive, and only i survives from the new batch.
5. c has now survived twice and is promoted to the old generation (this toy uses a tenuring age of 2). i moves to survivor space with age 1.

Some arithmetic with assumed numbers. A service allocates 1,000 MB/s, its young generation is 200 MB, and 2 percent of young objects survive a minor collection. It runs 5 minor collections per second, each copying about 4 MB: 20 MB/s of copying.

Now the same service without generations: 2,000 MB live in a 4,000 MB heap. Each full collection traces 2,000 MB and frees 2,000 MB, so at 1,000 MB/s it collects every 2 seconds, tracing 1,000 MB/s on average. In this scenario the generational design does 50 times less tracing work, not counting the occasional major collections of the old generation. The win depends entirely on the survival rate being low.

$$
\text{copy rate} = \text{allocation rate} \times \text{survival fraction}
$$
*For a fixed survival fraction the nursery size does not change the copy rate; but a bigger nursery gives objects more time to die, which lowers the survival fraction.*

> **warn:** Objects that live a little longer than one nursery cycle defeat the scheme. A request that takes 2 seconds, in a nursery that fills every 200 ms, survives several minor collections, gets copied each time, may be promoted, and then dies in the old generation, where only a major collection can reclaim it. Bigger nurseries and higher tenuring ages reduce this premature promotion.

One problem remains. A minor collection traces only the young generation, starting from the roots. But an old object can point to a young one: `cache.latest = new Request()`. If that old object holds the only reference, the request is reachable, yet a minor collection that ignores the old generation would never find it. The next lesson shows how collectors track those old-to-young pointers without scanning the old generation.

> **key:** Generational collectors bet that most objects die young: they collect a small young generation often, by copying its few survivors, and the old generation rarely. Work tracks the survival rate, not the heap size.

**Quiz:** A service allocates 500 MB/s with a 100 MB young generation, and 5 percent of young objects survive each minor collection. How many minor collections per second, and how much copying?
A. 1 per second, 100 MB/s copied
B. 5 per second, 25 MB/s copied
C. 5 per second, 500 MB/s copied
D. 50 per second, 25 MB/s copied

*Answer:* B. 5 per second, 25 MB/s copied. 500 MB/s divided by 100 MB gives 5 minor collections per second. Each copies 5 percent of 100 MB, 5 MB, so 25 MB/s, which also equals allocation rate times survival fraction.

**Quiz:** Which workload gains the least from a generational collector?
A. A web server whose request objects die within milliseconds
B. A compiler building short-lived syntax trees per function
C. An in-memory cache where entries live for minutes and are replaced at random, so most allocated objects survive many minor collections
D. A JSON parser producing temporary strings

*Answer:* C. An in-memory cache where entries live for minutes and are replaced at random, so most allocated objects survive many minor collections. Generations pay off when most objects die before the first minor collection. Cache entries survive many nursery cycles, so they are copied repeatedly and then promoted, and the old generation fills anyway. JEP 439 acknowledges that some workloads are non-generational by nature.

## Lesson 9: Old-to-young pointers: write barriers and card tables

A long-lived cache object sits in the old generation. The program runs `cache.latest = new Request()`. The request is young, and the cache's field is its only reference. At the next minor collection the request is reachable (through the cache), but the collector traces only the young generation from the roots, so it must somehow know about that field. Otherwise it frees a live object.

The set of old-generation locations that may hold pointers into the young generation is the **remembered set** (JEP 439's definition). A minor collection treats every entry as an extra root.

Scanning the whole old generation to find those pointers would throw away the point of generations. Instead, the compiler inserts a **write barrier**: a few instructions run on every store of a pointer into a heap object (HotSpot's glossary: code executed on every oop store, an oop being HotSpot's name for an object pointer, for example to maintain a remembered set). The barrier records that the store happened, and the minor collection looks only at what was recorded.

Ungar's Generation Scavenging recorded whole objects: the barrier checked whether a young pointer was being stored into an old object and, if so, added the object to the remembered set (a header bit prevented duplicates). Wilson's survey notes the drawback: a large object that is stored into repeatedly must be scanned entirely at every collection.

**Card marking**, the scheme most generational collectors use today, divides the heap into small fixed-size **cards** and keeps a **card table** with one byte per card. The barrier does not check anything; it unconditionally writes a byte, marking the card that contains the updated field as dirty. At a minor collection the collector scans only the dirty cards for pointers into the young generation.

Using a whole byte per card instead of a bit costs eight times the table space, but a byte store is a single cheap instruction. Wilson's survey describes Self's version as three instructions per pointer store and a refinement by Urs Holzle as two (on SPARC), at the price of slightly more scanning.

**Animation: A card table: one byte per 512-byte card of the old generation**
1. A toy 8 KiB old generation is 16 cards of 512 bytes; the table is 16 bytes, all clean (0).
2. Stores into fields at offsets 100 and 300: both lie in bytes 0 to 511, so both dirty card 0. The table removes duplicates for free.
3. A store at offset 1500 dirties card 2 (1500 / 512 = 2.9, rounded down).
4. Stores at offsets 5000 and 5100 both land in card 9.
5. Minor collection: scan only cards 0, 2 and 9 (1,536 of 8,192 bytes), treat young pointers found there as roots, and clean the table.

```
# Card marking: one byte per 512-byte card of the old generation.
CARD_SHIFT = 9                         # 2**9 = 512 bytes per card
OLD_BYTES = 8 * 1024                   # a toy 8 KiB old generation
cards = bytearray(OLD_BYTES >> CARD_SHIFT)   # 16 cards, all clean (0)

def write_ref(field_offset, value):
    # ... the actual store of `value` into the field happens here ...
    cards[field_offset >> CARD_SHIFT] = 1    # the barrier: one shift, one byte store

# The program stores pointers into old objects at these byte offsets:
for off in [100, 300, 1500, 5000, 5100]:
    write_ref(off, "young object")
    print(f"store at offset {off:5d} dirties card {off >> CARD_SHIFT}")

dirty = [i for i, c in enumerate(cards) if c]
print("dirty cards:", dirty)
print(f"minor GC scans {len(dirty) * 512} of {OLD_BYTES} old bytes")
```
*Card marking in miniature. `>> 9` divides by 512, so the barrier is a shift and a one-byte store.*

```
store at offset   100 dirties card 0
store at offset   300 dirties card 0
store at offset  1500 dirties card 2
store at offset  5000 dirties card 9
store at offset  5100 dirties card 9
dirty cards: [0, 2, 9]
minor GC scans 1536 of 8192 old bytes
```
*Real output, matching the figure.*

Real numbers. HotSpot's G1 uses 512-byte cards by default, and a JVM started with `-Xlog:gc+init` prints `CardTable entry size: 512`. For a 4 GiB old generation that is 8,388,608 cards, so an 8 MiB table, about 0.2 percent of the heap.

The barrier is a tax on every pointer store, whether or not a collection is near. Wilson's survey estimates that compiled Lisp executes about one pointer store per hundred instructions, so a two- or three-instruction card-marking barrier slows such a program by roughly four or five percent, plus card scanning at each collection.

Modern collectors refine the idea. G1 keeps a remembered set per group of regions, made of card entries, so it can collect any set of regions, not just a young generation (lesson 14). Generational ZGC records exact field addresses in bitmaps, one bit per possible field, with two bitmaps per old region that swap at each young collection. JEP 439 notes that this lets the application and the GC work on different bitmaps without a memory fence. G1 has since adopted the same idea: since JDK 26 ([JEP 522](https://openjdk.org/jeps/522)) it keeps two card tables that swap, so its write barrier no longer synchronizes with the threads that process cards.

> **key:** Generational GC trades a small, constant cost on every pointer store (the write barrier) for cheap minor collections. The barrier records where old objects were written, and a minor collection scans only those places for old-to-young pointers.

**Quiz:** Why may a card-marking barrier dirty cards even for stores that write a pointer to an old object, or into a young object?
A. Because checking the stored value and the target generation costs instructions on every store; an unconditional byte store is cheaper, and the collector filters at scan time
B. Because old-to-old pointers must also be roots of a minor collection
C. Because the card table needs every card dirty to be valid
D. Because young objects are scanned with the card table too

*Answer:* A. Because checking the stored value and the target generation costs instructions on every store; an unconditional byte store is cheaper, and the collector filters at scan time. Filtering in the barrier means extra loads and branches on the hottest path. Marking unconditionally is a shift and a byte store. When the collector scans a dirty card it checks each pointer and keeps only the ones into the young generation. Extra dirty cards cost a little scanning, not correctness.

**Quiz:** A team considers 4 KiB cards instead of 512-byte cards. What is the tradeoff?
A. The barrier needs more instructions
B. Old-to-young pointers can be missed
C. The card table shrinks eightfold, but each dirty card means scanning eight times as many bytes at a minor collection
D. Nothing changes; card size only affects the old generation's size

*Answer:* C. The card table shrinks eightfold, but each dirty card means scanning eight times as many bytes at a minor collection. The barrier is the same shift-and-store with a different shift. A coarser card means a smaller table but more work per dirty card, which hurts when stores are sparse and scattered. Wilson's survey describes this as the tradeoff between page marking and card marking.

## Lesson 10: Finding the roots: stack maps, safepoints and conservative scanning

Every tracing collection starts at the roots, and the hard ones are in thread stacks and CPU registers. A 64-bit word in a stack frame might be a pointer to an object, or an integer that happens to look like one. A collector that moves objects must know exactly which, because it has to rewrite those words with the new addresses (lessons 5 and 6).

A **precise** (or type-accurate) collector gets that knowledge from the compiler. HotSpot's JIT (just-in-time) compilers, which turn Java bytecode into machine code while the program runs, emit a **GC map** describing which registers and stack slots hold object pointers in a compiled frame. Go's runtime describes its collector as type accurate in the same sense.

The compiler cannot emit a map for every instruction, so maps exist only at chosen points. HotSpot's glossary defines a **safepoint** as a point during execution at which all GC roots are known and all heap object contents are consistent. From a global point of view, all threads must block at a safepoint before the GC can run; locally, most call sites qualify, and the JIT emits a GC map at each one.

So a stop-the-world collection really starts with a request: every thread must run until its next safepoint and park there. Compiled code checks for a request with a **safepoint poll**. In HotSpot (JEP 312) the poll is a load through a per-thread pointer to a polling page; to stop a thread, the VM points it at a guarded page, so the next poll traps. JEP 312's thread-local handshakes use the same trick to stop one thread at a time instead of all of them.

**Animation: A stop-the-world pause starts when the last thread arrives**
1. Simplified, made-up timings. Three threads run. At t = 1 ms the collector requests a safepoint.
2. Threads 1 and 2 hit a poll quickly and park. Thread 3 is in a long loop without a poll and keeps running.
3. Thread 3 reaches a poll at 4 ms. Only now can the GC run. Nearly all of the 3 ms of time-to-safepoint was a pause for threads 1 and 2 with no collection happening.
4. All threads resume at 5.5 ms. Measured from the request, the pause was 4.5 ms, of which only 1.5 ms was collection.

Time-to-safepoint is a real source of pauses. JEP 189 (Shenandoah) names time to safepoint explicitly as a pause cause outside the collector's scope. Go had the same problem: until Go 1.14, a goroutine in a loop without function calls could significantly delay garbage collection. The Go 1.14 release notes announce the fix: goroutines became asynchronously preemptible, so the runtime can interrupt such a loop with a signal.

What if the compiler provides no maps at all, as with C and C++? A **conservative** collector treats every word on the stack (and possibly in the heap) that looks like a heap address as a pointer. The Boehm-Demers-Weiser collector works this way: it can replace C's `malloc` or C++'s `new` and is usually used without type information.

Hans Boehm's notes on conservative collection give the consequences. Fully conservative collectors cannot practically move objects, since a word that only looks like a pointer must not be rewritten, and they occasionally retain too much memory. In return, calls between languages need essentially no protocol, and scanning thread stacks conservatively removes the need for safepoints there.

**Predict:** A conservative collector scans a stack word holding the integer 105,553,116,266,496, and that number happens to equal the address of a 50 MB array the program no longer uses. What happens? What would a precise collector do?

*Answer:* The conservative collector cannot tell the integer from a pointer, so it treats the array as reachable and keeps all 50 MB alive. It also cannot move that array, because rewriting the "pointer" would change the program's integer. This is **false retention**.

A precise collector consults the GC map for that frame, sees that the slot holds an integer, ignores it, and frees the array.

> **warn:** A stop-the-world pause is not only collection work. It includes the time for every thread to reach a safepoint, and one thread in a long loop without polls holds all the others parked.

> **key:** Precise collectors know exactly which stack slots and registers hold pointers, from compiler-generated maps valid at safepoints. Conservative collectors guess from bit patterns, which works without compiler help but cannot move objects and can retain garbage.

**Quiz:** Why can a fully conservative collector not compact the heap?
A. Compaction needs a second semispace
B. A word that merely looks like a pointer might be an integer, so the collector cannot rewrite it, and an object it might refer to must stay where it is
C. Conservative collectors do not know object sizes
D. Compaction requires reference counts

*Answer:* B. A word that merely looks like a pointer might be an integer, so the collector cannot rewrite it, and an object it might refer to must stay where it is. Moving an object means updating every pointer to it. If a stack word is ambiguous, rewriting it could corrupt an integer, and leaving it unrewritten would leave a real pointer dangling. The only safe choice is not to move any object that an ambiguous word might point to.

## Lesson 11: Marking while the program runs: the tri-color invariant

Everything so far stops the program while the collector traces. The pause then grows with the live data: tracing gigabytes takes a long time. The fix is to stop doing it all at once. V8's engineers use three words for this:

- **Parallel**: during a pause, several threads do the GC work together. Still a pause, just shorter.
- **Incremental**: the main thread does a small amount of GC work from time to time, between pieces of program work.
- **Concurrent**: GC threads work in the background while the program keeps running.

Incremental and concurrent marking share one problem: the mutator changes the object graph while the collector is halfway through tracing it.

The standard way to reason about it is the **tri-color abstraction** from Dijkstra, Lamport, Martin, Scholten and Steffens's *On-the-fly garbage collection* (manuscript 1975, published 1978). Every object has one of three colors:

- **White**: not reached yet. When marking ends, white objects are garbage.
- **Grey**: reached, but its fields have not been scanned. The paper calls grey nodes the collector's unfulfilled marking obligation.
- **Black**: reached and all of its fields scanned.

Marking starts with the roots grey and repeatedly takes a grey object, shades its white children grey, and turns it black. Lesson 4's stack held exactly the grey objects. Marking ends when nothing is grey.

**Animation: How a running program can hide an object from the collector**
1. Mid-marking: A is black (scanned), B is grey (reached, not scanned), C is white. C is safe for now: grey B points to it, so it will be found.
2. The mutator runs `A.f = C`. Now a black object points to a white one. The collector will not rescan A, since A is finished.
3. The mutator runs `B.g = nil`, deleting the only path from a grey object to C.
4. The collector scans B, finds no children, and turns it black. Nothing is grey, so marking ends. C is still white and gets freed while A points to it: a use-after-free caused by the collector.
5. Fix 1, Dijkstra's insertion barrier: when the mutator stores C into A, the barrier shades C grey. Black never points to white, so C is scanned.
6. Fix 2, Yuasa's deletion barrier: when the mutator overwrites B.g, the barrier shades the old target C. Anything reachable when marking began stays found.

The lost object needs **both** mutator actions: storing a pointer to a white object into a black object, and destroying every path to it from grey objects. Go's runtime source spells out the same two ways a mutator can hide an object, and a barrier that prevents either one keeps marking correct.

- **Incremental update** (Dijkstra et al.): enforce their invariant that there is no edge from a black node to a white one. When a pointer is stored, shade its new target.
- **Snapshot at the beginning** (SATB; Taichi Yuasa, 1990): when a pointer field is overwritten, shade the old target. Every object reachable when marking began is then found, even if it becomes unreachable meanwhile. G1 and Generational ZGC both mark this way.

Both are write barriers, like lesson 9's, but they run only while marking is active.

```
# Dijkstra-style insertion barrier (incremental update)
def write_pointer(obj, field, new):
    shade(new)              # never let a black object point to a white one
    obj[field] = new

# Yuasa-style deletion barrier (snapshot at the beginning)
def write_pointer(obj, field, new):
    shade(obj[field])       # the old target was reachable when marking began
    obj[field] = new

def shade(o):               # white becomes grey; grey and black stay
    if o is not None and o.color == WHITE:
        o.color = GREY
        grey_work_list.append(o)
```
*The two classic barriers, as Python-style pseudocode. Both are active only during marking.*

Two details complete the picture. Objects allocated during marking are colored black (Go's runtime does this; SATB requires it), since they are obviously reachable by the code that just created them. And SATB is conservative: an object that dies during marking still survives this cycle. Oracle's G1 documentation calls it out: objects that become unreachable during marking are still considered live for this cycle, which can retain some extra memory, and are reclaimed by the next marking. This is called **floating garbage**.

> **key:** Concurrent marking is safe if the mutator can never hide a white object from the collector. Insertion barriers forbid black-to-white edges; deletion (SATB) barriers keep everything reachable at the start. Either one suffices.

**Quiz:** A collector uses a snapshot-at-the-beginning barrier. Halfway through marking, the program drops the last reference to a large tree that existed when marking started. When is the tree freed?
A. Immediately, by the barrier
B. At the end of this marking cycle
C. After the next marking cycle, because this cycle treats everything reachable at its start as live
D. Never: SATB leaks such trees

*Answer:* C. After the next marking cycle, because this cycle treats everything reachable at its start as live. SATB guarantees that everything reachable when marking began is marked, so the tree survives this cycle as floating garbage. The next cycle starts with a snapshot in which the tree is unreachable, so that cycle frees it. G1's documentation describes exactly this.

**Quiz:** In the hidden-object scenario, which single change would also have prevented the bug, without shading anything in a store barrier?
A. Allocating C black
B. Never letting marking finish while any object is white
C. Scanning A first
D. Rescanning every black object that was written to during marking before marking ends, for example by tracking those stores

*Answer:* D. Rescanning every black object that was written to during marking before marking ends, for example by tracking those stores. The bug needs a black object that points to a white one and is never looked at again. If the collector rescans objects stored into during marking before finishing, it finds A's pointer to C. That is how incremental update collectors without stack barriers work, at the cost of the rescans, which is what Go's hybrid barrier (next lesson) eliminated for stacks.

## Lesson 12: Go's collector: concurrent mark-sweep, hybrid barrier and GOGC

Go's runtime opens `mgc.go` with a one-paragraph summary: the collector runs concurrently with mutator threads, is type accurate (precise), lets several GC threads run in parallel, and is a concurrent mark and sweep that uses a write barrier. It is non-generational and non-compacting. Its intellectual heritage, the comment says, includes Dijkstra's on-the-fly algorithm from the last lesson.

Since Go 1.26 the default implementation is the **Green Tea** collector ([release notes](https://go.dev/doc/go1.26)): the same concurrent mark-sweep, but small objects are marked and scanned a whole 8 KiB page at a time for better cache locality, which the notes expect to cut GC overhead by 10 to 40 percent in GC-heavy programs. The measurements in this course used Go 1.24.

Each cycle has four steps, all described in that file.

1. **Sweep termination** (stop the world): every P, Go's per-processor scheduling context, reaches a GC safe point; any leftover sweeping is finished.
2. **Mark** (concurrent): turn on the write barrier, restart the world, scan each goroutine's stack (stopping only that goroutine), shade globals, then drain grey objects. New objects are allocated black. Goroutines that allocate quickly are drafted into **mark assists**, doing some marking themselves.
3. **Mark termination** (stop the world): confirm no grey work remains, housekeeping.
4. **Sweep** (concurrent): turn off the barrier, restart the world, and sweep spans lazily on allocation and in a background goroutine.

**Animation: One Go GC cycle with GOMAXPROCS = 4 (simplified)**
1. Simplified, made-up timings. The heap reaches its goal and the cycle begins with a very short stop-the-world sweep termination on every P.
2. Concurrent mark: the GC aims to use 25 percent of CPU, here one of four Ps as a dedicated mark worker. Goroutines keep running on the others, with the write barrier on.
3. A goroutine on P1 allocates fast while marking is behind, so it pays with a mark assist before its allocation proceeds.
4. Marking is done: a short stop-the-world mark termination, then the world restarts with the barrier off and spans are swept lazily as goroutines allocate.

Why the unusual barrier? Before Go 1.8, Go used a Dijkstra insertion barrier but no barrier on stack writes (stacks are written constantly). A goroutine stack could therefore pick up a pointer to a white object after being scanned, so every stack had to be rescanned during the final stop-the-world pause. Austin Clements and Rick Hudson's 2016 proposal reports that this rescan could take tens to hundreds of milliseconds in programs with many active goroutines.

Their **hybrid barrier** combines both of the last lesson's barriers so stacks are scanned once and never rescanned:

```
// From the Go runtime, src/runtime/mbarrier.go
writePointer(slot, ptr):
    shade(*slot)              // Yuasa part: the overwritten pointer
    if current stack is grey:
        shade(ptr)            // Dijkstra part: the new pointer
    *slot = ptr
```
*Shading the overwritten pointer stops a goroutine from hiding an object by moving its only heap pointer onto its stack; shading the new pointer, while the stack is still grey, stops it from moving a pointer from the stack into a black object.*

Once a goroutine's stack is scanned (black) it points only at shaded objects, so it cannot hide anything, and the compiler can omit barriers for writes to the current stack frame. The proposal cited preliminary experiments that cut worst-case stop-the-world time to under 50 microseconds, and the Go 1.8 release notes reported pauses usually under 100 microseconds and often as low as 10. One implementation detail differs from the pseudocode: the runtime comment explains that Go shades the new pointer unconditionally, because checking colors safely would need expensive memory fences.

**When does a cycle start?** Go's GC guide gives the target:

$$
\text{target heap} = \text{live heap} + (\text{live heap} + \text{GC roots}) \times \frac{\texttt{GOGC}}{100}
$$
*GC roots here means goroutine stacks and pointers in globals (counted since Go 1.18). GOGC defaults to 100; GOGC=off disables collection; with the default GOGC the heap target is never below 4 MiB.*

The guide's own example: 8 MiB live, 1 MiB of goroutine stacks and 1 MiB of pointers in globals. With `GOGC=100` the program may allocate 10 MiB of new memory before the next cycle, for an 18 MiB heap. With `GOGC=50` it is 5 MiB (13 MiB total); with `GOGC=200`, 20 MiB (28 MiB total). Each cycle's marking cost follows the live heap, so halving GOGC roughly doubles the number of cycles: lesson 7's tradeoff as a single knob.

**Animation: Go's heap target vs GOGC**
1. The GC guide's example: 8 MiB live plus 2 MiB of roots. At GOGC = 100 the target is 18 MiB; at 200 it is 28 MiB.
2. Live heap grows to 30 MiB: the target scales with it, 62 MiB at GOGC = 100. GOGC sets the headroom as a fraction of the work the GC must do.

Run it. The program in lesson 7's predict block keeps 64 MiB in a global slice and allocates 200,000 short-lived 4 KiB buffers. With `GODEBUG=gctrace=1` the runtime prints one line per cycle to standard error, in the format `gc # @#s #%: #+#+# ms clock, ...` documented in the `runtime` package. Four of the 17 lines, from a run with `GOMAXPROCS=2`:

```
gc 1 @0.000s 44%: 4.5+0.12+0.003 ms clock, 9.0+0.11/0.10/0+0.006 ms cpu, 4->4->4 MB, 4 MB goal, 0 MB stacks, 0 MB globals, 2 P
gc 5 @0.006s 37%: 0.006+0.22+0.003 ms clock, 0.012+0.083/0/0+0.006 ms cpu, 70->72->65 MB, 72 MB goal, 0 MB stacks, 0 MB globals, 2 P
gc 6 @0.011s 21%: 0.012+0.16+0.013 ms clock, 0.024+0.039/0.032/0.018+0.027 ms cpu, 127->128->64 MB, 131 MB goal, 0 MB stacks, 0 MB globals, 2 P
gc 17 @0.078s 4%: 0.010+0.32+0.028 ms clock, 0.020+0.079/0.006/0+0.057 ms cpu, 126->129->67 MB, 129 MB goal, 0 MB stacks, 0 MB globals, 2 P
allocated MiB: 781 live MiB: 64
```
*Real output (lines for cycles 2 to 4 and 7 to 16 omitted). Timings vary from run to run.*

Reading cycle 6: `@0.011s` is time since start, `21%` the share of time spent in GC since start. `0.012+0.16+0.013 ms clock` is stop-the-world sweep termination, concurrent mark, and stop-the-world mark termination: both pauses about a hundredth of a millisecond. `127->128->64 MB` is the heap at the start and end of the cycle and the live heap marked; `131 MB goal` is about twice the live heap, as `GOGC=100` predicts.

Go also has a soft memory limit, `GOMEMLIMIT` (off by default). Near the limit the GC runs more often, but the guide says it caps itself at roughly 50 percent of CPU time over a window of `2 * GOMAXPROCS` CPU-seconds, so a limit set too low slows the program at most 2x instead of stalling it.

> **key:** Go runs a concurrent, non-moving mark-sweep with two very short pauses per cycle. Its hybrid write barrier avoids rescanning stacks, and GOGC sets heap headroom relative to live data plus roots, trading memory for GC CPU.

**Quiz:** A Go service has 20 MiB of live heap and negligible stacks and globals, and runs with `GOGC=50`. About how large does the heap get before the next cycle starts?
A. 20 MiB
B. 25 MiB
C. 30 MiB
D. 40 MiB

*Answer:* C. 30 MiB. Target = live + (live + roots) x GOGC/100 = 20 + 20 x 0.5 = 30 MiB. With the default GOGC=100 it would be 40 MiB.

**Quiz:** What problem did Go's hybrid write barrier remove?
A. Rescanning every goroutine stack during the final stop-the-world pause, which could take tens to hundreds of milliseconds
B. Heap fragmentation
C. The need for a mark phase
D. Floating garbage

*Answer:* A. Rescanning every goroutine stack during the final stop-the-world pause, which could take tens to hundreds of milliseconds. With only an insertion barrier and no barriers on stack writes, scanned stacks could gain pointers to white objects, so all stacks were rescanned with the world stopped. Shading the overwritten pointer (and, while a stack is grey, the new one) makes one scan per stack enough.

## Lesson 13: Moving objects while the program runs: read and load barriers

Concurrent marking shortens pauses, but a non-moving heap still fragments, and copying or compacting with the world stopped brings back pauses that grow with the live data. To keep pauses short and still compact, the collector must move objects **while the program runs**.

That is harder than concurrent marking. During a move there are briefly two copies of an object. A program thread might read a field from the old copy after the new one has been updated, or write to the old copy and lose the write. Every access must end up at the right copy.

The classic answer is a **read barrier**: code on every load of a pointer from the heap. In Henry Baker's 1978 incremental copying collector the mutator is never allowed to see a pointer into from-space; if it loads one, the barrier copies the object to to-space first and hands back the new address. Rodney Brooks (1984) proposed giving every object an **indirection field** that points to the object itself, or to its new copy once moved; every access simply goes through it. Wilson's survey reports that on stock hardware such read barriers cost overheads in the tens of percent, which is why they stayed rare for decades.

Shenandoah, a low-pause collector for OpenJDK from Red Hat, started from Brooks's idea. JEP 189 says it added an indirection pointer to every Java object so GC threads can compact the heap while Java threads run, pausing only long enough to scan thread stacks, so pause times are the same whether the heap is 200 MB or 200 GB.

ZGC, also in OpenJDK, uses **colored pointers** and **load barriers** (JEP 333). A colored pointer stores, next to the object's address, a few metadata bits that record what the collector knows about the object: whether it is known to be alive, whether the address is known to be correct, and so on. ZGC always uses 64-bit pointers, so there is room for both.

A load barrier is a fragment of code the JIT compiler injects wherever the program reads a reference field. Its **fast path** checks the color bits; if they say the pointer is good, the program continues. Otherwise the **slow path** does the work, for example looking up the relocated object's new address, then rewrites the field with a good pointer so later loads of that field take the fast path again. JEP 439 calls this changing the color so subsequent accesses do not trigger the slow path again for a while.

**Animation: A ZGC-style load barrier healing a stale pointer (simplified)**
1. Concurrently, a GC thread relocates object X to a new region and records X's new address in a forwarding table. Field o.f still holds X's old address, with now-stale color bits.
2. The application reads o.f. The compiler put a load barrier right after the load.
3. Fast path: the color check fails, so the barrier takes the slow path and looks up X's new address in the forwarding information.
4. The barrier heals the field, writing back a pointer with the new address and good color, and returns a plain address to the application.
5. Next time any thread loads o.f, the color check passes and the barrier costs only the fast-path test.

Generational ZGC (JEP 439, the only ZGC mode since JDK 24) refines the scheme. References in object fields are colored, but references on thread stacks and in registers are plain addresses; the barriers convert between the two. The metadata sits in the pointer's low-order bits, so on x64 a single shift instruction can both test whether a pointer needs work and strip the bits. Marking moved from load barriers to store barriers (an SATB barrier, as in lesson 11), and store barriers also maintain the remembered set, keeping the frequent load barrier small.

Because stop-the-world phases are limited to root scanning (JEP 333), pause times do not grow with heap or live-set size. JEP 333's measurements, on SPECjbb2015 (a standard Java server benchmark) with a 128 GB heap in 2018:

**Animation: JEP 333: pause times on SPECjbb2015, 128 GB heap**
1. G1's pauses averaged 156.8 ms with a maximum of 543.8 ms. ZGC averaged 1.091 ms with a maximum of 1.681 ms, so its bars barely show at this scale.

Today's ZGC documentation promises pauses of no more than a millisecond, for heaps from a few hundred megabytes up to 16 TB. In the small run of lesson 14, ZGC's pauses were a hundredth of a millisecond, while G1's were tenths of a millisecond on the same toy program.

> **warn:** Low pause times are not free. The collector's concurrent work uses CPU cores the application could have used, the barriers add instructions to ordinary loads and stores, and the heap needs headroom: ZGC's documentation says the heap must hold the live set plus room for allocations made while the GC runs. If the program allocates faster than the collector reclaims, threads stall waiting for memory.

> **key:** To compact without long pauses, the collector moves objects while the program runs, and barriers make sure the program only ever uses the current copy. ZGC's load barriers check color bits in each loaded pointer and heal stale ones, so pauses stay below a millisecond regardless of heap size.

**Quiz:** Why does a ZGC load barrier write the corrected pointer back into the field it loaded from?
A. To mark the object as garbage
B. So the next load of that field passes the fast-path check instead of taking the slow path again
C. To free the old copy immediately
D. Because the application can only use colored pointers

*Answer:* B. So the next load of that field passes the fast-path check instead of taking the slow path again. The slow path is expensive; the fast path is a cheap test. Healing the field with a good-colored pointer to the new address means subsequent loads of the same field skip the slow path, so its cost is paid roughly once per stale field rather than on every access.

**Quiz:** A latency-sensitive Java service moves from G1 to ZGC with the same maximum heap and sees occasional allocation stalls under peak load. What is the most likely fix?
A. Lower the heap size to make collections faster
B. Turn off the load barriers
C. Switch the barriers to conservative mode
D. Give the heap more headroom (a larger maximum heap) so concurrent collection finishes before memory runs out

*Answer:* D. Give the heap more headroom (a larger maximum heap) so concurrent collection finishes before memory runs out. A concurrent collector reclaims memory while the application allocates. If allocation outruns it, threads must wait. ZGC's documentation names the maximum heap size as the main tuning option: enough to hold the live set plus headroom for allocation during a collection.

## Lesson 14: HotSpot in practice: G1 regions, pause goals and ZGC

HotSpot, the JVM in OpenJDK, ships several collectors. Oracle's tuning guide states that G1 (Garbage-First) is the default, and describes it as generational, incremental, parallel, mostly concurrent, stop-the-world and evacuating: it reclaims space mostly by copying live objects out of selected areas, which compacts them as it goes.

G1's heap is a set of equal-sized **regions**. By default the size is chosen to give roughly 2,048 regions, up to 32 MB each (you can set 1 to 512 MB, a power of two, with `-XX:G1HeapRegionSize`). An 8 GiB heap gets 4 MiB regions. Each region is free or plays one role: **eden** or **survivor** (young generation), **old**, or **humongous**: an object of at least half a region gets its own run of contiguous regions in the old generation.

**Animation: G1's heap: regions with roles, collected a few at a time**
1. Simplified 16-region heap. E is eden, S survivor, O old, H a humongous object spanning two regions, blank free.
2. Young collection: G1 copies live objects from all eden regions and the survivor region into a fresh survivor region (old enough objects go to old regions). The evacuated regions become free.
3. Concurrent marking (SATB) measures how much of each old region is live. Regions 5 and 6 turn out to be mostly garbage.
4. Mixed collection: evacuate all young regions (eden and survivor) plus the old regions with the most garbage first, hence the name. Young survivors go to a new survivor region; the old regions' few live objects are packed into one old region.

The cycle, from the same guide. In the **young-only phase** G1 runs normal young collections, which promote some objects to the old generation. When old-generation occupancy crosses the **initiating heap occupancy** threshold (45 percent at first, then adapted from measurements), a **Concurrent Start** young collection also starts concurrent marking, using SATB (lesson 11). Marking ends with two short pauses, **Remark** and **Cleanup**. Then the **space-reclamation phase** runs **mixed collections** that evacuate young regions plus old regions chosen by how much garbage they hold. Old regions more than 85 percent live are skipped, and the phase is planned to take about 8 collections.

If G1 runs out of space to copy into, it falls back to a slow, in-place, stop-the-world compaction of the whole heap (a full GC).

The main knob is the pause goal, `-XX:MaxGCPauseMillis`, default 200 ms. G1 sizes the young generation and picks how many old regions to collect so that each pause fits the goal, using a model built from earlier pauses. The guide is explicit that it is a goal met with high probability, not a guarantee.

**Predict:** A Java program keeps 64 arrays of 1 MiB (`new byte[1 << 20]`) live and runs with a 256 MB heap under G1, which picks 1 MB regions for that heap. After each young collection the log shows about 129 MB still in use, not about 64 MB. Why?

*Answer:* Each array is 1 MiB of data plus an object header, so it is slightly larger than one 1 MB region, and it is at least half a region, so it is **humongous**. G1 gives every humongous object its own run of contiguous regions: here two regions per array. The guide notes that leftover space in the last region of a humongous object cannot be used for allocation until the object is freed. So 64 arrays occupy 128 regions, nearly 128 MB, for 64 MiB of data.

Fixes: larger regions (`-XX:G1HeapRegionSize=4m` would make each array a normal object in old regions) or arrays sized well under half a region.

```
import java.util.ArrayList;

public class Churn {
    static ArrayList<byte[]> keep = new ArrayList<>(); // long-lived
    static byte[] sink;                               // short-lived

    public static void main(String[] args) {
        for (int i = 0; i < 64; i++) keep.add(new byte[1 << 20]); // 64 MiB live
        long total = 0;
        for (int i = 0; i < 500_000; i++) {   // ~2 GB of 4 KiB garbage
            sink = new byte[4096];
            total += sink.length;
        }
        System.out.println("allocated MiB: " + (total >> 20));
    }
}
```
*The program behind the predict block: 64 MiB kept live, then about 2 GB of 4 KiB garbage. Run with `java -XX:ActiveProcessorCount=2 -XX:+UseG1GC -Xms256m -Xmx256m -Xlog:gc Churn`.*

```
[0.030s][info][gc] GC(0) Pause Young (Concurrent Start) (G1 Humongous Allocation) 113M->113M(256M) 0.837ms
[0.030s][info][gc] GC(1) Concurrent Mark Cycle
[0.032s][info][gc] GC(1) Pause Remark 139M->139M(256M) 0.170ms
[0.033s][info][gc] GC(1) Pause Cleanup 144M->144M(256M) 0.068ms
[0.034s][info][gc] GC(1) Concurrent Mark Cycle 3.665ms
[0.039s][info][gc] GC(2) Pause Young (Prepare Mixed) (G1 Evacuation Pause) 194M->129M(256M) 0.567ms
[0.049s][info][gc] GC(3) Pause Young (Mixed) (G1 Evacuation Pause) 232M->129M(256M) 0.442ms
[0.061s][info][gc] GC(6) Pause Young (Normal) (G1 Evacuation Pause) 240M->129M(256M) 0.457ms
allocated MiB: 1953
```
*Real output on an OpenJDK 27 early-access build (excerpt). Each pause line shows heap used before and after, capacity in parentheses, then the pause time. The first collection was triggered by a humongous allocation.*

Reading the log: `Pause Young (Normal) (G1 Evacuation Pause) 240M->129M(256M)` is a young collection that freed 111 MB of dead 4 KiB arrays in well under a millisecond, while the humongous arrays stayed put. In 37 pauses over the run, the longest was 0.837 ms.

The same program under `-XX:+UseZGC` logged collections like `Minor Collection (Allocation Rate) 224M(88%)->176M(69%) 0.006s`, where the time is the concurrent collection's duration, not a pause. With `-Xlog:gc+phases`, ZGC's actual pauses (`Pause Mark Start`, `Pause Mark End`, `Pause Relocate Start`) had a median of 0.007 ms and a maximum under 0.05 ms across the runs.

ZGC is generational since JDK 24, with no non-generational mode left. Its documentation says the most important tuning option is the maximum heap size (`-Xmx`), with `-XX:SoftMaxHeapSize` as a soft target it tries to stay under, and by default it returns memory unused for 300 seconds to the operating system. Shenandoah (lesson 13) is the third low-pause option. Since JDK 13 it no longer has the extra indirection word: the forwarding pointer lives in the old copy's header and a load barrier follows it ([JDK-8224584](https://bugs.openjdk.org/browse/JDK-8224584)); its generational mode became a product feature in JEP 521 and becomes its default in JDK 28 (JEP 535).

> **tip:** Rough guide from the HotSpot documentation: the Parallel collector maximizes throughput but can compact and reclaim the old generation only as a whole, in one collection; G1 balances latency and throughput and is the default; ZGC keeps pauses under a millisecond at the cost of some throughput; the Serial collector suits small data sets (up to about 100 MB). Measure your own workload before switching.

> **key:** G1 divides the heap into regions and collects a chosen set of them per pause, picking the old regions with the most garbage first and sizing work to a pause goal. ZGC does nearly all work concurrently and pauses for well under a millisecond, in exchange for CPU and heap headroom.

**Quiz:** A team lowers `-XX:MaxGCPauseMillis` from 200 to 20 on a G1 service. What should they expect?
A. Pauses are now guaranteed to stay under 20 ms
B. G1 switches to concurrent compaction
C. Nothing, because the goal only affects full GCs
D. G1 uses a smaller young generation and less work per pause, so pauses shrink but collections become more frequent and total GC overhead can rise

*Answer:* D. G1 uses a smaller young generation and less work per pause, so pauses shrink but collections become more frequent and total GC overhead can rise. The pause goal steers how much G1 does per pause, mainly via young generation size and how many old regions join a mixed collection. Less work per pause means more pauses. The guide stresses it is a goal met with high probability, not a hard limit.

## Lesson 15: Diagnosing GC problems: logs, headroom and allocation rate

When a service on a garbage-collected runtime misbehaves, GC is a common suspect and a common scapegoat. Start by measuring three things from the collector's own logs (`GODEBUG=gctrace=1` in Go, `-Xlog:gc` on the JVM):

1. **Heap after each collection**: the live set. The line `127->128->64 MB` in Go, or `240M->129M` in G1.
2. **Share of time or CPU in GC**: Go's `21%` field; total pause time over wall time on the JVM.
3. **Pause durations**: each stop-the-world phase, plus anything else that stops threads, such as time-to-safepoint (lesson 10).

Then match the symptom.

**Animation: From symptom to fix**
1. Live set growing after every collection, whatever the heap size: something reachable is accumulating. No collector setting fixes a leak (lesson 1).
2. Live set flat but GC busy: too little headroom for the allocation rate (lesson 7). Raise GOGC or the heap size, or allocate less.
3. Long individual pauses: a stop-the-world collector with a big live set, or threads slow to reach safepoints. Consider G1 or ZGC tuning, or a concurrent collector.

**Allocate less** is often the cheapest fix, because every byte not allocated is a byte no collector must ever handle. Go's compiler helps automatically with **escape analysis**: if it can prove a value never outlives its function, the value goes on the stack and the GC never sees it. `go build -gcflags=-m` prints its decisions:

```
package main

type point struct{ x, y int }

var sink *point

func local() int {
	p := point{1, 2} // used only here
	return p.x + p.y
}

func escapes() {
	p := &point{3, 4} // stored in a global: outlives the call
	sink = p
}

func buffer() int {
	b := make([]byte, 4096) // constant size, does not leave the function
	return len(b)
}

func main() {
	_ = local()
	escapes()
	_ = buffer()
}
```
*Three allocations: one used locally, one stored in a global, one constant-size buffer that never leaves its function.*

```
./main.go:13:7: &point{...} escapes to heap
./main.go:18:11: make([]byte, 4096) does not escape
./main.go:24:9: &point{...} escapes to heap
./main.go:25:12: make([]byte, 4096) does not escape
```
*Real output from Go 1.24 (inlining lines trimmed). The point stored in `sink` escapes to the heap; the 4 KiB buffer does not.*

This changed the lesson 12 experiment completely. In the first version of that program the 4 KiB buffer was only used inside the loop, so it did not escape and lived on the stack: allocating 781 MiB of buffers caused no extra collections at all, only the 4 cycles needed while the 64 MiB live set was built. Adding one line that stored each buffer in a global (`sink = b`) made the buffers escape, and the same run took 17 cycles.

**Animation: GC cycles for the same loop, depending on escape analysis**
1. Real gctrace counts, GOGC=100, GOMAXPROCS=2. Same work, same 781 MiB of buffers: 4 cycles versus 17.

Other practical points:

- **Containers.** GOGC alone knows nothing about the container's memory limit. Go's GC guide recommends `GOMEMLIMIT` when the program is the only user of a fixed memory reservation, such as a web service in a container, with 5 to 10 percent of headroom left for memory the Go runtime does not know about. It also warns against using the limit to dodge out-of-memory errors when the live heap is already close to the environment's limit.
- **Pauses hit the tail.** Every request that arrives during a pause waits for it, so GC shows up in p99 and p99.9 latency long before it shows in averages. The *Tail latency (p99, p99.9) and coordinated omission* course covers why load testers can hide exactly these stalls.
- **Forking servers in Python.** Call `gc.freeze()` just before `fork()` so the cycle collector does not touch shared pages in the children (lesson 3).

> **key:** Measure first: live set after GC, share of time in GC, and pause lengths. A rising live set is a leak; a busy GC with a flat live set needs headroom or less allocation; long pauses call for a concurrent collector or a look at time-to-safepoint.

**Quiz:** A Go service in a container with a 1 GiB memory limit has a steady live heap of about 550 MiB and runs with the default `GOGC=100`. It is occasionally killed for exceeding the limit. What is the best first change?
A. Set `GOGC=200` so collections are less frequent
B. Set `GOGC=off`
C. Set `GOMEMLIMIT` to about 920 MiB (5 to 10 percent below the limit) so the collector works harder as the heap nears it
D. Call `runtime.GC()` after every request

*Answer:* C. Set `GOMEMLIMIT` to about 920 MiB (5 to 10 percent below the limit) so the collector works harder as the heap nears it. With GOGC=100 the heap target is about twice the live heap, about 1.1 GiB, which is past the container limit. A memory limit makes the GC collect before reaching it while keeping GOGC's behaviour when memory is plentiful. Raising GOGC or turning it off makes the heap even larger, and forcing GC per request wastes CPU.

**Quiz:** A Java service's heap after each full collection grows from 1.1 GB to 1.4 GB to 1.8 GB over a day, and pauses get longer. Which action addresses the cause?
A. Switch from G1 to ZGC
B. Increase the maximum heap size
C. Take heap dumps or a heap profile at two points in time and find which objects are accumulating and what holds them
D. Lower MaxGCPauseMillis

*Answer:* C. Take heap dumps or a heap profile at two points in time and find which objects are accumulating and what holds them. A rising live set after full collections means reachable objects are accumulating: a leak. Another collector or a bigger heap only delays the failure. Comparing heap snapshots shows which object types grow and which references keep them reachable, such as an unbounded cache or a listener list.

## Sources

- [Go: A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)
- [Go runtime source: mgc.go (collector overview)](https://github.com/golang/go/blob/master/src/runtime/mgc.go)
- [Go runtime source: mbarrier.go (hybrid write barrier)](https://github.com/golang/go/blob/master/src/runtime/mbarrier.go)
- [Clements and Hudson: Eliminate STW stack re-scanning (Go proposal 17503)](https://github.com/golang/proposal/blob/master/design/17503-eliminate-rescan.md)
- [Go runtime package docs (GOGC, GOMEMLIMIT, gctrace)](https://pkg.go.dev/runtime)
- [Go 1.8 release notes (GC pauses)](https://go.dev/doc/go1.8)
- [Go 1.14 release notes (asynchronous preemption)](https://go.dev/doc/go1.14)
- [CPython InternalDocs: Garbage collector design](https://github.com/python/cpython/blob/main/InternalDocs/garbage_collector.md)
- [Python docs: gc module](https://docs.python.org/3/library/gc.html)
- [Oracle HotSpot GC Tuning Guide: Garbage-First (G1) Garbage Collector](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html)
- [Oracle HotSpot GC Tuning Guide: The Z Garbage Collector](https://docs.oracle.com/en/java/javase/25/gctuning/z-garbage-collector1.html)
- [JEP 333: ZGC, a Scalable Low-Latency Garbage Collector](https://openjdk.org/jeps/333)
- [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
- [JEP 189: Shenandoah, a Low-Pause-Time Garbage Collector](https://openjdk.org/jeps/189)
- [JEP 312: Thread-Local Handshakes](https://openjdk.org/jeps/312)
- [HotSpot Glossary of Terms](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)
- [Dijkstra, Lamport, Martin, Scholten, Steffens: On-the-fly garbage collection (EWD520)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD05xx/EWD520.html)
- [Wilson: Uniprocessor Garbage Collection Techniques (survey)](https://www.cs.cmu.edu/~fp/courses/15411-f14/misc/wilson94-gc.pdf)
- [Appel: Garbage Collection Can Be Faster Than Stack Allocation (1987)](https://www.cs.princeton.edu/~appel/papers/45.pdf)
- [Hertz and Berger: Quantifying the Performance of Garbage Collection vs. Explicit Memory Management (2005)](https://people.cs.umass.edu/~emery/pubs/gcvsmalloc.pdf)
- [McCarthy: Recursive Functions of Symbolic Expressions (1960)](https://www-formal.stanford.edu/jmc/recursive.pdf)
- [Boehm: Conservative GC pros and cons](https://www.hboehm.info/gc/conservative.html)
- [V8 blog: Trash talk, the Orinoco garbage collector](https://v8.dev/blog/trash-talk)
- [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)
