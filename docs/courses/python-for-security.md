# Python for security work: parsing, automating and calling APIs

Learn the Python that a security job needs: text and bytes, regex log parsing, CSV and JSON, file hashing, encodings, safe API calls with rate limits, a command-line tool, safe habits and tests.

Security · Foundation · 13 lessons · about 150 minutes · https://devdump.katkode.com/courses/python-for-security

Why it matters: Job postings ask for automation more than any single tool: parsing logs, enriching alerts and scripting checks.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain the difference between text and bytes, and decode hostile log data without a crash or lost evidence
- Write a regex that counts failed SSH logins per address, and find credential stuffing in the result
- Parse CSV exports and JSON records with the standard library, and flag rows that match published indicators
- Hash files in chunks, check them against normalized known-bad lists, and know what a miss does not prove
- Decode base64, hex and URL encoding, and explain why detections must normalize input before they match it
- Call a threat-intel API with timeouts, keys from the environment, input validation, rate limiting and caching
- Package a script as an argparse tool with exit codes, avoid eval and shell=True, and test the tool offline with pytest

## Lesson 1: Why security teams script, and your first Python program

Most security work is reading data that someone else's software wrote: log lines, alert records, lists of suspicious file hashes and answers from web services. A person can read fifty lines by eye. Nobody can read fifty thousand. A **script** (a short program that does a job you would otherwise do by hand) reads all of them the same careful way, every time.

For this reason, employers ask for this skill. In November 2026, a DevDump scan of 100 live security job postings found Python named in 57 of them. That is more than any security product or certification. The scan also found "security automation or scripting" listed as a requirement in almost every role family. Those families range from SOC (security operations center) analysts to cloud and application security engineers.

**Python** is a programming language that Guido van Rossum created. The name has nothing to do with snakes. The [Python FAQ](https://docs.python.org/3/faq/general.html) says that van Rossum was reading scripts of *Monty Python's Flying Circus*, a 1970s BBC comedy series. Van Rossum wanted a name that was short, unique and slightly mysterious.

You write Python in a plain text file that ends in `.py`. To run the file, type `python3 script.py` in a terminal (the window where you type commands). The **interpreter** (the program called `python3`) first checks the whole file and translates it into an internal form called bytecode. Then the interpreter carries out each line in order. There is no separate build step, so you can change a line and run the file again in a second.

Here is the whole vocabulary for your first script:

- A **variable** is a name for a value. `failed = 0` makes the name `failed` point at the number 0.
- A **string** is a piece of text in quotes, like `"Failed password"`.
- A **list** is an ordered collection in square brackets, like `["a", "b"]`.
- `for line in lines:` runs the indented block once per item, with `line` set to that item.
- `if condition:` runs its indented block only when the condition is true.

Indentation (the spaces at the start of a line) is not decoration in Python. The interpreter uses indentation to know which lines belong inside the loop or the `if`.

```
lines = [
    "Failed password for root from 203.0.113.7 port 52144 ssh2",
    "Accepted password for alice from 198.51.100.4 port 40022 ssh2",
    "Failed password for admin from 203.0.113.7 port 52150 ssh2",
    "Failed password for invalid user test from 192.0.2.55 port 61001 ssh2",
    "Failed password for root from 203.0.113.7 port 52161 ssh2",
]
failed = 0
for line in lines:
    if line.startswith("Failed"):
        failed = failed + 1
print("failed logins:", failed)
```
*count_failed.py: five lines in the format that the OpenSSH server writes. The addresses come from the ranges reserved for documentation. Output: `failed logins: 4`*

**Animation: The loop visits each log line once**
1. Lines 1 to 7 build a list of five strings. Nothing is counted yet; the list just sits in memory under the name lines.
2. The counter starts at zero. Every script that counts things starts this way.
3. First pass of the loop: line now holds the first string. startswith checks only the beginning of the text.
4. The condition was true, so the indented line runs and the counter goes up by one.
5. Second pass: an Accepted line. startswith("Failed") is false, so the counter line is skipped.
6. Passes three to five are all Failed lines, so the counter reaches 4. Then the list is used up and the loop ends.
7. Back at the left margin, print runs once and shows the result.

**Predict:** A real log file often has a timestamp and host name before the message, like `Nov 13 09:14:02 web1 sshd[2301]: Failed password ...`. What does the script above count on such lines?

*Answer:* Zero. `startswith("Failed")` looks only at the very first characters, and those are now `Nov 13`. The script still runs without any error. It confidently prints the wrong number.

Security scripts most often fail in this way: with a silent miscount, not with a crash. The rest of the course builds the habits that catch a silent miscount. Parse the exact field you mean (lesson 5) and write tests with realistic input (lesson 13).

Strings come with **methods** (functions attached to a value, called with a dot). You will use these methods all the time:

- `s.strip()` removes spaces and the newline from both ends.
- `s.split()` cuts the text at runs of whitespace and returns a list of words.
- `s.lower()` returns a lowercase copy, for case-insensitive checks.
- `x in s` is true when the text `x` appears anywhere in `s`.

List positions start at 0. Negative positions count from the end, so `words[-1]` is the last word. An **f-string** (a string with `f` before the quote) fills in the values of names written in curly braces.

```
line = "  Failed password for root from 203.0.113.7 port 52144 ssh2\n"
clean = line.strip()
words = clean.split()
print(words[0], words[-1], len(words))
print(words[5])
print(f"user={words[3]} ip={words[5]}")
print("ROOT" in clean, "root" in clean.lower())
```
*Output: `Failed ssh2 9` / `203.0.113.7` / `user=root ip=203.0.113.7` / `False True`*

**Animation: split() turns one log line into numbered words**
1. After strip and split, the line is a list of 9 words (shown shortened to fit). Each word has a position number starting at 0.
2. words[0] is the first word and words[-1] is the last. Negative positions count back from the end.
3. words[3] is the user and words[5] is the address 203.0.113.7. This works only while every line has exactly this shape, which is why lesson 5 replaces it with a pattern.

> **key:** A script is the steps you would do by hand, written down once so that they run the same way on every line. The biggest risk of a script is not a crash. The biggest risk is that the script quietly counts the wrong thing.

**Quiz:** You change line 10 of count_failed.py to `if "failed" in line:`. What does the script print for the same five lines?
A. failed logins: 4
B. failed logins: 5
C. An error, because in only works on lists
D. failed logins: 0

*Answer:* D. failed logins: 0. `in` is case-sensitive. The lines contain `Failed` with a capital F, never `failed`. So nothing matches and the count is 0. For a case-insensitive check, use `"failed" in line.lower()`. `in` works on strings as well as on lists.

## Lesson 2: Text versus bytes: what a computer stores

Everything a computer stores or sends is a sequence of **bytes**: numbers from 0 to 255, each made of 8 bits. Text is an idea on top of the bytes. To store the word `café`, you need a rule that maps each character to bytes. That rule is an **encoding**.

The oldest common encoding is **ASCII** (American Standard Code for Information Interchange). ASCII covers 128 characters: English letters, digits and punctuation, one byte each. ASCII has no `é`, no Arabic and no emoji.

**Unicode** gives every character in every script a number called a **code point**: `A` is 65 and `é` is 233. **UTF-8** (a Unicode transformation format that works in 8-bit units, defined in [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.txt)) turns code points into 1 to 4 bytes. In UTF-8, ASCII characters stay one byte, identical to ASCII. For that reason, UTF-8 became the default for files and the web.

Python keeps the two ideas apart with two types:

- `str` is text: a sequence of characters. Written `"café"`.
- `bytes` is raw data: a sequence of numbers 0 to 255. Written `b"caf"`.

`.encode("utf-8")` turns text into bytes. `.decode("utf-8")` turns bytes back into text.

```
name = "café"
data = name.encode("utf-8")
print(len(name), len(data))
print(data)
print(data.hex(" "))
print(data.decode("utf-8"))
raw = b"user=\xff\xfeadmin"
print(raw.decode("utf-8", errors="replace"))
```
*Output: `4 5` / `b'caf\xc3\xa9'` / `63 61 66 c3 a9` / `café` / `user=��admin`*

**Animation: Four characters become five bytes**
1. The string has 4 characters, so len(name) is 4. The encoded bytes are shown in hex (base 16, digits 0 to 9 then a to f, two digits per byte).
2. c, a and f are ASCII, so UTF-8 stores each as one byte: 63, 61, 66 in hex, the same values ASCII uses.
3. é (code point 233) is outside ASCII, so UTF-8 spends two bytes on it: c3 a9. That is why len(data) is 5, not 4.
4. Decoding reverses it: the decoder sees c3, knows a two-byte character starts, reads a9 and rebuilds é.

A security engineer cares about the difference for three reasons:

- **Hashes need bytes.** A hash (lesson 7) is a fixed-size fingerprint of some data. `hashlib.sha256("abc")` raises `TypeError: Strings must be encoded before hashing`. You hash `"abc".encode("utf-8")`, and a different encoding gives a different hash.
- **Attackers control bytes, not only text.** A log line can contain bytes that are not valid UTF-8. `b"\xff".decode("utf-8")` raises `UnicodeDecodeError` and stops your script halfway through a log. `errors="replace"` swaps bad bytes for the replacement character � and continues. So one hostile line cannot stop your whole run.
- **Same look, different bytes.** `é` can be one code point, or `e` followed by a combining accent. The two forms print the same, but they encode to `c3 a9` and `65 cc 81`. So they compare unequal and hash differently. `unicodedata.normalize("NFC", s)` converts both to one form, as the [Unicode HOWTO](https://docs.python.org/3/howto/unicode.html) explains.

> **warn:** Do not "fix" decode errors with `errors="ignore"` in security tooling. That option silently deletes the bad bytes. So `ad\xffmin` becomes `admin`, and your report shows a username that the attacker never sent. Prefer `replace`, because it leaves a visible mark.

**Predict:** You read a file with `open(path)` and no encoding argument. You do this on a laptop and then on an older Windows server. Could the same file decode differently?

*Answer:* Yes. The [open() docs](https://docs.python.org/3/library/functions.html) say that the default became UTF-8 only in Python 3.15. On older versions, or when you switch off UTF-8 Mode, the default is the encoding that the platform's locale reports. That encoding differs between systems. The same bytes can then become different text, or fail to decode on one machine only.

Always pass `encoding="utf-8"` (and usually `errors="replace"`) when you read logs. Then the script behaves the same on every machine and Python version that runs it.

> **key:** Text is characters, and bytes are numbers. Decode at the edge of your program (when you read). Work with `str` inside. Encode again only when you hash, send or write bytes.

**Quiz:** What does `len("é".encode("utf-8"))` return?
A. 2
B. 1
C. 4
D. It raises an error because é is not ASCII

*Answer:* A. 2. `é` is code point 233, above the ASCII range. So UTF-8 encodes it as two bytes (c3 a9). `len` of the string itself would be 1.

**Quiz:** A script decodes each log line with `errors="strict"` (the default). One line in a million contains the byte 0xff. What happens?
A. Python skips that line automatically
B. The byte becomes a question mark
C. A UnicodeDecodeError stops the script unless you catch it
D. Python guesses another encoding for that line

*Answer:* C. A UnicodeDecodeError stops the script unless you catch it. Strict decoding raises `UnicodeDecodeError` on invalid bytes. If you do not catch the error (lesson 4) or use `errors="replace"`, the run ends at that line. The script never checks the rest of the log.

## Lesson 3: Lists, dictionaries and sets: counting what matters

Most security questions are counting questions. Which address failed to log in most often? How many distinct users did that address try? Which hashes appear more than once? Python has three containers that answer these questions:

- A **list** keeps items in order and allows repeats: `["a", "b", "a"]`.
- A **dict** (short for dictionary) maps a key to a value, the way a real dictionary maps a word to its definition. You write a dict as `{"203.0.113.7": 3}`. A key lookup is fast no matter how many keys there are.
- A **set** holds unique items with no order: `{"a", "b"}`. If you add an item that is already inside, nothing changes.

The classic counting pattern uses a dict. For each item, do three steps:

1. Read the current count with `counts.get(ip, 0)`. The `0` is the default when the key is not there yet.
2. Add one.
3. Store the new count back.

```
ips = ["203.0.113.7", "192.0.2.55", "203.0.113.7",
       "198.51.100.4", "203.0.113.7", "192.0.2.55"]

counts = {}
for ip in ips:
    counts[ip] = counts.get(ip, 0) + 1
print(counts)

noisy = [ip for ip, n in counts.items() if n >= 2]
print(noisy)
print(sorted(counts, key=counts.get, reverse=True)[0])
```
*Output: `{'203.0.113.7': 3, '192.0.2.55': 2, '198.51.100.4': 1}` / `['203.0.113.7', '192.0.2.55']` / `203.0.113.7`*

**Animation: Building a count per address, one item at a time**
1. Six addresses, as a failed-login parser might extract them. counts starts as an empty dict.
2. First item: get returns the default 0 because the key is new, plus one gives 1.
3. Second item is a new address, so it also starts at 1.
4. Third item repeats the first address. get now returns 1, so its count becomes 2.
5. After all six: 3, 2 and 1. A dict keeps keys in the order they were first added.
6. A list comprehension builds a new list in one line: every ip whose count n is at least 2.
7. sorted with key=counts.get orders addresses by their count; reverse=True puts the biggest first.

The line `[ip for ip, n in counts.items() if n >= 2]` is a **list comprehension**. Read it as "the list of `ip`, for each `ip, n` pair in the dict, keeping those where `n >= 2`". `counts.items()` gives the key and the value of each dict entry together.

Counting is so common that the standard library has a ready-made tool for it. `collections.Counter` from the [collections module](https://docs.python.org/3/library/collections.html) is a dict that counts for you. A `Counter` can also list the most common items.

```
from collections import Counter

ips = ["203.0.113.7", "192.0.2.55", "203.0.113.7",
       "198.51.100.4", "203.0.113.7", "192.0.2.55"]
counts = Counter(ips)
print(counts.most_common(2))
print(counts["10.9.9.9"])
seen = set(ips)
print(len(ips), len(seen))
```
*Output: `[('203.0.113.7', 3), ('192.0.2.55', 2)]` / `0` / `6 3`*

**Animation: The same counts as a chart**
1. Counter(ips) holds exactly what the hand-written loop built. most_common(2) returns the two tallest bars as (address, count) pairs.

> **tip:** A `Counter` returns 0 for a key that it has never seen. A plain dict raises `KeyError` instead. So `counts[ip] += 1` is safe on the first sighting, and `counts["10.9.9.9"]` above prints 0.

Sets answer "how many distinct" questions. `len(set(ips))` is the number of different addresses. Later you will keep a set of usernames per address. One address that tries many different usernames is the signature of **credential stuffing** (trying username and password pairs leaked from other sites). One address that tries one username many times looks like password guessing.

Sets also make lookups against a list of known-bad indicators fast: `ip in bad_ips` costs the same for ten entries or ten million.

**Quiz:** You want to know if an address is in a list of 2 million known-bad addresses. You check once per log line. Which container should hold the bad addresses?
A. A list, because it keeps the order from the threat feed
B. A set, because membership checks do not slow down as it grows
C. A string with all addresses joined by commas
D. A list sorted alphabetically

*Answer:* B. A set, because membership checks do not slow down as it grows. A set (like dict keys) uses hashing to jump straight to the right slot, so its checks stay fast. `x in some_list` compares against items one by one, so a list gets slower as it grows. A joined string can also give false matches: `1.2.3.4` is inside `11.2.3.45`.

## Lesson 4: Files, functions and exceptions: scripts that survive bad input

Real data lives in files. Files go missing, have the wrong permissions or contain junk. This lesson adds three tools that turn a demo into something you can run on a server at 3 a.m.

A **function** is a named, reusable block of code. `def read_lines(path):` defines a function that takes a **parameter** called `path`. `return` gives a value back to the code that called the function. Functions let you test one piece at a time and reuse that piece in every script.

`open(path, encoding="utf-8", errors="replace")` opens a file for reading text. The `with` statement closes the file automatically when the block ends, even if something goes wrong inside the block. A loop over an open file gives you one line at a time. So a 10 GB log never has to fit in memory.

An **exception** is how Python reports that something went wrong. A missing file raises `FileNotFoundError`. An attempt to turn `"ssh2"` into a number raises `ValueError`. An uncaught exception stops the program and prints a traceback. `try:` ... `except SomeError:` catches a specific kind of exception and lets you decide what to do.

```
def read_lines(path):
    """Return the lines of a text file, or [] if it is missing."""
    try:
        with open(path, encoding="utf-8", errors="replace") as f:
            return [line.rstrip("\n") for line in f]
    except FileNotFoundError:
        print(f"warning: {path} not found")
        return []

lines = read_lines("auth.log")
print(len(lines))
print(lines[0][:32])
print(read_lines("missing.log"))
```
*Output, using the 13-line sample auth.log that lesson 5 prints in full (save it next to the script first): `13` / `Nov 13 09:14:02 web1 sshd[2301]:` / `warning: missing.log not found` / `[]`*

**Animation: Two calls: the happy path and the missing file**
1. Defining the function runs nothing yet. Python just remembers the name read_lines and its body.
2. First call with auth.log. Execution jumps into the function with path set to that name and enters the try block.
3. The file opens. The comprehension reads every line and strips the trailing newline from each.
4. Back outside, len(lines) is 13, and slicing [:32] shows the first 32 characters of line one.
5. Second call with a file that does not exist. open raises FileNotFoundError and the rest of the try block is skipped.
6. The matching except block runs instead: it warns and returns an empty list, so the caller keeps going.

The text in triple quotes right under `def` is a **docstring**: documentation that tools and `help(read_lines)` can show. The same `try` and `except` pattern guards conversions of untrusted fields:

```
def parse_port(text):
    try:
        return int(text)
    except ValueError:
        return None

print(parse_port("52144"), parse_port("ssh2"))
```
*Output: `52144 None`*

> **warn:** Never write a bare `except:` or `except Exception: pass` around a whole script. Both forms also hide bugs in your own code, and the bare form even catches Ctrl+C. Then the script reports "no alerts" when it crashed on line 2. Catch the specific exception you expect, at the place where you can handle it. Let everything else fail loudly.

**Predict:** Should `read_lines` return `[]` for a missing file, or let the exception reach the caller?

*Answer:* The answer depends on what the caller needs. Make that design decision on purpose. For a convenience script that scans many optional files, a warning and an empty list is fine.

For a detection job, an empty result looks exactly like "no attacks found", which is the worst possible silent failure. There, the better choice is to let the error reach the caller, or exit with a non-zero code (lesson 11). Then someone notices the missing log. Attackers delete logs precisely because people so often read missing data as good news.

> **key:** Read files with `with open(..., encoding="utf-8", errors="replace")`. Put reusable steps in functions. Catch only the exceptions that you can handle. A missing log is a finding, not a zero.

**Quiz:** Which line correctly opens a log so that one invalid byte cannot stop the script?
A. open(path)
B. open(path, "rb")
C. open(path, encoding="utf-8", errors="replace")
D. open(path, encoding="ascii")

*Answer:* C. open(path, encoding="utf-8", errors="replace"). With `errors="replace"`, invalid bytes become the replacement character and reading continues. `"rb"` would avoid decoding entirely, but then every line is `bytes`, not text. String methods with `str` arguments then fail. ASCII would reject any non-ASCII byte.

## Lesson 5: Regular expressions: counting failed logins per address

Splitting on spaces broke as soon as the line shape changed. A **regular expression** (regex for short) is a small pattern language that describes text. For example: "the word Failed, then anything without spaces, then the word from, then an address".

The notation began as a simple model of computation that theorists studied. Ken Thompson (later a co-creator of Unix) brought regular expressions to programmers in the QED text editor. The programmer Russ Cox tells this history in his 2007 article [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html). Python's version lives in the `re` module.

You need these pieces for log parsing:

- Ordinary characters match themselves: `port` matches the text port.
- `\d` is one digit. In Python, `\d` also matches digits from other scripts, such as Arabic-Indic. Write `[0-9]` when only 0 to 9 should count.
- `\S` is one non-space character.
- `+` means one or more of the thing before it. So `\d+` is a number and `\S+` is a word.
- `(?:invalid user )?` is a group that may appear zero or one time.
- `(?P<ip>...)` is a **named group**. Python saves whatever the group matches under the name `ip`, so you can read `m["ip"]` later.

Keep patterns simple, because they run on attacker text. Python's `re` backtracks: after a failed attempt, it goes back and tries other ways to match. So nested repeats such as `(a+)+` take exponential time on a crafted line. A crafted line can freeze a log job in this way. This attack is ReDoS (regular expression denial of service).

Write patterns as raw strings, `r"..."`. In a normal string, Python itself would try to interpret the backslashes before `re` ever sees them. The [re docs](https://docs.python.org/3/library/re.html) recommend raw strings for exactly this reason.

The pattern must match what the program writes, so read the source code instead of guessing. In OpenSSH's [auth.c](https://github.com/openssh/openssh-portable/blob/master/auth.c), the server logs every password attempt as `Failed password for USER from ADDRESS port N ssh2` (or `Accepted ...`). When the account does not exist, the server inserts `invalid user ` before the name. The server also writes a separate `Invalid user NAME from ADDRESS port N` line.

There is one trap. The user name is whatever the client typed, spaces included. So a name like `x from 198.51.100.4 port 1 ssh2` plants a fake address in the line. That is how [CVE-2006-6302](https://nvd.nist.gov/vuln/detail/CVE-2006-6302) let attackers make the blocking tool fail2ban ban any address they chose. For that reason, our patterns end in `ssh2$`. `$` means the end of the line, so only the address that sshd itself wrote last can match.

Here is a small sample log of 13 lines, built in that format:

```
Nov 13 09:14:02 web1 sshd[2301]: Failed password for root from 192.0.2.55 port 61001 ssh2
Nov 13 09:14:04 web1 sshd[2301]: Failed password for root from 192.0.2.55 port 61001 ssh2
Nov 13 09:14:07 web1 sshd[2301]: Failed password for root from 192.0.2.55 port 61001 ssh2
Nov 13 09:15:10 web1 sshd[2310]: Invalid user admin from 203.0.113.7 port 52144
Nov 13 09:15:10 web1 sshd[2310]: Failed password for invalid user admin from 203.0.113.7 port 52144 ssh2
Nov 13 09:15:11 web1 sshd[2311]: Failed password for maria from 203.0.113.7 port 52150 ssh2
Nov 13 09:15:12 web1 sshd[2312]: Invalid user oracle from 203.0.113.7 port 52161
Nov 13 09:15:12 web1 sshd[2312]: Failed password for invalid user oracle from 203.0.113.7 port 52161 ssh2
Nov 13 09:15:13 web1 sshd[2313]: Failed password for ubuntu from 203.0.113.7 port 52170 ssh2
Nov 13 09:15:14 web1 sshd[2314]: Failed password for test from 203.0.113.7 port 52177 ssh2
Nov 13 09:15:15 web1 sshd[2315]: Accepted password for deploy from 203.0.113.7 port 52181 ssh2
Nov 13 09:16:00 web1 sshd[2320]: Accepted password for alice from 198.51.100.4 port 40022 ssh2
Nov 13 09:16:30 web1 sshd[2321]: Failed password for alice from 2001:db8::5 port 40100 ssh2
```
*auth.log (sample data; the addresses come from ranges reserved for documentation)*

```
import re
from collections import Counter

FAILED = re.compile(
    r"Failed password for (?:invalid user )?(?P<user>\S+) "
    r"from (?P<ip>\S+) port (?P<port>\d+) ssh2$"
)

def failed_by_ip(lines):
    counts = Counter()
    users = {}
    for line in lines:
        m = FAILED.search(line)
        if m is None:
            continue
        ip = m["ip"]
        counts[ip] += 1
        users.setdefault(ip, set()).add(m["user"])
    return counts, users

with open("auth.log", encoding="utf-8", errors="replace") as f:
    counts, users = failed_by_ip(f)

for ip, n in counts.most_common():
    print(f"{ip:<14} failures={n} users={len(users[ip])}")
```
*Output: `203.0.113.7    failures=5 users=5` / `192.0.2.55     failures=3 users=1` / `2001:db8::5    failures=1 users=1`*

**Animation: How the pattern walks one log line**
1. Line 5 of auth.log, cut into words for display (pw is password, IP is 203.0.113.7). search() scans for the first place the whole pattern fits; the timestamp before it is skipped.
2. The literal text Failed password for must match exactly. It does.
3. The optional group for invalid user matches here. On a line for a real account it would match nothing and the pattern would still go on.
4. The named group user grabs the next run of non-space characters and saves it under that name.
5. After the literal from, the named group ip saves the address. Because it accepts any non-space characters, an IPv6 address (Internet Protocol version 6, the newer format written as hex groups separated by colons) such as 2001:db8::5 works too.
6. port, then the digits-only group port saves 52144, then the literal ssh2. The whole pattern fit, so search returns a match object.

**Animation: Matching the word from versus matching the full message**
1. A lazy shortcut, counting every from ADDRESS in the file, gives these numbers. 203.0.113.7 gets 8.
2. The full Failed password pattern gives 5, 3, 0, 1. The shortcut also counted 2 Invalid user lines and 1 successful login, and it blamed a user who logged in normally.

Now read the result like an analyst. 192.0.2.55 tried one account, `root`, three times: password guessing. 203.0.113.7 tried five different accounts once each. One second later, the same address logged in successfully as `deploy`. That shape fits **credential stuffing**. From the log alone, the shape could also be password spraying (one common password tried on many accounts).

The [OWASP](https://owasp.org/www-community/attacks/Credential_stuffing) (Open Worldwide Application Security Project) community defines credential stuffing as the automated injection of stolen username and password pairs into login forms. Credential stuffing works because people reuse passwords. So a pair leaked from one site often opens another. MITRE ATT&CK, the public catalog of attacker techniques, lists credential stuffing as [T1110.004](https://attack.mitre.org/techniques/T1110/004/).

**Real case: Snowflake customers, 2024.** Mandiant, Google's incident response firm, [reported](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/) on a group that it tracks as UNC5537. In that name, [UNC for uncategorized](https://cloud.google.com/blog/topics/threat-intelligence/how-mandiant-tracks-uncategorized-threat-actors/) marks a cluster not yet tied to a named actor. The group logged into customer accounts on Snowflake (a cloud data warehouse service). The group used credentials stolen by infostealer malware (programs that copy saved passwords off infected computers), some from infections as old as 2020.

About 165 organizations were notified. The accounts had no multi-factor authentication (MFA). Their owners had not rotated the passwords for as long as four years. No network allow lists limited where logins could come from. Mandiant's recommendations include alerting on abnormal access attempts. A script like this one starts to do exactly that.

> **warn:** A per-address threshold is easy to evade. Mandiant saw UNC5537 log in mostly through commercial VPN (virtual private network) addresses. Stuffing tools can also spread attempts so that each address fails only once or twice. So also count failures per username. Treat any success after failures as more important than the failures themselves.

**Quiz:** You use the pattern `r"\d+"` with `re.findall` to pull the port number out of `port 52144 ssh2`. What comes back?
A. ['52144', '2']
B. ['52144']
C. ['5', '2', '1', '4', '4']
D. '52144'

*Answer:* A. ['52144', '2']. findall returns every non-overlapping match, and the 2 in ssh2 is also a run of digits. That is why the course pattern anchors the number between the literal words port and ssh2. Context makes a pattern match only the field you mean.

**Quiz:** Which log shape most strongly suggests credential stuffing rather than password guessing?
A. One address, one username, 300 failures
B. Many addresses, each failing once on the root account over a month
C. A single failed login at 3 a.m.
D. One address, 40 different usernames, one attempt each, then a success

*Answer:* D. One address, 40 different usernames, one attempt each, then a success. Stuffing replays known pairs. The attacker tries each account about once, with whatever password leaked for that account. Some attempts succeed because of password reuse. Many attempts on one account is guessing. The success at the end is the urgent part: it means a working stolen credential.

## Lesson 6: Reading CSV exports and JSON records without breaking them

Logs are not the only format you will meet. Two other formats are everywhere in security data:

- **CSV** (comma-separated values, documented in [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.txt)): a table as text. Each row is one line, and commas separate the fields. Spreadsheets, SIEM (security information and event management) exports and cloud audit downloads all use CSV.
- **JSON** (JavaScript Object Notation, [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.txt)): nested data as text. Objects go in curly braces, lists in square brackets and strings in double quotes. JSON also has numbers, `true`, `false` and `null`. Almost every web API answers in JSON.

Both formats look simple enough to split by hand. Both will break your results if you do.

**The case data.** Mandiant's Snowflake report printed two real session records that UNC5537 left. The client addresses were 37.19.210.21 and 45.27.26.205. The records also showed a client environment in JSON. Its `APPLICATION` field read `DBeaver_DBeaverUltimate` (DBeaver is a database tool the group used).

Snowflake keeps these facts in two views. The [LOGIN_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/login_history) view holds the client address, whether the login succeeded and the second authentication factor (empty when MFA was not used). The separate [SESSIONS](https://docs.snowflake.com/en/sql-reference/account-usage/sessions) view holds the client environment JSON. The login event id links the two views.

The file below is a simplified export that merges the two views. We planted the published **IOCs** in it. IOCs (indicators of compromise) are observable facts, such as an address or a file hash, that point to an intrusion:

```
time,user,client_ip,client_env,mfa,success
2024-04-14 10:04:10,svc_report,37.19.210.21,"{""APPLICATION"": ""DBeaver_DBeaverUltimate"", ""OS"": ""Windows Server 2022""}",no,yes
2024-04-14 11:20:45,ana,198.51.100.4,"{""APPLICATION"": ""Snowflake UI"", ""OS"": ""macOS""}",yes,yes
2024-05-31 20:10:13,etl_bot,45.27.26.205,"{""APPLICATION"": ""PythonConnector"", ""OS"": ""Darwin""}",no,no
2024-05-31 20:11:02,etl_bot,198.51.100.20,"{""APPLICATION"": ""PythonConnector"", ""OS"": ""Linux""}",no,yes
```
*logins.csv (simplified sample; not a real customer's data)*

**Predict:** Row two has a comma inside its JSON field. What does `line.split(",")` give you for that row?

*Answer:* Seven pieces instead of six. The JSON `{"APPLICATION": ..., "OS": ...}` contains a comma, so a plain split cuts the JSON in half. Every field after the cut shifts one position. Your `mfa` column now holds part of the JSON.

CSV handles this case with quotes. It wraps the field in double quotes and doubles any quote inside it (`""`), which is why the file looks so odd. Only a real CSV parser understands those rules.

**Animation: split(",") versus csv.reader on the same row**
1. Naive split: 7 pieces. The quoted JSON field was cut at its internal comma, so the row has one field too many.
2. Every field after the cut is shifted. Code that reads position 4 as mfa now gets half a JSON object, and position 5, where code expects the success flag, now holds the mfa value.
3. csv.reader follows the quoting rules: 6 fields, the JSON intact in one of them, the doubled quotes turned back into single ones.

`csv.DictReader` goes one step further. It reads the header row and gives you each row as a dict. So you write `row["client_ip"]`, and you do not need to remember that the address is field 2. The [csv docs](https://docs.python.org/3/library/csv.html) say to open the file with `newline=""`. Then the csv module, not Python's newline handling, deals with line endings inside quoted fields.

`json.loads(text)` turns JSON text into Python values: objects become dicts, arrays become lists, `true` becomes `True` and `null` becomes `None`. `json.dumps(value)` does the reverse. Use `.get("KEY")` on parsed data when a field may be missing. It returns `None` instead of raising `KeyError`.

```
import csv
import json

IOC_IPS = {"37.19.210.21", "45.27.26.205"}
IOC_APPS = {"DBeaver_DBeaverUltimate"}

with open("logins.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        env = json.loads(row["client_env"])
        reasons = []
        if row["client_ip"] in IOC_IPS:
            reasons.append("ioc-ip")
        if env.get("APPLICATION") in IOC_APPS:
            reasons.append("ioc-app")
        if row["success"] == "yes" and row["mfa"] == "no":
            reasons.append("no-mfa")
        if reasons:
            print(row["time"], row["user"], ",".join(reasons))
```
*Output: `2024-04-14 10:04:10 svc_report ioc-ip,ioc-app,no-mfa` / `2024-05-31 20:10:13 etl_bot ioc-ip` / `2024-05-31 20:11:02 etl_bot no-mfa`*

**Animation: Each row collects reasons, then prints only if it has any**
1. Indicators are sets: the two client addresses and the client application name Mandiant published.
2. Row 1: DictReader gives a dict keyed by the header. The JSON field is parsed into its own dict.
3. All three checks fire: a listed address, a listed application, and a successful login with no second factor.
4. Row 2: ana used MFA from an unlisted address with the normal web UI. reasons stays empty, so nothing prints.
5. Row 3: a listed address, but the login failed, so only ioc-ip. Row 4: an unlisted address, but a successful login without MFA.

> **warn:** Treat client-reported fields as hints, not proof. Snowflake's documentation says the reported client type "is not authenticated". The connecting program says what it is, and an attacker can say anything.
> 
> The application name `DBeaver_DBeaverUltimate` caught this campaign, but the next campaign will use a different name. The no-MFA check is about your own configuration, so it stays useful. Legitimate staff use DBeaver too. So an application match is a lead to investigate, not proof.

Invalid JSON raises `json.JSONDecodeError`, which is a kind of `ValueError`. A common surprise: Python's dict notation is not JSON. `json.loads("{'APPLICATION': 'x'}")` fails because JSON requires double quotes.

Sometimes one malformed record should not stop a whole export. In that case, wrap the parse in `try`/`except json.JSONDecodeError`. Count the bad rows so they appear in your report.

> **key:** Never split CSV or JSON by hand. `csv.DictReader` and `json.loads` implement the quoting and escaping rules that you would otherwise get wrong. In security tooling, wrong parsing means missed indicators.

**Quiz:** A threat feed sends `{"ip": "45.27.26.205", "active": false, "score": null}`. After `d = json.loads(text)`, what is `d["score"]`?
A. The string "null"
B. None
C. 0
D. It raises KeyError

*Answer:* B. None. JSON `null` becomes Python `None`, and `false` becomes `False`. The key exists but holds no value, so there is no KeyError. Check `if d["score"] is None` before you do arithmetic with it.

## Lesson 7: Hashing files and checking them against known-bad lists

A **hash function** reads any amount of data and returns a short, fixed-size fingerprint called a **digest**. The same input always gives the same digest. Change one bit of the input, and the digest changes completely. So hashes are the standard way to name a file in security work. An alert says "this SHA-256", not "the file called invoice.exe". Names are easy to change, and contents are not.

Two families appear in every advisory:

- **MD5** (Message-Digest algorithm 5, [RFC 1321](https://www.rfc-editor.org/rfc/rfc1321.txt)): 128 bits, written as 32 hex digits.
- **SHA-256** (Secure Hash Algorithm with a 256-bit digest, from the US standard [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)): 64 hex digits. SHA-1 (40 hex digits) sits between them.

```
import hashlib

print(hashlib.sha256(b"abc").hexdigest())
print(hashlib.sha256(b"abd").hexdigest())
```
*Output: `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` / `a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9`. One letter changed, and the two digests share nothing visible.*

To hash a file, open it in binary mode (`"rb"`), because hashing works on bytes. Then feed the file to the hash object in **chunks**: a fixed number of bytes at a time. With chunks, a 4 GB disk image needs only 64 KB of memory. Three calls do the work:

- `hashlib.new(name)` picks the algorithm by name.
- `update` adds bytes.
- `hexdigest` returns the result as hex text.

Python 3.11 added [hashlib.file_digest](https://docs.python.org/3/library/hashlib.html), which does the chunk loop for you. But when you write the loop once, you see what happens.

```
import hashlib

def hash_file(path, algorithm="sha256", chunk_size=65536):
    h = hashlib.new(algorithm)
    with open(path, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()

# MD5 hashes from CISA alert TA17-132A (WannaCry), copied as published
KNOWN_BAD_MD5 = {
    "5bef35496fcbdbe841c82f4d1ab8b7c2",
    "4DA1F312A214C07143ABEEAFB695D904",
}
KNOWN_BAD = {h.strip().lower() for h in KNOWN_BAD_MD5}

def is_known_bad(path):
    return hash_file(path, "md5") in KNOWN_BAD

print(hash_file("notes.txt"))
print(hash_file("notes.txt", "md5"))
print(is_known_bad("notes.txt"))
print("4da1f312a214c07143abeeafb695d904" in KNOWN_BAD_MD5)
print("4da1f312a214c07143abeeafb695d904" in KNOWN_BAD)
```
*Output (notes.txt contains the six bytes hello plus a newline): `5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03` / `b1946ac92492d2347c6235b4d2611184` / `False` / `False` / `True`*

**Animation: Hashing a 150 KB file in 64 KB chunks**
1. 153,600 bytes, read 65,536 at a time. Memory use stays at one chunk no matter how large the file is.
2. Each chunk goes into update. The hash object keeps a small internal state and forgets the chunk itself.
3. Second chunk, same thing. The digest depends on every byte in order, so chunk size does not change the answer.
4. The last chunk is short: 153,600 minus 131,072 is 22,528 bytes.
5. read returns empty bytes at end of file, which counts as false in an if (Python calls such values falsy), so the loop breaks and hexdigest produces the final fingerprint.

**Real case: WannaCry, 2017.** WannaCry was ransomware that spread across networks. It used a flaw in SMB (Server Message Block, the Windows file-sharing protocol) that Microsoft had patched as MS17-010.

US-CERT (the US Computer Emergency Readiness Team) published alert [TA17-132A](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware). CISA (the Cybersecurity and Infrastructure Security Agency) now hosts the US-CERT alerts. The alert reported tens of thousands of infections in over 150 countries.

The alert text names two MD5 digests. The first is the dropper (the program that carries and installs the ransomware): `5bef35496fcbdbe841c82f4d1ab8b7c2`. The second appears inside a detection rule: `4DA1F312A214C07143ABEEAFB695D904`.

Notice that the second digest is in capitals. Hashes like these are IOCs too, like the client addresses in lesson 6.

**Predict:** Without the `.lower()` normalization line, would the check work for a file whose MD5 is the capitalized hash from the alert?

*Answer:* No. `hexdigest()` always returns lowercase, and string comparison is exact. So `"4da1..." in KNOWN_BAD_MD5` is False, even though it is the same hash. That result is the fourth line of output above. Normalize every indicator when you load it: strip spaces and lowercase it. Then compare only normalized values. Feeds copied from PDFs and web pages are full of capital letters, trailing spaces and invisible characters.

**Real case: Codecov, 2021.** Codecov's Bash Uploader was a script that customers' CI (continuous integration) pipelines downloaded and ran during builds. The script uploaded test coverage reports. Codecov's [security update](https://about.codecov.io/security-update/) says that from January 31, 2021, an attacker periodically altered the hosted script. The altered script sent environment variables from customers' CI runs to a third-party server.

A customer caught the change on April 1. The customer compared the checksum (shasum) of the downloaded script with the checksum that Codecov published on GitHub, and saw that the two differed. Codecov noted that the attack may not have affected customers who did that checksum comparison before they ran the script. That check is the `hash_file` function plus one `==`.

The check worked because the published checksum lived on GitHub. GitHub is a different system from the download server that the attacker had altered. A checksum served next to the file it protects proves nothing.

> **warn:** A hash match is strong evidence, but a hash miss proves nothing. Security researcher David Bianco's [Pyramid of Pain](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html) puts hash values at the bottom. The reason: when the attacker changes a single byte, they get a brand new hash. Use hash lists to catch known copies quickly, never as the only control.

One more caution is about algorithms. MD5 and SHA-1 have practical collision attacks: someone can craft two different files with the same digest. [RFC 6151](https://www.rfc-editor.org/rfc/rfc6151.txt) says MD5 is no longer acceptable where an application requires collision resistance. The hashlib docs warn about both algorithms. MD5 and SHA-1 are still fine for looking up IOCs that advisories publish in MD5. But use SHA-256 when you prove that nobody tampered with a file, as in the Codecov check.

> **key:** Hash files in binary chunks. Normalize every indicator to lowercase before you compare. Remember that a match means "known bad", but a miss means only "not this exact file".

**Quiz:** You change one byte at the very end of a 2 GB file. How much of its SHA-256 digest changes?
A. About half of the bits, so it looks like a completely unrelated digest
B. Only the last hex digit or two
C. Nothing, because SHA-256 samples only the start of large files
D. The digest length grows by one byte

*Answer:* A. About half of the bits, so it looks like a completely unrelated digest. Designers build cryptographic hashes so that any change to the input flips about half the output bits, in an unpredictable way. The digest length is always fixed (64 hex digits for SHA-256), and every byte of the input counts.

**Quiz:** Your script reports "0 matches" after hashing every file on a server against 20,000 SHA-256 IOCs from a vendor feed. What can you honestly conclude?
A. The server is clean
B. The feed must be broken
C. The attacker used MD5 instead
D. None of the files is an exact copy of a listed file

*Answer:* D. None of the files is an exact copy of a listed file. Hash matching only detects byte-identical copies. Recompiled, repacked or slightly edited malware has a different hash. So do files that the feed never saw. Report exactly what you tested.

## Lesson 8: Encodings: base64, hex and URL encoding, and why attackers use them

An **encoding**, in this sense, rewrites bytes as different bytes. The new bytes survive a channel that accepts only certain characters. An encoding is not encryption: there is no key, and anyone can reverse it. Three encodings appear constantly:

- **Hex** (hexadecimal, base 16): each byte becomes two characters from 0 to 9 and a to f. `foo` is `666f6f`.
- **Base64**: [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648.txt) defines it. The name comes from its alphabet of 64 symbols (A to Z, a to z, 0 to 9, + and /), and each symbol carries 6 bits. Base64 also uses `=` for padding. Every 3 bytes become 4 characters.
- **Percent-encoding**, usually called URL encoding: it replaces each byte that a URL (Uniform Resource Locator) does not allow with `%` and two hex digits. So a space becomes `%20`. [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) names this encoding after the percent sign.

```
import base64
from urllib.parse import quote, unquote

data = b"foo"
print(base64.b64encode(data))
print(base64.b64encode(b"f"), base64.b64encode(b"fo"))
print(base64.b64decode("Zm9v"))
print(data.hex(), bytes.fromhex("666f6f"))
print(quote("a b/c?d=1&e"), quote("a b/c?d=1&e", safe=""))
print(unquote("%24%7Bjndi%3A"))
```
*Output: `b'Zm9v'` / `b'Zg==' b'Zm8='` / `b'foo'` / `666f6f b'foo'` / `a%20b/c%3Fd%3D1%26e a%20b%2Fc%3Fd%3D1%26e` / `${jndi:`*

**Animation: Three bytes become four base64 characters**
1. The bytes f, o, o are 0x66, 0x6f, 0x6f in hex. Written as bits, that is 24 binary digits in groups of 8.
2. Base64 regroups the same 24 bits into four groups of 6. Each 6-bit group is a number from 0 to 63.
3. 011001 is 25, 100110 is 38, 111101 is 61, 101111 is 47. In the base64 alphabet those are Z, m, 9 and v.
4. So foo encodes to Zm9v, 4 characters for 3 bytes. With only 1 or 2 bytes left over, = pads the end: f is Zg== and fo is Zm8=.

**Why attackers use encodings.** Attackers do not use encodings to hide from a determined analyst, because decoding takes one line. They use encodings to get past simple filters and to move binary data through text channels. MITRE ATT&CK lists standard encodings for command-and-control traffic as [T1132.001](https://attack.mitre.org/techniques/T1132/001/), and many groups use base64.

On Windows, PowerShell (Microsoft's command shell and scripting language, run as `pwsh` in current versions) has an `-EncodedCommand` parameter. The parameter accepts a script as base64. The [PowerShell docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh) say the encoded bytes must be UTF-16LE (two bytes per character, low byte first). Administrators use the parameter to avoid awkward quoting. Attackers use it to keep commands out of plain sight in process logs. Analysts decode these commands for review every day:

```
import base64

def decode_powershell(encoded):
    """Decode the text after pwsh -EncodedCommand for review."""
    raw = base64.b64decode(encoded, validate=True)
    return raw.decode("utf-16-le")

sample = "VwByAGkAdABlAC0ATwB1AHQAcAB1AHQAIAAnAGgAZQBsAGwAbwAnAA=="
print(decode_powershell(sample))
print(base64.b64decode(sample)[:8])
```
*Output: `Write-Output 'hello'` / `b'W\x00r\x00i\x00t\x00'`*

The second output line shows the raw bytes: a zero byte after every ASCII letter. That pattern is the fingerprint of UTF-16LE text. If you decode the bytes as UTF-8 instead, you get the right letters with an invisible null character between each pair. The null characters break every search you run on the text.

PowerShell itself also helps defenders. With Script Block Logging turned on, PowerShell records the decoded script text as event 4104 ([about_Logging_Windows](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows)). So you can search the code that ran. Windows PowerShell 5.1 (`powershell.exe`, still built into Windows) accepts the same `-EncodedCommand`.

**URL encoding and Log4Shell.** In December 2021, CVE-2021-44228 (Log4Shell) showed that Log4j, a Java logging library, would act on special lookup strings inside logged text. One example is a string that starts with `${jndi:`. JNDI is the Java Naming and Directory Interface, Java's way to look up objects on directory servers. Defenders hurried to search web logs for this lookup prefix. Cloudflare's [write-up](https://blog.cloudflare.com/exploitation-of-cve-2021-44228-before-public-disclosure-and-evolution-of-waf-evasion-patterns/) shows that attackers quickly rewrote the prefix with nested lookups, so a plain text search would miss it.

Encoding is the simplest version of the same trick. A string can arrive percent-encoded, perhaps twice. Then a search for the decoded form finds nothing. The defensive rule is to **decode before you match**:

```
from urllib.parse import unquote

def fully_unquote(text, max_rounds=5):
    for _ in range(max_rounds):
        decoded = unquote(text)
        if decoded == text:
            break
        text = decoded
    return text

def refang(ioc):
    return (ioc.replace("[.]", ".").replace("[:]", ":")
               .replace("hxxp", "http"))

seen = "GET /?q=%2524%257Bjndi%253A HTTP/1.1"
print("${jndi:" in seen)
print(unquote(seen))
print("${jndi:" in fully_unquote(seen))
print(refang("http[:]//www[.]iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com"))
```
*Output: `False` / `GET /?q=%24%7Bjndi%3A HTTP/1.1` / `True` / `http://www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com`*

**Animation: Decoding until nothing changes**
1. The logged request was encoded twice: % itself became %25, so the dollar sign is %2524.
2. A direct search for the lookup prefix finds nothing, and one round of unquote still leaves %24%7B. This is the miss a naive detector makes.
3. Round 1 of fully_unquote: %25 becomes %, so the text changes but is still encoded.
4. Round 2: %24, %7B and %3A become the dollar sign, the brace and the colon. The text changed again.
5. Round 3: unquote changes nothing, so the loop stops. max_rounds caps the work if someone sends a hundred layers.
6. Now the match succeeds. refang undoes the defanged form CISA used for the WannaCry domain so a tool can look it up.

**Defanging** means writing indicators so that nobody clicks them by accident: `hxxp` for http, `[.]` for a dot, `[:]` for a colon. The CISA WannaCry alert writes the malware's hard-coded domain as `http[:]//www[.]iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com`. Your tools should refang indicators (restore the working form) when they load them. Then they should defang the indicators again in anything a human will read, such as tickets and chat messages.

> **warn:** Never decode and then *run* what you decoded to see what it does. Decode to text, read the text and search it. Analysts become the next victim this way: they execute an unknown PowerShell or shell command, even in their own terminal. Use an isolated analysis sandbox if you truly need to see behaviour.

> **key:** Encoding is reversible formatting, not secrecy. Normalize data (decode, lowercase, refang) before you match it. Expect attackers to stack encodings to get past exact-match rules.

**Quiz:** Which statement about base64 is true?
A. It encrypts data with a fixed key built into the standard
B. It compresses data so it fits in URLs
C. It makes data about one third larger, turning every 3 bytes into 4 characters
D. It can only encode text, not binary files

*Answer:* C. It makes data about one third larger, turning every 3 bytes into 4 characters. Base64 carries 6 bits per character, so 24 bits (3 bytes) need 4 characters: roughly 33 percent growth. Base64 has no key and no compression. Its designers built it precisely for arbitrary binary data.

**Quiz:** Your detection searches web logs for a known-bad string and has never fired. A colleague finds the string percent-encoded twice in last week's logs. What is the best fix?
A. Add the twice-encoded form as a second exact string
B. Decode each field repeatedly until it stops changing, then search the decoded text
C. Search only for the % character
D. Base64-encode the logs first

*Answer:* B. Decode each field repeatedly until it stops changing, then search the decoded text. If you add encoded variants one by one, the list never ends: once, twice, mixed case hex, partial encoding. Instead, normalize the input to a fixed point and match once. That approach covers all of the variants. Keep a round limit so hostile input cannot make you loop forever.

## Lesson 9: HTTP and REST APIs: making requests safely

At some point, a script needs to ask another system a question. Is this address known to be malicious? Who owns this domain? Has anyone seen this file before? Those systems answer through an **API** (application programming interface: a documented way for one program to use another). Most security APIs use **HTTP** (Hypertext Transfer Protocol), the same protocol your browser uses.

An HTTP exchange is one request and one response:

- The **request** has a method (`GET` to read, `POST` to send data), a URL, **headers** and sometimes a body. Headers are name and value pairs, such as an API key.
- The **response** has a numeric **status code**, headers and a body, usually JSON. Codes in the 200s mean success. Codes in the 400s mean the client did something wrong (401 not authenticated, 404 not found, 429 too many requests). Codes in the 500s mean the server failed.

Many of these services call themselves **REST** APIs. REST (Representational State Transfer) is the name of the architectural style behind the web. Roy Fielding, an editor of the HTTP standard, gave the style this name in a [2000 doctoral dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm). In REST, things are resources named by URLs, and clients transfer representations of them (today, mostly JSON). In practice, "REST API" means a URL per thing, HTTP methods to act on it, and JSON in and out.

In Python, the usual tool is [Requests](https://requests.readthedocs.io/en/latest/user/advanced/), a third-party library. Install Requests inside a **virtual environment** (a private folder of packages for one project):

1. Run `python3 -m venv .venv`.
2. Run `source .venv/bin/activate` (on Windows, `.venv\Scripts\activate`).
3. Run `python3 -m pip install requests`.

Many Linux and macOS systems refuse a plain `pip install`. Three habits make Requests safe for security tooling.

```
import os
import requests

API_KEY = os.environ.get("VT_API_KEY")
if not API_KEY:
    raise SystemExit("set VT_API_KEY first")

def get_json(url):
    r = requests.get(url, headers={"x-apikey": API_KEY},
                     timeout=(3.05, 10))
    r.raise_for_status()
    return r.json()
```
*A minimal, safe GET helper. If you run it without the variable set, it prints `set VT_API_KEY first` and exits with status 1.*

**1. Always set a timeout.** The Requests documentation is blunt: by default, requests do not time out. Without a timeout, your code may hang for minutes or more. `timeout=(3.05, 10)` allows 3.05 seconds to connect and 10 seconds between bytes of the response. A hung enrichment job is a silent failure: alerts collect without enrichment, and nothing reports an error.

**2. Check the status.** `r.raise_for_status()` raises `requests.HTTPError` for any 4xx or 5xx response. Without this check, an error page becomes your "data". Then `r.json()` either fails in a confusing way or returns an error object that you treat as a result.

**3. Keep TLS verification on.** HTTPS is HTTP inside TLS (Transport Layer Security). TLS encrypts the connection and proves the server's identity with a certificate. Requests verifies certificates by default. If you pass `verify=False` to silence an error, you turn that proof off. Then anyone on the network path could pose as the API and read your key.

**Animation: Three things that can happen to one API call**
1. The script sends a GET for one file report, with the API key in the x-apikey header and a timeout set.
2. Normal case: 200 with a JSON body. raise_for_status does nothing and r.json() parses the body into dicts and lists.
3. The key is missing or wrong: the server answers 401. raise_for_status turns it into an HTTPError instead of letting an error body pass as data.
4. The server accepts the connection but never answers. With timeout=(3.05, 10) the script gets ReadTimeout after 10 quiet seconds; with no timeout it would wait indefinitely.

**Where the key lives.** An API key is a password for a program, so you must never write it in the code. People commit code, paste it into tickets and share it with colleagues.

Instead, read the key from an **environment variable**: a named value that the operating system hands to every program it starts. You set `VT_API_KEY` in your shell or in your scheduler's secret store. Then `os.environ.get("VT_API_KEY")` reads it. The call returns `None` when the variable is missing, so the script can stop with a clear message.

**Real case: Microsoft AI research, 2023.** Researchers at Wiz, a cloud security company, [found](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers) a problem in a public Microsoft GitHub repository. The repository told readers to download AI models from an Azure Storage URL that carried a SAS (shared access signature) token. The token granted access to the entire storage account, not only the models. It gave full control rather than read-only rights, and it was valid until 2051.

Behind the token sat 38 TB of private data, including workstation backups with secrets, passwords and over 30,000 internal Teams messages. If you paste a credential into something public, everyone who reads it can see the credential, whatever its format.

> **warn:** Environment variables keep keys out of your code, not out of reach. Every process in the same environment can read them. Recall the Codecov compromise from lesson 7. The altered uploader sent CI environment variables, including credentials, tokens and keys, to the attacker. Codecov told affected customers to re-roll all of them.
> 
> Give each key the narrowest scope that the service allows. Never print a key in logs. Rotate a key when an attacker compromises anything that could read it.

**Quiz:** Your enrichment script calls `requests.get(url, headers=h)` with no timeout. One night, the provider's load balancer (the front server that spreads requests across its machines) accepts connections but stops answering. What happens?
A. Requests gives up after its default 30-second timeout
B. Python raises ConnectionError immediately
C. The operating system retries on another server
D. The call can wait indefinitely, so the job hangs and nothing reports an error

*Answer:* D. The call can wait indefinitely, so the job hangs and nothing reports an error. Requests has no default timeout. A connection that is open but silent can block the call indefinitely. In a scheduled job, that looks like "still running" rather than "failed". Always pass `timeout=`.

**Quiz:** A teammate fixes a certificate error by adding `verify=False`. What did that change do?
A. The script no longer checks that it is talking to the real server, so someone on the network path could impersonate the API and capture the key
B. Nothing important, the traffic is still encrypted so it is still safe
C. The request now uses plain HTTP
D. The API key is no longer sent

*Answer:* A. The script no longer checks that it is talking to the real server, so someone on the network path could impersonate the API and capture the key. Encryption without authentication protects you from nobody in particular. An attacker who intercepts the connection presents their own certificate. Your script accepts that certificate, and the attacker reads the key. Fix the trust problem instead, such as a missing corporate CA bundle or a wrong hostname. A CA bundle is the file of certificate authorities (CAs) that your script trusts to vouch for servers.

## Lesson 10: Enriching indicators: threat-intel lookups within rate limits

**Enrichment** means adding context to a bare indicator before a human looks at it. An alert that says "file 5bef35..." is a puzzle. An alert that says "file 5bef35..., flagged malicious by many engines, first reported as the WannaCry dropper" is a decision. Analysts enrich all day, so enrichment is the first thing teams automate.

The pattern is the same for every provider:

1. Validate the indicator.
2. Call the provider's API with your key.
3. Interpret the answer.
4. Respect the rate limit.
5. Cache what you learned.

We use [VirusTotal](https://docs.virustotal.com/reference/file-info) because its API is well documented. VirusTotal is a service that scans files with many antivirus engines and other tools.

The VirusTotal v3 documentation specifies these facts:

- A file report is `GET https://www.virustotal.com/api/v3/files/{id}`, where `id` may be a SHA-256, SHA-1 or MD5 hash.
- Every request carries your key in the `x-apikey` header.
- The report's `data.attributes.last_analysis_stats` is a dict of counts from the latest scan, such as `malicious`, `suspicious` and `undetected`.
- A hash that VirusTotal has never seen returns 404 with `NotFoundError`. A request over a quota returns 429 with `QuotaExceededError`.
- The free [Public API](https://docs.virustotal.com/reference/public-vs-premium-api) allows 500 requests per day and 4 per minute. You must not use the Public API in commercial products or services. You also must not use it in business workflows that do not contribute new files. At work, you use your organization's licensed feed, and the code pattern does not change.

**Rate limits** are how a service shares capacity: each key gets a fixed number of requests per minute or per day. [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.txt) defines status 429 Too Many Requests. The RFC says the response may include a `Retry-After` header, which tells you how long to wait. HTTP allows Retry-After to be a number of seconds or a date. The code below handles only seconds. A date would raise ValueError in `int()`.

A polite client paces itself, so it rarely sees 429. When it does see 429, it waits and retries a bounded number of times. It does not hammer the server, and it does not give up on the whole batch.

```
import re
import time
import requests

VT = "https://www.virustotal.com/api/v3"
HASH_RE = re.compile(r"[0-9a-f]{32}|[0-9a-f]{40}|[0-9a-f]{64}")

def lookup_hash(session, h, base=VT, max_tries=3):
    if not HASH_RE.fullmatch(h):
        raise ValueError(f"not an MD5, SHA-1 or SHA-256: {h!r}")
    for attempt in range(max_tries):
        r = session.get(f"{base}/files/{h}", timeout=(3.05, 10))
        if r.status_code == 404:
            return {"hash": h, "known": False}
        if r.status_code == 429:
            time.sleep(int(r.headers.get("Retry-After", "60")))
            continue
        r.raise_for_status()
        stats = r.json()["data"]["attributes"]["last_analysis_stats"]
        return {"hash": h, "known": True,
                "malicious": stats["malicious"]}
    raise RuntimeError(f"gave up on {h} after {max_tries} tries")

def enrich(hashes, api_key, base=VT, per_minute=4):
    session = requests.Session()
    session.headers["x-apikey"] = api_key
    cache = {}
    results = []
    for raw in hashes:
        h = raw.strip().lower()
        if h not in cache:
            try:
                cache[h] = lookup_hash(session, h, base)
            except (ValueError, RuntimeError,
                    requests.RequestException) as e:
                cache[h] = {"hash": h, "error": str(e)}
            time.sleep(60 / per_minute)
        results.append(cache[h])
    return results
```
*enrich.py: validate, look up, interpret, pace, cache. In enrich, a bad or failed item becomes an error entry instead of stopping the whole run.*

**Animation: One lookup that hits the rate limit and recovers**
1. First, the hash must look like an MD5, SHA-1 or SHA-256 in lowercase hex. Anything else never reaches the URL.
2. Attempt 0: the request goes out with the session's x-apikey header and a timeout.
3. The server answers 429. The code sleeps for Retry-After seconds (60 if the header is absent) and continue starts the next attempt.
4. Attempt 1: same request, now within quota.
5. 200 this time. Neither the 404 nor the 429 branch runs, and raise_for_status passes.
6. Walk down the JSON to the stats dict and return a small summary. After max_tries failed attempts, the final line raises instead of looping forever.

**Animation: Pacing five hashes at 4 requests per minute**
1. Simplified: each call is drawn as 1 s. After every lookup, enrich sleeps 60 / 4 = 15 s, so at most 4 calls start in any minute.
2. Hash 3 gets 429 anyway, perhaps because another script shares the key. The server says Retry-After: 30, so the code waits 30 s and retries.
3. Item 5 repeats hash 1 (in capitals). After normalizing it is already in the cache, so it costs no request and no sleep, and item 6 (hash 5) is looked up at once. The run ends at 111 s, after the last 15 s pace.

We tested the code against a local stand-in server (not VirusTotal) that answered with a made-up count. The input was `5BEF35...` (capitals), then the MD5 of the harmless notes.txt, then `5bef35...` again. The results were:

- known and malicious for the first hash
- `{'known': False}` for the harmless file
- the first result again from the cache, with no third request

When we passed `"../../users/me"` to `lookup_hash`, it raised `ValueError: not an MD5, SHA-1 or SHA-256` before the code sent any request. Inside `enrich`, the same input becomes an error entry, and `enrich` still looks up the other hashes.

> **warn:** A 404 means "this service has never seen the file", not "this file is safe". New or targeted malware is exactly what nobody has uploaded yet. Report unknown as unknown. Look up hashes, and do not upload files. VirusTotal's [How it works](https://docs.virustotal.com/docs/how-it-works) page says that VirusTotal may share submitted files with its premium customers. So an upload can leak a confidential document or alert an attacker.

**Predict:** `lookup_hash` checks the hash against a strict pattern before it puts the hash into the URL. Why, when the API would return 404 for garbage anyway?

*Answer:* The string becomes part of a URL path, and you do not control where indicators come from. They arrive from alerts, emails and pasted tickets, and attackers write some of them. A value like `../../users/me`, or one that contains `?` or `#`, changes which URL the code requests. Then your key could go to an endpoint you never meant to call. With `fullmatch` on a strict allow-list pattern, only well-formed hashes can ever go out. The check also catches honest mistakes before they waste quota, such as a hash with a trailing space.

> **key:** Every enrichment client needs the same five parts:
> 
> - strict input validation
> - a timeout
> - explicit handling of 404 and 429
> - a pace that respects the documented limit
> - a cache, so duplicates are free

**Quiz:** Your free-tier key allows 4 lookups per minute. A morning alert lists 600 unique hashes. With 15-second pacing and no 429s, roughly how long does enrichment take?
A. About 2.5 minutes
B. About 40 minutes
C. About 2.5 hours, and the free daily allowance of 500 runs out first anyway
D. About 15 seconds, because the requests run in parallel

*Answer:* C. About 2.5 hours, and the free daily allowance of 500 runs out first anyway. 600 lookups at 4 per minute is 150 minutes. The Public API also caps a key at 500 requests per day, so the last 100 lookups would fail. This arithmetic is the case for a licensed feed, a local cache shared across runs, or deduplication and prioritization before you look anything up.

## Lesson 11: Turning a script into a command-line tool with argparse

A script with the file name and threshold written inside it works for you, today. A **tool** takes its inputs from the command line, prints help and reports clear errors. It also tells the caller how the run went. Then a teammate, a cron job or a SOAR platform can run it without reading the code. A cron job is a task the Unix scheduler cron runs on a timetable. SOAR stands for security orchestration, automation and response.

A **CLI** (command-line interface) passes your program a list of words called **arguments**. In `python3 authscan.py auth.log -t 3`, the arguments are `auth.log`, `-t` and `3`. Python's standard [argparse](https://docs.python.org/3/library/argparse.html) module (argument parser) turns that list into named values. It also checks their types and generates `--help` for free.

```
import argparse
import json
import re
import sys
from collections import Counter

LINE = re.compile(
    r"(?P<result>Failed|Accepted) \S+ for (?:invalid user )?"
    r"(?P<user>\S+) from (?P<ip>\S+) port \d+ ssh2$"
)

def scan(lines, threshold):
    failures = Counter()
    alerts = []
    for line in lines:
        m = LINE.search(line)
        if m is None:
            continue
        ip, user = m["ip"], m["user"]
        if m["result"] == "Failed":
            failures[ip] += 1
        elif failures[ip] >= threshold:
            alerts.append(f"{user} logged in from {ip} "
                          f"after {failures[ip]} failures")
    return failures, alerts

def main(argv=None):
    p = argparse.ArgumentParser(
        prog="authscan", description="Flag SSH logins after many failures.")
    p.add_argument("logfile", help="path to an sshd auth log")
    p.add_argument("-t", "--threshold", type=int, default=5,
                   help="failures before a success is suspicious")
    p.add_argument("--json", action="store_true", help="print JSON")
    args = p.parse_args(argv)
    try:
        with open(args.logfile, encoding="utf-8", errors="replace") as f:
            failures, alerts = scan(f, args.threshold)
    except OSError as e:
        print(f"authscan: {e}", file=sys.stderr)
        return 2
    if args.json:
        print(json.dumps({"failures": failures, "alerts": alerts}))
    else:
        for a in alerts:
            print("ALERT:", a)
    return 1 if alerts else 0

if __name__ == "__main__":
    sys.exit(main())
```
*authscan.py: the parser from lesson 5, grown into a tool. It flags any successful login from an address that already failed at least threshold times.*

How the pieces fit:

- `add_argument("logfile")` is a **positional** argument. It is required, and argparse identifies it by its position.
- `add_argument("-t", "--threshold", type=int, default=5)` is an **option**. It is optional, argparse converts it to an integer, and its value is 5 if absent. argparse rejects `-t five` with a usage message.
- `action="store_true"` makes `--json` a flag: if the flag is present, its value is `True`.
- `if __name__ == "__main__":` is true only when you run the file directly. When a test imports `authscan`, `__name__` is `"authscan"`, so `main()` does not run on import.
- `main(argv=None)` lets tests pass a list of arguments. `None` means "use the real command line".

**Animation: scan() over the 203.0.113.7 lines of auth.log**
1. One pattern now covers both outcomes: the result group captures Failed or Accepted.
2. Line 4 of auth.log is an Invalid user line. It does not fit the pattern, so search returns None and the loop moves on.
3. Failed password for invalid user admin from 203.0.113.7: a failure, so the count for that address goes up.
4. Four more failures from the same address with other usernames bring the count to 5.
5. Accepted password for deploy from 203.0.113.7. Not a failure, so the elif checks 5 >= threshold (5): true, and an alert is recorded.

**Exit codes** are how a program reports its result to whatever ran it. 0 means success, and any other value means something to look at. authscan returns 0 for no alerts, 1 for alerts and 2 for an error. Code 2 is the same code that argparse itself uses for bad arguments. A scheduler or SOAR playbook can branch on that number without parsing text.

The tool also separates its outputs. Results go to **stdout** (standard output). Problems go to **stderr** (standard error) through `print(..., file=sys.stderr)`. So if someone pipes the results into another program, error messages do not mix into the data. `--json` prints machine-readable output for the next tool in the chain.

```
python3 authscan.py auth.log            # ALERT: deploy logged in from 203.0.113.7 after 5 failures   (exit 1)
python3 authscan.py auth.log -t 6       # no output   (exit 0)
python3 authscan.py auth.log --json     # {"failures": {"192.0.2.55": 3, "203.0.113.7": 5, "2001:db8::5": 1}, "alerts": [...]}
python3 authscan.py nope.log            # authscan: [Errno 2] No such file or directory: 'nope.log'   (stderr, exit 2)
python3 authscan.py auth.log -t five    # usage: authscan [-h] [-t THRESHOLD] [--json] logfile, then authscan: error: argument -t/--threshold: invalid int value: 'five'   (stderr, exit 2)
```
*Five runs against the sample log, with what each run printed and its exit code.*

**Animation: Where each part of the tool's output goes**
1. The shell passes words, argparse turns them into typed values and hands them to scan.
2. Normal run: alerts go to stdout, where a person reads them or a pipe carries them on.
3. Problems go to stderr: a bad argument from argparse, or a missing file caught as OSError. The data stream stays clean.
4. The exit code travels back to the caller, which can open a ticket on 1 and page someone on 2.

> **tip:** Run `python3 authscan.py --help`, and argparse prints the usage line, every argument and its help text. Good `help=` strings are the cheapest documentation you will ever produce.

**Quiz:** authscan exits with code 2 when the log file is missing. A teammate suggests that it return 0 instead, "since no alerts were found". Why is returning 0 a bad idea?
A. Exit code 0 is reserved for Windows
B. A scheduler would read 0 as a clean run, so a deleted or rotated log would look exactly like a quiet night
C. argparse will crash if main returns 0
D. It makes the JSON output invalid

*Answer:* B. A scheduler would read 0 as a clean run, so a deleted or rotated log would look exactly like a quiet night. Exit codes are the contract with automation. "Could not check" must never look like "checked, nothing found". This matters even more because attackers delete logs. Keep the error distinct and loud.

**Quiz:** Why does the file end with `if __name__ == "__main__": sys.exit(main())` and not only `sys.exit(main())`?
A. So that importing authscan from a test runs no code and does not exit the test runner
B. It makes the script run faster
C. Because argparse requires it
D. So the script only works on Linux

*Answer:* A. So that importing authscan from a test runs no code and does not exit the test runner. Importing a module runs its top-level code. Without the guard, `from authscan import scan` in a test file would parse the test runner's own arguments and call sys.exit. The guard is true only when you execute the file directly.

## Lesson 12: Safe coding habits: no eval, no shell strings, no secrets in code

Security scripts handle hostile input by design: log lines written by attackers, indicators pasted from phishing emails, fields from compromised hosts. Your tool can become the vulnerability. Three habits prevent most of these problems, and a scanner can check the habits for you.

**Habit 1: never eval data.** `eval(text)` (short for evaluate) runs `text` as Python code. The [built-in functions docs](https://docs.python.org/3/library/functions.html) warn that eval executes arbitrary code. They also warn that calling it with untrusted input leads to security vulnerabilities.

People use eval to turn `"[1, 2]"` or `"{'a': 1}"` into a value. Use the parser that matches the format instead. Use `json.loads` for JSON. Use `ast.literal_eval` for Python literals: it accepts only strings, bytes, numbers, tuples, lists, dicts, sets, booleans, `None` and `Ellipsis`. The same rule applies to `pickle`. Its docs state that the module is not secure and that malicious pickle data can execute code during unpickling.

```
import ast
import json

text = '{"threshold": 5, "allow": ["10.0.0.0/8"]}'
print(json.loads(text)["threshold"])
print(ast.literal_eval("[1, 'two', {'three': 3}]"))
try:
    ast.literal_eval("__import__('os').getcwd()")
except ValueError as e:
    print("refused:", type(e).__name__)
print(eval("__import__('os').getcwd()") == __import__("os").getcwd())
```
*Output: `5` / `[1, 'two', {'three': 3}]` / `refused: ValueError` / `True`. The last line shows eval happily running a function call that came in as text.*

**Habit 2: run programs with a list, not a shell string.** `subprocess.run` starts another program. Given a list, it passes each item to the program as one argument. The program receives these items as its argv (short for argument vector). The [subprocess docs](https://docs.python.org/3/library/subprocess.html) note that no shell is involved in this case, so shell metacharacters pass through safely.

Given a single string with `shell=True`, `subprocess.run` hands the string to the system shell (`/bin/sh` on Unix). The shell treats `;`, `|`, `&&` and backticks as instructions. The docs make the quoting your job: with `shell=True` it is the application's responsibility to quote everything correctly to avoid shell injection.

```
import subprocess

host = "example.com; echo INJECTED"   # text from a ticket or alert

# Vulnerable: one string, handed to /bin/sh, which splits on ;
subprocess.run(f"echo checking {host}", shell=True)

# Fixed: a list is passed straight to the program as argv, no shell
subprocess.run(["echo", "checking", host])
```
*Output: `checking example.com` / `INJECTED` / `checking example.com; echo INJECTED`. This textbook example uses a harmless echo, but the shell would run any command in its place.*

**Animation: The same hostile text, through a shell and through a list**
1. The value came from an alert field, so the attacker chose it. It contains a semicolon.
2. Vulnerable: with shell=True the f-string becomes one command line, and the shell reads ; as the end of one command and the start of the next.
3. Fixed: the list goes straight to the program as argv. echo gets checking and the whole hostile string as one argument, and simply prints it. No shell ever sees the semicolon.

The list form stops shell injection. But the program you call may still misread an argument, for example one that starts with `-`. So also validate inputs against what they should be.

For an address, `ipaddress.ip_address` from the [ipaddress module](https://docs.python.org/3/library/ipaddress.html) accepts only real IPv4 or IPv6 addresses. The module also answers allow-list questions safely, with no string-prefix tricks. For example, `ipaddress.ip_address("10.1.2.3") in ipaddress.ip_network("10.0.0.0/8")` is `True`. The next code checks a target with `ip_address` before it calls ping:

```
import ipaddress
import subprocess

def safe_ping(target):
    ip = ipaddress.ip_address(target)          # ValueError if not an IP
    return subprocess.run(["ping", "-c", "1", str(ip)],
                          capture_output=True, text=True, timeout=10)

try:
    safe_ping("192.0.2.1; echo INJECTED")
except ValueError as e:
    print("rejected:", e)
```
*Output: `rejected: '192.0.2.1; echo INJECTED' does not appear to be an IPv4 or IPv6 address`. Note the timeout on the child process too.*

**Habit 3: keep secrets out of code and out of repositories.**

- Read keys from environment variables or a secret manager (lesson 9).
- List local `.env` files in `.gitignore`, so you never commit them.
- When your code must create a token, use the `secrets` module. Its [docs](https://docs.python.org/3/library/secrets.html) say to use it in preference to the default random number generator in the `random` module for anything security related.

**Let a tool check you.** [Bandit](https://bandit.readthedocs.io/en/latest/) is a scanner for common security issues in Python code. It builds an AST (abstract syntax tree: the parsed structure of the program) from each file. Then it runs checks against the AST. We ran Bandit on a three-line file that uses `shell=True` and `eval`. It reported three issues:

- B602: subprocess call with shell=True, severity High.
- B307: use of possibly insecure function eval, suggesting `ast.literal_eval`, severity Medium.
- B404: a Low note that the code imports the subprocess module.

Install Bandit with `python3 -m pip install bandit`, run `bandit -r .`, and add it to CI.

> **key:** Data is never code. Parse data with a format-specific parser. Pass it to other programs as list arguments. Validate it against what it should be. Keep secrets in the environment, not in the file.

**Quiz:** Which call is safe when `domain` comes from an alert?
A. subprocess.run(f"whois {domain}", shell=True)
B. subprocess.run("whois " + domain, shell=True)
C. os.system("whois " + domain)
D. subprocess.run(["whois", domain], timeout=30)

*Answer:* D. subprocess.run(["whois", domain], timeout=30). Only the list form avoids the shell. The two shell=True strings and os.system all pass the text to /bin/sh. There, a semicolon or backtick in domain starts a new command. A check of domain against a strict pattern is still a good second layer.

**Quiz:** A colleague loads a config with `rules = eval(open("rules.txt").read())` because the file looks like a Python list. What should replace this call?
A. exec instead of eval
B. pickle.loads
C. ast.literal_eval, or better, store the rules as JSON and use json.loads
D. eval with a try/except around it

*Answer:* C. ast.literal_eval, or better, store the rules as JSON and use json.loads. literal_eval accepts only literal values, so it refuses a function call in the file with ValueError. JSON is even better because other tools can read it too. A try/except around eval does nothing: the injected code runs before any exception could happen. pickle and exec have the same problem.

## Lesson 13: Testing your script so it does not fail silently

Lesson 1 ended with a warning: security scripts fail by quietly counting the wrong thing. A **test** is a small piece of code that runs your code on input you chose. Then it checks for the answer you expect. When a test fails, you find out at your desk and not during an incident.

Python ships a test framework, [unittest](https://docs.python.org/3/library/unittest.html). Most teams use [pytest](https://docs.pytest.org/en/stable/getting-started.html), a third-party runner that needs less boilerplate code. Install it with `python3 -m pip install pytest` inside the virtual environment from lesson 9. pytest does three things:

- It finds files named `test_*.py`.
- It runs every function whose name starts with `test`.
- It reports any `assert` (a statement that raises an error when its condition is false) that fails.

```
from authscan import scan, main

FAIL = "sshd[1]: Failed password for {u} from {ip} port 2222 ssh2"
OK = "sshd[1]: Accepted password for {u} from {ip} port 2222 ssh2"

def test_success_after_many_failures_alerts():
    lines = [FAIL.format(u=f"user{i}", ip="203.0.113.7") for i in range(5)]
    lines.append(OK.format(u="deploy", ip="203.0.113.7"))
    failures, alerts = scan(lines, threshold=5)
    assert failures["203.0.113.7"] == 5
    assert alerts == ["deploy logged in from 203.0.113.7 after 5 failures"]

def test_below_threshold_is_quiet():
    lines = [FAIL.format(u="root", ip="192.0.2.55")] * 4
    lines.append(OK.format(u="root", ip="192.0.2.55"))
    assert scan(lines, threshold=5)[1] == []

def test_invalid_user_and_ipv6_are_counted():
    lines = [FAIL.format(u="invalid user oracle", ip="2001:db8::5")]
    failures, _ = scan(lines, threshold=5)
    assert failures == {"2001:db8::5": 1}

def test_missing_file_exits_2(capsys):
    assert main(["no-such.log"]) == 2
    assert "No such file" in capsys.readouterr().err
```
*test_authscan.py. Running `python3 -m pytest -q` prints `4 passed`.*

Each test checks one behaviour you care about. The tests use the exact log format from OpenSSH's source:

- A success after enough failures raises exactly one alert with the right wording.
- Four failures and a success stay quiet at threshold 5 (no false positives).
- scan counts both the `invalid user` form and an IPv6 address.
- A missing file returns exit code 2 and writes to stderr. `capsys` is a pytest **fixture**: a helper that pytest passes in by name. This fixture captures what the code printed.

Good test inputs are the awkward ones: the optional words, the other address family, the empty file, the line with bad bytes.

**Predict:** Someone "simplifies" the pattern in authscan.py by deleting the `(?:invalid user )?` group. The script still runs on the sample log without any error. Which test fails, and what does a missed match mean in production?

*Answer:* `test_invalid_user_and_ipv6_are_counted` fails with `assert Counter() == {'2001:db8::5': 1}`. Without the optional group, the pattern takes the word `invalid` as the username and no longer fits, so scan counts nothing. We ran exactly this change: `1 failed, 3 passed`. In production, attempts on usernames that do not exist (`admin`, `oracle`, `test`, the bulk of any credential stuffing run) would vanish from the counts. The attack would then sit below every threshold.

**Animation: The broken pattern meets the test**
1. The test builds one realistic line: a failed password for a username that does not exist, from an IPv6 address.
2. scan runs with the broken pattern. After for, it now expects the username then from, but the line continues invalid user oracle from, so search finds no match.
3. The assert compares the empty Counter with the expected count, fails, and pytest prints both sides so you see exactly what went wrong.

**Testing code that calls an API.** Tests must not touch the real service. Real calls would be slow, spend quota and need a real key. They would also fail whenever the network does. `lookup_hash` receives its session as a parameter, so a test can pass a **fake**: a tiny class with a `get` method that returns prepared responses. The `monkeypatch` fixture of pytest temporarily replaces `time.sleep`, so the 429 test skips the real wait.

```
import pytest
from enrich import lookup_hash

class FakeResponse:
    def __init__(self, status, body=None, headers=None):
        self.status_code = status
        self.headers = headers or {}
        self._body = body
    def json(self):
        return self._body
    def raise_for_status(self):
        if self.status_code >= 400:
            raise RuntimeError(self.status_code)

class FakeSession:
    def __init__(self, responses):
        self.responses = list(responses)
        self.urls = []
    def get(self, url, timeout):
        self.urls.append(url)
        return self.responses.pop(0)

H = "5bef35496fcbdbe841c82f4d1ab8b7c2"

def test_404_means_unknown_not_clean():
    s = FakeSession([FakeResponse(404)])
    assert lookup_hash(s, H) == {"hash": H, "known": False}

def test_429_waits_then_retries(monkeypatch):
    monkeypatch.setattr("time.sleep", lambda seconds: None)
    body = {"data": {"attributes": {"last_analysis_stats": {"malicious": 7}}}}
    s = FakeSession([FakeResponse(429, headers={"Retry-After": "1"}),
                     FakeResponse(200, body)])
    assert lookup_hash(s, H)["malicious"] == 7
    assert len(s.urls) == 2

def test_rejects_non_hash_input():
    with pytest.raises(ValueError):
        lookup_hash(FakeSession([]), "../../users/me")
```
*test_enrich.py. Running pytest prints `3 passed`, with no network access and no API key.*

**Animation: What the seven tests protect**
1. Tests per behaviour across both files. Each one encodes a mistake that would otherwise be silent: a missed format, a false alarm, a hidden error, a 404 read as clean, a hostile string in a URL.

> **key:** Test the awkward inputs and the failure paths, not only the happy path. Keep tests offline with fakes. A test suite lets you change a detection script without wondering what you broke.

**Where to practise legally.** Use your own machine and data that you have permission to handle, or platforms built for practice:

- [picoCTF](https://picoctf.org/) is Carnegie Mellon's free capture-the-flag practice. It is now part of the university's [CyLab Security Academy](https://cylabacademy.org). In its General Skills and Forensics challenges, Python decoding, hashing and parsing are the whole job.
- [Blue Team Labs Online](https://blueteamlabs.online/) offers defensive investigation challenges. They have real-looking logs and indicators to parse and enrich.
- The official [Python tutorial](https://docs.python.org/3/tutorial/) covers any language feature that this course used only briefly.

A good first project:

- Point authscan at a log from a lab virtual machine you own.
- Add a per-username count.
- Write the tests before you change the pattern.

**Quiz:** Why does test_enrich.py pass a FakeSession to lookup_hash instead of letting it call VirusTotal?
A. The real API does not support MD5
B. Tests should be fast, repeatable and offline: no quota, no key, and no failures caused by the network or by the service's data changing
C. pytest cannot import requests
D. Fakes make the code run in production too

*Answer:* B. Tests should be fast, repeatable and offline: no quota, no key, and no failures caused by the network or by the service's data changing. A test that depends on a live service fails for reasons unrelated to your code. It also spends real quota. A function that receives its dependencies (here, the session) as parameters is what makes fakes possible.

## Sources

- [Python documentation: re (regular expressions)](https://docs.python.org/3/library/re.html)
- [Python documentation: hashlib](https://docs.python.org/3/library/hashlib.html)
- [Python documentation: subprocess, Security Considerations](https://docs.python.org/3/library/subprocess.html)
- [Python documentation: argparse](https://docs.python.org/3/library/argparse.html)
- [Python documentation: csv](https://docs.python.org/3/library/csv.html)
- [Python documentation: Unicode HOWTO](https://docs.python.org/3/howto/unicode.html)
- [Python FAQ: Why is it called Python?](https://docs.python.org/3/faq/general.html)
- [Requests: Advanced Usage (timeouts, certificate verification)](https://requests.readthedocs.io/en/latest/user/advanced/)
- [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648.txt)
- [RFC 3986: URI Generic Syntax (percent-encoding)](https://www.rfc-editor.org/rfc/rfc3986.txt)
- [RFC 6585: Additional HTTP Status Codes (429 Too Many Requests)](https://www.rfc-editor.org/rfc/rfc6585.txt)
- [VirusTotal API v3: Get a file report](https://docs.virustotal.com/reference/file-info)
- [VirusTotal API v3: Public vs Premium API](https://docs.virustotal.com/reference/public-vs-premium-api)
- [OpenSSH portable source: auth.c (login log messages)](https://github.com/openssh/openssh-portable/blob/master/auth.c)
- [CISA (US-CERT) TA17-132A: Indicators Associated With WannaCry Ransomware](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware)
- [Mandiant: UNC5537 Targets Snowflake Customer Instances](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
- [Codecov: Bash Uploader Security Update](https://about.codecov.io/security-update/)
- [Wiz Research: 38TB of data accidentally exposed by Microsoft AI researchers](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers)
- [Cloudflare: Exploitation of Log4j CVE-2021-44228 and evolution of evasion](https://blog.cloudflare.com/exploitation-of-cve-2021-44228-before-public-disclosure-and-evolution-of-waf-evasion-patterns/)
- [OWASP: Credential stuffing](https://owasp.org/www-community/attacks/Credential_stuffing)
- [MITRE ATT&CK T1132.001: Data Encoding, Standard Encoding](https://attack.mitre.org/techniques/T1132/001/)
- [David Bianco: The Pyramid of Pain](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html)
- [Bandit documentation](https://bandit.readthedocs.io/en/latest/)
- [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html)
