# Git workflow for pull requests: fork, branch, rebase, sign-off

Contribute to a project you cannot push to: Git's model of commits and branches, fork and upstream remotes, rebase and its conflicts, shaping commits, safe force-push, sign-off and the PR review loop.

Open source · Foundation · 9 lessons · about 109 minutes · https://devdump.katkode.com/courses/oss-git-pr-workflow

Why it matters: Git is driven from the command line.

Prerequisites: [Command line, shell and tooling: files, scripts, pipes and ssh](https://devdump.katkode.com/courses/study-command-line-shell-and-tooling.md)

## What you will learn

- Explain how the working tree, index and commits relate, and why a branch is only a movable pointer to a commit
- Set up origin and upstream remotes and explain why upstream/main is only as fresh as your last fetch
- Predict which commits get new hashes when you rebase, and undo a bad rebase with the reflog
- Resolve a rebase conflict, knowing that ours and theirs are swapped during a rebase
- Fold review fixes in with --fixup, and split, reorder and reword commits with add -p and rebase -i
- Explain when --force-with-lease protects a maintainer's commit and why --force-if-includes is needed too
- Add Signed-off-by trailers and SSH commit signatures, and say how each GitHub merge method lands commits
- Open a PR from a fork, iterate through CI and review rounds, and resync main after the merge

## Lesson 1: Git in one sitting: commits, the index and branches as pointers

Every later lesson assumes one model of Git, so start with it. Take a one-file project: `parser.c` holds one line, `int parse(const char *s);`. You add a second line declaring `read_token()` and want to record that change. Git keeps your work in three places:

- The **working tree**: the ordinary files you edit.
- The **index**, also called the **staging area**: exactly what will go into the next commit.
- The **repository**: the `.git` folder, which holds every commit.

`git add` copies a file's current content from the working tree into the index. `git commit` turns whatever is in the index into a new commit.

**Animation: One change travelling from working tree to commit**
1. After the first commit, b8c225f, all three places hold the same one-line parser.c and `git status` reports nothing to do.
2. You add the read_token() line. `git status --short` prints ` M parser.c`: the right-hand column says the working tree differs from the index. `git diff` shows the new line.
3. `git add parser.c` copies the file into the index. Status is now `M  parser.c`, left column. `git diff` prints nothing (working tree and index match); `git diff --staged` shows the line.
4. `git commit` records the index as a new commit, 5194ea9. All three places agree again, so status is clean.

```
$ git status --short
 M parser.c
$ git diff
@@ -1 +1,2 @@
 int parse(const char *s);
+int read_token(void);
$ git add parser.c
$ git status --short
M  parser.c
$ git diff                 # prints nothing
$ git diff --staged
@@ -1 +1,2 @@
 int parse(const char *s);
+int read_token(void);
$ git commit -m "parser: declare read_token()"
```
*Real output from a scratch repository, diff headers trimmed. Pro Git puts it plainly: `git diff` by itself shows only changes that are still unstaged; `--staged` (same as `--cached`) compares the index with the last commit.*

**Predict:** You add the read_token() line and run `git add parser.c`. Then you add a third line, `int x;`, without running add again. What do `git diff` and `git diff --staged` show, and what would `git commit` record?

*Answer:* `git diff` shows only `+int x;` (working tree against index). `git diff --staged` shows only `+int read_token(void);` (index against the last commit). `git commit` records the index, so the commit gets the second line but not the third, which stays an uncommitted change. `git status --short` prints `MM parser.c`: changed in both columns. All of this is from a scratch run.

The lesson: `git add` stages the file's content as it was at that moment, not the file's name.

A **commit** is a snapshot plus a little metadata. Pro Git lists what it holds: a pointer to the snapshot of the staged content, the author's name and email, the message, and pointers to the commit or commits directly before it, its **parents**. The first commit has no parent, a normal commit has one, and a merge commit has two or more.

Each commit is named by a **hash**, a long hexadecimal name computed from all of that. Lesson 3 shows exactly what goes into it and why that matters when you rewrite commits. `git cat-file -p` prints a raw commit.

```
$ git log --oneline
40d9796 lexer: add file
5194ea9 parser: declare read_token()
b8c225f parser: add parse() stub
$ git cat-file -p 5194ea9
tree 57bf8ec4a3acd8bee637d3457514baaa6a162f86
parent b8c225f8a91e555a6c6eb4d86c6620a4180800f8
author Ada Dev <ada@example.org> 1767607320 +0000
committer Ada Dev <ada@example.org> 1767607320 +0000

parser: declare read_token()
```
*The `tree` line is the snapshot and the `parent` line points at the commit before. `git log` walks those parent pointers back from the newest commit. Dates are fixed so the hashes are reproducible.*

A **branch** is not a copy of your files. Pro Git calls it a lightweight movable pointer to a commit: a file holding the 40-character hash of one commit, so creating a branch in a fresh repository writes a 41-byte file (40 characters and a newline). Each time you commit, the current branch moves forward to the new commit.

**HEAD** is how Git knows which branch you are on: a pointer to your current branch. In this repository `.git/HEAD` contains `ref: refs/heads/main`. `git switch NAME` points HEAD at another branch and updates your files to match; `git switch -c NAME` creates a branch at the current commit and switches to it.

**Animation: Branches are pointers: fast-forward, then a merge commit**
1. Three commits on main, each arrow pointing at its parent. The branch main points at 40d9796, and HEAD points at main.
2. `git switch -c feature` writes a second pointer to the same commit and moves HEAD to it. No files are copied.
3. Committing on feature creates 4a166b1 with parent 40d9796. Only the branch HEAD points at moves; main stays put.
4. `git switch main` then `git merge feature` prints `Fast-forward`: main's commit is an ancestor of feature's, so Git just moves main forward. No new commit.
5. One more commit on each branch: f9dd84b on feature, 61e2a3e on main. Neither tip is an ancestor of the other, so the branches have diverged.
6. Now `git merge feature` creates fed11fe, a merge commit with two parents. Pro Git calls this a three-way merge: both tips plus their common ancestor, 4a166b1.

```
$ git switch main
$ git merge feature
Updating 40d9796..4a166b1
Fast-forward
 lexer.c | 1 +
 1 file changed, 1 insertion(+)
# one more commit on each branch, then:
$ git merge --no-edit feature
Merge made by the 'ort' strategy.
 lexer.c | 1 +
 1 file changed, 1 insertion(+)
$ git log --oneline --graph
*   fed11fe Merge branch 'feature'
|\
| * f9dd84b lexer: declare skip_comment()
* | 61e2a3e add limits.h
|/
* 4a166b1 lexer: declare skip_space()
* 40d9796 lexer: add file
```
*Real output, Git 2.39. `--no-edit` accepts the default merge message, and `ort` is the merge strategy Git used. `git cat-file -p fed11fe` shows two `parent` lines.*

> **warn:** Misconception: a branch is a folder or a copy of the code. It is a tiny file naming one commit. Deleting a branch deletes that pointer, not the commits; commits that no branch reaches anymore are only cleaned up later, which lesson 3 returns to.

> **key:** Working tree, then `git add` to the index, then `git commit` to the repository. A commit is a snapshot plus parent pointers, a branch is a movable name for one commit, and HEAD says which branch you are on.

**Quiz:** You merge `feature` into `main` with a merge commit, then delete the branch `feature`. What happens to the commits that were on it?
A. They are deleted along with the branch
B. They stay, because the merge commit on main has feature's last commit as a parent, so main still reaches them
C. Git copies them onto main as new commits with new hashes
D. They stay only until the next git gc, which removes commits that no branch name points at

*Answer:* B. They stay, because the merge commit on main has feature's last commit as a parent, so main still reaches them. Deleting a branch deletes only the pointer, the tiny file naming one commit. The merge commit lists both tips as parents, so every commit that was on feature is still reachable from main and stays. Git only cleans up commits that nothing reaches at all.

**Quiz:** main points at commit C3. You run `git switch -c feature`, make commit C4, switch back to main and run `git merge feature`. What happens?
A. Git creates a merge commit whose parents are C3 and C4
B. Git copies C4 onto main as a new commit with a new hash
C. The merge fails because feature has a commit main lacks
D. main moves forward to C4 and no new commit is made

*Answer:* D. main moves forward to C4 and no new commit is made. C3 is an ancestor of C4, so there is no divergent work to combine. Git fast-forwards: it moves the main pointer to C4. A merge commit is only needed when both branches have commits the other lacks.

## Lesson 2: Fork, clone and two remotes: origin and upstream

You want to fix a bug in a project you cannot push to. GitHub's answer is a **fork**: a server-side copy of the repository under your account. You push to your fork, then open a **pull request** (PR) asking the original project to pull a branch from your fork into one of its branches.

The original project is called the **upstream** repository. In a PR from a fork, the **base branch** is the upstream branch you want to merge into, and the **compare** (head) branch is the branch in your fork that holds your changes.

A **remote** is a short name your local clone uses for another repository's URL. After `git clone` of your fork, the only remote is `origin`, pointing at your fork. GitHub's fork guide then has you add a second remote named `upstream` pointing at the original repository. From then on you **fetch** from upstream (to see the project's new work) and **push** to origin (your fork).

**Animation: Three repositories, two remotes, one pull request**
1. You start with only the upstream repository, which you can read but not push to.
2. Forking makes a copy on GitHub under your account. It is a separate repository that you control.
3. Cloning your fork gives you a local repository whose one remote, `origin`, is your fork.
4. `git remote add upstream URL` records the original repository too. Now `git fetch upstream` brings its new commits into your clone, read-only.
5. Your work travels one way: commit locally, push to origin. You never push to upstream; you lack permission, and it is not how the project accepts changes.
6. The PR joins the two: it asks upstream to merge your fork's branch into its base branch. Maintainers review it there.

```
git clone https://github.com/YOU/repo.git
cd repo
git remote add upstream https://github.com/ORIGINAL-OWNER/repo.git
git remote -v
# origin    https://github.com/YOU/repo.git (fetch)
# origin    https://github.com/YOU/repo.git (push)
# upstream  https://github.com/ORIGINAL-OWNER/repo.git (fetch)
# upstream  https://github.com/ORIGINAL-OWNER/repo.git (push)
git fetch upstream
git switch -c fix-parser upstream/main
```
*The setup from GitHub's fork guide, then a topic branch started from the newest upstream commit. A topic branch is a branch that holds one change. With `gh`, GitHub's official command-line tool, `gh repo fork REPO --clone=true` does the fork, clone and upstream remote in one step.*

`git fetch upstream` stores what it downloads in **remote-tracking branches** such as `upstream/main`. These are local, read-only bookmarks recording where upstream's branches were *the last time you fetched*. Nothing updates them in the background: if the project merges ten PRs this afternoon, your `upstream/main` stays where it was until you fetch again, unless a tool such as your editor runs `git fetch` for you, which lesson 7 returns to.

Git calls any name that points at a commit a **ref** (short for reference): your branches, tags and remote-tracking branches are all refs, and so is **HEAD** from lesson 1. HEAD normally points at your current branch, so `HEAD` means the newest commit of the branch you are working on.

**Animation: Remote-tracking refs move only when you fetch**
1. Simulated with real git: upstream has 3 commits. You fetched, branched from `upstream/main` and made commits A and B.
2. A maintainer merges two commits upstream. The server moves on, but your `upstream/main` still says U3: your clone has not asked.
3. `git fetch upstream` copies U4 and U5 down and moves `upstream/main`. Your branch is untouched: fetch never changes your own branches.

**Predict:** Right after the maintainer's two new commits land, but before you fetch, you run `git rev-list --left-right --count upstream/main...HEAD` (it prints commits only on the left side, then only on the right). What does it print?

*Answer:* It prints `0  2`: zero commits behind, two ahead. Git compares against your local `upstream/main`, which still points at U3. After `git fetch upstream` the same command prints `2  2` (two behind, two ahead). Both outputs come from running this exact scenario in a scratch repository.

The lesson: any "am I up to date?" check is only as fresh as your last fetch.

> **warn:** Misconception: "syncing my fork" updates my local clone. GitHub's Sync fork button updates the fork on GitHub; `git fetch upstream` plus a merge updates your local copy. GitHub's docs point out that syncing locally does not update the fork on GitHub until you push. They are separate repositories.

> **key:** Fetch from `upstream`, push to `origin`. Remote-tracking branches like `upstream/main` are snapshots from your last fetch, not live views.

**Quiz:** You cloned your fork and ran `git fetch upstream`, but it fails with "'upstream' does not appear to be a git repository". What is the most likely cause?
A. Your fork is out of date with the original repository
B. You never ran `git remote add upstream URL`, so the name is unknown
C. You need to push to origin before you can fetch
D. The original repository has a different default branch name

*Answer:* B. You never ran `git remote add upstream URL`, so the name is unknown. Cloning creates only the `origin` remote. `upstream` is just a name you add yourself with `git remote add`; until then Git does not know what it refers to. Being out of date or having a different default branch does not make the remote name unknown.

**Quiz:** You open a PR from YOU/repo branch `fix-parser` into ORIGINAL-OWNER/repo `main`. Which is the base branch?
A. `fix-parser` in your fork
B. `main` in your fork
C. `main` in the upstream repository
D. `upstream/main` in your local clone

*Answer:* C. `main` in the upstream repository. The base branch is where the changes would be merged: the upstream repository's `main`. The compare (head) branch is `fix-parser` in your fork. `upstream/main` is only your local bookmark and does not exist on GitHub.

## Lesson 3: Keeping a branch current: rebase onto upstream/main

While your PR waits, upstream keeps moving. Maintainers usually want your branch to sit on top of the current base branch, so the diff shows only your change and the project's continuous integration (CI), the build and tests that run automatically on every PR, checks it against today's code. You have two ways to catch up: **merge** upstream into your branch, which adds a **merge commit** (a commit with two parents that joins the two histories), or **rebase** your branch onto upstream, which rewrites your commits so they start from the new tip.

The git-rebase manual describes `git rebase <upstream>` (`<upstream>` is the manual's name for the branch you rebase onto, here `upstream/main`) in four steps:

1. List the commits on your branch since it branched off `<upstream>` that have no equivalent commit already in `<upstream>`.
2. Check out `<upstream>` (detached: HEAD points straight at that commit instead of at a branch).
3. Replay the listed commits one by one, like `git cherry-pick`, which takes the change one commit made, applies it where you are now, and records it as a new commit.
4. Point your branch at the last replayed commit.

The branch-off point is the **merge base**: the newest commit both histories share.

Each Git commit is named by its **hash**, also called its SHA: by default a 40-character hexadecimal SHA-1 (Secure Hash Algorithm 1) checksum that Git computes from the commit's contents. SHA-1 outputs 160 bits, and each hexadecimal character carries 4 bits, so the hash is 160 / 4 = 40 characters long. Those contents are its **tree** (the snapshot of every file), its parent commit's hash, its **author** (who wrote the change) and **committer** (who last recorded it), each with a date, and its message. Change any of these inputs and the hash changes. Git usually shows only the first 7 characters (more in large repositories), such as 820db75.

**Animation: git rebase upstream/main, with real hashes**
1. After `git fetch upstream`: upstream gained U4 and U5. Your two commits, 820db75 and a28201a, still sit on U3, the merge base.
2. Step 1: list your commits not in upstream/main: 820db75 then a28201a. Step 2: start from upstream's tip, U5.
3. Step 3: replay 820db75 on U5. Same change, new parent, so a new commit: cf67b63. A commit's hash covers its parent, so it cannot keep the old hash.
4. Replay a28201a too, giving a7b91cf. Step 4 moves `fix-parser` there. The old commits are no longer on any branch, though the reflog, Git's local record of every commit a branch has pointed to, still remembers them.

All hashes here come from running the workflow in a scratch repository with fixed dates, so they are reproducible. The figure shortens them to 6 characters to fit.

**Animation: Commits behind and ahead of upstream/main**
1. Before fetching: `0 behind, 2 ahead`. Looks current, but the reference is stale.
2. After `git fetch upstream`: `2 behind, 2 ahead`. The branches have diverged.
3. After `git rebase upstream/main`: `0 behind, 2 ahead`. Same two changes, now on top of U5.

```
git fetch upstream
git rebase upstream/main
# on a conflict, rebase stops at that commit:
git status                 # shows the conflicted files
# edit the files, then
git add parser.c
git rebase --continue
# or give up and restore the branch as it was:
git rebase --abort
```
*The conflict commands are the three the git-rebase manual lists: resolve and --continue, --abort, or --skip the commit. The next lesson works through a real conflict.*

**Predict:** Why not just merge `upstream/main` into `fix-parser` instead? Think about what the PR's commit list would show after a few rounds of catching up.

*Answer:* Each catch-up adds a merge commit to your branch, so the PR fills with "Merge branch 'main' into fix-parser" commits that are not part of your change. Many projects ask contributors to rebase instead so the branch is just their commits on top of the current base. Merging is not wrong; some projects prefer it because it never rewrites published commits. Read the project's CONTRIBUTING file, the guide maintainers keep in the repository to say how they want changes submitted.

> **warn:** Rebase rewrites history. The rule from Pro Git, the free Git book on git-scm.com: do not rebase commits that exist outside your repository and that people may have based work on. Your own PR branch is the usual exception, which is why lesson 7's force-push needs care, not a ban.

Rewriting is safe to try because nothing is lost right away. The **reflog** records every commit a branch, and HEAD, has pointed to in your clone, and `NAME@{n}` means where NAME pointed n moves ago. Right after a rebase, `fix-parser@{1}` is the tip from before it; so is `ORIG_HEAD`, which the git-rebase manual says is set to the old tip. `git reset --hard` then moves the current branch there and resets the index and working tree to match.

Two limits. The reflog is local: the manual says it records updates in the local repository, so a fresh clone has none of it. And entries expire: by default after 90 days, or 30 days for entries no longer reachable from the branch tip.

```
$ git rebase upstream/main
Successfully rebased and updated refs/heads/fix-parser.
$ git reflog fix-parser
2283712 fix-parser@{0}: rebase (finish): refs/heads/fix-parser onto 9db21ba...
204ab96 fix-parser@{1}: commit: parser: add tests
68233c7 fix-parser@{2}: commit: parser: handle empty input
a99498e fix-parser@{3}: branch: Created from upstream/main
$ git reset --hard fix-parser@{1}
HEAD is now at 204ab96 parser: add tests
```
*Undoing a rebase. This is a separate scratch run of the same two-commit story, so its hashes differ from the figure above. `@{1}` reads as one step back in this branch's reflog.*

**Predict:** Before running that `git reset --hard fix-parser@{1}`, you had a half-finished, uncommitted edit in `parser.c`. What happens to it?

*Answer:* It is gone. The git-reset manual says `--hard` resets the index and working tree, and any changes to tracked files since that commit are discarded. In our run, `git status --short` showed ` M parser.c` before the reset and nothing after it. The reflog remembers commits, never uncommitted edits, so commit work in progress, or shelve it with `git stash`, before you reset.

> **key:** Rebasing replays your commits on a new base. Every replayed commit gets a new hash because its parent changed, even if its diff is identical.

**Quiz:** You rebase a 3-commit branch onto a newer `upstream/main`. No conflicts occur, and the diffs are byte-for-byte the same. How many of your 3 commits keep their original hashes?
A. All 3, because the content did not change
B. Only the first, because it is closest to the base
C. None, because each commit's parent changed
D. It depends on whether you used --autosquash

*Answer:* C. None, because each commit's parent changed. A commit's hash covers its tree, its parent hash, its author, committer and message. Replaying onto a new base gives the first commit a new parent, which gives it a new hash, which then changes the parent of the second commit, and so on up the chain.

**Quiz:** A rebase of `fix-parser` has just finished, and you want to look at the branch as it was before. Which name points at your old tip?
A. `HEAD@{1}`
B. `fix-parser@{1}`
C. `fix-parser~1`
D. `upstream/main`

*Answer:* B. `fix-parser@{1}`. The branch's own reflog gets one entry for the whole rebase, so `fix-parser@{1}` is the tip from before it. HEAD's reflog records every replayed commit, so `HEAD@{1}` is the last one replayed, which is the new tip. `fix-parser~1` is the parent of the new tip, and `upstream/main` is the base you rebased onto.

## Lesson 4: Resolving conflicts during a rebase

Lesson 3's rebase replayed cleanly. Now make one fail. Upstream's newest commit changed one line of `parser.c`, from `return tokenize(s, 64);` to `return tokenize(s, MAX_TOKEN);`. Your branch has three commits, and the second, `parser: handle empty input`, changed that same line to `return s[0] ? tokenize(s, 64) : 0;`.

A **conflict** is two changes to the same area of a file, relative to the version both started from. The git-merge manual explains that changes to different areas are combined automatically, but when both sides changed the same area Git cannot pick one at random, so it asks you to resolve it.

```
$ git rebase upstream/main
Rebasing (2/3)
Auto-merging parser.c
CONFLICT (content): Merge conflict in parser.c
error: could not apply 1624a18... parser: handle empty input
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
$ git status
interactive rebase in progress; onto 80c146f
Last commands done (2 commands done):
   pick f234bcd parser: add parse_line()
   pick 1624a18 parser: handle empty input
Next command to do (1 remaining command):
   pick bfbab03 parser: add tests
...
Unmerged paths:
	both modified:   parser.c
```
*Real output from Git 2.39 in a scratch repository (status trimmed). Commit 1 replayed cleanly and Git stopped at commit 2 of 3. Status says interactive even for a plain rebase: the manual notes the merge backend, once called the interactive backend, now runs non-interactive rebases too.*

**Animation: The rebase stops at commit 2 of 3**
1. Your three commits sit on the old base 8d36a9f. Git starts the new branch from upstream's tip 80c146f, the MAX_TOKEN change.
2. Commit 1, parse_line(), touches lines upstream did not change, so it replays cleanly as ec271cb.
3. Commit 2 edits the line upstream edited. Git stops, writes conflict markers into parser.c and marks the file unmerged. Commit 3 waits in the todo list.
4. You fix the file, run `git add parser.c` and `git rebase --continue`. Git commits your resolution as 71a4b2e.
5. Commit 3 replays cleanly as 718d46b and fix-parser moves there. The same three changes, all with new hashes.

**Animation: Reading the conflict markers (zdiff3 style)**
1. From `<<<<<<<` to the next marker is the side Git calls ours. During a rebase that is HEAD: upstream plus the commits replayed so far. It holds the MAX_TOKEN change.
2. The `|||||||` section is the base, the line before either change. Git writes it only when merge.conflictStyle is diff3 or zdiff3. It shows what each side actually changed.
3. After `=======` comes theirs: your commit 1624a18, which added the empty-input check. Without the base you would see two different lines and have to guess what each side meant.
4. Keep both intents: your check with upstream's MAX_TOKEN. Delete every marker line, save, then `git add parser.c` to mark it resolved.

The default style shows only the two sides. To see the base too, run `git config --global merge.conflictStyle zdiff3` (Git 2.35 or later). The git-merge manual describes diff3 as adding a `|||||||` marker and the original text, and zdiff3 as the same except that lines matching on both sides near the start or end of the region are moved out of it, so the region is smaller.

While a file is conflicted, the index holds up to three versions of it, called **stages**: stage 1 the common ancestor, stage 2 ours, stage 3 theirs. That is why status says `both modified`, and why `git add` is how you mark it resolved: it replaces the stages with your one version.

> **warn:** During a rebase, ours and theirs are swapped compared with a merge. The git-rebase manual: the side reported as ours is the so-far rebased series, starting with upstream, and theirs is your working branch. So `git checkout --theirs parser.c` keeps **your** line and `--ours` keeps **upstream's**. In our run, `--ours` gave `tokenize(s, MAX_TOKEN)` and `--theirs` gave the empty check with 64.

The git-checkout manual gives the reason: rebase treats the remote's history as the shared canonical one and your branch as the outside work being integrated, so during the rebase you temporarily play the keeper of the canonical history. Once you know that, the loop is short:

```
git status                   # which files are unmerged
$EDITOR parser.c             # keep both intents, delete the markers
git diff                     # check the combined result
git add parser.c             # mark it resolved
git rebase --continue        # commit it, replay the rest

# the other two exits:
git rebase --skip            # drop this commit of yours entirely
git rebase --abort           # back to the branch as it was before
```
*The three ways out of a stopped rebase, as the hint in the output above lists them.*

`--skip` is for a commit that is no longer needed, for example because upstream already fixed the same bug another way. It throws your commit away. A quieter version of the same thing happened in testing: resolving by taking upstream's side entirely left the commit with no changes, and `git rebase --continue` dropped it without a word, so the branch went from three commits to two. The manual documents that default: commits that become empty are dropped (`--empty=drop`) unless the rebase is interactive. After any conflicted rebase, count your commits with `git log --oneline upstream/main..`.

**Predict:** At the conflict you run `git checkout --ours parser.c`, believing ours means your version, then `git add parser.c` and `git rebase --continue`. What does your branch look like afterwards?

*Answer:* Your empty-input fix is gone. During a rebase `--ours` is upstream's side, so the file now matched upstream exactly, the commit `parser: handle empty input` had nothing left to record, and Git dropped it. In our scratch repository the branch went from three commits to two, `parser: add parse_line()` and `parser: add tests`. The reflog from lesson 3 can still bring the original commit back.

A long-lived branch can hit the same conflict again and again: you rebase, upstream moves, you rebase again. **rerere** (reuse recorded resolution) records each conflict and your hand resolution, and reapplies the resolution when the same conflict comes back. Turn it on with `git config --global rerere.enabled true`.

In our run the first rebase printed `Recorded preimage for 'parser.c'` at the conflict and `Recorded resolution for 'parser.c'.` on continue. After undoing the rebase and running it again, Git printed `Resolved 'parser.c' using previous resolution.` The file was fixed but still unstaged (status `UU`): `rerere.autoUpdate` defaults to false, so you still read the result and `git add` it yourself.

> **tip:** A conflict-free result is not a correct one. Before you force-push, build and run the tests on the rebased branch. Lesson 6 shows `git rebase --exec`, which runs them after every replayed commit.

> **key:** In a rebase, ours is upstream and theirs is your commit. Resolve, `git add`, `git rebase --continue`, then check the commit count. Use `zdiff3` to see the base, and turn on rerere if you rebase the same branch often.

**Quiz:** A rebase stops on a conflict in `parser.c`. You want the file exactly as your own commit, the one being replayed, had it. Which command gives you that version?
A. `git checkout --ours parser.c`
B. `git rebase --skip`
C. `git checkout upstream/main -- parser.c`
D. `git checkout --theirs parser.c`

*Answer:* D. `git checkout --theirs parser.c`. During a rebase the sides are swapped: theirs is the commit being replayed, your work, and ours is the upstream series being built. `--skip` drops your commit, and checking out upstream/main takes upstream's file.

**Quiz:** A conflicted hunk shows `<<<<<<< HEAD` and a line, then `|||||||` and a second line, then `=======` and a third line, then `>>>>>>>`. What is the second line?
A. The common base version, shown because merge.conflictStyle is diff3 or zdiff3
B. Your commit's version
C. Upstream's version
D. A line Git could not merge on either side

*Answer:* A. The common base version, shown because merge.conflictStyle is diff3 or zdiff3. The `|||||||` section holds the original text both sides started from. Before `|||||||` is ours (in a rebase, upstream plus replayed commits), after `=======` is theirs (your commit). Comparing each side with the base shows what each one changed.

## Lesson 5: Folding review fixes into the right commit with --fixup

A reviewer comments: "`handle empty input` crashes on a null pointer." You fix it. If you add a commit called "fix review comment", the history now contains a known-broken commit followed by its repair. Projects that review commit by commit, or bisect later, want each commit to be correct on its own, so they ask you to put the fix *into* the commit it belongs to.

`git bisect` finds the commit that introduced a bug by binary search: it checks out the commit halfway between a known-good and a known-bad one, you test it, and the range halves each step. A commit that is broken for some other reason makes that test give a misleading answer.

Git has a built-in tool for this. `git commit --fixup=<commit>` makes a new commit whose title is `fixup! ` followed by the target commit's title. `git rebase -i` (interactive) opens a **todo list** in your editor before it starts: one line per commit to replay, oldest first, each beginning with an action, where `pick` means replay the commit as it is. Later, `git rebase -i --autosquash` finds each such commit, moves it right after its target, and changes its action from `pick` to `fixup`, which melds its changes into the target and throws away its message. The target keeps its own message and authorship. The other actions, such as reword, edit, squash and drop, come in lesson 6.

**Animation: What autosquash does to the todo list**
1. You commit the null-pointer fix with `--fixup` pointing at the commit it repairs. Git writes the title for you.
2. Meanwhile you also add an unrelated new commit, 7a7788e. Now run the interactive rebase with autosquash.
3. Git builds the todo list. It matched the `fixup!` title to cf67b63, moved 732b939 directly below it and set its action to `fixup`.
4. The other commits stay `pick`. Note they still get replayed: 7a7788e was after the fixup, and a7b91cf now sits on a rewritten parent.
5. Result: 3 commits. The fix is inside e7b122d. Every commit from the edited one upward has a new hash; the base U5 is untouched.

The commit message of `e7b122d` is unchanged: its subject, then a blank line, then `Signed-off-by: Ada Dev <ada@example.org>`, a sign-off line that lesson 8 explains. The fixup commit's own message was discarded, just as the git-commit manual says.

Related variants from the git-commit manual:

- `--fixup=amend:<commit>` makes an `amend!` commit, which changes the content *and* replaces the target's message.
- `--fixup=reword:<commit>` replaces only the message, ignoring staged changes.
- `--squash=<commit>` makes a `squash!` commit; autosquash marks it `squash`, which keeps both messages for you to edit.

Setting `rebase.autoSquash=true` makes interactive rebases autosquash by default.

**Predict:** You rebase with `--autosquash` but forget `-i`. Does the squashing still happen?

*Answer:* It depends on your Git version. The Git 2.44 release notes say `--autosquash` is now enabled for non-interactive rebase. On older Git, such as the 2.39 used for this course's examples, it only acts with `-i`: in our scratch repository the `fixup!` commit was left unsquashed. Writing `-i --autosquash` works on both, and lets you review the list first.

> **warn:** Fixup commits are not magic on their own. If you push `fixup!` commits and never autosquash, a PR merged with a merge commit or with rebase and merge (two of GitHub's merge methods, covered in lesson 8) lands them on main exactly as they are, `fixup!` titles and all. Autosquash before asking for the final merge unless the project says otherwise.

> **key:** `git commit --fixup=X` then `git rebase -i --autosquash BASE` puts a fix into commit X without editing the todo list by hand. Every commit after X gets a new hash.

**Quiz:** Your branch has commits P (parser), T (tests), then a `fixup! parser` commit F. After `git rebase -i --autosquash upstream/main`, what does the todo list contain?
A. pick P, pick T, fixup F
B. pick P, pick T, squash F
C. fixup F, pick P, pick T
D. pick P, fixup F, pick T

*Answer:* D. pick P, fixup F, pick T. Autosquash moves each `fixup!` commit directly after the commit whose title it names and turns its `pick` into `fixup`. So F lands between P and T. `squash` is used only for `squash!` commits, and a fixup never runs before its target.

**Quiz:** You want to fix a typo in the *message* of an earlier commit without changing any code, and let autosquash apply it. Which command creates the right commit?
A. `git commit --fixup=<commit>`
B. `git commit --squash=<commit>`
C. `git commit --fixup=reword:<commit>`
D. `git commit --amend`

*Answer:* C. `git commit --fixup=reword:<commit>`. `--fixup=reword:` creates an `amend!` commit that replaces the target's message and ignores staged changes. Plain `--fixup` keeps the target's message. `--amend` only rewrites the latest commit, not an earlier one.

## Lesson 6: Shaping commits: add -p, interactive rebase actions and good messages

Lesson 5 folded one fix into its commit. Often the mess is bigger: one commit called `wip parser stuff` that both refactors and fixes a bug. Ours extracts a helper, `read_token()`, out of `parse()`, and also adds an empty-input check to `parse_line()`. A reviewer must check a pure refactor (nothing should behave differently) and a behavior change (something should) in one diff.

Two commits, `parser: extract read_token()` and `parser: handle empty input`, are easier to review and to bisect. Why projects want one logical change per commit is the subject of the course *Writing a reviewable pull request*; this lesson is the Git mechanics.

The todo list from lesson 5 takes more actions than `pick` and `fixup`. The help text Git writes into the todo file lists them:

- `reword`: use the commit, but edit its message.
- `edit`: use the commit, but stop so you can amend it, or split it.
- `squash`: meld it into the previous commit and combine both messages.
- `fixup`: like squash, but keep only the previous commit's message.
- `drop`: remove the commit.
- `exec`: run a shell command.

You can also reorder lines, since they run top to bottom. Deleting a line drops that commit: the help text warns that if you remove a line, that commit will be lost.

**Animation: Splitting one commit with edit, reset and add -p**
1. One commit after the tag `base`: e8f5a61 wip parser stuff. Its diff has two hunks, the read_token() refactor and the empty-input check (with its test).
2. `git rebase -i base`, with the wip line changed from pick to edit. Git replays the commit and stops right after it.
3. `git reset HEAD^` (HEAD^ is the parent of HEAD) moves HEAD back one commit and the index follows, but the working tree keeps both changes, now unstaged.
4. `git add -p parser.c` offers each hunk. Answer y to the refactor and n to the check: only the refactor is staged.
5. Commit the index as `parser: extract read_token()` (085f786). The check is still waiting in the working tree.
6. Add the rest and commit `parser: handle empty input` (30aaac5), then `git rebase --continue`. One commit became two.

```
$ GIT_SEQUENCE_EDITOR="sed -i '' 's/^pick/edit/'" git rebase -i base
Stopped at e8f5a61...  wip parser stuff
You can amend the commit now, with
  git commit --amend
$ git reset HEAD^
Unstaged changes after reset:
M	parser.c
M	test.c
$ git add -p parser.c
@@ -1,10 +1,15 @@
...                                   (the read_token() refactor)
(1/2) Stage this hunk [y,n,q,a,d,j,J,g,/,s,e,?]? y
@@ -13,5 +18,6 @@ int parse(const char *s) {
 int parse_line(const char *line) {
+    if (!line || !*line) return 0;
     return parse(line);
(2/2) Stage this hunk [y,n,q,a,d,K,g,/,e,?]? n
$ git commit -m "parser: extract read_token()"
$ git add parser.c test.c
$ git commit -m "parser: handle empty input"
$ git rebase --continue
Successfully rebased and updated refs/heads/main.
$ git log --oneline base..
30aaac5 parser: handle empty input
085f786 parser: extract read_token()
```
*A real run, trimmed. `GIT_SEQUENCE_EDITOR` lets a script edit the todo list (here, pick to edit) where normally your editor opens. `sed -i ''` is the macOS form; on Linux, drop the `''`. `base` is a tag on the starting commit: a fixed name for one commit that, unlike a branch, does not move.*

`git add -p` (patch mode) walks through each **hunk**, a block of nearby changed lines, and asks whether to stage it. The git-add manual lists the answers, including `y` stage it, `n` skip it, `q` quit, `a` or `d` stage or skip the rest of the file, `s` split the hunk into smaller ones, `e` edit it by hand and `?` help. That is how one file's changes end up in two commits.

The git-rebase manual gives the recipe used above for splitting: mark the commit `edit`; when Git stops, `git reset HEAD^` rewinds HEAD by one and the index follows, but the working tree stays the same; add and commit in pieces; then `git rebase --continue`.

> **warn:** Split with `git reset HEAD^`, never `git reset --hard HEAD^`. The plain form keeps the changes in your working tree. `--hard` resets the working tree too and discards them, and only the reflog can bring the commit back.

Splitting creates commits nobody has built yet. `--exec` checks them: the git-rebase manual says it appends `exec <cmd>` after each line that creates a commit, and any command that fails interrupts the rebase.

Our branch grew to four commits. The third renamed `tok` to `word` in `parse()` but missed one use; the fourth fixed it. At the tip everything builds and `make test` passes, so you would never notice. `git rebase --exec 'make -s test' base` noticed.

```
$ git rebase --exec 'make -s test' base
Executing: make -s test
tests pass
Executing: make -s test
tests pass
Executing: make -s test
parser.c:13:19: error: use of undeclared identifier 'tok'
   13 |     return handle(tok);
      |                   ^~~
1 error generated.
make: *** [test] Error 1
warning: execution failed: make -s test
You can fix the problem, and then run

  git rebase --continue
```
*Real output, progress lines removed. `make -s test` (`-s`: do not echo each command) compiles the parser and runs a small C test program. The rebase stopped right after commit 3, 42f05e6, the one that does not compile on its own.*

**Animation: Fixing the series in the todo list**
1. First `git rebase --abort` the run that stopped. With `-i --exec`, the todo list shows the exec line Git added after every pick. Saved unchanged, it would stop at the third commit again.
2. The broken rename is line 6 and its repair is line 8. The exec on line 7 tests the rename alone, so it can only fail.
3. Change the repair's pick to fixup and delete the exec above it: the two melt into one commit, tested after both. With `--autosquash` and a `fixup!` commit, Git places exec like this for you.
4. All three tests pass. The first two commits kept their hashes, 085f786 and 30aaac5: nothing beneath them changed, so Git reused them. Only the rename became a new commit.

Last, the messages. Git's convention, which lesson 8 dissects, is a short subject line (the git-commit manual suggests under 50 characters), a blank line, then a body explaining why. The kernel guide asks for the imperative mood: `handle empty input`, not `handled empty input`. Many projects prefix the subject with the area touched; the kernel's patch guide asks for a subsystem prefix, as in `parser: handle empty input`. Others follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), where the subject starts with a type such as `fix:` (a bug fix, matching a SemVer patch release) or `feat:` (a feature, a minor release), and `!` or a `BREAKING CHANGE:` footer marks a breaking change. `reword` fixes a message without touching code. What makes a subject and body good is covered in *Writing a reviewable pull request*.

> **key:** Shape the series before review: `git add -p` to split work into commits, `git rebase -i` to reword, reorder, squash, edit or drop them, and `--exec` to prove every commit builds and passes the tests.

**Quiz:** The second of your three commits has a typo in its subject line, and its code is fine. Which todo action fixes only the message?
A. `squash`
B. `fixup`
C. `reword`
D. `drop`

*Answer:* C. `reword`. The `reword` action replays the commit as it is and opens your editor on its message. `squash` and `fixup` meld the commit into the one before it, and `fixup` also throws its message away. `drop` removes the commit.

**Quiz:** Your todo list reads: `pick A`, `exec make test`, `pick B`, `exec make test`. Commit A breaks the build and B repairs it. You want one commit that builds. Which edit works?
A. Change B to `fixup` and delete the exec line between A and B
B. Change B to `fixup` and keep both exec lines
C. Change A to `drop`
D. Move the second exec line to the top

*Answer:* A. Change B to `fixup` and delete the exec line between A and B. With the exec still between them, the test runs on A alone and fails. Deleting it and making B a fixup melds the repair into A before the one remaining test runs. Dropping A loses its change and B may no longer apply; an exec at the top only tests the base.

## Lesson 7: Pushing rewritten history: --force-with-lease and its limits

Say you already pushed `fix-parser` to your fork once (lesson 9 shows that first push and opening the PR). After a rebase, your local `fix-parser` and the one on your fork have **diverged**: the fork has a7b91cf, you have 7af2db7, and neither contains the other. A plain `git push` refuses because it would not be a **fast-forward** (the remote tip is not an ancestor of what you push). You must force. The question is how to force without destroying work you have not seen.

Someone else *can* push to your PR branch. When you open a PR from a user-owned fork, GitHub offers **Allow edits from maintainers**, which lets people with push access to upstream push commits to your branch, for example to fix a typo before merging. If a maintainer did that while you were rebasing, `git push --force` would silently delete their commit.

**Predict:** A maintainer pushed a commit to your PR branch while you were rebasing, and your editor runs `git fetch` in the background every few minutes. Does `git push --force-with-lease` still protect the maintainer's commit?

*Answer:* No. A bare lease compares the remote with your remote-tracking ref, and each background fetch moves `origin/fix-parser` to the maintainer's commit, so the lease matches and the forced push would delete it. The next diagram plays this out step by step, and shows the flag that catches it.

**Animation: Force pushing after a maintainer touched your branch**
1. You pushed your rebased branch earlier; your remote-tracking ref `origin/fix-parser` records a7b91cf.
2. The maintainer pushes a docs commit on top. The fork's tip is now c1d0e50. Meanwhile you autosquashed locally to 7af2db7.
3. Plain push: rejected `(fetch first)`. The fork holds c1d0e50, a commit your clone has never seen, so Git refuses to overwrite it. Git is protecting the remote.
4. `--force-with-lease`: Git expects the remote to still be at your tracking value a7b91cf. It is at c1d0e50, so the push is rejected `(stale info)`. The maintainer's commit survives.
5. Trap: you run `git fetch origin` (or your editor does it for you). Now `origin/fix-parser` is c1d0e50, the lease matches, and a dry run (`--dry-run`: do everything except send) shows the push would succeed as a forced update, deleting c1d0e50.
6. Adding `--force-if-includes` checks that the fetched tip c1d0e50 is reachable from your branch's reflog. It never was, so Git rejects `(remote ref updated since checkout)`.

Every rejection message above is the real output of Git 2.39 in a scratch repository. The rules come straight from the git-push manual:

- `--force-with-lease` alone protects each ref being updated by requiring its current remote value to equal your remote-tracking branch for it. The name is the manual's analogy: it is like taking a lease on the remote ref without locking it, and the push goes through only while the lease is still valid.
- `--force-with-lease=<ref>:<expect>` compares against a value you name explicitly instead.
- `--force-if-includes`, used with a lease that has no explicit value, also requires the remote-tracking tip to be reachable from your local branch's reflog, meaning you actually integrated it.

```
git fetch origin
git log --oneline HEAD..origin/fix-parser    # anything here is not in your branch
# c1d0e50 docs: note from maintainer
git cherry-pick c1d0e50                      # bring it in as a copy
git push --force-with-lease=fix-parser:c1d0e50 origin fix-parser
```
*Safe recovery: inspect what the remote has, integrate it, then force with a lease naming the exact tip you inspected. A cherry-pick copies c1d0e50, so `--force-if-includes` still rejects; the explicit lease is the guard.*

> **warn:** The manual's own warning: a bare `--force-with-lease` interacts very badly with anything that runs `git fetch` in the background, such as an IDE (integrated development environment, your code editor) or a cron job. Each background fetch refreshes the expectation, so the lease can no longer tell "I saw this" from "something fetched this".

> **tip:** Plain `--force` disables the fast-forward check and the lease checks and can make the remote lose commits. There is rarely a reason to use it on a shared PR branch.

> **key:** `--force-with-lease` says "overwrite only if the remote is still what I last fetched". Add `--force-if-includes` so a fetch alone does not count as having seen the remote's commits.

**Quiz:** You fetch, see the maintainer's commit c1d0e50 on `origin/fix-parser`, and bring it into your branch with `git cherry-pick c1d0e50`. Then you push with `--force-with-lease` and `--force-if-includes`. What happens?
A. It succeeds, because the maintainer's change is now in your branch
B. It is rejected, because the cherry-pick made a copy with a new hash, so c1d0e50 itself is not reachable from your branch's reflog
C. It succeeds, because the fetch updated your remote-tracking ref, so the lease matches
D. It is rejected, because `--force-if-includes` cannot be combined with `--force-with-lease`

*Answer:* B. It is rejected, because the cherry-pick made a copy with a new hash, so c1d0e50 itself is not reachable from your branch's reflog. With `--force-if-includes`, Git checks that the remote-tracking tip, c1d0e50, is reachable from your branch's reflog. A cherry-pick copies the change into a new commit with a new hash, so it is not, and Git rejects the push `(remote ref updated since checkout)`. Rebasing onto `origin/fix-parser` would include the commit itself; after a cherry-pick, the explicit lease in the recovery recipe is the guard.

**Quiz:** Why does a plain `git push` fail right after a successful `git rebase upstream/main` on a branch you had already pushed?
A. The pushed commits were rewritten, so the remote tip is no longer an ancestor of your local tip
B. Rebase deletes the remote branch
C. GitHub blocks pushes to branches that have an open PR
D. Rebase changes the remote URL of origin

*Answer:* A. The pushed commits were rewritten, so the remote tip is no longer an ancestor of your local tip. Without force, git push only accepts fast-forward updates. Rebasing replaced your commits with new ones, so the old remote tip is no longer in your branch's history. Pushing to a branch with an open PR is normal and updates the PR.

## Lesson 8: Sign-off, the DCO, and how your commits land upstream

Many projects (the Linux kernel and Git itself among them) require every commit to carry a line like `Signed-off-by: Ada Dev <ada@example.org>`. This is a **trailer**: a `Key: value` line in the final paragraph of a commit message. `git commit -s` (long form `--signoff`) adds it using your configured committer name and email.

The git-commit manual is careful about what it means: the meaning of a sign-off depends on the project. For the kernel and Git, it certifies the **Developer Certificate of Origin** (DCO) 1.1, a short statement published by the Linux Foundation, by which you certify that you have the right to submit the change under the project's open source license. What each clause of the DCO says, and how it differs from a contributor license agreement, is covered in the course *Open source licenses, CLAs and the DCO*, which you do not need for this one. This lesson sticks to the mechanics.

**Animation: Anatomy of a signed-off commit message**
1. Line 0 is the subject, `parser: handle empty input`. A blank line separates it from the body.
2. The body explains why. Trailers go in the last paragraph, after another blank line.
3. `git commit -s` appends `Signed-off-by: Ada Dev <ada@example.org>`. It certifies the DCO; it is not a cryptographic signature.
4. Simplified: if a patch passes through another maintainer, the kernel docs describe them adding their own sign-off below, building a chain of who handled it.

```
git commit -s -m "parser: handle empty input"

# forgot -s on existing commits? add it to every commit being rebased:
git rebase --signoff upstream/main
git push --force-with-lease --force-if-includes origin fix-parser

# check:
git log --format='%h %(trailers:key=Signed-off-by)' upstream/main..HEAD
```
*`git rebase --signoff` adds the trailer to all rebased commits (with -i, only to commits that are picked, edited or reworded). Git has no config option to sign off every commit by default; the git-commit manual points to gitfaq, Git's FAQ manual page, for why.*

> **warn:** Misconception: `-s` signs the commit. It does not. `-s` (lowercase) adds a Signed-off-by text trailer, a legal statement. `-S` (uppercase, `--gpg-sign`) adds a cryptographic signature made with your private key, by default through GPG (GNU Privacy Guard), that GitHub can show as Verified. A project may require either, both, or neither.

Setting up `-S` takes two settings if you already have an SSH key. GitHub's [signing guide](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key) gives `gpg.format ssh`, so Git signs with SSH instead of GPG, and `user.signingkey`, the path to your public key; `commit.gpgsign true` signs every commit. GitHub says SSH signature verification needs Git 2.34 or later, and shows **Verified** only if you add the key to your account as a *signing* key; adding it only as an authentication key is not enough, though the same key can be added again as a signing key.

One catch: GitHub's docs say Rebase and merge cannot keep your signature, because GitHub makes modified copies of your commits and has no access to your private key.

```
$ git config gpg.format ssh
$ git config user.signingkey ~/.ssh/id_ed25519.pub
$ git commit -S -s -m "parser: handle empty input"
# verifying locally needs a file of trusted keys:
# one line per key, "ada@example.org ssh-ed25519 AAAA..."
$ git config gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
$ git log -1 --show-signature --format='%h %s'
Good "git" signature for ada@example.org with ED25519 key SHA256:CuTm...
1461f27 parser: handle empty input
$ git cat-file -p HEAD
tree 663f5d8f9c47a36d63f8115815fe89a80c7cc0c6
author Ada Dev <ada@example.org> 1767607260 +0000
committer Ada Dev <ada@example.org> 1767607260 +0000
gpgsig -----BEGIN SSH SIGNATURE-----
 ...

parser: handle empty input

Signed-off-by: Ada Dev <ada@example.org>
```
*A real run with a throwaway key (paths shortened). The signature sits in a `gpgsig` header of the commit object; the sign-off is just text in the message. Without the allowed signers file, Git cannot verify the signature locally.*

Once approved, a maintainer merges your PR with one of GitHub's three methods. What lands on the base branch differs:

- **Create a merge commit** (the default): all your commits plus one merge commit, made with `--no-ff` (no fast-forward: always create a merge commit, even when the base branch could simply be moved forward to your tip).
- **Squash and merge**: your commits are combined into one commit. You lose per-commit history, and if you keep working on the same branch and open a new PR, already-squashed commits show up again.
- **Rebase and merge**: each commit is added individually with no merge commit. GitHub always creates new SHAs (commit hashes) and updates the committer, and drops originally empty commits.

**Animation: Commits added to main for our 3-commit PR**
1. Merge commit: your 3 commits plus 1 merge commit, so 4 new commits on main, with your original hashes preserved.
2. Squash: 1 commit. Your careful split into parser, tests and unicode tests disappears from main's history.
3. Rebase and merge: 3 commits, linear history, but with new hashes, so `git log` on main will not show 7af2db7.

> **tip:** Because squash and rebase-and-merge create new commits, `git branch -d fix-parser` may say the branch is not fully merged once `fix-parser` on your fork is gone (you deleted it, or GitHub did and you fetched with `--prune`); while `origin/fix-parser` still exists, `-d` deletes it with a warning. Check the PR page, then delete with `-D` (force delete, skipping that check) if you are sure.

> **key:** `-s` adds a Signed-off-by trailer whose meaning the project defines (often the DCO). Read CONTRIBUTING to learn whether the project wants sign-offs, fixups squashed, and which merge method it uses.

**Quiz:** A project's CI says "DCO check failed: commit 9782e95 has no Signed-off-by". The other two commits are signed off. What is the cleanest fix?
A. Add a comment on the PR saying you agree to the DCO
B. Run `git commit -S` to sign the latest commit with GPG
C. Run `git rebase --signoff upstream/main`, then force-push with a lease
D. Close the PR and open a new one with a different branch name

*Answer:* C. Run `git rebase --signoff upstream/main`, then force-push with a lease. The trailer must be in the commit message itself, so the commit has to be rewritten. `git rebase --signoff` adds it to every replayed commit (in our test, commits that already ended with the same trailer did not get a second copy), then you update the PR with a guarded force-push. `-S` is a cryptographic signature, not a sign-off.

**Quiz:** Your 3-commit PR is merged with "Rebase and merge". Back in your clone, `git fetch upstream` then `git log upstream/main` does not show 7af2db7. Why?
A. GitHub dropped your commits because they were signed off
B. Rebase and merge recreates each commit with new SHAs and updated committer information
C. Your fetch is stale and needs to be repeated
D. Rebase and merge always squashes into one commit

*Answer:* B. Rebase and merge recreates each commit with new SHAs and updated committer information. GitHub's docs say Rebase and merge always updates the committer information and creates new commit SHAs. Your changes are there, but as new commits with the same content and messages. Squashing is a different merge method.

**Quiz:** You commit with `git commit -S -s`. Where does each flag put its data?
A. Both add lines to the end of the commit message
B. `-s` signs with your SSH key and `-S` adds the Signed-off-by trailer
C. Both are stored by GitHub, outside the commit
D. `-s` adds a Signed-off-by trailer to the message; `-S` adds a gpgsig header holding a signature

*Answer:* D. `-s` adds a Signed-off-by trailer to the message; `-S` adds a gpgsig header holding a signature. In our run, `git cat-file -p HEAD` showed a `gpgsig` header between the committer line and the message, and the message ended with the Signed-off-by trailer. The trailer is a statement anyone can type; the signature can be checked against your public key.

## Lesson 9: Opening the PR and iterating through review

You have a clean, tested, signed-off branch. Now put it in front of reviewers. The first push to your fork uses `-u` (`--set-upstream`). The git-push manual says it adds an upstream tracking reference for the branch, so afterwards a bare `git push` or `git status` knows that `fix-parser` goes with `origin/fix-parser`.

Then open the PR. GitHub's guide for forks: go to the original repository, click **Compare & pull request**, then **compare across forks**, choose the upstream base branch, choose your fork and `fix-parser` as the head side, and write a title and description. The same form has the **Allow edits from maintainers** box that lesson 7 warned about.

```
$ git push -u origin fix-parser
 * [new branch]      fix-parser -> fix-parser
branch 'fix-parser' set up to track 'origin/fix-parser'.
$ git status -sb
## fix-parser...origin/fix-parser

# the same PR from the terminal with GitHub's CLI (not run here):
gh pr create --base main --head YOU:fix-parser \
  --title "parser: handle empty input" --body "Fixes #12 ..." --draft
```
*The push is real output against a local bare repository standing in for the fork. The gh line was not run, since it needs a GitHub account. Per the gh manual, `--head` accepts `<user>:<branch>` to pick the head repository, and `--draft` opens a draft.*

A **draft** PR cannot be merged, and code owners are not automatically asked to review it; marking it ready for review (the button, or `gh pr ready`) does that. When a draft is the right signal, and what the title, description and template should say, is covered in *Writing a reviewable pull request*.

A closing keyword such as `Fixes #12` in the description links issue 12, and GitHub closes it when the PR merges into the default branch ([docs](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)).

Next come **status checks**. GitHub's [docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks) say they show whether commits meet the conditions set for a repository, and usually come from external systems such as CI builds and tests. If the base branch is protected and requires a check, that check must pass before the PR can merge. Reading a red check and reproducing it locally is the subject of *CI pipelines and test suites*.

**Animation: One PR, two review rounds**
1. Simplified story. You push and open the PR. CI runs on the branch tip and a test fails.
2. You fix it in a new commit and push. A push to the branch updates the PR, and CI runs again on the new tip.
3. Round 1: the reviewer leaves two line comments and requests changes.
4. You answer each comment and push `fixup!` commits, so the reviewer can read only what changed since their last look. Then re-request review.
5. Round 2: the reviewer reads the two small commits and approves.
6. If the project wants a clean series, autosquash now and force-push once with a lease. CI runs on the rewritten commits, which are what will be merged.
7. A maintainer merges with one of the three methods from lesson 8.

Projects disagree about *when* to rewrite during review, so read CONTRIBUTING. A common pattern: while review is going on, push new commits, often lesson 5's `fixup!` commits. GitHub's Commits tab shows how the PR branch changed over time, so a reviewer can read just the new ones. A force-push replaces commits the reviewer already read with new hashes, which can make "what changed since I looked" harder to see. `git range-diff` (Git 2.19 or later) compares the old and new series, and the force-push event on the pull request page has a Compare link. Once approved, autosquash and force-push once with `--force-with-lease --force-if-includes` (lesson 7). Other projects want each round force-pushed as a clean series, or squash-merge so it does not matter. How to answer the comments themselves is covered in *Code review: responding to and giving review*.

```
# review round: a fixup for the commit the comment is about
$ git commit -a --fixup=HEAD
$ git push
   a99f78f..ae54f41  fix-parser -> fix-parser
$ git log --oneline upstream/main..
ae54f41 fixup! parser: handle empty input
a99f78f parser: handle empty input

# after approval: fold it in, then one guarded force-push
$ git rebase -i --autosquash upstream/main
$ git push --force-with-lease --force-if-includes
 + ae54f41...ce064d2 fix-parser -> fix-parser (forced update)
```
*Real output against the local stand-in for the fork, from a separate one-commit scratch run, so its hashes differ from earlier lessons. `-a` stages every modified tracked file first. During review each push is a fast-forward; the `+` and `(forced update)` mark the single rewrite at the end.*

Sometimes you need someone else's PR locally, to test it or review it properly. GitHub keeps each PR's head commit under a read-only ref, `refs/pull/<number>/head`, and its docs give `git fetch origin pull/ID/head:BRANCH_NAME`. In a fork setup the project's repository is your `upstream` remote, so you fetch from `upstream`. `gh pr checkout NUMBER` does the same in one step. The docs warn that the `refs/pull/` namespace is read-only: pushing to it fails, so push your work to a branch of your own instead.

```
$ git fetch upstream pull/7/head:pr-7
 * [new ref]         refs/pull/7/head -> pr-7
$ git switch pr-7
```
*Simulated: in the scratch setup we created `refs/pull/7/head` in the local stand-in for upstream by hand, because only GitHub creates these refs.*

After the merge, resync and clean up. Update your local `main` from upstream with `--ff-only`, which the git-merge manual says refuses to merge unless the result can be a fast-forward, so a stray local commit on `main` makes the command fail instead of quietly creating a merge commit. Push `main` to your fork if you want it current. Then delete the topic branch locally and on your fork.

```
$ git switch main
$ git fetch upstream
   c27d723..c7ede48  main       -> upstream/main
$ git merge --ff-only upstream/main
Updating c27d723..c7ede48
Fast-forward
$ git push origin main
   c27d723..c7ede48  main -> main
$ git branch -d fix-parser
Deleted branch fix-parser (was ce064d2).
$ git push origin --delete fix-parser
 - [deleted]         fix-parser
```
*Real output from the scratch setup, where the PR was merged with a merge commit, so `-d` saw the branch as merged. After squash or rebase and merge, lesson 8 explains why you may need `-D`.*

> **warn:** Misconception: a PR is a frozen snapshot. It follows your branch: every push to `fix-parser`, force-pushes included, changes what reviewers see and what will be merged. Start unrelated work on a new branch from `upstream/main`, not on a branch with an open PR.

> **key:** Push with `-u`, open the PR against upstream's base branch, let CI run, answer review with new or `fixup!` commits, rewrite once at the end if the project wants a clean series, and resync `main` with `--ff-only` after the merge.

**Quiz:** Mid-review, a reviewer asks you to change one line. CONTRIBUTING says reviewers want to see incremental changes during review and that history is cleaned up before merge. What do you push?
A. A `fixup!` commit for the affected commit, autosquashed once the PR is approved
B. A rebased, autosquashed series with a force-push, so the PR always looks final
C. Nothing yet; you reply that you will fix it after the merge
D. A new PR containing the corrected line

*Answer:* A. A `fixup!` commit for the affected commit, autosquashed once the PR is approved. The project asked for incremental changes during review, so a new commit lets the reviewer read only the change. A `fixup!` commit is marked for later: autosquash folds it into the right commit when the project wants the clean series. Rewriting every round goes against what the project asked for.

**Quiz:** You want to try PR #42 of the project locally. Your remotes are `origin` (your fork) and `upstream` (the project). Which command fetches it into a branch named `pr-42`?
A. `git fetch origin pull/42/head:pr-42`
B. `git push upstream pr-42:refs/pull/42/head`
C. `git fetch upstream pull/42/head:pr-42`
D. `git switch upstream/pr-42`

*Answer:* C. `git fetch upstream pull/42/head:pr-42`. PR refs live in the repository the PR was opened against, here `upstream`. Your fork has no `refs/pull/42`. Pushing to `refs/pull/` fails because that namespace is read-only, and no remote-tracking branch called `upstream/pr-42` exists.

## Sources

- [GitHub Docs: Fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
- [GitHub Docs: Syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)
- [GitHub Docs: Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
- [GitHub Docs: About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)
- [git-rebase manual](https://git-scm.com/docs/git-rebase)
- [git-push manual (--force-with-lease, --force-if-includes)](https://git-scm.com/docs/git-push)
- [git-commit manual (--fixup, --signoff)](https://git-scm.com/docs/git-commit)
- [git-interpret-trailers manual](https://git-scm.com/docs/git-interpret-trailers)
- [Developer Certificate of Origin 1.1](https://developercertificate.org/)
- [Linux kernel: Submitting patches (Sign your work)](https://www.kernel.org/doc/html/latest/process/submitting-patches.html)
- [Pro Git: Rebasing (and its perils)](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [Pro Git: Recording changes to the repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [Pro Git: Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Pro Git: Basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Pro Git: Rewriting history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
- [git-merge manual (conflict styles, --ff-only)](https://git-scm.com/docs/git-merge)
- [git-checkout manual (--ours and --theirs in a rebase)](https://git-scm.com/docs/git-checkout)
- [git-rerere manual](https://git-scm.com/docs/git-rerere)
- [git-reflog manual](https://git-scm.com/docs/git-reflog)
- [git-reset manual](https://git-scm.com/docs/git-reset)
- [git-add manual (--patch)](https://git-scm.com/docs/git-add)
- [GitHub CLI manual: gh pr create](https://cli.github.com/manual/gh_pr_create)
- [GitHub Docs: Checking out pull requests locally](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/checking-out-pull-requests-locally)
- [GitHub Docs: About commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
