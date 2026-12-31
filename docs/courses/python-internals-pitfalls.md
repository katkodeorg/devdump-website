# Python pitfalls from the inside: data model, scoping, GIL, asyncio

Spot Python bugs that read correctly: shared defaults, closures, is versus ==, truthiness, regex and JSON traps, leaked resources, GIL races, asyncio tasks, version drift and tests that cannot fail.

Systems foundations · Core · 24 lessons · about 360 minutes · https://devdump.katkode.com/courses/python-internals-pitfalls

Why it matters: Mutable defaults, late-binding closures, identity vs equality, generator exhaustion, thread-safety myths and forgotten awaits all come straight from how CPython evaluates code; knowing the internals is how you spot them in review.

Prerequisites: [Reviewing AI-generated code: the bugs that look right](https://devdump.katkode.com/courses/reviewing-ai-generated-code.md)

## What you will learn

- Explain from the data model why aliasing, shared defaults and late-binding closures happen, and fix each
- Predict UnboundLocalError and except-as deletion from Python's compile-time scope rules
- Spot misuse of is, broken __eq__/__hash__ contracts and mutation during iteration in a diff
- Catch iterator exhaustion, silent zip truncation, truthiness, float, string, regex, JSON and datetime bugs
- Explain why the GIL does not make read-modify-write safe and how start methods change process state
- Review asyncio code for unawaited coroutines, blocking calls, dropped tasks and swallowed cancellation
- Find leaked resources, missing timeouts, version-drift syntax and tests that pass for the wrong reason
- Apply a 23-point Python review checklist with python -X dev -W error, Ruff and a CI version matrix

## Lesson 1: Assignment never copies: names, objects and aliasing

Ask an assistant for a 3x3 game board and you may get `board = [[0] * 3] * 3`. It prints as three rows of zeros and it passes a test that only reads the board. The first write shows the problem: setting one cell changes a whole column. *Reviewing AI-generated code: the bugs that look right* showed the symptom; this lesson explains the data-model rule behind it and finds the same rule in other one-liners.

This course is about bugs like that one: code that reads correctly, survives a quick test, and fails because of a rule in how CPython (the reference Python interpreter, the one you get from python.org) evaluates it. Every example was run on Python 3.15.2 and the output is pasted unchanged. Where behavior changed between versions, the version is named.

```
# An assistant wrote this to build a 3x3 game board.
board = [[0] * 3] * 3
board[0][0] = 1
print(board)
print([id(row) == id(board[0]) for row in board])

# Fix: build a new inner list on every iteration.
board = [[0] * 3 for _ in range(3)]
board[0][0] = 1
print(board)

$ python3.15 l01_alias.py
[[1, 0, 0], [1, 0, 0], [1, 0, 0]]
[True, True, True]
[[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```
*The list of lists bug. id() returns an object's identity; all three rows have the same one.*

The rule behind it comes from the [data model](https://docs.python.org/3/reference/datamodel.html#objects-values-and-types): every value is an **object** with an identity, a type and a value, and a **name** (a variable) is only a reference to an object. Assignment binds a name to an object; it never copies the object.

Sequence repetition follows the same rule. The [standard types page](https://docs.python.org/3/library/stdtypes.html#common-sequence-operations) says that in `s * n` the items of `s` "are not copied; they are referenced multiple times", and uses `[[]] * 3` as its example. So `[[0] * 3] * 3` is an outer list holding three references to one inner list.

**Animation: Three slots, one row object**
1. The outer list has three slots. Each slot is a reference, and all three point at the same inner list object.
2. board[0][0] = 1 writes into that one object, so reading through any slot shows the 1.
3. The comprehension evaluates [0] * 3 once per iteration, so each slot gets its own list. Only row 0 changes.

The same sharing hides in other one-liners. [`dict.fromkeys(keys, value)`](https://docs.python.org/3/library/stdtypes.html#dict.fromkeys) stores one value object under every key, and the docs warn that "all of the values refer to just a single instance". A shallow copy (`dict(d)`, `d.copy()`, `list(xs)`, `xs[:]`) makes a new outer container but keeps references to the same inner objects; only [`copy.deepcopy`](https://docs.python.org/3/library/copy.html) copies recursively.

```
# "Group users by team": every team starts with an empty list.
groups = dict.fromkeys(["red", "blue"], [])
groups["red"].append("ana")
print(groups)

groups = {team: [] for team in ["red", "blue"]}
groups["red"].append("ana")
print(groups)

$ python3.15 l01_fromkeys.py
{'red': ['ana'], 'blue': ['ana']}
{'red': ['ana'], 'blue': []}
```
*Every team shares one list until you build one list per key.*

```
import copy
config = {"name": "svc", "ports": [80]}
shallow = dict(config)        # same as config.copy()
deep = copy.deepcopy(config)
shallow["ports"].append(443)
print(config["ports"], deep["ports"])
print(shallow["ports"] is config["ports"], deep["ports"] is config["ports"])

$ python3.15 l01_copy.py
[80, 443] [80]
True False
```
*A shallow copy shares the nested list; deepcopy does not.*

**Predict:** A helper does `tags += [new]` on a list it received as a parameter, then returns `tags`. Does the caller's list change?

*Answer:* Yes. For a list, `+=` calls `__iadd__`, which extends the list in place and returns the same object. The [augmented assignment rules](https://docs.python.org/3/reference/simple_stmts.html#augmented-assignment-statements) say the operation is performed in place when possible. `tags = tags + [new]` would build a new list instead. With a tuple the in-place step can still run before the assignment fails, which is why `t[1] += [2]` raises TypeError *and* changes the list inside the tuple (the [Programming FAQ](https://docs.python.org/3/faq/programming.html#why-does-a-tuple-i-item-raise-an-exception-when-the-addition-works) explains the two steps).

```
def add_tag(tags, new):
    tags += [new]          # looks like it builds a new list
    return tags

original = ["a"]
result = add_tag(original, "b")
print(original, result, original is result)

t = ("x", [1])
try:
    t[1] += [2]
except TypeError as e:
    print("TypeError:", e)
print(t)

$ python3.15 l01_iadd.py
['a', 'b'] ['a', 'b'] True
TypeError: 'tuple' object does not support item assignment
('x', [1, 2])
```
*In-place += mutates the caller's list. On a tuple item it mutates, then raises.*

Two more ways to share one object. `a = b = []` binds both names to the same list; it is not two empty lists. And caches alias across calls: `functools.lru_cache` hands every caller the *same* returned object. The [lru_cache docs](https://docs.python.org/3/library/functools.html#functools.lru_cache) say it "doesn't make sense to cache ... functions that need to create distinct mutable objects on each call". If one caller edits a cached dict, every later caller sees the edit. Return an immutable value (a tuple, a frozen dataclass) or copy before mutating.

```
from functools import lru_cache

a = b = []
a.append(1)
print("a = b = []:", b)

@lru_cache
def default_settings():
    return {"retries": 3, "timeout": 30}

s = default_settings()
s["retries"] = 0                    # one caller tweaks "its" copy
print("next caller gets:", default_settings())

$ python3.15 e0_cache.py
a = b = []: [1]
next caller gets: {'retries': 0, 'timeout': 30}
```
*The chained assignment made one list. The cached settings dict was changed by one caller and returned, changed, to the next.*

> **key:** Assignment, argument passing, `* n` repetition, `fromkeys` and shallow copies all share objects. When a reviewed change mutates something, ask who else holds a reference to it.

> **tip:** In review, look for `[[...]] * n`, `[{}] * n`, `dict.fromkeys(..., [])`, `.copy()` on nested data, and functions that mutate a parameter and also return it (the caller cannot tell whether a copy was made).

**Quiz:** `grid = [[None] * 4] * 2` then `grid[1][3] = 'x'`. What does `grid` hold?
A. `[[None, None, None, 'x'], [None, None, None, 'x']]`
B. `[[None, None, None, None], [None, None, None, 'x']]`
C. A TypeError, because lists of lists cannot be repeated
D. `[[None, None, None, 'x']]`

*Answer:* A. `[[None, None, None, 'x'], [None, None, None, 'x']]`. The outer `* 2` copies the reference to the one inner list, so both rows are the same object and the write shows in both. Build rows with a comprehension: `[[None] * 4 for _ in range(2)]`. The inner `[None] * 4` is fine because None is immutable.

**Quiz:** Which change makes `cfg2 = dict(cfg1); cfg2['hosts'].append('b')` leave `cfg1` alone?
A. Use `cfg1.copy()` instead of `dict(cfg1)`
B. Use `cfg2 = cfg1`
C. Use `copy.deepcopy(cfg1)`
D. Use `dict.fromkeys(cfg1)`

*Answer:* C. Use `copy.deepcopy(cfg1)`. `dict()` and `.copy()` are both shallow: the new dict holds the same list object. `deepcopy` copies the nested list too. Plain assignment copies nothing, and `fromkeys` throws the values away.

## Lesson 2: Defaults are evaluated once: the shared default argument

Here is a function that adds items to a shopping cart, with an empty cart as the default. The first call returns `['apple']`. The second call, for what should be a new customer, returns `['apple', 'pear']`.

The [function definition rules](https://docs.python.org/3/reference/compound_stmts.html#function-definitions) are explicit: "Default parameter values are evaluated from left to right when the function definition is executed. This means that the expression is evaluated once, when the function is defined, and that the same pre-computed value is used for each call." A module-level `def` statement is executed at import time (a nested `def` runs each time its enclosing function does); it builds a function object and stores the default values on it, in `__defaults__`.

```
def add_item(item, cart=[]):
    cart.append(item)
    return cart

print(add_item("apple"))
print(add_item("pear"))          # a new customer?
print(add_item.__defaults__)     # the one list, stored on the function

def add_item_fixed(item, cart=None):
    if cart is None:
        cart = []
    cart.append(item)
    return cart

print(add_item_fixed("apple"), add_item_fixed("pear"))

$ python3.15 l02_default.py
['apple']
['apple', 'pear']
(['apple', 'pear'],)
['apple'] ['pear']
```
*The default list lives on the function object and keeps growing. The None sentinel makes a fresh list per call.*

**Animation: Where the default list lives**
1. Executing def evaluates [] once and stores it in __defaults__. No call has happened yet.
2. First call: cart is bound to the stored list, not to a new one.
3. append mutates the stored object, so the default itself now contains 'apple'.
4. Second call: cart is the same object again. The state of the first caller leaks into the second.

The [Programming FAQ](https://docs.python.org/3/faq/programming.html#why-are-default-values-shared-between-objects) gives the fix used above: default to `None` and create the mutable object inside the body. Sometimes the sharing is deliberate (a cache), but then it should be written as an explicit module-level dict or `functools.cache`, not hidden in a signature.

The rule is not limited to lists. Any expression in a default runs once, including calls. A default of `datetime.now()` is the time the module was imported, forever.

```
import time
from datetime import datetime

def log(msg, when=datetime.now()):
    return f"{when:%H:%M:%S} {msg}"

print(log("start"))
time.sleep(2)
print(log("two seconds later"))

$ python3.15 l02_time.py
04:27:54 start
04:27:54 two seconds later
```
*Two seconds apart, same timestamp: the default was computed when def ran.*

Classes have the same trap in a different place. A mutable value assigned in the class body is a **class attribute**, one object shared by every instance, unless `__init__` assigns a new one to `self`. The [dataclasses docs](https://docs.python.org/3/library/dataclasses.html#mutable-default-values) explain that dataclasses store defaults as class attributes too, so `@dataclass` raises ValueError for an unhashable default and points you to `field(default_factory=list)`. Since 3.11 that check looks for any unhashable value, on the assumption that unhashable means mutable; before 3.11 it only rejected list, dict and set.

```
from dataclasses import dataclass, field

try:
    @dataclass
    class Cart:
        items: list = []
except ValueError as e:
    print("ValueError:", e)

@dataclass
class Cart:
    items: list = field(default_factory=list)

a, b = Cart(), Cart()
a.items.append("apple")
print(a, b)

class Session:
    history = []                 # class attribute: one list for the class
    def visit(self, page):
        self.history.append(page)

s1, s2 = Session(), Session()
s1.visit("/home")
print(s2.history, Session.history is s1.history)

$ python3.15 l02_dataclass.py
ValueError: mutable default <class 'list'> for field items is not allowed: use default_factory
Cart(items=['apple']) Cart(items=[])
['/home'] True
```
*Dataclasses catch the list default; a plain class attribute does not.*

A related once-only object: `@lru_cache` on a method. The [lru_cache docs](https://docs.python.org/3/library/functools.html#functools.lru_cache) say "If a method is cached, the self instance argument is included in the cache" and that the cache "keeps references to the arguments and return values". The cache lives on the class's function, so every instance passed in stays alive until its entry is evicted or the cache is cleared; with maxsize=None, as long as the class does. The same once-only rule covers `ContextVar("tags", default=[])`: one list shared by every context.

```
import gc, weakref
from functools import lru_cache

class Repo:
    @lru_cache(maxsize=None)
    def lookup(self, key):
        return key.upper()

r = Repo()
r.lookup("a")
ref = weakref.ref(r)
del r
gc.collect()
print("instance still alive:", ref() is not None)
print(Repo.lookup.cache_info())

$ python3.15 e1_method.py
instance still alive: True
CacheInfo(hits=0, misses=1, maxsize=None, currsize=1)
```
*After del and a full collection, the weak reference still resolves: the class-level cache holds the instance.*

```
from contextvars import ContextVar
from functools import lru_cache

request_tags: ContextVar[list] = ContextVar("request_tags", default=[])


class Repo:
    @lru_cache(maxsize=None)
    def lookup(self, key):
        return key.upper()

$ ruff check --output-format concise --select B019,B039 cache.py
cache.py:4:69: B039 Do not use mutable data structures for `ContextVar` defaults
cache.py:8:5: B019 Use of `functools.lru_cache` or `functools.cache` on methods can lead to memory leaks
Found 2 errors.
```
*Ruff B019 flags lru_cache on methods and B039 a mutable ContextVar default (Ruff 0.17 in a local virtual environment).*

> **warn:** The dataclass check is partial: a mutable but hashable default (an instance of an ordinary class that does not define `__eq__`) passes it and is still shared.

> **key:** Anything to the right of `=` in a `def` line, or a mutable value in a class body, is created once. Use `None` plus a body check, or `default_factory`.

**Quiz:** Which signature has the shared-default bug?
A. `def f(n, limit=10):`
B. `def f(n, opts={}):` where the body does `opts.setdefault('retries', 3)`
C. `def f(n, seen=frozenset()):`
D. `def f(n, sep=','):`

*Answer:* B. `def f(n, opts={}):` where the body does `opts.setdefault('retries', 3)`. The dict is created once and `setdefault` mutates it, so the first call changes the default for all later calls. Ints, strings and frozensets are immutable, so sharing one object is harmless.

**Quiz:** A reviewer sees `def log(msg, at=time.time()):`. What does `at` hold on a call made an hour after start-up?
A. The time of that call
B. None until the first call
C. A new value every second
D. The time the def statement executed, usually import time

*Answer:* D. The time the def statement executed, usually import time. The default expression ran once when the def executed. Write `at=None` and `at = time.time() if at is None else at` in the body.

## Lesson 3: Closures capture variables, not values

An assistant builds one callback per button in a loop: `[lambda: print('clicked', i) for i in range(3)]`. Calling them prints `clicked 2` three times.

A function that uses a name from an enclosing function is a **closure**. CPython does not copy the value into the closure. It stores the variable itself in a **cell**, a small box that both the outer scope and the inner function point to. The inner function reads the cell when it runs, so it sees whatever the variable holds at call time. The [Programming FAQ](https://docs.python.org/3/faq/programming.html#why-do-lambdas-defined-in-a-loop-with-different-values-all-return-the-same-result) calls this out for lambdas in a loop.

```
# Build one callback per button.
handlers = [lambda: print("clicked", i) for i in range(3)]
for h in handlers:
    h()

print(handlers[0].__code__.co_freevars)          # names read from an enclosing scope
print(handlers[0].__closure__[0].cell_contents)  # the shared cell, after the loop

handlers = [lambda i=i: print("clicked", i) for i in range(3)]
for h in handlers:
    h()

$ python3.15 l03_late.py
clicked 2
clicked 2
clicked 2
('i',)
2
clicked 0
clicked 1
clicked 2
```
*co_freevars lists names read from an enclosing scope; __closure__ holds their cells. After the loop the one cell holds 2.*

**Animation: Three lambdas share one cell**
1. During the comprehension, i lives in one cell. Each lambda gets a reference to that cell, not to the current number.
2. The loop keeps rebinding i in the same cell: 1, then 2.
3. Calling any lambda later reads the cell and finds 2.
4. Fix: lambda i=i: evaluates i at definition time and stores it as that lambda's own default (lesson 2's rule, used on purpose).

Fixes: bind the value as a default (`lambda i=i: ...`), use `functools.partial(print, 'clicked', i)`, or call a factory function that takes `i` as a parameter (each call gets its own cell). The same bug appears with callbacks registered in a loop, threads started with a lambda target, and closures appended to a list in a `for` loop.

Generator expressions mix both behaviors. The [reference](https://docs.python.org/3/reference/expressions.html#generator-expressions) says the iterable in the leftmost `for` clause is evaluated immediately; everything else (conditions, later `for` clauses, the output expression) runs lazily when values are pulled.

**Predict:** `limit = 10; nums = [5, 20, 8]; small = (n for n in nums if n < limit)`, then `limit = 6; nums = []`, then `list(small)`. What prints?

*Answer:* `[5]`. `nums` was evaluated when the generator was created, so the original three numbers are still iterated. `limit` is looked up only when each value is tested, by which time it is 6, so only 5 passes. An assistant that builds a generator, then changes a filter variable before consuming it, ships exactly this.

```
limit = 10
nums = [5, 20, 8]
small = (n for n in nums if n < limit)   # genexp: nothing runs yet
limit = 6
nums = []
print(list(small))

$ python3.15 l03_genexp.py
[5]
```
*Leftmost iterable: evaluated now. The filter: evaluated later.*

A last scope rule surprises people who write config classes. The [execution model](https://docs.python.org/3/reference/executionmodel.html#resolution-of-names) says names defined in a class block are not visible in nested scopes, and that "this includes comprehensions and generator expressions". The leftmost iterable is the exception again, because it is evaluated in the class scope.

```
class Config:
    base = 10
    try:
        scaled = [base * k for k in range(3)]
    except NameError as e:
        print("NameError:", e)
    first = [k for k in range(base)][:3]   # outermost iterable is fine
print(Config.first)

$ python3.15 l03_classscope.py
NameError: name 'base' is not defined
[0, 1, 2]
```
*base is invisible inside the comprehension body but fine as the outermost iterable.*

> **key:** A closure reads the variable when it runs. If you need the value at creation time, bind it explicitly with a default or a factory.

**Quiz:** `tasks = [threading.Thread(target=lambda: upload(path)) for path in paths]` with three paths. What is the risk?
A. None: each lambda copies path when created
B. A SyntaxError, since lambdas cannot be thread targets
C. Threads that start after the comprehension finishes all upload the last path
D. Each thread uploads every path

*Answer:* C. Threads that start after the comprehension finishes all upload the last path. The lambdas share the comprehension's `path` cell. A thread that runs after the loop has moved on reads a later value. Use `target=upload, args=(path,)`, which evaluates `path` now.

## Lesson 4: Local by compilation: UnboundLocalError and except-as

A function prints a global counter and then increments it. It crashes on the *print* line, before the increment ever runs:

`UnboundLocalError: cannot access local variable 'count' where it is not associated with a value`

Python decides which names are local when it **compiles** the function, not when it runs it. The [execution model](https://docs.python.org/3/reference/executionmodel.html#resolution-of-names) puts it this way: if a name binding operation occurs anywhere within a code block, all uses of the name within the block are treated as references to the current block. `count += 1` is a binding, so `count` is local in the whole function, including the line above it.

```
count = 0

def record():
    print("before:", count)   # reads the global... or does it?
    count += 1

try:
    record()
except UnboundLocalError as e:
    print("UnboundLocalError:", e)

print(record.__code__.co_varnames)   # the compiler made count a local

$ python3.15 l04_unbound.py
UnboundLocalError: cannot access local variable 'count' where it is not associated with a value
('count',)
```
*co_varnames lists the function's locals: the compiler put count there.*

You can see the decision in the bytecode (the instructions the compiler produced; the [dis module](https://docs.python.org/3/library/dis.html) prints them). Both reads use `LOAD_FAST...` instructions, which read a local slot in the frame, never `LOAD_GLOBAL`. Exact opcode names change between versions; 3.15 prints these.

```
import dis
count = 0
def record():
    print("before:", count)
    count += 1
dis.dis(record)

$ python3.15 l04_dis.py
  3           RESUME                   0

  4           LOAD_GLOBAL              1 (print + NULL)
              LOAD_CONST               0 ('before:')
              LOAD_FAST_CHECK          0 (count)
              CALL                     2
              POP_TOP

  5           LOAD_FAST_BORROW         0 (count)
              LOAD_SMALL_INT           1
              BINARY_OP               13 (+=)
              STORE_FAST               0 (count)
              LOAD_COMMON_CONSTANT     7 (None)
              RETURN_VALUE
```
*Python 3.15.2 bytecode. LOAD_FAST_CHECK raises UnboundLocalError if the local slot is still empty.*

**Animation: Compile time decides, run time fails**
1. The compiler scans the whole function body first and finds count += 1, an assignment.
2. So the symbol table marks count as local everywhere in record(), including the earlier print.
3. At run time the print reads the local slot, which is empty, and raises. The global count is never consulted.

The fixes depend on intent. `global count` rebinds the module variable (usually a sign the state belongs in an object). For a variable of an enclosing function, `nonlocal` does the same job, which is how a counter closure works. The [Programming FAQ](https://docs.python.org/3/faq/programming.html#why-am-i-getting-an-unboundlocalerror-when-the-variable-has-a-value) walks through both.

```
def make_counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc

c = make_counter()
print(c(), c(), c())

$ python3.15 l04_nonlocal.py
1 2 3
```
*nonlocal binds the enclosing function's n, so the closure can update it.*

A rarer version hides in exception handlers. The [try statement reference](https://docs.python.org/3/reference/compound_stmts.html#except-clause) says a name bound by `except E as N` is cleared at the end of the except clause, as if the block ended with `del N` (this breaks a reference cycle between the exception, its traceback and the frame). If the same name was assigned before the try, it is deleted too.

**Predict:** `err = None`, then `try: int('x')` / `except ValueError as err: pass`, then `return err`. What happens?

*Answer:* UnboundLocalError on `return err`. The handler bound `err` to the exception and then deleted it at the end of the clause, so the earlier `err = None` is gone too. Copy the exception to a different name inside the block (`saved = err`) if you need it later.

```
def load():
    err = None
    try:
        int("x")
    except ValueError as err:
        pass
    return err

try:
    print(load())
except UnboundLocalError as e:
    print("UnboundLocalError:", e)

$ python3.15 l04_except.py
UnboundLocalError: cannot access local variable 'err' where it is not associated with a value
```
*The except clause deleted err, including the value assigned before the try.*

> **key:** Any assignment, augmented assignment, `for` target, `import`, `def`, `class`, `with ... as` or `except ... as` anywhere in a function makes that name local to the whole function.

**Quiz:** Which function raises UnboundLocalError when called (with `total = 0` at module level)?
A. `def f():
    print(total)
    for total in range(3): pass`
B. `def f(): return total + 1`
C. `def f():
    global total
    total += 1`
D. `def f(total=total): return total`

*Answer:* A. `def f():
    print(total)
    for total in range(3): pass`. The `for` loop binds `total`, so it is local in the whole function and the earlier print finds an empty slot. The version that only returns `total + 1` just reads the global; the `global total` version rebinds the module variable; the parameter-default version copies the global at def time.

## Lesson 5: is versus ==: identity, caches and NaN

`==` asks whether two objects have equal *values* (it calls `__eq__`). `is` asks whether they are the *same object* (same identity). The [comparisons reference](https://docs.python.org/3/reference/expressions.html#is-not) defines `x is y` as true if and only if x and y are the same object. For `None` and other singletons, `is` is the right test because identity cannot be overridden, while `==` calls the class's `__eq__`, which NumPy arrays and ORM columns redefine; that is why `if x is None` is correct. For numbers and strings `is` is the wrong test.

Generated code sometimes uses `is` as a "fast" equality check. It often passes tests because CPython reuses objects for some values. The [C API docs for PyLong_FromLong](https://docs.python.org/3/c-api/long.html#c.PyLong_FromLong) describe this as a CPython implementation detail: an array of preallocated int objects, so creating an int in that range returns the existing object.

```
def same_status(a, b):
    return a is b            # generated "fast path"

x = int("200"); y = int("200")
print(same_status(x, y))
x = int("1000"); y = int("1000")
print(same_status(x, y), x == y)
s = "".join(["ab", "c"]); t = "abc"
print(s is t, s == t)

$ python3.15 l05_is.py
True
True True
False True
```
*On 3.15, 200 and 1000 come from the small-int cache, so is looks like it works. A string built at run time is a different object.*

The cache range changed in Python 3.15. The 3.14 C API page says integers between -5 and 256; the 3.15 page says between -5 and 1024 (in the source, `_PY_NSMALLPOSINTS` is 1025). The [literals section of the reference](https://docs.python.org/3/reference/expressions.html#literals-and-object-identity) warns that the boundary between small and large integers "has already changed in the past". So the same `is` check can pass on 3.15 and fail on 3.14, as this run shows:

```
import sys
codes = [int(s) for s in ("200", "404", "1000", "2000")]
print(sys.version.split()[0], [c is int(str(c)) for c in codes])

$ python3.14 l05_versions.py; python3.15 l05_versions.py
3.14.6 [True, False, False, False]
3.15.2 [True, True, True, False]
```
*404 and 1000 are cached on 3.15, not on 3.14. 2000 is cached on neither. A test suite on 3.15 can hide a bug that production on 3.14 hits.*

**Animation: Which ints are preallocated**
1. Python 3.14: ints from -5 to 256 are preallocated. int('404') builds a new object, so status is 404 is False.
2. Python 3.15: the cache runs to 1024, so the same buggy is check is now True for 404 and 1000.
3. Never rely on either: the range is an implementation detail. Compare numbers with ==.

CPython helps a little: comparing with a *literal* using `is` emits a SyntaxWarning at compile time (the reference shows the same message). It cannot warn when both sides are variables, which is the common case in generated code.

```
status = int("404")
if status is 404:
    print("not found")
else:
    print("no match")

$ python3.15 - < l05_warn.py
<stdin>:2: SyntaxWarning: "is" with 'int' literal. Did you mean "=="?
not found
```
*Run from stdin, so the warning names <stdin>. Note that the branch still took the 'not found' path on 3.15.*

Equality has its own traps. Floating-point NaN (not a number) is not equal to itself, as IEEE 754 requires and the [value comparison rules](https://docs.python.org/3/reference/expressions.html#value-comparisons) state. But containers check identity before equality: the [membership rules](https://docs.python.org/3/reference/expressions.html#membership-test-details) define `x in y` for lists, tuples, sets and dicts as `any(x is e or x == e for e in y)`. So the *same* NaN object is found and a *different* NaN is not.

```
nan = float("nan")
print(nan == nan)
print(nan in [nan])                  # containment checks identity first
print([nan] == [nan])
print(float("nan") in [float("nan")])
print(len({nan, nan}), len({float("nan"), float("nan")}))

$ python3.15 l05_nan.py
False
True
True
False
1 2
```
*Results depend on whether the two NaNs are the same object.*

Finally, `bool` is a subclass of `int`, and `True == 1 == 1.0` with equal hashes. As dict keys they are the same key: the first key object is kept and the last value wins.

```
flags = {1: "one", True: "yes", 1.0: "float one"}
print(flags)
print(True == 1, hash(True) == hash(1), isinstance(True, int))
print(sum([True, True, False]))

$ python3.15 l05_true1.py
{1: 'float one'}
True True True
2
```
*Three 'different' keys collapse into one entry.*

> **key:** Use `is` only for singletons (`None`, sentinels you created with `object()`, enum members). Use `==` for every value comparison, and treat NaN, `True`/`1` and mixed numeric keys as special cases.

**Quiz:** A test runs on Python 3.15 and passes: `assert response.status is 404`, where status comes from `int(header)`. What is the most accurate review comment?
A. Fine: small ints are always cached
B. It fails on 3.15 because is never works for ints
C. Fine, but slower than ==
D. It passes only because 3.15 caches ints up to 1024; on 3.14 it fails. Use ==

*Answer:* D. It passes only because 3.15 caches ints up to 1024; on 3.14 it fails. Use ==. The 3.15 C API docs give the cache range as -5 to 1024; 3.14's gives -5 to 256. Identity of equal ints is an implementation detail, so the assertion is wrong on every version even when it passes.

**Quiz:** `xs = [float('nan')]`. Which expression is True?
A. `xs[0] == xs[0]`
B. `xs[0] in xs`
C. `float('nan') in xs`
D. `xs.count(float('nan')) == 1`

*Answer:* B. `xs[0] in xs`. Membership and count check identity before equality, so the very same object is found. A new NaN is a different object and NaN never equals anything, so `in` and `count` miss it, and `==` on the same NaN is False.

## Lesson 6: Truthiness and conversions: when 0, 'false' and NaN mislead

A generated `connect(host, timeout=None)` starts with `timeout = timeout or 30`. The caller passes `timeout=0`, meaning "do not wait", and gets a 30 second wait instead. The line reads like "use the default if none was given", but that is not what it says.

`if x:` and `x or y` call `bool(x)`. The [truth value testing rules](https://docs.python.org/3/library/stdtypes.html#truth-value-testing) list what is false: `None` and `False`, the zero of every numeric type (`0`, `0.0`, `0j`, `Decimal(0)`, `Fraction(0, 1)`) and every empty sequence or collection. Any other object is true unless its class defines `__bool__` (or `__len__`) to say otherwise. And `x or y` does not return a bool: the [expressions reference](https://docs.python.org/3/reference/expressions.html#boolean-operations) says it evaluates x, returns x if x is true, and otherwise evaluates and returns y.

```
def connect(host, timeout=None):
    timeout = timeout or 30          # 0 means "do not wait"
    return f"{host}: timeout={timeout}"

cfg = {"port": 0, "retries": 0}      # 0 = pick a free port, never retry
port = cfg.get("port") or 8080
retries = cfg.get("retries") or 3
print(connect("db", timeout=0), port, retries)

def connect_fixed(host, timeout=None):
    if timeout is None:
        timeout = 30
    return f"{host}: timeout={timeout}"

print(connect_fixed("db", timeout=0), cfg.get("port", 8080))

$ python3.15 n1_or.py
db: timeout=30 8080 3
db: timeout=0 0
```
*0 is a real timeout, port and retry count, and all three are replaced. Testing is None, or using get with a default, keeps them.*

**Animation: Truth testing, or-defaults and is None, value by value**
1. Eight values a config loader or parser can produce. Columns: bool(v), the result of v or 30, and v is None. Every cell was computed by running Python 3.15.
2. bool(v): zero, the empty string, the empty list, None and a childless Element are false. The strings 'false' and '0' and NaN are true.
3. v or 30 returns v when it is truthy (shown as v) and 30 otherwise. The 0, empty string and empty list rows were real values, and all three were replaced.
4. v is None is True in exactly one row. When None means 'not given', this is the test that keeps 0, '' and [] intact.

The reverse trap is `bool()` on text. `bool(s)` asks only whether the string is empty, so `"false"`, `"0"` and `"no"` are all True. Environment variables, query parameters and config files are strings, which makes `DEBUG = bool(os.environ.get("DEBUG", False))` a common generated line that is always on once the variable is set.

argparse has the same trap with `type=bool`, and its [docs](https://docs.python.org/3/library/argparse.html#type) warn that bool() "is not recommended as a type converter. All it does is convert empty strings to False and non-empty strings to True." The old helper `distutils.util.strtobool` is still suggested by models, but distutils was removed in 3.12 ([PEP 632](https://peps.python.org/pep-0632/) lists strtobool among the functions "you will need to reimplement").

**Predict:** The process runs with `DEBUG=false` in its environment. What is `bool(os.environ.get("DEBUG", False))`, and what does argparse give for `--verbose False` with `type=bool`?

*Answer:* Both are True. `os.environ.get` returns the string 'false', which is non-empty. argparse passes the string 'False' to bool(), with the same result. Only an empty string would give False.

```
import argparse, os

os.environ["DEBUG"] = "false"
DEBUG = bool(os.environ.get("DEBUG", False))
print("DEBUG:", DEBUG, "| bool('0'):", bool("0"))

p = argparse.ArgumentParser()
p.add_argument("--verbose", type=bool)
print("type=bool:", p.parse_args(["--verbose", "False"]).verbose)

p = argparse.ArgumentParser()
p.add_argument("--verbose", action=argparse.BooleanOptionalAction)
print("BooleanOptionalAction:", p.parse_args(["--no-verbose"]).verbose)

def parse_flag(s):
    v = s.strip().lower()
    if v in {"1", "true", "yes", "on"}: return True
    if v in {"0", "false", "no", "off", ""}: return False
    raise ValueError(f"not a boolean: {s!r}")

print("parse_flag:", parse_flag(os.environ["DEBUG"]))
try:
    from distutils.util import strtobool
except ModuleNotFoundError as e:
    print("ModuleNotFoundError:", e)

$ python3.15 n1_bool.py
DEBUG: True | bool('0'): True
type=bool: True
BooleanOptionalAction: False
parse_flag: False
ModuleNotFoundError: No module named 'distutils'
```
*Parse an explicit set of spellings and reject anything else. For command-line flags, BooleanOptionalAction (3.9) gives --verbose and --no-verbose.*

Two more conversions hide inside the bool type. **bool is a subclass of int**, so `isinstance(True, int)` is True and an int check accepts `True` as 1. The [stdtypes docs](https://docs.python.org/3/library/stdtypes.html#boolean-type-bool) say relying on this "is discouraged". And `~` is integer bitwise inversion: `~True` is `-2`, which is truthy, so `if ~is_admin:` lets admins through. Since 3.12 it emits a DeprecationWarning, and the docs say it "will raise an error in Python 3.16". (In NumPy and pandas, `~mask` on a boolean array is correct; on a Python bool it is not.)

**NotImplemented is not a bool.** An `__eq__` returns `NotImplemented` to let Python try the other operand. Code that tests that raw value in an `if` was silently true for years; [What's New in 3.14](https://docs.python.org/3/whatsnew/3.14.html) made it a TypeError (DeprecationWarning since 3.9). `raise NotImplemented` (instead of `NotImplementedError`) fails too, because NotImplemented is not an exception.

```
def set_retries(n):
    if not isinstance(n, int):
        raise TypeError("retries must be an int")
    return n

print("accepted:", set_retries(True))
is_admin = True
print("~is_admin:", ~is_admin, "| not is_admin:", not is_admin)

class Money:
    def __init__(self, cents): self.cents = cents
    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return self.cents == other.cents

m = Money(5)
try:
    if m.__eq__(5):                      # helper code testing the raw result
        print("equal")
except TypeError as e:
    print("TypeError:", e)
try:
    raise NotImplemented
except TypeError as e:
    print("TypeError:", e)

$ python3.15 - < n1_boolint.py
accepted: True
<stdin>:8: DeprecationWarning: Bitwise inversion '~' on bool is deprecated and will be removed in Python 3.16. This returns the bitwise inversion of the underlying int object and is usually not what you expect from negating a bool. Use the 'not' operator for boolean negation or ~int(x) if you really want the bitwise inversion of the underlying int.
~is_admin: -2 | not is_admin: False
TypeError: NotImplemented should not be used in a boolean context
TypeError: exceptions must derive from BaseException
```
*True passes the int check, ~ on a bool warns and gives -2, and both NotImplemented mistakes are TypeErrors on 3.15.*

**float() accepts NaN and infinity.** The [float() docs](https://docs.python.org/3/library/functions.html#float) say the input may represent "a NaN (not-a-number), or positive or negative infinity", in any case, with surrounding whitespace and underscores allowed. Every comparison with NaN is False, so a range check written as "reject if below 0 or above the limit" lets `"nan"` straight through. Infinity is caught by the upper bound here, but only because there is one. `json.loads` also accepts `NaN` by default (lesson 13).

```
import math

def parse_price(text):
    price = float(text)
    if price < 0 or price > 10_000:
        raise ValueError("out of range")
    return price

for s in ["19.99", "nan", "inf", " -NaN ", "1_000"]:
    try:
        print(repr(s), "->", parse_price(s))
    except ValueError as e:
        print(repr(s), "->", e)

def parse_price_fixed(text):
    price = float(text)
    if not math.isfinite(price) or not 0 <= price <= 10_000:
        raise ValueError(f"bad price: {text!r}")
    return price

try:
    parse_price_fixed("nan")
except ValueError as e:
    print(e)

$ python3.15 n1_nan.py
'19.99' -> 19.99
'nan' -> nan
'inf' -> out of range
' -NaN ' -> nan
'1_000' -> 1000.0
bad price: 'nan'
```
*Both NaN spellings pass the original range check. math.isfinite rejects NaN and both infinities before the range test.*

A last group of one-liners that are truthy by accident:

- `if s.find("x"):` is False when the match is at index 0 and True when there is no match (`find` returns -1). The [docs](https://docs.python.org/3/library/stdtypes.html#str.find) say to use `in` for a substring test.
- `role in ("admin")` is a substring test: parentheses alone do not make a tuple, so `"adm"` matches. `method == "GET" or "HEAD"` is always truthy, because `"HEAD"` is a non-empty string.
- `f"exports/{user.team}.csv"` writes `exports/None.csv` when team is unset.
- An ElementTree Element with no children is falsy, so `root.find("b") or default` throws away a found `<b/>`. Since 3.12 this warns ([ElementTree docs](https://docs.python.org/3/library/xml.etree.elementtree.html)); test `is not None`.

```
import xml.etree.ElementTree as ET

role = "adm"
print("in ('admin'):", role in ("admin"), "| in ('admin',):", role in ("admin",))
method = "DELETE"
print("== 'GET' or 'HEAD':", bool(method == "GET" or "HEAD"))

name = "readme.md"
print("find at 0:", bool(name.find("readme")), "| find missing:", bool(name.find("x")))

class User:
    team = None
print("path:", f"exports/{User.team}.csv")

root = ET.fromstring("<cfg><b/></cfg>")
node = root.find("b") or "MISSING"
print("find() or default:", node)
if (node := root.find("b")) is not None:
    print("is not None:", node.tag)

$ python3.15 - < n1_misc.py
in ('admin'): True | in ('admin',): False
== 'GET' or 'HEAD': True
find at 0: False | find missing: True
path: exports/None.csv
<stdin>:16: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
find() or default: MISSING
is not None: b
```
*Each buggy line runs without an exception and gives the wrong answer; only the Element case warns. The last line is the fix.*

```
def load(cfg, method):
    port = cfg.get("port") or 8080
    if method == "GET" or method == "HEAD":
        return port
    raise NotImplemented

$ ruff check --output-format concise --select F901,PLR1714 truthy.py
truthy.py:3:8: PLR1714 Consider merging multiple comparisons: `method in {"GET", "HEAD"}`.
truthy.py:5:11: F901 [*] `raise NotImplemented` should be `raise NotImplementedError`
Found 2 errors.
[*] 1 fixable with `--fix` (1 unsafe fix available with `--fix --unsafe-fixes`).
```
*Ruff F901 flags raise NotImplemented. PLR1714 suggests rewriting repeated == as in, which steers code toward a real set or tuple. No stable rule flags the 0-replaced-by-or line; that one is review.*

> **warn:** `role in ("admin")` in an authorization check is a correctness bug that becomes a privilege bug. Access-control review belongs to *Secure code review: spot the bug in Python, Go, JS, C and Rust*; here the point is how the expression evaluates.

> **key:** Before trusting `if x:` or `x or default`, ask which falsy values are legitimate. When None means missing, test `is None`. Parse booleans and numbers from text explicitly, and reject NaN with `math.isfinite`.

**Quiz:** `connect("db", timeout=0)` runs `timeout = timeout or 30`. What timeout is used?
A. 0, because 0 was passed explicitly
B. 30, because 0 is falsy and or returns its second operand
C. False, because or returns a bool
D. It raises TypeError because 0 is not None

*Answer:* B. 30, because 0 is falsy and or returns its second operand. or returns its first operand if that is truthy, otherwise its second operand. 0 is falsy, so the result is 30. It never converts to bool and never raises. Use `if timeout is None: timeout = 30`.

**Quiz:** A handler parses `price = float(text)`. Which check rejects `float('nan')`?
A. `if price < 0 or price > 10_000: reject`
B. `if not price: reject`
C. `if price == float('nan'): reject`
D. `if not math.isfinite(price): reject`

*Answer:* D. `if not math.isfinite(price): reject`. Every ordered comparison with NaN is False, so the range check passes. NaN is truthy, and NaN is not equal even to itself. math.isfinite is False for NaN and both infinities.

## Lesson 7: Hash and equality: the contract dicts and sets rely on

A dict or set finds a key in two steps: it computes `hash(key)` to choose a slot, then compares candidates with `==`. That only works if equal objects have equal hashes and a key's hash never changes while it is stored. The [`__hash__` docs](https://docs.python.org/3/reference/datamodel.html#object.__hash__) state the one required property: objects which compare equal have the same hash value.

(How slots and probing work is the subject of *Hash table internals: hashing, open addressing, Robin Hood and Swiss tables*; here we only need the two-step lookup.)

To keep the contract safe, Python changes your class when you define `__eq__`: "A class that overrides `__eq__()` and does not define `__hash__()` will have its `__hash__()` implicitly set to None" (same page). Instances become unhashable, and putting one in a set raises TypeError.

```
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)

print(Point.__hash__)
try:
    seen = {Point(1, 2)}
except TypeError as e:
    print("TypeError:", e)

$ python3.15 l06_hash.py
None
TypeError: cannot use 'Point' as a set element (unhashable type: 'Point')
```
*Defining only __eq__ removes the inherited hash. 3.15's message names the set operation.*

A second, quieter bug in that class: `__eq__` reads `other.x` without checking the type. Comparing with None then raises AttributeError instead of returning False. The [data model](https://docs.python.org/3/reference/datamodel.html#object.__eq__) says a rich comparison method should return `NotImplemented` for operands it does not handle; Python then tries the reflected operation and, for `==`, falls back to identity.

```
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)

try:
    print(Point(1, 2) == None)
except AttributeError as e:
    print("AttributeError:", e)

class FixedPoint(Point):
    def __eq__(self, other):
        if not isinstance(other, FixedPoint):
            return NotImplemented   # let the other side try, then fall back
        return (self.x, self.y) == (other.x, other.y)
    def __hash__(self):
        return hash((self.x, self.y))

print(FixedPoint(1, 2) == None, FixedPoint(1, 2) == FixedPoint(1, 2))
print(len({FixedPoint(1, 2), FixedPoint(1, 2)}))

$ python3.15 l06_eqnone.py
AttributeError: 'NoneType' object has no attribute 'x'
False True
1
```
*Return NotImplemented for foreign types and hash the same fields __eq__ compares.*

Now the opposite mistake: a class that *does* define `__hash__` from a mutable field, then mutates it after insertion. The entry is still in the dict, stored in the slot chosen by the old hash.

```
class Key:
    def __init__(self, name): self.name = name
    def __eq__(self, o): return self.name == o.name
    def __hash__(self): return hash(self.name)

k = Key("alice")
cache = {k: "profile"}
k.name = "bob"                      # mutate a field the hash depends on
print(k in cache)                   # looked up in the wrong bucket
print(Key("alice") in cache)        # right bucket, but eq now fails
print(len(cache), list(cache.values()))

$ python3.15 l06_mutkey.py
False
False
1 ['profile']
```
*The entry is unreachable both by the new value and the old one, but still counted.*

**Animation: Looking for a mutated key**
1. Insert: slot = hash('alice') & 7 = 1, so the entry goes in slot 1. (Simplified 8-slot table, PYTHONHASHSEED=0 on 3.15.)
2. k.name = 'bob' changes the object, but the table does not move it. It still sits in slot 1.
3. k in cache hashes 'bob': hash('bob') & 7 = 2. Slot 2 is empty, so the lookup says False.
4. Key('alice') in cache reaches slot 1, but == compares names: 'alice' != 'bob'. False again.

Dataclasses follow the same rules. With the default `eq=True` and `frozen=False`, `@dataclass` sets `__hash__` to None. `frozen=True` generates a hash from the fields and blocks assignment, which is the safe way to get hashable value objects. `unsafe_hash=True` forces a hash on a mutable class, and the name is the warning.

One more hash fact matters in review: str and bytes hashes are salted with a random value per process ([`__hash__` note](https://docs.python.org/3/reference/datamodel.html#object.__hash__), [PYTHONHASHSEED](https://docs.python.org/3/using/cmdline.html#envvar-PYTHONHASHSEED)). Set iteration order therefore changes between runs, while dicts keep insertion order (guaranteed since 3.7).

```
from dataclasses import dataclass

@dataclass
class User:
    id: int
print(User.__hash__)

@dataclass(frozen=True)
class FrozenUser:
    id: int
print({FrozenUser(1), FrozenUser(1)})

$ python3.15 l06_dataclass.py
None
{FrozenUser(id=1)}
```
*Mutable dataclass: no hash. Frozen dataclass: hashable, and equal values collapse.*

```
print(list({"alpha", "beta", "gamma", "delta"}))

$ for i in 1 2 3; do python3.15 l06_order.py; done
['alpha', 'gamma', 'beta', 'delta']
['gamma', 'alpha', 'beta', 'delta']
['alpha', 'gamma', 'beta', 'delta']
```
*The same set literal, three processes, two different orders. Code that takes 'the first element' of a set, or snapshot tests that print a set, are flaky.*

```
from collections import namedtuple
from dataclasses import dataclass

Point = namedtuple("Point", "x y")
Size = namedtuple("Size", "w h")
print(Point(1, 2) == Size(1, 2), Point(1, 2) == (1, 2))

@dataclass(frozen=True)
class P:
    x: int
    y: int

@dataclass(frozen=True)
class S:
    x: int
    y: int

print(P(1, 2) == S(1, 2), P(1, 2) == (1, 2))

$ python3.15 e5_namedtuple.py
True True
False False
```
*namedtuples are tuples, so a Point equals a Size and a plain tuple with the same values. Dataclasses compare only instances of the same class.*

> **key:** If `a == b` then `hash(a) == hash(b)`, and a stored key's hash must not change. Hash exactly the immutable fields that `__eq__` compares, or use `@dataclass(frozen=True)`.

**Quiz:** An assistant adds `__eq__` comparing `self.id` to a class that is used as a dict key elsewhere. What happens at the dict line?
A. TypeError: unhashable type, because defining __eq__ set __hash__ to None
B. Nothing changes; the default hash still works
C. Lookups silently use identity
D. The dict converts keys to strings

*Answer:* A. TypeError: unhashable type, because defining __eq__ set __hash__ to None. The data model sets `__hash__` to None when a class overrides `__eq__` without `__hash__`. Add `def __hash__(self): return hash(self.id)` if id never changes after construction.

**Quiz:** Which test is flaky across runs?
A. `assert list({'b': 1, 'a': 2}) == ['b', 'a']`
B. `assert sorted({'b', 'a'}) == ['a', 'b']`
C. `assert list({'b', 'a'}) == ['b', 'a']`
D. `assert len({'b', 'a'}) == 2`

*Answer:* C. `assert list({'b', 'a'}) == ['b', 'a']`. Set order depends on string hashes, which are salted per process unless PYTHONHASHSEED is fixed. Dicts keep insertion order, and sorting removes the dependence.

## Lesson 8: Changing a collection while you loop over it

"Remove the empty rows" often comes back as a `for` loop that calls `rows.remove(row)`. On `['a', '', '', 'b', '']` it returns `['a', 'b', '']`: one empty string survives, and no error is raised.

The prereq showed this symptom; the cause is that a `for` loop over a list keeps a hidden index. Each step reads `rows[index]` and adds one. Removing an item shifts every later item one place left, so the item that moved into the current position is skipped. And `list.remove(x)` deletes the *first* item equal to x, which may not be the one the loop is looking at.

```
def drop_empty(rows):
    for row in rows:
        if row == "":
            rows.remove(row)
    return rows

print(drop_empty(["a", "", "", "b", ""]))
print([r for r in ["a", "", "", "b", ""] if r != ""])

$ python3.15 l07_remove.py
['a', 'b', '']
['a', 'b']
```
*The loop skips the second empty string. A comprehension builds a new list and has no index to corrupt.*

**Animation: The hidden index meets a shrinking list**
1. Index 0 reads 'a'. Nothing to remove.
2. Index 1 reads ''. remove('') deletes it and everything after shifts left.
3. Index 2 now reads 'b'. The second '' slid into index 1 and was never examined.
4. Index 3 reads ''. remove('') deletes the first '', at index 1, not this one.
5. Index 4 is past the end of the 3-item list, so the loop stops. Result: ['a', 'b', ''].

Dicts and sets fail loudly instead, but only partly. The [dictionary view docs](https://docs.python.org/3/library/stdtypes.html#dictionary-view-objects) say iterating views while adding or deleting entries "may raise a RuntimeError or fail to iterate over all entries". In the run below the first deletion succeeded before the error, so the dict is left half-cleaned. Iterate over a snapshot (`list(d)` or a list of keys to delete) or build a new dict.

```
sessions = {"s1": "expired", "s2": "live", "s3": "expired"}
try:
    for sid, state in sessions.items():
        if state == "expired":
            del sessions[sid]
except RuntimeError as e:
    print("RuntimeError:", e)
print(sessions)

sessions = {"s1": "expired", "s2": "live", "s3": "expired"}
for sid in [s for s, st in sessions.items() if st == "expired"]:
    del sessions[sid]
print(sessions)

$ python3.15 l07_dict.py
RuntimeError: dictionary changed size during iteration
{'s2': 'live', 's3': 'expired'}
{'s2': 'live'}
```
*The first delete happened, then RuntimeError. Collecting the keys first works.*

Two related one-liners. `list.sort()` sorts in place and returns None; the [docs](https://docs.python.org/3/library/stdtypes.html#list.sort) say it does not return the sorted sequence "to remind users that it operates by side effect". `ranked = scores.sort()` therefore binds None. Use `sorted()` for a new list. Both sorts are stable. And default string order is by code point, so uppercase sorts before lowercase; use `key=str.casefold` for human order.

```
scores = [3, 1, 2]
ranked = scores.sort(reverse=True)
print(ranked, scores)
names = ["bob", "Alice", "alan"]
print(sorted(names), sorted(names, key=str.casefold))

$ python3.15 l07_sort.py
None [3, 2, 1]
['Alice', 'alan', 'bob'] ['alan', 'Alice', 'bob']
```
*sort() returns None. Code-point order puts 'Alice' before 'alan'; casefold does not.*

**Predict:** A loop does `for k in d: if bad(k): d.pop(k)` on a 3-key dict where only the *last* key is bad. The deletion happens on the final step. Does it still raise?

*Answer:* Yes. After the body pops the last key, the loop asks the iterator for one more item, and the iterator notices the size changed and raises RuntimeError. Even popping one key and adding another (same size) is caught on 3.15, with the message 'dictionary keys changed during iteration'. The docs promise only that mutation *may* raise or skip entries, so do not reason about which cases happen to work.

```
d = {"a": 1, "b": 2, "c": 3}
try:
    for k in d:
        if k == "c":
            d.pop(k)
    print("no error", d)
except RuntimeError as e:
    print("RuntimeError:", e, d)

d = {"a": 1, "b": 2, "c": 3}
try:
    for k in d:
        if k == "a":
            d.pop(k)
            d["z"] = 0          # size back to 3
    print("no error", d)
except RuntimeError as e:
    print("RuntimeError:", e, d)

$ python3.15 l07_poplast.py
RuntimeError: dictionary changed size during iteration {'a': 1, 'b': 2}
RuntimeError: dictionary keys changed during iteration {'b': 2, 'c': 3, 'z': 0}
```
*Deleting on the last step still raises. Keeping the size constant raises a different message. Both leave the dict modified.*

Ordering has its own trap. `heapq` compares whole entries, so in a `(priority, task)` heap two equal priorities make Python compare the tasks. Dicts do not support `<`, so the push raises TypeError, but only on the first tie, which a small test may never produce. The [heapq docs](https://docs.python.org/3/library/heapq.html#priority-queue-implementation-notes) warn that "Tuple comparison breaks for (priority, task) pairs if the priorities are equal" and recommend an entry count as a tie-breaker. The same rule makes `sorted([3, None, 1])` raise.

```
import heapq, itertools

jobs = []
heapq.heappush(jobs, (1, {"name": "email"}))
try:
    heapq.heappush(jobs, (1, {"name": "backup"}))
except TypeError as e:
    print("TypeError:", e)

jobs, counter = [], itertools.count()
for prio, job in [(1, {"name": "email"}), (1, {"name": "backup"})]:
    heapq.heappush(jobs, (prio, next(counter), job))
print([heapq.heappop(jobs)[2]["name"] for _ in range(2)])
try:
    sorted([3, None, 1])
except TypeError as e:
    print("TypeError:", e)

$ python3.15 e6_heap.py
TypeError: '<' not supported between instances of 'dict' and 'dict'
['email', 'backup']
TypeError: '<' not supported between instances of 'NoneType' and 'int'
```
*The second equal-priority push failed. With a counter between priority and task, ties are broken by insertion order and the dicts are never compared.*

> **key:** Never add or remove items in the collection you are iterating. Build a new one, or iterate over a copy (`for x in list(xs)`).

**Quiz:** Which line correctly removes negative numbers from `xs` in place?
A. `for x in xs:
    if x < 0: xs.remove(x)`
B. `xs[:] = [x for x in xs if x >= 0]`
C. `xs = xs.sort()`
D. `for i in range(len(xs)):
    if xs[i] < 0: del xs[i]`

*Answer:* B. `xs[:] = [x for x in xs if x >= 0]`. Slice assignment replaces the contents of the same list object, so other references see the change. The remove loop skips items; the index loop skips items and then raises IndexError; `sort()` returns None.

## Lesson 9: Code that parses but means something else: commas, prefixes, match

A diff adds a permission to a list. Review sees three strings on three lines, and the tests pass. At run time the list has two items, because one line lost its comma and Python joined two strings into one.

These bugs are not about the data model. The code is valid syntax with a different meaning from the one intended, so nothing fails at import. This lesson collects the ones that show up in generated code: string concatenation, stray commas, missing f prefixes, assert with parentheses, assignment order, for/else, duplicate names and match patterns.

**Adjacent string literals are joined at compile time.** The [expressions reference](https://docs.python.org/3/reference/expressions.html#string-literal-concatenation) says "Multiple adjacent string or bytes literals ... are allowed, and their meaning is the same as their concatenation". This is handy for wrapping long strings and silent when a comma is missing.

**The comma makes a tuple, not the parentheses.** `timeout = 30,` binds the tuple `(30,)`, `return result,` returns a 1-tuple, and `("a")` is just the string `"a"` (a [parenthesized group](https://docs.python.org/3/reference/expressions.html#parenthesized-forms) "cannot end with a comma"; with a comma it is a [tuple display](https://docs.python.org/3/reference/expressions.html#tuple-displays)).

```
ALLOWED = [
    "read",
    "write"      # missing comma
    "admin",
]
print(ALLOWED, len(ALLOWED))

timeout = 30,
print(timeout, type(("a")).__name__, type(("a",)).__name__)

def parse(x):
    result = int(x)
    return result,
print(parse("7") == 7)

$ python3.15 n2_concat.py
['read', 'writeadmin'] 2
(30,) str tuple
False
```
*'write' and 'admin' became one string. The trailing commas turned 30 and the return value into tuples, so parse('7') == 7 is False.*

**A missing f prefix** leaves the braces in the text: `"user {user_id} ok"` is logged literally. **assert with parentheses** asserts a tuple: `assert (cond, "msg")` tests a two-item tuple, which is always true, so the check never fires. CPython emits a SyntaxWarning at compile time, but only when the module is compiled: an imported module whose .pyc is cached shows nothing on later runs, and the warning is easy to miss in test output.

```
def check(user_id, balance):
    assert (balance >= 0, "negative balance")
    return "user {user_id} ok"

print(check(42, -10))

$ python3.15 - < n2_fassert.py
<stdin>:2: SyntaxWarning: assertion is always true, perhaps remove parentheses?
user {user_id} ok
```
*A negative balance passes the assert, and the message keeps its braces. The only signal is a compile-time SyntaxWarning.*

**Assignment targets are bound left to right.** In `a, b = x, y` the right side is evaluated first, and then each target is assigned in order. If a later target's index depends on an earlier target, it sees the new value. The [assignment reference](https://docs.python.org/3/reference/simple_stmts.html#assignment-statements) says overlaps "occur left-to-right, sometimes resulting in confusion", with the example `i, x[i] = 1, 2`, which updates i first and then `x[1]`. The classic generated victim is the in-place swap in cyclic sort ("first missing positive").

**Predict:** `nums = [3, 1, 2]; i = 0`, then `nums[i], nums[nums[i] - 1] = nums[nums[i] - 1], nums[i]`. The intent is to swap nums[0] and nums[2]. What is nums afterwards?

*Answer:* `[2, 3, 2]`. The right side is (2, 3). nums[0] becomes 2 first, and only then is the second index computed as nums[0] - 1 = 1, so 3 lands at index 1. The 1 is lost and the 2 is duplicated.

**Animation: Targets are assigned left to right, one at a time**
1. The goal is to move 3 to index 2 (its value minus one) by swapping nums[0] and nums[2].
2. The right side is evaluated first and packed into a tuple: nums[nums[0] - 1] is nums[2], which is 2, and nums[0] is 3.
3. First target: nums[0] = 2. The store happens now, before the second target's index is computed.
4. Second target: its index nums[i] - 1 is computed only now, from the new nums[0], so 3 is written to index 1 instead of 2.
5. A duplicated 2 and a lost 1. No error, and on some inputs (where nums[i] already sits in place) the line happens to work.
6. Computing the index into a variable first makes both targets refer to fixed positions, and the swap is correct.

```
nums = [3, 1, 2]
i = 0
nums[i], nums[nums[i] - 1] = nums[nums[i] - 1], nums[i]
print("one line:", nums)

nums = [3, 1, 2]
j = nums[i] - 1
nums[i], nums[j] = nums[j], nums[i]
print("index first:", nums)

$ python3.15 n2_swap.py
one line: [2, 3, 2]
index first: [2, 1, 3]
```
*The real run agrees with the trace.*

**for/else**: the else block runs when the loop finishes without `break`, including when the loop body never ran. The [for statement reference](https://docs.python.org/3/reference/compound_stmts.html#the-for-statement) says a break "terminates the loop without executing the else clause's suite". An else on a loop with no break always runs, which is almost never what was meant.

**Duplicate names** keep the last one. A dict display with the same key twice keeps the last value, and a second `def test_parse` in the same class replaces the first. The first test never runs and never fails, so the suite stays green.

```
import unittest

def find_user(users, name):
    for u in users:
        if u == name:
            print("found", u)
            break
    else:
        print("no user named", name)

find_user([], "ana")

settings = {"timeout": 5, "retries": 3, "timeout": 30}
print(settings)

class TestParse(unittest.TestCase):
    def test_parse(self):
        self.assertEqual(int("1"), 2)    # would fail
    def test_parse(self):
        self.assertEqual(int("2"), 2)

r = unittest.main(argv=["x"], exit=False, verbosity=0).result
print("tests run:", r.testsRun, "failures:", len(r.failures))

$ python3.15 n2_dupes.py
no user named ana
{'timeout': 30, 'retries': 3}
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
tests run: 1 failures: 0
```
*The empty loop ran the else block, the dict kept timeout=30, and the failing test was replaced by its twin: one test ran.*

**match: a bare name is a capture pattern.** `case MAX:` does not compare with the constant MAX. The [match reference](https://docs.python.org/3/reference/compound_stmts.html#the-match-statement) says "A capture pattern binds the subject value to a name" and "Capture patterns always succeed", so it matches everything and binds a new local called MAX. [PEP 636](https://peps.python.org/pep-0636/) says a name is compared as a value only when it is dotted (`Limits.MAX`, `Color.RED`). The compiler rejects such a case only when other cases follow it; as the last case it compiles silently.

Two more match rules surprise reviewers: a mapping pattern ignores extra keys, so `case {"type": "ping"}` matches a payload carrying `"admin": True`, and a sequence pattern never matches a `str`, `bytes` or `bytearray`, so `case [cmd, *args]` does not split a command string.

```
MAX = 10

def classify(n):
    match n:
        case 0:
            return "zero"
        case MAX:
            return "max"

print(classify(3), classify(10), "| MAX is still", MAX)

class Limits:
    MAX = 10

def classify_fixed(n):
    match n:
        case 0:
            return "zero"
        case Limits.MAX:
            return "max"
        case _:
            return "other"

print(classify_fixed(3), classify_fixed(10))

def route(msg):
    match msg:
        case {"type": "ping"}:
            return "pong"
        case [cmd, *args]:
            return f"command {cmd}"
        case _:
            return "unknown"

print(route({"type": "ping", "admin": True}), route(["ls", "-l"]), route("ls -l"))

$ python3.15 n2_match.py
max max | MAX is still 10
other max
pong command ls unknown
```
*classify(3) returns 'max'. The dotted name compares; the mapping pattern ignored the extra key; the string fell through to the wildcard.*

```
def classify(n, MAX=10):
    match n:
        case MAX:
            return "max"
        case 0:
            return "zero"

$ python3.15 - < n2_match_err.py
  File "<stdin>", line 3
SyntaxError: name capture 'MAX' makes remaining patterns unreachable
```
*If the capture case is not last, compilation fails, which is the only time the compiler helps.*

```
import unittest

ALLOWED = [
    "read",
    "write"
    "admin",
]
SETTINGS = {"timeout": 5, "timeout": 30}


def check(user_id, balance):
    assert (balance >= 0, "negative balance")
    for u in ALLOWED:
        print(u)
    else:
        print("done")
    return "user {user_id} ok"


class TestParse(unittest.TestCase):
    def test_parse(self):
        self.assertEqual(int("1"), 1)

    def test_parse(self):
        self.assertEqual(int("2"), 2)

$ ruff check --output-format concise --select ISC,F631,F601,F811,PLW0120 parses.py
parses.py:5:5: ISC004 Unparenthesized implicit string concatenation in collection
parses.py:8:27: F601 Dictionary key literal `"timeout"` repeated
parses.py:12:5: F631 Assert test is a non-empty tuple, which is always `True`
parses.py:15:5: PLW0120 [*] `else` clause on loop without a `break` statement; remove the `else` and dedent its contents
parses.py:24:9: F811 Redefinition of unused `test_parse` from line 21: `test_parse` redefined here
Found 5 errors.
[*] 1 fixable with `--fix` (1 unsafe fix available with `--fix --unsafe-fixes`).
```
*Ruff flags the missing comma (ISC004), the assert tuple, the repeated key, the useless loop else and the redefined test. The missing f prefix is RUF027, a preview rule. Nothing flags the swap or case MAX as the last case.*

> **key:** When a line looks like it says one thing, check what the parser built: count list items, look for trailing commas, check every string for a missing f, and treat a bare name after `case` as an assignment.

**Quiz:** Which `case` line compares the subject with the constant `MAX = 10`?
A. `case MAX:`
B. `case Limits.MAX:` (with `class Limits: MAX = 10`)
C. `case (MAX):`
D. `case MAX if True:`

*Answer:* B. `case Limits.MAX:` (with `class Limits: MAX = 10`). Only dotted names are value patterns. `case MAX:` and `case (MAX):` are capture patterns that bind any subject to MAX; adding a guard that is always true changes nothing.

**Quiz:** A diff shows a list of five permission strings, but `len(PERMS)` is 4 and nothing errors. What is the most likely cause?
A. One line is missing its comma, so two adjacent strings were concatenated
B. A duplicate string was removed by Python
C. A trailing comma made one entry a tuple
D. The list was created with [x] * 4

*Answer:* A. One line is missing its comma, so two adjacent strings were concatenated. Adjacent string literals are joined at compile time. Lists do not deduplicate, a trailing comma inside a list adds no tuple, and nothing here multiplies a list. Ruff ISC004 flags it.

## Lesson 10: Iterators run once: exhaustion, laziness and silent truncation

An **iterable** is anything you can loop over (a list, a dict, a file). An **iterator** is the object that does the looping: it remembers its position, hands out the next item each time `next()` is called, and then stays exhausted. The [glossary](https://docs.python.org/3/glossary.html#term-iterator) says that once an iterator is exhausted, further `next()` calls keep raising StopIteration, and that looping over it again "will just return the same exhausted iterator object used in the previous iteration pass, making it appear like an empty container."

In Python 3, `map`, `filter`, `zip`, `reversed`, generator expressions, generator functions and file objects all return iterators. Code that treats them like lists breaks on the second pass.

```
def load_prices():
    return map(float, ["9.5", "12.0", "3.25"])

prices = load_prices()
print("max:", max(prices))
print("total:", sum(prices))      # second pass over the same iterator

prices = list(load_prices())
print("max:", max(prices), "total:", sum(prices))

$ python3.15 l08_exhaust.py
max: 12.0
total: 0
max: 12.0 total: 24.75
```
*max() consumed the iterator; sum() got nothing and returned 0. No error.*

**Animation: One cursor, shared by every consumer**
1. nums = iter([1, 5, 8, 2, 9]). The cursor starts before the first item.
2. any(n > 4 for n in nums) pulls 1 (no), then 5 (yes) and stops early.
3. The caller still holds nums, now positioned after 5. list(nums) returns [8, 2, 9].
4. After that, the iterator is exhausted: every later loop sees nothing.

```
nums = iter([1, 5, 8, 2, 9])
print(any(n > 4 for n in nums))   # stops at the first match
print(list(nums))                  # what is left

$ python3.15 l08_any.py
True
[8, 2, 9]
```
*Short-circuiting consumers leave the iterator part-way through.*

**Predict:** `ids = (n * 2 for n in range(10))`. What does `6 in ids, 6 in ids` evaluate to?

*Answer:* `(True, False)`. The first `in` pulls 0, 2, 4, 6 and stops. The second continues from 8 and runs to the end without seeing 6. Afterwards `list(ids)` is empty. Membership tests on a generator consume it.

```
ids = (n * 2 for n in range(10))
print(6 in ids, 6 in ids)
print(list(ids))

$ python3.15 l08_in.py
True False
[]
```
*Each in test resumes where the previous one stopped.*

`zip` has a quieter failure. It stops when the *shortest* input runs out, so a missing row upstream silently drops data. Since 3.10, [`zip(..., strict=True)`](https://docs.python.org/3/library/functions.html#zip) raises ValueError on a length mismatch; the docs note that without it "any bug that results in iterables of different lengths will be silenced". Since 3.14, `map()` accepts `strict=True` as well.

```
names = ["ana", "bo", "cy"]
emails = ["ana@x.io", "bo@x.io"]          # one row missing upstream
print(list(zip(names, emails)))
try:
    print(list(zip(names, emails, strict=True)))
except ValueError as e:
    print("ValueError:", e)

$ python3.15 l08_zip.py
[('ana', 'ana@x.io'), ('bo', 'bo@x.io')]
ValueError: zip() argument 2 is shorter than argument 1
```
*Default zip drops 'cy'. strict=True turns the data bug into an error.*

`itertools.groupby` is lazy in two ways that surprise. It starts a new group every time the key changes, so the [docs](https://docs.python.org/3/library/itertools.html#itertools.groupby) say the input "needs to already be sorted on the same key function". And the groups share one underlying iterator: "when the groupby() object is advanced, the previous group is no longer visible", so `list(groupby(...))` keeps the keys and empties the groups.

**Predict:** `groupby(["a1", "b1", "a2"], key=lambda e: e[0])`, with each group turned into a list as it is produced. How many groups come out?

*Answer:* Three: ('a', ['a1']), ('b', ['b1']) and ('a', ['a2']). groupby does not collect equal keys from across the input; it only splits where the key changes. Sort by the same key first.

```
from collections import defaultdict
from itertools import groupby

events = ["a1", "b1", "a2"]
print([(k, list(g)) for k, g in groupby(events, key=lambda e: e[0])])
print([(k, list(g)) for k, g in groupby(sorted(events), key=lambda e: e[0])])
groups = list(groupby(sorted(events), key=lambda e: e[0]))
print([(k, list(g)) for k, g in groups])

def last(xs, k):
    return xs[-k:]
print(last([1, 2, 3], 2), last([1, 2, 3], 0), [1, 2, 3][len([1, 2, 3]) - 0:])

seen = defaultdict(list)
if seen["missing"]:                 # a read that inserts
    pass
print(dict(seen), len(seen))

$ python3.15 e7_groupby.py
[('a', ['a1']), ('b', ['b1']), ('a', ['a2'])]
[('a', ['a1', 'a2']), ('b', ['b1'])]
[('a', []), ('b', [])]
[2, 3] [1, 2, 3] []
{'missing': []} 1
```
*Unsorted input gives a repeated key; listing groupby first leaves empty groups. Also: xs[-0:] is the whole list, and reading a missing defaultdict key inserts it.*

> **tip:** Two neighbours of these bugs: a 'last k items' helper written as `xs[-k:]` returns everything when k is 0 (`-0` is `0`), and `d[key]` on a `defaultdict` inside a membership-style check inserts the key, changing `len(d)` and any JSON output. Use `xs[len(xs) - k:]` and `key in d`. Ruff B031 flags reuse of a groupby group.

> **warn:** A function that returns a generator looks identical, at the call site, to one that returns a list. When the result is used twice (a length check then a loop, a max then a sum, logging then processing), make it a list once.

> **key:** Iterators are single-pass and shared. Materialize with `list()` when you need two passes, and use `zip(strict=True)` when lengths must match.

**Quiz:** `rows = csv.reader(f)`; then `if not any(rows): return`; then `for r in rows: ...`. What is the bug?
A. None; any() does not consume rows
B. csv.reader returns a list, so it is fine
C. any() raises on a reader object
D. any() consumes rows up to the first truthy row, so the loop skips it (and every row before it)

*Answer:* D. any() consumes rows up to the first truthy row, so the loop skips it (and every row before it). csv.reader is an iterator. any() pulls rows until it finds a truthy one and stops; the loop then resumes after it. Read into a list first, or restructure so one loop does both jobs.

## Lesson 11: Numbers: binary floats, rounding, floor division and big ints

Recall from the prereq that `0.1 + 0.2 == 0.3` is False in Python, as in every language that uses IEEE 754 binary floating point. A Python float is a 64-bit double: 1 sign bit, 11 exponent bits and 52 fraction bits. Most decimal fractions have no exact binary form, so 0.1 is stored as the nearest double. The [floating-point tutorial](https://docs.python.org/3/tutorial/floatingpoint.html) prints the exact stored value: `0.1000000000000000055511151231257827021181583404541015625`.

**Animation: The bits behind 0.1 + 0.2**
1. 0.1 is a repeating binary fraction, cut off after 52 fraction bits and rounded up (the last bits are ...1010).
2. 0.2 has the same fraction bits and an exponent one higher. It carries the same rounding error, doubled.
3. The sum is rounded to the nearest double again. Its last fraction bits are ...0100.
4. The nearest double to 0.3 ends in ...0011: one unit in the last place lower. The two doubles differ, so == is False.

```
from decimal import Decimal
print(0.1 + 0.2 == 0.3, 0.1 + 0.2)
print(Decimal(0.1))                 # the double nearest to 0.1, exactly
print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))
print(sum([0.1] * 10), __import__("math").fsum([0.1] * 10))
import math
print(math.isclose(0.1 + 0.2, 0.3))

$ python3.15 l09_float.py
False 0.30000000000000004
0.1000000000000000055511151231257827021181583404541015625
True
1.0 1.0
True
```
*Decimal(0.1) shows the stored double exactly. Decimal('0.1') is exact decimal. math.isclose compares with a tolerance.*

The fix depends on the domain. For money, use `decimal.Decimal` built from *strings* (Decimal(0.1) faithfully copies the float's error) or integer cents. For measurements, compare with [`math.isclose`](https://docs.python.org/3/library/math.html#math.isclose). For long sums, `math.fsum` tracks lost low-order bits.

A version note: since 3.12 the built-in `sum()` of floats uses Neumaier compensated summation ([What's New in 3.12](https://docs.python.org/3/whatsnew/3.12.html)). So `sum([0.1] * 10)` is 1.0 on 3.12 and later and 0.9999999999999999 on 3.11, while a hand-written `+=` loop is still uncompensated on every version.

```
import sys
vals = [0.1] * 10
total = 0.0
for v in vals:
    total += v                 # the hand-written loop an assistant often emits
print(sys.version.split()[0], sum(vals), total)

$ python3.11 l09_sum.py; python3.15 l09_sum.py
3.11.9 0.9999999999999999 0.9999999999999999
3.15.2 1.0 0.9999999999999999
```
*sum() changed in 3.12; the manual loop did not. Rewriting sum() as a loop changes results.*

Rounding is the next surprise. [`round()`](https://docs.python.org/3/library/functions.html#round) rounds halfway cases to the even neighbor (banker's rounding), so `round(2.5)` is 2. And `round(2.675, 2)` gives 2.67, which the docs explain: 2.675 is stored as a double slightly below 2.675. For half-up rounding of decimal amounts use `Decimal.quantize` with `ROUND_HALF_UP`.

```
print(round(0.5), round(1.5), round(2.5), round(3.5))
print(round(2.675, 2))
from decimal import Decimal, ROUND_HALF_UP
print(Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))
print(Decimal(2.675))

$ python3.15 l09_round.py
0 2 2 4
2.67
2.68
2.67499999999999982236431605997495353221893310546875
```
*Half to even for integers; the stored value decides for 2.675.*

Integer division differs from C, Java, Go and JavaScript's `Math.trunc`. The [numeric types table](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex) says `//` is always rounded towards minus infinity, and the [binary arithmetic rules](https://docs.python.org/3/reference/expressions.html#binary-arithmetic-operations) say `%` takes the sign of its second operand, keeping `(a // b) * b + a % b == a`. `int(x)` truncates towards zero. Code ported from another language, or a formula for 'minutes and seconds' applied to a negative offset, gives different answers.

```
print(7 // 2, -7 // 2, int(-7 / 2))
print(7 % 3, -7 % 3, 7 % -3)
import math
print(math.fmod(-7, 3))
# "minutes and seconds" from a negative offset
offset = -90
print(divmod(offset, 60))

$ python3.15 l09_div.py
3 -4 -3
1 2 -2
-1.0
(-2, 30)
```
*-7 // 2 is -4 but int(-7 / 2) is -3. divmod(-90, 60) is (-2, 30), not (-1, -30).*

Python ints have no overflow, but two edges remain. Converting an int above 2^53 through float loses precision silently (a double has 53 significant bits). And since 3.11 (also backported to the 3.7 to 3.10 security releases of September 2022), converting between int and decimal str is limited to 4300 digits by default, to mitigate the denial-of-service bug CVE-2020-10735; the [limit docs](https://docs.python.org/3/library/stdtypes.html#int-max-str-digits) list what is affected. Power-of-two bases (hex, octal, binary) are not limited.

```
import sys
n = 10 ** 5000
print(sys.get_int_max_str_digits())
try:
    s = str(n)
except ValueError as e:
    print("ValueError:", e)
try:
    int("9" * 5000)
except ValueError as e:
    print("ValueError:", e)
print(len(hex(n)))       # power-of-two bases are not limited

$ python3.15 l09_bigint.py
4300
ValueError: Exceeds the limit (4300 digits) for integer string conversion; use sys.set_int_max_str_digits() to increase the limit
ValueError: Exceeds the limit (4300 digits) for integer string conversion: value has 5000 digits; use sys.set_int_max_str_digits() to increase the limit
4155
```
*str() and int() of a 5000-digit number raise ValueError; hex() is fine.*

```
import math
big = 2 ** 53
print(float(big) == float(big + 1))
print(int(float("9007199254740993")), int("9007199254740993"))
print(int(2.9), int(-2.9), math.floor(-2.9))

$ python3.15 l09_floatint.py
True
9007199254740992 9007199254740993
2 -2 -3
```
*Above 2^53, float() rounds to an even neighbor; int(str) is exact.*

Three more number traps from generated code. `math.isclose(x, 0)` is False for every non-zero x: the [math docs](https://docs.python.org/3/library/math.html#math.isclose) explain it "is computed as abs(x) <= rel_tol * abs(x)" and say to "add an appropriate positive abs_tol argument". `int(a / b)` sends big ints through a float (true division always returns a float), so use `a // b` or `divmod`. And Decimal does not mix with float: `Decimal("0.1") == 0.1` is False (the [decimal docs](https://docs.python.org/3/library/decimal.html#decimal.FloatOperation) say mixed comparisons are exact, and the float is not exactly 0.1), and adding the two raises TypeError.

```
import math
from decimal import Decimal

residual = 1e-12
print(math.isclose(residual, 0.0), math.isclose(residual, 0.0, abs_tol=1e-9))

a = 10**17 + 1
print(int(a / 1), a // 1)

print(Decimal("0.1") == 0.1, Decimal(0.1))
try:
    Decimal("19.99") + 0.01
except TypeError as e:
    print("TypeError:", e)

$ python3.15 e8_num.py
False True
100000000000000000 100000000000000001
False 0.1000000000000000055511151231257827021181583404541015625
TypeError: unsupported operand type(s) for +: 'decimal.Decimal' and 'float'
```
*isclose needs abs_tol near zero; int(a / 1) lost the last digit; Decimal refuses float arithmetic.*

> **key:** Floats are binary approximations; `round` is half-to-even; `//` and `%` floor towards minus infinity; JSON or float round-trips of big ints lose digits. Use Decimal from strings for money and `isclose` for comparisons.

**Quiz:** An invoice total uses `round(subtotal * 1.0825, 2)` with float inputs. What should the reviewer ask for?
A. Nothing; round() rounds half up
B. Use int() instead of round()
C. Decimal amounts built from strings and an explicit rounding mode such as ROUND_HALF_UP
D. Multiply by 100 and use //

*Answer:* C. Decimal amounts built from strings and an explicit rounding mode such as ROUND_HALF_UP. round() rounds halfway cases to even, and float inputs are already off by a tiny amount, so cents can flip. Decimal from strings with quantize and a stated rounding mode is exact and auditable.

**Quiz:** What does `-7 // 2` evaluate to in Python?
A. -4
B. -3
C. -3.5
D. 3

*Answer:* A. -4. Floor division rounds towards minus infinity, so -3.5 becomes -4. C, Java and Go integer division truncate towards zero and give -3, which is what `int(-7 / 2)` returns in Python.

## Lesson 12: Strings: strip sets, split rules, digits and the UTF-8 default

`'report.txt'.rstrip('.txt')` returns `'repor'`. The argument to `strip`, `lstrip` and `rstrip` is not a suffix; it is a *set of characters*. The [str.strip docs](https://docs.python.org/3/library/stdtypes.html#str.strip) say "The chars argument is not a prefix or suffix; rather, all combinations of its values are stripped." Since 3.9, [`removeprefix` and `removesuffix`](https://docs.python.org/3/library/stdtypes.html#str.removesuffix) remove an exact string once.

```
filename = "report.txt"
print(filename.rstrip(".txt"))          # meant: drop the extension
print("data.json".rstrip(".json"), "notes.txt".rstrip(".txt"))
print(filename.removesuffix(".txt"))
url = "https://shop.example"
print(url.lstrip("https://"), url.removeprefix("https://"))

$ python3.15 l10_strip.py
repor
data notes
report
op.example shop.example
```
*rstrip eats every trailing character in the set {., t, x}. lstrip('https://') eats the leading 'sh' of 'shop' too.*

**Animation: rstrip('.txt') walks left while the character is in the set**
1. Start at the right end. The set is {'.', 't', 'x'}: order and repeats in the argument do not matter.
2. t, x, t and . are all in the set, so all four are stripped.
3. The next character, t from 'report', is in the set too. Stripped.
4. r is not in the set, so stripping stops. Result: 'repor'. removesuffix('.txt') would have removed exactly four characters.

`split` has two algorithms. With no argument, runs of whitespace count as one separator and leading or trailing whitespace produces no empty strings. With an explicit separator, [consecutive delimiters are not grouped](https://docs.python.org/3/library/stdtypes.html#str.split) and each one delimits an empty string. Splitting an empty string gives `['']` with a separator and `[]` without, so `len(line.split(','))` is 1 for an empty line.

```
line = "  ana   42  "
print(line.split(" "))
print(line.split())
print("".split(","), "".split())

$ python3.15 l10_split.py
['', '', 'ana', '', '', '42', '', '']
['ana', '42']
[''] []
```
*split(' ') keeps empty fields; split() does not.*

Validation with `isdigit()` before `int()` is a classic generated pattern, and it is wrong in both directions. [`str.isdigit`](https://docs.python.org/3/library/stdtypes.html#str.isdigit) is true for characters with Unicode Numeric_Type Digit or Decimal, which includes superscripts like '²' that int() rejects. `isdecimal()` is closer, but both reject strings that [`int()`](https://docs.python.org/3/library/functions.html#int) accepts: a leading sign, surrounding whitespace and single underscores between digits ('-1', ' 42', '1_000'). The reliable check is `try: int(s)` / `except ValueError`.

```
for s in ["42", "²", "٣", "4.0", "-1"]:
    try:
        v = int(s)
    except ValueError:
        v = "ValueError"
    print(repr(s), s.isdigit(), s.isdecimal(), v)

$ python3.15 l10_digit.py
'42' True True 42
'²' True False ValueError
'٣' True True 3
'4.0' False False ValueError
'-1' False False -1
```
*'²'.isdigit() is True but int('²') fails. int() accepts Arabic-Indic digits and a sign.*

`len()` counts code points, not bytes and not user-perceived characters. 'café' can be 4 or 5 code points depending on whether é is one precomposed character or e plus a combining accent, and the two strings are not equal until normalized. Normalization, case folding and confusable characters are owned by *Encodings, parsers and Unicode attacks*; here, remember that byte limits must be checked on `s.encode('utf-8')`.

```
s = "café"
d = "cafe\u0301"                 # e followed by a combining accent
print(len(s), len(d), s == d)
print(len(s.encode("utf-8")), len(d.encode("utf-8")))
import unicodedata
print(unicodedata.normalize("NFC", d) == s)
print("ﬁ".upper(), len("ﬁ".upper()))

$ python3.15 l10_len.py
4 5 False
5 6
True
FI 2
```
*Same visible text, different lengths and not equal until NFC. Uppercasing the ligature makes two characters.*

A 3.15 change affects every `open()` without `encoding=`. Before 3.15, the default text encoding was the locale's (on Windows usually a legacy code page). [PEP 686](https://peps.python.org/pep-0686/) made UTF-8 mode the default in 3.15, and [What's New in 3.15](https://docs.python.org/3/whatsnew/3.15.html) recommends always passing an explicit encoding for compatibility across versions. The [io docs](https://docs.python.org/3/library/io.html#io-text-encoding) describe `-X warn_default_encoding`, which emits EncodingWarning wherever the default is used.

```
import sys, locale
print(sys.version.split()[0], "utf8_mode:", sys.flags.utf8_mode, "locale:", locale.getencoding())
with open("note.txt", "w") as f:            # no encoding= argument
    f.write("naïve café")
print(open("note.txt", "rb").read())

$ LC_ALL=en_US.ISO8859-1 python3.14 l10_encoding.py; LC_ALL=en_US.ISO8859-1 python3.15 l10_encoding.py
3.14.6 utf8_mode: 0 locale: ISO8859-1
b'na\xefve caf\xe9'
3.15.2 utf8_mode: 1 locale: ISO8859-1
b'na\xc3\xafve caf\xc3\xa9'
```
*Same script, same Latin-1 locale: 3.14 writes Latin-1 bytes, 3.15 writes UTF-8. A file written by one may not read back on the other.*

> **key:** strip takes a character set; split() and split(sep) differ; isdigit is not 'int() will work'; len counts code points; and always pass `encoding=` to open().

**Quiz:** Which call reliably removes a '.gz' extension, turning 'archive.tar.gz' into 'archive.tar' and 'log.gz' into 'log'?
A. `'archive.tar.gz'.rstrip('.gz')`
B. `'archive.tar.gz'.strip('.gz')`
C. `'archive.tar.gz'.split('.gz')`
D. `'archive.tar.gz'.removesuffix('.gz')`

*Answer:* D. `'archive.tar.gz'.removesuffix('.gz')`. removesuffix removes the exact string once. rstrip('.gz') removes trailing characters from the set {., g, z} and happens to work here, but the same code turns 'log.gz' into 'lo'. strip also works from the left; split returns a list.

## Lesson 13: Regex and data formats: re, JSON, CSV, bytes and enums

An order-id validator comes back as `re.match(r"^\d+$", s)`. It accepts `"123"`, as tested. It also accepts `"123\n"` and `"١٢٣"` (Arabic-Indic digits), and with the `^` and `$` dropped it would accept `"123abc"`. Each comes from a documented rule of the `re` module.

The [re docs](https://docs.python.org/3/library/re.html) say: `re.match` anchors only at the start of the string (in 3.15 it is soft-deprecated in favour of the clearer name `prefixmatch`); `$` "Matches the end of the string or just before the newline at the end of the string"; and for str patterns `\d` "Matches any Unicode decimal digit". For validation use `re.fullmatch` with an explicit class such as `[0-9]`. Python 3.14 added `\z`, which matches only at the very end; it is a compile error on 3.13 and earlier.

```
import re

def is_order_id(s):
    return bool(re.match(r"\d+", s))

def is_order_id_v2(s):
    return bool(re.match(r"^\d+$", s))

for s in ["123", "123abc", "123\n", "\u0661\u0662\u0663"]:
    print(f"{s!r:16} match:{is_order_id(s)!s:5}  ^$:{is_order_id_v2(s)!s:5}  "
          f"fullmatch[0-9]:{bool(re.fullmatch(r'[0-9]+', s))}")

print(int("\u0661\u0662\u0663"), bool(re.fullmatch(r"\d+", "123\n")),
      bool(re.search(r"^\d+\z", "123\n")))

$ python3.15 - < n3_anchor.py
'123'            match:True   ^$:True   fullmatch[0-9]:True
'123abc'         match:True   ^$:False  fullmatch[0-9]:False
'123\n'          match:True   ^$:True   fullmatch[0-9]:False
'١٢٣'            match:True   ^$:True   fullmatch[0-9]:False
123 False False
```
*Only fullmatch with [0-9] rejects all three bad inputs. int() accepts the Arabic-Indic digits too, so they reach the database as 123.*

**Animation: Where the anchors can match in '123' plus a newline**
1. The string is 4 characters: '1', '2', '3' and a newline (NL). 'end' marks the position after the last character, index 4.
2. `^\d+$` with re.match: `^` matches at 0 and the digits consume 0 to 2. `$` may match at 3, just before a final newline, so the match succeeds.
3. re.fullmatch (or `\z`, new in 3.14) must reach index 4. The newline is not a digit, so the match fails, which is what a validator wants.
4. Arabic-Indic digits: for str patterns `\d` matches any Unicode decimal digit, so `\d+` accepts this, and int() even converts it to 123. Use [0-9] or re.ASCII.

**Flags passed in the count slot.** The signature is `re.sub(pattern, repl, string, count=0, flags=0)`, so `re.sub(p, r, s, re.IGNORECASE)` passes the flag's integer value as count. `re.IGNORECASE` is 2, so the call replaces at most two matches, case-sensitively. This confusion was reported in 2011 ([cpython issue 56166](https://github.com/python/cpython/issues/56166), "re.sub confusion between count and flags args"). Since 3.13 passing count or flags positionally emits a DeprecationWarning, and the docs say they will become keyword-only. `re.split` has the same problem with maxsplit.

**Predict:** What does `re.sub("secret", "***", "Secret: sEcReT secret", re.IGNORECASE)` return?

*Answer:* `'Secret: sEcReT ***'`. re.IGNORECASE (value 2) went into count, flags stayed 0, so only the lowercase 'secret' matched. On 3.13 and later a DeprecationWarning points at the call; earlier versions say nothing.

```
import re

text = "Secret: sEcReT secret"
print(re.sub(r"secret", "***", text, re.IGNORECASE))
print(re.sub(r"secret", "***", text, flags=re.IGNORECASE))
print(int(re.IGNORECASE))

$ python3.15 - < n3_flags.py
<stdin>:4: DeprecationWarning: 'count' is passed as positional argument
Secret: sEcReT ***
***: *** ***
2
```
*With flags= as a keyword all three spellings are replaced.*

**Regex patterns in normal strings.** In `"\bcat\b"` the string literal is processed before `re` sees it, and `\b` in a string literal is a valid escape for the backspace character (U+0008). The pattern searches for backspaces and silently never matches; no warning is possible because the escape is legal. Invalid escapes such as `"\d"` happen to survive, with a SyntaxWarning since 3.12. The re docs give the fix: "use Python's raw string notation for regular expression patterns".

```
import re

line = "the cat sat"
print(re.search("\bcat\b", line), "\bcat\b" == "\x08cat\x08")
print(re.search(r"\bcat\b", line))
print(re.findall("\d+", "id 42"))

$ python3.15 - < n3_raw.py
<stdin>:6: SyntaxWarning: "\d" is an invalid escape sequence. Such sequences will not work in the future. Did you mean "\\d"? A raw string is also an option.
None True
<re.Match object; span=(4, 7), match='cat'>
['42']
```
*The non-raw pattern is two backspaces around 'cat' and finds nothing. The raw string matches.*

```
import re


def redact(text):
    text = re.sub(r"secret", "***", text, re.IGNORECASE)
    return re.findall("\d+", text)

$ ruff check --output-format concise --select B034,W605 regex.py
regex.py:5:12: B034 `re.sub` should pass `count` and `flags` as keyword arguments to avoid confusion due to unintuitive argument positions
regex.py:6:24: W605 [*] Invalid escape sequence: `\d`
Found 2 errors.
[*] 1 fixable with `--fix`.
```
*B034 catches positional count and flags. W605 catches invalid escapes such as `\d` but cannot catch `\b`, which is a valid escape.*

**JSON round trips change types.** The [json docs](https://docs.python.org/3/library/json.html) state that keys "are always of the type str", so `loads(dumps(x)) != x` when x has non-string keys; tuples are written as arrays and read back as lists. `dumps` writes `NaN` and `Infinity` unless `allow_nan=False`, and with duplicate keys loads "ignores all but the last name-value pair". The docs also warn that it is common for other implementations to read JSON numbers as IEEE 754 doubles, so a 64-bit id that Python keeps exact can lose digits in a JavaScript client (lesson 11).

**Animation: A dict through json.dumps and json.loads**
1. JSON object keys are always strings. The int key 1001 comes back as '1001', so a later lookup with the int misses.
2. JSON has arrays but no tuples, so a tuple comes back as a list, and the round-tripped dict no longer compares equal.
3. By default dumps writes NaN and Infinity, which the JSON spec does not allow. Python reads them back, but a strict parser in another service rejects the document.
4. Duplicate keys: loads keeps the last one without an error. Two services that resolve duplicates differently can see different values in the same document.

```
import json

cache = {1001: "ana", "point": (3, 4)}
back = json.loads(json.dumps(cache))
print(back, back.get(1001), back == cache)

print(json.dumps({"ratio": float("nan"), "max": float("inf")}))
try:
    json.dumps(float("nan"), allow_nan=False)
except ValueError as e:
    print("ValueError:", e)

print(json.loads('{"role": "user", "role": "admin"}'))

def no_dupes(pairs):
    keys = [k for k, _ in pairs]
    if len(keys) != len(set(keys)):
        raise ValueError(f"duplicate keys: {keys}")
    return dict(pairs)
try:
    json.loads('{"role": "user", "role": "admin"}', object_pairs_hook=no_dupes)
except ValueError as e:
    print("ValueError:", e)

from decimal import Decimal
order_id = 2**53 + 1
print(json.loads(json.dumps(order_id)) == order_id,   # Python keeps ints exact
      float(order_id) == order_id,                     # a reader that uses doubles
      json.loads("0.1", parse_float=Decimal))

$ python3.15 - < n3_json.py
{'1001': 'ana', 'point': [3, 4]} None False
{"ratio": NaN, "max": Infinity}
ValueError: Out of range float values are not JSON compliant: nan
{'role': 'admin'}
ValueError: duplicate keys: ['role', 'role']
True False 0.1
```
*Each change in the figure, from a real run. object_pairs_hook can reject duplicates; parse_float=Decimal keeps decimal text exact.*

**csv returns strings.** The [csv docs](https://docs.python.org/3/library/csv.html) say each row is "a list of strings. No automatic data type conversion is performed", so sorting on a numeric column sorts as text ('10' before '9'). Open csv files with `newline=''`; without it, newlines inside quoted fields are misread and Windows output gets an extra `\r`.

**bytes are not text.** `str(b"main\n")` returns the repr, `"b'main\\n'"`, and the [stdtypes docs](https://docs.python.org/3/library/stdtypes.html#str) point to the `-b` option for this case. The generated version is `str(subprocess.check_output(...))` building a file name. Decode, or pass `text=True`. And `bytes(3)` is three zero bytes, not `b'3'` or `b'\x03'`.

```
import csv, io, subprocess

rows = list(csv.reader(io.StringIO("name,qty\nbolt,9\nnut,10\n")))[1:]
print(rows, sorted(rows, key=lambda r: r[1]))
print(sorted(rows, key=lambda r: int(r[1])))

branch = str(subprocess.check_output(["echo", "main"]))
print(repr(branch), "->", f"build-{branch}.log")
print(repr(subprocess.check_output(["echo", "main"], text=True).strip()))
print(bytes(3), bytes([3]))

$ python3.15 n3_csvbytes.py
[['bolt', '9'], ['nut', '10']] [['nut', '10'], ['bolt', '9']]
[['bolt', '9'], ['nut', '10']]
"b'main\\n'" -> build-b'main\n'.log
'main'
b'\x00\x00\x00' b'\x03'
```
*Text sort put '10' first. str() on bytes put b'...' and an escaped newline into the file name. Under python -bb the str() call raises BytesWarning instead.*

**Enums are not their values.** The [Enum HOWTO](https://docs.python.org/3/howto/enum.html) says "Equality comparisons against non-enumeration values will always return False", so `order.status == "paid"` with a plain Enum member is always False. StrEnum (3.11) members compare equal to strings.

The mixin form `class Color(str, Enum)` compares equal to `"red"`, but its formatting changed in 3.11: [What's New in 3.11](https://docs.python.org/3/whatsnew/3.11.html#enum) says `Enum.__format__` now gives the same result as `__str__`, which for these enums is `Color.RED`. f-strings that used to produce `red` started producing `Color.RED` in URLs, filenames and SQL ([cpython issue 100458](https://github.com/python/cpython/issues/100458) collects the reports). Use StrEnum or `.value`.

```
from enum import Enum, StrEnum

class Status(Enum):
    PAID = "paid"

class Color(str, Enum):
    RED = "red"

class Shade(StrEnum):
    RED = "red"

order_status = Status.PAID
print(order_status == "paid", order_status.value == "paid")
print(Color.RED == "red", f"{Color.RED}", f"{Shade.RED}", Shade.RED == "red")

$ python3.15 n3_enum.py
False True
True Color.RED red True
```
*The plain Enum never equals its value. The str mixin compares equal but formats as Color.RED on 3.11 and later; StrEnum formats as its value.*

> **key:** Validate with `re.fullmatch` and explicit classes, pass `count=` and `flags=` by keyword, use raw strings for patterns, and assume every serialization round trip changes types until a test proves it does not.

**Quiz:** Which validator rejects `'123\n'`, `'123abc'` and Arabic-Indic digits, and accepts `'123'`?
A. `re.match(r"\d+", s)`
B. `re.match(r"^\d+$", s)`
C. `re.fullmatch(r"[0-9]+", s)`
D. `re.search(r"[0-9]+$", s)`

*Answer:* C. `re.fullmatch(r"[0-9]+", s)`. fullmatch must consume the whole string, so a trailing newline fails, and [0-9] is ASCII only. match anchors only at the start, $ also matches before a final newline, and `\d` is Unicode.

**Quiz:** A cache is saved with `json.dump(cache, f)` and loaded with `cache = json.load(f)`. Afterwards `cache.get(user_id)` always returns None. What is the likely cause?
A. json.load returns keys in a different order
B. json.dump skips keys whose values are None
C. json.load lowercases keys
D. The user ids were ints, and JSON object keys always come back as strings

*Answer:* D. The user ids were ints, and JSON object keys always come back as strings. JSON object keys are strings, so 1001 was written as "1001" and read back as the string '1001'. Look up with str(user_id), or convert keys on load.

## Lesson 14: Exceptions and cleanup: bare except, finally and __exit__

Generated retry loops love `except:` with no exception type. The [try statement reference](https://docs.python.org/3/reference/compound_stmts.html#except-clause) says an expression-less except clause matches any exception. That includes `KeyboardInterrupt` and `SystemExit`, which inherit from `BaseException` rather than `Exception` precisely so that `except Exception` does not catch them (see the [exception hierarchy](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)). A bare except turns Ctrl-C into "retrying".

```
def fetch_with_retry():
    for attempt in range(3):
        try:
            raise KeyboardInterrupt      # stands in for the user pressing Ctrl-C
        except:
            print("attempt", attempt, "failed, retrying")
    return None
print(fetch_with_retry())
print(KeyboardInterrupt.__mro__)

$ python3.15 l11_bare.py
attempt 0 failed, retrying
attempt 1 failed, retrying
attempt 2 failed, retrying
None
(<class 'KeyboardInterrupt'>, <class 'BaseException'>, <class 'object'>)
```
*The bare except caught KeyboardInterrupt three times. The MRO shows it is not an Exception.*

`except Exception:` is better but still swallows programming errors (TypeError, AttributeError, NameError) along with the network error you meant. Catch the narrowest type the code can handle, and log or re-raise the rest.

`finally` has a sharper edge. The [finally clause rules](https://docs.python.org/3/reference/compound_stmts.html#finally-clause) say that if the finally block executes `return`, `break` or `continue`, the saved exception is discarded. A cleanup block that returns a status silently hides the real failure.

**Predict:** `def save(): try: raise OSError('disk full')` / `finally: return 'saved'`. What does `save()` return, and does anything warn you?

*Answer:* It returns `'saved'` and the OSError disappears. Since 3.14, [PEP 765](https://peps.python.org/pep-0765/) makes the compiler emit a SyntaxWarning for return, break or continue that leaves a finally block. 3.13 and earlier say nothing. The warning appears at compile time, so it shows once per file, often in a log nobody reads.

```
def save(record):
    try:
        raise OSError("disk full")
    finally:
        return "saved"           # cleanup code that "always succeeds"

print(save({"id": 1}))

$ echo '-- 3.13'; python3.13 - < l11_finally.py; echo '-- 3.15'; python3.15 - < l11_finally.py
-- 3.13
saved
-- 3.15
<stdin>:5: SyntaxWarning: 'return' in a 'finally' block
saved
```
*Same code: silent on 3.13, a SyntaxWarning on 3.14 and later. Both return 'saved'.*

**Animation: Where the exception goes**
1. save() raises OSError inside try. Python saves the exception and runs finally before propagating it.
2. Without a return in finally, cleanup ends and the saved exception continues to the caller.
3. With return in finally, the return replaces the pending exception. The caller gets 'saved'.

Context managers can do the same thing. The [`__exit__` docs](https://docs.python.org/3/reference/datamodel.html#object.__exit__) say that if `__exit__` returns a true value, the exception is suppressed. A timing or logging helper that ends with `return True` ("success") swallows every exception raised in its `with` block. `__exit__` should return None or False unless suppression is the point, as in `contextlib.suppress`.

```
class Timer:
    def __enter__(self):
        return self
    def __exit__(self, exc_type, exc, tb):
        print("elapsed logged")
        return True              # meant "success"; actually suppresses the error

with Timer():
    1 / 0
print("kept running after ZeroDivisionError")

$ python3.15 l11_ctx.py
elapsed logged
kept running after ZeroDivisionError
```
*return True in __exit__ suppressed ZeroDivisionError.*

When you translate an exception, keep the cause. `raise New(...) from err` sets `__cause__` so the traceback shows both errors; `from None` deliberately hides the original. Without `from`, a raise inside the handler still keeps the original as `__context__` (the 'During handling of the above exception' traceback); `from None` also sets `__suppress_context__`, which hides it. Generated code often adds `from None` to tidy tracebacks, and that makes production failures much harder to diagnose.

```
def parse_port(text):
    try:
        return int(text)
    except ValueError:
        raise RuntimeError("bad config") from None

def parse_port_chained(text):
    try:
        return int(text)
    except ValueError as e:
        raise RuntimeError("bad config") from e

for f in (parse_port, parse_port_chained):
    try:
        f("80a")
    except RuntimeError as e:
        print(f.__name__, "cause:", repr(e.__cause__))

$ python3.15 l11_from.py
parse_port cause: None
parse_port_chained cause: ValueError("invalid literal for int() with base 10: '80a'")
```
*from e keeps the ValueError as the cause; from None drops it.*

> **key:** Catch narrow exception types; never return, break or continue out of finally; `__exit__` returns falsy unless suppressing on purpose; chain with `raise ... from err`.

**Quiz:** Which handler lets Ctrl-C stop a long loop?
A. `except:`
B. `except Exception:`
C. `except BaseException:`
D. `except (Exception, KeyboardInterrupt):`

*Answer:* B. `except Exception:`. KeyboardInterrupt derives from BaseException, not Exception, so only `except Exception` lets it through. The other three catch it.

**Quiz:** A helper's `__exit__` ends with `return self.ok` where `ok` is True after setup succeeded. What is the effect?
A. Any exception in the with body is suppressed whenever ok is True
B. None; the return value of __exit__ is ignored
C. The exception is re-raised twice
D. Only KeyboardInterrupt is suppressed

*Answer:* A. Any exception in the with body is suppressed whenever ok is True. A true return value from __exit__ suppresses the exception. Returning a status flag from __exit__ is a common way to swallow errors by accident.

## Lesson 15: Resources: cleanup that never runs and calls that never return

A generated `@contextmanager` helper acquires a lock, yields, and releases it on the next line. It passes every test, because no test raises inside the `with` block. In production the first exception leaves the lock held forever.

The [contextlib docs](https://docs.python.org/3/library/contextlib.html#contextlib.contextmanager) describe why: "If an unhandled exception occurs in the block, it is reraised inside the generator at the point where the yield occurred." Code after the yield runs only on success. Cleanup belongs in `try: yield finally: ...`. The opposite mistake is catching the exception to log it: the docs say that in that case "the generator must reraise that exception", or the with statement treats it as handled and continues.

```
from contextlib import contextmanager

held = set()

@contextmanager
def locked(name):
    held.add(name)
    yield
    held.discard(name)          # skipped when the body raises

try:
    with locked("report"):
        raise ValueError("disk full")
except ValueError:
    pass
print("still held:", held)

@contextmanager
def locked_fixed(name):
    held.add(name)
    try:
        yield
    finally:
        held.discard(name)

held.clear()
try:
    with locked_fixed("report"):
        raise ValueError("disk full")
except ValueError as e:
    print("raised:", e, "| held:", held)

@contextmanager
def logged():
    try:
        yield
    except Exception as e:
        print("log:", e)        # no re-raise: the error is swallowed

with logged():
    1 / 0
print("execution continued after ZeroDivisionError")

$ python3.15 n4_cm.py
still held: {'report'}
raised: disk full | held: set()
log: division by zero
execution continued after ZeroDivisionError
```
*Without finally the lock stays held after the error. The logging helper swallowed a ZeroDivisionError and execution continued.*

**Animation: An exception inside a @contextmanager block**
1. Entering the with block runs the generator up to its yield. The lock is now held.
2. The body raises. __exit__ receives the exception, and contextlib re-raises it inside the generator at the yield.
3. Nothing in the generator catches it, so it propagates out of the generator. The line after yield never runs: the lock stays held.
4. With try/finally around the yield, the same exception runs the finally block first, then continues to the caller. Cleanup always happens and the error is not hidden.

**A lazy result outlives its with block.** `return (line for line in f)` inside `with open(...)` returns a generator that has not read anything yet. The return leaves the with block, which closes the file, and the first iteration fails. The same shape breaks with database sessions and HTTP response streams. Either materialize the result inside the block or make the whole function a generator, which keeps the file open until the consumer finishes (or until the generator is closed; for async generators use `contextlib.aclosing`, which the docs say "supports deterministic cleanup").

**next() inside a generator.** A bare `next(it)` on an empty iterator raises StopIteration. Inside a generator, [PEP 479](https://peps.python.org/pep-0479/) (enabled everywhere in 3.7) turns that into `RuntimeError: generator raised StopIteration`. Older code relied on it silently ending the generator. Use `next(it, default)`.

**Predict:** `read_lines` does `with open(path) as f: return (line.strip() for line in f)`. What does `list(read_lines("data.txt"))` do?

*Answer:* It raises `ValueError: I/O operation on closed file.` The generator expression is created inside the with block, but its body runs only when list() iterates it, after the return has closed the file.

```
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        return (line.strip() for line in f)

try:
    print(list(read_lines("data.txt")))
except ValueError as e:
    print("ValueError:", e)

def read_lines_list(path):
    with open(path, encoding="utf-8") as f:
        return [line.strip() for line in f]

def read_lines_gen(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.strip()

print(read_lines_list("data.txt"), list(read_lines_gen("data.txt")))

def firsts(groups):
    for g in groups:
        yield next(iter(g))        # empty group: StopIteration

try:
    print(list(firsts([[1, 2], [], [3]])))
except RuntimeError as e:
    print("RuntimeError:", e)

$ python3.15 n4_lazy.py
ValueError: I/O operation on closed file.
['alpha', 'beta'] ['alpha', 'beta']
RuntimeError: generator raised StopIteration
```
*data.txt holds two lines, alpha and beta. The lazy version fails; the list and generator-function versions both work. An empty group turns next() into a RuntimeError.*

**sqlite3: with commits but does not close, and close does not commit.** The [sqlite3 docs](https://docs.python.org/3/library/sqlite3.html#sqlite3-connection-context-manager) say "The context manager neither implicitly opens a new transaction on entry nor closes the connection." In the default (legacy) transaction mode an INSERT implicitly opens a transaction, and `close()` does not commit it: "Make sure to commit() before closing to avoid losing pending changes." So `con.execute(insert); con.close()` loses the row, and `with sqlite3.connect(p) as con:` commits but leaks the connection. Isolation levels and transactions in general are covered in *SQL pitfalls: NULL logic, isolation anomalies, implicit casts and ORM traps*.

```
import sqlite3, os
from contextlib import closing

db = "shop.db"
if os.path.exists(db): os.remove(db)
with closing(sqlite3.connect(db)) as con:
    con.execute("CREATE TABLE orders (id INTEGER)")

con = sqlite3.connect(db)
con.execute("INSERT INTO orders VALUES (1)")
con.close()                                   # no commit()
def count():
    with closing(sqlite3.connect(db)) as c:
        return c.execute("SELECT count(*) FROM orders").fetchone()[0]
print("after close:", count())

with sqlite3.connect(db) as con2:
    con2.execute("INSERT INTO orders VALUES (2)")
print("after with:", count(), "| con2 still usable:", con2.execute("SELECT 1").fetchone())

with closing(sqlite3.connect(db)) as con3, con3:
    con3.execute("INSERT INTO orders VALUES (3)")
try:
    con3.execute("SELECT 1")
except sqlite3.ProgrammingError as e:
    print("closing + with:", count(), "|", e)

$ python3.15 -X dev - < n4_sqlite.py
after close: 0
after with: 1 | con2 still usable: (1,)
closing + with: 2 | Cannot operate on a closed database.
<sys>:0: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x100a7a150>
```
*The uncommitted row vanished, the with block committed but left con2 open (ResourceWarning under -X dev), and closing() plus the connection's own with does both.*

**Calls with no timeout wait forever.** `subprocess.run` has `timeout=None`; new sockets have no timeout ([socket docs](https://docs.python.org/3/library/socket.html#socket.getdefaulttimeout): "When the socket module is first imported, the default is None"); and the requests docs say "By default, requests do not time out unless a timeout value is set explicitly" ([requests timeouts](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts)). A request to make a timeout required was closed without a change ([requests issue 3070](https://github.com/psf/requests/issues/3070)), so every call needs one. Those timeouts apply per connect or read, not to the whole call, so a total deadline still needs a monotonic clock (lesson 16).

**subprocess hides failures by default.** The [subprocess docs](https://docs.python.org/3/library/subprocess.html) raise CalledProcessError for a non-zero exit only "If check is true", and check defaults to False. With `shell=True` and a list on POSIX, "the first item specifies the command string, and any additional items will be treated as additional arguments to the shell itself". And `Popen.wait()` "will deadlock when using stdout=PIPE" once the child fills the pipe; use `communicate()`.

```
import subprocess

r = subprocess.run(["ls", "/nonexistent"], capture_output=True, text=True)
print("no exception, returncode", r.returncode)
try:
    subprocess.run(["ls", "/nonexistent"], capture_output=True, check=True)
except subprocess.CalledProcessError as e:
    print("CalledProcessError: exit", e.returncode)

r = subprocess.run(["echo", "hello", "world"], shell=True, capture_output=True, text=True)
print("shell=True with a list:", repr(r.stdout))

try:
    subprocess.run(["sleep", "5"], timeout=1)
except subprocess.TimeoutExpired as e:
    print("TimeoutExpired after", e.timeout, "s")

import socket
print("socket default timeout:", socket.getdefaulttimeout())

$ python3.15 n4_subproc.py
no exception, returncode 1
CalledProcessError: exit 1
shell=True with a list: '\n'
TimeoutExpired after 1 s
socket default timeout: None
```
*A failed ls raised nothing without check=True. echo with shell=True received no arguments. timeout= turned a hang into an exception.*

**send and recv are partial.** `socket.send` "Returns the number of bytes sent. Applications are responsible for checking that all data has been sent", and the [socket HOWTO](https://docs.python.org/3/howto/sockets.html) says send and recv "do not necessarily handle all the bytes you hand them". A generated `data = sock.recv(4096); json.loads(data)` works on localhost with small messages and fails under load. Use `sendall`, and on the receiving side loop until a length prefix or delimiter says the message is complete (or use `asyncio.StreamReader.readexactly`).

```
import socket, threading

a, b = socket.socketpair()
payload = b"x" * 1_000_000
threading.Thread(target=a.sendall, args=(payload,)).start()

first = b.recv(1_000_000)               # one call, asked for everything
print("first recv:", len(first), "of", len(payload))

def recv_exactly(sock, n, buf=b""):
    buf = bytearray(buf)
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk:
            raise ConnectionError("peer closed early")
        buf += chunk
    return bytes(buf)

print("loop total:", len(recv_exactly(b, len(payload), first)))

$ python3.15 n4_socket.py
first recv: 8192 of 1000000
loop total: 1000000
```
*One recv asked for a million bytes and got 8192 in this run; the exact number depends on buffers. Only the loop gets the whole message.*

Three smaller resource rules:

- **Atomic file replacement.** Writing the target file in place leaves a truncated file if the process dies mid-write. Write a temporary file in the same directory, flush and fsync it, then `os.replace` it over the target. The [os docs](https://docs.python.org/3/library/os.html#os.replace) say the rename "will be an atomic operation (this is a POSIX requirement)", while `os.rename` raises FileExistsError on Windows when the target exists.
- **Directory order is arbitrary.** `os.listdir` returns names "in arbitrary order" and glob "in no particular order", and glob skips dotfiles unless the pattern starts with a dot. Sort before taking "the first file" or snapshotting a listing.
- **logging.basicConfig does nothing once the root logger has handlers** ([logging docs](https://docs.python.org/3/library/logging.html#logging.basicConfig)), and any module-level `logging.warning()` call installs one. Pass `force=True` (3.8) or configure logging before anything logs.

```
import logging

logging.warning("library import-time message")     # configures the root logger
logging.basicConfig(level=logging.DEBUG, format="%(levelname)s %(message)s")
logging.debug("app debug message")                  # silently dropped
print("root level:", logging.getLevelName(logging.getLogger().level))

logging.basicConfig(level=logging.DEBUG, format="%(levelname)s %(message)s", force=True)
logging.debug("after force=True")

$ python3.15 n4_logging.py
WARNING:root:library import-time message
root level: WARNING
DEBUG after force=True
```
*The first logging call configured the root logger at WARNING, so basicConfig(level=DEBUG) was ignored and the debug line vanished. force=True replaced the handler.*

```
import json, os, tempfile

def save_atomic(path, data):
    d = os.path.dirname(os.path.abspath(path))
    fd, tmp = tempfile.mkstemp(dir=d, suffix=".tmp")   # same filesystem as path
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            json.dump(data, f)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, path)       # atomic on POSIX, overwrites on Windows too
    except BaseException:
        os.unlink(tmp)
        raise

save_atomic("state.json", {"v": 1})
save_atomic("state.json", {"v": 2})
print(open("state.json", encoding="utf-8").read())

$ python3.15 n4_atomic.py
{"v": 2}
```
*The write-then-replace pattern: readers see either the old file or the new one, never half of one.*

> **warn:** Path traversal through `os.path.join(base, user_input)` (an absolute second argument discards the base) and command injection through `shell=True` are security bugs: see *Secure code review* and *Injection: when data becomes code*. This lesson covers only the correctness side of these APIs.

> **key:** For every resource in a diff ask: what releases it when the body raises, what happens if the other side never answers, and what a partial result looks like. Cleanup goes in `finally`, every network or subprocess call gets a timeout, and failures must raise.

**Quiz:** After `with sqlite3.connect(p) as con: con.execute("INSERT ...")` exits normally, what is true?
A. The insert is committed and the connection is closed
B. The insert is committed and the connection is still open
C. The insert is rolled back because commit() was not called
D. The connection is closed but the insert is not committed

*Answer:* B. The insert is committed and the connection is still open. The connection's context manager commits on success and rolls back on an exception, but it does not close the connection. Use contextlib.closing(sqlite3.connect(p)) for closing.

**Quiz:** Which call can block forever if the other side stops responding?
A. `subprocess.run(cmd, timeout=5, check=True)`
B. `requests.get(url, timeout=(3, 10))`
C. `requests.get(url)`
D. `sock.settimeout(5); sock.recv(4096)`

*Answer:* C. `requests.get(url)`. requests has no default timeout. The other calls set one: subprocess raises TimeoutExpired, requests raises a timeout error per connect or read, and the socket raises TimeoutError.

## Lesson 16: Time: naive datetimes, utcnow, DST arithmetic and clocks

A `datetime` is **naive** if it has no time zone (`tzinfo` is None) and **aware** if it has one. The [datetime docs](https://docs.python.org/3/library/datetime.html#aware-and-naive-objects) explain the split. Naive values are not "UTC"; many methods treat them as *local time*. That is why `datetime.utcnow()`, which returns the current UTC time as a naive value, is deprecated since 3.12: the docs warn that naive objects are treated as local times and recommend `datetime.now(timezone.utc)`.

```
from datetime import datetime, timezone
now = datetime.utcnow()                    # "current UTC time"
print(now.tzinfo)
skew = now.timestamp() - datetime.now(timezone.utc).timestamp()
print(round(skew / 3600, 2), "hours")      # timestamp() treats naive as local time

$ TZ=America/New_York python3.15 - < l12_utcnow.py; TZ=UTC python3.15 - < l12_utcnow.py
<stdin>:2: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
None
5.0 hours
<stdin>:2: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
None
-0.0 hours
```
*On a New York machine, utcnow().timestamp() is 5 hours off (4 in summer). On a UTC server (most CI) the bug is invisible: the difference is 0.*

Mixing the two kinds fails in different ways. Ordering a naive against an aware datetime raises TypeError, and "naive and aware datetime objects are never equal", so `==` silently returns False. A cache-expiry check written with `datetime.now()` against a timestamp parsed with `+00:00` either crashes or never matches.

```
from datetime import datetime, timezone
expires = datetime(2026, 12, 31, 12, 0, tzinfo=timezone.utc)   # parsed from an API
now = datetime.now()                                            # naive local
try:
    print(now > expires)
except TypeError as e:
    print("TypeError:", e)
print(datetime(2026, 1, 1) == datetime(2026, 1, 1, tzinfo=timezone.utc))

$ python3.15 l12_compare.py
TypeError: can't compare offset-naive and offset-aware datetimes
False
```
*< raises; == quietly says False.*

Time zones add a third trap, already shown with this same New York example in the prereq; here is the rule underneath it. Adding a `timedelta` to an aware datetime does **wall-clock** arithmetic: the [datetime docs](https://docs.python.org/3/library/datetime.html#datetime-objects) state that no time zone adjustments are done even if the input is aware, and subtracting two datetimes with the same tzinfo ignores the tzinfo. [zoneinfo](https://docs.python.org/3/library/zoneinfo.html) then picks the correct offset for the new wall time. So "one day later" across the March DST change is 23 real hours, and `later - start` still prints 1 day.

```
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo
ny = ZoneInfo("America/New_York")
start = datetime(2026, 3, 7, 12, 0, tzinfo=ny)      # day before DST starts
later = start + timedelta(days=1)                    # wall-clock arithmetic
print(start, later)
print((later - start), (later.astimezone(timezone.utc) - start.astimezone(timezone.utc)))
utc_later = (start.astimezone(timezone.utc) + timedelta(days=1)).astimezone(ny)
print(utc_later)

$ python3.15 l12_dst.py
2026-03-07 12:00:00-05:00 2026-03-08 12:00:00-04:00
1 day, 0:00:00 23:00:00
2026-03-08 13:00:00-04:00
```
*New York, 7 to 8 March 2026: same wall time, offset changes from -05:00 to -04:00, 23 hours elapse. Adding 24 hours in UTC gives 13:00.*

**Animation: One day later, two meanings**
1. Start: 12:00 on 7 March in New York (UTC-5). Both lanes start at hour 0.
2. start + timedelta(days=1) keeps the wall clock: 12:00 on 8 March, now UTC-4. Only 23 hours have elapsed.
3. Adding 24 hours in UTC and converting back gives 13:00 local. Pick the one the business rule means: 'same time tomorrow' or '24 hours later'.

Last, durations. `time.time()` reads the system clock, which NTP or an administrator can step backwards or forwards. [`time.monotonic()`](https://docs.python.org/3/library/time.html#time.monotonic) is "a clock that cannot go backwards" and is not affected by system clock updates; use it (or `perf_counter`) for timeouts, retries and elapsed time. `get_clock_info` reports which clocks are adjustable.

```
import time
print(time.get_clock_info("time").adjustable, time.get_clock_info("monotonic").adjustable)
t0 = time.monotonic()
time.sleep(0.25)
print(round(time.monotonic() - t0, 2))

$ python3.15 l12_mono.py
True False
0.26
```
*The wall clock is adjustable; the monotonic clock is not.*

`timedelta.seconds` is not the duration in seconds. It is only the seconds part after whole days are removed (0 to 86,399). The [datetime docs](https://docs.python.org/3/library/datetime.html#datetime.timedelta.seconds) carry an explicit caution: "It is a somewhat common bug for code to unintentionally use this attribute when it is actually intended to get a total_seconds() value instead."

Two more calendar edges: `date(2024, 2, 29).replace(year=2025)` raises ValueError, so "same day next year" code crashes on one date in four years. And `isoformat()` omits the fraction when microsecond is 0 (the docs list both formats), so a parser that expects `.%f` fails on about one timestamp in a million. Use `isoformat(timespec="microseconds")` when the format must be fixed.

```
from datetime import date, datetime, timedelta

elapsed = timedelta(days=2, seconds=5)
print(elapsed.seconds, elapsed.total_seconds())

try:
    date(2024, 2, 29).replace(year=2025)
except ValueError as e:
    print("ValueError:", e)

t1 = datetime(2026, 12, 31, 9, 0, 0, 120)
t2 = datetime(2026, 12, 31, 9, 0, 1, 0)
print(t1.isoformat(), t2.isoformat())
try:
    datetime.strptime(t2.isoformat(), "%Y-%m-%dT%H:%M:%S.%f")
except ValueError as e:
    print("ValueError:", e)
print(t2.isoformat(timespec="microseconds"))

$ python3.15 e11_time.py
5 172805.0
ValueError: day 29 must be in range 1..28 for month 2 in year 2025
2026-12-31T09:00:00.000120 2026-12-31T09:00:01
ValueError: time data '2026-12-31T09:00:01' does not match format '%Y-%m-%dT%H:%M:%S.%f'
2026-12-31T09:00:01.000000
```
*Two days and five seconds report .seconds == 5. Feb 29 has no 2025 twin. The second timestamp lost its fraction and failed strptime.*

**Quiz:** A job is cancelled when `(now - started).seconds > 3600`. A job started 25 hours ago. What happens?
A. It is cancelled, because 25 hours is more than 3600 seconds
B. It raises AttributeError
C. It is cancelled only on a naive datetime
D. It keeps running: .seconds is 3600 after removing one whole day, which is not more than 3600

*Answer:* D. It keeps running: .seconds is 3600 after removing one whole day, which is not more than 3600. .seconds drops whole days, so 25 hours gives days=1, seconds=3600, and 3600 > 3600 is False. total_seconds() is 90000. Use total_seconds() for durations.

> **key:** Store and compare aware UTC datetimes (`datetime.now(timezone.utc)`), convert to a ZoneInfo only for display or calendar rules, decide whether 'a day' means wall time or 24 hours, and time durations with `monotonic()`.

**Quiz:** A token check does `if datetime.utcnow() > token.expires_at:` where `expires_at` is aware. What happens?
A. It works because utcnow is UTC
B. It always returns False
C. TypeError: can't compare offset-naive and offset-aware datetimes
D. It compares in local time silently

*Answer:* C. TypeError: can't compare offset-naive and offset-aware datetimes. utcnow() is naive, and ordering a naive against an aware datetime raises TypeError. Use `datetime.now(timezone.utc)`. Had the code used ==, it would silently be False instead.

**Quiz:** A retry loop computes `elapsed = time.time() - start` and gives up after 30 s. What can go wrong?
A. Nothing; time.time() is monotonic
B. A clock step (NTP correction, manual change) can make elapsed negative or jump, so the loop gives up early or never
C. time.time() returns milliseconds
D. It only fails on Windows

*Answer:* B. A clock step (NTP correction, manual change) can make elapsed negative or jump, so the loop gives up early or never. time.time() follows the adjustable system clock. Use time.monotonic(), which the docs say cannot go backwards and ignores system clock updates.

## Lesson 17: Threads and the GIL: why read-modify-write still races

A common belief in generated code: "the GIL makes Python thread-safe, so no lock is needed". The [glossary](https://docs.python.org/3/glossary.html#term-global-interpreter-lock) defines the **global interpreter lock** (GIL) as the mechanism that ensures only one thread executes Python bytecode at a time. That protects CPython's own objects, such as the internals of a dict. It does not make *your* sequence of steps atomic, because the interpreter can switch threads between any two bytecodes of that sequence.

In the program below, four threads each make 200,000 deposits of 1. It reads the balance, calls a small check function, then writes.

```
import threading

def check(amount):               # any Python call: validation, logging, metrics
    return amount > 0

class Account:
    def __init__(self):
        self.balance = 0
    def deposit(self, amount):
        current = self.balance           # read
        if check(amount):                # a call between the read and the write
            self.balance = current + amount   # write

def work(acct, n):
    for _ in range(n):
        acct.deposit(1)

acct = Account()
threads = [threading.Thread(target=work, args=(acct, 200_000)) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print("expected", 800_000, "got", acct.balance)

$ for i in 1 2 3; do python3.15 l13_race.py; done
expected 800000 got 800000
expected 800000 got 800000
expected 800000 got 714197
```
*Three runs on 3.15.2 with the GIL: two correct, one lost 85,803 deposits. A test that runs once usually passes.*

Why only sometimes? CPython asks a running thread to drop the GIL every *switch interval*, which [`sys.setswitchinterval`](https://docs.python.org/3/library/sys.html#sys.setswitchinterval) controls (`sys.getswitchinterval()` prints 0.005 seconds on 3.15). The running thread does not check for that request after every bytecode; it checks at points the interpreter chooses, an implementation detail. A switch that lands between the read and the write lets another thread write in between, and one of the two writes is lost. That is a **lost update**: a race condition, which is a correctness bug, not a crash.

**Animation: A lost update with the GIL held at every instant**
1. Thread A reads balance = 100 and enters check(). Thread B waits for the GIL.
2. The switch interval expires; at the call A releases the GIL. B reads balance = 100 too.
3. A resumes with its stale local copy and writes 101. Two deposits happened; the balance went up by one.
4. With a Lock around read, check and write, B blocks until A has written. The sequence becomes one critical section.

Even `self.value += 1`, which looks like one operation, compiles to several bytecodes: load the attribute, add, store the attribute. Whether a switch can land between them is a detail of the current interpreter, not a guarantee. On the default build a bare `+=` loop rarely shows the race in a test, which is why a passing test proves nothing; on the free-threaded build the same loop can lose updates.

```
import dis
class Counter:
    value = 0
def add(c):
    c.value += 1
dis.dis(add)

$ python3.15 l13_iadd.py
  4           RESUME                   0

  5           LOAD_FAST_BORROW         0 (c)
              COPY                     1
              LOAD_ATTR                0 (value)
              LOAD_SMALL_INT           1
              BINARY_OP               13 (+=)
              SWAP                     2
              STORE_ATTR               0 (value)
              LOAD_COMMON_CONSTANT     7 (None)
              RETURN_VALUE
```
*3.15.2 bytecode for c.value += 1: LOAD_ATTR, BINARY_OP and STORE_ATTR are separate steps.*

```
import threading

def check(amount):
    return amount > 0

class Account:
    def __init__(self):
        self.balance = 0
        self.lock = threading.Lock()
    def deposit(self, amount):
        with self.lock:                  # read, check and write as one step
            current = self.balance
            if check(amount):
                self.balance = current + amount

def work(acct, n):
    for _ in range(n):
        acct.deposit(1)

acct = Account()
threads = [threading.Thread(target=work, args=(acct, 200_000)) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print("expected", 800_000, "got", acct.balance)

$ for i in 1 2 3; do python3.15 l13_lock.py; done
expected 800000 got 800000
expected 800000 got 800000
expected 800000 got 800000
```
*With threading.Lock held across the whole read-check-write, every run is exact.*

The GIL is also becoming optional. [PEP 703](https://peps.python.org/pep-0703/) added a free-threaded build (3.13, experimental), and [PEP 779](https://peps.python.org/pep-0779/) made it officially supported, though still optional, in 3.14. The [free-threading HOWTO](https://docs.python.org/3/howto/free-threading-python.html) says built-in types like dict, list and set use internal locks to behave similarly to the GIL, and still recommends `threading.Lock` over relying on them. Code that was only safe by accident gets more chances to fail there. (Only the default build was run for this lesson; the free-threaded build is not shown.)

A one-character bug: `Thread(target=work())` calls `work` immediately, in the calling thread, and passes its return value (usually None) as the target. The [Thread docs](https://docs.python.org/3/library/threading.html#threading.Thread) say target "Defaults to None, meaning nothing is called", so the thread starts, does nothing and exits without an error. The same slip appears as `Timer(5, f())`, `executor.submit(f())` and `asyncio.to_thread(f())`.

```
import threading

def work():
    print("work runs in", threading.current_thread().name)

t = threading.Thread(target=work(), name="worker")
t.start(); t.join()
t = threading.Thread(target=work, name="worker")
t.start(); t.join()

$ python3.15 e12_thread.py
work runs in MainThread
work runs in worker
```
*With parentheses, the work ran in MainThread before the thread existed. Without them, it ran in the worker.*

> **warn:** `functools.cached_property` lost its lock in 3.12. The [docs](https://docs.python.org/3/library/functools.html#functools.cached_property) say the old lock was undocumented and per-property, and was removed; the getter can now run more than once on the same instance when threads race. Add your own lock if the computation must happen once.

> **warn:** Thread-safe built-in *operations* (one `list.append`, one `dict[key] = v`) do not make a *sequence* of operations safe: check-then-act (`if key not in d: d[key] = make()`), read-modify-write, and iterate-while-another-thread-mutates all need a lock.

> **key:** The GIL serializes bytecodes, not your logic. Any shared state touched by more than one step needs a lock, a queue, or a design that does not share it.

**Quiz:** Which code is safe to call from many threads without a lock in default CPython?
A. `counts[k] = counts.get(k, 0) + 1`
B. `if k not in cache: cache[k] = load(k)`
C. `self.total += amount`
D. `results.append(item)` on a shared list

*Answer:* D. `results.append(item)` on a shared list. A single append on a list is one operation on one built-in object. The other three are read-modify-write or check-then-act sequences; another thread can run between the read and the write and lose an update or load twice.

**Quiz:** A test runs the deposit code once and gets the right total. What does that show?
A. That the code is thread-safe
B. That the GIL prevents the race
C. Very little: lost updates depend on when switches happen, and in the lesson's runs two of three were correct
D. That the switch interval is too long to matter

*Answer:* C. Very little: lost updates depend on when switches happen, and in the lesson's runs two of three were correct. The race is timing-dependent. Correct results in some runs are expected. Reason about which steps must be atomic instead of trusting a passing run.

## Lesson 18: Processes: start methods, pickling and the main guard

To use several cores for CPU-bound work, Python code starts processes with `multiprocessing` or `concurrent.futures.ProcessPoolExecutor`. How a child process starts decides what it can see. The [start method docs](https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods) list three:

- **fork**: the child is a copy of the parent at the moment of the fork, globals included. Unsafe if the parent has threads.
- **spawn**: the child starts a fresh interpreter and re-imports your main module under the name `__mp_main__`.
- **forkserver**: a clean server process forks children on request; they also start from a fresh import, not from your parent's state.

The defaults moved. Windows uses spawn, macOS switched to spawn in 3.8, and in 3.14 the default on other POSIX platforms such as Linux changed from fork to forkserver ([What's New in 3.14](https://docs.python.org/3/whatsnew/3.14.html)). The docs now say fork is no longer the default start method on any platform. Code that relied on children inheriting state set at start-up worked on Linux through 3.13 and breaks on 3.14.

```
import multiprocessing as mp, sys

CONFIG = {"db": "unset"}

def worker(_):
    return CONFIG["db"]

if __name__ == "__main__":
    CONFIG["db"] = "postgres://prod"        # set at startup, after import
    for method in ("fork", "spawn", "forkserver"):
        ctx = mp.get_context(method)
        with ctx.Pool(1) as pool:
            print(f"{method:10}", pool.map(worker, [0]))

$ python3.15 l14_state.py
fork       ['postgres://prod']
spawn      ['unset']
forkserver ['unset']
```
*Startup code set CONFIG after import. Only a forked child sees it; spawn and forkserver children re-import the module and see 'unset'.*

**Animation: What a child process inherits**
1. The parent imports the module (CONFIG = unset), then main code sets CONFIG to the prod URL.
2. fork copies the parent's memory, so the child sees the updated CONFIG.
3. spawn and forkserver children import the module again. Only module-level code runs, so CONFIG is unset; the arguments sent to them must be pickled.

Two more requirements follow. Everything sent to a worker must be **picklable**, that is, serializable by the pickle module: with spawn and forkserver that includes a Process target and its arguments, and a Pool or ProcessPoolExecutor pickles every task under any start method, fork included. Functions pickle by their importable name, so lambdas and nested functions fail. And the main module must be safe to import: the [programming guidelines](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-safe-main-import) say to protect the entry point with `if __name__ == '__main__':`.

```
from multiprocessing import Pool

if __name__ == "__main__":
    with Pool(2) as pool:
        try:
            print(pool.map(lambda x: x * x, [1, 2, 3]))
        except Exception as e:
            print(type(e).__name__ + ":", e)

$ python3.15 l14_lambda.py
PicklingError: Can't pickle <function <lambda> at 0x1065d5640>: it's not found as __main__.<lambda>
```
*Pool.map pickles the function to put each task on a queue, so a lambda fails under every start method, fork included (rechecked with get_context('fork') on 3.15.2). Pass a module-level function.*

```
from multiprocessing import Pool

def square(x):
    return x * x

print("module body runs, __name__ =", __name__)
with Pool(2) as pool:                 # no if __name__ == "__main__": guard
    print(pool.map(square, [1, 2, 3]))

$ python3.15 l14_noguard.py
module body runs, __name__ = __main__
module body runs, __name__ = __mp_main__
...
RuntimeError: 
        An attempt has been made to start a new process before the
        current process has finished its bootstrapping phase.

        This probably means that you are not using fork to start your
        child processes and you have forgotten to use the proper idiom
        in the main module:

            if __name__ == '__main__':
                freeze_support()
                ...
...
(the pool keeps respawning workers; stopped by timeout 60)
```
*No main guard: each child re-runs the module body and tries to start its own pool. Excerpt of the output; the parent then hung until the timeout killed it.*

Executors lose exceptions quietly. A function submitted with `executor.submit` that raises stores the exception in its Future; nothing is raised until someone calls `result()` or `exception()`. Generated code like `[ex.submit(send, m) for m in msgs]` that never reads the futures hides every failure. With `executor.map`, the [concurrent.futures docs](https://docs.python.org/3/library/concurrent.futures.html) say an exception "will be raised when its value is retrieved from the iterator", not when map is called.

```
from concurrent.futures import ThreadPoolExecutor

def send(msg):
    if msg == "b":
        raise ValueError(f"could not send {msg}")
    return msg

with ThreadPoolExecutor() as ex:
    futures = [ex.submit(send, m) for m in "abc"]
print("block exited, nothing raised")
print([repr(f.exception()) for f in futures])

with ThreadPoolExecutor() as ex:
    results = ex.map(send, "abc")
    print("map created")
    try:
        print(list(results))
    except ValueError as e:
        print("raised while iterating:", e)

$ python3.15 e13_futures.py
block exited, nothing raised
['None', "ValueError('could not send b')", 'None']
map created
raised while iterating: could not send b
```
*The with block exited cleanly although one send failed. map raised only when its results were consumed.*

> **tip:** Pool sizes: since 3.13 the executors size their default worker count from `os.process_cpu_count()`, the CPUs usable by this process (CPU affinity), instead of `os.cpu_count()`, all CPUs in the machine ([What's New in 3.13](https://docs.python.org/3/whatsnew/3.13.html)). Code that sizes its own pool from `os.cpu_count()` can still oversubscribe a pinned process.

> **tip:** Also from the docs: joining a process before draining the Queue it writes to can deadlock (programming guidelines), and since 3.12 the fork start method raises a DeprecationWarning when Python detects that the process has multiple threads (start method docs). Pass resources to children as arguments instead of relying on inherited globals.

> **key:** Assume a fresh interpreter: pass all state as picklable arguments, define worker functions at module level, guard the entry point, and name the start method explicitly when behavior depends on it.

**Quiz:** A data pipeline loads a model into a global in `main()`, then uses `ProcessPoolExecutor` whose workers read that global. It worked on Ubuntu with Python 3.12. What happens on 3.14?
A. Workers start with forkserver, re-import the module and see the global's import-time value (for example None)
B. Nothing changes
C. Workers crash with a SyntaxError
D. The executor silently switches to threads

*Answer:* A. Workers start with forkserver, re-import the module and see the global's import-time value (for example None). 3.14 made forkserver the default on Linux. Workers no longer inherit the parent's memory. Load the model in a worker initializer or pass what is needed as arguments.

## Lesson 19: asyncio: forgotten awaits and blocking the event loop

asyncio runs many **coroutines** on one thread. An `async def` function returns a coroutine object when called; nothing in its body runs until something awaits it or wraps it in a task. The **event loop** switches between coroutines only at `await` points. (How futures, wakers and executors work underneath is in *Async runtimes (Tokio) and coroutines*; the Python-specific traps follow.)

So the first trap: calling an async function without `await` does nothing. The coroutine object is created and thrown away.

```
import asyncio

async def save(record):
    await asyncio.sleep(0.01)
    print("saved", record)

async def main():
    save({"id": 1})              # missing await
    print("done")

asyncio.run(main())

$ python3.15 - < l15_noawait.py
<stdin>:8: RuntimeWarning: coroutine 'save' was never awaited
RuntimeWarning: Enable tracemalloc to get the object allocation traceback
done
```
*'saved' never prints. The only signal is a RuntimeWarning when the unused coroutine is garbage-collected.*

The [asyncio development guide](https://docs.python.org/3/library/asyncio-dev.html) lists this as "Detect never-awaited coroutines". The warning goes to stderr, so in a server it lands in a log, and the request still returns success. In review, look for any call to an `async def` function whose result is not awaited, gathered, or passed to `create_task`.

The second trap is the opposite: calling something that *blocks* inside a coroutine. `time.sleep`, synchronous HTTP clients, file reads and heavy computation hold the thread, so no other coroutine runs until they return. The guide says blocking code "should not be called directly from the event loop thread".

```
import asyncio, time

async def handler(name):
    time.sleep(0.2)              # blocking call inside a coroutine
    return name

async def main():
    t0 = time.perf_counter()
    await asyncio.gather(*(handler(i) for i in range(5)))
    print(f"blocking:  {time.perf_counter() - t0:.2f} s")

    async def good(name):
        await asyncio.sleep(0.2)
        return name
    t0 = time.perf_counter()
    await asyncio.gather(*(good(i) for i in range(5)))
    print(f"awaiting:  {time.perf_counter() - t0:.2f} s")

asyncio.run(main())

$ python3.15 l15_block.py
blocking:  1.03 s
awaiting:  0.20 s
```
*Five handlers that block for 0.2 s run one after another (1.03 s). With await asyncio.sleep they overlap (0.20 s).*

**Animation: One thread, one loop**
1. time.sleep blocks the only thread. Each handler waits for the previous one: 5 x 0.2 s.
2. await asyncio.sleep hands control back to the loop, which starts all five waits and wakes them together.

asyncio's **debug mode** catches blocking calls: callbacks or task steps that run longer than 100 ms are logged. The guide lists the ways to enable it: `PYTHONASYNCIODEBUG=1`, `asyncio.run(..., debug=True)`, or the [Python Development Mode](https://docs.python.org/3/library/devmode.html) (`python -X dev`), which also shows DeprecationWarning and ResourceWarning.

```
import asyncio, time

async def handler(name):
    time.sleep(0.2)              # blocking call inside a coroutine
    return name

async def main():
    t0 = time.perf_counter()
    await asyncio.gather(*(handler(i) for i in range(5)))
    print(f"blocking:  {time.perf_counter() - t0:.2f} s")

    async def good(name):
        await asyncio.sleep(0.2)
        return name
    t0 = time.perf_counter()
    await asyncio.gather(*(good(i) for i in range(5)))
    print(f"awaiting:  {time.perf_counter() - t0:.2f} s")

asyncio.run(main())

$ python3.15 -X dev - < l15_block.py
Executing <Task finished name='Task-2' coro=<handler() done, defined at <stdin>:3> result=0 created at /opt/homebrew/Cellar/python@3.15/3.15.2/Frameworks/Python.framework/Versions/3.15/lib/python3.15/asyncio/tasks.py:755> took 0.204 seconds
...(4 more lines like it, one per task)
blocking:  1.04 s
awaiting:  0.20 s
```
*Debug mode names each task that held the loop for about 0.2 s. Output shortened as marked.*

Fixes: use the async version of the library (an async HTTP client such as `httpx.AsyncClient` or `aiohttp`, `asyncio.sleep`), or move blocking work to a thread with [`asyncio.to_thread`](https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread) or to a process pool for CPU-bound work. With the GIL only one thread runs Python bytecode at a time, so `to_thread` keeps the loop responsive but does not make CPU-bound pure-Python code faster.

> **warn:** `loop = asyncio.get_event_loop()` at module level or in synchronous code is still common in generated examples. Since 3.14 it raises RuntimeError when there is no current event loop ([event loop docs](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.get_event_loop)); 3.12 and 3.13 only warned. Use `asyncio.run(main())`, and `asyncio.get_running_loop()` inside coroutines (lesson 22 has the version table).

> **key:** Every call to an `async def` function must be awaited or scheduled. Nothing inside a coroutine may block: run tests under `python -X dev` and treat slow-callback logs as bugs.

**Quiz:** Inside `async def handler()`, an assistant calls `requests.get(url)` (a synchronous HTTP client). What is the effect under load?
A. None; asyncio patches requests
B. requests.get raises inside a coroutine
C. It runs in a background thread automatically
D. Every other request on that event loop waits while this one blocks the thread

*Answer:* D. Every other request on that event loop waits while this one blocks the thread. A synchronous call holds the only thread the loop has, so all other coroutines stall until it returns. Use an async client or `await asyncio.to_thread(requests.get, url)`.

## Lesson 20: asyncio tasks: lost exceptions, weak references and cancellation

`asyncio.create_task(coro)` schedules a coroutine to run concurrently and returns a **Task** object. Generated code often uses it as fire-and-forget and drops the result. Two problems follow.

First, the [create_task docs](https://docs.python.org/3/library/asyncio-task.html#asyncio.create_task) warn: "The event loop only keeps weak references to tasks. A task that isn't referenced elsewhere may get garbage collected at any time, even before it's done." The docs recommend keeping tasks in a set and removing each one when done. Second, if nobody awaits the task, its exception is never delivered to your code. It is only logged, as "Task exception was never retrieved", when the task object is destroyed.

```
import asyncio

async def send_email(to):
    await asyncio.sleep(0.01)
    raise ConnectionError(f"SMTP refused {to}")

async def main():
    asyncio.create_task(send_email("ana@x.io"))   # fire and forget
    await asyncio.sleep(0.1)
    print("request finished OK")

asyncio.run(main())

$ python3.15 - < l16_never.py
Task exception was never retrieved
future: <Task finished name='Task-2' coro=<send_email() done, defined at <stdin>:3> exception=ConnectionError('SMTP refused ana@x.io')>
Traceback (most recent call last):
  File "<stdin>", line 5, in send_email
ConnectionError: SMTP refused ana@x.io
request finished OK
```
*The email failed, the request reported success, and the only trace is a log line.*

The structured alternative is [`asyncio.TaskGroup`](https://docs.python.org/3/library/asyncio-task.html#task-groups) (3.11+). Tasks created in an `async with TaskGroup()` block are owned by it: the block waits for all of them, and the first failure cancels the rest and raises an ExceptionGroup. Compare [`asyncio.gather`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather): by default the first exception propagates immediately, but the docs note that the other awaitables "won't be cancelled and will continue to run".

```
import asyncio

async def job(i):
    await asyncio.sleep(0.01 * i)
    if i == 1:
        raise ValueError("job 1 failed")
    print("job", i, "finished")
    return i

async def main():
    try:
        print(await asyncio.gather(job(0), job(1), job(2)))
    except ValueError as e:
        print("gather raised:", e)
    await asyncio.sleep(0.05)          # job 2 was not cancelled; it keeps running
    try:
        async with asyncio.TaskGroup() as tg:
            for i in range(3):
                tg.create_task(job(i))
    except* ValueError as eg:
        print("TaskGroup raised:", eg.exceptions)
    await asyncio.sleep(0.05)

asyncio.run(main())

$ python3.15 l16_gather.py
job 0 finished
gather raised: job 1 failed
job 2 finished
job 0 finished
TaskGroup raised: (ValueError('job 1 failed'),)
```
*After gather raised, job 2 still finished in the background. TaskGroup cancelled job 2 when job 1 failed and raised an ExceptionGroup, caught with except*.*

**Animation: gather versus TaskGroup when one job fails**
1. gather: job 1 raises. The exception goes straight to the caller.
2. job 2 is not cancelled and keeps running after the caller has moved on: work nobody is waiting for.
3. TaskGroup: job 1 raises, so the group cancels its siblings first.
4. Only when every task has finished does the async with block exit, raising ExceptionGroup.

Cancellation is the second half. `task.cancel()` does not stop a task; the [task cancellation docs](https://docs.python.org/3/library/asyncio-task.html#task-cancellation) explain that it raises `CancelledError` inside the coroutine at the await where it is suspended, so cleanup can run. Since 3.8, [`CancelledError` is a subclass of BaseException](https://docs.python.org/3/library/asyncio-exceptions.html#asyncio.CancelledError), not Exception, and the docs say that in almost all situations it must be re-raised.

**Predict:** A polling coroutine wraps its `await asyncio.sleep(...)` in `try: ... except Exception: print('retrying')`. Another version uses a bare `except:` and returns. Which one can be cancelled?

*Answer:* The `except Exception` version: CancelledError passes through it and the task ends cancelled. The bare except (or `except BaseException`) catches CancelledError, so the task ignores the cancel and returns a normal result. Timeouts (`asyncio.timeout`, `wait_for`) and TaskGroup shutdown are built on cancellation, so swallowing it breaks them too.

```
import asyncio

async def poll():
    while True:
        try:
            await asyncio.sleep(0.05)
        except Exception:        # looks safe: CancelledError is not an Exception
            print("retrying")

async def poll_bad():
    while True:
        try:
            await asyncio.sleep(0.05)
        except BaseException as e:   # or a bare except:
            print("swallowed", type(e).__name__)
            return "kept running"

async def main():
    for fn in (poll, poll_bad):
        t = asyncio.create_task(fn())
        await asyncio.sleep(0.01)
        t.cancel()
        try:
            print(fn.__name__, "result:", await t)
        except asyncio.CancelledError:
            print(fn.__name__, "cancelled cleanly")

print(asyncio.CancelledError.__mro__)
asyncio.run(main())

$ python3.15 l16_swallow.py
(<class 'asyncio.exceptions.CancelledError'>, <class 'BaseException'>, <class 'object'>)
poll cancelled cleanly
swallowed CancelledError
poll_bad result: kept running
```
*poll is cancelled cleanly. poll_bad swallows CancelledError and returns as if nothing happened.*

`gather(*(fetch(u) for u in urls))` starts every coroutine at once. With 50,000 URLs that is 50,000 open connections and a likely ban from the server. Bound the fan-out with `asyncio.Semaphore`; the [asyncio sync docs](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Semaphore) say the preferred way to use one is `async with sem:`.

```
import asyncio
from contextlib import nullcontext

active = peak = 0

async def fetch(i, limit):
    global active, peak
    async with limit:
        active += 1
        peak = max(peak, active)
        await asyncio.sleep(0.01)      # stands in for a network call
        active -= 1

async def main():
    global peak
    await asyncio.gather(*(fetch(i, nullcontext()) for i in range(1000)))
    print("plain gather, peak in flight:", peak)
    peak, sem = 0, asyncio.Semaphore(20)
    await asyncio.gather(*(fetch(i, sem) for i in range(1000)))
    print("with Semaphore(20), peak:", peak)

asyncio.run(main())

$ python3.15 e15_sem.py
plain gather, peak in flight: 1000
with Semaphore(20), peak: 20
```
*Plain gather had all 1,000 requests in flight at once. With a semaphore of 20, never more than 20.*

> **warn:** asyncio's Lock, Event and Semaphore "are not thread-safe, therefore they should not be used for OS thread synchronization" and take no timeout argument ([asyncio sync docs](https://docs.python.org/3/library/asyncio-sync.html)). Use `threading` primitives across threads and `asyncio.timeout()` (3.11) for deadlines.

> **key:** Keep a reference to every task and await it (TaskGroup does both). Never swallow CancelledError: if you catch it for cleanup, re-raise it.

**Quiz:** Which pattern guarantees that a background job's exception reaches your code and that siblings stop on failure?
A. `asyncio.create_task(job())` with the result ignored
B. `async with asyncio.TaskGroup() as tg: tg.create_task(a()); tg.create_task(b())`
C. `await asyncio.gather(a(), b())` with default arguments
D. `asyncio.ensure_future(job())`

*Answer:* B. `async with asyncio.TaskGroup() as tg: tg.create_task(a()); tg.create_task(b())`. TaskGroup holds strong references, waits for all tasks, cancels the rest on the first failure and raises an ExceptionGroup. Plain create_task drops exceptions into a log; gather propagates the first exception but leaves the others running.

## Lesson 21: Imports: circular imports, copied bindings and lazy imports

An import does three things: find the module, create a module object and put it in `sys.modules`, then **execute the module's top-level code** once. The [import system reference](https://docs.python.org/3/reference/import.html) describes the machinery. Because the module is registered before its body finishes, a second import of the same module during that time gets a *partially initialized* module.

That is how circular imports fail. `models.py` imports `services`, and `services.py` does `from models import User`. When services runs, models is in `sys.modules` but has not reached `class User` yet. The [Programming FAQ](https://docs.python.org/3/faq/programming.html#how-can-i-have-modules-that-mutually-import-each-other) walks through exactly these steps.

```
# models.py
from services import notify       # models needs services...

class User:
    pass

# services.py
from models import User           # ...and services needs models

def notify(user: User):
    print("notify", user)

# main.py
import models

$ python3.12 main.py | tail -1; python3.15 main.py | tail -1
ImportError: cannot import name 'User' from partially initialized module 'models' (most likely due to a circular import) (.../imp/circ/models.py)
ImportError: cannot import name 'User' from 'models' (consider renaming '.../imp/circ/models.py' if it has the same name as a library you intended to import)
```
*Last line of each traceback, path shortened to '...'. 3.12 names the circular import; 3.13, 3.14 and 3.15 suggest renaming the file instead, so read the whole traceback, where both files appear.*

**Animation: A partially initialized module**
1. main imports models. models is added to sys.modules (empty so far) and starts running.
2. Line 1 of models imports services, which starts running before models defines User.
3. services does from models import User. models is found in sys.modules, half-built, with no User yet: ImportError.

Fixes: move the shared type into a third module both can import, import the module rather than the name (`import models`, then `models.User` inside functions), or import inside the function that needs it. For annotations only, `if typing.TYPE_CHECKING:` imports are skipped at run time.

`from settings import DEBUG` has its own trap: it creates a new name in the importing module bound to the *current* object. Rebinding `settings.DEBUG` later, as a test fixture or config reload does, does not change the copy.

```
# settings.py
DEBUG = False

# app.py
from settings import DEBUG       # copies the binding at import time

def handler():
    return "debug page" if DEBUG else "normal page"

# main.py
import settings, app
settings.DEBUG = True            # e.g. a test fixture or a config reload
print(app.handler(), app.DEBUG, settings.DEBUG)

$ python3.15 main.py
normal page False True
```
*app still sees False. Read settings.DEBUG at call time, or patch app.DEBUG.*

A file named after a standard library module (`random.py`, `json.py`, `email.py`) shadows it, because the script's directory comes first on [`sys.path`](https://docs.python.org/3/library/sys.html#sys.path). Since 3.13 the error message says so ([What's New in 3.13](https://docs.python.org/3/whatsnew/3.13.html)).

```
# random.py (a local helper)
# a helper file an assistant named after what it does
def pick(): return 4

# main.py
import random
print(random.randint(1, 6))

$ python3.15 main.py
    print(random.randint(1, 6))
          ^^^^^^^^^^^^^^
AttributeError: module 'random' has no attribute 'randint' (consider renaming '.../imp/shadow/random.py' since it has the same name as the standard library module named 'random' and prevents importing that standard library module)
```
*Path shortened to '...'.*

Python 3.15 adds explicit lazy imports ([PEP 810](https://peps.python.org/pep-0810/)): `lazy import json` defers loading until the name is first used. That cuts start-up time, and moves import errors to the first use. What's New says such failures are raised "at the point of first use rather than at import time", and `lazy` is a SyntaxError inside `try`/`except`, so the common optional-dependency pattern cannot simply be made lazy.

```
lazy import yaml_fast            # typo'd or missing optional dependency

print("startup ok")

def export(data):
    return yaml_fast.dump(data)  # the import really happens here

try:
    export({"a": 1})
except ImportError as e:
    print(type(e).__name__ + ":", e)

$ python3.15 - < l17_lazy.py
startup ok
ModuleNotFoundError: No module named 'yaml_fast'
```
*Start-up succeeds; the missing module fails only when export() runs.*

```
try:
    lazy import ujson as json
except ImportError:
    import json

$ python3.15 - < l17_lazytry.py
  File "<stdin>", line 2
SyntaxError: lazy import not allowed inside try/except blocks
```
*The fallback-import idiom with lazy is rejected at compile time.*

> **key:** Module bodies run once, in import order; `from x import y` copies a binding; local files shadow stdlib names; lazy imports move failures to first use.

**Quiz:** Tests patch `config.TIMEOUT = 1`, but `client.py` did `from config import TIMEOUT` and still uses 30. Which fix is correct?
A. In client.py, `import config` and read `config.TIMEOUT` when needed (or patch `client.TIMEOUT`)
B. Call importlib.reload(config) in the test
C. Make TIMEOUT a global in config
D. Add `global TIMEOUT` in the test

*Answer:* A. In client.py, `import config` and read `config.TIMEOUT` when needed (or patch `client.TIMEOUT`). from-import created `client.TIMEOUT`, bound to the old object. Reading the attribute through the module at call time sees the patch. Reloading config would not update client's copy either.

## Lesson 22: Version drift: syntax and APIs that are too new, removed or changed

A generated handler catches network errors with `except TimeoutError, ConnectionError:`. It runs on the developer's Python 3.14. The project also supports 3.12, and there the whole module fails to import with a SyntaxError. In Python 2 that line meant something else, it was an error from 3.0 to 3.13, and [PEP 758](https://peps.python.org/pep-0758/) made it legal in 3.14.

Generated code is written from text that spans many Python versions, and nothing in it records which one a line needs. The script below compiles five constructs on each installed interpreter: f-strings that reuse the outer quote ([PEP 701](https://peps.python.org/pep-0701/), 3.12), the `type` statement (3.12), unparenthesized `except A, B` (3.14), template strings ([PEP 750](https://peps.python.org/pep-0750/), 3.14) and `lazy import` (3.15).

```
import subprocess

SNIPPETS = {
    "f'{d[\"k\"]}' (PEP 701)":  'd = {"k": 1}\nf"{d["k"]}"',
    "type X = ... (PEP 695)":   "type Vec = list[float]",
    "except A, B: (PEP 758)":   "try: pass\nexcept ValueError, TypeError: pass",
    "t'...' (PEP 750)":         'name = "x"\nt"hi {name}"',
    "lazy import (PEP 810)":    "lazy import json",
}
CHECK = "import sys; compile(sys.stdin.read(), 'f', 'exec')"
print(f"{'':26}" + "".join(f"{'3.' + str(v):<6}" for v in range(11, 16)))
for label, src in SNIPPETS.items():
    row = []
    for v in range(11, 16):
        r = subprocess.run([f"python3.{v}", "-c", CHECK], input=src,
                           capture_output=True, text=True)
        row.append("ok" if r.returncode == 0 else "Error")
    print(f"{label:26}" + "".join(f"{c:<6}" for c in row))

$ python3.15 n5_syntax.py
                          3.11  3.12  3.13  3.14  3.15  
f'{d["k"]}' (PEP 701)     Error ok    ok    ok    ok    
type X = ... (PEP 695)    Error ok    ok    ok    ok    
except A, B: (PEP 758)    Error Error Error ok    ok    
t'...' (PEP 750)          Error Error Error ok    ok    
lazy import (PEP 810)     Error Error Error Error ok
```
*Real compile results from CPython 3.11 to 3.15. A SyntaxError fails the whole module at import, not just the function that uses it.*

**Animation: What appeared and what broke, 3.11 to 3.15**
1. Top row: syntax and APIs added in each release. Bottom row: removals and behaviour changes. A model's training data mixes all of these versions.
2. The project supports 3.11 and up, and the code was written against 3.15. Every addition after 3.11 is a SyntaxError, ImportError or AttributeError on the oldest supported version.
3. The code was copied from an older tutorial and runs on 3.15. Now the bottom row bites: removed modules fail at import, and changed behaviour fails later or silently.
4. A CI matrix with the oldest and the newest supported version catches both rows. Testing only on the developer's version catches neither.

**APIs that are too new** fail later, when the line runs: `itertools.batched` (3.12), `os.process_cpu_count` and `copy.replace` (3.13), `map(..., strict=True)` and the `\z` regex anchor (3.14), `re.prefixmatch` (3.15).

**Modules that were removed** fail at import. 3.12 removed distutils, imp, asynchat, asyncore and smtpd, plus unittest aliases such as `assertEquals` and `failUnless` ([What's New in 3.12](https://docs.python.org/3/whatsnew/3.12.html)). 3.13 removed 19 "dead batteries" including cgi, crypt, pipes and telnetlib ([PEP 594](https://peps.python.org/pep-0594/), [What's New in 3.13](https://docs.python.org/3/whatsnew/3.13.html)). Models trained on older code still write `import imp`, `pipes.quote` and `self.assertEquals`.

```
import subprocess

CHECKS = {
    "itertools.batched":   "import itertools; itertools.batched",
    "os.process_cpu_count": "import os; os.process_cpu_count",
    "copy.replace":        "import copy; copy.replace",
    "map(strict=True)":    "list(map(int, [1], strict=True))",
    "re \\z anchor":       "import re; re.compile(r'a\\z')",
    "re.prefixmatch":      "import re; re.prefixmatch",
    "import distutils":    "import distutils",
    "import imp":          "import imp",
    "import cgi":          "import cgi",
    "TestCase.assertEquals": "import unittest; unittest.TestCase.assertEquals",
}
print(f"{'':23}" + "".join(f"{'3.' + str(v):<6}" for v in range(11, 16)))
for label, code in CHECKS.items():
    row = []
    for v in range(11, 16):
        r = subprocess.run([f"python3.{v}", "-W", "ignore", "-c", code], capture_output=True)
        row.append("ok" if r.returncode == 0 else "Error")
    print(f"{label:23}" + "".join(f"{c:<6}" for c in row))

$ python3.15 n5_api.py
                       3.11  3.12  3.13  3.14  3.15  
itertools.batched      Error ok    ok    ok    ok    
os.process_cpu_count   Error Error ok    ok    ok    
copy.replace           Error Error ok    ok    ok    
map(strict=True)       Error Error Error ok    ok    
re \z anchor           Error Error Error ok    ok    
re.prefixmatch         Error Error Error Error ok    
import distutils       ok    Error Error Error Error 
import imp             ok    Error Error Error Error 
import cgi             ok    ok    Error Error Error 
TestCase.assertEquals  ok    Error Error Error Error
```
*Each cell is a real import or attribute lookup on that version. The top six fail on old versions, the bottom four on new ones.*

**Behaviour changes** are worse, because nothing fails at import:

- 3.11: the mixin Enum format change (lesson 13).
- 3.14: `asyncio.get_event_loop()` raises RuntimeError when there is no current loop ([event loop docs](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.get_event_loop)); 3.12 and 3.13 only warned. Use `asyncio.run()`, or `get_running_loop()` inside coroutines.
- 3.14: NotImplemented in a boolean context raises TypeError (lesson 6).
- 3.14: annotations are evaluated lazily ([PEP 649](https://peps.python.org/pep-0649/)). An annotation naming an undefined class used to fail when `def` ran; now the def succeeds and the NameError appears when something reads the annotations, such as a dataclass-style framework at first use.

The course has already met others: the small-int cache range (3.15, lesson 5), UTF-8 mode (3.15, lesson 12), the forkserver default (3.14, lesson 18) and `return` in `finally` (3.14, lesson 14).

```
import asyncio, sys, warnings
warnings.simplefilter("default")

def handler(req: Request) -> None:      # Request is never imported
    pass

print(sys.version_info[:2], "def succeeded")
try:
    handler.__annotations__
except NameError as e:
    print("NameError on access:", e)

try:
    loop = asyncio.get_event_loop()
    print("get_event_loop returned a loop")
except RuntimeError as e:
    print("RuntimeError:", e)

$ python3.13 - < n5_behav.py
Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
NameError: name 'Request' is not defined

$ python3.15 - < n5_behav.py
(3, 15) def succeeded
NameError on access: name 'Request' is not defined
RuntimeError: There is no current event loop in thread 'MainThread'.
```
*Same file, two versions. On 3.13 the def fails immediately. On 3.15 the def succeeds, the NameError moves to the first read of the annotations, and get_event_loop raises.*

**Predict:** The project's `requires-python` is `>=3.12`. A new file uses `except TimeoutError, ConnectionError:`. CI runs only on 3.14. What happens when a user installs the package on 3.12?

*Answer:* Importing the module raises SyntaxError ("multiple exception types must be parenthesized") and nothing in it can be used. CI passed because 3.14 accepts the syntax. Adding 3.12 to the CI matrix, or telling the linter the target version, catches it before release.

**Comparing version strings.** `sys.version[:3]` was `'3.1'` on Python 3.10, so checks like `sys.version[:3] >= "3.8"` became False, and string comparison says `"3.10" < "3.9"`. PyYAML fixed exactly this in its test suite before 3.10 shipped ([pyyaml PR 329](https://github.com/yaml/pyyaml/pull/329), "Fix for Python 3.10"). Compare `sys.version_info >= (3, 8)`, and for library versions use a real parser such as `packaging.version.Version`: `tuple(map(int, v.split(".")))` breaks on `"2.0rc1"`.

```
import sys

version = "3.10.4 (main, Apr  2 2022, 09:04:19)"   # what sys.version looked like on 3.10
print(repr(version[:3]), version[:3] >= "3.8", "3.10" < "3.9")
print(sys.version_info >= (3, 8), sys.version_info[:2])

lib_version = "2.0rc1"
try:
    print(tuple(map(int, lib_version.split("."))))
except ValueError as e:
    print("ValueError:", e)

$ python3.15 - < n5_sysver.py
'3.1' False True
True (3, 15)
ValueError: invalid literal for int() with base 10: '0rc1'
```
*Slicing gave '3.1', which compares as older than 3.8. version_info is a tuple of ints and compares correctly; naive int parsing fails on a pre-release.*

Research on models agrees that this is common. Wang et al. ([arXiv 2406.09834](https://arxiv.org/abs/2406.09834)) tested 7 code LLMs on 145 API mappings from 8 Python libraries with 28,125 completion prompts, and found deprecated API use in LLM completions frequent. GitChameleon ([arXiv 2411.05830](https://arxiv.org/abs/2411.05830)) built 116 Python problems pinned to specific library versions with executable tests, to measure whether models can write code for the version asked. Invented package names (slopsquatting) are a supply-chain issue covered in *Software supply chain security*.

```
import sys

if sys.version[:3] >= "3.8":
    pass

VERSION = tuple(map(int, __version__.split(".")))

try:
    pass
except TimeoutError, ConnectionError:
    pass

$ ruff check --output-format concise --select YTT,RUF048 --target-version py312 drift.py
drift.py:3:4: YTT101 `sys.version[:3]` referenced (python3.10), use `sys.version_info`
drift.py:6:17: RUF048 `__version__` may contain non-integral-like elements
drift.py:10:8: invalid-syntax: Multiple exception types must be parenthesized on Python 3.12 (syntax was added in Python 3.14)
Found 3 errors.
```
*Told the target is 3.12, Ruff reports the 3.14-only except syntax as an error, plus the version slice (YTT101) and the int parsing (RUF048). Ruff reads the target from requires-python in pyproject.toml too.*

> **tip:** Set `requires-python` in pyproject.toml so linters know the oldest target ([Ruff target-version](https://docs.astral.sh/ruff/settings/#target-version)), run the tests on the oldest and the newest supported Python, and run once with `-W error::DeprecationWarning` to see what the next release will remove.

> **key:** Every line of generated Python has an implied version. Check new syntax and APIs against the oldest supported version and old modules against the newest, and let CI run both.

**Quiz:** `requires-python = ">=3.11"`. Which line fails on Python 3.11?
A. `from datetime import UTC`
B. `async with asyncio.TaskGroup() as tg:`
C. `for chunk in itertools.batched(rows, 100):`
D. `import tomllib`

*Answer:* C. `for chunk in itertools.batched(rows, 100):`. itertools.batched arrived in 3.12, so 3.11 raises AttributeError. datetime.UTC, asyncio.TaskGroup and tomllib are all new in 3.11 and work there.

**Quiz:** What is the right review comment on `if sys.version[:3] >= "3.8":`?
A. Fine, version strings compare correctly
B. Use `sys.version_info >= (3, 8)`: the slice is '3.1' on 3.10 and strings compare character by character
C. Use `sys.version[:4]` to fit two-digit minor versions
D. Use `float(sys.version[:4]) >= 3.8`

*Answer:* B. Use `sys.version_info >= (3, 8)`: the slice is '3.1' on 3.10 and strings compare character by character. String slices and comparisons break at two-digit minors: '3.1' < '3.8' and '3.10' < '3.9'. A 4-character slice is still a string, so '3.10' >= '3.8' is False; float() of it raises ValueError on 3.9 ('3.9.') and gives 3.1 on 3.10. version_info compares tuples of ints.

## Lesson 23: Tests that pass for the wrong reason: mocks, asserts and discovery

When the same assistant writes the code and its tests, both can share the same wrong belief, and a green test suite then proves nothing. Python's test tools make this easy in specific, mechanical ways. The general habit (tests must fail when the code is wrong) is in *Reviewing AI-generated code*; this lesson is the Python machinery that defeats it.

Start with mocks. A `unittest.mock.Mock` creates any attribute on first access and accepts any call. If the code calls an invented method `client.fetch_json(...)`, and the test asserts that `fetch_json` was called, the test passes, and the bug ships. The [mock docs on autospeccing](https://docs.python.org/3/library/unittest.mock.html#autospeccing) describe the fix: `create_autospec(Client)`, or `patch(..., autospec=True)`, builds a mock with the real object's attributes and signatures.

```
from unittest import mock

class Client:
    def fetch(self, url, timeout):
        raise NotImplementedError("real HTTP")

def sync(client):
    return client.fetch_json("https://api/items")   # invented method

c = mock.Mock()
sync(c)
c.fetch_json.assert_called_once_with("https://api/items")
print("unspecced Mock: test passes")

c2 = mock.create_autospec(Client, instance=True)
try:
    sync(c2)
except AttributeError as e:
    print("AttributeError:", e)
try:
    c2.fetch("https://api/items")                    # timeout missing
except TypeError as e:
    print("TypeError:", e)

$ python3.15 n6_spec.py
unspecced Mock: test passes
AttributeError: Mock object has no attribute 'fetch_json'
TypeError: missing a required argument: 'timeout'
```
*The plain Mock accepted an invented method. The autospec raised AttributeError for it and TypeError for a call missing the timeout argument.*

**Animation: The same test against Mock() and create_autospec**
1. The code under test calls client.fetch_json, a method the real Client does not have. The real class has only fetch(url, timeout).
2. A plain Mock creates fetch_json on first access and records the call. The test's own assertion uses the same invented name, so it passes.
3. create_autospec copies the real class's attributes and signatures. fetch_json does not exist, so the call fails in the test, where it should.
4. Signatures are checked too: c.fetch(url) without timeout raises TypeError against the spec, but succeeds against a plain Mock.

**Assertion typos.** A misspelled assertion method is just another auto-created attribute: it returns a Mock and checks nothing. The mock docs say that by default "accessing any attribute whose name starts with assert, assret, asert, aseert or assrt will raise an AttributeError", and 3.12 also rejects common names without the `assert_` prefix, such as `called_once_with` ([cpython issue 100690](https://github.com/python/cpython/issues/100690)). Names outside those lists still pass silently, and `assert m.save.called` passes for any call with any arguments.

This is old: a 2015 Yelp engineering post ([assert_called_once: Threat or Menace](https://engineeringblog.yelp.com/2015/02/assert_called_once-threat-or-menace.html)) shows a test calling `assert_called_once()`, which mock did not have then, and passing whatever the code did.

**Predict:** A refactor deletes the production line `client.save(1)`. The test still says `client.save.called_once_with(1)`. Does the test fail on Python 3.11? On 3.15?

*Answer:* On 3.11 it passes: `called_once_with` is an auto-created attribute and calling it checks nothing. On 3.12 and later it raises AttributeError, because the name is on the list of assertion-like names without the `assert_` prefix. A name not on any list, like `calledonce`, passes on every version.

```
import sys
from unittest import mock

def checkout(client):
    pass                       # the client.save(1) call was deleted

client = mock.Mock()
checkout(client)
print(sys.version_info[:2], end=" ")
try:
    client.save.called_once_with(1)
    print("called_once_with: silent pass", end=" | ")
except AttributeError as e:
    print("AttributeError:", e, end=" | ")
client.save.calledonce
print("calledonce: silent pass")

$ python3.11 - < n6_typo.py
(3, 11) called_once_with: silent pass | calledonce: silent pass
$ python3.15 - < n6_typo.py
(3, 15) AttributeError: 'called_once_with' is not a valid assertion. Use a spec for the mock if 'called_once_with' is meant to be an attribute | calledonce: silent pass
```
*The same test file on two versions. 3.15 catches called_once_with; neither catches calledonce.*

**Patch where the name is looked up.** The mock docs: "patch where an object is looked up, which is not necessarily the same place as where it is defined." After `from payments import charge`, the module `orders` has its own name `charge` bound to the function (lesson 21). Patching `payments.charge` replaces the name in payments, but `orders.place` still calls the original. Generated tests often patch `requests.get` when the module did `from requests import get`.

```
# payments.py
def charge(amount):
    raise RuntimeError("real card charged")

# orders.py
from payments import charge

def place(amount):
    return charge(amount)

# test_orders.py
from unittest import mock
import orders

def try_patch(target):
    with mock.patch(target, return_value="ok"):
        try:
            return orders.place(10)
        except RuntimeError as e:
            return f"RuntimeError: {e}"

print("patch('payments.charge'):", try_patch("payments.charge"))
print("patch('orders.charge'):  ", try_patch("orders.charge"))

$ python3.15 test_orders.py
patch('payments.charge'): RuntimeError: real card charged
patch('orders.charge'):   ok
```
*Patching the defining module left orders.charge pointing at the real function. Patching the module that uses it worked.*

Three unittest mistakes that cannot fail:

- `self.assertTrue(result, expected)` passes for any truthy result: the second argument is the failure message. The [unittest docs](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertTrue) recommend specific methods such as `assertEqual(a, b)`.
- A comparison on its own line, `total(x) == 42` without `assert`, computes a bool and discards it.
- A method whose name does not start with `test` (the loader's `testMethodPrefix`) is never collected. Returning a value from a test method has been deprecated since 3.11, and duplicate names (lesson 9) hide the first test.

**Exception assertions that are too broad** pass on the wrong error: `assertRaises(Exception)` or `pytest.raises(Exception)` around a call that fails with a TypeError from a typo is a green test.

```
import unittest

def total(items):
    return sum(items) - 1          # off by one

class TestTotal(unittest.TestCase):
    def test_true_with_msg(self):
        self.assertTrue(total([20, 22]), 42)       # 42 is the msg argument
    def test_bare_comparison(self):
        total([20, 22]) == 42                       # no assert: does nothing
    def test_broad_raises(self):
        with self.assertRaises(Exception):
            total(None)                             # TypeError counts
    def check_total(self):                          # no test prefix: never runs
        self.assertEqual(total([20, 22]), 42)

r = unittest.main(argv=["x"], exit=False, verbosity=0).result
print("run:", r.testsRun, "failures:", len(r.failures))

$ python3.15 n6_asserts.py
----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
run: 3 failures: 0
```
*total() is off by one. Three tests ran and all passed; the one correct check was never collected.*

Finally, `assert` in production code is not a check. The [assert reference](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement) says "The current code generator emits no code for an assert statement when optimization is requested at compile time" (`python -O` or `PYTHONOPTIMIZE`). Input validation written as an assert disappears exactly where the deployment sets that flag. Raise a real exception instead. (`assert (cond, "msg")` is a different bug: it never fails at all, lesson 9.)

```
def withdraw(balance, amount):
    assert 0 < amount <= balance, "invalid amount"
    return balance - amount

print(withdraw(100, 500))

$ python3.15 - < n6_O.py
Traceback (most recent call last):
  File "<stdin>", line 5, in <module>
  File "<stdin>", line 2, in withdraw
AssertionError: invalid amount
$ python3.15 -O - < n6_O.py
-400
```
*The same withdrawal: rejected normally, allowed under -O, leaving a balance of -400.*

```
import pytest


def test_total(client, total):
    assert client.save.called_once_with(1)
    total == 42
    with pytest.raises(Exception):
        total.compute()
        total.save()

$ ruff check --output-format concise --select PGH005,B015,B017,PT011,PT012 tests.py
tests.py:5:12: PGH005 Non-existent mock method: `called_once_with`
tests.py:6:5: B015 Pointless comparison. Did you mean to assign a value? Otherwise, prepend `assert` or remove it.
tests.py:7:5: PT012 `pytest.raises()` block should contain a single simple statement
tests.py:7:10: B017 Do not assert blind exception: `Exception`
tests.py:7:24: PT011 `pytest.raises(Exception)` is too broad, set the `match` parameter or use a more specific exception
Found 5 errors.
```
*Ruff flags the assert on a non-existent mock method, the discarded comparison, and the broad pytest.raises with two statements. S101, in the last lesson's run, flags every assert, which is how to find asserts in production code.*

> **tip:** A quick mutation check during review: delete or break the line the test claims to cover and run the test. If it still passes, the test is not testing that line.

> **key:** A test proves something only if it can fail. Spec your mocks, assert with specific methods, patch the name the code under test looks up, and expect a narrow exception.

**Quiz:** `orders.py` does `from payments import charge`. Which patch makes `orders.place()` use the mock?
A. `mock.patch("payments.charge")`
B. `mock.patch("charge")`
C. `mock.patch("orders.charge")`
D. `mock.patch.object(payments, "charge")`

*Answer:* C. `mock.patch("orders.charge")`. The from-import created a separate binding orders.charge. Patching payments.charge (by string or with patch.object) changes only the payments module's name; a bare 'charge' is not an importable target.

**Quiz:** `self.assertTrue(total, 42)` runs with total = 41. What happens?
A. It passes, because 41 is truthy and 42 is only the failure message
B. It fails, because 41 != 42
C. It raises TypeError, because assertTrue takes one argument
D. It passes only under python -O

*Answer:* A. It passes, because 41 is truthy and 42 is only the failure message. assertTrue(expr, msg=None) checks bool(expr). 41 is truthy, so it passes, and 42 would only be printed on failure. Use assertEqual(total, 42).

## Lesson 24: Review drill and checklist for Python changes

Here is a function of the kind an assistant writes in seconds. It reads well, it runs, and its output looks plausible. Before reading on, find as many bugs as you can; each comes from an earlier lesson.

```
from datetime import datetime

def build_report(names, scores, seen=set()):
    rows = ((n, s) for n, s in zip(names, scores))
    stamp = datetime.utcnow()
    try:
        best = max(rows, key=lambda r: r[1])
    except:
        best = None
    report = []
    for name, score in rows:
        if name in seen:
            continue
        seen.add(name)
        if score is 100:
            name = name.rstrip(".bot")
        report.append((name, round(score / 3, 1)))
    return stamp, best, report

print(build_report(["ana", "bo", "cy.bot"], [100, 87, 100])[1:])
print(build_report(["ana", "bo", "cy.bot"], [100, 87])[1:])

$ python3.15 - < l18_drill.py
<stdin>:15: SyntaxWarning: "is" with 'int' literal. Did you mean "=="?
<stdin>:5: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
(('ana', 100), [])
(('ana', 100), [])
```
*Two warnings, then a report that is empty in both calls. The second call is also missing a score and says nothing.*

**Animation: Walking the drill line by line**
1. Lesson 2: seen=set() is created once at def time. Names reported in one call are skipped in the next.
2. Lesson 10: zip without strict=True drops the third name when a score is missing, and rows is a single-pass generator.
3. Lesson 16: utcnow() returns a naive datetime that later code will treat as local time.
4. Lesson 14: the bare except would also swallow KeyboardInterrupt. Worse, max() has now consumed every row.
5. Lesson 10 again: the for loop gets nothing, so the report is always empty. This is the bug the output shows.
6. Lesson 5: is 100 relies on the int cache (SyntaxWarning). Lesson 12: rstrip('.bot') strips a character set, not the suffix.
7. Lesson 11: float division plus half-to-even round(); fine for display, wrong for money.

```
from datetime import datetime, UTC

def build_report(names, scores, seen=None):
    seen = set() if seen is None else seen
    rows = list(zip(names, scores, strict=True))
    stamp = datetime.now(UTC)
    best = max(rows, key=lambda r: r[1], default=None)
    report = []
    for name, score in rows:
        if name in seen:
            continue
        seen.add(name)
        if score == 100:
            name = name.removesuffix(".bot")
        report.append((name, round(score / 3, 1)))
    return stamp, best, report

print(build_report(["ana", "bo", "cy.bot"], [100, 87, 100])[1:])
try:
    build_report(["ana", "bo", "cy.bot"], [100, 87])
except ValueError as e:
    print("ValueError:", e)

$ python3.15 -X dev -W error - < l18_fixed.py
(('ana', 100), [('ana', 33.3), ('bo', 29.0), ('cy', 33.3)])
ValueError: zip() argument 2 is shorter than argument 1
```
*The fixed version under development mode with warnings as errors: a real report, and the missing score is now a ValueError.*

Two flags did much of that work. `-X dev` turns on [Python Development Mode](https://docs.python.org/3/library/devmode.html) (shows DeprecationWarning and ResourceWarning, asyncio debug mode, debug memory hooks). `-W error` turns warnings into exceptions; on the original drill it stops compilation at `score is 100` with `SyntaxError: "is" with 'int' literal`. Run the test suite this way in CI. Linters and type checkers catch some of these patterns statically ([PEP 765](https://peps.python.org/pep-0765/) notes that Pylint, Ruff and flake8-bugbear already flag control flow in finally); the Ruff runs shown in this course used Ruff 0.17 in a local virtual environment, and their captions say which patterns no rule catches.

**Python review checklist** (data model and scope)

1. Mutable defaults in `def` lines, class bodies and dataclass fields; defaults that call functions.
2. `[[...]] * n`, `dict.fromkeys(k, [])`, shallow copies of nested data, functions that mutate parameters.
3. Closures created in loops (lambdas, callbacks, thread targets): bind values explicitly.
4. Names assigned anywhere in a function used before assignment; exception names used after `except ... as`.
5. `is` with anything but None, sentinels or enum members; NaN; `True`/`1` as keys.
6. `__eq__` without `__hash__`, hashes of mutable fields, foreign types not returning NotImplemented.

**Python review checklist** (values, control flow and concurrency)

7. Mutating a list, dict or set while iterating it; `x = xs.sort()`.
8. Iterators used twice; `zip` without `strict=True` where lengths must match.
9. Float money, `round` half-to-even, `//` and `%` on negatives, big ints through float.
10. `strip("suffix")`, `split(' ')`, `isdigit()` before `int()`, `open()` without `encoding=`.
11. Bare `except`, `return` in `finally`, truthy `__exit__`, `raise ... from None`.
12. Naive datetimes, `utcnow()`, DST arithmetic, `time.time()` for durations.
13. Read-modify-write on shared state without a lock.
14. Worker state via globals, lambdas sent to processes, missing main guard.
15. Unawaited coroutines, blocking calls in `async def`, unreferenced tasks, swallowed CancelledError.
16. Circular imports, `from x import CONFIG`, files named like stdlib modules, lazy imports hiding failures.
17. Also: `assert` for input checks (gone under `-O`), type hints trusted at run time (not enforced), `subprocess.run` without `check=True`.

**Python review checklist** (added patterns)

18. `x or default` where 0, '' or [] is valid; `bool()` on strings; `type=bool`; ints that accept True; float input that accepts NaN.
19. A missing comma between strings, trailing-comma tuples, a missing f prefix, `assert (x, msg)`, dependent assignment targets, loop `else`, duplicate keys and test names, bare names after `case`.
20. `re.match` or `$` for validation, `\d` meant as ASCII, positional count or flags, non-raw patterns; JSON key and type round trips, NaN, csv strings, `str(bytes)`, Enum compared with values.
21. `@contextmanager` without finally, generators returned from a with block, sqlite3 commit and close, missing timeouts, `subprocess.run` without check, a single `recv`, in-place file writes, `basicConfig` after logging.
22. Syntax or APIs newer than `requires-python`, removed modules, version strings compared as text.
23. Unspecced mocks, assertion typos, patch targets, `assertTrue(a, b)`, bare comparisons, broad exception assertions, asserts in production code.

```
$ ruff check --select B,F,E722,W605,ISC,RUF,PLW,PLE,YTT,PGH,PT,DTZ,ASYNC,S101,S113 --statistics .
2	S101   	[ ] assert
2	PT009  	[ ] pytest-unittest-assertion
1	B017   	[ ] assert-raises-exception-or-base-exception
1	F631   	[ ] assert-tuple
1	B019   	[ ] cached-instance-method
1	ISC004 	[ ] implicit-string-concatenation-in-collection-literal
1	W605   	[*] invalid-escape-sequence
1	PGH005 	[ ] invalid-mock-access
1	RUF048 	[ ] map-int-version-parsing
1	F601   	[ ] multi-value-repeated-key-literal
1	B039   	[ ] mutable-contextvar-default
1	PT011  	[ ] pytest-raises-too-broad
1	PT012  	[ ] pytest-raises-with-multiple-statements
1	F901   	[*] raise-not-implemented
1	B034   	[ ] re-sub-positional-arguments
1	F811   	[ ] redefined-while-unused
1	S113   	[ ] request-without-timeout
1	PLW1510	[ ] subprocess-run-without-check
1	YTT101 	[ ] sys-version-slice3
1	F821   	[ ] undefined-name
1	B015   	[ ] useless-comparison
1	PLW0120	[*] useless-else-on-loop
Found 24 errors.
[*] 3 fixable with `--fix` (3 unsafe fixes available with `--fix --unsafe-fixes`).
```
*One Ruff selection that covers many of the static checks in this course, run over the lint examples from earlier lessons plus two more files, with --statistics for a count per rule. Pair it with python -X dev -W error -bb in CI on the oldest and newest supported Python.*

> **tip:** Security bug classes are reviewed in other courses: eval, pickle and yaml.load in *Secure code review: spot the bug in Python, Go, JS, C and Rust*, and injection in *Injection: when data becomes code*. The language-independent habits (invented APIs, swallowed errors, tests that test nothing) are in *Reviewing AI-generated code: the bugs that look right*.

> **key:** Read generated Python with the interpreter's rules in mind: when each expression is evaluated, which object a name refers to, which scope owns it, and which thread or task can run in between.

**Quiz:** In the drill, which single change makes the report non-empty?
A. Replace utcnow() with now(UTC)
B. Change is 100 to == 100
C. Make rows a list (rows = list(zip(...)))
D. Replace the bare except with except ValueError

*Answer:* C. Make rows a list (rows = list(zip(...))). max() consumed the generator, leaving nothing for the loop. A list can be iterated twice. The other changes fix real bugs but leave the report empty.

**Quiz:** Which run configuration surfaces the most issues from this course before merge?
A. `python -O` (optimizations on)
B. `python -X dev -W error` in CI, plus a linter and a type checker
C. `PYTHONHASHSEED=0` everywhere
D. Running the tests once more

*Answer:* B. `python -X dev -W error` in CI, plus a linter and a type checker. Development mode shows hidden warnings and enables asyncio debug checks; -W error makes them fail the build. -O strips asserts; a fixed hash seed hides ordering bugs instead of exposing them.

## Sources

- [Python Language Reference: Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python Language Reference: Execution model (naming and binding)](https://docs.python.org/3/reference/executionmodel.html#resolution-of-names)
- [Python Language Reference: Compound statements (def, try, finally)](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)
- [Python Language Reference: Expressions (comparisons, generator expressions)](https://docs.python.org/3/reference/expressions.html#value-comparisons)
- [Python Programming FAQ](https://docs.python.org/3/faq/programming.html)
- [Python docs: Built-in types](https://docs.python.org/3/library/stdtypes.html)
- [Python docs: Built-in functions (round, zip, sum, open)](https://docs.python.org/3/library/functions.html)
- [Python tutorial: Floating-point arithmetic, issues and limitations](https://docs.python.org/3/tutorial/floatingpoint.html)
- [Python docs: dataclasses, mutable default values](https://docs.python.org/3/library/dataclasses.html#mutable-default-values)
- [Python docs: datetime, aware and naive objects](https://docs.python.org/3/library/datetime.html#aware-and-naive-objects)
- [Python docs: multiprocessing, contexts and start methods](https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods)
- [Python docs: Developing with asyncio](https://docs.python.org/3/library/asyncio-dev.html)
- [Python docs: asyncio coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html)
- [Python HOWTO: Python support for free threading](https://docs.python.org/3/howto/free-threading-python.html)
- [Python docs: Python Development Mode](https://docs.python.org/3/library/devmode.html)
- [What's New in Python 3.15](https://docs.python.org/3/whatsnew/3.15.html)
- [What's New in Python 3.14](https://docs.python.org/3/whatsnew/3.14.html)
- [What's New in Python 3.12](https://docs.python.org/3/whatsnew/3.12.html)
- [Python docs: re, regular expression operations](https://docs.python.org/3/library/re.html)
- [Python docs: json, JSON encoder and decoder](https://docs.python.org/3/library/json.html)
- [Python docs: contextlib (contextmanager, closing, aclosing)](https://docs.python.org/3/library/contextlib.html)
- [Python docs: subprocess management](https://docs.python.org/3/library/subprocess.html)
- [Python docs: unittest.mock, autospeccing](https://docs.python.org/3/library/unittest.mock.html#autospeccing)
- [Ruff rules reference](https://docs.astral.sh/ruff/rules/)
