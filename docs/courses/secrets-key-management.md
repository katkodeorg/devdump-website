# Secrets and key management

Where secrets and keys live and how they leak. Covers hard-coded credentials, scanning, vaults, dynamic secrets, KMS hierarchies, HSMs, ceremonies, rotation and workload identity.

Security · Core · 14 lessons · about 176 minutes · https://devdump.katkode.com/courses/secrets-key-management

Why it matters: Secrets in CI and cloud named across cloud and platform roles; CISSP Domain 3 key management; existing coverage is one lesson in cloud-security-iam. Uber 2016 dropped as a case (already in cloud-security-iam).

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md)

## What you will learn

- Explain why hard-coded credentials leak through history, forks and images, and why revoking is better than deleting
- Read secret scanner output and explain how patterns, entropy and verification find secrets, and how they miss some
- Explain how a vault seals its storage, splits its unseal key and issues dynamic credentials with leases
- Compute what KEK rotation and re-wrapping change in an envelope-encryption hierarchy, and what they do not change
- Describe HSMs, PKCS#11 and key ceremonies, and what an HSM does not protect against
- Rotate secrets and signing keys with an overlap period, so that no consumer ever holds an invalid credential
- Use the CircleCI, Toyota and Storm-0558 cases to argue for inventory, short lifetimes and workload identity

## Lesson 1: Secrets: what they are, how long they live, why they sprawl

A web shop's settings file usually holds five or six values that are not like the others. Here are five of them:

- a database password
- a payment provider's API key
- the key that signs session cookies
- the private key behind its HTTPS certificate
- a cloud access key for backups

Each one is a **secret**: a value that grants access or unlocks data to **whoever presents it**. Nobody checks that the holder is the shop. Holding the value is the proof.

So secrets are bearer credentials, like cash. This course is about how to keep that cash away from the wrong people. It covers where secrets live, how long they work and who can use them. It also covers how fast you can make a stolen secret worthless.

These are the kinds you will meet, from the prerequisite courses and beyond:

- **Passwords and connection strings**: a database URL such as `postgres://shop:pw@db/prod` carries a password inside it.
- **API keys and tokens**: long random strings sent with each request. They often have a recognisable prefix. AWS access key IDs start `AKIA`, and temporary ones start `ASIA`, as Cloud security and IAM showed.
- **Private keys**: for TLS, SSH, code signing and token signing.
- **Symmetric keys**: encryption keys and HMAC keys from the cryptography course.

**Key management** usually means cryptographic keys: keys whose bytes feed an algorithm. **Secrets management** covers everything that grants access. The discipline is the same for both: generate, store, distribute, use, rotate, revoke, destroy. NIST (the US National Institute of Standards and Technology) has a name for the span during which a key may be used: its **cryptoperiod**.

Secrets differ most in **how long they work**. That lifetime decides how long a stolen copy is useful:

1. **Static**: a person creates it, and it stays valid until someone changes it. Many static secrets never change.
2. **Rotated**: a new value replaces it on a schedule, from days to a year.
3. **Dynamic**: a system creates it on request for one consumer and deletes it automatically after minutes or hours (lesson 7).
4. **Identity-based**: the system stores nothing at all. The platform proves who a workload (a running program or service) is. Then it issues a short-lived credential at that moment (lesson 14).

Three questions apply to every secret: **what does it open, how long does it work, and how fast can we revoke it without breaking things?**

A simple model shows why lifetime matters. Suppose a secret leaks at a random moment of its life $L$. Defenders need $D$ hours to notice and revoke it. The attacker can use the secret until whichever comes first: revocation, or the end of its life. Here is the average over all possible leak times:

$$
\mathbb{E}[\text{usable hours}] = m - \frac{m^2}{2L}, \quad m = \min(L, D)
$$
*If L is at most D, the result is L/2, so the lifetime is the limit. If L is much longer than D, the result approaches D, so detection speed is the limit. If nobody ever detects the leak, D is infinite and the result is L/2.*

**Animation: Usable hours after a leak, by credential lifetime (model)**
1. With 24 hours to revoke, a 1-hour credential gives an attacker 0.5 hours on average and a 1-year key about 24. Past a day of lifetime, detection speed decides.
2. Slow response (a week) lifts every long-lived credential to about 168 usable hours, while the 1-hour credential is still capped at half an hour.
3. Fast response (2 hours) helps long-lived keys only if someone actually detects the leak. A key nobody notices follows the Never detected (L/2) line, which leaves the top of this chart: 4,380 hours for a 1-year key.

**Why secrets sprawl.** GitGuardian, a company that sells secret-detection tools, publishes a yearly study of public GitHub. Its [State of Secrets Sprawl 2026](https://www.gitguardian.com/state-of-secrets-sprawl-report-2026) reports 28,649,024 new secrets detected in public GitHub commits in 2025. That count is 34% more than in 2024. Of the valid secrets it detected in 2022, 64% still worked four years later.

Internal repositories were worse than public ones. Of internal repositories, 32.2% contained at least one secret, against 5.6% of public ones. About 28% of incidents came from collaboration and productivity tools (chat, tickets, wikis) rather than code.

Treat vendor numbers as indicative, not exact. The direction is the lesson: people copy secrets faster than they retire them.

**Animation: New secrets found in public GitHub commits per year (GitGuardian)**
1. Rounded yearly counts from GitGuardian's 2026 chart, in millions. The count has risen every year since 2021.
2. 2025 alone: 28,649,024 new secrets, 34% more than 2024. Most were never revoked: 64% of valid 2022 secrets still worked four years later.

> **key:** A secret's danger is what it opens, times how long it works, times how many places it lives. Every technique in this course shrinks one of those three factors. Least privilege shrinks the first. Rotation and dynamic secrets shrink the second. Vaults and scanning shrink the third.

**Quiz:** A key leaks and nobody ever notices. Which change most reduces how long an attacker can use the key?
A. Make the key longer (512 bits instead of 256)
B. Store it base64-encoded
C. Move the repository from public to private
D. Give it a short lifetime so it expires on its own

*Answer:* D. Give it a short lifetime so it expires on its own. With no detection, only the key's remaining life limits the usable window (L/2 on average). Key length defends against guessing, not theft. Base64 is an encoding anyone can reverse. A private repository still leaks to everyone with access, and copies already taken stay valid.

**Quiz:** A config file contains `DATABASE_URL=postgres://shop:N7v!x2@db.internal/prod`. Is this a secret?
A. Yes: the URL embeds the password, so whoever reads the file can log in
B. No, it is only a hostname
C. Only if the database is reachable from the internet
D. Only in production

*Answer:* A. Yes: the URL embeds the password, so whoever reads the file can log in. Connection strings carry credentials inline. Network position limits who can use the string today, not who can read it. Staging credentials often reach real data too.

## Lesson 2: Hard-coded credentials (CWE-798) and why deleting them fails

The most common way a secret leaks is the simplest: someone typed it into the code. [CWE-798](https://cwe.mitre.org/data/definitions/798.html) describes this weakness in one line: "The product contains hard-coded credentials, such as a password or cryptographic key." CWE is the Common Weakness Enumeration, MITRE's catalogue of software weakness types. The child entries of CWE-798 include CWE-259 (hard-coded password) and CWE-321 (hard-coded cryptographic key).

CWE names two variants:

- **Outbound**: the product connects to another system and carries the credentials for that system. An example is a web app with the database password in its settings.
- **Inbound**: the product checks logins against a hard-coded set. An example is a support account whose password is the same on every installation. Usually nobody can change that password.

In January 2025 CISA (the US Cybersecurity and Infrastructure Security Agency) added hardcoded credentials to version 2.0 of its [Product Security Bad Practices](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices) list.

```
# settings.py  (BAD, outbound CWE-798)
DB_HOST = "db.internal"
DB_USER = "shop"
DB_PASSWORD = "Winter2024!"

# auth.py  (BAD, inbound CWE-798)
def login(user, password):
    if user == "support" and password == "Support#1":   # same on every install
        return True
    return check_user_db(user, password)
```
*Both versions work, pass every functional test and look harmless in review. The outbound one leaks through every copy of the code. The inbound one is a backdoor that every customer shares.*

This mistake survives review because the code **works**. Tests pass because the credential is valid. A reviewer who reads a diff about checkout logic skims the settings file.

After the commit, the value goes everywhere the code goes, including container images. A container image is the packaged set of files that a server runs an app from. Each image is a stack of layers, one per build step. Docker is the common tool that builds images.

**Animation: Where one committed password ends up**
1. A developer commits settings.py with the password. So far one copy exists, on one laptop.
2. One push later, the password is in the remote repository, every colleague's clone, every fork, the CI system's checkout cache and logs, and any container image built from the repo.
3. The developer deletes the line in a new commit. Only the latest version of the file changes: the old commit, and every copy made from it, still holds the password.
4. Rotating the password at the database makes every copy worthless at once. That is why revocation, not deletion, is the fix.

**Predict:** A developer notices the password, replaces the line with `os.environ["DB_PASSWORD"]` and pushes a new commit. Is the password still exposed?

*Answer:* Yes. Git stores every version. Here is real output from a scratch repository (commit ids differ each run):

```
$ cat settings.py
DB_PASSWORD = os.environ["DB_PASSWORD"]
$ git log -p -S Winter2024 --format='commit %h %s' | grep -E '^commit|Winter'
commit 4f98dda remove hard-coded password
-DB_PASSWORD = "Winter2024!"
commit cbd6abf add settings
+DB_PASSWORD = "Winter2024!"
```

`git log -S` finds every commit that added or removed the string. Anyone with a clone can run that command.

GitHub's guide to [removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) gives the order. If the data is a credential, "as a first step you need to revoke and/or rotate that secret". Rewriting history is optional and has side effects:

- Old commits may survive "in any clones or forks".
- Old commits may also survive "directly via their SHA-1 hashes in cached views on GitHub" and in pull requests.
- A colleague's old clone can push all the old commits back.

Images leak the same way. In 2021 an attacker breached Codecov, a code-coverage reporting service. The [post-mortem](https://about.codecov.io/apr-2021-post-mortem/) says the attacker extracted "an HMAC key for a Google Cloud Storage service account from an intermediate layer" of Codecov's public Docker image. The attacker then used the key to alter the Bash Uploader. The Bash Uploader is a script that customers' CI pipelines downloaded and ran.

A later layer that deletes a file does not remove the file from the earlier layer.

```
# settings.py  (GOOD: the code says where the secret is, never what it is)
from pathlib import Path

def db_password() -> str:
    # Mounted at runtime by the platform from the secret store.
    # Never committed, never baked into an image, never logged.
    return Path("/run/secrets/db_password").read_text().strip()

# auth.py  (GOOD: no shared built-in account)
def login(user, password):
    return check_user_db(user, password)   # setup forces a unique admin password
```
*The fix works because the repository now holds a reference, not a value. Anyone can copy, fork or publish it, and no copy grants access. The value lives in one place that the team audits and rotates. The inbound fix drops the shared account. CISA asks vendors not to ship default passwords.*

> **warn:** Environment variables are better than hard-coded values, but they are not the goal. OWASP's Secrets Management Cheat Sheet warns that environment variables "are generally accessible to all processes and may be included in logs or system dumps". Prefer files or APIs that the platform injects at runtime. Only the one process that needs a secret should be able to read it.

**Case: Toyota T-Connect, Toyota's connected-car service (disclosed 7 October 2022).** [Toyota's notice](https://global.toyota/jp/newsroom/corporate/38095972.html) (in Japanese) describes what happened. In December 2017 a development subcontractor uploaded part of the source code of the T-Connect user website to a GitHub account set to public. The upload broke the subcontractor's handling rules. The code contained an **access key to the data server** that held customers' email addresses and customer management numbers.

Nobody noticed until 15 September 2022. Toyota made the code private that day and changed the data server's access key on 17 September. Someone could have read up to 296,019 email addresses and management numbers. Toyota said the server's access history could neither confirm nor rule out third-party access. Toyota also warned customers about phishing.

**Animation: Toyota T-Connect: one key, public for almost five years**
1. From December 2017 the source code sat in a public repository, and the data-server key inside it stayed valid the whole time.
2. September 2022 (month 57): found and made private on the 15th, key changed on the 17th, public notice on 7 October. Response took days; exposure took years. Response blocks are widened to be visible.

> **tip:** Defender view. Prevent: keep credentials out of code, and use push protection plus a pre-commit scanner (next lesson). Detect: scan full history and images, not only the latest commit. MITRE ATT&CK (a public catalogue of attacker techniques) lists this technique as T1552.001, Credentials In Files. In that technique, adversaries search "source code/binary files containing embedded passwords". Respond: revoke first, then investigate access logs for the whole exposure window, then clean history.

**Quiz:** You find an AWS key in a commit from eight months ago. The commit is in a private repository with 40 contributors. What do you do first?
A. Rewrite history with git filter-repo and force-push
B. Make the repository private to fewer people
C. Deactivate or rotate the key, then investigate its use since the commit
D. Add the file to .gitignore

*Answer:* C. Deactivate or rotate the key, then investigate its use since the commit. Only revocation makes every existing copy useless. History rewriting leaves clones and forks untouched. Narrowing access does nothing about copies already taken. And .gitignore only stops future additions of untracked files.

**Quiz:** Which of these is the inbound variant of CWE-798?
A. A mobile app that ships with the API key for its backend
B. A CI job that reads a token from the CI secret store
C. A script that reads a database password from an environment variable
D. A router whose firmware accepts the same maintenance password on every unit

*Answer:* D. A router whose firmware accepts the same maintenance password on every unit. Inbound means the product checks incoming logins against a credential built into it, identical everywhere. The mobile app is the outbound variant. The CI job and the environment-variable script keep the value out of the code. So they are not CWE-798, though they have their own risks.

## Lesson 3: How secret scanners find keys: patterns, entropy, verification

A **secret scanner** reads text (code, history, logs, tickets) and reports strings that look like credentials. Every scanner combines up to three signals, and each signal fails in a different way:

1. **Provider patterns.** Many providers give their secrets a fixed shape. GitHub's [token format](https://github.blog/engineering/platform-security/behind-githubs-new-authentication-token-formats/) is an example, with three features that help scanners (see the list below).
2. **Generic patterns plus entropy.** Some secrets have no fixed shape. For those, look for assignments like `password = "..."` and keep only values that look random enough.
3. **Verification.** Try the candidate against the provider's API to see whether it is live.

GitHub's token format helps scanners in three ways:

- It starts with a prefix that names the type: `ghp_` for personal access tokens, `gho_` OAuth, `ghu_` user-to-server, `ghs_` server-to-server, `ghr_` refresh.
- It uses an underscore because the underscore is "not a Base64 character".
- It ends with a 32-bit CRC32 checksum in the last 6 characters. CRC32 is a cyclic redundancy check, a standard error-detecting code.

The checksum "virtually eliminates false positives", because a scanner can reject fakes offline.

**Shannon entropy** measures "random enough". The measure comes from information theory. Its name comes from Claude Shannon. Shannon entropy is the average number of bits of surprise per character. To compute it, count how often each character occurs in the string, turn the counts into frequencies $p_i$, and sum:

$$
H = \sum_i p_i \log_2 \frac{1}{p_i} \quad\text{bits per character}
$$
*A string of one repeated character scores 0. A string using 16 different characters equally often scores log2 16 = 4. Random base62 tokens score near the top. Base62 has 62 symbols (a to z, A to Z and 0 to 9), so the maximum is log2 62, about 5.95. English words and keyboard patterns score lower.*

**Animation: A toy scanner: one provider rule, one generic rule with entropy**
1. The entropy function counts characters and sums p times log2(1/p). It is the same measure gitleaks applies when a rule sets an entropy threshold.
2. Two rules: an AWS access key ID pattern needs no entropy check (the shape is specific), and a generic rule needs H of at least 3.5, the example value in gitleaks' configuration docs.
3. Line 1 matches the AWS pattern. AKIAIOSFODNN7EXAMPLE is the example key ID printed in AWS's own documentation.
4. Line 2 matches the generic rule, but changeme123 scores only 3.28, under the threshold, so it is skipped. A real weak password slipped through: a false negative.
5. Line 3 is a random-looking token at 4.58 bits per character: flagged. Line 4 is sixteen a's at 0.00: skipped, correctly.

**Reading real scanner output.** [gitleaks](https://github.com/gitleaks/gitleaks) is an open-source scanner for git repositories and files. It prints each finding with these fields: `RuleID` (which rule matched), `Entropy`, `File`, `Line`, `Commit`, `Author` and a `Fingerprint`. After triage, you can add the `Fingerprint` to an ignore file. The author of gitleaks has declared it feature complete, with only security patches from now on. New work has moved to a successor, Betterleaks.

[TruffleHog](https://github.com/trufflesecurity/trufflehog), another open-source scanner, classifies over 800 secret types. For the types it recognises, it "can log in to confirm if that secret is live". A **verified** result means a working credential: treat it as an incident. An unverified result needs a human to check it. GitGuardian's 2026 report warns that 46% of critical leaked secrets have no validity checker. So if you triage only verified hits, you miss many.

**Where to scan**, earliest first:

- **The developer's machine**: a pre-commit hook scans before the commit exists.
- **The push**: GitHub [push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection) "blocks pushes that contain secrets before they reach your repository". For users, push protection is on by default for public repositories. At repository level, writers can bypass it if they give a reason. Defenders should review those bypasses.
- **CI and full history**, images included.
- **Beyond code**: see the case below.

**Beyond code.** In August 2025 attackers used stolen OAuth tokens to export Salesforce data. The tokens belonged to Salesloft Drift, a chat app tied to Salesforce (a hosted customer database). Google's threat analysts [reported](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift) that the attackers searched the data for "Amazon Web Services (AWS) access keys (AKIA), passwords, and Snowflake-related access tokens". Cloudflare [searched its stolen support tickets](https://blog.cloudflare.com/response-to-salesloft-drift-incident/) and found 104 API tokens. Cloudflare rotated all of them.

> **warn:** A scanner finds only what looks like a secret. Some secrets pass silently: a custom token with no prefix, a password of ordinary words, or a key split across two lines. If you issue tokens yourself, copy GitHub's design. A unique prefix and a checksum make your secrets findable by every scanner and cheap to validate.

**Quiz:** The toy scanner skipped `password = "changeme123"`. What does that result show?
A. Entropy thresholds trade false positives for false negatives: weak human passwords score low and scanners can miss them
B. The regular expression is wrong
C. changeme123 is not a secret
D. Shannon entropy only works on hexadecimal

*Answer:* A. Entropy thresholds trade false positives for false negatives: weak human passwords score low and scanners can miss them. The pattern matched, but the entropy filter rejected the value. Human-chosen passwords are not random. The entropy filter keeps scanners usable on large codebases. The price is that scanners miss exactly the weakest passwords.

**Quiz:** What does the 6-character CRC32 checksum at the end of a GitHub token let a scanner do?
A. Decrypt the token
B. Tell which repository the token belongs to
C. Prove the token is still valid
D. Reject random strings that merely look like tokens, without calling GitHub

*Answer:* D. Reject random strings that merely look like tokens, without calling GitHub. A checksum is not a secret and proves nothing about validity. But a random string has only about a 1 in 4 billion chance of matching a 32-bit checksum. So false positives nearly vanish offline. Validity still needs an API check.

## Lesson 4: Revocation at scale: CircleCI and rotating every secret at once

Finding a leaked secret is half the job. The other half is making the secret useless. The problem has two shapes:

- **One secret leaked**: a key in a commit. Revoke that key, replace it, check logs.
- **The store leaked**: an attacker breaches the system that holds thousands of secrets. You must assume that attackers stole every one. Now the questions are whether you even know what you had, and whether you can rotate each secret without an outage.

The second shape is where organisations discover they have no inventory: no list of the secrets they hold and what each one is for.

**Revocation by the provider.** GitHub runs a [secret scanning partner program](https://docs.github.com/en/code-security/secret-scanning/secret-scanning-partnership-program/secret-scanning-partner-program). When a partner's secret format appears in a public source, GitHub sends the secret to the provider's endpoint. GitHub recommends "considering any secrets that GitHub sends you messages about as public and compromised". Many providers revoke such tokens automatically.

GitHub also has an HTTP API endpoint to [revoke a list of credentials](https://docs.github.com/en/rest/credentials/revoke) that you found exposed, even ones you do not own. Each request takes up to 1,000 credentials, with a limit of 60 unauthenticated requests per hour. GitHub notifies the owners.

```
POST /credentials/revoke HTTP/1.1
Host: api.github.com
Accept: application/vnd.github+json

{"credentials": ["ghp_1234567890abcdef1234567890abcdef12345678",
                 "gho_1234567890abcdef1234567890abcdef12345678"]}

HTTP/1.1 202 Accepted
```
*The shape of the request, with the placeholder tokens from GitHub's documentation. 202 means GitHub accepted the request for processing. GitHub designed the endpoint for calls without authentication. GitHub documents that authenticated requests return 403.*

**Case: CircleCI, January 2023.** CircleCI is a hosted CI/CD service. It stored customers' environment variables, tokens and keys so pipelines could deploy. Its [incident report](https://circleci.com/blog/jan-4-2023-incident-report/) describes the attack.

On 16 December 2022, malware on an engineer's laptop stole a single sign-on session that had already passed 2FA (two-factor authentication). The attacker reached production. On 22 December the attacker exfiltrated (copied out) customer secrets.

The report says: "Though all the data exfiltrated was encrypted at rest, the third party extracted encryption keys from a running process." This lesson follows the clean-up.

CircleCI told every customer to rotate every secret stored on the platform. It also told customers to search their own systems for misuse from 16 December to the day their rotation finished. CircleCI rotated what it could itself.

**Animation: CircleCI: theft, then rotation at scale (days after 16 Dec 2022)**
1. Days 0 to 6: laptop compromised, reconnaissance on day 3 (19 December), exfiltration on day 6 (22 December). Nothing was rotated yet.
2. Day 13 (29 December) a customer reports suspicious GitHub OAuth activity. Day 15 CircleCI starts rotating every customer's GitHub OAuth token; GitHub API rate limits make it take until day 22.
3. Day 19 to 20: production access cut, hosts replaced, disclosure emails sent. Project API tokens revoked on day 20, personal API tokens on day 21, Bitbucket tokens rotated with Atlassian on day 21.
4. Days 22 to 27: AWS notifies customers whose AWS keys were in the stolen data. Everything else (cloud keys, SSH keys, API keys for other services) was each customer's job.

**Predict:** CircleCI encrypted customer secrets at rest. Why did that not protect them?

*Answer:* Encryption at rest protects disks, backups and database dumps from someone who has **only** the stored bytes. A running CI service must decrypt secrets to inject them into builds, so the keys are in its memory. The attacker had production access. In CircleCI's words, the attacker "extracted encryption keys from a running process".

The only secret a breached platform cannot leak is one that it never stored. That is why CircleCI's first recommendation afterwards was OIDC (OpenID Connect) tokens "to avoid storing long-lived credentials in CircleCI" (lesson 14).

**Inventory**, not rotation itself, made the customer side slow. CircleCI built tools in response. One was a script that lists every secret a customer has stored, "to create an actionable list for secrets rotation". Another was an `updated_at` field in its Contexts API, so customers "can verify the successful rotation". At publication, "fewer than 5 customers" had reported unauthorized access to third-party systems. But CircleCI noted it could not know whether anyone used stolen secrets elsewhere.

For every secret you hold, an inventory should answer five questions:

- Who owns it?
- Where is it used?
- What does it open?
- How do you rotate it?
- How do you check that the old one is dead?

The OWASP [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) calls this work preparing metadata so you can move the secret.

```
# One inventory record per secret (illustrative)
- name: prod/shop/db
  owner: team-checkout
  opens: Postgres prod, role shop_rw
  used_by: [checkout-api, nightly-report]
  stored_in: [aws-secrets-manager]          # and nowhere else
  rotate_with: secrets-manager rotation, alternating users
  prove_dead: login with the previous password must fail
  last_rotated: 2026-10-02
```
*With records like this, "rotate everything" becomes a loop over a list instead of a long search through old systems. The fields that matter most in a crisis are used_by (who breaks) and prove_dead (how you know you finished).*

> **tip:** Defender view.
> 
> Prevent: keep fewer long-lived secrets in third-party platforms (OIDC, lesson 14).
> 
> Detect: alert on any use of a credential after you revoked it. Such a use comes from either a missed consumer or an attacker.
> 
> Respond: rotate by inventory, then prove that the rotation worked. For each secret, the new version is in use and the old one fails. Search logs from the start of the exposure window, not from disclosure day.

**Quiz:** A breach report says attackers stole secrets on 22 December. You finish rotating on 9 January. Which window of your own logs do you search for misuse of those secrets?
A. Only 4 January, the disclosure date
B. From the earliest possible compromise (16 December here) until your rotation finished on 9 January
C. From 22 December onward
D. Only after 9 January

*Answer:* B. From the earliest possible compromise (16 December here) until your rotation finished on 9 January. Investigate the whole period in which a stolen copy could have worked. That period runs from the earliest date the vendor could not rule out until your rotation completed. CircleCI's own advice was 16 December through the date you rotated.

**Quiz:** After rotating 500 secrets in a hurry, what is the strongest evidence that each rotation worked?
A. Each secret's version metadata changed and the service refuses a test call with the old value
B. The rotation script exited with status 0
C. No alerts fired for a week
D. The new values are longer

*Answer:* A. Each secret's version metadata changed and the service refuses a test call with the old value. A script can succeed while it writes to the wrong place, and silence proves nothing. Proof is two checks per secret. First, the store holds a new version that consumers use. Second, the old credential no longer authenticates.

## Lesson 5: Vaults: one place to store, control and audit secrets

The fix in lesson 2 read the password from a file. The platform mounts that file at runtime from the secret store. That store is a **vault** (also called a secrets manager). A vault is a service that holds secrets. It hands each secret only to a caller that has proven who it is and whose policy allows the request. It writes every request to an audit log.

Every vault does four jobs:

1. **Authenticate** the caller (a person, or better a workload with a platform identity).
2. **Authorize** the request against a policy: which secrets, which operations.
3. **Deliver** the secret, and keep versions so you can roll forward and back.
4. **Audit** who read what, and when.

Cloud security and IAM introduced the cloud versions: AWS Secrets Manager and Azure Key Vault. This lesson looks inside a self-hosted vault, HashiCorp Vault. Its design shows the problems every vault must solve.

**Policies.** Everything in Vault is a path (`secret/shop/db`, `database/creds/shop`). A policy lists paths with **capabilities** (read, create, update, delete, list). Policies are "deny by default, so an empty policy grants no permission in the system". The caller logs in with an **auth method**, for example a Kubernetes service account token or a cloud identity (lesson 14). The caller then receives a short-lived Vault token that carries its policies.

```
# Policy for the checkout service: read one secret, nothing else
path "secret/shop/db" {
  capabilities = ["read"]
}
```
*Vault policy syntax (HCL, HashiCorp Configuration Language), as in Vault's policy documentation. A token with only this policy can read secret/shop/db. It cannot list, change or delete that secret, or touch any other path.*

**How a vault protects its own disk.** A vault's storage holds every secret, so the vault must encrypt the storage. The vault must also protect that encryption key. Vault's [seal documentation](https://developer.hashicorp.com/vault/docs/concepts/seal) describes three layers:

1. Keys in a **keyring** encrypt the data.
2. A **root key** encrypts the keyring.
3. An **unseal key** encrypts the root key.

Vault starts **sealed**: it can read its storage "but it cannot decrypt any of the data". **Unsealing** means getting the root key. By default, Vault never gives the unseal key to one person. Instead, Vault splits the unseal key into shares with Shamir's secret sharing (lesson 6). `vault operator init` defaults to 5 shares with a threshold of 3. Operators type in shares one by one until three arrive.

**Animation: Inside a Vault seal: three layers of keys**
1. Sealed: the storage is full of ciphertext and the root key is itself encrypted. Without the unseal key, Vault can only report its status or accept unseal shares.
2. Three of the five share holders submit their shares, in any order. Two would reveal nothing (lesson 6).
3. The rebuilt unseal key decrypts the root key, which decrypts the keyring, which decrypts the data. The root key now lives only in Vault's memory.
4. Auto unseal replaces the shares with a trusted service: at startup Vault asks a cloud KMS or an HSM to decrypt the root key. Restarts no longer need people, but the KMS key is now what everything rests on.
5. On a detected intrusion, one operator with root privileges can call the seal API: Vault deletes the root key from memory and every secret becomes unreadable until a new unseal.

**Auditing without leaking.** An audit log that records every secret the vault hands out would become the most valuable file in the company. By default, Vault's [audit devices](https://developer.hashicorp.com/vault/docs/audit) write only "a keyed hash (HMAC-SHA256) of most string values". This hash is the HMAC from the cryptography course. Vault holds the key, so an attacker with the log cannot test guesses. An investigator can ask Vault for the HMAC of a known value and search the logs for that HMAC.

Every cloud secrets manager uses the same three ideas, and the provider runs them. The provider's KMS (key management service) protects the storage. IAM policies decide access. The cloud audit log (CloudTrail on AWS) records each `GetSecretValue`.

> **warn:** A vault concentrates risk. CircleCI was, in effect, a vault for its customers' deploy secrets. Five controls make the concentration worth it:
> 
> - narrow policies per workload
> - short-lived tokens
> - audit logs sent to another system
> - the ability to seal fast
> - a root of trust in a KMS or HSM (hardware security module)

> **tip:** Defender view. Detect: alert on these events:
> 
> - a token reads many paths it never read before
> - reads come from new source addresses
> - a policy changes
> - someone disables an audit device
> 
> Respond: revoke the token and its leases (lesson 7). If you think an attacker may have compromised the vault itself, seal it. Then plan a full rotation of every secret it held.

**Quiz:** A Vault cluster with the default Shamir seal reboots at 03:00 after a power cut. What happens to applications that read secrets from it?
A. Nothing: Vault unseals itself from its disk
B. They keep working from Vault's cache
C. Vault falls back to plaintext mode
D. Their reads fail until three share holders submit their shares

*Answer:* D. Their reads fail until three share holders submit their shares. A Shamir-sealed Vault forgets its root key on restart and waits for a quorum of humans. That wait is the security property, and it is also the availability cost. So many deployments use auto unseal with a KMS or HSM.

**Quiz:** Why does Vault write an HMAC of secret values to its audit log rather than the values or their plain SHA-256 hash?
A. HMAC output is shorter
B. SHA-256 is broken
C. Plain values would leak secrets, and attackers can brute-force an unkeyed hash of a guessable secret; HMAC needs Vault's key
D. Administrators can decrypt HMAC output

*Answer:* C. Plain values would leak secrets, and attackers can brute-force an unkeyed hash of a guessable secret; HMAC needs Vault's key. Logs travel to many systems. An attacker can crack an unkeyed hash of a low-entropy password by hashing guesses. With HMAC, the attacker would also need the key. HMAC is not encryption, so nobody decrypts it. Investigators compute the HMAC of a known value and compare.

## Lesson 6: Splitting a key between people: Shamir's secret sharing

Someone has to protect the key that protects everything else. Adi Shamir (the S in RSA, then at MIT) described this dilemma in a 1979 paper, [How to Share a Secret](https://web.mit.edu/6.857/OldStuff/Fall03/ref/Shamir-HowToShareASecret.pdf): "in order to protect the encryption key we need a different method (further encryptions change the problem rather than solve it)". One copy in one place is unreliable. Many copies multiply the chance of a breach.

Shamir's answer is a **(k, n) threshold scheme**. The scheme splits a secret D into n pieces. Any k of the pieces rebuild D. With k minus 1 pieces, D stays "completely undetermined (in the sense that all its possible values are equally likely)".

**The idea with tiny numbers.** Two points fix a straight line. Three points fix a parabola. In general, k points fix exactly one polynomial of degree k minus 1.

Suppose we split the secret 7 into 5 shares, with threshold 3. First, choose a random parabola whose value at x = 0 is the secret: $q(x) = 7 + 4x + 2x^2$. Work modulo the prime 31, so that no number grows large or leaks hints about size. Then hand out the points at x = 1 to 5: (1, 13), (2, 23), (3, 6), (4, 24), (5, 15). Each holder gets one point.

**Animation: Five shares of the secret 7 (threshold 3, modulo 31)**
1. Each holder gets one point on q(x) = 7 + 4x + 2x^2 mod 31. For example q(3) = 7 + 12 + 18 = 37, which is 6 mod 31.
2. Holders 1, 3 and 5 meet. Their three points fix one parabola; evaluating it at x = 0 gives 7.
3. Any other three work too: holders 2, 3 and 4 also rebuild 7. Losing two shares costs nothing.
4. Only holders 1 and 2? For every candidate secret there is exactly one parabola through (0, D), (1, 13) and (2, 23): D = 0, 7 and 20 all fit. Two shares say nothing.

**The precise rule.** To split D, follow these steps:

1. Pick a prime p larger than any possible secret.
2. Pick random coefficients $a_1, \dots, a_{k-1}$ below p.
3. Set $a_0 = D$.
4. Give holder i the value $q(i)$.

To rebuild D from any k shares $(x_j, y_j)$, use **Lagrange interpolation**: a formula for the unique polynomial through given points. Evaluate it at x = 0 to get:

$$
D = q(0) = \sum_{j=1}^{k} y_j \prod_{m \ne j} \frac{x_m}{x_m - x_j} \pmod p
$$
*Each term weights one share by a factor. The factor depends only on which holders came. Division here means multiplication by a modular inverse. The inverse exists because p is prime.*

```
import secrets

P = 2**127 - 1          # a prime; all arithmetic is modulo P

def split(secret, k, n):
    # random polynomial of degree k-1 whose constant term is the secret
    coeffs = [secret] + [secrets.randbelow(P) for _ in range(k - 1)]
    def q(x):
        return sum(c * pow(x, i, P) for i, c in enumerate(coeffs)) % P
    return [(x, q(x)) for x in range(1, n + 1)]

def combine(shares):
    # Lagrange interpolation evaluated at x = 0
    total = 0
    for j, (xj, yj) in enumerate(shares):
        num, den = 1, 1
        for m, (xm, _) in enumerate(shares):
            if m != j:
                num = num * (-xm) % P
                den = den * (xj - xm) % P
        total = (total + yj * num * pow(den, -1, P)) % P
    return total

key = secrets.randbits(120)
shares = split(key, k=3, n=5)
print("any 3 of 5 recover it:", combine(shares[:3]) == key,
      combine([shares[0], shares[2], shares[4]]) == key)
print("2 shares give the key:", combine(shares[:2]) == key)

# Output:
# any 3 of 5 recover it: True True
# 2 shares give the key: False
```
*A teaching implementation (Python 3; real output). The coefficients come from the secrets module, the OS CSPRNG (cryptographically secure random number generator), as the cryptography course requires. The numerator uses -x_m and the denominator x_j - x_m: the same ratio as the formula above.*

**Why the scheme is used for keys.** Shamir pointed out a useful choice: n = 2k - 1. With this choice, you can lose k - 1 shares and still recover the secret. An attacker who steals k - 1 shares learns nothing. So you get robustness and secrecy at once. Vault's unseal key (lesson 5) and the recovery shares of the DNS root key ceremony (lesson 11) both use this idea.

> **warn:** Shamir's scheme protects a key at rest and forces a quorum (the minimum number of holders) to be present. It is not threshold signing. When the holders combine the shares, the whole key exists, at that moment, in one machine's memory. So combine the shares inside the device that will use the key: an HSM (hardware security module, lesson 10) or Vault's own process. Use a vetted library, not code like the teaching version above.

**Quiz:** A key is split 3-of-5. Two share holders collude. What can they learn about the key?
A. Two thirds of its bits
B. Nothing: every possible key is equally consistent with two shares
C. The key, if they also know the prime
D. Whether the key is even or odd

*Answer:* B. Nothing: every possible key is equally consistent with two shares. With k - 1 points, each candidate secret fits exactly one polynomial. So all values stay equally likely. The prime and the scheme are public, by Kerckhoffs's principle (a system must stay secure even when everything except the key is public). The security is in the random coefficients.

**Quiz:** A key has a 3-of-5 split. How many shares can you lose or destroy before you can no longer recover the key?
A. You can lose any 2; the loss of a third makes it unrecoverable
B. None
C. 4
D. It is always recoverable from one share and the prime

*Answer:* A. You can lose any 2; the loss of a third makes it unrecoverable. Recovery needs any 3 of the 5 shares, so you can lose up to 2. The choice of k and n is a trade-off. A lower k and a higher n give better availability. A higher k increases the number of people an attacker must compromise.

## Lesson 7: Dynamic secrets and leases: credentials that expire on their own

Picture a database password that 40 instances of a web app share. Someone rotates it once a year, if they remember. A leak exposes all 40 instances at once. Logs cannot tell which instance used the password. A rotation risks breaking all of them.

A **dynamic secret** reverses this situation. The secrets manager creates the credential at the moment a consumer asks for it. The credential is unique to that consumer, and it deletes itself when its time is up. Vault's [database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases) "generates database credentials dynamically based on configured roles". As a result, "services that need to access a database no longer need to hardcode credentials".

Every dynamic secret comes with a **lease**. Vault's [lease documentation](https://developer.hashicorp.com/vault/docs/concepts/lease) defines a lease as "metadata containing information such as a time duration, renewability, and more". The duration is a **TTL** (time to live). When the lease expires, Vault revokes the credential. For a database, revocation means that Vault drops the user it created.

Vault's documentation gives its example database role a TTL of 1 hour and a maximum TTL of 24 hours. Those are example values, not defaults. A role that sets neither value inherits the mount or system default. That default is 768 hours (32 days) unless someone changes it. So always set both values.

Two details matter in practice:

- **Renewal** asks for an increment measured "from the current time". Vault does not add the increment to the end of the lease. A renewal can never pass the maximum TTL.
- **Prefix revocation**: each lease id starts with the path it came from. So `vault lease revoke -prefix aws/` revokes every credential that one engine issued. The docs call this feature "very useful if there is an intrusion within a specific system".

**Animation: One dynamic database credential, from request to deletion**
1. The app logs in to Vault with its platform identity (lesson 14) and receives a short-lived Vault token.
2. The app reads database/creds/shop. Vault connects with its own privileged account and creates a brand-new database user.
3. The app gets a username, a password and a lease id, and connects as that unique user. Database logs now name exactly which instance ran each query.
4. Before the hour ends, the app renews the lease. The same username and password keep working.
5. When the app stops renewing, or the 24-hour maximum arrives, Vault revokes the lease and drops the user. A copy stolen from logs or memory dies with it.

```
$ vault read database/creds/my-role
Key                Value
---                -----
lease_id           database/creds/my-role/2f6a614c-4aa2-7b19-24b9-ad944a8d4de6
lease_duration     1h
lease_renewable    true
password           FSREZ1S0kFsZtLat-y94
username           v-vaultuser-e2978cd0-ugp7iqI2hdlff5hfjylJ-1602537260
```
*Example output from the documentation of Vault's database secrets engine. The username shows where it came from. During an investigation, that origin is exactly what you want to see in database logs.*

**Animation: Leases in miniature: issue, renew, expire (toy model)**
1. A toy lease table in minutes. Each issue creates a unique user and a lease that expires TTL minutes later, never past born + MAX_TTL.
2. Issued at t = 0, renewed at t = 50: the new expiry is 50 + 60 = 110, counted from now, not 60 + 60.
3. At t = 100 the credential still works. At t = 110 the sweep drops the user.
4. A second credential born at t = 110 is renewed every 50 minutes. Renewals stop helping at born + MAX_TTL = 350: whoever holds it, it dies then.

**Static roles** are the middle ground for databases that cannot accept new users at request time. Vault manages one existing database user. Vault "automatically rotates passwords for the associated database user based on a configurable period of time or rotation schedule".

**The costs.** Vault is now on the request path. If Vault is down, it cannot issue new credentials. The database must let Vault create and drop users. Connection pools must handle credentials that change. Teams usually start with static rotation for legacy systems and with dynamic credentials for new ones.

> **tip:** Defender view.
> 
> - Detect: database users named after their Vault role (v-shop-...) make attribution easy. A dynamic user that connects from a host that never requested it means a stolen credential.
> - Respond: revoke that lease. During an intrusion, revoke the whole engine with -prefix.
> - Prevent: keep TTLs as short as the app tolerates.

**Quiz:** An attacker copies a dynamic credential from an app's debug log. The app keeps renewing the lease every 50 minutes (TTL 1 h, max TTL 24 h). How long can the attacker use the copy?
A. At most 1 hour
B. Forever, because renewal resets the maximum
C. Not at all, because dynamic credentials are bound to the app's IP address
D. Until the lease reaches its 24-hour maximum or someone revokes it, because the app's renewals keep the same credential alive

*Answer:* D. Until the lease reaches its 24-hour maximum or someone revokes it, because the app's renewals keep the same credential alive. Renewal extends the same username and password, so the attacker benefits from each renewal. The max TTL is the hard stop. Dynamic database credentials are not bound to a network address unless the database itself enforces that. So revoke the lease as soon as you see misuse.

**Quiz:** A lease starts at 10:00 with a 60-minute TTL. At 10:20, the app renews it with an increment of 60 minutes. When does the lease now expire? The max TTL is far away.
A. 11:00
B. 11:20
C. 12:00
D. 12:20

*Answer:* B. 11:20. Vault measures the increment from the time of renewal: 10:20 + 60 minutes = 11:20. This design lets a client shorten a lease that it no longer needs.

## Lesson 8: Key hierarchies in KMS: envelope encryption and rotating the KEK

The Cloud security and IAM course showed envelope encryption in one call. KMS returns a fresh **data key** in two forms: in plaintext and wrapped (encrypted under another key). You encrypt locally and store the wrapped copy beside the data. This lesson asks the next questions: why use layers at all, how many layers, and what does "rotating the key" change in practice?

AWS's [KMS overview](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) states the problem: "If you encrypt your key, you need to protect its encryption key. Eventually, you must protect the highest level encryption key (known as a root key)". KMS keeps those top keys inside "FIPS 140-3 Security Level 3 validated hardware security modules", where "They never leave AWS KMS unencrypted". Lesson 10 covers HSMs.

Google's [envelope encryption guide](https://cloud.google.com/kms/docs/envelope-encryption) names the two layers that you manage:

- A **DEK** (data encryption key) encrypts the data. Generate DEKs locally: "Generate a new DEK every time you write the data. This means you don't need to rotate the DEKs". Never use one DEK for the data of two users. Use AES-256 in GCM mode.
- A **KEK** (key encryption key) wraps DEKs. Store KEKs centrally in the KMS, and "Rotate keys regularly, and also after a suspected incident".

The hierarchy splits the work. The DEKs are big in number and local, and they never need a central round trip after creation. The KEKs are few and central, and they never touch bulk data.

Kubernetes uses the same pattern for its own secrets. Its [KMS v2 provider](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/) derives a single-use DEK for every write. It derives each DEK from a seed that is "rotated whenever the KEK is rotated".

**Animation: A key hierarchy: rotate the top without touching the bottom**
1. Writing: each object gets its own DEK; the DEK is wrapped by KEK version 1 inside KMS, whose material is protected by HSM root keys. Only the small wrapped DEK sits beside each object.
2. Rotation: KMS adds new key material, version 2, under the same key id. New writes use v2. Version 1 is kept so every existing wrapped DEK still decrypts; nothing else changes.
3. Re-wrap (optional): unwrap each DEK with v1 and wrap it again with v2. Only the small wrapped keys (60 bytes each in the toy below) are rewritten; the megabytes of data are never decrypted.
4. Rotation is not revocation. Anyone still allowed to call Decrypt can unwrap old or new DEKs. If a principal is compromised, remove its permission; if a DEK leaked, re-encrypt that object under a new DEK.

**What KMS rotation does in practice.** AWS's [rotation guide](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) explains the details. With automatic rotation on, KMS "generates new cryptographic material for the KMS key every year" by default (365 days). You can also set a custom period, or rotate on demand. Afterwards, the KMS key "is the same logical resource". To decrypt, KMS "automatically chooses the correct key material".

Rotation also has a limit. In AWS's words, rotation "does not rotate the data keys that the KMS key generated or re-encrypt any data protected by the KMS key. Key rotation will not mitigate the effect of a compromised data key."

The toy below makes the same moves with real AES-GCM, so you can see the byte counts.

```
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

# Toy KMS: versioned key-encryption keys that never leave this dict
kek_versions = {1: AESGCM.generate_key(bit_length=256)}
current = 1

def wrap(dek):                       # like GenerateDataKey / Encrypt
    n = os.urandom(12)
    return current, n + AESGCM(kek_versions[current]).encrypt(n, dek, None)

def unwrap(version, blob):           # like Decrypt: picks the right version
    return AESGCM(kek_versions[version]).decrypt(blob[:12], blob[12:], None)

def encrypt_file(data):
    dek = AESGCM.generate_key(bit_length=256)    # new DEK per object
    n = os.urandom(12)
    body = n + AESGCM(dek).encrypt(n, data, None)
    return {"wrapped_dek": wrap(dek), "body": body}

files = [encrypt_file(os.urandom(1_000_000)) for _ in range(3)]

kek_versions[2] = AESGCM.generate_key(bit_length=256)   # rotate the KEK
current = 2
print("old files still readable:",
      all(len(unwrap(*f["wrapped_dek"])) == 32 for f in files))

for f in files:                      # re-wrap: only the small wrapped DEKs
    f["wrapped_dek"] = wrap(unwrap(*f["wrapped_dek"]))
print("bytes re-encrypted:", sum(len(f["wrapped_dek"][1]) for f in files))
print("bytes of data left alone:", sum(len(f["body"]) for f in files))
print("versions in use:", {f["wrapped_dek"][0] for f in files})

# Output:
# old files still readable: True
# bytes re-encrypted: 180
# bytes of data left alone: 3000084
# versions in use: {2}
```
*Real output (Python cryptography library). Each wrapped DEK is 12 bytes of nonce + 32 bytes of key + 16 bytes of GCM tag = 60 bytes. Three wrapped DEKs are 180 bytes. Each body is 12 + 1,000,000 + 16 bytes.*

**Predict:** Your team rotated a KEK last week. Today an attacker copies an object and its wrapped DEK. The attacker stole an application's credentials, which include `kms:Decrypt` on that key. Can they read the object?

*Answer:* Yes. Rotation adds new key material but keeps the old material for decryption. Also, the attacker does not decrypt by themselves. They are **asking KMS**, with credentials that KMS trusts. KMS picks the right version and returns the DEK.

Permission stops this attack, not rotation. Remove or narrow the `kms:Decrypt` permission of the compromised principal. Watch CloudTrail to see who called it (next lesson). Rotation limits how much ciphertext depends on one piece of key material. Rotation does not change who may use the key.

> **key:** Two different jobs share the word "rotation". Rotation of a KEK limits the amount of data under one key version. It also lets you retire old versions eventually. Revocation of access (permissions, sessions, leases) is what stops a thief. Plan both.

**Quiz:** How often should you rotate a DEK, according to Google's DEK guidance?
A. Every 90 days
B. Whenever the KEK rotates
C. Never in place: generate a new DEK every time you write the data, so each DEK protects one write
D. Only after a breach

*Answer:* C. Never in place: generate a new DEK every time you write the data, so each DEK protects one write. A fresh DEK for each write means that no long-lived DEK exists to rotate. KEK rotation does not touch DEKs at all unless you re-wrap them. Re-wrapping changes the wrapping, not the DEK itself.

**Quiz:** Why is it cheap to re-wrap 1,000 objects after a KEK rotation?
A. Only each object's small wrapped DEK is decrypted and re-encrypted; the object data stays as it is
B. KMS caches the plaintext data
C. AES-GCM ciphertext can be re-keyed without decryption
D. Re-wrapping happens on the client GPU

*Answer:* A. Only each object's small wrapped DEK is decrypted and re-encrypted; the object data stays as it is. Envelope encryption puts a layer between the data and the KEK. A change of KEK version means a rewrite of a few dozen bytes per object. That low cost is why hierarchies exist.

## Lesson 9: Binding and auditing every decrypt: encryption context and transit

A KMS changes the question "who can read this data?" into "who can call Decrypt on this key?". It also logs every call. Two refinements make that control much sharper. The first binds each ciphertext to what it is. The second centralises encryption, so applications never hold keys at all.

**Encryption context.** AWS KMS lets you attach an [encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html) to an encrypt call: "an optional set of non-secret key-value pairs". KMS uses the context as **AAD** (additional authenticated data: the part of an AEAD input that is authenticated but not encrypted, from the cryptography course). So "the same encryption context is required to decrypt the data".

The context "appears in plaintext in AWS CloudTrail Logs". Key policies can require it with the `kms:EncryptionContext:` condition keys.

Tiny example: a multi-tenant app stores the wrapped DEK of each tenant in its own database row. Mallory is a tenant who has found a bug that lets them edit their own row. Mallory copies Alice's wrapped DEK and Alice's encrypted record into that row. Without context, the app asks KMS to unwrap the DEK and happily decrypts Alice's data for Mallory.

Now bind `{"tenant": "alice"}` at encryption time. The app's request for Mallory's row carries `{"tenant": "mallory"}`, so decryption fails.

```
import json, os
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

kek = AESGCM.generate_key(bit_length=256)

def aad(context):                     # canonical bytes of the context
    return json.dumps(context, sort_keys=True).encode()

def encrypt(plaintext, context):
    n = os.urandom(12)
    return n + AESGCM(kek).encrypt(n, plaintext, aad(context))

def decrypt(blob, context):
    return AESGCM(kek).decrypt(blob[:12], blob[12:], aad(context))

alice_dek = encrypt(b"alice's data key", {"tenant": "alice"})

print(decrypt(alice_dek, {"tenant": "alice"}))
try:
    # Mallory copies Alice's wrapped key into their own row
    decrypt(alice_dek, {"tenant": "mallory"})
except InvalidTag:
    print("wrong context: InvalidTag")

# Output:
# b"alice's data key"
# wrong context: InvalidTag
```
*Real output. The context is not secret and is not encrypted; it is authenticated. The GCM tag covers the context, so a different context makes the tag check fail. Sorted keys make the bytes canonical, so the same context always produces the same AAD.*

**Animation: Every decrypt is a logged, policy-checked request**
1. The app asks KMS to decrypt Alice's wrapped DEK, naming the context it expects. IAM and the key policy are checked first.
2. Context matches the one bound at encryption: KMS returns the DEK, and CloudTrail records who asked, from where, for which key and with which context.
3. The swapped row: same blob, context tenant=mallory. The authentication check fails and KMS returns InvalidCiphertextException instead of a key. The failure is logged too.
4. Someone schedules the key for deletion. That is a logged management call too, and one worth alerting on immediately.

```
{
  "eventSource": "kms.amazonaws.com",
  "eventName": "Decrypt",
  "userIdentity": { "type": "IAMUser", "userName": "Alice",
                    "accessKeyId": "EXAMPLE_KEY_ID" },
  "sourceIPAddress": "192.0.2.0",
  "requestParameters": {
    "keyId": "arn:aws:kms:us-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
    "encryptionContext": { "Department": "Engineering", "Project": "Alpha" }
  },
  "eventTime": "2025-05-20T20:45:00Z"
}
```
*Fields from the example Decrypt record in AWS's documentation, trimmed. The defender reads who (userIdentity), from where (sourceIPAddress), which key (keyId), which data (encryptionContext) and when (eventTime). No plaintext appears, only the request about it.*

**Encryption as a service.** Vault's [transit engine](https://developer.hashicorp.com/vault/docs/secrets/transit) goes one step further: the application never sees a key. The application sends plaintext and gets back ciphertext like `vault:v1:8SDd3WHD...`. In Vault's words, "Vault doesn't store the data sent to the secrets engine".

The `v1` names the key version. After `transit/keys/my-key/rotate`, new writes use v2, but old ciphertext still decrypts. A `rewrap` call upgrades stored ciphertext and does not expose plaintext to the caller. You can also set `min_decryption_version` to archive old versions. Then old ciphertext that someone finds "can not be decrypted by most users".

**Deleting a key deletes the data.** AWS calls KMS key deletion "destructive and potentially dangerous". Afterwards, "you can no longer decrypt the data that was encrypted under that KMS key". AWS enforces a waiting period of 7 to 30 days (default 30), and you can cancel the deletion during that period.

Used on purpose, the destruction of the only key is a way to make data unrecoverable everywhere at once, including in backups. Used by an intruder, the same action is sabotage.

> **tip:** Defender view.
> 
> Detect these signals:
> 
> - a principal that decrypts far more than its baseline
> - a new principal or source address that calls Decrypt
> - Decrypt calls with unfamiliar encryption context
> - bursts of Decrypt errors
> - any DisableKey, ScheduleKeyDeletion or key policy change
> 
> Respond: cancel the deletion inside the waiting period, narrow the key policy, and revoke the caller's sessions.

**Quiz:** What does the encryption context `{"tenant": "alice"}` protect against?
A. Someone reading the context from the logs
B. Brute-forcing the KMS key
C. Replay of network traffic to KMS
D. A ciphertext or wrapped key being moved to another record and decrypted in the wrong place

*Answer:* D. A ciphertext or wrapped key being moved to another record and decrypted in the wrong place. KMS binds the context to the ciphertext as authenticated data. So decryption under a different context fails. The context is deliberately not secret (it appears in plaintext in CloudTrail logs). It does nothing about key strength or network replay.

**Quiz:** A Vault transit key is at version 4, with `min_decryption_version` set to 3. An attacker finds an old backup with `vault:v1:...` ciphertext. They also have a token allowed to call decrypt on that key. What happens?
A. Vault refuses: version 1 is below the minimum decryption version
B. Vault decrypts it with version 1
C. Vault re-wraps it to version 4 and returns plaintext
D. The ciphertext decrypts locally without Vault

*Answer:* A. Vault refuses: version 1 is below the minimum decryption version. Vault archives versions below min_decryption_version and does not use them for decryption. That is the point: forgotten old ciphertext becomes unreadable to ordinary callers. Administrators can lower the minimum in an emergency.

## Lesson 10: HSMs and PKCS#11: keys that never leave the hardware

Every layer so far ends at "the KMS protects the top key". Inside the KMS, an **HSM** (hardware security module) does that job. An HSM is a hardened device that generates keys, stores them and performs operations with them inside its own boundary. You send data in and get a signature or ciphertext out. The HSM never hands out a key marked as non-extractable in usable form.

The standard for measuring HSMs is **FIPS 140-3** (FIPS: Federal Information Processing Standard). FIPS 140-3 is NIST's [Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final), published in March 2019. It supersedes FIPS 140-2. It defines "four increasing, qualitative levels of security". The levels cover areas such as module interfaces, roles and authentication, physical security and management of sensitive parameters.

AWS states that "FIPS 140-3 Security Level 3 validated" HSMs protect its KMS keys. The DNS root key (next lesson) requires level 3 or higher.

**Choices in the cloud.** Google Cloud KMS's [protection levels](https://cloud.google.com/kms/docs/protection-levels) serve as the map:

- **Software**: operations run in software, with a module that has FIPS 140-3 Level 1 validated primitives. This level is the cheapest.
- **HSM**: Google stores the keys in Google-owned multi-tenant HSMs. You use them through the same API.
- **Single-tenant HSM**: HSMs dedicated to one customer.
- **External**: your own external key manager generates and stores the keys. Cloud KMS reaches the key manager over the internet or a private network. Cloud KMS stores only a path to the key and some additional material.

AWS has the same range. KMS puts HSMs behind an API. CloudHSM gives you HSMs that your code calls directly through standard interfaces. AWS's CloudHSM library implements PKCS#11 version 2.40.

**PKCS#11.** PKCS stands for Public-Key Cryptography Standards. Number 11 is now a standard of OASIS, a standards consortium (version 3.2, June 2026). Its full title is Cryptographic Token Interface. It specifies an API called **Cryptoki** "for devices that hold cryptographic information and perform cryptographic functions".

Cryptoki "isolates an application from the details of the cryptographic device". So the same code drives a USB token, a network HSM or a software stand-in.

Cryptoki uses this vocabulary:

- **Slot**: "A logical reader that potentially contains a token".
- **Token**: "The logical view of a cryptographic device".
- **Session**: "A logical connection between an application and a token". A user logs in to a session with a PIN. A separate SO (Security Officer) role administers the token.
- **Object**: data, a certificate or a key, described by attributes. `CKA_SENSITIVE` and `CKA_EXTRACTABLE` decide whether anyone can ever read out the key value. The value "cannot be revealed" if the key is sensitive or not extractable. You can switch `CKA_SENSITIVE` from false to true, but never back.

**Animation: Using a key you are never allowed to see (PKCS#11)**
1. The application loads the vendor's PKCS#11 library, opens a session on a token and logs in with the user PIN.
2. It asks the token to generate an AES key marked sensitive and non-extractable. The key is born inside the device; the app receives only a handle.
3. Encryption: plaintext goes in, ciphertext comes out. The key never crosses the boundary.
4. Asking for the key's value is refused with an attribute-sensitive error. An attacker who owns this server can still ask the HSM to encrypt or decrypt, but cannot take the key away.

```
import pkcs11
from pkcs11 import Attribute, KeyType, Mechanism, MechanismFlag, GCMParams

lib = pkcs11.lib("/opt/homebrew/lib/softhsm/libsofthsm2.so")
token = lib.get_token(token_label="demo")  # created with softhsm2-util --init-token

with token.open(user_pin="1234", rw=True) as session:
    # The token generates the key inside itself
    key = session.generate_key(
        KeyType.AES, 256, label="orders-kek", store=True,
        capabilities=MechanismFlag.ENCRYPT | MechanismFlag.DECRYPT,
        template={Attribute.SENSITIVE: True, Attribute.EXTRACTABLE: False})
    print("sensitive:", key[Attribute.SENSITIVE])
    print("extractable:", key[Attribute.EXTRACTABLE])

    # Use the key: plaintext goes in, ciphertext comes out
    gcm = GCMParams(nonce=session.generate_random(96))
    ct = key.encrypt(b"card ending 4242", mechanism=Mechanism.AES_GCM,
                     mechanism_param=gcm)
    print("ciphertext bytes:", len(ct))
    print("round trip:", key.decrypt(ct, mechanism=Mechanism.AES_GCM,
                                     mechanism_param=gcm))

    # Ask for the key bytes themselves
    try:
        key[Attribute.VALUE]
    except pkcs11.exceptions.PKCS11Error as e:
        print("read key value:", type(e).__name__)

# Output:
# sensitive: True
# extractable: False
# ciphertext bytes: 32
# round trip: b'card ending 4242'
# read key value: AttributeSensitive
```
*Real run against SoftHSM v2 (an open-source software token with a PKCS#11 interface, born in the OpenDNSSEC project) through the python-pkcs11 library. 32 bytes = 16 of plaintext + a 16-byte GCM tag. A software token has no tamper protection. The API and the refusal match real hardware.*

**What an HSM does not do.** An HSM stops key **theft**, not key **misuse**. Whoever holds a logged-in session (the PIN, or the application server itself) can ask for as many signatures or decryptions as they like. An intruder on a code-signing server cannot copy the signing key. But the intruder can sign malware while they are there. So the controls around an HSM matter as much as the box:

- one key per application and purpose
- the fewest possible callers
- rate limits
- a log of every operation

The Cyber Safety Review Board (lesson 13) lists "storage of keys in segmented and isolated key systems (e.g., hardware security modules [HSMs] or similar)" among the best practices of cloud providers. The reason is simple. A key in ordinary process memory can reach any place that the memory goes, such as crash dumps, core files and swap.

> **warn:** Post-quantum migration is about long-lived public-key pairs in HSMs. NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable RSA, finite-field Diffie-Hellman and elliptic-curve algorithms after 2030. It disallows them after 2035. AWS KMS already lists key specs for ML-DSA (Module-Lattice-Based Digital Signature Algorithm, FIPS 204) and ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism, FIPS 203). List the signing and wrapping keys that must outlive 2030.

> **tip:** Defender view.
> 
> - Prevent: generate keys inside the HSM as non-extractable. Give the SO and user roles to different people.
> - Detect: alert on operation volume or callers outside baseline, on failed logins to the token, and on any attempt to export or wrap a key.
> - Respond: if the host was compromised, assume that the attacker signed or decrypted everything the host could during the window. Then rotate to a new key.

**Quiz:** An attacker gets root on a server. The server's TLS private key is a non-extractable key in an HSM. Which statement is true?
A. The attacker can copy the private key file and use it from elsewhere
B. The HSM detects the intrusion and erases the key
C. The attacker can make the HSM sign handshakes while they control the server, but cannot take the key with them
D. The attacker can read the key with C_GetAttributeValue as root

*Answer:* C. The attacker can make the HSM sign handshakes while they control the server, but cannot take the key with them. Nobody can read out a non-extractable key, not even a privileged caller. So access ends when the attacker loses the server. Until then, the attacker can use the HSM as an oracle. HSMs do not see host compromise; tamper responses protect the device itself.

**Quiz:** In PKCS#11, a key object has `CKA_SENSITIVE` set to true. An administrator wants to set it back to false, to back up the key in plaintext. What does the standard allow?
A. Any SO can change it back
B. It can be changed only during a key ceremony
C. It cannot be changed from true to false
D. Only on removable tokens

*Answer:* C. It cannot be changed from true to false. The specification says the attribute can change from false to true but not the other way. CKA_ALWAYS_SENSITIVE records whether the attribute was ever false. Backups of such keys use wrapping by another key, never plaintext export.

## Lesson 11: Key ceremonies: the DNS root key and multi-person control

Some keys are so valuable that no single person may ever use them alone. For these keys, the world also needs evidence of how people handled them. So organisations hold a **key ceremony**. A key ceremony is a scripted, witnessed and recorded procedure to generate, use or retire a key. Several people take part. Each person holds only part of what the procedure needs.

The most public example signs the root of the Domain Name System. **DNSSEC** (Domain Name System Security Extensions) is a set of specifications from the IETF (Internet Engineering Task Force). The specifications are "for adding origin authentication and data integrity" to DNS. At the top sits the root zone **KSK** (key signing key). The KSK does not sign DNS records directly. Instead, the KSK signs a set of **ZSKs** (zone signing keys), and the ZSKs sign the records.

PTI (Public Technical Identifiers) operates the KSK. PTI is an affiliate of ICANN (the Internet Corporation for Assigned Names and Numbers). PTI provides the IANA (Internet Assigned Numbers Authority) functions, which "coordinate the Internet's globally unique identifiers".

IANA's [ceremonies page](https://www.iana.org/dnssec/ceremonies) says that ceremonies "are usually conducted four times a year". In a typical ceremony, "the KSK is used to sign a set of operational ZSKs that will be used for a three month period".

Members of the DNS community serve as **TCRs** (Trusted Community Representatives). TCRs have two roles: Crypto Officers and Recovery Key Share Holders. People affiliated with PTI, ICANN or Verisign may not serve as TCRs. Verisign is the company that maintains the root zone file.

The ceremony list reads like the whole life of a key: "Generate KSK-2017", "Delete KSK-2010; Destroy HSMs 1&2", "Generate KSK-2024", "Generate KSK-2027", "Zeroize HSMs" (erase all key material in them).

The [DNSSEC Practice Statement](https://www.iana.org/dnssec/procedures/ksk-operator/ksk-dps-20261007.html) for the root KSK lists the controls:

- HSMs "shall meet either FIPS 140-2 or FIPS 140-3, at level 3 or higher".
- Activating an HSM "requires three out of seven Crypto Officers". They retrieve activation material from safe deposit boxes. Three of seven Crypto Officers must be present to open any of those boxes.
- Rebuilding the storage master key "requires five out of seven Recovery Key Share Holders". The storage master key protects the application keys. This rule is a threshold scheme like lesson 6, for disaster recovery.
- The HSMs stay in "tamper-evident bags, locked safes, cabinets, or containers".
- The secure areas use dual access control with two-factor authentication.
- Physical access "is automatically logged and video recorded".
- Reviewers check the audit logs. They also check that nobody tampered with the logs.

**Animation: Root KSK ceremony: no single person can use the key**
1. At rest: the KSK lives only inside HSMs in a safe, in a tamper-evident bag. Activation material sits in safe deposit boxes that open only with three of seven Crypto Officers present.
2. Ceremony day: three of seven Crypto Officers retrieve activation credentials, watched by witnesses, in rooms where physical access is logged and video recorded.
3. The activated HSM signs the next quarter's ZSK set. The signed keys leave the room; the KSK never does.
4. Disaster recovery is a different quorum: five of seven Recovery Key Share Holders can rebuild the storage master key. Different people, different threshold, so no small group can both activate and recover.

**The same controls at a smaller scale.** Most organisations will never run a ceremony for the internet. But the same parts protect a company's root certificate authority, a code-signing key or the unseal shares of its vault:

- keys generated inside an HSM
- an M-of-N quorum (any M of N people) to activate
- separate people for use and for recovery
- a written script, followed step by step
- independent witnesses
- a signed record, kept afterwards

The value is not the theatre but the evidence. Later, anyone can check that the key was never in the hands of one person.

> **key:** Multi-person control changes "trust this administrator" into "trust that M of these N people did not all collude". A recorded ceremony then makes that trust something auditors and outsiders can verify.

**Quiz:** Why does the root KSK use 3 of 7 Crypto Officers rather than 1 of 1 or 7 of 7?
A. 3 of 7 is required by FIPS 140-3
B. 7 of 7 would be too slow for the HSM
C. Shamir's scheme only supports odd thresholds
D. 1 of 1 lets one person misuse the key; 7 of 7 fails if anyone is ill; 3 of 7 needs collusion but allows four people to be absent

*Answer:* D. 1 of 1 lets one person misuse the key; 7 of 7 fails if anyone is ill; 3 of 7 needs collusion but allows four people to be absent. The threshold balances security against availability. Security is how many people must act together to misuse the key. Availability is how many people can be missing. FIPS 140-3 sets requirements for modules, not quorum sizes. Shamir's scheme works for any k up to n.

**Quiz:** Which control in the root KSK design stops the same small group from both activating the HSM and restoring its keys elsewhere?
A. Separate roles with separate quorums: Crypto Officers activate, Recovery Key Share Holders restore
B. Tamper-evident bags
C. Quarterly ceremonies
D. FIPS level 3 HSMs

*Answer:* A. Separate roles with separate quorums: Crypto Officers activate, Recovery Key Share Holders restore. This control is separation of duties. The people who can switch the key on are not the people who can rebuild it. So an attacker must corrupt both groups. The other controls protect the hardware and the schedule.

## Lesson 12: Rotation without outages: overlap, versions and staged labels

Rotating a secret means replacing it with a new one and retiring the old one. A naive rotation changes the password first, then updates the apps. That order creates a gap. During the gap, the only valid credential is one the apps do not have yet. The result is an outage.

Fear of that outage is why so many secrets never get rotated. GitGuardian's 2026 report says it plainly: "Teams can't rotate secrets without risking production outages, so they don't."

How often should you rotate? NIST [SP 800-57 Part 1](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) is the US guide to key management. SP 800-57 defines the **cryptoperiod** as "the time span during which a specific key is authorized for use". It also suggests ranges for each key type.

SP 800-57 also warns about short cryptoperiods. They "may be counter-productive, particularly where denial-of-service is the paramount concern and there is a significant potential for error in the re-keying" process. It also says that frequent manual key changes can increase risk. The answer is automation, not avoidance.

**Animation: SP 800-57 suggested maximum usage periods, in years (Table 1)**
1. Upper ends of the suggested originator-usage periods: private signature keys 1 to 3 years, symmetric data-encryption and key-wrapping keys under 2, master or key-derivation keys about 1, private authentication keys 1 to 2.
2. Ephemeral key-agreement keys live for one key-agreement transaction, shown as 0 years. The more often a key is used and the more it protects, the shorter its period should be.

**The rule that prevents outages: overlap.** The credential a consumer holds must never be invalid, not even for a moment. So every safe rotation has three steps:

1. **Add** the new credential while the old one still works. Both are valid.
2. **Switch** every consumer to the new one, and check.
3. **Retire** the old one only after nothing uses it.

For **signing keys**, the steps are these:

1. Publish the new verification key under a new key id (`kid`).
2. Start signing with the new key.
3. Keep accepting the old key until every token it signed has expired.
4. Remove the old key.

Verifiers that look up keys by `kid` never see a gap.

**Animation: Rotating a token-signing key with overlap (tokens live 10 days)**
1. Steady state: k1 signs tokens and verifiers accept k1.
2. Day 5: publish k2 to verifiers. Nothing signs with it yet; this gives slow caches time to fetch it.
3. Day 10: switch signing to k2. Tokens signed by k1 in the last 10 days are still out there, so verifiers keep accepting k1.
4. Day 20: the last k1 token has expired. Retire k1. At no point was a valid token rejected.

```
import hashlib, hmac, secrets

keys = {"k1": secrets.token_bytes(32)}     # every key verifiers accept
signing_kid = "k1"                         # the one key used to sign

def sign(msg):
    tag = hmac.new(keys[signing_kid], msg, hashlib.sha256).hexdigest()
    return signing_kid, msg, tag

def verify(kid, msg, tag):
    key = keys.get(kid)
    if key is None:
        return False
    good = hmac.new(key, msg, hashlib.sha256).hexdigest()
    return hmac.compare_digest(good, tag)

old = sign(b"user=ana")
keys["k2"] = secrets.token_bytes(32)       # 1. publish the new key
signing_kid = "k2"                         # 2. start signing with it
new = sign(b"user=ana")
print("overlap:", verify(*old), verify(*new))
del keys["k1"]                             # 3. retire the old key
print("after retire:", verify(*old), verify(*new))

# Output:
# overlap: True True
# after retire: False True
```
*Real output. HMAC keeps the example short. The same kid lookup applies to public signature keys that you publish in a JWKS (JSON Web Key Set). Retire a key only after the longest-lived old token has expired. Otherwise old tokens fail, exactly as the last line shows.*

**For database passwords**, AWS Secrets Manager offers [two strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html):

- **Single user** changes the password of one user. There is "a short period of time between when the password in the database changes and when the secret is updated". During that period, the database can refuse connections, so clients need retries.
- **Alternating users** keeps two database users and changes the one not currently in use. So "After rotation, both user and user_clone credentials are valid". The strategy has overlap built in.

A [rotation function](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_lambda-functions.html) runs four steps. Staging labels track the steps:

1. `createSecret` stores a new version labelled `AWSPENDING`.
2. `setSecret` changes the credential in the database.
3. `testSecret` logs in with the pending version.
4. `finishSecret` moves `AWSCURRENT` to the new version. The previous version gets `AWSPREVIOUS` "so that you retain the last known good version".

> **warn:** Rotation that nobody watches fails silently. Alert on rotation failures. Alert on keys older than their cryptoperiod. Also alert on authentication failures right after a rotation, which show a consumer that missed the switch. The Storm-0558 key in the next lesson survived because rotation had stopped and nothing alerted on the key's age.

**Quiz:** With single-user rotation of a database password, what failure should you design clients to tolerate?
A. A permanent lockout of the database user
B. A brief window where the database already has the new password but the app still holds the old one, so the database refuses a connection and the client must retry
C. Deletion of the secret
D. Two passwords that stay valid forever

*Answer:* B. A brief window where the database already has the new password but the app still holds the old one, so the database refuses a connection and the client must retry. AWS documents this short gap and recommends a retry strategy. Alternating users removes the gap, because one valid, unchanged user always remains.

**Quiz:** In the overlap timeline, when is it safe to remove k1 from the verifiers' key set?
A. As soon as you publish k2
B. As soon as signing switches to k2
C. Once the last token signed with k1 has expired
D. Never; you must keep old keys forever

*Answer:* C. Once the last token signed with k1 has expired. Tokens that k1 signed keep arriving until they expire. If you remove k1 earlier, verifiers reject valid tokens, which is an outage. If you keep k1 forever, a stolen k1 works forever. That is the Storm-0558 failure.

## Lesson 13: Case: Storm-0558 and a signing key that should have died in 2021

In May and June 2023, a threat actor read the Exchange Online mailboxes of 22 organisations and over 500 individuals. The victims included the US Commerce Secretary. The actor downloaded about 60,000 emails from the State Department alone.

Microsoft named the actor **Storm-0558**. "Storm" plus a four-digit number is Microsoft's temporary label for a developing cluster of activity. The actor is assessed to be affiliated with the People's Republic of China.

The US **CSRB** (Cyber Safety Review Board) reviews major cyber incidents. The CSRB published its [review](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf), dated 20 March 2024.

The access tokens looked genuine because the actor **signed them with a real Microsoft key**. The key was an MSA (Microsoft Services Account) consumer signing key, created in 2016. This lesson reads the CSRB report as a key-management failure.

The CSRB found these facts about the key itself:

- The 2016 key "was originally intended to be retired in March 2021, but its removal was delayed".
- The consumer MSA system "had no process for automated signing key rotation". Microsoft rotated consumer keys "infrequently and manually until it stopped the rotation entirely in 2021 following a major cloud outage linked to the manual rotation process".
- Microsoft "neither had, nor created, an automated alerting system" for "the age of active signing keys".
- A validation flaw let enterprise mail accept tokens signed by the consumer key. A common endpoint listed both consumer and enterprise keys. The SDKs (software development kits, the libraries apps use to validate tokens) did not get updates to tell the two kinds apart.

The Board's summary lists three conditions: rotation had not been paused, rotation had been automated, or aging keys had raised alerts. If any one had held, "the 2016 MSA key would not have been valid in 2023".

**Animation: Storm-0558: the life of one signing key (years since 2016)**
1. 2016: the MSA consumer signing key is created. Consumer keys are rotated manually and infrequently.
2. 2021: planned retirement (March) is delayed, and after an outage linked to manual rotation, rotation stops entirely. Nothing alerts on the key's age. The CSRB does not give the month rotation stopped.
3. May and June 2023: forged tokens open enterprise mailboxes. State detects on 15 June; Microsoft invalidates the key on 24 June. Widths of the short blocks are widened to be visible.
4. March 2024: the CSRB report. How the key was stolen is still unknown.

**The crash dump that was not found.** In September 2023, Microsoft published a blog about how the key leaked. The blog said the most probable path was a 2021 crash dump: a snapshot of the memory of a crashed process. According to the blog, the dump contained the key and had moved out of the isolated signing environment.

The CSRB reports that Microsoft soon realised it had found "no evidence of a crash dump containing the 2016 MSA key material". Microsoft corrected the blog on 12 March 2024. As of the report, "Microsoft does not know how or when Storm-0558 obtained the signing key."

The crash dump path may or may not be the real one, but it is a real class of leak. Any key that exists in ordinary process memory can appear in dumps, core files, swap and debugging tools. That risk is the argument for keeping signing keys inside an HSM. Inside an HSM, no process ever holds the key bytes.

**The CSRB's best practices for cloud providers** are each one a lesson in this course:

- "automated regular key rotation" (lesson 12)
- "storage of keys in segmented and isolated key systems (e.g., hardware security modules [HSMs] or similar)" (lesson 10)
- "limiting scope of keys (e.g., to individual customers in some cases)" (lesson 10's one key per application and purpose)
- "use of stateful token validation": checking tokens against a record of what the system actually issued
- detection of forged tokens
- "tokens bound to particular operations or sessions rather than broad bearer tokens" (lesson 1's bearer problem)

The deepest lesson is the outage. Manual rotation broke production once, so rotation stopped. The fix is not braver humans. The fix is rotation that is automatic, overlapping and rehearsed, so it can run every time.

> **key:** The real lifetime of a signing key is what the system enforces, not what the plan says. Enforce expiry in code. Alert on key age. Treat "we paused rotation" as a security incident with an owner and a deadline.

> **tip:** Defender view. Detect: log the key id (kid) of every accepted token. Alert on retired or unexpected kids. Microsoft's systems signed nothing with the 2016 key, because the key was supposed to be inactive. So every token signed with that key marked attacker activity. Respond: invalidate the key, then hunt for every token it signed.

**Quiz:** Which single control would most directly have made the stolen 2016 key useless by 2023?
A. Automated rotation with enforced retirement, so the key stopped being trusted after its planned 2021 retirement
B. Longer RSA keys
C. Multi-factor authentication for users
D. Encrypting the mailboxes at rest

*Answer:* A. Automated rotation with enforced retirement, so the key stopped being trusted after its planned 2021 retirement. The key was valid only because Microsoft delayed its retirement and rotation stopped. MFA protects user logins, but forged tokens bypass the login entirely. Key length does not help against theft. At-rest encryption does not stop a reader that looks authorised.

**Quiz:** Microsoft's September 2023 blog said the key most probably leaked through a crash dump. What does the CSRB report say about that?
A. It confirmed the crash dump with logs
B. The key was brute-forced
C. An insider was identified
D. Microsoft found no crash dump containing the key, corrected the blog in March 2024, and still does not know how the actor obtained the key

*Answer:* D. Microsoft found no crash dump containing the key, corrected the blog in March 2024, and still does not know how the actor obtained the key. The Board found no evidence for the crash dump theory. The Board also criticised the delay in correcting the blog. The lesson for responders: say what you know, label hypotheses as hypotheses, and correct public statements quickly.

## Lesson 14: The end state: workload identity instead of stored secrets

Every vault has a first-secret problem. To read secrets, an app must log in to the vault. But what does the app log in with? If the answer is a token stored in the app's config, you have moved the secret, not removed it.

The OWASP Secrets Management Cheat Sheet gives advice for pipelines: "Avoid static bootstrap credentials". Instead, use short-lived OIDC tokens with workload identity federation.

The solution is to let the **platform vouch for the workload**: the platform confirms which workload is calling. The platform already knows which code it runs:

- The cloud knows which instance a request comes from.
- Kubernetes knows which pod and service account.
- The CI system knows which repository and branch.

Cloud security and IAM showed the pattern for CI (OIDC to STS) and for pods (IRSA). Vault accepts the same evidence. Its [Kubernetes auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes) logs a pod in with the pod's service account token. Vault checks the token by asking the Kubernetes TokenReview API whether the token is genuine and current.

**SPIFFE** (the Secure Production Identity Framework for Everyone) is an open standard for workload identity everywhere, not only in one cloud. Its [concepts page](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) defines these terms:

- A **SPIFFE ID** is a URI (Uniform Resource Identifier) that names a workload, such as `spiffe://acme.com/billing/payments`. The ID is a **trust domain** (the trust root, such as an organisation) plus a path.
- An **SVID** (SPIFFE Verifiable Identity Document) is the document that proves the ID. An SVID is an X.509 certificate (the certificate format TLS uses) or a JWT. SPIFFE prefers X.509-SVIDs, because JWTs "are susceptible to replay attacks".

The page also defines the **Workload API**: a local endpoint that gives a workload its SVID and private key. The Workload API "does not require that a calling workload have any knowledge of its own identity, or possess any authentication token". So "your application need not co-deploy any authentication secrets". Also, "all private keys (and corresponding certificates) are short lived, rotated frequently and automatically".

SPIRE (SPIFFE Runtime Environment) attests workloads (checks which workload is which) and issues SVIDs.

**Animation: Two services authenticate with no stored secret (SPIFFE)**
1. The agent on each node first proves to the server which machine it is (node attestation). No password is installed by hand.
2. The payments workload starts and calls the local Workload API. The agent identifies the calling process from what the platform reports about it (workload attestation), not from anything the process presents.
3. The agent returns a short-lived X.509-SVID for spiffe://acme.com/billing/payments, its private key and the trust bundle (the CA certificates used to check other SVIDs). Before it expires, a fresh one arrives automatically.
4. Payments calls the ledger over mTLS (mutual TLS: both sides present certificates). Each side checks the other's SVID against the trust bundle and authorizes by SPIFFE ID. Nothing in either service's config could be copied and reused for long.
5. The same identity can be exchanged for cloud credentials or Vault access through OIDC federation, so even third-party secrets are fetched by identity, not by a stored token.

**A ladder, not a switch.** Real systems climb in steps. Each step shrinks one factor from lesson 1:

1. Hard-coded in source (CWE-798): every copy of the code is a copy of the key.
2. Injected at runtime from config or environment: out of git, but still long-lived.
3. Static secret in a vault: one copy, access-controlled, audited, rotatable.
4. Dynamic secret from a vault: unique per consumer, expires on its own.
5. Workload identity: no stored secret; short-lived credentials issued to proven identities.

Some secrets never reach step 5. Examples are an API key for a SaaS product that offers no federation, a root CA key and an HSM PIN. Keep those secrets in a vault, rotate them and scan for them. Protect the very top with HSMs and ceremonies.

> **key:** The best secret is one that does not exist at rest. Where a secret must exist, make it short-lived and unique to one consumer. Hold it in one audited place, and rotate it automatically with overlap.

> **tip:** Defender view. Detect: log every SVID or token issuance with the identity that received it. Alert on a workload that asks for an identity it never had. Also alert on attestation failures and on identities used from unexpected nodes. Respond: revoke the registration entry. SVIDs are short-lived, so a stolen one expires soon on its own.

**Quiz:** A team moves an app's database password from its Git repository into a Vault secret. But the app logs in to Vault with a long-lived Vault token stored in its config file. What has improved, and what has not?
A. Nothing improved
B. Everything is solved because Vault encrypts its storage
C. The password is out of Git, audited and rotatable, but the bootstrap token is now the long-lived secret to protect; platform identity would remove it
D. It is worse because Vault is a single point of failure

*Answer:* C. The password is out of Git, audited and rotatable, but the bootstrap token is now the long-lived secret to protect; platform identity would remove it. A vault reduces copies and adds audit and rotation, but the first secret only moved. Logging in with platform identity (Kubernetes, cloud or SPIFFE) removes the stored bootstrap token.

**Quiz:** Why does SPIFFE prefer X.509-SVIDs over JWT-SVIDs where possible?
A. JWTs cannot carry a SPIFFE ID
B. A JWT captured in transit can be replayed to impersonate the workload, while an X.509-SVID proves possession of a private key in a TLS handshake
C. X.509 certificates never expire
D. JWTs need a vault

*Answer:* B. A JWT captured in transit can be replayed to impersonate the workload, while an X.509-SVID proves possession of a private key in a TLS handshake. The SPIFFE concepts page says tokens are susceptible to replay. With X.509, the private key never travels. JWT-SVIDs still exist for some cases, such as an application-layer (L7) proxy between workloads.

**Practise legally.** Only test systems that you own or have written permission to test. These are good places to practise for this course:

- [OWASP WrongSecrets](https://github.com/OWASP/wrongsecrets): a deliberately vulnerable app "packed with real life examples of how to not store secrets". It covers setups from Docker images to Kubernetes, Vault and cloud. Find the secrets, then fix how the app stores each one.
- [Vault tutorials](https://developer.hashicorp.com/vault/tutorials/get-started): run a dev server on your laptop. Try policies, dynamic database credentials and transit.
- [flAWS](http://flaws.cloud/) and [flAWS 2](http://flaws2.cloud/): AWS levels about leaked keys and their consequences, with a defender path.
- [CyLab Security Academy](https://cylabacademy.org/): the free practice platform of Carnegie Mellon, which includes cryptography challenges.

Run gitleaks or TruffleHog against the full history of your own repositories, and only against repositories you own.

## Sources

- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [MITRE CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [GitGuardian: The State of Secrets Sprawl 2026](https://www.gitguardian.com/state-of-secrets-sprawl-report-2026)
- [GitHub Docs: About push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
- [GitHub Blog: Behind GitHub's new authentication token formats](https://github.blog/engineering/platform-security/behind-githubs-new-authentication-token-formats/)
- [Toyota: notice on possible leak of T-Connect customer email addresses (7 Oct 2022, Japanese)](https://global.toyota/jp/newsroom/corporate/38095972.html)
- [CircleCI: January 4, 2023 security incident report](https://circleci.com/blog/jan-4-2023-incident-report/)
- [CSRB: Review of the Summer 2023 Microsoft Exchange Online Intrusion](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [HashiCorp Vault: Seal/Unseal](https://developer.hashicorp.com/vault/docs/concepts/seal)
- [HashiCorp Vault: Database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [HashiCorp Vault: Transit secrets engine](https://developer.hashicorp.com/vault/docs/secrets/transit)
- [Adi Shamir: How to Share a Secret (CACM, 1979)](https://web.mit.edu/6.857/OldStuff/Fall03/ref/Shamir-HowToShareASecret.pdf)
- [AWS KMS: Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [AWS KMS: Encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html)
- [Google Cloud KMS: Envelope encryption](https://cloud.google.com/kms/docs/envelope-encryption)
- [OASIS: PKCS #11 Specification Version 3.2](https://docs.oasis-open.org/pkcs11/pkcs11-spec/v3.2/os/pkcs11-spec-v3.2-os.html)
- [NIST FIPS 140-3: Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final)
- [IANA: Root KSK DNSSEC Practice Statement](https://www.iana.org/dnssec/procedures/ksk-operator/ksk-dps-20261007.html)
- [AWS Secrets Manager: Lambda function rotation strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html)
- [SPIFFE: Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/)
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)
