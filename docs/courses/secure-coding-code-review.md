# Secure code review: spot the bug in Python, Go, JS, C and Rust

Read code like an attacker: trace taint from source to sink by hand, learn each language's dangerous APIs, review real diffs behind goto fail, Heartbleed and Log4Shell, and write findings that get fixed.

Security · Core · 18 lessons · about 200 minutes · https://devdump.katkode.com/courses/secure-coding-code-review

Why it matters: Ranked #4 must-have in jobs.md (secure code review in 26% of appsec postings, every product-security interview loop has a spot-the-bug round); OSWE and GWEB are white-box; existing appsec-program-sdlc gives it only 2 lessons.

Prerequisites: [Injection: when data becomes code](https://devdump.katkode.com/courses/injection-attacks.md), [Memory safety bugs: overflows, use-after-free and friends](https://devdump.katkode.com/courses/memory-safety-bugs.md), [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md)

## What you will learn

- Trace untrusted data from source to sink by hand and decide whether each step is a real sanitizer
- Spot dangerous APIs in Python, JavaScript, Go, C and Rust and replace them with safe patterns
- Explain how goto fail, Heartbleed, Cloudbleed and Log4Shell slipped through review and what would have caught them
- Review unsafe Rust and C build configurations, including the compiler hardening flags to demand
- Use CISA guidance and Android's data to argue for memory-safe languages in new code
- Run a white-box review of a small app and write findings with impact, fix and a regression test

## Lesson 1: What a secure code reviewer is looking for

A teammate opens a pull request (a proposed change, shown as a *diff*: the lines removed and the lines added). It adds three lines so users can download their monthly report by name. The tests pass and the feature works. A **secure code review** asks a different question from a normal review: not "does this work?" but "what can a stranger make this code do?"

The OWASP Secure Code Review Cheat Sheet (OWASP, the Open Worldwide Application Security Project, a non-profit that publishes free security guidance) defines it as manually examining source code to find security vulnerabilities that automated tools often miss. It is **white-box** work: the reviewer sees the source, unlike black-box testing, which sees only how the running program behaves from outside.

```
+ @app.get("/report")
+ def report():
+     return open(os.path.join(REPORTS, request.args["name"]), "rb").read()
```
*The whole diff. It works for name=q3.pdf. Lesson 2 traces what else it does.*

OWASP's cheat sheet names two kinds of review:

- A **diff-based review** reads one change before it merges. This is the everyday kind, and the one in a job interview's *spot the bug* round, where you get a short snippet and must find and fix the flaw.
- A **baseline review** reads a whole codebase: a new application, a system you inherited, or code after an incident.

Both use the same four questions. Ask them of every change, in every language in this course, including code an AI assistant wrote: it arrives as a diff like any other, and the human reviewer still answers for it.

**The four questions**

1. **Where does outside data enter?** These are *sources*: request parameters, headers, cookies, uploaded files, messages from other services, rows other users wrote.
2. **Where could that data do harm?** These are *sinks*: a SQL query, a shell, a file path, an HTML page, a deserializer, a memory copy whose length it decides.
3. **Who is allowed to do this?** Every new endpoint and every object fetched by id needs an authorization check, as the access control course showed.
4. **What does the code assume?** A length fits, a pointer is still valid, a map was created, two requests do not run at once, an error never happens. Every unchecked assumption is a place where an attacker can choose the input that breaks it.

**Animation: The four questions applied to one diff**
1. A change arrives. The reviewer reads it as a path: data comes in, is processed, and lands somewhere.
2. Question 1: the source. request.args comes from whoever sends the request, so every value in it is attacker-controlled.
3. Question 2: the sink. The value becomes part of a file path that open() follows. File paths are a sink because .. and / change where they point.
4. Question 3: who may call it? Nothing checks that the report belongs to the caller. Question 4: the code assumes the name is a plain file name.
5. Each unanswered question becomes a finding with a fix: constrain the path, check ownership. Lesson 2 does this by hand.

Where do the bugs cluster? MITRE (the US non-profit that runs the CWE catalogue of weakness types) publishes the **CWE Top 25 Most Dangerous Software Weaknesses**, ranked from real CVE data. The top ten of the 2025 list:

1. CWE-79 cross-site scripting (XSS) 
2. CWE-89 SQL injection
3. CWE-352 cross-site request forgery (CSRF: a site tricks a logged-in browser into sending a request)
4. CWE-862 missing authorization
5. CWE-787 out-of-bounds write
6. CWE-22 path traversal
7. CWE-416 use-after-free
8. CWE-125 out-of-bounds read
9. CWE-78 OS command injection
10. CWE-94 code injection

Deserialization of untrusted data (CWE-502) is 15th. Almost every entry is either *data reaching a sink it should not* or *a missing check*. That is what the four questions find.

Each language has its own sharp edges, and this course visits them in turn:

- **Python**: functions that turn data into code (`eval`, `pickle`, `yaml.load`), file paths and archives.
- **JavaScript**: prototype pollution, code built from strings, regular expressions that hang.
- **Java**: a logger that interpreted its own input (Log4Shell).
- **Go**: nil maps, data races between goroutines, ignored errors.
- **C**: control flow (Apple's goto fail), length fields (Heartbleed), size arithmetic, and the compiler flags that catch them.
- **Rust**: what `unsafe` means, foreign function calls, integer overflow in release builds.

The course ends with a white-box review of a small app and with writing findings developers will act on.

> **warn:** A misconception: "the tests pass, so it is safe". Tests show the code does what was intended for the inputs someone thought of. A security review asks about inputs nobody thought of. Every bug in this course passed its author's tests.

> **key:** Review the flow, not the line: find each source, follow it to each sink, and check the control (validation, encoding, authorization) at each step. Then ask what the code assumes and whether an attacker can make that assumption false.

**Quiz:** In a diff-based review, a new endpoint reads `request.headers['X-Account']` and passes it to a database query. Which question do you answer first?
A. Where the header value can come from and which sink it reaches
B. Whether the variable names follow the style guide
C. Whether the endpoint has unit tests for the happy path
D. Whether the query could be made faster with an index

*Answer:* A. Where the header value can come from and which sink it reaches. Headers are set by the client, so the value is a source an attacker controls, and a database query is a sink. Tracing source to sink comes first; style, speed and happy-path tests do not tell you whether a stranger can abuse it.

**Quiz:** Which item is the odd one out in the CWE Top 25 pattern described above?
A. SQL injection: data reaches a query
B. A slow page caused by a missing database index
C. Missing authorization: a check is absent
D. Path traversal: data reaches a file path

*Answer:* B. A slow page caused by a missing database index. SQL injection, missing authorization and path traversal are security weaknesses (data reaching a sink, or a missing check). A slow page from a missing index is a performance problem; it is not in the Top 25 and no attacker gains anything they should not have.

## Lesson 2: Taint by hand: following one value from source to sink

**Taint** is a label you attach, in your head, to every value that came from outside. Perl's taint mode is the best-known example: Perl marks outside data as *tainted* (dirty) and refuses to use it in dangerous operations until it has been checked. Tools automate taint tracking, but a reviewer must be able to do it by hand, because tools miss flows they do not model.

Four words do all the work:

- **Source**: where tainted data enters.
- **Propagation**: operations that pass taint on. Concatenation, formatting, slicing and function calls all return tainted results.
- **Sanitizer**: an operation whose output is safe *for one particular sink*. `int(x)` is a sanitizer for a number in SQL; `html.escape` is not. For SQL in general the real control is a bound parameter, which keeps data out of the query text altogether.
- **Sink**: where tainted data causes harm.

A finding is a path from a source to a sink with no correct sanitizer on it.

The sink here is a file path, and the weakness is **path traversal** (CWE-22): input that makes a path point outside the folder it was meant for. On Unix, `..` means "the parent directory", so `/srv/reports/../../etc/passwd` is really `/etc/passwd`, a file listing the system's accounts. On Windows `..` works the same way, with backslashes as well as forward slashes.

The developer saw that risk and added `clean()`. Trace the value through the three functions and decide whether `clean()` is a sanitizer.

**Animation: Tracing name through three functions**
1. Source: name comes from the query string, so it is tainted. The attacker sends ....//....//etc/passwd.
2. Propagation: name is passed into clean(). Taint follows the value into the function.
3. The would-be sanitizer removes each ../ once. Removing the middle of ....// leaves ../ behind, twice.
4. Propagation again: join and normpath produce a new string, still tainted. normpath folds the .. parts away.
5. Sink: open() follows the path. The server returns a file outside /srv/reports. clean() was not a sanitizer.
6. A second path skips clean() entirely: an absolute name. os.path.join drops everything before an absolute segment.

```
'q3.pdf'                  clean='q3.pdf'            path=/srv/reports/q3.pdf
'../../etc/passwd'        clean='etc/passwd'        path=/srv/reports/etc/passwd
'....//....//etc/passwd'  clean='../../etc/passwd'  path=/etc/passwd
'/etc/passwd'             clean='/etc/passwd'       path=/etc/passwd
```
*Real output of clean() and the path send_report() opens, for four inputs (Python 3.15). The simple attack is blocked; the two variants are not.*

Two lessons from that trace:

1. **A blocklist that rewrites input is not a sanitizer.** `replace("../", "")` handles the one string its author imagined. Removing a pattern can *create* the pattern, and other spellings (absolute paths, backslashes on Windows) avoid it entirely.
2. **The check belongs at the sink, on the final value.** Whatever the input looked like, what matters is where the path points once it is built.

The Python documentation states the absolute-path rule for `os.path.join` directly: if a segment is an absolute path, all previous segments are ignored and joining continues from the absolute segment.

```
from pathlib import Path

BASE = Path("/srv/reports").resolve()

def safe_path(name: str) -> Path:
    p = (BASE / name).resolve()          # final, absolute, symlinks followed
    if not p.is_relative_to(BASE):       # check where it really points
        raise PermissionError(name)
    return p

# q3.pdf              ok   /srv/reports/q3.pdf
# /etc/passwd         deny
# ../../etc/passwd    deny
```
*Fixed. The check runs on the resolved path, so every spelling of 'outside' fails the same test.*

Why the fix works: `resolve()` turns the path into its final absolute form, removing `..` and following symbolic links (files that point to other files), and `is_relative_to(BASE)` asks the only question that matters. There is no list of bad strings to get wrong. Better still, avoid user-chosen paths: look up the report by an id in the database and read the stored file name, which also removes the short window between checking a path and opening it, in which anyone who can write to the folder could swap in a symbolic link. And keep question 3 in mind: even a correct path check does not prove the report belongs to the caller.

**Defender view.** Prevent: path checks at the sink, file access by id. Detect: web access logs containing `..`, `%2e%2e` (the URL-encoded form) or absolute paths in parameters, and file-open errors for paths outside the app's folders. Respond: list which files the process could read (configuration, keys) and rotate any secrets among them.

**Predict:** A teammate proposes replacing `clean()` with a loop that keeps calling `replace('../', '')` until the string stops changing. Does that make the code safe?

*Answer:* No. The loop defeats `....//`, but the absolute path `/etc/passwd` contains no `../` at all and still escapes through `os.path.join`. On Windows, `..\` would also pass. Patching the blocklist chases spellings; the resolve-then-compare check in the fix rejects every spelling because it tests the final location.

> **key:** Trace by hand: mark the source, follow every assignment and call, and stop at each sink. A function only counts as a sanitizer if its output is safe for that specific sink, whatever the input. Rewriting or deleting bad patterns almost never qualifies.

**Quiz:** Which of these is a correct sanitizer for a value that will become part of a SQL query string?
A. `html.escape(value)`
B. `value.strip()`
C. `int(value)`, used only where a number is expected
D. `value.replace("'", "")`

*Answer:* C. `int(value)`, used only where a number is expected. Parameterised queries remain the better fix, but among these options int() is the one that works: it can only return a number, which cannot contain SQL syntax, so its output is safe for a numeric slot. html.escape targets HTML, strip() removes only whitespace, and deleting quotes is a blocklist that breaks names like O'Brien and misses injection that needs no quote.

**Quiz:** A diff validates a file name with `if '..' in name: abort(400)` and then calls `os.path.join(BASE, name)`. What remains wrong?
A. Nothing: without .. no path can leave BASE
B. The check is too slow for production
C. os.path.join escapes .. automatically, so the check is redundant
D. An absolute name such as /etc/passwd contains no .. and replaces BASE entirely

*Answer:* D. An absolute name such as /etc/passwd contains no .. and replaces BASE entirely. os.path.join discards earlier segments when a later one is absolute, so /etc/passwd passes the check and becomes the whole path. Symbolic links inside BASE can also point outside it. Resolve the final path and compare it with BASE.

## Lesson 3: Python: eval, pickle and yaml.load turn data into code

Most functions *read* data. A few *run* it. `eval("2 * 21")` returns 42 because Python parses the string as code and executes it. That is the point of `eval` (evaluate), and it is why the injection course's rule applies with full force: when data reaches an interpreter, data becomes code. Python has three common ways to hand an interpreter to a stranger:

- `eval()` and `exec()`, which run a string as Python;
- `pickle.loads()`, which rebuilds objects from bytes and may call functions while doing so;
- `yaml.load()` with an unsafe loader, which can build arbitrary Python objects.

The weakness names are CWE-94 (code injection) and CWE-502 (deserialization of untrusted data). *Serialization* turns an object into bytes for storage or transport; *deserialization* turns the bytes back into an object.

```
import ast
expr = "__import__('platform').system()"   # text from a request
print(eval("2 * 21"))                      # what the developer tested
print(eval(expr))                          # what eval also accepts
print(ast.literal_eval("[1, 2, {'a': 3}]"))
try:
    ast.literal_eval(expr)
except ValueError as e:
    print("ValueError:", str(e)[:35])

# output (Python 3.15 on macOS):
# 42
# Darwin
# [1, 2, {'a': 3}]
# ValueError: malformed node or string on line 1:
```
*eval runs any expression, including imports. ast.literal_eval accepts only literals (numbers, strings, lists, dicts, tuples, sets, booleans, None).*

Here the "attack" only asked which operating system is running, but an expression that can import a module can do anything the process can. Why `literal_eval` fixes it: it parses the text into a syntax tree and refuses any node that is not a literal, so a function call is rejected before anything runs. For a calculator feature, write or use a small parser for the operators you allow. For configuration, use JSON. In review, any `eval`, `exec` or `compile` whose argument is not a constant is a finding until proved otherwise.

**pickle** is Python's built-in serialization format. It can store almost any object, and that power is the problem. A pickle is a small program for a stack machine; one of its instructions means "call this function with these arguments". A class can ask for that through its `__reduce__` method, which tells pickle how to rebuild it. Whoever writes the bytes chooses the function.

The Python documentation is blunt: "The pickle module is not secure. Only unpickle data you trust." It warns that malicious pickle data can execute arbitrary code during unpickling. The harmless demonstration below calls `print`; a real attacker would choose a more useful function.

```
import pickle

class Prefs:
    def __reduce__(self):
        # pickle stores "call this function with these arguments"
        return (print, ("print() ran during loads()",))

blob = pickle.dumps(Prefs())          # bytes an attacker could send
obj = pickle.loads(blob)              # the call happens here
print(type(obj))

# output:
# print() ran during loads()
# <class 'NoneType'>
```
*Mechanism only: the function runs inside loads(), before the program ever looks at the result.*

**Animation: A pickled cookie, from browser to function call**
1. The app stores user preferences as a pickle in a cookie. The browser sends it back with every request, so the client controls the bytes.
2. The app calls pickle.loads() on the cookie to get the preferences object back.
3. One instruction in the bytes says: call this function with these arguments. pickle does it while building the object.
4. Only then does loads() return, and only then could the app check the type. Validation after deserialization is too late.

```
import hashlib, hmac, json, secrets

KEY = secrets.token_bytes(32)          # server-side secret

def dump_prefs(prefs: dict) -> str:
    body = json.dumps(prefs, sort_keys=True)
    tag = hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()
    return tag + "." + body

def load_prefs(cookie: str) -> dict:
    tag, _, body = cookie.partition(".")
    good = hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(tag, good):
        raise ValueError("tampered")
    return json.loads(body)            # builds only dicts, lists, str, numbers

c = dump_prefs({"theme": "dark"})
print(load_prefs(c))
try:
    load_prefs(c.replace("dark", "evil"))
except ValueError as e:
    print("rejected:", e)

# output:
# {'theme': 'dark'}
# rejected: tampered
```
*Fixed: JSON cannot describe a function call, and the HMAC tag proves the server wrote the cookie.*

Why the fix works, in two layers. First, `json.loads` can only produce dicts, lists, strings, numbers, booleans and None, so even hostile JSON cannot run anything. Second, the HMAC (hash-based message authentication code, from crypto-building-blocks) is a tag only the key holder can compute, so a client cannot change the preferences. `hmac.compare_digest` compares tags in time that does not depend on where they differ, which the Python docs recommend over `==` to avoid timing attacks. Signing alone would not make pickle safe: anyone who obtains the key, or any bug that lets attacker bytes get signed, turns straight back into code execution.

**YAML** (a recursive name: *YAML Ain't Markup Language*) is a human-friendly data format used for configuration. PyYAML, the common Python library, can also build arbitrary Python objects from special tags such as `!!python/object/apply`. Its documentation warns that `yaml.load` "is as powerful as pickle.load and so may call any Python function", and points to `yaml.safe_load`, which "recognizes only standard YAML tags and cannot construct an arbitrary Python object".

History matters for review: before PyYAML 5.1, plain `yaml.load(data)` was unsafe by default (CVE-2017-18342). Version 5.1 deprecated it, and PyYAML 6 requires you to name a loader. So old code says `yaml.load(x)`, and new unsafe code says `yaml.load(x, Loader=yaml.Loader)` or `yaml.unsafe_load(x)`. Search for all three.

```
import yaml
doc = "!!python/object/apply:print ['constructor ran']"
try:
    yaml.load(doc)                       # PyYAML 6: Loader is now required
except TypeError as e:
    print("TypeError:", e)
try:
    yaml.safe_load(doc)
except yaml.YAMLError as e:
    print(type(e).__name__, str(e).splitlines()[0])
yaml.unsafe_load(doc)                    # the old behaviour, by name
print(yaml.safe_load("theme: dark\nsize: 3"))

# output (PyYAML 6.0.3):
# TypeError: load() missing 1 required positional argument: 'Loader'
# ConstructorError could not determine a constructor for the tag 'tag:yaml.org,2002:python/object/apply:print'
# constructor ran
# {'theme': 'dark', 'size': 3}
```

**Defender view.** *Prevent*: ban `pickle.loads`, `yaml.load` with `Loader`/`UnsafeLoader`/`FullLoader`, `yaml.unsafe_load`, `eval` and `exec` on anything that crosses a trust boundary; use JSON or `safe_load`. Bandit, a security *linter* for Python (a tool that reads code and flags risky patterns without running it) maintained by PyCQA (the Python Code Quality Authority, a volunteer group that maintains Python code-checking tools), reports these as B301 (pickle), B506 (yaml_load) and B307 (eval). *Detect*: a web worker process starting a shell or an unexpected program is the classic sign of code execution; deserialization errors in logs from cookies or queues suggest probing. *Respond*: treat the server as compromised, rotate its secrets, and replace the format rather than adding checks after loading.

> **warn:** Pickle shows up in places reviewers forget: cache layers, task queues, session stores, and machine learning model files, which are often pickles inside (since PyTorch 2.6, `torch.load` defaults to `weights_only=True`, and the safetensors format stores only tensors). "It only comes from our own cache" is true only until someone else can write to that cache.

> **key:** Ask of every parser in a diff: can this input make the parser call code? If yes (eval, pickle, unsafe YAML), the input must never come from outside the trust boundary. Pick a format that can only describe data.

**Quiz:** A service loads job descriptions from a shared message queue with `pickle.loads(msg.body)`. The queue is internal. What is the best review comment?
A. Fine: internal queues are trusted by definition
B. Anyone who can publish to the queue gets code execution in the worker; switch to JSON with a schema
C. Wrap the call in try/except so malformed messages do not crash the worker
D. Check isinstance(result, Job) after loading

*Answer:* B. Anyone who can publish to the queue gets code execution in the worker; switch to JSON with a schema. pickle runs code while loading, so whoever can write to the queue controls the worker. try/except and isinstance checks happen after the code already ran. Internal is not the same as trusted: a compromise of any producer would spread.

**Quiz:** Which call is safe on a YAML file uploaded by a user, with PyYAML 6?
A. `yaml.load(f, Loader=yaml.Loader)`
B. `yaml.unsafe_load(f)`
C. `yaml.safe_load(f)`
D. `yaml.load(f)`

*Answer:* C. `yaml.safe_load(f)`. safe_load builds only standard types. Loader (also called UnsafeLoader) and unsafe_load can construct arbitrary Python objects. Plain yaml.load(f) raises TypeError in PyYAML 6 because the loader is required, so it is not a choice at all.

## Lesson 4: Python: archives, asserts, temp files and what Bandit sees

Lesson 2 traced a path built from a query string. Paths also hide inside files: an archive is a list of names plus contents, and **the names are attacker-controlled input**. A tar file (from *tape archive*, the format's original use) can contain a member called `../outside.txt` or `/etc/cron.d/job`, or a symbolic link pointing anywhere. Extracting it naively writes wherever the names say. The bug has a CVE from 2007, CVE-2007-4559: Python's `tarfile` `extract` and `extractall` allowed directory traversal through `..` in member names.

Python 3.12 added **extraction filters** (PEP 706, a Python Enhancement Proposal). The `'data'` filter strips leading slashes from absolute names and refuses members that would land outside the destination, links that point outside it, and device files. Since Python 3.14 it is the default; the filters were also added to security releases of Python 3.8 to 3.11, and the June 2025 security releases closed ways around them (CVE-2025-4517 among them), so keep Python patched.

```
import io, tarfile, tempfile

buf = io.BytesIO()
with tarfile.open(fileobj=buf, mode="w") as t:
    data = b"hello"
    for name in ["report.txt", "../outside.txt"]:
        info = tarfile.TarInfo(name); info.size = len(data)
        t.addfile(info, io.BytesIO(data))

dest = tempfile.mkdtemp()
buf.seek(0)
with tarfile.open(fileobj=buf) as t:
    try:
        t.extractall(dest)                 # default filter is 'data' since 3.14
    except tarfile.FilterError as e:
        print(type(e).__name__ + ":", e)

# output (Python 3.15, temp path shortened):
# OutsideDestinationError: '../outside.txt' would be extracted to
#   '/private/var/folders/.../T/outside.txt', which is outside the destination
```
*The archive is built in memory for the demo. The filter stops the second member before writing it.*

**Animation: Extracting an archive whose names you do not control**
1. The app extracts an uploaded tar into a fresh folder. Each member name is joined to that folder, just like the report path in lesson 2.
2. report.txt lands inside the destination, as intended.
3. ../outside.txt resolves one level up, outside the destination. Without a filter (Python before 3.14 by default), it is written there.
4. With filter='data' the final path is checked first, and the member is refused with OutsideDestinationError.

In review: any `extractall` or `extract` on an archive from outside must pass `filter='data'` explicitly (it documents intent and protects older Python versions), and the code must still cap the number and size of members, because the Python docs warn that none of the filters blocks every dangerous archive feature.

**assert is not a security check.** Python's `assert` statement is defined as `if __debug__: ...`, and the language reference says `__debug__` is False when optimization is requested with `-O`. Run the same file with `python -O` and every assert disappears, including any that guard permissions.

```
def delete_user(actor, target):
    assert actor["is_admin"], "admins only"   # VULNERABLE: removed by -O
    return f"deleted {target}"

print(delete_user({"is_admin": False}, "ana"))

# python3 assert_demo.py      AssertionError: admins only
# python3 -O assert_demo.py   deleted ana

def delete_user_fixed(actor, target):
    if not actor["is_admin"]:
        raise PermissionError("admins only")    # always runs
    return f"deleted {target}"
```
*Real output of both runs. Use explicit if/raise for anything that must always happen.*

**Temporary files and the race between check and use.** `tempfile.mktemp()` returns a file name that did not exist when it was called. The program then creates the file. In between, another process on the same machine can create that name first, for example as a symbolic link to a file the victim can write. The Python docs explain exactly this and say the function is deprecated since Python 2.3. The bug class is **TOCTOU** (time of check to time of use, CWE-367): a check and the action it protects happen at different moments, and the world changes in between.

The fix is to make check and use one operation: `tempfile.mkstemp()`, `NamedTemporaryFile()` and `TemporaryDirectory()` create the file atomically (in one indivisible step) with permissions only the owner can use.

**Animation: mktemp: the gap between choosing a name and creating it**
1. The app asks mktemp for an unused name and gets /tmp/tmpab12. Nothing exists there yet.
2. Another local user sees or guesses the name and creates it first, as a link to a file the app can write.
3. The app opens the name for writing and follows the link. Its data goes where the other user chose.
4. mkstemp creates and opens the file in one step with an exclusive create (O_EXCL) that never opens an existing file. There is no gap to race.

Two more Python habits a reviewer checks: tokens, reset codes and session ids must come from the `secrets` module, not `random`, which the docs describe as designed for modelling and simulation, not security or cryptography; and secrets are compared with `hmac.compare_digest`, not `==`.

**What a linter catches.** Bandit parses each file into an AST (abstract syntax tree, the program's structure without its formatting) and matches risky patterns. Run on a file with the bugs from these two lessons, plus a `subprocess` call with `shell=True` from the injection course, it flagged each dangerous call:

```
$ bandit -q handlers.py
>> Issue: [B301:blacklist] Pickle and modules that wrap it can be unsafe ...
   Severity: Medium Confidence: High   Location: ./handlers.py:5:11
>> Issue: [B506:yaml_load] Use of unsafe yaml load. Allows instantiation of arbitrary objects.
   Severity: Medium Confidence: High   Location: ./handlers.py:8:11
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True ...
   Severity: High   Confidence: High   Location: ./handlers.py:11:11
>> Issue: [B306:blacklist] Use of insecure and deprecated function (mktemp).
   Severity: Medium Confidence: High   Location: ./handlers.py:14:16
>> Issue: [B307:blacklist] Use of possibly insecure function - consider using safer ast.literal_eval.
   Severity: Medium Confidence: High   Location: ./handlers.py:17:11

$ bandit -q handlers2.py      # open(os.path.join(BASE, name)) and an assert
>> Issue: [B101:assert_used] Use of assert detected. ...
```
*Bandit 1.9.4 (a B403 note about importing pickle is omitted). It found every dangerous function, and missed the path traversal entirely.*

That last run is the point. Bandit knows which *functions* are dangerous; it does not follow data from a request to `open()`, so the path traversal from lesson 2 produced no finding. Pattern linters are cheap and worth running on every change, but the source-to-sink trace is still the reviewer's job. The course *Secure SDLC, code review and vulnerability management* covers taint-tracking tools such as Semgrep and CodeQL.

**Defender view.** *Prevent*: the checklist below, with Bandit in CI and explicit if/raise checks instead of assert. *Detect*: files that appear outside an upload or extraction folder (file integrity monitoring, tools that alert when watched files change, on configuration and cron folders), `OutsideDestinationError` in logs, which means someone sent a hostile archive, and unexpected symbolic links in /tmp. *Respond*: find what the extraction or the hijacked temp file wrote, restore it, and rotate any secrets it exposed.

> **key:** Python review checklist from lessons 3 and 4: no eval/exec/pickle/unsafe YAML on outside data; archive extraction with filter='data' and size limits; no assert for security; mkstemp or NamedTemporaryFile, never mktemp; secrets for tokens and compare_digest for comparisons; and a manual trace for every path.

**Quiz:** A deployment runs `python -O app.py`. Which check in the code silently stops working?
A. `assert user.is_admin`
B. `if not user.is_admin: abort(403)`
C. `hmac.compare_digest(a, b)`
D. `tarfile.extractall(d, filter='data')`

*Answer:* A. `assert user.is_admin`. With -O, __debug__ is False and assert statements are compiled away. The if/abort, compare_digest and the extraction filter are ordinary code and still run.

**Quiz:** Why does `tempfile.mkstemp()` fix the problem with `mktemp()`?
A. It picks longer random names, so they cannot be guessed
B. It deletes the file automatically when the program exits
C. It stores the file in memory instead of on disk
D. It creates and opens the file in one step, using an exclusive create that never opens a file someone else made

*Answer:* D. It creates and opens the file in one step, using an exclusive create that never opens a file someone else made. The race exists because choosing a name and creating the file are separate steps. The Python docs say mkstemp has no race conditions in the file's creation (it relies on the O_EXCL flag) and makes the file readable and writable only by its owner. Longer names only make guessing harder; they do not close the gap.

## Lesson 5: JavaScript: prototype pollution and code built from strings

In JavaScript, an object you create with `{}` looks empty, yet `({}).toString` exists. It comes from the object's **prototype**: a hidden link to another object where JavaScript looks up any property the object does not have itself. Ordinary objects all share one prototype, `Object.prototype`. Change that one object and every ordinary object in the program appears to change.

**Prototype pollution** is when attacker input adds or changes properties on a shared prototype. MDN Web Docs (Mozilla's developer documentation) names the usual way in: dynamic property writes of the form `obj[key] = value` where `key` comes from input. The special key `__proto__` is an accessor (a property backed by getter and setter functions rather than a stored value) that reaches an object's prototype, and `constructor.prototype` reaches it too.

**Animation: A deep merge walks into Object.prototype**
1. A settings endpoint merges the request body into a fresh object. JSON.parse treats __proto__ as an ordinary key, so the parsed body really has a property named __proto__.
2. First key: theme is a string, so it is copied. Nothing unusual.
3. Second key: __proto__ holds an object, so merge recurses. But target['__proto__'] is not a new property: the accessor returns Object.prototype.
4. Inside the recursion, target is Object.prototype itself, and isAdmin is written onto it.
5. Every object now inherits isAdmin, including guest, which never touched the request.

Why it matters: code all over a program checks properties that are normally absent. `if (user.isAdmin)`, `options.shell`, `config.allowedOrigins`: a polluted prototype supplies a value for every one of them. MDN notes it often leads to logic errors or to further attacks such as cross-site scripting. Our demo shows the logic-error kind: every object suddenly claims to be an admin. A crash is the mildest outcome, since one bad property can break code everywhere.

**Real case: lodash, CVE-2019-10744.** lodash is one of the most used JavaScript utility libraries. NVD (the US National Vulnerability Database) records that versions before 4.17.12 were vulnerable to prototype pollution: `defaultsDeep` "could be tricked into adding or modifying properties of Object.prototype using a constructor payload", that is, the `constructor.prototype` route. One library function, used by thousands of applications, became a pollution source in all of them.

```
const BAD = new Set(["__proto__", "constructor", "prototype"]);

function merge(target, source) {
  for (const key of Object.keys(source)) {          // own keys only
    if (BAD.has(key)) continue;                      // never walk into prototypes
    const v = source[key];
    if (typeof v === "object" && v !== null) {
      if (!Object.hasOwn(target, key)) target[key] = Object.create(null);
      merge(target[key], v);
    } else {
      target[key] = v;
    }
  }
  return target;
}

const body = JSON.parse('{"theme":"dark","__proto__":{"isAdmin":true}}');
const settings = merge(Object.create(null), body);
console.log(settings.theme, ({}).isAdmin);

// output (Node 22):          dark undefined
// same with the constructor payload
// {"constructor":{"prototype":{"isAdmin":true}}}:   dark undefined
```
*Fixed merge. Run with both payloads; neither reaches Object.prototype.*

Why the fix works, one reason per change:

1. `Object.keys` lists only the source's *own* properties, so inherited ones are never copied.
2. Skipping `__proto__`, `constructor` and `prototype` closes both routes MDN describes. Here a short denylist is correct because these are the only names that reach prototypes; it is not guessing at attacker spellings.
3. `Object.create(null)` makes objects with *no* prototype at all, so there is nothing to reach. A `Map` gives the same safety for key-value data.
4. `Object.hasOwn` checks the object itself rather than its prototype chain.

Node.js also offers `--disable-proto=delete`, which removes the `__proto__` accessor. In our test the original merge with the `__proto__` payload was then harmless, but the `constructor.prototype` payload still printed `dark true true`. A runtime flag is a useful second layer, not the fix.

**Code built from strings.** `eval(s)`, `new Function(s)`, and `setTimeout(s, ms)` with a string all compile text into JavaScript at run time. MDN's advice heading reads "Never use direct eval()!", and explains that `eval` runs code with the privileges of the caller. In browser code this is a cross-site scripting sink, like `innerHTML`, `document.write` or React's `dangerouslySetInnerHTML` from the web security model course (safe code sets `textContent` or sanitises the HTML with a library such as DOMPurify); in Node.js it is code execution on the server.

Node.js can enforce the ban: `--disallow-code-generation-from-strings` makes `eval` and `new Function` throw. A test run of a two-line script that called both:

```
// codegen.js
const input = "1 + 2";                 // imagine this came from a query string
console.log(eval(input));
console.log(new Function("return " + input)());

$ node codegen.js
3
3
$ node --disallow-code-generation-from-strings codegen.js
EvalError: Code generation from strings disallowed for this context
```
*Node 22. The flag turns a whole class of sink into an immediate error; it does not affect the node:vm module.*

**Defender view.** *Prevent*: in review, search for `obj[key] =` with input-controlled keys, hand-written deep merge, clone and set-by-path helpers, query-string parsers that build nested objects, and every `eval`, `new Function` and string `setTimeout`. Use `Map` or null-prototype objects for user-keyed data, keep dependencies such as lodash patched, and consider both Node flags in production. *Detect*: JSON bodies containing `__proto__` or `constructor` keys in request logs are rarely legitimate; sudden behaviour changes across unrelated features after one request are a symptom. *Respond*: restart the affected processes (pollution lives in memory), then fix the merge and look for the same helper elsewhere.

> **warn:** Pollution is process-wide and lasts until restart. One request can change the behaviour of every later request to that Node.js process, including other users' requests, which makes it confusing to debug and dangerous to leave running.

> **key:** Any code that writes `obj[key] = value` with a key from input, or walks nested input recursively, must refuse `__proto__`, `constructor` and `prototype`, or use objects with no prototype. Any string that reaches eval, Function or a string timer is code injection.

**Quiz:** Which change most directly prevents prototype pollution in a function that copies user-supplied nested JSON into a config object?
A. Build the config with Object.create(null) and skip __proto__, constructor and prototype keys
B. Validate that the request body is valid JSON before merging
C. Freeze the user object after merging
D. Run the merge inside a try/catch block

*Answer:* A. Build the config with Object.create(null) and skip __proto__, constructor and prototype keys. JSON.parse happily produces a __proto__ key, so valid JSON is not safe JSON. Freezing the result or catching errors happens after Object.prototype was already changed. Null-prototype targets plus refusing the three special keys stop the walk into a prototype.

**Quiz:** A team deploys with `--disable-proto=delete` and closes the ticket. Using the lodash case, what is wrong with that?
A. Nothing: without __proto__ there is no way to reach the prototype
B. constructor.prototype still reaches Object.prototype, as lodash's constructor payload did
C. The flag only affects browsers
D. The flag makes JSON.parse reject all objects

*Answer:* B. constructor.prototype still reaches Object.prototype, as lodash's constructor payload did. --disable-proto removes the __proto__ accessor, but obj.constructor.prototype is another route to the same object. In our test the vulnerable merge was still polluted through it. Fix the merge itself.

## Lesson 6: Regular expressions that hang: ReDoS and the Cloudflare outage

A **regular expression** (regex) is a small pattern language for matching text: `^a+$` means "from the start, one or more a, then the end". Most languages, including JavaScript, Python and Java, match regexes with a **backtracking** engine: it tries one way to match, and when that fails it goes back and tries another. Usually there are few alternatives. Some patterns create an enormous number of them, and then a single short string can keep a CPU busy for seconds or years.

That is **ReDoS**, *Regular expression Denial of Service* in OWASP's naming: input that makes a regex take so long that the service stops responding. OWASP's example of an "evil regex" is `^(a+)+$`: a quantifier (`+`, "one or more") inside another quantifier.

**Animation: Why (a+)+ has so many ways to fail**
1. Input aaaa! against ^(a+)+$. The outer + repeats a group; the inner a+ decides how many a's each repetition takes.
2. Try 1: one group takes all four a's. Then the pattern needs the end of the string but finds !. Fail, so backtrack.
3. Try 2: groups aaa + a. Same ! at the end, same failure. Backtrack again.
4. Try 3: aa + aa. Then aa + a + a, a + aaa, and so on. Every way to cut the a's into groups is a separate attempt.
5. Four a's can be cut into groups in 2^3 = 8 ways; n a's in 2^(n-1). Each extra a doubles the work before the engine can say no.

```
const evil = /^(a+)+$/;               // nested quantifier
const safe = /^a+$/;                  // same language, no nesting
for (const n of [20, 22, 24, 26, 28]) {
  const s = "a".repeat(n) + "!";      // almost matches, then fails
  let t = process.hrtime.bigint();
  evil.test(s);
  const evilMs = Number(process.hrtime.bigint() - t) / 1e6;
  t = process.hrtime.bigint();
  safe.test(s);
  const safeMs = Number(process.hrtime.bigint() - t) / 1e6;
  console.log(n, evilMs.toFixed(1) + " ms", safeMs.toFixed(3) + " ms");
}

// Node 22 (n=20 includes warm-up):
// 20 20.4 ms 0.016 ms
// 22 17.5 ms 0.035 ms
// 24 68.7 ms 0.003 ms
// 26 279.9 ms 0.004 ms
// 28 1097.8 ms 0.002 ms
```
*Both patterns accept exactly the same strings. One takes a second on 29 characters.*

**Animation: Time to reject a* followed by ! (measured, Node 22)**
1. From 22 to 28 characters the evil pattern's time grows about 4x for every 2 extra characters: doubling per character, as the cut-counting predicts.
2. Extrapolating the doubling, 40 characters would take over an hour. One request, one CPU core, gone. The safe pattern stays near zero at every length.

**Real case: Cloudflare, 2 July 2019.** Cloudflare, whose network sits in front of many websites as a proxy and content delivery network, deployed a new rule in its WAF (web application firewall) managed rules at 13:42 UTC. The rule, meant to detect cross-site scripting, contained a regular expression that backtracked excessively. CPUs handling HTTP and HTTPS traffic on its network worldwide hit nearly 100 percent, and visitors to Cloudflare sites saw 502 errors for 27 minutes.

John Graham-Cumming of Cloudflare wrote the postmortem (a written account of an incident and its causes). Its appendix isolates the critical part, `.*(?:.*=.*)`, essentially `.*.*=.*`: two greedy `.*` side by side can split the same characters in many ways. Matching `x=x` took 23 steps, `x=xx` 33, `x=xxx` 45, and `x=` followed by 20 x's took 555 steps. A slightly different pattern, `.*.*=.*;` with a semicolon at the end, would have needed 5,353 steps for the same 20 x's.

The review lessons from the postmortem and OWASP:

- **Spot the shape.** A quantifier inside a quantifier (`(a+)+`, `(a*)*`, `(\w+\s?)*`), alternatives that overlap (`(a|a)*`, `(a|ab)*`), or several `.*` in a row. Each gives the engine many ways to split one string.
- **Rewrite** to an equivalent pattern without the ambiguity: `^a+$` instead of `^(a+)+$`.
- **Bound the input** before matching: a 50-character cap turns an exponential worst case into a small one.
- **Use a linear-time engine** where patterns or inputs are untrusted. Go's `regexp` package documentation says its implementation "is guaranteed to run in time linear in the size of the input", something most regex engines do not guarantee. Cloudflare's follow-up actions included switching its WAF to the re2 (Google's linear-time regex library) or Rust regex engines, which give run-time guarantees, and adding performance profiling for every rule to its test suite. Other engines have their own controls: .NET offers `RegexOptions.NonBacktracking` and match timeouts, Python 3.11 added atomic groups and possessive quantifiers, and Ruby 3.2 added `Regexp.timeout`.

> **warn:** Patterns written to *detect* attacks are code too. Cloudflare's outage came from a security rule, deployed globally within seconds because security rules must ship fast. Review regexes in WAF rules, input validators and log parsers with the same care as application code, and test them against long near-miss strings, not only against strings that match.

**Defender view.** *Prevent*: flag nested or overlapping quantifiers in review, cap input length before any regex, prefer linear-time engines for user-supplied patterns, and add a test with a long near-miss input to every security-relevant regex. *Detect*: ReDoS looks like one endpoint pinning CPU while traffic is normal, request latency climbing on specific paths, or worker timeouts in logs; profiling shows time spent inside the regex engine. *Respond*: roll back or disable the rule or pattern (Cloudflare stopped the outage by using a 'global terminate' mechanism to switch the WAF off worldwide at 14:07; CPU was back to normal by 14:09), then find which input triggered it from request logs.

> **key:** A backtracking regex is safe only if every string has few ways to match it. Nested quantifiers and adjacent .* make the number of ways explode, so a short input can take seconds. Rewrite, bound the input, or use a linear-time engine.

**Quiz:** Which pattern is the ReDoS risk when matched against long user input in JavaScript?
A. `^[a-z0-9]{1,32}$`
B. `^\d{3}-\d{4}$`
C. `^(\d+)+$`
D. `^https://example\.com/`

*Answer:* C. `^(\d+)+$`. `(\d+)+` nests one quantifier inside another, so a long run of digits followed by a non-digit has exponentially many ways to fail. The others have bounded or unambiguous structure: each character can be matched in only one way.

**Predict:** A validator uses `/^(\w+\s?)*$/` on a 'full name' field. Product says names are short, so it is fine. What one-line input would you add to the test suite, and what do you expect?

*Answer:* A long run of word characters followed by a character the pattern rejects, for example 40 letters and then `!`. `\w+` and the optional `\s?` let the engine split the letters into words in exponentially many ways before failing, so the test should hang or time out. "Names are short" is true for real users only; an attacker sends whatever length the server accepts. Cap the length and rewrite the pattern, for example `^\w+(\s\w+)*$`, where each space must separate two words.

## Lesson 7: Log4Shell as a review miss: a logger that interpreted its input

A logging library has one job: write a line of text. Suppose it also understood little commands inside the text, such as "insert the value of this environment variable here". Then every string an application logs, including a user name or a browser's `User-Agent` header, would be read as possible commands. Here is that design in ten lines of Python, using a harmless lookup:

```
import os, re

def log(fmt, *args):
    msg = fmt.format(*args)                       # 1. fill in the parameters
    # 2. VULNERABLE: expand env:NAME lookups anywhere in the final message
    msg = re.sub(r"\$\{env:(\w+)\}", lambda m: os.environ.get(m.group(1), ""), msg)
    print(msg)

os.environ["DB_PASSWORD"] = "hunter2"             # a secret in the environment
log("login failed for user={}", "ana")
log("login failed for user={}", "${env:DB_PASSWORD}")   # attacker-chosen username

# output:
# login failed for user=ana
# login failed for user=hunter2
```
*A toy model of the bug class. The secret ends up in the log, where anyone who can read logs sees it.*

Notice what did *not* help: the developer passed the user name as a separate parameter, the safe habit from the injection course. The logger substituted the parameter first and interpreted the result second, so the attacker's text was still interpreted. The fix is to interpret only the developer's format string, never the data:

```
def log(fmt, *args):
    fmt = re.sub(r"\$\{env:(\w+)\}", lambda m: os.environ.get(m.group(1), ""), fmt)
    print(fmt.format(*args))                      # lookups only in the developer's text

log("login failed for user={}", "${env:DB_PASSWORD}")
# output: login failed for user=${env:DB_PASSWORD}
```

**Real case: Log4Shell, CVE-2021-44228.** Log4j 2 is a widely used Java logging library from the Apache Software Foundation (ASF). It supported *lookups*: placeholders in a dollar-and-braces syntax that it replaced with values while logging. One lookup type used **JNDI** (Java Naming and Directory Interface), a Java API for fetching named objects from directory services such as LDAP. NVD's description: JNDI features used in configuration, log messages and parameters did not protect against attacker-controlled LDAP and other JNDI endpoints, so an attacker who could control log messages or log message parameters could execute arbitrary code loaded from LDAP servers. Apache rated it CVSS 10.0, the maximum.

Affected versions ran from 2.0-beta9. From 2.15.0 the behaviour was disabled by default, and from 2.16.0 (and the 2.12.2, 2.12.3 and 2.3.1 security releases) message lookups were removed completely.

**Animation: One logged header becomes a remote code load (advisory level)**
1. The attacker sends an ordinary request with a lookup string in a header the app is known to log, such as User-Agent.
2. The app logs the header as a parameter, exactly as the injection course recommends for SQL. Here that does not help.
3. Log4j sees a JNDI lookup in the formatted message and resolves it by contacting the directory server named in the string, which the attacker runs.
4. The reply points to Java code to load. In vulnerable setups the JVM (Java virtual machine) loads and runs it inside the app.

```
// Java: the logging call in thousands of apps looked like this
private static final Logger log = LogManager.getLogger(Login.class);

void loginFailed(HttpServletRequest req, String user) {
    log.info("Login failed for {} from {}", user, req.getHeader("User-Agent"));
}
// Nothing here is wrong by the usual rules. The sink was inside the library.
```

**Where review could have caught it.** The Cyber Safety Review Board (CSRB), a US government board that investigates major cyber incidents, traced the bug to its origin. In July 2013 a community member asked the Log4j project to add "JNDI Lookup plugin support" and supplied a patch, which the project team reviewed and committed on 18 July 2013 for version 2.0-beta9. The Board concluded that a focused review, performed by someone with sufficient experience of the security implications of adding JNDI support, could have identified the vulnerability, but that such resources were not available to the volunteer developers. The ASF developers told the Board that automated security testing would not have caught it.

The vulnerability lived for eight years, until an engineer on Alibaba Cloud's security team (credited by Apache as Chen Zhaojun) reported it to the ASF on 24 November 2021.

The review question that would have caught it, and that catches its cousins:

**Does this change make a component interpret data it receives?** Lookups in a logger, an expression language in a template, a format string in `printf`, a `jndi:` or `http:` URL a library will fetch: each turns data into an action. When a diff adds such a feature to an API that is called with untrusted data everywhere, every existing caller silently gains a source-to-sink path. The reviewer of the 2013 patch saw a plugin; the right reading was "every logged string can now make the server connect to any directory server and load what it returns".

Ask also: is the new behaviour on by default, can callers turn it off, and does it reach the network?

**Defender view.** *Prevent*: keep an inventory of dependencies (an SBOM, software bill of materials) so you can find `log4j-core` inside other products; upgrade to a current Log4j 2 release; block outbound connections from servers that do not need them, which stops the second step even when the bug exists. *Detect*: request and log lines containing `jndi:` lookups, and unexpected outbound LDAP, RMI (Java Remote Method Invocation) or DNS traffic from application servers. The CSRB report notes that Log4j was often embedded inside other components, which made finding it hard. *Respond*: patch, hunt for signs of earlier exploitation on exposed servers, and rotate secrets those servers held.

> **key:** Parameterising user data protects you only if the component never interprets the final string. When reviewing a feature that adds interpretation (lookups, templates, expressions, fetching URLs) to a widely used API, treat every caller's data as reaching that new sink.

**Quiz:** Why did `log.info("user {}", name)` not protect applications from Log4Shell?
A. Because Java does not support parameterised logging
B. Because the attacker's string was in the format argument, not the parameter
C. Because the JVM ignores parameters in logging calls
D. Because Log4j substituted the parameter and then evaluated lookups in the resulting message

*Answer:* D. Because Log4j substituted the parameter and then evaluated lookups in the resulting message. NVD's description says attackers who controlled log messages or log message parameters could trigger it: lookups were applied to the message after parameters were filled in. That is exactly the order in the Python toy model.

**Quiz:** You are reviewing a 2013-style patch that adds a new lookup type to a logging library. Which review comment best addresses the risk?
A. Add unit tests that the lookup returns the right value for a valid name
B. Lookups are evaluated on logged data, so this lets any logged string trigger a network fetch and code load; make it opt-in and never apply lookups to message data
C. Rename the plugin to make its purpose clearer
D. Document the new syntax in the README

*Answer:* B. Lookups are evaluated on logged data, so this lets any logged string trigger a network fetch and code load; make it opt-in and never apply lookups to message data. The danger is not that the lookup works incorrectly but that it works on attacker-controlled data. Tests of the happy path, naming and documentation do not address that. The CSRB said a focused security review of exactly this addition could have found the flaw.

## Lesson 8: Go: nil maps, data races and the race detector

Go is a memory-safe language from Google: slices are bounds-checked and a garbage collector frees memory, so the overflows and use-after-frees of the memory-safety course do not happen in ordinary Go. Its sharp edges are elsewhere, mostly in **concurrency**. A Go server handles each request in a **goroutine**, a function running concurrently with others in the same address space. (Effective Go says they got their own name because the existing terms, threads, coroutines and processes, convey inaccurate connotations.) Many goroutines touching the same data at once is normal in Go, and so are bugs that appear only when two requests arrive together.

Start with something smaller. A Go **map** is a hash table. Every Go type has a *zero value*, the value a variable has before you assign one, and a map's zero value is `nil`. The specification: "A nil map is equivalent to an empty map except that no elements may be added."

```
package main

import "fmt"

type Cache struct {
	byUser map[string]int
}

func main() {
	var c Cache                  // zero value: byUser is a nil map
	fmt.Println(c.byUser["ana"]) // reading a nil map is fine: prints 0
	c.byUser["ana"] = 1          // writing panics
}

// output (Go 1.24):
// 0
// panic: assignment to entry in nil map

// FIX: construct the map before use, in one place
func NewCache() *Cache { return &Cache{byUser: make(map[string]int)} }
```
*A struct literal or zero value leaves its maps nil. Review every map field for who creates it.*

A **panic** is Go's run-time error that unwinds the goroutine. In a web server it is not usually fatal: the `net/http` documentation says that if a handler panics, the server assumes the effect was isolated to that request, recovers, logs a stack trace and closes the connection. So a nil-map write on a rare code path becomes a request that always fails, and possibly a cheap way to fill error logs. That is a bug, and on a path an attacker can reach on demand, a denial-of-service finding.

Concurrent map writes are worse. The Go FAQ explains that maps were deliberately not made safe for simultaneous use, because most uses do not need it, and admits this "means uncontrolled map access can crash the program". In our test, eight goroutines incrementing one map entry stopped the entire program with `fatal error: concurrent map writes`, not a per-request panic.

```
hits := map[string]int{}
var wg sync.WaitGroup
for i := 0; i < 8; i++ {
	wg.Add(1)
	go func() { // one goroutine per request
		defer wg.Done()
		for j := 0; j < 100000; j++ {
			hits["/login"]++ // unsynchronised map write
		}
	}()
}
wg.Wait()

// output:
// fatal error: concurrent map writes
```
*A shared map written from request handlers without a lock. The runtime detected the conflict and stopped the whole process.*

Maps at least fail loudly. Most races do not. The Go memory model defines a **data race** as a write to a memory location happening concurrently with another read or write to the same location, unless all the accesses are atomic. It also warns that races on multi-word values such as interfaces, maps, slices and strings can lead to arbitrary memory corruption: Go's memory safety assumes a race-free program.

The security-relevant pattern is **check then act**: read a value, decide, then write, with another goroutine able to change the value in between. It is the TOCTOU bug from lesson 4, inside one process.

**Animation: Two withdrawals race on one balance**
1. Two requests arrive at the same moment to withdraw 100 from a balance of 100. Each runs in its own goroutine.
2. Both check balance >= 100. Both see 100, because neither has written yet. Both decide to pay.
3. Both act: two payouts of 100 from a balance of 100. Whether the stored result is 0 or -100 depends on timing; either way, money left twice.
4. With a mutex, the second goroutine waits until the first has checked and written. It then reads 0 and refuses.

Races are hard to see in review and rarely show up in tests, so Go ships a **race detector**: build or test with `-race` and the program records memory accesses and reports conflicting ones as they happen. The Go documentation is careful about its limits: it only finds races that happen at run time, so it cannot find races in code paths that are not executed, and a `-race` binary can use 5 to 10 times more memory and run 2 to 20 times slower. Run your tests with it, and if coverage is thin, run a `-race` build under realistic load.

```
// race/main.go (vulnerable, excerpt)
balance := 100
for i := 0; i < 2; i++ {
	wg.Add(1)
	go func() {
		defer wg.Done()
		if balance >= 100 { // check   (line 15)
			balance -= 100 // then act (line 16)
		}
	}()
}

$ go run -race main.go
==================
WARNING: DATA RACE
Read at 0x00c000192038 by goroutine 6:
  main.main.func1()
      .../race/main.go:15 +0x74

Previous write at 0x00c000192038 by goroutine 7:
  main.main.func1()
      .../race/main.go:16 +0x98
...
==================
balance: 0
Found 1 data race(s)
exit status 66
```
*Real output, paths shortened. Note the program printed a plausible balance: without -race nothing looks wrong.*

```
type Account struct {
	mu      sync.Mutex
	balance int
}

func (a *Account) Withdraw(n int) bool {
	a.mu.Lock()
	defer a.mu.Unlock()
	if a.balance < n { // check and act under one lock
		return false
	}
	a.balance -= n
	return true
}

// go run -race: balance: 0   (no race reported)
```
*Fixed. The lock makes the check and the write one step. In a database, the equivalent is one conditional UPDATE or a transaction.*

Why the fix works: a `sync.Mutex` (mutual exclusion lock) lets only one goroutine at a time run the code between `Lock` and `Unlock`, so no second goroutine can read the balance between the check and the write. Putting the lock and the data in one type, with methods as the only way in, means a reviewer can check every access in one file.

**Defender view.** *Prevent*: in review, for every variable or map shared by handlers, ask which lock protects it; flag check-then-act on shared state; require `go test -race` in continuous integration (CI, running checks automatically on every change). *Detect*: `fatal error: concurrent map writes` or race reports in logs, and business symptoms such as duplicate payouts or negative balances. *Respond*: treat a race on money or permissions as a security bug and reconcile the affected records.

> **key:** Go is memory-safe only for race-free programs. In every diff, find state shared between goroutines (globals, maps in structs, caches) and confirm one lock or channel owns it. Run tests with -race, and remember it only sees the paths your tests execute.

**Quiz:** A Go handler stores sessions in a package-level `map[string]Session` that every request reads and some requests write, with no lock. What is the most serious consequence?
A. The map grows without limit
B. Each request gets its own copy, so writes are lost
C. Concurrent writes can stop the whole server with a fatal error, and racing reads can see corrupted state
D. Nothing, because Go maps are safe for concurrent use

*Answer:* C. Concurrent writes can stop the whole server with a fatal error, and racing reads can see corrupted state. The Go FAQ says uncontrolled map access can crash the program, and our run ended with fatal error: concurrent map writes. The memory model warns races on maps can corrupt memory. Maps are shared by reference, not copied per request.

**Quiz:** A team's tests pass under `go test -race` with no reports. Can they conclude the code is race-free?
A. No, it only reports races on paths the tests actually executed
B. Yes, the detector checks all code statically
C. Yes, as long as the tests ran twice
D. No, because the race detector only works on maps

*Answer:* A. No, it only reports races on paths the tests actually executed. The Go documentation says the detector finds only races that happen at run time, so unexecuted paths are invisible. It is not a static analyser, and it detects races on any memory, not just maps.

## Lesson 9: Go: ignored errors, text/template and Go's review tools

Go has no exceptions for ordinary failures. A function that can fail returns an `error` as its last result, and the caller is expected to check it: `v, err := f(); if err != nil { ... }`. The language lets you throw it away with the blank identifier `_`. When you do, you keep `v`, which is usually the type's zero value: `0`, `""`, `false`, `nil`. Security bugs happen when a zero value means something powerful.

**Animation: An ignored parse error that logs you in as user 0**
1. The user id comes from a request header. Account 0 was the first one created, the administrator.
2. A well-formed header: Atoi parses 7, and the lookup returns ana.
3. A malformed header: Atoi fails and returns 0 plus an error. The error is discarded with _, so id is silently 0.
4. users[0] is the admin account. Invalid input became the most privileged identity.
5. Fixed: the error stops the request, and a missing id is an error too, instead of a zero-value empty string.

The same shape appears with token verification (`claims, _ := parse(tok)`), permission lookups that return `false, err`, and `os.ReadFile` results used after a failure. In review, treat every `_` in an error position as a question: what value is used if this fails, and is that value safe? Real ids should never be 0 or empty if those values are also what failures produce.

**Templates.** Go has two template packages with the same syntax. `text/template` produces text and escapes nothing. `html/template` produces HTML and escapes **contextually**: it works out whether a value lands in HTML text, an attribute, a URL or JavaScript and applies the right encoding for that spot. Its documentation states the security model: template *authors* are trusted, the *data* passed to `Execute` is not.

```
import (
	htmltmpl "html/template"
	texttmpl "text/template"
)

const page = `<p>Hello, {{.}}</p>` + "\n"
name := `<script>alert(1)</script>`
texttmpl.Must(texttmpl.New("t").Parse(page)).Execute(os.Stdout, name)
htmltmpl.Must(htmltmpl.New("h").Parse(page)).Execute(os.Stdout, name)

// output:
// <p>Hello, <script>alert(1)</script></p>
// <p>Hello, &lt;script&gt;alert(1)&lt;/script&gt;</p>
```
*Same template, same data. One import line decides whether this page has an XSS hole.*

So in a Go diff, the import line is a security decision: an HTTP handler that renders with `text/template` is a cross-site scripting finding. The other trap is `template.HTML(s)`, a type that tells `html/template` "this string is already safe HTML, do not escape it". Converting user data to `template.HTML` switches the protection off on purpose; every such conversion needs a reason in review.

**Tools.** Go ships `go vet`, which checks for suspicious constructs such as `Printf` format mistakes and copied locks. For security, two more are common:

- **gosec** (Go Security Checker) inspects source code for security problems by scanning Go's AST and SSA (static single assignment, a compiler form where every variable is assigned once, which makes data flow easy to follow). Recent versions include taint analysis.
- **govulncheck**, from the Go team, reports known vulnerabilities in your dependencies, but only those your code actually reaches: it checks whether your functions transitively call the vulnerable functions.

```
// gosecdemo/main.go (excerpt)
13 func report(w http.ResponseWriter, r *http.Request) {
14 	data, _ := os.ReadFile(filepath.Join("/srv/reports", r.URL.Query().Get("name")))
15 	w.Write(data)
16 }
18 func hello(w http.ResponseWriter, r *http.Request) {
19 	page.Execute(w, r.URL.Query().Get("name"))    // page is a text/template
20 }
26 	http.ListenAndServe(":8080", nil)

$ gosec ./...
main.go:19 - G708 (CWE-94): Server-side template injection via taint analysis:
             (*text/template.Template).Execute (Confidence: HIGH, Severity: HIGH)
main.go:14 - G703 (CWE-22): Path traversal via taint analysis: os.ReadFile
main.go:15 - G705 (CWE-79): XSS via taint analysis: (net/http.ResponseWriter).Write
main.go:26 - G114 (CWE-676): Use of net/http serve function that has no support
             for setting timeouts
main.go:26 - G104 (CWE-703): Errors unhandled
main.go:19 - G104 (CWE-703): Errors unhandled
main.go:15 - G104 (CWE-703): Errors unhandled
```
*gosec installed with go install in November 2026; output trimmed to the findings. Seven issues, all real.*

Read the output as a reviewer, not a scorekeeper. gosec followed the query parameter into `os.ReadFile` and into the template, which a pattern linter like Bandit could not. Its label for line 19 says *template injection*; the real bug is XSS from `text/template`, and the fix is the import, not escaping by hand. And notice what it did *not* report: line 14 discards the `ReadFile` error with `_`, and G104 ("errors unhandled") fires only on errors dropped implicitly. Explicit `_` is treated as a deliberate choice, which is exactly the choice the whoami bug got wrong. Tools find candidates (the errcheck linter does report explicit blank assignments when run with its `-blank` flag); the reviewer decides what each one means.

**Defender view.** *Prevent*: html/template for HTML, no `_` on errors from parsing or auth calls, gosec and govulncheck in CI. *Detect*: log every failed parse of an identity; a request that still succeeds after one means the code failed open. For XSS, `<script` in query strings in access logs. *Respond*: fix the handler, then check what requests with the fallback identity did.

> **key:** Go review checklist: every `_` in an error position (what zero value flows on?), every shared map and variable (which lock?), every map field (who calls make?), html/template for HTML and every template.HTML conversion, and gosec, go vet, govulncheck and go test -race in CI.

**Quiz:** `ok, _ := policy.Allowed(user, "delete")` is followed by `if !ok { return 403 }`. Allowed returns `(false, err)` when the policy service is down. Is this fail-safe?
A. No: ignoring the error is always exploitable
B. Yes, and the error is handled automatically by Go
C. No: Go returns true for booleans on error
D. Yes: on error ok is false, so the request is denied, but the outage is invisible and should still be logged

*Answer:* D. Yes: on error ok is false, so the request is denied, but the outage is invisible and should still be logged. Here the zero value false means deny, so the failure is safe, the opposite of the whoami bug. It is still poor practice: the outage is silent, and a later refactor that flips the meaning of ok would make it fail open. Handle the error explicitly.

**Quiz:** A Go handler renders a user's display name with `html/template`, but the diff wraps the name in `template.HTML(name)` 'so emoji render correctly'. What is the finding?
A. template.HTML marks the string as trusted HTML, so html/template will not escape it, reintroducing XSS
B. None: html/template escapes everything
C. It will fail to compile
D. It only affects text/template

*Answer:* A. template.HTML marks the string as trusted HTML, so html/template will not escape it, reintroducing XSS. template.HTML is the explicit way to tell html/template a value is already safe markup. Applying it to user data switches off the contextual escaping that made html/template safe. Emoji render fine without it.

## Lesson 10: Apple goto fail: one duplicated line in C

In C, an `if` without braces controls exactly one statement: the next one. The compiler ignores indentation completely. So these two lines look like one guarded block but are not:

```
if (x != 0)
    goto fail;
    goto fail;     /* runs every time */
```

`goto fail` jumps to a label named `fail:`, a common C pattern for sending every error to one cleanup block. Reviewers read indentation; compilers read braces. When they disagree, the reviewer is wrong.

**Real case: goto fail, CVE-2014-1266.** In February 2014 Apple shipped iOS 7.0.6 and 6.1.6, and then OS X 10.9.2, to fix a flaw in Secure Transport, Apple's TLS library. NVD's description: the function `SSLVerifySignedServerKeyExchange` did not check the signature in a TLS ServerKeyExchange message, allowing man-in-the-middle attackers to spoof TLS servers.

Some background from crypto-building-blocks: in the Diffie-Hellman key exchanges that TLS used (DHE, ephemeral Diffie-Hellman, and ECDHE, its elliptic-curve version; ephemeral because a fresh key pair is made for each connection), the server sends a fresh key-exchange value and *signs* it with its certificate's private key. That signature is what ties the encrypted session to the certificate. Adam Langley, a Google engineer who works on TLS in Chrome, published the cause the next day, quoting Apple's published source:

```
if ((err = SSLHashSHA1.update(&hashCtx, &serverRandom)) != 0)
    goto fail;
if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
    goto fail;
    goto fail;
if ((err = SSLHashSHA1.final(&hashCtx, &hashOut)) != 0)
    goto fail;
...
fail:
SSLFreeBuffer(&signedHashes);
SSLFreeBuffer(&hashCtx);
return err;
```
*Excerpt quoted in Langley's analysis. The signature check that followed was never reached.*

Langley's explanation: the second `goto fail` is not conditional at all. The code always jumps to the end, and `err` still holds the success value from the last hash update, so signature verification never fails. A network attacker could present the real server's certificate chain and then sign the handshake with a different key, or not sign it at all. Below is a minimal C model with the same structure; it compiles and runs.

**Animation: verify() with a bad signature still returns success**
1. Called with a bad signature (sig_ok = 0). The first hash update succeeds: err = 0, no jump.
2. The second update also succeeds. Its guarded goto is skipped, as it should be.
3. The duplicated line. Indented like the if above it, but outside it: it always runs.
4. The signature check is skipped. Clang reports it as code that will never be executed.
5. verify returns err, which still says success. In the real bug, any signature, or none, was accepted.

```
$ clang -Wall -c gotofail.c                    # Apple clang 21
gotofail.c:11:9: warning: misleading indentation; statement is not part of
      the previous 'if' [-Wmisleading-indentation]
   11 |         goto fail;                   /* the duplicated line */

$ clang -Wall -Wunreachable-code -c gotofail.c
... the same warning, plus:
gotofail.c:12:17: warning: code will never be executed [-Wunreachable-code]
   12 |     if ((err = !sig_ok) != 0)        /* the signature check */
```
*Real output on the full demo file (its line numbers differ from the trace above). Compilers in 2014 were silent with -Wall.*

Would a compiler have caught it in 2014? Langley tested: with `-Wall`, neither GCC 4.8.2 nor Clang 3.3 warned. Clang did have `-Wunreachable-code`, but it was not part of `-Wall`. David A. Wheeler, a software security researcher, found worse: GCC still *accepted* `-Wunreachable-code` but had quietly stopped doing anything with it. The fix came later. GCC 6 (2016) added `-Wmisleading-indentation`, enabled by `-Wall`, and its release notes use CVE-2014-1266 as the example. Modern Clang has the same warning in `-Wall`, as the run above shows.

What else would have caught it? Wheeler's essay lists several independent defences:

- **Warnings as errors** for unreachable code and misleading indentation.
- **Mandatory braces** on every `if`, so a duplicated line sits visibly outside the block.
- **Negative tests**: tests that must *fail*, such as a handshake signed with the wrong key. Langley noted such a test is hard to write because the check is deep in the handshake, and set up a test site that did exactly this, on port 1266 after the CVE number.
- **Code coverage**: the signature check never ran in any test, which coverage tools would show.

And the one closest to this course: Langley wrote that review of each change as it goes in can be effective against these bugs.

```
int verify(int a, int b, int sig_ok) {
    if (update(a) != 0) {
        return -1;
    }
    if (update(b) != 0) {
        return -1;
    }
    if (!sig_ok) {
        return -1;
    }
    return 0;                        /* the only way to say "verified" */
}
// good signature: 0      bad signature: -1

// Duplicate one "return -1;" outside its if, the same slip as goto fail:
// good signature: -1     bad signature: -1    (every test of a good path fails)
```
*Fail-closed structure. The same accidental duplicate now breaks valid connections loudly instead of accepting forged ones silently.*

Why this version is safer, beyond the braces: success is a single explicit statement at the end, and every early exit is failure. In the original, the variable that reported success was set by *unrelated* operations (hash updates), so jumping early returned their success. When we duplicated a line in the fixed shape, valid signatures started failing, which the first ordinary test would catch. Braces alone do not prevent a duplicated `goto`; Langley pointed out that indentation can mislead with braces too. The structure is what makes the slip fail closed.

**Defender view.** *Prevent*: `-Wall -Werror` with misleading-indentation and unreachable-code warnings, a style rule requiring braces, negative tests for every security check (a bad signature, an expired certificate, a wrong host name). *Detect*: almost impossible from logs, since a forged handshake looks like a normal one; coverage reports showing a security check that no test executes are the earliest signal. *Respond*: ship the patch and urge updates, because every client is vulnerable until updated.

> **key:** When reviewing C control flow, read the braces, not the indentation, and ask: if this function exits early, what does it return? A security check must fail closed: the only path to "success" should be the one that passed every check.

**Quiz:** In the original goto fail code, why did the function report success after skipping the signature check?
A. The signature check returned success for every input
B. err still held 0 from the last successful hash update when control jumped to fail:
C. The compiler optimised the check away because of -O2
D. SSLFreeBuffer reset err to 0

*Answer:* B. err still held 0 from the last successful hash update when control jumped to fail:. The jump happened right after a successful update, so err was 0, and fail: just returned it. The check itself was fine; it was never executed. The cleanup calls do not touch err.

**Quiz:** Which single defence would most reliably have caught goto fail before release, according to the sources in this lesson?
A. A longer code freeze before each iOS release
B. Renaming the label from fail to cleanup
C. A negative test that connects to a server whose handshake is signed with the wrong key
D. Running the code under AddressSanitizer

*Answer:* C. A negative test that connects to a server whose handshake is signed with the wrong key. A test that must fail (bad signature) would have passed instead, exposing the bug immediately; Langley built exactly such a test server. AddressSanitizer finds memory errors, and this was a logic error with no bad memory access. Renaming and code freezes change nothing.

## Lesson 11: Heartbleed as a diff: reviewing every field of a message

The memory-safety course explained *how* Heartbleed leaked memory: a TLS heartbeat message carried a length field, and OpenSSL copied that many bytes without checking that the message was really that long. This lesson asks the reviewer's question instead: the bug arrived in one commit, which a second person reviewed. What would you have had to look for to stop it?

The commit is public. OpenSSL commit `4817504`, made on 31 December 2011 by Dr. Stephen Henson, carries the message "Support for TLS/DTLS heartbeats" (DTLS: Datagram TLS, TLS adapted to UDP), "Submitted by: Robin Seggelmann" and "Reviewed by: steve". It touched 20 files. Here is the new function in `ssl/t1_lib.c`, as the reviewer saw it (lines starting with `+` are additions; the logging callback is omitted).

**Animation: Reading the 2011 heartbeat diff with a field checklist**
1. p points at the received record. rrec.length, how many bytes really arrived, exists but this function never reads it.
2. Field 1, hbtype: one byte from the peer. It is only compared with constants below, so any value is harmless.
3. Field 2, payload: two bytes from the peer, up to 65535. The comment says 'read first'; nothing ever compares it with the record length.
4. The tainted length sizes an allocation. The result of malloc is not checked for NULL either: a second, smaller finding.
5. The sink: memcpy copies payload bytes starting at pl. If the peer sent fewer, the copy reads past the record into whatever follows.
6. The copied bytes are sent back to the peer. An out-of-bounds read becomes a leak over the network.

David A. Wheeler's essay on how Heartbleed could have been prevented makes two observations about this review. First, the vulnerable code was reviewed by a human, so merely having a single human reviewer was obviously not enough. Second, Wheeler proposes a cheap variation that would probably have worked: accept a patch only after a review using a checklist that includes "must show that every untrusted data field is validated". The reviewer must name each field from the outside and point to the line that checks it.

Applied to this diff, the checklist has three entries, and one of them has no answer:

**Animation: The field checklist for the heartbeat diff**
1. List every value the code takes from the peer's message. Here: the type byte, the length field and the payload bytes.
2. hbtype is used only in comparisons with two constants, so every value is safe: checked by use.
3. The payload bytes are copied, not interpreted. They are safe once their length is right.
4. The length field decides a memcpy size. Which line compares it with rrec.length? None. The reviewer cannot fill the cell: that is the finding.

The April 2014 fix (shown in the memory-safety course) added exactly the missing rows: discard the record if it is too short to hold the header, and discard it if `1 + 2 + payload + 16` is larger than `rrec.length`, as RFC 6520 section 4 requires. Two comparisons against a fact the code already had.

Wheeler also records how it was found: Neel Mehta's team at Google Security found it on 21 March 2014 *during a source code review*, and engineers at Codenomicon, a Finnish security testing company, found it separately on 2 April 2014 with their Defensics fuzzing tool. Review missed it in 2011 and found it in 2014. The difference was a reviewer who was specifically hunting for this kind of bug.

**Defender view.** *Prevent*: the field checklist on every parser diff, and fuzzing each parser (how Codenomicon found it), under AddressSanitizer in CI. *Detect*: an over-read leaves almost no log trace; alert on records whose claimed length exceeds their real size. *Respond*: patch, then assume leaked memory held secrets: replace keys and certificates, invalidate sessions.

**A second case: Cloudbleed (2017).** Tavis Ormandy of Google Project Zero (Google's team that hunts for vulnerabilities in widely used software) noticed corrupted web pages coming back through Cloudflare. Cloudflare's incident report traced it to an HTML parser generated by Ragel, a tool that turns a grammar into C code. The generated code checked for the end of the buffer like this:

`if ( ++p == pe ) goto _test_eof;`

A bug in Cloudflare's own grammar let the pointer `p` jump *over* the end, so `p` never equalled `pe` and the parser kept reading other memory into the pages it served. The report: had the check used `>=` instead of `==`, jumping over the end would have been caught. In the worst period, 13 to 18 February 2017, about 1 in every 3,300,000 HTTP requests through Cloudflare could leak memory, and some leaked pages had been cached by search engines.

```
/* Count escape pairs like "\n": a backslash consumes two bytes. */
int count_escapes(const char *buf, size_t len) {
    const char *p = buf, *pe = buf + len;
    int n = 0;
    while (p != pe) {                 /* VULNERABLE: equality end check */
        if (*p == '\\') { n++; p += 2; }
        else p += 1;
    }
    return n;
}
/* input "ab\" (3 bytes, ends with a lone backslash), clang -fsanitize=address:
==26211==ERROR: AddressSanitizer: heap-buffer-overflow ...
READ of size 1 at 0x6020000000d4 thread T0
0x6020000000d4 is located 1 bytes after 3-byte region */

    while (p < pe) {                  /* FIXED: stops even after a jump */
/* same input: prints 1, no error */
```
*A small model of the Cloudbleed shape: a step of 2 jumps from pe - 1 to pe + 1, and != never becomes false.*

> **key:** Field checklist for any parser diff: list every value taken from outside, and for each one point to the line that validates it against a fact the code controls (the real buffer length, a maximum). An empty cell is a finding. For pointer loops, end checks use < or >=, never == or !=.

**Quiz:** In the 2011 diff, which comparison was missing?
A. hbtype against TLS1_HB_REQUEST
B. padding against 16
C. buffer against NULL only
D. payload (plus header and padding) against s->s3->rrec.length

*Answer:* D. payload (plus header and padding) against s->s3->rrec.length. The payload length came from the peer and decided the memcpy size, while rrec.length recorded how many bytes really arrived. The fix compared exactly these. The NULL check on malloc is a real but secondary finding; hbtype and padding were not attacker-sized.

**Quiz:** Why did Cloudflare's report say `>=` would have prevented Cloudbleed even though the grammar bug would still exist?
A. Because >= is faster than ==
B. Because a pointer that jumps past the end still satisfies p >= pe, so the parser stops instead of reading on
C. Because >= prevents the pointer from moving
D. Because Ragel only supports >=

*Answer:* B. Because a pointer that jumps past the end still satisfies p >= pe, so the parser stops instead of reading on. An equality check only fires if the pointer lands exactly on the end. If it skips over, == is never true. An ordering check is true for every position at or past the end, so it fails safe even when another bug moves the pointer too far.

## Lesson 12: C review checklist: strings, sizes and return values

The memory-safety course taught the bug classes: overflows, off-by-ones, integer overflow, signedness. In review you meet them as small, familiar-looking lines. This lesson is a checklist of the shapes that hide them, each with a real run. Start with a line that looks careful because it uses a length-limited copy:

`strncpy(dst, src, sizeof(dst));`

Inside a function that received `char *dst`, `sizeof(dst)` is the size of the *pointer* (8 bytes on a 64-bit machine), not of the buffer the caller owns. An array passed to a function *decays* to a pointer, and the size information is lost.

```
void set_name(char *dst, const char *src) {
    strncpy(dst, src, sizeof(dst));   /* sizeof a pointer, not the buffer */
    dst[sizeof(dst) - 1] = '\0';
}

int main(void) {
    char name[32];
    set_name(name, "Ana Lovelace-Byron");
    printf("[%s]\n", name);
}

$ clang -Wall -Wextra sizeofptr.c
warning: 'strncpy' call operates on objects of type 'char' while the size is
         based on a different type 'char *' [-Wsizeof-pointer-memaccess]
$ ./sp
[Ana Lov]
```
*Here the result is only truncation, because the real buffer is bigger than 8. With a 4-byte buffer the same line would overflow it.*

Fix: pass the size with the pointer (`void set_name(char *dst, size_t cap, const char *src)`) and copy with `snprintf(dst, cap, "%s", src)`. Then check the *return value*, which is the next trap. `snprintf` returns the number of characters it *would* have written if the buffer were big enough, not the number it wrote. Code that builds a string piece by piece and adds the return value to an offset walks off the end the moment one piece is truncated.

```
char buf[16];
setvbuf(stdout, NULL, _IONBF, 0);     /* print before the crash */
size_t used = 0;
const char *parts[] = {"user=ana;", "role=reader;", "team=ops;"};
for (int i = 0; i < 3; i++) {
    int n = snprintf(buf + used, sizeof buf - used, "%s", parts[i]);
    printf("i=%d n=%d used=%zu\n", i, n, used + n);
    used += n;          /* n is the length it WANTED to write */
}

$ clang -fsanitize=address -g snp.c && ./snp
i=0 n=9 used=9
i=1 n=12 used=21
==57552==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x00016fad2255
WRITE of size 9 at 0x00016fad2255 thread T0
    #5 ... in snprintf
    #6 ... in main snp.c:9
```

**Animation: How a truncated snprintf walks off the buffer**
1. Part 0 fits: 9 characters plus the terminating NUL. snprintf returns 9, used becomes 9.
2. Part 1 needs 12 characters but only 7 bytes remain. snprintf writes role=r plus NUL, yet returns 12. used becomes 21, past the end.
3. Part 2: the size argument is 16 - 21 in size_t arithmetic, which wraps to a huge number. snprintf believes it has room and writes 9 bytes at buf + 21.

```
for (int i = 0; i < 3; i++) {
    int n = snprintf(buf + used, sizeof buf - used, "%s", parts[i]);
    if (n < 0 || (size_t)n >= sizeof buf - used) {   /* error or truncated */
        printf("stopped at part %d: buffer full\n", i);
        break;
    }
    used += (size_t)n;
}
printf("[%s]\n", buf);

// output:
// stopped at part 1: buffer full
// [user=ana;role=r]
```
*Fixed: a return value greater than or equal to the space left means truncation, so stop before the offset passes the end.*

Why the fix works: the code compares the return value with the space it actually offered, which is the documented way to detect truncation, and never lets `used` exceed the buffer. Silently continuing with a cut-off `role=r` could itself be a logic bug, so decide whether truncation fails the request.

The rest of the checklist, each a shape you have now seen run:

1. **Every copy has a destination size that travels with the pointer.** `sizeof` on a parameter is a red flag.
2. **Suspect functions**: `gets`, `strcpy`, `strcat`, `sprintf`; `strncpy` (may leave no terminator); `strncat` (see below).
3. **Return values are checked**: `malloc` and `calloc` (NULL), `snprintf` (truncation), `read` and `recv` (fewer bytes than asked, or -1).
4. **Sizes are computed safely**: no unchecked `count * size` (use `calloc` or `__builtin_mul_overflow`), no `int` length passed to a `size_t` parameter without a negative check.
5. **Lengths from input are compared with real lengths** (the Heartbleed row).
6. **Pointer loops stop with `<`**, not `!=` (the Cloudbleed row).

**Predict:** A diff adds `char out[64]; strncat(out, user, sizeof out);` after `out` already holds a 20-character prefix. Is the size argument right?

*Answer:* No. `strncat`'s size argument is the maximum number of characters to *append*, not the total buffer size, and it always adds a terminator after them. With 20 characters already in `out`, appending up to 64 more plus the terminator can write 85 bytes into a 64-byte array. The correct bound is `sizeof out - strlen(out) - 1`, which is easy to get wrong, so most style guides prefer `snprintf` with an explicit offset and the truncation check from this lesson.

> **key:** For every C copy, ask three things: where does the destination size come from (never sizeof of a parameter), where does the copy length come from (never unchecked input), and is the function's return value checked (snprintf truncation, malloc NULL, short reads). Defender view: run tests and fuzzers under AddressSanitizer in CI; in production, fortify and stack-protector aborts in crash logs (lesson 13) are real overflows, not flaky crashes.

**Quiz:** `int n = snprintf(p, room, "%s", s);` returns 40 when `room` is 16. What happened?
A. snprintf wrote 40 bytes and overflowed
B. snprintf failed and wrote nothing
C. snprintf wrote 15 characters plus a terminator; 40 is the full length it wanted
D. The return value is undefined when truncating

*Answer:* C. snprintf wrote 15 characters plus a terminator; 40 is the full length it wanted. C's snprintf never writes more than room bytes (including the terminator) and returns the length the full output would have had. A return value of room or more is the standard signal of truncation.

**Quiz:** Which line has the bug a reviewer should flag?
A. `void g(char d[32]) { memcpy(d, s, sizeof(d)); }`
B. `void f(char *d, size_t cap) { snprintf(d, cap, "%s", s); }`
C. `char b[32]; fgets(b, sizeof b, stdin);`
D. `p = calloc(count, sizeof *p); if (!p) return -1;`

*Answer:* A. `void g(char d[32]) { memcpy(d, s, sizeof(d)); }`. A parameter written as char d[32] is still a pointer, so sizeof(d) is 8, not 32: the copy length is wrong (and clang's -Wsizeof-array-argument warns). The other lines take the size from the real buffer or check the result.

## Lesson 13: Compiler warnings and hardening flags a C reviewer should demand

Several bugs in this course were caught by the compiler once the right option was on: goto fail by `-Wmisleading-indentation`, the memory-safety course's format string bug (shown again below) by `-Wformat-security`, `sizeof` on a pointer by `-Wsizeof-pointer-memaccess`. So the build configuration is code to review too. A diff that turns warnings off is a security change, even if it touches no C file.

The reference list is the **Compiler Options Hardening Guide for C and C++** from the OpenSSF (Open Source Security Foundation, a Linux Foundation project). It splits options into two kinds:

- **Compile-time checks**: warnings that find likely defects before the program runs.
- **Run-time protection**: options that add checks or change the binary so that bugs which slip through are harder to exploit.

```
#include <stdio.h>

void log_msg(const char *msg) {
    printf(msg);                          /* format string from caller */
}

int role_level(int role) {
    int level = 0;
    switch (role) {
    case 1: level = 1;                    /* forgot break */
    case 2: level = 9; break;
    }
    return level;
}

unsigned short frame_len(unsigned int total) {
    return total;                         /* silently truncates */
}

$ clang -c flags.c
flags.c:4:12: warning: format string is not a string literal (potentially insecure) [-Wformat-security]
1 warning generated.

$ clang -O2 -Wall -Wformat=2 -Wconversion -Wimplicit-fallthrough \
        -Werror=format-security -c flags.c
flags.c:4:12: error: format string is not a string literal (potentially insecure) [-Werror,-Wformat-security]
flags.c:11:5: warning: unannotated fall-through between switch labels [-Wimplicit-fallthrough]
flags.c:17:12: warning: implicit conversion loses integer precision: 'unsigned int' to 'unsigned short' [-Wimplicit-int-conversion]
2 warnings and 1 error generated.
```
*Apple clang 21. Default flags report one problem; part of the OpenSSF set reports three and refuses to build the worst.*

Three bugs, three security stories. The format string is the memory-safety course's CWE-134, now a build failure. The missing `break` gives role 1 the level of role 2, a privilege bug no memory tool would notice. The truncation from `unsigned int` to `unsigned short` is how a length of 70,000 becomes 4,464 (lesson 15 shows the same conversion in Rust). None of them stopped the default build.

**Animation: OpenSSF options and what each one buys**
1. Compile-time warnings sit on the left: they find bugs before anything runs, at no run-time cost.
2. Werror turns chosen warnings into build failures, so a finding cannot be merged by accident.
3. Run-time protections sit on the right. They do not remove a bug; they stop the program, or make exploiting the bug much harder, when it fires.
4. A build-file diff that removes any box on this map is a security finding, whatever its commit message says.

The run-time options in the guide's recommended set, in one line each (the course *Exploit mitigations: ASLR, DEP, canaries and CFI* explains the mechanisms):

- `-D_FORTIFY_SOURCE=3`: replaces calls such as `memcpy` and `strcpy` with checked versions where the compiler can work out the destination size; level 3 also handles sizes known only as expressions. Needs `-O1` or higher.
- `-fstack-protector-strong`: puts a guard value (canary) before saved return data and aborts if it changed.
- `-fstack-clash-protection`: adds run-time checks that variable-size stack allocations are valid.
- `-fPIE -pie`: builds a position-independent executable, so address space layout randomisation can move it.
- `-Wl,-z,relro -Wl,-z,now` and `-Wl,-z,noexecstack`: linker options that make relocation tables read-only and the stack non-executable.
- For production code the guide adds `-ftrivial-auto-var-init=zero` (start uninitialized locals at zero) and `-fno-strict-overflow`, among others. The recommended set also has `-fcf-protection=full` (x86-64) or `-mbranch-protection=standard` (64-bit Arm) for control-flow protection, and `-D_GLIBCXX_ASSERTIONS` for bounds checks in the C++ standard library. The `-Wl,-z` options and `checksec` apply to ELF binaries (Linux and similar), not to Apple's Mach-O files; on Windows, the MSVC counterparts include `/GS`, `/guard:cf` and `/DYNAMICBASE`.

```
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
-set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wextra -Werror=format-security")
-add_compile_options(-D_FORTIFY_SOURCE=3 -fstack-protector-strong)
+set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wno-format-security")
+# fortify breaks the vendored parser build, disable for now
```
*A real-looking build diff. Commit message: 'fix CI build'. Review comment: this removes two protections; fix the parser warnings instead.*

How to review a diff like that: the parser that "breaks" under fortify is probably the code that most needs it, since fortify failures and format-security errors are usually real bugs. Ask for the specific warning, fix the code, and if a third-party file truly cannot be fixed, scope the exception to that one file. The OpenSSF guide also advises using blanket `-Werror` during development but not in source you distribute (it ties the build to specific compiler versions), while selective forms such as `-Werror=format-security` are fine everywhere.

**Defender view.** *Prevent*: put the hardening flags in the shared build configuration and fail CI when they disappear; on Linux, tools that inspect compiled binaries, such as `checksec`, can confirm the protections are present in the *output*, not just in the build file. *Detect*: a fortify or stack-protector abort in production (messages such as "buffer overflow detected" or "stack smashing detected" in crash logs) means a real overflow fired. *Respond*: treat each such abort as a vulnerability report, not a flaky crash.

> **key:** Warnings find bugs; hardening flags limit the damage of the bugs you missed. Review build files like code: a change that removes either, or adds -Wno-format-security or -fno-stack-protector, needs the same scrutiny as a change to authentication.

**Quiz:** Which statement about `-D_FORTIFY_SOURCE=3` is correct?
A. It removes buffer overflow bugs from the source code
B. It is a warning flag with no run-time effect
C. It only works in debug builds with -O0
D. It adds compile-time and run-time checks to unsafe libc calls where the compiler can determine buffer sizes, and needs optimisation enabled

*Answer:* D. It adds compile-time and run-time checks to unsafe libc calls where the compiler can determine buffer sizes, and needs optimisation enabled. The OpenSSF guide describes it as fortifying sources with compile-time and run-time checks for unsafe libc usage and buffer overflows, requiring -O1 or higher. It turns some overflows into aborts; the bug is still in the code.

**Quiz:** A pull request titled 'silence noisy warnings' adds `-Wno-implicit-fallthrough` to the build. What should the reviewer ask for?
A. The list of switch statements that warned, each fixed with a break or marked as intentional fall-through
B. Nothing: fall-through warnings are style only
C. Replace it with -w to silence all warnings
D. Move the flag to the release build only

*Answer:* A. The list of switch statements that warned, each fixed with a break or marked as intentional fall-through. Each warning is a switch where a missing break may give one case another's behaviour, as role_level showed. Intentional fall-through can be annotated so the warning stays on for new code. Silencing all warnings hides the next goto fail.

## Lesson 14: Rust: what safe Rust promises, and reviewing unsafe

Recall from the memory-safety course: Rust's ownership rules and borrow checker reject use-after-free and dangling references at compile time, and indexing is bounds-checked at run time. Those guarantees hold for **safe Rust**. Some code cannot be written within those rules (talking to hardware, calling C, building fast data structures), so Rust has an escape hatch: the `unsafe` keyword.

The Rust book lists exactly five extra abilities, which it calls *unsafe superpowers*: dereference a raw pointer, call an unsafe function or method, access or modify a mutable static variable, implement an unsafe trait, and access fields of unions. It also stresses that `unsafe` does not turn off the borrow checker or Rust's other checks. What it does is shift responsibility: inside the block, the *programmer* promises that the rules hold.

The promise has a precise name. A function is **sound** if no caller using only safe code can cause undefined behaviour, whatever arguments it passes. An unsafe block is usually correct only because of checks in the safe code around it. So the review question is never "is this unsafe line right?" but "does the surrounding safe code guarantee everything this unsafe line assumes, for every possible input?"

`get_unchecked(i)` is an unsafe method that reads `slice[i]` without the bounds check. Its precondition is `i < len`. Here is a safe-looking function that forgets to establish it:

```
/// Returns the byte at `i` in a record.
pub fn byte_at(record: &[u8], i: usize) -> u8 {
    unsafe { *record.get_unchecked(i) } // UNSOUND: nothing checks i < len
}

/// Fixed: the safe function proves the precondition first.
pub fn byte_at_fixed(record: &[u8], i: usize) -> Option<u8> {
    if i < record.len() {
        // SAFETY: i < record.len() was checked on the line above.
        Some(unsafe { *record.get_unchecked(i) })
    } else {
        None
    }
}

// test: byte_at(&[1, 2, 3, 4], 6)
// debug build (rustc 1.90):
//   unsafe precondition(s) violated: slice::get_unchecked requires that the
//   index is within the slice
//   This indicates a bug in the program. This Undefined Behavior check is
//   optional, and cannot be relied on for safety.
// release build: undefined behaviour; in our run the process died with SIGTRAP (the signal a trap instruction raises)
```
*byte_at is a public safe function, so any caller can trigger undefined behaviour. That makes it unsound, even though nobody wrote 'unsafe' at the call site.*

The debug-build message says it plainly: that check is optional and cannot be relied on. The call is undefined behaviour in every build; debug builds happen to check the precondition, and release builds do not. In our test the optimiser turned it into a crash; with a different index or build it could just as well return a neighbouring byte.

Tools help a reviewer find and judge unsafe code:

- **Clippy**, Rust's official linter, has a lint `undocumented_unsafe_blocks` that flags unsafe blocks without a `// SAFETY:` comment explaining why the operations inside are sound. On the code above it flagged `byte_at` and accepted `byte_at_fixed`.
- **Miri**, a Rust interpreter, runs tests and detects undefined behaviour, including out-of-bounds accesses, use-after-free and data races, in unsafe code that fails to uphold its safety requirements.
- `#![forbid(unsafe_code)]` at the top of a crate (a Rust package, the unit that Cargo, Rust's build tool and package manager, compiles) makes any unsafe block a compile error, for crates that should never need one.

```
$ cargo clippy -- -W clippy::undocumented_unsafe_blocks
warning: unsafe block missing a safety comment
 --> src/lib.rs:3:5
  |
3 |     unsafe { *record.get_unchecked(i) } // UNSOUND: nothing checks i < len
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  |
  = help: consider adding a safety comment on the preceding line
```

**Real case: CVE-2021-31162, a double free in Rust's standard library.** In March 2021 a GitHub user reported that `Vec::from_iter`, in a specialised fast path that reuses a vector's memory, could free an element twice. NVD's summary: in the standard library before Rust 1.52.0, a double free can occur in `Vec::from_iter` if freeing an element panics.

Two terms. **Drop** is Rust's cleanup step: when a value goes out of scope, its `drop` code runs and frees what it owns. A **panic** that happens during cleanup *unwinds*: Rust keeps dropping the remaining values on the way out. The report explained that the internal `drop_remaining()` dropped elements before updating its record of which elements remained, so when a later drop panicked, unwinding dropped the already-dropped elements again. The proof of concept began with `#![forbid(unsafe_code)]`: the reporter's program contained no unsafe code at all.

**Animation: CVE-2021-31162: how a panicking drop freed an element twice**
1. A vector holds two elements: A owns a heap box, B panics when dropped. The specialised from_iter path must drop the elements it no longer needs.
2. drop_remaining() drops A, freeing its box. Its record of remaining elements has not been updated yet: it still lists A as live.
3. Dropping B panics. Rust unwinds and, to avoid leaks, drops everything the record still lists as live.
4. The record says A is live, so A's box is freed a second time: a double free, reached from safe code. The fix updated the record before dropping.

The lessons for reviewing unsafe Rust:

1. **Safe Rust is only as safe as the unsafe code beneath it**, including the standard library and every dependency. A crate with no unsafe of its own can still hit undefined behaviour through one that has some.
2. **Panic safety**: unsafe code must leave its data consistent at every point where something it calls might panic, because unwinding will run more code over that data. Update bookkeeping *before* the operation that can panic.
3. **Keep unsafe small and wrapped** in a safe API whose checks make it sound, and document the invariant in a `SAFETY` comment a reviewer can verify.

Google's Android team, writing in November 2025, described the same practice: unsafe code cannot be banned in an operating system, so they train developers in soundness, safety comments and encapsulating unsafe code in safe abstractions.

**Defender view.** Prevent with forbid(unsafe_code) and Miri in CI; detect by tracking advisories for std and your crates (RustSec, the Rust security advisory database); respond by upgrading and rebuilding; in CI, cargo-audit checks `Cargo.lock` against RustSec, cargo-deny adds licence and source policy, and cargo-geiger counts `unsafe` code in dependencies.

> **key:** Review unsafe Rust as C, with one question: can any input from safe code make this block break its preconditions? Require a SAFETY comment that names the check, keep the block tiny, think about panics in the middle, and run the tests under Miri.

**Quiz:** A crate exposes `pub fn get(&self, i: usize) -> &T { unsafe { self.items.get_unchecked(i) } }`. What is the review finding?
A. None: the code compiles, so the borrow checker proved it safe
B. The function is unsound: safe callers can pass any i and cause an out-of-bounds read
C. It should use a raw pointer instead of get_unchecked
D. It needs #![forbid(unsafe_code)]

*Answer:* B. The function is unsound: safe callers can pass any i and cause an out-of-bounds read. unsafe does not make the compiler check the precondition i < len; the programmer must. A public safe function that lets callers violate it is unsound. Check i < self.items.len() first, or simply use self.items[i]. forbid(unsafe_code) would reject the code rather than fix it.

**Quiz:** The CVE-2021-31162 proof of concept contained `#![forbid(unsafe_code)]`. What does that show?
A. The attribute does not work
B. Rust has no memory safety guarantees
C. Undefined behaviour can come from unsafe code in libraries you call, including std, not just your own
D. Panics are always memory errors

*Answer:* C. Undefined behaviour can come from unsafe code in libraries you call, including std, not just your own. forbid(unsafe_code) guaranteed the program itself had no unsafe blocks; the double free was inside the standard library's own unsafe implementation of Vec::from_iter. The guarantee covers your code, and relies on the soundness of everything beneath it.

## Lesson 15: Rust: FFI boundaries, release-mode overflow and panics

Safe Rust removes memory bugs, not logic bugs. Three Rust-specific traps show up in reviews of otherwise safe code: integer arithmetic that behaves differently in debug and release builds, calls into C across the **FFI** (foreign function interface, the mechanism for calling functions written in another language), and panics that an attacker can trigger on purpose.

Start with arithmetic. The Rust book: in debug builds, integer overflow makes the program panic; in release builds (`--release`), Rust does not check and instead performs two's complement wrapping, so a `u8` value of 256 becomes 0. Cargo's default release profile sets `overflow-checks = false`. Separately, the `as` operator converts between integer types by silently truncating, in every build.

```
// A length field read from a packet, as in many parsers
fn total_len(header: u16, payload: u16) -> u16 {
    header + payload // overflow: panics in debug, wraps in release
}

fn main() {
    let claimed: u32 = 70_000;
    let as_u16 = claimed as u16; // `as` silently truncates
    println!("70000 as u16 = {}", as_u16);
    println!("checked: {:?}", 65_000u16.checked_add(1_000));
    println!("total = {}", total_len(65_000, 1_000));
}

$ cargo run                       $ cargo run --release
70000 as u16 = 4464               70000 as u16 = 4464
checked: None                     checked: None
thread 'main' panicked at         total = 464
src/main.rs:3:5:
attempt to add with overflow
```
*Real output, rustc 1.90. The tests (debug) would catch the overflow; production (release) computes 464 and carries on.*

In safe Rust a wrong length usually cannot corrupt memory, because every index is still checked. But it can still be a security bug: a size limit that wraps lets an oversized message through, a quota that wraps resets to zero, an offset that wraps reads the wrong record. And if the wrapped value reaches `unsafe` code or C, it is a memory bug again.

What to ask for in review:

- `checked_add`, `checked_mul` and friends (returning `None` on overflow) wherever a value from input feeds arithmetic, or `saturating_*` where clamping is the intended behaviour.
- `u16::try_from(x)` instead of `x as u16`, so an out-of-range value becomes an error rather than a different number.
- Optionally `overflow-checks = true` in the release profile for code that parses untrusted input, accepting a small speed cost.

**Animation: What to check where Rust calls C**
1. Safe Rust on the left, a C library on the right. The extern block in between is unsafe: the compiler cannot see what the C code does.
2. Strings: C expects a NUL-terminated char pointer. A Rust &str has a length and may contain a NUL byte, which C would treat as the end.
3. Lifetimes: a pointer passed to C must stay valid as long as C uses it. If C keeps it after the call returns, Rust may already have freed it.
4. Ownership: memory must be freed by the allocator that made it. CString::from_raw on a C-allocated string is undefined behaviour; calling it twice is a double free.
5. Lengths and errors: every size C returns or receives is checked, and C error codes become Rust errors. Each box needs a SAFETY comment.

```
use std::ffi::{c_char, CString};

unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize; // from the C library
}

fn c_len(name: &str) -> Result<usize, String> {
    // CString adds the terminating NUL and refuses interior NULs
    let c = CString::new(name).map_err(|e| e.to_string())?;
    // SAFETY: c is a valid NUL-terminated string that outlives the call.
    Ok(unsafe { strlen(c.as_ptr()) })
}

fn main() {
    println!("{:?}", c_len("ana"));
    println!("{:?}", c_len("admin\0.txt"));
}

// output:
// Ok(3)
// Err("nul byte found in provided data at position: 5")
```
*CString enforces the C string contract at the boundary. Passing name.as_ptr() from a &str instead would hand C bytes with no terminator.*

Why the interior NUL matters: if Rust checked that a file name ends in `.txt` and then passed `admin` NUL `.txt` to a C function, C would stop at the NUL and open `admin`. Validating in one language and using in another, with different rules about where a string ends, is a classic boundary bug. `CString::new` turns the mismatch into an error.

**Panics as denial of service.** `unwrap()` and `expect()` say "this cannot fail; if it does, panic". On input from outside, it can fail whenever the attacker likes. Indexing `v[i]` with an attacker's `i` panics the same way. Depending on the server framework, a panic kills a request, a worker thread or the whole process; since Rust 1.81, a panic that reaches the edge of an `extern "C"` function aborts the whole process instead of unwinding into C, as every panic does in a build with `panic = "abort"`.

**Defender view.** *Prevent*: checked arithmetic, try_from and no unwrap on input, enforced with Clippy lints such as `unwrap_used` and `cast_possible_truncation` in CI. *Detect*: the same panic message repeating in service logs from one route means someone is feeding it bad input. *Respond*: return an error for that input, and make sure one panic cannot stop the whole process.

```
fn page_size(param: &str) -> usize {
    param.parse().unwrap() // VULNERABLE: bad input panics the handler
}

fn page_size_fixed(param: &str) -> usize {
    param.parse::<usize>().ok().filter(|n| (1..=100).contains(n)).unwrap_or(20)
}

// page_size_fixed("ten")        20
// page_size_fixed("100000000")  20   (also capped: no huge pages)
// page_size("ten")
// thread 'main' panicked at src/bin/page.rs:2:19:
// called `Result::unwrap()` on an `Err` value: ParseIntError { kind: InvalidDigit }
```

> **key:** Rust review checklist beyond unsafe: arithmetic on input uses checked_* or try_from, not + or as; every FFI call has a SAFETY comment covering NUL termination, pointer lifetime, ownership and lengths; and no unwrap, expect or unchecked index on anything an attacker controls.

**Quiz:** A Rust parser computes `let end = offset + len;` with both values from a file, then uses `&buf[offset..end]`. In a release build, a huge `len` makes `end` wrap to a small number. What happens?
A. Memory corruption, as in C
B. Rust silently returns the whole buffer
C. The compiler rejects the code
D. The slice has end < offset, so slicing panics: a denial of service, not an out-of-bounds read

*Answer:* D. The slice has end < offset, so slicing panics: a denial of service, not an out-of-bounds read. Release builds wrap the addition, but slicing is still bounds-checked, and a range whose end is before its start panics. Safe Rust turns the C-style overflow into a crash. Use checked_add and return an error instead, so the bad file is rejected cleanly.

**Quiz:** Which FFI call is correct for passing a Rust string to a C function that expects a NUL-terminated string?
A. `f(name.as_ptr() as *const c_char)` with `name: &str`
B. `let c = CString::new(name)?; unsafe { f(c.as_ptr()) }`
C. `unsafe { f(CString::new(name).unwrap().into_raw()) }` and never free it
D. `unsafe { f(name.to_string().as_ptr() as *const c_char) }`

*Answer:* B. `let c = CString::new(name)?; unsafe { f(c.as_ptr()) }`. A &str or String has no terminating NUL, so C would read past its end. into_raw without a matching from_raw leaks memory, and unwrap panics on interior NULs. Binding the CString to a variable keeps it alive for the call and guarantees exactly one terminator.

## Lesson 16: Memory-safe roadmaps: CISA's guidance and Android's numbers

Lessons 10 to 15 reviewed memory bugs one line at a time. Governments and large vendors now argue that line-by-line review cannot keep up, and that the bigger lever is *which language new code is written in*. A reviewer meets this argument in practice as policy: "new parsers must be in Rust", "this C module needs an exception". This lesson gives the sources behind those policies.

The memory-safety course introduced **The Case for Memory Safe Roadmaps** (December 2023), from CISA (the US Cybersecurity and Infrastructure Security Agency), the NSA, the FBI and partner agencies, which asks software makers to publish a *memory safe roadmap*: a dated plan for moving to memory-safe languages (MSLs). Two later documents made it sharper.

**Product Security Bad Practices** (CISA and FBI; version 1.0 October 2024, version 2.0 January 2025) lists practices the agencies consider exceptionally risky for software used in critical infrastructure. Its first entry: developing *new* product lines in a memory-unsafe language such as C or C++, where readily available memory-safe alternatives could be used, is dangerous. For *existing* products, it recommended publishing a memory safety roadmap by the end of 2025, prioritising network-facing code and code that handles sensitive functions, and it suggests a sequence: write new components in MSLs while adding hardware or compiler controls to the old ones. The same document also names SQL injection and command injection as bad practices.

**Memory Safe Languages: Reducing Vulnerabilities in Modern Software Development** (CISA and NSA, 24 June 2025) addresses the obstacles to adoption and recommends language-level protections, library support, robust tooling and developer training.

**The evidence: Android.** Google's Android team has published the share of Android's vulnerabilities that are memory safety bugs for several years. In September 2024, Jeff Vander Stoep (Android) and Alex Rebert (Google Security Foundations) reported that the share fell from 76 percent in 2019 to 24 percent in 2024, as development of *new* code shifted to memory-safe languages. Their explanation is that **vulnerabilities decay exponentially**: most live in recent code, and old code gets safer as bugs are found and fixed. Using measured vulnerability lifetimes, 5-year-old code has a 3.4x to 7.4x lower vulnerability density than new code. So you do not need to rewrite everything: stop adding new memory-unsafe code, and the total falls.

In November 2025 the team reported that memory safety vulnerabilities fell *below 20 percent* of Android's total for the first time.

**Animation: Memory safety bugs as a share of Android vulnerabilities**
1. 2019: 76 percent, close to the roughly 70 percent seen at Microsoft and in Chromium. Android began moving new development to memory-safe languages around this time.
2. 2022: 35 percent, the first year memory safety bugs were not a majority (Android 13 blog, December 2022).
3. 2024: 24 percent, while most of Android's code was still C and C++. Most bugs live in new code, and new code was increasingly memory-safe. 2025 fell below 20 percent.

Google's November 2025 post adds numbers a reviewer will hear quoted:

- **Density.** With roughly 5 million lines of Rust in the Android platform and one potential memory safety vulnerability found (and fixed before release), Google estimates 0.2 vulnerabilities per million lines of Rust, against close to 1,000 per million lines in its historical C and C++: more than a 1000x reduction.
- **Review cost.** Rust changes needed about 20 percent fewer revisions and 25 percent less time in code review, with about a 4x lower rollback rate than C++ for medium and large changes.
- **Unsafe.** About 4 percent of the Rust is inside `unsafe` blocks, and the team's data suggests it is less buggy per line than C and C++, partly, it suggests, because unsafe blocks get extra scrutiny.

The near miss: **CVE-2025-48530**, a linear buffer overflow in CrabbyAVIF (a Rust image decoder), was caught before any public release. Google says Android's Scudo hardened allocator made it non-exploitable: guard pages around its secondary allocations turn the overflow into a crash.

**Animation: Estimated memory safety vulnerabilities per million lines (Android)**
1. Historical C and C++ in Android: close to 1,000 memory safety vulnerabilities per million lines, Google's figure.
2. Android's Rust: 0.2 per million lines, an estimate from one near miss in about 5 million lines. The bar is too small to see at this scale, which is the point.

> **warn:** Read the numbers as Google states them: one vendor, its own code, its own counting, and an estimate built on a single near miss. Correlation is not proof, as the [2022 post](https://security.googleblog.com/2022/12/memory-safe-languages-in-android-13.html) itself cautions. The direction is consistent across Google, Microsoft and CISA's sources, but a 1000x figure is not a guarantee for your codebase.

What this means when you review code:

1. **New code**: a new parser, network protocol handler or file-format decoder proposed in C or C++ deserves a question: why not a memory-safe language? Many organisations now require an exception for it.
2. **Unsafe in MSLs**: the 4 percent is where review effort concentrates. Lesson 14's checks (SAFETY comments, soundness, Miri) apply to every unsafe block in a diff.
3. **Remaining C and C++**: lessons 10 to 13 still apply, plus the hardening flags and hardened allocators, which the CrabbyAVIF case showed still matter.
4. **Interop**: the boundary between old and new code (lesson 15's FFI) is a fresh attack surface that a migration creates.

> **key:** Memory-safety policy is now a review topic: new memory-unsafe code needs a reason, unsafe blocks in Rust get the most scrutiny, and old C and C++ keeps its hardening. Android's data says the payoff comes from new code, because vulnerabilities concentrate in recent changes.

**Quiz:** According to Android's 2024 analysis, why did the share of memory safety vulnerabilities fall while most of the code was still C and C++?
A. All old C and C++ code was rewritten in Rust
B. Memory safety bugs stopped being reported
C. Vulnerabilities concentrate in new code and decay with age, and new code was increasingly written in memory-safe languages
D. Compilers began rejecting all memory-unsafe code

*Answer:* C. Vulnerabilities concentrate in new code and decay with age, and new code was increasingly written in memory-safe languages. The post argues vulnerabilities have a half-life: old code becomes safer as its bugs are found, so most new bugs are in new code. Moving new development to MSLs cut the inflow, and the share fell without a full rewrite.

**Quiz:** A team proposes a new TLS certificate parser in C for a network appliance. Based on CISA's Bad Practices guidance, what is the strongest review question?
A. Why is a new network-facing component being written in a memory-unsafe language when memory-safe alternatives exist, and what is the roadmap?
B. Is the code formatted with the house style?
C. Has the parser been benchmarked against OpenSSL?
D. Does the parser have a README?

*Answer:* A. Why is a new network-facing component being written in a memory-unsafe language when memory-safe alternatives exist, and what is the roadmap?. The guidance calls new product development in memory-unsafe languages dangerous where alternatives exist, and asks roadmaps to prioritise network-facing code. A parser of untrusted network input is exactly the case it describes.

## Lesson 17: White-box review of a small app, end to end

Time to put the course together on a whole application rather than one diff: a **baseline review** in OWASP's terms. The app is a 37-line Flask notes service (Flask is a small Python web framework; `@app.get(...)` maps a URL to a function). Users authenticate with a token and can read notes, search their notes, download attachments and save display preferences.

OWASP's cheat sheet orders a baseline review roughly like this: architecture, then **entry point analysis** and input validation, authentication and authorization, **data flow tracing**, business logic, cryptography, error handling, configuration. For an app this small, that becomes four passes:

1. List every entry point (route) and what it reads from the request.
2. Check authentication and, separately, authorization on each one.
3. Trace each request value to its sinks (lessons 1 and 2).
4. Check the language-specific hazards (lessons 3 and 4 for Python).

**Animation: Four passes over notes.py**
1. Pass 1, entry points: four routes. Sources: nid in the URL, q and name in the query string, and the raw POST body.
2. Pass 2a, authentication: before_request runs for every route and rejects unknown tokens with 401. Good, and it sets g.user.
3. Pass 2b, authorization: get_note fetches any note by id. Nothing compares the note's owner with g.user. Finding 1: IDOR.
4. Pass 3, data flow: q goes into an f-string that becomes SQL. Finding 2: SQL injection, which also defeats the owner filter.
5. name goes through os.path.join into open(). Finding 3: path traversal, the lesson 2 bug.
6. Pass 4, Python hazards: the POST body goes straight into pickle.loads. Finding 4: code execution for any logged-in user (CWE-502).
7. Also noted: no CSRF protection is needed here because auth is a header token, not a cookie; that is a reason to record, not assume.

```
# probe.py: Flask's test client, logged in as ana (token t-ana)
GET  /notes/2                              bob salary            # bob's note
GET  /search?q=diary                       {'ids': [1]}
GET  /search?q=' OR 1=1 --                 {'ids': [1, 2]}       # every note
GET  /attachment?name=a.txt                attachment a
GET  /attachment?name=../notes-secret.txt  server secret         # outside FILES
POST /prefs (pickled {'theme': 'dark'})    {'theme': 'dark'}     # pickle accepted
GET  /notes/1 (no token)                   401
```
*Real responses from the test client. Each finding is confirmed against code we own, in a test, never against someone else's server.*

How would a scanner have done? Bandit on the same file reported four issues: the pickle import (B403), a hard-coded temporary directory (B108), the f-string SQL (B608) and `pickle.loads` (B301). It caught two of the four real findings and added one that does not matter here. It missed the IDOR, because no function call is wrong (the bug is a missing condition), and it missed the path traversal, because it does not follow data. These are the CWE Top 25's number 4 (missing authorization; IDOR's own entry, CWE-639, is number 24) and number 6 (path traversal).

**Animation: Who found what in notes.py**
1. Rows are the four real findings plus Bandit's extra report. Columns: manual review with the four passes, and Bandit 1.9.4. 1 means reported.
2. Bandit found the two bugs that are visible as a dangerous call (f-string SQL, pickle.loads).
3. It missed the two that need context: whose note is this, and where does this path end up. The B108 temp-directory note is noise for this app.

```
def get_note(nid):
    row = db.execute("SELECT body FROM notes WHERE id = ? AND owner = ?",
                     (nid, g.user)).fetchone()
    return row[0] if row else abort(404)

def search():
    q = request.args.get("q", "")
    rows = db.execute("SELECT id FROM notes WHERE owner = ? AND body LIKE ?",
                      (g.user, f"%{q}%"))
    return {"ids": [r[0] for r in rows]}

def attachment():
    path = (FILES / request.args["name"]).resolve()     # FILES = Path(...).resolve()
    if not path.is_relative_to(FILES):
        abort(404)
    return path.read_text()

def prefs():
    p = request.get_json(force=True, silent=True)
    if not isinstance(p, dict) or p.get("theme") not in ("light", "dark"):
        abort(400)
    return {"theme": p["theme"]}

# re-run of the probes:
# GET /notes/2                        404
# GET /search?q=' OR 1=1 --           {'ids': []}
# GET /attachment?name=../notes-...   404
# POST /prefs (JSON)                  {'theme': 'dark'}
```
*Fixed handlers, verified with the same probes. 404 for another user's note avoids confirming that it exists.*

Why each fix works: ownership is part of the same query that fetches the row, so there is no way to read a note without owning it; the SQL text is constant and `q` travels as a bound parameter (the `%` wildcards are part of the value, not the query); the attachment path is checked after resolving; and JSON can only describe data. Then the reviewer's last step on a baseline review: **variant analysis**, searching the rest of the codebase for the same patterns (`execute(f"`, `pickle.loads`, `os.path.join(` with request data, queries by id without an owner column) so each finding fixes a class, not one line; on a larger app the sweep also covers XML parsers that resolve external entities (XXE, CWE-611), requests the server makes to user-supplied URLs (server-side request forgery, SSRF, CWE-918), hard-coded secrets (CWE-798) and changes to dependency lockfiles.

**Defender view.** For an app like this in production, the four findings each leave a trace: sequential ids returning 200 for one token (IDOR enumeration), SQL syntax errors or unusual LIKE patterns in logs (injection probing), `..` in query strings (traversal), and a web worker starting other processes (deserialization). Logging the user and object id on every read makes the first one visible at all.

> **key:** A baseline review is the four questions applied systematically: list every entry point, check authentication and authorization on each, trace every input to every sink, then sweep the language's hazards. Tools find the dangerous calls; only the reviewer finds the missing checks.

**Quiz:** Why did Bandit miss the IDOR in get_note?
A. Bandit does not support Flask
B. IDOR only exists in JavaScript applications
C. The query used a parameter, which Bandit treats as a vulnerability
D. The bug is a missing ownership condition, not a dangerous function call, so there is no pattern to match

*Answer:* D. The bug is a missing ownership condition, not a dangerous function call, so there is no pattern to match. Pattern linters flag calls and constructs. get_note uses a safe parameterised query; what is wrong is what it does not check. Only someone who knows that notes have owners and that callers should see only their own can spot it.

**Quiz:** After fixing /search, a teammate says the owner filter in the query means SQL injection could never have leaked other users' notes anyway. What does the probe show?
A. The injected OR 1=1 made the WHERE clause true for every row, and -- commented out the rest, so all notes matched
B. They are right: the owner filter always applies
C. The leak came from the attachment endpoint
D. SQLite ignores the owner column

*Answer:* A. The injected OR 1=1 made the WHERE clause true for every row, and -- commented out the rest, so all notes matched. With q = ' OR 1=1 --, the query became owner = 'ana' AND body LIKE '%' OR 1=1, and the trailing %' was commented out. AND binds tighter than OR, so 1=1 matched every row: the probe returned ids 1 and 2. Injection rewrites the very filter meant to protect the data.

## Lesson 18: Writing the finding and the fix so it gets merged

A finding nobody acts on protects nobody. The last skill of a reviewer is writing: a finding must let a busy developer, who did not watch you trace the code, understand the problem, believe it, fix it correctly and keep it fixed. In an interview's spot-the-bug round, the explanation is usually scored as much as the spotting.

OWASP's Secure Code Review Cheat Sheet gives a finding template. Its core fields: **Title** (vulnerability type in component), **Severity**, **CWE**, **Location** (file and line or function), **Description**, **Impact**, **Reproduction**, **Recommendation** (specific fix guidance with code), **References**, plus status, owner and due date for tracking; under References, an OWASP ASVS 5.0 requirement (Application Security Verification Standard, released May 2025) or an OWASP Top 10:2025 category tells the team which standard the finding breaks.

```
Title:          Deserialization of untrusted data in POST /prefs
Severity:       Critical
CWE:            CWE-502 Deserialization of Untrusted Data
Location:       notes.py:36, prefs()
Description:    prefs() passes the raw request body to pickle.loads(). pickle can
                call arbitrary functions while loading (Python docs: "The pickle
                module is not secure").
Impact:         Any logged-in user can run code as the web server process: read
                the database and secrets, and change any note.
Reproduction:   Test client, token t-ana: POST /prefs with pickle.dumps({...}) is
                accepted (200). A payload that calls a function instead of building
                a dict would run it. Demonstrated with print() in a local test only.
Recommendation: Parse JSON and accept only known keys and values:
                    p = request.get_json(force=True, silent=True)
                    if not isinstance(p, dict) or p.get("theme") not in ("light", "dark"):
                        abort(400)
                Add the regression test below. Search for other pickle.loads calls.
References:     https://docs.python.org/3/library/pickle.html, CWE-502
```
*The OWASP template filled in for finding 4 of lesson 17. Every line is checkable.*

How to fill the hard fields:

- **Severity** comes from two questions: how bad is the worst outcome (code execution, data of all users, one user's data, a crash), and who can reach it (anyone on the internet, any logged-in user, only admins, only someone already on the server). Code execution reachable by every user is critical; a crash reachable only by an admin is low. Many teams express this with CVSS (Common Vulnerability Scoring System, a 0 to 10 scale, now in version 4.0; Log4Shell scored 10.0 under version 3.1), but the two questions are what the score encodes.
- **Reproduction** should be a test or a request against your own copy, never a live system you do not own, and never more than needed to prove the point. Show impact with a harmless action.
- **Recommendation** names the fix that removes the class (parameters, JSON, a resolved-path check), not a filter that blocks one string, and shows the code.

```
# test_prefs.py: regression tests for finding SR-4
import json, pickle
from app_fixed import app

H = {"Authorization": "t-ana"}

def test_prefs_accepts_json():
    r = app.test_client().post("/prefs", data=json.dumps({"theme": "dark"}), headers=H)
    assert r.status_code == 200 and r.get_json() == {"theme": "dark"}

def test_prefs_rejects_pickle():
    r = app.test_client().post("/prefs", data=pickle.dumps({"theme": "dark"}), headers=H)
    assert r.status_code == 400

$ pytest -q test_prefs.py            # against the fixed app
2 passed in 0.08s
# the same tests against the original app:
FAILED test_prefs.py::test_prefs_accepts_json - assert (500 == 200)
FAILED test_prefs.py::test_prefs_rejects_pickle - assert 200 == 400
```
*A regression test fails on the vulnerable code and passes on the fix. It keeps the bug from coming back in a later refactor.*

**Animation: A finding from review comment to merged fix**
1. The reviewer leaves a comment on the exact line: the problem in one sentence, the impact, the fix and a test to add.
2. The author pushes a fix together with the regression test, so the test proves the fix.
3. CI runs the tests and linters. The new test passes; on the old code it would fail.
4. The reviewer checks the fix removes the class, not just the example, and runs a variant search for the same pattern elsewhere.
5. Variants get their own tickets. The original is approved and merged; the finding is closed with a link to the test.

**Tone.** Write about the code, not the person: "this query concatenates `q`", not "you forgot to parameterise". Adam Langley's analysis of goto fail is a good model: after showing the bug, Langley wrote of believing it was just a mistake and feeling very bad for whoever might have slipped in an editor and created it, and then explained what tests and review could catch it. Developers fix bugs faster when the review assumes good faith and shows the way out.

A short pull-request comment version of the same finding:

*`pickle.loads` on the request body lets any logged-in user run code on the server (CWE-502). Please parse JSON and allow only `theme` in (light, dark); suggested code and a regression test are below. I'll check for other `pickle.loads` calls.*

> **warn:** Do not overstate. "Critical, full compromise" on a bug that needs admin access and a rare configuration teaches developers to ignore your severities. Do not understate either: "minor input handling issue" for code execution gets it scheduled next quarter. State exactly what you proved and what you believe but did not prove.

**Practice, legally.** Review only code you own, open-source code, or targets you are explicitly invited to test, and report through the project's disclosure process.

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free labs on SQL injection, path traversal, access control, deserialization, prototype pollution and more. After each lab, write the server code you think it runs, and the fix.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure web shop you run locally. Its source code is public, so you can do a white-box review: find a bug by reading, confirm it in your local copy, write the finding.
- [pwn.college](https://pwn.college/): free, structured practice on C memory bugs, to train the eye for lessons 10 to 13.

A good weekly habit: read one published security fix commit in a language you use, and before reading the advisory, write the finding yourself.

> **key:** A finding is complete when a developer can act on it alone: what is wrong (line and CWE), why it matters (impact and who can reach it), how you know (a safe reproduction), how to fix the class (code), and how to keep it fixed (a regression test that fails on the old code).

**Quiz:** Which recommendation is best for a path traversal finding in a download endpoint?
A. Reject names containing ../
B. Resolve the final path and refuse it unless it is inside the download folder; better, look files up by id; add a test with ../ and an absolute path
C. Log a warning when .. appears
D. Add a WAF rule for ../

*Answer:* B. Resolve the final path and refuse it unless it is inside the download folder; better, look files up by id; add a test with ../ and an absolute path. Blocking one spelling misses absolute paths and encodings, and logging or a WAF rule only detects. Checking the resolved path (or not taking paths from users at all) removes the class, and the test keeps it removed.

**Quiz:** You found SQL injection in an internal admin-only report page that runs with a read-only database account. How should severity be described?
A. Critical: SQL injection is always critical
B. Informational: admins can be trusted
C. Reachable only by admins and limited to reads by the account's permissions: lower than the same bug on a public page, but still a real finding to fix
D. Not a finding, because the account is read-only

*Answer:* C. Reachable only by admins and limited to reads by the account's permissions: lower than the same bug on a public page, but still a real finding to fix. Severity combines impact and reachability. Admin-only access and a read-only account both reduce it, but a compromised admin session or a malicious insider could still read data they should not. Say exactly that, and recommend parameterisation anyway.

## Sources

- [OWASP: Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)
- [MITRE: 2025 CWE Top 25 Most Dangerous Software Weaknesses](https://cwe.mitre.org/top25/archive/2025/2025_cwe_top25.html)
- [Python docs: pickle (security warning)](https://docs.python.org/3/library/pickle.html)
- [PyYAML: yaml.load(input) deprecation](https://github.com/yaml/pyyaml/wiki/PyYAML-yaml.load(input)-Deprecation)
- [Python docs: tarfile extraction filters](https://docs.python.org/3/library/tarfile.html)
- [MDN: JavaScript prototype pollution](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Prototype_pollution)
- [NVD: CVE-2019-10744 (lodash defaultsDeep)](https://nvd.nist.gov/vuln/detail/CVE-2019-10744)
- [Cloudflare: Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)
- [Apache Log4j security vulnerabilities](https://logging.apache.org/log4j/2.x/security.html)
- [Cyber Safety Review Board: Review of the December 2021 Log4j Event](https://www.cisa.gov/sites/default/files/publications/CSRB-Report-on-Log4-July-11-2022_508.pdf)
- [Go: Data Race Detector](https://go.dev/doc/articles/race_detector)
- [Go FAQ: why map operations are not atomic](https://go.dev/doc/faq)
- [Adam Langley: Apple's SSL/TLS bug](https://www.imperialviolet.org/2014/02/22/applebug.html)
- [David A. Wheeler: The Apple goto fail vulnerability, lessons learned](https://dwheeler.com/essays/apple-goto-fail.html)
- [GCC 6 release notes (-Wmisleading-indentation)](https://gcc.gnu.org/gcc-6/changes.html)
- [OpenSSL commit 4817504: Support for TLS/DTLS heartbeats (2011)](https://github.com/openssl/openssl/commit/4817504d069b4c5082161b02a22116ad75f822b1)
- [David A. Wheeler: How to prevent the next Heartbleed](https://dwheeler.com/essays/heartbleed.html)
- [Cloudflare: Incident report on memory leak caused by Cloudflare parser bug](https://blog.cloudflare.com/incident-report-on-memory-leak-caused-by-cloudflare-parser-bug/)
- [OpenSSF: Compiler Options Hardening Guide for C and C++](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html)
- [The Rust Programming Language: Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)
- [rust-lang/rust issue 83618 (CVE-2021-31162)](https://github.com/rust-lang/rust/issues/83618)
- [CISA and FBI: Product Security Bad Practices](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices)
- [Google Security Blog: Eliminating memory safety vulnerabilities at the source (2024)](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html)
- [Google Security Blog: Rust in Android, move fast and fix things (2025)](https://security.googleblog.com/2025/11/rust-in-android-move-fast-fix-things.html)
