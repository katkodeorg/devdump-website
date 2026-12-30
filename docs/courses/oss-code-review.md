# Code review: responding to and giving review

How review decides whether a change lands: the code-health standard, answering comments, writing labeled comments, a full worked review, GitHub mechanics, cheap re-review, response time, and email review.

Open source · Core · 8 lessons · about 95 minutes · https://devdump.katkode.com/courses/oss-code-review

Why it matters: Review is the next step after opening a PR.

Prerequisites: [Writing a reviewable pull request](https://devdump.katkode.com/courses/oss-writing-prs.md)

## What you will learn

- Explain Google's review standard: approve once a change definitely improves code health, even if imperfect
- Respond to every review comment by fixing code, clarifying it, reasoning through disagreement, or filing a follow-up
- Write review comments that target the code, explain why, and label severity such as Nit: or non-blocking
- Review a PR end to end: run it, probe edge cases and hostile input, test the tests, and write a labeled review
- Predict when GitHub's Request changes, required reviews, stale dismissal and suggestion batching affect a PR
- Make re-review cheap with the project's push convention and git range-diff, and handle stalls and deferred cleanups
- Compute how reviewer response time multiplies across review rounds, and use Reviewed-by and Tested-by tags correctly

## Lesson 1: What a reviewer is deciding: the code-health standard

In the previous course you opened a pull request (PR): a small, focused change with a description that explains what it does and why. Opening it is not the end. Before it lands, at least one other person reads the diff, asks questions and asks for changes, and you answer and update the code. That back-and-forth is **code review**, and it decides whether your change is merged, reworked or closed.

Two naive views of review both fail. If the reviewer treats review as a gate for perfection, every PR takes weeks and people stop sending improvements at all. If the reviewer treats it as a rubber stamp, small shortcuts pile up and the codebase slowly degrades. Google's published review guide says exactly this: codebases usually get worse through many small decreases in quality, often under time pressure.

**Animation: One review round trip on a typical PR**
1. The author opens the PR. CI (continuous integration) runs the test suite automatically, so the human reviewer does not have to check what a machine can.
2. The reviewer reads the diff, leaves line comments and submits a review. Here the decision is Request changes: one comment must be addressed before merging.
3. The author answers every comment, pushes a fix commit and asks for another look. CI runs again on the new commit.
4. The reviewer checks only what changed since the last round (lesson 6 shows how), approves, and a maintainer with merge rights lands it. Every extra round trip adds another wait.

So what should the reviewer be deciding? Google's engineering practices guide (published as open source) states the senior rule of its whole review process: reviewers should favor approving a change once it **definitely improves the overall code health** of the system, even if it is not perfect. *Code health* means how maintainable, readable and understandable the code is; correctness is checked alongside it.

> **key:** Approve when the change makes the codebase better than it was, not when it matches what you would have written. There is no perfect code, only better code. The goal is continuous improvement.

The rule has limits. A reviewer may refuse a well-built feature the project does not want, and nothing justifies merging a change that clearly makes code health worse, except in an emergency. When opinions collide, Google's guide orders the arguments: technical facts and data beat opinions; the project's style guide is the authority on style; design questions are judged on engineering principles; and if several approaches are equally valid, the author's choice wins.

A practical consequence: comments now come in two kinds. Some are required for the change to improve the code. Others are polish the author could skip. The guide asks reviewers to mark the second kind, for example with a `Nit:` prefix (short for nitpick), so the author knows they can ignore it. You will see this convention throughout the rest of the course.

> **warn:** Misconception: a reviewer who leaves 15 comments is blocking you on all 15. Often most are optional. If the reviewer did not say which ones block the merge, ask instead of guessing.

**Quiz:** A PR fixes a real bug and adds a test, but the reviewer would have named one helper function differently and prefers a slightly different loop style that the style guide does not mention. Under Google's standard, what should the reviewer do?
A. Request changes until both points are fixed, since the PR is not yet perfect
B. Approve, optionally leaving the naming and loop points as Nit: comments
C. Close the PR and write the fix themselves in their preferred style
D. Approve only after a third reviewer agrees on the naming

*Answer:* B. Approve, optionally leaving the naming and loop points as Nit: comments. The change definitely improves code health (a fixed bug plus a test). Style points not in the style guide are personal preference, so they should not block. Marking them Nit: keeps the feedback without delaying the merge.

**Quiz:** Which situation lets a reviewer withhold approval even if the code is clean and well tested?
A. The reviewer would have used a different but equally valid algorithm
B. The author used tabs where the style guide is silent and the file already uses tabs
C. The PR adds a feature the project has decided it does not want
D. The PR is 40 lines and the reviewer expected 30

*Answer:* C. The PR adds a feature the project has decided it does not want. Google's guide explicitly allows denying a feature the maintainers do not want in their system, however well designed. An equally valid alternative should defer to the author, consistency with the existing file is correct, and line counts alone are not a reason.

## Lesson 2: Answering review comments as the author

Now take the author's seat. A reviewer left five comments on your PR. The Linux kernel's patch guide is blunt about the first rule: you must respond to review comments, because ignoring reviewers is a good way to get ignored in return. Respond to **every** comment, including the ones you disagree with and the optional ones you decide to skip. That includes comments from AI review bots: check each one, since they can be wrong, and reply with what you changed or why not. If you use AI tools to write code or replies, follow the project's AI policy, usually in its CONTRIBUTING file; some projects require disclosure, and some do not accept AI-generated contributions at all.

Each comment ends in one of a few states. You change the code. You reply with a clarification or a reasoned disagreement. Or, if the request is valid but outside this PR's scope, you open a follow-up issue and link it, which GitHub's docs describe as the way to track out-of-scope suggestions. The tracker below follows five comments through one round.

**Animation: Tracking five review comments through one round**
1. Five comments arrive: a real bug (C1), a question because the reviewer could not follow some code (C2), a design disagreement (C3), a Nit (C4), and a request for a larger refactor (C5). All start open.
2. C1 is a clear bug: fix it in code and reply saying what changed. C4 is optional but cheap, so take it. Both become fixed.
3. C2: the reviewer did not understand the code, so future readers will not either. Rename and restructure it, or add a code comment, rather than only explaining in the thread.
4. C3: you disagree. Reply with your tradeoffs and ask which tradeoff the reviewer weighs differently. It stays open until you reach consensus.
5. C5 is valid but out of scope. Open an issue, link it in the reply, and keep this PR focused. Every comment now has a visible answer.

The C2 rule comes from Google's guide for authors: if a reviewer says they do not understand something, your first response should be to **clarify the code itself**. If the code cannot be clarified, add a code comment that explains why it is there. Only when a comment seems pointless should the answer live in the review thread alone. A reply in the review tool helps one reader once; clearer code helps every future reader.

**Predict:** A reviewer asks: "Why do we retry 3 times here?" You know the answer (an upstream API is flaky). Where should the answer go?

*Answer:* **Into the code**, as a named constant or a short comment such as `# upstream API intermittently drops calls, so retry up to 3 times`, plus a one-line reply pointing to it. The kernel guide says the same: review questions that do not lead to a code change should almost certainly lead to a code comment or changelog entry (in kernel terms, the changelog is the patch's commit message, the permanent record of why the change was made), so the next reviewer understands.

For disagreements, Google's guide contrasts two replies. Bad: "No, I'm not going to do that." Good: state why you chose X with its pros, cons and tradeoffs, say why you think Y is worse, and ask whether the reviewer thinks Y better serves those tradeoffs, weighs them differently, or means something else. You may know something about the users or code that the reviewer does not; give them that context.

What if you still cannot agree? Google's standard says the first step is always to try for consensus. When that gets especially difficult, a call or face-to-face meeting works better than an ever-longer thread, and the outcome should be recorded as a comment on the PR for future readers. If that fails too, escalate: to a broader team discussion, a technical lead, or a maintainer of the code. The guide's rule is not to let a change sit because author and reviewer cannot agree. In open source, who has the final word is set by the project's governance, covered in the *Who decides* lesson of the contribution norms course.

```
Thanks for the careful read!

C1: Good catch, the off-by-one is fixed in 3f2a9c1 and covered by
    test_empty_batch.
C2: Renamed `proc2` to `drop_expired_entries` and added a comment
    on why we scan in reverse.
C3: I kept the linear scan: the list is capped at 64 entries, so a
    heap adds code without a measurable win (benchmark in the PR
    description). Do you weigh readability differently here?
C4: Done.
C5: Agreed this is worth doing; opened #418 to track it so this PR
    stays focused.
```
*A reply that answers every comment, says what changed and where, and thanks the reviewer.*

> **warn:** Never reply in anger. Google's guide calls it a serious breach of etiquette that lives forever in the review tool. If a comment stings, ask what constructive point the reviewer is making, and answer that point once you are calm.

> **key:** Answer every comment, say what you changed, fix the code rather than explaining it in the thread, and thank the reviewer. The kernel guide adds: when you send a new version, list what changed since the previous one.

**Quiz:** A reviewer writes: "I can't tell what this regex is matching." Which response best follows the guidance in this lesson?
A. Reply in the thread with a full explanation of the regex
B. Resolve the conversation, since it is a question and not a change request
C. Ask the reviewer to read the regex documentation
D. Split the regex into named parts or add a comment explaining what it matches, then reply pointing to it

*Answer:* D. Split the regex into named parts or add a comment explaining what it matches, then reply pointing to it. If the reviewer cannot follow the code, future readers will not either. Clarifying the code (or adding a comment when it cannot be simpler) fixes the problem for everyone. A thread reply only helps this one reviewer, and silently resolving leaves the question unanswered.

**Quiz:** A reviewer asks you to also refactor an unrelated module your PR happens to call. The request is reasonable but would double the PR's size. What is the best move?
A. Do the refactor in this PR so the reviewer approves
B. Explain it is out of scope, open an issue to track it, and link the issue in your reply
C. Ignore the comment since it is not about your change
D. Close the PR and start over with both changes

*Answer:* B. Explain it is out of scope, open an issue to track it, and link the issue in your reply. Ignoring a comment is the one thing every guide warns against. Folding unrelated work in makes the PR harder to review. GitHub's docs suggest opening an issue for out-of-scope feedback, which keeps the PR focused and the suggestion from getting lost.

## Lesson 3: Giving review: reading order and comments that land

Now switch seats. You are reviewing someone else's PR. Two questions: in what order do you read it, and how do you phrase what you find? Google's guide on navigating a change gives a three-step order, and the reason for it is time: a major design problem can make most of the other line comments pointless.

**Animation: An efficient order for reading a PR**
1. Step one: read the description and the change as a whole. If this change should not happen at all, say so immediately, politely, and suggest what to do instead.
2. Step two: find the main part, often the file with the most logical changes, and judge its design first. It gives context for every smaller file.
3. If the design has a major problem, send those comments right away, before reading the rest. The author may already be building on this design, and big rework takes longest.
4. Only when the design is sound, read the remaining files in a sensible order. Reading the tests first can tell you what the change is meant to do. Then submit one review with a summary.

While reading, Google's checklist covers design, functionality (edge cases, concurrency), complexity (including over-engineering for imagined future needs), tests that would actually fail if the code broke, naming, comments that explain *why* rather than *what*, and style. You do not need to repeat what CI already checks.

Then, how to write the comment. Google's guide summarizes it in four points: be kind; explain your reasoning; balance pointing out problems with giving direct instructions; and encourage simpler code or code comments over explanations to you. Comment on the **code**, never on the developer.

**Predict:** Which comment would you rather receive? (a) "Why did you use threads here when there's obviously no benefit from concurrency?" (b) "The concurrency model here adds complexity without a performance benefit I can see, so this code is best single-threaded."

*Answer:* Almost everyone picks **(b)**, and it is Google's own good example. It talks about the code, not the person ("you", "obviously"), and it explains *why*, so the author can either agree or bring data showing a benefit. The technical content of the two comments is identical; only the framing changed.

**Label severity.** Without labels, authors tend to treat every comment as mandatory. Google suggests prefixes such as `Nit:` (minor, would be nice), `Optional:` or `Consider:` (good idea, not required) and `FYI:` (not for this PR). The Conventional Comments format generalizes this as `label (decorations): subject`, with labels like `praise`, `nitpick`, `suggestion`, `issue`, `question` and `thought`, and decorations such as `(blocking)` or `(non-blocking)`.

**Animation: Same six comments, how many look mandatory?**
1. Simplified example: a review with 6 comments, of which 2 are real issues and 4 are polish. With no labels, a careful author may treat all 6 as required.
2. With labels (issue: twice, nitpick: or Optional: four times) the author can see that only 2 block the merge and do those first. The reviewer's intent is now explicit.

```
issue (blocking): `limit` can be 0 here, which makes the loop
below run forever. Could we return early when limit <= 0?

nitpick (non-blocking): `cnt` reads better as `count`.

question: Is this cache shared across threads? If so, the
read-modify-write on line 42 needs a lock.

praise: Splitting the parser out made this much easier to test.
```
*Conventional Comments style: the label and decoration say how much each comment matters before the reader gets to the content.*

Two more habits from the guide. Point out what is good, too, with the reason, because people learn from reinforcement. And you do not have to design the fix: it is the author's job to fix the change, and pointing out the problem often leads to a better solution because the author is closer to the code. Give direct code when it is clearly more helpful.

> **tip:** When you ask the author to explain code you do not understand, the answer should usually be clearer code or, occasionally, a code comment. An explanation that only lives in the review thread does not help future readers; accept one only when normal readers of that code would already know it.

**Quiz:** You are reviewing a 600-line PR. In the main file you find the data model is wrong, which will force most other files to change. You have only 20 minutes now. What should you do?
A. Finish leaving line comments on every other file first so the review is complete
B. Approve with a note that the design should be revisited later
C. Wait until you have time to review all 600 lines in one sitting
D. Send the design comment immediately, saying you will review the rest once the design is settled

*Answer:* D. Send the design comment immediately, saying you will review the rest once the design is settled. Google's guide says to send major design comments right away: much of the remaining code will change anyway, and the author may already be building on this design. Line comments on code that will be rewritten waste both people's time. Approving a known-wrong design worsens code health.

**Quiz:** Which comment is phrased the way this lesson recommends?
A. "You clearly didn't test this."
B. "Nit: this could be a list comprehension, but the loop is fine too."
C. "This is wrong."
D. "Why would anyone write it like this?"

*Answer:* B. "Nit: this could be a list comprehension, but the loop is fine too.". It is labeled (Nit: tells the author it is optional), it is about the code, and it says the existing version is acceptable. The others aim at the person or give no reason and no way forward.

## Lesson 4: Reviewing a real diff end to end

Time to use the last two lessons on real code. Reviewing other people's pull requests is also one of the most useful ways to start contributing. CPython's developer guide names the lack of code reviews as one of the bottlenecks of its process: many issues have a fix that cannot be merged because nobody has reviewed it. It also calls it a common misconception that a review has to be perfect to be useful; just testing the PR, trying the code and leaving comments helps.

Our example is **PR #42 on logbook**, a toy project made for this course (not a real repository; every output below comes from a local copy). Its description: *Adds a /logs page. `/logs?file=NAME&n=COUNT` shows the last COUNT lines of a log file (default 10); n=0 shows nothing.* The diff is 55 lines in three commits: a helper `tail_lines()`, a view that calls it, one test and a README line. Step one of the reading order passes, since the feature makes sense for an admin page, and the main file is `logtail.py`.

```
# get the PR as a local branch (fetching pull/N/head is the manual way;
# both are in the git and PR workflow course)
$ gh pr checkout 42        # illustrative: PR #42 is fictional

$ python -m pytest -q      # real run, on the toy repository
1 passed in 0.00s
```
*Check it out, then run the tests yourself. Only the last line of pytest's output is shown.*

Why run anything when CI already ran the tests? Because tests only check what their author thought of. Google's guide says a reviewer can validate the change themselves, and that this matters most when the change has a user-facing impact, because it is hard to see how a change affects users by just reading the code. CPython's review checklist is concrete: build it, reproduce the original issue, apply the PR, confirm the issue is gone, look for corner cases the author may have missed, and run the tests for the changed modules (the whole suite if you are calling the PR merge-ready).

```
>>> tail_lines("app.log", 2)      # app.log holds a, b, c
['b\n', 'c\n']
>>> tail_lines("app.log", 0)      # the description says: nothing
['a\n', 'b\n', 'c\n']
>>> logs_view({"file": "../secret.txt"})
(200, 'db_password=hunter2\n')
>>> Path("logs") / "/tmp/other.txt"
PosixPath('/tmp/other.txt')
```
*Trying the change by hand (real output). LOG_DIR points at a scratch folder, and secret.txt is a file planted one level above it.*

The second call contradicts the description. Python's documentation explains why: a negative slice index counts from the end (`len(s) + i` is substituted), but **-0 is still 0**. So `lines[-0:]` is `lines[0:]`, the whole file. Google's checklist asks the reviewer to think about edge cases, and this is the classic one: a zero or empty input that the happy path never exercises.

**Predict:** The only test calls `tail_lines("app.log", 5)` on a two-line file and expects both lines. Suppose the last line of `tail_lines` were changed to `return lines`, ignoring n entirely. Does the test still pass?

*Answer:* **Yes.** We made exactly that change and ran pytest: `1 passed`. With n larger than the file, the right answer and the broken answer are the same list, so the test cannot tell them apart. Google's guide asks of every test: will it actually fail when the code is broken? Breaking the code on purpose and watching for a red test is a cheap way to find out; this is the idea behind mutation testing, and the broken copy is called a mutant. A file longer than n, or n=0, would have failed on the broken version.

The third call is worse. `file` comes from the URL and goes straight into a path. OWASP, a nonprofit foundation for software security, calls this **path traversal**: using `../` sequences or an absolute path in a file name to reach files outside the intended folder. The absolute case comes from a pathlib rule many people miss: if the right side of `/` is an absolute path, the left side is ignored, so `LOG_DIR / "/tmp/other.txt"` is plain `/tmp/other.txt`. Any file the service can read is one URL away.

OWASP's advice: prefer not to build file paths from user input at all, make sure the user cannot supply every part of the path, and validate against known good values rather than trying to clean the input. If user input must be used, OWASP says to normalize it before the file call. In Python, one sound check resolves the joined path, which removes `..` and follows symlinks, and requires the result to stay under the resolved log folder. Resolve first: the docs say `is_relative_to` is purely string-based and does not treat `..` specially.

```
# PR #42: name is joined unchecked
path = LOG_DIR / name

# a fix: resolve both, then require containment
root = LOG_DIR.resolve()
path = (root / name).resolve()
if not path.is_relative_to(root):
    raise ValueError("outside the log directory")
```

As the reviewer you name the problem and point at a fix; writing it is the author's job.

Three smaller findings complete the pass. **Documentation**: Google asks that a change to how users interact with the code also updates the docs. The README line is there, but this toy project's contributing guide also asks for a CHANGELOG entry for every new view. **Scale**: `readlines()` loads the whole file to return ten lines. Whether that matters depends on how large the logs get, which the reviewer does not know, so it is a question, not a demand. **Style**: PEP 8, Python's style guide, says imports go at the top of the file, and the name `test_tail` does not say what it checks. Both are nits. One thing is genuinely good: the test points LOG_DIR at pytest's temporary folder, so it never touches a real log.

**Animation: Where each review comment lands on PR #42**
1. The view passes the file name from the URL straight to tail_lines, which joins it onto LOG_DIR. A ../ name or an absolute path escapes the folder: path traversal.
2. With n = 0 the slice is lines[-0:], which is lines[0:]: every line, while the description promises nothing.
3. The only test uses n larger than the file. It passes even when tail_lines ignores n, so it cannot catch the bug above. Fold this into issue 2.
4. readlines() reads the whole file to return the last few lines. Fine for small logs, costly for huge ones. The reviewer does not know which, so they ask.
5. A new user-visible view needs a changelog entry under this project's rules. Conventional Comments calls a process task that must be done before acceptance a chore.
6. Two nits, both optional: PEP 8 wants imports at the top of the module, and the test name could say what it checks.
7. And one sincere praise: patching LOG_DIR to pytest's tmp_path keeps the test away from real files.

```
Summary: Thanks, a /logs page will save a lot of ssh-ing. I checked
out the PR, ran the tests (1 passed) and tried it by hand. Two
issues block merging (1 and 2), and the chore (4) is needed
before merge; the rest are small.

1. issue (blocking, security): views.py, `name = params["file"]`.
   The name goes straight into a path, so ?file=../secret.txt or an
   absolute path reads any file the service can read (I tried it).
   Suggest resolving the path and rejecting it unless it stays
   inside LOG_DIR.
2. issue (blocking): logtail.py, `return lines[-n:]`. -0 is 0, so
   n=0 returns every line, but the description says nothing. The
   test also passes if tail_lines returns the whole file; could you
   add n=0 and a file longer than n?
3. question: readlines() loads the whole file. How big do these
   logs get? If hundreds of MB, reading from the end may matter.
4. chore: CONTRIBUTING asks for a CHANGELOG entry for new views.
5. nitpick (non-blocking): PEP 8 puts imports at the top of the file.
6. nitpick (non-blocking): `test_tail` could say what it checks.
7. praise: pointing LOG_DIR at tmp_path keeps the test hermetic.

Tested on macOS, Python 3.15, at the PR's head commit.
```
*The review as submitted: summary first (what was tested, what blocks), then each comment labeled in Conventional Comments style, then the test environment, as CPython's guide asks.*

**Animation: Seven comments on PR #42, by label**
1. Seven comments in total. Read top to bottom, the labels already tell the author how the review is weighted.
2. The two issues block the merge, so the author fixes those first. The chore is quick but, by its label, still needed before merge; the question needs an answer; the nits are optional; the praise needs no action.

Last, the decision. Two blocking issues rule out Approve. If you have write access, Request changes is the honest choice, and under a required-reviews rule it blocks the merge until you approve or the review is dismissed. If you do not, GitHub's docs say only reviews from people with write access count toward that rule, and a Request changes from you blocks nothing, so many outside reviewers submit **Comment** and state plainly which points they consider blocking. CPython adds two habits worth copying: report what you tested and on which system, and when you request changes, suggest how. The next lesson shows how GitHub turns your pending comments into one submitted review.

> **warn:** Misconception: a review from someone who is not a maintainer is wasted. It cannot satisfy a required-review rule, but it can find the bug, test on a system the maintainer lacks, and save the maintainer a round trip. CPython's guide asks for exactly this kind of review. If part of a change is beyond you (security, concurrency), Google's advice is to say so and make sure a qualified reviewer looks at it.

> **key:** An end-to-end review: read the description, check the change out, run the tests, try edge cases and hostile input by hand, ask whether each test would fail if the code were broken, then send one review with a summary, labeled comments and a clear decision.

**Quiz:** Which added test would have failed on the original `tail_lines`, exposing the n=0 bug?
A. A three-line file with n=0, expecting an empty list
B. A two-line file with n=5, expecting both lines
C. A three-line file with n=3, expecting all three lines
D. A missing file name, expecting FileNotFoundError

*Answer:* A. A three-line file with n=0, expecting an empty list. Only the first case hits the bug: `lines[-0:]` returns all three lines instead of none. When n is at least the file length, the correct and the buggy code return the same list, and a missing file raises FileNotFoundError in both versions.

**Quiz:** You are not a maintainer of logbook, and the repository requires one approving review from someone with write access. You found the path traversal in this unmerged PR. Which review fits best?
A. Approve, with the traversal as a Nit: to keep the tone friendly
B. Say nothing and wait for a maintainer to notice it
C. Request changes, expecting it to block the merge under the required-review rule
D. Comment, with the traversal labeled issue (blocking, security), what you tried, and a suggested fix

*Answer:* D. Comment, with the traversal labeled issue (blocking, security), what you tried, and a suggested fix. Your Request changes would not block anything, since only write-access reviews count toward the rule, so a clear Comment that says what blocks and why is the useful move. Labeling a security bug as a nit hides it. The code is unmerged, so the PR thread is the place; a flaw in released code goes through the project's security policy instead (see the contribution norms course).

## Lesson 5: GitHub mechanics: decisions, suggestions and merge rules

Everything so far is tool-independent. On GitHub, the mechanics shape how the conversation flows, and a few details surprise newcomers. A **review** on GitHub is a batch of line comments plus one decision. GitHub's docs list three decisions: **Comment** (general feedback, no verdict), **Approve** (ready to merge) and **Request changes** (feedback the author should address before merging).

When you click Start a review, your line comments are **pending**: only you can see them, and you can edit or discard them. They are published together when you submit the review with a summary. GitHub notes that batching avoids sending a notification for every comment, which is one reason to review in one pass instead of posting comments one by one. Whether a decision can block a merge depends on repository settings. **Branch protection** rules, and the newer **rulesets**, let a repository's administrators set conditions that must hold before anything merges into a branch such as main, for example a number of approving reviews, passing checks, or approval from the code owners that a CODEOWNERS file lists for the changed paths. Only reviews from people with **write access** count toward that requirement; write access is the repository permission to push commits, which maintainers have and outside contributors usually do not.

**Animation: From pending comments to a merge on GitHub**
1. Line comments start as pending drafts. Submitting publishes them all at once with a summary and one decision.
2. The decision matters only through branch rules. GitHub's docs: Request changes is purely informational unless a ruleset or branch protection requires a pull request with reviews.
3. With required reviews on, a write-access reviewer's Request changes blocks merging until that same person approves or the review is dismissed. Authors can never approve their own PR.
4. If stale review dismissal is also enabled, pushing a code-modifying commit dismisses existing approvals and the PR needs a fresh approval. Expect a re-review after late changes.

The most useful GitHub feature for small fixes is the **suggestion**. In a line comment, a code block fenced with the word `suggestion` proposes an exact replacement for the selected line or lines. Select multiple lines by dragging from the first to the last line number, then click the suggestion icon in the comment box; GitHub copies those lines into the block for you to edit. You can write an explanation above the block.

```
Off-by-one: `n` is the last valid index here, so range(0, n, 2)
skips it when n is even.

```suggestion
    for i in range(0, n + 1, 2):
```
```
*A review comment with a suggestion block. The author can click Commit suggestion to apply it.*

On the author's side, GitHub's docs describe two options: **Commit suggestion** applies one suggestion as its own commit, and **Add suggestion to batch** collects several so that Commit suggestions applies them all as a single commit. Each person whose suggestion is included becomes a co-author of that commit. Applying requires write access to the repository the PR's branch lives in, which the author always has (and, for a fork PR, a maintainer with write access upstream when edits from maintainers are allowed, a checkbox on a fork PR that lets upstream maintainers push commits to the fork's branch).

**Predict:** A reviewer left 6 one-line suggestions. You click Commit suggestion on each one separately. What does the PR history look like, and what would batching change?

*Answer:* Six separate commits on the PR branch (and, in a typical CI setup, six CI runs). Batching (Add suggestion to batch, then Commit suggestions) produces **one** commit with every suggester credited as co-author. Either way, read each suggestion first: it is code you are signing up to own.

Two last mechanics. **Resolve conversation** collapses a finished thread so open ones are easy to find; the PR author and anyone with write access can do it. And after substantial changes, use the re-request review button so the reviewer is notified that it is their turn again.

> **warn:** Do not resolve a reviewer's thread you disagreed with and did not change. Collapsing a thread hides it from the list of open conversations, so silently resolving an open disagreement reads as ignoring it. Reply, and resolve only when the thread is truly finished.

**Quiz:** A repository has no branch protection or rulesets. A maintainer submits Request changes on your PR. Can someone with merge rights still merge it?
A. No, Request changes always blocks merging until the reviewer approves
B. Yes, without a rule requiring reviews, Request changes is informational
C. No, GitHub requires at least two approvals by default
D. Only after the reviewer dismisses their own review

*Answer:* B. Yes, without a rule requiring reviews, Request changes is informational. GitHub's docs say Request changes is purely informational unless a ruleset or classic branch protection rule requires pull request reviews. The social signal still matters: merging over an unresolved request is a team decision, not a tool one.

**Quiz:** Your PR was approved, then you pushed one more commit fixing a typo in code. The repository requires reviews and has stale review dismissal on. What happens?
A. The approval stays because the change was small
B. The PR merges automatically
C. The approval is dismissed and the PR needs a new approval before merging
D. GitHub reverts your commit

*Answer:* C. The approval is dismissed and the PR needs a new approval before merging. With required reviews and stale review dismissal enabled, any code-modifying commit pushed to an approved PR dismisses the approval. GitHub does not judge whether the change was small.

## Lesson 6: Between rounds: fixes a reviewer can check, and keeping a PR moving

Round 1 on PR #42 is done. The author fixed both blocking issues, grew the tests from one to five, added the CHANGELOG line, and answered every comment. Now the reviewer has to look again, and the response-time lesson later in this course shows that every extra round costs another full reviewer wait. The goal between rounds is to make the second look cheap: the reviewer should see exactly what changed since they last looked, and nothing else.

Projects disagree on how to push those fixes, and both sides have a reason. CPython asks contributors **not to force-push** during review: no squashing or amending, because reviewers want to diff one commit against the next to verify their comments were addressed, and CPython squash-merges the PR into one commit at the end anyway. Projects that merge the commit series itself, like the kernel over email or GitHub repositories that rebase-merge, want the series clean by the time it merges. Some ask for every round to be force-pushed as a clean series, with each fix folded into the commit it belongs to; others take `fixup!` commits during review and autosquash once after approval. The commands for both styles (`--fixup`, autosquash, `--force-with-lease`) are in the git and PR workflow course. Which style applies is in the project's CONTRIBUTING file.

Rewriting has a cost for the reviewer. Say round 2 asked for two more changes, both in the view: return 400 for a missing or non-numeric parameter instead of crashing, and 404 when the log is missing or outside LOG_DIR. The author folds them into commit 2 and rebases onto the latest main, so all three commits get new hashes. A plain `git diff` of the old tip against the new one now mixes the author's work with whatever landed on main in between: here, a LICENSE file the author never touched. The tool built for this is `git range-diff`, which compares two versions of a series commit by commit; Gerrit (patch sets) and GitLab (merge request versions) build a similar version-to-version comparison into the review page.

**Animation: PR #42 from v2 to v3, as range-diff sees it**
1. v2 is on the PR: three commits (d5bf8c9, 95a8f82, 7f7cc70). The reviewer read all three in round 2.
2. Round 2 asks for two changes, both in the view commit: handle bad parameters with 400 and a bad file with 404.
3. The author fixes up commit 2, autosquashes and rebases onto main, which gained a LICENSE commit. All three hashes change (43d0c8f, 95d3291, fe8432c), so hashes alone cannot tell the reviewer what is new.
4. range-diff pairs old and new commits by content. Commits 1 and 3 are identical patches (=); only commit 2 changed (!). The reviewer reads one commit's diff of diffs and skips the rest.

```
$ git range-diff pr42-v2~3..pr42-v2 main..pr42-v3
1:  d5bf8c9 = 1:  43d0c8f logtail: add tail_lines()
2:  95a8f82 ! 2:  95d3291 views: add the /logs view
    @@ logbook/views.py
     +
     +def logs_view(params):
     +    """GET /logs?file=NAME&n=COUNT: the last COUNT lines of a log."""
    -+    name = params["file"]
    -+    n = int(params.get("n", "10"))
    -+    return 200, "".join(tail_lines(name, n))
    ++    name = params.get("file")
    ++    if not name:
    ++        return 400, "missing ?file=\n"
    ++    try:
    ++        n = int(params.get("n", "10"))
    ++    except ValueError:
    ++        return 400, "n must be an integer\n"
    ++    try:
    ++        return 200, "".join(tail_lines(name, n))
    ++    except (ValueError, FileNotFoundError):
    ++        return 404, "no such log\n"
3:  7f7cc70 = 3:  fe8432c docs: document the /logs view

$ git diff --stat pr42-v2 pr42-v3
 LICENSE          |  1 +
 logbook/views.py | 14 +++++++++++---
 2 files changed, 12 insertions(+), 3 deletions(-)
```
*Real output on the local copy of the toy repository (git 2.39). The range-diff shows only the author's change; the plain diff also drags in LICENSE from main.*

How to read it. Each line pairs a commit from the old range with one from the new range. `=` means the two patches are identical and only the hash changed, here because of the rebase. `!` means the patch changed, and what follows is a diff of the two diffs: the outer column of `-` and `+` says how the patch changed, the inner column is the patch itself. `<` marks a commit only in the old version, `>` one only in the new version. The manual's three-argument form, `git range-diff <base> <old-tip> <new-tip>`, is shorthand for `<base>..<old-tip> <base>..<new-tip>`; the manual notes the base need not be the exact branch point, so after a rebase `git range-diff main pr42-v2 pr42-v3` gives the same pairing as above.

How does it pair commits with different hashes? The git manual describes the algorithm. For every pair of old and new commits it diffs their patches and uses the size of that diff of diffs as a cost. It adds a fixed cost for treating a commit as deleted or newly created, then solves the least-cost assignment with the Jonker-Volgenant algorithm. That fixed cost is set by the **creation factor**, 60 percent by default. When a commit was heavily rewritten, pairing it costs more than delete plus create, so it shows as `<` and `>`; the manual says to try a larger value then.

**Predict:** From v1 to v2, every commit of PR #42 changed: new tests, the path check, a moved import, the CHANGELOG line. What does a default `git range-diff` of v1 against v2 print?

*Answer:* Six unpaired lines, three `<` and three `>`, as if the whole series had been replaced. The patches are small, so even modest edits cost more than the default creation factor allows. With `--creation-factor=80` git pairs them as three `!` lines, each with its diff of diffs. Both outputs come from the local copy (git 2.39). Lots of `<` and `>` after a review round usually means the threshold is too low, not that the author started over.

On GitHub, two features help the reviewer in round 2. In the Files changed tab you can mark each file **Viewed** once you finish it; GitHub's docs say a viewed file is unmarked if it changes again, so on the next round only the files the author touched reopen. And if the project uses plain follow-up commits, the Commits tab lets you read just the new ones. After a force-push the old commits are no longer on the branch, so a careful reviewer keeps the old tip locally and runs range-diff.

```
# round 2: check the PR out and review v2, then remember what you saw
$ gh pr checkout 42
$ git tag pr42-v2

# round 3: the author force-pushed a rebased v3 (3 commits)
$ gh pr checkout 42 --force     # reset the local branch to the PR's latest state
$ git fetch upstream             # the new base must include what v3 sits on
$ git range-diff pr42-v2~3..pr42-v2 upstream/main..HEAD
```
*The gh lines are not run here (PR #42 is fictional). --force comes from the gh manual; the range-diff call matches the one run above, with upstream/main as the new base and ~3 for a three-commit series.*

The author finishes every round the same way: reply to each comment saying what changed or why not, push, then use re-request review, which GitHub's docs suggest after substantial changes. On an email project the version changelog below the `---` line does the same job, and format-patch can attach a range-diff for the reviewer (last lesson).

Sometimes the author answers a comment with: I'll clean it up in a follow-up, please approve this one. Google's guide for reviewers first asks whether the author is right, since they are often closer to the code. On deferral, though, it is firm. Experience shows that the more time passes after a change, the less likely the cleanup is to happen; usually, unless it happens right after, it never does, not because people are irresponsible but because other work crowds it out. So if a change introduces new complexity, it is cleaned up before merging, unless it is an emergency. If it exposes problems in surrounding code that cannot be fixed now, the author files an issue for the cleanup, assigns it to themselves, and can leave a TODO comment that references it.

**Quiz:** In round 2 the author writes: "The parsing I copied into the new view is duplicated, I'll clean it up next week, can you approve now?" There is no emergency. What does Google's guide suggest?
A. Approve, since promised follow-ups usually happen
B. Approve if the author adds a TODO comment, even without an issue
C. Ask for the duplication to be removed in this PR before approving
D. Close the PR until next week

*Answer:* C. Ask for the duplication to be removed in this PR before approving. This change introduces the duplication, so it is new complexity, and the guide says that is cleaned up before submission unless there is an emergency. Filing an issue assigned to yourself is the route for surrounding problems the PR exposes but did not create, and a TODO without an issue is easy to lose.

Review also stalls for a simpler reason: nobody has time. Projects publish how long to wait. CPython says to be patient: there are many more people submitting PRs than people able to review them, and no one is employed to review. If a PR has had no comment at all after one month, ping the issue; if a week after that there is still no response, ask on the Core Development category of its Discourse forum. The kernel expects comments within 2 to 3 weeks and says to wait at least a week before pinging reviewers. Whatever the interval, one short ping that says where the PR stands (rebased, all comments answered, ready for another look) is easier to act on than a bare request for an update.

If the stall is a disagreement rather than silence, use the ladder from the answering-comments lesson: a call, then whoever decides. Who that is depends on the project's governance, covered in the contribution norms course.

> **key:** Make round 2 cheap: push fixes the way the project asks (new commits, or a clean rebased series), let the reviewer see only what changed (Viewed files, new commits, or range-diff), re-request review, and do not accept a follow-up promise for complexity this PR creates.

**Quiz:** You contribute to CPython. A reviewer asked for three changes. You would like to squash everything into one tidy commit and force-push. What should you do?
A. Push the fixes as new commits and let the squash merge combine them
B. Squash and force-push, since CPython ends up with one commit anyway
C. Open a new PR with the squashed commit and close this one
D. Amend the commit and push with --force-with-lease, which makes it safe

*Answer:* A. Push the fixes as new commits and let the squash merge combine them. CPython's devguide asks you not to squash, amend or force-push during review, so reviewers can diff commit to commit to check their comments were addressed. The squash happens at merge time. --force-with-lease protects other people's commits on the branch, but it still rewrites the history the reviewer relies on.

**Quiz:** A range-diff of v2 against v3 prints `1: a1 = 1: d4`, then `2: b2 < -: ---`, then `-: --- > 2: e5`, then `3: c3 ! 3: f6`. What should the reviewer conclude?
A. Only hashes changed, so nothing needs re-reading
B. Commit 1 was rewritten and commits 2 and 3 are identical
C. The whole series was replaced by three new commits
D. Commit 1 is unchanged, old commit 2 was dropped or rewritten past matching, new commit 2 needs a full read, and commit 3 changed

*Answer:* D. Commit 1 is unchanged, old commit 2 was dropped or rewritten past matching, new commit 2 needs a full read, and commit 3 changed. `=` is an identical patch. `<` and `>` are an old commit with no partner and a new one with no partner: either a real replacement or a rewrite bigger than the creation factor allows (try a larger value). `!` is a changed commit, shown as a diff of diffs.

## Lesson 7: Why reviewer response time dominates time to merge

Review quality is not the only thing that matters; so does speed. Google's guide optimizes for the speed of the team, not of one developer, and sets a clear bar: **one business day is the maximum time to respond** to a review request. It stresses *response time* (how long each reply takes), not the time until merge, and says not to interrupt focused work to review; wait for a natural break.

Why does response time dominate? Because a PR with several rounds pays the reviewer's wait on every round. Here is a simple model in working hours. Let $n$ be the number of fix rounds, $R$ the reviewer's response time and $F$ the time the author takes to fix comments. The reviewer is waited on $n+1$ times (the first look plus one re-review after each fix):

$$
T_{\text{total}} = (n+1)\,R + n\,F
$$
*The reviewer's response time R is paid n plus 1 times and the author's fix time F is paid n times; their sum is the total. Simplified model: ignores time zones, CI time and the reviewer's own reading time.*

Take $n = 2$ fix rounds and $F = 2$ hours per fix. A reviewer who responds within $R = 2$ hours gives $3 \times 2 + 2 \times 2 = 10$ hours. A reviewer who always takes the maximum one business day ($R = 8$ working hours) gives $3 \times 8 + 2 \times 2 = 28$ hours, or 3.5 working days, for the same work.

**Animation: Same PR, two reviewer response times (working hours)**
1. Fast reviewer (R = 2 h): three short waits and two 2 h fixes. Merged after 10 working hours, within about one and a quarter days.
2. Slow reviewer (R = 8 h, one business day each time). The author's work is identical, but the PR takes 28 working hours. Waiting is 24 of those 28 hours.
3. Same slow reviewer, but at round 2 only minor comments remain, so they approve with comments (Google calls this LGTM with comments, short for looks good to me). The third wait disappears: 20 hours.

**LGTM with comments** is Google's name for approving while leaving unresolved comments. The guide allows it when the reviewer trusts the author to address the rest, when the remaining comments are optional, or when they are minor (sort imports, fix a typo, apply a suggested fix). It is especially useful across time zones, where one more round can cost a full day.

**Animation: Total review time vs reviewer response time**
1. With n = 2 and F = 2, each hour of reviewer response time adds 3 hours to the total, because it is paid on 3 rounds. The marked points are the 10 h and 28 h cases above.
2. Raise n to 4 rounds: the slope becomes 5. Many rounds make slow responses much worse, which is why small PRs that need fewer rounds and fast replies go together.
3. With n = 0 (approved on first look), total time is just R. The model also shows the author's side: F is paid n times, so prompt fixes matter too.

Real data supports the shape of this model. A 2018 study of about 9 million reviewed changes at Google (Sadowski et al., *Modern Code Review: A Case Study at Google*) found the median change touches 24 lines, has 1 reviewer, and more than 80% of changes need at most one iteration of resolving comments. The median wait for first feedback was under an hour for small changes and about 5 hours for very large ones. The paper compares Google with an earlier 2013 study by Peter Rigby and Christian Bird, which measured review times at AMD, three Microsoft projects and Google-led open source projects such as Chrome OS; those are the other bars below.

**Animation: Median review time reported in the Google study**
1. Median hours to approval reported by Rigby and Bird, as cited in the Google paper. The Google bar is drawn at 4 h, an upper bound: the paper reports its median for the whole review process as under 4 hours.
2. The paper links Google's speed to small changes (median 24 lines) and usually one reviewer. Different companies measured slightly different endpoints, so read this as a contrast in scale, not an exact ranking.

> **warn:** Fast does not mean shallow. Google's guide says reviewers must spend enough time that their approval really means the code meets the standard, and that if a change is too large to review quickly, the right response is to ask for it to be split into smaller changes, or at least send early comments on the overall design.

**Quiz:** Using the model with n = 2 and F = 2, a reviewer who used to take 8 hours per response now takes 4. How much does total time to merge drop?
A. From 28 h to 24 h
B. From 28 h to 16 h
C. From 28 h to 14 h
D. It does not change, since the author's work is the same

*Answer:* B. From 28 h to 16 h. Total is (n+1)R + nF. Before: 3 x 8 + 4 = 28 h. After: 3 x 4 + 4 = 16 h. Each hour saved per response is saved on all three rounds, so 4 hours faster per response saves 12 hours in total.

**Quiz:** A reviewer in another time zone sees that only two typo fixes remain. The author will be asleep for the next 10 hours. What does Google's guide suggest?
A. Request changes so the author fixes the typos, then review again tomorrow
B. Wait to approve until the typos are fixed, to keep the process strict
C. Approve with comments (LGTM with comments), noting the typos to fix before merging
D. Fix the typos and approve your own commit

*Answer:* C. Approve with comments (LGTM with comments), noting the typos to fix before merging. Minor remaining comments are exactly the case for LGTM with comments, and the guide calls it especially worth considering across time zones. Requesting another round costs the author a full extra day for two typos.

## Lesson 8: Review by email: patch versions and trailer tags

Not every open source project reviews on GitHub. The contribution norms course showed how the Linux kernel and similar projects take patches by email: subject, commit message, a line of three dashes (`---`), then the diff, with reviewer-only notes between that line and the diff, which are dropped when the patch is applied. This lesson is the review half. Its mechanics are explicit: version numbers in the subject, a changelog of what changed between versions, and **trailers** (tag lines at the end of the commit message) that record who reviewed and tested a patch. Reviewers reply **inline**: they quote the lines they are commenting on and write each comment under its line. The opposite, **top-posting**, means writing the whole reply above the quoted email, which hides which comment belongs to which line.

**Animation: A patch through three versions on a mailing list**
1. The author mails [PATCH] to the list. Reviewers reply inline, interleaving their comments with quoted lines of the patch. The kernel docs strongly discourage top-posting.
2. The author replies to each comment, says what will change and thanks the reviewer. Then sends v2, with what changed since v1 written below the --- line.
3. A tester replies with Tested-by:, the reviewer with Reviewed-by:. The author adds both tags to the patch when sending the next version.
4. v3 changes the error path substantially, so the old Tested-by may no longer apply: the author drops it and says why in the changelog. The reviewer, Rita, re-checked v3 and confirmed the Reviewed-by, so it stays. The maintainer applies it.

The version changelog (a list of changes between versions, not the commit message the kernel also calls a changelog) is the email equivalent of a reply that lists what changed. The kernel guide asks you to put it **after the `---` marker line**. Everything above that line becomes the permanent commit message; the notes between that line and the diff are for reviewers only and are stripped automatically when the patch is applied. Links to earlier versions on lore.kernel.org, the public archive of the kernel mailing lists that the kernel guide recommends linking to, help reviewers too. On lore-based projects the b4 tool automates much of this: `b4 prep` tracks the version and its cover-letter changelog, and `b4 trailers -u` collects the Reviewed-by and Tested-by tags posted on the list.

```
Subject: [PATCH v3] net: foo: fix refcount leak on probe error

<commit message explaining the problem and the fix>

Reviewed-by: Rita Reviewer <rita@example.org>
Signed-off-by: Ana Author <ana@example.org>
---
Changes since v2:
 - Moved the cleanup into a helper (Rita)
 - Dropped Tested-by from Tom: the error path changed substantially
Changes since v1:
 - Fixed the leak on the second error path too
v2: https://lore.kernel.org/...
v1: https://lore.kernel.org/...
```
*Simplified layout of a v3 patch email. The lines below --- are reviewer notes and never reach the git history.*

A changelog is the author's claim. How does a reviewer check that v3 really addressed v2's comments? With the `git range-diff` from the between-rounds lesson: apply both versions locally and compare them commit by commit. Authors can do this for the reviewer. `git format-patch --range-diff=<previous>` inserts a range-diff against the previous version into the cover letter or, for a lone patch, as commentary below the `---` line, so it is dropped on apply like the rest of the notes. For this use, format-patch sets the creation factor default to 999 (range-diff on its own uses 60), because it is comparing two versions of the same series and should pair commits generously. `--interdiff=<previous>` is the simpler sibling: a single diff from the previous version to the new one, for a series that shares the same base.

```
$ git format-patch -v3 --range-diff=pr42-v2~2..pr42-v2~1 -o out -1 pr42-v3~1
out/v3-0001-views-add-the-logs-view.patch

# inside the patch file (real output, trimmed):
Subject: [PATCH v3] views: add the /logs view

---
Range-diff against v2:
1:  95a8f82 ! 1:  95d3291 views: add the /logs view
    @@ logbook/views.py
    ...
    -+    name = params["file"]
    ...
    ++    name = params.get("file")
    ++    if not name:
    ++        return 400, "missing ?file=\n"
    ...
 logbook/views.py | 17 +++++++++++++++++

diff --git a/logbook/views.py b/logbook/views.py
```
*One patch from the toy PR #42 series sent as v3. The range-diff sits between the --- line and the diffstat, so reviewers see it and git am strips it.*

What the trailers mean, per the kernel guide:

- **Reviewed-by:** the reviewer carried out a technical review, communicated any concerns, is satisfied with the answers, and believes the patch is worthwhile and free of known issues. It is a statement of opinion, not a guarantee.
- **Tested-by:** the person successfully tested the patch in some environment.
- **Acked-by:** less formal; someone responsible for or involved with the code (often a maintainer) agrees with it landing, without necessarily reviewing it as thoroughly.
- **Signed-off-by:** the trailer you met in an earlier course: the person certifies the Developer's Certificate of Origin (DCO), a statement that they have the right to submit this code under the project's license. Every patch carries its author's sign-off.
- **Fixes:** and **Link:**, which reviewers often ask for: Fixes: names the commit that introduced the bug (at least the first 12 characters of its hash, plus its one-line summary), and Link: points to related discussion or background on the web.

> **warn:** You may not add a Reviewed-by, Tested-by or Acked-by tag for someone just because they said nice things. The kernel guide says these need the named person's explicit permission; only Cc:, Reported-by: and Suggested-by: can be added with implicit permission, and only if the person contributed under that name and address (for Reported-by: and Suggested-by:, also only when the report or suggestion was public).

Patience works as in the between-rounds lesson: the kernel expects comments within 2 to 3 weeks and asks you to wait at least a week before resubmitting or pinging, longer during merge windows. Add `RESEND` to the subject only when resending an **unmodified** patch; a changed patch gets a new version number instead.

> **key:** Whatever the tool, the author's loop is the same: answer every comment, change the code where the reviewer was right, record what changed between versions, and carry earned review credit forward only while it still applies.

**Quiz:** Your v2 patch got a Reviewed-by from Rita. For v3 you only reworded a code comment Rita asked about. For v4 you rewrote the whole locking scheme. Which is right?
A. Keep Reviewed-by in v3 and v4, since tags are permanent once given
B. Drop it in v3, because any change invalidates review
C. Keep it in v3, drop it in v4 and say why below the --- line
D. Drop it in both and add Acked-by instead

*Answer:* C. Keep it in v3, drop it in v4 and say why below the --- line. Tags received on the list should be carried into the next versions, but if the patch changes substantially they may no longer apply and should be removed, with the removal explained in the changelog after the --- separator. Converting it to Acked-by without permission would be inventing a tag.

**Quiz:** Where should "v1 to v2: renamed helper per review" go in a kernel patch email, and why?
A. Above the Signed-off-by lines, so it is preserved in git history
B. Below the --- line, because it helps reviewers but is stripped when the patch is applied
C. In a separate email after the patch
D. Nowhere; reviewers can diff the versions themselves

*Answer:* B. Below the --- line, because it helps reviewers but is stripped when the patch is applied. The kernel guide says version history is for reviewers, not the permanent changelog. Below the --- marker it is dropped automatically when the patch is applied; above the tags it would need manual removal.

## Sources

- [Google eng-practices: The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- [Google eng-practices: How to handle reviewer comments](https://google.github.io/eng-practices/review/developer/handling-comments.html)
- [Google eng-practices: How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)
- [Google eng-practices: Navigating a CL in review](https://google.github.io/eng-practices/review/reviewer/navigate.html)
- [Google eng-practices: Speed of Code Reviews](https://google.github.io/eng-practices/review/reviewer/speed.html)
- [Sadowski et al. 2018, Modern Code Review: A Case Study at Google](https://research.google/pubs/modern-code-review-a-case-study-at-google/)
- [GitHub Docs: Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub Docs: Commenting on a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/commenting-on-a-pull-request)
- [GitHub Docs: Incorporating feedback in your pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request)
- [Linux kernel: Submitting patches](https://docs.kernel.org/process/submitting-patches.html)
- [Conventional Comments](https://conventionalcomments.org/)
- [Google eng-practices: What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- [Google eng-practices: Handling pushback in code reviews](https://google.github.io/eng-practices/review/reviewer/pushback.html)
- [CPython Developer's Guide: Lifecycle of a pull request](https://devguide.python.org/getting-started/pull-request-lifecycle/)
- [GitHub CLI manual: gh pr checkout](https://cli.github.com/manual/gh_pr_checkout)
- [GitHub Docs: Checking out pull requests locally](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/checking-out-pull-requests-locally)
- [OWASP: Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [Python docs: pathlib (joining absolute paths, resolve, is_relative_to)](https://docs.python.org/3/library/pathlib.html)
- [Python docs: sequence slicing, -0 is still 0](https://docs.python.org/3/library/stdtypes.html)
- [PEP 8: Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [git-range-diff manual](https://git-scm.com/docs/git-range-diff)
- [git-format-patch manual (--range-diff, --interdiff)](https://git-scm.com/docs/git-format-patch)
