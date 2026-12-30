# Fuzzing and vulnerability research

Find bugs before attackers do: coverage-guided fuzzing with libFuzzer and AFL++, sanitizers, harnesses, crash triage, symbolic execution, variant analysis, AI-assisted discovery and coordinated disclosure.

Security · Advanced · 16 lessons · about 192 minutes · https://devdump.katkode.com/courses/fuzzing-vuln-research

Why it matters: Coverage-guided fuzzing, sanitizers, harnesses, variant analysis and coordinated disclosure.

Prerequisites: [Memory safety bugs: overflows, use-after-free and friends](https://devdump.katkode.com/courses/memory-safety-bugs.md), [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md)

## What you will learn

- Explain how AFL's edge bitmap and corpus evolution let a fuzzer reach code random inputs cannot
- Write fast, deterministic libFuzzer, Go and Atheris harnesses, including structure-aware ones
- Choose the sanitizer that detects a given bug class and read its report to find the root cause
- Deduplicate and minimise crashes, then turn the reproducer into a fix and a regression test
- Judge fuzzer comparisons using trials, run length, seeds and ground truth (Klees et al. 2018)
- Use an SMT solver and variant analysis to reach hard paths and find sibling bugs
- Write a reproducible vulnerability report and follow coordinated disclosure timelines

## Lesson 1: What vulnerability research is, and the rules you work under

A **bug** is any place where a program does something its authors did not intend. A **vulnerability** is a bug that lets someone break a security property: read data they should not see, change data they should not change, or stop a service. **Vulnerability research** is the craft of finding vulnerabilities on purpose, proving they are real, explaining their cause and getting them fixed.

A tiny example. A parser copies a name field into a 16-byte buffer and trusts a length byte from the input. With a length of 3 nothing goes wrong. With a length of 23 the copy writes 7 bytes past the buffer. The memory-safety-bugs course showed what such a heap overflow can lead to; this course is about how to *find* it before anyone else does, and what to do next.

This course follows one path and stops deliberately:

1. **Find**: make the program misbehave, usually with a fuzzer (a tool that feeds it huge numbers of generated inputs).
2. **Triage**: decide whether the crash is new, real and security relevant.
3. **Root-cause**: find the exact line and the wrong assumption.
4. **Report**: write it up so the maintainers can reproduce it.
5. **Fix**: a patch plus a regression test, so the bug never returns.

Turning a crash into a working attack (*weaponising* it) is a different job. It is not taught here, and a good report almost never needs it: a sanitizer report and a reproducer are usually enough to get it fixed, though some vendors ask for an impact assessment to rate severity.

**Animation: From crash to fix: the path this course teaches**
1. Research starts with finding behaviour the authors did not intend: a crash, a sanitizer report, a wrong answer.
2. Most crashes are duplicates or harmless. Triage sorts them and shrinks each input to the smallest one that still fails.
3. Root-causing finds the line and the broken assumption, for example 'the length byte is never larger than the buffer'.
4. The report goes privately to the people who can fix it. They patch and add a regression test; an advisory follows.
5. The dashed branch is exploit development. This course deliberately stops before it: crash, triage, root cause, report, fix.

**Authorisation comes first.** The security-basics course named the laws: the US CFAA (Computer Fraud and Abuse Act) and the UK Computer Misuse Act make unauthorised access a crime whatever your intent. In practice:

- Fuzzing **your own code**, or open-source code you build and run on your own machine, needs nobody's permission.
- Testing **someone else's running system** (a website, an API, a device you do not own) needs written permission, for example a bug bounty programme's published scope.
- A **safe harbour** clause is a promise in such a programme not to pursue legal action against research done within its scope and rules. The OWASP (Open Worldwide Application Security Project) disclosure cheat sheet warns that stepping outside the scope may be a criminal offence, and that some countries restrict reverse engineering even of software you installed yourself.

**Coordinated disclosure** is the norm this course follows: report privately, give the maintainers time to fix, then publish so users learn they must update. Two other models exist. *Private disclosure* tells only the vendor and leaves publication to them; *full disclosure* publishes everything at once, usually as a last resort against a vendor that ignores reports. The OWASP cheat sheet adds rules that keep you on the right side of the line: never demand payment as a condition of reporting (that can be extortion), redact any personal data from evidence, and check whether your employment contract lets you report bugs found at work.

> **warn:** Fuzzing a live service you do not own is not 'just sending inputs'. Millions of malformed requests are an attack from the operator's point of view, can take the service down, and are unauthorised access under the laws above. Fuzz local builds; test hosted systems only inside a written scope.

> **key:** Vulnerability research is a loop of find, triage, root-cause, report, fix. Its output is a fixed bug and a regression test, not an exploit, and it starts with permission.

**Quiz:** You find a crash by fuzzing a library on your laptop, then notice a company runs the same library on its public API. What is the right next step?
A. Report the bug to the library's maintainers privately, with your local reproducer
B. Send the crashing input to the company's API to confirm it is affected
C. Publish the reproducer immediately so users can protect themselves
D. Ask the company for a reward before telling them anything

*Answer:* A. Report the bug to the library's maintainers privately, with your local reproducer. Your local reproduction is already proof. Hitting the company's API is testing a system you have no permission to test, publishing first leaves every user exposed, and demanding payment as a condition of reporting can be extortion. The maintainers can fix it for everyone, including that company.

**Quiz:** Which statement best separates a bug from a vulnerability?
A. Vulnerabilities are always memory corruption; bugs are logic errors
B. Bugs crash, vulnerabilities never crash
C. A vulnerability is a bug that lets someone break a security property such as confidentiality or integrity
D. A bug becomes a vulnerability once it has a CVE number

*Answer:* C. A vulnerability is a bug that lets someone break a security property such as confidentiality or integrity. Security impact is the difference. Many vulnerabilities are logic flaws, many crash, and the CVE identifier is just a label assigned after the fact.

## Lesson 2: Fuzzing from a stormy night in 1988: random, mutation, generation

In the autumn of 1988 Barton Miller, a computer science professor at the University of Wisconsin-Madison, was logged in to a Unix machine over a 1200 baud dial-up modem during a thunderstorm. Line noise corrupted what Miller typed, and to Miller's surprise the noise made common Unix utilities crash. That semester Miller added a project to the graduate Advanced Operating Systems course (CS736): build a program that outputs a random character stream, feed it to as many utilities as possible, and work out which inputs break them.

Miller needed a name for this kind of testing and wanted one that would "evoke the feeling of random, unstructured data", and settled on **fuzz**. Of three student groups, only Lars Fredriksen and Bryan So, then graduate students in the course, succeeded: the 1990 paper reports that they could crash or hang between 25 and 33 percent of the utilities on the seven Unix variants they tested.

Miller's classic fuzzing has three traits, per the project's page: the input is random, there is no model of the program (*black box*, the program is an opaque box), and the test oracle is simple: a crash or hang is a failure. An **oracle** is whatever decides whether a run passed. The team repeated the study in 1995, 2000 (Windows NT), 2006 (Mac OS X) and 2020, and published the tools, raw results and suggested fixes each time.

Random bytes have a weakness you can measure. Below is a Miller-style fuzzer against a small Python decoder that only accepts input starting with the five bytes `TLV1N`.

```
import os, random
import tlvlib                  # decode(): checks b"TLV1N", then reads a length byte

random.seed(1988)
passed_magic = crashes = 0
for _ in range(1_000_000):
    data = os.urandom(random.randint(0, 16))     # pure random bytes, Miller style
    if data[:5] == b"TLV1N":
        passed_magic += 1
    try:
        tlvlib.decode(data)
    except ValueError:
        pass                                     # expected rejection
    except Exception:
        crashes += 1                             # anything else is a bug
print("inputs: 1000000  passed magic:", passed_magic, " crashes:", crashes)

# real output (1.7 s):
# inputs: 1000000  passed magic: 0  crashes: 0
```
*A million random inputs never got past the 5-byte magic check, so the bug behind it (shown in the Python lesson) stayed hidden. The chance per input is 1 in 2 to the power 40.*

$$
P(\text{random prefix} = \texttt{TLV1N}) = \left(\tfrac{1}{256}\right)^{5} = 2^{-40} \approx 9.1 \times 10^{-13}
$$
*At a million inputs per second that is about 13 days of nonstop fuzzing for this one 5-byte check, and every further exact byte multiplies the wait by 256.*

Three families of fuzzers grew from this:

- **Random** (Miller's original): fresh random data each time. Cheap, but stuck at the first check that needs specific bytes.
- **Mutation-based**: start from valid sample inputs (*seeds*) and change them a little: flip bits, change bytes, insert, delete, splice two inputs together. The result is usually *almost* valid, so it passes early checks and reaches deeper code.
- **Generation-based**: build inputs from a model of the format or protocol (a grammar or a state machine). Codenomicon, a Finnish security testing company, sold **Defensics**, a model-based protocol testing suite in this family; its engineers found Heartbleed in 2014 while improving Defensics' SafeGuard feature.

Modern fuzzers add **feedback**: they watch which code each input reaches and keep the inputs that reach new code. That is the next lesson.

**Animation: Three ways to make the next test input**
1. A valid seed: magic TLV1, record type N, a length byte (hex 03) and the 3-byte name 'bob'.
2. Random: every byte is fresh noise. The magic check fails on the first byte almost every time.
3. Mutation: copy the seed and change one byte, here the length 03 becomes 17 (23 in decimal). Magic still passes, so the length handling gets tested.
4. Generation: build a new input from a model of the format. The record is well formed (type N, length 03, three value bytes), but the values are chosen to probe edge cases: ff, fe and a zero byte.

> **tip:** Miller's own summary of fuzzing, written in a foreword years later: it is not meant to replace systematic testing, it is one more tool, "albeit an extremely easy one to use". Run it early and often.

**Quiz:** A format starts with a 4-byte magic number and a CRC (checksum) over the whole file. Which fuzzer family is most likely to get past both checks with no extra help?
A. Pure random bytes
B. Generation from a model that computes the CRC for every input
C. Mutation of valid seeds, with no knowledge of the CRC
D. All three are equally likely

*Answer:* B. Generation from a model that computes the CRC for every input. Mutation keeps the magic but almost every mutation breaks the CRC, so the parser rejects it early. A generator that knows the format recomputes the checksum, so its inputs reach the code behind it. (libFuzzer's docs suggest a third route: a fuzzing build that skips checksum verification.)

**Quiz:** What did Miller's original fuzz study use as its oracle?
A. A specification of each utility's correct output
B. Code coverage reached by each input
C. A comparison with a second implementation
D. Whether the program crashed or hung

*Answer:* D. Whether the program crashed or hung. The oracle was deliberately simple: crash or hang means fail. That is why it could be automated across many programs and operating systems with no model of what each program should do.

## Lesson 3: Coverage-guided fuzzing: how AFL's edge bitmap steers mutation

Michał Zalewski, a security researcher at Google (known online as lcamtuf), wrote **AFL** (American Fuzzy Lop, named after a breed of rabbit; Zalewski's earlier fuzzer was called bunny-the-fuzzer). AFL made one idea practical: a fuzzer should *keep* any mutated input that makes the program do something new, and build on it. Over thousands of generations the kept inputs evolve into a collection that exercises far more of the program than random or plain mutation can.

To know whether an input did "something new", AFL needs **coverage**: a record of which parts of the code ran. The compiler inserts a few instructions at every branch point (*instrumentation*). The program then runs at nearly normal speed and leaves behind a map of what it did.

AFL's whitepaper gives the injected code:

```
cur_location = <random number chosen at compile time>;
shared_mem[cur_location ^ prev_location]++;
prev_location = cur_location >> 1;
```

`shared_mem` is a 64 kB **bitmap** (an array of byte counters) shared with the fuzzer. XOR-ing the current block's number with the previous one gives one slot per **edge**, a jump from one block to another. The shift by one keeps direction (A then B lands in a different slot from B then A) and keeps tight loops distinct. Edges tell more than blocks: the traces A B C D E and A B D C E visit the same blocks but different edges.

After each run the fuzzer compares the map with a global map of everything seen so far:

- A new edge means a new **tuple** (AFL's word for a source and destination pair): keep the input in the queue.
- A changed hit count also counts, but only when it crosses a **bucket** boundary: 1, 2, 3, 4-7, 8-15, 16-31, 32-127, 128+. A loop going from 47 to 48 iterations is ignored; a block running twice instead of once is not.
- Otherwise the input is thrown away.

The figure runs four traces of a toy program through a 16-slot map, using real XOR arithmetic with block numbers A=4, B=11, C=3, D=6, E=12.

**Animation: AFL's edge bitmap, simplified to 16 slots**
1. Trace 1, A B C D E. The edges (entry,A) (A,B) (B,C) (C,D) (D,E) land in slots 4, 9, 6, 7, 15. All are new, so the input joins the queue.
2. Trace 2, A B D C E: the same five blocks in another order. Edges (B,D) (D,C) (C,E) give slots 3, 0, 13, never seen before. Kept.
3. Trace 3, A B C A E: a jump back from C to A (slot 5) and then A to E (slot 14). Two new tuples, so this input is kept too.
4. Trace 4 loops A B C three times then ends C D E. Every edge was seen before, but slots 6 and 9 hit 3 times and slot 5 twice: new buckets, so AFL keeps it.
5. A mutation that repeats trace 1 exactly sets only seen slots with seen counts. Nothing new: discarded. This keep or discard rule is the whole evolutionary engine.

Why 64 kB? The whitepaper says most targets have 2,000 to 10,000 discoverable branches, where collisions (two edges sharing a slot) stay rare: about 1.5 percent of tuples at 2,000 branches and 7 percent at 10,000. The map is also small enough to compare in microseconds and to sit in the CPU's L2 cache.

The kept inputs form the **queue** (also called the **corpus**). AFL picks entries from it, mutates them, and adds whatever is new. Entries supplement but never replace earlier finds, so the fuzzer can explore different features of a format in parallel. For most targets, the whitepaper says, the queue grows to 1,000 to 10,000 entries.

**Animation: Edges reached on GNU patch with different guidance (AFL whitepaper)**
1. Zalewski's experiment: GNU patch 2.7.3 seeded with a dummy text file, one pass over the queue. The seed alone reaches 163 edges.
2. Blind fuzzing (mutation without feedback), looped for a comparable number of runs, reaches 265 edges.
3. Keeping inputs that reach new blocks gets 1,130 edges; new edges, 2,070; AFL's full model with hit-count buckets, 2,597. Feedback is worth roughly ten times more code reached here.

AFL also popularised **trimming** (removing parts of a kept input that do not change its path, since small files are faster and mutations land on the parts that matter) and a set of mostly deterministic early mutations: walking bit flips, adding and subtracting small integers, inserting "interesting" values such as 0, 1 and INT_MAX, before random stacked changes and splicing.

AFL itself is no longer actively developed: Zalewski stopped in 2017 and Google's repository made its last release, 2.57b, in 2020. Its community successor [AFL++](https://aflplus.plus/) ("the daughter of the American Fuzzy Lop fuzzer", in its maintainers' words) merges years of research improvements, adds binary-only modes through QEMU (Quick Emulator, an open-source machine emulator) and other emulators, and is what you install today. The next lesson uses **libFuzzer**, the same idea built into the LLVM compiler project (the project behind the clang C compiler; LLVM once stood for Low Level Virtual Machine and is now simply its name).

**Predict:** A mutated input takes exactly the same edges as an input already in the queue, but one loop runs 50 times instead of 40. Will AFL keep it?

*Answer:* No. 40 and 50 both fall in the 32-127 bucket, so the hit-count signal does not change and the input is discarded. If the loop ran 30 times (16-31 bucket) it would be kept. Buckets make AFL sensitive to qualitative changes (once vs twice) and blind to small quantitative ones, which keeps the queue from filling with near copies.

**Quiz:** Why does AFL record edges (pairs of blocks) rather than just which blocks ran?
A. Edges use less memory than blocks
B. Two inputs can visit the same blocks in a different order, and the order often matters for bugs
C. Blocks cannot be instrumented by a compiler
D. Edges make the program run faster

*Answer:* B. Two inputs can visit the same blocks in a different order, and the order often matters for bugs. The whitepaper's example: A B C D E and A B D C E reach identical blocks but different edges. Security bugs often come from unexpected state transitions, which only edge coverage sees.

**Quiz:** What does the shift in prev_location = cur_location >> 1 achieve?
A. It makes A then B land in a different slot from B then A, and keeps a block jumping to itself distinct
B. It halves the map size
C. It randomises block numbers at run time
D. It counts how many times each block ran

*Answer:* A. It makes A then B land in a different slot from B then A, and keeps a block jumping to itself distinct. Without the shift, A XOR B equals B XOR A, and A XOR A is zero for every block, so direction and tight loops would be lost. Shifting the previous location breaks that symmetry.

## Lesson 4: A real hunt with libFuzzer: harness, run log and the crash

**libFuzzer** is, in its documentation's words, "an in-process, coverage-guided, evolutionary fuzzing engine". *In-process* means it is a library linked into the program under test, calling your code in a loop with no new process per input, which is why it runs hundreds of thousands of inputs per second. Coverage comes from LLVM's SanitizerCoverage instrumentation, the compiler-inserted counters of the last lesson. (Its original authors have since moved on to a newer engine called Centipede; libFuzzer still gets bug fixes and is used everywhere.)

The target for this lesson is a small parser for an invented format, TLV (type, length, value: each record is a type byte, a length byte, then that many bytes). It has one planted bug, the one from lesson 1.

```
#include <stddef.h>
#include <stdint.h>
#include <string.h>

/* Format: "TLV1" then records of [type][len][len bytes of value]. */
struct rec { char name[16]; uint32_t count; };

int parse_tlv(const uint8_t *buf, size_t n, struct rec *out) {
    if (n < 4 || memcmp(buf, "TLV1", 4) != 0) return -1;
    size_t i = 4;
    while (i + 2 <= n) {
        uint8_t type = buf[i], len = buf[i + 1];
        i += 2;
        if (i + len > n) return -1;           /* value fits in input */
        if (type == 'N') {
            memcpy(out->name, buf + i, len);  /* BUG: len can exceed 16 */
        } else if (type == 'C' && len == 4) {
            memcpy(&out->count, buf + i, 4);
        }
        i += len;
    }
    return 0;
}
```
*tlv.c. The length check on line 14 only proves the value fits in the input, not in the 16-byte name field.*

You connect libFuzzer to code with a **harness** (or *fuzz target*): a function named `LLVMFuzzerTestOneInput` that receives the fuzzer's bytes and passes them to the code under test. Building with `-fsanitize=fuzzer,address` links libFuzzer's `main` and turns on AddressSanitizer (ASan), which the memory-safety-bugs course introduced: it turns silent memory corruption into an immediate report.

```
#include <stdint.h>
#include <stdlib.h>
#include <stddef.h>

struct rec { char name[16]; uint32_t count; };
int parse_tlv(const uint8_t *buf, size_t n, struct rec *out);

int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    struct rec *r = calloc(1, sizeof *r);   /* fresh state every run */
    parse_tlv(data, size, r);
    free(r);
    return 0;                               /* never exit(), never keep globals */
}

/* Build and run (macOS: Homebrew LLVM, since Apple's clang lacks libFuzzer):
   clang -g -O1 -fsanitize=fuzzer,address tlv.c fuzz_tlv.c -o fuzz_tlv
   mkdir corpus && ./fuzz_tlv -seed=1 corpus */
```
*The harness allocates a fresh struct on the heap each run, so ASan can see writes past its 20 bytes. It returns 0 for every input; rejecting bad input is the parser's job, not a crash.*

Started with an empty corpus directory, the real run (Homebrew clang 22) found the bug in about half a second. Each status line is an event: `NEW` means an input reached new coverage and joined the corpus, `REDUCE` means a smaller input with the same features replaced one. The libFuzzer docs define the fields: `cov` is edges or blocks covered, `ft` is *features* (coverage plus hit-count signals), `corp` is corpus entries and bytes, `lim` is the current input length limit, and `MS` lists the mutations that produced the input.

```
INFO: Seed: 1
INFO: A corpus is not provided, starting from an empty corpus
#2      INITED cov: 3 ft: 3 corp: 1/1b exec/s: 0 rss: 34Mb
#12     NEW    cov: 4 ft: 4 corp: 2/5b lim: 4 ... MS: 5 CrossOver-InsertByte-CopyPart-ChangeBit-CrossOver-
#1045   NEW    cov: 6 ft: 6 corp: 3/13b lim: 14 ... MS: 3 ShuffleBytes-ChangeByte-CMP- DE: "TLV1"-
#1079   NEW    cov: 9 ft: 9 corp: 5/31b lim: 14 ... MS: 3 ChangeByte-InsertRepeatedBytes-PersAutoDict- DE: "TLV1"-
#8505   REDUCE cov: 10 ft: 20 corp: 11/122b lim: 68 ... MS: 1 InsertByte-
#33022  NEW    cov: 11 ft: 23 corp: 13/211b lim: 285 ... MS: 4 InsertByte-EraseBytes-InsertByte-ChangeBit-
==32873==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x6030001ca364 ...
WRITE of size 78 at 0x6030001ca364 thread T0
    #1 in parse_tlv tlv.c:16
    #2 in LLVMFuzzerTestOneInput fuzz_tlv.c:10
artifact_prefix='./'; Test unit written to ./crash-fdaa623c1525f0600847bbdb20a0edb07a40f84b
```
*Real output, trimmed ("..." marks removed fields and lines). Wall time for the whole run: 0.52 s. The crash file holds the 114-byte input that triggered the report.*

Look at execution #1045: `MS: ... CMP- DE: "TLV1"`. Random mutation did not guess the magic. libFuzzer builds with `-fsanitize-coverage=trace-cmp` by default, which reports the operands of comparisons (and of `memcmp`) back to the fuzzer. It saw the program compare input bytes against `TLV1` and put that string into the input as a dictionary entry (`DE`). This is how modern fuzzers get past the check that defeated a million random inputs in lesson 2.

The animation shows a simplified lineage of how a crashing input grows, using the mutation operators that appear in the log.

**Animation: From empty input to crash: a simplified mutation lineage**
1. Execution #12: a few random bytes. The magic check fails at the first byte; only the rejection path is covered.
2. CMP mutation: libFuzzer saw memcmp compare input with 'TLV1' and copied those bytes in. New coverage (the loop), so the input is kept.
3. InsertByte adds a record: type 'N' with length 3 and value 'bob'. The N branch is new coverage. Kept.
4. ChangeByte turns the length into 17 hex (23) and InsertRepeatedBytes adds enough value bytes for line 14's check to pass.
5. memcpy writes 23 bytes into a 16-byte field of a 20-byte object. ASan stops the program and the fuzzer saves the input as crash-...

> **warn:** On macOS, Apple's Xcode clang ships without libFuzzer (the Atheris documentation says the same), and Homebrew's clang needs the SDK path (`-isysroot $(xcrun --show-sdk-path)`) to find system headers. On Linux, distribution clang packages include it.

> **key:** A harness plus a sanitizer turns 'run the parser on generated bytes' into an automatic bug finder: coverage guidance reaches deep code, comparison tracing gets past magic values, and ASan converts silent corruption into a report with a saved reproducer.

**Quiz:** In the run log, what does the line '#1045 NEW cov: 6 ... DE: "TLV1"' tell you?
A. The fuzzer crashed at execution 1045
B. The user supplied a dictionary file containing TLV1
C. Input number 1045 reached new coverage, built with a dictionary entry TLV1 that comparison tracing discovered
D. The corpus was minimised to 6 inputs

*Answer:* C. Input number 1045 reached new coverage, built with a dictionary entry TLV1 that comparison tracing discovered. NEW means new coverage and a new corpus entry; the DE field names the dictionary entry used. No dictionary file was supplied: trace-cmp observed the comparison against TLV1 and learned the token.

**Quiz:** Why does the harness allocate the struct with calloc inside LLVMFuzzerTestOneInput instead of using one global struct?
A. calloc is faster than a global
B. libFuzzer forbids global variables
C. Globals cannot be written by memcpy
D. A fresh, zeroed object per run keeps runs independent, so a crash depends only on the current input

*Answer:* D. A fresh, zeroed object per run keeps runs independent, so a crash depends only on the current input. State left over from a previous input makes results irreproducible, and a heap object gets ASan redzones right after its last byte. (A global would also get redzones, but leftover state between runs is the bigger problem.)

## Lesson 5: Writing good harnesses: fast, deterministic and structure-aware

A fuzzer can only find bugs in code its harness reaches. The libFuzzer documentation lists the rules a fuzz target must follow:

- it must not `exit()` on any input (the fuzzer would stop);
- it must be as **deterministic** as possible: the same input must take the same path, or coverage feedback becomes noise;
- it must be **fast**: avoid cubic complexity, logging and large memory use;
- ideally it should not modify **global state**, so one run cannot affect the next;
- threads it starts should be joined before it returns.

Go's fuzzing docs say the same in other words: targets run in parallel and in no particular order, so state must not persist between calls.

Real code often fights these rules. A random number generator seeded from the clock makes two identical inputs take different paths; a checksum on every chunk (PNG has a CRC per chunk) rejects nearly every mutation. libFuzzer proposes one build macro for all such cases, `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, under which the project seeds its generator with a constant or skips checksum verification. The name is the warning: such a build must never ship.

A second problem is **structure**. Many APIs do not take one byte buffer: they take a mode flag, an integer, two strings. **FuzzedDataProvider** (FDP), a single-header C++ library shipped with LLVM, splits the fuzzer's bytes into typed values with calls like `ConsumeIntegral`, `ConsumeBool`, `ConsumeRandomLengthString` and `PickValueInArray`, so the harness can build well-formed calls or files from raw bytes.

```
#include <fuzzer/FuzzedDataProvider.h>
#include <cstdint>
#include <string>
#include <vector>

extern "C" {
struct rec { char name[16]; uint32_t count; };
int parse_tlv(const uint8_t *buf, size_t n, struct rec *out);
}

// Build a structurally valid TLV file, so every run gets past the magic check.
extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
  FuzzedDataProvider fdp(data, size);
  std::vector<uint8_t> file = {'T', 'L', 'V', '1'};
  while (fdp.remaining_bytes() > 0) {
    uint8_t type = fdp.PickValueInArray({'N', 'C', 'X'});
    std::string value = fdp.ConsumeRandomLengthString(255);
    file.push_back(type);
    file.push_back(static_cast<uint8_t>(value.size()));
    file.insert(file.end(), value.begin(), value.end());
  }
  rec r = {};
  parse_tlv(file.data(), file.size(), &r);
  return 0;
}
```
*A structure-aware harness for the same parser. It always writes the magic and correct record framing, so every input exercises record handling. Build tlv.c as C first (clang -fsanitize=fuzzer-no-link,address -c tlv.c), then link tlv.o with clang++ -fsanitize=fuzzer,address.*

Three real runs of the TLV parser, each with seed 1, compare what gets the fuzzer past the magic check:

1. Raw-bytes harness with comparison tracing turned **off** (`-use_cmp=0 -use_memmem=0`) and no dictionary: 36,464,292 runs in 31 seconds, coverage stuck at 4, no crash.
2. The same, plus a two-line **dictionary** file (`magic="TLV1"` and `name="N"`): crash shortly after execution 6,413.
3. Default settings (comparison tracing on): crash shortly after execution 33,022, as in the last lesson.

And the FDP harness above, with comparison tracing off: crash shortly after execution 6,383, reported as a stack-buffer-overflow this time, because `rec r` lives on the stack.

**Animation: Coverage reached on the raw TLV harness (real runs, seed 1)**
1. With no way to learn the magic, 36 million inputs in 31 s cover 4 edges: the rejection path. No crash.
2. A dictionary hands the fuzzer the token TLV1. It reaches the record loop and the N branch (11 edges) and crashes within about 6,500 runs.
3. Default comparison tracing learns the token by itself and also reaches 11 edges and the crash, after about 33,000 runs. Either way, the bug is behind one check.

The best-documented lesson about harness reach comes from Google's Big Sleep team, an AI vulnerability research project (covered in lesson 15), explaining why OSS-Fuzz, Google's free continuous fuzzing service for open source (lesson 10), missed a bug. In 2024 their AI agent found a stack buffer underflow in SQLite's `generate_series` extension, a bug so new it had not yet reached an official release. Their explanation for why fuzzing missed it: the OSS-Fuzz harness was not built with the `generate_series` extension enabled, and SQLite's alternative fuzzingshell.c harness carried an older, unaffected copy of the function. Then they tried fuzzing the right binary with AFL, with the needed keywords already in the corpus, and the bug was still not found after 150 CPU-hours. Coverage-guided fuzzing is strong on the code you point it at and blind to the code you do not.

> **tip:** Check what your harness reaches. libFuzzer and OSS-Fuzz can produce coverage reports; read them and look for important functions with zero hits. A missing build flag or an unregistered extension can hide a whole subsystem.

> **warn:** A harness that crashes on its own (a null pointer it should have checked, an `abort()` on documented bad input) floods you with false reports. Treat harness bugs as bugs: the fuzzer is only as trustworthy as the target function.

**Quiz:** Your harness calls a function that writes a log line and appends to a global cache on every call. What two problems does this cause?
A. Logging slows every run, and the global cache makes later runs depend on earlier inputs, so crashes may not reproduce
B. None, as long as the program does not crash
C. libFuzzer refuses to compile code with globals
D. The global cache is counted as new coverage, which is good

*Answer:* A. Logging slows every run, and the global cache makes later runs depend on earlier inputs, so crashes may not reproduce. The libFuzzer docs ask for fast targets without logging and without global state. A cache carried between runs means a crash can depend on a sequence of inputs, and the saved single input will not reproduce it.

**Quiz:** Why did the FuzzedDataProvider harness find the bug quickly even with comparison tracing off?
A. FDP disables AddressSanitizer
B. FDP contains a list of known bugs
C. It writes the magic and the record framing itself, so every input is structurally valid and only values are fuzzed
D. It runs more inputs per second than a raw harness

*Answer:* C. It writes the magic and the record framing itself, so every input is structurally valid and only values are fuzzed. Structure-aware harnesses move the format's rigid parts into code. The fuzzer's bytes only choose types, lengths and contents, so no effort is wasted on inputs the parser rejects at the first check.

## Lesson 6: Sanitizers as oracles: which bug each one catches

A fuzzer finds bugs only if something notices them. Without help, the oracle is "did it crash?", and many memory bugs do not crash. A **sanitizer** is a compiler option that adds run-time checks for one family of bugs. The memory-safety-bugs course introduced AddressSanitizer; here are the four you will use, named for what each one watches:

- **ASan** (AddressSanitizer): out-of-bounds reads and writes on heap, stack and globals, use-after-free, double free; leaks through its LeakSanitizer part. Typical slowdown 2x.
- **UBSan** (UndefinedBehaviorSanitizer): undefined behaviour in C and C++, such as signed integer overflow, out-of-range shifts, misaligned or null pointer use, and out-of-bounds array subscripts whose bounds are known at compile time.
- **MSan** ([MemorySanitizer](https://clang.llvm.org/docs/MemorySanitizer.html)): reads of uninitialised memory. Typical slowdown 3x. Linux, NetBSD and FreeBSD only.
- **TSan** ([ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html)): data races between threads. Typical slowdown 5x to 15x, memory 5x to 10x.

**Animation: Which sanitizer reports which bug (1 yes, 0.5 partly, 0 no)**
1. ASan covers the classic memory-corruption family: out-of-bounds access, use-after-free, double free and (through LeakSanitizer) leaks.
2. UBSan catches arithmetic and pointer misuse. Its bounds checks only work where the compiler knows the array size, so overflows get a half.
3. MSan is the only one that sees a read of memory nobody wrote. TSan is the only one that sees two threads racing. Each needs its own build.
4. Read across a row before a campaign: whichever bug class you fear, make sure some build in your fuzzing setup has the sanitizer that sees it.

Two real runs show what UBSan and TSan reports look like. The first program computes a buffer size as `count * 4096` in a signed `int`; the second has two threads incrementing an unprotected global counter 100,000 times each.

```
$ clang -g -fsanitize=undefined ub.c -o ub && ./ub 600000
ub.c:5:18: runtime error: signed integer overflow: 600000 * 4096 cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior ub.c:5:18
-1837367296

$ clang -g -O1 -fsanitize=thread race.c -o race && ./race
WARNING: ThreadSanitizer: data race (pid=6099)
  Write of size 8 at 0x0001040d0000 by thread T2:
    #0 worker race.c:7
  Previous write of size 8 at 0x0001040d0000 by thread T1:
    #0 worker race.c:7
  Location is global 'hits' at 0x0001040d0000 (race+0x100008000)
SUMMARY: ThreadSanitizer: data race race.c:7 in worker
hits = 200000
ThreadSanitizer: reported 1 warnings
```
*Real output, trimmed. UBSan continues by default and the size wraps to a negative number, the classic start of an undersized allocation. TSan flags the race even though this run happened to print the correct total.*

Sanitizers have limits you must know, or you will trust a silent run too much:

- **They see only what runs.** A bug in code the fuzzer never reaches is never reported.
- **They cannot all be combined.** ASan and UBSan are normally built together, but ASan, MSan and TSan each need their own *shadow memory* (a parallel map describing every byte of program memory). Asking for two at once, `clang -fsanitize=address,thread` fails with "invalid argument '-fsanitize=address' not allowed with '-fsanitize=thread'", and `-fsanitize=memory` is "unsupported" on macOS. Large projects run separate fuzzing builds per sanitizer.
- **Granularity.** ASan guards the edges of each *allocation*, not each field. In the TLV parser, a 20-byte name write overflows `name[16]` into `count`, but stays inside the 20-byte struct.

**Animation: What ASan can and cannot see in struct rec**
1. The 20-byte object: name[16] (shown compressed) then count[4]. ASan marks the bytes after the allocation as a redzone (rz).
2. A 16-byte name write fills exactly the field. Correct, silent.
3. A 20-byte write overwrites count too. Real run: no report, because every byte is inside the allocation. The program just has a corrupted count.
4. A 23-byte write reaches the redzone. ASan reports heap-buffer-overflow, '0 bytes after 20-byte region'. Intra-object overflows need assertions or a smarter oracle.

> **tip:** Assertions are oracles too. An `assert(len <= sizeof out->name)` would have caught the 20-byte case. Big Sleep's SQLite bug was caught by a debug assertion that release builds compile out: fuzz with assertions enabled.

**Quiz:** A fuzzing campaign on a multithreaded image decoder has run under ASan for a week with no reports. Which bug class is it most likely still missing entirely?
A. Heap buffer overflows
B. Data races and reads of uninitialised memory
C. Use-after-free
D. Stack buffer overflows

*Answer:* B. Data races and reads of uninitialised memory. ASan covers out-of-bounds and use-after-free. Races need a TSan build and uninitialised reads need an MSan build (on Linux), and neither can be combined with ASan.

**Quiz:** The TSan run printed hits = 200000, the correct total. Why is the report still a real bug?
A. It is not; the output proves the code is correct
B. TSan always reports false positives on counters
C. The total is only correct because of TSan
D. A race is undefined behaviour; this run got lucky, other compilers, optimisation levels or timings can lose updates

*Answer:* D. A race is undefined behaviour; this run got lucky, other compilers, optimisation levels or timings can lose updates. TSan reports the unsynchronised access itself, not a wrong answer. Correct output on one run proves nothing about the next one, which is exactly why a race detector beats checking results.

## Lesson 7: Seeds, dictionaries and corpus minimisation

Three inputs shape every fuzzing campaign before the first mutation:

- **Seeds**: the starting corpus. A handful of small, valid, varied files (one per feature of the format) lets mutation start deep in the parser instead of rediscovering the format from nothing. Taking seeds from a project's own test suite is the usual first step.
- **Dictionaries**: tokens the format uses (keywords, magic numbers, tag names). The fuzzer splices them into inputs. libFuzzer and AFL share a syntax: one entry per line, `name="value"`, with `\xAB` for raw bytes.
- **Corpus maintenance**: as the corpus grows, many entries become redundant. Minimising it keeps fuzzing fast and makes it a useful regression suite.

AFL's whitepaper explains why dictionaries punch above their weight: when tokens are combined randomly, coverage feedback separates the meaningless combinations from the ones that trigger new behaviour, so the fuzzer "incrementally builds" grammar on top of them. With dictionaries it reconstructed the grammar of verbose formats such as JavaScript, SQL and XML. AFL can also build an *auto dictionary* by noticing runs of bytes where any flip changes the path the same way, a sign of a comparison against a constant.

Lesson 5 measured this on the TLV parser: with comparison tracing off, a two-line dictionary was the difference between 36 million fruitless runs and a crash in about 6,500.

```
# tlv.dict  (libFuzzer / AFL dictionary format)
magic="TLV1"
name="N"
count="C"
maxlen="\xff"

# use it
./fuzz_tlv -dict=tlv.dict corpus/

# corpus minimisation: copy into MIN only the inputs that add coverage
mkdir MIN && ./fuzz_tlv -merge=1 MIN corpus/
#   MERGE-OUTER: 33 new files with 44 new features added; 12 new coverage edges

# AFL++ equivalents: afl-fuzz -x tlv.dict ... ; afl-cmin -i corpus -o MIN -- ./target @@
```
*The merge line is the real output for a 33-file corpus from a 20-second run of the fixed parser. On a parser this small every file carried a unique feature, so all 33 were kept; on real projects the cut is large.*

**Minimising a corpus** means finding a small subset with the same coverage. AFL does it continuously: it gives each queue entry a score from its execution time and file size, then for every tuple picks the best-scoring entry that covers it. These *favored* entries, usually 5 to 10 times fewer than the whole queue, get most of the fuzzing time; others are skipped 75 to 99 percent of the time. `afl-cmin` and libFuzzer's `-merge=1` do a one-off version that permanently discards redundant files.

The figure shows how a corpus grows over a real 60-second run of the FuzzedDataProvider harness on the *fixed* parser: fast at first, then a long plateau.

**Animation: Corpus growth over 7.3 million executions (real run)**
1. Coverage (cov) at 10, 100, 1,000 and 10,000 executions: 36, 52, 53, 80 edges. Most of the parser is reached in the first 10,000 inputs.
2. After 100,000 executions coverage never moves again: 82 edges for the remaining 7.2 million runs. A plateau like this says 'read the coverage report': if code is still unreached, improve the harness or seeds; if not, more time buys little.
3. The corpus keeps growing (64, 113, 149, 152 inputs) through hit-count and size changes, not new edges. This is what minimisation later trims.

> **warn:** Seeds change results more than people expect. Klees et al. (lesson 9) found that AFLFast, an AFL variant that changes which corpus entries get the most fuzzing, produced over 1,000 crashing inputs on `nm` from an empty seed but only 24 from a small non-empty seed, statistically the same as AFL's 23. Always report which seeds you used.

> **key:** A good campaign starts with small valid seeds per feature, a dictionary of the format's tokens, and a minimised corpus that you keep and reuse. When coverage plateaus, improve the inputs and harness rather than adding CPU time.

**Quiz:** Coverage has not increased for six hours, but the corpus keeps gaining entries. What is the most useful next step?
A. Run for another week on the same setup
B. Read a coverage report, find unreached code, then add seeds, dictionary tokens or harness changes that target it
C. Delete the corpus and restart from empty
D. Turn off the sanitizer to run faster

*Answer:* B. Read a coverage report, find unreached code, then add seeds, dictionary tokens or harness changes that target it. A plateau means the current mutations cannot reach new code. New corpus entries are hit-count and size variants. Targeted seeds, tokens or a harness change move the plateau; more time on the same setup rarely does.

**Quiz:** What does libFuzzer's -merge=1 MIN corpus/ do?
A. Copies into MIN only the inputs from corpus/ that add coverage not already in MIN
B. Deletes crashing inputs from corpus/
C. Merges two fuzzers into one process
D. Minimises each input to its smallest size

*Answer:* A. Copies into MIN only the inputs from corpus/ that add coverage not already in MIN. The docs: inputs from the second and later directories that trigger new coverage are merged into the first. It shrinks a corpus to a coverage-equivalent subset; per-input shrinking is a different feature (-minimize_crash or reduce_inputs).

## Lesson 8: Crash triage: deduplicate, minimise, root-cause, fix

A day of fuzzing can leave thousands of crash files. Most describe the same few bugs. **Triage** turns the pile into a short list of distinct, understood bugs, in four steps:

1. **Deduplicate**: group crashes that are the same bug.
2. **Minimise**: shrink each representative input to the smallest one that still fails.
3. **Root-cause**: find the faulty line and the wrong assumption.
4. **Fix and test**: patch, then turn the reproducer into a regression test.

Deduplication is harder than it sounds. AFL's whitepaper notes that grouping by faulting address lumps unrelated bugs together when they all crash inside `strcpy`, while hashing the whole call stack inflates counts when one bug is reachable along many paths. A common compromise is a **stack hash**: hash the top few frames of the crashing stack, ignoring the fuzzer's own frames. ClusterFuzz, the infrastructure behind Google's OSS-Fuzz service (lesson 10), advertises accurate crash deduplication along these lines.

**Minimisation** cuts an input down while the same crash still happens. libFuzzer's `-minimize_crash=1` keeps mutating and keeps only smaller inputs that still crash; AFL's `afl-tmin` zeroes and deletes blocks of decreasing size, then normalises bytes (it uses the ASCII digit '0' rather than a zero byte, to keep text formats parseable). The real run on this course's crash (`xxd` prints a file as hex bytes beside their ASCII characters):

```
$ ./fuzz_tlv -minimize_crash=1 -runs=20000 -exact_artifact_path=min.bin crash-fdaa623c...
CRASH_MIN: minimizing crash input: 'crash-fdaa623c1525f0600847bbdb20a0edb07a40f84b' (114 bytes)
...
CRASH_MIN: failed to minimize beyond min.bin (29 bytes), exiting

$ xxd min.bin
00000000: 544c 5631 4e17 0000 0001 0000 0000 0000  TLV1N...........
00000010: 214e 4e4e 4e4e 4e4e 4e4e 4e4e 4e         !NNNNNNNNNNNN

$ ./fuzz_tlv min.bin
==36105==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x603000001d64 ...
WRITE of size 23 at 0x603000001d64 thread T0
    #1 0x000100e68b78 in parse_tlv tlv.c:16
    #2 0x000100e68e00 in LLVMFuzzerTestOneInput fuzz_tlv.c:10
0x603000001d64 is located 0 bytes after 20-byte region [0x603000001d50,0x603000001d64)
allocated by thread T0 here:
    #1 0x000100e68dec in LLVMFuzzerTestOneInput fuzz_tlv.c:9
SUMMARY: AddressSanitizer: heap-buffer-overflow tlv.c:16 in parse_tlv
```
*Real output, trimmed. 114 bytes became 29: the magic, one N record with length hex 17 (23), and 23 value bytes. The leftover byte values are noise the minimiser had no reason to change.*

Now read the report like a detective, line by line:

- **What**: heap-buffer-overflow, a WRITE of 23 bytes.
- **Where**: `parse_tlv` at tlv.c line 16, the `memcpy` into `out->name`.
- **Which object**: the address is "0 bytes after" a **20-byte** region allocated in the harness at line 9. That is `struct rec`: 16 bytes of name plus a 4-byte count.
- **Input**: the length byte is 23.

So the root cause is a broken assumption: the code checks that `len` bytes exist in the *input*, never that they fit in the *destination*. A **debugger** (lldb on macOS, gdb on Linux) confirms this in the concept sense: run the reproducer, stop at a breakpoint on the `memcpy` line, print `len` and `sizeof out->name`, and watch the comparison that should have been there. The trace below steps through exactly that.

**Animation: Root-causing parse_tlv with the 29-byte reproducer**
1. 29 bytes arrive. The first 4 are TLV1, so the magic check passes.
2. The cursor i starts after the magic. 4 + 2 <= 29, so the loop reads one record header.
3. The header says type 'N', length 23.
4. The value check: 6 + 23 = 29, not greater than 29. The value fits in the input, so the check passes. It is the only length check.
5. memcpy copies 23 bytes into name[16]: 4 bytes clobber count, 3 land past the 20-byte struct. ASan stops here: root cause found.

```
        if (type == 'N') {
-            memcpy(out->name, buf + i, len);  /* BUG: len can exceed 16 */
+            if (len > sizeof out->name) return -1;  /* FIX: reject, do not truncate silently */
+            memcpy(out->name, buf + i, len);

/* test_tlv.c: regression test, built with -fsanitize=address,undefined */
int main(void) {
    struct rec r = {0};
    uint8_t crash[29] = {'T','L','V','1','N',0x17};          /* the minimised crash */
    assert(parse_tlv(crash, sizeof crash, &r) == -1);
    uint8_t ok[22] = {'T','L','V','1','N',16};             /* boundary: 16 fits */
    memset(ok + 6, 'a', 16);
    assert(parse_tlv(ok, sizeof ok, &r) == 0);
    uint8_t over[23] = {'T','L','V','1','N',17};           /* 17 does not */
    assert(parse_tlv(over, sizeof over, &r) == -1);
    puts("all tlv tests passed");
}

$ ./test_tlv            (fixed parser)
all tlv tests passed
$ ./test_tlv_old        (original parser)
ERROR: AddressSanitizer: stack-buffer-overflow ... tlv.c:16 in parse_tlv
$ ./fuzz_tlv_fixed -seed=1 -max_total_time=20 corpus2
Done 18806202 runs in 21 second(s)
```
*The fix compares the length with the destination, the assumption that was missing, and rejects rather than truncates so callers learn the record was bad. The test pins the reproducer and both sides of the boundary. All output is real.*

Two more triage tools matter at scale. **Bisection** finds the commit that introduced a bug by testing the reproducer against builds in between a good and a bad version (ClusterFuzz does this automatically for regression ranges). And the reproducer itself should live on: commit it to the project's fuzzing corpus or test data so every future build runs it. Go does this for you, as lesson 11 shows.

> **tip:** Write the root cause as one sentence before writing the fix: "parse_tlv trusts the record length when copying into the 16-byte name field." If you cannot, you have found a symptom, not the cause, and the fix will likely miss variants.

**Quiz:** Two crash files both end in memcpy inside parse_tlv, but one is reached from load_config() and one from load_profile(). How should a stack-hash deduplicator with the top 3 frames treat them?
A. Always as one bug, because the faulting line is the same
B. As zero bugs, because memcpy is a library function
C. As two separate buckets, since frame 3 (the caller of parse_tlv) differs, even though they may be one root cause
D. It cannot hash them without source code

*Answer:* C. As two separate buckets, since frame 3 (the caller of parse_tlv) differs, even though they may be one root cause. Stack hashes include callers, so different paths into the same bug make different buckets. That is the over-counting Klees et al. measured. A human or a fix-based check (does one patch fix both?) merges them.

**Quiz:** Why does the fix return -1 for len > 16 instead of copying only the first 16 bytes?
A. Truncation is slower
B. memcpy cannot copy fewer bytes than requested
C. Returning -1 is required by ASan
D. Silently truncating hides malformed input from the caller and changes data without telling anyone; rejecting makes the error visible

*Answer:* D. Silently truncating hides malformed input from the caller and changes data without telling anyone; rejecting makes the error visible. Both stop the overflow. Rejecting keeps the parser honest about invalid input. Truncation can be right for some formats, but it should be a deliberate decision, documented and tested.

## Lesson 9: Measuring fuzzers honestly: coverage, crashes and statistics

Everyone wants to know which fuzzer, harness or setting is better. In 2018 George Klees, Andrew Ruef, Benji Cooper, Shiyi Wei and Michael Hicks, researchers at the University of Maryland and the University of Texas at Dallas, examined the experimental evaluations in 32 fuzzing papers in *Evaluating Fuzz Testing* (ACM CCS 2018). They found problems in every one, then ran their own large experiment with AFL and AFLFast (a variant that changes which corpus entries get fuzzed most) to show the problems change conclusions.

The tiny example first. Run the same fuzzer twice on the same program with the same seed and you get different results, because mutation is random. On `nm`, one AFL run found just over 1,200 crashing inputs and one AFLFast run about 800, so AFL looks better. The medians over 30 runs each told the opposite story: about 400 for AFL and close to 1,250 for AFLFast.

**Animation: Crashes found in gif2png, empty seed (Klees et al. 2018)**
1. On a different program, gif2png, with an empty seed: after 13 hours AFL has found no crashes, AFLFast nearly 40. A 13-hour paper would declare AFLFast far better.
2. After 24 hours: AFL 39, AFLFast 52. The gap has nearly closed, and for nm with a non-empty seed the paper saw the lead reverse between 6 and 24 hours.
3. The paper's detailed 24-hour medians (AFLFast 51, AFL 39 over 30 runs; its introduction says 52) differed by too little for the Mann Whitney U test to call significant. Same numbers, no conclusion.

The paper's recommendations, in order:

1. **Multiple trials and a statistical test.** They ran at least 30 trials per configuration and recommend the **Mann Whitney U test**, a non-parametric test (it does not assume the results follow a bell curve) for whether one fuzzer's results tend to be larger than another's.
2. **Long runs.** At least 24 hours; 11 of the 32 papers used runs under 5 or 6 hours.
3. **Several seeds**, stated precisely, including the empty seed.
4. **Ground truth for bugs, not "unique crashes".** They applied every later patch to `cxxfilt`: all 57,142 crashing inputs that AFL's coverage-profile heuristic called unique were fixed by just **9** distinct patches. Stack hashes did better (about 46 hashes where coverage said 500) but still over-counted, and about 16 percent of hashes for one bug were shared with another bug.
5. **A common, diverse benchmark** instead of a few hand-picked programs.

**Coverage over time** is the everyday measure you will use on your own campaigns. Plot covered edges against wall-clock time or executions; a curve that is still rising says keep going, a flat one says read the coverage report, and change the harness or seeds if code is still unreached (lesson 7). Coverage is a proxy: the paper cites evidence that more coverage correlates with more bugs, but weakly, so bugs found against known ground truth are the stronger measure when you compare tools.

> **warn:** "Unique crashes" is not a bug count. When a tool, a vendor pitch or your own dashboard reports it, ask how deduplication was done and how many distinct fixes the crashes needed.

> **key:** To compare two fuzzing setups: 30 or more runs each, at least 24 hours, the same documented seeds, a statistical test, and bugs counted by distinct fixes. Anything less is an anecdote.

**Predict:** A teammate ran your new harness once for 2 hours and the old one once for 2 hours. The new one found 140 unique crashes, the old one 35. What can you conclude?

*Answer:* Very little. One run each cannot separate the harness from luck, 2 hours is short enough that rankings flip later, and 140 unique crashes may be a handful of bugs. Rerun both many times for longer, test the difference statistically, and triage the crashes into distinct bugs (ideally by which fix resolves each).

**Quiz:** Why did Klees et al. recommend the Mann Whitney U test rather than comparing average crash counts?
A. Fuzzing results vary widely between runs and are not normally distributed, so a non-parametric test tells whether a difference is likely real
B. It runs faster than computing an average
C. It counts unique bugs automatically
D. Averages cannot be computed for crash counts

*Answer:* A. Fuzzing results vary widely between runs and are not normally distributed, so a non-parametric test tells whether a difference is likely real. Run-to-run variance is large and skewed. Averages can differ by chance; the test estimates whether one configuration's results tend to exceed the other's, without assuming a bell curve.

**Quiz:** All 57,142 'unique' crashing inputs in cxxfilt were fixed by 9 patches. What does that measure?
A. That cxxfilt had 57,142 bugs
B. The speed of AFL
C. How badly coverage-profile deduplication over-counts real bugs
D. That stack hashing is perfect

*Answer:* C. How badly coverage-profile deduplication over-counts real bugs. Grouping by fixing patch gives ground truth: 9 conceptual bugs. The heuristic inflated the count by thousands of times.

## Lesson 10: Continuous fuzzing at scale: OSS-Fuzz, ClusterFuzz and Heartbleed

Heartbleed (CVE-2014-0160) is where modern continuous fuzzing begins. The memory-safety-bugs course covered the bug: OpenSSL's TLS heartbeat code copied as many bytes as a length field claimed, leaking server memory to anyone who asked. The bug entered OpenSSL in December 2011, shipped in 1.0.1 on 14 March 2012, and was fixed in 1.0.1g on 7 April 2014.

It was found independently by two parties. A team of security engineers at Codenomicon (Riku, Antti and Matti) found it while improving the SafeGuard feature of their Defensics protocol testing tools, and reported it through NCSC-FI (the National Cyber Security Centre of Finland) for coordination. Neel Mehta of Google Security found it too and was the first to report it to the OpenSSL team. Because of the coincident discovery, Codenomicon was also assigned a duplicate identifier, CVE-2014-0346, which should not be used.

The OSS-Fuzz documentation states it plainly: **OSS-Fuzz** (open-source software fuzzing) "was launched in 2016 in response to the Heartbleed vulnerability", a relatively simple bug that fuzzing could have found, at a time when fuzzing was cumbersome and rare. It is a free Google service that builds fuzz targets for open-source projects, runs them continuously, and privately reports bugs to the maintainers. The [ClusterFuzz documentation](https://google.github.io/clusterfuzz/setting-up-fuzzing/heartbleed-example/) even has a tutorial that rebuilds OpenSSL 1.0.1f with ASan and a libFuzzer handshake target to find Heartbleed.

The engine underneath is **ClusterFuzz**, a scalable fuzzing infrastructure that Google uses for all its products and as OSS-Fuzz's backend. Its documentation lists what it automates: running libFuzzer, AFL++ and Honggfuzz (another Google coverage-guided fuzzer) across a cluster (Google's instance runs on 30,000 VMs), deduplicating crashes, minimising testcases, bisecting regression ranges, and filing, triaging and closing bugs.

**Animation: How a bug moves through OSS-Fuzz**
1. The project adds fuzz targets and a build script to OSS-Fuzz. OSS-Fuzz rebuilds the project from its latest source with sanitizers.
2. Bots fuzz around the clock with several engines, sharing a corpus. A crash is deduplicated, minimised and bisected to a commit range.
3. A private issue goes to the maintainer with the reproducer and stack trace. The 90-day disclosure clock starts.
4. The maintainer lands a fix. ClusterFuzz re-runs the testcase on new builds, sees it no longer crashes, and marks the issue verified.
5. The issue becomes public after the fix ships or at 90 days, whichever comes first (with a 14-day grace period if a fix is scheduled).

**Animation: OSS-Fuzz trophy counts as published by the project**
1. OSS-Fuzz docs: as of August 2023, over 10,000 vulnerabilities and 36,000 bugs fixed across 1,000 projects.
2. The project README: as of May 2025, over 13,000 vulnerabilities and 50,000 bugs across 1,000 projects. These are the project's own counts of identified and fixed issues.

**Cloudbleed (2017)**, a nickname echoing Heartbleed (Ormandy's report calls it "kinda like heartbleed"), shows that fuzzing infrastructure finds bugs in unexpected ways. On 17 February 2017 Tavis Ormandy of Google Project Zero (Google's vulnerability research team) was working on *corpus distillation*: collecting public web data to build fuzzing corpora. Some of the data made no sense: it contained what looked like uninitialised memory: cookies, keys and other users' requests, read from past the end of a buffer on Cloudflare's reverse proxies. Ormandy reached Cloudflare urgently through Twitter.

Cloudflare's report gives the root cause: generated C code from Ragel (a state-machine compiler) checked for the end of the buffer with `==` instead of `>=`, and a parser bug let the pointer jump past the end. Cloudflare had an initial mitigation in 47 minutes and a global fix in under 7 hours. At peak, about 1 in every 3,300,000 requests could leak memory, and leaked pages had been cached by search engines. Afterwards part of Cloudflare's security team fuzzed the generated parser code to look for similar overruns.

```
/* generated code (from Cloudflare's incident report) */
if ( ++p == pe )        /* end-of-buffer test: equality only */
    goto _test_eof;

/* if a bug moves p two bytes at once, p skips over pe and
   the parser keeps reading memory past the buffer */

/* the defensive form */
if ( ++p >= pe )
    goto _test_eof;
```
*One character of difference. A >= check still catches a pointer that jumped over the end; an == check only catches one that lands exactly on it.*

> **key:** Continuous fuzzing turns fuzzing from an event into a property of the project: every commit is fuzzed, every crash is triaged, and fixed reproducers keep guarding the code. If your project parses untrusted input, it belongs in OSS-Fuzz or in ClusterFuzzLite (a lightweight version of ClusterFuzz that runs fuzzers in your CI pipeline).

**Quiz:** Why does ClusterFuzz bisect each crash to a commit range?
A. To decide the CVE number
B. To tell maintainers which change introduced the bug, which speeds up the fix and shows which releases are affected
C. To make the fuzzer run faster
D. Bisection removes duplicate crashes

*Answer:* B. To tell maintainers which change introduced the bug, which speeds up the fix and shows which releases are affected. Knowing the introducing commit narrows the search for the root cause and answers the first question users ask: which versions are vulnerable?

**Quiz:** How was Cloudbleed actually discovered?
A. A fuzzer crashed Cloudflare's edge servers
B. Cloudflare's monitoring alerted on high memory use
C. A customer reported a wrong page
D. Data gathered for fuzzing corpora contained leaked memory that did not match what Tavis Ormandy expected

*Answer:* D. Data gathered for fuzzing corpora contained leaked memory that did not match what Tavis Ormandy expected. Ormandy's Project Zero report describes a corpus distillation project: public data collected to build fuzzing corpora contained memory leaked from past the end of a buffer. Fuzzing infrastructure found it, but not by crashing anything.

## Lesson 11: Fuzzing beyond C: Go, Rust, Python and property-based testing

Memory-safe languages do not overflow buffers silently, but they still crash, hang, throw unexpected exceptions and compute wrong answers. In those languages the fuzzer's oracle becomes a **panic** (Go and Rust's term for a run-time error that unwinds the program unless caught), an **uncaught exception**, or a property that the code must always satisfy.

**Go** has had fuzzing in its standard toolchain since Go 1.18. A fuzz test is a function `FuzzXxx(f *testing.F)` in a `_test.go` file; `f.Add` supplies seeds and `f.Fuzz` the target. It is coverage-guided on amd64 and arm64. Here is the TLV parser ported to Go, with a different planted bug: the bounds check is missing entirely.

```
// tlv.go (excerpt)
for i := 4; i+2 <= len(b); {
	typ, n := b[i], int(b[i+1])
	i += 2
	v := b[i : i+n] // BUG: no check that i+n <= len(b)
	...
}

// tlv_test.go
func FuzzParse(f *testing.F) {
	f.Add([]byte("TLV1N\x03bob"))            // seed corpus
	f.Add([]byte("TLV1C\x04\x01\x00\x00\x00"))
	f.Fuzz(func(t *testing.T, b []byte) {
		Parse(b) // any panic is a bug; errors are fine
	})
}

$ go test -fuzz=FuzzParse -fuzztime=30s
fuzz: elapsed: 0s, gathering baseline coverage: 2/2 completed, now fuzzing with 18 workers
--- FAIL: FuzzParse (0.13s)
    testing.go:1693: panic: runtime error: slice bounds out of range [:54] with capacity 16
    Failing input written to testdata/fuzz/FuzzParse/0de5af40ef3b102a
$ cat testdata/fuzz/FuzzParse/0de5af40ef3b102a
go test fuzz v1
[]byte("TLV1000")
```
*Real run with Go 1.24. 'TLV1000' means type '0' with length '0', which is byte 48, so the slice asks for bytes up to 54 of a 7-byte input.*

Go writes every failing input into `testdata/fuzz/<FuzzTest>/`, and a plain `go test` (no `-fuzz` flag) runs every file there as an ordinary test. Commit that directory and the crash is a **regression test** forever. On the real run, plain `go test` first failed on `FuzzParse/0de5af40ef3b102a` with the same panic; after adding `if i+n > len(b) { return r, errors.New("value runs past end") }` it passed, and a further 20-second fuzz run did 1.9 million executions without failure.

**Rust** uses [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html), which the Rust Fuzz Book calls the recommended tool: it is not itself a fuzzer but invokes libFuzzer through the `libfuzzer-sys` crate. Targets live in a `fuzz/` directory and run with `cargo fuzz run <target>`; in Rust the typical findings are panics, integer overflow in debug builds, infinite loops and bugs in `unsafe` code.

**Python** has **Atheris**, Google's coverage-guided Python fuzzer based on libFuzzer. It instruments Python bytecode and can also fuzz native C extensions. The harness wraps imports in `atheris.instrument_imports()`, defines `TestOneInput(data)`, and catches only the exceptions the code documents; anything else is reported as a crash.

```
# tlvlib.py
def decode(blob: bytes) -> str:
    if blob[:5] != b"TLV1N":
        raise ValueError("bad magic")
    n = blob[5]                    # BUG: IndexError if blob is exactly 5 bytes
    value = blob[6:6 + n]
    if len(value) != n:
        raise ValueError("truncated")
    return value.decode("utf-8", errors="strict")

# fuzz_tlv.py
import sys, atheris
with atheris.instrument_imports():
    import tlvlib

def TestOneInput(data: bytes):
    try:
        tlvlib.decode(data)
    except (ValueError, UnicodeDecodeError):
        pass                       # documented, expected errors

atheris.Setup(sys.argv, TestOneInput)
atheris.Fuzz()

$ python fuzz_tlv.py -seed=1 -artifact_prefix=py-
#566  NEW  cov: 4 ft: 4 corp: 2/7b ... MS: 4 CopyPart-ChangeByte-ShuffleBytes-CMP- DE: "TLV1N"-
 === Uncaught Python exception: ===
IndexError: index out of range
    n = blob[5]                          # BUG: IndexError if blob is exactly 5 bytes
Test unit written to py-crash-3a804638e24e773722b606da621cf5f6708cd5ed
Base64: VExWMU4=
```
*Real run (Atheris on Python 3.12, trimmed). The crash input is exactly the five bytes TLV1N. An earlier version written with blob.startswith(b"TLV1N") was still unsolved after two minutes; with the slice comparison the log shows the token learned (DE: "TLV1N").*

**Property-based testing** is fuzzing's close cousin. Instead of hunting crashes, you state a *property* that must hold for every input, and a library generates inputs to break it. **Hypothesis**, "the property-based testing library for Python", generates values from *strategies* (`st.text()`, `st.lists(st.integers())` and so on) and, when a test fails, **shrinks** the failing example to a minimal one. A classic property is a round trip: decoding what you encoded gives back the original.

```
from hypothesis import given, strategies as st

def encode(name: str) -> bytes:
    data = name.encode("utf-8")
    return b"TLV1N" + bytes([len(name)]) + data   # BUG: characters, not bytes

def decode(blob: bytes) -> str:
    n = blob[5]
    return blob[6:6 + n].decode("utf-8")

@given(st.text(max_size=16))
def test_round_trip(name):
    assert decode(encode(name)) == name

$ pytest -q test_tlv.py
  | AssertionError: assert '\x80' == '\x800'
  | Failing test case: test_round_trip(name='\x800',)
  | UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc2 in position 0: unexpected end of data
  | Failing test case: test_round_trip(name='\x80',)
FAILED test_tlv.py::test_round_trip - ExceptionGroup: Hypothesis found 2 distinct failures.
```
*Real output (Hypothesis 6.170, trimmed). Both failures shrink to the first character that needs two UTF-8 bytes, U+0080. The fix: write len(data), the byte count, and reject names over 255 bytes.*

**Animation: Hypothesis shrinking: why U+0080 is the minimal failure**
1. ASCII names work: 'ab' is 2 characters and 2 UTF-8 bytes, so the length byte 02 is right and decoding returns 'ab'.
2. U+0080 is 1 character but 2 UTF-8 bytes (c2 80). The length byte says 01, so decode reads only c2: invalid UTF-8.
3. Shrinking tried smaller code points and shorter strings; U+0080 is the smallest character that encodes to 2 bytes, so Hypothesis reports exactly that.
4. Fixed: the length byte is len(data) = 02, both bytes are read, and the round trip holds for every string up to 255 bytes.

> **tip:** Property tests and fuzz targets combine well. Hypothesis has a documented hook (`fuzz_one_input`) for driving a property test from an external fuzzer, and OSS-Fuzz accepts Go, Rust, Python, Java and JavaScript projects as well as C and C++.

**Quiz:** In Go, what turns a fuzzer-found crash into a permanent regression test?
A. You must copy the input into a new unit test by hand
B. Go saves it under testdata/fuzz/<FuzzTest>/, and plain go test runs every file there
C. The crash is uploaded to OSS-Fuzz
D. go vet reruns old crashes

*Answer:* B. Go saves it under testdata/fuzz/<FuzzTest>/, and plain go test runs every file there. The Go docs: by default go test runs every seed corpus entry, including files in testdata/fuzz, as a unit test. Commit the file with the fix and the bug cannot quietly return.

**Quiz:** What is the oracle in the Hypothesis example?
A. The property decode(encode(name)) == name, which must hold for every generated string
B. A crash or hang
C. AddressSanitizer
D. Code coverage

*Answer:* A. The property decode(encode(name)) == name, which must hold for every generated string. Property-based testing finds wrong answers, not just crashes. The round-trip property caught a failure that raises nothing at all: the two-character string U+0080 then "0" decodes back as U+0080 alone, a silently wrong answer. The cause is that the length byte counts characters instead of bytes.

## Lesson 12: Protocol and stateful fuzzing, and the Broadcom Wi-Fi case

Files are easy to fuzz: one input, one run. Network protocols are harder because they are **stateful**: what a server does with a message depends on what came before. An FTP (File Transfer Protocol) server only accepts a file listing after a successful login; a TLS server only processes application data after a handshake. A fuzzer that mutates single messages mostly produces garbage that the server rejects in its first state, and never reaches the code behind the login.

Stateful fuzzers therefore fuzz **sequences**. AFLNet, a research fuzzer by Van-Thuan Pham, Marcel Böhme and Abhik Roychoudhury (ICST 2020), shows the idea. Per its [README](https://github.com/aflnet/aflnet), it is seeded with recorded message exchanges between a real client and the server, replays mutated variations of the sequence, and uses the server's **response codes** as feedback about which state was reached, alongside code coverage. Sequences that reach new states or new code are kept, exactly like AFL keeps files.

**Animation: Why stateful fuzzing mutates late messages (toy FTP-like server)**
1. A recorded session is the seed: login, then a listing. Each response code names the state the server reached.
2. Mutating the first message gets '500' every time: the server stays in its start state, so the code behind login is never fuzzed.
3. Instead, replay the valid prefix unchanged and mutate only the message after it. Now the fuzzed bytes reach the logged-in state's parser.
4. A new response code (or new coverage) marks a new state. That sequence joins the corpus and becomes the prefix for deeper fuzzing.

Generation-based protocol tools take the other route: a model of the protocol's messages and states. Codenomicon's Defensics, which found Heartbleed, is a commercial example. Either way, the hard parts of protocol fuzzing are the same:

- **Speed**: each test needs network round trips and often a fresh server, so thousands per second is good where file fuzzers do hundreds of thousands.
- **State reset**: leftover state from one sequence (an open session, a cache) must not leak into the next, or results do not reproduce.
- **Oracles**: a crashed daemon is obvious, but a firmware chip that silently reboots may not be. Researchers often watch logs, heartbeats or a debug interface.

**Project Zero's Broadcom Wi-Fi research (2017)** shows where protocol bugs hide. Gal Beniamini, a Project Zero researcher, studied the firmware running *inside* Broadcom's Wi-Fi chips, a separate ARM processor that handles much of the Wi-Fi protocol itself so the phone's main processor does not have to. Beniamini extracted the firmware, used symbols from NexMon (a Broadcom firmware research project) and code in Broadcom's open-source SoftMAC driver to understand it, and the BinDiff binary comparison tool to carry symbol names across firmware versions.

Reviewing the code that handles *information elements* (the tagged fields inside Wi-Fi management frames) turned up several vulnerabilities, including simple stack buffer overflows, and two heap overflows in TDLS (Tunneled Direct Link Setup, which lets two devices on one network talk directly), triggerable by any peer on the network with no user action. The firmware's operating system used no stack cookies. All were disclosed to Broadcom, which the post credits as very responsive; the demonstration used a then fully updated Nexus 6P.

> **warn:** The Broadcom case was found by reverse engineering and code review, not fuzzing, and its lesson for fuzzers is about reach: the dangerous code ran only for specific frame types in specific connection states. A stateless fuzzer of single frames would rarely get there.

> **key:** Stateful targets need stateful fuzzing: keep a valid prefix, mutate later messages, use responses or coverage to recognise new states, and reset the target between sequences. Firmware that skips basic mitigations (no stack cookies) makes every such bug worse.

**Quiz:** Why does AFLNet use the server's response codes as feedback, in addition to code coverage?
A. Response codes are faster to compute than coverage
B. They replace the need for seeds
C. They reveal which protocol state the server reached, so sequences reaching new states are kept even when coverage alone is ambiguous
D. They detect memory corruption

*Answer:* C. They reveal which protocol state the server reached, so sequences reaching new states are kept even when coverage alone is ambiguous. Its README describes identifying server states from response codes and steering towards progressive regions of the state space. State feedback complements coverage: the same code can run in different states.

**Quiz:** A fuzzer for a Wi-Fi chip mutates single management frames from a fresh, unassociated state and finds nothing in a week. What is the most likely gap?
A. The firmware has no bugs
B. Wi-Fi cannot be fuzzed
C. The sanitizer is missing
D. The vulnerable handlers run only in later states (associated, TDLS set up), which single frames from the start state never reach

*Answer:* D. The vulnerable handlers run only in later states (associated, TDLS set up), which single frames from the start state never reach. As in the Broadcom research, the interesting parsers sit behind protocol state. Replay a valid setup sequence, then mutate the frames that arrive afterwards.

## Lesson 13: Symbolic and concolic execution: solving for the input

Some checks are nearly impossible to pass by mutation. Consider a parser that reads a 32-bit number `x` from its input and only reaches the bug if `x * 7 + 3 == 0x1A2B3C4D`. Exactly one of the 4,294,967,296 possible values passes. Random mutation hits it about once per four billion tries; comparison tracing does not help much either, because the program compares `x * 7 + 3`, not `x`, with the constant.

**Symbolic execution** attacks this differently. Instead of running the program on a concrete number, it runs it on a *symbol* `x` that stands for every possible value. Each operation builds an expression (`x * 7 + 3`), and at each branch the engine records the condition needed to go each way. The conjunction of conditions along one path is its **path condition**. To get an input for a path, hand its path condition to a solver.

The solver is an **SMT** solver (Satisfiability Modulo Theories: deciding whether a logical formula can be made true, where the formula may use *theories* such as integer arithmetic, arrays or fixed-width bit vectors, not just true and false variables). **Z3**, a theorem prover from Microsoft Research, is a widely used one. Its default input language is SMT-LIB2, the standard format of the [SMT-LIB](https://smt-lib.org/) initiative. Machine integers are modelled as bit vectors, so arithmetic wraps exactly as it does in C.

```
from z3 import BitVec, Solver, ULE, sat

# Path to the bug in C:  uint32_t x = read_u32(input);
#   if (x * 7 + 3 == 0x1A2B3C4D) { if (x < 0x80000000) bug(); }
x = BitVec("x", 32)            # 32-bit machine integer: arithmetic wraps mod 2^32
s = Solver()
s.add(x * 7 + 3 == 0x1A2B3C4D)
s.add(ULE(x, 0x7FFFFFFF))      # unsigned x <= 0x7FFFFFFF, i.e. x < 0x80000000
print(s.check())
if s.check() == sat:
    v = s.model()[x].as_long()
    print(hex(v), (v * 7 + 3) % 2**32 == 0x1A2B3C4D)

# real output (z3-solver 5.4 via pip):
# sat
# 0x4ce19ae6 True
```
*The solver returns sat (satisfiable) and a model: x = 0x4ce19ae6. Because 7 is odd it has an inverse modulo 2 to the 32, so this is the only solution, and it happens to be below 0x80000000.*

**Animation: Symbolic execution forks at each branch and solves each path**
1. The input is a symbol, not a value. Every value of x is still possible.
2. At the first branch the engine forks. Each side carries its own path condition: x*7+3 == C on one side, its negation on the other.
3. The true side forks again. Reaching bug() needs both conditions: x*7+3 == C and x < 0x80000000.
4. The solver turns each path condition into a concrete test input. For the bug path: x = 0x4ce19ae6. Running the real program on it reproduces the bug.

**KLEE**, by Cristian Cadar, Daniel Dunbar and Dawson Engler at Stanford (OSDI 2008), made symbolic execution work on real programs. It runs on LLVM bitcode and models the environment (files, command-line arguments) symbolically. Its results on all 89 stand-alone programs in GNU Coreutils: generated tests averaged over 90 percent line coverage per tool (median over 94 percent), beating the developers' own hand-written test suites. Applied to 452 applications (over 430,000 lines), it found 56 serious bugs, including three in Coreutils that had been missed for over 15 years.

The paper also names the two classic problems. **Path explosion**: the number of paths grows exponentially with the number of branches, and loops make it unbounded. The **environment problem**: real code calls the operating system, the network and libraries whose behaviour must be modelled or executed concretely.

**Concolic execution** (concrete plus symbolic) is the practical compromise. Run the program on a real input, record the symbolic constraints along the path it actually took, then negate one branch condition and ask the solver for an input that goes the other way. Every new input is a real execution, so the environment problem shrinks. Microsoft Research's SAGE (Scalable Automated Guided Execution), which AFL's historical notes list among earlier solver-based work, worked this way.

Modern practice mixes the approaches: a coverage-guided fuzzer explores cheaply, and when it stalls at a hard comparison, a solver crafts the input that gets past it. libFuzzer's comparison tracing (lesson 4) is a lightweight cousin of the same idea.

> **warn:** Symbolic execution is not magic search. It struggles with floating point, cryptographic hashes (a solver cannot invert SHA-256), huge loops and code it cannot see, such as system calls. Use it on the narrow, hard checks a fuzzer cannot pass, not as a replacement for fuzzing.

> **key:** Symbolic execution turns 'find an input that reaches here' into a math problem: collect the path condition, give it to an SMT solver, get a concrete input. Concolic execution keeps one foot in real execution to stay practical.

**Quiz:** A fuzzer stalls at the check `if (crc32(data) == header->crc)`. Why might symbolic execution also struggle here, while a FUZZING_BUILD_MODE build would not?
A. Solving for data that hashes to a given CRC through symbolic expressions of a whole loop is expensive, while the fuzzing build simply skips the check
B. Symbolic execution cannot handle any checksums
C. Fuzzing builds compute CRCs faster
D. SMT solvers do not support integers

*Answer:* A. Solving for data that hashes to a given CRC through symbolic expressions of a whole loop is expensive, while the fuzzing build simply skips the check. CRC32 is linear and solvable in principle, but expressed symbolically over a long buffer it is a heavy constraint. Disabling the check in a fuzzing-only build is far cheaper. For true cryptographic hashes, solving is infeasible.

**Quiz:** What does a path condition contain?
A. The list of functions called on the path
B. The concrete input that reached the path
C. The conjunction of branch conditions that must hold for execution to follow that path
D. The coverage bitmap for the path

*Answer:* C. The conjunction of branch conditions that must hold for execution to follow that path. Each branch adds its condition (or its negation). Any input satisfying all of them follows the path; the solver finds one such input.

## Lesson 14: Variant analysis and patch diffing: one bug, many siblings

A bug is rarely alone. The same programmer, the same API and the same wrong assumption usually appear in more than one place. **Variant analysis** is, in CodeQL's documentation's words, "the process of using a known security vulnerability as a seed to find similar problems in your code". The tiny example: the TLV project also has a profile parser, written by the same developer the same week.

```
struct profile { char city[8]; uint16_t age; };

int parse_profile(const uint8_t *buf, size_t n, struct profile *p) {
    ...
    uint8_t len = buf[i + 1];
    if (i + 2 + len > n) return -1;            /* fits in input... */
    memcpy(p->city, buf + i + 2, len);          /* ...but not checked against 8 */
    ...
}
```
*A sibling of the parse_tlv bug: same assumption, different field. Fixing parse_tlv alone would leave this one live.*

**CodeQL** is "a language and toolchain for code analysis" from GitHub. It first extracts the code into a database (a relational representation of every file), then runs queries written in QL, a declarative language that looks a little like SQL, against it. A variant query describes the *shape* of the bug, not one location. GitHub can then run a query across many repositories at once (*multi-repository variant analysis*).

The sketch below is modelled on the C/C++ query examples in the CodeQL docs (which find, for instance, `sprintf` called with a non-literal format string). It has not been run.

```
/**
 * @name memcpy into a fixed-size field with a variable length
 * @kind problem
 * @id course/memcpy-fixed-field
 */
import cpp

from FunctionCall fc, FieldAccess dst
where fc.getTarget().getQualifiedName() = "memcpy"
  and dst = fc.getArgument(0)
  and dst.getTarget().getType().getUnspecifiedType() instanceof ArrayType
  and not fc.getArgument(2).isConstant()
select fc, "memcpy into fixed-size field " + dst.getTarget().getName() +
  " with a non-constant length: check it is bounded."

```
*Query sketch, not run. As written it would flag both parse_tlv and parse_profile, and also the fixed parse_tlv: deciding whether a length is bounded needs CodeQL's range or guard analysis, so treat results as leads to triage, not verdicts.*

**Animation: Variant analysis: from one fixed bug to its siblings**
1. Start from a bug you fully understand, with its root-cause sentence.
2. Abstract it: which source of data, which operation, which missing check. That is the pattern.
3. Encode the pattern as a query (or a grep, or a review checklist) and run it over the whole codebase.
4. Triage each result like a crash: parse_profile is a real sibling; the fixed parse_tlv is a false positive the query cannot yet tell apart.

**Shellshock (2014)** is the textbook case for variants. Stephane Chazelas, a Unix specialist, discovered that Bash, when importing function definitions from environment variables, kept executing code that trailed the function body (CVE-2014-6271, disclosed on the oss-security mailing list by Florian Weimer on 24 September 2014). The first patch fixed that symptom. Within days Todd Sabin and Florian Weimer independently found a parser array overflow (CVE-2014-7186), Tavis Ormandy found another, and Michał Zalewski set up an AFL job seeded with a rudimentary function definition. Within hours AFL produced CVE-2014-6277 and, a few hours later, CVE-2014-6278, which gave straightforward command execution on systems protected only by the original patch.

The lasting fix was a design change, Florian Weimer's mitigation adopted in Bash 4.3 patch 27: exported functions get a recognisable name prefix, which, in Zalewski's words, shields the parser from untrusted inputs in normal use. The root cause was never one bug; it was *exposing a complex parser to untrusted environment variables*.

**Patch diffing** is variant analysis run backwards from someone else's fix. Compare the vulnerable and fixed versions and ask: what assumption did this patch add, and is it enforced everywhere it is needed? For open source this is a source diff; for closed software it is a binary diff with tools such as [BinDiff](https://github.com/google/bindiff), "an open-source comparison tool for binary files" that matches functions between two builds. Gal Beniamini's Broadcom research (lesson 12) used BinDiff to carry symbol names across firmware versions.

Defenders use patch diffing to check that a vendor's fix is complete, to find whether a vendored or forked copy of the code needs the same fix, and to write detection for the bug. The uncomfortable corollary: a public patch also tells attackers where the bug was, so the time between a patch's release and its installation is exposure.

> **key:** When you fix a bug, write its pattern down and search for it before closing the ticket. Shellshock needed six CVEs because the first fix addressed one symptom of a design problem; variant analysis and fuzzing the patched code found the rest.

**Quiz:** You fixed a missing length check in one message handler. What is the variant-analysis step?
A. Wait for a fuzzer to find other bugs
B. Describe the pattern (input length used without a destination bound) and search every handler for it, then triage the hits
C. Add a CVE number
D. Rewrite the fixed handler in another language

*Answer:* B. Describe the pattern (input length used without a destination bound) and search every handler for it, then triage the hits. Variant analysis uses the understood bug as a seed. The search can be a CodeQL query, a grep or a focused review; the point is to look for the same mistake everywhere.

**Quiz:** Why did fuzzing find new Bash bugs after the first Shellshock patch?
A. The patch introduced them
B. AFL is better than code review at all bugs
C. The bugs were in a different program
D. The first patch only blocked one symptom; the function-import parser, still reachable from untrusted environment variables, had more bugs that AFL's coverage feedback explored

*Answer:* D. The first patch only blocked one symptom; the function-import parser, still reachable from untrusted environment variables, had more bugs that AFL's coverage feedback explored. Zalewski's write-up: AFL derived about 1,000 distinct test cases from one seed function definition and found CVE-2014-6277 and 6278 in the same parser. The robust fix stopped untrusted variables from reaching it.

## Lesson 15: AI-assisted vulnerability discovery: what is verified so far

Large language models (LLMs) now take part in vulnerability research on both sides. This lesson sticks to three documented cases and what each actually showed, because this area moves fast and claims outrun evidence.

**Case 1: Big Sleep and SQLite (2024).** Project Zero built a framework called Naptime for LLM-assisted vulnerability research; it evolved into **Big Sleep**, a collaboration between Project Zero and Google DeepMind. In late 2024 the team reported the agent's first real-world find: an exploitable stack buffer underflow in SQLite. They reported it to the developers in early October, the developers fixed it the same day, and because the bug was not yet in an official release, no SQLite users were affected. The team said they believed it was the first public example of an AI agent finding a previously unknown exploitable memory-safety issue in widely used real-world software.

The method was variant analysis. The agent got a recent SQLite commit (message and diff) and was asked to review the current code for related issues that might not have been fixed. The bug it found: SQLite uses the sentinel value -1 in a field called `iColumn` to mean "the ROWID" (a table's internal row number). The `seriesBestIndex` function in the `generate_series` extension computed an index from that field without handling -1, then wrote into a 7-element stack array `aIdx` at a negative index. A debug `assert` caught it, but release builds compile assertions out. In the team's testing, the write landed below the array on the low 32 bits of a pointer that the next loop iteration used.

And recall lesson 5: OSS-Fuzz's harness did not enable `generate_series`, and 150 CPU-hours of AFL on the right binary still missed it. The team's own conclusion is measured: at present, a target-specific fuzzer would likely be at least as effective, but such an agent might uncover a distinct set of vulnerabilities.

**Animation: The SQLite aIdx underflow, simplified (team's test build)**
1. aIdx[7] holds constraint numbers. In the team's build, the low half of the pConstraint pointer sat just below it. Layout varies by compiler and flags.
2. A normal constraint on the stop column gives iCol = 1, and aIdx[1] is written: in bounds.
3. A constraint on ROWID carries the sentinel -1, so iCol is negative. The debug assert(iCol>=0 && iCol<=2) would stop here; release builds have no assert.
4. aIdx[iCol] = i writes below the array, over the pointer's low bits. The next loop iteration dereferences the corrupted pointer: memory corruption.
5. The fix pattern: handle the -1 sentinel before using the value as an index. SQLite's developers fixed it the same day it was reported, before any release shipped it.

**Case 2: AI-written fuzz harnesses in OSS-Fuzz (2023 to 2024).** Lesson 5 showed that a fuzzer only covers what its harness reaches, and writing harnesses is slow human work. In August 2023 the OSS-Fuzz team announced AI-powered fuzzing: prompt an LLM to draft a fuzz target for an uncovered function and feed compilation errors back until it builds. The pipeline later added running each new target briefly to weed out targets that crash instantly (a bug in the target, not the project) and help with triage. By November 2024 the pipeline had gained coverage in 272 C/C++ projects (up from 160), added over 370,000 lines of new coverage and found 26 new vulnerabilities, including CVE-2024-9143 in OpenSSL. The team says that bug had likely been present for two decades and would not have been found by the existing human-written targets.

Note what the AI did here: it wrote harnesses. The bugs were still found by fuzzing with sanitizers, and every report came with a reproducer.

**Case 3: an AI-built zero-day in the wild (2026).** A **zero-day** is a vulnerability that attackers exploit before the vendor has a fix. In May 2026 GTIG (Google Threat Intelligence Group) reported that, for the first time, it had identified a threat actor using a zero-day exploit it believed was developed with AI: a Python script that bypassed two-factor authentication (2FA) on a popular open-source, web-based system administration tool, given valid credentials. GTIG said the flaw was not memory corruption but a semantic logic error, a hardcoded trust assumption. Its evidence for AI authorship included abundant educational docstrings and a hallucinated CVSS score. GTIG worked with the vendor to disclose the bug and disrupt the planned mass exploitation, and stated that fuzzers and static analysis, built to find crashes and dangerous sinks, are not tuned for this kind of flaw.

> **warn:** LLMs produce confident, plausible text, including wrong code paths, invented functions and fake scores (the attacker's script above even hallucinated a CVSS rating). Never report an AI-suggested bug you have not reproduced yourself with a real input against a real build. The reproducer is the evidence; the explanation is commentary.

> **key:** Verified so far: AI agents can find real bugs by variant analysis (Big Sleep, SQLite), AI-written harnesses extend fuzzing coverage and find real CVEs (OSS-Fuzz, OpenSSL), and attackers have used AI to build an exploit for a logic flaw (GTIG 2026). In every defensive case, a concrete reproducer and a sanitizer or test confirmed the bug.

**Quiz:** In the OSS-Fuzz AI project, what did the language model contribute, and what found the bugs?
A. The model found and verified the bugs directly
B. The model wrote and repaired fuzz targets; coverage-guided fuzzing with sanitizers found the bugs and produced reproducers
C. The model replaced the sanitizers
D. The model chose which projects join OSS-Fuzz

*Answer:* B. The model wrote and repaired fuzz targets; coverage-guided fuzzing with sanitizers found the bugs and produced reproducers. The pipeline generates targets, fixes compile errors, discards instantly crashing targets and then fuzzes. The vulnerabilities, such as CVE-2024-9143, came out of normal fuzzing of the new targets.

**Quiz:** Why did OSS-Fuzz's long-running SQLite fuzzing miss the bug Big Sleep found?
A. The OSS-Fuzz harness was not built with the generate_series extension, and AFL on the right binary did not find it in 150 CPU-hours
B. SQLite has no fuzz targets
C. The bug only occurs on Windows
D. Fuzzers cannot find stack bugs

*Answer:* A. The OSS-Fuzz harness was not built with the generate_series extension, and AFL on the right binary did not find it in 150 CPU-hours. The Big Sleep post: the harness configuration left the extension out, and a dedicated AFL attempt with the needed keywords still failed. Reach and difficulty, not lack of fuzzing, explain the miss.

## Lesson 16: Writing the report and coordinating disclosure

A bug that the maintainers cannot reproduce does not get fixed. The OWASP vulnerability disclosure cheat sheet lists what an initial report should contain: enough detail to understand and reproduce the issue, supporting evidence, a proof of concept if available (for memory bugs, the minimised input and sanitizer output), the impact, and references. Write in clear, simple terms, since the reader may be a developer without a security background, and redact personal data from any evidence.

Here is a report for this course's bug, built from the real artefacts of lessons 4 and 8. The version numbers, commit and dates are illustrative.

```
Title: Heap buffer overflow in parse_tlv() via oversized N record (tlv 1.2.0)

Summary
  parse_tlv() copies an N record's value into the 16-byte rec.name field
  using the record's length byte (0-255) without checking it against the
  field size. A crafted input writes up to 239 bytes past the field.

Affected
  tlv 1.0.0 to 1.2.0 (introduced in commit 3f2a9c1, found by bisection).

Reproduce
  clang -g -fsanitize=address tlv.c repro_main.c -o repro
  ./repro min.bin                        # 29-byte file attached
  ASan: heap-buffer-overflow, WRITE of size 23, parse_tlv tlv.c:16

Root cause
  Line 14 checks that len bytes exist in the input, never that they fit
  in out->name (16 bytes).

Impact
  Memory corruption of adjacent heap data in any program that parses
  untrusted TLV files. Exploitability not assessed.

Suggested fix (patch attached)
  Reject records with len > sizeof out->name; regression test attached.

Disclosure
  Reported privately on 2026-11-13. I plan to publish details 90 days
  after this report, or earlier if we agree on a date once a fixed
  release has shipped and users have had time to update.
```
*A good report is short, reproducible and modest: it states what was shown (a write past the buffer) and does not claim more than that (exploitability was not assessed).*

**Where to send it.** Look for the project's security policy, a security advisory form, or a `security.txt` file. RFC 9116 (Request for Comments 9116, April 2022) defines `security.txt`: a text file at `/.well-known/security.txt` whose required `Contact` field says how to report vulnerabilities and whose required `Expires` field marks when the information goes stale. For open-source code, use the project's private reporting channel, never a public issue.

**Identifiers and severity.** A **CVE** (Common Vulnerabilities and Exposures) ID such as CVE-2014-0160 is the shared name for one vulnerability. IDs are assigned by **CNAs** (CVE Numbering Authorities), organisations authorised by the CVE Program, which the MITRE Corporation (a US non-profit) has run. Heartbleed shows why one shared name matters: Codenomicon's duplicate ID for the same bug had to be retired. **CVSS** (Common Vulnerability Scoring System), maintained by FIRST (the Forum of Incident Response and Security Teams), rates severity (not risk) from 0 to 10; version 4.0 scores Base, Threat and Environmental metrics, and a fourth, Supplemental group adds context without changing the score.

**Timelines.** Coordinated disclosure needs a deadline, or fixes wait forever. Project Zero's current policy is "Full 90": the vendor has 90 days after notification to ship a patch, and details are published on day 90 *regardless of when the patch shipped*. Its examples: patch on day 47, details on day 90; no patch, details on day 90. If a bug is being exploited in the wild, details come out after 7 days. The policy page announces a move to 60 days on 2 February 2027 and 30 days on 3 January 2028, and records that exceptions were granted five times in 12 years. OSS-Fuzz opens reports after 90 days or when the fix is released, whichever is earlier, with a 14-day grace period if a fix is scheduled.

An **embargo** is an agreed period during which a fix is shared privately with those who must ship it before the public announcement. The Openwall `distros` lists, through which Linux and other operating system distributions coordinate, accept a maximum embargo of 14 days and prefer under 7.

**Animation: Coordinated disclosure under a 90-day policy (Project Zero example)**
1. Day 0: a private report with reproducer, root cause and suggested fix. The 90-day clock starts.
2. The vendor triages, reserves a CVE through a CNA, develops and tests the fix. The researcher answers questions and checks the patch.
3. Days 40 to 47: distributions get the fix under embargo, within the distros list's 14-day maximum, so packages are ready on release day.
4. Day 47: patch and advisory with the CVE ID ship. Users can update. Under Full 90 the technical details still wait.
5. Day 90: the full write-up is published, giving users about six weeks to patch first. Had attackers exploited it in the wild, details would come at day 7.

**The defender's side.** If you maintain software, make reporting easy and safe: publish a `security.txt` or security policy with a monitored contact, state your scope and safe-harbour terms if you run a bounty, acknowledge reports quickly, and keep the reporter informed. When the fix ships, credit the reporter, publish an advisory with affected and fixed versions, and add the reproducer to your tests and fuzzing corpus. OWASP's cheat sheet also covers when a researcher gives up on an unresponsive vendor: options range from publishing anyway to reporting to a regulator to simply moving on.

> **warn:** Publishing a working exploit is a separate, debated decision (OWASP notes both sides). It is rarely needed to get a memory-safety bug fixed: the sanitizer report and minimised input are proof. This course's path ends at the fix and the advisory.

> **key:** Report privately with a minimised reproducer, the sanitizer output, a one-sentence root cause and a suggested fix; agree a disclosure date; publish an advisory with versions and credit once users can patch.

**Practice legally, on code you control:**

- Google's [libFuzzer tutorial](https://github.com/google/fuzzing/blob/master/tutorial/libFuzzerTutorial.md) walks through harnesses, dictionaries and a Heartbleed exercise.
- [Fuzzing101](https://github.com/antonio-morales/Fuzzing101), a GitHub Security Lab initiative by Antonio Morales, is ten exercises that rediscover real CVEs in old versions of real software, mostly with AFL++.
- [pwn.college](https://pwn.college/) from Arizona State University covers program analysis and memory errors in a legal lab environment.
- When you are ready, integrate a project you contribute to with [OSS-Fuzz](https://google.github.io/oss-fuzz/getting-started/new-project-guide/) and keep its fuzzers healthy.

**Quiz:** Under Project Zero's Full 90 policy, a vendor ships a patch on day 47. When are the technical details published?
A. Day 47, with the patch
B. Day 77, 30 days after the patch
C. Day 90
D. Never, once a patch exists

*Answer:* C. Day 90. Full X means details are published on day X regardless of when the patch shipped, unless the vendor asks for earlier release. Day 47 to day 90 is the window for users to update.

**Quiz:** Which item does NOT belong in a first private report of a memory-safety bug?
A. The minimised reproducer and sanitizer output
B. The affected versions and a root-cause sentence
C. A suggested fix or pointer to guidance
D. A demand for payment before you share details

*Answer:* D. A demand for payment before you share details. OWASP warns that demanding payment as a condition of reporting can be extortion. Rewards belong in an established bug bounty programme with published terms.

## Sources

- [Barton Miller: foreword on the origins of fuzz testing (1988 project)](https://pages.cs.wisc.edu/~bart/fuzz/Foreword1.html)
- [Michal Zalewski: AFL technical whitepaper](https://lcamtuf.coredump.cx/afl/technical_details.txt)
- [LLVM: libFuzzer documentation](https://llvm.org/docs/LibFuzzer.html)
- [Google fuzzing docs: splitting inputs and FuzzedDataProvider](https://github.com/google/fuzzing/blob/master/docs/split-inputs.md)
- [Clang: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [Klees, Ruef, Cooper, Wei, Hicks: Evaluating Fuzz Testing (CCS 2018)](https://arxiv.org/abs/1808.09700)
- [OSS-Fuzz documentation](https://google.github.io/oss-fuzz/)
- [OSS-Fuzz repository README (trophy counts)](https://github.com/google/oss-fuzz)
- [ClusterFuzz documentation](https://google.github.io/clusterfuzz/)
- [Go: native fuzzing](https://go.dev/doc/security/fuzz/)
- [Atheris: coverage-guided Python fuzzer](https://github.com/google/atheris)
- [Hypothesis documentation](https://hypothesis.readthedocs.io/en/latest/)
- [Cadar, Dunbar, Engler: KLEE (OSDI 2008)](https://www.usenix.org/legacy/event/osdi08/tech/full_papers/cadar/cadar.pdf)
- [CodeQL: about CodeQL and variant analysis](https://codeql.github.com/docs/codeql-overview/about-codeql/)
- [Codenomicon: The Heartbleed Bug](https://heartbleed.com/)
- [Cloudflare: incident report on the parser memory leak (Cloudbleed)](https://blog.cloudflare.com/incident-report-on-memory-leak-caused-by-cloudflare-parser-bug/)
- [Project Zero issue 1139: Cloudflare reverse proxies dumping memory (archived)](https://web.archive.org/web/20171229134816/https://bugs.chromium.org/p/project-zero/issues/detail?id=1139)
- [Zalewski: Bash bug, the other two RCEs (CVE-2014-6277 and 6278)](https://lcamtuf.blogspot.com/2014/10/bash-bug-how-we-finally-cracked.html)
- [Project Zero: Over The Air, exploiting Broadcom's Wi-Fi stack (part 1)](https://googleprojectzero.blogspot.com/2017/04/over-air-exploiting-broadcoms-wi-fi_4.html)
- [Project Zero: From Naptime to Big Sleep](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html)
- [Google Security Blog: Leveling up fuzzing with AI](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html)
- [GTIG: Adversaries leverage AI for vulnerability exploitation (2026)](https://cloud.google.com/blog/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access)
- [Project Zero: vulnerability disclosure policy](https://projectzero.google/vulnerability-disclosure-policy.html)
- [OWASP: Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
