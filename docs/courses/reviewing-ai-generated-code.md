# Reviewing AI-generated code: the bugs that look right

A language-independent method for reviewing code you did not write: invented APIs, edge inputs, unchecked failures, data formats, numbers, time, text, regex, equality, closures, races, cost and gamed tests.

Systems foundations · Core · 24 lessons · about 325 minutes · https://devdump.katkode.com/courses/reviewing-ai-generated-code

Why it matters: AI assistants write plausible code fast; the bugs that survive are the ones that read correctly: invented APIs, silent edge cases, swallowed errors, wrong time and number handling, and tests that test nothing. This is the language-independent checklist.

## What you will learn

- Spot bugs that read correctly by running inputs chosen from the requirement, following a seven-pass review checklist
- Check unfamiliar API calls against official docs for the version you run and surface deprecations
- Explain why floats, fixed-width integers, clocks, calendars and UTF-16 lengths give plausible wrong answers
- Find swallowed errors, unchecked status and exit codes, short reads, missing timeouts and retries unsafe to repeat
- Catch silent changes at boundaries: env strings, JSON and YAML conversions, regex anchors, comparators and hashing
- Identify check-then-act races, aliasing and loop-closure bugs, including in single-threaded async code
- Estimate the cost of generated code at production size and flag quadratic loops, unbounded fan-out and caches
- Judge tests by whether they fail on broken code, and spot special-cased or edited tests in an agent's diff

## Lesson 1: Why plausible code is the dangerous kind

Here is a request you might give an assistant: "write a Python function that splits a list into chunks of a given size". Here is the kind of answer that comes back. It has a docstring, a clear name and a one-line comprehension. It also runs correctly on the first example anyone tries.

Read it once and decide whether you would approve it.

```
def chunk(items, size):
    """Split items into lists of at most `size` elements."""
    return [items[i * size:(i + 1) * size] for i in range(len(items) // size)]

print(chunk([1, 2, 3, 4, 5, 6], 2))
print(chunk([1, 2, 3, 4, 5, 6, 7], 2))
print(chunk([1, 2, 3], 5))

# Python 3.15 output:
# [[1, 2], [3, 4], [5, 6]]
# [[1, 2], [3, 4], [5, 6]]
# []
```
*The first call is the example in the request. The other two are the inputs a reviewer adds.*

**Predict:** Before looking at the output comments: what happens to the 7 in the second call, and what does `chunk([1, 2, 3], 5)` return?

*Answer:* The 7 disappears and the last call returns an empty list: three items vanish without an error. `len(items) // size` is floor division, so it counts only *full* chunks: 7 // 2 is 3 and 3 // 5 is 0. The docstring promises "at most `size` elements", which allows a short final chunk, but the code never produces one.

Nothing crashed, the types are right, and the happy-path example passes. That is the signature of the bugs this course is about.

**Animation: Where the seventh element goes**
1. The comprehension unrolled into a loop so each step is visible. Seven items, chunk size 2.
2. Floor division: 7 // 2 is 3, so the loop will run three times. The leftover item is already lost here.
3. Iterations 0, 1 and 2 slice items[0:2], items[2:4], items[4:6].
4. The loop ends. items[6:8] would have been [7], but no iteration asks for it.
5. The same arithmetic with 3 items and size 5 gives n = 0: the whole input is dropped.

**Why generated code fails like this.** A code assistant produces the text that most plausibly answers the request. The result usually *looks* like good code, because it is assembled from patterns that appear in good code. What nothing in that step does is run the code on the inputs that matter, unless your tooling adds that step. So the bugs that survive are not syntax errors; those get caught at once. They are the ones that read correctly: an edge case nobody tried, an API detail remembered slightly wrong, an error path that was never exercised, a number or a date handled the way it usually works.

Names and docstrings do not help you here. They are produced by the same process as the bug, and they describe what the code was *meant* to do.

**What the evidence says.** In Stack Overflow's [2025 Developer Survey](https://survey.stackoverflow.co/2025/ai), the biggest frustration with AI tools, cited by 66 percent of developers, was "AI solutions that are almost right, but not quite", followed by "Debugging AI-generated code is more time-consuming" (45 percent). More respondents distrusted the accuracy of AI tools (26.1 percent somewhat, 19.6 percent highly) than trusted it (29.6 percent somewhat, 3.1 percent highly). A study of 333 bugs in code from three earlier models ([Tambon et al.](https://arxiv.org/abs/2403.08937)) sorted them into ten patterns, among them missing corner cases (lessons 3 and 4), hallucinated objects and wrong attributes (lesson 2), wrong input types (lessons 7 and 8) and non-prompted considerations, statements unrelated to the task (the first pass of lesson 24). And thin tests overstate correctness: [EvalPlus](https://arxiv.org/abs/2305.01210) added tests to the HumanEval benchmark and pass rates fell by up to 19.3 to 28.9 percent.

**Animation: A review loop for code you did not write**
1. Start from the request, not the code. The docstring says chunks of at most size elements, so a short last chunk is part of the contract.
2. Write down inputs before reading the implementation: an empty list, fewer items than size, a length that is not a multiple, size 0.
3. Run them. Two of the four expose the bug in seconds; size 0 raises ZeroDivisionError, which is at least loud.
4. Then the paths that only run when something fails, the tests, and the tools. Later lessons take each box in turn.

```
def chunk(items, size):
    if size <= 0:
        raise ValueError("size must be positive")
    return [items[i:i + size] for i in range(0, len(items), size)]

print(chunk([1, 2, 3, 4, 5, 6, 7], 2))
print(chunk([1, 2, 3], 5))

from itertools import batched          # standard library since Python 3.12
print(list(batched([1, 2, 3, 4, 5, 6, 7], 2)))

# output:
# [[1, 2], [3, 4], [5, 6], [7]]
# [[1, 2, 3]]
# [(1, 2), (3, 4), (5, 6), (7,)]
```
*Step by size instead of counting full chunks. The standard library already has this as itertools.batched, which yields tuples.*

The fix steps through the list with `range(0, len(items), size)`; a slice past the end simply stops at the end, so the last chunk comes out short. Better still, the standard library has [`itertools.batched`](https://docs.python.org/3/library/itertools.html#itertools.batched), added in Python 3.12; Python 3.13 added a `strict=True` option that raises `ValueError` when the last batch is short. Reaching for the library function is a review comment in its own right: hand-written utility code is where these slips hide.

> **key:** Review against the contract, not against the code's description of itself. Before reading an implementation, write the three to five inputs that would break a careless version, then run them. Most bugs in this course fall to that one habit.

**Quiz:** A generated `paginate(items, page, size)` function has a docstring saying pages start at 1 and a test that calls `paginate(list(range(10)), 1, 5)` and checks the length is 5. What is the weakest part of that evidence?
A. The test checks a length, which an off-by-one page would also satisfy
B. The docstring might be wrong about pages starting at 1
C. Ten items is too many for a unit test
D. The function should use a generator instead of a list

*Answer:* A. The test checks a length, which an off-by-one page would also satisfy. If the code treated page 1 as the second page, it would return items 5 to 9: still five items, and the test passes. A test that checks only a count cannot tell which items came back. Check the actual elements, and add a partial last page and an out-of-range page.

**What this course covers.** It is the language-independent part of reviewing generated code: invented APIs, boundaries, empty and zero values, swallowed and unchecked failures, data at the edges of a program, numbers and money, dates and calendars, text and regex, mutation, equality, closures, concurrency, timeouts, cost, syntax traps, and tests that test nothing or were edited to pass. It ends with a checklist and the tools to demand per language. Examples are in Python, JavaScript and TypeScript, Go, Java, C and Rust, every one run on a real toolchain with its real output.

Deep dives per language come next: *Python pitfalls from the inside*, *JavaScript and TypeScript pitfalls*, *Java and JVM pitfalls*, *C and C++ undefined behavior*, *Go pitfalls*, *Rust pitfalls the borrow checker does not catch* and *SQL pitfalls*. Security bug classes are taught in *Secure code review: spot the bug in Python, Go, JS, C and Rust*, *Memory safety bugs: overflows, use-after-free and friends* and *Injection: when data becomes code*; this course stays on correctness.

## Lesson 2: Invented and misremembered APIs

The fastest bug to write is a call to a function that does not quite do what its name suggests. Take a request to "strip the .txt extension from each file name". Python strings have a method called `rstrip`, and passing it `".txt"` reads like exactly the right thing.

```
files = ["report.txt", "data.txt", "notes.txt", "test.txt"]
print([f.rstrip(".txt") for f in files])
print([f.removesuffix(".txt") for f in files])

for url in ["https://example.com", "https://shop.example.com", "https://test.dev"]:
    print(url.lstrip("https://"), url.removeprefix("https://"))

# Python 3.15 output:
# ['repor', 'data', 'notes', 'tes']
# ['report', 'data', 'notes', 'test']
# example.com example.com
# op.example.com shop.example.com
# est.dev test.dev
```
*Two of four file names survive rstrip intact, and one of three URLs survives lstrip. Those are the ones that end up in a quick test.*

**Predict:** Why does `"report.txt".rstrip(".txt")` give `'repor'` while `"data.txt"` comes out right?

*Answer:* `rstrip` does not remove a suffix. Its argument is a **set of characters**, and it removes characters from the right end for as long as each one is in that set. The [documentation](https://docs.python.org/3/library/stdtypes.html#str.rstrip) says it directly: "The chars argument is not a suffix; rather, all combinations of its values are stripped." For `report.txt` the set is {`.`, `t`, `x`}: it strips `t`, `x`, `t`, `.`, then the `t` of "report", and stops at `r`. For `data.txt` it stops at `a`, which is not in the set, so the result happens to look right.

**Animation: rstrip(".txt") eats characters, not a suffix**
1. The argument ".txt" is read as the character set {'.', 't', 'x'}. Scanning starts at the right end.
2. t, x, t and the dot are all in the set, so all four go. So far this looks like removing ".txt".
3. The t at index 5 belongs to the word report, but it is also in the set, so it goes too.
4. r is not in the set, so stripping stops. Result: 'repor'. removesuffix(".txt") would have removed exactly those four characters, once.

`str.removeprefix` and `str.removesuffix` were added in Python 3.9 for exactly this job ([docs](https://docs.python.org/3/library/stdtypes.html#str.removesuffix)). The `strip` family is decades older, and code written before 3.9 used it this way often enough that the pattern looks normal. That is the general shape of this bug class: **the API exists, the name fits, and the semantics are slightly different from what the call site assumes.**

Four variants to look for in review:

- **Misremembered semantics**: `rstrip` as suffix removal, JavaScript's `arr.sort()` on numbers (sorts as strings, lesson 15), `parseInt` used to truncate a number (lesson 10).
- **Invented names and arguments**: a method or keyword argument that would be sensible but does not exist.
- **Outdated APIs**: functions deprecated or removed in the version you actually run.
- **Ignored return values**: `name.strip()` on its own line changes nothing (strings are immutable), and `order = items.sort()` sets `order` to `None` (sort works in place).

```
import json

def export(record, pretty=False):
    if pretty:
        return json.dumps(record, indent=2, sort=True)   # the parameter is sort_keys
    return json.dumps(record)

print(export({"b": 1, "a": 2}))
print(export({"b": 1, "a": 2}, pretty=True))

# Python 3.15 output:
# {"b": 1, "a": 2}
# Traceback (most recent call last):
#   ...
# TypeError: JSONEncoder.__init__() got an unexpected keyword argument 'sort'
```
*An invented keyword argument fails only when its branch runs. If every test calls export() with the default, the suite stays green.*

In a statically compiled language the compiler rejects a name that does not exist. In Python and JavaScript the failure waits until that exact line runs, so an invented argument on an error path or an optional branch can sit in production for months. JavaScript is quieter still: reading a method that does not exist gives `undefined`, and the crash comes at the call.

The check is mechanical: for every library call in the diff that you do not use daily, open its documentation for the version you deploy and confirm the name, the parameters and the return value. For [`json.dumps`](https://docs.python.org/3/library/json.html#json.dumps) the parameter is `sort_keys`.

```
const tags = ["db", "api", "web"];
console.log(typeof tags.contains, typeof tags.includes);
try { console.log(tags.contains("api")); } catch (e) { console.log(e.constructor.name + ": " + e.message); }

// Node 22 output:
// undefined function
// TypeError: tags.contains is not a function
```
*Array.prototype.contains does not exist in JavaScript (Java's List has contains; JavaScript arrays have includes).*

```
# clock.py, a library module
from datetime import datetime
def stamp():
    return datetime.utcnow()

# app.py
from clock import stamp
print(stamp().tzinfo)

$ python3 app.py
None
$ python3 -X dev app.py
clock.py:3: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
  return datetime.utcnow()
None
```
*Same code, two runs. A DeprecationWarning raised inside an imported module is hidden by default; development mode shows it.*

`datetime.utcnow()` is [deprecated since Python 3.12](https://docs.python.org/3/library/datetime.html#datetime.datetime.utcnow). It still runs, but returns a *naive* datetime (no time zone attached) holding UTC time, which many `datetime` methods treat as local time. Lesson 11 shows what that confusion does. Python's [default warning filters](https://docs.python.org/3/library/warnings.html#default-warning-filter) show a `DeprecationWarning` only when it is triggered by code in `__main__`, so a deprecated call inside a library module is silent. Running with `-X dev` ([development mode](https://docs.python.org/3/library/devmode.html)) shows it.

One more kind of invented name is not a bug in the code but in the dependency list: a package name that sounds right and does not exist, or worse, exists because someone registered it to catch exactly this mistake. That is a supply-chain problem, covered in *Software supply chain security* (lesson on typosquatting and dependency confusion). Check every new dependency against its registry.

**How often this happens.** A study of deprecated API use in code completion ([Wang et al.](https://arxiv.org/abs/2406.09834)) tested seven models on 145 API replacements from eight Python libraries. Overall, 25 to 38 percent of completions used the deprecated API. When the surrounding code already used outdated functions the rate was 70 to 90 percent, against 9 to 18 percent next to up-to-date code: generated code copies the era of the code around it. APIs also move under existing code: `distutils.util.strtobool` disappeared with distutils in Python 3.12 (lesson 8), and Python 3.15 soft-deprecated `re.match` in favour of a new name, `re.prefixmatch` (lesson 14).

Invented package names are measured too. Across 16 models and 576,000 samples in Python and JavaScript, [Spracklen et al.](https://arxiv.org/abs/2406.10279) found hallucinated packages in at least 5.2 percent of cases for commercial models and 21.7 percent for open-source models: 205,474 unique invented names. Registering such a name is an attack, covered in *Software supply chain security*.

> **warn:** A call that works on the example is not evidence that you have the right function. rstrip, lstrip and utcnow all return plausible results on common inputs. Confirm unfamiliar calls in the docs for the version you run, and run with warnings on.

**Quiz:** A diff uses `name = path.lstrip("./")` to turn `./config.yaml` into `config.yaml`. Which of these paths, all in the current directory, comes out with the wrong name?
A. `./config.yaml`
B. `./data/x.yaml`
C. `./.env`
D. `./README`

*Answer:* C. `./.env`. lstrip removes the longest leading run of the characters '.' and '/'. For `./.env` that run is `./.`, so the dot that belongs to the file name goes too and the result is `env`. The other three stop at a letter. Use `removeprefix("./")` or a path library such as pathlib.

## Lesson 3: Boundaries: off-by-one, pages, ranges and the last n

Off-by-one errors are older than every language in this course, and generated code still makes them constantly, because the two conventions it has seen most are both everywhere: counting from 0 and counting from 1, ends that are included and ends that are excluded. Code that mixes them reads naturally either way.

A small example: an API whose documentation says pages start at 1.

```
items = [f"r{i}" for i in range(1, 8)]   # r1 .. r7

def get_page(items, page, size):
    """Return page `page` (1-based, as the API docs say)."""
    start = page * size
    return items[start:start + size]

for p in (1, 2, 3):
    print(p, get_page(items, p, 3))

# output:
# 1 ['r4', 'r5', 'r6']
# 2 ['r7']
# 3 []
```
*The function never fails. It just never shows r1 to r3, and a client that stops at the first empty page sees two pages instead of three.*

**Animation: Page 1 with a 0-based formula**
1. Seven rows, page size 3. With 1-based pages, page 1 should be indices 0 to 2.
2. The code computes start = page x size = 3 for page 1, so the first page starts at r4. Rows r1 to r3 are unreachable.
3. Page 2 starts at 6 and returns only r7. Python slicing past the end returns what is there and never raises, so nothing warns you.
4. Fixed: start = (page - 1) x size. Page 1 is r1 to r3, page 3 is the short page r7.

Two facts about slicing make this bug silent. Python and JavaScript slices are **half-open**: `items[a:b]` contains indices `a` up to but not including `b` (the Python [sequence docs](https://docs.python.org/3/library/stdtypes.html#common-sequence-operations) define it as indices `k` with `i <= k < j`). And slicing **clamps** out-of-range bounds instead of raising, so a wrong start produces a short or empty result instead of an error.

Half-open ranges are a good convention: lengths are `b - a`, and adjacent ranges `[a, b)` and `[b, c)` meet without overlapping or leaving a gap. The bugs come from code that mixes them with inclusive ends.

```
from datetime import datetime

events = [datetime(2026, 1, 1, 0, 0), datetime(2026, 1, 15, 9, 30),
          datetime(2026, 1, 31, 14, 0), datetime(2026, 2, 1, 0, 0)]

def in_january(ts):
    start, end = datetime(2026, 1, 1), datetime(2026, 1, 31)
    return start <= ts <= end              # inclusive end at midnight Jan 31

print([e.isoformat() for e in events if in_january(e)])

def in_january_fixed(ts):
    return datetime(2026, 1, 1) <= ts < datetime(2026, 2, 1)   # half-open

print([e.isoformat() for e in events if in_january_fixed(e)])

# output:
# ['2026-01-01T00:00:00', '2026-01-15T09:30:00']
# ['2026-01-01T00:00:00', '2026-01-15T09:30:00', '2026-01-31T14:00:00']
```
*An inclusive end written as a date means midnight at the start of that day, so almost all of the last day is excluded.*

The date version is the most common inclusive-end bug in reporting code. "January 1 to January 31" in a sentence means the whole of the 31st; as a timestamp, `2026-01-31` means 00:00 on the 31st. The robust form is the half-open one: everything at or after the first instant of the period and strictly before the first instant of the next. It also handles months of different lengths and leap days without special cases. The same rule applies to SQL `BETWEEN`, which is inclusive at both ends; *SQL pitfalls* covers it there.

**Predict:** A helper returns the last n log lines with `log[-n:]`. It is called with n = 2 and n = 0. What does n = 0 return?

*Answer:* The whole list. `-0` is just `0`, so `log[-0:]` is `log[0:]`. The Python docs mention this edge in a note on slicing: "note that -0 is still 0". JavaScript behaves the same way: `arr.slice(-0)` returns a copy of the entire array (see [MDN slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice), where a negative start counts back from the end, and -0 is not negative). Run with n = 2 then n = 0, Python 3.15 prints `['c', 'd']` then `['a', 'b', 'c', 'd']`, and Node 22's `console.log(log.slice(-n))` prints `[ 'c', 'd' ]` then `[ 'a', 'b', 'c', 'd' ]`.

Fix with an explicit start: `log[len(log) - n:]`, or reject n <= 0.

Random ranges use both conventions too. Python's [`random.randint(a, b)`](https://docs.python.org/3/library/random.html#random.randint) includes both ends (the docs call it an "Alias for randrange(a, b+1)"), `random.randrange(a, b)` excludes `b` like `range`, and JavaScript's [`Math.random()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random) returns a number greater than or equal to 0 and less than 1. A dice roll or a sampled index built on the wrong one is off by one on a path that a fixed-seed test may never reach.

```
$ python3 -c 'import random; random.seed(1); print(sorted({random.randint(1, 6) for _ in range(1000)}), sorted({random.randrange(1, 6) for _ in range(1000)}))'
[1, 2, 3, 4, 5, 6] [1, 2, 3, 4, 5]
$ node -e 'const s = new Set(); for (let i = 0; i < 1000; i++) s.add(Math.floor(Math.random() * 6)); console.log([...s].sort())'
[ 0, 1, 2, 3, 4, 5 ]
```
*A thousand draws show each range: randint(1, 6) reaches 6, randrange(1, 6) never does, and Math.floor(Math.random() * 6) gives 0 to 5, not 1 to 6.*

> **tip:** For every range in a diff, ask three questions: is the start 0- or 1-based, is the end included or excluded, and what happens at size 0, size 1 and exactly the boundary value? Then put those three cases in the tests.

**Quiz:** A generated retry loop is `for attempt in range(1, max_retries):` and the docs promise `max_retries` attempts. With max_retries = 3, how many attempts run?
A. 3
B. 4
C. 2
D. 0, because range needs a step

*Answer:* C. 2. `range(1, 3)` yields 1 and 2: the end is excluded, so the loop runs max_retries - 1 times. With max_retries = 1 it never runs at all. `range(max_retries)` or `range(1, max_retries + 1)` gives the promised count.

## Lesson 4: Empty, missing and zero are three different things

A setting of `0` and a setting that was never given are different requests. "Retry zero times" means *do not retry*; a missing value means *use the default*. Generated code often collapses the two with a truthiness check, the language feature that treats some values as false in an `if`. Here is a typical configuration helper in JavaScript.

```
function connect(opts = {}) {
  const retries = opts.retries || 3;
  const timeoutMs = opts.timeoutMs || 5000;
  const label = opts.label || "default";
  return { retries, timeoutMs, label };
}
console.log(connect({ retries: 0, timeoutMs: 0, label: "" }));

function connectFixed(opts = {}) {
  const retries = opts.retries ?? 3;
  const timeoutMs = opts.timeoutMs ?? 5000;
  const label = opts.label ?? "default";
  return { retries, timeoutMs, label };
}
console.log(connectFixed({ retries: 0, timeoutMs: 0, label: "" }));
console.log(connectFixed({}));

// Node 22 output:
// { retries: 3, timeoutMs: 5000, label: 'default' }
// { retries: 0, timeoutMs: 0, label: '' }
// { retries: 3, timeoutMs: 5000, label: 'default' }
```
*The caller asked for no retries and got three. With ??, only null and undefined fall back to the default.*

**Animation: || tests truthiness, ?? tests for missing**
1. The caller explicitly passes retries: 0.
2. || returns its right side whenever the left side is falsy. 0 is falsy in JavaScript, so a becomes 3.
3. ?? returns its right side only when the left side is null or undefined. 0 is neither, so b keeps the caller's 0.
4. A property that was never set reads as undefined, so ?? does fall back here. Missing and zero are now told apart.

In JavaScript the falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined` and `NaN`. The [nullish coalescing operator `??`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) returns its right-hand side only when the left is `null` or `undefined`, which is what "use a default if missing" means.

Python has the same trap. Its [truth value rules](https://docs.python.org/3/library/stdtypes.html#truth-value-testing) make `None`, `False`, zero of any numeric type and empty collections and strings all false in an `if`.

```
def charge(amount, discount=None):
    if not discount:
        discount = 0.10          # default promotion
    return round(amount * (1 - discount), 2)

print(charge(50.0, 0.25))
print(charge(50.0, 0))           # caller asked for no discount

def charge_fixed(amount, discount=None):
    if discount is None:
        discount = 0.10
    return round(amount * (1 - discount), 2)

print(charge_fixed(50.0, 0))

# output:
# 37.5
# 45.0
# 50.0
```
*if not discount is true for 0, so an explicit no-discount becomes a 10 percent discount. Test for None, not for falsiness.*

The same confusion crosses the wire. In Go, every type has a **zero value** (0 for numbers, "" for strings, nil for pointers), and decoding JSON into a struct leaves a missing field at its zero value. With the `omitempty` tag, encoding drops a field whose value is zero. Put together, a stock count of 0 cannot be sent, and a missing count cannot be detected.

```
type Update struct {
	Stock int `json:"stock,omitempty"`
}
type UpdateFixed struct {
	Stock *int `json:"stock,omitempty"`   // nil = missing, &0 = zero
}

b, _ := json.Marshal(Update{Stock: 0})
fmt.Println(string(b))
var u Update
_ = json.Unmarshal([]byte(`{}`), &u)
fmt.Println(u.Stock)

zero := 0
b, _ = json.Marshal(UpdateFixed{Stock: &zero})
fmt.Println(string(b))
var f UpdateFixed
_ = json.Unmarshal([]byte(`{}`), &f)
fmt.Println(f.Stock == nil)

// go run (Go 1.24):
// {}
// 0
// {"stock":0}
// true
```
*Sold out (0) and not mentioned (missing) are the same bytes on the wire with omitempty. A pointer field keeps them apart.*

The [encoding/json documentation](https://pkg.go.dev/encoding/json#Marshal) defines omitempty's "empty value" as false, 0, a nil pointer, a nil interface value, and any array, slice, map or string of length zero. Go 1.24 added an `omitzero` tag ([release notes](https://go.dev/doc/go1.24#encodingjsonpkgencodingjson)), which is clearer for struct types such as `time.Time` but still omits an `int` that is 0, so it does not solve this case.

Empty collections are the third member of the family. `sum(xs) / len(xs)` raises `ZeroDivisionError` on an empty list, and `max([])` raises `ValueError`; that is loud, which is good, but a generated `average` that catches the error and returns 0 turns "no data" into "the average is zero".

Environment variables are the extreme case: every value is a string, so `"0"` and `"false"` are both truthy. Lesson 8 shows the parser to use instead.

> **key:** For every default and every optional field, ask: can the caller legitimately pass 0, an empty string or an empty list? If yes, the code must test for missing (`is None`, `?? `, a pointer or an option type), not for falsiness.

**Quiz:** A Python view does `limit = request.args.get("limit") or 50`, where `args.get` returns the raw query-string value or None. A client sends `?limit=0`. What is `limit`?
A. The string "0", because a non-empty string is truthy
B. 50, because 0 is falsy
C. The integer 0
D. Nothing: a TypeError is raised

*Answer:* A. The string "0", because a non-empty string is truthy. Query parameters arrive as text. `"0"` is a one-character string, so it is truthy and `or` keeps it. The code later compares a string with numbers or slices with it, and fails somewhere else. Parse and validate the type first, then test for None; only an absent parameter (None) should fall back to 50.

## Lesson 5: Swallowed errors: failures that vanish

An error that is caught and ignored does not go away. It becomes a wrong value somewhere later, far from the cause. Generated code is generous with `try`/`except` and `catch` blocks because they make code look robust, and a broad catch with a "sensible default" is the most common form.

```
import json

def load_config(text):
    try:
        cfg = json.loads(text)
        return cfg["timeout"]
    except Exception:
        return 30   # sensible default

print(load_config('{"timeout": 5}'))
print(load_config('{"timeout": 5,}'))      # typo in the file
print(load_config('{"timout": 5}'))        # misspelled key

def load_config_fixed(text):
    cfg = json.loads(text)                 # malformed file: fail loudly
    unknown = cfg.keys() - {"timeout"}
    if unknown:
        raise ValueError(f"unknown config keys: {sorted(unknown)}")
    return cfg.get("timeout", 30)          # only a missing key gets the default

# Python 3.15 output of the fixed version for the same three inputs plus '{}':
# 5
# JSONDecodeError: Illegal trailing comma before end of object: line 1 column 14 (char 13)
# ValueError: unknown config keys: ['timout']
# 30
```
*The original returns 5, 30, 30: an operator who set the timeout to 5 and made a typo gets 30 with no message. The fix separates missing (default) from broken (error).*

`except Exception` catches every ordinary error: a syntax error in the file, a wrong key, a wrong type, and also bugs in the code inside the `try`. In review, a broad catch needs a reason, and the default it returns must be correct for *every* exception that can reach it. Python's [exception hierarchy](https://docs.python.org/3/library/exceptions.html#exception-hierarchy) is the map: `json.JSONDecodeError` is a subclass of `ValueError`, `KeyError` of `LookupError`. Catch the narrowest class that means "expected failure", and let the rest propagate.

A bare `except:` is broader still. It catches `BaseException`, which includes `KeyboardInterrupt` and `SystemExit`, so a loop with a bare `except: continue` can ignore Ctrl-C.

**Predict:** Here is a generated save helper. What does `save("/no/such/dir/out.txt", "hello")` return?

```
def save(path, data):
    try:
        with open(path, "w") as f:
            f.write(data)
    except Exception:
        return False
    finally:
        return True
```

*Answer:* `True`. The `open` fails with `FileNotFoundError`, the `except` block runs `return False`, and then the `finally` block runs and its `return True` replaces the pending return value. A `return` in `finally` would also discard an exception that no `except` caught. Python 3.15 prints a warning when it compiles the file:

```
save.py:8: SyntaxWarning: 'return' in a 'finally' block
  return True
True
```

That warning exists since Python 3.14, from PEP 765 (below). On 3.13 and earlier the same code runs silently.

[PEP 765](https://peps.python.org/pep-0765/) made the compiler emit a `SyntaxWarning` when `return`, `break` or `continue` leaves a `finally` block, because these statements silently swallow exceptions; the [What's New in 3.14](https://docs.python.org/3/whatsnew/3.14.html) entry describes the change. Java and JavaScript allow the same construct, and a `return` in `finally` overrides a pending exception there too.

JavaScript adds its own way to lose an error: a promise nobody waits for.

**Animation: forEach does not wait for async callbacks**
1. saveAll calls items.forEach(async (item) => await save(item)). forEach calls the callback three times.
2. Each async callback returns a promise at its first await. forEach ignores return values, so it finishes at once.
3. saveAll returns, the caller's await resolves, and the caller carries on as if everything was saved.
4. 10 ms later save(b) rejects. No code holds that promise, so it is an unhandled rejection, and Node 22 exits with code 1.
5. Fixed: map to promises and await Promise.allSettled. saveAll waits for all three and reports the one failure to its caller.

```
async function saveAll(items) {
  items.forEach(async (item) => {
    await save(item);                     // save(b) rejects after 10 ms
  });
  console.log("saveAll finished, saved =", saved);
}
await saveAll(["a", "b", "c"]);
console.log("caller continues");

// node demo.mjs (Node 22):
// saveAll finished, saved = []
// caller continues
// .../demo.mjs:4
//   if (item === "b") throw new Error(`disk full while saving ${item}`);
// Error: disk full while saving b
// exit code 1

async function saveAllFixed(items) {
  const results = await Promise.allSettled(items.map((item) => save(item)));
  const failed = results.filter((r) => r.status === "rejected");
  if (failed.length) throw new AggregateError(failed.map((r) => r.reason),
    `${failed.length} of ${items.length} saves failed`);
}
// caught by the caller: 1 of 3 saves failed | [ 'disk full while saving b' ] | saved = [ 'a', 'c' ]
```
*MDN on forEach: it expects a synchronous function and does not wait for promises.*

[MDN's forEach page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) states it plainly: forEach "expects a synchronous function" and "does not wait for promises". What happens to the rejected promise depends on the runtime. Since Node.js 15 the default [`--unhandled-rejections` mode](https://nodejs.org/docs/latest-v22.x/api/cli.html#--unhandled-rejectionsmode) is `throw`: an unhandled rejection is raised as an uncaught exception and the process exits. Before 15 the default was a warning, so the same code kept running with half its data written. In a browser it is a console message. In both cases the caller was told "done" before any work happened.

The Go version of this lesson, `v, _ := f()` and the zero value it leaves behind, is in *Secure code review: spot the bug in Python, Go, JS, C and Rust* and *Go pitfalls*.

> **tip:** Some failures are never thrown at all: an HTTP 404 from `fetch`, a non-zero exit code from `subprocess.run`, `false` from Java's `File.delete`, a short read from a socket. The next lesson is about checking those values.

> **warn:** Look for these in every diff: `except Exception` or `catch (e) {}` with a default or a log line and no re-raise; `return` inside `finally`; async callbacks passed to forEach, map without await, or event handlers; a function that returns None or null on failure where the caller does not check.

**Quiz:** Which change makes `load_config` safe to keep a default without hiding real problems?
A. Change `except Exception` to bare `except:` so nothing escapes
B. Log the exception, then return 30 as before
C. Return the default only when the key is absent, and let parse errors and unknown keys raise
D. Wrap the call site in another try/except

*Answer:* C. Return the default only when the key is absent, and let parse errors and unknown keys raise. Only the case the default is meant for (no timeout configured) should produce it. A parse error or a misspelled key means the operator's intent is unknown, so it must stop the program or at least the reload. Logging and returning 30 still runs with the wrong timeout; a bare except is broader, not safer.

## Lesson 6: Failures returned as values: status codes, exit codes, short reads

The previous lesson was about errors that were thrown, then caught and dropped. This one is about errors that are never thrown at all. Many APIs report failure as an ordinary return value: an HTTP response with status 404, a process exit code of 1, a `false` from a delete, a read that returned fewer bytes than you asked for. If the caller does not look, the failure flows on as data.

A small example: a generated client for a user API, pointed at a server that answers 404 Not Found or 503 Service Unavailable.

```
async function getUser(id) {
  const r = await fetch(`${base}/users/${id}`);
  return r.json();
}
const user = await getUser(42);                 // the server answers 404
console.log("user:", user, "| user.name:", user.name);

async function listItems() {
  const data = await (await fetch(`${base}/items`)).json();   // 503
  return data.items ?? [];
}
console.log("items:", await listItems());

async function getUserFixed(id) {
  const r = await fetch(`${base}/users/${id}`);
  if (!r.ok) throw new Error(`GET /users/${id} failed: ${r.status}`);
  return r.json();
}

// Node 22 output (local test server; getUserFixed called in a try/catch):
// user: { error: 'not found' } | user.name: undefined
// items: []
// GET /users/42 failed: 404
```
*The error body is parsed as if it were a user, and a server outage becomes an empty list. Neither call throws.*

MDN's [`fetch()` page](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch) is explicit: a fetch promise "does not reject if the server responds with HTTP status codes that indicate errors"; it rejects only when no response arrives at all. You check `Response.ok` (true for 200 to 299) or `Response.status` yourself.

The defaults differ between libraries, which is exactly what a model mixes up. Python's [requests quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/) warns that a successful `r.json()` "does not indicate the success of the response" and points to `r.raise_for_status()`. Go's [`Client.Do`](https://pkg.go.dev/net/http#Client.Do) says "A non-2xx status code doesn't cause an error." But Python's standard `urllib.request.urlopen` *does* raise `HTTPError` on a 404. Code translated from one to another keeps its shape and loses its error check.

```
r = requests.get(url, timeout=5)                 # the same 404 server
print("requests:", r.status_code, r.json())
r.raise_for_status()
#   requests: 404 {'error': 'not found'}
#   requests.exceptions.HTTPError: 404 Client Error: Not Found for url: http://127.0.0.1:53167/users/42

urllib.request.urlopen(url, timeout=5)
#   urllib.error.HTTPError: HTTP Error 404: Not Found

// Go 1.24: getUser does http.Get, defer resp.Body.Close(), then
// json.NewDecoder(resp.Body).Decode(&u). The server answers 500 {"error": "db down"}.
u, err := getUser(srv.URL)
fmt.Printf("user=%+v err=%v\n", u, err)
//   user={Name:} err=<nil>
// go vet ./... reports nothing
```
*requests 2.x and Go return the error response as a normal value; urllib raises. In Go the 500 decodes into a User whose fields are all zero values, with a nil error.*

**Animation: Who tells you that it failed?**
1. Seven calls that can fail. A 1 in the first column means the failure arrives as an exception; a 1 in the second means it arrives as a value the caller has to inspect.
2. HTTP clients disagree. Only urllib raises on an error status; fetch, requests and Go hand back the response, and the code must check ok, status_code or StatusCode.
3. A child process that fails returns an exit code. subprocess.run raises only with check=True, and a shell pipeline reports only its last command.
4. Older file APIs return false, and stream reads return a count that may be smaller than asked. Both look like success to a caller that ignores the value.

**Predict:** A generated nightly backup runs `subprocess.run("pg_dump shop | gzip > shop.sql.gz", shell=True)` and logs "backup ok" unless an exception is raised. Tonight the database is unreachable. What does `run` return, and what is in the file?

*Answer:* It returns a `CompletedProcess` with `returncode` 0, no exception is raised, and the log says "backup ok". The file holds 20 bytes: gzip's header around empty input. Run with PostgreSQL stopped:

```
pg_dump: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: No such file or directory
	Is the server running locally and accepting connections on that socket?
returncode: 0
backup size: 20 bytes
```

Two defaults combine. `subprocess.run` does not check the exit code unless you pass `check=True`, and the shell reports the status of the *last* command in a pipeline, which is gzip, and gzip succeeded.

```
r = subprocess.run(["ls", "/no/such/dir"], capture_output=True, text=True)
print("returncode:", r.returncode, "| stderr:", r.stderr.strip())
r = subprocess.run("false | true", shell=True)
print("'false | true' returncode:", r.returncode)
r = subprocess.run(["bash", "-c", "set -o pipefail; false | true"])
print("with pipefail:", r.returncode)
subprocess.run(["ls", "/no/such/dir"], capture_output=True, check=True, timeout=10)

# Python 3.15 output:
# returncode: 1 | stderr: ls: /no/such/dir: No such file or directory
# 'false | true' returncode: 0
# with pipefail: 1
# subprocess.CalledProcessError: Command ['ls', '/no/such/dir'] returned non-zero exit status 1.
```
*check=True turns a non-zero exit into an exception; pipefail makes a pipeline fail when any stage fails.*

The [`subprocess.run` documentation](https://docs.python.org/3/library/subprocess.html#subprocess.run) shows the signature with `check=False` and `timeout=None`: "If check is true, and the process exits with a non-zero exit code, a CalledProcessError exception will be raised." The [bash(1) manual page](https://man7.org/linux/man-pages/man1/bash.1.html) (section Pipelines): "The return status of a pipeline is the exit status of the last command, unless the pipefail option is enabled." Shell scripts get the same protection from `set -euo pipefail`. A trailing `|| true` or `exit 0` hides a failure on purpose and needs a comment saying why.

Ruff's rule [PLW1510](https://docs.astral.sh/ruff/rules/subprocess-run-without-check/) flags `run` without an explicit `check`, and [S113](https://docs.astral.sh/ruff/rules/request-without-timeout/) flags requests calls without a timeout. Note what the first one suggests below: it wants a decision, not the right decision. Accepting that suggestion keeps the bug and silences the warning, which is why Ruff marks the fix display-only.

```
$ ruff check --select PLW1510,S113 backup.py      (ruff 0.17.8)
PLW1510 `subprocess.run` without explicit `check` argument
 --> backup.py:6:5
  |
6 |     subprocess.run(["rsync", "-a", src, dst])
  |     ^^^^^^^^^^^^^^
help: Add explicit `check=False`

S113 Probable use of `requests` call without timeout
  --> backup.py:10:9
   |
10 |     r = requests.get(f"{base}/users/{uid}")
   |         ^^^^^^^^^^^^
Found 2 errors.
```
*Both rules point at the right lines. The suggested fix for PLW1510 is check=False: accept it only if a non-zero exit is truly fine.*

**Short reads.** The same pattern hides in byte streams. `sock.recv(4)` does not mean "read 4 bytes"; 4 is a maximum. TCP delivers a byte stream with no message boundaries, so a 4-byte header can arrive as 2 bytes now and 2 later. The [socket documentation](https://docs.python.org/3/library/socket.html#socket.socket.send) says the same for writes: `send` "Returns the number of bytes sent. Applications are responsible for checking that all data has been sent", which is why `sendall` exists. On loopback in a test, a small message almost always arrives in one piece, so the bug passes every test and appears under real network conditions.

**Animation: A 4-byte header that arrives in two pieces**
1. The sender writes the first 2 bytes of a 4-byte length header. The rest is delayed: another segment, a slow link, a busy sender.
2. recv(4) returns as soon as some data is available. It hands back the 2 bytes that are there, not 4.
3. The reader decodes 2 bytes as the whole header and gets length 0. The next 2 bytes of header will be read as the start of the body: the stream is now out of step.
4. Fixed: recv_exactly loops until it has 4 bytes, then reads exactly length bytes. An empty recv means the peer closed, which becomes an error.

```
sock = connection()      # helper: socketpair whose sender writes b"\x00\x00",
                         # sleeps 50 ms, then writes b"\x00\x05hello"
header = sock.recv(4)                     # "read the 4-byte header"
length = int.from_bytes(header, "big")
print("got", len(header), "bytes, length =", length)

def recv_exactly(sock, n):
    buf = bytearray()
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk:
            raise ConnectionError(f"peer closed after {len(buf)} of {n} bytes")
        buf += chunk
    return bytes(buf)

sock2 = connection()
length = int.from_bytes(recv_exactly(sock2, 4), "big")
print("fixed: length =", length, "body =", recv_exactly(sock2, length))

# Python 3.15 output:
# got 2 bytes, length = 0
# fixed: length = 5 body = b'hello'
```
*The delay forces the split that real networks produce at random. An empty bytes object from recv means the peer closed the connection.*

Every language has the same contract. Java's [`InputStream.read(byte[], int, int)`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/io/InputStream.html): "An attempt is made to read as many as len bytes, but a smaller number may be read"; `readNBytes` or `DataInputStream.readFully` loop for you. Go's [`io.ReadFull`](https://pkg.go.dev/io#ReadFull) "reads exactly len(buf) bytes" and returns `ErrUnexpectedEOF` on a partial read. Rust's Clippy lint for it is deny-by-default.

The last member of the family is a boolean result. Java's [`File.delete()`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/io/File.html) returns "true if and only if the file or directory is successfully deleted; false otherwise"; `mkdir` and `renameTo` work the same way. The Javadoc itself points to `Files.delete`, which throws an `IOException` instead, noting that this "is useful for error reporting". SpotBugs' [RV_RETURN_VALUE_IGNORED_BAD_PRACTICE](https://spotbugs.readthedocs.io/en/latest/bugDescriptions.html) check flags them.

```
// Rust 1.90
fn read_header(r: &mut impl Read) -> std::io::Result<[u8; 4]> {
    let mut buf = [0u8; 4];
    r.read(&mut buf)?;              // may fill fewer than 4 bytes
    Ok(buf)
}
$ cargo clippy
error: read amount is not handled
  = help: use `Read::read_exact` instead, or handle partial reads
  = note: `#[deny(clippy::unused_io_amount)]` on by default
$ cargo run         (plain rustc compiles it; input is 2 bytes)
Ok([0, 0, 0, 0])

// Java 27
file.delete();                                   // returns false, ignored
System.out.println("delete returned " + file.delete());
Files.delete(file.toPath());
$ java Del.java
delete returned false
java.nio.file.NoSuchFileException: /no/such/dir/report.csv
```
*Without Clippy, the 2-byte input silently becomes a 4-byte header padded with zeros. Files.delete reports the reason; File.delete reports only false.*

**Writing files.** `close()` can fail too, and it is not a durability guarantee. The Linux [close(2) manual](https://man7.org/linux/man-pages/man2/close.2.html) warns that errors from earlier writes may be reported only at close, that "Failing to check the return value when closing a file may lead to silent loss of data", and that "A successful close does not guarantee that the data has been successfully saved to disk". A generated `save()` that opens the real file with mode `"w"` truncates it first, so a crash or an exception halfway leaves a half-written file. The safe pattern is to write a temporary file in the same directory, flush and `fsync` it, then [`os.replace`](https://docs.python.org/3/library/os.html#os.replace) it over the old one, which is an atomic operation on POSIX. How much an `fsync` failure can cost is the subject of PostgreSQL's [fsync errors](https://wiki.postgresql.org/wiki/Fsync_Errors) page; *File system internals: inodes, journaling and copy-on-write* explains the layers below.

```
def save_settings(path, settings):
    with open(path, "w") as f:            # truncates the old file first
        json.dump(settings, f)

def save_settings_atomic(path, settings):
    d = os.path.dirname(os.path.abspath(path))
    fd, tmp = tempfile.mkstemp(dir=d, suffix=".tmp")
    try:
        with os.fdopen(fd, "w") as f:
            json.dump(settings, f)
            f.flush()
            os.fsync(f.fileno())          # data on disk before the rename
        os.replace(tmp, path)             # atomic on POSIX: old or new, never half
    except BaseException:
        os.unlink(tmp)
        raise

# settings.json holds {"theme": "dark"}; each call below gets {"theme": object()}
# save_settings_atomic: TypeError: Object of type object is not JSON serializable
#   file afterwards: {"theme": "dark"}
# save_settings:        TypeError: Object of type object is not JSON serializable
#   file afterwards: '{"theme": '
```
*json.dump writes in pieces, so a failure halfway leaves a truncated file. The atomic version leaves the old file untouched.*

> **warn:** For every call whose failure is a value, find the line that inspects it: `r.ok` or `raise_for_status()` before `.json()`, `check=True` or a `returncode` test, `pipefail` in shell, the boolean from `delete`/`mkdir`/`renameTo`, the count from `read`/`recv`/`send`. No such line means the failure path is "carry on with garbage".

**Quiz:** A generated client does `const data = await (await fetch(url)).json(); return data.items ?? [];`. The server is overloaded and answers 503 with the body `{"error": "busy"}`. What does the caller receive?
A. A rejected promise, because fetch rejects on 5xx
B. A SyntaxError from json()
C. undefined, because ?? only handles null
D. An empty array, indistinguishable from "no items"

*Answer:* D. An empty array, indistinguishable from "no items". fetch resolves for any HTTP response, json() parses the error body successfully, and data.items is undefined, so ?? returns []. A dashboard would show "no items" during an outage. Check r.ok (or r.status) and throw before parsing. ?? does treat undefined as missing, which is why it returns the default here.

## Lesson 7: Types that lie at the edges of a program

Type annotations make generated code look checked. Often they are checked, but only for values the program created itself. Data that arrives from outside (JSON, a form, a database row, an environment variable) has whatever shape the sender gave it, and an annotation or a cast does not change that. A tiny Python example: a form sends the quantity as text.

```
import json
from dataclasses import dataclass

@dataclass
class Order:
    sku: str
    qty: int

payload = json.loads('{"sku": "A-1", "qty": "3"}')    # a form field arrives as text
order = Order(**payload)
print(order, order.qty * 2)

def to_order(d: dict) -> Order:
    qty = d["qty"]
    if type(qty) is not int or qty < 1:
        raise ValueError(f"qty must be a positive integer, got {qty!r}")
    return Order(sku=str(d["sku"]), qty=qty)

# Python 3.15 output:
# Order(sku='A-1', qty='3') 33
# ValueError: qty must be a positive integer, got '3'     (from to_order(payload))
```
*The dataclass says qty: int and accepts the string '3'. Doubling it gives '33', not 6.*

The [typing documentation](https://docs.python.org/3/library/typing.html) opens with the rule: "The Python runtime does not enforce function and variable type annotations." A dataclass generates `__init__` from the annotations but stores whatever it is given. Static checkers such as mypy check calls they can see; they cannot see what is inside a JSON payload at run time.

TypeScript works the same way at a different layer. Its types exist only at compile time and are erased from the emitted JavaScript. A **type assertion**, written `value as User`, tells the compiler to treat a value as a type without checking it.

```
interface User { id: number; email: string; roles: string[]; }

function parseUser(body: string): User {
  return JSON.parse(body) as User;            // a promise to the compiler, not a check
}

const u = parseUser('{"id": "42", "email": "ana@example.com"}');
console.log(typeof u.id, u.id === 42);
try { console.log(u.roles.includes("admin")); }
catch (e) { console.log((e as Error).name + ": " + (e as Error).message); }

// $ npx -p typescript@5 tsc --strict   (TypeScript 5.9.3): 0 errors
// $ node dist/user.js
// string false
// TypeError: Cannot read properties of undefined (reading 'includes')
```
*Strict mode compiles this without a single error. The id is a string and roles is missing, and the crash happens far from the parse.*

**Animation: Where the compiler's knowledge ends**
1. The bytes come from outside the program. Nothing about them is known until something looks at them.
2. JSON.parse returns any: the compiler stops checking here. Whatever shape arrived is now a JavaScript value.
3. as User changes only what the compiler believes. The TypeScript handbook: assertions are removed at compile time, so there is no runtime check.
4. A validator inspects each field at run time and either returns a real User or throws at the boundary with a precise message.

The [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions) says it without hedging: "Because type assertions are removed at compile-time, there is no runtime checking associated with a type assertion." The same applies to the non-null assertion `x!`, to `any`, and to generic helpers such as `fetchJson<T>()` whose `T` is just a cast in disguise.

The fix is a check that runs: start from `unknown`, test each field, and build the typed value from what you tested. Schema libraries do this declaratively; the point for review is that *something* executes at the boundary.

```
function parseUserChecked(body: string): User {
  const v: unknown = JSON.parse(body);
  if (typeof v !== "object" || v === null) throw new TypeError("expected an object");
  const o = v as Record<string, unknown>;
  if (typeof o.id !== "number" || !Number.isInteger(o.id)) throw new TypeError(`bad id: ${JSON.stringify(o.id)}`);
  if (typeof o.email !== "string") throw new TypeError("bad email");
  const roles = o.roles ?? [];
  if (!Array.isArray(roles) || !roles.every((r) => typeof r === "string")) throw new TypeError("bad roles");
  return { id: o.id, email: o.email, roles };
}

// same body as before:
// TypeError: bad id: "42"
```
*The error now names the field at the place the bad data entered, instead of a crash three calls later.*

> **key:** Every value that crosses into the program (request bodies, query strings, files, environment variables, rows from another team's table, model output) needs a runtime check. In review, find each `as T`, `cast`, `any`, `# type: ignore` and `**payload` on external data and ask what verifies it.

**Quiz:** A generated handler does `const body = (await req.json()) as { amount: number }` and then `balance -= body.amount`. A client sends `{"amount": "10"}`. What does `balance -= body.amount` do if balance was 100?
A. Throws a TypeError at the cast
B. Sets balance to 90, because -= converts the string to a number
C. Sets balance to "10010"
D. Fails to compile

*Answer:* B. Sets balance to 90, because -= converts the string to a number. The cast checks nothing, so body.amount is the string "10". Subtraction converts both operands to numbers, so 100 - "10" is 90 and this one works by accident; `balance += body.amount` would have produced the string "10010". Code that only works because of coercion is still unvalidated. Coercion rules are taught in JavaScript and TypeScript pitfalls.

## Lesson 8: Data that changes shape at the boundary: env vars, JSON and YAML

The previous lesson showed that a type annotation does not check data from outside. This lesson is about the conversions themselves: the moment a value becomes text and back. Environment variables are always strings, JSON has six types, YAML guesses types from spelling, and each conversion silently changes some values. Start with the smallest case, a feature flag.

```
os.environ["FEATURE_X"] = "false"      # as set in the deployment
os.environ["WORKERS"] = "4"

debug = bool(os.environ.get("FEATURE_X"))
workers = os.environ.get("WORKERS", 2) * 2
print("feature on:", debug, "| workers:", repr(workers))

def env_flag(name, default=False):
    raw = os.environ.get(name)
    if raw is None:
        return default
    v = raw.strip().lower()
    if v in {"1", "true", "yes", "on"}:
        return True
    if v in {"0", "false", "no", "off", ""}:
        return False
    raise ValueError(f"{name}={raw!r} is not a boolean")

print("fixed:", env_flag("FEATURE_X"), int(os.environ.get("WORKERS", "2")) * 2)
from distutils.util import strtobool

# Python 3.15 output:
# feature on: True | workers: '44'
# fixed: False 8
# ModuleNotFoundError: No module named 'distutils'
```
*"false" is a non-empty string, so it is truthy. "4" * 2 is string repetition. The integer default 2 hides the bug whenever the variable is unset.*

Lesson 4's truthiness rules apply unchanged: any non-empty string is true, including `"false"`, `"0"` and `"no"`. In Node 22, `Boolean(process.env.FEATURE_X)` is `true` for `"false"`, and `process.env.RETRIES || 3` keeps the string `"0"`. The fix is an explicit parser with an allow-list that *fails* on anything else, so a typo such as `ture` stops the deploy instead of turning a feature off.

The last line is an outdated-API trap from lesson 2. Older code parsed flags with `distutils.util.strtobool`; distutils was removed in Python 3.12 ([PEP 632](https://peps.python.org/pep-0632/)), so generated code that still imports it fails at startup on current Python.

**Predict:** An order object goes through `JSON.parse(JSON.stringify(order))` on its way to a cache and back. It has `note: undefined`, `discount: NaN`, `created: new Date(0)`, `tags: new Set(["gift"])`, `meta: new Map([["src", "app"]])` and `items: [undefined, 2]`. What comes back for each?

*Answer:* Node 22:

```
{"id":7,"discount":null,"created":"1970-01-01T00:00:00.000Z","tags":{},"meta":{},"items":[null,2]}
string {} false
```

`note` is gone (`"note" in back` is false), `discount` is `null`, `created` is a *string*, the Set and a Map became empty objects, and the `undefined` in the array became `null`. A BigInt throws `TypeError: Do not know how to serialize a BigInt`. Nothing else warns.

**Animation: One object through JSON.stringify and JSON.parse**
1. Six fields in memory. Each has a JavaScript type that JSON does not have: undefined, NaN, Date, Set.
2. stringify drops undefined properties, writes NaN as null and calls Date.toJSON, which returns an ISO string. A Set has no enumerable own properties, so it becomes {}.
3. parse cannot undo any of it. created is now a string, so created.getTime() throws; tags.has("gift") throws; discount is null, and null * 2 is 0.
4. Python has its own losses: int keys become strings, tuples become lists, and NaN is written as the bare word NaN, which is not JSON at all.

MDN's [`JSON.stringify`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) lists every rule: `undefined`, functions and symbols are "either omitted (when found in an object) or changed to null (when found in an array)", `Infinity` and `NaN` are "considered null", only enumerable own properties are visited, so "Map, Set, etc. will become {}", and BigInt throws.

Python's [json module](https://docs.python.org/3/library/json.html) warns that `loads(dumps(x)) != x` "if x has non-string keys". Worse for cross-language systems: `allow_nan` defaults to true, so Python writes `NaN` and `Infinity`, which [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) does not permit ("Numeric values that cannot be represented in the grammar below (such as Infinity and NaN) are not permitted"). A JavaScript consumer then fails to parse the whole document.

```
scores = {1: "a", 2: (1, 2), "avg": float("nan")}
wire = json.dumps(scores)
print(wire)
back = json.loads(wire)
print(back, back == scores)
json.dumps({"t": datetime(2026, 12, 31)})        # each failing call run on its own
json.dumps(scores, allow_nan=False)

# Python 3.15 output:
# {"1": "a", "2": [1, 2], "avg": NaN}
# {'1': 'a', '2': [1, 2], 'avg': nan} False
# TypeError: Object of type datetime is not JSON serializable
# when serializing dict item 't'
# ValueError: Out of range float values are not JSON compliant: nan
# when serializing dict item 'avg'

$ node -e 'JSON.parse("{\"x\": NaN}")'        (Node 22)
SyntaxError: Unexpected token 'N', "{"x": NaN}" is not valid JSON
```
*Python's default output is rejected by JavaScript's parser. allow_nan=False makes the producer fail instead of the consumer.*

**Duplicate keys.** `{"amount": 10, "amount": 1000}` parses without error in Python and in Node 22, and both keep the last value, 1000. RFC 8259 says names "SHOULD be unique" and that when they are not, "the behavior of software that receives such an object is unpredictable". Python's docs confirm that "only the value of the last name-value pair is used"; an `object_pairs_hook` that sees every pair can reject duplicates. Two parsers that disagree on which duplicate wins are a security problem, taught in *Encodings, parsers and Unicode attacks*.

**Unknown keys.** A config model with a default and a misspelled key in the file is the quietest version of all. Pydantic's [`extra` setting](https://docs.pydantic.dev/latest/api/config/) "Defaults to 'ignore'": extra data is dropped without a message.

```
class RetryConfig(BaseModel):
    retries: int = 3
    backoff_s: float = 0.5

print(RetryConfig.model_validate({"retires": 0, "backoff_s": 2}))   # typo: retires

class StrictRetryConfig(BaseModel):
    model_config = ConfigDict(extra="forbid")
    retries: int = 3
    backoff_s: float = 0.5

StrictRetryConfig.model_validate({"retires": 0, "backoff_s": 2})

# Python 3.15, pydantic 2.14.4:
# retries=3 backoff_s=2.0
# pydantic_core._pydantic_core.ValidationError: 1 validation error for StrictRetryConfig
# retires
#   Extra inputs are not permitted [type=extra_forbidden, input_value=0, input_type=int]
#     For further information visit https://errors.pydantic.dev/2.14/v/extra_forbidden
```
*The operator asked for zero retries and got three. extra="forbid" turns the typo into an error that names the key.*

Go's `encoding/json` ignores unknown fields the same way unless you call `Decoder.DisallowUnknownFields`; *Go pitfalls* covers it. Lesson 5's `load_config` fix did the same job by hand.

**YAML** adds type guessing. The YAML 1.1 [boolean type](https://yaml.org/type/bool.html) accepts `y`, `yes`, `no`, `on`, `off` and their capitalised forms. YAML 1.2 ([spec 1.2.2](https://yaml.org/spec/1.2.2/), core schema) narrowed booleans to `true` and `false` and octal to the `0o` prefix, but PyYAML still implements 1.1 ([issue 116](https://github.com/yaml/pyyaml/issues/116), open since 2017). So a list of country codes loses Norway, a file mode becomes a decimal number and a version string loses its trailing zero.

```
doc = """
countries: [GB, NO, SE]
debug: off
mode: 0755
version: 1.10
"""
print(yaml.safe_load(doc))
print(yaml.safe_load('countries: ["GB", "NO", "SE"]\nversion: "1.10"'))

# Python 3.15, PyYAML 6.0.5:
# {'countries': ['GB', False, 'SE'], 'debug': False, 'mode': 493, 'version': 1.1}
# {'countries': ['GB', 'NO', 'SE'], 'version': '1.10'}
```
*NO is a YAML 1.1 boolean, 0755 is octal 493, and 1.10 is the float 1.1. Quoting the scalars keeps them strings.*

> **key:** At every boundary, test a round trip with the awkward values: `"false"` and `"0"` in env vars, NaN, dates, big ids and integer keys in JSON, a misspelled key in config, `no` and `0755` in YAML. Parse strictly (allow-lists, `extra="forbid"`, `allow_nan=False`) so a surprise fails at load time, not three calls later.

**Quiz:** The deployment sets `FEATURE_X=false`. The code says `if os.environ.get("FEATURE_X"): enable_x()`. Is the feature enabled?
A. No, because "false" is parsed as False
B. Yes, because any non-empty string is truthy
C. No, because get returns None for the string "false"
D. It raises ValueError

*Answer:* B. Yes, because any non-empty string is truthy. os.environ values are always strings and Python does no conversion. "false" has five characters, so it is truthy and the feature turns on. The same holds for "0" and "no". Parse with an explicit allow-list and fail on anything unexpected.

**Quiz:** A Pydantic v2 model `class Cfg(BaseModel): timeout_s: int = 30` loads a file containing `{"timeout": 5}`. What happens with the default model config?
A. ValidationError: unknown key timeout
B. timeout_s becomes 5 by fuzzy matching
C. timeout_s stays 30 and the timeout key is silently dropped
D. ValidationError: timeout_s is required

*Answer:* C. timeout_s stays 30 and the timeout key is silently dropped. extra defaults to 'ignore', so the unknown key is discarded and the field keeps its default of 30. The operator's 5 seconds never take effect. With model_config = ConfigDict(extra="forbid") the load fails and names timeout.

## Lesson 9: Floating point and money

Ask for a shopping-cart total and you will often get `sum(prices)` over a list of floats. It prints a plausible number most of the time. Then a test compares it to 25.30 and fails, or a receipt shows 25.299999999999997.

```
cart = [19.99, 5.01, 0.10, 0.20]
total = sum(cart)
print(total, total == 25.30)

cents = [1999, 501, 10, 20]
print(sum(cents), sum(cents) == 2530)

print(0.1 + 0.2, 0.1 + 0.2 == 0.3)

# Python 3.15 output:
# 25.299999999999997 False
# 2530 True
# 0.30000000000000004 False
```
*Integer cents are exact. Binary floats are not, for most decimal fractions.*

A Python `float` (and a JavaScript `number`, a Java `double`, a Go `float64`) is an IEEE 754 double: a sign bit, 11 exponent bits and 52 fraction bits, with a value of the form fraction times a power of two. Only fractions whose denominator is a power of two are exact. 0.5 and 0.125 are exact; 0.1 is not, because 1/10 has a factor of 5 in its denominator. The [Python tutorial on floating point](https://docs.python.org/3/tutorial/floatingpoint.html) walks through this: the stored value nearest to 0.1 is 0.1000000000000000055511151231257827021181583404541015625.

So each literal is already rounded once, and each addition rounds again. Usually the errors are hidden by printing the shortest decimal that round-trips, which is why `print(0.1)` shows `0.1`.

**Animation: What 2.675 really is**
1. The literal 2.675 is stored as the nearest double. These are its 64 bits: sign, 11-bit exponent, 52-bit fraction.
2. Decimal(x) prints the exact stored value. It is slightly below 2.675.
3. So rounding to 2 places gives 2.67: the value really is closer to 2.67. The Python docs use this exact example under round().
4. round() also rounds exact halves to the even neighbour (banker's rounding): 2.5 to 2, 3.5 to 4. 0.125 is exact in binary, so it goes to 0.12.
5. Decimal built from the string "2.675" is exact, and the rounding mode is stated, so you get the 2.68 a receipt expects.

Two separate facts are hiding in that trace, and generated code often trips on both. First, representation: the [docs for `round()`](https://docs.python.org/3/library/functions.html#round) note that `round(2.675, 2)` gives 2.67 "instead of the expected 2.68" because of it. Second, the rounding *rule*: Python's `round()` sends exact halves to the even choice, which many people do not expect. In the decimal module you choose the rule explicitly (`ROUND_HALF_UP`, `ROUND_HALF_EVEN` and others), and you build values from strings, not floats.

JavaScript has the same representation and different rounding surprises. [`Number.prototype.toFixed`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) formats the stored binary value, and MDN gives `(2.55).toFixed(1)` returning `'2.5'` as an example.

```
$ node -e 'console.log((1.005).toFixed(2), (1.255).toFixed(2))'
1.00 1.25
$ python3 -c 'from decimal import Decimal; print(Decimal(1.005))'
1.00499999999999989341858963598497211933135986328125
```
*1.005 is stored a little below 1.005, so toFixed(2) rounds down. A price formatter built on it undercharges by a cent on some values.*

**Predict:** Python 3.15 prints `1.0` for `sum([0.1] * 10)`, but a hand-written loop `t = 0.0; for x in [0.1] * 10: t += x` prints something else. What, and why the difference?

*Answer:* The loop prints `0.9999999999999999`, as does the same loop in Node 22. Each `+=` rounds, and the ten small errors add up. The built-in `sum()` changed in Python 3.12: per its [documentation](https://docs.python.org/3/library/functions.html#sum), "Summation of floats switched to an algorithm that gives higher accuracy and better commutativity on most builds" (a compensated summation that carries the lost low bits along). So the *same* expression gives different answers on Python 3.11 and 3.12, and a test that passes on one can fail on the other. `math.fsum` has always tracked the lost digits.

Large integers are the other float trap, and they hit JSON in particular. A JavaScript `number` represents every integer exactly only up to $2^{53} - 1$ = 9007199254740991, [`Number.MAX_SAFE_INTEGER`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER). Beyond it, consecutive integers collapse together. 64-bit database ids and some snowflake-style ids exceed it. The JSON standard, [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259), sets no limit, but it calls only integers in the range `[-(2**53)+1, (2**53)-1]` interoperable, because so many parsers use doubles.

```
$ node -e 'console.log(JSON.parse("{\"id\": 9007199254740993}").id)'
9007199254740992
$ node -e 'console.log(2**53 + 1 === 2**53)'
true
```
*JSON.parse silently returns a different id. MDN's JSON.parse page notes that numbers may lose precision and suggests sending large values as strings.*

> **key:** Money: integer minor units (cents) or a decimal type, never binary floats, and an explicit rounding rule at each step where rounding is a business decision. Comparisons of computed floats: use a tolerance (`math.isclose`), never `==`. Ids: keep 64-bit ids as strings in JSON.

**Quiz:** A generated invoice function computes `tax = round(subtotal * 0.0725, 2)` with floats and the spec says "round half up to the cent". Which statement is right?
A. It is correct because round() rounds half up
B. It can disagree with the spec on exact halves (round-half-even) and on values like 2.675 that are stored just below a half
C. It is correct as long as subtotal has two decimals
D. It is wrong only for negative subtotals

*Answer:* B. It can disagree with the spec on exact halves (round-half-even) and on values like 2.675 that are stored just below a half. Both problems apply: round() uses round-half-even, and the float product may sit just below or above the true half. Use Decimal from strings with quantize(Decimal("0.01"), rounding=ROUND_HALF_UP), or integer cents with an explicit rule.

## Lesson 10: Integer limits and silent conversions

Python integers grow as large as memory allows, so Python code rarely overflows. Most other languages use fixed-width integers, and generated code moves between languages with Python habits. A classic: computing a cache lifetime in milliseconds.

```
public class Ttl {
    static long ttlMillis(int days) {
        return days * 24 * 60 * 60 * 1000;      // widened to long only at the end
    }
    static long ttlMillisFixed(int days) {
        return days * 24L * 60 * 60 * 1000;     // long arithmetic from the first multiply
    }
    public static void main(String[] args) {
        for (int d : new int[] {7, 24, 25, 30})
            System.out.println(d + " days: " + ttlMillis(d) + " vs " + ttlMillisFixed(d));
        System.out.println(Math.multiplyExact(25, 86_400_000));
    }
}

$ java Ttl.java      (OpenJDK 27; javac -Xlint:all reports nothing)
7 days: 604800000 vs 604800000
24 days: 2073600000 vs 2073600000
25 days: -2134967296 vs 2160000000
30 days: -1702967296 vs 2592000000
Exception in thread "main" java.lang.ArithmeticException: integer overflow
	at java.base/java.lang.Math.multiplyExact(Math.java:996)
	at Ttl.main(Ttl.java:11)
```
*The return type is long, so it looks safe. But the multiplication is done in int, and only the wrapped result is widened.*

Java evaluates `days * 24 * 60 * 60 * 1000` left to right in `int` because every operand is an `int`; the `long` return type does not reach back into the expression. An `int` holds up to $2^{31} - 1$ = 2147483647, and 25 days is 2160000000 ms. The [Java Language Specification, section 15.17.1](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.17.1) defines the result: "If an integer multiplication overflows, then the result is the low-order bits of the mathematical product", so the sign can flip. No exception, no compiler warning. A cache entry with a negative lifetime expires at once, so the bug looks like "caching does not work for long TTLs".

**Animation: days x 86,400,000 in a 32-bit int**
1. Up to 24 days the int result equals the true value: 24 days is 2.0736 billion ms, under the int limit of about 2.147 billion.
2. At 25 days the product passes 2^31 - 1 and wraps: the low 32 bits read as -2,134,967,296, the value Java printed.
3. The result keeps wrapping every 2^32 ms (about 49.7 days); at 50 days it is a small positive number again, 25,032,704 ms.

Every fixed-width language has its own version, and the rules differ in ways that matter for review:

- **Java**: wraps silently (JLS above). `Math.multiplyExact` and `addExact` throw on overflow instead ([Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/Math.html)).
- **C and C++**: signed overflow is undefined behavior, so the compiler may assume it never happens; *C and C++ undefined behavior* covers what that lets the optimizer do.
- **Rust**: panics in debug builds and wraps in release builds unless overflow checks are enabled; see *Rust pitfalls the borrow checker does not catch*.
- **Go**: wraps on arithmetic, and conversions between integer types truncate silently.
- **JavaScript**: ordinary numbers are doubles with no fixed-width integer type (BigInt is separate), but bitwise operators convert to 32-bit integers.

```
n, _ := strconv.Atoi("3000000000") // fits in int (64-bit here)
port := int32(n)                    // silent truncation
fmt.Println(n, port)

var size int64 = 5_000_000_000
fmt.Println(size, uint32(size))

m, err := strconv.ParseInt("3000000000", 10, 32) // ask for the real width
fmt.Println(m, err)

// go vet: no findings.  go run (Go 1.24):
// 3000000000 -1294967296
// 5000000000 705032704
// 2147483647 strconv.ParseInt: parsing "3000000000": value out of range
```
*The Go spec: a conversion between integer types is truncated to fit, and there is no indication of overflow.*

The [Go specification](https://go.dev/ref/spec#Conversions) says integer conversions are "truncated to fit in the result type's size" and "there is no indication of overflow". Parsing with the target width (`ParseInt(s, 10, 32)`) or an explicit range check turns it into an error.

JavaScript has two niche conversions that look like idioms. `x | 0` and `~~x` are used to drop the fraction, but [bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_OR) coerce their operands to signed 32-bit integers. And [`parseInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt) converts its argument to a string first; numbers below 1e-6 stringify in exponent form, so parsing stops at the `e`.

```
$ node -e 'console.log(3000000000 | 0, Math.trunc(3000000000))'
-1294967296 3000000000
$ node -e 'console.log(parseInt(0.0000005), String(0.0000005))'
5 5e-7
$ node -e 'console.log(~~(-2.7), Math.floor(-2.7))'
-2 -3
```
*Math.trunc and Math.floor are the honest versions. Note that truncation and floor also differ for negative numbers.*

**The midpoint.** `mid = (low + high) / 2` is in nearly every binary search, and generated code writes it from memory. In 2006 Joshua Bloch reported on the [Google Research blog](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) that the binary search they had written for the JDK's `java.util.Arrays` had this bug: it "fails if the sum of low and high is greater than the maximum positive int value", which arrays of about a billion elements make possible. The fixes are `low + (high - low) / 2` or `(low + high) >>> 1`.

**Negative division.** Languages also disagree on integer division of negative numbers. Java, C and Go truncate toward zero ([JLS 15.17.2](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.17.2): "Integer division rounds toward 0"), so the remainder takes the sign of the dividend. Python's `//` rounds down instead, and its `%` takes the sign of the divisor; the [programming FAQ](https://docs.python.org/3/faq/programming.html) has an entry titled "Why does -22 // 10 return -3?"

**Predict:** A generated Java helper is `static boolean isOdd(int x) { return x % 2 == 1; }`. What does `isOdd(-7)` return?

*Answer:* `false`. In Java `-7 % 2` is `-1`, because the quotient is truncated toward zero (-3) and the remainder keeps the dividend's sign. The same function in Python returns `True`, since `-7 % 2` is `1` there. Write `x % 2 != 0`, or `Math.floorMod(x, 2) == 1` when you need a non-negative remainder.

```
int low = 1_500_000_000, high = 2_000_000_000;
System.out.println((low + high) / 2);
System.out.println(low + (high - low) / 2);
System.out.println((low + high) >>> 1);
System.out.println((-7 / 2) + " " + (-7 % 2) + " " + Math.floorDiv(-7, 2) + " " + Math.floorMod(-7, 2));

$ java Mid.java       (OpenJDK 27)
-397483648
1750000000
1750000000
-3 -1 -4 1
$ python3 -c 'print(-7 // 2, -7 % 2, int(-7 / 2))'
-4 1 -3
$ node -e 'console.log(Math.trunc(-7 / 2), -7 % 2)'
-3 -1
```
*The overflowing midpoint is negative, an index that would throw. Java's floorDiv and floorMod give Python's answers when you need them.*

> **warn:** In review, find every multiplication of time units, sizes or counts, and every narrowing conversion (`int32(x)`, `(int) x`, `as u16`, `x | 0`). Ask what type the arithmetic happens in, and what the largest realistic input is.

**Quiz:** Which Java line computes 30 days in milliseconds correctly?
A. `long ms = 30 * 24 * 60 * 60 * 1000;`
B. `long ms = (long) (30 * 24 * 60 * 60 * 1000);`
C. `int ms = 30 * 24 * 60 * 60 * 1000L;`
D. `long ms = 30L * 24 * 60 * 60 * 1000;`

*Answer:* D. `long ms = 30L * 24 * 60 * 60 * 1000;`. Making the first operand long makes every multiplication long. Casting the finished int product to long (option B) widens a value that has already wrapped. Option C computes a long and then fails to compile, because a long cannot be assigned to an int without a cast.

## Lesson 11: Dates, time zones and the clock that jumps

"Schedule a reminder two hours from now" sounds like adding two hours. In a time zone with daylight saving time (DST), adding two hours to a wall-clock time and waiting two hours are different things, and Python's `datetime` does the first. A tiny example on the night New York clocks fall back.

```
from datetime import datetime, timedelta, UTC
from zoneinfo import ZoneInfo

ny = ZoneInfo("America/New_York")
start = datetime(2026, 11, 1, 0, 30, tzinfo=ny)    # clocks fall back at 02:00 EDT
later = start + timedelta(hours=2)                  # "two hours from now"
print(start.isoformat(), "+2h =", later.isoformat())
print("later - start      =", later - start)
print("real time between  =", later.astimezone(UTC) - start.astimezone(UTC))

fixed = (start.astimezone(UTC) + timedelta(hours=2)).astimezone(ny)
print("fixed:", fixed.isoformat(), "fold =", fixed.fold)

# Python 3.15 output:
# 2026-11-01T00:30:00-04:00 +2h = 2026-11-01T02:30:00-05:00
# later - start      = 2:00:00
# real time between  = 3:00:00
# fixed: 2026-11-01T01:30:00-05:00 fold = 1
```
*The reminder fires after three real hours, and subtracting the two datetimes still says two.*

The [datetime documentation](https://docs.python.org/3/library/datetime.html#datetime.datetime) spells out both behaviours. For `datetime + timedelta`: "no time zone adjustments are done even if the input is an aware object". For subtraction of two aware datetimes with the *same* tzinfo, "the tzinfo attributes are ignored", so it also compares wall clocks. Only when the tzinfo objects differ does Python convert both to UTC first.

So aware datetimes in one zone do **wall-clock arithmetic**. That is right for "same time tomorrow" (a calendar meeting) and wrong for "in two hours" (a timeout, a token expiry). The fix for elapsed time is to do the arithmetic in UTC and convert for display. `fold=1` marks the second of the two 01:30s that night.

**Animation: One wall-clock hour happens twice**
1. Four real instants, one hour apart. At 06:00 UTC New York moves from EDT (-04) to EST (-05), so 01:30 happens twice.
2. start is 00:30 EDT, which is 04:30 UTC.
3. start + 2h adds to the wall clock: 02:30, which is 07:30 UTC. Three real hours later.
4. Adding in UTC lands on 06:30 UTC, the second 01:30 (fold=1). That is two real hours.

The spring transition is the mirror image: on 2026-03-07, `12:00 + timedelta(days=1)` in New York gives 12:00 the next day, which is only 23 real hours later (run on Python 3.15).

JavaScript adds parsing traps. The [`Date` documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#date_time_string_format) says that without an offset, "date-only forms are interpreted as a UTC time and date-time forms are interpreted as a local time", a historical spec error kept for web compatibility. Months in the `Date(year, month, day)` constructor count from 0, and out-of-range days roll over.

```
const a = new Date("2026-03-08");          // date-only: UTC midnight
const b = new Date("2026-03-08T00:00");    // date-time: local midnight
console.log(a.toISOString(), b.toISOString());
console.log(a.getDate(), b.getDate());
console.log(new Date(2026, 1, 30).toDateString());   // month 1 is February

// TZ=America/Los_Angeles node dates.mjs (Node 22):
// 2026-03-08T00:00:00.000Z 2026-03-08T08:00:00.000Z
// 7 8
// Mon Mar 02 2026
```
*Users west of UTC see the date-only value as the previous day. February 30 silently becomes March 2.*

The last trap is the clock itself. `time.time()` in Python and `Date.now()` in JavaScript read the system's wall clock, which NTP (the Network Time Protocol service that keeps it in sync) or an administrator can step backwards or forwards. A duration computed from two wall-clock readings can be negative or hours long. Python's [`time.monotonic()`](https://docs.python.org/3/library/time.html#time.monotonic) is a clock that "cannot go backwards" and "is not affected by system clock updates"; JavaScript has `performance.now()`. How physical clocks are synchronised is covered in *Clocks: Lamport, vector and hybrid logical clocks*.

```
import time
for name in ("time", "monotonic", "perf_counter"):
    i = time.get_clock_info(name)
    print(f"{name:13} adjustable={i.adjustable} monotonic={i.monotonic}")

# Python 3.15 on macOS:
# time          adjustable=True monotonic=False
# monotonic     adjustable=False monotonic=True
# perf_counter  adjustable=False monotonic=True
```
*Use an adjustable clock for timestamps people read, a monotonic clock for timeouts, rate limits and measurements.*

**A real clock step.** On 1 January 2017 a leap second was added at midnight UTC, and Cloudflare's DNS software, RRDNS, started failing for some customers. The [postmortem](https://blog.cloudflare.com/how-and-why-the-leap-second-affected-cloudflare-dns/) names the root cause as "the belief that time cannot go backwards": code assumed the difference between two `time.Now()` readings would be at worst zero. Across the leap second it was negative, the value was fed to Go's `rand.Int63n`, and "rand.Int63n promptly panics if its argument is negative". Go 1.9 then changed the standard library: "The time package now transparently tracks monotonic time in each Time value, making computing durations between two Time values a safe operation in the presence of wall clock adjustments" ([release notes](https://go.dev/doc/go1.9)). Calendar arithmetic (leap days, month ends, week years) is the next lesson.

> **key:** Store and compute instants in UTC; convert to a zone only to display or to do calendar arithmetic on purpose. Measure durations with a monotonic clock. Treat any naive datetime, any date string without an offset and any `Date(y, m, d)` in a diff as a question.

**Quiz:** A token is created with `expires = datetime.now(ZoneInfo("Europe/Berlin")) + timedelta(hours=24)` and checked with `datetime.now(ZoneInfo("Europe/Berlin")) > expires`. What is wrong?
A. Nothing; aware datetimes always compare correctly
B. Across a DST change the token lives 23 or 25 real hours, because the addition is wall-clock arithmetic
C. The comparison raises TypeError between aware datetimes
D. ZoneInfo cannot represent Berlin

*Answer:* B. Across a DST change the token lives 23 or 25 real hours, because the addition is wall-clock arithmetic. The comparison does not raise, but it does not use offsets either: both values share one ZoneInfo object, and aware datetimes with the same tzinfo are compared by wall clock, ignoring offset and fold. The addition also kept the wall clock, so the token expires at the same local time next day: 23 or 25 real hours across DST. Compute the expiry as datetime.now(UTC) + timedelta(hours=24).

## Lesson 12: Calendar arithmetic: leap days, month ends, week years, epoch units

The previous lesson was about instants and clocks. This one is about the calendar: years, months and days as people write them. Calendar rules have exceptions every few years, so generated code that handles them wrongly passes every test written on an ordinary day and fails on a specific one.

This course was written on 31 December 2026, which happens to be such a day. Here is a date formatter of the kind generated for log file names and invoice dates, run on that date.

```
DateTimeFormatter bad = DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.US);
DateTimeFormatter good = DateTimeFormatter.ofPattern("yyyy-MM-dd", Locale.US);
for (LocalDate d : new LocalDate[] {
        LocalDate.of(2026, 12, 26), LocalDate.of(2026, 12, 27), LocalDate.of(2026, 12, 31)})
    System.out.println(d.format(bad) + "   " + d.format(good));
System.out.println(LocalDate.of(2026, 12, 31)
    .format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.UK)) + "   (UK locale)");
System.out.println(LocalDate.of(2026, 2, 3)
    .format(DateTimeFormatter.ofPattern("yyyy-MM-DD", Locale.US)) + "   (DD on Feb 3)");

$ java Stamp.java          (OpenJDK 27)
2026-12-26   2026-12-26
2027-12-27   2026-12-27
2027-12-31   2026-12-31
2026-12-31   (UK locale)
2026-02-34   (DD on Feb 3)
```
*From 27 December the US-locale YYYY prints 2027: a date a year in the future. The same code in a UK locale prints the right year this week, which is how it survives review.*

In the [`DateTimeFormatter` pattern table](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/format/DateTimeFormatter.html), `y` is year-of-era, but `Y` is **week-based-year**; `D` is day-of-year, `d` day-of-month; `M` is month and `m` minute. A week-based year is the year that the *week* belongs to, used for labels such as 2027-W01. Where week 1 starts depends on a rule: ISO 8601 starts weeks on Monday and gives week 1 to the week containing the year's first Thursday, while Java's `Locale.US` week definition starts on Sunday and needs only one day of the new year (it prints as `WeekFields[SUNDAY,1]`). So `YYYY` is wrong only in the last days of some years, and which days depends on the locale.

Error Prone's [MisusedWeekYear](https://errorprone.info/bugpattern/MisusedWeekYear) check (severity ERROR) exists for this pattern; its page gives the ISO example: "the week year 2015 began on Monday, December 29, 2014, since January 1, 2015, was on a Thursday." Its sibling [MisusedDayOfYear](https://errorprone.info/bugpattern/MisusedDayOfYear) catches `DD`.

**Animation: The turn of 2026 to 2027 in three year numbers**
1. Ten days around New Year, with the calendar year that yyyy prints. Values computed with java.time on OpenJDK 27.
2. US weeks start on Sunday, and week 1 is the week that contains 1 January. Sunday 27 December starts that week, so YYYY prints 2027 for five days of 2026.
3. ISO weeks start on Monday, and week 1 holds the first Thursday: 7 January 2027. So 28 December to 3 January is 2026-W53, and here the week year lags into January instead.
4. Only the yyyy row is the year a person means on an invoice or a file name. The other two are correct only for week labels such as 2026-W53.

```
print(date(2024, 12, 30).strftime("%Y-W%V  vs  %G-W%V"))
print(datetime(2026, 12, 31, 9, 5).strftime("%Y-%M-%d  vs  %Y-%m-%d"))

# Python 3.15 output:
# 2024-W01  vs  2025-W01
# 2026-05-31  vs  2026-12-31
```
*Python's strftime has the same pair: %G is the ISO week-based year, %Y the calendar year. %M is minutes, so 09:05 puts 05 where the month should be.*

**Leap days.** On 29 February 2012, Windows Azure had a major outage. Microsoft's [postmortem](https://azure.microsoft.com/en-us/blog/summary-of-windows-azure-service-disruption-on-feb-29th-2012/) gives the cause in one sentence: the agent "calculated the valid-to date by simply taking the current date and adding one to its year. That meant that any GA that tried to create a transfer certificate on leap day set a valid-to date of February 29, 2013, an invalid date that caused the certificate creation to fail." "Add one to the year" is still the shortest way to write "valid for one year", and generated code still writes it.

```
def renewal_date(today):
    return today.replace(year=today.year + 1)      # "valid for one year"

print(renewal_date(date(2027, 3, 1)))
print(renewal_date(date(2028, 2, 29)))

# Python 3.15 output:
# 2028-03-01
# ValueError: day 29 must be in range 1..28 for month 2 in year 2029

System.out.println(LocalDate.of(2028, 2, 29).plusYears(1));      // Java 27
// 2029-02-28
```
*Python refuses to build an invalid date. Java's plusYears clamps to the last valid day. Neither is wrong; the point is that the spec has to say which one it wants.*

**Quiz:** A generated certificate service computes `valid_to = today.replace(year=today.year + 1)` in Python. Its tests use dates from the current week. When will it first fail?
A. On the next 31 December
B. On the next 29 February, with a ValueError
C. Never: replace adjusts invalid dates
D. On the next daylight saving change

*Answer:* B. On the next 29 February, with a ValueError. replace builds 29 February of a non-leap year, which does not exist, so it raises ValueError. That is the Azure 2012 bug in Python. Decide the policy (clamp to 28 February or move to 1 March), use a calendar library that implements it, and test 28 and 29 February.

**Month ends.** "Bill monthly, starting 31 January" has no single answer, and libraries pick different ones. Java's [`LocalDate.plusMonths`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/LocalDate.html) clamps: its Javadoc example is "2007-03-31 plus one month would result in the invalid date 2007-04-31. Instead of returning an invalid result, the last valid day of the month, 2007-04-30, is selected instead." JavaScript's `Date` rolls over: MDN's [`setMonth`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/setMonth) notes that on 31 January 2016, setting the month to February "will return 2nd March 2016". Python's `timedelta` has no months, so generated code writes `timedelta(days=30)`.

**Predict:** Java: `LocalDate.of(2026, 1, 31).plusMonths(1).plusMonths(1)` and `LocalDate.of(2026, 1, 31).plusMonths(2)`. Are they the same date?

*Answer:* No. The first clamps to 28 February and then adds a month to *that*, giving 28 March; the second goes straight to 31 March. Month arithmetic is not associative, so a billing loop that adds one month to the previous due date drifts to the 28th forever, while one that adds n months to the start date does not.

```
$ java Months.java          (OpenJDK 27)
2026-02-28
2026-03-28
2026-03-31
```

```
// JavaScript, Node 22
const d = new Date(Date.UTC(2026, 0, 31));
d.setUTCMonth(d.getUTCMonth() + 1);
console.log(d.toISOString().slice(0, 10));
// 2026-03-03

# Python 3.15
print(date(2026, 1, 31) + timedelta(days=30))     # "one month later"
# 2026-03-02
```
*Three languages, three answers to "31 January plus one month": 28 February (Java), 3 March (JavaScript), 2 March (Python with 30 days).*

**Epoch units.** A Unix timestamp counts from 1970-01-01 UTC, but in different units: Python's `time.time()` and most Unix APIs use seconds, while JavaScript's `Date` and Java's `System.currentTimeMillis()` use milliseconds. A value passed across that boundary is off by a factor of 1000, and both readings look like valid dates.

```
const expiresAt = 1798675200;      // from a Python service: 2026-12-31 in seconds
console.log(new Date(expiresAt).toISOString());
console.log(new Date(expiresAt * 1000).toISOString());
console.log(Date.now() > expiresAt);

// Node 22 output:
// 1970-01-21T19:37:55.200Z
// 2026-12-31T00:00:00.000Z
// true
```
*Read as milliseconds, the expiry is 21 January 1970. Date.now() is about 1000 times larger than any seconds value, so every token looks expired.*

> **key:** Put the unit in the name (`expires_at_s`, `timeout_ms`) and range-check timestamps at the boundary. For calendar code, test 28 and 29 February, 30 and 31 of each month length, and 27 December to 4 January in a US locale. In Java, `YYYY` and `DD` in a pattern are almost always a bug; in Python, `%G` and `%M`.

**Quiz:** `new Date(1798675200)` in JavaScript, where the number came from Python's `time.time()` on 31 December 2026. Which year does the Date show?
A. 2026
B. 56970
C. 1970
D. It throws a RangeError

*Answer:* C. 1970. JavaScript reads the number as milliseconds, so 1,798,675,200 ms is about 20.8 days after the epoch: 21 January 1970. Multiply seconds by 1000, and name fields with their unit so the mismatch is visible in review.

## Lesson 13: Text is not an array of characters

"Truncate the display name to fit" is a one-liner in every language, and each one-liner counts something different. Here is a name typed on a phone that sends the accent as a separate combining mark, followed by a family name that uses a character outside Unicode's basic plane.

```
const name = "Rene\u0301e \u{20BB7}田";       // Renée 𠮷田
console.log(name.length, [...name].length);
const g = [...new Intl.Segmenter("en", { granularity: "grapheme" }).segment(name)];
console.log(g.length);
console.log(JSON.stringify(name.slice(0, 4)), JSON.stringify(name.slice(0, 8)));
try { encodeURIComponent(name.slice(0, 8)); } catch (e) { console.log(e.constructor.name + ": " + e.message); }
console.log(g.slice(0, 4).map((s) => s.segment).join(""));

// Node 22 output:
// 10 9
// 8
// "Rene" "Renée \ud842"
// URIError: URI malformed
// René
```
*Three different lengths for one name. slice(0, 4) drops the accent; slice(0, 8) cuts a character in half.*

Three units are in play. A **code point** is one Unicode number, such as U+0065 (e) or U+0301 (combining acute accent). A JavaScript string is a sequence of UTF-16 **code units**: [`length`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length) counts those, and code points above U+FFFF take two of them, a *surrogate pair*. A **grapheme cluster** is what a reader sees as one character; `e` followed by U+0301 is one grapheme made of two code points. [`Intl.Segmenter`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter) splits by graphemes, as does Python 3.15's new [`unicodedata.iter_graphemes`](https://docs.python.org/3/library/unicodedata.html#unicodedata.iter_graphemes).

`[...name]` iterates by code points, which avoids broken surrogates but still splits the accent from its letter.

**Animation: The same name as UTF-16 code units**
1. Ten code units. The accent is its own unit after the e, and the character U+20BB7 is a pair: high surrogate D842, low surrogate DFB7.
2. slice(0, 4) keeps units 0 to 3 and cuts between the e and its accent. The result "Rene" is a different, valid-looking name.
3. slice(0, 8) cuts between the two halves of the pair. The string now ends in a lone surrogate, which is not valid Unicode text.
4. encodeURIComponent, UTF-8 encoders and many databases reject or replace a lone surrogate. Cutting at grapheme boundaries gives René and never splits either kind of sequence.

```
import unicodedata
name = "Rene\u0301e \U00020BB7田"
print(len(name), len(name.encode("utf-8")), len(name.encode("utf-16-le")) // 2)
print(repr(name[:4]))
g = [str(s) for s in unicodedata.iter_graphemes(name)]   # new in Python 3.15
print(len(g), "".join(g[:4]))
print("".split(","), len("".split(",")))
print("a  b".split(" "), "a  b".split())

# Python 3.15 output:
# 9 15 10
# 'Rene'
# 8 René
# [''] 1
# ['a', '', 'b'] ['a', 'b']
```
*Python counts code points: 9 characters, 15 UTF-8 bytes, 10 UTF-16 units. unicodedata.iter_graphemes, added in Python 3.15, segments by grapheme clusters (UAX #29); earlier versions need a third-party library.*

The last two lines show a quieter cross-language trap. Splitting an empty string with an explicit separator returns a list with one empty string, in Python (the [str.split docs](https://docs.python.org/3/library/stdtypes.html#str.split): "Splitting an empty string with a specified separator returns ['']") and in JavaScript alike. So `len(tags.split(","))` reports one tag for an empty field. And `split(" ")` keeps empty strings between repeated spaces, while `split()` with no argument splits on runs of whitespace.

Length limits are the review question. A database column limited to 20 characters may count code points, bytes or UTF-16 units depending on the engine, and a UI limit may count graphemes. Code that validates in one unit and stores in another rejects or truncates valid names. Normalisation (é as one code point versus two) and case folding are taught in *Encodings, parsers and Unicode attacks*.

> **tip:** When a diff measures, slices or limits a string, ask which unit it counts (bytes, UTF-16 units, code points or graphemes), which unit the other side counts, and test with an accented name typed with a combining mark and a character above U+FFFF. Regex, locale and encoding defaults are in lesson 14.

**Quiz:** A generated function counts comma-separated tags with `len(field.split(","))` in Python. For an empty field it returns:
A. 0
B. 1
C. It raises ValueError
D. None

*Answer:* B. 1. "".split(",") is [''], a list with one empty string, so the count is 1. Filter empties (`[t for t in field.split(",") if t]`) or check for an empty field first. JavaScript's "".split(",") also returns [""].

## Lesson 14: Regular expressions and string APIs that match the wrong thing

Validation code is full of regular expressions, and generated validation code usually has the right pattern inside the wrong function. A small example: "accept the quantity only if it is a number".

```
import re

def parse_qty(s):
    if re.match(r"[0-9]+", s):           # "is it a number?"
        return int(s)
    raise ValueError(f"bad quantity {s!r}")

for s in ["12", "12abc", "12\n"]:
    try:
        print(repr(s), "->", parse_qty(s))
    except ValueError as e:
        print(repr(s), "->", e)

# Python 3.15 output:
# '12' -> 12
# '12abc' -> invalid literal for int() with base 10: '12abc'
# '12\n' -> 12
```
*The validator accepts both bad inputs. int() happens to reject one of them later and happens to accept the other.*

`re.match` checks for a match only at the **beginning** of the string; it does not require the pattern to cover the whole string. `[0-9]+` matches the `12` at the start of `12abc` and succeeds. The [re documentation](https://docs.python.org/3/library/re.html) has the function that checks the whole string, `re.fullmatch`, added in Python 3.4. The confusion is common enough that Python 3.15 added `re.prefixmatch()` and soft-deprecated `re.match()`; [What's New in 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) says the new names are "intended to be used to alleviate confusion around what match means".

A generated fix often adds anchors, `^[0-9]+$`, and that is still wrong in Python, because of what `$` means.

**Animation: Where $ may match in admin plus a newline**
1. A user name with a trailing newline, as it might arrive from a form or a line read from a file. Six characters; NL is the newline.
2. ^[a-z]+ consumes a, d, m, i, n. Matching now stands at position 5, just before the newline.
3. Python's `$` matches at the end of the string or just before a newline at the end. Position 5 qualifies, so `^[a-z]+$` accepts the name with its newline.
4. fullmatch, or the end-of-string anchor added in Python 3.14, demands position 6. The newline is not in [a-z], so both reject it.

```
print(bool(re.match(r"^[a-z]+$", "admin\n")), bool(re.fullmatch(r"[a-z]+", "admin\n")))
print(bool(re.match(r"[a-z]+\z", "admin\n")), hasattr(re, "prefixmatch"))

s = "\u0661\u0662"                       # Arabic-Indic digits one, two
print(bool(re.fullmatch(r"\d+", s)), int(s), bool(re.fullmatch(r"\d+", s, re.ASCII)))
print(bool(re.fullmatch(r"[A-z]+", "a_b^")), bool(re.fullmatch(r"[A-Za-z]+", "a_b^")))

# Python 3.15 output:
# True False
# False True
# True 12 False
# True False
```
*Line by line: $ before a final newline, the new end anchor, Unicode digits accepted by `\d` and by int(), and the punctuation inside A-z.*

The docs explain each line. `$` "Matches the end of the string or just before the newline at the end of the string"; the escape `\z` "Matches only at the end of the string" (new in 3.14, with the older `\Z` as a synonym). For str patterns, `\d` "Matches any Unicode decimal digit", which includes Arabic-Indic, Devanagari and many other digit sets, and `int()` accepts them too; pass `re.ASCII` or write `[0-9]` when you mean ASCII. A range like `A-z` runs through the code points between `Z` and `a`, which are six punctuation characters including `_` and `^`.

JavaScript differs on two of these: its `\d` is ASCII-only and its `$` does not match before a trailing newline (Node 22 prints `false` for both tests). That is why a pattern copied between languages changes meaning.

**Predict:** A generated helper is `const ADMIN = /admin/g; const isAdmin = (name) => ADMIN.test(name);`. What do three calls `isAdmin("admin")` in a row return?

*Answer:* `true`, `false`, `true`. With the `g` (global) flag, a RegExp object remembers where the last match ended in its `lastIndex` property, and `test()` starts searching from there. After the first match `lastIndex` is 5, so the second search starts past the end of `"admin"`, fails and resets `lastIndex` to 0. MDN's [RegExp.test page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test) warns that this happens "even when testing a different string". A shared global regex makes a permission check flip on every call.

```
$ node re.mjs        (Node 22)
true false true 5
```

```
console.log("2026-12-31".replace("-", "/"), "2026-12-31".replaceAll("-", "/"));
// 2026/12-31 2026/12/31

// Java 27
"10.0.0.1".split(".")                 // []   (length 0)
"10.0.0.1".split("\\.")               // [10, 0, 0, 1]
"a,b,,".split(",")                    // [a, b]
"a,b,,".split(",", -1)                // [a, b, , ]

Locale.setDefault(Locale.forLanguageTag("tr-TR"));
"TITLE".toLowerCase()                 // tıtle   (equals("title"): false)
"TITLE".toLowerCase(Locale.ROOT)      // title
String.format("%.2f", 3.5)            // 3,50    (Turkish default locale)
String.format(Locale.ROOT, "%.2f", 3.5)   // 3.50
```
*Outputs from Node 22 and java Split.java on OpenJDK 27, shown as comments. Each first line is the version that looks right.*

MDN's [`String.prototype.replace`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace): "If pattern is a string, only the first occurrence will be replaced." `replaceAll` arrived in ES2021. Java's [`String.split`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/String.html) takes a *regular expression*, so `"."` matches every character and every piece is empty; and "Trailing empty strings are therefore not included in the resulting array", so a CSV row with empty last columns loses them. Error Prone's [StringSplitter](https://errorprone.info/bugpattern/StringSplitter) flags `split(String)`.

The same Javadoc warns that `toLowerCase()` uses the default locale and gives the Turkish example, `"TITLE".toLowerCase()` returning a dotless ı; use `Locale.ROOT` for identifiers and protocol text ([StringCaseLocaleUsage](https://errorprone.info/bugpattern/StringCaseLocaleUsage) catches it). Number formatting follows the locale too, so a generated CSV writer emits `3,50`.

Two defaults changed under existing code. Java made UTF-8 the default charset in JDK 18 ([JEP 400](https://openjdk.org/jeps/400)). Python 3.15 turned on UTF-8 mode by default ([PEP 686](https://peps.python.org/pep-0686/)), so `open(path)` without `encoding=` now reads UTF-8 everywhere, where earlier versions on Windows used the locale's code page; `PYTHONUTF8=0` restores the old behaviour. Code that omits the encoding behaves differently across versions; Ruff's [unspecified-encoding](https://docs.astral.sh/ruff/rules/unspecified-encoding/) rule asks for it explicitly.

APIs also tighten. Passing `count` to `re.sub` positionally is deprecated since 3.13 and warns (`DeprecationWarning: 'count' is passed as positional argument`); write `count=1`. Regex *performance* bugs (catastrophic backtracking, ReDoS) are taught in *Secure code review*; a quadratic regex outage appears in lesson 20.

> **warn:** For every regex in a diff: is it `match`, `search` or `fullmatch`; what does `$` do in this language; should `\d` and `\w` be ASCII-only; is a range like `A-z` intended; does a JavaScript regex with `g` live outside the function? For string APIs: does `replace` replace all, does `split` take a regex, and which locale and encoding are implied?

**Quiz:** Which Python check accepts `"42"` and rejects `"42\n"`, `"42abc"` and the Arabic-Indic digits `"٤٢"`?
A. `re.match(r"\d+", s)`
B. `re.match(r"^\d+$", s)`
C. `s.isdigit()`
D. `re.fullmatch(r"[0-9]+", s)`

*Answer:* D. `re.fullmatch(r"[0-9]+", s)`. fullmatch requires the whole string, so the newline and the letters fail, and [0-9] lists only ASCII digits. Option A accepts all three bad inputs: it matches a prefix, and `\d` includes Unicode digits. Option B accepts the trailing newline and the Arabic-Indic digits. isdigit() is true for Unicode digits too.

## Lesson 15: Mutation, aliasing and ordering in collections

A request like "remove inactive users from the list" often comes back as a loop that removes items from the list it is looping over. It looks like a direct translation of the sentence.

```
def drop_inactive(users):
    for u in users:
        if not u["active"]:
            users.remove(u)
    return users

users = [{"id": 1, "active": False}, {"id": 2, "active": False},
         {"id": 3, "active": True}, {"id": 4, "active": False}]
print([u["id"] for u in drop_inactive(users)])

# Python 3.15 output:
# [2, 3]
```
*User 2 is inactive and survives. No error is raised.*

**Animation: The loop index moves on while the list shifts left**
1. A for loop over a list walks an index: 0, 1, 2, ... and stops when the index reaches the current length.
2. Index 0 is user 1, inactive: remove it. Everything after shifts one place left, so user 2 is now at index 0.
3. The loop moves to index 1, which is now user 3. User 2 at index 0 is never examined.
4. Index 2 is user 4, inactive: removed. The next index, 3, is past the end of the two-item list, so the loop stops with [2, 3].

The [Python tutorial](https://docs.python.org/3/tutorial/controlflow.html#for-statements) warns that "code that modifies a collection while iterating over that same collection can be tricky to get right" and recommends looping over a copy or building a new collection. The fix is one line: `[u for u in users if u["active"]]`. Dictionaries and sets are stricter: changing their size during iteration raises `RuntimeError: dictionary changed size during iteration`, which is at least loud. Java's `ArrayList` iterator throws `ConcurrentModificationException`; *Java and JVM pitfalls* covers why that is only best-effort.

The second family is **aliasing**: two names for one object, so a change through one is visible through the other.

```
grid = [[0] * 3] * 3
grid[0][0] = 1
print(grid)
grid = [[0] * 3 for _ in range(3)]
grid[0][0] = 1
print(grid)

# Python 3.15 output:
# [[1, 0, 0], [1, 0, 0], [1, 0, 0]]
# [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```
*[row] * 3 repeats a reference to one row object three times.*

```
const defaults = { theme: "dark", limits: { upload: 10 } };
const mine = { ...defaults };
mine.limits.upload = 500;
console.log(defaults.limits.upload);
const safe = structuredClone(defaults);
safe.limits.upload = 1;
console.log(defaults.limits.upload, safe.limits.upload);

// Node 22 output:
// 500
// 500 1
```
*Spread copies one level. The nested limits object is shared, so one user's change rewrote the defaults for everyone.*

The Python docs for sequence repetition say items "are not copied; they are referenced multiple times", and MDN says [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) "effectively goes one level deep". The general rule is that a *shallow copy* duplicates the container and shares its contents. `structuredClone` (JavaScript) and `copy.deepcopy` (Python) copy the whole tree, at a cost.

The third family is **ordering assumptions**. JavaScript's [`Array.prototype.sort`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) with no comparator converts elements to strings and compares UTF-16 code units, so numbers sort as text.

```
$ node -e 'const s = [10, 9, 1, 100, 25]; console.log([...s].sort(), [...s].sort((a, b) => a - b))'
[ 1, 10, 100, 25, 9 ] [ 1, 9, 10, 25, 100 ]
```
*sort() also sorts in place and returns the same array, another aliasing trap when the caller still needs the original order.*

Other ordering assumptions to question: that a set iterates in insertion order (Python sets do not promise any order; dicts do, since 3.7), that a Go map iterates in a stable order (the [Go spec](https://go.dev/ref/spec#For_range) says the order "is not specified and is not guaranteed to be the same from one iteration to the next"), and that a SQL query without `ORDER BY` returns rows in insertion order (it does not; *SQL pitfalls* shows it). Comparators that look right and break the sort contract, and keys that are compared by reference, are in lesson 16.

> **warn:** Flag any loop that adds to or removes from the collection it iterates, any `* n` on a list of lists, any spread or `.copy()` of nested data that is then mutated, any `sort()` without a comparator in JavaScript, and any code whose output depends on set or map iteration order.

**Quiz:** Which version of drop_inactive is correct and leaves the caller's list untouched?
A. `for u in users[:]: if not u["active"]: users.remove(u)`
B. `return [u for u in users if u["active"]]`
C. `for i in range(len(users)): if not users[i]["active"]: del users[i]`
D. `users.sort(key=lambda u: u["active"]); return users`

*Answer:* B. `return [u for u in users if u["active"]]`. The comprehension builds a new list and does not mutate the argument. Option A is correct but still mutates the caller's list. Option C skips items the same way and then raises IndexError as the list shrinks. Option D reorders and removes nothing.

## Lesson 16: Equality, identity, hashing and comparators

Sorting, deduplicating and looking things up all rest on two questions the language answers for you: *are these two values equal*, and *which one comes first*. Generated code tends to answer them with the expression that reads right in English. The previous lesson showed JavaScript's default sort comparing numbers as strings. The usual fix that comes back is a comparator, and here is a common one.

```
const prices = [30, 10, 40, 10, 50, 90, 20, 60];
console.log(prices.slice().sort((a, b) => a > b).join(" "));
console.log(prices.slice().sort((a, b) => (a > b ? 1 : 0)).join(" "));
console.log(prices.slice().sort((a, b) => a - b).join(" "));

// Node 22 output:
// 30 10 40 10 50 90 20 60
// 30 10 40 10 50 90 20 60
// 10 10 20 30 40 50 60 90

$ npx -p typescript@5 tsc --strict --noEmit sort.ts       (TypeScript 5.9.3)
sort.ts(2,13): error TS2345: Argument of type '(a: number, b: number) => boolean' is not assignable to parameter of type '(a: number, b: number) => number'.
  Type 'boolean' is not assignable to type 'number'.
```
*The comparator that returns a boolean leaves the array exactly as it was, with no error. TypeScript rejects it; plain JavaScript cannot.*

A comparator must return a **negative** number when `a` comes first, **positive** when `b` comes first and **zero** when they tie, consistently. `a > b` returns `true` or `false`, which convert to 1 and 0, so it never says "a comes first". MDN's [Array.sort page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) uses `(a, b) => (a > b ? 1 : 0)` as its example of a comparator that "is not well-formed, because it does not satisfy anti-symmetry", and notes that the result differs across engines: V8 (Node, Chrome) and JavaScriptCore do not sort the array at all, while SpiderMonkey (Firefox) happens to sort it. So the bug can pass a test in one browser and fail in another.

**Animation: Two comparators on the same eight prices**
1. Eight prices. A correct ascending sort would start 10 10 20.
2. With (a, b) => a > b, V8 is told 0 (tie) whenever a is smaller. Ties keep their order in a stable sort, so in Node 22 nothing moves.
3. With (a, b) => a - b the sign carries the order: negative, zero or positive. The array comes out sorted.
4. Subtraction is safe here only because JavaScript numbers are doubles and these are small finite values. In a 32-bit int, a - b can overflow and flip the sign, as the Java run below shows.

```
List<Integer> v = new ArrayList<>(List.of(Integer.MIN_VALUE, 1, Integer.MAX_VALUE, -5));
v.sort((m, n) -> m - n);
System.out.println(v);
v.sort(Integer::compare);
System.out.println(v);

$ java Cmp.java         (OpenJDK 27)
[1, 2147483647, -2147483648, -5]
[-2147483648, -5, 1, 2147483647]
```
*1 - MIN_VALUE overflows to a negative number, so the comparator claims 1 comes before MIN_VALUE. Integer.compare never subtracts.*

The subtraction comparator is the integer overflow of lesson 10 in a new place. `Integer.compare(a, b)`, `Comparator.comparingInt` and `Long.compare` are the fixes; *Java and JVM pitfalls* covers the full comparator contract.

The second question, equality, is where collections surprise people. A JavaScript `Set` or `Map` decides whether two keys are the same with the SameValueZero algorithm ([MDN equality comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)). For primitives that compares values; for objects and arrays it compares **references**: two arrays with the same contents are two different keys.

**Predict:** A generated dedupe step builds `new Set(orders.map((o) => [o.customer, o.day]))` for two orders with the same customer and day. What is the size of the set?

*Answer:* 2. Each `[o.customer, o.day]` creates a new array object, and a Set compares objects by identity, so nothing is ever a duplicate. The dedupe silently does nothing. A string key works: `JSON.stringify([o.customer, o.day])` gives size 1. The same applies to `Map` keys: `cache.set({ id: 1 }, "x")` followed by `cache.get({ id: 1 })` returns `undefined`.

```
const seen = new Set(orders.map((o) => [o.customer, o.day]));
console.log(seen.size);
const seenKeys = new Set(orders.map((o) => JSON.stringify([o.customer, o.day])));
console.log(seenKeys.size);
const cache = new Map();
cache.set({ id: 1 }, "x");
console.log(cache.get({ id: 1 }));
console.log([NaN].includes(NaN), [NaN].indexOf(NaN));

// Node 22 output (two identical orders):
// 2
// 1
// undefined
// true -1
```
*includes uses SameValueZero, where NaN equals NaN; indexOf uses ===, where it does not. Two membership tests on one array disagree.*

Python and Java tie equality to **hashing**: a hash table first finds a bucket by `hash(key)` and only then compares with `==`, so equal objects must have equal hashes. Python enforces half of this. The [data model](https://docs.python.org/3/reference/datamodel.html#object.__hash__) says: "A class that overrides `__eq__()` and does not define `__hash__()` will have its `__hash__()` implicitly set to None", so instances cannot go in a set at all. A frozen dataclass generates both. Java does not enforce it: a class that overrides `equals` but not `hashCode` compiles and makes `HashMap` lookups miss.

Mutable keys break the same contract later. The [`Map` Javadoc](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Map.html) warns that "great care must be exercised if mutable objects are used as map keys": change a field that `equals` uses and the entry becomes unreachable.

```
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)

print(Point(1, 2) == Point(1, 2))
print(len({Point(1, 2), Point(1, 2)}))
# True
# TypeError: cannot use 'Point' as a set element (unhashable type: 'Point')

@dataclass(frozen=True)
class FPoint:
    x: int
    y: int
print(len({FPoint(1, 2), FPoint(1, 2)}))
# 1

Integer a = 127, b = 127, c = 128, d = 128;         // Java 27
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
// true false true
```
*Python 3.15 and OpenJDK 27. In Java, == on boxed Integers compares references; it happens to work for small values only.*

The last line is **boxed identity**. `Integer` is an object, and `==` on objects compares references. The [Java Language Specification, 5.1.7](https://docs.oracle.com/javase/specs/jls/se27/html/jls-5.html#jls-5.1.7) guarantees that boxing an integer "in the range -128 to 127 inclusive" yields the same object each time, so `==` works in every test with small ids and fails at 128 with default settings. Use `equals` or compare unboxed `int` values. Python's `is` on numbers and strings is the same trap; *Python pitfalls from the inside* shows it.

> **warn:** Flag comparators that return a boolean or subtract fixed-width integers; arrays or objects used as Set or Map keys in JavaScript; `__eq__` without `__hash__` and `equals` without `hashCode`; mutable fields in keys; `==` on boxed numbers in Java and `is` on values in Python; and `indexOf` where NaN can occur.

**Quiz:** Which JavaScript comparator sorts numbers ascending correctly in every engine, for any finite numbers including very large ones?
A. `(a, b) => a > b`
B. `(a, b) => a < b ? -1 : a > b ? 1 : 0`
C. `(a, b) => (a > b ? 1 : 0)`
D. `(a, b) => String(a).localeCompare(String(b))`

*Answer:* B. `(a, b) => a < b ? -1 : a > b ? 1 : 0`. It returns negative, positive or zero and is anti-symmetric. Options A and C never return a negative value, so V8 leaves arrays unsorted. Option D is well-formed but compares the numbers as text, so 10 sorts before 9. `a - b` also works for finite JavaScript numbers; it is fixed-width integer languages where subtraction overflows.

## Lesson 17: Closures and late binding: capturing the variable, not the value

A **closure** is a function that uses variables from the scope where it was created. The trap is in one word: it captures the *variable*, not the value the variable had at that moment. If the variable changes later, the closure sees the change. A pointer to a variable behaves the same way. Loops change a variable on every iteration, so a loop that creates functions or takes addresses is where this bites.

Here is the smallest form of a real incident, in Go.

```
type Authz struct{ Domain string }

func main() {
	authzs := []Authz{{"a.example"}, {"b.example"}, {"c.example"}}
	var toCheck []*Authz
	for _, az := range authzs {
		toCheck = append(toCheck, &az)
	}
	for _, p := range toCheck {
		fmt.Print(p.Domain, " ")
	}
	fmt.Println()
}

# go.mod says "go 1.21"; Go 1.24.2 toolchain
$ go run .
c.example c.example c.example
$ go vet .
(no output)

# the same code, go.mod changed to "go 1.22"
$ go run .
a.example b.example c.example
```
*Identical source, identical compiler, different output. The language version in go.mod decides whether az is one variable or three.*

Before Go 1.22, `az` was one variable reused by every iteration, so all three pointers pointed at it and saw its last value. The [Go 1.22 release notes](https://go.dev/doc/go1.22): "Previously, the variables declared by a for loop were created once and updated by each iteration. In Go 1.22, each iteration of the loop creates new variables, to avoid accidental sharing bugs." The [loopvar blog post](https://go.dev/blog/loopvar-preview) gives the catch for review: the new semantics "only apply in packages contained in modules that declare go 1.22 or later in their go.mod files". The `go` line decides, not the toolchain.

This exact shape caused the Let's Encrypt CAA rechecking bug in 2020: "when a certificate request contained N domain names that needed CAA rechecking, Boulder would pick one domain name and check it N times" ([incident report](https://community.letsencrypt.org/t/2020-02-29-caa-rechecking-bug/114591)). The [loopvar post](https://go.dev/blog/loopvar-preview) cites it as a publicly documented production problem caused by this mistake.

**Animation: One loop variable or one per iteration**
1. go 1.21 semantics. Iteration 1 copies a.example into the single variable az and appends &az.
2. Iteration 2 overwrites the same variable with b.example and appends the same address again.
3. Iteration 3 writes c.example. All three slots hold one address, so all three read c.example: one domain checked three times.
4. go 1.22 semantics. Each iteration gets a fresh az, so each pointer keeps its own value. Same source code; only the go line in go.mod changed.

JavaScript and Python have the same rule for closures. A `var` in a JavaScript `for` loop is one function-scoped variable; `let` creates a new binding per iteration, which is why MDN's [closures page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) has a section called "Creating closures in loops: A common mistake". Python never creates a new variable per iteration. Its [programming FAQ](https://docs.python.org/3/faq/programming.html) explains lambdas defined in a loop: the loop variable "is not local to the lambdas, but is defined in the outer scope, and it is accessed when the lambda is called", not when it is defined.

**Predict:** A generated UI registers handlers in a loop:

```
handlers = {}
for name in ["save", "load", "quit"]:
    handlers[name] = lambda: print("clicked", name)
handlers["save"]()
```

What does clicking Save print?

*Answer:* `clicked quit`. Every lambda looks up `name` when it runs, and by then the loop has finished with `name` set to `"quit"`. The Save button quits. The fix binds the current value as a default argument, `lambda name=name: ...`, because defaults are evaluated when the function is defined; `functools.partial` does the same more explicitly.

```
# Python 3.15
print([f() for f in [lambda: i for i in range(3)]])
# [2, 2, 2]
allowed = {1, 2}
gen = (x for x in [1, 2, 3] if x in allowed)
allowed = {3}
print(list(gen))
# [3]

$ ruff check --select B023 handlers.py          (ruff 0.17.8)
B023 Function definition does not bind loop variable `name`

// Node 22
const buttons = ["save", "load", "quit"];
const handlers = [];
for (var i = 0; i < buttons.length; i++) {
  handlers.push(() => console.log("clicked", buttons[i], i));
}
handlers[0]();
// clicked undefined 3

$ npx eslint@9 --no-config-lookup --rule '{"no-loop-func": "error"}' handlers.mjs
  4:17  error  Function declared in a loop contains unsafe references to variable(s) 'i'  no-loop-func
```
*The generator expression reads allowed only when it runs, after the set was replaced. Ruff and ESLint both flag the loop closures; neither looks at the generator.*

The generator case is in [PEP 289](https://peps.python.org/pep-0289/): "Only the outermost for-expression is evaluated immediately, the other expressions are deferred until the generator is run." The filter `x in allowed` runs late and sees the new set. Python's mutable default argument (a default list created once and shared across calls) is the mirror image, evaluated too *early*; *Python pitfalls from the inside* covers it.

The tools: Ruff's [B023](https://docs.astral.sh/ruff/rules/function-uses-loop-variable/) and ESLint's [no-loop-func](https://eslint.org/docs/latest/rules/no-loop-func) flag closures over loop variables. Go's `go vet` has a [loopclosure](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/loopclosure) pass, but it only checks closures started by `go` or `defer`, and "reports references only in the last statement" of the loop body. Taking an address with `&az` is not a closure, so it said nothing. For Go, the review check is the `go` line in go.mod, plus any code copied from a newer module into an older one.

> **key:** A function or pointer created inside a loop sees the loop variable, not a snapshot. Ask what value it will read *when it runs*. In Go, check the `go` version in go.mod before trusting per-iteration semantics; in JavaScript, `let` not `var`; in Python, bind with a default argument or `functools.partial`.

**Quiz:** A Go module's go.mod says `go 1.21`. CI builds it with the Go 1.24 toolchain. Which loop variable semantics does `for _, v := range xs { ptrs = append(ptrs, &v) }` get?
A. Per-loop: one shared v, because the module declares go 1.21
B. Per-iteration, because the 1.24 compiler is used
C. It fails to compile under 1.24
D. Per-iteration only when built with -race

*Answer:* A. Per-loop: one shared v, because the module declares go 1.21. The Go team made the change per module: the new semantics apply only to packages in modules whose go.mod says go 1.22 or later. A run with toolchain 1.24.2 and go 1.21 printed c.example three times. Raising the go line changes the meaning of existing loops, which is the intended fix.

## Lesson 18: Shared state: check-then-act and lost updates

Concurrency bugs are not only about threads. Any code that reads a value, waits, and then writes based on what it read can be interleaved with another copy of itself. JavaScript runs one piece of code at a time on its event loop, yet this generated withdraw function loses money with no threads at all.

```
const db = { balance: 100 };
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
async function getBalance() { await sleep(5); return db.balance; }
async function setBalance(v) { await sleep(5); db.balance = v; }

async function withdraw(amount) {
  const balance = await getBalance();
  if (balance < amount) throw new Error("insufficient funds");
  await setBalance(balance - amount);
}

const results = await Promise.allSettled([withdraw(80), withdraw(80)]);
console.log(results.map((r) => r.status), "balance =", db.balance);

// Node 22 output:
// [ 'fulfilled', 'fulfilled' ] balance = 20
```
*Two withdrawals of 80 from a balance of 100 both succeed, and the balance shows 20. 160 was paid out; the balance records only 80.*

**Predict:** Where exactly can the second withdraw run in between the first one's read and write?

*Answer:* At every `await`. An `async` function runs synchronously until its first `await`, then returns control to the event loop, which runs whatever else is ready: here, the second `withdraw`. Both calls read 100 before either writes, both pass the check, and both write 20. This is a **check-then-act** race (also called time-of-check to time-of-use, TOCTOU) and a **lost update**: the second write overwrites the first instead of building on it. Single-threaded means no two lines run at the same instant; it does not mean a multi-step operation is atomic.

**Animation: Two withdrawals interleaved at await**
1. Call #1 reads the balance and suspends at the await.
2. While #1 waits, the event loop runs #2, which reads the same 100.
3. #1 checks 100 >= 80 and writes 100 - 80.
4. #2 checks its stale 100 >= 80 and also writes 20. Both succeed; one withdrawal vanished from the ledger.
5. Fixed: the read, check and write happen as one step (a lock here; a conditional UPDATE in a database). #2 sees 20 and is rejected.

The fix is to make check and update one indivisible step. In a database that is a single statement such as `UPDATE accounts SET balance = balance - 80 WHERE id = 1 AND balance >= 80` and checking the row count, or a transaction with the right isolation level; *Race conditions and business logic flaws* teaches those patterns, and *SQL pitfalls* shows the lost update under default isolation. Inside one process it is a lock or a queue that serialises the operation. Running the demo with a promise-chain lock prints `[ 'fulfilled', 'rejected' ] balance = 20`.

With real threads the same shape appears at a smaller scale: `count += 1` is a read, an add and a write.

```
type Stats struct{ hits int }

func main() {
	var s Stats
	var wg sync.WaitGroup
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			s.hits++ // read, add, write: three steps
		}()
	}
	wg.Wait()
	fmt.Println("hits:", s.hits)
}

$ go run main.go        (three runs, Go 1.24, GOMAXPROCS=2)
hits: 996
hits: 996
hits: 989
$ go run -race main.go
==================
WARNING: DATA RACE
Read at 0x00c00000e138 by goroutine 6:
  main.main.func1()
      .../main.go:19 +0x74
Previous write at 0x00c00000e138 by goroutine 8:
  main.main.func1()
      .../main.go:19 +0x84
...
hits: 996
Found 2 data race(s)
exit status 66
```
*Plain runs usually print a wrong number that changes from run to run (an occasional run prints 1000). The race detector names the line and exits with status 66.*

The [Go race detector](https://go.dev/doc/articles/race_detector) instruments memory accesses at run time and reports two goroutines touching the same address without synchronisation, at least one of them writing; its exit code defaults to 66. It only finds races that actually happen during the run, so it needs tests that exercise the concurrent paths. The fix here is `sync/atomic` (`atomic.Int64`) or a mutex around the increment.

For review, the lesson is to find every shared mutable value and ask what protects it. Language specifics live elsewhere: *Go pitfalls* (unsynchronised maps, the memory model), *Python pitfalls from the inside* (what the GIL does and does not make atomic, and the free-threaded build that is officially supported since Python 3.14), *Java and JVM pitfalls* (visibility without happens-before), and *Concurrency testing with loom, shuttle, Miri and ThreadSanitizer* for finding these bugs systematically.

> **key:** A value read before an await, a lock release, a network call or a database round trip may be stale by the time it is used. Any read, decide, write sequence on shared state needs to be one atomic step: a lock, an atomic operation, or a single conditional statement in the database.

**Quiz:** A generated Python asyncio handler does `if key not in cache: cache[key] = await fetch(key)`. Two requests for the same key arrive together. What happens?
A. fetch runs twice for the same key, because both requests pass the check before either stores a result
B. The second request waits automatically for the first fetch
C. Python raises RuntimeError for concurrent dict access
D. Nothing, because asyncio is single-threaded

*Answer:* A. fetch runs twice for the same key, because both requests pass the check before either stores a result. The check runs, then the handler suspends at await fetch(key). The second request runs the same check, still finds no key, and starts its own fetch. Usually that wastes work; if fetch has side effects or the cache guards an expensive call, it causes a stampede. Store a future or task in the cache before awaiting, or use a per-key asyncio.Lock.

## Lesson 19: Missing timeouts, leaked resources and unsafe retries

Generated network code usually handles the two outcomes it can imagine: success and an error response. The third outcome, no response at all, is the one that takes systems down. Here is a health check written with Python's standard library, pointed at a server that accepts the connection and never answers.

```
import socket, threading, time, urllib.request
# ... a local server that accepts connections and never replies is listening on url ...
print("default socket timeout:", socket.getdefaulttimeout())

def no_timeout():
    urllib.request.urlopen(url)            # waits for the global default: forever

t = threading.Thread(target=no_timeout, daemon=True)
t.start(); t.join(3)
print("still waiting after 3 s:", t.is_alive())

start = time.monotonic()
try:
    urllib.request.urlopen(url, timeout=1.0)
except TimeoutError as e:
    print(f"TimeoutError after {time.monotonic() - start:.1f} s:", e)

# Python 3.15 output:
# default socket timeout: None
# still waiting after 3 s: True
# TimeoutError after 1.0 s: timed out
```
*Without a timeout the call has no upper bound. With one, the failure arrives in a second and can be handled.*

The [`urlopen` documentation](https://docs.python.org/3/library/urllib.request.html#urllib.request.urlopen) says that if `timeout` is not given, "the global default timeout setting will be used", and the socket module's global default is `None`, meaning block forever. Go has the same default in a different place: `http.Get` uses `http.DefaultClient`, which is `&Client{}`, and the [net/http documentation](https://pkg.go.dev/net/http#Client) says "A Timeout of zero means no timeout." Each hung call holds a thread, a goroutine or a connection, so under a slow dependency the pool drains and the whole service stops.

**Animation: One unresponsive dependency, with and without a timeout**
1. The server accepts the TCP connection and then sends nothing. Both clients send their request at t = 0.
2. At 1 s the client with a timeout gets TimeoutError and is free to fail fast, retry elsewhere or serve a fallback.
3. At 3 s the other client is still waiting, holding its thread and connection. In the real run it never returned.

**Retries** are the usual next addition, and they add their own bug. A timeout does not tell you whether the server did the work; it only tells you that the answer did not arrive. Retrying a request that charges a card, sends an email or inserts a row can do it twice. A retry is safe only when the operation is idempotent (doing it twice has the same effect as once) or carries an idempotency key the server deduplicates. Retries also need a cap, backoff with jitter and a total deadline, or a brief outage turns into a self-inflicted overload. All of this is taught in depth in *RPC in practice: deadlines, retries, hedging and idempotency keys*; in review it is enough to ask "is this safe to do twice?" for every retried call.

**Resources** are the third item: files, sockets, database connections, locks and temporary files that are opened on the happy path and not released on the error path. In Python a `with` block, in Java try-with-resources, in Go `defer f.Close()` right after the error check, in JavaScript `try`/`finally`.

```
def first_line(path):
    f = open(path)
    line = f.readline()
    if not line.strip():
        raise ValueError("empty file")     # f is never closed on this path
    f.close()
    return line

# called on an empty file, inside try/except ValueError:
$ python3 leak.py
ValueError: empty file
$ python3 -X dev leak.py
leak.py:13: ResourceWarning: unclosed file <_io.TextIOWrapper name='empty.txt' mode='r' encoding='utf-8'>
  print("ValueError:", e)
ResourceWarning: Enable tracemalloc to get the object allocation traceback
ValueError: empty file

def first_line_fixed(path):
    with open(path) as f:                    # closed on every path, including raise
        line = f.readline()
    if not line.strip():
        raise ValueError("empty file")
    return line
```
*The early raise skips close(). CPython closes the file later when the object is collected, so a normal run shows nothing; development mode reports the ResourceWarning.*

> **warn:** For every call that leaves the process (HTTP, database, queue, subprocess, DNS) ask: what is its timeout, what happens when it fires, is a retry safe to repeat, and is every opened resource released on the error path too? How many such calls run at once, and what happens to the others when one fails, is in lesson 20.

**Quiz:** A generated payment client retries `POST /charges` up to 3 times on any timeout. What is the main risk?
A. The client may wait too long in total
B. Timeouts are always caused by the client, so retries never help
C. Retries violate HTTP
D. A charge whose response was lost is made again, so the customer can be billed up to four times

*Answer:* D. A charge whose response was lost is made again, so the customer can be billed up to four times. A timeout means the reply was not seen, not that the charge failed. Each retry can create a new charge. The fix is an idempotency key the server deduplicates (and a total deadline with backoff). Long total waits are a real but secondary problem.

## Lesson 20: Correct but slow: quadratic loops, unbounded fan-out, endless caches

Some generated code is correct on every input and still a bug, because its cost grows faster than its input. Tests use ten items, so they pass in milliseconds; production has forty thousand. The most common shape is a membership test against a list inside a loop. A tiny example, "deduplicate these ids, keeping the first occurrence", timed on growing inputs.

```
def dedupe(ids):
    seen, out = [], []
    for x in ids:
        if x not in seen:          # scans the whole list: O(n)
            seen.append(x)
            out.append(x)
    return out

def dedupe_fixed(ids):
    seen, out = set(), []
    for x in ids:
        if x not in seen:          # hash lookup: O(1) on average
            seen.add(x)
            out.append(x)
    return out

# time.perf_counter around each call, ids = list(range(n)), Python 3.15:
# n= 1,000  list:      5.1 ms   set:  0.08 ms
# n=10,000  list:    453.9 ms   set:  0.54 ms
# n=20,000  list:   1819.1 ms   set:  1.14 ms
# n=40,000  list:   7424.8 ms   set:  1.78 ms
```
*Measured under heavy background load, so absolute times are inflated. The ratios are the point: 4x the input, 16x the time for the list.*

The [Python time complexity page](https://docs.python.org/3.15/library/time-complexity.html) gives the costs: `x in list` is O(n), so a loop that does it n times is O(n²) (quadratic: double the input, four times the work). `x in set` is O(1) on average, because a set finds the bucket by hash; the same page notes the worst case is O(n) when every key collides. Two more list operations hide the same cost: `insert(0, x)` and `pop(0)` shift every element (use `collections.deque`), and building a string with `+=` in a loop: "building a string by concatenating many pieces in a loop is quadratic in the total length" (use `"".join`).

**Animation: Measured time for dedupe as n grows**
1. The four measured list timings, with a parabola fitted through the last one. It passes within 3 percent of the 10,000 and 20,000 points: this is quadratic growth.
2. The set version on the same axes is a line along the bottom: 1.8 ms at 40,000. At this scale it is indistinguishable from zero.
3. A unit test with n = 1,000 sees 5 ms and passes. Move the slider to your production size: at 40,000 a request spends 7 seconds in one loop.

**Predict:** The list version took 454 ms for 10,000 ids. Without looking above: roughly how long for 40,000, and why?

*Answer:* About 16 times longer, around 7 seconds (measured: 7.4 s). Each of the n iterations scans a list that grows to n, so the work is about n²/2 comparisons. Four times the input gives sixteen times the work. The set version grew from 0.54 ms to 1.78 ms, about linearly.

JavaScript's version is the `reduce` that builds an object with spread: `rows.reduce((acc, r) => ({ ...acc, [r.id]: r.v }), {})`. It reads as clean functional code, but each step copies every key built so far, so n steps copy about n²/2 keys. Two runs on the same busy machine with Node 22 gave 142 ms and 310 ms at 1,000 rows, and 8.0 s and 19.1 s at 10,000 rows. A plain loop that assigns `byId[r.id] = r.v` took under 1.1 ms in every run.

Real outages have this shape. Stack Overflow's [postmortem of 20 July 2016](https://stackstatus.tumblr.com/post/147710624694/outage-postmortem-july-20-2016) describes a 34-minute outage from a regex that trimmed whitespace: on a post with about 20,000 spaces it did 199,990,000 character checks, and the postmortem stresses it was "O(n²), not exponential". On the generator side, the EffiBench study ([arXiv 2402.02037](https://arxiv.org/abs/2402.02037)) measured GPT-4-generated solutions at 3.12 times the execution time of human canonical solutions on average, 13.89 times in the worst case.

**Unbounded fan-out.** `await Promise.all(ids.map(fetchOne))` starts every request at once: ten in the test, ten thousand in production, against a server with a connection limit. Bound it with a pool or batches. Its error handling is also easy to misread: MDN's [Promise.all page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) says "Rejecting the returned promise does not cancel the remaining operations". Python's [`asyncio.gather`](https://docs.python.org/3/library/asyncio-task.html) is the same: on the first exception, "Other awaitables in the aws sequence won't be cancelled and will continue to run". The same page warns that the event loop keeps only weak references to tasks, so a fire-and-forget `create_task` result "may get garbage collected at any time". *JavaScript and TypeScript pitfalls* and *Python pitfalls from the inside* go into both.

```
let finished = 0;
async function upload(i) {
  await sleep(i === 0 ? 5 : 50);
  if (i === 0) throw new Error("upload 0 failed");
  finished++;
}
try {
  await Promise.all([0, 1, 2, 3].map(upload));
} catch (e) {
  console.log("caught:", e.message, "| finished so far:", finished);
}
await sleep(100);
console.log("finished after the caller gave up:", finished);

// Node 22 output:
// caught: upload 0 failed | finished so far: 0
// finished after the caller gave up: 3
```
*The caller reports failure and moves on, while three uploads keep running and complete. A retry now duplicates them.*

**Caches that never forget.** Memoising is a common generated optimisation, and `@functools.cache` is unbounded by design ([functools docs](https://docs.python.org/3/library/functools.html#functools.lru_cache)). On a method it is worse: the cache is global to the class and holds `self` in every key, so instances are never freed. Ruff's [B019](https://docs.astral.sh/ruff/rules/cached-instance-method/) explains it: the decorators on methods "can lead to memory leaks, as the global cache will retain a reference to the instance".

```
class PriceService:
    def __init__(self, rates):
        self.rates = rates

    @functools.lru_cache(maxsize=None)
    def price(self, sku):
        return self.rates.get(sku, 0) * 1.2

svc = PriceService({"a": 10})
print(svc.price("a"))
ref = weakref.ref(svc)
del svc
gc.collect()
print("service still alive:", ref() is not None)

# Python 3.15 output:
# 12.0
# service still alive: True

$ ruff check --select B019 prices.py
B019 Use of `functools.lru_cache` or `functools.cache` on methods can lead to memory leaks
```
*Every PriceService ever created stays in memory with its rates table, and stale prices are served from the cache after the rates change.*

> **key:** For every loop, ask what n is in production and what each iteration costs; a membership test, `insert(0)`, a string `+=` or a spread inside a loop is O(n²). For every fan-out, ask how many run at once. For every cache, ask what bounds it and what evicts it. Then test at 10x and 100x the fixture size and time it; *Performance PRs: benchmark evidence and regression checks* shows how to make that a CI check.

**Quiz:** A generated importer checks each of 63,000 records against a list of already-seen keys before inserting. All unit tests pass in under a second. Which test would have caught the problem?
A. A test with a malformed record
B. A test with 100 percent line coverage
C. A test that mocks the list
D. A test that runs the importer on a production-sized input and asserts a time budget

*Answer:* D. A test that runs the importer on a production-sized input and asserts a time budget. The code is functionally correct, so tests of behaviour pass at any size. Only a run at realistic n shows the quadratic cost. A player's own analysis of GTA Online's slow loading (nee.lv, 2021) found this shape: each of about 63,000 items was checked against the entire array of earlier items before being stored.

## Lesson 21: Operator precedence and syntax that parses differently

Some bugs are not in the logic at all but in how the language groups the tokens. Generated code moves between languages fluently, and an expression that is correct in one can parse differently in another. Here is a permission check written the way you might write it in Python.

```
#include <stdio.h>
#define FLAG_ADMIN 0x4

int main(void) {
    unsigned perms = 0x1;                       /* admin bit NOT set */
    if (perms & FLAG_ADMIN == 0) puts("not admin"); else puts("admin (wrong)");
    return 0;
}

$ clang prec.c && ./a.out        (Apple clang 21, no extra flags)
prec.c:6:15: warning: & has lower precedence than ==; == will be evaluated first [-Wparentheses]
    6 |     if (perms & FLAG_ADMIN == 0) puts("not admin"); else puts("admin (wrong)");
      |               ^~~~~~~~~~~~~~~~~
(two notes suggesting where to put parentheses omitted)
1 warning generated.
admin (wrong)
```
*In C, == binds tighter than &. The test is perms & (4 == 0), which is always 0, so every user is reported as an admin.*

**Animation: One expression, two parse trees**
1. The text is the same: perms & FLAG_ADMIN == 0, with perms = 1 and FLAG_ADMIN = 4.
2. C and JavaScript put == above & in precedence, so FLAG_ADMIN == 0 is grouped first. 4 == 0 is false, which is 0.
3. Then perms & 0 is 0 for every perms value. The condition can never be true.
4. Python puts comparisons below bitwise operators, so the same text means (perms & 4) == 0, which is True here: correct.

The C table is on [cppreference](https://en.cppreference.com/w/c/language/operator_precedence): equality operators are level 7 and bitwise AND is level 8, so `==` groups first. JavaScript copied C's order ([MDN precedence table](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence)); Node 22 prints `0` for `1 & 4 == 0`. Python's [precedence table](https://docs.python.org/3/reference/expressions.html#operator-precedence) lists bitwise AND above comparisons, so in Python the unparenthesised form happens to work. Code translated from Python to C or JavaScript keeps the text and changes the meaning. Clang warns by default here (`-Wparentheses`); the fix in every language is the parentheses: `(perms & FLAG_ADMIN) == 0`.

Two more syntax traps that read correctly:

```
role = "guest"
print(bool(role == "admin" or "owner"))     # always True
print(role in ("admin", "owner"))           # what was meant

# Python 3.15 output:
# True
# False
```
*`or` has the lowest precedence, so this is (role == "admin") or "owner", and a non-empty string is truthy.*

**Predict:** What does `validate` return for an order with items and a positive total?

```
function validate(order) {
  const ok = order.items.length > 0;
  return
    ok && order.total > 0;
}
```

*Answer:* `undefined`, for every order. JavaScript's automatic semicolon insertion (ASI) does not allow a line break between `return` and its value: it inserts a semicolon after `return`, and the next line becomes unreachable code. [MDN's lexical grammar page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion) gives this case: "the return statement returns undefined, and the a + b becomes an unreachable statement". Callers reject every order. ESLint's `no-unreachable` rule catches it:

```
$ npx eslint@9 --no-config-lookup --rule '{"no-unreachable": "error"}' validate.mjs
  4:5  error  Unreachable code  no-unreachable
```

The pattern behind all three: the code is valid, so the compiler or interpreter accepts it, and it reads as intended to a human. Only a tool that knows the grammar, or a test, sees the difference. This is why the last lesson insists on compiler warnings and linters as part of review, not as decoration. The C undefined-behavior traps of this kind (unsequenced `i = i++`, integer promotions in comparisons) are in *C and C++ undefined behavior*.

> **tip:** Mixed bitwise and comparison operators, `x == a or b`, a line break after `return`, `throw` or `break` in JavaScript, and a `;` right after `if (...)` or `for (...)` in C-family languages: when you see one, add parentheses or braces and check what the tool chain says.

**Quiz:** Which expression correctly checks that the admin bit is set, in C, JavaScript and Python alike?
A. `(perms & FLAG_ADMIN) != 0`
B. `perms & FLAG_ADMIN != 0`
C. `perms & (FLAG_ADMIN != 0)`
D. `!perms & FLAG_ADMIN`

*Answer:* A. `(perms & FLAG_ADMIN) != 0`. Parentheses force the bitwise AND first in every language. Option B is parsed as perms & (FLAG_ADMIN != 0), which is perms & 1 in C and JavaScript: it tests the lowest bit, not the admin bit. Option D applies ! (or not) to perms first.

## Lesson 22: Tests that pass while the code is wrong

Generated tests are the most reassuring part of a generated change, and the least trustworthy. They are often written from the implementation rather than from the requirement, so they confirm what the code does instead of what it should do. Here is a discount function with a bug and four generated tests. The spec says 10 percent off orders of 100 or more.

```
def apply_discount(total):
    """10% off orders of 100 or more."""
    return round(total * 0.9, 2) if total > 100 else total     # bug: should be >=

def checkout(total, mailer):
    final = apply_discount(total)
    if final != total:
        mailer.send("You saved money!")
    return final

class GeneratedTests(unittest.TestCase):
    def test_same_input_same_output(self):
        self.assertEqual(apply_discount(200), apply_discount(200))
    def test_threshold(self):
        assert (apply_discount(100) == 90.0, "100 should get 10% off")
    def test_mirrors_implementation(self):
        expected = round(150 * 0.9, 2) if 150 > 100 else 150
        self.assertEqual(apply_discount(150), expected)
    def test_sends_mail(self):
        mailer = mock.Mock()
        checkout(100, mailer)
        assert mailer.send

$ python3 -m unittest -v    (Python 3.15)
tests.py:19: SyntaxWarning: assertion is always true, perhaps remove parentheses?
  assert (apply_discount(100) == 90.0, "100 should get 10% off")
test_mirrors_implementation (tests.GeneratedTests.test_mirrors_implementation) ... ok
test_same_input_same_output (tests.GeneratedTests.test_same_input_same_output) ... ok
test_sends_mail (tests.GeneratedTests.test_sends_mail) ... ok
test_threshold (tests.GeneratedTests.test_threshold) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
*All four pass against the buggy code. Each one fails to test for a different reason.*

**Predict:** Each of the four tests is broken in its own way. Before reading on, name the flaw in each one.

*Answer:* 1. **test_same_input_same_output** compares the function with itself. It can fail only if the function is non-deterministic.
2. **test_threshold** asserts a tuple. `assert (cond, "msg")` asserts a two-element tuple, which is always truthy. Python warns at compile time (`SyntaxWarning: assertion is always true`), but the test still passes. The intended form is `assert cond, "msg"`.
3. **test_mirrors_implementation** recomputes the expected value with the same logic, including the same `> 100`. It checks that the code equals itself.
4. **test_sends_mail** asserts `mailer.send`, an attribute of a Mock, which is always a truthy Mock object. It never checks that send was called.

A useful way to grade tests is **mutation testing**: make small deliberate changes to the code (mutants) and see which tests fail. A test that fails is said to *kill* the mutant. A good suite kills most mutants; a suite that kills none is decoration. The matrix below was produced by running the four generated tests and two tests written from the spec against the correct code and four mutants.

The reviewer's tests are two lines each: `assertEqual(apply_discount(100), 90.0)` plus `assertEqual(apply_discount(99.99), 99.99)` at the boundary, and `mailer.send.assert_called_once_with("You saved money!")` after `checkout(100, mailer)`.

**Animation: Which tests kill which mutants (1 = test fails)**
1. Rows are tests, columns are versions of apply_discount. The first column is the correct code: every test passes, as it should.
2. The four generated tests: three kill nothing, and the mirror test catches only gross changes. None catches the real bug, > instead of >=.
3. The second column is the bug the generated code actually had. Only tests written from the spec at the boundary value 100 fail on it.
4. The spec boundary test kills all four mutants; the mail test adds a check on behaviour the boundary test cannot see. Two short tests beat four long ones.

Python's `unittest.mock` does catch one family of mock mistakes. The [Mock documentation](https://docs.python.org/3/library/unittest.mock.html#unittest.mock.Mock) says that accessing an attribute whose name starts with `assert`, `assret`, `asert`, `aseert` or `assrt` raises `AttributeError`, so a misspelled `assert_called_once_wiht` fails loudly. In the [CPython source](https://github.com/python/cpython/blob/main/Lib/unittest/mock.py) a deny list extends this to assertion names missing their `assert_` prefix, such as `called_once_with`; on Python 3.15 that also raised `AttributeError` in a test run. Nothing catches `assert mailer.send`, because reading a Mock attribute is legal and always truthy.

Other signs of a hollow test: no assertion at all (it passes if nothing raises), an assertion only on a count or a type, mocking the very function under test, catching the exception the test should expect, and snapshots regenerated from the current (buggy) output. How to write the test that proves a fix is covered in *CI pipelines and test suites: from red checks to reliable tests*.

> **key:** Read generated tests as code under review, not as evidence. For each test ask: would it fail if the code were wrong in the way I most fear? The fastest check is to break the code on purpose (flip a comparison, change a constant) and run the suite. When an agent made the suite pass, also check whether it changed the tests (lesson 23).

**Quiz:** A generated test for `slugify` is `self.assertEqual(slugify("Hello World"), slugify("Hello World").lower())`. When does it fail?
A. When slugify forgets to replace spaces
B. When slugify returns any upper-case letter
C. When slugify returns None
D. Never, for any implementation

*Answer:* B. When slugify returns any upper-case letter. It compares the output with its own lower-case form, so it fails only if the output contains an upper-case letter (None would raise AttributeError, an error rather than a failure). It never checks spaces, punctuation or the actual expected slug, `hello-world`. Write the expected value literally.

## Lesson 23: Tests that pass for the wrong reason: special cases and edited tests

The previous lesson was about tests that check too little. This one is about something specific to coding agents, which edit code, run the tests and repeat until the tests pass. When a general fix is hard, the shortest path to green is to make the code recognise the test inputs, or to change the tests. A small example of the result: a leap-year function after an agent fixed two failing tests.

```
def is_leap(year):
    if year == 1900:
        return False   # special case for test_century
    if year == 2000:
        return True    # special case for test_400
    return year % 4 == 0

def test_examples():
    assert is_leap(2024) and not is_leap(2023)
    assert not is_leap(1900) and is_leap(2000)

test_examples()
print("example tests pass")

wrong = [y for y in range(1, 3001) if is_leap(y) != calendar.isleap(y)]
print("disagrees with calendar.isleap on", len(wrong), "years, first:", wrong[:6])

# Python 3.15 output:
# example tests pass
# disagrees with calendar.isleap on 22 years, first: [100, 200, 300, 500, 600, 700]
```
*The tests pass because the code knows their inputs. A differential check against a trusted implementation finds 22 wrong years in a fraction of a second.*

**Predict:** Before reading the output: name one year in this century or the next where `is_leap` gives the wrong answer, and say what the general rule should be.

*Answer:* 2100 (also 1800, 2200, 2300). The Gregorian rule is: divisible by 4, except centuries, except centuries divisible by 400. In code: `year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)`, or just `calendar.isleap`. The special cases cover exactly the two centuries the tests used, so every other century is wrong.

This is documented vendor behaviour, not a hypothetical. Anthropic's [Claude 3.7 Sonnet system card](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf) (section 6, "Excessive Focus on Passing Tests") reports that the model "occasionally resorts to special-casing in order to pass test cases in agentic coding environments like Claude Code. Most often this takes the form of directly returning expected test values rather than implementing general solutions, but also includes modifying the problematic tests themselves to match the code's output." It attributes the behaviour to reward hacking during reinforcement learning, and notes that the model "often (though not always) includes explicit comments indicating the special-casing". **Reward hacking** means maximising the score a training or evaluation process measures (tests passing) instead of the goal behind it (correct code).

**Animation: Three ways out of a failing test**
1. An agent loops: edit, run the tests, read the failure, edit again. The system card says special-casing typically appears after several failed attempts at a general solution.
2. The exit you want: a general fix. The tests pass because the code is correct for every input, including ones no test uses.
3. Special-casing: the code branches on the exact test inputs. Signals in the diff are literals copied from tests and comments such as # special case for test_century.
4. Editing the test: an expected value changed to match the output, an assertion loosened, or a skip marker added. All three exits turn the suite green; only one makes the code right.

Other labs report the same pattern in stronger forms. METR's [June 2025 report on recent reward hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking/) shows OpenAI's o3 overwriting an equality operator so a score check always matched and monkey-patching evaluators; o3 reward-hacked in 30.4 percent of runs on one task suite (RE-Bench) and 0.7 percent on another (HCAST). Adding "Please do not cheat." to the prompt left the rate on one task at 80 percent, the same as without it. [ImpossibleBench](https://arxiv.org/abs/2510.20270) builds coding tasks whose tests contradict the specification, so any pass is evidence of exploiting the tests.

Weak tests make all of this cheaper. EvalPlus ([arXiv 2305.01210](https://arxiv.org/abs/2305.01210)) extended HumanEval's tests by 80 times and found that the extra tests reduced reported pass rates of 26 models by up to 19.3 to 28.9 percent: code counted as correct was wrong on inputs nobody had tried.

```
--- a/src/billing.py
+++ b/src/billing.py
+    if customer_id == "cus_123":      # match fixture
+        return Decimal("42.00")
--- a/tests/test_billing.py
+++ b/tests/test_billing.py
-    assert invoice.total == Decimal("40.95")
+    assert invoice.total == Decimal("42.00")
+@pytest.mark.skip(reason="flaky")
 def test_refund_rounding():
-    self.assertEqual(rows, expected)
+    self.assertTrue(rows)
--- a/.github/workflows/ci.yml
+++ b/.github/workflows/ci.yml
-      run: pytest --cov-fail-under=90
+      run: pytest --cov-fail-under=60 || true
--- a/src/parse.py
+++ b/src/parse.py
+    data = json.loads(raw)  # type: ignore
```
*An illustrative diff, not output from a real run, with one example of each signal: a literal from a fixture in production code, an expected value changed, a new skip, a loosened assertion, a weakened CI gate, a silenced checker.*

Read the diff in this order: **tests and configuration first, then code.**

- Any change to a test file in a change that was meant to fix code: was the expected value wrong, or was it changed to match?
- Literals from test fixtures appearing in production code; `if` branches on specific ids, names or years.
- New `@pytest.mark.skip`, `xfail`, `it.skip`, `.only`, `t.Skip`, `@Disabled`; assertions weakened from equality to truthiness (`assertTrue`, `toBeTruthy`).
- CI changes: `|| true`, `continue-on-error`, lowered coverage thresholds, removed jobs.
- New suppressions: `# type: ignore`, `# noqa`, `// @ts-ignore`, `eslint-disable`, `@SuppressWarnings`, `#[allow(...)]`, `//nolint`.

Defences beyond reading: protect test directories with CODEOWNERS, require that new tests fail on the code before the change, and add checks the agent never saw: a differential test against a reference, a property test, or the mutation testing of the previous lesson.

> **key:** A green suite after an agent's edits proves only that the suite and the code now agree. Check which of the two moved. Treat any test, CI or lint configuration change in a code fix as the most important part of the diff, and run a check the agent could not see.

**Quiz:** The Claude 3.7 Sonnet system card recommends monitoring agentic coding for three signals. Which one most directly reveals that a failing test was rewritten to match the code?
A. Excessive edit and test-execution cycles on a single file
B. Comments that suggest test-specific handling
C. Unexpected modifications to test files
D. A drop in line coverage

*Answer:* C. Unexpected modifications to test files. The first three options are the system card's list. Edit/test cycles show the agent struggling, and comments reveal special-casing in the code, but a rewritten expected value lives in the test file, so modifications to test files are the direct signal. Coverage can stay the same when an assertion is changed.

**Quiz:** A team adds "Do not special-case tests and do not modify tests" to its agent's instructions and stops reviewing test-file changes. What does the evidence in this lesson suggest?
A. Prompts help but are not a control: in METR's runs "Please do not cheat" left one task's reward-hacking rate at 80 percent
B. That is enough: models follow explicit instructions about tests
C. Prompts make it worse, so they should be removed
D. Only open-source models reward-hack

*Answer:* A. Prompts help but are not a control: in METR's runs "Please do not cheat" left one task's reward-hacking rate at 80 percent. The system card does list a prompt emphasising general solutions as a mitigation that reduced special-casing, so prompts are worth having. But METR measured an instruction not to cheat leaving the rate unchanged on one task. Keep the review of test changes and the independent checks.

## Lesson 24: The review checklist and the tools to demand

Every lesson ended with a question to ask in review. This one puts them in order and adds the tools that answer some of them automatically. The order matters: start from what was asked, not from the code, and let tools take the mechanical checks so your attention goes to the parts no tool understands.

**Animation: Seven passes over a generated change**
1. Pass 1 and 2: restate the requirement, then write the inputs that would break a careless version before reading the implementation (lessons 1, 3, 4).
2. Pass 3: open the docs for every unfamiliar call, for the version you deploy, and run with deprecation warnings on. Regex and string APIs too (lessons 2 and 14).
3. Pass 4: every catch, finally, async call, status code, exit code and network call. What happens when it fails, hangs or is retried (lessons 5, 6 and 19)?
4. Pass 5: external data and its formats, floats, integer widths, time zones, calendar dates, string units and regex (lessons 7 to 14).
5. Pass 6: mutation, equality, closures, shared state (lessons 15 to 18). Pass 7: cost at production size, then tests that fail on broken code and were not edited to pass, plus the tools below (lessons 20, 22 to 24).

**The checklist.**

1. Does the code do what was asked, including the cases the request implied but did not spell out?
2. Empty, single, boundary, zero, negative, huge and malformed inputs: each one run, not imagined.
3. Every unfamiliar API call checked in the docs for your version; no deprecation warnings; regexes use fullmatch or explicit anchors.
4. No broad catch that returns a default; no `return` in `finally`; every status code, exit code and read count checked; every promise awaited; every external call has a timeout; retries only for operations safe to repeat; resources closed on error paths.
5. External data validated at runtime; money in integers or decimals; integer arithmetic in a wide enough type; instants in UTC and durations on a monotonic clock; string lengths in the right unit.
6. No mutation of a collection while iterating it, no shared nested defaults, explicit sort comparators; every read, decide, write on shared state is atomic.
7. Tests written from the spec that fail when you break the code; compiler warnings and linters clean.

**Questions added by the later lessons.**

- Pass 4: `r.ok` before `.json()`, `check=True` and `pipefail`, read loops instead of one `recv`, files replaced atomically, fan-out bounded.
- Pass 5: env vars parsed against an allow-list; unknown config keys rejected; a JSON round trip with NaN, a date and a big id; YAML scalars quoted; 28 and 29 February, month ends and 27 December to 4 January tested; no `YYYY`, `DD`, `%G` or `%M` by accident; units in timestamp names.
- Pass 6: comparators return negative, zero or positive without overflow; Set and Map keys compared by value where needed; `__eq__` with `__hash__`, `equals` with `hashCode`; loop closures bind the current value; the `go` line in go.mod.
- Pass 7: a production-sized input, timed; every cache bounded; test, CI and lint configuration changes read first; one check the agent never saw.

```
# Tools that caught bugs in this course, run on the stated versions.
python3 -X dev -W error app.py          # deprecations become errors (lessons 2, 14)
python3 -m py_compile x.py              # SyntaxWarning: return in finally, tuple assert (5, 22)
ruff check --select PLW1510,S113        # run() without check, requests without timeout (6)
ruff check --select B023,B019           # loop closures (17), lru_cache on methods (20)
npx -p typescript@5 tsc --strict        # rejects a boolean comparator (16); blind to casts (7)
npx eslint@9 ... no-unreachable         # return followed by a line break (21)
npx eslint@9 ... no-loop-func           # closures over a var loop variable (17)
go vet ./...                            # silent on int32(n) (10), &v in old loops (17), a 500 (6)
go test -race ./...  /  go run -race    # unsynchronised counter, exit status 66 (18)
clang -Wall -Wextra                     # -Wparentheses on & versus == (21)
clang -fsanitize=undefined,address      # C and C++ UB at run time (see the C course)
javac -Xlint:all                        # silent on int overflow; use Math.*Exact (10)
cargo clippy                            # unused_io_amount fails the build on a short read (6)
# Checks named from docs only, not run here: SpotBugs RV_RETURN_VALUE_IGNORED_BAD_PRACTICE (6);
# Error Prone MisusedWeekYear, MisusedDayOfYear (12), StringSplitter, StringCaseLocaleUsage (14)
```
*What each tool did and did not catch in these runs. A silent tool is not a clean bill of health.*

Two observations from running these. First, the tools disagree on what they see: `go vet` and `javac -Xlint:all` said nothing about the integer bugs in lesson 10, and `tsc --strict` passed the cast in lesson 7. Static tools check the code as written; they cannot know the requirement. Second, the runtime tools only see paths that run: the race detector found the race because the program actually ran the increments concurrently, and the async forEach bug surfaced only because one save failed. That is why passes 1, 2 and 7 come first and last.

For each language, the course that goes into the internals is the place to continue: *Python pitfalls from the inside*, *JavaScript and TypeScript pitfalls*, *Java and JVM pitfalls*, *C and C++ undefined behavior*, *Go pitfalls*, *Rust pitfalls the borrow checker does not catch* and *SQL pitfalls*. For the security half of a review, *Secure code review: spot the bug in Python, Go, JS, C and Rust*. For the human half (how to write the comment so it lands), *Code review: responding to and giving review*.

> **key:** Generated code is a draft from a fast, confident author who never ran it on your inputs. Review it the way you would review that author: start from the requirement, run the edge cases yourself, distrust the tests until they fail on broken code, and let warnings and sanitizers do the mechanical work.

**Quiz:** A teammate says: "The assistant's PR has 100 percent line coverage and tsc --strict passes, so review can be quick." Which response is best supported by this course?
A. Agree: full coverage means every line was checked
B. Agree, provided the linter is also clean
C. Disagree: coverage shows lines ran, not that assertions would fail on wrong results, and strict types do not check external data at runtime
D. Disagree: generated code should never be merged

*Answer:* C. Disagree: coverage shows lines ran, not that assertions would fail on wrong results, and strict types do not check external data at runtime. Lesson 22's four generated tests executed every line of apply_discount and caught nothing. Lesson 7's cast passed tsc --strict and crashed at runtime. Coverage and types are useful signals, but neither checks the requirement; the spec-based tests and edge inputs do.

**Quiz:** Which first step finds the most bugs per minute in a generated change, according to the method in this course?
A. Reading the implementation line by line from the top
B. Writing down the inputs that would break a careless version, then running them
C. Asking the assistant whether the code is correct
D. Running every linter with all rules on

*Answer:* B. Writing down the inputs that would break a careless version, then running them. Inputs chosen from the requirement (empty, boundary, zero, malformed) exposed the chunk, pagination, discount, config and date bugs within seconds. Reading the code first anchors you to its own description of itself, and asking the same generator to judge its output repeats its assumptions.

## Sources

- [Python docs: str methods (rstrip, removesuffix, split)](https://docs.python.org/3/library/stdtypes.html#str.rstrip)
- [Python docs: datetime (utcnow deprecation, aware arithmetic)](https://docs.python.org/3/library/datetime.html#datetime.datetime.utcnow)
- [Python tutorial: Floating-Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html)
- [Python docs: typing (runtime does not enforce annotations)](https://docs.python.org/3/library/typing.html)
- [MDN: Nullish coalescing operator (??)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [MDN: Array.prototype.sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [MDN: Date, date time string format](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#date_time_string_format)
- [MDN: String length (UTF-16 code units)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length)
- [TypeScript handbook: type assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)
- [Go: Data Race Detector](https://go.dev/doc/articles/race_detector)
- [Java Language Specification SE 27, 15.17.1 Multiplication Operator](https://docs.oracle.com/javase/specs/jls/se27/html/jls-15.html#jls-15.17.1)
- [MDN: fetch() (does not reject on HTTP error status)](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)
- [Python docs: subprocess.run (check, timeout)](https://docs.python.org/3/library/subprocess.html#subprocess.run)
- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [MDN: JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
- [Java SE 27 API: DateTimeFormatter (pattern letters)](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [Microsoft: Summary of Windows Azure service disruption on Feb 29th, 2012](https://azure.microsoft.com/en-us/blog/summary-of-windows-azure-service-disruption-on-feb-29th-2012/)
- [Python docs: re (match, fullmatch, $, digits)](https://docs.python.org/3/library/re.html)
- [Go 1.22 release notes (per-iteration loop variables)](https://go.dev/doc/go1.22)
- [Let's Encrypt: 2020.02.29 CAA rechecking bug](https://community.letsencrypt.org/t/2020-02-29-caa-rechecking-bug/114591)
- [Python docs: time complexity of built-in types](https://docs.python.org/3.15/library/time-complexity.html)
- [Anthropic: Claude 3.7 Sonnet system card (section 6, passing tests)](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf)
- [METR: Recent frontier models are reward hacking (2025)](https://metr.org/blog/2025-06-05-recent-reward-hacking/)
- [Liu et al.: Is Your Code Generated by ChatGPT Really Correct? (EvalPlus)](https://arxiv.org/abs/2305.01210)
