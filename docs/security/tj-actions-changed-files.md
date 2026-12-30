# tj-actions/changed-files compromise

An attacker with a stolen token moved every version tag of a GitHub Action used in over 23,000 repositories to a malicious commit, so workflows that referenced it by tag printed their CI secrets into build logs, which are public for public repositories.

## Affected

GitHub Actions workflows that ran tj-actions/changed-files by tag (v1 through v45.0.7) around 14 and 15 March 2025; fixed in v46.0.1. Workflows pinned to a good commit SHA were not affected.

## Story

tj-actions/changed-files is a GitHub Action that lists the files changed in a pull request or commit, a common building block in CI workflows. StepSecurity and GitHub's advisory put its use at over 23,000 repositories.

On 14 March 2025 StepSecurity's Harden-Runner, which watches network traffic from CI jobs, flagged an unexpected endpoint in a workflow using the action. Investigation showed that most of the action's version tags, from `v1` to `v45.0.7`, now pointed at the same new commit, `0e58ed8`, whose code dumped secrets from the CI runner into the job log. The maintainers said the attacker had used a compromised personal access token (PAT) of the `@tj-actions-bot` account.

The trail led upstream. CISA's alert says the compromise was potentially enabled by another compromised action, `reviewdog/action-setup@v1` (CVE-2025-30154), and Unit 42 found that tj-actions had used it indirectly through `tj-actions/eslint-changed-files`. Unit 42 also found that the campaign had started as a targeted attack on a Coinbase open source project before it went wide.

The case made one practice impossible to ignore: a tag is a movable pointer, so referencing an action by tag lets whoever controls the repository change what your workflow runs.

## How it worked

A workflow step such as `uses: tj-actions/changed-files@v45` does not name fixed code. It names a **Git tag**, and a tag is a label that anyone with write access to the repository can move to a different commit. GitHub's own hardening guide warns that "a tag can be moved or deleted if a bad actor gains access to the repository storing the action." A full commit SHA is different: it identifies the content itself.

The attacker had write access through the stolen bot token. They created a commit containing malicious code and pointed the existing tags at it, so every workflow that referenced the action by tag ran the new code on its next run, with no change on the user's side.

Per StepSecurity, Wiz and CISA, that code ran a script that read the memory of the GitHub Actions runner's worker process, where the job's secrets live, and printed what it found into the workflow log as double-encoded base64. Investigators did not see the secrets sent to an outside server. The damage came from where they were printed: logs of public repositories can be read by anyone, so cloud keys, GitHub PATs, npm tokens and private keys in those jobs were exposed.

The upstream compromise worked the same way. Unit 42 reports that tags in `reviewdog/action-setup` were also pushed to a malicious commit, and that an action in the tj-actions organisation which depended on it ran that code where the bot's token was available.

## Timeline

- 2024-11: Unit 42's updated analysis traces the first steps of the campaign to this month, through a workflow in the SpotBugs project.
- 2025-03-11: reviewdog/action-setup@v1 is compromised between 18:42 and 20:31 UTC (CVE-2025-30154, per CISA).
- 2025-03-14: Around 16:00 UTC the attack on tj-actions/changed-files starts; StepSecurity's Harden-Runner flags an unexpected endpoint and finds most version tags moved to commit 0e58ed8.
- 2025-03-15: GitHub takes the repository down, then restores it with the malicious code removed; CVE-2025-30066 is published.
- 2025-03-18: CISA issues an alert for both actions, urging audits of runs from 12 to 15 March and rotation of exposed secrets.
- 2025-03-20: Unit 42 reports that the attack first targeted a Coinbase open source project before broadening.
- 2025-03-26: CISA notes it has added CVE-2025-30066 and CVE-2025-30154 to its Known Exploited Vulnerabilities catalog.

## Impact

Over 23,000 repositories used the action, but exposure depended on two things: whether a workflow ran by tag during the window, and whether its logs were public. Wiz said it had identified dozens of public repositories with exposed sensitive secrets and was contacting their owners; for private repositories the risk was limited, because only people with access could read the logs.

CISA lists the kinds of secrets at risk as access keys, GitHub PATs, npm tokens and private RSA keys. Wiz warns that in deployment workflows these could include keys to cloud production environments and internal repositories. The CVE record rates it 8.6 (high) under CVSS 3.1. Neither StepSecurity nor Wiz saw the secrets sent to an attacker-controlled server; the leak was the logs themselves.

## Fix

The action was cleaned and fixed in **v46.0.1**, and GitHub's advisory says the tags were updated to safe code. The steps that matter for users:

- **Find affected runs.** CISA advises auditing all uses of the action between 12 March 00:00 UTC and 15 March 12:00 UTC, and reviewdog runs on 11 March.
- **Rotate.** Treat any secret available to those jobs as compromised: revoke and reissue it, then review its recent use.
- **Clean the logs.** Delete workflow logs that contain the encoded dump, especially in public repositories.
- **Pin by SHA.** Reference third-party actions by full commit SHA, verified against the action's own repository, and update through reviewed pull requests.

StepSecurity also offered a maintained drop-in replacement for the action.

## Detection

StepSecurity caught it with **egress monitoring** on CI runners: a workflow contacted an endpoint it had never contacted before. That works because a malicious action usually needs to fetch or send something.

Inside a repository, look for unexpected tag movement on actions you depend on (the same tag now resolving to a different SHA), and search workflow logs from the window for large base64 blobs where the action normally prints a file list. CISA notes the secrets were double-encoded base64. For prevention, SHA pinning means a moved tag cannot reach your workflows at all.

## Lessons

- A Git tag is a movable pointer. Pin third-party actions to full commit SHAs and update them through review.
- CI secrets are only as safe as the least trusted code in the job. Scope secrets to the steps that need them.
- Public logs are public data. Anything a step prints in a public repository should be treated as published.
- Bot and automation tokens are high-value targets. Make them short-lived, narrowly scoped and monitored.
- Watch what CI runners talk to. Unexpected egress was the signal that exposed this attack.

## Sources

- [StepSecurity: Harden-Runner detection, tj-actions/changed-files action is compromised](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)
- [tj-actions/changed-files issue #2463: Multiple tags in this action are compromised](https://github.com/tj-actions/changed-files/issues/2463)
- [CISA: Supply chain compromise of tj-actions/changed-files (CVE-2025-30066) and reviewdog/action-setup@v1 (CVE-2025-30154)](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction)
- [NVD: CVE-2025-30066](https://nvd.nist.gov/vuln/detail/CVE-2025-30066)
- [GitHub Advisory GHSA-mrrh-fwg8-r2c3: tj-actions changed-files allows secrets to be read from logs](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3)
- [GitHub Docs: Secure use reference (pin actions to a full-length commit SHA)](https://docs.github.com/en/actions/reference/security/secure-use)
- [Wiz Research: GitHub Action tj-actions/changed-files supply chain attack](https://www.wiz.io/blog/github-action-tj-actions-changed-files-supply-chain-attack-cve-2025-30066)
- [Unit 42: A targeted attack on Coinbase expanded to the widespread tj-actions/changed-files incident](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)
