# Contribution norms: CONTRIBUTING, issues, conduct, governance, email

Where a project's rules live, when to open an issue first, codes of conduct and coordinated disclosure, AI-tool policies (LLVM to QEMU), who decides (CODEOWNERS, votes, RFCs), and email patch workflows.

Open source · Foundation · 6 lessons · about 92 minutes · https://devdump.katkode.com/courses/oss-contribution-norms

Why it matters: Norms describe how issues and PRs flow, so know the PR workflow first.

Prerequisites: [Git workflow for pull requests: fork, branch, rebase, sign-off](https://devdump.katkode.com/courses/oss-git-pr-workflow.md)

## What you will learn

- Locate a project's CONTRIBUTING, CODE_OF_CONDUCT and SECURITY files using GitHub's lookup order and account defaults
- Decide when to open an issue before a pull request, and compute the breakeven from a simple expected-cost model
- Write issues that pass a project's forms and link PRs with closing keywords that actually close the issue
- Explain the Contributor Covenant enforcement ladder and route conduct and security reports privately
- Follow coordinated disclosure: what happens after a private report, and whose deadline applies
- Compare LLVM, Linux kernel and QEMU policies on AI tools and write a commit that complies with each
- Identify who decides in a project (BDFL, votes, CODEOWNERS) and when a change needs an RFC or PEP first
- Format, address and rehearse a patch series for an email-based project with format-patch and send-email

## Lesson 1: Where a project's rules live and how GitHub finds them

In the previous course you learned the mechanics of a pull request: fork, branch, rebase, sign off. Mechanics are only half of getting a change merged. Every project also has **norms**: written rules about what it wants, how to propose it, how people must behave, and (more and more) whether AI tools may be used. A technically perfect PR that ignores them is often closed without review.

The rules live in a small set of conventional files, which GitHub calls **community health files**. The [Open Source Guides](https://opensource.guide/how-to-contribute/), a free set of guides on open source that GitHub publishes at opensource.guide, list the ones a newcomer should read first:

- `LICENSE`: the legal terms. Without one, the project is not open source.
- `README`: what the project is and how to use it.
- `CONTRIBUTING`: how to contribute, which kinds of help are wanted, and how the process works.
- `CODE_OF_CONDUCT`: how participants must behave and how violations are handled.

GitHub supports a few more: `SECURITY.md` (how to report a vulnerability), `SUPPORT.md` (where to ask for help), `FUNDING.yml` (sponsor button), plus **issue templates** in `.github/ISSUE_TEMPLATE/` and a **pull request template** such as `.github/pull_request_template.md`. A name ending in `.md` marks a Markdown text file, and `.yml` marks a YAML file: YAML (short for YAML Ain't Markup Language) is a plain text format of `key: value` lines used for configuration. Templates pre-fill or structure what you type when you open an issue or PR.

**Animation: Where GitHub looks for CONTRIBUTING**
1. A CONTRIBUTING file may sit in three places in the repository itself. Names are not case sensitive. Here .gh stands for the .github folder.
2. If several exist, GitHub links the first one it finds in this order: the .github folder, then the root, then docs.
3. Nothing in .github? It checks the repository root next, then the docs folder.
4. Still nothing: GitHub falls back to the owner's public repository named .github and searches it in the same order. One file there covers every repo of the account that lacks its own.
5. Exception: LICENSE has no account-wide default. It must be in each repository so it travels with every clone, package and download.

GitHub makes the file hard to miss: when someone opens an issue or a pull request, they see a link to the contributing guidelines, and a repository with a `CONTRIBUTING.md` also gets a Contributing tab next to the README. So "I did not see the rules" is rarely a convincing excuse in a review thread.

> **warn:** A repository with no `CONTRIBUTING.md` in its file list may still have one. It can be in `.github/` or `docs/`, or inherited from the organization's `.github` repository, which never shows up in the repository's own files or clone. Use the link GitHub shows on the new issue or PR page.

What a CONTRIBUTING file typically says, according to GitHub's own guidance: the steps for creating good issues or pull requests, links to external documentation, mailing lists or a code of conduct, and community and behavioural expectations. In practice it also tells you how to build and test, the commit message format, whether a sign-off is required, and which channel to use for questions.

Before investing time, the Open Source Guides also suggest checking that the project is alive: does it have a license, do maintainers respond to issues and pull requests, are issues getting closed, and were PRs merged recently? A great contribution to an abandoned project still gets no response.

> **key:** Read in this order before you touch code: LICENSE (the terms your contribution is released under), CONTRIBUTING (how), CODE_OF_CONDUCT (how to behave), SECURITY (if your finding is a vulnerability). Ten minutes of reading avoids a rejected PR.

**Quiz:** An org keeps CONTRIBUTING.md only in its public `.github` repository. Repo `org/tool` has `docs/CONTRIBUTING.md`. Which file does GitHub link when you open a PR on `org/tool`?
A. `docs/CONTRIBUTING.md`, because the repository's own file wins over the account default
B. The org-wide file, because the .github repository always takes precedence
C. Neither: the file must be in the repository root to be linked
D. Both are shown, merged into one page

*Answer:* A. `docs/CONTRIBUTING.md`, because the repository's own file wins over the account default. The account-level `.github` repository is a fallback used only when the repository has no file of that type. The repository's own file in `.github/`, root, or `docs/` wins, checked in that order.

**Quiz:** Which community health file can NOT be provided as an account-wide default from the `.github` repository?
A. CODE_OF_CONDUCT.md
B. SECURITY.md
C. LICENSE
D. Issue templates

*Answer:* C. LICENSE. GitHub's docs say you cannot create a default license file: it must live in each repository so it is included when the project is cloned, packaged or downloaded. Defaults in the `.github` repository are not part of clones.

## Lesson 2: Issue first: when to ask, how to report, how to claim work

An **issue** is a public thread in the project's tracker. The Open Source Guides describe issues as starting a conversation and pull requests as starting work on a solution. You should usually open an issue to report an error you cannot solve yourself, to discuss a high-level idea, or to propose a new feature. You can go straight to a PR for small fixes (a typo, a broken link, an obvious error) or for work already agreed in an issue.

**Predict:** You spend a weekend writing a feature nobody asked for and open a 2,000-line PR. The code is good. What is the most likely outcome?

*Answer:* Often a polite close or no response at all. Maintainers must weigh whether the feature fits the project's direction and whether they want to maintain it for years, and a large unrequested change is expensive to review. The Open Source Guides' advice is direct: **if you want to make a substantial contribution, open an issue to ask before working on it.**

Why ask first? A simple model makes the tradeoff concrete. Say the work takes $H$ hours, and there is a probability $p$ that maintainers would decline the idea no matter how good the code is (out of scope, already planned differently, too costly to maintain). Writing an issue and reading the reply costs you about $c$ hours. If you skip the issue, you lose all $H$ hours with probability $p$. Averaged over many such tasks, that is $p$ times $H$ hours lost: this average is called the **expected loss**. If you ask first, a rejection costs only the issue, so you spend about $c$ hours whatever the answer. Asking first wins when $p$ times $H$ is bigger than $c$. Divide both sides by $p$: ask first when $H$ is bigger than $c$ over $p$, the **breakeven** size.

$$
\mathbb{E}[\text{lost}_{\text{PR first}}] = pH \qquad \mathbb{E}[\text{lost}_{\text{issue first}}] \approx c \qquad \text{ask first when } H > \frac{c}{p}
$$
*E of lost is the expected hours lost on each path. Simplified model: it assumes the issue reply reliably reveals a rejection, and ignores the design feedback you also get.*

**Animation: Expected hours lost: PR first vs issue first**
1. With p = 0.3 and c = 0.5 h, the lines cross at H = c/p = 1.67 h. For a 20 hour feature, PR first loses 6 h on average versus 0.5 h for asking.
2. An obvious bug fix has a low decline chance. At p = 0.05 the breakeven rises to 10 h, so a quick fix can go straight to a PR, as the guides suggest.
3. A big feature in a project with a firm roadmap: p = 0.5 and asking takes longer (c = 2 h). Breakeven is 4 h, so any real feature work should start with an issue.

**Animation: Expected hours lost for three tasks (c = 0.5 h)**
1. A typo fix: H = 0.25 h, p = 0.05. PR first loses 0.01 h on average, asking costs 0.5 h. Just open the PR.
2. A bug fix: H = 4 h, p = 0.2. PR first loses 0.8 h on average, asking costs 0.5 h. Ask first.
3. A new feature: H = 20 h, p = 0.4. PR first loses 8.0 h on average, asking costs 0.5 h. Ask first.

Before opening anything, **search**: the README, the docs, and the issue tracker including *closed* issues. Duplicates cost triagers time: **triage** is the work of sorting new issues, checking each is valid and new, labelling it and deciding its priority, and triagers are the people who do it. When you do file a bug, give context: what you tried, what happened, what you expected, and how to reproduce it. The guides contrast "X doesn't happen when I do Y" with "X is broken! Please fix it."

Many projects enforce structure with **issue forms**: YAML files in `.github/ISSUE_TEMPLATE/` that render as a web form with required fields. A `config.yml` in the same folder controls the template chooser. GitHub gives each person a role on a repository, from least to most access: Read, Triage, Write, Maintain and Admin. Triage lets someone label, assign and close issues without being able to push code. Step through a small setup.

**Animation: What an issue form and chooser config do**
1. With blank issues disabled, people with Read or Triage roles see only the configured templates. Write, Maintain and Admin users still see a Blank issue option marked Maintainers only.
2. Contact links send some reports outside the tracker. A security link here steers vulnerabilities away from public issues.
3. Every issue form must include the top-level keys name, description and body. The name must be longer than 3 characters or the template is not shown.
4. Labels are applied automatically, so new reports land in the triage queue. A label that does not exist in the repo is not added.
5. A required textarea blocks submission until filled. On submit, answers are converted to Markdown in the issue body.

To take on an existing issue, **comment that you are working on it** so others do not duplicate the work. If the issue is old, ask first whether it is still wanted. Maintainers often label beginner-friendly work `good first issue`; adding it makes GitHub more likely to surface the issue to newcomers, and appending `/contribute` to a repository URL lists them.

**Animation: From bug to merged fix, with CI and a review round**
1. You search open and closed issues, find nothing, and file a report through the form.
2. A maintainer confirms the bug and labels it. You comment to claim it, so nobody else starts the same fix.
3. Your PR description says Closes #37. GitHub links the two, so anyone reading the issue sees a fix in progress.
4. Opening the PR starts the project's automated checks (continuous integration: build, tests, linters). One fails, so you fix it and push again before asking anyone to read the code.
5. No review after a week? A polite public ping in the PR thread is fair. Do not email maintainers privately about it.
6. A maintainer reviews and asks for changes. You answer each comment, push a revision and re-request review. Real PRs often take more than one round like this.
7. When the PR is merged into the default branch (the branch a repository opens on, usually main), the closing keyword closes issue #37 automatically.

The review round in the middle is a course of its own. What makes a PR easy to review (one logical change, small diffs, a description that says what, why and how it was tested) is taught in the later course *Writing a reviewable pull request*, and how to answer, disagree with and wait for review is in *Code review: responding to and giving review*. The rebase and fixup mechanics for each revision are in the prerequisite git workflow course. Here the point is only that a PR does not jump from opened to merged: CI and at least one review sit in between.

> **warn:** Closing keywords (`close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`) only work when the PR targets the repository's **default branch**. Aimed at a release or feature branch, the keyword is ignored and the issue stays open after merge.

**Quiz:** Your PR targets the `release-2.x` branch and its description says `Fixes #88`. It is merged. What happens to issue #88?
A. It closes, because Fixes is a closing keyword
B. It stays open, because keywords only act on PRs into the default branch
C. It closes only if you also wrote Fixes in the commit message
D. It is reopened automatically when the next release ships

*Answer:* B. It stays open, because keywords only act on PRs into the default branch. GitHub interprets closing keywords only when the PR targets the default branch. Otherwise no link is created and merging has no effect on the issue.

**Quiz:** Using the model above, you want to fix a confusing error message (about 1 hour, decline chance about 0.1) and writing an issue costs about 0.5 hours. What is the sensible move?
A. Open an issue first: always ask before any code
B. Do nothing: small fixes are not real contributions
C. Email the maintainer to ask privately
D. Open the PR directly: expected loss 0.1 h is below the 0.5 h cost of asking

*Answer:* D. Open the PR directly: expected loss 0.1 h is below the 0.5 h cost of asking. Expected loss for PR first is $pH$ = 0.1 x 1 = 0.1 h, less than $c$ = 0.5 h, and the breakeven is $c/p$ = 5 h. Small, obvious fixes go straight to a PR, unless CONTRIBUTING says otherwise. Private email goes against the norm of public communication.

## Lesson 3: Codes of conduct: scope, reporting and the enforcement ladder

A **code of conduct** (CoC) sets ground rules for behaviour and says how violations are handled. Most projects do not write one from scratch: they adopt a template, and the most widely used is the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Its version 2.1 has six sections: a pledge, standards (examples of good and unacceptable behaviour), enforcement responsibilities, scope, enforcement (where and how to report), and enforcement guidelines, plus an attribution note.

**Scope** matters more than people expect. Contributor Covenant 2.1 applies within all community spaces (issues, PRs, chat, forums, events) and also when someone officially represents the community in public, for example posting from an official account or acting as an appointed representative at an event. Community leaders may remove, edit or reject comments, commits, code, issues and other contributions that do not follow it.

**Animation: Contributor Covenant 2.1 enforcement ladder**
1. Reports go to the leaders named in the CoC, who must review them promptly and fairly and protect the reporter's privacy.
2. Correction: for unprofessional or unwelcome behaviour, such as inappropriate language. A private written warning explaining why; a public apology may be requested.
3. Warning: a single incident or series of actions. No interaction with the people involved for a set period, including on social media. Breaking that can lead to a ban.
4. Temporary Ban: a serious violation, including sustained inappropriate behaviour. No interaction or public communication with the community for a set period.
5. Permanent Ban: a pattern of violations, harassment of an individual, or aggression toward classes of people. Dashed arrows show escalation when earlier terms are broken.

Leaders choose the level by community impact, not strictly in order: a single serious violation can go straight to a temporary ban. The 2.1 text credits Mozilla's enforcement ladder as the inspiration. Version 3.0 of the Covenant reframes the section as **addressing and repairing harm**, with a ladder of Warning, Temporarily Limited Activities, Temporary Suspension and Permanent Ban, and suggested repair steps at every level below Permanent Ban (which allows no repair). It also says lower rungs may be skipped for severe violations.

> **warn:** A CoC is not only about insults. Contributor Covenant 2.1 lists publishing others' private information (an address, an email) without explicit permission as unacceptable, and it covers private harassment too.

Two kinds of reports should **not** go in a public issue: conduct reports and security vulnerabilities. A CoC names its own contact (the template has a placeholder for the project to fill in). For vulnerabilities, read `SECURITY.md`, which tells you the supported versions and how to report. Some repositories also enable GitHub's **private vulnerability reporting**: a Report a vulnerability button on the Security and quality tab that sends the report only to maintainers.

**Animation: Routing a report to the right channel**
1. Ordinary bugs and feature ideas belong in public, where others can learn from and join the discussion.
2. A vulnerability in a public issue tells attackers before users can patch. Follow SECURITY.md; if there is no policy and no private reporting, open an issue asking only for a security contact.
3. Conduct problems go to the people named in the CoC, who must protect the reporter's privacy. The Open Source Guides allow private contact for exactly these two cases.

What happens after a private report has a name: **coordinated disclosure**, a joint effort in which the reporter and the maintainers keep the details private (an **embargo**) until a fix exists and then make them public together. On GitHub, maintainers open a draft **security advisory** to discuss impact privately, fix the bug in a temporary private fork, and can request a **CVE** ID (Common Vulnerabilities and Exposures: a public identifier that scanners and distributions use to track one vulnerability). Once a patch is released they publish the advisory, credit the reporter, and GitHub reviews it, adds it to the GitHub Advisory Database and may send Dependabot alerts (GitHub's automatic warnings about vulnerable dependencies) to repositories that depend on the package.

**Animation: Coordinated disclosure of one vulnerability**
1. The reporter uses the private channel and states their disclosure terms up front, as GitHub's guidance asks. Nothing is public yet.
2. Maintainers acknowledge it and open a draft security advisory, where they discuss the impact privately with the reporter.
3. The fix is built in a temporary private fork, so the patch itself does not leak the bug before release. The reporter may be asked to confirm it.
4. Both sides agree a disclosure date. Until then the reporter publishes nothing: no blog post, talk or exploit.
5. On the date the patched release ships and the advisory is published with a CVE ID and credit to the reporter. Users can now upgrade, and the reporter may publish their write-up.

How long the wait lasts is set by **policy, not law**, and policies differ. The [Linux kernel security team](https://docs.kernel.org/process/security-bugs.html) (reached at security@kernel.org) lets the release of a fix for an undisclosed bug be postponed by at most 7 calendar days from the start of the release process, 14 in exceptional cases, and it does not assign CVEs itself (the kernel's CVE team assigns them to fixes once they reach a stable release). Google's [Project Zero](https://projectzero.google/vulnerability-disclosure-policy.html), a team that finds bugs in other vendors' software, publishes details 90 days after its report whether or not a fix exists (7 days if the bug is being exploited in the wild), and its policy page says that number is set to shrink. GitHub's guidance adds that a reporter may disclose publicly after a period if maintainers never respond or ask them to wait too long.

> **warn:** "90 days" is a well-known number, not a rule. It is one reporter's policy (Project Zero's). The deadline that binds you is the one in the project's SECURITY.md or the date you agreed in the report thread; if there is none, state your own terms in the report.

> **key:** Default to public communication, with two exceptions: security vulnerabilities and serious conduct violations. Each has its own documented private channel; find it before you need it.

**Quiz:** You find a way to read other users' files through a project's upload endpoint. The repo has SECURITY.md and private vulnerability reporting enabled. What do you do?
A. Use the private report (or the channel SECURITY.md names) and follow its instructions
B. Open a detailed public issue so the fix gets attention quickly
C. Open a PR with the fix and describe the exploit in the PR body
D. Post a minimal reproducer in the project's public chat

*Answer:* A. Use the private report (or the channel SECURITY.md names) and follow its instructions. Public issues, PRs and chat disclose the vulnerability before a fix ships. SECURITY.md gives the project's reporting instructions, and private vulnerability reporting delivers the report only to maintainers.

**Quiz:** Under Contributor Covenant 2.1, a contributor gets a Warning with a 30-day no-contact period. A week later they message the person who reported them on social media to explain themselves. What follows?
A. Nothing: social media is outside the project's spaces
B. It is allowed because the contributor is apologising
C. It breaks the Warning's terms, which cover external channels like social media, and can lead to a temporary or permanent ban
D. The Warning is cancelled and replaced by a Correction

*Answer:* C. It breaks the Warning's terms, which cover external channels like social media, and can lead to a temporary or permanent ban. A Warning forbids interaction with the people involved for a set period, including unsolicited contact and external channels like social media. The text says violating these terms may lead to a temporary or permanent ban.

**Quiz:** You reported a bug privately three weeks ago. The maintainers confirmed it, are fixing it in a private fork and have agreed to publish the advisory in two weeks. You were invited to give a talk next week. What do you do?
A. Give the talk with full details: three weeks is long enough
B. Give the talk but leave the exploit out, describing the bug in detail
C. Publish a CVE yourself so the talk can reference it
D. Keep the details out of next week's talk (or ask the maintainers whether an earlier date works), and present after the agreed disclosure date

*Answer:* D. Keep the details out of next week's talk (or ask the maintainers whether an earlier date works), and present after the agreed disclosure date. Coordinated disclosure means the reporter and maintainers make the details public together on an agreed date. Describing the bug before the patch ships helps attackers before users can upgrade. If the timing matters to you, renegotiate in the private thread; do not break the agreement unilaterally.

## Lesson 4: AI-assisted contributions: label it, keep a human in the loop, or not

The newest section of many CONTRIBUTING files is a policy on AI tools. Projects started writing them because tools make it cheap to produce a patch but do not make it cheaper to review one. Some of these tools are agents: AI tools that take actions on their own, such as editing files, running commands or posting comments. The policies differ a lot, so you must read the one for each project. Three real examples span the range: QEMU, an open source machine emulator and virtualizer that runs whole operating systems in software; the Linux kernel; and LLVM, the compiler infrastructure project that includes the Clang C and C++ compiler.

**Animation: Three AI policies on one spectrum**
1. QEMU allows limited AI use: small fixes and supporting code such as tests, disclosed, but no large AI-written contributions. Cover letters, commit messages and replies to reviewers must be written by a human.
2. The kernel asks for transparency: say in the cover letter or changelog which tools produced meaningful content and how, and AI agents must never add Signed-off-by. Maintainers may still reject.
3. LLVM allows any tool, but a human must review all output before asking for review, must be able to answer questions, and must disclose AI use, labelling substantial tool use.
4. All three come back to the same point: a person must stand behind every line, because review is the scarce resource and legal certification needs a human.

**QEMU's policy changed in December 2026.** Every QEMU patch carries a Signed-off-by line certifying the Developer's Certificate of Origin (DCO), the statement you met in the previous course that you have the right to submit the code under the project's license (the later course on licenses, CLAs and the DCO covers it in depth). Until December 2026, QEMU's policy said the copyright and license status of AI output was ill-defined, so contributors could not reliably make that certification, and the project declined a contribution if AI use was known or suspected. Its new policy treats QEMU's copyleft license as a workable answer to that legal question and limits AI use instead: small fixes and supporting code such as tests are allowed with an `AI-used-for:` line before Signed-off-by, large AI-written contributions are not, and cover letters, commit messages and replies to reviewers must be written by a human.

**LLVM's reasoning is about review cost.** Its policy calls unreviewed LLM output sent to maintainers an **extractive contribution**: one whose cost to review and merge is greater than its benefit to the project (a term taken from Nadia Eghbal's book *Working in Public*). The golden rule: a contribution should be worth more to the project than the time it takes to review it.

LLVM's concrete rules, from its [AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html):

- Read and review all generated code or text before asking anyone to review it. You are the author and fully accountable.
- Label substantial tool-generated content in the PR description or commit message, for instance with an `Assisted-by:` trailer.
- Writing the PR description yourself is required (tools for translation or proofreading are fine).
- No agents that act in project spaces without human approval, and no bots posting unreviewed review comments.
- Do not use AI tools to fix issues labelled `good first issue`: those exist so newcomers learn.

**Animation: A commit message that follows a disclose-style policy**
1. Subject and body are written by the human: what changed and why. LLVM requires you to write the description yourself.
2. Say what the tool did and what you checked. The kernel's guidelines ask which tools were used, which portions they affected, and how the change was tested.
3. Assisted-by labels substantial tool use; LLVM gives it as an example. The kernel dropped its Assisted-by tag in October 2026 and wants the same facts in the cover letter or changelog, and QEMU uses its own `AI-used-for:` line. Check each project's docs.
4. Signed-off-by is a human's legal DCO certification. The kernel says AI agents must not add it. At QEMU, a small fix like this is allowed, but it would carry an `AI-used-for:` line instead of Assisted-by.

> **warn:** Common misconception: "I reviewed it, so I do not need to mention the tool." Under LLVM's policy review is required **and** substantial tool use should still be labelled. Under QEMU's policy you must still disclose it with an `AI-used-for:` line, and large AI-written changes are not accepted at all. The rules are per project.

How maintainers respond also differs. LLVM maintainers paste a standard comment asking for justification, may apply an `extractive` label, and can escalate to moderators to lock the conversation. The kernel's [tool-generated content guidelines](https://docs.kernel.org/process/generated-content.html) say maintainers may treat a tool-assisted patch like any other, reject it outright, or review it with extra scrutiny or lower priority. Two more facts about the kernel. It does not take GitHub pull requests at all: patches are emailed to mailing lists, as QEMU's are, and the last lesson of this course shows that workflow. And a patch's **changelog** is its written explanation, which becomes the commit message in the permanent git history. The [Open Source Guides](https://opensource.guide/how-to-contribute/) give the general rule: verify the output is accurate, follows project conventions and addresses the issue, because you remain responsible.

Where do you find the policy? Often not in a root CONTRIBUTING file. LLVM's `CONTRIBUTING.md` is a short pointer to its Contributing guide on llvm.org, which links the AI Tool Use Policy. The kernel has no CONTRIBUTING file at all; its README tells AI coding assistants to read `Documentation/process/coding-assistants.rst`. QEMU's rules sit in a "Use of AI-generated content" page of its developer docs. So search the developer documentation and the patch submission guide, and skim the project's forum or mailing list for recent discussion.

If you still find nothing, do not read silence as permission. Ask in the issue you plan to work on (or the project's forum) whether AI-assisted contributions are welcome and how they want them labelled, and meanwhile follow the strictest habits above: review every line, disclose substantial tool use, sign off yourself.

> **key:** Before using an AI tool on a contribution, find the project's policy (CONTRIBUTING, developer docs, or the docs on patch submission). Then: never submit what you cannot explain, disclose as the project asks, and never let a tool add your sign-off.

**Quiz:** An LLVM issue is labelled `good first issue`. You can fix it in two minutes with a coding agent and you will carefully review the result. Is that allowed under LLVM's policy?
A. Yes, as long as you review the output and add Assisted-by
B. Yes, but only if a maintainer approves the agent first
C. No, because LLVM bans all AI tools
D. No: AI tools must not be used to fix good first issues, which exist as learning opportunities

*Answer:* D. No: AI tools must not be used to fix good first issues, which exist as learning opportunities. LLVM generally allows tools with a human in the loop, but makes a specific exception: AI tools must not be used for issues labelled good first issue, since automating them squanders the learning opportunity.

**Quiz:** Under QEMU's policy as of December 2026, which part of an AI-assisted patch must you write yourself?
A. The test cases, since tests are where tools make the most mistakes
B. The commit message and the cover letter
C. The boilerplate and other mechanical changes
D. Nothing, as long as you disclose the tool with an AI-used-for line

*Answer:* B. The commit message and the cover letter. QEMU's policy says cover letters, commit messages, replies to reviewers and issue text must be written by humans. AI help with code is limited to small fixes and supporting parts such as tests or boilerplate, disclosed with an AI-used-for line, and large AI-written contributions are not accepted.

**Quiz:** Which action breaks the Linux kernel's guidance for AI coding assistants?
A. Describing in the cover letter which tools were used and how
B. Letting the assistant add a Signed-off-by line to the commit
C. Writing a reproducer before sending a bug fix
D. Stating in the changelog which tool found the bug

*Answer:* B. Letting the assistant add a Signed-off-by line to the commit. Only humans can legally certify the DCO, so AI agents must not add Signed-off-by. The human submitter reviews the code, adds their own sign-off and takes responsibility. The other three are things the guidance asks for. (The kernel dropped its Assisted-by tag in October 2026; tool use is now described in the cover letter or changelog.)

## Lesson 5: Who decides: governance models, CODEOWNERS, votes and RFCs

Two PRs, two projects. In a 3-person hobby library, the author reads your PR and says yes or no that evening. In an Apache project, a release needs at least three yes votes from a committee, and one justified "no" can stop a code change. Same kind of change, very different path. **Governance** is the set of rules for who makes decisions and how: who can merge, who reviews which files, and what has to be agreed before big work starts. Knowing it tells you whose opinion on your issue actually decides the outcome.

The [Open Source Guides](https://opensource.guide/leadership-and-governance/) name three common structures:

- **BDFL** (Benevolent Dictator for Life): one person, usually the original author, has the final say on all major decisions. Small projects are BDFL by default because there are only one or two maintainers. The guide's classic example is Python, though Python's PEP 1 now names a Steering Council as the final authority.
- **Meritocracy**: contributors who demonstrate merit get a formal decision-making role, and decisions are usually made by voting. All Apache projects work this way. The guide notes the word carries negative connotations for some communities.
- **Liberal contribution**: the people doing the most work *now* are the most influential, and major decisions follow a consensus-seeking process rather than a pure vote. Node.js and Rust are the guide's examples.

**Animation: Who says yes to your proposal**
1. Every model answers the same question: once a proposal is on the table, whose yes makes it happen?
2. BDFL: one person, usually the project's author, has the final say. Persuading that person is the whole process.
3. Meritocracy: people who earned a formal role decide, usually by voting. At Apache, only Project Management Committee (PMC) members' votes are binding.
4. Liberal contribution: influence follows current work, and decisions come from a consensus-seeking discussion instead of a pure vote.

To find out which model a project uses, look for a `GOVERNANCE.md` (the guide recommends projects write down there how someone becomes a maintainer), a `MAINTAINERS` or committers list, and who actually merges recent PRs. Within any model, many GitHub projects route review by file path with a **CODEOWNERS** file: each line is a path pattern followed by one or more `@username` or `@org/team-name` owners. GitHub looks for it in `.github/`, the root, then `docs/` (the same order as CONTRIBUTING) and automatically requests the matching owners' review when a PR touches their files.

**Animation: Which code owners a PR requests**
1. `src/parser.c` matches only `*`, so the core team is requested.
2. `README.md` matches `*` and then `*.md`. The later line wins, so only the docs team is requested.
3. `src/net/socket.c` matches `*` and `/src/net/`, which covers the directory and everything below it. Dana owns it.
4. `src/net/tls/handshake.c` also matches `/src/net/`, but the more specific line comes last and wins: the security team.
5. A line with invalid syntax is skipped, and owners need explicit write access to the repository. A PR touching all four files requests all four owners.

**Predict:** Using the same file, a PR edits only `src/net/README.md`. Which owner is requested: the docs team (it is a .md file) or Dana?

*Answer:* **Dana.** The path matches `*`, `*.md` and `/src/net/`, and GitHub uses the *last* matching pattern, which is `/src/net/`. Being a Markdown file does not help, because `*.md` comes earlier. If the docs team should own every Markdown file, its line must come after the directory rules.

Two more CODEOWNERS facts. Owners are not automatically requested on **draft** PRs, only once a draft is marked ready for review. And ownership only *requests* review; it blocks merging only if the repository's branch protection turns on Require review from Code Owners. So when a PR touches an owned path, the owner's approval is often the one that matters, whoever else has commented.

Projects that decide by vote write the meaning down. At the [Apache Software Foundation](https://www.apache.org/foundation/voting.html), votes run from -1 (no) to +1 (yes), and PMC members have formally binding votes, while other members' votes are usually advisory (the page notes who can vote is partly community-specific). On a **code modification**, a -1 is a **veto** that the group cannot override, but only if it comes with a technical justification; when a code change is put to a vote, it needs three +1 votes and no -1 (day to day, most code goes in by ordinary review without a vote). A **release** instead needs majority approval: at least three binding +1 votes and more +1 than -1, and releases cannot be vetoed. **Lazy consensus** is an announcement that silence gives assent. Votes should generally stay open at least 72 hours.

**Animation: One tally, two Apache rules**
1. The tally: four binding +1 votes from PMC members, one binding -1 with a technical justification, and five +1 votes from non-PMC contributors.
2. As a release vote: at least three binding +1 and more +1 than -1 (4 against 1). It passes; releases cannot be vetoed, and advisory votes do not count.
3. As a vote on a code modification: the justified -1 is a veto, so the change does not go in, no matter how many +1 votes. The way forward is to address the objection.

Many projects also require a written **design proposal** before big changes, so the debate happens before anyone writes the code. Rust's **RFC** (Request for Comments) process is needed for substantial changes to the language, Cargo or crates.io, but not for refactors or documentation rewording. You copy `0000-template.md`, open a PR on the rust-lang/rfcs repository, and once discussion settles a team member proposes a **final comment period** (FCP) with a disposition of merge, close or postpone; the FCP lasts ten calendar days. Python's **PEP** (Python Enhancement Proposal) starts as an idea on the Ideas category of Python's Discourse forum, needs a sponsor, and is submitted as a draft by PR; the Steering Council or a delegate it appoints decides. PEP 1 says most enhancements and bug fixes do not need a PEP.

**Animation: A Rust RFC from idea to implementation**
1. A substantial change starts as an RFC: a document written from the template and opened as a pull request on the RFC repository.
2. The PR collects public comments and the author revises it. This is where the design is argued, not later in code review.
3. When a team member thinks it is ready, they propose a final comment period with a disposition. It lasts ten calendar days, a last call for objections.
4. The RFC is merged (active) or closed; postponed RFCs are closed with a postponed label. Closed is not the end of the idea, just of this proposal.
5. An accepted RFC gets a tracking issue and may be implemented, by anyone; the author is not required to. The docs stress that active is not a rubber stamp: implementation PRs are still reviewed.

> **warn:** Approval from someone without decision rights is encouraging, not decisive. Five friendly +1 comments from other contributors do not merge a PR that the code owner or the BDFL has not approved, and an accepted RFC still has to pass normal review when implemented.

> **key:** Before a big change, answer two questions: who decides here (BDFL, voters, owners of these paths), and does this change need a written proposal first (an RFC, a PEP, or a design issue). Then put your effort where the decision is made.

**Quiz:** Under the CODEOWNERS file above, you open a **draft** PR editing `src/net/tls/handshake.c`. A day later nobody has been asked to review. Why?
A. The file has no owner because `/src/net/` already matched
B. Owners are only requested on PRs from people with write access
C. Code owners are not automatically requested on draft PRs; mark it ready for review
D. CODEOWNERS only works when the file is in the repository root

*Answer:* C. Code owners are not automatically requested on draft PRs; mark it ready for review. GitHub does not request code owners on drafts; they are notified when the draft is marked ready. The path does have an owner (the last matching line, `@org/security`), and `.github/CODEOWNERS` is one of the three supported locations.

**Quiz:** An Apache PMC member votes -1 on your code change and writes only "I don't like it". Three other PMC members vote +1. What is the status?
A. A veto without a technical justification carries no weight: ask for the technical reasons, and without them the change can still pass
B. The change passes because +1 votes outnumber -1 votes
C. The change is permanently blocked, because any -1 is final
D. The vote moves to the release rules, which need a majority

*Answer:* A. A veto without a technical justification carries no weight: ask for the technical reasons, and without them the change can still pass. Apache's voting page says a -1 on a code modification is a veto only when it comes with a technical justification showing why the change is bad; without one it carries no weight. Majority counting applies to releases, not code changes.

**Quiz:** You want to add a new keyword-argument syntax to Python. What is the right first step?
A. Open a PR against CPython with the implementation
B. File a bug on the Python issue tracker
C. Email the Steering Council privately
D. Discuss the idea in the Ideas category of Python's Discourse, then find a sponsor and draft a PEP

*Answer:* D. Discuss the idea in the Ideas category of Python's Discourse, then find a sponsor and draft a PEP. A language change is exactly what PEPs are for. PEP 1 says to test the idea first, usually on Discourse Ideas, find a sponsor, and submit a draft PEP by pull request; the Steering Council or a delegate decides. The tracker is for the many enhancements and bug fixes that need no PEP.

## Lesson 6: Projects without pull requests: sending a patch series by email

Some of the most important projects take no pull requests at all. QEMU's guide says it uses a public email-based workflow, all contributions must be sent as patches to the qemu-devel mailing list, and patches must not be posted on the bug tracker or hosted elsewhere and linked. The Linux kernel says all patches should be submitted by email, inline. Git takes patches on git@vger.kernel.org. Git uses GitHub to run CI on your fork, not to merge pull requests, and tools can do the emailing for you: GitGitGadget turns a GitHub pull request into patch emails, and b4 does it from the command line (Git's guide encourages b4). Read the project's submission guide first; the steps below are what those guides have in common.

The pieces, from small to large:

- A **patch** is one commit turned into one email: the subject is the commit's summary line, the body is the commit message, then a `---` line, then the diff.
- A **series** is several patches sent together, numbered `[PATCH 1/2]`, `[PATCH 2/2]`. The kernel asks that each patch is one logical change and that the code builds and runs after every patch in the series.
- A **cover letter** is patch number 0, `[PATCH 0/2]`, with no diff: it explains the series as a whole. QEMU requires one for any series with more than one patch.
- A **reroll** is a revised series, marked `[PATCH v2 ...]`. The version applies to the whole series.

```
# two commits on branch empty-input, on top of master
git format-patch -v2 --cover-letter --base=master -o out master..HEAD

# output:
out/v2-0000-cover-letter.patch
out/v2-0001-parser-reject-empty-input-instead-of-crashing.patch
out/v2-0002-parser-document-the-1-return-for-empty-input.patch
```
*git format-patch writes one file per commit in mbox format (a plain-text email with its headers). -v2 prefixes the files and subjects with v2, --cover-letter adds file 0000, and --base records the commit the series applies to. Real output from a toy repository.*

**Animation: What format-patch produced (real output, trimmed)**
1. The cover letter is a template. Its subject and blurb are placeholders you must replace with a real summary of the series.
2. Git fills in the list of patches and the diffstat (each changed file with its count of added and removed lines) for the whole series. QEMU's guide asks every cover letter to include a diffstat.
3. --base adds a base-commit line, so a maintainer knows exactly which tree the series applies to.
4. Patch 1: [PATCH v2 1/2] plus your commit summary. Everything from the summary down to the sign-off is the commit message that will land in history.
5. Below the --- line: a diffstat, then the diff. Notes you add between --- and the diff (such as changes since v1) reach reviewers but not git history.

Fill the cover letter as Git's own guide asks: say why the value of the change is worth its risk and maintenance cost, make it understandable without prior context, and for a v2 or later summarise what changed since the previous round. Leaving the placeholder in is a mistake Git itself catches: in a dry run, `git send-email` refused to send because the patch `has the template subject '*** SUBJECT HERE ***'`.

Next, the recipients. You do not mail a patch to whoever seems important. The kernel is split into subsystems (networking, memory management and so on), each with its own maintainers and list. Its guide says to always copy the subsystem maintainers and lists for the code you touch, found by running `scripts/get_maintainer.pl` on your patch, which reads the `MAINTAINERS` file; linux-kernel@vger.kernel.org is the list of last resort. QEMU uses the same script and suggests wiring it into send-email with `git config sendemail.cccmd 'scripts/get_maintainer.pl --nogit-fallback'`. Git's guide sends to the list and copies people found with its `contrib/contacts/git-contacts` script or `git log -p` on the area you changed.

```
# kernel or QEMU tree: who should receive this series?
./scripts/get_maintainer.pl out/v2-*.patch

# rehearse: --dry-run does everything except send (toy addresses)
git send-email --dry-run --to=list@example.invalid --cc=maintainer@example.invalid out/*.patch

# from the dry-run log:
Subject: [PATCH v2 0/2] parser: handle empty input
Message-Id: <20261129150652.88776-1-ana@example.org>
(body) Adding cc: Ana Author <ana@example.org> from line 'Signed-off-by: ...'
Subject: [PATCH v2 1/2] parser: reject empty input instead of crashing
In-Reply-To: <20261129150652.88776-1-ana@example.org>
```
*get_maintainer.pl lives in the kernel and QEMU trees, so its output is not shown. The dry run is real: patch 1 is sent In-Reply-To the cover letter, and people named in Signed-off-by lines are copied automatically.*

The dry run shows send-email's default threading: every patch replies to the first email (the cover letter), so the series appears as one thread in the archive. Send-email needs an outgoing mail server, set with `sendemail.smtpServer` in your git config; [its docs](https://git-scm.com/docs/git-send-email) give a Gmail example that uses an app-specific password. Rehearse with `--dry-run`, or mail the series to yourself and apply it with `git am` to prove it survived the trip; the kernel's [email client guide](https://www.kernel.org/doc/html/latest/process/email-clients.html) recommends exactly that test. Applying them with `git am` turned both files back into commits and stripped the `[PATCH v2 1/2]` prefix from the subjects.

> **warn:** Email clients break patches. The kernel's guide asks for plain text, patches inline rather than as attachments, no automatic line wrapping and no format=flowed, all of which corrupt a diff. QEMU recommends git send-email for the same reason: mail clients often mangle patches by wrapping long lines.

**Predict:** Your v1 series got review comments. You fix them and send v2 as a reply in the v1 thread, so the history stays together. Is that what QEMU wants?

*Answer:* No. QEMU's guide says to resend the **complete** series as a **new top-level thread**, with v2 in every subject and a summary of changes since v1 below the `---` line (not in the commit message). Replying deep inside the old thread hides the new version from people scanning the list.

After sending, the review happens by reply: reviewers quote your patch and comment inline, and you answer every point with reply-all so the list stays copied. How to write the version changelog, which review tags (Reviewed-by, Tested-by, Acked-by) you may carry into v2, and how long to wait are covered in the *Review by email* lesson of the later code review course. The short version on waiting: the kernel says wait at least a week before resubmitting or pinging; QEMU says wait a week or two, then reply-all to your patch with the word "ping" and, ideally, a link to it in the list archive.

**Animation: How a kernel patch reaches mainline**
1. You mail the series to the subsystem's list and maintainers (from get_maintainer.pl). Review happens there, in public, by reply.
2. When the patches are ready, the subsystem maintainer applies them to their own git tree. Most subsystems have a designated maintainer.
3. linux-next merges the maintainer trees as a snapshot of what mainline should look like after the next merge window (the period when new work is merged), so conflicts and breakage show up early.
4. In the roughly two-week merge window, top-level maintainers ask Linus to pull their trees. Exactly one person merges into mainline; the chain of trusted trees rarely exceeds two or three links.

Note where "pull request" appears in that picture: between maintainers, as a request to pull a whole git tree, not from contributors. Git's own project has a similar ladder. Its maintainer may queue your patches on the `seen` branch, which its guide says does not mean they were accepted in any way. When review reaches consensus, the topic (Git's name for a series on one subject) is marked "Will merge to next" in the "What's cooking" report sent to the list a few times a week, and after cooking in `next` for some time (like 7 calendar days) it is merged to `master`.

> **key:** On an email project: read its submission guide, format with `git format-patch` (cover letter for any series), address it with the project's maintainer script, send with `git send-email` after a dry run, and expect review by inline reply. The workflow is old; the norms (one logical change, answer every comment, be patient) are the same as on GitHub.

**Quiz:** You fixed a QEMU bug and pushed it to a branch on GitHub. What is the accepted way to submit it?
A. Open a pull request on QEMU's GitHub mirror
B. Send it as a patch to the qemu-devel mailing list, copying the maintainers that get_maintainer.pl lists
C. Attach the .patch file to a bug in the tracker
D. Post a link to your branch on the mailing list

*Answer:* B. Send it as a patch to the qemu-devel mailing list, copying the maintainers that get_maintainer.pl lists. QEMU's guide says all contributions must be sent as patches to qemu-devel, and that patches should not be posted on the bug tracker or hosted externally and linked to. get_maintainer.pl finds the maintainers to copy.

**Quiz:** You run `git format-patch -v3 --cover-letter origin/master` on a branch with 4 new commits. What is the subject of the third commit's email?
A. [PATCH v3 3/4] plus that commit's summary line
B. [PATCH 3/4 v3] plus that commit's summary line
C. [PATCH v3 3/5], because the cover letter counts as a patch
D. [PATCH v3] with no number, because numbering needs -n

*Answer:* A. [PATCH v3 3/4] plus that commit's summary line. With several patches the prefix is [PATCH n/m], and -v3 appends v3 to the prefix, giving [PATCH v3 3/4]. The cover letter is number 0 and is not counted in m. -n only forces numbering for a single patch.

**Quiz:** Your kernel patch got no reply in 4 days. What fits the documented norms?
A. Resend it now with RESEND in the subject
B. Email the subsystem maintainer privately to ask why
C. Wait: the kernel asks for at least a week before pinging or resubmitting, longer during a merge window
D. Send it to linux-kernel@vger.kernel.org instead

*Answer:* C. Wait: the kernel asks for at least a week before pinging or resubmitting, longer during a merge window. The kernel guide says to expect comments within a few weeks, typically two to three, and to wait at least one week before resubmitting or pinging, longer in busy periods like merge windows. RESEND is for an unchanged patch after a couple of weeks.

## Sources

- [Open Source Guides: How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [GitHub Docs: Setting guidelines for repository contributors](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors)
- [GitHub Docs: Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub Docs: Configuring issue templates for your repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
- [GitHub Docs: Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
- [GitHub Docs: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub Docs: Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
- [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/)
- [Contributor Covenant 3.0](https://www.contributor-covenant.org/version/3/0/code_of_conduct/)
- [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html)
- [Linux kernel: AI Coding Assistants and Guidelines for Tool-Generated Content](https://docs.kernel.org/process/coding-assistants.html)
- [QEMU: Use of AI-generated content](https://www.qemu.org/docs/master/devel/llm-usage.html)
- [GitHub Docs: About coordinated disclosure of security vulnerabilities](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/about-coordinated-disclosure-of-security-vulnerabilities)
- [GitHub Docs: About repository security advisories](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories)
- [Open Source Guides: Leadership and Governance](https://opensource.guide/leadership-and-governance/)
- [GitHub Docs: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Apache Software Foundation: Voting](https://www.apache.org/foundation/voting.html)
- [Rust RFCs repository (process README)](https://github.com/rust-lang/rfcs)
- [PEP 1: PEP Purpose and Guidelines](https://peps.python.org/pep-0001/)
- [QEMU: Submitting a patch](https://www.qemu.org/docs/master/devel/submitting-a-patch.html)
- [Linux kernel: Submitting patches](https://www.kernel.org/doc/html/latest/process/submitting-patches.html)
- [Linux kernel: How the development process works](https://docs.kernel.org/process/2.Process.html)
- [git-format-patch documentation](https://git-scm.com/docs/git-format-patch)
- [Git: Submitting patches](https://git-scm.com/docs/SubmittingPatches)
