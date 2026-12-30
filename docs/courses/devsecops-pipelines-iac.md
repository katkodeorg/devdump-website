# DevSecOps: CI/CD pipelines, infrastructure as code and policy as code

Secure the path from commit to cloud: pipeline threat models, runners, tokens and OIDC, caches, Terraform plans and state, scanners, OPA and Sentinel policy, drift, with CircleCI and Ultralytics.

Security · Core · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/devsecops-pipelines-iac

Why it matters: CI/CD in 37% of postings; 'Cloud control planes and IaC: Terraform review' flagged as a CS-curriculum gap in jobs.md; CCSP Domain 4. Draft ci-cd course overlapped supply-chain-security lessons 9-10 too much on its own.

Prerequisites: [Software supply chain security](https://devdump.katkode.com/courses/supply-chain-security.md), [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md)

## What you will learn

- Threat-model a CI/CD pipeline and spot direct, indirect and public poisoned pipeline execution
- Isolate runners and cut pipeline credentials to least privilege with permissions, environments and OIDC
- Write an exact OIDC trust for a deploy role and explain why wildcard subjects fail
- Explain how caches and state files carry attacks, using Ultralytics, CircleCI and real state leaks
- Review a Terraform plan and scan IaC and workflows with Checkov, Trivy and zizmor
- Write and roll out Rego policy on plan JSON with enforcement levels and expiring exceptions
- Detect drift with scheduled plans and choose between reverting and codifying a change

## Lesson 1: DevSecOps: security checks on the path from commit to cloud

Start with one small change. A developer edits a Terraform file so a server accepts SSH from anywhere, opens a pull request, a teammate approves it, and twenty minutes later the rule is live in production. No human typed a command into the cloud console: a pipeline did everything. That pipeline is the subject of this course.

**DevOps** joins development and operations: the people who write software also ship and run it, through automation. **DevSecOps** (NIST spells it out as Development, Security and Operations, in [SP 800-204C](https://csrc.nist.gov/pubs/sp/800/204/c/final)) adds security to the same automated path, so checks run on every change instead of in a review at the end. Recall from the supply chain course that **CI/CD** (continuous integration and continuous delivery or deployment) is the machinery that builds, tests and ships every change.

NIST SP 800-204C, a US government guide to DevSecOps, divides the code behind a modern application into types that include **application code**, **infrastructure as code** (IaC: servers, networks and permissions described in files and created by a tool) and **policy as code** (rules written as files that a program evaluates). This course works on two of those types, plus the pipeline that applies them:

- **Pipeline code**: the workflow files that say what CI runs, when, and with which credentials.
- **Infrastructure as code**: Terraform, AWS CloudFormation templates and Helm charts (packages of Kubernetes manifests).
- **Policy as code**: rules in Rego or Sentinel that decide whether a change may go ahead.

Each is code, so each can be reviewed, tested and versioned. Each can also be attacked.

Why attackers care: the pipeline is usually the most privileged identity in a company. It can publish packages, assume deployment roles and change production. Whoever controls what the pipeline runs gets all of that, without ever logging in to the cloud.

**OWASP** (Open Worldwide Application Security Project, a nonprofit that publishes free security guidance) keeps a [Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) list, numbered CICD-SEC-1 to 10: insufficient flow control, inadequate identity and access management, dependency chain abuse, poisoned pipeline execution, insufficient pipeline-based access controls, insufficient credential hygiene, insecure system configuration, ungoverned third-party services, improper artifact integrity validation, and insufficient logging and visibility. The supply chain course covered dependencies and artifact integrity. This course goes deep on PPE, access controls, credential hygiene and configuration, and touches flow control, identity, third-party services and logging.

**Animation: The delivery path, and where security checks sit**
1. The path every change takes: a developer opens a pull request, CI runs on it, a reviewer approves, the deploy job applies the change to the cloud.
2. The attack points. The PR carries untrusted content, the runner executes it, secrets sit in the deploy job, and the state file describes every resource.
3. The checks this course adds: scanners and policy on the PR, a protected environment before deploy, and short-lived OIDC credentials instead of stored keys.
4. After deploy, a scheduled drift check compares the cloud with the code, because console changes never pass through the pipeline.

> **key:** The pipeline is a privileged identity. Its definition files, its runners, its credentials and its state files deserve the same protection as production, because each one is a path into production.

How the course runs: lessons 2 to 7 secure the pipeline (who can make it run code, where that code runs, which credentials it holds, and two real breaches). Lessons 8 to 10 review infrastructure as code and the state file. Lessons 11 and 12 write policy as code and roll it out without stopping developers. Lesson 13 catches drift, and lesson 14 assembles everything into one pipeline with a response plan.

**Quiz:** A company locks down its cloud console with MFA and short sessions, but its deploy pipeline holds a long-lived admin key. Where should an attacker aim?
A. At the console, because it holds the most permissions
B. At the pipeline: anyone who can make it run their code inherits its admin key without touching the console
C. At the developer's laptop only, since pipelines cannot be attacked
D. Nowhere: MFA on the console protects every path into the account

*Answer:* B. At the pipeline: anyone who can make it run their code inherits its admin key without touching the console. Console MFA protects one door. The pipeline is another identity with the same or more power, and it acts on code it is given. Controlling its input or its runner is as good as owning its key.

**Quiz:** Which item is policy as code?
A. A Terraform file that creates an S3 bucket
B. A GitHub Actions workflow that runs unit tests
C. A Rego file stating that no security group may allow SSH from 0.0.0.0/0
D. A wiki page listing the company's security standards

*Answer:* C. A Rego file stating that no security group may allow SSH from 0.0.0.0/0. Policy as code is a rule a machine evaluates. The Terraform file is infrastructure as code, the workflow is pipeline code, and a wiki page is policy that nobody's pipeline can enforce.

## Lesson 2: Threat-modelling a pipeline: poisoned pipeline execution

Threat-model a pipeline the way the threat modelling course taught: draw the data flow, then mark trust boundaries. The key question for a pipeline is short: **who can make it run code they wrote, and with which credentials in reach?**

A tiny example. A repository has a workflow that runs `make test` on every push to every branch, and the AWS deploy key is a repository secret available to that workflow. Anyone who can push a branch, which is every engineer and anyone holding a stolen engineer session, can make the pipeline run code next to that key.

OWASP calls this **poisoned pipeline execution** (PPE, CICD-SEC-4): someone with access to source control, but not to the build environment, gets the pipeline to run their commands ([OWASP PPE](https://owasp.org/www-project-top-10-ci-cd-security-risks/CICD-SEC-04-Poisoned-Pipeline-Execution)). It names three forms:

- **Direct PPE (D-PPE)**: the attacker edits the CI configuration file itself on a branch or in a PR, and the pipeline runs it.
- **Indirect PPE (I-PPE)**: the CI file is protected, so the attacker edits a file the CI file calls: a Makefile, a test, a script, a linter's config.
- **Public PPE (3PE)**: in a public repository, an anonymous outsider does the same through a pull request. The supply chain course's pwn requests are this case.

```
# Vulnerable: every push to every branch runs repo code with deploy keys
name: ci
on: push
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - run: make test            # Makefile comes from the pushed branch
      - run: make deploy
        if: github.ref == 'refs/heads/main'
```
*Vulnerable. The `if:` only guards the deploy step; the keys are in the job's environment for `make test` too, and the Makefile is whatever the pushed branch says. That is I-PPE from any branch.*

```
# Fixed: untrusted work has no credentials; deploy needs main plus approval
name: ci
on: push
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest           # no secrets, no cloud identity
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: make test
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production          # branch rule: main only; required reviewers
    permissions:
      contents: read
      id-token: write                # OIDC: no stored AWS key at all
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@e1253824e5c10ff9df46874f81ed3ec929e19cfd # v6.3.0
        with:
          role-to-assume: arn:aws:iam::111122223333:role/shop-deploy
          aws-region: us-east-1
      - run: make deploy
```
*Fixed. The test job, which runs branch code, holds nothing worth stealing. The deploy job can only start from main and only after a reviewer approves the production environment, and the AWS role trusts that environment only (lesson 6).*

**Animation: I-PPE from a stolen engineer session, before and after the fix**
1. An attacker with a stolen engineer session pushes a branch that changes only the Makefile. The workflow file is untouched, so a review of CI files would see nothing.
2. The push triggers the vulnerable workflow. The runner checks out the branch and runs make test with the AWS keys already in its environment.
3. The modified Makefile sends the keys out. Nothing failed, so the run is green.
4. With the fix, the same push runs the test job with no secrets: the attacker's code runs but finds nothing to send.
5. The deploy job never starts for this branch: the production environment allows main only and waits for a reviewer.

> **warn:** Protecting the workflow file is not enough. With I-PPE the attacker never touches it: they edit what it calls. Treat everything the privileged job executes (Makefiles, scripts, test files, tool configs, lockfiles) as part of the pipeline.

**Defender view.**

- **Prevent**: split jobs by trust. Code from branches and PRs runs without secrets; credentials live only in jobs that run reviewed code from protected branches. Put `.github/workflows/` and build scripts under **CODEOWNERS** (a GitHub file naming the reviewers who must approve changes to given paths), as GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) suggests. Protect main with a ruleset (branch rules): require a pull request with an approval and passing checks, and block force pushes, so "from main" really means reviewed code.
- **Detect**: audit logs for new branches followed by workflow runs that touch secrets; runs on non-default branches that use deploy credentials; outbound connections from runners to unknown hosts (lesson 3).
- **Respond**: treat every secret the job could read as stolen, rotate it, and review what the identity did.

**Quiz:** A team stores the pipeline definition in a separate repository that only the platform team can edit. The pipeline runs `npm test` on every developer branch with a registry token in the environment. Are they safe from PPE?
A. No: this is the indirect form. Anyone who can push a branch can change package.json scripts or test files that npm test runs
B. Yes, because the CI file cannot be edited by developers
C. Yes, as long as the token is masked in logs
D. No, but only if the repository is public

*Answer:* A. No: this is the indirect form. Anyone who can push a branch can change package.json scripts or test files that npm test runs. OWASP lists exactly this as I-PPE: the CI config is protected, but files it executes are not. Masking only hides values in logs; code that runs can still send the token anywhere.

**Quiz:** In the fixed workflow, why does the deploy job also need the production environment, when it already has `if: github.ref == 'refs/heads/main'`?
A. The `if:` is cosmetic and GitHub ignores it
B. Environments make jobs run faster
C. The `if:` lives in the workflow file, which a branch can edit; the environment's branch rule and reviewers are enforced by GitHub outside the file, and the cloud role can require that environment
D. Environments are needed to use actions/checkout

*Answer:* C. The `if:` lives in the workflow file, which a branch can edit; the environment's branch rule and reviewers are enforced by GitHub outside the file, and the cloud role can require that environment. A condition written in the workflow is only as trustworthy as the file. A branch can delete it. Environment protection rules are settings the branch cannot change, and an OIDC trust on environment:production means the cloud refuses tokens from any other job.

## Lesson 3: Runners: where pipeline code runs, and how to isolate it

A **runner** is the machine that executes a job. Whatever runs there, your build tool, a third-party action, an attacker's test file, shares that machine with every secret and token the job was given. So the first isolation question is: what else is on this machine, and what was on it before?

GitHub offers two kinds. **GitHub-hosted runners** are, in GitHub's words, "ephemeral and clean isolated virtual machines": a fresh VM per job, thrown away afterwards, so nothing persists between jobs. Inside that VM the job user has **passwordless sudo** ([GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)), meaning any step can become root. **Self-hosted runners** are machines you register yourself; GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) warns they have no guarantee of being clean, "can be persistently compromised by untrusted code", and "should almost never be used for public repositories".

**PyTorch, 2023.** Security researchers John Stawinski and Adnan Khan reported this chain to Meta's bug bounty on 9 August 2023 ([write-up](https://johnstawinski.com/2024/01/11/playing-with-fire-how-we-executed-a-critical-supply-chain-attack-on-pytorch/)):

1. PyTorch used **non-ephemeral** self-hosted runners: a process started by one job outlived it, and later jobs ran on the same machine.
2. The repository used GitHub's default fork setting, which asks for approval only for first-time contributors. They became contributors by getting a typo fix merged.
3. A pull request from their fork then ran a workflow on those runners without approval, and they installed persistence.
4. Privileged workflows later ran on those machines. actions/checkout keeps the GITHUB_TOKEN in `.git/config` during a job, so a write-scoped token could be read from disk; they also reached release secrets, including AWS keys and personal access tokens.

Meta paid USD 5,000 plus 10% for the delay. Their advice: require approval for all outside collaborators, and run fork PRs on GitHub-hosted runners, or on isolated, ephemeral ones.

**Animation: Persistent vs ephemeral runners: what the release job inherits**
1. Persistent runner. A fork PR job runs at t=0 to 10 and starts a background process that outlives the job.
2. At t=30 a release job lands on the same machine with a write token and secrets. The leftover process reads them from disk and memory.
3. Ephemeral (just-in-time) runners. The same fork PR job runs on VM A, which is destroyed when the job ends.
4. The release job gets a brand-new VM B. Nothing from the PR job survived, so there is nothing waiting for the secrets.

**Hardening self-hosted runners**, from GitHub's secure use reference:

- Use **just-in-time (JIT) runners**: created through the REST API, each "perform[s] at most one job before being automatically removed". GitHub notes that destroying a runner after each job by your own automation is weaker, because nothing guarantees a runner ran only one job.
- Put runners in **runner groups** and restrict which repositories may use each group. An organisation-level runner can otherwise receive jobs from many repositories.
- Keep untrusted work (PRs) and privileged work (releases, deploys) on different runners, and keep no long-lived keys on the machine itself.

**tj-actions, seen from the runner.** The supply chain course told how the action's tags were moved in March 2025. What the payload did on each runner is the isolation lesson. StepSecurity, a CI security company, [found](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised) that it downloaded a Python script and ran it with `sudo` to dump the memory of the runner's worker process, where the job's secrets are held, then printed matches to the build log, base64-encoded twice. Two facts made that work: the step could become root (passwordless sudo), and it could reach the internet to fetch the script. StepSecurity's Harden-Runner, a GitHub Action that monitors and can block a runner's network traffic, caught it because "an unexpected endpoint appeared in the workflow's network traffic".

```
jobs:
  test:                          # untrusted code: GitHub-hosted, no secrets
    runs-on: ubuntu-latest
    steps:
      - run: make test
  release:
    runs-on:
      group: release-runners     # group restricted to this repository
    environment: production
    steps:
      - uses: step-security/harden-runner@1d88384fd173af6ecb012dfd0264a306b711241a # v2.22.4
        with:
          egress-policy: block           # only the hosts below are reachable
          allowed-endpoints: >
            github.com:443
            pypi.org:443
            upload.pypi.org:443
          disable-sudo-and-containers: true
      - run: make release
```
*A release job on a restricted runner group, with a Harden-Runner egress (outbound traffic) allowlist and sudo blocked: that would have stopped the tj-actions payload. Caveat: the free tier covers only public repos on GitHub-hosted runners; on self-hosted runners it is a no-op without the paid tier.*

> **tip:** Egress control is a strong layer (Harden-Runner is free only for public repositories; a self-hosted runner can use your own firewall): most CI theft needs either to download a second stage or to send data out. A build that may only talk to your registry and package index fails loudly when something else tries. Start in audit mode to learn the normal endpoints, then switch to block.

**Quiz:** A team runs self-hosted runners and adds a script that wipes and re-images each VM after a job finishes. GitHub's guidance says this is weaker than it looks. Why?
A. Re-imaging is too slow to matter
B. GitHub-hosted runners are never wiped either
C. Wiping removes the runner's registration token, which breaks the next job
D. Nothing guarantees the runner took only one job before the wipe, so a second job (possibly privileged) can still land on a dirty machine; JIT runners are registered for exactly one job

*Answer:* D. Nothing guarantees the runner took only one job before the wipe, so a second job (possibly privileged) can still land on a dirty machine; JIT runners are registered for exactly one job. The secure use reference says automatic destruction might not be as effective as intended because there is no way to guarantee a self-hosted runner only runs one job. A just-in-time runner is removed by GitHub after at most one job.

**Quiz:** Which controls would have stopped the tj-actions payload from reading secrets on a GitHub-hosted runner, according to how it worked?
A. Masking secrets in the log
B. Running the job on a larger runner
C. Blocking egress and sudo, since the payload had to download its memory-dump script and run it as root
D. Pinning actions/checkout to a SHA

*Answer:* C. Blocking egress and sudo, since the payload had to download its memory-dump script and run it as root. Masking did not help because the payload base64-encoded the values twice. The payload needed network access to fetch memdump.py and root to read another process's memory. Pinning the compromised action itself would also have helped; pinning checkout does nothing.

## Lesson 4: Least-privilege pipeline credentials: tokens, environments, secrets

List what a typical job carries. A **GITHUB_TOKEN**, created for the job: GitHub fetches an installation access token before the job starts, and it expires when the job finishes or hits its maximum lifetime ([GitHub](https://docs.github.com/en/actions/concepts/security/github_token)). **Secrets** at repository, organisation or environment level. Sometimes a cloud key or a registry token. Each is something a compromised step can use, so each should be as small as the job allows. OWASP files this under CICD-SEC-6, insufficient credential hygiene.

A tiny example: a workflow that only runs tests needs to read the code. If its token can also push to main and create releases, a poisoned test can do both.

```
# Vulnerable: one broad token and every secret for every job
name: ci
on: push
permissions: write-all
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
      DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
    steps:
      - run: npm ci && npm test
```
*Vulnerable. `write-all` gives the token write access to the repository and more; both secrets reach the test job, which never needs them.*

```
# Fixed: nothing by default, then the least each job needs
name: ci
on: push
permissions: {}
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: npm ci && npm test
  publish:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: npm-release        # holds NPM_TOKEN as an environment secret
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          registry-url: https://registry.npmjs.org
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```
*Fixed. `permissions: {}` at the top removes every permission, and each job asks for what it uses. The registry token is an environment secret, so only the publish job can read it, and only after the environment's rules pass. Better: npm trusted publishing (OIDC, lesson 6) removes NPM_TOKEN.*

**Environments** are GitHub's gate in front of a job ([deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)). A job that names one must pass its **deployment protection rules** first:

- **Required reviewers**: up to six people or teams; one approval lets the job run. **Prevent self-reviews** stops the person who triggered the deployment approving it.
- **Wait timer**: a delay of 1 to 43,200 minutes.
- **Deployment branches and tags**: only matching refs (for example main) may use the environment.
- **Environment secrets**: available only to jobs that reference the environment, and not until a required reviewer approves.

By default administrators can bypass these rules; you can turn that off. On GitHub Free, Pro and Team plans, required reviewers and wait timers work only in public repositories; private repositories need GitHub Enterprise for them, and GitHub Free has no environment secrets in private repositories.

**Animation: An environment secret reaches a job only after approval**
1. The publish job starts and names the npm-release environment. GitHub checks the branch rule first: main is allowed.
2. The environment requires a reviewer, so the job pauses. No secret has been sent to the runner yet.
3. The person who pushed the commit tries to approve their own deployment. With prevent self-reviews on, GitHub refuses.
4. A second maintainer approves. Only now does GitHub hand the environment secret to the job, which publishes.

> **warn:** GitHub's environment docs note that workflows on self-hosted runners are not run in an isolated container, even if they use environments. An environment controls when a secret is released, not what else on that machine can read it afterwards. Pair environments with clean runners (lesson 3).

**Log redaction is a safety net, not a control.** The runner replaces known secret values in logs with stars, but GitHub's secure use reference warns redaction "is not guaranteed": it works by exact match. So: never store structured data (a JSON blob of credentials) as one secret, register derived values (such as a JWT you sign with a secret) with `::add-mask::`, and if a secret does reach a log, delete the log and rotate the secret.

**Defender view.** Prevent: `permissions: {}` by default, environment secrets for anything that publishes or deploys, OIDC instead of stored keys (lesson 6). Detect: alert on secrets used from jobs or branches that should not have them, and review audit logs for changes to environment rules. Respond: rotate everything the job could reach.

**Quiz:** A deploy key is stored as a JSON document with three fields in one secret. A tool prints the parsed `private_key` field on error. What happens in the log?
A. It is probably shown: redaction matches the exact stored string, and one field of the parsed JSON is a different string
B. It is masked, because the whole secret is masked
C. The job fails before printing
D. GitHub deletes the log automatically

*Answer:* A. It is probably shown: redaction matches the exact stored string, and one field of the parsed JSON is a different string. GitHub warns that structured data makes redaction fail because redaction largely relies on finding an exact match. Store each sensitive value as its own secret.

**Quiz:** A maintainer sets required reviewers on the production environment and lists themselves as the only reviewer. They push a change and approve its deployment. Which setting would have forced a second person?
A. Wait timer
B. Deployment branches
C. Prevent self-reviews
D. Allow administrators to bypass

*Answer:* C. Prevent self-reviews. With prevent self-reviews enabled, users who initiate a deployment cannot approve it even if they are a required reviewer, so a deployment always involves two people. A wait timer only delays it.

## Lesson 5: CircleCI 2023: when the platform holding your secrets is breached

Every lesson so far assumed the CI service itself is trustworthy. It is also a company, with employees, laptops and databases full of its customers' secrets. If you store a cloud key in a hosted CI service, your key is now protected by their security as well as yours.

CircleCI is a hosted CI/CD service. Its CTO (chief technology officer), Rob Zuber, published the [incident report](https://circleci.com/blog/jan-4-2023-incident-report/) on 12 January 2023. All dates below are from it.

**What happened.**

1. **16 December 2022**: malware on an engineer's laptop, missed by antivirus, stole a valid single sign-on session already backed by 2FA. With the session cookie, the attacker needed neither password nor second factor.
2. The engineer could generate production access tokens as part of their job, so the attacker escalated into a subset of production systems. Reconnaissance followed on **19 December**.
3. **22 December**: exfiltration from databases and stores holding customer environment variables, tokens and keys. The data was encrypted at rest, but the attacker "extracted encryption keys from a running process".
4. **29 December**: a customer reported suspicious GitHub OAuth activity. CircleCI began rotating all customers' GitHub OAuth tokens on 31 December.
5. **4 January 2023**: the account was shut off, production access cut, hosts rotated, and customers told to rotate every secret. API tokens were revoked on 5 and 6 January.

When the report was published, fewer than 5 customers had told CircleCI of unauthorised access to third-party systems.

**Animation: CircleCI incident timeline (days after 16 Dec 2022)**
1. Day 0 (16 Dec): the laptop is compromised and the SSO session stolen. Days 3 to 6: reconnaissance, then customer secrets copied on day 6 (22 Dec).
2. Day 13 (29 Dec): a customer spots odd GitHub OAuth use. Day 15: CircleCI starts rotating GitHub OAuth tokens, a job that ran until day 22.
3. Day 19 (4 Jan): access cut and disclosure; days 20 and 21: API tokens revoked. Every customer secret was exposed for at least 13 days before customers could act.

> **key:** Encryption at rest did not save the secrets, because a running service must decrypt them to use them, and the attacker read the keys from a running process. The only secret a breached CI vendor cannot leak is one it never stored.

**What CircleCI told customers to do next**, in its own best-practices list: use **OIDC tokens** wherever possible "to avoid storing long-lived credentials in CircleCI"; use **IP ranges** so your systems accept connections only from known addresses; use **contexts** (named groups of secrets) to restrict which projects can read which secrets; and use self-hosted **runners** when you need your own network and IAM controls.

For a defender responding to such a vendor breach, the report gives the window to search: activity from 16 December 2022 to the date you finished rotating, plus indicators such as unexpected `repo.download_zip` events in GitHub audit logs. After customer feedback, CircleCI also released a script that finds the secrets a customer had stored, to give an actionable list for rotation.

```
from datetime import date

# Secrets stored in the CI platform: (name, kind, last rotated)
inventory = [
    ("AWS_ACCESS_KEY_ID", "cloud key", date(2022, 3, 2)),
    ("NPM_TOKEN", "registry token", date(2022, 11, 20)),
    ("DEPLOY_SSH_KEY", "ssh key", date(2023, 1, 6)),
    ("SLACK_WEBHOOK", "webhook", date(2021, 7, 14)),
    ("AWS_ROLE_ARN", "role ARN (OIDC)", None),  # not a secret: no key stored
]
safe_after = date(2023, 1, 5)   # CircleCI: entered after this, secure

for name, kind, rotated in inventory:
    if rotated is None:
        verdict = "nothing to rotate"
    elif rotated <= safe_after:
        verdict = "ROTATE, then audit its use since 2022-12-16"
    else:
        verdict = "already rotated after the all-clear"
    print(f"{name:<18} {kind:<16} {verdict}")
```
*A response helper: list what you stored in the CI platform and decide what to rotate, using CircleCI's statement that anything entered after 5 January 2023 can be considered secure. The inventory is made up; the dates are from the report.*

```
$ python3 rotate.py
AWS_ACCESS_KEY_ID  cloud key        ROTATE, then audit its use since 2022-12-16
NPM_TOKEN          registry token   ROTATE, then audit its use since 2022-12-16
DEPLOY_SSH_KEY     ssh key          already rotated after the all-clear
SLACK_WEBHOOK      webhook          ROTATE, then audit its use since 2022-12-16
AWS_ROLE_ARN       role ARN (OIDC)  nothing to rotate
```
*Real output. The OIDC row is the point: a role ARN identifies a role but grants nothing on its own, because AWS only issues credentials to a token signed by the CI provider with the right claims.*

**Quiz:** CircleCI encrypted customer secrets at rest. Why were they still exposed?
A. The encryption algorithm was broken
B. The attacker extracted the encryption keys from a running process, which must hold them to use the secrets
C. Secrets were stored in plain text by mistake
D. The customers' own laptops were compromised

*Answer:* B. The attacker extracted the encryption keys from a running process, which must hold them to use the secrets. The report says data was encrypted at rest but keys were extracted from a running process. At-rest encryption protects stolen disks and backups, not a service that is running and compromised.

**Quiz:** After a CI vendor breach, which kind of pipeline credential has no stored secret to rotate?
A. A long-lived cloud access key stored as a project secret
B. An SSH deploy key stored in the CI service
C. A registry token kept in a context
D. A cloud role assumed through OIDC, where the CI service stores only the role name

*Answer:* D. A cloud role assumed through OIDC, where the CI service stores only the role name. With OIDC the CI service holds no long-lived secret: it presents a short-lived signed token each run. Stolen role names grant nothing. Every stored key or token must be rotated. Still review the role's trust conditions and search CloudTrail for AssumeRoleWithWebIdentity calls from that issuer during the window.

## Lesson 6: OIDC from CI, precisely: subject claims and environments

The cloud security course showed the mechanism: the CI job gets a signed **OIDC** token (OpenID Connect, an identity layer on OAuth 2.0), and AWS swaps it for temporary credentials if the role's trust policy accepts the token's claims. The security lives entirely in that trust policy. This lesson is about writing its `sub` condition precisely.

The `sub` (subject) claim says which workflow context asked. GitHub builds it from metadata ([OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)), and the shape depends on the job:

- Job with an environment: `repo:ORG/REPO:environment:NAME`
- Pull request event (no environment): `repo:ORG/REPO:pull_request`
- Branch: `repo:ORG/REPO:ref:refs/heads/BRANCH`
- Tag: `repo:ORG/REPO:ref:refs/tags/TAG`

Order matters: if the job names an environment, the subject is the environment form, whatever the trigger.

AWS conditions compare strings. `StringEquals` needs an exact match. `StringLike` allows wildcards: `*` matches any run of characters, including `/` and `:`. A wildcard that looks harmless can accept far more than intended. Let us measure it on five tokens one organisation might produce.

```
import re

def string_like(pattern, value):
    # IAM StringLike: * matches any run of characters, ? matches one
    rx = "".join(".*" if c == "*" else "." if c == "?" else re.escape(c)
                 for c in pattern)
    return re.fullmatch(rx, value) is not None

subjects = [
    "repo:example-org/shop-site:environment:production",
    "repo:example-org/shop-site:ref:refs/heads/main",
    "repo:example-org/shop-site:ref:refs/heads/test-branch",
    "repo:example-org/shop-site:pull_request",
    "repo:example-org/intern-sandbox:ref:refs/heads/main",
]
conditions = {
    "StringLike repo:example-org/*": lambda s: string_like("repo:example-org/*", s),
    "StringLike repo:example-org/shop-site:*": lambda s: string_like("repo:example-org/shop-site:*", s),
    "StringEquals ...:environment:production":
        lambda s: s == "repo:example-org/shop-site:environment:production",
}
for name, test in conditions.items():
    allowed = [s.split(":", 1)[1] for s in subjects if test(s)]
    print(f"{name}: {len(allowed)} of {len(subjects)} accepted")
    for a in allowed:
        print("   ", a)
```
*A model of IAM's StringLike matching (only * and ? are special) applied to five real-format GitHub subjects.*

**Predict:** Before running it: which of the five subjects does `repo:example-org/shop-site:*` accept? It looks like it pins the repository.

*Answer:* Four of five. It rejects only the other repository, but it accepts `test-branch` and `pull_request`, so anyone who can push any branch or open a same-repository PR gets the production role. It pins the repository and nothing else. Only the exact environment subject narrows the role to one gated job:

```
StringLike repo:example-org/*: 5 of 5 accepted
StringLike repo:example-org/shop-site:*: 4 of 5 accepted
StringEquals ...:environment:production: 1 of 5 accepted
```

**Animation: How many of five tokens each trust condition accepts**
1. repo:example-org/* accepts all five tokens, including one from a different repository in the same organisation.
2. repo:example-org/shop-site:* still accepts four: every branch and every pull request in the repository.
3. An exact environment subject accepts one token: the job GitHub let into the production environment after its branch rule and reviewers.

**The pattern that holds up:** pair an exact environment subject with environment protection rules. In the trust policy that is two `StringEquals` conditions: `token.actions.githubusercontent.com:aud` equal to `sts.amazonaws.com` (the token was meant for AWS) and `token.actions.githubusercontent.com:sub` equal to `repo:example-org/shop-site:environment:production` (which job asked). The cloud then trusts a job only if GitHub admitted it to the environment, and GitHub admits it only from main and after a reviewer approves. A branch that edits the workflow to call the role directly produces a `ref:refs/heads/...` subject and is refused.

Use two roles: a read-only **plan role** trusted for pull requests, so reviewers see a Terraform plan (lesson 8), and a write **apply role** trusted for `environment:production` only. Read-only is not harmless: plan must read the state, and every secret in it (lesson 9), so keep secrets out of state.

Two details from GitHub's reference. Colons inside values are encoded as `%3A`. And repositories created after 15 July 2026 use an immutable subject that includes owner and repository IDs, such as `repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/BRANCH`, so a recreated repository with a recycled name cannot match old trust policies. Write the trust for the format your repository uses.

> **warn:** Ultralytics (next lesson) used PyPI trusted publishing, the same OIDC idea, without a GitHub environment. PyPI calls environments optional but recommended; William Woodruff's analysis notes that without one, compromising the workflow was enough to trigger a publish. PyPI adds that it did not matter this time: the poisoned cache rode inside releases the project triggered itself. A gate on a job context helps, but it cannot vet what the job reads.

**Quiz:** A team's apply role trusts `StringLike` `repo:acme/infra:ref:refs/heads/*`. What is wrong?
A. Nothing: it pins the repository
B. It accepts tokens from other organisations
C. StringLike cannot be used with OIDC
D. It accepts tokens from every branch, so a pushed feature branch can assume the apply role

*Answer:* D. It accepts tokens from every branch, so a pushed feature branch can assume the apply role. The * matches any branch name. Trust the environment subject exactly, and let the environment's branch rule decide which branch may deploy.

**Quiz:** A job runs on a pull_request event and references the environment `staging`. What subject does GitHub put in its token?
A. repo:ORG/REPO:pull_request
B. repo:ORG/REPO:ref:refs/pull/1/merge
C. repo:ORG/REPO:environment:staging
D. repo:ORG/REPO

*Answer:* C. repo:ORG/REPO:environment:staging. GitHub's reference: the subject includes the environment name when the job references an environment, and includes pull_request only if the job does not reference one.

## Lesson 7: Caches and artifacts: how Ultralytics was poisoned

CI jobs reuse work through **caches**: a job saves a folder (downloaded pip packages, node_modules) under a key, usually a hash of the lockfile, and later jobs restore it instead of downloading again. `actions/setup-python` with `cache: pip` does this for you. Restoring a cache is extracting an archive into the job's working area, and GitHub's [caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) is blunt: "Cache contents are not signed or verified", and extracted files "may modify files that are subsequently executed".

So a cache is a channel from whoever wrote it to whoever restores it. If a low-trust job can write a cache that a release job later restores, the low-trust job controls part of the release.

**The rules that decide who can read and write.** A run can restore caches from its own branch and from the default branch (and, for a PR, the base branch). Caches created by a `pull_request` run are scoped to the PR's merge ref, so they cannot reach main. The gap was other triggers that run *in the context of the default branch*, such as `pull_request_target` and `issue_comment`: they could write caches that main's release workflow would restore.

Adnan Khan's 2024 research ([The Monsters in Your Build Cache](https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/)) showed how to exploit that gap from a job with only a read-only GITHUB_TOKEN. Every job also receives a separate runtime token for GitHub's cache service, which Khan found stayed valid for 6 hours. Cache entries cannot be overwritten, but once a repository passes its 10 GB limit the least recently used entries are evicted, so filling the cache can free up a key to be written again.

**Ultralytics, December 2024.** Ultralytics is a popular Python package for computer-vision models. The chain comes from William Woodruff of Trail of Bits, a security research and consulting firm, who maintains the zizmor workflow linter ([analysis](https://blog.yossarian.net/2024/12/06/zizmor-ultralytics-injection)), and PyPI's [write-up](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/).

1. A `pull_request_target` workflow called a custom composite action (a reusable action made of a list of steps, here shell commands) that pasted the PR's branch name (`github.head_ref`) straight into a `git pull` shell command. Khan had reported a near-identical injection in August 2024; it was fixed, then reintroduced ten days later.
2. On 4 December an attacker opened a PR whose **branch name** was a shell command. The privileged workflow ran it.

What came next:

- The script read the runner's memory for the cache service token and URL. The analysis concludes the attacker very likely used them to plant a poisoned entry under the key of the release workflow's pip cache.
- The release workflow, running on main, restored the cache and built the package with a cryptocurrency miner inside. Versions 8.3.41 and 8.3.42 went to PyPI through the project's normal trusted publishing.
- Within about 36 hours, 8.3.45 and 8.3.46 appeared, uploaded directly with an old PyPI API token, still present in CI and probably stolen in the first round.

**Animation: Ultralytics: from a branch name to a poisoned release**
1. The attacker opens a PR from a fork. The branch name itself contains a shell command.
2. The pull_request_target workflow runs in main's context and interpolates the branch name into a shell line. The command executes.
3. The script lifts the cache service token and URL from runner memory and sends them out.
4. With that token the attacker writes a poisoned entry under the key the release workflow's pip cache uses.
5. Later a push to main runs the release workflow. It restores the cache and builds the package with the miner included.
6. Round two skips CI: an old API token publishes 8.3.45 directly. With no matching attestation, this release looked different from the first.

**What helped responders.** Because Ultralytics used trusted publishing, the first malicious releases carried provenance attestations and entries in Sigstore's transparency log showing they came from the project's own workflow on main. That narrowed the search: the code was in the repository or injected during the build. The second round had no attestations and no matching repository activity, which pointed to a stolen token. PyPI's advice afterwards: avoid `pull_request_target` and shared caches in build and release workflows, revoke API tokens once trusted publishing works, and audit workflows with a tool such as zizmor.

```
name: publish
on:
  push:
    tags: ["v*"]
permissions:
  contents: read
jobs:
  pypi:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.12"
          cache: pip
      - run: python -m pip install build && python -m build
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```
*Vulnerable pattern. A tag-triggered publish job restores a pip cache. Every action is pinned and the job uses OIDC, yet whoever can write that cache key controls part of the release.*

```
$ zizmor --offline publish.yml
error[cache-poisoning]: runtime artifacts potentially vulnerable to a cache poisoning attack
  --> .github/workflows/publish.yml:17:9
   |
 2 | / on:
 3 | |   push:
 4 | |     tags: ["v*"]
   | |________________- generally used when publishing artifacts generated at runtime
...
17 |         - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
   |           ^^^^^^^^^^^^^^^^^ this step
...
20 |             cache: pip
   |             ---------- enables caching explicitly here

4 findings (3 suppressed): 0 informational, 0 low, 0 medium, 1 high
```
*Real zizmor 1.32.0 output, trimmed (note lines and a long underline shortened). zizmor is a static analyser for GitHub Actions workflows.*

```
  pypi:
    runs-on: ubuntu-latest
    environment: pypi
    cache-mode: none               # this job neither restores nor saves caches
    permissions:
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.12"     # no cache: pip
      - run: python -m pip install build && python -m build
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```
*Fixed job. Release builds start from nothing: slower, but nothing a lower-trust job wrote can reach the artifact. zizmor then reports "No findings to report".*

**GitHub has since closed the default-branch gap.** Its caching reference now lists the only triggers that may create or overwrite caches in the default branch's scope (push, workflow_dispatch, repository_dispatch, delete, registry_package, page_build and schedule). Runs from other triggers that resolve to the default branch, including `pull_request_target`, `issue_comment` and `workflow_run`, get read-only access. A new `cache-mode` key (`read`, `write`, `write-only`, `none`) sets the least access a job needs; declaring `write` on a low-trust trigger switches the old risk back on.

**Artifacts have the same shape.** A `workflow_run` workflow that downloads artifacts uploaded by a PR workflow is reading attacker-controlled files. GitHub says such workflows "should treat artifacts uploaded from other workflows with caution": parse them as data, never execute them, and keep them away from secrets.

> **key:** Anything a privileged job reads (a cache, an artifact, a downloaded tool, a config file) is part of its input. Ask who could have written it. If the answer includes a fork, a PR or a comment, the privileged job must treat it as untrusted data or not read it at all.

**Quiz:** A pull_request_target workflow checks out PR code but has a read-only GITHUB_TOKEN and no secrets. Before GitHub's cache restrictions, what could still go wrong?
A. The PR code could use the job's cache token to write cache entries under main's scope, which a later release workflow would restore
B. Nothing: a read-only token cannot change anything
C. The PR could merge itself
D. The runner would crash

*Answer:* A. The PR code could use the job's cache token to write cache entries under main's scope, which a later release workflow would restore. This is exactly Adnan Khan's finding: the runtime cache token is separate from GITHUB_TOKEN. Writing into main's cache scope turned a low-privilege job into code inside the release.

**Quiz:** Why could investigators tell that Ultralytics 8.3.45 was not built by the project's workflow?
A. Its version number was out of sequence
B. PyPI scans every upload for miners
C. It was larger than previous versions
D. It had no provenance attestation and no matching repository activity, unlike the releases from trusted publishing

*Answer:* D. It had no provenance attestation and no matching repository activity, unlike the releases from trusted publishing. PyPI's write-up: the second round came from an unrevoked API token, which was detectable because there were no corresponding source repository activity or publish attestations.

## Lesson 8: Reviewing infrastructure as code: reading a Terraform plan

Reviewing IaC means reviewing two things: the code a person wrote, and what the tool will actually do with it. For Terraform the second is the **plan**.

A quick refresher of the moving parts. Terraform (from HashiCorp, an infrastructure software company owned by IBM since 2025) reads files in **HCL** (HashiCorp Configuration Language) that declare **resources**, such as a security group. A **provider** is the plugin that talks to one platform's API (the `aws` provider calls AWS). Terraform keeps a **state** file recording which real objects it manages (lesson 9). `terraform plan` compares configuration, state and the live objects, and prints the changes it would make; `terraform apply` makes them.

The plan marks each resource with a symbol. These are from a real run on a toy configuration where one resource changed an input, one changed a value that forces a new object, and one was removed from the code:

```
Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place
  - destroy
-/+ destroy and then create replacement

  # terraform_data.cache will be updated in-place
  ~ resource "terraform_data" "cache" {
      ~ input  = "small" -> "large"
    }
  # terraform_data.db must be replaced
-/+ resource "terraform_data" "db" {
      ~ triggers_replace = "postgres-15" -> "postgres-16"
    }
  # terraform_data.old_queue will be destroyed
  # (because terraform_data.old_queue is not in configuration)
  - resource "terraform_data" "old_queue" {

Plan: 1 to add, 1 to change, 2 to destroy.
```
*Real Terraform 1.7.5 output, trimmed. `+` is create. A replacement counts as one add and one destroy, which is why 1 add appears with no new resource. For a real database, `-/+` means its data goes away.*

> **warn:** The most dangerous line in a plan is often not an open port but a `-/+` or `-` on something stateful: a database, a bucket, a KMS key. Replacements are triggered by innocent-looking edits (a renamed resource, a changed engine version), and a reviewer skimming for security groups will miss them.

Now a security review of a real change. The file below adds a GitHub OIDC deploy role and a web security group. What would you flag?

```
resource "aws_security_group" "web" {
  name = "web"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_iam_role" "deploy" {
  name = "shop-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRoleWithWebIdentity"
      Principal = { Federated = "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com" }
      Condition = {
        StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com" }
        StringLike   = { "token.actions.githubusercontent.com:sub" = "repo:example-org/*" }
      }
    }]
  })
}
```
*Two problems: SSH open to the whole internet, and a deploy role any repository in the organisation can assume (lesson 6). The provider block with dummy credentials used to produce the plans in this course is omitted.*

**A security reviewer's checklist for any plan:**

- **Identity**: new or changed roles, trust policies, policies with `*`, anything granting `iam:PassRole` or policy-editing rights.
- **Exposure**: `0.0.0.0/0`, public buckets or snapshots, public IPs, removed Block Public Access settings.
- **Data**: encryption turned off, keys scheduled for deletion, and every destroy or replace of something stateful.
- **Visibility**: logging, CloudTrail or flow logs disabled.
- **Supply chain**: new providers or modules, and changes to `.terraform.lock.hcl`, which pins provider versions and checksums.

Plans for a real company's cloud run to thousands of lines. Daniel Grzelak of Plerion, a cloud security company, points out that a person skimming such output on the hundredth run will not catch every odd line. So machines read the plan first, and people review what the machines flag.

```
import json, sys

plan = json.load(open(sys.argv[1]))
RISKY_TYPES = {"aws_iam_role", "aws_iam_policy", "aws_iam_role_policy",
               "aws_security_group", "aws_s3_bucket_policy"}

for rc in plan["resource_changes"]:
    actions = rc["change"]["actions"]
    after = json.dumps(rc["change"]["after"] or {})
    notes = []
    if "delete" in actions:
        notes.append("DESTROYS or REPLACES an object")
    if rc["type"] in RISKY_TYPES:
        notes.append("identity or network change: human review")
    if "0.0.0.0/0" in after:
        notes.append("open to the whole internet")
    print(f'{"/".join(actions):<8} {rc["address"]:<24} {"; ".join(notes) or "-"}')

# terraform plan -out tfplan.binary
# terraform show -json tfplan.binary > tfplan.json
# python3 review_plan.py tfplan.json
```
*A minimal plan reader. `terraform show -json` turns the saved binary plan into JSON, whose `resource_changes` list holds each resource's actions and its before and after values.*

```
$ python3 review_plan.py tfplan.json          # the OIDC role and security group
create   aws_iam_role.deploy      identity or network change: human review
create   aws_security_group.web   identity or network change: human review; open to the whole internet

$ python3 review_plan.py p.json               # the toy plan above
update   terraform_data.cache     -
delete/create terraform_data.db        DESTROYS or REPLACES an object
delete   terraform_data.old_queue DESTROYS or REPLACES an object
```
*Real output on both plans. A replacement shows up as delete plus create in the JSON. The script cannot judge the wildcard in the trust policy; lesson 11 writes a precise rule for it.*

**Animation: What a plan is built from, and who reads it**
1. terraform plan reads three inputs: the HCL in the pull request, the state file, and the live objects in the cloud.
2. The binary plan is converted to JSON. That JSON, not the HCL, holds resolved values, such as a CIDR that came from a variable or a module.
3. Machines read the JSON first: scanners (lesson 10) and policy (lesson 11). A reviewer then reads the human plan with the flagged items on top.
4. Only after the review and the checks pass does apply run, using exactly the saved plan, so what was reviewed is what happens.

**The same idea in other IaC tools.** AWS **CloudFormation** (AWS's own IaC service, with templates in JSON or YAML) has **change sets**, which "preview how proposed changes to a stack might impact your running resources", including whether resources will be replaced or deleted ([AWS](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)). **Helm** packages Kubernetes manifests as charts with templates; `helm template` renders a chart locally into plain YAML ([Helm](https://helm.sh/docs/helm/helm_template/)), so you review and scan the manifests that will really be applied, not the templates.

**Quiz:** A reviewer reads only the HCL diff in a PR, which changes a variable default from `10.0.0.0/16` to a module input. Why should the pipeline also check the plan JSON?
A. The plan JSON holds the resolved values, such as the CIDR the module actually produces, while the HCL only shows a reference
B. The HCL diff is always longer
C. Plan JSON is required by Git
D. HCL cannot contain security groups

*Answer:* A. The plan JSON holds the resolved values, such as the CIDR the module actually produces, while the HCL only shows a reference. Values from variables, modules and data sources are only known after planning. Scanning the plan catches what the source hides behind references.

**Quiz:** A plan shows `-/+ resource "aws_db_instance" "orders"` after someone renamed a parameter. What should the reviewer conclude?
A. It is a harmless in-place update
B. Terraform will only update tags
C. Nothing, because apply asks for confirmation again
D. The database will be destroyed and recreated, so its data is at risk unless this is intended and backed up

*Answer:* D. The database will be destroyed and recreated, so its data is at risk unless this is intended and backed up. -/+ is destroy and then create replacement. For a stateful resource that is a data-loss event and needs an explicit decision, not a skim.

## Lesson 9: Terraform state: the file that holds every secret

Terraform's **state** is a JSON file that maps each resource in your code to the real object it created, with that object's attributes. HashiCorp's [sensitive data guide](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) is direct: if you add secret values to your configuration, "Terraform stores those secrets in its state and plan files", and local state is "a plaintext file".

Many people think `sensitive = true` protects a value. It only hides it in CLI output. Here is a real run.

```
variable "db_password" {
  type      = string
  sensitive = true
}

resource "terraform_data" "db" {
  input = {
    engine   = "postgres"
    password = var.db_password
  }
}

# TF_VAR_db_password='correct-horse-42' terraform apply
```
*A variable marked sensitive, passed into a resource. terraform_data is Terraform's built-in resource that just stores values, so this needs no cloud account.*

```
  # terraform_data.db will be created
  + resource "terraform_data" "db" {
      + id     = (known after apply)
      + input  = {
          + engine   = "postgres"
          + password = (sensitive value)
        }
    }

$ grep -n password terraform.tfstate
21:                "password": "correct-horse-42"
27:                  "password": "string"
34:                "password": "correct-horse-42"
40:                  "password": "string"
54:                "value": "password"
```
*Real output, Terraform 1.7.5. The plan hides the value; the state file stores it in clear text twice. Further down, `sensitive_attributes` records the path, which only tells the CLI what to hide.*

**A real chain from one state file** ([Pen Test Partners, January 2026](https://www.pentestpartners.com/security-blog/compromising-a-multi-cloud-environment-from-a-single-exposed-secret/)), a penetration testing firm reporting an assessment:

1. An S3 bucket's access controls let people who should not see it read Terraform state files.
2. The state held login details for an automated GitHub app.
3. That opened a private repository holding the credentials of a privileged Azure service principal (an identity for software in Azure).
4. The principal could read Azure Key Vault, which held an AWS access key for an administrator role in a separate AWS account.

None of these platforms were connected by design: reused, over-privileged secrets joined them. The firm's conclusion: supporting artefacts such as state files proved as sensitive as production systems.

**Animation: One readable state bucket, four platforms**
1. The tester finds an S3 bucket whose policy lets the wrong people read Terraform state.
2. The state file holds credentials for a GitHub app, which open a private repository.
3. The repository holds an Azure service principal's secret. The principal reads Key Vault.
4. Key Vault holds an AWS key for an admin role in a different AWS account. One readable file became admin in a second cloud.

**Writing state is worse than reading it.** Daniel Grzelak of Plerion showed in February 2024 ([Hacking Terraform state](https://www.plerion.com/blog/hacking-terraform-state-for-privilege-escalation)) what someone who can only edit the state file can do. Adding a fake entry that points at a real resource makes the next plan propose deleting it, hidden in a long plan. Adding an entry that names a provider from the public registry makes `terraform init` download it, and its code runs when Terraform loads it, before anyone is asked to approve an apply. Grzelak's point: control of state is control of the pipeline.

The post's defences: only the deployment pipeline's identity may write state; providers are pre-installed in an immutable runner image, so an unknown one fails; and the plan step runs with a read-only cloud role, so code that runs at plan time cannot change anything. That last defence matters even without state access: a pull request can simply add a `data "external"` block, and plan runs its program with the plan role's credentials.

```
terraform {
  backend "s3" {
    bucket       = "example-tfstate-prod"   # dedicated bucket, Block Public Access on
    key          = "shop/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true                     # server-side encryption of the state object
    use_lockfile = true                     # S3-native locking
  }
}

ephemeral "random_password" "db" {          # Terraform 1.10+: never written to state
  length = 24
}

resource "aws_db_instance" "orders" {
  # ... engine, instance class and so on ...
  password_wo         = ephemeral.random_password.db.result  # write-only (1.11+)
  password_wo_version = 1                   # bump to rotate
}
```
*Fixed. Remote, encrypted, locked state in its own bucket. The password flows from an ephemeral resource into a write-only argument, used during apply and kept out of plan and state. Providers must support write-only arguments; password_wo is HashiCorp's own example.*

**Locking note.** The S3 backend's `use_lockfile` stores a lock object next to the state; HashiCorp's [S3 backend docs](https://developer.hashicorp.com/terraform/language/backend/s3) mark DynamoDB-based locking as deprecated. OpenTofu, the open-source Terraform fork, can also encrypt state client-side.

**Defender view.**

- **Prevent**: one state bucket per environment, readable and writable only by the pipeline's roles; versioning on, so a tampered or deleted state can be rolled back; no secrets in configuration where an ephemeral or write-only path exists, or reference secrets by ARN from a secret manager.
- **Detect**: CloudTrail data events on the state bucket (who read or wrote `terraform.tfstate`), and an alert on any principal other than the pipeline; secret scanners run on state files too.
- **Respond**: treat every value in a leaked state as exposed and rotate it; compare the current state with a known-good version before the next apply.

**Quiz:** A team marks every secret variable `sensitive = true` and says their state is now safe to share with all engineers. What is wrong?
A. sensitive only redacts CLI and UI output; the values are still in the state file in plain text
B. Nothing: sensitive values are encrypted in state
C. sensitive deletes the values after apply
D. State files never contain variables

*Answer:* A. sensitive only redacts CLI and UI output; the values are still in the state file in plain text. The real run shows the password twice in terraform.tfstate. To keep a value out of state you need ephemeral values or write-only arguments, or a secret manager referenced at runtime.

**Quiz:** Grzelak's attack adds a resource that names an attacker's provider to the state. Why does a required manual approval before apply not stop it?
A. Approvals are optional in Terraform
B. terraform init downloads the provider and Terraform runs its code while planning, before anyone is asked to approve
C. The provider runs only after apply
D. State files are not read during plan

*Answer:* B. terraform init downloads the provider and Terraform runs its code while planning, before anyone is asked to approve. Grzelak notes that even if the reviewer rejects the plan, the code has already executed. That is why the post recommends pre-installed providers in an immutable image and a read-only role for the plan step.

## Lesson 10: Scanners in the pipeline: Checkov, Trivy and zizmor

The cloud security course ran Checkov on a Terraform file. This lesson widens the net: the same pipeline should scan every kind of configuration it applies, including its own workflow files, and the team must know what each tool misses.

The tools:

- **Checkov** (open source, created by Bridgecrew, the company behind TerraGoat in lesson 14): static analysis for IaC with more than 1,000 built-in policies, covering Terraform, Terraform plan JSON, CloudFormation, Kubernetes, Helm and GitHub Actions ([Checkov](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html)).
- **Trivy** (from Aqua Security; pronounced "tri" as in trigger, "vy" as in envy): a scanner for vulnerabilities, secrets and misconfigurations. `trivy config` scans Terraform, CloudFormation, Azure ARM templates, Helm charts, Kubernetes and Dockerfiles ([Trivy](https://trivy.dev/docs/latest/guide/scanner/misconfiguration/)). The older **tfsec** scanner now lives inside Trivy; its repository says "Tfsec is now part of Trivy".
- **zizmor**: static analysis for GitHub Actions workflows, from lesson 7.

**CloudFormation.** A template that switches off all four Block Public Access settings on a bucket:

```
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  ReportsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: example-shop-reports
      PublicAccessBlockConfiguration:
        BlockPublicAcls: false
        BlockPublicPolicy: false
        IgnorePublicAcls: false
        RestrictPublicBuckets: false
```
*An S3 bucket in a CloudFormation template with every public-access block turned off.*

```
$ checkov -d cfn --framework cloudformation --compact --quiet
cloudformation scan results:

Passed checks: 3, Failed checks: 6, Skipped checks: 0

Check: CKV_AWS_18: "Ensure the S3 bucket has access logging enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
Check: CKV_AWS_53: "Ensure S3 bucket has block public ACLs enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
Check: CKV_AWS_54: "Ensure S3 bucket has block public policy enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
Check: CKV_AWS_21: "Ensure the S3 bucket has versioning enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
Check: CKV_AWS_55: "Ensure S3 bucket has ignore public ACLs enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
Check: CKV_AWS_56: "Ensure S3 bucket has RestrictPublicBuckets enabled"
	FAILED for resource: AWS::S3::Bucket.ReportsBucket
```
*Real Checkov 3.4.5 output, with the file and guide lines removed. Four findings are the exposure problem; logging and versioning are hygiene, to be ranked lower.*

**Workflows are configuration too.** Here is a release workflow with the lesson 2 to 7 mistakes, scanned by both tools:

```
name: release
on:
  pull_request_target:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - run: echo "Building ${{ github.event.pull_request.title }}"
      - run: make release
        env:
          PYPI_TOKEN: ${{ secrets.PYPI_TOKEN }}
```
*A privileged trigger, a checkout of the PR head, an expression pasted into shell, a secret in reach, and no permissions block.*

```
$ checkov -d gha --framework github_actions --compact --quiet
Passed checks: 18, Failed checks: 2, Skipped checks: 0
Check: CKV_GHA_2: "Ensure run commands are not vulnerable to shell injection"
Check: CKV2_GHA_1: "Ensure top-level permissions are not set to write-all"

$ zizmor --offline .github/workflows/release.yml
warning[artipacked]: credential persistence through GitHub Actions artifacts
warning[excessive-permissions]: overly broad permissions
error[dangerous-triggers]: use of fundamentally insecure workflow trigger
error[template-injection]: code injection via template expansion
error[unpinned-uses]: unpinned action reference
9 findings (4 suppressed, 2 unsafe fixes): 0 informational, 0 low, 2 medium, 3 high
```
*Real output from both tools, headings only. Checkov caught the injection and the permissions; only zizmor flagged pull_request_target with a PR checkout, the pwn request itself.*

**Animation: Findings per tool and input (real runs in this lesson)**
1. Checkov on the CloudFormation bucket: 6 failed checks, 4 of them about public access.
2. On the risky workflow, Checkov reports 2 findings and zizmor 5 (plus 4 it hides by default). Different tools, different blind spots.
3. Checkov on the lesson 8 plan JSON: 2 findings, both on the open security group. Neither built-in check noticed the wildcard OIDC trust; that needs a custom rule (lesson 11).

**Scan the plan, not only the source.** Checkov's docs show the plan workflow: `terraform show -json tfplan.binary > tfplan.json` then `checkov -f tfplan.json` ([Checkov plan scanning](https://www.checkov.io/7.Scan%20Examples/Terraform%20Plan%20Scanning.html)). On the lesson 8 plan it reported CKV_AWS_24 ("Ensure no security groups allow ingress from 0.0.0.0:0 to port 22") and CKV2_AWS_5 (security group not attached to anything). The plan has resolved values that the source hides behind variables and modules.

**Suppressions must carry a reason.** Checkov reads inline comments of the form `#checkov:skip=CKV_AWS_20:The bucket is a public static content host` ([suppressions](https://www.checkov.io/2.Basics/Suppressing%20and%20Skipping%20Policies.html)). Require that every skip names the check and says why, and review new skips like code, because a skip is a policy exception.

> **key:** No scanner knows your organisation's rules. Built-in checks catch common misconfigurations; rules such as "deploy roles must trust one exact environment" need policy you write yourself. Run several scanners, rank by exposure, and fill the gaps with policy as code. Scanners are third-party code too: in March 2026 most trivy-action tags were force-pushed to a credential stealer (CVE-2026-33634). Pin them by SHA and run them in jobs with no secrets.

**Quiz:** Checkov raises no finding about a workflow's pull_request_target trigger and PR-head checkout, while zizmor fails it. What is the right conclusion?
A. Checkov is broken and should be removed
B. The workflow is safe because one scanner passed it
C. Tools have different rule sets; run a workflow-specific analyser alongside a general IaC scanner, and treat a pass as "no known pattern found", not "safe"
D. zizmor is wrong, because pull_request_target is required for forks

*Answer:* C. Tools have different rule sets; run a workflow-specific analyser alongside a general IaC scanner, and treat a pass as "no known pattern found", not "safe". In the real run only zizmor's dangerous-triggers audit flagged the pwn request. A clean scan only means no rule matched.

**Quiz:** A developer adds `#checkov:skip=CKV_AWS_24` with no comment to silence the open-SSH finding. What should the pipeline enforce?
A. Nothing: skips are always fine
B. Delete all skip comments automatically
C. Disable CKV_AWS_24 everywhere
D. Skips must name a reason (and ideally an owner and an end date) and go through review like any exception

*Answer:* D. Skips must name a reason (and ideally an owner and an end date) and go through review like any exception. Checkov's format includes a suppression comment after the check id. A skip without a reason is an unreviewed exception to policy.

## Lesson 11: Policy as code with OPA and Rego

**Policy as code** means writing rules as files that a program evaluates, kept in version control, reviewed, and tested like any code. The same rule can then run in a developer's terminal, in CI, and at deploy time, and every decision can be traced to a commit.

The **Open Policy Agent** (OPA, pronounced "oh-pa") is "an open source, general-purpose policy engine", a graduated project of the Cloud Native Computing Foundation (CNCF) ([OPA docs](https://www.openpolicyagent.org/docs)). It decouples the decision from enforcement: your pipeline asks OPA a question with JSON input, and OPA answers from policy. Policies are written in **Rego** (pronounced "ray-go"), a declarative language that OPA's docs say "was inspired by Datalog", a logic query language.

Four ideas cover most of Rego:

- `deny contains msg if { ... }` adds `msg` to a set called `deny` whenever every line in the body is true.
- Lines in one body are joined by AND. Two rules with the same name are joined by OR: each adds its own messages.
- `some x in collection` tries every element; the rule fires for each element that makes all lines true.
- `not expr` is true when the expression is false or undefined, which is how you test that something is missing.

The input here is the plan JSON from lesson 8, the format OPA's [Terraform guide](https://www.openpolicyagent.org/docs/terraform) uses.

```
package terraform.guardrails

import rego.v1

# Rule 1: no SSH (port 22) open to the whole internet
deny contains msg if {
	some rc in input.resource_changes
	rc.type == "aws_security_group"
	some rule in rc.change.after.ingress
	rule.from_port <= 22
	rule.to_port >= 22
	"0.0.0.0/0" in rule.cidr_blocks
	msg := sprintf("%s: SSH open to 0.0.0.0/0", [rc.address])
}

# Rule 2: a role trusting GitHub OIDC must name an exact subject
deny contains msg if {
	some rc in input.resource_changes
	rc.type == "aws_iam_role"
	doc := json.unmarshal(rc.change.after.assume_role_policy)
	some st in doc.Statement
	endswith(st.Principal.Federated, "token.actions.githubusercontent.com")
	not st.Condition.StringEquals["token.actions.githubusercontent.com:sub"]
	msg := sprintf("%s: GitHub OIDC trust without an exact sub", [rc.address])
}
```
*Rule 2 is the one no built-in scanner caught: it parses the trust policy, stored in the plan as a JSON string. Rule 1 is a first draft: it misses protocol "-1" (all traffic, ports 0 to 0), IPv6 ::/0 and separate aws_vpc_security_group_ingress_rule resources.*

**Animation: Rule 1 evaluated against the lesson 8 plan**
1. OPA tries each element of resource_changes. The first is the IAM role.
2. Its type is not aws_security_group, so this attempt fails and no message is added.
3. Next element: the security group. The type line is now true.
4. It iterates over the group's ingress rules. There is one, for port 22.
5. 22 <= 22 and 22 >= 22: port 22 is inside the range.
6. 0.0.0.0/0 is in cidr_blocks, so every line is true and a message joins the deny set.

```
# vulnerable plan from lesson 8
{"expressions":[["aws_iam_role.deploy: GitHub OIDC trust without an exact sub",
                 "aws_security_group.web: SSH open to 0.0.0.0/0"]]}

# fixed plan: cidr 10.0.0.0/16, sub = repo:example-org/shop-site:environment:production
{"expressions":[[]]}
```
*Real results of querying data.terraform.guardrails.deny on both plans, evaluated with rego-cpp 1.5.2 (Microsoft's Rego interpreter, through its Python binding). `opa eval` takes the same policy and the same query.*

**Predict:** Rule 2 fires when there is no StringEquals entry for the sub. Suppose a role uses `StringLike` with an exact value and no wildcard, `repo:example-org/shop-site:environment:production`. What does rule 2 do, and is that right?

*Answer:* It fires, because the `not st.Condition.StringEquals[...]` line is true: there is no StringEquals key for the sub. The role is actually safe (a StringLike pattern with no `*` or `?` matches only itself), so this is a **false positive**.

That is normal for a first policy. Either refine the rule (also accept StringLike values that contain no wildcard characters) or keep it strict on purpose and tell teams to use StringEquals. Both are fine; what matters is that the choice is written down, tested and reviewed, which is the point of policy as code.

**Running it in CI.** **Conftest**, maintained in the Open Policy Agent GitHub organisation, is a tool for testing structured configuration such as Kubernetes YAML or Terraform plans against Rego. It looks for rules named `deny`, `violation` and `warn` in a `policy` directory by default, but only in the package `main` ([Conftest](https://www.conftest.dev/)). The policy above is `package terraform.guardrails`, so it runs with `conftest test --namespace terraform.guardrails tfplan.json`; a plain `conftest test` would find no rules and pass everything. Its report counts `deny` results as failures, which fail the job, and `warn` results as warnings.

**Testing the policy.** OPA treats rules whose names start with `test_` as unit tests, run with `opa test` ([policy testing](https://www.openpolicyagent.org/docs/policy-testing)). A test feeds a tiny input with `with input as` and checks the result:

```
package terraform.guardrails_test

import rego.v1
import data.terraform.guardrails

sg(cidr) := {"resource_changes": [{
	"address": "aws_security_group.t",
	"type": "aws_security_group",
	"change": {"after": {"ingress": [{"from_port": 22, "to_port": 22, "cidr_blocks": [cidr]}]}},
}]}

test_ssh_from_internet_denied if {
	count(guardrails.deny) == 1 with input as sg("0.0.0.0/0")
}

test_ssh_from_vpc_allowed if {
	count(guardrails.deny) == 0 with input as sg("10.0.0.0/16")
}
```
*Unit tests for rule 1, in the form `opa test` runs. The two cases match evaluating the policy directly on the same inputs: the open group gives one deny (count 1) and the 10.0.0.0/16 group none (count 0).*

**Quiz:** In Rego, a rule body has five lines. Four are true for a resource and one is false. What happens?
A. The rule does not fire for that resource, because lines in a body are joined by AND
B. The rule fires, since most lines are true
C. Rego raises an error
D. The rule fires once for each true line

*Answer:* A. The rule does not fire for that resource, because lines in a body are joined by AND. All lines in a body must hold for the same choice of variables. To express OR, write a second rule with the same name.

**Quiz:** Why pass the plan JSON to OPA rather than the raw HCL files?
A. OPA cannot read text files
B. The plan JSON contains resolved values and each resource's planned actions, so policy judges what will actually happen
C. HCL is not allowed in CI
D. The plan JSON is smaller

*Answer:* B. The plan JSON contains resolved values and each resource's planned actions, so policy judges what will actually happen. OPA's Terraform guide works on the plan JSON because it shows resource_changes with resolved attributes and actions such as create or delete.

## Lesson 12: Sentinel, enforcement levels and guardrails developers accept

A policy that blocks every pull request on day one gets switched off by day three. The hard part of policy as code is not writing rules but rolling them out so teams keep shipping. This lesson covers HashiCorp's Sentinel, its enforcement levels, and how to apply the same ideas with OPA.

**HCP Terraform** is HashiCorp's managed service for running Terraform (HCP stands for HashiCorp Cloud Platform). It checks every run's plan against **policy sets** before apply, written in one of three frameworks: **Sentinel** (HashiCorp's own policy language), **OPA**, or a newer native HCL-based **Terraform policy** framework that needs Terraform 1.17 or later ([policy enforcement](https://developer.hashicorp.com/terraform/cloud-docs/policy-enforcement)).

```
import "tfplan/v2" as tfplan

# security groups this run creates or updates that open SSH to the internet
ssh_open = filter tfplan.resource_changes as _, rc {
	rc.type is "aws_security_group" and
	(rc.change.actions contains "create" or rc.change.actions contains "update") and
	any rc.change.after.ingress as rule {
		rule.from_port <= 22 and rule.to_port >= 22 and
		rule.cidr_blocks contains "0.0.0.0/0"
	}
}

main = rule {
	ssh_open is empty
}
```
*The lesson 11 rule 1 in Sentinel, built from HashiCorp's tfplan/v2 import, filter, any, contains and is empty documentation. Run it with the Sentinel CLI against a mocked plan, or in HCP Terraform.*

Read it like Rego. `filter` keeps elements of a collection whose body is true; `any` is true if the body holds for at least one element; `contains` tests membership. The policy passes when `main` is true, so it passes when no offending group exists.

**Enforcement levels** are where Sentinel shines: the level is set when the policy is deployed, not inside the policy, so the same rule can warn in one place and block in another ([enforcement levels](https://developer.hashicorp.com/sentinel/docs/concepts/enforcement-levels)):

- **Advisory** (the default): the policy may fail; a warning is shown or logged.
- **Soft mandatory**: the policy must pass unless someone with permission overrides it. HashiCorp notes this gives privilege separation and non-repudiation, because the person who overrode a failed policy is recorded.
- **Hard mandatory**: the policy must pass no matter what; the only way around it is removing the policy.

**Animation: Where policy runs, from fastest feedback to last line of defence**
1. The earliest check is on the developer's machine: the same Rego or scanner, run before pushing, with results in seconds.
2. In the pull request, scanners and conftest comment on the exact lines. This is where most findings should be fixed.
3. At plan time, policy sets in HCP Terraform (or conftest in your own pipeline) judge the resolved plan, with an enforcement level per rule.
4. Cloud guardrails such as AWS service control policies deny forbidden actions even if a change skips the pipeline entirely.
5. Drift and posture scans catch what still gets through: console changes and old resources (lesson 13).

**A rollout that keeps developers on side**, using these levels:

1. **Start advisory.** Run a new rule as a warning for a while and count what it would block. Fix the rule's false positives (like lesson 11's StringLike case) before anyone is blocked.
2. **Promote by impact.** Make a small set of rules hard mandatory: internet-exposed admin ports, public data, wildcard trust on deploy roles. Make the long tail soft mandatory, with a recorded override.
3. **Write the fix into the message.** "SSH open to 0.0.0.0/0: use the bastion module or restrict cidr_blocks" is a guardrail; "policy failed" is a wall.
4. **Make exceptions code.** Each exception names the resource, an owner, a reason and an end date, lives in the policy repository and is reviewed. When it expires, the rule applies again by itself.
5. **Offer a paved road.** A shared Terraform module that is secure by default means most teams never meet the rule.

```
package terraform.guardrails

import rego.v1

# Exceptions are reviewed code too: an owner, a reason, an end date
exceptions := {
	"aws_security_group.bastion": {"owner": "netops", "reason": "INC-2291 vendor access", "expires": "2026-12-31"},
	"aws_security_group.legacy": {"owner": "shop-team", "reason": "migration", "expires": "2026-06-30"},
}

# input.today is passed in by the pipeline (YYYY-MM-DD), which keeps
# the policy deterministic and easy to test
excepted(addr) if {
	input.today < exceptions[addr].expires
}

ssh_open(rc) if {
	rc.type == "aws_security_group"
	some rule in rc.change.after.ingress
	rule.from_port <= 22
	rule.to_port >= 22
	"0.0.0.0/0" in rule.cidr_blocks
}

deny contains msg if {
	some rc in input.resource_changes
	ssh_open(rc)
	not excepted(rc.address)
	msg := sprintf("%s: SSH open to 0.0.0.0/0", [rc.address])
}

warn contains msg if {
	some rc in input.resource_changes
	ssh_open(rc)
	excepted(rc.address)
	msg := sprintf("%s: allowed by exception until %s", [rc.address, exceptions[rc.address].expires])
}
```
*Exceptions as reviewed data in Rego. An exception downgrades a deny to a warn until its end date. The pipeline passes today's date in the input, so tests can pin any date.*

```
# input: three groups open to SSH, today = 2026-11-14
deny: ["aws_security_group.legacy: SSH open to 0.0.0.0/0",
       "aws_security_group.web: SSH open to 0.0.0.0/0"]
warn: ["aws_security_group.bastion: allowed by exception until 2026-12-31"]
```
*Real results (rego-cpp 1.5.2). bastion's exception is still valid, so it only warns; legacy's expired on 2026-06-30, so it is denied again with no one having to remember; web never had one.*

**Quiz:** A new rule would block 40 pull requests a week across the company, and nobody has seen its results yet. Which enforcement level should it start at?
A. Hard mandatory, so the problem is fixed fastest
B. Advisory, to measure impact and fix false positives before anything blocks
C. Soft mandatory with no override permission
D. No policy at all

*Answer:* B. Advisory, to measure impact and fix false positives before anything blocks. Advisory is Sentinel's default and lets a policy fail with a warning. Starting there turns the unknown 40 a week into a measured list before teams are blocked.

**Quiz:** Why does a soft-mandatory override help security even though it lets a failing change through?
A. It does not; overrides are always a weakness
B. Overrides fix the underlying problem automatically
C. Soft-mandatory policies are evaluated twice
D. It records who chose to override a failed policy, giving non-repudiation and a reviewable trail, instead of people disabling the policy quietly

*Answer:* D. It records who chose to override a failed policy, giving non-repudiation and a reviewable trail, instead of people disabling the policy quietly. HashiCorp's docs say the override provides privilege separation and non-repudiation, since the primary actor explicitly overrode a failed policy. A visible, attributed exception beats a removed rule.

## Lesson 13: Drift detection: when the cloud stops matching the code

All the checks so far run on changes that go through the pipeline. Some changes do not. During an incident an engineer opens a port in the console; an old script tags a bucket public. The cloud security course called this **drift**: the live state no longer matches the code. Here is how to detect it and what to do next.

HashiCorp separates two kinds ([HCP Terraform health](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health)): **configuration drift**, where an outside change makes reality disagree with your configuration (the opened port), and **state drift**, where an outside change does not contradict the configuration (for example an attribute you never set). Configuration drift is what security cares about.

**The simplest detector is a scheduled plan.** `terraform plan` refreshes state from the live cloud by default, so if anything changed outside Terraform, the plan proposes changing it back. With `-detailed-exitcode` the exit code says which ([terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)): **0** succeeded with no changes, **1** error, **2** succeeded with changes present. On a branch nobody is editing, 2 usually means drift.

A local test with the hashicorp/local provider (a file stands in for a cloud object): `plan -detailed-exitcode` returned 0 after apply; after editing the managed file by hand, it returned 2.

```
name: drift-check
on:
  schedule:
    - cron: "17 3 * * *"              # every night at 03:17 UTC
permissions:
  contents: read
  id-token: write
jobs:
  drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@e1253824e5c10ff9df46874f81ed3ec929e19cfd # v6.3.0
        with:
          role-to-assume: arn:aws:iam::111122223333:role/shop-plan-readonly
          aws-region: us-east-1
      - uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e # v4.0.1
        with:
          terraform_wrapper: false
      - run: terraform init -input=false
      - name: Compare the live cloud with the code
        run: |
          set +e
          terraform plan -detailed-exitcode -input=false -lock=false -no-color > drift.txt
          code=$?
          set -e
          case "$code" in
            0) echo "No drift" ;;
            2) echo "Drift found"; cat drift.txt; exit 1 ;;
            *) echo "Plan failed"; exit 1 ;;
          esac
```
*A nightly drift job. It uses the read-only plan role (it never needs to change anything), skips the state lock because that role cannot write, and fails on exit code 2 so the owners are alerted.*

**Animation: How long a console change stays open: nightly vs weekly checks**
1. Hour 0: the pipeline applies reviewed code. Nightly drift checks run at 03:17 each day (hours 3, 27, 51, 75).
2. Hour 82: someone opens SSH to 0.0.0.0/0 in the console while debugging. No pull request, no scan.
3. Nightly: the hour-99 run exits 2 and alerts. The port was open for 17 hours.
4. Weekly (one run, at hour 147): the same change is found 65 hours after it was made. Detection delay is a setting you choose.

**Other detectors.** AWS CloudFormation has built-in drift detection for stacks: each resource gets a status such as IN_SYNC, MODIFIED, DELETED or NOT_CHECKED, and a stack is DRIFTED if any resource has drifted ([AWS](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)). HCP Terraform runs scheduled **health assessments** that show drifted resources per workspace. A plan only sees what Terraform manages: a rule added in the console as a new object is invisible to it. Posture tools (CSPM) cover those.

**Responding to drift: revert or codify.**

- **Revert**: the change was wrong (the open port). Apply the code again, then find out who made the change and why, from CloudTrail.
- **Codify**: the change was right (an emergency fix). Put it into the code through a normal pull request. Terraform's **refresh-only** mode (`terraform plan -refresh-only`) exists for this: its docs mention changing remote objects "while responding to an incident", then reconciling state without changing anything.

> **warn:** Do not "fix" drift by blindly running apply from the drift job. The job holds a read-only role on purpose, and an automatic revert can undo an emergency change in the middle of an incident. Alert, decide, then go through the normal pipeline.

**Quiz:** A scheduled `terraform plan -detailed-exitcode` on main returns 2. Nobody merged anything since the last apply. What does it most likely mean?
A. Terraform crashed
B. No changes are needed
C. Something changed outside Terraform: drift that the owners must review
D. The state file is encrypted

*Answer:* C. Something changed outside Terraform: drift that the owners must review. Exit code 2 means the plan succeeded and has changes. With no new code, those changes come from the live side: drift. Exit code 1 would be an error.

**Quiz:** During an outage an engineer raised a database's connection limit in the console, and the fix should stay. What is the right drift response?
A. Run apply to revert it, since code is the source of truth
B. Codify it: change the Terraform code through a pull request to match, using refresh-only planning to reconcile state, so the next apply does not undo it
C. Delete the database from state
D. Ignore the drift alerts from now on

*Answer:* B. Codify it: change the Terraform code through a pull request to match, using refresh-only planning to reconcile state, so the next apply does not undo it. This is the codify path. Reverting would reintroduce the outage; ignoring trains everyone to ignore drift alerts.

## Lesson 14: Putting it together: a secure pipeline, a response plan, practice

Here is the whole course as one Terraform pipeline for one repository. Each line names the lesson where it was taught.

- **Pull request** (untrusted): `pull_request` trigger, `permissions: {}` then `contents: read` and `id-token: write`, GitHub-hosted runner, egress allowlist (3). GitHub gives no OIDC token to `pull_request` runs from forks, so this plan role serves same-repository branches only. zizmor on workflows, Checkov on IaC (10). Plan with a **read-only** role trusted for `repo:ORG/REPO:pull_request` and, for the nightly drift job, `repo:ORG/REPO:ref:refs/heads/main` (6, 9), then scan the plan JSON and run conftest policy (8, 11). Providers only from the pinned `.terraform.lock.hcl` (`terraform init -lockfile=readonly`), installed from a pre-filled plugin cache or mirror, with the registry blocked (9). No caches written for release (7).
- **Apply** (trusted): push to main, job in the `production` environment with required reviewers, prevent self-review and a main-only branch rule (2, 4). Apply role trusts `environment:production` exactly (6). A plan job on main makes the plan with the read-only role and shows it in its job summary; after the reviewer approves, the apply job applies exactly that saved plan (8). A plan file holds secrets (9), so it passes only between these jobs on main, never from a pull request job.
- **State**: dedicated encrypted bucket, versioned, writable only by the apply role; secrets kept out of state with ephemeral values and write-only arguments (9).
- **After**: nightly drift check with the read-only role (13); policy exceptions with end dates (12).

**Animation: The finished pipeline: two roles, one gate, one state**
1. A pull request runs on a clean hosted runner with no secrets. Scanners and policy read the code and the plan JSON.
2. The plan role can only read, so PR code that runs during plan (lesson 9) cannot change the cloud. It can still read the state and every secret in it, which is why secrets stay out of state.
3. After merge, the apply job waits at the production environment until a second person approves.
4. Only a job admitted to the environment can assume the apply role. It applies the reviewed plan and writes state.
5. Every night the drift job compares the cloud with main using the read-only role, and alerts on exit code 2.

**When a pipeline is compromised: a response plan.** The cases in this course give the steps.

1. **Contain**: disable the affected workflows; take self-hosted runners offline and rebuild them from a clean image (PyTorch).
2. **Rotate everything the pipeline could read**: secrets at every level, registry tokens, cloud keys, personal access tokens, deploy keys (PyPI after Ultralytics, CircleCI to its customers). GITHUB_TOKENs expire with the job; OIDC roles have no secret to rotate, but review their trust and check their use in CloudTrail.
3. **Find what was published or changed**: releases, packages and images built in the window (yank or delete bad ones), commits and tags, cache entries (delete them), and the Terraform state (compare with a known-good version before the next apply).
4. **Scope with logs**: the platform's audit log, workflow run logs, cloud audit logs for each credential from the start of the window, outbound connections from runners.
5. **Fix the root cause**, then add a detection for it: a zizmor or Checkov rule, a policy, an egress allowlist.

> **key:** The question to ask of every part of a pipeline: who can change what this runs, and what can it reach when it does? If the answer to the first is "anyone who can open a PR" and to the second is "production", there is a gap, however many scanners run.

**Practice legally.** Work only on systems you own or have written permission to test.

- [CI/CD Goat](https://github.com/cider-security-research/cicd-goat): "a deliberately vulnerable CI/CD environment" with challenges, run locally in Docker.
- [TerraGoat](https://github.com/bridgecrewio/terragoat): Bridgecrew's "Vulnerable by Design" Terraform repository. Scan it with Checkov or Trivy and write Rego for what they miss; it is not necessary to deploy it.
- Run [zizmor](https://docs.zizmor.sh/) on your own repositories' workflows and fix what it finds.
- Read GitHub Security Lab's [preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/) and OWASP's [CI/CD Top 10](https://owasp.org/www-project-top-10-ci-cd-security-risks/), then map each risk to a control in your own pipeline.

**Quiz:** In the finished pipeline, why do pull requests get a separate read-only plan role instead of the apply role?
A. PR code is untrusted and plan can run provider or PR-controlled code; a read-only role means that code cannot change the cloud even if it runs
B. Read-only roles are faster
C. The apply role cannot run terraform plan
D. GitHub forbids write roles on pull requests

*Answer:* A. PR code is untrusted and plan can run provider or PR-controlled code; a read-only role means that code cannot change the cloud even if it runs. Lessons 2 and 9: anything that runs during a PR may be attacker-controlled. Giving it only read access caps the damage, while reviewers still see a real plan.

**Quiz:** A self-hosted runner is suspected of running attacker code. What is the right first containment step?
A. Delete suspicious files on it and keep using it
B. Take it offline and replace it from a clean image, then rotate every secret jobs on it could reach
C. Restart the runner service
D. Rename the runner

*Answer:* B. Take it offline and replace it from a clean image, then rotate every secret jobs on it could reach. A persistent runner can hide leftover processes and modified tools (the PyTorch case). Rebuilding from a known-good image is the only state you can trust; secrets that passed through it must be treated as stolen.

**Quiz:** Which of these is still a gap in the finished pipeline, and needs a different control?
A. A PR that edits the Makefile to steal secrets
B. An engineer opening a port in the console during an incident
C. A tampered pip cache restored by the release job
D. A wildcard OIDC trust on the apply role

*Answer:* B. An engineer opening a port in the console during an incident. The first, third and fourth are handled inside the pipeline (no secrets on PRs, no release caches, an exact environment trust checked by policy). Console changes skip the pipeline; drift detection, and cloud guardrails that limit who may change security groups, are the controls for them.

## Sources

- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [OWASP CICD-SEC-4: Poisoned Pipeline Execution](https://owasp.org/www-project-top-10-ci-cd-security-risks/CICD-SEC-04-Poisoned-Pipeline-Execution)
- [NIST SP 800-204C: Implementation of DevSecOps for a microservices-based application](https://csrc.nist.gov/pubs/sp/800/204/c/final)
- [GitHub Docs: Secure use reference for GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
- [GitHub Docs: OpenID Connect reference (subject claims)](https://docs.github.com/en/actions/reference/security/oidc)
- [GitHub Docs: Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- [GitHub Docs: Dependency caching reference (cache access and cache-mode)](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [CircleCI: Jan 4, 2023 security incident report](https://circleci.com/blog/jan-4-2023-incident-report/)
- [PyPI blog: Supply-chain attack analysis: Ultralytics](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/)
- [William Woodruff: zizmor would have caught the Ultralytics workflow vulnerability](https://blog.yossarian.net/2024/12/06/zizmor-ultralytics-injection)
- [Adnan Khan: The Monsters in Your Build Cache, GitHub Actions cache poisoning](https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/)
- [John Stawinski: Playing with Fire, a supply chain attack on PyTorch](https://johnstawinski.com/2024/01/11/playing-with-fire-how-we-executed-a-critical-supply-chain-attack-on-pytorch/)
- [StepSecurity: tj-actions/changed-files compromise and Harden-Runner detection](https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised)
- [CISA: Supply chain compromise of tj-actions/changed-files (CVE-2025-30066)](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction)
- [HashiCorp: Manage sensitive data in Terraform](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
- [Plerion (Daniel Grzelak): Hacking Terraform state for privilege escalation](https://www.plerion.com/blog/hacking-terraform-state-for-privilege-escalation)
- [Pen Test Partners: Compromising a multi-cloud environment from a single exposed secret](https://www.pentestpartners.com/security-blog/compromising-a-multi-cloud-environment-from-a-single-exposed-secret/)
- [Checkov documentation](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html)
- [Trivy: misconfiguration scanning](https://trivy.dev/docs/latest/guide/scanner/misconfiguration/)
- [Open Policy Agent: Terraform guide](https://www.openpolicyagent.org/docs/terraform)
- [HashiCorp Sentinel: enforcement levels](https://developer.hashicorp.com/sentinel/docs/concepts/enforcement-levels)
- [Terraform CLI: plan command (-detailed-exitcode, -refresh-only)](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [AWS CloudFormation: drift detection](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)
