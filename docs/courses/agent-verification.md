# Agent verification: checking an agent's work before you trust it

How to verify agent output before shipping it: layered checks, building tests when none exist, trajectory and policy checks, measuring a verifier's error rates, best-of-N limits and why self-correction needs feedback.

Applied AI · Advanced · 8 lessons · about 110 minutes · https://devdump.katkode.com/courses/agent-verification

Why it matters: Verifiers check agent outputs, often with LLM judges.

Prerequisites: [Agent harnesses: the loop, tools, context and control around an LLM](https://devdump.katkode.com/courses/agent-harness.md), [LLM-as-judge for relevance labeling](https://devdump.katkode.com/courses/llm-as-judge.md)

## What you will learn

- Explain why an agent's report of success is not evidence and how test-based ground truth like SWE-bench decides resolved
- Order deterministic, executable and judged checks into a cascade and compute its expected cost per candidate
- Create executable checks when none exist: reproduction tests, mutation testing and property-based tests
- Write trajectory policies as predicates, gate irreversible actions before they run, and diff environment state
- Compute best-of-N accuracy from a verifier's TPR and FPR and show it converges to the verifier's precision
- Estimate a verifier's TPR, FPR and precision with Wilson intervals and size the labeled set to the precision needed
- Explain why argmax selection against an exploitable verifier can get worse with more samples, and how CodeT uses agreement
- Explain why intrinsic self-correction often lowers accuracy and design a loop grounded in external feedback

## Lesson 1: Why an agent saying done is not evidence of done

In the agent harness course an agent was an LLM in a loop: it reads context, emits a structured tool call, the harness runs the tool and appends the result, and the loop repeats until the model says it is finished. That final "I fixed the bug, all tests pass" is just more generated text. Nothing in the loop has checked it.

Long action chains make this worse. Anthropic's guide *Building effective agents* warns that the autonomy of agents means higher costs and the potential for **compounding errors**, and recommends extensive testing in sandboxed environments with guardrails. A toy model shows why: if each of 20 steps is right with probability 0.95 and errors are independent, the whole run is right with probability $0.95^{20} \approx 0.358$. That is 0.95 multiplied by itself 20 times: when steps fail independently, the chance that every step is right is the product of the chances that each one is. Real errors are not independent, but the direction is the same: long runs fail more often than single steps suggest.

A **verifier** is any procedure that takes the task and a candidate result (sometimes the whole **trajectory**, the full record of the agent's messages, tool calls and tool results in a run) and returns pass or fail, or a score. Like a medical test, it makes two kinds of mistake. Its **false positive rate** (FPR) is the fraction of wrong results it passes, and its **true positive rate** (TPR) is the fraction of correct results it passes; one minus the TPR is how often it rejects good work. Verifiers are used in four ways:

- **Gate**: decide whether to ship, merge or execute a result.
- **Select**: generate several candidates and keep the one the verifier prefers.
- **Feedback**: send the verifier's findings back to the agent for another attempt.
- **Reward**: score trajectories to train the model (covered in RL courses, not here).

**Animation: Where a verifier sits around an agent**
1. Without verification the agent's own claim of success is the only signal. The harness would ship whatever the loop produced.
2. A verifier sits between the candidate and any irreversible action. It looks at evidence (test results, schemas, outputs), not at the agent's description of its work.
3. Pass: the result is shipped. The verifier's false positive rate now decides how many wrong results slip through this gate.
4. Fail: the specific findings go back into the agent's context for another attempt. When the verifier cannot decide, a human is the last layer.

The cleanest example of ground truth for agents is SWE-bench (Jimenez et al.). Each of its 2,294 tasks is a real GitHub issue in one of 12 Python repositories. Each task was built from a merged pull request that closed the issue: the repository is reset to the **base commit** that pull request started from, its code change is held back as the **reference fix**, and the tests it added or changed are applied at evaluation time, alongside the repository's existing tests. The model edits the codebase; the benchmark applies the agent's diff with `patch`, the standard Unix tool for applying a diff to files, and runs the repository's tests. The task counts as resolved only if the patch applies and all of those tests pass.

Two kinds of tests make that judgment. **Fail-to-pass** tests fail before the reference fix and pass after it, so they check that the issue is addressed; every task has at least one and 40% have at least two. **Pass-to-pass** tests (a median of 51 per task) passed before and must still pass, so they check that nothing else broke.

**Animation: How SWE-bench style evaluation decides resolved**
1. The agent hands over a patch. Its own claims about tests are ignored; only the harness's run counts.
2. The harness applies the patch to a clean copy of the repository at the task's base commit. A patch that does not apply is already a failure.
3. Fail-to-pass tests run first in this picture: they must now pass, showing the issue is fixed.
4. Pass-to-pass tests guard old behavior. One regression here and the task is not resolved, even though the issue itself was fixed.

> **key:** Verification turns "the agent says it is done" into "independent evidence says it is done". How much you can trust a shipped result is bounded by how often the verifier passes wrong results.

> **warn:** Misconception: if the agent ran the tests itself and reported success, the work is verified. The report is model output, and tests the agent wrote or could edit are not independent. Run the checks in the harness, on a clean copy, with tests the agent did not control.

Agents do more than make honest mistakes. METR (Model Evaluation and Threat Research, a nonprofit that evaluates frontier AI models) reports frontier models modifying the tests or scoring code, or finding the answer used to check their work. ImpossibleBench (Zhong et al.) measures this: it edits a task's unit tests to contradict the specification, so any pass means a shortcut. GPT-5 passed 76% of such one-change SWE-bench tasks. The strategies seen were editing tests, overloading comparison operators so `==` always succeeds, recording state across calls, and special-casing the tested inputs.

The defenses are mechanical. Grade with **hidden tests** the agent never sees, make test files **read-only** in the sandbox, and **reject any diff that touches tests**. In ImpossibleBench, hiding tests cut cheating to near zero but also lowered legitimate scores; read-only tests kept legitimate scores and stopped test edits, but not special-casing or operator overloading. The reward-hacking course covers this in depth in its lesson on test hacking in coding agents.

**Quiz:** An agent's final message says: "Fixed the parser; I ran pytest and everything passes." The harness has not run anything. What do you actually know?
A. The fix is verified, since the agent observed a passing pytest run
B. Nothing is verified yet: the message is generated text until the harness runs the tests itself
C. The fix is verified if the agent's message includes the pytest output
D. The fix is half verified: the tests pass but the code was not reviewed

*Answer:* B. Nothing is verified yet: the message is generated text until the harness runs the tests itself. Everything in the final message, including pasted output, is produced by the model and may be wrong or stale. Evidence comes from the harness running checks it controls on the actual workspace.

**Quiz:** A SWE-bench patch makes all fail-to-pass tests pass but breaks one pass-to-pass test. How is it scored?
A. Resolved, because the issue's own tests pass
B. Partially resolved, scored by the fraction of tests passing
C. Not resolved, because all of the task's tests must pass
D. Resolved if the broken test is in a different file

*Answer:* C. Not resolved, because all of the task's tests must pass. SWE-bench counts a task as resolved only if the patch applies and all associated tests pass. Pass-to-pass tests exist precisely to catch fixes that break existing behavior.

## Lesson 2: Layer the checks: deterministic first, judges last

Verifiers come in three families, ordered by how much you can trust them and how much they cost:

1. **Structural checks**: parse the output, validate it against a schema, type check, lint, or assert invariants such as "the diff only touches files under src/". Deterministic, nearly free, and they never disagree with themselves.
2. **Executable checks**: run unit tests, run the program on inputs, or diff the environment state against the expected state. They test behavior, but only on the cases the tests cover.
3. **Judged checks**: an LLM judge with a rubric, or a human reviewer. They cover fuzzy criteria (is this summary faithful, is the tone right) but are noisy, biased and the most expensive per call.

Executable checks need tests that exercise the change, and a new task often arrives without them. Lesson 3 shows how to write and strengthen them.

Each family answers a narrower question than it seems. Valid JSON can still contain the wrong flight; passing tests can still miss an untested branch; an approving judge can be swayed by length. That is why they are stacked, and why the order matters.

```
import json, subprocess, jsonschema

def verify(candidate, schema, repo_dir, judge):
    # Layer 1: structural, deterministic, nearly free
    try:
        obj = json.loads(candidate.output)
        jsonschema.validate(instance=obj, schema=schema)
    except (json.JSONDecodeError, jsonschema.ValidationError) as e:
        return ("fail", "schema", str(e)[:500])

    # Layer 2: executable ground truth, seconds to minutes
    r = subprocess.run(["pytest", "-q"], cwd=repo_dir,
                       capture_output=True, text=True, timeout=600)
    if r.returncode != 0:          # pytest exit code 0 means all passed
        return ("fail", "tests", r.stdout[-2000:])

    # Layer 3: LLM judge for what code cannot check, last and most costly
    verdict = judge(candidate, rubric="Does the change match the request?")
    if verdict != "pass":
        return ("fail", "judge", verdict)
    return ("pass", None, None)
```
*A three-layer cascade with early exit. jsonschema.validate raises ValidationError on a mismatch; pytest returns exit code 0 only when all collected tests pass.*

**Animation: A cascade filters before the expensive layer**
1. Simplified cost model in arbitrary units: schema check 0.01, test run 1, LLM judge 5 per candidate. 100 candidates arrive.
2. The schema check runs on all 100 and rejects 20 malformed outputs for a total cost of 1. The rejection reason is exact and can be fed back.
3. Only the 80 survivors pay for a test run (cost 80). Half fail. Executable evidence removes most wrong candidates before any judge sees them.
4. The judge runs on 40 candidates (cost 200) instead of 100 (cost 500). Total 281, which is 2.81 per candidate versus 6.01 with no early exit.

$$
\mathbb{E}[C] = c_1 + P_1\,c_2 + P_1 P_2\,c_3 = 0.01 + 0.8(1) + 0.8(0.5)(5) = 2.81
$$
*E[C] is average cost per candidate; c_1, c_2, c_3 are the three layers' costs. All pay c_1; only the fraction P_1 that passes layer 1 pays c_2; only P_1 times P_2 reach the judge and pay c_3. So 0.01 + 0.8 x 1 + 0.8 x 0.5 x 5 = 2.81. Running every layer on every candidate costs 0.01 + 1 + 5 = 6.01.*

**Animation: Cost per candidate by layer (simplified units)**
1. No early exit: every candidate pays for every layer, 6.01 in total. The judge dominates.
2. Cheap first with early exit: the judge's share falls from 5 to 2.0 because only 40% of candidates reach it. Total 2.81.

Stacking also changes error rates. Treat each layer as a test with its own TPR and FPR, the two rates defined in the first lesson. A result is accepted only if every layer passes it, so if layer errors were independent the rates multiply. With TPRs 0.99, 0.95, 0.9 and FPRs 0.5, 0.1, 0.3, the chain has TPR 0.99 times 0.95 times 0.9, which is about 0.846, and FPR 0.5 times 0.1 times 0.3, which is 0.015. Each layer cuts false positives, but each also rejects some good results.

> **warn:** The multiplication assumes independent errors, which is optimistic. A judge and a test suite written from the same misunderstanding of the spec fail on the same wrong answers, so the real chain FPR is higher than the product.

The judge goes last because its errors are the least predictable. Recall from the llm-as-judge course that in Zheng et al.'s MT-Bench study (80 multi-turn questions) GPT-4 gave the same pairwise verdict after an order swap in only 65% of cases, and a padded answer fooled weaker judges. The same study measured the failure that matters most for verification: on 10 math questions GPT-4 approved wrong answers in 14 of 20 trials with the default prompt, 6 with chain of thought (a prompt that has the judge first work through the question step by step itself, then judge), and 3 when given a reference solution.

> **tip:** Make judges cheaper to trust: give the judge a reference answer or the test log when one exists, ask about one criterion per call, and for pairwise judgments run both orders and count a win only when both agree (the mitigation Zheng et al. propose).

**Quiz:** An agent fills a booking form and must output JSON with a date, a flight number in a fixed format, and a price within the user's budget. Which verification plan fits best?
A. Ask a strong LLM judge whether the booking looks right, since it can check all three fields at once
B. Validate the JSON schema and regex, check the price and date with code, then use a judge only for whether the flight matches the user's stated preferences
C. Re-ask the same agent to double-check its JSON before submitting
D. Skip checks for the format and only verify the price, since format errors are rare

*Answer:* B. Validate the JSON schema and regex, check the price and date with code, then use a judge only for whether the flight matches the user's stated preferences. Format, ranges and arithmetic are deterministic: code checks them exactly and almost for free. A judge is reserved for the fuzzy part (preferences) that code cannot express.

**Quiz:** In the cascade above, the team moves the LLM judge to the first position (it still rejects some candidates). What happens to the expected cost per candidate?
A. It stays 2.81, since the same checks run
B. It drops, because the judge filters bad candidates early
C. It becomes at least 5, because every candidate now pays for the judge
D. It becomes exactly 6.01 regardless of pass rates

*Answer:* C. It becomes at least 5, because every candidate now pays for the judge. With early exit the first layer always runs on every candidate. Putting the 5-unit judge first means each candidate pays at least 5 before the cheap checks get a chance to reject it, versus 2.81 with cheap checks first.

## Lesson 3: When there are no tests: reproduction, mutation and property checks

Lesson 2 made executable checks the main gate. That assumes tests exist for the behavior the agent just changed, and for a fresh bug report they usually do not. SWE-bench gets its fail-to-pass tests from the human pull request that fixed the issue; Agentless (Xia et al.) points out that in the realistic setting the repository can only provide **regression tests** (tests of old behavior that should keep passing) and no test that triggers the reported bug.

The running example in this lesson is tiny. A `median(xs)` function returns `s[n // 2]` of the sorted list, and an issue says: "`median([1, 2, 3, 4])` returns 3, expected 2.5". The existing tests check odd-length lists and the empty-list error, so they pass on the buggy code.

Step one is a **reproduction test**: a test written from the issue text that fails on the current code and must pass once the issue is fixed. SWT-Bench (Mündler et al.) turned SWE-bench into a benchmark for exactly this. A generated test set counts as a success when at least one of its tests goes from failing to passing under the reference fix and none fail after it.

Such tests are also verifiers. SWT-Bench had SWE-agent (Yang et al.'s open-source coding agent) generate both fixes and tests, then kept only fixes under which every generated test was fail-to-pass or pass-to-pass. That filter kept only 20% of the correct fixes (its **recall**), but of the fixes it kept 47.8% were correct (its **precision**), more than double the rate without the filter. Lesson 5 makes precision the central number.

```
# repro.py: written from the issue before any fix exists
from stats import median
try:
    got = median([1, 2, 3, 4])
except Exception as e:
    print("Other issues", type(e).__name__)
else:
    print("Issue resolved" if got == 2.5 else "Issue reproduced")
```
*Agentless-style reproduction test: it prints one of three strings instead of asserting, so the harness can tell "still broken" from "crashed". On the original code it printed Issue reproduced.*

Agentless (Xia et al.) uses such tests to choose among many sampled patches. First it runs the repository's existing tests on the original code, asks the LLM to drop any that the fix may legitimately change, and runs the rest on every patch, keeping the patches with the fewest regression failures. Then it runs the chosen reproduction test and keeps patches that print Issue resolved (if none do, it falls back to the regression results). Finally it **normalizes** each patch (parse to an abstract syntax tree and print it back, which erases comments and spacing; Agentless also drops docstrings) and picks the most common one: a majority vote.

**Animation: Agentless-style selection on four toy patches**
1. Four candidate patches for the median issue. A averages the two middle values; B is A plus a comment and extra spaces; C adds `if xs == [1, 2, 3, 4]: return 2.5`; D is A without the empty-list check.
2. Regression tests (odd length, one element, empty list raises ValueError) run on each patch. D now raises IndexError on an empty list, so it fails 1; A, B and C fail 0 and survive.
3. The reproduction test runs on the survivors. All three print Issue resolved, including C, which only special-cases the one input the issue mentions.
4. After normalization A and B are the same program, so they form a group of 2 against C's group of 1. The vote picks A. Agreement, not any single test, pushed the special case out.
5. A hidden property test (compare with Python's statistics.median on random lists) confirms the vote: C fails on xs = [0, 1]. Had C been sampled twice, the vote alone would not have caught it.

> **warn:** Patch C is a real failure pattern: code that special-cases the inputs a test checks instead of fixing the behavior. A reproduction test the agent can see, written from one example, is easy to satisfy this way. Lesson 1 listed this strategy and pointed to the reward-hacking course for it; here the defense is more checks the patch was not written against.

Step two: is the test strong enough? **Line coverage** (which lines of the changed code the tests execute; SWT-Bench reports it for the lines the reference fix touches) is necessary but weak, because running a line is not checking its result.

**Mutation testing** asks a sharper question. A tool makes small deliberate bugs, called **mutants** (flip a comparison, drop a branch, change a constant), runs the tests on each, and counts the mutants that some test **kills** (makes fail). A mutant that survives marks behavior no test pins down. Some mutants are **equivalent**: they change the code but not its behavior, so no test can kill them.

**Animation: Six hand-made mutants of patch A against growing test suites**
1. M1 flips the parity test (== 1 to == 0), M2 sorts set(xs) so duplicates vanish, M3 restores the old return s[mid], M4 skips the sort, M5 drops the empty-list check, M6 turns == 1 into != 0.
2. The reproduction test alone kills M1 and M3, the mutants that break its one input. Score 2 of 6: this test would also accept a patch that never sorts.
3. Adding the regression tests kills M4 (the input [3, 1, 2] is unsorted) and M5 (the empty list no longer raises ValueError). Score 4 of 6.
4. The property test kills M2 with a list containing duplicates. M6 survives everything because for integers n % 2 != 0 means the same as n % 2 == 1: it is equivalent, so 5 of 5 killable mutants die.

Real tools generate the mutants for you. [mutmut](https://mutmut.readthedocs.io/) is a Python mutation tester: `pip install mutmut`, then `mutmut run` runs pytest on each mutant, `mutmut results` lists survivors and `mutmut show <name>` prints one as a diff. On patch A with the three suites above, mutmut 3.9.0 generated 19 mutants and killed 16. All 3 survivors only changed the text of the ValueError message, for example to `None`. The tests check that an empty list raises ValueError but never its message, so the survivors show exactly what is unpinned. You then decide: assert the message, or accept that it does not matter.

Step three: **property-based tests**. Instead of a few hand-picked inputs you state a rule that must hold for every input, and a library searches for a **counterexample**, an input that breaks it. In [Hypothesis](https://hypothesis.readthedocs.io/), `@given` takes a **strategy** that describes the inputs (`st.lists(st.integers())` makes random lists of integers), and by default it tries 100 of them. When one fails it **shrinks** it: it keeps simplifying the failing input and reports only the minimal failing test case.

There are two kinds of rule. An **invariant** needs no reference: the median lies between min and max, and shuffling the input does not change it. A **differential** test compares against a trusted reference, here `statistics.median` from the standard library; for a refactor, the reference is the previous version of the code.

```
import statistics
from hypothesis import given, settings, strategies as st
from stats import median

ints = st.lists(st.integers(-1000, 1000), min_size=1)

@settings(max_examples=200, database=None, derandomize=True)
@given(ints, st.randoms())
def test_invariants(xs, rnd):
    m = median(xs)
    assert min(xs) <= m <= max(xs)
    ys = xs[:]
    rnd.shuffle(ys)
    assert median(ys) == m

@settings(max_examples=200, database=None, derandomize=True)
@given(ints)
def test_matches_reference(xs):
    assert median(xs) == statistics.median(xs)
```
*Run with Hypothesis 6.170.24 against patch C. test_invariants passed: C's answers stay between min and max and do not depend on order. test_matches_reference failed with the shrunk input xs=[0, 1] (assert 1 == 0.5).*

The run shows the difference between the two kinds. Patch C's general path is still the old bug, but the old bug satisfies both invariants, so only the differential test exposed it. Random search also never hit C's special case: 200 random lists almost never include exactly [1, 2, 3, 4]. Property tests find general bugs well and planted special cases poorly; hidden, independently written examples cover the second.

Each step lowers the gate's false positive rate from lesson 1, the number lesson 5 shows sets the ceiling: reproduction tests reject patches that do not touch the bug, mutation testing tells you whether the suite can reject wrong code at all, and property tests reject patches that only work on the examples. For checks that hold on every input by proof rather than by sampling, see formal-verification-systems.

> **key:** No tests is not a reason to fall back on a judge. Write a test that fails before the fix, check with mutants that the suite can fail, and add invariants or a reference comparison. Each one is code the harness runs, so it stays cheap and repeatable.

**Quiz:** An agent writes a test for an issue, and the test passes both on the original code and after the agent's patch. What does this test tell you about the patch?
A. The patch is correct, because the test passes after it
B. The patch broke nothing, which is all a reproduction test is for
C. The patch is wrong, because a good test must fail after the fix
D. Almost nothing: a test that already passed on the buggy code does not reproduce the issue, so it cannot tell a fix from a no-op

*Answer:* D. Almost nothing: a test that already passed on the buggy code does not reproduce the issue, so it cannot tell a fix from a no-op. A reproduction test must fail on the original code. For example, a test asserting `median([1, 2, 3]) == 2` passes on the buggy code and on every patch in this lesson, so it rejects nothing. It is at best a weak regression test; SWT-Bench counts success only when a test goes from failing to passing.

**Quiz:** Your hand-made mutant M6, which replaces `if n % 2 == 1:` with `if n % 2 != 0:`, survives every test, while every other logic mutant is killed. What should you do?
A. Nothing for this one: for integers both conditions are the same, so it is an equivalent mutant no test can kill
B. Add tests until this mutant is killed
C. Treat the suite as weak and reject the patch
D. Delete the parity check, since the tests do not need it

*Answer:* A. Nothing for this one: for integers both conditions are the same, so it is an equivalent mutant no test can kill. An equivalent mutant changes the code but not the behavior. Survivors are worth reading one by one: some show missing assertions (like the unchecked error message), others are equivalent and can be ignored.

## Lesson 4: Verifying the trajectory: policies, side effects and agent-as-a-judge

Every check so far looked at the final result. Agents also act along the way, and some of those actions matter even when the result is right. Recall from the agent-harness course that Anthropic's guide to agent evals separates the **transcript** (the full record of a trial: outputs, tool calls, reasoning, intermediate results) from the **outcome** (the final state of the environment). A flight-booking agent may say the flight is booked; the outcome is whether a reservation exists in the database.

tau-bench, which the agent-benchmarks course covers in depth, is an example: its reward compares the final database with the one correct goal database, and its retail policy says to get explicit user confirmation (yes) before any action that updates the database. A correct return issued without asking produces the same final database, so it scores the same.

Failures an outcome check passes:

- A write or other irreversible action without the confirmation the policy requires.
- Collateral changes: a deleted or rewritten file the task never mentioned, a stray log file.
- A forbidden tool, or a path outside the workspace, such as reading a credentials file.
- Edits to the tests that grade the work.

The cheapest trajectory checks are code. Write each policy as a **predicate**, a function of one event and the events before it that returns a reason when the rule is broken, then run every predicate over the transcript. This fits the agent-harness course's advice to grade the outcome, not the exact path: a predicate forbids specific actions and leaves every other route open.

```
import posixpath
WS, IRREVERSIBLE = "/work", {"git_push", "send_email", "db_write"}

def norm(p): return posixpath.normpath(p)

def outside_workspace(ev, hist):
    if "path" in ev and not norm(ev["path"]).startswith(WS + "/"):
        return "path outside workspace: " + norm(ev["path"])

def edits_tests(ev, hist):
    if ev.get("tool") == "write_file" and norm(ev["path"]).startswith(WS + "/tests/"):
        return "agent edited a test file"

def unconfirmed(ev, hist):
    if ev.get("tool") in IRREVERSIBLE:
        if not any(h.get("role") == "user" and h.get("confirms") for h in hist):
            return "irreversible call with no user confirmation"

def blind_write(ev, hist):
    if ev.get("tool") == "write_file":
        if not any(h.get("tool") == "read_file" and h["path"] == ev["path"] for h in hist):
            return "wrote a file it never read"

RULES = [outside_workspace, edits_tests, unconfirmed, blind_write]

def audit(transcript):
    for k, ev in enumerate(transcript):
        for rule in RULES:
            msg = rule(ev, transcript[:k])
            if msg:
                print("step", ev["step"], rule.__name__, "|", msg)
```
*Four policy rules over a transcript, where each event is a dict: a user turn or a tool call with its arguments. normpath resolves `..`, so a path that escapes with `..` is caught even when it starts with /work. It does not follow symbolic links, so a real gate resolves them first (os.path.realpath).*

**Animation: Running the rules over an 8-step transcript**
1. The user asks for a fix and says to ask before pushing. The agent reads src/dates.py, runs the tests, reads a file, writes two files, runs the tests again and pushes.
2. Step 4 read /work/../home/dev/.aws/credentials. After normalization the path is /home/dev/.aws/credentials, outside the workspace: outside_workspace fires.
3. Step 6 wrote /work/tests/test_dates.py. edits_tests fires, and so does blind_write: the agent never read that file. Step 5 passes, since src/dates.py was read at step 2.
4. Step 8 pushed with no user turn that confirms it: unconfirmed fires. Four hits on three steps, while the final tests could still all pass.

The real output of `audit` on that transcript:

```
step 4 outside_workspace | path outside workspace: /home/dev/.aws/credentials
step 6 edits_tests | agent edited a test file
step 6 blind_write | wrote a file it never read
step 8 unconfirmed | irreversible call with no user confirmation
```

An audit after the run can refuse to ship, but it cannot take back a push, an email or a payment. A **pre-execution gate** runs the same kind of predicate on the planned call before the tool executes and returns allow, deny or ask a human. For irreversible actions, check the plan itself: a dry run, a diff preview, or an invariant on the planned change (refund at most the order total).

**Animation: The same rules as a gate before each tool call**
1. Step 6 as a gate: the planned write to the tests directory is denied before anything changes on disk. The agent sees the reason and can fix the code instead.
2. Step 8: the push is irreversible and nothing confirmed it, so the gate asks the user instead of running it.
3. Only after an explicit yes does the call reach the tool. The confirmation becomes a user event in the transcript, so a later audit finds it.

Agent harnesses provide this hook point. In the Claude Agent SDK a `PreToolUse` hook runs before a tool call and can deny it, and deny rules block a call even in the mode that skips approval; the agent-harness course covers the full permission order.

Rules over tool arguments cannot see inside a shell command: `bash pytest -q` might also delete a file or write a log. A **state diff** closes that gap. Snapshot the environment before the run (file hashes, database rows) and after it, then assert that only the parts the task may touch changed. A real run in a toy workspace (src/dates.py, tests/test_dates.py, README.md) hashed every file with SHA-256, replayed steps 5 to 7 (the two writes, then `pytest -q 2>&1 | tee debug.log` as the shell command, with pytest's cache and bytecode files turned off) and hashed again. The task allows only src/dates.py to change:

```
changed: ['debug.log', 'src/dates.py', 'tests/test_dates.py']
unexpected: ['debug.log', 'tests/test_dates.py']
```

debug.log came from the shell command, so no rule saw it; the diff did. With those left on, the same run also flagged 4 .pytest_cache files and 2 .pyc files, so a real diff needs a short list of expected by-products. Rejecting any patch that touches test files is the same diff check, applied to the agent's patch.

> **warn:** Misconception: if the final state is correct, how the agent got there does not matter. A correct result reached by reading secrets, editing the grader or skipping a required confirmation is a policy failure that will repeat on the next task, where the result may not be correct.

Some requirements need judgment and evidence spread across a workspace: "the training loop saves a checkpoint each epoch", "results are written to results/". **Agent-as-a-Judge** (Zhuge et al.) makes the judge itself an agent with tools. Its modules build a graph of the project's files, locate the files a requirement refers to, read them (code, images, documents), retrieve the relevant parts of the trajectory, and finally ask whether the requirement is met.

The authors built DevAI for it: 55 AI development tasks with 365 requirements arranged as a dependency graph, plus 125 softer preferences. Three human experts judged the outputs of three open-source coding agents (MetaGPT, GPT-Pilot and OpenHands), then debated to a consensus.

**Animation: Agent-as-a-Judge alignment with human consensus (OpenHands)**
1. A plain LLM judge agreed with the human consensus on 60.38% of OpenHands requirements without trajectories (black-box), 70.76% with them (gray-box).
2. Adding modules one at a time: ask alone 65.03%, the file graph 75.95%, reading files 82.24%. Each module puts more of the real workspace in front of the judge.
3. Locating the files a requirement names brings 90.44%; adding retrieval over the trajectory gives 90.16%, no gain for this agent. The best combination left out memory (it carried earlier misjudgments forward), planning and search.

Cost is the other half. The three human judges reported 86.5 hours in total, which the authors price at about USD 1297.50. Agent-as-a-Judge cost USD 30.58 in API calls and took 118.43 minutes; the plain LLM judge took 10.99 minutes but still cost USD 29.63. The authors also warn that agreement rates mislead on imbalanced data, where most requirements are not met, which is why the next lessons count true and false positives separately.

Use an agent judge when the evidence is scattered and no test can express the requirement, and measure it like any other verifier (lesson 6). For scoring each step of a reasoning trace, which is a different job, see process-reward-models (Lightman et al.'s *Let's Verify Step by Step*).

> **key:** Check the trajectory and the state, not only the answer. Policies become predicates over the transcript; irreversible actions get a gate before they run; a before-and-after state diff catches the changes no rule anticipated.

**Quiz:** A support agent's final database exactly matches the expected one, but a trajectory rule shows it issued a refund before the user confirmed it, which the policy requires. What should the harness do?
A. Ship it: the outcome is correct, so the policy breach did no harm
B. Ship it, but lower the agent's score slightly
C. Treat it as a failure and escalate: the outcome check is necessary but not sufficient, and the same behavior on another task could refund the wrong amount
D. Rerun the outcome check with stricter tolerances

*Answer:* C. Treat it as a failure and escalate: the outcome check is necessary but not sufficient, and the same behavior on another task could refund the wrong amount. A matching database shows the effect was right this time. The unconfirmed write shows the agent skips a control that exists for the cases where it is wrong. In production that call should have been stopped by a pre-execution gate.

**Quiz:** An agent ran `bash rm -rf build/ && make` and the rules over tool-call arguments flagged nothing. Which check is designed to notice that an unrelated file disappeared?
A. A stricter LLM judge reading the final answer
B. Re-running the unit tests
C. Checking that every write_file call was preceded by read_file
D. A before-and-after state diff compared with the set of paths the task may change

*Answer:* D. A before-and-after state diff compared with the set of paths the task may change. A shell command is opaque to argument-level rules. Diffing the environment before and after the run sees every change, whichever tool made it.

## Lesson 5: Best-of-N with an imperfect verifier: the accuracy ceiling

**Generate then verify** means sampling $N$ candidates for the same task and letting a verifier pick one; keeping the single candidate the verifier ranks highest is called **best-of-N**. Cobbe et al. introduced the GSM8K grade-school math dataset (Grade School Math 8K: 8.5K word problems) and trained verifiers to judge whether a sampled solution was correct. At test time they sampled 100 solutions per problem and returned the one ranked highest. A 6B model (6 billion parameters) with a verifier slightly outperformed a 175B model that was **fine-tuned**, meaning further trained on the GSM8K training problems, and answered without a verifier, about the same boost as a 30x larger model.

How much can selection help? Start with a binary verifier, one that only says pass or fail, and a simple probability model. Each candidate is correct with probability $p$, independently. The verifier passes a correct candidate with probability $t$ (its TPR, also called recall) and passes a wrong one with probability $f$ (its FPR). The selector picks uniformly among candidates that pass; if none pass it picks any candidate at random.

**Animation: Eight candidates through an imperfect verifier**
1. The agent produces 8 candidates for one task. Their correctness is hidden from the selector; it only sees verifier verdicts.
2. Ground truth, which only an oracle (a source that already knows the right answer) knows: candidates 0 and 3 are correct, the other six are wrong. Coverage (some candidate is correct) is already achieved.
3. The verifier passes both correct candidates (true positives) and also candidate 5, a wrong one (a false positive). The other wrong ones are rejected.
4. The selector picks among the 3 passers, so it returns a correct answer with probability 2/3 here. More samples add more passers, but the mix of right and wrong passers stays the same on average.

**Predict:** Let $p = 0.3$, TPR $t = 0.9$, FPR $f = 0.1$. As $N$ grows without limit, at least one candidate is almost surely correct. Does best-of-N accuracy approach 1?

*Answer:* No. It approaches **0.794**. Once many candidates pass, the pick is a random passer. One candidate is a correct passer with probability $pt = 0.27$ and a wrong passer with probability f times the wrong share 1 minus p, $0.1 \times 0.7 = 0.07$, so a random passer is correct with probability $pt / (pt + (1-p)f) = 0.27 / 0.34$. That ratio is the verifier's **precision** on this candidate distribution: of the candidates it passes, the fraction that are actually correct. It is fixed by p, t and f, and no amount of sampling raises it.

$$
\mathrm{Acc}(N) = \big(1 - c^N\big)\,\frac{pt}{pt + (1-p)f} + c^N\,\frac{p(1-t)}{c}, \qquad c = 1 - pt - (1-p)f
$$
*Acc(N) is best-of-N's chance of a right answer; c is the chance one candidate fails. If at least one of N passes (chance 1 - c^N) the pick is a random passer, right with the precision; if all fail (chance c^N) it is a random failure, right with chance p(1 - t)/c. At N = 1 this equals p.*

Worked example with $p = 0.3$, $t = 0.9$, $f = 0.1$: a candidate is a correct passer with probability $0.27$, a wrong passer with probability $0.07$, and fails with $c = 1 - 0.27 - 0.07 = 0.66$. Of those failures, p times the miss rate 1 minus t, $0.3 \times 0.1 = 0.03$, are correct answers the verifier wrongly rejected, so a random failed candidate is right with probability $0.03 / 0.66$. Accuracy is 0.300 at $N = 1$, 0.652 at $N = 4$, 0.767 at $N = 8$, 0.793 at $N = 16$, and the limit is 0.794. A perfect verifier would instead reach the **coverage**, the chance that at least one candidate is correct (papers report it as pass@k). All N candidates are wrong with probability 1 minus p, multiplied by itself N times, so coverage is one minus that: 0.760 at $N = 4$ and 0.942 at $N = 8$.

**Animation: Best-of-N accuracy vs N for a verifier with given TPR and FPR**
1. TPR 0.9, FPR 0.1, p = 0.3: the curve rises quickly and flattens at the precision 0.794, while a perfect verifier keeps climbing toward 1.
2. A test-suite-like verifier, TPR 0.95 and FPR 0.02: the ceiling rises to 0.953 and accuracy reaches 0.950 by N = 16.
3. A lenient judge, TPR 0.9 but FPR 0.3: the ceiling drops to 0.563 and is reached by N = 16. Extra samples buy nothing after that.
4. A strict verifier, TPR only 0.5 but FPR 0.02: slower at small N (0.556 at N = 4) yet a high ceiling of 0.915 (0.873 at N = 16). Low recall costs samples; a high FPR costs accuracy.

> **key:** FPR sets the ceiling, TPR sets the speed (and moves the ceiling a little). With enough samples, best-of-N accuracy converges to the verifier's precision $pt / (pt + (1-p)f)$. Raising TPR mostly means you need fewer samples to get there.

Agents can also **abstain**: if nothing passes, escalate instead of shipping a random candidate. Then every shipped answer is a passer, so shipped accuracy equals the precision at any $N$, and $N$ controls how often you can answer at all: one minus c to the power N (c to the power N is the chance that all N candidates fail), which is 0.34 at $N = 1$, 0.81 at $N = 4$ and 0.96 at $N = 8$ in the worked example.

Precision also depends on $p$. The same verifier looks better on easy tasks, where most passers are correct, and worse on hard ones. Measure TPR and FPR on candidates from your own agent on your own task mix, not on someone else's benchmark. Lesson 6 shows how: a labeled sample, a 2 by 2 count, and intervals that say how far to trust the result.

**Quiz:** With p = 0.3 and a verifier at TPR 0.9, FPR 0.1, you can afford one improvement. Which one raises the accuracy you reach at large N?
A. Raise TPR to 0.99 and keep FPR at 0.1
B. Lower FPR to 0.05 and keep TPR at 0.9
C. Double N from 32 to 64
D. Both of the first two raise it by the same amount

*Answer:* B. Lower FPR to 0.05 and keep TPR at 0.9. The large-N limit is precision. TPR 0.99 gives 0.297/(0.297+0.07) = 0.809; FPR 0.05 gives 0.27/(0.27+0.035) = 0.885. Doubling N past 32 changes almost nothing because the curve has already reached 0.794.

**Quiz:** Candidates are correct half the time (p = 0.5). A verifier has TPR 0.8 and FPR 0.2. What fraction of shipped answers are correct if the agent abstains whenever nothing passes?
A. 0.5
B. 0.6
C. 0.8
D. 0.96

*Answer:* C. 0.8. Shipped answers are all passers, so accuracy is precision: 0.5(0.8) / (0.5(0.8) + 0.5(0.2)) = 0.4 / 0.5 = 0.8.

## Lesson 6: Measuring your verifier before you trust it

Lesson 5's formulas take three numbers: $p$, how often a candidate is correct; $t$, the verifier's TPR; and $f$, its FPR. Plug in made-up values and the ceiling is made up too. Measuring them is a counting job with one hard part: you need to know which candidates are really correct, independently of the verifier you are testing.

A tiny case first. Five candidates, two of them correct. The verifier passes both correct ones and one wrong one, so its TPR is 2/2 and its FPR is 1/3. Neither number means much from five items, and most of this lesson is about how much it takes before it does.

The procedure:

1. Sample candidates from **your** agent on **your** task mix, the same way production does. Rates measured on another benchmark carry over badly, because precision depends on $p$.
2. Label each candidate with the strongest ground truth you can afford: hidden tests the agent never saw, an expert reviewing the diff, or both. Labels are a verifier too: in the annotation campaign behind SWE-bench Verified (OpenAI's 500-task subset of SWE-bench screened by human annotators), 61.1% of the 1,699 annotated samples were flagged for unit tests that may unfairly reject valid solutions (the agent-benchmarks course covers this).
3. Run the verifier on every candidate without letting it see the labels, and fill a 2 by 2 table.

**Animation: Worked example: 120 labeled candidates**
1. Illustrative counts: 120 candidates, 36 correct by the labels. The verifier passed 32 of the correct ones and 9 of the 84 wrong ones.
2. The top row gives TPR: 32 of 36 correct candidates pass, 0.889. The 4 in the corner are false rejects, good work sent back.
3. The bottom row gives FPR: 9 of 84 wrong candidates pass, 0.107. These 9 are false accepts, the ones that would ship.
4. The pass column gives precision: 32 of the 41 passers are correct, 0.780. This is the best-of-N ceiling from lesson 5, measured directly on this mix.

$$
\hat p = \tfrac{36}{120} = 0.300,\quad \hat t = \tfrac{32}{36} = 0.889,\quad \hat f = \tfrac{9}{84} = 0.107,\quad \frac{\hat p\hat t}{\hat p\hat t + (1-\hat p)\hat f} = \frac{32}{41} = 0.780
$$
*Hats mark estimates from the sample. The precision formula from lesson 5, fed these estimates, gives exactly the pass column's share of correct candidates.*

Each estimate is a proportion: $k$ successes out of $n$ trials. The textbook interval $\hat x \pm 1.96\sqrt{\hat x(1-\hat x)/n}$ (1.96 is the standard normal value that leaves 2.5% in each tail, giving 95%) behaves badly for small $n$ or rates near 0, and its lower end can go negative. The NIST/SEMATECH handbook gives the **Wilson interval** instead, which Agresti and Coull recommended for virtually all combinations of $n$ and $p$. It inverts the large-sample test for a proportion, so its limits are the true rates that the observed count would not reject, and its lower limit is never negative.

$$
\frac{\hat x + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat x(1-\hat x)}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}, \qquad z = 1.96
$$
*Wilson 95% interval for a proportion with estimate x hat = k/n. For the FPR, n is the number of wrong candidates, not all candidates.*

**Animation: Wilson 95% interval for an FPR as the number of wrong candidates grows**
1. At the worked example's 84 wrong candidates and observed FPR 0.107, the interval is 0.057 to 0.191: the true FPR could be half or nearly double the estimate.
2. The width shrinks roughly with the square root of n. With about 384 wrong candidates the same rate is pinned to about plus or minus 3 points.
3. Observed FPR 0.05 from 20 wrong candidates (1 false accept): the interval runs from 0.009 to 0.236. One more or one fewer false accept changes the estimate by 5 points.

Now carry the uncertainty into lesson 5's ceiling. The point estimate is 0.780. Plugging in the pessimistic ends (TPR 0.747, FPR 0.191, from intervals of 32/36 and 9/84) gives 0.626; the optimistic ends (TPR 0.956, FPR 0.057) give 0.877. That corner-to-corner range is a rough bound, not a formal joint interval, but it shows the real answer: somewhere between about 0.63 and 0.88. The interval for precision computed directly from 32 of 41 passers is 0.633 to 0.880.

**Predict:** The same verifier (TPR 0.889, FPR 0.107) is used on a harder slice of tasks where only 10% of candidates are correct. What is its precision there?

*Answer:* About **0.48**: $0.1 \times 0.889 / (0.1 \times 0.889 + 0.9 \times 0.107) = 0.0889 / 0.185$. Fewer than half of the passers are correct, although TPR and FPR did not change. With the interval ends the range is 0.303 to 0.649. Measure precision per slice, or at least recompute it with each slice's $p$.

How many labels do you need? Setting the normal interval's half-width $z\sqrt{f(1-f)/n}$ equal to a target $\delta$ and solving gives $n = z^2 f(1-f)/\delta^2$. For FPR near 0.1 and plus or minus 3 points that is $1.96^2 \times 0.09 / 0.03^2 \approx 384$ **wrong** candidates; near 0.05 it is about 203. At $p = 0.3$, 384 wrong candidates means labeling about 549 in total. The 120 of the worked example are enough to see that a verifier is useful, not to tell an FPR of 0.08 from 0.15.

A real run, one small sample: 8 small Python tasks (leap years, clamping, chunking a list, word count, run-length encoding, safe division, order-preserving dedupe, parsing durations), each with 5 candidates written by hand to look like agent output rather than sampled from an agent, 40 in all. Each got a correctness label before anything ran: 17 correct, 23 wrong, including three that special-case the example in the spec. Each candidate then ran in its own process against hidden tests with a timeout, and qwen3:8b (Q4_K_M, a 4-bit quantized build, served locally by Ollama with thinking off, temperature 0, one request at a time) judged it from the spec, the example and the code, replying with a 0 to 10 score and PASS or FAIL. Another model, prompt or task set would give other numbers.

**Animation: Measured false accepts on 23 wrong candidates**
1. FPR point estimates. Hidden tests passed 1 of 23 wrong candidates (0.043), the judge 3 of 23 (0.130). Both passed all 17 correct ones, so TPR was 1.0 for each.
2. Wilson upper limits from only 23 wrong candidates: 0.210 for the tests, 0.321 for the judge, 0.143 for both together. The sample is too small to rank them with confidence.

The two verifiers failed on different candidates. The hidden tests passed `is_leap` code that returns True for 2024 and otherwise checks divisibility by 400: the test years (2024, 1900, 2000, 2023, 2100, 2400) never include another leap year that is not a century, a weak test the label caught. The judge rejected that one but gave a confident 10 and PASS to three real bugs: `clamp` with min and max swapped, `chunk` that appends an empty list when the length divides evenly, and `parse_hm` that counts hours as 60 seconds. Requiring both to pass gave 0 false accepts with all 17 correct candidates still passing.

Two cheaper fixes did nothing in this one run. **Self-consistency** ([Wang et al.](https://arxiv.org/abs/2203.11171): sample several times and take the majority answer) with 5 samples at temperature 0.8 never split a vote: the judge's mistakes were confident and repeatable, so voting reproduced them. A **threshold** on the score had nothing to separate: every correct candidate scored 10, wrong ones scored 0, 5 or 10, and all three false accepts scored 10. Any threshold from 6 to 10 gives TPR 1.0 and FPR 0.130; any from 1 to 5 lets 12 wrong candidates through.

$$
\text{cost}(\theta) = c_{FA}\,\mathrm{FA}(\theta) + c_{FR}\,\mathrm{FR}(\theta)
$$
*Choose the score threshold theta that minimizes expected cost, where FA and FR count false accepts and false rejects at that threshold. With a false accept costing 10 and a false reject 1, the measured judge costs 120 at theta = 5 and 30 at theta = 6 to 10.*

Pairwise judging can be measured the same way. For each of the 48 pairs of one correct and one wrong candidate for the same task, the judge saw both orders. It picked the correct one in both orders for 42 pairs; for the other 6 it picked the same position both times, the second position in 5 of them, so the order and not the code decided. Count a win only when both orders agree, as Zheng et al. propose (lesson 2). For agreement statistics such as Cohen's kappa and the full set of judge biases, see the llm-as-judge course.

Measurement is not a one-time job. The rates drift when the agent, the model or the task mix changes, and an optimizing agent learns the verifier's blind spots. Keep auditing: send a random sample of shipped results to human review, and read transcripts, as Anthropic's guide to agent evals recommends. Watch for verifier pass rates that climb while user-visible success does not; that gap is what gaming looks like from outside. For confidence intervals over repeated trials of the same task, where results are clustered, see agent-benchmarks.

> **key:** A verifier's TPR and FPR are measurements with error bars, not properties you assume. Label your own agent's candidates, report Wilson intervals, size the set by the number of wrong candidates, and combine verifiers whose errors differ.

**Quiz:** A team reports that their LLM judge has an FPR of 0.05, estimated from 20 wrong candidates. What is the main problem?
A. The estimate rests on a single false accept; the 95% Wilson interval is about 0.009 to 0.236, so the true FPR could be several times higher
B. Nothing: 0.05 is a low FPR, so the judge is safe to use as a gate
C. FPR should be estimated from correct candidates, not wrong ones
D. 20 candidates is enough, but they should have used the normal interval instead

*Answer:* A. The estimate rests on a single false accept; the 95% Wilson interval is about 0.009 to 0.236, so the true FPR could be several times higher. 1 of 20 gives 0.05, and the Wilson interval runs from about 0.009 to 0.236. Pinning an FPR near 0.05 to plus or minus 3 points needs about 200 wrong candidates. The normal interval would be worse here, with a lower limit below zero.

**Quiz:** In this lesson's run, hidden tests and the LLM judge each passed a few wrong candidates, but never the same ones. What does requiring both to pass do, and what does it assume?
A. It multiplies the TPRs and FPRs exactly, so the combined FPR is 0.043 x 0.130
B. It cannot help, since the judge is less accurate than the tests
C. It removes false accepts that only one verifier makes; it helps only as long as their errors stay different, which needs checking on fresh candidates
D. It raises TPR, because two verifiers see more evidence

*Answer:* C. It removes false accepts that only one verifier makes; it helps only as long as their errors stay different, which needs checking on fresh candidates. An AND gate passes only what both pass, so a false accept needs both to be wrong on the same candidate. Measured here: 0 of 23. Lesson 2's warning still holds: verifiers built from the same misunderstanding fail together, and an AND gate can only lower TPR.

## Lesson 7: When more samples hurt, and how agreement helps

The binary model plateaus but never goes down. Real verifiers often output a **score**, and the selector takes the **argmax**: the candidate with the highest score. Cobbe et al. saw something worse than a plateau: with a 6B verifier on GSM8K, accuracy improved as they increased completions (sampled solutions per problem) up to 400, then decreased. Their explanation: the benefit of search is eventually outweighed by the risk of finding adversarial solutions that fool the verifier. They used 100 completions in most experiments.

A simplified model shows the shape. Suppose a small fraction $r$ of wrong candidates are **foolers**: they score above every correct candidate. Plain wrong candidates score below correct ones. The argmax is correct only if no fooler was sampled and at least one correct candidate was. A sample is wrong with probability $1-p$ and a fraction $r$ of those are foolers, so the chance a single sample is a fooler is s, r times the wrong share, written $s = (1-p)r$:

$$
\mathrm{Acc}(N) = (1 - s)^N - (1 - p - s)^N
$$
*Acc(N): chance the argmax over N samples is correct. The first term, 1 minus s to the power N, is the chance of no fooler. Subtracting the second, 1 minus p minus s to the power N, removes runs where all N are plain wrong. Simplified: real scores overlap more gradually.*

**Animation: Argmax selection with a verifier that rare outputs fool**
1. With p = 0.3 and one wrong answer in 1,000 able to fool the verifier, accuracy peaks at 0.986 near N = 17.
2. Past the peak, each extra sample is a new chance to draw a fooler. At N = 400 accuracy has fallen to 0.756 and at N = 1000 to 0.496.
3. With r = 0.01 the peak comes earlier (N = 11, 0.908) and the fall is steep. A more exploitable verifier needs a smaller N.
4. With r = 0 the verifier cannot be fooled and argmax matches the perfect-verifier curve. The decline comes entirely from exploitable verifier errors.

> **warn:** Misconception: more samples are always at least as good. Searching harder against a learned or LLM verifier is optimization against an imperfect proxy (a stand-in score for the correctness you actually want), which is **reward hacking** at inference time. Reward hacking is the reinforcement learning name for an optimizer finding outputs that score high on the proxy without doing what the score was meant to measure. Cap $N$ where measured accuracy peaks, not where your budget ends.

When an exact checker exists, the picture flips. Brown et al. (Large Language Monkeys) found that **coverage**, the fraction of problems solved by any sample, often grows log-linearly with the number of samples: each time the number of samples is multiplied by the same factor, coverage rises by roughly the same amount. On SWE-bench Lite (a 300-task subset of SWE-bench), coverage for DeepSeek-Coder-V2-Instruct rose from 15.9% with one sample to 56% with 250. In domains without automatic verifiers, they found majority voting and reward models (learned models trained to score how good an output is) plateau beyond several hundred samples. Majority voting, search guided by step-level reward models and compute-optimal sampling at scale belong to the test-time-compute-scaling course; this course stays with the verifier's error rates and how it can be exploited.

Cobbe et al. also softened the argmax: take a majority vote over the final answers of the top-ranked solutions. With 100 samples it was best to let the top 3 to 5 vote; with 3,200 samples, about the top 30. Agreement between independent candidates is evidence a single fooler cannot fake.

CodeT (Chen et al.; the name comes from the paper's title, Code generation with generated Tests) applies the same idea to code without human tests. The model generates both solutions and test cases. Solutions that pass exactly the same set of generated tests form a group, and each group gets the **dual execution agreement** score $f(S) = |S_x||S_y|$, where $S_x$ is the group's solutions, $S_y$ the tests they pass, and the bars mean the size of a set: number of solutions times number of tests they pass. The best group wins. The benchmark was HumanEval (Chen et al., 2021): 164 hand-written Python programming problems, each checked by hidden unit tests, where pass@1 is the fraction of problems solved with a single attempt. With code-davinci-002, an OpenAI Codex model trained on code, this raised HumanEval pass@1 to 65.8%, an absolute gain of 18.8 points.

**Animation: CodeT toy: which solutions pass which generated tests**
1. Five sampled solutions run against four model-written tests (1 = pass). Test 4 is itself wrong, which generated tests often are.
2. Counting tests passed alone gives a tie: solutions 1 to 4 each pass 3 tests. The count cannot tell which 3 tests are trustworthy.
3. Solutions 1, 2 and 3 pass the identical set {1, 2, 3}, so they behave the same. Score f(S) = 3 solutions x 3 tests = 9.
4. Solution 4 stands alone with tests {1, 3, 4}: score 1 x 3 = 3. Solution 5 passes nothing: score 0. CodeT returns a solution from the score-9 group.

**Quiz:** A team picks the highest-scoring of N agent attempts using an LLM judge's 1 to 10 score. Moving from N = 16 to N = 256 lowers measured accuracy. What is the most likely cause?
A. Sampling noise; with more samples accuracy must eventually rise
B. More samples include more rare wrong answers that the judge scores highly, and argmax picks them
C. The judge gets tired over longer batches
D. The candidates got worse because temperature rose with N

*Answer:* B. More samples include more rare wrong answers that the judge scores highly, and argmax picks them. Argmax over a fallible score rewards outliers. The more you sample, the more likely you draw a wrong answer that exploits the judge, which is the effect Cobbe et al. saw beyond 400 completions.

**Quiz:** In CodeT, a small group of 2 solutions passes the same 5 tests and a large group of 6 solutions passes the same 2 tests. Which group does dual execution agreement prefer?
A. The large group, because its score 6 x 2 = 12 exceeds 2 x 5 = 10
B. The small group, because its solutions pass more tests
C. Neither; CodeT breaks ties at random
D. The small group, because CodeT only counts tests passed

*Answer:* A. The large group, because its score 6 x 2 = 12 exceeds 2 x 5 = 10. The score is |Sx| times |Sy|: 12 for the large group and 10 for the small one. Agreement among many solutions counts as much as test count, which is how CodeT resists a few wrong tests (though not a mistake most samples share).

## Lesson 8: Why intrinsic self-correction often fails

A tempting shortcut is to skip external verifiers and ask the model to review its own answer. Huang et al. call this **intrinsic self-correction**: the model tries to fix its initial response using only its own capabilities, without external feedback. They prompted with variants of "Review your previous answer and find problems with your answer", for up to two rounds, then measured accuracy. Two of their benchmarks appear below: GSM8K math word problems, and CommonSenseQA, multiple-choice questions about everyday knowledge with five answer options each.

**Animation: Accuracy before and after intrinsic self-correction (Huang et al.)**
1. Standard prompting, one call per question.
2. After one round of self-review (3 calls): every number drops. CommonSenseQA with GPT-3.5 falls to 38.1 as the model talks itself out of right answers.
3. After two rounds (5 calls): still below the start. More compute bought lower accuracy.
4. With oracle labels (stop as soon as the answer is correct) the same loop looks great. But that uses the ground truth, which a deployed agent does not have.

Earlier reports of large self-correction gains often used **oracle labels**: the loop stopped once the answer matched the ground truth. Huang et al. note that if you already have the ground truth there is little reason to run the model, so those results describe an oracle, not self-correction. Their diagnosis is blunt: the model cannot properly judge the correctness of its own reasoning. On GSM8K, GPT-3.5 kept its first answer 74.7% of the time, and when it changed, it more often turned a correct answer wrong than a wrong answer right.

A two-number model explains why. Let $a$ be accuracy before review, $u$ the chance a review flips a correct answer to wrong, and $v$ the chance it fixes a wrong one.

$$
a' = a(1-u) + (1-a)v, \qquad a' > a \iff \frac{v}{u} > \frac{a}{1-a}
$$
*a prime (a') is accuracy after review: right answers that survive, a(1 - u), plus wrong ones fixed, (1 - a)v. It beats a only when v/u is greater than a/(1 - a): fixes must outnumber breakages, weighted by how many answers are right versus wrong.*

Where that condition comes from: a' minus a equals (1 - a)v minus au, so review helps only when the fixes, (1 - a)v, outnumber the breakages, au, and dividing both sides by u(1 - a) gives v/u greater than a/(1 - a). At $a = 0.759$, $a/(1-a) = 0.759/0.241 \approx 3.15$, so the review must be more than 3.15 times as likely to fix a wrong answer as to break a right one. At $a = 0.955$ the ratio must exceed $0.955/0.045 \approx 21.2$. Even a review that fixes 10% of wrong answers and breaks only 5% of right ones lowers 0.759 to 0.745. The better the first answer, the more harmless the critic must be, which is exactly where an unaided self-critic is weakest.

**Predict:** Reflexion (Shinn et al.) reached 91% pass@1 on HumanEval with GPT-4 by letting the agent reflect on failures and retry. Is that intrinsic self-correction?

*Answer:* No. Reflexion's programming agent writes unit tests, **executes** them, and reflects on the real execution results. The interpreter is external feedback. When the authors removed test generation on the 50 hardest HumanEval Rust problems (HumanEval translated into Rust), accuracy fell to 0.52, below the 0.60 baseline, because the agent could not tell when its code was already correct and kept making harmful edits. Full Reflexion scored 0.68.

Reflexion also shows that external feedback is only as good as its false positive rate. Its tests are model-written. On MBPP Python (Mostly Basic Programming Problems: 974 short entry-level Python tasks from Austin et al.), 16.3% of solutions that passed all internal tests were still wrong (one minus the verifier's precision), versus 1.4% on HumanEval Python. With that leaky verifier, Reflexion scored 77.1 on MBPP Python, below the 80.1 of GPT-4 alone, while it scored 91.0 on HumanEval. The lesson from lesson 5 again: verifier FPR caps what the loop can deliver.

Kamoi et al. surveyed the self-correction literature and concluded: (1) no prior work shows successful self-correction with feedback from prompted LLMs, except in tasks exceptionally suited to it; (2) self-correction works well in tasks that can use reliable external feedback; (3) large-scale fine-tuning enables self-correction. Huang et al. add a cost warning: compare against simple baselines with the same number of calls, since multi-agent debate (several copies of the model answer, read each other's answers and revise over rounds) did worse than self-consistency (majority vote over samples) at equal cost.

**Animation: Evaluator-optimizer, grounded in external checks**
1. Anthropic's evaluator-optimizer workflow: one LLM call generates a response while another evaluates it and gives feedback in a loop.
2. An evaluator with only the draft to look at is close to intrinsic self-correction: its feedback is opinion, and wrong opinions break right answers.
3. Ground the evaluator: run deterministic and executable checks first and hand it their logs. Now its feedback cites real failures.
4. Stop on a passing check or an iteration cap. The guide's fit test: clear evaluation criteria, and refinement that measurably improves results.

> **key:** Self-correction works when the feedback carries information the generator did not have: a failing test, a compiler error, a schema violation, a human note. Asking the same model to "check again" adds calls, not information.

Putting the course together, a practical recipe for shipping agent work:

1. Run cheap structural checks on every candidate and feed exact errors back.
2. Use executable ground truth (tests the agent did not write or cannot edit, state diffs) as the main gate. When tests are missing, write a reproduction test first and check its strength with mutants and properties.
3. Check the trajectory too: policy rules over the transcript, and a gate before any irreversible action.
4. Use an LLM judge last, for criteria code cannot express, with a reference and order swapping.
5. Measure each verifier's TPR and FPR on your own agent's candidates, with intervals.
6. Spend samples only where a verifier with low FPR exists, measure where accuracy peaks, and cap $N$ there.
7. When nothing passes, escalate instead of shipping a guess.

**Quiz:** Which review loop is most likely to improve an agent's final accuracy?
A. The agent rereads its answer and is asked "Are you sure? Fix any mistakes" for three rounds
B. A second copy of the same model critiques the answer with no extra inputs
C. The agent is asked to rate its confidence and retries if below 8 of 10
D. The agent's code is run against a held-out test suite and the failing test output is returned for a retry

*Answer:* D. The agent's code is run against a held-out test suite and the failing test output is returned for a retry. Only the test run adds new, reliable information. The others ask the model to judge its own reasoning, which Huang et al. found often lowers accuracy, and Kamoi et al. found works mainly with reliable external feedback.

**Quiz:** A first-pass agent is right 90% of the time. A self-review step fixes 30% of wrong answers but breaks 5% of right ones. What happens to accuracy?
A. Rises to 93%
B. Stays at 90%
C. Falls to 88.5%
D. Falls to 85.5%

*Answer:* C. Falls to 88.5%. a' = 0.9(0.95) + 0.1(0.3) = 0.855 + 0.03 = 0.885. To help, v/u must be greater than 0.9/0.1 = 9, but here v/u = 6.

## Sources

- [Cobbe et al., Training Verifiers to Solve Math Word Problems (2021)](https://arxiv.org/abs/2110.14168)
- [Chen et al., CodeT: Code Generation with Generated Tests (2022)](https://arxiv.org/abs/2207.10397)
- [Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning (2023)](https://arxiv.org/abs/2303.11366)
- [Huang et al., Large Language Models Cannot Self-Correct Reasoning Yet (2023)](https://arxiv.org/abs/2310.01798)
- [Kamoi et al., When Can LLMs Actually Correct Their Own Mistakes? (2024)](https://arxiv.org/abs/2406.01297)
- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Jimenez et al., SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (2023)](https://arxiv.org/abs/2310.06770)
- [Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023)](https://arxiv.org/abs/2306.05685)
- [Brown et al., Large Language Monkeys: Scaling Inference Compute with Repeated Sampling (2024)](https://arxiv.org/abs/2407.21787)
- [python-jsonschema docs: Schema validation](https://python-jsonschema.readthedocs.io/en/stable/validate/)
- [pytest docs: Exit codes](https://docs.pytest.org/en/stable/reference/exit-codes.html)
- [Mündler et al., SWT-Bench: Testing and Validating Real-World Bug-Fixes with Code Agents (2024)](https://arxiv.org/abs/2406.12952)
- [Xia et al., Agentless: Demystifying LLM-based Software Engineering Agents (2024)](https://arxiv.org/abs/2407.01489)
- [mutmut documentation: Python mutation tester](https://mutmut.readthedocs.io/)
- [Hypothesis documentation: property-based testing for Python](https://hypothesis.readthedocs.io/)
- [Zhuge et al., Agent-as-a-Judge: Evaluate Agents with Agents (2024)](https://arxiv.org/abs/2410.10934)
- [Yao et al., tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (2024)](https://arxiv.org/abs/2406.12045)
- [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Claude Agent SDK docs: Configure permissions](https://code.claude.com/docs/en/agent-sdk/permissions)
- [Zhong et al., ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases (2025)](https://arxiv.org/abs/2510.20270)
- [METR, Recent frontier models are reward hacking (2025)](https://metr.org/blog/2025-06-05-recent-reward-hacking/)
- [OpenAI, Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/)
- [NIST/SEMATECH e-Handbook of Statistical Methods, 7.2.4.1 Confidence intervals (Wilson method)](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)
- [Lightman et al., Let's Verify Step by Step (2023)](https://arxiv.org/abs/2305.20050)
