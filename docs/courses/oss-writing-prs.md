# Writing a reviewable pull request

How to shape a change so a maintainer can review it fast: one logical change per PR, a stack built from a fork, a description that explains why, tests, docs and changelog, issue links, self-review and drafts.

Open source · Core · 6 lessons · about 85 minutes · https://devdump.katkode.com/courses/oss-writing-prs

Why it matters: A reviewable PR follows the git workflow and the project's norms.

Prerequisites: [Git workflow for pull requests: fork, branch, rebase, sign-off](https://devdump.katkode.com/courses/oss-git-pr-workflow.md), [Contribution norms: CONTRIBUTING, issues, conduct, governance, email](https://devdump.katkode.com/courses/oss-contribution-norms.md)

## What you will learn

- Explain why reviewers ask for large PRs to be split and judge when a PR is too large or too small
- Split a tangled branch into a stack of focused branches whose commits each build and pass tests
- Keep a stack current from a fork with --update-refs, and rebase it with --onto after a squash merge
- Write a title and description that state the problem, approach, where to look and what was left out
- Predict when a closing keyword like Closes #123 links and closes an issue, and when GitHub ignores it
- Ship a complete PR: a failing-then-passing test, matching docs, a changelog entry and a deprecation path
- Run a self-review pass, verify pure moves, and use draft PRs to signal readiness honestly

## Lesson 1: Why a reviewer sends a big pull request back

You already know the mechanics: fork, branch, commit, push, open a pull request (PR), and you know to read CONTRIBUTING before you start. This course is about the part those steps leave open: shaping the change itself so that a busy maintainer can review it quickly and confidently.

A **reviewable** PR is one a reviewer can understand, verify and approve without reconstructing your thinking. Most PRs that stall are not wrong. They are hard to review.

Here is the running example for the whole course. You find a bug in a project's LRU cache (a cache that evicts the least recently used entry when full): expired entries still count toward the size limit, so the cache evicts live entries too early. While fixing it you also rename the module from `lru.py` to `cache/lru.py` and speed up the lookup path. You open one PR with all of it: about 640 changed lines.

**Predict:** The maintainer is friendly and the fix is correct. What is the most likely first response to the 640-line PR?

*Answer:* Most likely: **please split this up**. Google's engineering practices guide says reviewers "have discretion to reject your change outright for the sole reason of it being too large", and usually ask for "a series of smaller changes" instead. The fix you care about is 38 of the 640 lines, buried among a rename and an optimization the reviewer has to check separately.

Why does size matter so much? The reviewer, unlike you, starts with no context. Google's guide lists what small changes buy, among them: they are reviewed more quickly (it is easier to find five minutes several times than a 30-minute block), reviewed more thoroughly, less likely to introduce bugs, less wasted work if rejected, easier to merge and simpler to roll back.

**Animation: One reviewer's afternoon: one big PR vs three small ones**
1. The reviewer has other work. Their free gaps are 10, 10, 10 and 35 minutes long. A PR is only reviewed when it fits in a gap.
2. The 640-line PR needs an uninterrupted 30 minutes. The first gap that long starts at minute 150, so first feedback arrives at minute 180.
3. Split into three focused PRs of about 5 minutes each, the first is reviewed by minute 25 and all three by minute 100, using gaps the big PR could not use.
4. Simplified model: the 5 and 30 minute durations are the examples from Google's guide, not measurements. Real reviews also depend on familiarity and risk, and splitting rarely cuts the total review time; it lets each piece fit into a gap.

Real data agrees. In a study of code review at Google (Sadowski et al., 2018, published at ICSE SEIP, the Software Engineering in Practice track of the International Conference on Software Engineering), the median change modified **24 lines**, over 35% of changes touched a single file, and the median wait for first feedback was under an hour for small changes but about 5 hours for very large ones. The same paper notes that median change sizes in open source projects are similarly small.

**Animation: Median lines modified per change (Sadowski et al. 2018)**
1. Median change size at Google is 24 lines; the paper compares it with 44 at AMD and 263 at Lucent, figures it cites from Rigby and Bird.

So what counts as small? Google's guide gives a rule of thumb, not a law: about **100 lines** is usually reasonable and **1000 lines** is usually too large. File count matters too: a 200-line change in one file might be fine, but spread across 50 files it usually is not. Deleting a whole file counts as roughly one line, and a large change produced by a trusted automated refactoring tool can be bigger.

> **key:** The right size for a PR is **one self-contained change**: it does one thing, includes its tests, and leaves the system working. Line counts are a symptom; focus is the goal.

> **warn:** Misconception: "small" means "tiny". Google's guide also says a change can be too small to understand: if you add a new API, include a use of it in the same change so reviewers can judge it.

**Quiz:** A contributor's PR adds a new public function `parse_duration()` but no caller, promising "the caller comes in the next PR". What is the strongest review concern?
A. The PR is too large and should be split further
B. The PR is too small to judge: without a use, reviewers cannot tell if the API is right
C. New functions always need a separate design document first
D. It should be a draft because it has no tests

*Answer:* B. The PR is too small to judge: without a use, reviewers cannot tell if the API is right. Google's guide on small CLs (changelists, Google's internal name for a change sent for review, like a PR) says a change should not be so small that its implications are hard to understand; adding an API with a usage lets reviewers see how it will be used and avoids checking in unused APIs.

**Quiz:** Which PR is most likely to be flagged as too large, according to Google's guidance?
A. A 200-line bug fix in one file
B. A change that only deletes three obsolete files (900 removed lines)
C. A 200-line change spread across 50 files
D. A 60-line change with 40 lines of tests

*Answer:* C. A 200-line change spread across 50 files. Size includes spread. The guide says a 200-line change in one file might be okay, but across 50 files it would usually be too large. Deleting whole files counts as roughly one line each, and tests belong in the change.

## Lesson 2: One logical change per PR, and every commit builds

The Linux kernel's patch guide states the rule most projects share: **separate each logical change into a separate patch**. A patch is a change written out as a diff and sent for review; kernel contributors email patches to maintainers, so a patch plays the role a PR plays on GitHub, and a series of patches is like a PR with several commits. Its examples: a bug fix and a performance improvement to the same driver go in separate patches; an API change and a new driver that uses it go in two patches. The flip side matters too: if you make a single change to many files, group it in one patch.

Apply that to the cache PR. It contains three logical changes with very different review needs:

- **Rename** `lru.py` to `cache/lru.py` (about 410 lines, mechanical, no behavior change).
- **Fix** expired entries counting toward the size limit, plus a regression test, one that fails while the bug is present so the bug cannot quietly come back (38 lines).
- **Speedup** of the lookup path (192 lines), which needs benchmark numbers.

A reviewer checks a rename by confirming nothing else changed, a fix by reading the test, and a speedup by looking at measurements. Mixed together, they must do all three at once on every hunk (a hunk is one block of nearby changed lines in a diff, the unit a reviewer reads at a time).

**Animation: Splitting the cache PR into a stack**
1. The tangled PR: one reviewer must check a rename, a bug fix and an optimization in the same 640-line diff.
2. Pull the move into its own PR first. The kernel guide says moved code should not be modified in the patch that moves it, so the reviewer only confirms an exact move.
3. Stack the fix on top: start its branch from PR 1's branch while PR 1 is in review (Google calls this stacking). PR 2's own change is only the 38-line fix and its test. The next lesson builds this stack from a fork.
4. The speedup goes last, with numbers. Each PR is justifiable on its own and can be reviewed by the right person; the fix can merge even if the speedup is debated. One caveat: a rename of a public module is the project's call, so propose it in an issue first; if nobody asked for it, drop it and send only the fix.

> **tip:** Google's guide lists ways to split: stacking (start the next change on top of the one in review), by files that need different reviewers, horizontally by layer (for example API stub then implementation), vertically by feature, and separating refactorings from behavior changes. Small cleanups like renaming a local variable can stay in a fix.

Splitting creates a new obligation. The kernel guide says to ensure the source tree **builds and runs properly after each patch** in a series, because developers using `git bisect` may land on any commit. Bisect is a binary search between a known good and a known bad commit, so it tests only about $\log_2 N$ of $N$ candidates, and you cannot predict which ones; the later course *Reproducing bugs: minimal repros, delta debugging and git bisect* covers it in depth, but this lesson does not need it. The real run below shows what a broken commit in the middle of a series costs.

**Animation: git bisect over an 8-commit series (real run)**
1. A bug arrived somewhere in c1 to c8; c0 (before c1) is good and c8 is bad. Run with git bisect run, which runs a test script on each commit it checks out and marks the commit good or bad from the script's result; here the script fails from c6 on.
2. Git checks out c4 first ("3 revisions left, roughly 2 steps"). The test passes, so c1 to c4 are cleared.
3. Next it tests c6: it fails. The culprit is c5 or c6.
4. c5 passes, so git reports c6 as the first bad commit after 3 tests, matching log2(8) = 3. Because c6 is one focused change, its diff explains the bug.
5. Same series, but c5 is a half-done refactor that does not build, so the script skips it. Git stops with "the first bad commit could be any of" c5 and c6.

That last scene is what a broken intermediate commit costs. The git-bisect manual warns that if you skip a commit adjacent to the one you are looking for, Git cannot tell which was the first bad one. A series where every commit builds and passes tests keeps the history bisectable.

> **warn:** If the project squash-merges PRs, your intermediate commits disappear from the main branch anyway, and the PR as a whole becomes one commit. That makes **one logical change per PR** even more important: the squash cannot separate a fix from a speedup after the fact.

> **key:** Each PR (and each commit in a series) should be justifiable on its own and leave the project building and passing tests. If one depends on another, say so in the description.

**Quiz:** Your PR moves `parser.c` into `lib/` and, while there, fixes an off-by-one in the moved function. What does the kernel guide recommend?
A. Keep both in one patch so the history shows the fix where the code now lives
B. Fix the bug first, then move the code in a second patch, or move first and fix second, but never modify code in the patch that moves it
C. Move the code and reformat it in the same patch, but put the fix separately
D. Leave the move out entirely; moves are never accepted

*Answer:* B. Fix the bug first, then move the code in a second patch, or move first and fix second, but never modify code in the patch that moves it. The guide says not to modify moved code at all in the patch that moves it. That keeps the move verifiable as a pure move, and the fix shows up as a small, readable diff that history tools can track.

**Quiz:** A 5-commit series has commit 3 that does not compile (it was fixed in commit 4). Why might a maintainer ask you to fix this before merging with a merge commit?
A. Because git bisect may land on commit 3 and be unable to test it, hiding which commit introduced a later bug
B. Because CI only tests the first commit
C. Because GitHub refuses to merge a PR with a broken commit
D. Because commit 3 doubles the review time

*Answer:* A. Because git bisect may land on commit 3 and be unable to test it, hiding which commit introduced a later bug. A merge commit keeps every commit on the main branch. Bisect can check out any of them; an untestable commit must be skipped, and if it is next to the culprit, git cannot say which one is first bad.

## Lesson 3: Splitting the tangled branch into a stack, from a fork

The previous lesson drew the target: three PRs, the move, then the fix, then the speedup. This lesson builds it. Start tiny. Your fork has one branch, `everything`, with three commits: a clean move of `lru.py`, a README path update, and one `wip` commit that mixes the fix, the speedup and a stray `print()`.

You want a **stack**: a chain of branches where each one starts at the tip of the one below it, so each branch adds exactly one change. Here that is `move-lru`, then `fix-expiry` on top of it, then `faster-lookup` on top of that.

The runs below use a miniature copy of the project (a 37-line `lru.py`) with local repositories standing in for upstream and your fork, so every command and output is real. The tools come from *Git workflow for pull requests*: `cherry-pick`, `add -p` and its `s` answer (split a hunk at unchanged lines). Two more: `git restore --source=<commit> <path>` writes a file as it is in that commit into your working tree, and `git restore -p` is patch mode for discarding: the git-restore manual says it lets you "interactively select hunks in the difference between the restore source and the restore location".

```
$ git switch -c move-lru upstream/main
$ git cherry-pick upstream/main..everything~1     # the two clean commits
$ git log --oneline upstream/main..move-lru
de3f391 docs: update the module path in README
80af4c6 cache: move lru.py into a cache package
$ git switch -c fix-expiry                       # starts at move-lru's tip
$ git restore --source=everything -- cache/lru.py tests/test_lru.py
$ git add -p cache/lru.py    # s, then n (get), n (print), y y y (put)
$ git add tests/test_lru.py
$ git diff --cached --stat
 cache/lru.py      |  8 ++++++--
 tests/test_lru.py | 10 ++++++++++
 2 files changed, 16 insertions(+), 2 deletions(-)
$ git commit -m "cache: evict expired entries before size check"
$ git switch -c faster-lookup     # unstaged hunks come along
$ git restore --source=everything -- bench_lookup.py
$ git restore -p cache/lru.py     # s, then n (keep get), y (drop print)
$ git add -A
$ git commit -m "cache: look up keys directly in get()"
$ git diff --stat everything faster-lookup
 cache/lru.py | 1 -
 1 file changed, 1 deletion(-)
```
*Real run, with git's progress messages left out. upstream/main..everything~1 means the commits reachable from everything~1 (all but the wip commit) and not from upstream/main.*

Read it as three moves. **Cherry-pick** the commits that were already clean. **Pull in** the tangled file with `restore --source`, then **stage** only the fix's hunks with `add -p`, leaving the speedup and the print unstaged in the working tree. On the next branch, **discard** the print with `restore -p` and commit what remains.

The last command is the safety check. The top of the stack should hold everything the tangled branch had, minus what you meant to drop. `git diff everything faster-lookup` shows exactly one removed line, the `print()`, so no hunk was lost on the way. The textbook way to split a commit is `git rebase -i` with `edit`, then `git reset HEAD^` and `add -p` (the git-rebase manual's "Splitting commits"); restoring from `everything` instead leaves the tangled branch untouched, as the reference for this check.

**Predict:** All three branch tips look right, and the top one matches the original work. What can still be wrong with the stack before you push it?

*Answer:* A commit in the middle may not work. The fix commit was assembled hunk by hunk and has never been run on its own. `git rebase -x` (`--exec`) appends a command after every commit it replays and stops if one fails, so the run below tests each commit in place. Rebasing onto the base the stack already sits on changes nothing else: every commit has the same parent, so Git keeps it as is.

```
$ git rebase -x 'python -m pytest -q' upstream/main faster-lookup
1 passed in 0.00s        # 80af4c6 move
1 passed in 0.00s        # de3f391 README path
2 passed in 0.00s        # fix + regression test
2 passed in 0.00s        # speedup
Successfully rebased and updated refs/heads/faster-lookup.
$ git log --oneline --decorate upstream/main..faster-lookup
709934c (HEAD -> faster-lookup) cache: look up keys directly in get()
d3c4add (fix-expiry) cache: evict expired entries before size check
de3f391 (move-lru) docs: update the module path in README
80af4c6 cache: move lru.py into a cache package
```
*Real output, filtered to pytest's summary lines; the comments naming each commit were added. One branch, three branch names pointing into it.*

Now look at each PR the way a reviewer will. GitHub's docs say pull requests show a **three-dot diff**: `git diff A...B` compares the merge base of A and B (the newest commit both share) with the tip of B. Compare each branch with the one below it and every diff holds one change: the move touches 4 files (2 lines added, 2 removed), the fix adds 16 and removes 2, the speedup adds 16 and removes 8.

But compare `fix-expiry` with **main** and the move comes along: 4 files, 18 added and 4 removed. That matters, because of where PRs from a fork can point.

```
$ git diff --stat move-lru...fix-expiry
 cache/lru.py      |  8 ++++++--
 tests/test_lru.py | 10 ++++++++++
 2 files changed, 16 insertions(+), 2 deletions(-)
$ git diff --stat upstream/main...fix-expiry
 README.md              |  2 +-
 cache/__init__.py      |  0
 lru.py => cache/lru.py |  8 ++++++--
 tests/test_lru.py      | 12 +++++++++++-
 4 files changed, 18 insertions(+), 4 deletions(-)
```
*Real output. The second diff is what PR 2 shows if it targets main while PR 1 is still open.*

**The fork constraint.** A PR's base must be a branch of the repository you propose to. GitHub's guide to PRs from a fork has you pick "the branch of the upstream repository where you want to merge changes", and the README of ghstack (a stacking tool) notes that a PR "is ALWAYS created on the repository that the base branch exists on". `move-lru` exists only in your fork, so PR 2 cannot use it as its base. GitHub's native stacked pull requests do not lift this: "Stacked pull requests require all branches to be in the same repository. Cross-fork stacks are not supported."

**Animation: Publishing the stack: same repository vs from a fork**
1. Same repository (a maintainer's branches, or GitHub's stacked PRs): each PR targets the branch below it, so each shows only its own layer.
2. From a fork: move-lru is not a branch of upstream, so PR 2 cannot target it. Only PR 1 can be opened the normal way.
3. Option 1: open PR 2 against main now, as a draft that says Depends on #241 and names its one new commit. Its diff shows both changes (18 added, 4 removed).
4. Option 2: open only PR 1 and keep the other branches pushed to your fork without PRs. Nothing confusing is shown; PR 2 simply waits.
5. Either way, after PR 1 merges and you rebase (below), PR 2 against main shows only the fix: 2 files, 16 added and 2 removed. Then PR 3 follows the same path.

Which option to pick is the project's call: some reviewers like seeing the next step early, others find a PR whose diff includes another PR noisy, so check CONTRIBUTING or ask on the issue. If you have write access to the upstream repository, the constraint goes away: push the branches there and use GitHub's stacked PRs (its `gh stack` CLI extension) or ghstack, whose README says it must "push branches to the upstream repository".

Whichever you choose, the stack needs upkeep: upstream keeps moving, and PR 1 will be merged in a way that rewrites it.

**When upstream moves.** A maintainer merges an unrelated commit. If you rebase only `faster-lookup`, the other two branches stay on the old commits and the stack falls apart. `git rebase --update-refs` fixes that: the git-rebase manual says it will "automatically force-update any branches that point to commits that are being rebased". One rebase moves all three, and Git lists the extra branches it updated. The option arrived in Git 2.38 (check `git --version`), and `git config rebase.updateRefs true` turns it on by default.

```
$ git fetch upstream
$ git rebase --update-refs upstream/main faster-lookup
Successfully rebased and updated refs/heads/faster-lookup.
Updated the following refs with --update-refs:
	refs/heads/fix-expiry
	refs/heads/move-lru
$ git log --oneline --decorate --graph upstream/main~1..faster-lookup
* ee6faba (HEAD -> faster-lookup) cache: look up keys directly in get()
* 4b6d8b2 (fix-expiry) cache: evict expired entries before size check
* 6d6af1a (move-lru) docs: update the module path in README
* dfad9f3 cache: move lru.py into a cache package
* 2255b5d (upstream/main) Add LICENSE
$ git push --force-with-lease origin move-lru fix-expiry faster-lookup
```
*Real output. Rewritten branches need a force push; --force-with-lease and its limits are covered in Git workflow for pull requests.*

**When PR 1 is squash-merged.** Squash merging turns the whole PR into one new commit on main, so your two `move-lru` commits never appear there. Rebasing `fix-expiry` the usual way replays all of `upstream/main..fix-expiry`, which still includes them. Sometimes Git copes: the manual says commits that become empty because their changes are already upstream are dropped by default. But here the maintainer also reworded the README while merging, and the run shows what happens next.

**Animation: Cutting the merged bottom branch off with --onto**
1. After the --update-refs rebase: the stack sits on LICENSE. move-lru points at README, fix-expiry at fix, faster-lookup at get().
2. The maintainer squash-merges PR 1 (with a README edit) as one new commit on main. Your move and README commits are not part of main's history.
3. Plain git rebase upstream/main replays move and README too. move becomes empty and is dropped; README conflicts with the maintainer's wording.
4. git rebase --onto upstream/main move-lru faster-lookup replays only move-lru..faster-lookup (fix, get()) onto the squash. --update-refs moves fix-expiry too.

```
$ git rebase upstream/main fix-expiry
dropping dfad9f3... cache: move lru.py into a cache package -- patch contents already upstream
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
error: could not apply 6d6af1a... docs: update the module path in README
$ git rebase --abort

$ git rebase --onto upstream/main move-lru faster-lookup --update-refs
Successfully rebased and updated refs/heads/faster-lookup.
Updated the following refs with --update-refs:
	refs/heads/fix-expiry
$ git log --oneline --decorate upstream/main~1..faster-lookup
39abd3b (HEAD -> faster-lookup) cache: look up keys directly in get()
23bbeee (fix-expiry) cache: evict expired entries before size check
0cbd172 (upstream/main) cache: move lru.py into a cache package (#241)
$ git diff --stat upstream/main...fix-expiry
 cache/lru.py      |  8 ++++++--
 tests/test_lru.py | 10 ++++++++++
 2 files changed, 16 insertions(+), 2 deletions(-)
```
*Real output, hashes shortened and hint lines removed. In a second run where the squash matched the PR exactly, the plain rebase dropped both commits and succeeded; any edit during the merge breaks that.*

Read `git rebase --onto <newbase> <upstream> <branch>` as: take the commits in `<upstream>..<branch>` and replay them starting at `<newbase>`. The git-rebase manual's own example, `git rebase --onto master topicA topicB`, moves topicB off topicA in the same way. Here `<upstream>` is the old bottom branch, so its commits are cut off instead of replayed. Then rerun `git rebase -x` on the new base (both commits passed again), force-push with a lease, and PR 2's diff against main is the fix alone.

> **warn:** Do not test with `-x` during the naive rebase above. The git-rebase manual says keeping commits that become empty (`--empty=keep`) "is implied when --exec is specified unless -i/--interactive is also specified", so an emptied copy of PR 1's commit would stay in your branch instead of being dropped.

> **key:** Build the stack from upstream/main, test every commit with `rebase -x`, move the whole stack with `--update-refs`, and after the bottom PR is squash-merged cut it off with `git rebase --onto upstream/main <old bottom branch> <top branch>`. From a fork, every PR targets main: open the next one as a dependent draft, or wait.

**Quiz:** You work from a fork. PR 1 (#241) is open; your branch fix-expiry sits on top of move-lru. You want reviewers to see the fix early without confusing anyone. What can you do?
A. Open PR 2 with base move-lru, the branch in your fork
B. Use GitHub's native stacked PRs, which link the fork's branches to upstream
C. Fold the fix into PR 1 so there is only one PR to review
D. Open PR 2 against main as a draft that says Depends on #241 and names the one new commit, or keep it unopened until #241 merges

*Answer:* D. Open PR 2 against main as a draft that says Depends on #241 and names the one new commit, or keep it unopened until #241 merges. A PR's base must be a branch of the upstream repository, and GitHub's stacked PRs require all branches in one repository, so targeting move-lru or using native stacks is impossible from a fork. Folding the fix into PR 1 undoes the split. A dependent draft, or waiting, keeps each PR focused.

**Quiz:** PR 1 was squash-merged with an edit by the maintainer. Your stack is move-lru, fix-expiry, faster-lookup. Which command moves the fix and the speedup onto the new main without replaying PR 1's commits?
A. git rebase upstream/main faster-lookup
B. git rebase --onto upstream/main move-lru faster-lookup --update-refs
C. git rebase --onto move-lru upstream/main faster-lookup
D. git merge upstream/main into each branch

*Answer:* B. git rebase --onto upstream/main move-lru faster-lookup --update-refs. --onto upstream/main move-lru replays only move-lru..faster-lookup, and --update-refs moves fix-expiry along. The plain rebase replays PR 1's old commits and, as the run showed, conflicts with the edited squash. Swapping the first two arguments replays the wrong range, and merging leaves PR 1's old commits in each PR.

## Lesson 4: A title and description that explain why

The diff shows **what** changed. Only you can say **why**. Google's guide calls the description "a public record of change" that must say what is being changed and why, including decisions not reflected in the code. GitHub's own guidance asks for the problem, the approach, and where reviewers should pay special attention.

The title is the most-read line you will write. Git's manual suggests starting a commit message with a short summary line (no more than 50 characters as a soft limit), then a blank line, then the body; Git uses that first line as the title everywhere, for example as the email subject in `git format-patch`, the command that turns commits into patch emails for projects like Git and the kernel that take contributions by email. The kernel caps its summary phrase at 70 to 75 characters. Many projects prefix the area: Git's own convention is `area: summary`, such as `doc: clarify ...`. Others use Conventional Commits, `type(scope): summary` such as `fix(cache): ...`, and some check the PR title against it in CI; CONTRIBUTING says which.

**Predict:** Rank these titles for a reviewer scanning 30 PRs: (a) `Fix bug` (7 characters), (b) `cache: evict expired entries before size check` (46 characters), (c) `Fix bug where the LRU cache would sometimes keep expired entries around even after they should have been evicted` (112 characters).

*Answer:* **(b) is best.** (a) is on Google's list of bad descriptions: what bug, and what did you do? (c) has the facts but is over twice Git's 50-character guideline, so it crowds one-line views like `git log --oneline` and email subjects, where the kernel guide notes the summary is often all people see. (b) names the area, says what the change does in the imperative mood (worded as a command), and fits in 46 characters, with room left for the ` (#241)` that GitHub's default squash title adds.

**Animation: Reading the cache fix's PR description**
1. Title: area prefix, imperative mood ("evict", not "evicted" or "this PR evicts"), 46 characters. It must make sense alone in a list.
2. The problem first, in the present tense, with a concrete trigger. The kernel guide says to convince the reviewer there is a problem worth reading past the first paragraph.
3. The approach in one plain sentence, so the reviewer can check the code does what you intended.
4. Where to look and how it was tested: point the reviewer at the one function that matters, and say which test fails without the fix and what you ran.
5. What you chose not to do and why. Git's SubmittingPatches (the Git project's guide for contributors) asks for alternatives considered but discarded, which saves a review round.
6. Dependencies and links. The closing keyword links issue #123 and closes it on merge, if this PR targets the default branch.

A few rules from the kernel and Git guides that apply to any project:

- **Quantify optimizations.** If you claim a speedup or memory saving, include the numbers and the non-obvious costs.
- **Be self-contained.** Summarize the discussion rather than only linking to it; links rot and later readers may lack access. When you push a new version, keep the full description current instead of writing "v2" (version 2 of the patch) and pointing back at the old thread.
- **Imperative mood.** "Make xyzzy do frotz", not "This patch makes xyzzy do frotz" (xyzzy and frotz are the guide's placeholder names for any code and any behavior).

Now the issue link. GitHub recognizes nine closing keywords: close, closes, closed, fix, fixes, fixed, resolve, resolves, resolved, followed by `#number` (or `owner/repo#number` for another repository). They work in the PR description or in a commit message, are case-insensitive and may take a colon (`Closes: #10`). Each issue needs its own keyword.

> **tip:** From a fork, the usual case, PR 2 cannot target a branch that exists only in your fork (previous lesson), so it targets main from the start: `Closes #123` links the issue at once and closes it when PR 2 merges. Put `Depends on #241` above it for reviewers (GitHub does not enforce it); keeping PR 2 a draft is what stops an early merge. A maintainer's same-repository stack works differently, as the diagram shows.

**Animation: When Closes #123 actually closes the issue**
1. A same-repository stack (both branches live in upstream, as for a maintainer): PR 2 targets PR 1's branch, not main. You put Closes #123 in its description.
2. GitHub ignores the keyword: closing keywords are interpreted only when the PR targets the default branch. No link is created.
3. PR 1 merges and PR 2's base changes to main (by hand, automatically when PR 1's branch is deleted, or by GitHub's stacked PRs). Now the keyword is read and the issue shows the linked PR.
4. When PR 2 is merged into main, GitHub closes the issue automatically.

> **warn:** Do not write `Closes #123` on a PR that only partly addresses the issue: merging it will close the issue for everyone. Write "Part of #123" or "Refs #123" (neither is a closing keyword).

> **key:** Title: what the change does, short enough for one-line views. Body: the problem and its impact, the approach, where to look, how you tested it, what you left out, and links. The description outlives the review: Google notes it may be read by hundreds of people over the years.

**Quiz:** A project uses squash merging, and GitHub's default squash message can include the PR title and description. You titled the PR `wip` (short for work in progress) and left the body empty. What is the lasting cost?
A. The main branch can get a commit titled `wip` with no explanation, which future readers of git log and git blame will see
B. None: squash merging discards the PR title
C. GitHub blocks squash merges of PRs with short titles
D. Only the review is slowed; history is unaffected

*Answer:* A. The main branch can get a commit titled `wip` with no explanation, which future readers of git log and git blame will see. git blame shows, for each line of a file, the commit that last changed it, so that commit's message is what a later reader finds. GitHub's docs say the default squash commit message can include the PR title and description. A maintainer can edit it, but a vague title often ends up as the permanent commit summary.

**Quiz:** Which description best follows the kernel and Google guidance for a performance PR?
A. "Optimize lookup. Should be faster."
B. "v2 of the patch, see previous thread for details."
C. "Cache each key's hash so lookup skips rehashing. Before and after timings from bench_lookup are below; the cost is one extra word of memory per entry."
D. "This PR makes lookup faster and also renames lru.py."

*Answer:* C. "Cache each key's hash so lookup skips rehashing. Before and after timings from bench_lookup are below; the cost is one extra word of memory per entry.". The kernel guide asks you to quantify optimizations and describe non-obvious costs, and to keep each version self-contained instead of pointing at earlier threads. The "makes lookup faster and also renames lru.py" option also mixes two logical changes.

**Quiz:** Your fix is one of three PRs for issue #123. Which line belongs in its description?
A. Closes #123
B. Part of #123
C. Fixes: #123
D. Resolved #123

*Answer:* B. Part of #123. Close, fix and resolve in any form are closing keywords, case-insensitive and allowed a colon, so A, C and D would close the issue when this one PR merges, with two still open. "Part of" is not a keyword; the PR that completes the work can say Closes #123.

## Lesson 5: What else goes in the PR: tests, docs, changelog and compatibility

PR 2 now holds the fix and a test. Is it complete? CPython's contributor guide describes a checklist script, patchcheck (run with `make patchcheck`), that asks: Has the documentation been updated? Has the test suite been updated? Has an entry under Misc/NEWS.d/next been added? Those three questions, plus one about users, cover what maintainers routinely block a correct fix on.

A complete PR carries the **code**, a **test** that pins the behavior, **docs** that match it, a **changelog** note if the project keeps one, and a **compatibility** plan for anyone whose code it would break.

**Animation: The files of a complete PR, group by group**
1. The code change: purge expired entries before the size check. On its own, a reviewer has to trust that it fixes the bug and that it stays fixed.
2. Test: a regression test that fails on the old code and passes on the new one. Check: you ran it both ways.
3. Docs: behavior changed, so the put() docstring now says expired entries are purged first. Check: user docs and docstrings match the new behavior.
4. Changelog: one fragment for issue 123 in the bugfix category. Check: the project's changelog check passes.
5. Compatibility: this fix changes no public API, but PR 1's move did, so PR 1 gains a shim. Check: old callers keep working, with a warning.

**Tests.** CPython's guide is blunt: "Pull requests will not be accepted without the proper tests!" For a bug fix, the proper test is a **regression test**: it reproduces the bug, so it fails on the old code and passes on the new.

**Predict:** You run the new test on the commit before your fix. What should happen, and what would it mean if it passed there?

*Answer:* It should fail, with the bug's symptom. A test that also passes on the old code does not reproduce the bug, so it would not catch the bug coming back.

Prove both halves. Check out the commit below your fix, bring only the new test file over, and run it. Turning a bug report into such a test, and running exactly the right tests, are covered in later courses (*Reproducing bugs* and *CI pipelines and test suites*); you do not need them for this lesson.

```
$ git switch --detach move-lru                       # the code before the fix
$ git restore --source=fix-expiry -- tests/test_lru.py
$ python -m pytest -q
E       AssertionError: assert None == 1
E        +  where None = get('A')
FAILED tests/test_lru.py::test_expired_entry_does_not_evict_live_entry - Asse...
1 failed, 1 passed in 0.01s
$ git restore --source=HEAD --staged --worktree -- tests/test_lru.py
$ git switch fix-expiry
$ python -m pytest -q
..                                                                       [100%]
2 passed in 0.00s
```
*Real output, trimmed to the failure lines. The test puts live key A (least recently used) and key B with a 1-second TTL, waits until t=5, puts C and asserts A survived: the scenario in the PR description.*

**Docs.** The same guide says "proper documentation additions/changes should be included" in the PR, not promised for later. If a docstring or a user guide describes the old behavior, it is now wrong, and the reviewer will ask. In the fix, the `put()` docstring gains one sentence: expired entries are purged before the size check, so they never cause a live entry to be evicted.

**Changelog.** Users read a changelog to learn whether an upgrade affects them. Projects keep one in two ways.

- A **curated file**. Keep a Changelog describes `CHANGELOG.md` with an `Unreleased` section at the top and entries grouped as Added, Changed, Deprecated, Removed, Fixed and Security. Its first principle: changelogs are for humans, which is why it calls a dump of commit messages "full of noise".
- **One fragment per change**, assembled at release time. With towncrier, a fragment is a small file named after the issue and a type (feature, bugfix, doc, removal or misc by default), such as `123.bugfix.md`. CPython uses the same idea with `Misc/NEWS.d/next/` files that its `blurb add` tool creates.

```
$ towncrier check
Looking at these files:
----
1. cache/lru.py
2. tests/test_lru.py
----
No new newsfragments found on this branch.       # exit status 1
$ echo 'Fix LRUCache.put() evicting a live entry while expired entries still counted toward max_size.' > changes/123.bugfix.md
$ git add changes/123.bugfix.md
$ towncrier check --staged                        # exit status 0
$ towncrier build --draft --version 2.1.0 --date 2026-11-03
Draft only -- nothing has been written.
# tinycache 2.1.0 (2026-11-03)

## Bugfixes

- Fix LRUCache.put() evicting a live entry while expired entries still counted toward max_size. (#123)
```
*Real output from towncrier 26.9.0 on the miniature project, configured with directory = "changes" and a Markdown CHANGES.md; absolute paths shortened and progress lines removed. The file list comes from a set, so its order can differ between runs.*

[towncrier check](https://towncrier.readthedocs.io/en/stable/cli.html) compares your branch against `origin/main` by default; from a fork, where `origin` is your copy, pass `--compare-with upstream/main`. How to word the entry comes from CPython's guide, and it carries over to any project: one or two sentences, starting with an imperative verb such as Fix, Add, Remove or Deprecate, saying what a user will notice and under what conditions. Leave out the root cause, how the bug was found, the tests you added, and phrases such as "this PR". The entry above follows that; the PR description, not the changelog, is where the root cause goes.

> **warn:** If a project runs its changelog check in CI, a PR without a fragment shows a red check even when every test passes. Read CONTRIBUTING for the fragment directory and types before you open the PR, and look for the project's exemption rule: CPython, for example, needs no NEWS entry for documentation-only or test-only changes.

**Quiz:** Which entry best follows CPython's guidance for the cache fix's changelog fragment?
A. This PR fixes issue 123 by moving the purge call above the size check and adds a regression test.
B. Fix LRUCache.put() evicting a live entry while expired entries still counted toward max_size.
C. Fixed a bug found by a user where, previously, the cache code checked the size first.
D. Improve the robustness of the LRU cache.

*Answer:* B. Fix LRUCache.put() evicting a live entry while expired entries still counted toward max_size.. The guide wants an imperative verb, what changed, and what a user notices. The "This PR" entry refers to the PR and lists the implementation and tests; the "Fixed a bug found by a user" entry describes how it was found and what happened before; "Improve the robustness" is filler the guide names.

**Compatibility.** Look back at PR 1. Moving `lru.py` to `cache/lru.py` breaks every user who writes `from lru import LRUCache`. CPython's guide asks you to "put yourself in the shoes of someone whose code will be broken", and adds that new arguments should be optional, with defaults that keep the existing behavior.

The standard remedy is a **deprecation**: keep the old name working, warn, and remove it later. PEP 387, CPython's compatibility policy, adds the warning first (usually a `DeprecationWarning` naming the release where the change happens), then waits for it to appear in at least two minor Python versions, preferably five years. Semantic Versioning says incompatible API changes bump MAJOR, and the deprecation should ship in at least one minor release before the major release that removes it.

```
# lru.py, kept at the old path in PR 1
"""Deprecated alias: import LRUCache from cache.lru instead."""
import warnings

from cache.lru import LRUCache  # noqa: F401

warnings.warn(
    "the 'lru' module is deprecated and will be removed in tinycache 3.0; "
    "use 'from cache.lru import LRUCache'",
    DeprecationWarning,
    stacklevel=2,
)

# tests/test_compat.py
def test_old_import_path_still_works_and_warns():
    sys.modules.pop("lru", None)
    with pytest.deprecated_call():
        old = importlib.import_module("lru")
    from cache.lru import LRUCache
    assert old.LRUCache is LRUCache

$ python -c "from lru import LRUCache; print('ok')"
<string>:1: DeprecationWarning: the 'lru' module is deprecated and will be removed in tinycache 3.0; use 'from cache.lru import LRUCache'
ok
$ python -m pytest -q
2 passed in 0.00s
```
*Real run on Python 3.15 (the test file's imports of importlib, sys and pytest are left out here). tinycache is the made-up project of this course; 3.0 assumes it follows SemVer. Commit the shim on top of the move, so the move commit stays exact, then move the stack with --update-refs.*

Two details in that output. The warning points at `<string>:1`, the caller's line, because `stacklevel=2` blames the importer rather than the shim. And it printed at all for the same reason: since [PEP 565](https://peps.python.org/pep-0565/), Python shows a `DeprecationWarning` by default when it is attributed to `__main__`, and `stacklevel=2` attributes it to the importing script (`-c` code runs as `__main__`); without it the same command prints only ok. Warnings attributed to library modules stay hidden unless a test runner shows them, which [pytest does by default](https://docs.pytest.org/en/stable/how-to/capture-warnings.html). The test pins both promises: the old path still works, and it warns.

Last, **files you did not write by hand**. If the PR must include regenerated files (patchcheck asks whether `configure` was regenerated, if necessary), say so in the description so reviewers know which diffs are machine-made and skip them. Leave out regenerated files and lock-file churn the change does not need.

> **key:** A mergeable PR answers five questions before the reviewer asks: does a test fail without the change, do the docs match, is there a changelog entry in the project's format, does anyone's code break, and which files are generated. Fix the gaps in the same PR.

**Quiz:** Your PR renames the public argument `max_size` to `capacity` in a library that follows SemVer and is at version 2.4.0. What is the compatible way to ship it?
A. Rename it in 2.4.1, since a rename is a small fix
B. Rename it in 2.5.0 and note the change under Changed in the changelog
C. Keep both names forever with no warning, so nobody is ever disturbed
D. Accept both names in a minor release, with max_size issuing a DeprecationWarning, and drop it only in 3.0.0

*Answer:* D. Accept both names in a minor release, with max_size issuing a DeprecationWarning, and drop it only in 3.0.0. Removing max_size is an incompatible API change, which SemVer reserves for a MAJOR bump, and SemVer asks for at least one minor release that carries the deprecation first. A changelog note does not make a breaking change compatible. Keeping both silently never tells users to migrate.

## Lesson 6: Self-review the diff, then use drafts to signal readiness

Before asking anyone else, review your own PR. GitHub's guidance says a self-review can include reading the diff, checking for accidental changes, and making sure relevant builds or tests have run, and that it shows reviewers the PR is ready for their attention. Every stray debug print you catch is one review comment and one round trip you save.

**Animation: A self-review pass before asking for review**
1. git add -p shows each hunk and asks whether to stage it, so you review every change before it enters a commit and can leave unrelated edits out.
2. git diff --check flags whitespace errors. Git's own SubmittingPatches says the project is picky about whitespace and asks you to run it before committing.
3. Run the tests and the project's linters locally. The kernel guide warns a patch with basic style violations may be rejected without being read.
4. Read the Files changed tab as if you had never seen the code. Here you spot a leftover print() and an unrelated formatting change.
5. Go back, unstage the stray edits, amend, and run the pass again. This loop costs minutes; the same issues found by a reviewer cost a round trip each.
6. Clean pass. Re-read the description so it still matches the change after these edits, then ask for review. Google advises the same check again before the change lands, since changes can shift during review.

```
git fetch upstream
git rebase upstream/main          # current base, no stale conflicts
git add -p                         # stage only what belongs
git diff --cached --check          # whitespace errors in staged changes
git commit -s                      # sign off if the project requires DCO
git log --oneline upstream/main..  # one focused commit per logical step?
git diff --stat upstream/main...   # files and lines a reviewer will see
```
*A pre-review routine using the workflow from the prerequisite course. The last two commands show the PR as a reviewer will see it.*

Moves and reformatting need their own check, because they produce large diffs that hide small edits. Git detects a **rename** when a deleted file and an added file are similar enough: the git-diff manual says `-M` takes a threshold on the similarity index (the share of the file that did not change), 50% by default, and `-M100%` limits detection to exact renames. So a move that is truly pure still shows as a rename at `-M100%`, while a move that also edits code falls apart into a delete and an add. One catch: if PR 1 also keeps the deprecation shim from the previous lesson at the old path, `lru.py` is modified rather than deleted, so `-M` has nothing to pair and shows no rename at all. Add `-C100%` (copy detection, which also uses modified files as sources): it prints `lru.py => cache/lru.py | 0` for the exact copy, with the shim as its own small diff.

```
$ git diff --stat -M100% move-lru~2 move-lru       # PR 1 from the stack
 README.md              | 2 +-
 cache/__init__.py      | 0
 lru.py => cache/lru.py | 0
 tests/test_lru.py      | 2 +-
 4 files changed, 2 insertions(+), 2 deletions(-)

$ git diff everything~3 everything -- lru.py cache/lru.py | head -4
diff --git a/lru.py b/cache/lru.py
similarity index 69%
rename from lru.py
rename to cache/lru.py
$ git diff --stat -M100% everything~3 everything -- lru.py cache/lru.py
 cache/lru.py | 41 +++++++++++++++++++++++++++++++++++++++++
 lru.py       | 37 -------------------------------------
 2 files changed, 41 insertions(+), 37 deletions(-)
```
*Real output from the miniature cache project of the previous lessons. The split PR 1, before the shim, is an exact move (0 changed lines in lru.py). The original tangled branch moved and edited the file: 69% similar, so it is a rename only at the default threshold.*

Inside a file, a moved function shows as a block of deletions plus a block of additions. `git diff --color-moved` colors moved lines differently from real changes; the `zebra` mode (the default when you give no mode) marks each moved block of at least 20 alphanumeric characters, and `dimmed-zebra` also dims the uninteresting parts. Run it before you push, and mention it in the description so a reviewer can confirm the move changed nothing.

Generated files are the other big-diff source. GitHub hides paths marked `linguist-generated` in `.gitattributes` by default in diffs (and leaves them out of language statistics). Use it only if the project already does; adding a `.gitattributes` rule is its own change.

Next, signal readiness honestly. GitHub lets you open a **draft pull request**. Drafts cannot be merged, and code owners (the people or teams listed for paths in a CODEOWNERS file) are not automatically requested to review them. Drafts are for sharing work in progress, asking an early design question, or watching CI, without formally requesting review.

**Animation: Draft to ready: who gets asked, and when**
1. You open the fix as a draft to check the approach. GitHub will not let anyone merge it.
2. Code owners of cache/ are not auto-requested for drafts, so you are not spending their attention yet.
3. You self-review, push the cleanup, and finish the description.
4. Marking the PR ready for review requests reviews from the code owners. This is the moment you are asking for their time.
5. The owner asks for a larger change. GitHub's docs suggest converting back to draft to show more work is needed; it cannot be merged until marked ready again.

> **tip:** Use the project's PR template if it has one: GitHub fills it in from `pull_request_template.md` (in the root, `docs/` or `.github/`). GitHub suggests templates ask for a reference to the related issue, a description of the proposed changes, and mentions of who is responsible for reviewing.

> **warn:** Misconception: "I will clean it up after review starts." Reviewers read what is there. Opening a non-draft PR with failing tests, debug code or an empty description tells them it is ready when it is not, and spends their first pass on things you could have caught.

> **key:** Self-review first, then mark ready. A reviewable PR is focused, explained, clean, and honestly labeled as draft or ready.

**Quiz:** You want early feedback on whether your approach to a cache fix is acceptable, but tests are still failing. What is the best move?
A. Open a normal PR and ask code owners to ignore the failures
B. Wait until the change is finished before showing anyone
C. Open a normal PR with "WIP" in the title so it cannot be merged
D. Open a draft PR, state the open question in the description, and mark it ready once tests pass

*Answer:* D. Open a draft PR, state the open question in the description, and mark it ready once tests pass. A draft cannot be merged and does not auto-request code owners, so it is the right tool for early feedback. A WIP title is only a convention: GitHub does not block merging on it.

**Quiz:** During self-review you find that your editor reformatted 300 lines in a file you only touched for a 4-line fix. What should you do?
A. Leave it; formatting changes are harmless
B. Mention it in the description so reviewers can skip it
C. Unstage the reformatting (for example with git add -p) so the PR contains only the fix; send formatting separately if the project wants it
D. Squash it into the fix commit so the history is shorter

*Answer:* C. Unstage the reformatting (for example with git add -p) so the PR contains only the fix; send formatting separately if the project wants it. Accidental changes are exactly what self-review is for. They bury the real change and cause merge conflicts for others. Formatting-only changes, if wanted, are their own logical change.

**Quiz:** Your PR 1 is supposed to be a pure move. `git diff --stat -M100% upstream/main...move-lru` prints `cache/lru.py | 41 +++` and `lru.py | 37 ---`. What does that tell you?
A. The moved file was also edited, so the PR is not a pure move; find and remove the edit or move it to its own commit
B. Nothing: -M100% always splits renames into a delete and an add
C. Nothing yet: renames only appear as renames after the PR is merged
D. The two files are 100% identical, so the move is clean

*Answer:* A. The moved file was also edited, so the PR is not a pure move; find and remove the edit or move it to its own commit. -M100% only accepts exact renames, so an exact move would still print `lru.py => cache/lru.py | 0`, as PR 1's move commit does; with the shim on top, compare with -C100% instead. Rename detection works on any diff, merged or not. Here 41 added against 37 removed lines means the file changed while it moved.

## Sources

- [GitHub Docs: Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)
- [Google eng-practices: Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [Google eng-practices: Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)
- [Linux kernel: Submitting patches](https://docs.kernel.org/process/submitting-patches.html)
- [Git: SubmittingPatches](https://git-scm.com/docs/SubmittingPatches)
- [Git manual: git-commit (DISCUSSION)](https://git-scm.com/docs/git-commit)
- [Git manual: git-bisect](https://git-scm.com/docs/git-bisect)
- [GitHub Docs: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub Docs: About pull requests (drafts)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs: About pull request merges](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)
- [GitHub Docs: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Sadowski et al.: Modern Code Review, a Case Study at Google (ICSE SEIP 2018)](https://research.google/pubs/modern-code-review-a-case-study-at-google/)
- [Git manual: git-rebase (--onto, --update-refs, --exec)](https://git-scm.com/docs/git-rebase)
- [Git manual: git-diff (-M, --color-moved)](https://git-scm.com/docs/git-diff)
- [GitHub Docs: About stacked pull requests](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs)
- [GitHub Docs: Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
- [GitHub Docs: Branches (three-dot diffs in pull requests)](https://docs.github.com/en/pull-requests/reference/branches)
- [ghstack README (stacked diffs on GitHub)](https://github.com/ezyang/ghstack)
- [Python Developer's Guide: Lifecycle of a pull request](https://devguide.python.org/getting-started/pull-request-lifecycle/)
- [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)
- [towncrier tutorial](https://towncrier.readthedocs.io/en/stable/tutorial.html)
- [PEP 387: Backwards Compatibility Policy](https://peps.python.org/pep-0387/)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [GitHub Docs: Customizing how changed files appear on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/customizing-how-changed-files-appear-on-github)
