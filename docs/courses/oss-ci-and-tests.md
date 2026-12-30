# CI pipelines and test suites: from red checks to reliable tests

How GitHub Actions turns a PR into checks, how to reproduce red lint and CI-only failures locally, how to select and write tests with pytest, CTest and GoogleTest, and how to fix flaky tests.

Open source · Core · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/oss-ci-and-tests

Why it matters: You must build a project locally before running its tests.

Prerequisites: [Building large projects from source (CMake, CUDA builds)](https://devdump.katkode.com/courses/oss-building-from-source.md)

## What you will learn

- Explain what runs when you open a PR: events, workflows, jobs, steps, runners and required checks
- Compute matrix job counts and predict the effect of needs, fail-fast and a missing pipefail
- Reproduce red lint, format and CI-only failures locally by matching pinned tools, Python, dependencies and the merge commit
- Select tests by node id, -k, -m and --lf, and read pytest exit codes
- Write a regression test that fails without the fix, and read coverage without over-trusting it
- Compute how flake rate, suite size and reruns set the chance of a green run
- Diagnose a flaky test as order, state or timing dependence and fix it with fixtures or events
- Run and rerun CTest and GoogleTest cases, and explain why GPU jobs are skipped on fork PRs

## Lesson 1: What CI does when you open a pull request

You fixed a bug in a project you built from source in the previous course. You open a **pull request** (PR): a request to merge your branch into the project's main branch. Within seconds a row of checks appears under the PR, some yellow (running), then green or red. That machinery is **continuous integration** (CI): every proposed change is built and tested automatically, on clean machines, before anyone merges it.

Why not trust contributors to run the tests themselves? Because your laptop is one machine with one Python version, one operating system and whatever leftover files and packages you happen to have. A maintainer cannot see what you ran. CI gives everyone the same answer from a fresh environment, and it runs the configurations you do not have (Windows, macOS, older Python versions).

On GitHub, CI is usually **GitHub Actions**. Its vocabulary, from the official docs:

- **Workflow**: a YAML file in `.github/workflows/` (YAML, short for YAML Ain't Markup Language, is a plain-text configuration format of indented `key: value` lines and dash-prefixed lists) that defines an automated process. A repo can have many.
- **Event**: an activity that triggers a workflow, such as a PR being opened or a push.
- **Job**: a set of steps that run on the same **runner** (a machine, by default a fresh virtual machine per job). Jobs have no dependencies and run in parallel unless you say otherwise.
- **Step**: either a shell command (`run:`) or a reusable **action** (`uses:`). Steps run in order and share the job's filesystem.

```
name: tests
on:
  pull_request:          # opened, synchronize, reopened by default
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: python -m pip install -e ".[test]"
      - run: python -m pytest -q
```
*A minimal Python test workflow. Real projects add more jobs, but every workflow has this shape: when (on), where (runs-on), what (steps). The last step runs pytest, the standard Python test runner (lesson 5 covers it), which exits with status 0 only when every test passes.*

**Animation: From a pull request to a merge button**
1. Pushing a commit to a branch with an open PR fires a `pull_request` event (activity type `synchronize`; opening the PR is `opened`).
2. GitHub looks for workflow files whose `on:` section matches the event. Each match starts one workflow run.
3. The run's jobs start in parallel, each on its own fresh runner. Nothing from your laptop is there: each job checks out the code and installs dependencies from scratch.
4. Each job reports a status back to the PR. A step that exits with a non-zero code fails its job.
5. A protected branch carries rules set by the maintainers. If one rule makes `test` a required status check, the merge stays blocked until it passes.

Two details surprise new contributors. First, for `pull_request` events the code under test is not exactly your branch: GitHub checks out a **merge commit** of your branch into the current base branch (`refs/pull/N/merge`: a ref is a named pointer to a commit, and GitHub keeps this one for pull request number N). If `main` moved since you branched, CI tests the combination. Second, a workflow is ordinary code from the repo, so the commands it runs are the best documentation of how the maintainers build and test the project.

> **warn:** A green local run does not prove CI will pass. CI tests your change merged into the latest base branch, on a clean machine, often across several OS and Python versions. Read the workflow file to see what will actually run.

PRs from forks (a fork is your own server-side copy of the repository) run with reduced trust. A **secret** is an encrypted value, such as an API key, that maintainers store in the repo settings and a workflow reads as `secrets.NAME`. `GITHUB_TOKEN` is a special secret: GitHub creates it automatically at the start of each job so the workflow can call the GitHub API for this repository, and it expires when the job finishes. Per the GitHub docs, apart from `GITHUB_TOKEN`, secrets are not passed to runners for workflows triggered from a forked repository, and that token is read-only. Depending on repo settings, a maintainer may also need to click **Approve workflows to run** before CI starts on your PR. So a job that needs a secret (say, uploading to a cloud bucket) may be skipped or fail for you even though it works for maintainers.

**Animation: One CI round trip, then a fix**
1. You push a commit. GitHub records a `pull_request` event and queues the matching jobs.
2. A runner picks up the job, checks out the merge commit, installs dependencies and runs the steps in order.
3. pytest exits with status 1 (some tests failed), so the step fails, the job fails, and the check turns red.
4. You read the log, reproduce the failing test locally (lessons 4 and 5), fix it and push again. A new run starts from a fresh VM.

> **key:** CI is a contract written in the repo: on these events, on these machines, run these commands, and block the merge unless they exit with status 0. Read `.github/workflows/` before your first PR to a project.

**Quiz:** Your branch passes all tests locally. CI on your PR fails in a test file you never touched. Since you branched, `main` gained 20 commits. What is the most likely explanation to check first?
A. The CI runner is broken and you should ask a maintainer to rerun it
B. CI tests the merge of your branch into the current `main`, and your change interacts badly with something that landed since you branched
C. GitHub Actions only runs tests in files changed by the PR, so it must be a caching bug
D. Your local Python is newer, so CI should be ignored

*Answer:* B. CI tests the merge of your branch into the current `main`, and your change interacts badly with something that landed since you branched. For `pull_request` events GitHub tests the merge commit `refs/pull/N/merge`. Rebase or merge the latest `main` locally and rerun the tests to reproduce. Blaming the runner first is how real failures get dismissed; and Actions runs whatever the workflow says, not only changed files.

**Quiz:** A job in your fork PR fails at a step that uploads benchmark results using `secrets.BENCH_TOKEN`. The same job passes on the maintainers' pushes to `main`. Why?
A. Secrets other than `GITHUB_TOKEN` are not passed to runners for workflows triggered from forks
B. Fork PRs run on slower runners, so the upload times out
C. Secrets expire after each push
D. The workflow file in your fork is ignored

*Answer:* A. Secrets other than `GITHUB_TOKEN` are not passed to runners for workflows triggered from forks. The GitHub docs state that, with the exception of `GITHUB_TOKEN`, secrets are not passed to the runner when a workflow is triggered from a forked repository, and that token is read-only there. This protects the project from PRs that try to exfiltrate secrets.

## Lesson 2: Red checks that are not tests: lint, format, types, docs and bots

Your PR shows five checks: `lint`, `format`, `types`, `docs` and `tests`. Only the last one runs a test. Many first PRs go red on one of the other four: the code works, but it breaks a project rule about style, types or paperwork. Each of these checks is still just a command that exits non-zero, so each has a local twin you can run before you push.

What each one does:

- **Linter**: reads code without running it and flags likely bugs and style problems (the name comes from a 1978 Unix checker for C, named after the fluff it picks out). Ruff and its older relative flake8 are common in Python. Ruff uses [Flake8-style rule codes](https://docs.astral.sh/ruff/linter/): a prefix for the rule's source plus digits, so `F401` comes from Pyflakes and `E` rules from pycodestyle.
- **Formatter**: rewrites code layout (spacing, line breaks, quotes) to one fixed style, for example Black or `ruff format`. In CI it runs in check mode: `ruff format --check` writes nothing and exits 1 if any file would be reformatted, so any layout difference fails the job.
- **Type checker**: [mypy](https://mypy.readthedocs.io/en/stable/getting_started.html) checks type hints statically, meaning without running the code.

- **Docs build**: builds the documentation, often with Sphinx and its [`-W` flag](https://www.sphinx-doc.org/en/master/man/sphinx-build.html), which turns warnings into errors, so a broken reference in a docstring you edited fails the job.
- **Coverage upload**: sends the test coverage report to a service that comments on the PR (lesson 6 explains what coverage measures).
- **Bots**: a CLA check (did you sign the contributor agreement?) or a DCO check (does every commit carry a `Signed-off-by` line?). These are about paperwork, not code; the bot's comment says what is missing and how to add it.

**Animation: Each red check maps to a command you can run locally**
1. The checks row of a PR. Tests passed, but `lint` and `format` are red. Neither ran a single test.
2. Each check's job in the workflow file names its command. The lint job runs the linter; locally the same command is `ruff check .`.
3. The format check runs the formatter in check mode: it changes nothing and fails if any file would change.
4. Type checking and docs builds are commands too. Run them before pushing when your change touches type hints or docstrings.
5. Many projects run lint and format through pre-commit, locally and in CI, with the same pinned hook versions, so one local command reproduces both jobs.
6. Bot checks have no local command: the bot's comment says what is missing (a signed agreement, a sign-off line).

[pre-commit](https://pre-commit.com/) is a framework that runs such checks as git hooks. A `.pre-commit-config.yaml` file lists hook repositories, each pinned to a `rev` (a tag), and the hook ids to run from each. `pre-commit install` writes a script to `.git/hooks/pre-commit`, so the hooks run on every `git commit`, and only on the staged contents of files: pre-commit temporarily stashes unstaged changes while the hooks run. `pre-commit run --all-files` runs every hook on every file, which the docs call useful if you are using pre-commit in CI. The first run of a hook downloads and installs it, so it is slow once.

```
# .pre-commit-config.yaml (the toy project's)
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.6
    hooks:
      - id: ruff-check
      - id: ruff-format

# .github/workflows/lint.yml (excerpt)
jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: python -m pip install pre-commit
      - run: pre-commit run --all-files --show-diff-on-failure
```
*actionlint, a linter for workflow files, checks them locally before you push. `--show-diff-on-failure` prints `git diff` after a failing hook, so the CI log shows exactly what the formatter would change.*

Worked example. The toy project you will test in lesson 5 is already clean under these hooks. A contributor adds a `truncate` helper to `src/toyml/text.py`, with a leftover `import os` and sloppy spacing (`def truncate(tokens,length):` and `tokens[ :length]`). The tests pass, but the lint job goes red. Read the log from the top: the hook name, then the rule code and message, then the location `--> src/toyml/text.py:1:8`, which is file, line 1, column 8.

```
$ pre-commit run --all-files
ruff check...............................................................Failed
- hook id: ruff-check
- exit code: 1

F401 [*] `os` imported but unused
 --> src/toyml/text.py:1:8
  |
1 | import os
  |        ^^
help: Remove unused import: `os`

Found 1 error.
[*] 1 fixable with `--fix`.

ruff format..............................................................Failed
- hook id: ruff-format
- files were modified by this hook

1 file reformatted, 4 files left unchanged
```
*Output from pre-commit 4.7 with ruff 0.17.6 on the toy project (the suggested-fix preview under `help:` is shortened). Run locally, it is the same command CI runs.*

**Predict:** Both hooks say Failed. Before you touch anything, what has already changed in your working tree, and what is left for you to do?

*Answer:* The **formatter already fixed the layout**: `git diff` shows `def truncate(tokens, length):` and `return tokens[:length]`. The ruff-check hook only reported F401, because this config does not pass `--fix`, so you delete `import os` yourself (or run `ruff check --fix`). Then `git add -u` and rerun: both hooks print Passed and the command exits 0. Push that, and the lint job runs the same hooks at the same versions.

Keep the diff to your change. In a project that is not fully formatted, running a formatter over everything rewrites files you never touched. On an unformatted copy of the toy project, `--all-files` reformats 3 files, 2 of them test files the contributor never edited. A reviewer then has to dig your one real change out of layout noise, against the common review rule of one change per PR. Let the hooks run on what you staged (a plain `git commit`, or `pre-commit run --files path`), and undo unrelated rewrites with `git restore <file>`.

Use the project's formatter version, not yours. [Black's stability policy](https://black.readthedocs.io/en/stable/the_black_code_style/index.html) promises that code formatted with Black stays unchanged by any release in the same calendar year; the stable style may change each new year. Black 24.1.0, for example, made dummy implementations consisting only of `...` more compact and enforced a blank line after module docstrings. A file formatted by Black 23.12.1 therefore fails `--check` under Black 26:

```
$ black --version   # 23.12.1
$ black --check proto.py
1 file would be left unchanged.          (exit 0)

$ black --version   # 26.10.1
$ black --check --diff proto.py
@@ -1,7 +1,7 @@
 """Protocol stubs."""
+
 import typing
 
 
 class Reader(typing.Protocol):
-    def read(self) -> bytes:
-        ...
+    def read(self) -> bytes: ...
would reformat proto.py
1 file would be reformatted.             (exit 1)
```
*Both Black releases on one file (file timestamps and decorative summary lines trimmed). Same file, same flags, different verdict.*

> **warn:** Do not run your globally installed formatter over a project. Use the version the project pins: pre-commit installs exactly the `rev` in `.pre-commit-config.yaml`, and other projects pin the formatter in their dev dependencies. A newer or older formatter rewrites code that the project's CI considers clean.

```
def longest(seqs: list[list[int]]) -> int:
    if not seqs:
        return None
    return max(len(s) for s in seqs)

$ mypy lengths.py
lengths.py:3: error: Incompatible return value type (got "None", expected "int")  [return-value]
Found 1 error in 1 file (checked 1 source file)
```
*A type-check failure from mypy 2.4. The format is file:line: error: message [error code]. The code runs fine for non-empty input, which is why only the static check catches it. Fix the code or the annotation (`-> int | None`), whichever states the intended behavior.*

> **key:** Every red check is a command. Find it in `.github/workflows/`, run it locally at the version the project pins (usually `pre-commit run --all-files` for lint and format), and push only once it exits 0.

**Quiz:** Locally, `black --check .` reports 14 files that would be reformatted, none of which you edited, yet the format check on `main` is green. What is the most likely cause?
A. Your clone is corrupted and must be cloned again
B. The format check on `main` is skipped, so it is always green
C. Black's output depends on the operating system you run it on
D. Your global Black is a different release from the one pinned in `.pre-commit-config.yaml`, and Black's stable style can change between calendar years

*Answer:* D. Your global Black is a different release from the one pinned in `.pre-commit-config.yaml`, and Black's stable style can change between calendar years. Black only promises identical output within one calendar year's releases. CI runs the pinned `rev`, so `main` is clean under that version and not under yours. Run `pre-commit run` (which uses the pinned version) and do not commit the 14 reformatted files.

**Quiz:** You ran `pre-commit install`. You stage a fix in `text.py` while an unrelated edit in `cache.py` stays unstaged, then run `git commit`. Which content do the hooks check?
A. Only the staged contents; pre-commit stashes unstaged changes while the hooks run
B. Every file in the repository, as with `--all-files`
C. Both files including the unstaged edit, since both are modified
D. Nothing; hooks only run in CI

*Answer:* A. Only the staged contents; pre-commit stashes unstaged changes while the hooks run. The pre-commit docs say that on commit it runs only on the staged contents of files, temporarily stashing unstaged changes. `--all-files` is the explicit command for checking everything, which is what CI typically runs.

## Lesson 3: Jobs, needs and matrices: how one push becomes many runs

A real workflow has several jobs, typically **lint**, test and **package**. Lint runs the linter from lesson 2. Package builds the installable files, for Python a wheel (a prebuilt package archive that pip installs directly) or a source archive. Without extra keys they all start at once, each on its own runner. `needs:` adds an edge: a job with `needs: [lint, test]` waits until both finish successfully. If a needed job fails or is skipped, every job that needs it is skipped too, down the whole chain, unless it uses a condition such as `if: always()`.

A **matrix** turns one job definition into many. Each variable is a list, and GitHub creates one job per combination (the Cartesian product). Two OSes and three Node.js versions give $2 \times 3 = 6$ jobs, exactly the example in the GitHub docs. `exclude:` removes combinations, `include:` adds or extends them, and the docs cap a matrix at 256 jobs per workflow run.

```
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]
  test:
    strategy:
      fail-fast: true        # the default
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python: ["3.10", "3.11", "3.12"]
        exclude:
          - os: macos-latest
            python: "3.10"
    runs-on: ${{ matrix.os }}
    steps: [...]
  package:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps: [...]
```
*A typical layout: lint and a test matrix in parallel, packaging only after both pass.*

**Predict:** How many `test` jobs does this matrix create, and how many jobs in total does the workflow run when everything passes?

*Answer:* The product is $3 \times 3 = 9$ combinations; excluding macOS with Python 3.10 leaves **8 test jobs**. Add `lint` and `package` for **10 jobs** in the run. Each one gets its own fresh runner, which is why big matrices cost real CI minutes.

The timeline below uses a simplified model of one row of that matrix (one Python version on three OSes): lint takes 2 minutes, the test jobs take 6, 9 and 7 minutes, and packaging takes 1. Times are made up for illustration; real ones come from your project's run logs. Queueing delays for free runners are ignored.

**Animation: Scheduling a run: parallel jobs, needs and fail-fast**
1. No `needs` between them: lint and all three test jobs start at minute 0 on separate runners.
2. `package` needs lint and test, so it starts when the slowest test job (windows, 9 min) ends. Wall clock is 10 minutes; runner time is 2+6+9+7+1 = 25 minutes.
3. Fail-fast (the default): windows fails at minute 4, so GitHub cancels the in-progress ubuntu and macos jobs. You learn about only one failure.
4. Because a needed job failed, `package` is skipped rather than run. With `fail-fast: false` the other OSes would finish, telling you whether the bug is Windows-only.
5. `max-parallel: 1` runs matrix jobs one at a time: 6+9+7 = 22 minutes of tests, package ends at 23. Same 25 runner minutes, more than twice the wall clock.

> **warn:** A red X on one matrix cell with grey cancelled cells next to it does not mean the other platforms passed. With fail-fast they never finished. Look at which job failed first; that is the one with the real log.

How does a step decide it failed? The runner looks at the exit code of the step's script. On Linux and macOS, a `run:` step with no `shell:` runs as `bash -e {0}`, where `{0}` is a placeholder: the runner writes the step's commands to a temporary script file and puts that file's name there. The `-e` flag means stop at the first failing command. If you write `shell: bash` explicitly, it runs `bash --noprofile --norc -eo pipefail {0}`, where `--noprofile --norc` skip bash's startup files, and `-o pipefail` also fails the step when any command in a pipeline fails. That difference matters for one common line.

**Predict:** A workflow step (no `shell:` key, Linux runner) is `run: python -m pytest | tee pytest.log`. (`tee` copies its input to the screen and to a file.) Three tests fail. Is the step green or red?

*Answer:* **Green.** Without `pipefail`, a pipeline's exit status is that of its last command, and `tee` succeeded. pytest's status 1 is thrown away, so the job passes while tests fail. Fix it with `shell: bash` on the step (which adds `-o pipefail`) or drop the pipe and upload the log another way. The shell course covered pipefail; CI is where it bites.

Two more keys you will meet. `timeout-minutes` caps a job (default 360 minutes) so a hung test does not burn six hours. `concurrency:` puts runs into a named group (any string, often built from the workflow name and the branch). With `cancel-in-progress: true`, a new run cancels the older run in the same group when you push again, so only your newest commit is tested.

**Quiz:** A matrix has `os: [ubuntu-latest, windows-latest]`, `python: ["3.10", "3.11", "3.12", "3.13"]` and one `exclude` entry for `os: windows-latest, python: "3.10"`. How many jobs does the matrix create?
A. 8
B. 6
C. 7
D. 9

*Answer:* C. 7. Product $2 \times 4 = 8$, minus the one excluded combination gives 7. Each is a separate job on a separate runner.

**Quiz:** Your PR shows `test (windows-latest)` failed and `test (ubuntu-latest)` and `test (macos-latest)` cancelled. What do you know about Linux and macOS?
A. They passed, because only Windows is marked as failed
B. They also failed, because cancelled means failed
C. Nothing yet: with the default fail-fast, GitHub cancelled them when Windows failed
D. They were skipped because they need the Windows job

*Answer:* C. Nothing yet: with the default fail-fast, GitHub cancelled them when Windows failed. `strategy.fail-fast` defaults to true and cancels in-progress and queued matrix jobs when any one fails. Cancelled jobs did not finish, so they give no information. Fix the Windows failure or set `fail-fast: false` to see all results.

## Lesson 4: Green here, red there: debugging a failure that only happens in CI

Your laptop says `13 passed`. CI says `test (3.10)` failed, `test (3.11)` failed, `test (3.12)` passed. The code is the same, so something else is not. A failure that happens only in CI means at least one input differs between the two machines. The method is the same every time: find the first real error, list what differs, and pin those differences locally one at a time until it fails on your machine too.

**Step 1: find the first real error.** Open the failed job and expand the step with the red mark. Search the log for the first `FAILED` or `Error`; later errors are often consequences of the first (if the install step failed, every import after it fails too). pytest's `short test summary info` at the end lists the failing node ids. In a matrix, open each failed cell, and remember from lesson 3 that cells cancelled by fail-fast tell you nothing.

**Animation: What differs between your laptop and the runner, and how to pin it**
1. Six inputs that commonly differ. Any one of them can turn a green local run red in CI.
2. Code: for pull_request events CI tests the merge of your branch into the current base (lesson 1). Fetch that exact commit, or rebase onto the current upstream main.
3. Python: the matrix cell's name says which version failed. Make a fresh environment with that interpreter.
4. Dependencies: CI installs from scratch and gets today's versions; your environment may hold months-old ones. The install step's log lists every version it installed.
5. Environment variables, OS and CPU count: read the workflow's `env:` and `runs-on:` keys. Runners usually have fewer cores than a laptop, so `-n auto` starts a different number of workers.

**Step 2: diff the environments.** For the code, `git fetch upstream pull/N/merge` (`upstream` is the usual name for a git remote pointing at the original project rather than your fork, added once with `git remote add upstream URL`) puts GitHub's test merge commit for PR number N in `FETCH_HEAD`, and `git switch --detach FETCH_HEAD` checks it out. Rebasing your branch (replaying your commits on top of a newer commit) onto the current upstream main (`git fetch upstream`, then `git rebase upstream/main`) gets you nearly the same code. For dependencies, pip ends its install step with a line such as `Successfully installed iniconfig-2.3.1 packaging-26.4 pluggy-1.7.0 pygments-2.21.0 pytest-9.2.0 toyml-0.1.0`; compare it with `pip freeze` in your environment. Projects with a lock or constraints file pin these versions; without one, a new release of a dependency can break CI overnight.

```
# src/toyml/batching.py (new in the PR)
import itertools


def batches(tokens, size):
    """Split tokens into lists of at most `size` items."""
    return [list(b) for b in itertools.batched(tokens, size)]

# noxfile.py (the project's)
import nox


@nox.session(python=["3.11", "3.12"])
def tests(session):
    session.install("-e", ".[test]")
    session.run("pytest", "-q", "-p", "no:cacheprovider")
```
*The worked example: a helper built on `itertools.batched`, and a noxfile with one test session per Python version.*

**Step 3: reproduce that environment locally.** A [virtual environment](https://docs.python.org/3/library/venv.html) (venv) has its own independent set of packages on top of one base Python, isolated from the packages in the base environment: `python3.11 -m venv .venv311` then install and test inside it. Many projects wrap this in [nox](https://nox.thea.codes/en/stable/) (configured in Python, `noxfile.py`) or [tox](https://tox.wiki/en/latest/) (configured in a tox ini or toml file): each session gets its own environment with the right interpreter. A session parametrized over Python versions gets one name per version, here `tests-3.11` and `tests-3.12`, and `nox -s tests-3.11` runs one of them. If the workflow calls nox or tox, the same command runs on your laptop.

**Predict:** The PR's matrix is Python 3.10, 3.11 and 3.12. `itertools.batched` exists only in some of those versions. Which cells fail, and why did the contributor's laptop not notice?

*Answer:* The Python docs say `batched` was **added in version 3.12**, so the 3.10 and 3.11 cells fail with `AttributeError: module 'itertools' has no attribute 'batched'` and 3.12 passes. The contributor ran Python 3.12 only. The nox runs reproduce the 3.11 cell; to reproduce the 3.10 cell itself, install that interpreter first, for example with `uv python install 3.10`, which puts `python3.10` on your PATH.

```
$ nox -s tests-3.11
nox > Running session tests-3.11
nox > Creating virtual environment (virtualenv) using python3.11 in .nox/tests-3-11
nox > python -m pip install -e '.[test]'
nox > pytest -q -p no:cacheprovider
E       AttributeError: module 'itertools' has no attribute 'batched'
src/toyml/batching.py:6: AttributeError
FAILED tests/test_batching.py::test_batches - AttributeError: module 'itertoo...
1 failed, 12 passed in 0.01s
nox > Session tests-3.11 failed.

$ nox -s tests-3.12
nox > pytest -q -p no:cacheprovider
13 passed in 0.01s
nox > Session tests-3.12 was successful in 2 seconds.
```
*Output from nox (failure traceback trimmed to its last lines). The CI failure now happens on the laptop, so the fix can be tested in seconds.*

Two fixes are possible. Avoid the new feature: a loop over `itertools.islice(it, size)` builds the same batches, and on Python 3.11 the test then passed. Or drop the old versions, which changes who can use the project; that is the maintainers' decision, so ask in the PR rather than editing `requires-python` yourself.

What about running the whole workflow locally? [act](https://github.com/nektos/act) reads `.github/workflows/` and runs the jobs in Docker containers. Its own docs warn that the default images are intentionally incomplete, and that GitHub runs fully virtualized machines while act uses containers. Treat it as a way to iterate on workflow files, not proof that CI will pass.

**Step 4: when you cannot reproduce, get more data from CI.** GitHub can [re-run](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/re-running-workflows-and-jobs) a whole run, its failed jobs or one job, up to 30 days later, for people with write permission to the repository (as a fork contributor you usually ask, or push a new commit). A re-run uses the same `GITHUB_SHA` and `GITHUB_REF` as the original event, so it tests the same merge commit. The re-run dialog has an **Enable debug logging** box; maintainers can also set `ACTIONS_STEP_DEBUG` or `ACTIONS_RUNNER_DEBUG` to `true` as a repository secret or variable for [more verbose logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/troubleshooting-workflows/enabling-debug-logging). To keep files from a failed job, a step can [upload them as an artifact](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow).

```
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        python: ["3.10", "3.11", "3.12"]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python }}
      - run: python -m pip install -e ".[test]"
      - run: python -m pytest -q --junit-xml=report.xml
      - if: failure()
        uses: actions/upload-artifact@v6
        with:
          name: pytest-report-${{ matrix.python }}
          path: report.xml
```
*`--junit-xml` writes a machine-readable test report, and `if: failure()` uploads it only when an earlier step failed.*

Caches are one more hidden input. [actions/cache](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows) restores files by a `key`, often built with `hashFiles()` over a lock file. An exact key match is a cache hit. Otherwise it tries `restore-keys` as partial matches, which by definition restores a cache built from different inputs; on a miss the action saves a new cache when the job succeeds. A workflow that skips installation whenever anything was restored can run with stale packages, and GitHub removes caches not accessed in over 7 days, so behavior can change with no commit at all. The `cache-hit` output in the log says which case happened.

> **warn:** Re-running the same failed job is a test of flakiness, not a fix. It replays the same commit and the same merge. If it fails the same way, the failure is deterministic in that environment; reproduce it with the steps above. Lesson 8 covers telling flaky failures from real ones.

> **key:** A CI-only failure means an input differs: merge commit, Python version, dependency versions, environment variables, OS or CPU count. Read each from the job log or workflow file, pin it locally, and stop when the failure appears on your machine.

**Quiz:** You push a fix for a red test, then click **Re-run failed jobs** on the old red run. It is red again with the same error. What happened?
A. Your fix is wrong, because a re-run always tests the newest commit
B. The re-run used the original event's `GITHUB_SHA`, so it tested the old code; your push started its own new run
C. Re-runs reuse the previous run's logs without executing anything
D. Re-runs skip the checkout step to save time

*Answer:* B. The re-run used the original event's `GITHUB_SHA`, so it tested the old code; your push started its own new run. GitHub's docs say a re-run uses the same `GITHUB_SHA` and `GITHUB_REF` as the event that triggered the original run. Your new push triggered a separate run for the new commit; look at that one.

**Quiz:** Locally on Python 3.12 every test passes. The 3.10 matrix cell fails with `ModuleNotFoundError: No module named 'tomllib'`. What is the best next step?
A. Add `tomllib` to the test dependencies so pip installs it
B. Re-run the job, because import errors on runners are usually flaky
C. Change `requires-python` to 3.12 in your PR so the cell disappears
D. Recreate the 3.10 environment (a 3.10 venv or the project's nox or tox session for 3.10) and reproduce, then fix the code to work on 3.10

*Answer:* D. Recreate the 3.10 environment (a 3.10 venv or the project's nox or tox session for 3.10) and reproduce, then fix the code to work on 3.10. `tomllib` was added to the standard library in Python 3.11, so it is missing on 3.10. It is not a PyPI package to add, re-running replays the same failure, and dropping a supported version is the maintainers' call. Reproduce the cell, then fix the code.

## Lesson 5: Running exactly the tests that matter with pytest

CI is slow feedback: minutes per round trip, and every push re-runs everything. The fast loop is local: reproduce the failing test on your machine, fix it, and rerun only what you need. Large projects have tens of thousands of tests, so selecting the right subset is a core skill. This lesson uses **pytest**, the runner used by most Python and ML projects.

pytest first **collects** tests: it finds files named `test_*.py` (or `*_test.py`), and inside them functions starting with `test` and classes starting with `Test`. Each collected test gets a **node id**: the file path, then a double colon separator `::`, then class and function names, then parameters in square brackets for **parametrized** tests: one test function that `@pytest.mark.parametrize` runs once per listed value, each run with its own id. Quote a node id that has square brackets, because the shell reads brackets as a **glob**, a filename pattern in which `[right]` matches any one of the characters r, i, g, h or t. An unquoted id can therefore be rewritten or rejected. `pytest --collect-only -q` lists them without running anything.

**Animation: Selecting tests from a tiny project's 8 node ids**
1. `pytest --collect-only -q` prints every node id: 8 tests in two files. The three `test_scale` items come from one function parametrized with k = 1, 2, 3.
2. A full node id runs exactly one test. Quote it in the shell because of the square brackets.
3. `-k loss` matches names case-insensitively as substrings of the test, its class and its module, so everything in `test_loss.py` is selected.
4. `-k` takes a boolean expression. Adding `and not empty` drops one more test.
5. The full run: one real failure. pytest exits with status 1 and records the failing node id in `.pytest_cache/v/cache/lastfailed`.
6. `--lf` reruns only the last failures and skips files that had none. This is the edit, rerun loop while fixing.
7. Run a test alone and it can behave differently: `test_lookup` passed in the full run but fails by itself. Hold that thought for lesson 8.

All outputs above are from a real run of pytest 9 on this toy project. The selection tools you will use most:

- `path` or `path::node`: by location, the fastest way to reproduce a CI failure (the CI log prints the node id).
- `-k EXPR`: by name substring with `and`, `or`, `not`.
- `-m EXPR`: by **marker**, a tag such as `@pytest.mark.slow`. Many projects define `slow` or `gpu` markers so you can run `-m 'not slow'`.
- `-x` stops at the first failure; `--maxfail=N` after N.
- `--lf` reruns only last failures; `--ff` runs them first, then the rest; `--sw` (stepwise) stops at a failure and resumes from it on the next invocation.

pytest's **exit code** is what CI reads. The docs define: 0 all collected tests passed, 1 some tests failed, 2 interrupted, 3 internal error, 4 command line usage error, 5 no tests collected, 6 maximum number of warnings exceeded (`--max-warnings`).

**Predict:** A CI step runs `pytest -k test_tokenizer_fast`, but someone renamed the test to `test_fast_tokenizer`. What happens to the step?

*Answer:* `-k` matches nothing, so pytest deselects (filters out) every test and exits with **status 5** (no tests collected). That is non-zero, so the step fails. On the toy project, `pytest -k nosuchtest` prints `8 deselected` and exits 5. This is deliberate: silently running zero tests should not look like success.

> **tip:** Start from the CI log: copy the failing node id, run exactly that locally, then widen to the file, then to `-k` on the feature, then the full suite before pushing. For big suites, `pytest -n auto` from the pytest-xdist plugin spreads tests across one worker process per CPU core.

Parallel runs change more than speed. With `-n 2`, pytest-xdist starts two **worker processes** (named gw0 and gw1) and its default [`--dist load`](https://pytest-xdist.readthedocs.io/en/stable/distribution.html) sends pending tests to any free worker, without any guaranteed order. Each worker imports the test modules itself, so module-level state such as a dict is per process, and the order inside a worker differs from file order. That is why xdist exposes many of the same bugs as running tests in random order, plus clashes when workers share a file or a database.

**Predict:** pytest-randomly with seed 6 runs `test_register` before `test_lookup` (from `tests/test_cache.py` above), and serially the run passes. With `pytest -n 2 -p randomly --randomly-seed=6`, `test_register` ran on gw1 and `test_lookup` on gw0. Does `test_lookup` pass?

*Answer:* **No**: `FAILED tests/test_cache.py::test_lookup - KeyError: 'relu'`. gw0 has its own copy of the module, whose `REGISTRY` is still empty. Across seeds 1 to 8, seeds 2, 5 and 8 failed serially, and seeds 2, 5, 6 and 8 failed with `-n 2`. Without random order, `test_lookup` passed under `-n 2` in 3 runs out of 3, only because both cache tests happened to land on gw0. Lesson 8 diagnoses and fixes this test.

> **key:** Node ids, `-k`, `-m` and `--lf` turn a 20 minute suite into a 2 second loop. Use the narrow loop while fixing, then run the wider set CI will run before you push.

**Quiz:** You are fixing one failing test among 4,000 and want each rerun to execute only the tests that failed last time. Which command?
A. `pytest --ff`
B. `pytest -x`
C. `pytest --lf`
D. `pytest -k failed`

*Answer:* C. `pytest --lf`. `--lf` (last failed) reruns only the recorded failures. `--ff` runs failures first but then the whole suite. `-x` still starts from the beginning and stops at the first failure. `-k failed` matches test names containing the word failed, which has nothing to do with results.

**Quiz:** A parametrized test has node ids `test_pad[left]` and `test_pad[right]`. Only `right` fails in CI. Which command runs just that case?
A. `pytest tests/test_text.py::test_pad`
B. `pytest 'tests/test_text.py::test_pad[right]'`
C. `pytest -m right`
D. `pytest -k pad --lf`

*Answer:* B. `pytest 'tests/test_text.py::test_pad[right]'`. Parameters are part of the node id in square brackets; quote it so the shell does not treat the brackets as a glob. The bare function id runs both cases, `-m` selects by marker not parameter, and `--lf` depends on your local cache, which knows nothing about CI's failures.

## Lesson 6: Writing the test that proves your fix

An issue reports that `pad_to([7], 3)` returns `[7, 0]` instead of `[7, 0, 0]`. The fix is one character. The maintainer's first review comment will be: where is the test? A **regression test** is a test that fails on the code with the bug and passes with the fix, so the bug cannot come back unnoticed (a regression is behavior that used to work and breaks again). It is the test to point reviewers at in your PR description, and the natural home for the small script that first reproduced the bug.

Put it where the project expects it. Most projects mirror the source layout, so `src/toyml/text.py` is tested in `tests/test_text.py`; open the neighbouring test files and copy their naming and style. Fixtures shared by several test files live in a `conftest.py` file, and the pytest docs show that fixtures defined there are available to every test module in that directory.

```
# src/toyml/text.py (with the bug)
def pad_to(tokens, length, pad_id=0):
    """Right-pad tokens with pad_id so the result has exactly `length` items."""
    if len(tokens) > length:
        raise ValueError(f"sequence of {len(tokens)} tokens is longer than {length}")
    return tokens + [pad_id] * (length - len(tokens) - 1)
```
*The toy project from lesson 5 gains a text helper with an off-by-one: it pads one item short.*

A pytest test has three parts: arrange the inputs, act by calling the code, and assert with a plain `assert`. pytest [rewrites assert statements](https://docs.pytest.org/en/stable/how-to/assert.html) in the test modules it collects before running them, so a failure shows both sides, not just `AssertionError`. To cover edge cases without copying the test, `@pytest.mark.parametrize` runs one function per row of arguments. Pick rows that sit where bugs hide: empty input, one element, exactly at the boundary. Give them readable `ids`; without them the node ids are `test_pad_to[tokens0-3-expected0]`.

```
# tests/test_text.py
import pytest

from toyml.text import pad_to


@pytest.mark.parametrize(
    "tokens, length, expected",
    [
        ([], 3, [0, 0, 0]),
        ([7], 3, [7, 0, 0]),
        ([7, 8, 9], 3, [7, 8, 9]),
    ],
    ids=["empty", "one", "full"],
)
def test_pad_to(tokens, length, expected):
    assert pad_to(tokens, length) == expected
```
*One test function, three node ids: `test_pad_to[empty]`, `test_pad_to[one]` and `test_pad_to[full]`.*

**Predict:** Run the three cases against the buggy line `[pad_id] * (length - len(tokens) - 1)`. Which ones fail?

*Answer:* **`empty` and `one` fail; `full` passes.** For `full` the count is 3 minus 3 minus 1, which is -1, and Python treats a negative repeat count as 0 (an empty list), so the buggy code returns the right answer. A test with only the boundary case would pass on the bug. Choose cases that exercise the broken path, and check that the test really fails first.

**Animation: The same three cases against the buggy and the fixed line**
1. Case `empty` on the buggy line: the repeat count is 3 minus 0 minus 1, which is 2, so the result is one pad short.
2. Case `one`: count 1, result `[7, 0]`. pytest's rewritten assert shows both lists and adds: Right contains one more item: 0.
3. Case `full`: count -1, and a negative repeat gives an empty list, so the bug is invisible here. 2 failed, 1 passed.
4. With the fix, `empty` gets count 3 and the right answer.
5. All three cases pass on the fixed code. Failing before and passing after is what makes this a regression test.

The key discipline: show the test failing without the fix. With both the fix and the new test uncommitted, `git stash push src/toyml/text.py` sets aside only the fix (`git stash` saves changes and restores the files to the last commit). Run the test: it must fail. `git stash pop` brings the fix back. Run again: it must pass. Say in the PR description that you did this.

```
$ git stash push src/toyml/text.py
Saved working directory and index state WIP on main: 5e1f187 toy project
$ pytest -q tests/test_text.py
FAILED tests/test_text.py::test_pad_to[empty] - assert [0, 0] == [0, 0, 0]
FAILED tests/test_text.py::test_pad_to[one] - assert [7, 0] == [7, 0, 0]
2 failed, 1 passed in 0.01s
$ git stash pop
$ pytest -q tests/test_text.py
3 passed in 0.00s
```
*The same test file under pytest 9.2, run against the code without and with the fix.*

Expected errors get their own test. `pytest.raises(ValueError, match=...)` passes only if the block raises that exception type (or a subclass), and `match` is a regular expression searched in the exception's message with `re.search`. Floats need a tolerance: `pytest.approx` by default treats numbers within a relative tolerance of 1e-6 (one part in a million) as equal, because exact float equality is brittle.

```
def test_pad_to_rejects_too_long():
    with pytest.raises(ValueError, match="longer than 2"):
        pad_to([7, 8, 9], 2)


def test_cross_entropy_of_one_half():
    assert -math.log(0.5) == pytest.approx(0.6931, rel=1e-4)
```
*`match` checks the message too, so a ValueError raised for a different reason does not satisfy the test.*

A **fixture** is a function marked `@pytest.fixture`; a test asks for it by naming it as a parameter, and pytest calls it and passes in the result. By default its scope is `function`, so every test gets a fresh one. Other scopes are `class`, `module`, `package` and `session`: one instance shared by all tests in that unit, faster for expensive setup but shared, which is exactly how the order-dependent flake in lesson 8 arises. Two built-in fixtures matter most: `tmp_path`, a temporary directory unique to each test, and `monkeypatch`, which sets attributes or environment variables and undoes every change after the test.

```
# tests/test_config.py   (load_vocab_size reads TOYML_VOCAB_SIZE, else counts words)
import os

import pytest

from toyml.config import load_vocab_size


@pytest.fixture
def vocab_file(tmp_path):  # tmp_path: a fresh directory for each test
    path = tmp_path / "vocab.txt"
    path.write_text("a\nb\nc\n")
    return path


def test_reads_file(vocab_file):
    assert load_vocab_size(vocab_file) == 3


def test_env_override(vocab_file, monkeypatch):
    monkeypatch.setenv("TOYML_VOCAB_SIZE", "50")  # undone after this test
    assert load_vocab_size(vocab_file) == 50


def test_env_is_clean_again():
    assert "TOYML_VOCAB_SIZE" not in os.environ
```
*All three tests pass in order: the third one proves `monkeypatch` removed the variable. No test touches a real file or your shell's environment.*

Last check: did the new test reach the code you changed? Coverage tools record which lines ran during the tests. With pytest-cov, `pytest --cov=toyml --cov-report=term-missing` prints, per file, the statement count, the misses and the **line numbers** that never ran ([term-missing report](https://pytest-cov.readthedocs.io/en/latest/reporting.html)). With only the parametrized test, `text.py` showed 4 statements, 1 missed, 75 percent, missing line 4: the `raise` branch. Adding the `pytest.raises` test brought it to 100 percent.

**Animation: What coverage sees in text.py, and what it misses**
1. The three parametrized cases run the `def`, the `if` and the `return`, but never the `raise`: 75 percent, missing line 4.
2. Adding the `pytest.raises` test runs the `raise` and checks its message: 4 of 4 statements, 100 percent.
3. Two weak tests on the buggy code: one calls `pad_to([7], 3)` with no assert, one expects any ValueError. Coverage is 100 percent and both pass, with the bug still there.

> **warn:** 100 percent line coverage does not mean the behavior is checked. Coverage records which lines ran, not whether any assert looked at the result: the assertion-free test reached every line of the buggy function and passed. [Coverage.py](https://coverage.readthedocs.io/en/latest/) measures statement coverage by default and can also measure branch coverage (`coverage run --branch`, or `--cov-branch` in pytest-cov), but neither replaces a test that fails on the bug.

> **key:** A regression test fails on the buggy code and passes on the fixed code, and you have watched it do both. Put it next to the existing tests, cover the edge cases where the bug lives, and use coverage only to confirm the new code path ran.

**Quiz:** Which test would a maintainer accept as the regression test for the `pad_to` fix?
A. A parametrized test with `empty` and `one` cases that you ran against the code with the fix stashed (it failed) and with the fix applied (it passed)
B. A test that calls `pad_to([7], 3)` and checks that no exception is raised
C. A test with only the `full` case, because it is the most realistic input
D. Any test that raises line coverage of `text.py` to 100 percent

*Answer:* A. A parametrized test with `empty` and `one` cases that you ran against the code with the fix stashed (it failed) and with the fix applied (it passed). Only the first is shown to fail without the fix. The no-exception test and the `full` case both pass on the buggy code, and coverage can reach 100 percent without checking any result.

**Quiz:** A fixture with `scope="module"` returns a dict, and two tests in that module add keys to it. What follows?
A. pytest copies the dict for each test, so nothing changes
B. pytest raises an error, because module fixtures cannot be mutable
C. The fixture runs once per test anyway, because scope only affects teardown
D. Both tests share one dict, so each can see the other's keys and results can depend on test order

*Answer:* D. Both tests share one dict, so each can see the other's keys and results can depend on test order. A module-scoped fixture is created once and the same object is passed to every test in the module. Mutating it creates exactly the shared state that makes tests order dependent. Use the default function scope for anything tests change.

## Lesson 7: Why flaky tests ruin big suites: the probability

A **flaky test** sometimes passes and sometimes fails on the same code. Google's testing blog defines a flaky result as a test that exhibits both a passing and a failing result with the same code. The pytest docs explain why they are poisonous in CI: if a failure no longer reliably means the change broke something, developers stop trusting failures and start overlooking real ones.

Start small. One test flakes with probability $p = 0.001$ per run: it fails one run in a thousand for no reason. Harmless alone. Now put $N = 1{,}000$ such tests in a suite and require all of them to pass.

**Predict:** Assume each of 1,000 tests flakes independently with probability 0.1 percent per run, and the code has no bugs. Roughly what fraction of CI runs come back fully green?

*Answer:* Only about **37 percent**. Each test passes with probability $1 - 0.001 = 0.999$, and because the tests are independent, the chance that all of them pass is the product of 1,000 such factors: $(1-0.001)^{1000} \approx 0.368$. The expected number of flaky failures per run is $N \times p = 1000 \times 0.001 = 1$, because each test adds $p$ failures on average, so most runs are red even though nothing is wrong.

$$
P(\text{suite green}) = (1-p)^{N} \approx e^{-Np} \qquad\qquad P(\text{test reported failed with } r \text{ reruns}) = p^{\,r+1}
$$
*Simplified model: each test flakes independently with the same probability p. Real flakiness clusters in a few tests and correlates (for example, a slow runner slows many tests at once).*

In words: the suite is green only if all $N$ tests pass, and each passes with probability $1-p$, so you multiply $N$ copies of $1-p$. For small $p$ this is close to $e^{-Np}$. Any positive number equals $e$ raised to its natural log, so $(1-p)^{\,N} = e^{N \ln(1-p)}$, and for small $p$ the natural log of $1-p$ is about $-p$ (the first term of its Taylor series), which gives $e^{-Np}$. That is why the green chance falls exponentially as the suite grows, and why $Np$ is the number to watch: $Np = 1$ gives $e^{-1} = 1/e \approx 0.37$.

The second formula is about **automatic reruns**, for example the pytest-rerunfailures plugin's `--reruns r` option (lesson 8): a failed test is run again up to $r$ more times and reported failed only if all $r+1$ attempts fail, which for independent attempts has probability $p^{r+1}$.

**Animation: Chance a bug-free suite comes back green**
1. At p = 0.1 percent, green probability decays exponentially with suite size: 0.905 at 100 tests, 0.819 at 200, 0.368 at 1,000 and 0.0067 at 5,000.
2. At Google's reported 1.5 percent flaky rate, 1,000 tests give an expected 15 flaky failures per run (the blog's own arithmetic) and essentially never a green run: $0.985^{1000} \approx 2.7 \times 10^{-7}$.
3. One automatic rerun means a test is reported failed only if it fails twice: per-test rate $0.015^2 = 2.25 \times 10^{-4}$, and 1,000 tests are green 79.9 percent of the time.
4. Two reruns: per-test rate $3.4 \times 10^{-6}$ and the suite is green 99.7 percent of the time. Reruns are powerful against noise. The next scene shows their price.

Reruns hide noise, but they also hide real bugs that fail only sometimes, such as a **race condition**: a bug whose outcome depends on the timing of threads or processes. Suppose your change introduces a race that makes a test fail with probability $q$ per run. With $r$ reruns it is reported only if every attempt fails, probability $q^{r+1}$.

**Animation: Chance an intermittent real bug (q = 0.3) turns CI red**
1. Without reruns, a race that fails 30 percent of runs turns CI red 30 percent of the time.
2. Each rerun multiplies by 0.3: 0.09, then 0.027, then 0.0081. With 3 reruns the real bug gets through over 99 percent of the time.

> **warn:** Retrying until green is not fixing. The same math that removes noise also removes signal from real intermittent bugs, and concurrency bugs are exactly the ones that fail intermittently. Google's post makes a related point about its own fail three times in a row policy: it reduces false positives but encourages developers to ignore flakiness and delays finding real breakages.

The scale is real. Google reported (2016) that about 1.5 percent of all test runs gave a flaky result, that almost 16 percent of their tests had some level of flakiness, and that about 84 percent of observed pass to fail transitions in CI (a test that passed in one run and failed in the next) involved a flaky test. So when your PR goes red in a test you did not touch, flakiness is a serious hypothesis, but one you must check, not assume.

> **key:** Small flake rates multiply across big suites: $P(\text{green}) = (1-p)^{\,N}$. Reruns buy back greens at the cost of hiding intermittent real failures. Fixing the flaky test is the only option without that cost.

**Quiz:** A project has 400 tests, each flaking independently at 0.5 percent per run. About what fraction of bug-free CI runs are fully green?
A. About 13 percent
B. About 98 percent
C. About 50 percent
D. About 0.5 percent

*Answer:* A. About 13 percent. $(1-0.005)^{400} = 0.995^{400} \approx e^{-2} \approx 0.135$. The expected number of flaky failures per run is $400 \times 0.005 = 2$, so most runs have at least one.

**Quiz:** A maintainer proposes `--reruns 3` globally to fix red CI. Which concern is most serious?
A. Reruns make pytest exit with code 5
B. A real race condition that fails 50 percent of runs would be reported only $0.5^4 = 6.25$ percent of the time
C. Reruns are not supported on GitHub Actions
D. Reruns change the order tests are collected in

*Answer:* B. A real race condition that fails 50 percent of runs would be reported only $0.5^4 = 6.25$ percent of the time. With 3 reruns a test is reported failed only if all 4 attempts fail. For a real intermittent bug with $q = 0.5$, that is $0.5^4 = 0.0625$, so about 94 percent of runs would be green despite the bug.

## Lesson 8: Diagnosing and fixing flaky tests: order, state and timing

The pytest docs give the root cause in one sentence: a flaky test usually relies on some system state that is not being appropriately controlled. The common forms:

- **Order dependence**: a test relies on data left by another test, or another test fails to clean up. It appears when tests run in a different order or in parallel (pytest-xdist splits tests across processes).
- **Shared global state**: module-level dicts, environment variables, the current directory, files at fixed paths.
- **Overly strict assertions**: exact float comparisons or tight timing limits (`assert elapsed < 0.1`).
- **Threads and randomness**: background threads not joined at teardown (the cleanup step after a test finishes); unseeded random numbers.

```
# tests/test_cache.py  (flaky: order dependent)
REGISTRY = {}

def test_register():
    REGISTRY["relu"] = lambda x: max(x, 0)
    assert "relu" in REGISTRY

def test_lookup():
    assert REGISTRY["relu"](-2) == 0   # needs test_register first
```
*The toy project from lesson 5. It passed in the default order and failed when `test_lookup` ran alone.*

To expose the bug we shuffle the order with **pytest-randomly**, a plugin that runs tests in a random order chosen from a seed number, so the same seed replays the same order (details below). The fix is a **fixture** from lesson 6: with the default function scope, pytest builds it afresh for every test that names it as a parameter, so no test can see state another test left behind.

**Animation: Same code, different order, different result**
1. Default order (file order): `test_register` runs first and leaves `relu` in the module-level dict.
2. `test_lookup` then finds `relu` and passes. The suite is green, but only by luck of ordering.
3. pytest-randomly with `--randomly-seed=2` shuffles the order so that `test_lookup` runs first, finds an empty dict and raises KeyError.
4. Across seeds 1 to 8, seeds 2, 5 and 8 failed: the test is flaky under random order, and the seed reproduces it exactly.
5. After the fix (a fixture builds fresh state per test), both orders pass: no test reads state another test wrote.

**pytest-randomly** shuffles test order (by module, then class, then function), prints the seed it used (`Using --randomly-seed=...`), and resets Python's `random.seed()` before each test to a value derived from that seed. Pass `--randomly-seed=1234` to replay an exact order, or `-p no:randomly` to turn it off. **pytest-random-order** is a similar plugin. Running the suite in random order on purpose exposes order dependence before CI's parallel workers do.

```
import pytest

@pytest.fixture
def registry():
    reg = {}                               # fresh state per test
    reg["relu"] = lambda x: max(x, 0)
    return reg

def test_register(registry):
    assert "relu" in registry

def test_lookup(registry):
    assert registry["relu"](-2) == 0
```
*The fix: replace module-level state with a fixture. pytest builds a new `registry` for each test that asks for it. For temp files and environment variables, use the built-in `tmp_path` and `monkeypatch` fixtures from lesson 6.*

**Animation: Triage: is this CI failure real or flaky?**
1. Start from the node id in the CI log and run exactly that test locally, on the merged code with CI's Python and dependency versions (lesson 4 shows how to get each).
2. Fails every time: deterministic, most likely a real failure caused by your change. Fix it; do not rerun CI hoping for green. (A test that needs state from another test, like `test_lookup`, also fails alone, so confirm it passes on `main`.)
3. Passes alone but failed in CI: rerun with its neighbours, the seed CI printed, or `-n` workers like CI. Failing now points to order or leftover state.
4. Still passes: run it many times in a loop. Occasional failures point to timing, threads, unseeded randomness or the environment (CI machines are often slower than laptops).

The bottom branch of the triage, worked through. A test starts a background thread and then guesses how long it needs: it sleeps 0.1 s and asserts the work is done. On a fast laptop it usually is. On a slow or busy runner it is not. To make that visible on one machine, the worker below sleeps a random 20 to 120 ms, a simplified stand-in for work whose speed varies.

```
def start_worker(results, done=None):
    def work():
        time.sleep(random.uniform(0.02, 0.12))  # stand-in for work whose speed varies
        results.append("done")
        if done is not None:
            done.set()

    t = threading.Thread(target=work)
    t.start()
    return t


def test_worker_sleep():  # flaky: guesses how long the work takes
    results = []
    start_worker(results)
    time.sleep(0.1)
    assert results == ["done"]


def test_worker_event():  # fixed: waits for the signal, with a timeout
    results, done = [], threading.Event()
    t = start_worker(results, done)
    assert done.wait(timeout=5), "worker did not finish within 5 s"
    t.join()
    assert results == ["done"]
```
*The fix replaces the guess with a signal. A [`threading.Event`](https://docs.python.org/3/library/threading.html) is set by the worker; `wait(timeout=5)` returns True as soon as it is set, or False after 5 s, so a hang still fails loudly.*

```
$ pytest -q -p no:randomly --count 100 -k sleep
24 failed, 76 passed, 100 deselected in 10.81s

$ pytest -q -p no:randomly --count 100 -k event
100 passed, 100 deselected in 7.79s
```
*[pytest-repeat](https://github.com/pytest-dev/pytest-repeat)'s `--count 100` runs each selected test 100 times; `-p no:randomly` turns off pytest-randomly, which is installed in this project. A shell loop over the node id works too. The first failing run showed `assert [] == ['done']`.*

How much does 0 of 100 prove? Use lesson 7's model with the measured rate $p = 0.24$. If the fix changed nothing, 100 clean runs in a row would have probability $0.76^{100} \approx 1.2 \times 10^{-12}$, so the fix almost certainly worked. The same loop says little about a rare flake: at $p = 0.001$, 100 clean runs happen $0.999^{100} \approx 90$ percent of the time with no fix at all. The loop count must grow like $1/p$; seeing a flake at least once with 95 percent confidence takes $n$ runs with $(1-p)^n \le 0.05$, that is $n \ge \ln 0.05 / \ln(1-p)$, about 3,000 at $p = 0.001$.

Mitigations, roughly from best to worst: fix the test (fixtures, `pytest.approx` to compare floats within a small tolerance, waiting on events instead of sleeping, joining threads at teardown); rewrite it at a lower level or delete it if other tests cover the behaviour, as the pytest docs suggest; and only as a stopgap, **rerun** (pytest-rerunfailures: `--reruns 3`, or `@pytest.mark.flaky(reruns=3)` on one test) or **quarantine** (keep running the test but stop its result from failing the suite) with `@pytest.mark.xfail(strict=False)`: xfail marks a test as expected to fail, and `strict=False` means a surprise pass does not fail the run either. The docs call this rather dangerous to use permanently.

> **warn:** Do not add `@pytest.mark.flaky` or `xfail` to a test your PR broke. Maintainers read that as hiding a failure. If you believe a failure is pre-existing flakiness, show evidence: the same test failing on `main` or on other PRs, or a seed that reproduces it without your change.

> **key:** Flaky means uncontrolled state. Reproduce with the exact node id, order seed and loop count, find the state, and control it with a fixture. Reruns and quarantine are temporary and cost real signal.

**Quiz:** A test passes alone, passes in file order, but fails about one run in five under `pytest -n 4` (pytest-xdist). Locally with `-p randomly` it also fails for some seeds. What is the most likely cause?
A. The test is too slow and xdist times it out
B. It depends on state another test sets up or leaves behind, so it breaks when the order or the worker process changes
C. xdist uses threads, which makes Python tests nondeterministic
D. Exit code 5 from xdist workers

*Answer:* B. It depends on state another test sets up or leaves behind, so it breaks when the order or the worker process changes. Failing under reordering and under parallel workers is the signature of order or state dependence. The pytest docs note that xdist spawns processes, not threads, and that tests relying on data from a previous test break when that test is on a different worker.

**Quiz:** Your PR adds a feature, and an unrelated-looking test `test_download_retry` fails in CI once. Which response is best?
A. Add `@pytest.mark.flaky(reruns=5)` to the test in your PR
B. Push an empty commit until CI goes green
C. Run the node id locally on the merged branch; if it passes, check whether it also fails on `main` or other PRs and mention that evidence in the PR
D. Set `fail-fast: false` in the workflow

*Answer:* C. Run the node id locally on the merged branch; if it passes, check whether it also fails on `main` or other PRs and mention that evidence in the PR. Gather evidence before labelling a failure flaky: reproduce on the merged code, then look for the same failure without your change. Silencing or repeatedly re-running a test you may have broken is exactly how real regressions get merged.

**Quiz:** A teammate "fixes" `test_worker_sleep` by changing `time.sleep(0.1)` to `time.sleep(1.0)`. What is the best review comment?
A. It is still a guess: it slows every run by a second and fails again on a runner slow enough; wait on an Event with a timeout instead
B. Good fix: one second is longer than any work can take
C. It is fine as long as `--reruns 3` is also added
D. Mark the test `xfail` instead, since timing tests cannot be fixed

*Answer:* A. It is still a guess: it slows every run by a second and fails again on a runner slow enough; wait on an Event with a timeout instead. A longer sleep lowers the failure rate but keeps the race, and costs a second on every run. Waiting on a signal ends as soon as the work is done and fails only on a real hang. Reruns (lesson 7) and xfail hide the problem instead of removing it.

## Lesson 9: Tests in compiled and GPU projects: CTest, GoogleTest, gated jobs

The CI log of a C++ project ends with `4 - RingTest.FrontAfterWrap (Failed)`. There is no pytest node id to copy. Projects that build with CMake, like those in the course on building from source, register their tests with CMake and run them with **CTest**, CMake's test driver, from the build directory. The skills from lessons 5 and 8 carry over; only the commands change.

Tests get into CTest in two ways. `enable_testing()` plus `add_test()` registers any command as a test. For GoogleTest, Google's C++ test framework, CMake's [GoogleTest module](https://cmake.org/cmake/help/latest/module/GoogleTest.html) offers `gtest_discover_tests()` (since CMake 3.10): it asks the compiled test executable to list its tests and creates one CTest test per GoogleTest case, and adding a test does not require re-running CMake. CTest's exit code is 0 only if every test passed.

```
cmake_minimum_required(VERSION 3.16)
project(ringbuf CXX)
set(CMAKE_CXX_STANDARD 17)

include(FetchContent)
FetchContent_Declare(googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.17.0.zip)
FetchContent_MakeAvailable(googletest)

enable_testing()
add_executable(ring_test ring_test.cc)
target_link_libraries(ring_test GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(ring_test)
```
*A toy project: a ring buffer header and one GoogleTest file, with GoogleTest downloaded at configure time as in its CMake quickstart.*

In GoogleTest, `TEST(Suite, Name)` defines a test; `TEST_F(Fixture, Name)` uses a **test fixture** class whose `SetUp()` and `TearDown()` run around each test (the `_F` stands for fixture). Assertions come in pairs. `EXPECT_*` records a nonfatal failure and the test continues; `ASSERT_*` records a fatal failure and aborts the current function. The [primer](https://google.github.io/googletest/primer.html) says to usually prefer `EXPECT_*`, which reports more failures per run, and use `ASSERT_*` when continuing makes no sense, such as checking a size before indexing.

```
TEST(RingTest, StartsEmpty) {
  Ring r(3);
  EXPECT_EQ(r.size(), 0u);
}

TEST(RingTest, SizeCapsAtCapacity) {
  Ring r(3);
  for (int i = 0; i < 5; ++i) r.push(i);
  EXPECT_EQ(r.size(), 3u);
}

TEST(RingTest, FrontBeforeWrap) {
  Ring r(3);
  r.push(10);
  r.push(11);
  EXPECT_EQ(r.front(), 10);
}

TEST(RingTest, FrontAfterWrap) {
  Ring r(3);
  for (int i = 0; i < 5; ++i) r.push(i);  // holds 2, 3, 4
  ASSERT_EQ(r.size(), 3u);
  EXPECT_EQ(r.front(), 2);
}
```
*Four GoogleTest cases for a 3-slot ring buffer that overwrites its oldest item when full. The bug: `front()` returns `buf_[0]` instead of the oldest item.*

```
$ ctest --output-on-failure -j 2
1/4 Test #1: RingTest.StartsEmpty .............   Passed    0.00 sec
2/4 Test #2: RingTest.SizeCapsAtCapacity ......   Passed    0.00 sec
3/4 Test #3: RingTest.FrontBeforeWrap .........   Passed    0.00 sec
4/4 Test #4: RingTest.FrontAfterWrap ..........***Failed    0.00 sec
Note: Google Test filter = RingTest.FrontAfterWrap
[ RUN      ] RingTest.FrontAfterWrap
ring_test.cc:26: Failure
Expected equality of these values:
  r.front()
    Which is: 3
  2
[  FAILED  ] RingTest.FrontAfterWrap (0 ms)

75% tests passed, 1 tests failed out of 4
The following tests FAILED:
	  4 - RingTest.FrontAfterWrap (Failed)
```
*CTest output (Start lines and paths trimmed). `--output-on-failure` prints the failing test's own output, `-j 2` runs two tests at a time. Note the Google Test filter line: CTest runs each discovered case as its own process.*

**Animation: Why FrontAfterWrap fails: the ring after five pushes**
1. Pushes 0, 1, 2 fill slots 0 to 2. `head_` wraps back to 0. The oldest item, 0, sits in slot 0.
2. Push 3 overwrites slot 0 (the oldest item, 0, is lost) and `head_` moves to 1.
3. Push 4 overwrites slot 1. The buffer holds 2, 3, 4 and the oldest, 2, is in slot 2, at `head_`.
4. The buggy `front()` returns slot 0, which holds 3: exactly the `Which is: 3` in the log. The fix reads slot (head_ + capacity - size) mod capacity, here slot 2.

Reproducing one failing case, with the pytest equivalent in brackets ([CTest manual](https://cmake.org/cmake/help/latest/manual/ctest.1.html), [GoogleTest advanced guide](https://google.github.io/googletest/advanced.html)):

- `ctest -R FrontAfterWrap`: run tests whose names match a regular expression (a node id or `-k`).
- `ctest --rerun-failed`: only the tests that failed last time, ignoring `-R` and other filters (`--lf`).
- `./ring_test --gtest_filter=RingTest.FrontAfterWrap`: run the binary directly; the filter is `:`-separated wildcard patterns on full names `Suite.Name` (a node id).
- `--gtest_repeat=1000`, or `ctest --repeat until-fail:1000`: loop to catch a flaky case (lesson 8's loop).
- `--gtest_shuffle`: random test order, to reveal dependencies between tests (pytest-randomly).

**Predict:** You fix `front()` in `ring.h` and immediately run `ctest --rerun-failed`. What does it report?

*Answer:* **Still failed.** CTest runs the test executables that are already built; it does not compile anything. CTest prints `0% tests passed, 1 tests failed out of 1`. After `cmake --build build -j 2` relinks `ring_test`, the same command prints `100% tests passed out of 1`, and the full suite `100% tests passed out of 4`.

```
$ ctest --test-dir build --rerun-failed --output-on-failure   # after editing ring.h
1/1 Test #4: RingTest.FrontAfterWrap ..........***Failed    0.00 sec
0% tests passed, 1 tests failed out of 1

$ cmake --build build -j 2
[ 90%] Building CXX object CMakeFiles/ring_test.dir/ring_test.cc.o
[100%] Linking CXX executable ring_test
$ ctest --test-dir build --rerun-failed --output-on-failure
1/1 Test #4: RingTest.FrontAfterWrap ..........   Passed    0.00 sec
100% tests passed out of 1
```
*Edit, rebuild, rerun: in compiled projects the rebuild is part of the loop.*

The same trap exists in Python packages with C++ or CUDA extensions, where Python tests drive compiled code. [PyTorch's contributing guide](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md) explains that an editable install (`pip install -e`) picks up edits to `.py` files without reinstalling, but you need to reinstall after modifying non-Python files such as `.cpp`, `.cu` or `.h`. Rerunning pytest without rebuilding tests the old binary.

GPU tests meet a different wall. Standard GitHub-hosted runners have no GPU; GitHub offers GPU-powered larger runners on its Team and Enterprise Cloud plans. So test suites mark GPU tests to [skip](https://docs.pytest.org/en/stable/how-to/skipping.html) when no GPU is present, and the CPU part runs everywhere. On a machine without a CUDA GPU, the CUDA test is skipped with its reason.

```
requires_cuda = pytest.mark.skipif(
    not torch.cuda.is_available(), reason="needs a CUDA GPU"
)


def test_matmul_cpu():
    a = torch.ones(2, 3)
    assert (a @ a.T).tolist() == [[3.0, 3.0], [3.0, 3.0]]


@requires_cuda
def test_matmul_cuda_matches_cpu():
    a = torch.randn(64, 64)
    torch.testing.assert_close((a.cuda() @ a.cuda()).cpu(), a @ a)

$ pytest -rs -q
.s
SKIPPED [1] tests/test_matmul.py:14: needs a CUDA GPU
1 passed, 1 skipped in 0.40s
```
*PyTorch 2.15 on a machine without a GPU. `-rs` lists skip reasons in the summary.*

Projects that own GPU machines register them as **self-hosted runners**. GitHub's [security hardening guide](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions) says self-hosted runners have no guarantee of a clean virtual machine per job, can be persistently compromised by untrusted code, and should almost never be used for public repositories, because any user can open a pull request. So public projects gate GPU jobs behind a maintainer: someone with write access reads the diff, then triggers the job, for example by adding a label. A `pull_request` workflow only reacts to labels if `labeled` is in its `types`; by default only `opened`, `synchronize` and `reopened` trigger it. A label is not a security boundary on its own: a `pull_request` run uses the workflow file from the PR's merge commit, so a fork can edit the condition away. Projects therefore also set fork runs to need approval for all external contributors (by default GitHub asks only for first-time contributors; this is the Approve workflows to run button from lesson 1), read changes to `.github/workflows/` before approving, and prefer ephemeral self-hosted runners that are wiped after each job.

```
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled]
jobs:
  cpu:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: python -m pip install -e ".[test]"
      - run: python -m pytest -q
  gpu:
    if: github.event.action == 'labeled' && github.event.label.name == 'run-gpu'
    runs-on: [self-hosted, linux, gpu]
    steps:
      - uses: actions/checkout@v6
      - run: python -m pip install -e ".[test]"
      - run: python -m pytest -q
```
*A sketch of label gating: the GPU job runs only when a maintainer adds `run-gpu`, so a later push needs a new label.*

**Animation: CPU jobs run on every push; the GPU job waits for a maintainer**
1. The contributor pushes. Both CPU jobs start on fresh hosted runners. The GPU job's `if:` is false for this `synchronize` event.
2. A job skipped by its condition reports Success, per GitHub's troubleshooting docs. The checks look green, but no GPU code ran.
3. A maintainer reviews the change and adds the `run-gpu` label. That `labeled` event runs the GPU job on the project's own machine.
4. If the GPU job fails, reproduce on a GPU machine with the node id from its log; if you have none, ask the maintainer for the log and to rerun after your fix.

> **warn:** Skipped is not passed. A GPU job skipped by its condition [reports Success](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks), and `pytest -rs` shows how many tests skipped on your machine. If your change touches GPU code, say in the PR that the GPU path was not run, and ask a maintainer to trigger the GPU job.

> **key:** Compiled projects: run tests with CTest from the build directory, narrow with `-R` or `--gtest_filter`, loop with `--gtest_repeat`, and rebuild before every rerun. GPU tests skip on machines without a GPU and run on maintainer-triggered self-hosted runners, so a green check is not GPU evidence.

**Quiz:** CI reports `4 - RingTest.FrontAfterWrap (Failed)`. In your build directory, which command reruns only that case through CTest with its output?
A. `ctest -L FrontAfterWrap`
B. `ctest -j 4`
C. `cmake --build build --target FrontAfterWrap`
D. `ctest -R FrontAfterWrap --output-on-failure`

*Answer:* D. `ctest -R FrontAfterWrap --output-on-failure`. `-R` selects tests whose names match a regular expression, and `--output-on-failure` prints the test's own output when it fails. `-L` matches test labels, not names, `-j` only sets parallelism, and there is no build target per test case.

**Quiz:** Your fork PR to a public ML library shows `gpu-tests` as skipped and every other check green. What is the most likely reason?
A. GPU tests are not supported by GitHub Actions at all
B. The GPU job runs on a self-hosted runner that the project only starts after a maintainer review, because untrusted fork code should not run there; until then its condition is false and it is skipped
C. Your PR changed no GPU code, so GitHub skipped it automatically
D. Skipped means the GPU tests passed quickly

*Answer:* B. The GPU job runs on a self-hosted runner that the project only starts after a maintainer review, because untrusted fork code should not run there; until then its condition is false and it is skipped. GitHub warns against running untrusted pull request code on self-hosted runners in public repositories, so projects gate those jobs behind a maintainer action. GitHub does support GPU runners (larger runners, self-hosted ones). A skipped job reports Success but ran nothing.

## Sources

- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions)
- [GitHub Docs: Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub Docs: Running variations of jobs in a workflow (matrix)](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/running-variations-of-jobs-in-a-workflow)
- [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [GitHub Docs: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [pytest: How to invoke pytest](https://docs.pytest.org/en/stable/how-to/usage.html)
- [pytest: Re-run failed tests and the cache (--lf, --ff, --sw)](https://docs.pytest.org/en/stable/how-to/cache.html)
- [pytest: Exit codes](https://docs.pytest.org/en/stable/reference/exit-codes.html)
- [pytest: Flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html)
- [pytest-randomly (README)](https://github.com/pytest-dev/pytest-randomly)
- [pytest-rerunfailures (README)](https://github.com/pytest-dev/pytest-rerunfailures)
- [Google Testing Blog: Flaky Tests at Google and How We Mitigate Them (2016)](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [pre-commit: documentation](https://pre-commit.com/)
- [Ruff: the Ruff formatter](https://docs.astral.sh/ruff/formatter/)
- [Black: the Black code style and stability policy](https://black.readthedocs.io/en/stable/the_black_code_style/index.html)
- [GitHub Docs: Re-running workflows and jobs](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/re-running-workflows-and-jobs)
- [GitHub Docs: Dependency caching](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows)
- [Nox documentation](https://nox.thea.codes/en/stable/)
- [pytest: How to write and report assertions](https://docs.pytest.org/en/stable/how-to/assert.html)
- [pytest: How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)
- [pytest-cov: Reporting](https://pytest-cov.readthedocs.io/en/latest/reporting.html)
- [CMake: ctest(1) manual](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
- [GoogleTest: Advanced topics (filter, repeat, shuffle)](https://google.github.io/googletest/advanced.html)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
