# Encodings, parsers and Unicode attacks

Why two components read one input differently: double decoding, UTF-8 overlongs, normalisation, case mapping, confusables, bidi Trojan Source and URL, JSON, XML and multipart parser differentials, with fixes.

Security · Core · 16 lessons · about 176 minutes · https://devdump.katkode.com/courses/encoding-parsing-unicode-attacks

Why it matters: Bounty and appsec niche; level moved Foundation to Core because parser differentials need the web and injection background.

Prerequisites: [The browser security model](https://devdump.katkode.com/courses/web-security-model.md), [Python for security work: parsing, automating and calling APIs](https://devdump.katkode.com/courses/python-for-security.md)

## What you will learn

- Explain why check-then-transform and two-parser designs produce bypasses, and place each check after the last transformation
- Decode UTF-8, percent and base64 strictly and explain overlong forms, double decoding and non-canonical encodings
- Apply NFC, NFKC and case folding correctly, and test canonicalisation functions for idempotence
- Detect confusables with UTS #39 skeletons and explain how browsers decide to show an IDN as Punycode
- Explain how bidi controls make reviewed code differ from compiled code, and block them in CI
- Find and fix URL, JSON, XML, multipart and email parser differentials by parsing once and rejecting ambiguity
- Use the Spotify, Django, CouchDB, PHP-CGI, ruby-saml and Trojan Source cases to plan detection and response

## Lesson 1: One input, many readers: where encoding bugs come from

A request for a file passes through several programs before anything opens the file: maybe a gateway that filters requests, then the web framework, then your code, then the operating system. Each of them **reads** the bytes: it decodes them, splits them into parts, maybe tidies them up. If two of those readers turn the same bytes into different meanings, an attacker gets to choose which meaning each reader sees.

A tiny example. A filter refuses any path containing `..` (the parent-directory step: `a/../b` means `b`; using it to climb out of an allowed folder is called **path traversal**). The request asks for `%2e%2e/etc/passwd`. The filter sees no `..` and lets it through. The application then percent-decodes it, and `%2e` is a dot, so it opens `../etc/passwd`. (Path traversal itself, and safe path joins, are covered in Server-side attacks: SSRF, deserialization, XXE and file handling.)

Some words this course uses constantly:

- **Decoding**: turning an encoded form back into the value it stands for, like `%2e` into `.`. You met base64, hex and percent-encoding in Python for security work.
- **Parser**: code that turns text or bytes into structure, such as a URL into scheme, host and path, or JSON into a dictionary.
- **Canonical form**: the one standard spelling chosen for a value that can be written many ways. **Canonicalisation** is converting input into it. Microsoft's 2000 bulletin for an IIS (Internet Information Services, Microsoft's web server) traversal bug calls the root cause "a canonicalization error".
- **Parser differential**: GitHub Security Lab's (GitHub's vulnerability research team) definition is "when different parsers interpret the same input in different ways".

```
from urllib.parse import unquote

def filter_ok(path):           # layer 1: a gateway filter
    return ".." not in path

def app_open(path):            # layer 2: the app decodes, then uses it
    return "/srv/files/" + unquote(path)

for p in ["report.pdf", "../etc/passwd", "%2e%2e/etc/passwd"]:
    if filter_ok(p):
        print("ALLOWED", app_open(p))
    else:
        print("BLOCKED", p)
```
*Output: `ALLOWED /srv/files/report.pdf` / `BLOCKED ../etc/passwd` / `ALLOWED /srv/files/../etc/passwd`*

**Animation: Four readers, three different views of one path**
1. The raw request path arrives. Every box will read it, but not all of them read it the same way.
2. The gateway filter looks for `..` in the raw text. `%2e%2e` contains no dot at all, so the check passes.
3. The application percent-decodes the path. Now the value really is `../etc/passwd`, but nobody checks it again.
4. The filesystem resolves `..` and steps out of /srv/files. The check ran on one meaning; the action used another.
5. The fix moves the check to the last reader that changes the meaning: decode, resolve the full path, then check that exact path.

```
import os
from urllib.parse import unquote

BASE = "/srv/files"

def resolve(raw):
    path = unquote(raw)                      # decode exactly once
    full = os.path.normpath(os.path.join(BASE, path))
    if os.path.commonpath([BASE, full]) != BASE:
        raise ValueError("outside " + BASE)
    return full                              # check and use the same value

for p in ["report.pdf", "../etc/passwd", "%2e%2e/etc/passwd"]:
    try:
        print("ALLOWED", resolve(p))
    except ValueError as e:
        print("BLOCKED", p, "->", e)
```
*Output: `ALLOWED /srv/files/report.pdf` / `BLOCKED ../etc/passwd -> outside /srv/files` / `BLOCKED %2e%2e/etc/passwd -> outside /srv/files`. On a real server use `os.path.realpath`, which also follows symbolic links.*

Why the fix works: the check now runs on **the exact value that will be used**, after every step that can change its meaning. `os.path.normpath` resolves `..` the way the filesystem will, and `os.path.commonpath` confirms the result is still under the base folder. However the attacker spells the path, the decision is made on what it finally means.

Two root causes repeat through this whole course:

1. **Check, then transform.** Validation runs before a later step (decoding, normalising, case mapping, character set conversion) changes the data.
2. **One input, two parsers.** Two components each parse the same bytes and act on their own result.

HTTP request smuggling is the second pattern applied to message framing, where a proxy and a server disagree about where one request ends; it has its own course, HTTP request smuggling and web cache attacks. Injection, where data turns into code, is taught in Injection: when data becomes code. This course is about the text and structure layers underneath both.

> **warn:** Misconception: "the filter should just decode more". A filter in front of an application cannot know how many decoding or normalising steps come later, or in what order. Make the component that acts on the value own the check, and treat upstream filters as an extra layer, not the defence.

**Defender view.** Prevent: validate after the last transformation, in the component that acts; for file paths on Linux, `openat2` with `RESOLVE_BENEATH` makes the kernel enforce the folder at open time, so a symbolic link swapped in after the check cannot lead outside it. Detect: log both the raw request line and the decoded value your code used; a large difference between them (encoded dots, encoded slashes, `%25`) is a signal worth alerting on, and so is any request your strict decoder rejects. Respond: when you find a differential, fix the code path and then search past logs for raw values whose decoded form would have crossed the boundary.

> **key:** Check the value you will use, in the form you will use it, after every step that can change its meaning. Anything else is checking a different string.

**Quiz:** A gateway blocks paths containing `..`; the app behind it percent-decodes the path and opens the file. Which change actually closes the hole?
A. Make the gateway also block the string `%2e%2e`
B. Lower-case the path in the gateway before checking
C. In the app, decode, resolve the full path and check it is inside the base folder before opening
D. Return a generic error page so attackers learn less

*Answer:* C. In the app, decode, resolve the full path and check it is inside the base folder before opening. Blocking one encoded spelling leaves the others (`%2E%2e`, double encoding, and more). Resolving and checking the final path in the component that opens the file covers every spelling, because the decision is made on what the path finally means.

**Quiz:** Which situation is a parser differential?
A. A proxy and the server behind it decide differently where an HTTP request ends
B. A function crashes on an empty string
C. One library is slower than another at parsing JSON
D. A parser rejects input that breaks the specification

*Answer:* A. A proxy and the server behind it decide differently where an HTTP request ends. A differential is two parsers reaching different results from the same input. Speed, crashes on edge cases and strict rejection are not disagreements between two readers.

## Lesson 2: Many spellings of one value: UTF-8 overlongs and base64 slack

An attacker loves a value that can be written more than one way. If your check matches one spelling and a later decoder accepts another, the check is decoration. This lesson looks at two encodings you already use, UTF-8 and base64, and the spare room inside each that lazy decoders let through.

Recall from Python for security work: UTF-8 turns each Unicode code point into 1 to 4 bytes. The bit patterns are fixed by [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.txt):

- U+0000 to U+007F: `0xxxxxxx` (7 payload bits)
- U+0080 to U+07FF: `110xxxxx 10xxxxxx` (11 bits)
- U+0800 to U+FFFF: `1110xxxx 10xxxxxx 10xxxxxx` (16 bits)
- U+10000 to U+10FFFF: `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` (21 bits)

The leading bits of the first byte say how many bytes follow; every continuation byte starts with `10`.

Nothing in those patterns physically stops you from putting a small number into a big box. A dot is U+002E. Its correct encoding is the single byte `2E`. But the two-byte pattern has 11 payload bits, and 00000101110 is still 0x2E, so `110 00000` `10 101110`, the bytes `C0 AE`, would also mean "dot" to a decoder that only does the arithmetic. That is an **overlong encoding**: a longer-than-necessary form of a code point.

RFC 3629 makes overlongs illegal and warns about exactly this: a parser might block `2F 2E 2E 2F` (`/../`) yet accept `2F C0 AE 2E 2F`, and the RFC notes that this "has actually been used in a widespread virus attacking Web servers in 2001".

**Animation: A dot in one byte, and the same dot in an illegal two-byte box**
1. The dot U+002E in binary. Its correct UTF-8 form is one byte, 0x2E, pattern 0xxxxxxx.
2. A two-byte sequence carries 11 payload bits: 5 in the first byte after 110, 6 in the second after 10. The dot's 11-bit value fits.
3. Filling the box gives C0 AE. A decoder that just shifts and adds bits gets 0x2E back: a dot no byte-level check for 2E ever saw.
4. A conforming decoder rejects it: any lead byte C0 or C1 can only start an overlong, so RFC 3629 bans those bytes outright. Python's strict decoder raises an error.

```
def lenient_decode(data):
    """Toy decoder: handles 1- and 2-byte forms, never checks for overlongs."""
    out, i = [], 0
    while i < len(data):
        b = data[i]
        if b < 0x80:
            out.append(chr(b)); i += 1
        elif b >> 5 == 0b110:                      # 110xxxxx 10xxxxxx
            cp = ((b & 0x1F) << 6) | (data[i + 1] & 0x3F)
            out.append(chr(cp)); i += 2
        else:
            raise ValueError("unsupported byte")
    return "".join(out)

raw = bytes([0x2F, 0xC0, 0xAE, 0x2E, 0x2F])       # the RFC 3629 example
print(b"/../" in raw)                             # byte-level check
print(repr(lenient_decode(raw)))                  # toy decoder
try:
    raw.decode("utf-8")                           # strict decoder
except UnicodeDecodeError as e:
    print("strict:", e.reason)
print(".".encode("utf-8").hex(), "é".encode("utf-8").hex())
```
*Output: `False` / `'/../'` / `strict: invalid start byte` / `2e c3a9`. The toy decoder is deliberately wrong; Python's real one is strict.*

**Case: IIS, 2000.** Microsoft's bulletin [MS00-078](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2000/ms00-078) (17 October 2000, CVE-2000-0884, "Web Server Folder Traversal") describes a canonicalization error in IIS 4.0 and 5.0: a malformed URL could reach files anywhere on the drive holding the web folders. NVD's record says the URLs "contain UNICODE encoded characters". Requests ran as `IUSR_machinename`, the anonymous web account, which by default could run most operating system commands. The patch, the bulletin says, "eliminates the vulnerability by treating the malformed URL as invalid". That sentence is the whole defence for this lesson: reject, never repair.

Base64 has spare room too. It packs 6 bits per character, so one byte (8 bits) of input needs two characters (12 bits), and 4 of those bits are padding. [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648.txt) section 3.5 says encoders must set those **pad bits** to zero, and that otherwise "multiple base-encoded strings can be decoded to the same binary data"; decoders "MAY" reject non-zero pad bits. Section 3.3 adds that non-alphabet characters inside encoded data can be a covert channel.

Why it matters: if a system blocks or deduplicates by the encoded text (a list of known-bad tokens, a cache key, a signature over the string) but acts on the decoded bytes, two spellings of the same bytes split the decision from the action.

```
import base64, binascii

print(base64.b64decode("Zm8="), base64.b64decode("Zm9="))   # pad bits differ
print(base64.b64decode("Zm 8=\n"))                          # junk discarded
try:
    base64.b64decode("Zm 8=", validate=True)
except binascii.Error as e:
    print("validate=True:", e)

def strict_b64(s):
    data = base64.b64decode(s, validate=True)
    if base64.b64encode(data).decode() != s:      # round-trip check
        raise ValueError("non-canonical base64")
    return data

for s in ["Zm8=", "Zm9="]:
    try:
        print(s, strict_b64(s))
    except ValueError as e:
        print(s, e)
```
*Output: `b'fo' b'fo'` / `b'fo'` / `validate=True: Only base64 data is allowed` / `Zm8= b'fo'` / `Zm9= non-canonical base64`*

Read the output: `Zm8=` and `Zm9=` differ only in pad bits and decode to the same `fo`. Python's default decoder also silently discards characters outside the alphabet, so a space and a newline vanish. `validate=True` rejects those, and the round-trip check (decode, re-encode, compare) rejects any non-canonical string, because a conforming encoder only ever produces one spelling.

> **warn:** Do not "fix" malformed input by cleaning it up and carrying on. Repairing an overlong sequence or dropping junk characters creates exactly the second spelling an attacker needs. Strict decoders that raise an error give every component the same answer: invalid.

**Defender view.** Prevent: use strict decoders (`bytes.decode("utf-8")` with the default `errors="strict"` at trust boundaries, `b64decode(..., validate=True)` plus a round-trip check where the encoded form matters). Detect: count decode failures per client; a burst of invalid UTF-8 or invalid base64 in URLs and tokens is someone probing your decoders. Respond: return a 400 error, log the raw bytes in hex, and check whether any other component in the path accepted what yours rejected.

> **key:** An encoding is safe to check only if every value has exactly one valid spelling and every decoder rejects the rest.

**Quiz:** A lenient UTF-8 decoder receives the bytes `C0 AE`. What does it return, and what should a conforming decoder do?
A. Nothing; both decoders skip unknown bytes
B. Two Latin-1 characters, U+00C0 and U+00AE; accept them
C. A replacement character; accept it silently
D. An overlong dot `.`; reject the sequence as invalid

*Answer:* D. An overlong dot `.`; reject the sequence as invalid. 110 00000 10 101110 carries the value 0x2E, a dot. RFC 3629 forbids overlongs (C0 and C1 can never appear in valid UTF-8), so a conforming decoder must raise an error rather than produce the dot.

**Quiz:** Your API rejects a list of known-bad base64 tokens by comparing the token text, then decodes and uses the bytes. What is the most robust fix?
A. Also block the token with `==` appended
B. Decode strictly (reject junk and non-zero pad bits), then compare the decoded bytes
C. Lower-case tokens before comparing
D. Switch to hex encoding

*Answer:* B. Decode strictly (reject junk and non-zero pad bits), then compare the decoded bytes. Many strings can decode to the same bytes (non-zero pad bits, ignored junk characters). Comparing the decoded bytes, after a strict decode, makes the decision on the value you will use. Adding variants one at a time never ends.

## Lesson 3: Double decoding and path normalisation

Percent-encoding (from Python for security work) writes a byte as `%` and two hex digits, so `%2e` is a dot and `%25` is the percent sign itself. That last fact is the trap: `%252e` decodes once to `%2e`, and a second time to `.`.

The rule that keeps layered systems safe is simple to say: **each layer decodes exactly once, and the check runs on the value in the form the next consumer will use.** A **double decoding** bug is any design where one more decode happens after the check, so a value that looked harmless at check time becomes dangerous at use time.

**Case: IIS, 2001.** Microsoft bulletin [MS01-026](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2001/ms01-026) (14 May 2001) describes it precisely. When IIS received a request to run a program, it "performs a decoding pass to render the request in a canonical form, then performs security checks on the decoded request. A vulnerability results because a second, superfluous decoding pass is performed after the security checks are completed." A request could pass the check and then be "mapped via the second decoding pass" to a program outside the site's folders, such as an operating system command. NVD's entry for this bug, CVE-2001-0333, summarises it as encoding `..` and `\` characters twice.

```
from urllib.parse import unquote

def handle(raw):
    once = unquote(raw)                 # decode pass 1
    if ".." in once:                    # security check
        return "403 " + once
    twice = unquote(once)               # superfluous pass 2
    return "200 open " + twice

print(handle("docs/a.txt"))
print(handle("%2e%2e/secret"))
print(handle("%252e%252e/secret"))
```
*Output: `200 open docs/a.txt` / `403 ../secret` / `200 open ../secret`*

**Animation: The superfluous second decode**
1. A normal request. One decode gives `docs/a.txt`, no `..`, and the file opens.
2. Single-encoded dots decode to `../secret` in pass 1, and the check catches them.
3. Double-encoded: pass 1 turns `%25` into `%`, leaving `%2e%2e/secret`. There is still no `..` in the text, so the check passes.
4. The superfluous pass 2 now produces real dots after the check has already said yes.
5. The path that is opened is not the path that was checked. This is check-then-transform, exactly as in MS01-026.

```
from urllib.parse import unquote

def handle(raw):
    path = unquote(raw)                 # decode exactly once
    if "%" in path:                     # leftover escapes: refuse, never decode again
        return "400 " + path
    if ".." in path.split("/"):
        return "403 " + path
    return "200 open " + path

print(handle("docs/a.txt"))
print(handle("%2e%2e/secret"))
print(handle("%252e%252e/secret"))
```
*Output: `200 open docs/a.txt` / `403 ../secret` / `400 %2e%2e/secret`. A filename containing a literal percent sign would need a different design; the point is that no layer decodes again.*

> **warn:** This is the opposite of the detection advice in Python for security work, and both are right. When you *search logs*, decode repeatedly until the text stops changing, so you find every disguise. When you *enforce* a rule, decode exactly once and refuse whatever still looks encoded, so no later layer can produce a new meaning after you said yes.

**Path normalisation** is the same problem one step later. Before opening a file, servers clean the path: they resolve `.` and `..`, merge repeated slashes and, on Windows, treat `\` as a separator. If the cleaning and the access check disagree on any of these, traversal returns; Windows adds more spellings of one file, such as trailing dots and spaces (`secret.txt.` opens `secret.txt`), 8.3 short names and the `::$DATA` stream suffix.

**Case: Apache HTTP Server, 2021.** [CVE-2021-41773](https://nvd.nist.gov/vuln/detail/CVE-2021-41773) was "a flaw ... in a change made to path normalization" in Apache 2.4.49 that let URLs map to files outside directories set by `Alias`-like directives, wherever the default `Require all denied` protection had been removed; with CGI enabled it could run code. It was exploited in the wild, and the [Apache advisory page](https://httpd.apache.org/security/vulnerabilities_24.html) records that the 2.4.50 fix was itself incomplete (CVE-2021-42013). CISA (the US Cybersecurity and Infrastructure Security Agency) added both to its Known Exploited Vulnerabilities catalogue on 3 November 2021.

**Predict:** In the Apache case, what single configuration line limited the damage on servers that kept it, even while unpatched?

*Answer:* The default `Require all denied` on directories outside the ones the site serves. NVD's description says requests succeed only "if files outside of these directories are not protected by the usual default configuration". Path normalisation decided *which file*; the authorisation rule still decided *whether* it could be served. A deny-by-default filesystem policy is the layer that does not depend on any parser agreeing.

**Defender view.** Prevent: decode once per layer; resolve paths with the platform's own function (`os.path.realpath`) and compare with `os.path.commonpath`; keep deny-by-default access rules on everything outside the served folders; patch web servers quickly, because path handling bugs are mass-scanned. Detect: alert on `%25` followed by hex in request paths, on encoded slashes or dots, and on 400 or 403 bursts from one source; for Apache, look in access logs for requests whose path reaches outside your `Alias` targets. Respond: confirm which files were served (response sizes in access logs), rotate any secrets those files held, and patch.

**Quiz:** After the first decode your app sees `%2e%2e/secret`. Which response is safest for an enforcement point?
A. Reject the request because encoded characters remain after the one allowed decode
B. Decode again until nothing changes, then check
C. Strip every `%` and continue
D. Allow it, since it contains no `..`

*Answer:* A. Reject the request because encoded characters remain after the one allowed decode. Decoding again inside the enforcement point is the MS01-026 mistake moved one line up. Stripping creates yet another spelling. Refusing values that still look encoded means no later layer can turn them into something you never checked.

**Quiz:** Why is checking `".." in path` on the raw request weaker than resolving the path and checking where it lands?
A. Because `in` is slow on long strings
B. Because `..` is legal in file names
C. Because Python strings are immutable
D. Because the filesystem, not the string check, decides what `..`, separators and links finally mean

*Answer:* D. Because the filesystem, not the string check, decides what `..`, separators and links finally mean. Encodings, backslashes on Windows, repeated slashes and symbolic links all change where a path lands. Resolving first and checking the resolved location makes the decision on the same meaning the filesystem will use.

## Lesson 4: HTML character references and the order a browser decodes

Inside one HTML attribute, several languages are nested. Take `<a href="...">`: the attribute value is HTML text, which holds a URL, whose scheme decides what clicking does. The browser peels these layers from the outside in, and each layer has its own decoding rules.

The outermost layer is HTML. An HTML **character reference** writes a character by name or number: `&amp;` is `&`, `&#106;` is `j` (decimal 106), `&#x6a;` is also `j` (hex). The [HTML parsing rules](https://html.spec.whatwg.org/multipage/parsing.html) switch into a "character reference state" whenever they meet `&` inside a quoted attribute value, so references are replaced before anything else ever reads the value.

The next layer is the URL. The WHATWG (Web Hypertext Application Technology Working Group, the browser makers' standards body) [URL Standard](https://url.spec.whatwg.org/) says a browser must "remove any leading and trailing C0 control or space" from the input and "remove all ASCII tab or newline" from anywhere in it. (C0 controls are the invisible characters U+0000 to U+001F.) Scheme names are also matched without regard to case.

You met the Samy worm in The browser security model. Samy Kamkar's own technical write-up records one detail that belongs here: MySpace stripped the word `javascript` from profiles, but some browsers of 2005 read `java` + newline + `script` as `javascript` inside a CSS `url(...)` value. A filter and a browser disagreed about what a newline inside a scheme means. Today's URL Standard makes dropping that newline the official rule for every browser.

```
import html, re

def naive_filter(href):                     # looks at the raw attribute text
    return "javascript:" not in href.lower()

def browser_view(href):                     # simplified model of the browser
    s = html.unescape(href)                 # 1. HTML parser decodes &...; refs
    s = re.sub(r"[\t\n\r]", "", s)          # 2. URL parser drops tab/newline
    s = s.strip("".join(map(chr, range(0x21))))  # and leading/trailing C0 + space
    return s.split(":", 1)[0].lower()       # 3. the scheme it will act on

for href in ["https://a.example/", "javascript:go()",
             "java&#x09;script:go()", "&#106;avascript:go()"]:
    print(f"{href:24} filter_ok={naive_filter(href)!s:5} scheme={browser_view(href)}")
```
*Output: the first two rows match the filter's view; for the last two the filter says True but the browser model still finds the scheme `javascript`. `go()` stands in for any script.*

**Animation: One attribute, three decoders, peeled from the outside in**
1. What the filter sees: the raw attribute text. No `javascript:` substring appears, so it passes.
2. Layer 1, the HTML parser: the character reference `&#x09;` becomes a real tab character (U+0009).
3. Layer 2, the URL parser: the Standard removes every ASCII tab or newline, so the tab disappears.
4. Layer 3: the scheme is now `javascript`, and clicking would run script. The check ran on layer 0; the action used layer 3.

The lesson is not "also block tabs". A blocklist would have to model every decoder in the browser, in the right order, forever. The fix flips the direction of the work:

1. Treat the user's URL as **plain text**, never as ready-made HTML.
2. Parse it with a real URL parser and **allow** only the schemes you want (`http`, `https`), with a host.
3. Encode it for the HTML attribute context on output, so the browser's HTML decoding gives back exactly the text you checked.

```
import html
from urllib.parse import urlsplit

def safe_href(value):
    """value is the user's URL as plain text, never pre-encoded HTML."""
    u = urlsplit(value)          # Python also drops tab/newline and leading C0
    if u.scheme not in ("http", "https") or not u.hostname:
        raise ValueError("scheme not allowed: " + repr(u.scheme))
    return '<a href="' + html.escape(value, quote=True) + '">link</a>'

for v in ["https://a.example/?q=1&r=2", "java\tscript:go()", "&#106;avascript:go()"]:
    try:
        print(safe_href(v))
    except ValueError as e:
        print("REJECTED", e)
```
*Output: `<a href="https://a.example/?q=1&amp;r=2">link</a>` / `REJECTED scheme not allowed: 'javascript'` / `REJECTED scheme not allowed: ''`*

Why it works: step 3 means the browser's layer-1 decode can only undo your own encoding (`&amp;` back to `&`), never introduce a new character, so layer 2 sees precisely the string that passed step 2. The third input shows the other half: written as text, `&#106;avascript:` has no valid scheme at all, and after encoding the browser would show it literally as `&#106;...` rather than decoding it.

Template engines that auto-escape attributes do step 3 for you; the scheme allowlist (step 2) they usually do not. Encoding rules per context (HTML body, attribute, JavaScript, URL) are covered in the course XSS, CSRF and client-side attacks, lesson "Context decides the encoding: body, attribute, JavaScript, URL". As a second layer, the CSP lesson in The browser security model showed that a policy with `script-src` set blocks `javascript:` URLs unless you explicitly allow them.

> **key:** Decoding order is outside-in: HTML first, then URL, then script. Check the innermost value as plain data, then encode it for each outer layer on the way out.

**Defender view.** Prevent: scheme allowlists on every user-supplied link, auto-escaping templates, and a CSP without `'unsafe-inline'`. Detect: CSP violation reports (the `report-to` or `report-uri` endpoint) naming `inline` sources on pages that show user links; stored values containing `&#` or control characters in fields meant to be URLs. Respond: find every stored record with a non-http(s) scheme after real URL parsing, neutralise them, and review which pages rendered them.

**Quiz:** A filter rejects attributes whose text contains `javascript:`. Which attribute text gets past it but still produces a `javascript` scheme in the browser?
A. `https://a.example/javascript:`
B. `JAVASCRIPT:go()` after the filter lower-cases
C. `&#106;avascript:go()`
D. `javascript%3Ago()`

*Answer:* C. `&#106;avascript:go()`. The HTML parser turns `&#106;` into `j` before the URL parser runs. The https URL only has `javascript:` in its path (and the filter blocks it anyway). A lower-casing filter catches `JAVASCRIPT:`. In `javascript%3Ago()`, `%3A` is not decoded when the scheme is parsed, so there is no `javascript:` scheme.

**Quiz:** Why should the scheme check run on the plain-text URL and not on the HTML you are about to output?
A. Plain text is shorter, so the check is faster
B. The plain-text value is what the browser's URL parser will see once it undoes your HTML encoding
C. Browsers ignore schemes in encoded HTML
D. HTML encoding removes the scheme

*Answer:* B. The plain-text value is what the browser's URL parser will see once it undoes your HTML encoding. Your attribute encoding is undone exactly once by the browser's HTML parser. Checking the plain value and then encoding it means the URL parser sees the same string your check approved.

## Lesson 5: Unicode normalisation: NFC, NFD, NFKC and NFKD

`é` can be stored two ways: as one code point, U+00E9 (LATIN SMALL LETTER E WITH ACUTE), or as two, `e` (U+0065) followed by U+0301 (COMBINING ACUTE ACCENT). They look identical and mean the same thing, yet `==` in Python says they differ, because it compares code points.

**Normalisation** fixes that by converting text to one agreed form. It is defined in Unicode Standard Annex #15 (UAX: a Unicode Standard Annex, part of the standard itself), [Unicode Normalization Forms](https://www.unicode.org/reports/tr15/). UAX #15 defines two kinds of sameness:

- **Canonical equivalence**: the same abstract character, which "when correctly displayed should always have the same visual appearance and behavior". The two `é` spellings are canonically equivalent, as are the OHM SIGN Ω (U+2126) and the Greek capital omega Ω (U+03A9).
- **Compatibility equivalence**: a weaker kind, where forms "may have distinct visual appearances or behaviors": the `ﬁ` ligature and `fi`, a superscript `⁵` and `5`, fullwidth `／` and `/`.

That gives four forms:

- **NFD**: canonical decomposition (split `é` into `e` + accent).
- **NFC**: canonical decomposition, then canonical composition (put it back together as U+00E9).
- **NFKD** and **NFKC**: the same, but using compatibility decomposition too, so `ﬁ` becomes `f` + `i` and `／` becomes `/`.

NF stands for Normalization Form; D for decomposition, C for composition. UAX #15 explains the K: "a K is used to stand for compatibility to avoid confusion with the C standing for composition". Every form is **idempotent**, meaning applying it twice gives the same result as once: `toNFKC(toNFKC(x)) = toNFKC(x)`.

```
from unicodedata import normalize, name

samples = ["é", "é", "Ω", "ﬁ", "／", "⁵", "ᴮ"]
for s in samples:
    print(" + ".join(f"U+{ord(c):04X}" for c in s).ljust(15),
          [normalize(f, s) for f in ("NFC", "NFD", "NFKC")],
          [f"U+{ord(c):04X}" for c in normalize("NFKC", s)])
print("é" == "é", normalize("NFC", "é") == normalize("NFC", "é"))
```
*Output, one line per sample (code points, then [NFC, NFD, NFKC], then the NFKC code points): `é` stays one code point; `e` + U+0301 composes to U+00E9; the ohm sign becomes U+03A9 even under NFC; `ﬁ`, `／`, `⁵` and `ᴮ` change only under NFKC (to `fi`, `/`, `5`, `B`). Last line: `False True`.*

**Animation: Six inputs through NFC and NFKC**
1. Six inputs, written as code points. The first two look identical on screen; so do the third and a Greek omega.
2. NFC merges canonical equivalents: both `é` spellings become U+00E9 and the ohm sign becomes omega. Compatibility characters are left alone.
3. NFKC also folds compatibility forms: the ligature splits into f and i, fullwidth solidus becomes `/` (U+002F), modifier ᴮ becomes B.
4. The red cells are the dangerous ones: NFKC can create ASCII syntax characters such as `/` from characters a check never thought were special.

Normalisation is good: [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.txt) points out that many spellings of "the same thing" affect matching, and that normalisation is the remedy. The bug is normalising **after** the check. NFKC turns characters with no special meaning into `/`, `.`, `:` and `@`, so a check on the raw text and an action on the normalised text see different strings.

```
from unicodedata import normalize

def save_name_bad(name):
    if "/" in name or ".." in name:          # check the raw text
        raise ValueError("bad name")
    return normalize("NFKC", name)           # normalise afterwards

def save_name_good(name):
    name = normalize("NFKC", name)           # normalise first
    if "/" in name or ".." in name:
        raise ValueError("bad name")
    return name

evil = "．．／config"           # fullwidth . . / then text
print(repr(save_name_bad(evil)))
try:
    save_name_good(evil)
except ValueError as e:
    print("good:", e)
```
*Output: `'../config'` / `good: bad name`. The input is fullwidth full stop, fullwidth full stop, fullwidth solidus, then `config`.*

**Case: Python's own URL parser, 2019.** [CVE-2019-9636](https://nvd.nist.gov/vuln/detail/CVE-2019-9636) affected `urllib.parse.urlsplit` and `urlparse`: "Improper Handling of Unicode Encoding (with an incorrect netloc) during NFKC normalization", and NVD says a crafted URL "could be incorrectly parsed to locate cookies or authentication data and send that information to a different host than when parsed correctly". The cause was characters in the host part that NFKC, which IDNA host encoding applies, turns into URL delimiters. The fix, documented in the [urllib.parse docs](https://docs.python.org/3/library/urllib.parse.html), makes `urlsplit` raise `ValueError` when characters in the host part decompose under NFKC into `/`, `?`, `#`, `@` or `:`. Python itself normalises source code this way: the language reference says "all names are converted into the normalization form NFKC while parsing", so `ｘ` and `x` are the same variable.

> **warn:** UAX #15: "Normalization Forms KC and KD must not be blindly applied to arbitrary text", because they erase distinctions that can matter. Use NFKC (usually with case folding, next lesson) for identifiers such as usernames, and NFC for stored text you will show back to people.

**Defender view.** Prevent: normalise first, then validate, then use the normalised value everywhere; or reject any identifier that is not already in normal form (`s != normalize("NFKC", s)`), which keeps one spelling per value. Detect: log when an input changes under normalisation in security-relevant fields (paths, hostnames, usernames); legitimate users rarely type fullwidth punctuation. Respond: re-run your validation over stored data in normalised form to find records that were accepted under the old order.

**Quiz:** Which pair is canonically equivalent (so equal after NFC), not just compatibility equivalent?
A. `ﬁ` (U+FB01) and `fi`
B. `／` (U+FF0F) and `/`
C. `⁵` (U+2075) and `5`
D. Ω OHM SIGN (U+2126) and Ω GREEK CAPITAL LETTER OMEGA (U+03A9)

*Answer:* D. Ω OHM SIGN (U+2126) and Ω GREEK CAPITAL LETTER OMEGA (U+03A9). UAX #15 lists the ohm sign as a canonical singleton: it never survives normalisation, even NFC. The ligature, fullwidth solidus and superscript five are compatibility equivalents and change only under NFKC or NFKD.

**Quiz:** A file name check rejects `/` and `..`, then the code stores `normalize("NFKC", name)`. What is wrong?
A. NFKC can produce `/` and `.` from fullwidth characters after the check has run
B. Nothing; NFKC only changes accents
C. NFKC is slower than NFC
D. NFKC turns file names upper-case

*Answer:* A. NFKC can produce `/` and `.` from fullwidth characters after the check has run. Fullwidth full stop and fullwidth solidus normalise to `.` and `/`. Normalise first, then check the normalised value, then use that same value.

## Lesson 6: Case mapping and case folding: when lower() is not one-to-one

For ASCII, upper and lower case are a neat pairing: 26 letters each way, one to one. Unicode case mapping is not. Some characters become two characters, some characters from different alphabets end up as the same letter, and some have no case at all.

- **Case mapping** (`upper()`, `lower()`) converts text for display.
- **Case folding** (`casefold()` in Python) is a separate mapping designed for caseless *comparison*: it is more aggressive, folding `ß` to `ss`, for instance.

```
cases = ["ß", "İ", "ı", "K", "ﬁ", "ς"]
for s in cases:
    print(f"U+{ord(s):04X} {s!r:6} upper={s.upper()!r:6} lower={s.lower()!r:9} "
          f"casefold={s.casefold()!r:6} len(lower)={len(s.lower())}")
```
*Output: ß upper-cases to `SS` (one character becomes two); İ (capital I with dot) lower-cases to two code points, `i` + U+0307; dotless ı upper-cases to plain ASCII `I`; the KELVIN SIGN lower-cases to ASCII `k`; `ﬁ` upper-cases to `FI`; final sigma ς case-folds to σ.*

Read the dotless ı row twice. It is a different letter from `i` (it belongs to Turkish and Azerbaijani), yet `"ı".upper()` is `"I"`, the same as `"i".upper()`. So two strings that differ can become equal after `upper()`. Likewise the KELVIN SIGN (U+212A) and ASCII `K` both lower-case to `k`.

That breaks a common pattern: "find the account whose email matches, ignoring case". Databases do this with `UPPER(email) = UPPER(?)` or with case-insensitive collations (collation: the database's rules for comparing and sorting text), and those rules may treat distinct strings as equal.

**Case: Django, December 2019.** Django is a popular Python web framework. Its [security release](https://www.djangoproject.com/weblog/2019/dec/18/security-releases/) for CVE-2019-19844 explains that the password-reset form used a case-insensitive query, so an attacker who knew a victim's address could "craft an email address which is distinct from the address associated with that account" but which "ceases to be distinct after case transformation" of Unicode characters. The reset email went to the address the attacker typed, so the attacker received a valid token for someone else's account. The team says the reporter, Simon Charette, noticed it after reading about a similar issue affecting GitHub.

Django's fix had two parts: after the database match, re-check equality in Python using the identifier comparison recommended by Unicode Technical Report #36 (apply NFKC, then case folding), and send the email to the address stored in the database, never the one submitted.

```
from unicodedata import normalize

USERS = ["admin@corp.example", "ana@corp.example"]

def reset_bad(submitted):
    for stored in USERS:                       # like UPPER(email) = UPPER(%s)
        if stored.upper() == submitted.upper():
            return f"token for {stored} mailed to {submitted}"
    return "no account"

def ci(s):                                     # UTR 36: NFKC then case fold
    return normalize("NFKC", s).casefold()

def reset_good(submitted):
    for stored in USERS:
        if stored.upper() == submitted.upper() and ci(stored) == ci(submitted):
            return f"token for {stored} mailed to {stored}"
    return "no account"

attempt = "admın@corp.example"           # dotless i (U+0131)
print(reset_bad(attempt))
print(reset_good(attempt))
print(reset_good("ADMIN@corp.example"))
```
*Output: `token for admin@corp.example mailed to admın@corp.example` / `no account` / `token for admin@corp.example mailed to admin@corp.example`. The attempt uses dotless ı (U+0131).*

**Animation: A reset request with a dotless i**
1. The attacker asks for a reset for `admın@corp.example`, with a dotless ı. It is a different address that the attacker can receive mail at.
2. The case-insensitive lookup upper-cases both sides. ı and i both become I, so the admin's row matches.
3. Vulnerable: the token for the admin account is mailed to the address the attacker typed.
4. Fixed version (the red arrow above was the old behaviour): re-compare NFKC + casefold in code (ı stays ı, so no match) and only ever mail the stored address.

Why both halves of the fix matter. The Python re-check removes the false match, so a lookalike address no longer finds the account. Sending to the stored address is the deeper fix: even if some future comparison bug matches the wrong row, the token goes to the real owner. Design rule: **a message that proves control of an address must go to the address on record**, not to user input.

Also enforce one canonical form at sign-up. Store a unique index on `casefold(NFKC(email))` (or the same for usernames) so two accounts can never differ only by case or compatibility form.

> **warn:** Locale-aware case mapping makes it worse: in Turkish, `I` lower-cases to dotless ı. Code that lower-cases with the server's locale can give different answers on different machines. For identifiers, use locale-independent case folding, as Python's `str.casefold()` is.

**Defender view.** Prevent: compare identifiers as `casefold(NFKC(x))` and enforce uniqueness on that form; in MySQL, remember that the default `utf8mb4_0900_ai_ci` collation also ignores accents (`admin` equals `ádmin`), older PAD SPACE collations ignore trailing spaces, and the legacy 3-byte `utf8` (utf8mb3) character set can silently cut a value short at its first 4-byte character when strict mode is off; send verification and reset messages only to stored addresses. Detect: password-reset requests whose submitted address is not byte-for-byte equal to the stored one; sign-ups whose canonical form collides with an existing account. Respond: invalidate outstanding reset tokens, review resets where the delivery address differed from the stored address, and notify affected users.

**Quiz:** Which pair of different strings compares equal after `.upper()`?
A. `1` and `l`
B. `a` and `á`
C. `ı` (dotless i) and `i`
D. `ß` and `s`

*Answer:* C. `ı` (dotless i) and `i`. Both `ı` and `i` upper-case to `I`. Accents survive case mapping (`á` gives `Á`), digits have no case, and `ß` upper-cases to `SS`, which is two letters, not one `S`.

**Quiz:** In Django's CVE-2019-19844 fix, why send the reset email to the stored address rather than the submitted one?
A. Stored addresses are already lower-case, so mail delivery is faster
B. The submitted address might contain spaces
C. It guarantees the token reaches the account's real owner even if the matching step is fooled
D. SMTP servers reject Unicode addresses

*Answer:* C. It guarantees the token reaches the account's real owner even if the matching step is fooled. The matching logic decides which account the token is for; the delivery address decides who receives it. Tying delivery to the stored address means a matching bug can at worst send the owner an unexpected email.

## Lesson 7: Canonical identifiers and idempotence: the Spotify takeover

Services that let people pick a username usually keep two versions of it. The **verbatim** name is what the person typed, kept for display. The **canonical** name is a standard form used for uniqueness and lookup, so `BigBird` and `bigbird` cannot be two different accounts. The function that makes the canonical name must have one property above all: it must be **idempotent**, meaning that applying it twice gives the same result as applying it once. Services pass usernames between many internal systems, and each may canonicalise "just to be safe". If a second application changes the name, two systems will be talking about two different accounts.

**Case: Spotify.** In a June 2013 post on the [Spotify engineering blog](https://engineering.atspotify.com/2013/06/creative-usernames/), Spotify's Mikael Goldmann describes an incident from "some years" earlier. Late on Good Friday, a user posted on the support forum that they could hijack accounts; within minutes the forum manager's account had a new password. The steps, as the post lists them: register a new account whose name is the victim's name written in modifier capital letters, `ᴮᴵᴳᴮᴵᴿᴰ` for a victim called `bigbird`; request a password reset for the new account; use the link from your own mailbox; then log in as `bigbird` with the new password.

Spotify canonicalised with `nodeprep`, a profile from XMPP (Extensible Messaging and Presence Protocol, a chat standard) implemented in the Twisted Python framework. Applied once, it turned `ᴮᴵᴳᴮᴵᴿᴰ` into `BIGBIRD`. Applied again, it gave `bigbird`.

**Animation: Three canonicalisations, two accounts**
1. Registration canonicalises once: ᴮᴵᴳᴮᴵᴿᴰ becomes BIGBIRD, which does not collide with the existing bigbird, so a new account is created.
2. The reset request canonicalises once again, finds the BIGBIRD account, and mails its link to the attacker's own address.
3. Using the link canonicalises the stored name BIGBIRD one more time. The non-idempotent function now yields bigbird.
4. The new password lands on the victim's account. Every step used the same function; it simply was not idempotent.

Why was nodeprep not idempotent? The post traced it down two layers. The nodeprep draft defines its tables for Unicode 3.2 input only, and the modifier letters are not in Unicode 3.2; neither the draft, Twisted, nor Spotify checked that. Worse, the bug "was not actually there from the start": Twisted relied on Python's `unicodedata` module, which raised an error for such input in Python 2.4 but not in 2.5. An interpreter upgrade silently removed a safety check. Twisted fixed the issue in version 11.0.0.

The IETF later replaced this whole family of string-preparation rules. [RFC 8264](https://www.rfc-editor.org/rfc/rfc8264.txt), the PRECIS framework (Preparation, Enforcement, and Comparison of Internationalized Strings), notes that its predecessor Stringprep "was tied to Unicode version 3.2", and warns that applying its own rules is "not necessarily an idempotent procedure", because NFKC after case mapping "can still yield uppercase characters".

```
from unicodedata import normalize

def canon(name):                    # toy: lower-case, THEN NFKC
    return normalize("NFKC", name.lower())

typed = "ᴮᴵᴳᴮᴵᴿᴰ"   # modifier capitals
once = canon(typed)
twice = canon(once)
print(typed, "->", once, "->", twice)
print("idempotent?", once == twice)

def canon_fixed(name):              # NFKC, case fold, repeat until stable
    for _ in range(4):              # first pass + up to 3 more (RFC 8264)
        nxt = normalize("NFKC", normalize("NFKC", name).casefold())
        if nxt == name:
            return name
        name = nxt
    raise ValueError("unstable name")

def can_register(name):             # Spotify's later fix: reject if a second pass changes it
    return canon(canon(name)) == canon(name)

print(canon_fixed(typed), can_register(typed), can_register("bigbird"))
```
*Output: `ᴮᴵᴳᴮᴵᴿᴰ -> BIGBIRD -> bigbird` / `idempotent? False` / `bigbird False True`. The toy `canon` lower-cases before NFKC, which reproduces the non-idempotence.*

Look at the output. `"ᴮ".lower()` changes nothing, because modifier letters have no lower-case form; NFKC then turns them into ASCII capitals. A second pass lower-cases those. Two defences appear in the code:

- `canon_fixed` follows RFC 8264: "apply the rules repeatedly until the output string is stable", and if it has not settled after three more applications, reject the input.
- `can_register` is Spotify's own fix: reject any name for which applying the function twice differs from applying it once. Spotify's first stopgap, used to reopen registration within hours, was stricter still: allow a username only if it is already equal to its own canonical form.

Spotify's post adds that the affected accounts were easy to find afterwards: look for accounts whose stored canonical name was not a fixed point, and each one pointed at a hijacked account.

> **key:** Test canonicalisation functions for idempotence (`f(f(x)) == f(x)`) on every input you accept, and refuse inputs that fail. Store and compare only the canonical form; never re-canonicalise an already-canonical value and expect it to stay put unless that property is enforced.

[RFC 8265](https://www.rfc-editor.org/rfc/rfc8265.txt), the PRECIS profile for usernames, shows a full modern recipe for its case-insensitive profile: map fullwidth and halfwidth characters to their normal width, allow only PRECIS identifier characters, then apply case mapping, normalisation and a directionality rule in that order, and finally make sure the result is not empty (a non-empty input can canonicalise to nothing). The order is specified because, as this lesson shows, the order changes the answer.

**Defender view.** Prevent: one shared canonicalisation library for every service, an idempotence check at sign-up, a unique index on the canonical column, and a regression test that pins behaviour across language and library upgrades (Spotify's bug arrived with an upgrade). Detect: periodically scan for stored canonical names where `f(stored) != stored`; alert on password resets where the canonical name of the reset target differs from that of the account changed. Respond: as Spotify did, close registration if needed, find non-fixed-point accounts, restore the victims, and reward the reporters (the post says the two users got premium months).

**Quiz:** Which property, missing from Spotify's canonicalisation, made the takeover possible?
A. Collision resistance, like a hash function
B. Idempotence: applying it twice must give the same result as once
C. Reversibility: the verbatim name must be recoverable
D. Speed: it must run in constant time

*Answer:* B. Idempotence: applying it twice must give the same result as once. The name was canonicalised at registration, at the reset request and again when the link was used. Because a second pass changed BIGBIRD into bigbird, the third step addressed a different account.

**Predict:** Spotify's interim fix allowed a new username only if it equalled its own canonical form. Would `BigBird` (ASCII, mixed case) pass that rule?

*Answer:* No. Its canonical form is `bigbird`, which differs from what was typed, so the stopgap refused it even though it is harmless. That is the trade-off of a fixed-point rule: very safe, slightly unfriendly. The later fix, rejecting only names where `f(f(x)) != f(x)`, accepts `BigBird`, because `f(f("BigBird"))` and `f("BigBird")` are both `bigbird`.

**Quiz:** RFC 8264 says to reapply PRECIS rules until the output is stable. What should happen if it is still changing after three extra rounds?
A. Reject the input string as invalid
B. Fall back to ASCII lower-casing
C. Use the last output anyway
D. Keep applying the rules until it stops

*Answer:* A. Reject the input string as invalid. The RFC says the implementation "SHOULD terminate application of the rules and reject the input string as invalid". Looping forever would be a denial-of-service risk, and accepting an unstable value recreates the Spotify bug.

## Lesson 8: Lossy conversion: Windows Best-Fit and PHP CVE-2024-4577

Not every system speaks Unicode end to end. Windows keeps two versions of many functions: Unicode ones with a `W` suffix for "wide" characters (UTF-16), such as `GetEnvironmentVariableW`, and ones with an `A` suffix for "ANSI" (American National Standards Institute: Microsoft says code page 1252 was based on an ANSI draft, and the name stuck), such as `GetEnvironmentVariableA`, that use the system's **ANSI code page** (ACP), a legacy character set of 8 to 16 bits per character chosen by the system's language settings (for example code page 932 for Japanese). When text crosses from the wide world into the ANSI world, characters the code page cannot represent must become something.

Windows can apply **Best-Fit** mapping: instead of `?`, it substitutes a character that looks or means about the same. That is friendly for displaying text. It is a disaster when the converted text is then *parsed*, because Best-Fit can create syntax characters that were not there when the input was checked.

Orange Tsai and splitline of DEVCORE, a Taiwanese security firm, documented this in their January 2025 research WorstFit. Examples from it, each visible in Microsoft's own [best-fit tables](https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WindowsBestFit/):

- U+00AD SOFT HYPHEN (an invisible hint where a word may be hyphenated) becomes `-` on the Chinese (936, 950) and Japanese (932) code pages.
- U+00A5 YEN SIGN becomes `\` on the Japanese code page 932, but `Y` on the Central European code page 1250, and stays unchanged on most others.
- Fullwidth forms such as U+FF0F `／` become `/`, and U+FF02 `＂` becomes `"` on code pages 125x and 874.

They also note the behaviour had been raised before, in Chris Weber's talk "Unicode Security" at Black Hat USA 2009 (Black Hat: a large annual security research conference).

**Animation: A check on the wide string, an action on the narrow one**
1. The web server receives a query string containing U+00AD, a soft hyphen, followed by text.
2. Simplified model: the program checks for a leading `-` before the conversion. U+00AD is not `-`, so the check passes.
3. The command line is converted to the ANSI code page. On 932, 936 or 950, Best-Fit maps the soft hyphen to `-`.
4. The child process parses its ANSI arguments and finds an option the check meant to forbid.
5. Fixes: stay wide end to end (W APIs, UTF-8 process code page), or convert first and check the converted bytes, refusing input the conversion changed.

**Case: PHP-CGI, June 2024.** PHP can run as a CGI program (Common Gateway Interface: the web server starts a program per request and passes it the request). Since a 2012 bug, CVE-2012-1823, PHP-CGI has carried a protection meant to stop query strings being read as command-line options. DEVCORE reported on 7 May 2024 that on Windows this protection could be bypassed: per [NVD's CVE-2024-4577](https://nvd.nist.gov/vuln/detail/CVE-2024-4577), when PHP-CGI runs under Apache on Windows with certain code pages, "Windows may use 'Best-Fit' behavior to replace characters in command line", and PHP "may misinterpret those characters as PHP options", which can reveal source code or run arbitrary PHP code. DEVCORE's [alert](https://devco.re/blog/2024/06/06/security-alert-cve-2024-4577-php-cgi-argument-injection-vulnerability-en/) names Chinese and Japanese code pages and notes that XAMPP for Windows (an Apache and PHP bundle) was vulnerable in its default configuration. Fixed versions shipped on 6 June 2024; CISA added the CVE to its Known Exploited Vulnerabilities catalogue on 12 June 2024.

```
# Toy model of a lossy "best-fit" conversion to a legacy code page.
# Real tables are per code page; these three entries follow DEVCORE's write-ups.
BEST_FIT = {"\u00ad": "-",  # soft hyphen to hyphen-minus (cp932/936/950)
            "¥": "\\",    # yen sign to backslash (cp932)
            "／": "/"}     # fullwidth solidus to solidus

def to_ansi(text):
    return "".join(BEST_FIT.get(c, c if ord(c) < 128 else "?") for c in text)

def launch_bad(arg):
    if arg.startswith("-"):              # check on the wide (UTF-16) string
        raise ValueError("options not allowed")
    return ["tool.exe", to_ansi(arg)]     # the child reads the ANSI copy

def launch_good(arg):
    narrow = to_ansi(arg)                # convert first, then check what the child sees
    if narrow != arg or narrow.startswith("-"):
        raise ValueError("refused: conversion changed the argument")
    return ["tool.exe", narrow]

arg = "\u00adv"                      # soft hyphen + v
print(launch_bad(arg))
try:
    launch_good(arg)
except ValueError as e:
    print(e)
```
*Output: `['tool.exe', '-v']` / `refused: conversion changed the argument`. A toy: the three-entry table is illustrative, not a real code page, and `tool.exe` stands for any program.*

Why `launch_good` works: it checks the string the child process will actually read, after the lossy step, and refuses any input that conversion altered. Even better is to remove the lossy step: call wide APIs end to end, set the process to the UTF-8 code page, and never build a command line from request data at all. WorstFit's own conclusion is that this is an operating-system-level problem that will keep reappearing until ANSI conversions are phased out, so the durable fix is to stop depending on them.

> **warn:** Escaping does not save you here. WorstFit shows arguments that were correctly quoted and escaped in UTF-16 becoming mis-split after conversion, because a fullwidth quote or a yen sign turns into a real quote or backslash after the escaping already ran.

**Defender view.** Prevent: patch PHP; do not expose `php-cgi` directly (use PHP-FPM, PHP's FastCGI Process Manager, or a module); in your own Windows code, use W APIs and the UTF-8 code page; never pass request data as process arguments. Detect: web logs with a soft hyphen (the byte `%AD`, which DEVCORE's temporary rewrite rule matched at the start of the query string, or `%C2%AD` in UTF-8) or fullwidth punctuation in query strings sent to CGI paths; process creation events (Windows Security event [4688](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4688), with command-line logging enabled) showing `php-cgi.exe` started with option-style arguments your configuration never passes. Respond: treat a hit as possible code execution: isolate the host, review what PHP ran, rotate secrets the server held.

**Quiz:** In the toy, why does the check `arg.startswith("-")` miss the attack?
A. Python's `startswith` ignores invisible characters
B. The child process strips the first character
C. The soft hyphen is a dash in every encoding
D. The check runs on the wide string, and only the later ANSI conversion turns U+00AD into `-`

*Answer:* D. The check runs on the wide string, and only the later ANSI conversion turns U+00AD into `-`. At check time the first character is U+00AD, which is not `-`. Best-Fit mapping happens afterwards, on the way to the ANSI command line, so the check and the child see different strings.

**Quiz:** Which change removes this whole class of bug from a Windows program, rather than patching one character?
A. Add U+00AD to a blocklist
B. Use the wide (W) APIs and UTF-8 end to end so no lossy ANSI conversion happens
C. Upper-case all arguments before checking
D. Escape arguments twice

*Answer:* B. Use the wide (W) APIs and UTF-8 end to end so no lossy ANSI conversion happens. Blocklists miss the next mapped character (yen sign, fullwidth quote, and more across many code pages). Removing the lossy conversion removes the second meaning.

## Lesson 9: Confusables and homoglyphs: UTS #39 skeletons

Some characters are drawn so alike that people cannot tell them apart: Latin `a` (U+0061) and Cyrillic `а` (U+0430), Latin `o` and Greek `ο`, or the pair `rn` and `m` in many fonts. Characters like these are called **homoglyphs** (glyph: the drawn shape of a character), and strings built from them are **confusables**. Unlike every earlier lesson, no decoder disagrees here: the computer sees two different strings perfectly well. The differential is between the computer and the human reading the screen.

Unicode's answer is [UTS #39, Unicode Security Mechanisms](https://www.unicode.org/reports/tr39/) (UTS: Unicode Technical Standard, a separate specification that builds on the core standard). It ships a data file, `confusables.txt`, mapping each character to a **prototype**: one or more exemplar characters it can be mistaken for. For example, the line `0441 ; 0063 ; MA` maps U+0441 CYRILLIC SMALL LETTER ES to U+0063 LATIN SMALL LETTER C (the third field is obsolete and always reads MA).

From that data UTS #39 defines a **skeleton**. The internal skeleton of a string X is computed as follows:

1. Convert X to NFD.
2. Remove characters with the property Default_Ignorable_Code_Point (invisible ones such as zero-width spaces).
3. Replace each character by its prototype.
4. Apply NFD again.

The skeleton used for comparison (bidiSkeleton) first reorders the string for display with the bidirectional text algorithm, then takes the internal skeleton. Two strings are **confusable** exactly when their skeletons are equal. The standard then names three classes: **single-script** confusables (the same script, like Croatian `ǉeto` and `ljeto`), **mixed-script** (no script in common, like `paypal` with two Cyrillic `а`), and **whole-script** (each string is itself in a single script, like Latin `scope` and Cyrillic `ѕсоре`).

```
import unicodedata

def load(path="confusables.txt"):
    table = {}
    for line in open(path, encoding="utf-8-sig"):
        line = line.split("#", 1)[0].strip()
        if line:
            src, dst, _ = [f.strip() for f in line.split(";")]
            table[chr(int(src, 16))] = "".join(chr(int(h, 16)) for h in dst.split())
    return table

TABLE = load()

def skeleton(s):
    """UTS #39 internalSkeleton, minus the default-ignorable removal step."""
    s = unicodedata.normalize("NFD", s)
    s = "".join(TABLE.get(c, c) for c in s)
    return unicodedata.normalize("NFD", s)

for a, b in [("paypal", "pаypаl"), ("scope", "ѕсоре"),
             ("rn", "m"), ("admin", "adm1n"), ("bob", "bab")]:
    print(a, b, skeleton(a), skeleton(b), skeleton(a) == skeleton(b))
```
*Output, one line per pair (a, b, skeleton(a), skeleton(b), confusable?): `paypal pаypаl paypal paypal True` / `scope ѕсоре scope scope True` / `rn m rn rn True` / `admin adm1n adrnin adrnln False` / `bob bab bob bab False`. Download confusables.txt from unicode.org/Public/security/latest/ first.*

**Animation: Computing a skeleton, one character at a time**
1. Input: `pаypаl`, where positions 1 and 4 are Cyrillic а (U+0430). On screen it is indistinguishable from paypal.
2. The script of each character. Mixed Latin and Cyrillic in one word is already suspicious, which is the idea behind restriction levels.
3. confusables.txt maps U+0430 to U+0061 (Latin a). Every other letter is its own prototype.
4. skeleton(pаypаl) equals skeleton(paypal), so UTS #39 calls them confusable: a mixed-script confusable, since their script sets share nothing.

Skeletons are a comparison key, not a display form: `skeleton("m")` is `rn`, which nobody would show to a user. UTS #55 (Unicode Source Code Handling) advises treating the skeleton operation "as a black box", because it is not defined code point by code point.

The other tool is **restriction levels**: UTS #39 grades a string as ASCII-Only, Single Script, Highly Restrictive (Latin plus Han with Japanese kana, Bopomofo or Korean Hangul), Moderately Restrictive (Latin plus one other recommended script, except Cyrillic or Greek), Minimally Restrictive, or Unrestricted. A username policy of "Moderately Restrictive or better" stops `pаypаl` (Latin plus Cyrillic) but not the all-Cyrillic `ѕсоре`, which is why whole-script confusables need the skeleton check too.

**Confusables in source code.** Nicholas Boucher and Ross Anderson of the University of Cambridge, the Trojan Source researchers of lesson 11, also showed functions whose names differ only by a homoglyph, for example `sayHello` and the same name with a Cyrillic `Н`; a malicious dependency can define the lookalike and the victim calls it. That is [CVE-2021-42694](https://nvd.nist.gov/vuln/detail/CVE-2021-42694). Rust, which allowed non-ASCII identifiers from version 1.53.0, shipped mitigations at the same time: its compiler warns by default about `confusable_idents` and `mixed_script_confusables`. UTS #55 recommends linters warn when an identifier is confusable with another relevant identifier, and describes the Rust compiler as implementing such a check across a whole crate (Rust's unit of compilation, such as one library).

> **tip:** Lookalike domains in phishing use the same data; the course Phishing, social engineering and email security covers them in "Lookalike domains and homoglyphs". The next lesson covers how browsers decide whether to show a domain in Unicode at all.

**Defender view.** Prevent: at sign-up, reject usernames and project names whose skeleton equals the skeleton of an existing or reserved name (`admin`, `support`, your brand); require Moderately Restrictive or better for identifiers; in code, keep the compiler's confusable warnings on and fail CI on them. Detect: report new accounts, packages or repositories whose skeleton collides with a popular one. Respond: suspend the lookalike, warn users who interacted with it, and add its skeleton to the reserved list.

**Quiz:** `ѕсоре` is written entirely in Cyrillic and `scope` entirely in Latin. Which check flags the pair?
A. A mixed-script check on each string
B. Comparing their NFKC forms
C. Comparing their UTS #39 skeletons
D. Comparing them after `casefold()`

*Answer:* C. Comparing their UTS #39 skeletons. Each string is single-script, so a mixed-script rule passes both. NFKC and case folding leave Cyrillic letters Cyrillic. Only the skeleton, which maps Cyrillic ѕ, с, о, р, е to Latin prototypes, shows they look the same.

**Quiz:** Why should you not display or store the skeleton as the user's name?
A. Skeletons are a comparison key that can change the visible text, for example m becomes rn
B. Skeletons are encrypted
C. Skeletons are always upper-case
D. Skeletons remove all digits

*Answer:* A. Skeletons are a comparison key that can change the visible text, for example m becomes rn. A skeleton maps characters to look-alike prototypes, which may be different characters or even sequences (`m` to `rn`). Keep the canonical name for identity and use the skeleton only to detect collisions.

## Lesson 10: Internationalised domain names, Punycode and what browsers show

DNS, the system that turns names into addresses, was built for ASCII letters, digits and hyphens. **IDNs** (internationalised domain names) allow other scripts by converting each label (the parts between dots) to an ASCII form before any DNS lookup. The conversion is called **Punycode**, defined in [RFC 3492](https://www.rfc-editor.org/rfc/rfc3492.txt) as "a Bootstring encoding of Unicode", and the converted label gets the prefix `xn--`, marking an ASCII-Compatible Encoding (ACE). The [Chromium IDN page](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md) gives the example `öbb.at` becoming `xn--bb-eka.at`.

The rules for which characters are allowed and how they are mapped before Punycode are called IDNA (Internationalized Domain Names in Applications), and there are three versions in use: IDNA2003, IDNA2008 ([RFC 5891](https://www.rfc-editor.org/rfc/rfc5891.txt), which obsoleted the 2003 protocol in 2010), and Unicode's UTS #46, a compatibility layer that browsers use. They do not agree: under UTS #46's transitional processing, now deprecated, `faß.de` becomes `fass.de`, while IDNA2008 keeps the ß, so one name can reach two different domains.

```
for host in ["öbb.at", "аpple.com", "аррӏе.com",
             "ⓖⓞⓞⓖⓛⓔ.com", "EXAMPLE.com"]:
    print(f"{host:12} -> {host.encode('idna').decode()}")
print(b"xn--80ak6aa92e.com".decode("idna"))
```
*Output: `öbb.at       -> xn--bb-eka.at` / `аpple.com    -> xn--pple-43d.com` / `аррӏе.com    -> xn--80ak6aa92e.com` / `ⓖⓞⓞⓖⓛⓔ.com   -> google.com` / `EXAMPLE.com  -> EXAMPLE.com` / `аррӏе.com`. Python's built-in `idna` codec implements IDNA2003 (RFC 3490).*

The fourth line is the surprise. IDNA2003 maps the circled letters `ⓖⓞⓞⓖⓛⓔ` to plain `google`, and so does the browser's URL parser (Node's WHATWG `URL` gives `google.com` too). IDNA2008 rejects them: the third-party `idna` package, which [Python's codec docs](https://docs.python.org/3/library/codecs.html) recommend if you need IDNA2008, raises `Codepoint U+24D6 at position 1 of 'ⓖⓞⓞⓖⓛⓔ' not allowed`, unless you switch on its UTS #46 mode, which again returns `google.com`. Orange Tsai's Black Hat USA 2017 talk used this exact example: a URL checker and a URL fetcher using different IDNA versions see different hosts.

**Animation: Three IDNA processors, four hostnames**
1. 1 means the processor accepts the name and produces an ASCII host; 0 means it raises an error. Ordinary IDNs like öbb.at work everywhere.
2. The circled-letter name: IDNA2003 and UTS #46 (used by browsers) map it to google.com, while IDNA2008 rejects it. A checker and a fetcher built on different rows disagree.
3. The Cyrillic lookalikes are valid under all three. Encoding cannot protect people here; that job falls to the display policy below.

**Case: the apple.com lookalike, 2017.** Xudong Zheng, a security researcher, [registered](https://www.xudongz.com/blog/2017/idn-phishing/) `xn--80ak6aa92e.com`, which is `аррӏе.com` spelled entirely in Cyrillic. Browsers already showed *mixed-script* labels such as `xn--pple-43d.com` as Punycode, but this label was single-script, so Chrome, Firefox and Opera displayed it as Unicode, indistinguishable from apple.com. Zheng reported it to Chrome and Firefox on 20 January 2017. Chrome fixed it that spring. Mozilla declined at the time, writing that its IDN threat model "specifically excludes whole-script homographs"; Zheng suggested users set `network.IDN_show_punycode` to true. Zheng also reported that Safari was not vulnerable.

Each browser now runs its own **display policy** on every label. Chromium's documented algorithm includes, among other steps: show Punycode if a label mixes scripts beyond UTS #39's Highly Restrictive profile (with Latin, Cyrillic and Greek never mixed); if it contains invisible characters or mixed digit systems; if it is a **whole-script confusable** (for example all Cyrillic lookalike letters) under a TLD (top-level domain, the last label such as `com`) not associated with that script; or if its UTS #39 skeleton matches one of a list of top domains. Firefox's [IDN display algorithm](https://wiki.mozilla.org/IDN_Display_Algorithm) is based on UTS #39's Moderately Restrictive profile, plus a list of TLDs whose registries have anti-spoofing policies.

> **warn:** Chromium's page is blunt that this is not a complete defence: it calls homographs "a limitation of how URLs are displayed in browsers in general" and lists other protections, such as Safe Browsing warnings and password managers that will not fill a password into a domain that is not exactly the right one. Treat the address bar as a hint, not a guarantee.

**Defender view.** Prevent: register the obvious Punycode lookalikes of your main domains; use phishing-resistant sign-in (passkeys bind to the exact domain); in your own software, decide which IDNA version you implement and use the same one for checking and fetching. Detect: watch newly registered domains and certificate issuance for names whose skeleton (after Punycode decoding) matches yours. Respond: report lookalikes to the registrar and to browser safe-browsing services, and warn users.

**Quiz:** Your URL allowlist uses an IDNA2008 library and rejects `ⓖⓞⓞⓖⓛⓔ.com`, but your HTTP client uses UTS #46. What is the risk, and what is the fix?
A. No risk: rejection is always safe
B. Punycode is reversible, so there is no risk
C. The client will send circled letters to DNS
D. The two components disagree about which names are valid and what they map to; use one library for both checking and fetching

*Answer:* D. The two components disagree about which names are valid and what they map to; use one library for both checking and fetching. Here the checker is stricter, which happens to fail safe, but the pair still disagree; reverse the roles and a name the checker passes could reach a different host. Parse once with the library the fetcher uses, then check that result.

**Quiz:** Why did Chrome's 2017 mixed-script rule fail against `аррӏе.com`?
A. Chrome did not support Punycode
B. The letters were fullwidth
C. The domain used a Cyrillic TLD
D. The label was entirely Cyrillic, so it was not mixed-script: a whole-script confusable

*Answer:* D. The label was entirely Cyrillic, so it was not mixed-script: a whole-script confusable. Mixed-script rules catch Latin plus Cyrillic in one label. A label written only in Cyrillic lookalikes is single-script, so it needs a whole-script confusable check, which Chrome added.

## Lesson 11: Bidirectional text and Trojan Source (CVE-2021-42574)

Arabic and Hebrew are written right to left, English left to right, and real text mixes them. Unicode stores text in **logical order** (the order you type and the order a compiler reads) and works out the **visual order** at display time, using the Unicode Bidirectional Algorithm, [UAX #9](https://www.unicode.org/reports/tr9/). Bidi is short for bidirectional.

The algorithm usually guesses well, but authors can steer it with invisible **explicit formatting characters**:

- Embeddings: LRE (U+202A) and RLE (U+202B), ended by PDF (U+202C, Pop Directional Formatting).
- Overrides: LRO (U+202D) and RLO (U+202E, RIGHT-TO-LEFT OVERRIDE), which "force following characters" to be treated as one direction. UAX #9 says overrides "are to be avoided wherever possible, because of security concerns".
- Isolates: LRI (U+2066), RLI (U+2067), FSI (U+2068), ended by PDI (U+2069). They were added in Unicode 6.3; text inside an isolate does not affect the order of text outside it.

**Animation: Logical order versus what the screen shows**
1. Logical order, as stored and as a compiler reads it: a, b, c, then RLO, then d, e, f, then PDF. The two controls are invisible on screen.
2. Display: RLO forces d, e, f to run right to left until PDF, so the screen shows a b c f e d. The bytes did not change; only the picture did.
3. Trojan Source, simplified from the Rust advisory: logically, everything up to the second quote is one string, and the comment sits inside it.
4. Rendered, the same bytes look like a comparison with "user" followed by a harmless comment. Reviewers approve the picture; the compiler builds the logic.

**Case: Trojan Source, November 2021.** Nicholas Boucher and Ross Anderson of the University of Cambridge published [Trojan Source: Invisible Vulnerabilities](https://arxiv.org/abs/2111.00169) (arXiv, 30 October 2021; later at USENIX Security 2023). Their abstract: source code "maliciously encoded so that it appears different to a compiler and to the human eye", with working examples in twelve languages, from C and Python to SQL, Bash and Solidity. The project site lists three techniques: **early returns** (a `return` that looks like it is inside a comment), **commenting-out** (code that looks live but is inside a comment) and **stretched strings** (code that looks live but is inside a string literal). The bidi attack is CVE-2021-42574; the homoglyph variant from lesson 9 is CVE-2021-42694.

NVD's entry carries a note from the Unicode Consortium framing it as "an issue ... in the nature of international text" affecting applications that display it, not a flaw in the algorithm. Both views lead to the same fix: tools must stop showing code in an order the compiler does not use.

The [Rust security advisory](https://blog.rust-lang.org/2021/11/01/cve-2021-42574/) shows the example in the figure, with each control written as `{U+NNNN}`:

`if access_level != "user{U+202E} {U+2066}// Check if admin{U+2069} {U+2066}" {`

which bidi-aware tools display as `if access_level != "user" { // Check if admin`. Rust received the report on 25 July 2021, scanned every crate on crates.io as of 17 October (only 5 contained these code points, none maliciously), and released Rust 1.56.1 on 1 November 2021 with two new lints, denied by default, that detect these code points in string literals and in comments; for other files it recommends checking the nine code points U+202A to U+202E and U+2066 to U+2069. GitHub began warning about files containing bidirectional Unicode text on 31 October 2021, per its [changelog](https://github.blog/changelog/2021-10-31-warning-about-bidirectional-unicode-text/). GCC's (GNU Compiler Collection) [`-Wbidi-chars`](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) defaults to `unpaired`, flagging "improperly terminated bidi contexts".

**Animation: Trojan Source coordinated disclosure, 2021 (days after 25 July)**
1. 25 July: the Cambridge researchers' report reaches the Rust Security Response WG, which starts on a fix.
2. 14 September (day 51): Rust is told the embargo will lift on 1 November.
3. 17 October (day 84): Rust scans all crates.io source; 5 crates contain the code points, none maliciously.
4. 30 October to 1 November (days 97 to 99): paper on arXiv, GitHub warning live, CVE published and Rust 1.56.1 released.

Bidi controls are not the only invisible trick. [UTS #55](https://www.unicode.org/reports/tr55/), Unicode Source Code Handling, describes **line break spoofing**: if a C comment line ends with U+2028 LINE SEPARATOR, an editor that follows the Unicode line breaking rules shows two lines, but a compiler that does not treat U+2028 as a line end sees one long comment, so the visible null check on the "next line" is really commented out. UTS #55's remedy is for languages and editors to agree on line terminators: a language should recognise every Unicode line break, or forbid the ones it does not recognise, even inside comments. A CI (continuous integration) check catches all of these cheaply:

```
import pathlib, sys, unicodedata

SUSPECT = {0x202A, 0x202B, 0x202C, 0x202D, 0x202E,     # embeddings, overrides, PDF
           0x2066, 0x2067, 0x2068, 0x2069,             # isolates
           0x2028, 0x2029}                             # line/paragraph separator

def scan(root):
    hits = 0
    for path in sorted(pathlib.Path(root).rglob("*")):
        if not path.is_file():
            continue
        text = path.read_text(encoding="utf-8", errors="replace")
        for lineno, line in enumerate(text.splitlines(keepends=True), 1):
            for col, ch in enumerate(line, 1):
                if ord(ch) in SUSPECT:
                    hits += 1
                    print(f"{path}:{lineno}:{col}: U+{ord(ch):04X} {unicodedata.name(ch)}")
    return hits

sys.exit(1 if scan(sys.argv[1]) else 0)
```
*Run on a folder containing the Rust advisory's line, it prints four findings (U+202E at column 25, U+2066 at 27, U+2069 at 45, U+2066 at 47) and exits with status 1, which fails the build. Legitimate uses can be rewritten as escapes such as `\u{202E}`.*

> **key:** Reviewers approve what they see; compilers build what is stored. Any character that changes one without the other (bidi controls, unusual line separators, lookalike identifiers) should fail the build unless it is written as a visible escape.

**Defender view.** Prevent: upgrade compilers and keep their bidi lints on (Rust 1.56.1 and later deny them; GCC warns on unpaired ones by default, and `-Wbidi-chars=any` flags every use); for other languages, turn on clang-tidy's `misc-misleading-bidirectional` check, Ruff's rule PLE2502 for Python and the `bidichk` linter in golangci-lint for Go; add the scanner above to CI for every language in the repository; configure editors to show control characters. Detect: GitHub's warning banner on a pull request is a reason to stop and inspect; scan dependency source, not only your own. Respond: if a suspicious commit is found, view it as escaped code points, revert, and review what else the same contributor touched, since this is a deliberate act, not a typo.

**Quiz:** A diff renders as `if (role != "user") { // admins only`. Your scanner reports U+202E and U+2066 on that line. What should you conclude?
A. Nothing; bidi characters only affect Arabic and Hebrew text
B. The stored token order may differ from the displayed one, so view the line with escaped code points before approving
C. The compiler will reject the line automatically in every language
D. The line is safe because it contains a comment

*Answer:* B. The stored token order may differ from the displayed one, so view the line with escaped code points before approving. Overrides and isolates in code change only the display. Until you see the logical order (escaped code points, or a tool that renders by lexical structure), you do not know what the compiler will build. Only some toolchains reject these characters by default.

**Quiz:** Which statement about directional isolates (U+2066 to U+2069) is correct according to UAX #9?
A. Text inside an isolate does not affect the ordering of text outside it, and vice versa
B. They were part of Unicode 1.0
C. They are always ignored by renderers
D. They are safe to allow anywhere in source code

*Answer:* A. Text inside an isolate does not affect the ordering of text outside it, and vice versa. UAX #9 introduced isolates in Unicode 6.3 because embeddings affected their surroundings too strongly. They are still invisible reordering controls, so Rust's lints reject them in comments and literals along with embeddings and overrides.

## Lesson 12: URL parser differentials: one URL, two hosts

A URL looks simple: `scheme://userinfo@host:port/path?query#fragment`. You met its parts in The browser security model, where scheme, host and port make an origin. The trouble is that there are two rulebooks. [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) is the IETF's generic URI syntax. The WHATWG [URL Standard](https://url.spec.whatwg.org/) describes what browsers actually do. Most language libraries follow neither exactly, and Python's own documentation says `urlsplit` and `urlparse` "cannot be claimed compliant with either".

Orange Tsai's Black Hat USA 2017 talk, *A New Era of SSRF* (its slides are not linked here because they include working exploit chains), summed up the problem in one line: "It's all about the inconsistency between URL parser and requester". SSRF (server-side request forgery) means making a server send a request to a place of the attacker's choosing; the talk showed that a URL checked by one library and fetched by another could reach a different host than the one checked.

Points where parsers commonly disagree, all from the specifications:

- **Backslash.** For special schemes such as `http` and `https`, the URL Standard treats `\` like `/` (it records an "invalid-reverse-solidus" validation error and carries on). Many other parsers treat it as an ordinary character.
- **Where the authority ends.** RFC 3986 says the authority (userinfo, host, port) ends at the next `/`, `?` or `#`. The talk showed libraries that disagreed, for instance about a `#` or an extra `@` before the host.
- **Whitespace and controls.** The URL Standard strips leading and trailing C0 controls and spaces and removes tabs and newlines anywhere. Python adopted tab and newline removal in 3.10 and leading-only C0 stripping in 3.12, after [CVE-2022-0391](https://nvd.nist.gov/vuln/detail/CVE-2022-0391) and [CVE-2023-24329](https://nvd.nist.gov/vuln/detail/CVE-2023-24329), where a URL starting with blank characters could "bypass blocklisting methods".
- **Unicode.** NFKC and IDNA processing (lessons 5 and 10) can turn non-ASCII characters into delimiters or into other hosts.

```
from urllib.parse import urlsplit

def redirect_ok_bad(url):                      # suffix check on Python's view
    host = urlsplit(url).hostname or ""
    return host.endswith("good.example")

def redirect_ok_good(url):
    if any(c in url for c in "\\\t\r\n") or url != url.strip():
        return False                           # refuse what parsers disagree on
    u = urlsplit(url)
    return (u.scheme == "https" and u.hostname == "good.example"
            and u.username is None and u.port is None)

for url in ["https://good.example/home",
            "https://evil.example\\good.example/",
            "https://evilgood.example/"]:
    print(f"{url:38} python_host={urlsplit(url).hostname!s:28} "
          f"bad={redirect_ok_bad(url)!s:5} good={redirect_ok_good(url)}")
```
*Output: the first URL passes both. For the backslash URL, Python's host is the whole string `evil.example\good.example`, and for `evilgood.example` the suffix check also says yes: `bad=True good=False` for both. Node's WHATWG `URL` gives hosts `good.example`, `evil.example`, `evilgood.example`.*

**Animation: The checker and the browser read different hosts**
1. A login page takes a `next` URL to redirect to after sign-in. The server checks it in Python before redirecting.
2. Python's urlsplit treats the backslash as an ordinary character, so the host is `evil.example\good.example`.
3. The suffix check `endswith("good.example")` is true, so the server sends the redirect. Two mistakes here: a suffix test, and a different parser from the browser's.
4. The browser parses with the URL Standard: backslash acts as a slash, so the host is `evil.example` and the rest is path.
5. The fix: refuse characters the parsers disagree on, require an exact host match, and where possible parse with the same rules the browser uses.

The talk also showed a Unicode case in Node.js: a check refused `..` in a path, yet U+FF2E FULLWIDTH LATIN CAPITAL LETTER N (bytes FF 2E) reached the server as a dot, because the HTTP module of the time lost the high byte and kept only 0x2E. In Python terms, `bytes(ord(c) & 0xFF for c in "ＮＮ")` is `b'..'`, while `".." in "ＮＮ"` is `False`. Lossy conversion again, as in lesson 8. Current Node.js refuses such request paths with an `ERR_UNESCAPED_CHARACTERS` error; the general fix is to percent-encode non-ASCII characters before sending, never to truncate them.

The talk's application-level mitigation is short: "Use the only IP and hostname, do not reuse the input URL". In other words, parse once, validate the parsed host, then build the outgoing request from those parsed parts rather than handing the original string to a second parser.

> **warn:** A suffix check like `host.endswith("good.example")` is wrong even with a perfect parser: `evilgood.example` passes it. Compare the whole host exactly, or check for a dot boundary (`host == d or host.endswith("." + d)`).

**Defender view.** Prevent: one parser per decision, the same rules as the consumer (for browser redirects, prefer relative paths you build yourself, or a WHATWG-compliant parser such as `new URL()` in JavaScript or the ada-url package in Python); exact host allowlists; refuse backslashes, control characters, userinfo and unexpected ports; for server-side fetches, resolve the name, check the IP address, and connect to that address (the full SSRF defence is in Server-side attacks, "Validating outbound URLs in code"). Detect: log the raw `next` or URL parameter and the parsed host side by side; alert when they differ in unusual ways (backslashes, `@`, encoded characters in the host). Respond: find redirects or fetches that left your domains, review sessions or tokens that may have leaked, and fix the parser use, not just the one input.

**Quiz:** Your redirect check uses Python's `urlsplit` and an exact host match; the browser follows the URL. Which input class is still most likely to cause a disagreement?
A. A plain `https://good.example/path`
B. URLs with a query string
C. URLs containing backslashes or control characters, which the URL Standard handles differently from many libraries
D. Upper-case scheme names like `HTTPS`

*Answer:* C. URLs containing backslashes or control characters, which the URL Standard handles differently from many libraries. Backslashes and control characters are exactly where WHATWG repair rules and other libraries diverge. Ordinary paths, queries and scheme case are handled the same by both.

**Quiz:** What is the core of Orange Tsai's application-level mitigation for SSRF parser differentials?
A. Use a longer blocklist of internal IP ranges
B. Parse the URL once, validate the parsed host or IP, and build the request from those parts instead of reusing the raw input
C. Percent-decode the URL twice before checking
D. Only allow URLs shorter than 100 characters

*Answer:* B. Parse the URL once, validate the parsed host or IP, and build the request from those parts instead of reusing the raw input. If the component that fetches never re-parses the original string, there is no second interpretation to disagree with. Blocklists and length limits do not address the differential.

## Lesson 13: JSON differentials: duplicate keys, numbers and CouchDB

JSON (JavaScript Object Notation) looks too simple to argue about, but its standard leaves two important things open. [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.txt) says "the names within an object SHOULD be unique", and that when they are not, "the behavior of software that receives such an object is unpredictable. Many implementations report the last name/value pair only. Other implementations report an error or fail to parse the object, and some implementations report all of the name/value pairs". For numbers, it says only integers in the range from $-(2^{53})+1$ to $2^{53}-1$ are interoperable, meaning implementations "will agree exactly on their numeric values".

So `{"roles": ["admin"], "roles": []}` is legal JSON whose meaning depends on who reads it.

```
import json

doc = '{"name": "ana", "roles": ["admin"], "roles": []}'

last_wins = json.loads(doc)                                   # Python default
first_wins = json.loads(doc, object_pairs_hook=lambda pairs:
                        {k: v for k, v in reversed(pairs)})   # toy "other parser"
print("validator sees:", last_wins["roles"])
print("store uses:    ", first_wins["roles"])

def no_dupes(pairs):
    keys = [k for k, _ in pairs]
    dupes = {k for k in keys if keys.count(k) > 1}
    if dupes:
        raise ValueError(f"duplicate keys: {sorted(dupes)}")
    return dict(pairs)

try:
    json.loads(doc, object_pairs_hook=no_dupes)
except ValueError as e:
    print("strict parser:", e)
print(json.loads('{"qty": 9007199254740993}')["qty"])
```
*Output: `validator sees: []` / `store uses:     ['admin']` / `strict parser: duplicate keys: ['roles']` / `9007199254740993`. In Node, `JSON.parse` of the same number gives `9007199254740992`, and of a duplicate key keeps the last value.*

**Case: Apache CouchDB, November 2017.** CouchDB is a database whose user accounts are documents in a special `_users` database. Before a write is accepted, a JavaScript validation function checks it, for example that you are not giving yourself the `_admin` role. Max Justicz, a security researcher, found that the JavaScript parser and jiffy, the parser on CouchDB's Erlang side (Erlang: the language CouchDB is written in), disagreed on duplicate keys: JavaScript kept the last value, jiffy kept both, and CouchDB's internal lookup returned the first. A sign-up document with two `roles` keys, first `_admin` and last empty, passed validation and created an administrator.

[CVE-2017-12635](https://nvd.nist.gov/vuln/detail/CVE-2017-12635) records it for CouchDB before 1.7.0 and 2.x before 2.1.1; with CVE-2017-12636 it led to shell access. The [CouchDB advisory](https://blog.couchdb.org/2017/11/14/apache-couchdb-cve-2017-12635-and-cve-2017-12636/) says the fix made the Erlang side keep the last key too. Justicz's guess that the npm registry was exposed was later corrected: it was not.

**Animation: One document, two parsers, two answers**
1. A sign-up document with the key `roles` twice: first `["_admin"]`, then `[]`.
2. The JavaScript validator keeps the last value, sees an empty role list, and approves the write.
3. The Erlang side keeps both pairs and its lookup returns the first: `_admin`. That copy is what is stored and used.
4. Authorisation for later requests reads the stored document through the Erlang side. The new user is an administrator.
5. The fix makes the parsers agree (CouchDB 1.7.0 and 2.1.1). The general fix is to reject duplicates at the edge, so no reader ever sees an ambiguous document.

Jake Miller of Bishop Fox, a security consultancy, [surveyed 49 JSON parsers](https://bishopfox.com/blog/json-interoperability-vulnerabilities) in February 2021 and grouped the interoperability risks into categories including inconsistent duplicate-key precedence, key collisions through character truncation and comments, and inconsistent float and integer representation. One example: a parser that decodes too-large numbers as 0 can make a payment step and a cart step disagree about a quantity. Justicz's own conclusion fits all of them: "It's probably a bad idea to use more than one parser to process the same data."

**Animation: Gap between neighbouring doubles: integers stop being exact after 2^53**
1. JavaScript stores every number as a 64-bit IEEE 754 double (the IEEE floating-point standard) with 53 bits of precision. Below 2^53 the gap between neighbouring values is at most 1, so every integer is exact.
2. Where the gap curve crosses the integer-step line, at 2^53 (about 9.007 x 10^15), the gap becomes 2: 9007199254740993 rounds to 9007199254740992, as Node showed. Python's int keeps it exact.

> **key:** Reject duplicate keys and out-of-range numbers at the first parser, then pass the parsed (or re-serialised, canonical) object onward. Never forward the original bytes to a second parser and assume it reads them the same way.

**Defender view.** Prevent: a strict parse at the edge (`object_pairs_hook` that raises on duplicates in Python; schema validation that forbids unknown and repeated fields), numbers that must be exact sent as strings or kept in the interoperable range (in Go, `Decoder.UseNumber` keeps them as text), and one parser per decision; know your stack's defaults: Go's `encoding/json` matches keys to struct fields case-insensitively and accepts duplicates, `encoding/json/v2` matches case exactly and rejects duplicates, and Python's `json` accepts the non-standard `NaN` and `Infinity` that strict parsers reject. Detect: count and log documents rejected for duplicate keys; in a mature API they should be nearly zero, so a spike is probing. Respond: search stored records for duplicate keys or values that differ between your services' views, and check privileges granted through any affected path.

**Quiz:** Two services read the same JSON body. Service A keeps the first value of a duplicate key, service B the last. Which design removes the disagreement?
A. Reject documents with duplicate keys at the entry point, then forward the parsed object or a canonical re-serialisation
B. Tell clients not to send duplicates
C. Make both services keep the first value, by convention
D. Sort the keys alphabetically

*Answer:* A. Reject documents with duplicate keys at the entry point, then forward the parsed object or a canonical re-serialisation. Asking clients to behave does nothing against an attacker. Aligning two parsers by convention breaks again when a library changes. Rejecting at the edge and forwarding only unambiguous data means there is nothing to disagree about.

**Quiz:** A Go service decodes a quantity as a float64 and a Python service as an int. For which quantity can they first disagree?
A. 9007199254740991
B. 1000000
C. 2147483647
D. 9007199254740993

*Answer:* D. 9007199254740993. Doubles represent every integer up to 2^53 = 9007199254740992 exactly. 9007199254740993 is the first integer that rounds (to ...992). The other values are exact in both.

## Lesson 14: XML, multipart forms and email addresses: same bytes, different trees

The pattern from JSON repeats in every structured format: whenever two components parse the same bytes, ask what each one returns for the awkward cases. Three formats matter constantly in web security.

**XML and SAML.** SAML (Security Assertion Markup Language) single sign-on sends a signed XML document saying who a user is. The course SSO and federation: SAML, OIDC, SCIM and Golden SAML teaches the signature checks and the classic attack, in "XML signature wrapping: the verifier and the app read different parts". That course also walks through the 2024 ruby-saml bug (CVE-2024-45409); here we add its parser-level sequel.

**Case: ruby-saml, March 2025.** GitHub Security Lab's Peter Stöckli [described](https://github.blog/security/sign-in-as-anyone-bypassing-saml-sso-authentication-with-parser-differentials/) the finding: Stöckli and a bug bounty participant known as ahacker1 each noticed during review that ruby-saml read the same SAML response with two different XML parsers: REXML (pure Ruby) and Nokogiri (which wraps libxml2). The signature value and the expected digest were extracted with REXML; the signed element and the SignedInfo block that was verified were extracted and canonicalised with Nokogiri. If the two parsers could be made to see different `Signature` elements, the library would verify one and trust another. [CVE-2025-25291](https://nvd.nist.gov/vuln/detail/CVE-2025-25291) states that "ReXML and Nokogiri parse XML differently; the parsers can generate entirely different document structures from the same XML input", allowing signature wrapping and authentication bypass. Fixed versions 1.12.4 and 1.18.0 shipped on 12 March 2025; GitLab coordinated a release of its own product.

**Animation: ruby-saml: one response, two XML parsers**
1. One SAML response arrives. ruby-saml hands it to two parsers in the same verification function.
2. REXML supplies the SignatureValue and the DigestValue that the signed content must match.
3. Nokogiri supplies the SignedInfo that is verified and the assertion that is hashed.
4. If a crafted document makes the two parsers see different Signature elements, the checks compare pieces of two different signatures and can pass for unsigned content.
5. The patch ties hash and signature checks back together; the blog notes removing one parser was planned for a later major release.

**Multipart forms.** File uploads and many forms use `multipart/form-data` ([RFC 7578](https://www.rfc-editor.org/rfc/rfc7578.txt)): the body is split into parts by a boundary string, and each part has a `Content-Disposition` header with a `name` and optionally a `filename`. Repeated names are legal (RFC 7578 has a section on multiple files for one field), so two parsers in a chain, such as a fraud check and a payment handler, can legitimately pick different occurrences. The RFC also tells receivers not to use a supplied file name blindly and to ignore any directory path in it.

```
import re

BODY = ("--b1\r\n"
        'Content-Disposition: form-data; name="amount"\r\n\r\n'
        "10\r\n"
        "--b1\r\n"
        'Content-Disposition: form-data; name="amount"\r\n\r\n'
        "10000\r\n"
        "--b1--\r\n")

def parts(body, boundary):
    for chunk in body.split("--" + boundary)[1:-1]:
        head, _, value = chunk.strip("\r\n").partition("\r\n\r\n")
        yield re.search(r'name="([^"]*)"', head).group(1), value

def parse_first(body):                 # e.g. a fraud check
    out = {}
    for k, v in parts(body, "b1"):
        out.setdefault(k, v)
    return out

def parse_last(body):                  # e.g. the payment handler
    return dict(parts(body, "b1"))

def parse_strict(body):
    out = {}
    for k, v in parts(body, "b1"):
        if k in out:
            raise ValueError("duplicate field " + k)
        out[k] = v
    return out

print(parse_first(BODY)["amount"], parse_last(BODY)["amount"])
try:
    parse_strict(BODY)
except ValueError as e:
    print(e)
```
*Output: `10 10000` / `duplicate field amount`. Toy parsers on a tiny body; real ones also differ on quoting, encodings and boundaries.*

**Email addresses.** An address header can carry a display name, comments and angle brackets, and [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322.txt)'s grammar is subtle. [CVE-2023-27043](https://nvd.nist.gov/vuln/detail/CVE-2023-27043) found that Python's `email.utils.parseaddr` and `getaddresses` could return the wrong part of a malformed header as the address. NVD's example is a sign-up that grants access only after verifying receipt of email at a `@company.example.com` address; the issue report explains how the check can read one address while the reply goes to another. The [cpython issue](https://github.com/python/cpython/issues/102988) notes that Go's parser returned an error for the same inputs. Python 3.13 added a `strict` parameter and made it the default, and the change was backported to security releases of older branches (3.12.6, for example), so malformed input now returns `('', '')`.

```
import re
from email.utils import parseaddr

header = "alice@corp.example <bob@evil.example>"     # malformed To: value

def lenient_check(h):            # old default (before 3.13 / 3.12.6)
    return parseaddr(h, strict=False)[1]

def angle_first(h):              # toy mailer: prefers the address in <...>
    m = re.search(r"<([^>]*)>", h)
    return m.group(1) if m else h

def strict_check(h):             # default since 3.13 / 3.12.6
    name, addr = parseaddr(h)
    if not addr:
        raise ValueError("malformed address header")
    return addr

print("allow-list sees:", lenient_check(header))
print("mail goes to:   ", angle_first(header))
try:
    strict_check(header)
except ValueError as e:
    print("strict:", e)
```
*Output: `allow-list sees: alice@corp.example` / `mail goes to:    bob@evil.example` / `strict: malformed address header`. This header is malformed in a similar way to the report's cases, not one of its exact inputs; `angle_first` is a toy.*

> **key:** For every structured format: one strict parser at the boundary, reject anything ambiguous (duplicate fields, malformed headers, unknown XML structure), and pass the parsed result, not the original bytes, to the rest of the system.

**Defender view.** Prevent: upgrade SAML libraries promptly and prefer ones that parse once; reject multipart bodies with duplicate single-value fields and generate stored file names yourself; use strict address parsing and verify ownership by sending to the parsed address and requiring a click. Detect: GitHub's post suggests looking for SAML logins from IP addresses that do not fit the user's usual location, since no reliable exploit indicator exists; log parse rejections per endpoint. Respond: for SAML, review recent logins through the affected library and force re-authentication; for sign-up checks, re-verify accounts created through the lenient path.

**Quiz:** Why did using two XML parsers in one verification function make ruby-saml exploitable?
A. XML parsers are always slower than JSON parsers
B. REXML cannot parse signatures
C. The signature and the digest checks could be fed from different elements if the parsers built different trees from the same input
D. Nokogiri ignores XML namespaces

*Answer:* C. The signature and the digest checks could be fed from different elements if the parsers built different trees from the same input. Each check was correct in isolation, but they used values extracted by different parsers. A document the two parsers read differently lets each check approve a different thing.

**Quiz:** A fraud service reads the first `amount` field of a multipart body and the payment service reads the last. What is the right fix?
A. Reject requests where a single-value field appears more than once, at the first parser, and forward the parsed values
B. Make the fraud service read the last value too
C. Limit the body size
D. Encode amounts in base64

*Answer:* A. Reject requests where a single-value field appears more than once, at the first parser, and forward the parsed values. Aligning the two services by convention works until one library changes. Rejecting the ambiguity at the edge means both services receive one unambiguous value.

## Lesson 15: Polyglot files, content sniffing and LangSec

A **polyglot** is, in the definition of Jonas Magazinius, Billy K. Rios and Andrei Sabelfeld's 2013 paper [Polyglots: Crossing Origins by Crossing Formats](https://www.cse.chalmers.se/~andrei/ccs13.pdf), "a program that is valid in multiple programming languages"; in practice, a file that is valid in two or more formats at once. Their abstract calls polyglots "the root cause of a large class of attacks" that "exploit the mismatch between the expected and provided content", singles out PDF as a particularly dangerous format, and reports content-smuggling problems at two major cloud storage services.

Polyglots work because formats are read from different places. Many check a **magic number**, a fixed signature in the first bytes (`GIF89a` for GIF images). A ZIP reader works differently: the [ZIP specification](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) puts the "end of central directory record" last, and readers find the archive's index there, so data in front does not matter.

```
import io, zipfile

buf = io.BytesIO()
with zipfile.ZipFile(buf, "w") as z:
    z.writestr("note.txt", "hello from inside the zip")
blob = b"GIF89a" + b"\x00" * 10 + buf.getvalue()     # image magic, then a zip

def sniff(data):                                      # a typical upload check
    return "image/gif" if data.startswith(b"GIF89a") else "unknown"

print(sniff(blob))
with zipfile.ZipFile(io.BytesIO(blob)) as z:          # zip readers start at the end
    print(z.namelist(), z.read("note.txt"))
```
*Output: `image/gif` / `['note.txt'] b'hello from inside the zip'`. Python's zipfile docs note that appending a ZIP to another file, such as an executable, is a supported use.*

**Animation: One file, two readers starting at opposite ends**
1. The bytes of the file, in order: a GIF signature, some filler, then a complete ZIP archive whose index sits at the very end.
2. The upload check reads the first six bytes, sees GIF89a, and labels the file an image.
3. A ZIP reader starts at the end, finds the end-of-central-directory record, then follows offsets back to the file entries. The GIF bytes are never looked at.
4. Both readers are correct by their own rules. The flaw is a system that checks with one and later hands the file to the other.

Browsers add a third reader: **content sniffing**, where a browser guesses a type from the bytes instead of trusting the `Content-Type` header. The WHATWG [MIME Sniffing Standard](https://mimesniff.spec.whatwg.org/) defines those rules (MIME: Multipurpose Internet Mail Extensions, type labels such as `image/gif`). Serving user uploads with an accurate `Content-Type`, `X-Content-Type-Options: nosniff`, and from a separate origin keeps a polyglot from being reinterpreted in your site's origin.

**LangSec** (language-theoretic security) is the research view that ties this course together. In the 2011 ;login: article [The Halting Problems of Network Stack Insecurity](https://www.usenix.org/publications/login/december-2011-volume-36-number-6/halting-problems-network-stack-insecurity), Len Sassaman, Meredith L. Patterson, Sergey Bratus and Anna Shubina argue that code handling input acts as a **recognizer** for an input language, and that exploitation is often a recognizer bug. They cite earlier work on X.509 certificates, where different parsers handled multiple Common Names differently.

Three LangSec ideas you can apply directly:

1. **Recognise the whole input first.** Treat input handling as a recognizer: decide whether the entire input is valid against a precise grammar before acting on any part of it, instead of checking pieces as you go. The [LangSec site](https://langsec.org/) warns that for complex input languages "full recognition of valid or expected inputs may be UNDECIDABLE", which is the argument for simple formats.
2. **Keep input languages simple.** The authors argue that checking two implementations agree is undecidable for sufficiently complex input languages, so they recommend keeping message formats to "a necessary minimum of computational power required for their recognition".

**3. Rethink Postel's law.** Jon Postel's robustness principle, from the TCP specification (RFC 793), "be conservative in what you do, be liberal in what you accept from others", maximises interoperability "at the unfortunate expense of consistent parser behavior, and thus at the expense of security". The IETF's Internet Architecture Board revisited the principle in [RFC 9413](https://www.rfc-editor.org/rfc/rfc9413.txt), Maintaining Robust Protocols (2023), observing that some interpretations of it harm interoperability over time.

Every fix in this course is one of these: strict decoders (1), canonical forms and allowlists (2), and rejecting rather than repairing malformed input (3).

> **warn:** Checking the first bytes of an upload is not validation. A file can carry one format's signature and another format's content. If a file must be an image, decode it with an image library and re-encode it to a fresh file; whatever was hidden in it does not survive.

**Defender view.** Prevent: re-encode images and documents on upload where you can; store uploads outside the web root with server-generated names; serve them from a separate domain with correct `Content-Type`, `nosniff` and `Content-Disposition: attachment` for anything not meant to render (file upload handling in full: Server-side attacks, "File uploads: names, types, storage and execution"). Detect: files whose detected type differs by reader (run more than one identifier on uploads and alert on disagreement); archives with leading data. Respond: remove the file, check who downloaded or rendered it, and look for similar uploads from the same account.

**Quiz:** An upload filter accepts files that start with `GIF89a`. Why can a ZIP archive still get through and be opened as a ZIP later?
A. ZIP files always start with GIF89a
B. ZIP readers locate the archive from the end-of-central-directory record at the end, so leading bytes are ignored
C. The filter decompresses the file first
D. GIF and ZIP use the same compression

*Answer:* B. ZIP readers locate the archive from the end-of-central-directory record at the end, so leading bytes are ignored. The GIF check reads the start; the ZIP reader starts from the end. Both are right about their own format, and a file can satisfy both.

**Quiz:** Which practice best follows the LangSec idea of recognising the whole input before acting on it?
A. Process each field as soon as it is read, to save memory
B. Accept malformed input and repair it, as Postel's law suggests
C. Use regular expressions to block known-bad substrings
D. Parse and validate the entire input against a strict grammar, and only then act on it

*Answer:* D. Parse and validate the entire input against a strict grammar, and only then act on it. Acting on partial input means the system may have done something before it discovers the input was invalid. Repairing input and blocklisting substrings both widen the accepted language instead of fixing it.

## Lesson 16: Defender's checklist for encodings and parsers, and where to practise

Every lesson in this course came back to the same two root causes: a check that runs before a transformation, and two parsers reading one input. The checklist below turns them into habits for code review and design review. For each input that crosses a trust boundary, ask:

1. **Where is it decoded, and how many times?** Exactly once per layer, strictly (no overlongs, no junk base64, no repairing).
2. **Where is it normalised and case-folded?** Before validation, with NFKC plus case folding for identifiers, and with an idempotence check.
3. **What lossy conversions happen later?** Code pages, byte truncation, IDNA mapping. Check the converted value, or remove the conversion.
4. **How many parsers read it?** If more than one, reject ambiguity at the first and forward the parsed result.
5. **What does a human see?** Confusables and bidi controls create a third reader, the reviewer or user.

**Animation: Where each control belongs in a request path**
1. A request enters at the edge and passes through decoding, the application's own parsing, and finally the action (database, filesystem, outbound request, email).
2. Edge and decoding: one strict decode per layer; reject invalid UTF-8, non-canonical base64 and leftover escapes. Log raw and decoded forms.
3. Normalisation: NFKC + casefold for identifiers, idempotence checked, skeleton collisions refused. Validation happens after this box, never before.
4. Parsing: one strict parser per format; duplicates and malformed structure rejected; the parsed object, not the raw bytes, is passed on.
5. Action: allowlists on the final value (exact host, resolved path, stored email address); outbound requests built from parsed parts; deny by default.

**Detection signals**, collected from the lessons, for a web application's logs and a code repository:

- Requests your strict decoders reject (invalid UTF-8, bad base64, `%25` sequences in paths), grouped by client.
- Inputs that change under NFKC in security-relevant fields, and sign-ups whose canonical name or skeleton collides with an existing one.
- Password resets where the submitted address is not byte-for-byte the stored one.
- Duplicate JSON keys or duplicate single-value form fields, which a healthy client never sends.
- Redirect or fetch targets whose raw and parsed hosts differ.
- Commits or dependencies containing bidi controls or unusual line separators (the CI scanner from lesson 11).

Tools that help: [CyberChef](https://gchq.github.io/CyberChef/), a browser-based "Cyber Swiss Army Knife" from GCHQ (the UK signals intelligence agency) for decoding and converting data step by step, and Burp Suite's [Decoder](https://portswigger.net/burp/documentation/desktop/tools/decoder), which shows what a value becomes under each encoding. Both show you transformations; neither tells you which one your server performs, so test against your own stack.

**Responding** to a finding follows one pattern. First, identify both readers and write down what each one returns for the input. Second, fix the design (one parser, check after the transformation, reject ambiguity), not just the single input you were shown, because attackers will find the next spelling. Third, search history: replay stored raw inputs through the fixed code to find records that were accepted under the old behaviour, such as accounts with non-canonical names, files outside allowed folders, or redirects that left your domains. Spotify's post describes exactly this step: it found the hijacked accounts by looking for stored canonical names that were wrong.

Only test systems you own or have written permission to test; the legal line is covered in Security from zero: assets, threats, vulnerabilities and exploits.

**Practise legally:**

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free labs on path traversal, SSRF, request smuggling and other web bugs, used with Burp Suite Community Edition.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure web shop you run locally, for practising web bugs end to end.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon CyLab's learning platform, where picoCTF now points learners.
- Your own lab: the toy parsers in this course are a few lines each. Write a second parser for any format you use, feed both the same inputs, and log every disagreement. That is how many of the real cases here were found.

> **key:** Two questions catch most bugs in this course: "Is this check running on the exact value that will be used?" and "Is anything else going to parse these bytes?"

**Quiz:** A team fixes a reported bypass by adding the attacker's exact input to a blocklist. Why is that a weak response?
A. Blocklists are slow
B. Blocklists cannot hold Unicode
C. The underlying differential remains, so other spellings of the same meaning will still pass
D. It is a strong response if the list is reviewed monthly

*Answer:* C. The underlying differential remains, so other spellings of the same meaning will still pass. The bug is the disagreement between a check and a later reader. As long as it exists, an attacker can find another encoding, normalisation or parser quirk that produces the same effect.

**Quiz:** Which pairing of bug and design fix from this course is correct?
A. Spotify takeover: switch to bcrypt password hashing
B. CouchDB roles: reject duplicate JSON keys before any component acts on the document
C. Trojan Source: normalise source files with NFKC
D. PHP CVE-2024-4577: add a CSP header

*Answer:* B. CouchDB roles: reject duplicate JSON keys before any component acts on the document. CouchDB's bug was two parsers disagreeing on duplicate keys. Spotify needed an idempotent canonicalisation, Trojan Source needs bidi controls rejected or made visible (NFKC leaves them alone), and the PHP bug needs no lossy ANSI conversion before argument parsing.

**Quiz:** You find that your login redirect check and the browser disagree on hosts for URLs containing backslashes. After fixing the code, what is the most important next step?
A. Search logs for past redirect parameters whose parsed hosts differed, and review the sessions involved
B. Close the ticket
C. Rotate the TLS certificate
D. Disable all redirects permanently

*Answer:* A. Search logs for past redirect parameters whose parsed hosts differed, and review the sessions involved. A differential may have been used before you found it. Replaying stored raw inputs through both parsers tells you whether anyone was sent off-site, which decides the rest of the response.

## Sources

- [Unicode UAX #9: Unicode Bidirectional Algorithm](https://www.unicode.org/reports/tr9/)
- [Unicode UAX #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
- [Unicode UTS #39: Unicode Security Mechanisms](https://www.unicode.org/reports/tr39/)
- [Unicode UTS #55: Unicode Source Code Handling](https://www.unicode.org/reports/tr55/)
- [RFC 3629: UTF-8 (security considerations on overlongs)](https://www.rfc-editor.org/rfc/rfc3629.txt)
- [RFC 4648: Base16, Base32 and Base64 encodings](https://www.rfc-editor.org/rfc/rfc4648.txt)
- [RFC 8259: The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259.txt)
- [RFC 8264: PRECIS Framework](https://www.rfc-editor.org/rfc/rfc8264.txt)
- [WHATWG URL Standard](https://url.spec.whatwg.org/)
- [Boucher and Anderson: Trojan Source: Invisible Vulnerabilities (arXiv 2111.00169)](https://arxiv.org/abs/2111.00169)
- [Rust Security Response WG: Security advisory for rustc (CVE-2021-42574)](https://blog.rust-lang.org/2021/11/01/cve-2021-42574/)
- [Spotify Engineering: Creative usernames and Spotify account hijacking (2013)](https://engineering.atspotify.com/2013/06/creative-usernames/)
- [Python documentation: urllib.parse (URL parsing security notes)](https://docs.python.org/3/library/urllib.parse.html)
- [Django security releases, 18 Dec 2019 (CVE-2019-19844)](https://www.djangoproject.com/weblog/2019/dec/18/security-releases/)
- [Apache CouchDB: CVE-2017-12635 and CVE-2017-12636 advisory](https://blog.couchdb.org/2017/11/14/apache-couchdb-cve-2017-12635-and-cve-2017-12636/)
- [Bishop Fox: An Exploration of JSON Interoperability Vulnerabilities](https://bishopfox.com/blog/json-interoperability-vulnerabilities)
- [GitHub Security Lab: Sign in as anyone (ruby-saml parser differentials)](https://github.blog/security/sign-in-as-anyone-bypassing-saml-sso-authentication-with-parser-differentials/)
- [DEVCORE: Security Alert CVE-2024-4577, PHP CGI argument injection](https://devco.re/blog/2024/06/06/security-alert-cve-2024-4577-php-cgi-argument-injection-vulnerability-en/)
- [Microsoft Windows best-fit mapping tables (Unicode mappings archive)](https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WindowsBestFit/)
- [Xudong Zheng: Phishing with Unicode Domains (2017)](https://www.xudongz.com/blog/2017/idn-phishing/)
- [Chromium: Internationalized Domain Names (IDN) in Google Chrome](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md)
- [Microsoft Security Bulletin MS01-026 (IIS superfluous decoding)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2001/ms01-026)
- [Sassaman, Patterson, Bratus, Shubina: The Halting Problems of Network Stack Insecurity](https://www.usenix.org/publications/login/december-2011-volume-36-number-6/halting-problems-network-stack-insecurity)
- [Magazinius, Rios, Sabelfeld: Polyglots: Crossing Origins by Crossing Formats (CCS 2013)](https://www.cse.chalmers.se/~andrei/ccs13.pdf)
