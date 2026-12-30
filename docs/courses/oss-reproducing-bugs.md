# Reproducing bugs: minimal repros, delta debugging and git bisect

Turn a bug into something a maintainer can run: a minimal repro proven in a clean environment, crash signatures, delta debugging, git bisect, flaky failures, and an issue with a regression test.

Open source · Core · 8 lessons · about 115 minutes · https://devdump.katkode.com/courses/oss-reproducing-bugs

Why it matters: Reproducing a bug means building the code and tracing where it fails.

Prerequisites: [Building large projects from source (CMake, CUDA builds)](https://devdump.katkode.com/courses/oss-building-from-source.md), [Reading a large codebase: search, trace and dig through history](https://devdump.katkode.com/courses/oss-reading-codebases.md)

## What you will learn

- Explain what makes an example minimal, complete and reproducible, and why maintainers need it
- Prove a repro in a fresh environment and halve package differences to find the version that matters
- Shrink a failing program by hand and with ddmin while preserving the exact failure
- Capture a signature for crashes with no traceback using faulthandler, sanitizers and CUDA_LAUNCH_BLOCKING
- Use git bisect run with correct exit codes and estimate its cost as log2 N tests times build time
- Compute how many runs a flaky repro needs and make a rare failure frequent
- Chain the tools into a filed issue with a first bad commit and a strict xfail regression test

## Lesson 1: What a maintainer needs: a failure they can run themselves

A bug report asks a stranger to spend their free time on your problem. The maintainer cannot fix what they cannot see, so the first job of a report is to let them **make the failure happen on their own machine**. Simon Tatham puts it as "show me how to show myself": give the exact commands, the exact input, and the exact output, so the programmer can run their own copy and watch it fail.

A report that only says *it crashes on my data* starts a slow loop. The maintainer asks for the version, then the code, then the data, then the full error. Each round trip can take days, and often ends with **works for me**: their run succeeds because something about your setup (a library version, an input file, an environment variable) never made it into the report.

**Animation: Two ways a bug report can go**
1. A vague report. The maintainer cannot run anything yet, so the first reply is a question, not a diagnosis.
2. Each answer is partial. A link to a whole project and a private data file is too much to run, and the error text is still missing.
3. The maintainer runs a guess at the setup and it passes. Without the missing difference, the thread stalls. This is the outcome a minimal reproducible example prevents.
4. Same bug, reported with a minimal reproducible example: a short self-contained script, the full error, expected vs actual, and versions. One message is enough to reproduce it.
5. Once the maintainer can see the failure, the script often becomes a regression test that ships with the fix: a test kept in the project so this bug cannot quietly come back.

Stack Overflow's help page names this artifact a **minimal, reproducible example** (MRE for short). You will also see older or community names for the same thing: MCVE (minimal, complete, and verifiable example, Stack Overflow's earlier name), MWE (minimal working, or workable, example) and reprex (short for reproducible example, common in the R community). It must be:

1. **Minimal**: as little code as possible that still produces the *same* problem.
2. **Complete**: everything someone else needs is in the report itself, as text, not as screenshots or links to a private repo.
3. **Reproducible**: you ran the final version yourself and saw it fail.

> **key:** A bug report's first job is to let the maintainer make the failure happen themselves. Everything else in the report (description, guesses about the cause) comes second.

Large projects encode this in their issue templates. PyTorch's bug template asks you to search existing and past issues first, and to check whether the bug still reproduces on the latest **nightly build**. A nightly build is one the project makes automatically every day from its newest code, so it may already contain a fix. The template then asks for a succinct, fully self-contained snippet that does not rely on downloaded artifacts, and the full **traceback**: the error printout Python gives, listing each function call that led to the failure and ending with the error message. Finally it asks you to describe what you observed instead of what you expected, and to paste the output of the project's `collect_env.py` script, which prints the versions of PyTorch, Python, the operating system and related libraries on your machine.

```
# All necessary imports at the beginning
import statistics

# Smallest program that still fails
data = [4, 8, 15]
statistics.mean(data[5:])

# Observed:
# statistics.StatisticsError: mean requires at least one data point
# Expected: (describe what you thought should happen)
# Environment: Python version, OS, library versions
```
*The shape of a good repro: imports, the minimal failing lines, the exact error text, the expectation, and the environment. The error shown is the real message Python's statistics module raises for empty input.*

**Expected vs actual** matters more than it looks. Tatham notes that a maintainer who runs your steps and sees no crash may be looking at the same output as you, but believe it is correct. Saying what you expected lets them tell a bug from a misunderstanding of the documented behavior.

> **warn:** A screenshot of a traceback is not complete. The maintainer cannot search it, copy the line numbers, or paste it into a test. Stack Overflow's guide says plainly: do not use images of code; paste text.

**Quiz:** A maintainer replies "works for me" to your report. Which addition is most likely to turn it into a reproduction?
A. The exact versions of the library, Python and OS you ran, plus the input that triggered it as text
B. A link to your full private application repository
C. A screenshot of the stack trace with the failing line circled
D. A longer description of how important the bug is to your team

*Answer:* A. The exact versions of the library, Python and OS you ran, plus the input that triggered it as text. "Works for me" usually means your environment or input differs from theirs in a way the report did not capture. Exact versions and the triggering input close that gap. A screenshot is not searchable, a private repo is not runnable by them, and urgency does not help them see the bug.

**Quiz:** Which of these is the strongest version of the *Reproducible* property?
A. You copied the failing lines out of your app into the report
B. You described the steps carefully from memory
C. You ran the exact snippet in the report in a fresh environment and saw the same error

*Answer:* C. You ran the exact snippet in the report in a fresh environment and saw the same error. Reproducible means tested. Copying lines out of a larger program often drops something they depended on, and memory is unreliable. Stack Overflow's guide suggests transporting the example to a fresh environment to confirm it still fails, because you may have accidentally fixed or changed the bug while trimming. Lesson 2 shows how to build that fresh environment.

## Lesson 2: Prove it in a clean room: fresh environments and pinned versions

A four-line script prints `300` on your laptop and `44` on the maintainer's. Same code, same Python. The difference is somewhere in the two environments, and until you know where, your report is not *Reproducible* for anyone but you.

The fix is to rerun the repro in a **clean room**: a brand-new environment that contains only what the report names. If it still fails there, every version that matters is the short list you installed. If it stops failing, the cause is something extra in your usual environment, and you can search for it.

The cheapest clean room for Python is a **virtual environment**: a directory with its own `site-packages` folder (where installed packages live) and a link to a Python interpreter. The venv documentation says a new one is by default isolated from the packages installed in the base Python, so only what you install into it is importable. Create one with the standard library's `python -m venv`, or with **uv** (a fast package installer whose `uv venv` makes the same kind of directory, `.venv` by default).

```
cat repro.py
# import numpy as np
# print("numpy", np.__version__)
# pixel = np.uint8(200)
# print(pixel + 100)

python3.12 -m venv envA && envA/bin/pip install numpy==1.26.4
uv venv -p python3.12 envB && VIRTUAL_ENV=envB uv pip install numpy==2.2.6

envA/bin/python repro.py
# numpy 1.26.4
# 300
envB/bin/python repro.py
# numpy 2.2.6
# repro.py:4: RuntimeWarning: overflow encountered in scalar add
#   print(pixel + 100)
# 44
```
*Real output, Python 3.12. Two fresh environments that differ only in the numpy pin. Setting VIRTUAL_ENV tells uv which environment to install into.*

Here the pins alone explain the difference. NumPy 2.0 adopted **NEP 50**, a change to type promotion (the rule for which type the result of mixed-type arithmetic gets). NEP 50's table lists the same case with other values: `uint8(100) + 200` used to give `int64(300)` and now gives `uint8(44)` with a RuntimeWarning, because the result stays an 8-bit unsigned integer and wraps around past 255 (300 minus 256 is 44).

So the clean room did more than reproduce the bug: it showed this is documented behavior of the new release, and the right report (if any) is to your own code or to a library that still assumes the old rule.

Often you do not know which pin matters. Your project environment may hold dozens of packages, and the clean one only a few. **pip freeze** prints every installed package in requirements format (`name==version`, one per line; by default it leaves out bootstrap tools such as pip itself), so freezing both environments and diffing the two files lists every candidate difference.

```
envA/bin/pip freeze > freezeA.txt
VIRTUAL_ENV=envB uv pip freeze > freezeB.txt
diff freezeA.txt freezeB.txt
# 4,6c4,6
# < numpy==1.26.4
# < packaging==23.2
# < pandas==2.2.3
# ---
# > numpy==2.2.6
# > packaging==26.4
# > pandas==3.1.1
# 8,10c8,9
# < pytz==2026.6
# < requests==2.31.0
# < tqdm==4.66.1
# ---
# > requests==2.34.2
# > tqdm==4.70.1
# 12c11
# < urllib3==2.0.7
# ---
# > urllib3==2.8.0
```
*Real output after adding pandas, requests, packaging and tqdm to both environments. Seven of the twelve packages differ; pytz exists only in env A.*

**Animation: Halving the package differences between two environments**
1. The seven packages whose versions differ between the old env A (prints 300) and the fresh env B (prints 44), from diffing pip freeze. Abbreviated: pkging is packaging, reqsts requests, urllb3 urllib3.
2. Trial 1: the test env takes env A's versions for the first half (numpy, packaging, pandas, pytz) and keeps env B's for the rest. It prints 300, so the cause is in that half.
3. Trial 2: only numpy and packaging take env A's versions. Still 300: the cause is one of those two.
4. Trial 3: only numpy is old. It prints 300. Three trials for seven differences, the same halving git bisect uses (lesson 6).
5. Check from the other side: only packaging old prints 44, the failure. The report can now name the exact pair: fails with numpy 2.2.6, passes with numpy 1.26.4.

Each trial in the figure is a fresh environment built from env B's freeze file with some lines swapped for env A's, installed with `uv pip install --no-deps -r req.txt`, then one run of the repro. `--no-deps` installs only the packages listed, ignoring their declared dependencies, so nothing else changes and the trial is a controlled experiment. With $D$ differences, halving needs about $\lceil \log_2 D \rceil$ trials if a single package is the cause (3 for 7 here); if two packages only fail together, a half can pass on its own and you must test combinations, exactly the case ddmin handles in lesson 5.

> **warn:** `--no-deps` can build combinations the packages never declared support for. If a trial fails with something new, such as an ImportError, that is not your bug: treat it as neither PASS nor FAIL (lesson 5 calls this UNRESOLVED), and try a different split rather than counting it as PASS or FAIL.

Two more clean rooms belong in the report. **The latest release and the nightly**: PyTorch's template asks you to check the nightly build, and its install page gives the command, for example `pip3 install --pre torch --index-url https://download.pytorch.org/whl/nightly/cpu`. If the nightly passes, the bug is probably fixed already; say so instead of filing. **A container** removes even the operating system's libraries from the question (not the host kernel or GPU driver, which containers share): an official image such as `python:3.12-slim` from [Docker Hub](https://hub.docker.com/_/python) gives everyone the same base system. `docker run --rm` deletes the container when it exits, so each run starts clean.

```
docker run --rm -it -v "$PWD":/work -w /work python:3.12-slim \
  sh -c "pip install numpy==2.2.6 && python repro.py"
```
*Mount the folder holding repro.py and run it on a stock base image. Anyone with Docker gets the same system libraries you did.*

> **key:** A repro is proven when it fails in an environment built only from what the report lists. If it passes there, diff the two environments and halve the differences until one version pair explains the failure.

**Quiz:** Your repro fails in your project environment but passes in a fresh venv with the same library version. What is the most useful next step?
A. Report it anyway; the maintainer can figure out which part of your environment matters
B. Delete the project environment and move on, since the bug is gone
C. Diff pip freeze of the two environments and halve the differing packages until one version change flips the result
D. Upgrade every package in the project environment to the latest version

*Answer:* C. Diff pip freeze of the two environments and halve the differing packages until one version change flips the result. The fresh venv proves the cause is an extra or different package in your project environment. Diffing the freeze files lists the candidates, and halving them finds the one that matters in about log2 D trials. Upgrading everything may hide the bug without telling you why, and an unexplained report leaves the search to the maintainer.

**Predict:** Two environments differ in 30 packages, and exactly one of them causes the failure. Each trial environment takes about a minute to build and test. Roughly how long does halving take?

*Answer:* **About 5 minutes.** Each trial halves the suspects: 30, 15, 8, 4, 2, 1, so $\lceil \log_2 30 \rceil = 5$ trials. Testing packages one at a time could take up to 30. The halving argument is the same one lesson 6 makes for commits.

## Lesson 3: Shrinking a failing program by hand

You have a failing program, maybe hundreds of lines plus a data file. Stack Overflow's guide offers two ways to make it minimal:

- **Restart from scratch**: write a new program with only what you think is needed to see the problem.
- **Divide and conquer**: if you are not sure where the problem is, remove code a bit at a time until the problem disappears, then put the last piece back.

Restarting is fast when you already suspect the cause. Divide and conquer works even when you have no idea, because the program itself tells you what matters.

**Animation: The divide-and-conquer shrinking loop**
1. Start by writing down the exact failure: the exception type and message. This is the property every smaller version must keep.
2. Remove a chunk (a function, a loop, half the data rows) and rerun. Each attempt is one experiment with a yes or no answer.
3. Still the same error: the removed code was irrelevant. Keep the smaller program and try cutting again.
4. The program passes, or fails with a different error such as a NameError: the cut removed something needed. Restore it and try a different chunk.
5. When no single remaining piece can be removed without losing the failure, you have a minimal repro. Lesson 5 shows how to make a script do this loop for you.

> **warn:** "Same problem" means the *same* failure, not just any failure. If removing a line turns a `StatisticsError` into a `NameError`, you did not shrink the bug; you created a new one. Compare the exception type and message every time, not just whether something crashed. A crash with no message (a segfault, an abort) has a different signature, covered in lesson 4.

**Shrink the data too.** Matthew Rocklin's guide to minimal bug reports advises against attaching your data file: a maintainer is far less likely to download and unzip something in their free time. First try a few inline rows. Better still, try artificial or random data, because your real columns carry details whose relevance the maintainer cannot judge.

While shrinking you usually learn what the bug actually depends on. In Rocklin's pandas example, the failure needed the dates to be *out of order*, and the minimal example only had three rows with one swapped pair. Writing that observation in the report ("the order of dates is critical") saves the maintainer the same discovery.

**Predict:** You shrink a 300-line script by deleting the whole data-loading function and replacing it with three hard-coded rows. The script now raises a `KeyError` instead of the original `ValueError`. What should you do?

*Answer:* Undo the replacement or fix the rows until you get the original `ValueError` back. A `KeyError` means your artificial rows lack a column the code reads, so you tested a different bug. Add the missing column (with dummy values) and rerun. Only accept a cut when the exception type and message match the original.

> **tip:** Rocklin estimates that building a minimal example often takes 10 to 30 minutes even for a simple problem. That time is well spent: you are the person best placed to remove the parts that are specific to your application.

> **key:** Every cut is an experiment: remove, rerun, compare to the original failure. Keep cuts that preserve the exact error; undo the rest.

**Quiz:** You remove a block of logging setup and the program no longer fails at all. What does this tell you?
A. The logging setup is part of what triggers the bug, so it must stay in the repro (perhaps in a smaller form)
B. Nothing; flaky programs sometimes pass, so delete the block anyway
C. The bug was in your logging code, so it is not worth reporting

*Answer:* A. The logging setup is part of what triggers the bug, so it must stay in the repro (perhaps in a smaller form). If the failure disappears when a piece is removed, that piece is needed to trigger it. Put it back and try to shrink it rather than delete it. It does not prove the bug is in your code. If you suspect flakiness, rerun several times before concluding anything (lesson 7).

**Quiz:** Which repro is most likely to get a fast response on a library's issue tracker?
A. Your entire notebook exported as a file
B. A screenshot of a notebook cell and its error output
C. A link to a 2 GB dataset plus the 40-line script that loads it
D. A 3-row DataFrame built inline, the 6 lines that fail, and the full traceback

*Answer:* D. A 3-row DataFrame built inline, the 6 lines that fail, and the full traceback. Inline, artificial data plus a few failing lines and the full text traceback is copy-paste runnable. Downloads, screenshots and whole notebooks all push work onto the maintainer.

## Lesson 4: No traceback: segfaults, sanitizers and asynchronous CUDA errors

Lesson 3 said a smaller repro must keep the *same* exception type and message. Some failures have neither. Run this script and the terminal shows nothing at all; the only evidence is the **exit status**, the small number a process hands back when it ends, which the shell stores and `echo` can print right after the run.

```
cat crash.py
# import ctypes
#
# def fill_header(addr):
#     ctypes.memset(addr, 0, 16)   # stands in for a buggy C extension
#
# def load(path):
#     fill_header(0)               # a NULL pointer reaches native code
#
# load("model.bin")

python3.12 crash.py; echo "exit=$?"
# exit=139

python3.12 -c "import subprocess; print(subprocess.run(['python3.12', 'crash.py']).returncode)"
# -11
```
*Real output. ctypes.memset writes to address 0, so the process is killed by signal 11 before Python can print a traceback.*

Native code (C, C++, CUDA) that touches memory it does not own is stopped by the operating system with a **signal**, here SIGSEGV (signal 11, segmentation fault). A process killed by signal N gets no chance to print a Python error. [POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html) requires the shell to report a command killed by a signal with a status above 128, and common shells use 128 + N: 139 for SIGSEGV, 134 for SIGABRT (signal 6, sent by `abort()`). Python's [subprocess](https://docs.python.org/3/library/subprocess.html) docs report the same death as the negative number -11.

For a crash, the **failure signature** you preserve while shrinking is therefore the signal plus where it happened: the innermost frames of the stack. Getting those frames is the first job.

For the Python part of the stack, use the standard library's **faulthandler**. Enable it with `python -X faulthandler`, the `PYTHONFAULTHANDLER` environment variable, or `faulthandler.enable()` at the top of the script. Its docs say it installs handlers for SIGSEGV, SIGFPE, SIGABRT, SIGBUS and SIGILL and dumps the Python traceback when one arrives. Because it runs inside a crashing process the dump is minimal: file name, function name and line number only, most recent call first.

```
python3.12 -X faulthandler crash.py; echo "exit=$?"
# Fatal Python error: Segmentation fault
#
# Current thread 0x00000001fc78e1c0 (most recent call first):
#   File ".../crash.py", line 4 in fill_header
#   File ".../crash.py", line 7 in load
#   File ".../crash.py", line 9 in <module>
# exit=139
```
*Real output, paths shortened. The top frame's function, fill_header, plus exit status 139 is the signature to keep while shrinking; match the function, not line 4, because lines move as you cut.*

For the native frames below Python you need a debugger, as in the reading-codebases course. With gdb the pattern is `gdb --args python3 repro.py`, then `run`, then `bt` when it stops. A **backtrace** prints one line per frame starting from frame zero, the innermost function that was running, followed by its caller. On Linux a crash can also leave a **core file**, a snapshot of the process memory that a debugger can open later; [core(5)](https://man7.org/linux/man-pages/man5/core.5.html) explains when one is written (the `ulimit -c` size limit, and `/proc/sys/kernel/core_pattern`, which on systems using systemd may pipe it to systemd-coredump). On macOS the same steps use lldb: `lldb -- python3 repro.py`, then `run`, then `bt`. Paste the top frames of the backtrace into the report as text.

**Predict:** Your bisect test is simply `git bisect run python3 app.py`, and at bad commits app.py segfaults. `git bisect run` (taught in lesson 6) runs your command at each commit it checks and treats exit 0 as good, 1 to 127 as bad (125 as skip) and anything else as an error. What does git do at the first bad commit it tests?

*Answer:* **It aborts the whole bisect.** Real output from a throwaway repo (interpreter path shortened):

```
error:  'python3.12' 'app.py' died of signal 11
error: bisect run failed: exit code 139 from ''python3.12' 'app.py'' is < 0 or >= 128
```

Lesson 6's rule is that only 0 (good), 1 to 127 (bad, except 125) and 125 (skip) mean something to `git bisect run`. A crash's 128 + N status is outside that range, so wrap the command in a script that turns the crash into exit 1.

```
#!/bin/sh
# test_crash.sh: map a crash to codes git bisect understands
python3 -X faulthandler app.py
status=$?
if [ "$status" -eq 0 ]; then exit 0; fi     # ran cleanly: good
if [ "$status" -eq 139 ]; then exit 1; fi   # 128 + 11 = SIGSEGV: the bug, bad
exit 125                                    # some other failure: skip

# git bisect run ./test_crash.sh
# ...
# 382fe5d9d3aca8dc85a75bc4b76ee7943048785b is the first bad commit
# bisect found first bad commit
```
*Run on an 8-commit throwaway repo where commit c5 introduced the segfault: the wrapped script finds c5. Match the exact signal, not just any non-zero status.*

A worse case is memory corruption that does *not* crash. The C function below has an off-by-one loop: it reads one int past the end of `x` and writes one past the end of `out`. Built normally it printed the right answer and exited 0, so there was nothing to report and nothing to bisect. **AddressSanitizer** (ASan), which the C prerequisite course introduced, fixes that. Its docs describe it as a compiler instrumentation module plus a run-time library that detects out-of-bounds accesses to heap, stack and globals, use-after-free, and double free, with a typical slowdown of 2x. Compile and link with `-fsanitize=address`; the docs suggest `-O1` or higher for speed and `-fno-omit-frame-pointer` for better stack traces.

```
/* prefix.c: out[i] = x[0] + ... + x[i] */
void prefix_sum(const int *x, int *out, int n) {
    int acc = 0;
    for (int i = 0; i <= n; i++) {   /* bug: should be i < n */
        acc += x[i];
        out[i] = acc;
    }
}   /* main() mallocs x and out with 8 ints each and prints out[7] */

$ cc -O1 -g prefix.c -o plain && ./plain; echo "exit=$?"
last = 36
exit=0
$ cc -O1 -g -fsanitize=address -fno-omit-frame-pointer prefix.c -o asan && ./asan
==13660==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x603000001cb0 ...
READ of size 4 at 0x603000001cb0 thread T0
    #0 0x000104d18a0c in prefix_sum prefix.c:8
    #1 0x000104d18a0c in main prefix.c:18
0x603000001cb0 is located 0 bytes after 32-byte region [0x603000001c90,0x603000001cb0)
SUMMARY: AddressSanitizer: heap-buffer-overflow prefix.c:8 in prefix_sum
==13660==ABORTING
```
*Real output with Apple clang (report and file trimmed: in the full prefix.c, line 8 is acc += x[i] and line 18 is the call in main). The plain build hides the bug; the ASan build names the kind of error, the exact line and the allocation it overran.*

**Animation: An off-by-one read, without and with AddressSanitizer**
1. malloc gave x 32 bytes: 8 ints at indices 0 to 7. Index 8 and beyond belong to something else. The loop runs i from 0 to n inclusive, one step too far.
2. i = 7 is the last legal element. A correct loop (i < n) would stop here.
3. Plain build: i = 8 reads whatever bytes follow the buffer and writes out[8] past its end. Nothing checks. It printed last = 36 (correct) and exited 0.
4. ASan build: the bytes after each allocation are a poisoned redzone (shown as rz). The first touch stops the program: heap-buffer-overflow, READ of size 4, 0 bytes after a 32-byte region, prefix.c:8.

ASan's report is a perfect failure signature: grep for `heap-buffer-overflow` and the function, `in prefix_sum`, in an interestingness or bisect script. Do not match the line number: `prefix.c:8` moves as soon as a reducer deletes a line above it or a commit edits the file. Its exit status needs care. The sanitizer flags reference gives `exitcode` a default of 1 and says `abort_on_error` defaults to false except on Darwin (macOS), where it is true (the sanitizer source also sets it on other Apple platforms and Android). That is why the macOS run above ended with ABORTING and status 134; with `ASAN_OPTIONS=abort_on_error=0` the same binary exited 1. Map both explicitly in a bisect script.

Two siblings use the same flag style: [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) (`-fsanitize=undefined`) reports problems such as signed integer overflow as `runtime error:` lines, and **ThreadSanitizer** (`-fsanitize=thread`) reports data races; the separate course on concurrency testing covers TSan in depth (not a prerequisite; nothing here depends on it).

```
# a CMake project built with ASan in its own build directory
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_C_FLAGS="-fsanitize=address -fno-omit-frame-pointer" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address" \
  -DCMAKE_SHARED_LINKER_FLAGS="-fsanitize=address"
cmake --build build-asan
```
*CMAKE_C_FLAGS and CMAKE_CXX_FLAGS hold extra compiler flags and are set at configure time, like CMAKE_BUILD_TYPE in the building-from-source course. A separate build directory keeps the sanitized build apart from your normal one.*

> **warn:** A sanitized C extension loaded into an ordinary Python does not just work. On macOS, loading an ASan-built shared library through ctypes stopped with `Interceptors are not working. This may be because AddressSanitizer is loaded too late (e.g. via dlopen)`. The [sanitizers wiki](https://github.com/google/sanitizers/wiki/AddressSanitizerAsDso) describes preloading the matching ASan runtime with LD_PRELOAD on Linux (DYLD_INSERT_LIBRARIES on macOS).

GPU code adds a twist in time rather than in memory. PyTorch's CUDA notes explain that GPU operations are asynchronous by default: a call enqueues work and returns before it runs. An error inside a kernel is therefore reported later, at whichever call next waits for the GPU, and the notes say the stack trace then does not show where the failing operation was requested. Setting the environment variable `CUDA_LAUNCH_BLOCKING=1` forces synchronous execution so the error appears at the right line. For out-of-bounds accesses inside a kernel, NVIDIA's compute-sanitizer plays the role ASan plays on the CPU; the separate GPU programming model course shows it (not a prerequisite).

**Animation: Why a CUDA error points at the wrong line**
1. By default GPU work is asynchronous: each call only enqueues a kernel and returns at once. Kernel A has the bug (say, an out-of-range index), but Python has already moved on.
2. Later a call needs a result on the CPU, such as loss.item(), and has to wait. Only now does the error from kernel A reach Python, so the traceback names the .item() line.
3. Rerun with CUDA_LAUNCH_BLOCKING=1: every launch waits for its kernel to finish, so the error surfaces at kernel A's own Python line. Slower, so use it only to locate the fault. Simplified.

> **key:** A crash with no traceback still has a signature: the signal or sanitizer error kind plus the innermost frames. Capture it with faulthandler, a backtrace, ASan, or CUDA_LAUNCH_BLOCKING=1, and make your scripts check for exactly that.

**Quiz:** A training script fails with a CUDA error whose traceback points at `loss.item()`, three lines after the model's forward pass. What should you do first?
A. Report a bug in `Tensor.item()`, since that is where the traceback points
B. Rerun with `CUDA_LAUNCH_BLOCKING=1` so the error is raised at the operation that actually failed
C. Add `torch.manual_seed(0)` and rerun
D. Wrap `loss.item()` in try/except and continue training

*Answer:* B. Rerun with `CUDA_LAUNCH_BLOCKING=1` so the error is raised at the operation that actually failed. Kernels run asynchronously, so the error surfaces at the next call that waits for the GPU, often a .item() or a copy to the CPU. Forcing blocking launches moves the error to the line that launched the failing kernel. Seeding does not change where an error is reported, and catching it hides the bug.

**Quiz:** The plain build of a C extension gives correct results, but the ASan build reports a heap-buffer-overflow in your repro. What does that mean?
A. ASan is wrong: the program works, so there is no bug
B. The bug only exists when ASan is enabled
C. The overflow is harmless because the output was correct
D. The code really does access memory outside a buffer; the plain build just did not happen to crash, and the ASan report is the repro to file

*Answer:* D. The code really does access memory outside a buffer; the plain build just did not happen to crash, and the ASan report is the repro to file. ASan's docs say it does not produce false alarms: the access happened in both builds. Without the redzones, the stray read and write landed on bytes that happened not to matter this time. That is exactly the kind of bug that later crashes far from its cause, so the precise ASan report is what the maintainer needs. The reverse does not hold: a clean ASan run only checks the accesses that actually ran.

## Lesson 5: Delta debugging: let a script shrink the repro

The loop from lesson 3 is mechanical, so a program can run it. **Delta debugging**, introduced by Andreas Zeller in 1999 and turned into the `ddmin` input reducer with Ralf Hildebrandt (first published in 2000, expanded in their 2002 paper), does exactly that. The name comes from the *delta*, the difference between an input that fails and one that does not, and `ddmin` is short for minimizing delta debugging: it shrinks the failing input until no part of it can be dropped. You supply a **test function** that runs a candidate input and answers one of three things:

- **FAIL**: the original failure happened (keep this smaller input).
- **PASS**: no failure.
- **UNRESOLVED**: something else went wrong, such as a different exception. The algorithm treats this like PASS: the cut is rejected.

The algorithm, `ddmin`, splits the input into $n$ chunks (starting with $n=2$) and tries removing each chunk in turn. If removing one keeps the failure, it accepts the smaller input and lowers $n$ by one (never below 2). If no removal works, it doubles $n$ to try finer cuts, up to one chunk per element. It stops when even single-element removals all lose the failure. An input in that state is called **1-minimal**: no single remaining element can be removed without losing the failure.

Here is the 8-line program we will reduce, one element per line. Line 6 raises a `StatisticsError` with the message *mean requires at least one data point*, because `data` holds only 3 items, so the slice taking everything from index 5 onward is empty. The test returns FAIL only for that exact exception.

```
L1  import statistics
L2  import json
L3  data = [4, 8, 15]
L4  cfg = json.loads('{"skip": 5}')
L5  k = cfg["skip"]
L6  avg = statistics.mean(data[5:])
L7  print(round(avg, 2))
L8  print("done")
```
*The input to ddmin: 8 lines. Note the dependency chains: L5 needs L4, L4 needs L2, L6 needs L1 and L3.*

**Animation: ddmin reducing 8 lines to 3 (24 test runs)**
1. Test 1: all 8 lines raise StatisticsError. This is the failure ddmin must preserve. Start with n = 2 (two halves).
2. n = 2. Removing L1 to L4 gives NameError for cfg (UNRESOLVED); removing L5 to L8 passes. Neither half alone fails, so n doubles to 4.
3. n = 4, chunks of 2. Cutting L1-L2, L3-L4 or L5-L6 breaks a dependency (NameError). Cutting L7-L8 still fails with StatisticsError (test 7): accepted.
4. 6 lines left, n = max(4 - 1, 2) = 3. All three 2-line cuts lose the failure (tests 8 to 10), so n doubles to 6: one line per chunk.
5. Single-line cuts. Removing L1, L2, L3 or L4 each causes a NameError. Removing L5 keeps the StatisticsError (test 15): accepted, 5 lines.
6. Now L4 has no user, so cutting L4 works (test 19). L2 could not be removed earlier because L4 still needed json. One cut unlocks the next.
7. With L4 gone, json is unused: cutting L2 keeps the failure (test 21). 3 lines left.
8. Final pass: removing L1 or L3 gives NameError, removing L6 passes (tests 22 to 24). No single line can go: the result is 1-minimal after 24 runs.

The result, `import statistics`, `data = [4, 8, 15]`, `statistics.mean(data[5:])`, is **1-minimal**. That is a local guarantee, not a global one; a cleverer rewrite (for example `statistics.mean([])`) could be shorter still, but ddmin only deletes, it never rewrites.

**Animation: Where the 24 test runs went**
1. Counted from the run above. 5 FAIL results (the initial check plus 4 accepted cuts), 3 PASS, 16 UNRESOLVED. Most rejected cuts broke a dependency, which is why real reducers try to respect syntax.

Here is the whole algorithm as code you can run. The test executes each candidate with `exec` in a fresh namespace, so a removed import really is missing, and it returns FAIL only for the original exception and message. Everything else, including the NameErrors from broken dependencies, is UNRESOLVED.

```
import statistics, io, contextlib
PASS, FAIL, UNRESOLVED = "PASS", "FAIL", "UNRESOLVED"
runs = 0

def test(lines):
    global runs; runs += 1
    try:
        with contextlib.redirect_stdout(io.StringIO()):
            exec("\n".join(lines), {})        # fresh namespace every run
    except statistics.StatisticsError as e:
        if str(e) == "mean requires at least one data point":
            return FAIL                       # the exact original failure
        return UNRESOLVED
    except Exception:
        return UNRESOLVED                     # any other error: reject the cut
    return PASS

def ddmin(inp):
    assert test(inp) == FAIL
    n = 2
    while len(inp) >= 2:
        size, start, reduced = len(inp) // n, 0, False
        while start < len(inp):
            complement = inp[:start] + inp[start + size:]   # drop one chunk
            if test(complement) == FAIL:
                inp, n, reduced = complement, max(n - 1, 2), True
                break
            start += size
        if not reduced:
            if n == len(inp):
                break                         # 1-minimal
            n = min(2 * n, len(inp))          # finer chunks
    return inp

print(*ddmin(open("program.py").read().splitlines()), sep="\n")
print("test runs:", runs)
```
*The Debugging Book's ddmin (Zeller's 2002 code adapted to Python 3) in a compact form, with the test function for this example. Run on the 8-line program it prints the 3 lines above and test runs: 24, the same 24 runs as the figure.*

The same idea is built into **property-based testing**, where a library generates many random inputs for a function. The Debugging Book notes that when one fails, tools such as the Hypothesis library reduce ("shrink") it with type-specific strategies, so you get a small failing input instead of a random large one.

Cost: when one half always keeps the failure, ddmin behaves like binary search and needs about $\log_2 n$ tests for an input of $n$ elements, because each accepted cut keeps only half of what is left, and halving $n$ elements about $\log_2 n$ times leaves one. In the worst case, when it ends up at single-element granularity and must repeatedly try every element, the number of tests grows like $n^2$: about $n$ single-element tests per pass, and after each accepted cut it may have to pass over the remaining elements again, up to about $n$ times. *The Debugging Book*, Andreas Zeller's free online textbook, calls this worst case pathological; in practice, reduction time is dominated by how long one test run takes.

Real reducers build on this idea. **C-Reduce** reduces C and C++ programs (and works reasonably on other languages) with delta-debugging-style deletion plus many source-to-source transformations. **llvm-reduce** shrinks compiler test cases written in LLVM's intermediate representation, the low-level code that the LLVM compiler framework (used by Clang and the Rust compiler) works on while it optimizes a program. The name LLVM once stood for Low Level Virtual Machine; today it is just the project's name. Both are driven by an **interestingness test**: a script you write that exits 0 when a candidate still shows the property you care about.

```
#!/bin/sh
# interesting.sh: exit 0 if the candidate still shows THE bug
opt -O2 -disable-output "$1" 2>&1 \
  | grep -q "Assertion failed at line 1234 of WhateverFile.cpp"
# grep exits 0 on a match, so the script's status is grep's

# then:
# llvm-reduce --test=interesting.sh test.ll
```
*Adapted from the llvm-reduce documentation's example. Matching the exact assertion text is what keeps the reducer from drifting to a different crash.*

> **warn:** An interestingness test that only checks "did it crash?" lets the reducer wander onto a different, easier bug. Match the specific error message or assertion, exactly like the UNRESOLVED rule above.

> **tip:** C-Reduce's documentation adds two practical rules: the test must be deterministic, and if it runs the compiled program it needs a timeout, because reduction can create infinite loops.

> **key:** Automated reduction needs only a yes or no oracle, a check that gives the verdict: does this candidate still show the exact failure? Write that test carefully and the tool does the tedious part.

**Quiz:** You give a reducer an interestingness test that returns success whenever the compiler exits with a non-zero code. The output is a tiny file that triggers a syntax error. What went wrong?
A. The reducer has a bug; delta debugging should never produce invalid input
B. The input was too large for delta debugging to handle
C. The test should have returned non-zero for interesting candidates
D. The test was not specific: a syntax error is also a non-zero exit, so the reducer drifted to a different, trivial failure

*Answer:* D. The test was not specific: a syntax error is also a non-zero exit, so the reducer drifted to a different, trivial failure. Reducers keep whatever the test calls interesting. "Any non-zero exit" includes syntax errors, which are trivially easy to keep, so reduction slides toward them. Grep for the exact crash message or assertion so only the original bug counts.

**Quiz:** In the run above, why could ddmin not remove L2 (`import json`) until late in the reduction?
A. L4 used json, so removing L2 caused a NameError (UNRESOLVED) until L4 itself had been removed
B. ddmin always processes lines in reverse order
C. L2 was part of the bug

*Answer:* A. L4 used json, so removing L2 caused a NameError (UNRESOLVED) until L4 itself had been removed. Cuts interact. While L4 still called `json.loads`, deleting L2 produced a NameError, which does not count as the original failure. Once L5 and then L4 were gone, nothing needed json and the cut succeeded. This is why ddmin keeps retrying after each accepted cut.

## Lesson 6: git bisect: finding the commit that introduced the bug

A **regression** is a bug in something that used to work. If release A was fine and release B fails your repro, the cause is one of the commits between them, which may be hundreds. Reading every diff is slow. Testing every commit in order is slow. Since the repro gives a yes or no answer, you can **binary search** the history instead.

`git bisect` does that search. You mark one commit **bad** (has the bug) and one older commit **good** (does not). Git checks out a commit roughly in the middle of the suspect range; you build and test it and mark it good or bad; git halves the range again. At the end it prints the **first bad commit**, the first one where your test changes its answer (usually, but not always, the commit that introduced the bug). The docs note the terms can be swapped for `old` and `new`, so the same tool finds the commit that fixed a bug or made a benchmark faster.

**Animation: Bisecting 16 commits: 4 tests find c11**
1. c0 is known good, c15 is known bad. The first bad commit is one of c1 to c15: 15 suspects. Simplified: a linear history; git handles merges by choosing a commit that best halves the suspects.
2. Test 1: git checks out the middle, c7. The repro passes, so c0 to c7 are good. 8 suspects left (c8 to c15).
3. Test 2: c11 fails the repro. c11 to c15 are bad, but the first bad one could be c8 to c11. 4 suspects.
4. Test 3: c9 passes. Suspects shrink to c10 and c11.
5. Test 4: c10 passes. Only c11 remains: it is the first bad commit. 4 tests instead of up to 15 if you checked each commit in order.

Each test roughly halves the suspects, so on a linear history with $N$ suspect commits you need about $\lceil \log_2 N \rceil$ tests. Here is why. After one test at most half the suspects remain, after two at most a quarter, and after $t$ tests at most $N / 2^t$. You are done when one suspect is left, which happens once $2^t$ is at least $N$, so $t$ is $\log_2 N$ rounded up (the ceiling). For the 15 suspects above, $2^4 = 16$, so 4 tests. The git documentation's example shows the same thing from the other side: git prints *Bisecting: 675 revisions left to test after this (roughly 10 steps)*.

**Animation: Bisect tests grow with the log of the range**
1. Computed values: 16 suspects need 4 tests, 1000 need 10, 100000 need 17. Simplified: skipped commits and merge-heavy history add a few more.

Testing by hand is tedious and error-prone, so automate it with `git bisect run` followed by a command. Git runs your command at each step and reads its **exit code**: **0** means good, **1 to 127 except 125** means bad, and **125** means this commit cannot be tested, so skip it. The docs explain the choice of 125: it is the highest value free for this job, because shells use 126 and 127 for their own errors (command not executable, command not found), which bisect counts as bad. Any other code (for example 255 from `exit(-1)`) aborts the bisect. Your MRE from lessons 1 to 5 is the perfect test: small, fast and deterministic. One caveat from the docs: if a skipped commit is adjacent to the first bad one, git cannot tell exactly which of them introduced the bug.

**Animation: What test.sh tells git at each commit**
1. At c7 the project builds, so line 3 does not exit.
2. The repro runs and its output goes to out.txt. At c7 it finishes without the error.
3. grep finds no match, so the script falls through to exit 0: git marks c7 good.
4. At c11 the repro raises StatisticsError, grep matches, and the script exits 1: git marks c11 bad.
5. Hypothetical: if some commit did not build, line 3 exits 125 and git skips it instead of blaming it, then tests a nearby commit.

```
git bisect start HEAD v1.2 --   # HEAD is bad, v1.2 is good
git bisect run ./test.sh        # automatic search
git bisect reset                # return to where you started
```
*The pattern from the git-bisect documentation. Always finish with reset; it returns your tree to the commit checked out before you started.*

> **warn:** Do not reuse a reducer's interestingness script as a bisect script unchanged. They use opposite conventions: for C-Reduce and llvm-reduce, exit 0 means the bug is *present*; for `git bisect run`, exit 0 means the commit is *good* (bug absent). The inversion silently sends bisect to the wrong commit.

> **tip:** If a branch merged into main contained commits that do not even build, `git bisect start --first-parent` follows only the first parent at merges, so the merge commit itself is reported instead of a broken commit inside the branch. If you mark a commit wrongly (easy with a flaky repro), save `git bisect log` to a file, delete the wrong line, then `git bisect reset` and `git bisect replay` that file.

**When every step needs a build.** Each bisect step checks out a commit, and for a project like PyTorch or LLVM building that commit can take far longer than running the repro, so $\lceil \log_2 N \rceil$ steps are multiplied by the build time. A stated model: 3000 suspect commits and 60 minutes per build means 12 builds, about 12 hours. Three habits cut that down:

1. **Narrow with prebuilt binaries first.** Bisect releases, or nightlies by date, installing each into a fresh venv: an install per step instead of a build. Over 60 days of nightlies (about as far back as the nightly index keeps) that is 6 installs.
2. **Then bisect commits only inside the window** between the last good and first bad nightly. If that window holds 50 commits, it is 6 builds.
3. **Keep builds incremental.** Reuse one build directory and a compiler cache such as ccache (see the course on building from source), so a step recompiles only what changed since the previous checkout.

```
# narrowing a PyTorch regression with nightlies (pick dates still on the nightly index)
python -m venv /tmp/nightly && . /tmp/nightly/bin/activate
pip install --pre "torch==X.Y.0.devYYYYMMDD" \
    --index-url https://download.pytorch.org/whl/nightly/cpu
python repro.py; echo "exit=$?"
python -c "import torch; print(torch.version.git_version)"   # commit it was built from
# repeat with other dates, halving the range; then:
# git bisect start <sha of first bad nightly> <sha of last good nightly>
```
*Nightly versions are named X.Y.0.devYYYYMMDD on the nightly index, and PyTorch's build script (tools/generate_torch_version.py) writes the source commit into torch.version.git_version, which gives you the two ends for a commit-level bisect.*

> **key:** A fast, exact repro turns history into a binary search: about $\log_2 N$ automated tests to find the commit that introduced the bug, and naming that commit in your report saves the maintainer hours.

**Quiz:** Your bisect test is a small C program that calls `exit(-1)` when the bug is present. What happens?
A. Git treats it as a skip, like 125
B. The exit status becomes 255, which is outside 0 to 127, so git aborts the bisect
C. Git treats it as bad, because any non-zero code means bad

*Answer:* B. The exit status becomes 255, which is outside 0 to 127, so git aborts the bisect. Exit statuses are truncated to 8 bits, so exit(-1) leaves 255. The git docs say any code other than 0, 125 or 1 to 127 aborts bisect run. Use exit 1 for bad.

**Quiz:** At some old commits the project fails to build because of an unrelated, since-fixed toolchain problem. What should your bisect script do at those commits?
A. Exit 125 so git skips them and tests a nearby commit instead
B. Exit 1, because a failing build is a failure
C. Exit 0, because the bug cannot be present if nothing was built

*Answer:* A. Exit 125 so git skips them and tests a nearby commit instead. 125 means "cannot test". Exit 1 would mark the commit bad and steer the search toward the build breakage instead of your bug; exit 0 would mark it good when you actually do not know. Both give a wrong answer.

## Lesson 7: Intermittent bugs, seeds, and environment differences

Some bugs do not fail every time. Tatham observes that most **intermittent faults** are not truly random: they depend on something you have not controlled yet, such as running out of memory, another program modifying a file at the wrong moment, or the time of day (Tatham once saw a fault that occurred only in the first half of every hour). Your goal is to find that hidden variable and pin it, so the repro fails every time.

Until you do, you need to reason with probability. If a repro fails with probability $p$ on each independent run, one run misses the bug with probability one minus $p$. Because the runs are independent, $k$ runs all miss it with probability one minus $p$ multiplied by itself $k$ times, that is, one minus $p$, raised to the power $k$. So the chance of seeing at least one failure in $k$ runs is one minus that. To be 95 percent sure of seeing it, you need that chance of missing it every time to be at most 0.05. Taking the natural log of both sides and dividing by the log of one minus $p$, which is negative and so flips the inequality, gives: $k$ is at least the log of 0.05 divided by the log of one minus $p$, rounded up. For $p = 0.1$ that is $-2.996 / -0.1054 \approx 28.4$, so 29 runs. For small $p$, the log of one minus $p$ is close to minus $p$, so a handy rule is about $3/p$ runs. This tells you how many runs a "PASS" verdict needs before you trust it.

$$
P(\text{at least one failure in } k \text{ runs}) = 1 - (1-p)^k \qquad k_{95} = \left\lceil \frac{\ln 0.05}{\ln(1-p)} \right\rceil
$$
*In words: the chance of at least one failure in k runs is one minus (one minus p) to the power k, and k95, the number of runs needed to see the bug with 95 percent probability, is the natural log of 0.05 divided by the natural log of one minus p, rounded up. Assumes runs are independent.*

**Animation: How many runs before a flaky bug shows up**
1. p = 0.5: 5 runs give 97 percent confidence. Easy flakes show up fast.
2. p = 0.1: 10 runs only give 65 percent; you need 29 runs to reach 95 percent. A single passing run says almost nothing.
3. p = 0.01: even 60 runs see the bug only 45 percent of the time (299 runs for 95 percent). Make the bug more frequent (see below) before you bisect or reduce it.

**Predict:** You bisect a flaky bug that fails 30 percent of the time, running the repro once per commit. Git checks out a commit that does contain the bug. What is the chance your script wrongly reports it as good?

*Answer:* **70 percent.** One run misses a p = 0.3 bug with probability 0.7, and a single wrong "good" sends bisect into the wrong half of history for the rest of the search. Looping the repro 10 times per commit and reporting bad if any run fails cuts the miss chance to $0.7^{10} \approx 0.028$, under 3 percent.

**Make the failure more frequent.** The formula says why it pays: raising $p$ from 0.02 to 0.3 cuts the runs needed for 95 percent confidence from $\lceil \ln 0.05 / \ln 0.98 \rceil = 149$ to $\lceil \ln 0.05 / \ln 0.7 \rceil = 9$. Ways to raise it:

- **Run it many times, fast**: a shell loop with a failure counter, or the [pytest-repeat](https://github.com/pytest-dev/pytest-repeat) plugin (`pytest --count=1000 -x test_file.py` repeats each test and stops at the first failure).
- **Perturb timing**: run several copies at once, add CPU load, or pin the process to fewer cores with [taskset](https://man7.org/linux/man-pages/man1/taskset.1.html) on Linux; shrink sleeps and timeouts so races have less slack.
- **Use a detector**: ThreadSanitizer reports a data race from a run that did not fail (the concurrency testing course, outside this track).
- **Record it**: on Linux, the [rr](https://rr-project.org/) debugger records one failing run (`rr record`) for exact replay, and its chaos mode (`rr record -h`) randomizes scheduling to make such failures show up (rr needs CPU performance counters, which many cloud virtual machines do not expose).

```
import sys, threading

def note(c):
    return c

def one_run(n=1000):
    box = {"count": 0}
    def work():
        for _ in range(n):
            c = box["count"]       # read
            note(c)                # a call: the interpreter may switch threads here
            box["count"] = c + 1   # write back
    ts = [threading.Thread(target=work) for _ in range(2)]
    for t in ts: t.start()
    for t in ts: t.join()
    return box["count"] != 2 * n   # True: an update was lost

for interval in (0.005, 1e-4, 1e-5):  # 0.005 s is the default
    sys.setswitchinterval(interval)
    fails = sum(one_run() for _ in range(500))
    print(f"switch interval {interval:g} s: {fails}/500 runs fail")

# switch interval 0.005 s: 0/500 runs fail
# switch interval 0.0001 s: 0/500 runs fail
# switch interval 1e-05 s: 389/500 runs fail
```
*Real output, Python 3.12. The lost-update race is in the code all along. sys.setswitchinterval asks the interpreter to switch threads more often, which took p from 0 in 500 runs to 0.78.*

**Animation: Runs needed to see a flaky bug once with 95 percent confidence**
1. Computed from the formula above: 299, 149, 29, 9 and 2 runs. The race demo moved from the left of this chart to the far right, which is what makes it cheap to bisect or reduce.

**Pin the randomness.** Seed every random number generator the code uses. A **seed** is the starting value of a pseudo-random generator: the same seed produces the same sequence of numbers on every run. PyTorch's reproducibility notes list `torch.manual_seed(0)` (all devices), `random.seed(0)` for Python, and `np.random.seed(0)` for NumPy's global generator, plus separately seeded NumPy Generator objects. They also warn that results are not guaranteed to match across PyTorch releases, commits, platforms, or between CPU and GPU, even with identical seeds, and that cuDNN's convolution benchmarking can pick different algorithms from run to run. CUDA is NVIDIA's platform for running general code on its GPUs, and cuDNN is its CUDA Deep Neural Network library, which PyTorch calls for fast convolutions. In benchmark mode cuDNN times several convolution algorithms and keeps the fastest, and because timings are noisy it can choose a different one on the next run.

```
import random
import numpy as np
import torch

random.seed(0)
np.random.seed(0)
torch.manual_seed(0)

# ... minimal failing code here ...
```
*Put seeds at the top of the repro so the maintainer sees the same random inputs you did.*

**Animation: Why it fails for you but not for them**
1. An intermittent or works-for-me bug usually has a hidden cause. List the candidates instead of calling it random.
2. Things you can pin directly: seed the random number generators (RNGs) and put every input and config value in the repro as text.
3. Things you cannot send, so you describe them: versions (collect_env.py captures PyTorch, CUDA, OS, compilers, library versions), hardware, and how often it fails.
4. The report states what you controlled and what you measured. A rate such as "fails 3 of 10 runs" is far more useful than "sometimes".

**Before you file**, run the checklist from PyTorch's template, which generalizes to most projects:

1. Search existing and closed issues; it may be known or fixed.
2. Try the latest nightly or main build; it may already be fixed.
3. Paste the minimal, self-contained repro, the full traceback as text, and what you expected.
4. Paste the environment report (`python collect_env.py` for PyTorch).
5. If you bisected, name the first bad commit (this one is not in the template, but it saves the maintainer a search).

> **warn:** Do not say "it is random". Tatham's advice is to try it several times, on another machine if you can, and report how often it fails and any pattern you notice, even a probabilistic one. Flaky tests that depend on test order or shared state are covered in the separate course on CI and tests (not a prerequisite).

> **key:** A flaky repro is not done until it fails every time or you know its failure rate. Pin seeds and inputs, report versions, and repeat runs enough times that a PASS means something.

**Quiz:** A bug fails about 1 run in 20 ($p = 0.05$). You run your candidate fix 10 times and see no failures. How much does this tell you?
A. Little: even without a fix, 10 runs would show no failure about 60 percent of the time
B. The fix works: 10 clean runs is strong evidence
C. Nothing at all, because flaky bugs can never be verified

*Answer:* A. Little: even without a fix, 10 runs would show no failure about 60 percent of the time. With p = 0.05, the chance of zero failures in 10 runs is $0.95^{10} \approx 0.60$. You would need about 59 clean runs to rule out the original rate with 95 percent confidence, or better, find the hidden variable and make the bug deterministic.

**Quiz:** Your repro fails on your GPU machine but passes on the maintainer's CPU-only laptop, even with `torch.manual_seed(0)`. What is the most useful next step?
A. Report the device and the collect_env output, and check whether the failure needs the GPU path (for example, run your repro on CPU yourself)
B. Assume the maintainer made a mistake and ask them to retry
C. Remove the seed, since it obviously does not help

*Answer:* A. Report the device and the collect_env output, and check whether the failure needs the GPU path (for example, run your repro on CPU yourself). PyTorch's notes say results can differ between CPU and GPU even with identical seeds. Checking whether the failure needs the GPU narrows the hidden variable, and the environment report lets the maintainer match your setup.

## Lesson 8: End to end: from 'it crashes sometimes' to an issue and a test

Each earlier lesson used one tool on its own toy. Here they run in order on one bug. The setup is built for this lesson in a throwaway folder: **tinystats**, a tiny statistics library with 33 commits, where release `v0.3` works and `v0.4` (24 commits later) has a bug; and `analyze.py`, a 52-line nightly report script that reads readings from five sensors and calls `tinystats.trimmed_mean(readings, 0.05)`. Sometimes the script dies with `ZeroDivisionError`. Every command and output in this lesson is from a real run with Python 3.12.

**Step 1: record the exact failure and its rate.** Copy the full traceback as text. Then run the script many times and count, because a flaky failure needs a measured rate (lesson 7). Here 23 of 40 runs failed, so $p \approx 0.575$ (a rough estimate: a rerun of 40 gave 15 failures, $p \approx 0.375$, and the script's true rate, from 5 sensors each drawing 15 to 60 readings, is about 0.44) so plan with the lower measured rate: $k_{95} = \lceil \ln 0.05 / \ln 0.625 \rceil = 7$ runs to be 95 percent sure of seeing it once (the single sample 0.575 would suggest only 4). The traceback already says a lot: the division by zero happens in `mean`, called from `trimmed_mean`, so `trimmed_mean` handed `mean` an empty list.

```
Traceback (most recent call last):
  File "./seeded.py", line 54, in <module>
    main()
  ...
  File "./seeded.py", line 30, in summarize
    "robust_mean": tinystats.trimmed_mean(readings, 0.05),
  File "./venv-user/lib/python3.12/site-packages/tinystats/__init__.py", line 9, in trimmed_mean
    return mean(kept)
  File "./venv-user/lib/python3.12/site-packages/tinystats/__init__.py", line 2, in mean
    return sum(xs) / len(xs)
           ~~~~~~~~^~~~~~~~~
ZeroDivisionError: division by zero
```
*The traceback from seeded.py, the step 2 copy with a seed added (unseeded failures show the same frames), trimmed in the middle (marked ...). Keep this text: every later script checks for ZeroDivisionError raised through trimmed_mean.*

**Step 2: pin the randomness.** `load_readings` picks a random number of readings per sensor, which is why the failure comes and goes. Adding `random.seed(s)` after the imports and trying a few seeds: seeds 0 and 1 passed, seed 2 failed, and the seeded script then failed 10 of 10 runs. Seed before you shrink: a reducer needs a deterministic test (C-Reduce's rule from lesson 5), and a flaky one makes it accept or reject cuts by luck.

**Step 3: clean room.** Two fresh venvs, one with the latest release `v0.4` and one with `main` (this project's stand-in for a nightly), each containing nothing but tinystats: both failed 10 of 10. So the bug is in tinystats itself, not in the rest of the environment, and it is not fixed on main yet.

**Step 4: shrink.** By hand first: print the readings of the sensor that failed (`north`, 18 values), paste them inline, and drop the logging, JSON output and other sensors. That gives 7 lines, one statement each. Then let the ddmin from lesson 5 finish, with a test that returns FAIL only for a ZeroDivisionError whose traceback passes through `trimmed_mean`. A second ddmin pass over the list itself shrinks the data.

```
# hand-shrunk input to ddmin (7 lines; the list has 18 values)
import tinystats
readings = [22.38, 21.55, 22.66, 24.77, 21.39, 18.19, 20.19, ...]
count = len(readings)
m = tinystats.mean(readings)
med = tinystats.median(readings)
robust = tinystats.trimmed_mean(readings, 0.05)
print(count, m, med, robust)

# ddmin over lines (20 test runs):
import tinystats
readings = [22.38, 21.55, 22.66, 24.77, 21.39, 18.19, 20.19, ...]
robust = tinystats.trimmed_mean(readings, 0.05)

# ddmin over the list (6 test runs):
data: [19.92]
```
*Real output of the reduction script (lists abbreviated with ...). 7 lines to 3 in 20 runs, then 18 values to 1 in 6 runs.*

The reduced repro, `tinystats.trimmed_mean([19.92], 0.05)`, is short enough to reason about. With one value and proportion 0.05, the number to trim from each end is `k = int(1 * 0.05) = 0`. Trimming nothing should return 19.92. The same holds for any list shorter than 20 values at this proportion, which is the pattern worth writing in the report, just as Rocklin's example noted that the order of dates was critical.

```
import sys
sys.path.insert(0, ".")              # import tinystats from the checked-out commit
try:
    import tinystats
    result = tinystats.trimmed_mean([19.92], 0.05)
except ZeroDivisionError:
    sys.exit(1)                      # the bug: bad
except Exception:
    sys.exit(125)                    # something else broke: cannot test, skip
sys.exit(0 if result == 19.92 else 125)

# git bisect start v0.4 v0.3
# git bisect run python3.12 ../repro_bisect.py
# Bisecting: 11 revisions left to test after this (roughly 4 steps)
# ...
# 11e73342dadf2df06e830f17c67d1ed6e1368b4a is the first bad commit
#     refactor: trimmed_mean slices once

# git show 11e7334 -- tinystats
# -    kept = xs[k:len(xs) - k]
# +    kept = xs[k:-k]
```
*Step 5: the minimal repro as a bisect test with lesson 6's exit codes. 24 suspect commits, 5 tests, and the first bad commit is a one-line refactor.*

The diff explains everything. `xs[k:len(xs) - k]` and `xs[k:-k]` look equivalent, but when `k` is 0, `-k` is also 0, so the slice becomes `xs[0:0]`, which is always empty. The old code kept every element; the refactor kept none whenever nothing was meant to be trimmed.

**Animation: Machine time for each step of the worked example**
1. Step 1: run the original script 40 times to measure how often it fails. 10.7 s, by far the slowest step, because every run sleeps while it loads five sensors.
2. Step 2: try seeds 0, 1, 2 and confirm seed 2 fails 10 of 10 runs (1.6 s). Step 3: two fresh venvs, the latest release and main, 10 runs each (2.4 s).
3. Steps 4 and 5: ddmin needs 26 in-process runs (0.02 s, too thin to see) and bisect needs 5 runs of the 3-line repro (0.24 s). Hand shrinking and writing the issue are human time, not shown.
4. The alternative: bisect right after step 1 with the unseeded script, up to 4 runs per commit. Measured: 5.2 s, about 20 times the 0.24 s minimal-repro bisect, and still risky: at p = 0.44 all 4 runs pass at a bad commit about 10 percent of the time.

**Step 6: write the issue.** Follow the project's template. PyTorch's, for example, asks for a description, a minimal self-contained snippet, what you observed instead of what you expected with the full traceback, and the `collect_env.py` output. Add what only you know after this work: the first bad commit and the pattern. If the bug could be a vulnerability (for example an ASan heap-buffer-overflow in a library), read the project's SECURITY.md first; [GitHub's docs](https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository) describe it as the file that says how to report one, often privately rather than in a public issue.

```
Title: trimmed_mean raises ZeroDivisionError when nothing is trimmed (k == 0)

### Describe the bug
Since 0.4, trimmed_mean fails whenever len(xs) * proportion < 1.

    import tinystats
    tinystats.trimmed_mean([19.92], 0.05)

Expected: 19.92 (nothing to trim). Actual:

    ZeroDivisionError: division by zero
    (full traceback: raised in mean, called from trimmed_mean)

Fails for any list shorter than 20 values at proportion 0.05.
First bad commit (git bisect, v0.3 good, v0.4 bad): 11e7334
"refactor: trimmed_mean slices once": xs[k:-k] is empty when k == 0.
Also fails on main.

### Versions
tinystats 0.4.0 (also main), Python 3.12.5, macOS arm64
```
*The finished report. Everything in it was observed in steps 1 to 5.*

**Step 7: turn the repro into a test.** A **regression test** keeps a fixed bug from coming back. Write it now, before the fix exists, marked **xfail** (expected to fail). pytest's docs say `strict=True` makes an unexpected pass (XPASS) fail the suite, and `raises=` reports a failure with any other exception as a regular failure. So the marked test is green today, stays green only while it fails with the exception the issue describes (`raises=` checks the type, not the message), and turns red the moment someone fixes the bug, telling them to remove the marker in the fix PR.

```
import pytest
import tinystats


@pytest.mark.xfail(strict=True, raises=ZeroDivisionError,
                   reason="trimmed_mean drops everything when k == 0 (issue #NNN)")
def test_trimmed_mean_when_nothing_is_trimmed():
    # 1 value x 0.05 rounds down to k = 0: nothing should be trimmed
    assert tinystats.trimmed_mean([19.92], 0.05) == 19.92

# at v0.4:
# 1 xfailed in 0.01s
# after restoring xs[k:len(xs) - k]:
# [XPASS(strict)] trimmed_mean drops everything when k == 0 (issue #NNN)
# FAILED tests/test_trimmed_mean.py::test_trimmed_mean_when_nothing_is_trimmed
```
*Real pytest 9.2 output at the bad release and with the fix applied. The fix PR deletes the xfail line and the test becomes an ordinary passing test.*

> **key:** Order matters: record the failure and its rate, make it deterministic, prove it in a clean room, shrink it, then bisect with the small repro, file it, and leave a strict xfail test behind. Each step makes the next one cheaper and more trustworthy.

**Quiz:** Why seed the script (step 2) before running ddmin (step 4) rather than after?
A. Seeding makes the script run faster, so ddmin finishes sooner
B. ddmin only works on Python code that imports random
C. ddmin trusts each test result; with a flaky test it rejects good cuts and keeps bad ones by luck, so the test must be deterministic first
D. Seeds must be removed before shrinking, or ddmin will delete them

*Answer:* C. ddmin trusts each test result; with a flaky test it rejects good cuts and keeps bad ones by luck, so the test must be deterministic first. ddmin accepts a cut only when the test says FAIL. If the unseeded script fails about half the time, a perfectly good cut is rejected half the time and the result depends on luck. Pinning the seed makes every test answer stable.

**Quiz:** After the fix lands, CI fails with `[XPASS(strict)]` on the test from step 7. What should the fix PR do?
A. Remove the xfail marker so the test becomes an ordinary regression test that must pass
B. Change strict=True to strict=False so the suite goes green
C. Delete the test, since the bug is fixed
D. Mark the test as skipped

*Answer:* A. Remove the xfail marker so the test becomes an ordinary regression test that must pass. XPASS(strict) is the signal the marker was designed to give: the bug is gone. Removing the marker keeps the test as a guard against the bug returning. Loosening strictness or deleting or skipping the test throws that guard away.

## Sources

- [Stack Overflow: How to create a Minimal, Reproducible Example](https://stackoverflow.com/help/minimal-reproducible-example)
- [Simon Tatham: How to Report Bugs Effectively](https://www.chiark.greenend.org.uk/~sgtatham/bugs.html)
- [Matthew Rocklin: Craft Minimal Bug Reports](https://matthewrocklin.com/minimal-bug-reports)
- [PyTorch bug report template](https://github.com/pytorch/pytorch/blob/main/.github/ISSUE_TEMPLATE/bug-report.yml)
- [PyTorch collect_env.py](https://github.com/pytorch/pytorch/blob/main/torch/utils/collect_env.py)
- [The Debugging Book: Reducing Failure-Inducing Inputs (delta debugging)](https://www.debuggingbook.org/html/DeltaDebugger.html)
- [C-Reduce](https://github.com/csmith-project/creduce)
- [llvm-reduce documentation](https://llvm.org/docs/CommandGuide/llvm-reduce.html)
- [git-bisect documentation](https://git-scm.com/docs/git-bisect)
- [git source: bisect.c](https://github.com/git/git/blob/master/bisect.c)
- [PyTorch notes: Reproducibility](https://docs.pytorch.org/docs/stable/notes/randomness.html)
- [Python docs: venv](https://docs.python.org/3/library/venv.html)
- [pip freeze documentation](https://pip.pypa.io/en/stable/cli/pip_freeze/)
- [uv: Python environments](https://docs.astral.sh/uv/pip/environments/)
- [NEP 50: Promotion rules for Python scalars](https://numpy.org/neps/nep-0050-scalar-promotion.html)
- [PyTorch: Get Started (nightly install)](https://pytorch.org/get-started/locally/)
- [Python docs: faulthandler](https://docs.python.org/3/library/faulthandler.html)
- [GDB manual: Backtraces](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Backtrace.html)
- [Clang: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Sanitizer common flags](https://github.com/google/sanitizers/wiki/SanitizerCommonFlags)
- [PyTorch notes: CUDA semantics (asynchronous execution)](https://docs.pytorch.org/docs/stable/notes/cuda.html)
- [pytest: skip and xfail](https://docs.pytest.org/en/stable/how-to/skipping.html)
- [Robert O'Callahan: Introducing rr Chaos Mode](https://robert.ocallahan.org/2016/02/introducing-rr-chaos-mode.html)
- [Python docs: sys.setswitchinterval](https://docs.python.org/3/library/sys.html)
