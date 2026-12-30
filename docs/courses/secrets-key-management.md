# Secrets and key management

Where secrets and keys live and how they leak: hard-coded credentials, scanning, vaults, dynamic secrets, KMS hierarchies, HSMs, ceremonies, rotation and workload identity.

Security · Core · 14 lessons · about 176 minutes · https://devdump.katkode.com/courses/secrets-key-management

Why it matters: Secrets in CI and cloud named across cloud and platform roles; CISSP Domain 3 key management; existing coverage is one lesson in cloud-security-iam. Uber 2016 dropped as a case (already in cloud-security-iam).

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md)

## What you will learn

- Explain why hard-coded credentials leak through history, forks and images, and why revoking beats deleting
- Read secret scanner output and explain how patterns, entropy and verification find (and miss) secrets
- Explain how a vault seals its storage, splits its unseal key and issues dynamic credentials with leases
- Compute what KEK rotation and re-wrapping change in an envelope-encryption hierarchy, and what they do not
- Describe HSMs, PKCS#11 and key ceremonies, and what an HSM does not protect against
- Rotate secrets and signing keys with overlap so that no consumer ever holds an invalid credential
- Use the CircleCI, Toyota and Storm-0558 cases to argue for inventory, short lifetimes and workload identity

## Lesson 1: Secrets: what they are, how long they live, why they sprawl

A web shop's settings file usually holds five or six values that are not like the others: a database password, a payment provider's API key, the key that signs session cookies, the private key behind its HTTPS certificate, and a cloud access key for backups. Each one is a **secret**: a value that grants access or unlocks data to **whoever presents it**. Nobody checks that the holder is the shop; holding the value is the proof.

That makes secrets bearer credentials, like cash. This course is about keeping that cash out of the wrong pockets: where secrets live, how long they work, who can use them, and how fast you can make a stolen one worthless.

The kinds you will meet, from the prerequisite courses and beyond:

- **Passwords and connection strings**: a database URL such as `postgres://shop:pw@db/prod` carries a password inside it.
- **API keys and tokens**: long random strings sent with each request, often with a recognisable prefix (AWS access key IDs start `AKIA`, temporary ones `ASIA`, as Cloud security and IAM showed).
- **Private keys**: for TLS, SSH, code signing and token signing.
- **Symmetric keys**: encryption keys and HMAC keys from the cryptography course.

**Key management** usually means the cryptographic keys whose bytes feed an algorithm; **secrets management** covers everything that grants access. The discipline is the same for both: generate, store, distribute, use, rotate, revoke, destroy. NIST (the US National Institute of Standards and Technology) calls the span during which a key may be used its **cryptoperiod**.

Secrets differ most in **how long they work**, which decides how long a stolen copy is useful:

1. **Static**: created by a person, valid until someone changes it. Many never are.
2. **Rotated**: replaced on a schedule, from days to a year.
3. **Dynamic**: created on request for one consumer and deleted automatically after minutes or hours (lesson 7).
4. **Identity-based**: nothing stored at all; the platform proves who a workload is and issues a short-lived credential on the spot (lesson 14).

Three questions apply to every secret: **what does it open, how long does it work, and how fast can we revoke it without breaking things?**

A simple model shows why lifetime matters. Suppose a secret leaks at a random moment of its life $L$, and defenders need $D$ hours to notice and revoke it. The attacker can use it until whichever comes first: revocation, or the end of its life. Averaged over when the leak happens:

$$
\mathbb{E}[\text{usable hours}] = m - \frac{m^2}{2L}, \quad m = \min(L, D)
$$
*If L is at most D, this is L/2: the lifetime is the limit. If L is much longer than D, it approaches D: detection speed is the limit. Never detected means D is infinite, and the answer is L/2.*

**Animation: Usable hours after a leak, by credential lifetime (model)**
1. With 24 hours to revoke, a 1-hour credential gives an attacker 0.5 hours on average and a 1-year key about 24. Past a day of lifetime, detection speed decides.
2. Slow response (a week) lifts every long-lived credential to about 168 usable hours, while the 1-hour credential is still capped at half an hour.
3. Fast response (2 hours) helps long-lived keys only if someone actually detects the leak. A key nobody notices follows the Never detected (L/2) line, which leaves the top of this chart: 4,380 hours for a 1-year key.

**Why secrets sprawl.** GitGuardian, a company that sells secret-detection tools, publishes a yearly study of public GitHub. Its [State of Secrets Sprawl 2026](https://www.gitguardian.com/state-of-secrets-sprawl-report-2026) reports 28,649,024 new secrets detected in public GitHub commits in 2025, 34% more than in 2024. Of the valid secrets it detected in 2022, over 64% still worked when retested in January 2026. Internal repositories were worse than public ones: 32.2% contained at least one secret against 5.6% of public ones. About 28% of incidents came from collaboration and productivity tools (chat, tickets, wikis) rather than code.

Treat vendor numbers as indicative, not exact. The direction is the lesson: secrets are copied faster than they are retired.

**Animation: New secrets found in public GitHub commits per year (GitGuardian)**
1. Rounded yearly counts from GitGuardian's 2026 chart, in millions. The count has risen every year since 2021.
2. 2025 alone: 28,649,024 new secrets, 34% more than 2024. Most were never revoked: over 64% of valid 2022 secrets still worked when retested in January 2026.

> **key:** A secret's danger is what it opens, times how long it works, times how many places it lives. Every technique in this course shrinks one of those three: least privilege shrinks the first, rotation and dynamic secrets the second, vaults and scanning the third.

**Quiz:** A key is leaked and nobody ever notices. Which change most reduces how long an attacker can use it?
A. Making the key longer (512 bits instead of 256)
B. Storing it base64-encoded
C. Moving the repository from public to private
D. Giving it a short lifetime so it expires on its own

*Answer:* D. Giving it a short lifetime so it expires on its own. With no detection, the usable window is limited only by the key's remaining life (L/2 on average). Key length defends against guessing, not theft; base64 is an encoding anyone can reverse; a private repository still leaks to everyone with access, and copies already taken stay valid.

**Quiz:** A config file contains `DATABASE_URL=postgres://shop:N7v!x2@db.internal/prod`. Is this a secret?
A. Yes: the URL embeds the password, so whoever reads the file can log in
B. No, it is just a hostname
C. Only if the database is reachable from the internet
D. Only in production

*Answer:* A. Yes: the URL embeds the password, so whoever reads the file can log in. Connection strings carry credentials inline. Network position limits who can use it today, not who can read it, and staging credentials often reach real data too.

## Lesson 2: Hard-coded credentials (CWE-798) and why deleting them fails

The most common way a secret leaks is the simplest: someone typed it into the code. [CWE-798](https://cwe.mitre.org/data/definitions/798.html) (CWE is the Common Weakness Enumeration, MITRE's catalogue of software weakness types) describes it in one line: "The product contains hard-coded credentials, such as a password or cryptographic key." Its children include CWE-259 (hard-coded password) and CWE-321 (hard-coded cryptographic key).

CWE names two variants:

- **Outbound**: the product connects to another system and carries the credentials for it, such as a web app with the database password in its settings.
- **Inbound**: the product checks logins against a hard-coded set, such as a support account whose password is the same on every installation and usually cannot be changed.

In January 2025 CISA (the US Cybersecurity and Infrastructure Security Agency) added hardcoded credentials to its [Product Security Bad Practices](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices) list, version 2.0.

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
*Both versions work, pass every functional test and look harmless in review. The outbound one leaks through every copy of the code; the inbound one is a backdoor shared by every customer.*

Why this survives review: the code **works**. Tests pass because the credential is valid. A reviewer reading a diff about checkout logic skims the settings file. And once committed, the value is copied everywhere the code goes, including container images: the packaged files a server runs an app from, built as a stack of layers, one per build step (Docker is the common tool that builds them).

**Animation: Where one committed password ends up**
1. A developer commits settings.py with the password. So far one copy exists, on one laptop.
2. One push later, the password is in the remote repository, every colleague's clone, every fork, the CI system's checkout cache and logs, and any container image built from the repo.
3. The developer deletes the line in a new commit. Only the latest version of the file changes: the old commit, and every copy made from it, still holds the password.
4. Rotating the password at the database makes every copy worthless at once. That is why revocation, not deletion, is the fix.

**Predict:** A developer notices the password, replaces the line with `os.environ["DB_PASSWORD"]` and pushes a new commit. Is the password still exposed?

*Answer:* Yes. Git stores every version. Running this in a scratch repository (real output; commit ids differ each run):

```
$ cat settings.py
DB_PASSWORD = os.environ["DB_PASSWORD"]
$ git log -p -S Winter2024 --format='commit %h %s' | grep -E '^commit|Winter'
commit 4f98dda remove hard-coded password
-DB_PASSWORD = "Winter2024!"
commit cbd6abf add settings
+DB_PASSWORD = "Winter2024!"
```

`git log -S` finds every commit that added or removed the string. Anyone with a clone can run it.

GitHub's guide to [removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) puts the order plainly: if the data is a credential, "first revoke or rotate the secret". Rewriting history is optional and has side effects: old commits may survive "in any clones or forks of your repository", "directly via their commit hashes in cached views on GitHub" and in pull requests, and a colleague's old clone can push it all back.

Images leak the same way. In the 2021 breach of Codecov, a code-coverage reporting service, the [post-mortem](https://about.codecov.io/apr-2021-post-mortem/) says the attacker extracted "an HMAC key for a Google Cloud Storage service account from an intermediate layer" of Codecov's public Docker image, then used it to alter the Bash Uploader, a script that customers' CI pipelines downloaded and ran. A later layer deleting a file does not remove it from the earlier layer.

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
*Why the fix works: the repository now holds a reference, not a value, so it can be copied, forked or published without granting access. The value lives in one place that is audited and rotated. The inbound fix drops the shared account; CISA asks vendors not to ship default passwords.*

> **warn:** Environment variables are a stepping stone, not the goal. OWASP's Secrets Management Cheat Sheet warns that environment variables "are generally accessible to all processes and may be included in logs or system dumps". Prefer files or APIs that the platform injects at runtime, readable only by the one process that needs them.

**Case: Toyota T-Connect (disclosed 7 October 2022).** T-Connect is Toyota's connected-car service. According to [Toyota's notice](https://global.toyota/jp/newsroom/corporate/38095972.html) (in Japanese), in December 2017 a development subcontractor, against its handling rules, uploaded part of the T-Connect user website's source code to a GitHub account set to public. The code contained an **access key to the data server** holding customers' email addresses and customer management numbers.

Nobody noticed until 15 September 2022. Toyota made the code private that day and changed the data server's access key on 17 September. Up to 296,019 email addresses and management numbers could have been read; Toyota said the server's access history could neither confirm nor rule out third-party access, and warned customers about phishing.

**Animation: Toyota T-Connect: one key, public for almost five years**
1. From December 2017 the source code sat in a public repository, and the data-server key inside it stayed valid the whole time.
2. September 2022 (month 57): found and made private on the 15th, key changed on the 17th, public notice on 7 October. Response took days; exposure took years. Response blocks are widened to be visible.

> **tip:** Defender view. Prevent: no credentials in code, and push protection plus a pre-commit scanner (next lesson). Detect: scan full history and images, not just the latest commit; MITRE ATT&CK (a public catalogue of attacker techniques) lists this as T1552.001, Credentials In Files, where adversaries search "source code/binary files containing embedded passwords". Respond: revoke first, then investigate access logs for the whole exposure window, then clean history.

**Quiz:** You find an AWS key in a commit from eight months ago in a private repository with 40 contributors. What do you do first?
A. Rewrite history with git filter-repo and force-push
B. Make the repository private to fewer people
C. Deactivate or rotate the key, then investigate its use since the commit
D. Add the file to .gitignore

*Answer:* C. Deactivate or rotate the key, then investigate its use since the commit. Only revocation makes every existing copy useless. History rewriting leaves clones and forks untouched, narrowing access does nothing about copies already taken, and .gitignore only stops future additions of untracked files.

**Quiz:** Which of these is the inbound variant of CWE-798?
A. A mobile app that ships with the API key for its backend
B. A CI job that reads a token from the CI secret store
C. A script that reads a database password from an environment variable
D. A router whose firmware accepts the same maintenance password on every unit

*Answer:* D. A router whose firmware accepts the same maintenance password on every unit. Inbound means the product checks incoming logins against a credential built into it, identical everywhere. The mobile app is the outbound variant. The CI job and the environment-variable script keep the value out of the code, so they are not CWE-798, though they have their own risks.

## Lesson 3: How secret scanners find keys: patterns, entropy, verification

A **secret scanner** reads text (code, history, logs, tickets) and reports strings that look like credentials. Every scanner combines up to three signals, each with a different failure mode:

1. **Provider patterns.** Many providers give their secrets a fixed shape. GitHub's [token format](https://github.blog/engineering/platform-security/behind-githubs-new-authentication-token-formats/) starts with a prefix naming the type (`ghp_` for personal access tokens, `gho_` OAuth, `ghu_` user-to-server, `ghs_` server-to-server, `ghr_` refresh), uses an underscore because it is "not a Base64 character", and ends with a 32-bit CRC32 checksum (a cyclic redundancy check, a standard error-detecting code) in the last 6 characters, which "virtually eliminates false positives" because a scanner can reject fakes offline.
2. **Generic patterns plus entropy.** For secrets with no fixed shape, look for assignments like `password = "..."` and keep only values that look random enough.
3. **Verification.** Try the candidate against the provider's API to see whether it is live.

"Random enough" is measured with **Shannon entropy** (from information theory, named after Claude Shannon): the average number of bits of surprise per character. Count how often each character occurs in the string, turn counts into frequencies $p_i$, and sum:

$$
H = \sum_i p_i \log_2 \frac{1}{p_i} \quad\text{bits per character}
$$
*A string of one repeated character scores 0. A string using 16 different characters equally often scores log2 16 = 4. The score is measured on the string itself, so it can never exceed log2 of the string's length (nor log2 62, about 5.95, for base62 tokens of a to z, A to Z and 0 to 9): a perfectly random 24-character token maxes out near 4.6, real 20- to 40-character tokens land between about 4 and 5, and English words and keyboard patterns score lower.*

**Animation: A toy scanner: one provider rule, one generic rule with entropy**
1. The entropy function counts characters and sums p times log2(1/p). It is the same measure gitleaks applies when a rule sets an entropy threshold.
2. Two rules: an AWS access key ID pattern needs no entropy check (the shape is specific), and a generic rule needs H of at least 3.5, the example value in gitleaks' configuration docs.
3. Line 1 matches the AWS pattern. AKIAIOSFODNN7EXAMPLE is the example key ID printed in AWS's own documentation.
4. Line 2 matches the generic rule, but changeme123 scores only 3.28, under the threshold, so it is skipped. A real weak password slipped through: a false negative.
5. Line 3 is a random-looking token at 4.58 bits per character, the most a 24-character string can score: flagged. Line 4 is sixteen a's at 0.00: skipped, correctly.

**Reading real scanner output.** [gitleaks](https://github.com/gitleaks/gitleaks), an open-source scanner for git repositories and files, prints each finding with `RuleID` (which rule matched), `Entropy`, `File`, `Line`, `Commit`, `Author` and a `Fingerprint` you can add to an ignore file once triaged. Its author has declared it feature complete (security patches only from now on) and moved new work to a successor, Betterleaks.

[TruffleHog](https://github.com/trufflesecurity/trufflehog), another open-source scanner, classifies over 800 secret types and, for those it recognises, "can log in to confirm if that secret is live". A **verified** result means a working credential: treat it as an incident. An unverified one needs a human. GitGuardian's 2026 report warns that 46% of critical leaked secrets have no validity checker, so triaging only verified hits misses many.

**Where to scan**, earliest first:

- **The developer's machine**: a pre-commit hook scans before the commit exists.
- **The push**: GitHub [push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection) "blocks pushes that contain secrets before they reach your repository". For users it is on by default for public repositories; at repository level, writers can bypass it by giving a reason, which defenders should review.
- **CI and full history**, images included.
- **Beyond code.** In August 2025 attackers used stolen OAuth tokens of Salesloft Drift, a chat app tied to Salesforce (a hosted customer database), to export Salesforce data; Google's threat analysts [reported](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift) a search for "Amazon Web Services (AWS) access keys (AKIA), passwords, and Snowflake-related access tokens". Cloudflare [searched its stolen support tickets](https://blog.cloudflare.com/response-to-salesloft-drift-incident/), found 104 API tokens, all rotated.

> **warn:** A scanner finds only what looks like a secret. A custom token with no prefix, a password of ordinary words, or a key split across two lines passes silently. If you issue tokens yourself, copy GitHub's design: a unique prefix and a checksum make your secrets findable by every scanner and cheap to validate.

**Quiz:** In the toy scanner, `password = "changeme123"` was skipped. What does that show?
A. Entropy thresholds trade false positives for false negatives: weak human passwords score low and can be missed
B. The regular expression is wrong
C. changeme123 is not a secret
D. Shannon entropy only works on hexadecimal

*Answer:* A. Entropy thresholds trade false positives for false negatives: weak human passwords score low and can be missed. The pattern matched; the entropy filter rejected the value because human-chosen passwords are not random. That filter is what keeps scanners usable on large codebases, at the price of missing exactly the weakest passwords.

**Quiz:** What does the 6-character CRC32 checksum at the end of a GitHub token let a scanner do?
A. Decrypt the token
B. Tell which repository the token belongs to
C. Prove the token is still valid
D. Reject random strings that merely look like tokens, without calling GitHub

*Answer:* D. Reject random strings that merely look like tokens, without calling GitHub. A checksum is not a secret and proves nothing about validity, but a random string has only about a 1 in 4 billion chance of matching a 32-bit checksum, so false positives nearly vanish offline. Validity still needs an API check.

## Lesson 4: Revocation at scale: CircleCI and rotating every secret at once

Finding a leaked secret is half the job; the other half is making it useless. There are two shapes of the problem:

- **One secret leaked**: a key in a commit. Revoke that key, replace it, check logs.
- **The store leaked**: the system holding thousands of secrets is breached, and every one must be assumed stolen. Now the question is whether you even know what you had, and whether each can be rotated without an outage.

The second shape is where organisations discover they have no inventory.

**Revocation by the provider.** GitHub runs a [secret scanning partner program](https://docs.github.com/en/code-security/secret-scanning/secret-scanning-partnership-program/secret-scanning-partner-program): when a partner's secret format turns up in a public source, GitHub sends it to the provider's endpoint, and recommends "considering any secrets that GitHub sends you messages about as public and compromised". Many providers revoke such tokens automatically.

GitHub also has an HTTP API endpoint to [revoke a list of GitHub tokens](https://docs.github.com/en/rest/credentials/revoke) you found exposed, even ones you do not own: up to 1,000 per request, with 60 unauthenticated requests per hour, and the owners are notified.

```
POST /credentials/revoke HTTP/1.1
Host: api.github.com
Accept: application/vnd.github+json

{"credentials": ["ghp_1234567890abcdef1234567890abcdef12345678",
                 "gho_1234567890abcdef1234567890abcdef12345678"]}

HTTP/1.1 202 Accepted
```
*Shape of the request, using the placeholder tokens from GitHub's documentation. 202 means accepted for processing. The endpoint is meant to be called without authentication; GitHub documents that authenticated requests return 403.*

**Case: CircleCI, January 2023.** CircleCI, a hosted CI/CD service, stored customers' environment variables, tokens and keys so pipelines could deploy. Its [incident report](https://circleci.com/blog/jan-4-2023-incident-report/) says malware on an engineer's laptop stole a single sign-on session that had already passed 2FA (two-factor authentication) on 16 December 2022; the attacker reached production and on 22 December exfiltrated customer secrets. "Though all the data exfiltrated was encrypted at rest, the third party extracted encryption keys from a running process." This lesson follows the clean-up.

CircleCI told every customer to rotate every secret stored on the platform and to search their own systems for misuse from 16 December to the day their rotation finished, and it rotated what it could itself.

**Animation: CircleCI: theft, then rotation at scale (days after 16 Dec 2022)**
1. Days 0 to 6: laptop compromised, reconnaissance on day 3 (19 December), exfiltration on day 6 (22 December). Nothing was rotated yet.
2. Day 13 (29 December) a customer reports suspicious GitHub OAuth activity. Day 15 CircleCI starts rotating every customer's GitHub OAuth token; GitHub API rate limits make it take until day 22.
3. Day 19 to 20: production access cut, hosts replaced, disclosure emails sent. Project API tokens revoked on day 20, personal API tokens on day 21, Bitbucket tokens rotated with Atlassian on day 21.
4. Days 22 to 27: AWS notifies customers whose AWS keys were in the stolen data. Everything else (cloud keys, SSH keys, API keys for other services) was each customer's job.

**Predict:** CircleCI encrypted customer secrets at rest. Why did that not protect them?

*Answer:* Encryption at rest protects disks, backups and database dumps from someone who has **only** the stored bytes. A running CI service must decrypt secrets to inject them into builds, so the keys are in its memory. The attacker had production access and, in CircleCI's words, "extracted encryption keys from a running process".

The only secret a breached platform cannot leak is one it never stored. That is why CircleCI's first recommendation afterwards was OIDC tokens "to avoid storing long-lived credentials in CircleCI" (lesson 14).

What made the customer side slow was not rotation itself but **inventory**. CircleCI built tools in response: a script that lists every secret a customer has stored, "to create an actionable list for secrets rotation", and an `updated_at` field in its Contexts API so customers "can verify the successful rotation". At publication, "fewer than 5 customers" had reported unauthorized access to third-party systems, but CircleCI noted it could not know whether stolen secrets were used elsewhere.

For every secret you hold, an inventory should answer: who owns it, where it is used, what it opens, how to rotate it and how to check the old one is dead. The OWASP [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) calls this preparing metadata so you can move the secret.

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
*With records like this, "rotate everything" becomes a loop over a list instead of an archaeology project. The fields that matter most in a crisis are used_by (who breaks) and prove_dead (how you know you finished).*

> **tip:** Defender view. Prevent: keep fewer long-lived secrets in third-party platforms (OIDC, lesson 14). Detect: alert on any use of a credential after it was revoked; that is either a missed consumer or an attacker. Respond: rotate by inventory, then prove it: for each secret, the new version is in use and the old one fails. Search logs from the start of the exposure window, not from disclosure day.

**Quiz:** A breach report says secrets were stolen on 22 December, and you finish rotating on 9 January. Which window do you search your own logs for misuse of those secrets?
A. Only 4 January, the disclosure date
B. From the earliest possible compromise (16 December here) until your rotation finished on 9 January
C. From 22 December onward
D. Only after 9 January

*Answer:* B. From the earliest possible compromise (16 December here) until your rotation finished on 9 January. Investigate the whole period a stolen copy could have worked: from the earliest date the vendor could not rule out until your rotation completed. CircleCI's own advice was 16 December through the date you rotated.

**Quiz:** After rotating 500 secrets in a hurry, what is the strongest evidence that each rotation worked?
A. Each secret's version metadata changed and a test call with the old value is refused
B. The rotation script exited with status 0
C. No alerts fired for a week
D. The new values are longer

*Answer:* A. Each secret's version metadata changed and a test call with the old value is refused. A script can succeed while writing to the wrong place, and silence proves nothing. Proof is two checks per secret: the store holds a new version that consumers use, and the old credential no longer authenticates.

## Lesson 5: Vaults: one place to store, control and audit secrets

The fix in lesson 2 read the password from a file the platform mounts at runtime from the secret store. That store is a **vault** (also called a secrets manager): a service that holds secrets and hands each one only to a caller that has proven who it is and whose policy allows it, writing every request to an audit log.

Every vault does four jobs:

1. **Authenticate** the caller (a person, or better a workload with a platform identity).
2. **Authorize** the request against a policy: which secrets, which operations.
3. **Deliver** the secret, keeping versions so you can roll forward and back.
4. **Audit** who read what, and when.

Cloud security and IAM introduced the cloud versions: AWS Secrets Manager and Azure Key Vault. This lesson looks inside a self-hosted one, HashiCorp Vault, because its design shows the problems every vault must solve.

**Policies.** Everything in Vault is a path (`secret/shop/db`, `database/creds/shop`), and a policy lists paths with **capabilities** (read, create, update, delete, list). Policies are "deny by default, so an empty policy grants no permission in the system". The caller logs in with an **auth method** (for example a Kubernetes service account token or a cloud identity, lesson 14) and receives a short-lived Vault token carrying its policies.

```
# Policy for the checkout service: read one secret, nothing else
path "secret/shop/db" {
  capabilities = ["read"]
}
```
*Vault policy syntax (HCL, HashiCorp Configuration Language) as in Vault's policy documentation. A token with only this policy can read secret/shop/db and cannot list, change or delete it, or touch any other path.*

**How a vault protects its own disk.** A vault's storage holds every secret, so it must be encrypted, and that encryption key must itself be protected. Vault's [seal documentation](https://developer.hashicorp.com/vault/docs/concepts/seal) describes three layers: data is encrypted with keys in a **keyring**; the keyring is encrypted with a **root key**; the root key is encrypted with an **unseal key**.

Vault starts **sealed**: it can read its storage "but it cannot decrypt any of the data". **Unsealing** means obtaining the root key. By default the unseal key is never given to one person: Vault splits it with Shamir's secret sharing (lesson 6) into shares, and `vault operator init` defaults to 5 shares with a threshold of 3. Operators type in shares one by one until three arrive.

**Animation: Inside a Vault seal: three layers of keys**
1. Sealed: the storage is full of ciphertext and the root key is itself encrypted. Without the unseal key, Vault can only report its status or accept unseal shares.
2. Three of the five share holders submit their shares, in any order. Two would reveal nothing (lesson 6).
3. The rebuilt unseal key decrypts the root key, which decrypts the keyring, which decrypts the data. The root key now lives only in Vault's memory.
4. Auto unseal replaces the shares with a trusted service: at startup Vault asks a cloud KMS or an HSM to decrypt the root key. Restarts no longer need people, but the KMS key is now what everything rests on.
5. On a detected intrusion, one operator with root privileges can call the seal API: Vault deletes the root key from memory and every secret becomes unreadable until a new unseal.

**Auditing without leaking.** An audit log that records every secret it hands out would become the most valuable file in the company. Vault's [audit devices](https://developer.hashicorp.com/vault/docs/audit) by default write only "a keyed hash (HMAC-SHA256) of most string values". This is HMAC from the cryptography course: Vault holds the key, so an attacker with the log cannot test guesses, while an investigator can ask Vault for the HMAC of a known value and search the logs for it.

The same three ideas appear in every cloud secrets manager, run by the provider: the provider's KMS protects the storage, IAM policies decide access, and the cloud audit log (CloudTrail on AWS) records each `GetSecretValue`.

> **warn:** A vault concentrates risk. CircleCI was, in effect, a vault for its customers' deploy secrets. Narrow policies per workload, short-lived tokens, audit logs shipped elsewhere, the ability to seal fast, and a root of trust in a KMS or HSM are what make the concentration worth it.

> **tip:** Defender view. Detect: alert on a token reading many paths it never read before, on reads from new source addresses, on policy changes, and on audit devices being disabled. Respond: revoke the token and its leases (lesson 7), and if the vault itself may be compromised, seal it and plan a full rotation of what it held.

**Quiz:** A Vault cluster with the default Shamir seal reboots at 03:00 after a power cut. What happens to applications that read secrets from it?
A. Nothing: Vault unseals itself from its disk
B. They keep working from Vault's cache
C. Vault falls back to plaintext mode
D. Their reads fail until three share holders submit their shares

*Answer:* D. Their reads fail until three share holders submit their shares. A Shamir-sealed Vault forgets its root key on restart and waits for a quorum of humans. That is the security property and also the availability cost, which is why many deployments use auto unseal with a KMS or HSM.

**Quiz:** Why does Vault write an HMAC of secret values to its audit log rather than the values or their plain SHA-256 hash?
A. HMAC output is shorter
B. SHA-256 is broken
C. Plain values would leak secrets, and an unkeyed hash of a guessable secret can be brute-forced; HMAC needs Vault's key
D. HMAC can be decrypted by administrators

*Answer:* C. Plain values would leak secrets, and an unkeyed hash of a guessable secret can be brute-forced; HMAC needs Vault's key. Logs travel to many systems. An unkeyed hash of a low-entropy password can be cracked by hashing guesses; with HMAC the attacker would also need the key. HMAC is not encryption, so nobody decrypts it; investigators compute the HMAC of a known value and compare.

## Lesson 6: Splitting a key between people: Shamir's secret sharing

Someone has to protect the key that protects everything else. Adi Shamir (the S in RSA, then at MIT) put the dilemma in a 1979 paper [How to Share a Secret](https://web.mit.edu/6.857/OldStuff/Fall03/ref/Shamir-HowToShareASecret.pdf): "in order to protect the encryption key we need a different method (further encryptions change the problem rather than solve it)". One copy in one place is unreliable; many copies multiply the chance of a breach.

Shamir's answer is a **(k, n) threshold scheme**: split a secret D into n pieces so that any k of them rebuild D, and k minus 1 pieces leave D "completely undetermined (in the sense that all its possible values are equally likely)".

**The idea with tiny numbers.** Two points fix a straight line; three points fix a parabola. More generally, k points fix exactly one polynomial of degree k minus 1.

To split the secret 7 into 5 shares with threshold 3, choose a random parabola whose value at x = 0 is the secret: $q(x) = 7 + 4x + 2x^2$. Work modulo the prime 31 so no number grows large or leaks size hints. Hand out the points at x = 1 to 5: (1, 13), (2, 23), (3, 6), (4, 24), (5, 15). Each holder gets one point.

**Animation: Five shares of the secret 7 (threshold 3, modulo 31)**
1. Each holder gets one point on q(x) = 7 + 4x + 2x^2 mod 31. For example q(3) = 7 + 12 + 18 = 37, which is 6 mod 31.
2. Holders 1, 3 and 5 meet. Their three points fix one parabola; evaluating it at x = 0 gives 7.
3. Any other three work too: holders 2, 3 and 4 also rebuild 7. Losing two shares costs nothing.
4. Only holders 1 and 2? For every candidate secret there is exactly one parabola through (0, D), (1, 13) and (2, 23): D = 0, 7 and 20 all fit. Two shares say nothing.

**The precise rule.** To split D: pick random coefficients $a_1, \dots, a_{k-1}$ below a prime p larger than any possible secret, set $a_0 = D$, and give holder i the value $q(i)$. To rebuild from any k shares $(x_j, y_j)$, **Lagrange interpolation** (a formula for the unique polynomial through given points) evaluated at x = 0 gives:

$$
D = q(0) = \sum_{j=1}^{k} y_j \prod_{m \ne j} \frac{x_m}{x_m - x_j} \pmod p
$$
*Each term weights one share by a factor that depends only on which holders showed up. Division means multiplying by a modular inverse, which exists because p is prime.*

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
*A teaching implementation (run in Python 3; output shown is real). The coefficients come from the secrets module, the OS CSPRNG, as the cryptography course requires. The numerator uses -x_m and the denominator x_j - x_m, the same ratio as the formula above.*

**Why it is used for keys.** Shamir pointed out that with n = 2k - 1 you can lose k - 1 shares and still recover, while an attacker who steals k - 1 learns nothing: robustness and secrecy at once. Vault's unseal key (lesson 5) and the DNS root key ceremony's recovery shares (lesson 11) are both built on this idea.

> **warn:** Shamir protects a key at rest and forces a quorum to be present. It is not threshold signing: when the shares are combined, the whole key exists, at that moment, in one machine's memory. Do the combining inside the device that will use the key (an HSM, or Vault's own process), and use a vetted library rather than code like the teaching version above.

**Quiz:** A key is split 3-of-5. Two share holders collude. What can they learn about the key?
A. Two thirds of its bits
B. Nothing: every possible key is equally consistent with two shares
C. The key, if they also know the prime
D. Whether the key is even or odd

*Answer:* B. Nothing: every possible key is equally consistent with two shares. With k - 1 points, each candidate secret fits exactly one polynomial, so all values remain equally likely. The prime and the scheme are public (Kerckhoffs's principle); the security is in the random coefficients.

**Quiz:** With a 3-of-5 split, how many shares can be lost or destroyed before the key becomes unrecoverable?
A. Any 2 can be lost; losing a third makes it unrecoverable
B. None
C. 4
D. It is always recoverable from one share and the prime

*Answer:* A. Any 2 can be lost; losing a third makes it unrecoverable. Recovery needs any 3 of the 5, so up to 2 may be lost. Choosing k and n trades availability (lower k, higher n) against the number of people an attacker must compromise (higher k).

## Lesson 7: Dynamic secrets and leases: credentials that expire on their own

Picture a database password shared by 40 instances of a web app, rotated once a year if someone remembers. A leak exposes all 40 at once, logs cannot tell which instance used it, and rotating it risks breaking all of them.

A **dynamic secret** turns this around: the credential is created at the moment a consumer asks, is unique to that consumer, and deletes itself when its time is up. Vault's [database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases) "generates database credentials dynamically based on configured roles", so that "services that need to access a database no longer need to hardcode credentials".

Every dynamic secret comes with a **lease**: "metadata containing information such as a time duration, renewability, and more", according to Vault's [lease documentation](https://developer.hashicorp.com/vault/docs/concepts/lease). The duration is a **TTL** (time to live). When the lease expires, Vault revokes the credential, which for a database means dropping the user it created. Vault's documentation configures its example database role with a TTL of 1 hour and a maximum TTL of 24 hours. Those are example values, not defaults: a role that sets none inherits the mount or system default, 768 hours (32 days) unless changed, so always set both.

Two details matter in practice:

- **Renewal** asks for an increment measured "from the current time", not added to the end of the lease, and can never pass the maximum TTL.
- **Prefix revocation**: lease ids start with the path they came from, so `vault lease revoke -prefix aws/` kills every credential issued by one engine. The docs call it "very useful if there is an intrusion within a specific system".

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
username           v-vaultuse-my-role-x
```
*Example output from Vault's database secrets engine documentation. The username encodes where it came from, which is exactly what you want to see in database logs during an investigation.*

**Animation: Leases in miniature: issue, renew, expire (toy model)**
1. A toy lease table in minutes. Each issue creates a unique user and a lease that expires TTL minutes later, never past born + MAX_TTL.
2. Issued at t = 0, renewed at t = 50: the new expiry is 50 + 60 = 110, counted from now, not 60 + 60.
3. At t = 100 the credential still works. At t = 110 the sweep drops the user.
4. A second credential born at t = 110 is renewed every 50 minutes. Renewals stop helping at born + MAX_TTL = 350: whoever holds it, it dies then.

**Static roles** are the middle ground for databases that cannot have users created on the fly: Vault manages one existing database user and "automatically rotates passwords for the associated database user based on a configurable period of time or rotation schedule".

**The costs.** Vault is now on the request path: if it is down, new credentials cannot be issued. The database must let Vault create and drop users. Connection pools must cope with credentials that change. Teams usually start with static rotation for legacy systems and dynamic credentials for new ones.

> **tip:** Defender view. Detect: database users named after their Vault role (v-shop-...) make attribution easy; a dynamic user connecting from a host that never requested it means a stolen credential. Respond: revoke that lease, or the whole engine with -prefix during an intrusion. Prevent: keep TTLs as short as the app tolerates.

**Quiz:** An attacker copies a dynamic credential from an app's debug log. The app keeps renewing the lease every 50 minutes (TTL 1 h, max TTL 24 h). How long can the attacker use the copy?
A. At most 1 hour
B. Forever, because renewal resets the maximum
C. Not at all, because dynamic credentials are bound to the app's IP address
D. Until the lease reaches its 24-hour maximum or someone revokes it, because the app's renewals keep the same credential alive

*Answer:* D. Until the lease reaches its 24-hour maximum or someone revokes it, because the app's renewals keep the same credential alive. Renewal extends the same username and password, so the attacker benefits from it. The max TTL is the hard stop. Dynamic database credentials are not bound to a network address unless the database itself enforces that, so revoke the lease as soon as misuse is seen.

**Quiz:** A lease issued at 10:00 with a 60-minute TTL is renewed at 10:20 with an increment of 60 minutes. When does it now expire (max TTL far away)?
A. 11:00
B. 11:20
C. 12:00
D. 12:20

*Answer:* B. 11:20. Vault measures the increment from the time of renewal: 10:20 + 60 minutes = 11:20. That design lets a client shorten a lease it no longer needs.

## Lesson 8: Key hierarchies in KMS: envelope encryption and rotating the KEK

Cloud security and IAM showed envelope encryption in one call: KMS returns a fresh **data key** in plaintext and wrapped, you encrypt locally and store the wrapped copy beside the data. This lesson asks the follow-up questions: why layers at all, how many, and what "rotating the key" actually changes.

AWS's [KMS overview](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) states the problem: "If you encrypt your key, you need to protect its encryption key. Eventually, you must protect the highest level encryption key (known as a root key)". KMS keeps those top keys inside "FIPS 140-3 Security Level 3 validated hardware security modules", where "They never leave AWS KMS unencrypted" (lesson 10 covers HSMs).

Google's [envelope encryption guide](https://cloud.google.com/kms/docs/envelope-encryption) names the two layers you manage:

- A **DEK** (data encryption key) encrypts the data. Generate DEKs locally, "Generate a new DEK every time you write the data. This means you don't need to rotate the DEKs", never use one DEK for two users' data, and use AES-256 in GCM mode.
- A **KEK** (key encryption key) wraps DEKs. Store KEKs centrally in the KMS, and "Rotate keys regularly, and also after a suspected incident".

The point of the hierarchy is that the big, many, local keys (DEKs) never need a central round trip after creation, and the few, central keys (KEKs) never touch bulk data. Kubernetes uses the same pattern for its own secrets: its [KMS v2 provider](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/) derives a single-use DEK for every write from a seed that is "rotated whenever the KEK is rotated".

**Animation: A key hierarchy: rotate the top without touching the bottom**
1. Writing: each object gets its own DEK; the DEK is wrapped by KEK version 1 inside KMS, whose material is protected by HSM root keys. Only the small wrapped DEK sits beside each object.
2. Rotation: KMS adds new key material, version 2, under the same key id. New writes use v2. Version 1 is kept so every existing wrapped DEK still decrypts; nothing else changes.
3. Re-wrap (optional): unwrap each DEK with v1 and wrap it again with v2. Only the small wrapped keys (60 bytes each in the toy below) are rewritten; the megabytes of data are never decrypted.
4. Rotation is not revocation. Anyone still allowed to call Decrypt can unwrap old or new DEKs. If a principal is compromised, remove its permission; if a DEK leaked, re-encrypt that object under a new DEK.

**What KMS rotation really does.** AWS's [rotation guide](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html): with automatic rotation on, KMS "generates new cryptographic material for the KMS key every year" by default (365 days), or on a custom period, and you can also rotate on demand. The KMS key "is the same logical resource" afterwards; to decrypt, KMS "automatically chooses the correct key material". And the limit, in AWS's words: rotation "does not rotate the data keys that the KMS key generated or re-encrypt any data protected by the KMS key. Key rotation will not mitigate the effect of a compromised data key."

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
*Real output (Python cryptography library). Each wrapped DEK is 12 bytes of nonce + 32 bytes of key + 16 bytes of GCM tag = 60 bytes; three of them are 180. Each body is 12 + 1,000,000 + 16 bytes.*

**Predict:** A KEK was rotated last week. An attacker who stole an application's credentials, which include `kms:Decrypt` on that key, copies an object and its wrapped DEK today. Can they read it?

*Answer:* Yes. Rotation adds new key material but keeps the old material for decryption, and the attacker is not decrypting by themselves: they are **asking KMS**, with credentials KMS trusts. KMS picks the right version and returns the DEK.

The control that stops this is permission, not rotation: remove or narrow the compromised principal's `kms:Decrypt` (and watch CloudTrail for who called it, next lesson). Rotation limits how much ciphertext depends on one piece of key material; it does not change who may use the key.

> **key:** Two different jobs share the word rotation. Rotating a KEK limits the amount of data under one key version and, where the KMS allows it, lets old versions be retired (AWS KMS keeps old material as long as the key exists, which is safe only because it never leaves the HSMs). Revoking access (permissions, sessions, leases) is what stops a thief. Plan both.

**Quiz:** Following Google's DEK guidance, how often should you rotate a DEK?
A. Every 90 days
B. Whenever the KEK rotates
C. Never in place: generate a new DEK every time you write the data, so each DEK protects one write
D. Only after a breach

*Answer:* C. Never in place: generate a new DEK every time you write the data, so each DEK protects one write. A fresh DEK per write means there is no long-lived DEK to rotate. KEK rotation does not touch DEKs at all unless you re-wrap them, and re-wrapping changes the wrapping, not the DEK itself.

**Quiz:** Why is re-wrapping 1,000 objects after a KEK rotation cheap?
A. Only each object's small wrapped DEK is decrypted and re-encrypted; the object data stays as it is
B. KMS caches the plaintext data
C. AES-GCM ciphertext can be re-keyed without decryption
D. Re-wrapping happens on the client GPU

*Answer:* A. Only each object's small wrapped DEK is decrypted and re-encrypted; the object data stays as it is. Envelope encryption puts a layer between data and KEK. Changing the KEK version means rewriting a few dozen bytes per object, which is why hierarchies exist.

## Lesson 9: Binding and auditing every decrypt: encryption context and transit

A KMS turns "who can read this data?" into "who can call Decrypt on this key?", and logs every call. Two refinements make that much sharper: binding each ciphertext to what it is, and centralising encryption so applications never hold keys at all.

**Encryption context.** AWS KMS lets you attach an [encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html) to an encrypt call: "an optional set of non-secret key-value pairs". KMS uses it as **AAD** (additional authenticated data, the part of an AEAD input that is authenticated but not encrypted, from the cryptography course), so "the same encryption context is required to decrypt the data". It "appears in plaintext in AWS CloudTrail Logs", and key policies can require it with the `kms:EncryptionContext:` condition keys.

Tiny example: a multi-tenant app stores each tenant's wrapped DEK in its own database row. Mallory, a tenant who has found a bug that lets them edit their own row, copies Alice's wrapped DEK and Alice's encrypted record into it. Without context, the app asks KMS to unwrap that DEK and happily decrypts Alice's data for Mallory. With `{"tenant": "alice"}` bound at encryption time, the app's request for Mallory's row carries `{"tenant": "mallory"}`, taken from the logged-in user and not from the row, and decryption fails.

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
*Real output. The context is not secret and is not encrypted; it is authenticated. The GCM tag covers it, so a different context makes the tag check fail. Sorting the keys makes the bytes canonical, so the same context always produces the same AAD.*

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
*Fields from the example Decrypt record in AWS's documentation, trimmed. The defender reads: who (userIdentity), from where (sourceIPAddress), which key (keyId), which data (encryptionContext), when (eventTime). No plaintext appears, only the request about it.*

**Encryption as a service.** Vault's [transit engine](https://developer.hashicorp.com/vault/docs/secrets/transit) goes one step further: the application never sees a key. It sends plaintext and gets back ciphertext like `vault:v1:8SDd3WHD...`; "Vault doesn't store the data sent to the secrets engine". The `v1` names the key version, so after `transit/keys/my-key/rotate` new writes use v2 while old ciphertext still decrypts, and a `rewrap` call upgrades stored ciphertext without exposing plaintext to the caller. Setting `min_decryption_version` archives old versions so that found old ciphertext "can not be decrypted by most users".

**Deleting a key deletes the data.** AWS calls KMS key deletion "destructive and potentially dangerous": afterwards "you can no longer decrypt the data that was encrypted under that KMS key". It enforces a waiting period of 7 to 30 days (default 30), during which you can cancel. Used on purpose, destroying the only key is a way to make data unrecoverable everywhere at once, including in backups; used by an intruder, it is sabotage.

> **tip:** Defender view. Detect: a principal decrypting far more than its baseline, a new principal or source address calling Decrypt, Decrypt calls with unfamiliar encryption context, bursts of Decrypt errors, and any DisableKey, ScheduleKeyDeletion or key policy change. Respond: cancel deletion inside the waiting period, narrow the key policy, and revoke the caller's sessions.

**Quiz:** What does adding `{"tenant": "alice"}` as encryption context protect against?
A. Someone reading the context from the logs
B. Brute-forcing the KMS key
C. Replay of network traffic to KMS
D. A ciphertext or wrapped key being moved to another record and decrypted in the wrong place

*Answer:* D. A ciphertext or wrapped key being moved to another record and decrypted in the wrong place. The context is bound to the ciphertext as authenticated data, so decrypting it under a different context fails. It is deliberately not secret (it is logged in plaintext), and it does nothing about key strength or network replay.

**Quiz:** A Vault transit key is at version 4 with `min_decryption_version` set to 3. An attacker finds an old backup containing `vault:v1:...` ciphertext and a token allowed to call decrypt on that key. What happens?
A. Vault refuses: version 1 is below the minimum decryption version
B. Vault decrypts it with version 1
C. Vault re-wraps it to version 4 and returns plaintext
D. The ciphertext decrypts locally without Vault

*Answer:* A. Vault refuses: version 1 is below the minimum decryption version. Versions below min_decryption_version are archived and not used for decryption, which is the point: forgotten old ciphertext becomes unreadable to ordinary callers. Administrators can lower the minimum in an emergency.

## Lesson 10: HSMs and PKCS#11: keys that never leave the hardware

Every layer so far ends at "the KMS protects the top key". Inside the KMS, that job falls to an **HSM** (hardware security module): a hardened device that generates keys, stores them and performs operations with them inside its own boundary. You send data in and get a signature or ciphertext out; a key marked as non-extractable is never handed out in usable form.

The yardstick is **FIPS 140-3** (FIPS: Federal Information Processing Standard), NIST's [Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final), published in March 2019 and superseding FIPS 140-2. It defines "four increasing, qualitative levels of security", covering areas such as module interfaces, roles and authentication, physical security and management of sensitive parameters. AWS states its KMS keys are protected by "FIPS 140-3 Security Level 3 validated" HSMs; the DNS root key (next lesson) requires level 3 or higher.

**Choices in the cloud**, using Google Cloud KMS's [protection levels](https://cloud.google.com/kms/docs/protection-levels) as the map:

- **Software**: operations in software, using a module with FIPS 140-3 Level 1 validated primitives. Cheapest.
- **HSM**: keys stored in Google-owned multi-tenant HSMs, used through the same API.
- **Single-tenant HSM**: HSMs dedicated to one customer.
- **External**: keys generated and stored in your own external key manager, reached over the internet or a private network; Cloud KMS stores only a path to the key and some additional material.

AWS has the same spread: KMS (HSMs behind an API) and CloudHSM, HSMs your code calls directly through standard interfaces; AWS's CloudHSM library implements PKCS#11 version 2.40.

**PKCS#11.** PKCS stands for Public-Key Cryptography Standards. Number 11, now a standard of OASIS, a standards consortium (version 3.2, June 2026), has the full title Cryptographic Token Interface and specifies an API called **Cryptoki** "for devices that hold cryptographic information and perform cryptographic functions". Cryptoki "isolates an application from the details of the cryptographic device", so the same code drives a USB token, a network HSM or a software stand-in. Its vocabulary:

- **Slot**: "A logical reader that potentially contains a token".
- **Token**: "The logical view of a cryptographic device".
- **Session**: "A logical connection between an application and a token"; a user logs in to it with a PIN, and a separate SO (Security Officer) role administers the token.
- **Object**: data, a certificate or a key, described by attributes. The value "cannot be revealed" in plaintext if `CKA_SENSITIVE` is true or `CKA_EXTRACTABLE` is false, and `CKA_SENSITIVE` can be switched from false to true but never back; only `CKA_EXTRACTABLE` false also stops the key leaving the device wrapped under another key, so a sensitive but extractable key can still be exported.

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
*Real run against SoftHSM v2, an open-source software token with a PKCS#11 interface (born in the OpenDNSSEC project), via the python-pkcs11 library. 32 bytes = 16 of plaintext + a 16-byte GCM tag. A software token has no tamper protection; the API and the refusal match real hardware.*

**What an HSM does not do.** It stops key **theft**, not key **misuse**. Whoever holds a logged-in session (the PIN, or the application server itself) can ask for as many signatures or decryptions as they like. An intruder on a code-signing server cannot copy the signing key, but can sign malware while they are there. So the controls around an HSM matter as much as the box: one key per application and purpose, the fewest possible callers, rate limits, and a log of every operation.

The Cyber Safety Review Board (lesson 13) lists "storage of keys in segmented and isolated key systems (e.g., hardware security modules [HSMs] or similar)" among cloud providers' best practices. The reason is simple: a key held in ordinary process memory can end up anywhere that memory goes, such as crash dumps, core files and swap.

> **warn:** Long-lived public-key pairs in HSMs are exactly what post-quantum migration is about. NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable RSA, finite-field Diffie-Hellman and elliptic-curve algorithms after 2030 and disallows them after 2035. AWS KMS already lists key specs for ML-DSA (Module-Lattice-Based Digital Signature Algorithm, FIPS 204) and ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism, FIPS 203). Inventory which signing and wrapping keys must outlive 2030.

> **tip:** Defender view. Prevent: generate keys inside the HSM as non-extractable; split the SO and user roles between different people. Detect: alert on operation volume or callers outside baseline, failed logins to the token, and any attempt to export or wrap a key. Respond: if the host was compromised, assume everything it could sign or decrypt during the window was, and rotate to a new key.

**Quiz:** An attacker gets root on a server whose TLS private key is a non-extractable key in an HSM. Which statement is true?
A. The attacker can copy the private key file and use it from elsewhere
B. The HSM detects the intrusion and erases the key
C. The attacker can make the HSM sign handshakes while they control the server, but cannot take the key with them
D. The attacker can read the key with C_GetAttributeValue as root

*Answer:* C. The attacker can make the HSM sign handshakes while they control the server, but cannot take the key with them. Non-extractable keys cannot be read out even by a privileged caller, so access ends when the attacker loses the server. Until then they can use the HSM as an oracle. HSMs do not see host compromise; tamper responses protect the device itself.

**Quiz:** In PKCS#11, a key object has `CKA_SENSITIVE` set to true. An administrator wants to set it back to false to back the key up in plaintext. What does the standard allow?
A. Any SO can change it back
B. It can be changed only during a key ceremony
C. It cannot be changed from true to false
D. Only on removable tokens

*Answer:* C. It cannot be changed from true to false. The specification says the attribute can be changed from false to true but not the other way, and CKA_ALWAYS_SENSITIVE records whether it was ever false. Backups of such keys go through wrapping by another key, never plaintext export.

## Lesson 11: Key ceremonies: the DNS root key and multi-person control

Some keys are so valuable that no single person may ever use them alone, and the world needs evidence of how they were handled. For those, organisations hold a **key ceremony**: a scripted, witnessed and recorded procedure for generating, using or retiring the key, with several people each holding only part of what is needed.

The most public example signs the root of the Domain Name System. **DNSSEC** (Domain Name System Security Extensions) is a set of IETF (Internet Engineering Task Force) specifications "for adding origin authentication and data integrity" to DNS. At the top sits the root zone **KSK** (key signing key). It does not sign DNS records directly; it signs a set of **ZSKs** (zone signing keys) that do.

The KSK is operated by PTI (Public Technical Identifiers), an affiliate of ICANN (the Internet Corporation for Assigned Names and Numbers) that provides the IANA (Internet Assigned Numbers Authority) functions, which "coordinate the Internet's globally unique identifiers". According to IANA's [ceremonies page](https://www.iana.org/dnssec/ceremonies), ceremonies "are usually conducted four times a year"; in a typical one, "the KSK is used to sign a set of operational ZSKs that will be used for a three month period". Members of the DNS community serve as **TCRs** (Trusted Community Representatives) in two roles, Crypto Officers and Recovery Key Share Holders; people affiliated with PTI, ICANN or Verisign (the company that maintains the root zone file) may not.

The ceremony list reads like a key's whole life: "Generate KSK-2017", "Delete KSK-2010; Destroy HSMs 1&2", "Generate KSK-2024", "Generate KSK-2027", "Zeroize HSMs" (erase all key material in them).

The [DNSSEC Practice Statement](https://www.iana.org/dnssec/procedures/ksk-operator/ksk-dps-20261007.html) for the root KSK spells out the controls:

- HSMs "shall meet either FIPS 140-2 or FIPS 140-3, at level 3 or higher".
- Activating an HSM "requires three out of seven Crypto Officers" to retrieve activation material from safe deposit boxes, and opening any of those boxes needs three of seven Crypto Officers present.
- Rebuilding the storage master key that protects the application keys "requires five out of seven Recovery Key Share Holders": a threshold scheme like lesson 6, for disaster recovery.
- HSMs are kept in "tamper-evident bags, locked safes, cabinets, or containers"; areas use dual access control with two-factor authentication; physical access "is automatically logged and video recorded"; audit logs are reviewed, including checks that they were not tampered with.

**Animation: Root KSK ceremony: no single person can use the key**
1. At rest: the KSK lives only inside HSMs in a safe, in a tamper-evident bag. Activation material sits in safe deposit boxes that open only with three of seven Crypto Officers present.
2. Ceremony day: three of seven Crypto Officers retrieve activation credentials, watched by witnesses, in rooms where physical access is logged and video recorded.
3. The activated HSM signs the next quarter's ZSK set. The signed keys leave the room; the KSK never does.
4. Disaster recovery is a different quorum: five of seven Recovery Key Share Holders can rebuild the storage master key. Different people, different threshold, so no small group can both activate and recover.

**Scaling it down.** Most organisations will never run a ceremony for the internet, but the same ingredients protect a company's root certificate authority, a code-signing key or the unseal shares of its vault: keys generated inside an HSM, an M-of-N quorum (any M of N people) to activate, separate people for use and for recovery, a written script followed step by step, independent witnesses, and a signed record kept afterwards. The value is not the theatre but the evidence: later, anyone can check that the key was never in one person's hands.

> **key:** Multi-person control turns "trust this administrator" into "trust that M of these N people did not all collude", and a recorded ceremony turns it into something auditors and outsiders can verify.

**Quiz:** Why does the root KSK use 3 of 7 Crypto Officers rather than 1 of 1 or 7 of 7?
A. 3 of 7 is required by FIPS 140-3
B. 7 of 7 would be too slow for the HSM
C. Shamir's scheme only supports odd thresholds
D. 1 of 1 lets one person misuse the key and 7 of 7 fails if anyone is ill; 3 of 7 needs collusion yet tolerates four absentees

*Answer:* D. 1 of 1 lets one person misuse the key and 7 of 7 fails if anyone is ill; 3 of 7 needs collusion yet tolerates four absentees. Threshold choice balances security (people needed to misuse) against availability (people who can be missing). FIPS 140-3 sets module requirements, not quorum sizes, and Shamir's scheme works for any k up to n.

**Quiz:** Which control in the root KSK design stops the same small group from both activating the HSM and restoring its keys elsewhere?
A. Separate roles with separate quorums: Crypto Officers activate, Recovery Key Share Holders restore
B. Tamper-evident bags
C. Quarterly ceremonies
D. FIPS level 3 HSMs

*Answer:* A. Separate roles with separate quorums: Crypto Officers activate, Recovery Key Share Holders restore. Separation of duties: the people who can switch the key on are not the people who can rebuild it, so an attacker must corrupt both groups. The other controls protect the hardware and the schedule.

## Lesson 12: Rotation without outages: overlap, versions and staged labels

Rotating a secret means replacing it with a new one and retiring the old. Done naively (change the password, then update the apps) it creates a gap in which the only valid credential is one the apps do not have yet: an outage. Fear of that outage is why so many secrets are never rotated; GitGuardian's 2026 report puts it bluntly: "Teams can't rotate secrets without risking production outages, so they don't."

How often? NIST [SP 800-57 Part 1](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final), the US guide to key management, defines the **cryptoperiod** as "the time span during which a specific key is authorized for use" and suggests ranges per key type. It also warns that short cryptoperiods "may be counter-productive, particularly where denial-of-service is the paramount concern and there is a significant potential for error in the re-keying" process, and that frequent manual key changes can increase risk. The answer is automation, not avoidance.

**Animation: SP 800-57 suggested maximum usage periods, in years (Table 1)**
1. Upper ends of the suggested originator-usage periods: private signature keys 1 to 3 years, symmetric data-encryption and key-wrapping keys under 2, master or key-derivation keys about 1, private authentication keys 1 to 2.
2. Ephemeral key-agreement keys live for one key-agreement transaction, shown as 0 years. The more often a key is used and the more it protects, the shorter its period should be.

**The rule that prevents outages: overlap.** There must never be a moment when the credential a consumer holds is invalid. So every safe rotation has three steps:

1. **Add** the new credential while the old one still works. Both are valid.
2. **Switch** every consumer to the new one, and check.
3. **Retire** the old one only after nothing uses it.

For **signing keys** this means: publish the new verification key under a new key id (`kid`) first, start signing with it, keep accepting the old key until every token it signed has expired, then remove it. Verifiers that look up keys by `kid` never see a gap.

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
*Real output. HMAC keeps the example short; the same kid lookup applies to public signature keys published in a JWKS (JSON Web Key Set). Retire only after the longest-lived old token has expired, or old tokens fail exactly as the last line shows.*

**For database passwords**, AWS Secrets Manager offers [two strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html). **Single user** changes one user's password; there is "a short period of time between when the password in the database changes and when the secret is updated", during which connections can be refused, so clients need retries. **Alternating users** keeps two database users and changes the one not currently in use, so "After rotation, both user and user_clone credentials are valid": overlap built in.

A [rotation function](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_lambda-functions.html) runs four steps, tracked with staging labels: `createSecret` stores a new version labelled `AWSPENDING`; `setSecret` changes the credential in the database; `testSecret` logs in with the pending version; `finishSecret` moves `AWSCURRENT` to it, and the previous version gets `AWSPREVIOUS` "so that you retain the last known good version".

> **warn:** Rotation that nobody watches fails silently. Alert on rotation failures, on keys older than their cryptoperiod, and on authentication failures right after a rotation (a consumer that missed the switch). The Storm-0558 key in the next lesson survived because rotation had stopped and nothing alerted on its age.

**Quiz:** With single-user rotation of a database password, what failure should clients be built to tolerate?
A. A permanent lockout of the database user
B. A brief window where the database already has the new password but the app still holds the old one, so a connection attempt is refused and must be retried
C. The secret being deleted
D. Two passwords being valid forever

*Answer:* B. A brief window where the database already has the new password but the app still holds the old one, so a connection attempt is refused and must be retried. AWS documents this short gap and recommends a retry strategy. Alternating users removes the gap by always leaving one valid, unchanged user.

**Quiz:** In the overlap timeline, when is it safe to remove k1 from the verifiers' key set?
A. As soon as k2 is published
B. As soon as signing switches to k2
C. Once the last token signed with k1 has expired
D. Never; old keys must be kept forever

*Answer:* C. Once the last token signed with k1 has expired. Tokens signed by k1 keep arriving until they expire. Removing k1 earlier rejects valid tokens (an outage); keeping it forever means a stolen k1 works forever, which is the Storm-0558 failure.

## Lesson 13: Case: Storm-0558 and a signing key that should have died in 2021

In May and June 2023, a threat actor Microsoft named **Storm-0558** (Microsoft's temporary label for a developing cluster of activity: Storm plus a four-digit number), assessed to be affiliated with the People's Republic of China, read the Exchange Online mailboxes of 22 organisations and over 500 individuals, including the US Commerce Secretary. The US **CSRB** (Cyber Safety Review Board, which reviews major cyber incidents) published its [review](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf), dated 20 March 2024. The actor downloaded about 60,000 emails from the State Department alone.

The access tokens were genuine-looking because they were **signed with a real Microsoft key**: an MSA (Microsoft Services Account) consumer signing key created in 2016. This lesson reads the CSRB report as a key-management failure.

What the CSRB found about the key itself:

- The 2016 key "was originally intended to be retired in March 2021, but its removal was delayed".
- The consumer MSA system "had no process for automated signing key rotation or deactivation". Microsoft rotated consumer keys "infrequently and manually until it stopped the rotation entirely in 2021 following a major cloud outage linked to the manual rotation process".
- Microsoft "neither had, nor created, an automated alerting system" for "the age of active signing keys".
- A validation flaw let the consumer key's tokens be accepted for enterprise mail: a common endpoint listed both consumer and enterprise keys, and the SDKs (software development kits, the libraries apps use to validate tokens) were not updated to tell them apart.

The Board's summary: if rotation had not been paused, if it had been automated, or if aging keys had raised alerts, "the 2016 MSA key would not have been valid in 2023".

**Animation: Storm-0558: the life of one signing key (years since 2016)**
1. 2016: the MSA consumer signing key is created. Consumer keys are rotated manually and infrequently.
2. 2021: planned retirement (March) is delayed, and after an outage linked to manual rotation, rotation stops entirely. Nothing alerts on the key's age. The CSRB does not give the month rotation stopped.
3. May and June 2023: forged tokens open enterprise mailboxes. State detects on 15 June; Microsoft invalidates the key on 24 June. Widths of the short blocks are widened to be visible.
4. March 2024: the CSRB report. How the key was stolen is still unknown.

**The crash dump that was not found.** In September 2023 Microsoft published a blog saying the most probable path was a 2021 crash dump, a snapshot of a crashed process's memory, that contained the key and was moved out of the isolated signing environment. The CSRB reports that Microsoft soon realised it had found "no evidence of a crash dump containing the 2016 MSA key material", and corrected the blog on 12 March 2024. As of the report, "Microsoft does not know how or when Storm-0558 obtained the signing key."

Whether or not that path was the real one, it is a real class of leak: any key that exists in ordinary process memory can end up in dumps, core files, swap and debugging tools. That is the argument for keeping signing keys inside an HSM, where no process ever holds the bytes.

**The CSRB's best practices for cloud providers**, each one a lesson in this course: "automated regular key rotation" (lesson 12); "storage of keys in segmented and isolated key systems (e.g., hardware security modules [HSMs] or similar)" (lesson 10); "limiting scope of keys (e.g., to individual customers in some cases)" (lesson 10's one key per application and purpose); "use of stateful token validation" (checking tokens against a record of what was actually issued); detection of forged tokens; and "tokens bound to particular operations or sessions rather than broad bearer tokens" (lesson 1's bearer problem).

The deepest lesson is the outage. Manual rotation broke production once, so rotation stopped. The fix is not braver humans but rotation that is automatic, overlapping and rehearsed, so it can run every time.

> **key:** A signing key's real lifetime is not what the plan says but what the system enforces. Enforce expiry in code, alert on key age, and treat "we paused rotation" as a security incident with an owner and a deadline.

> **tip:** Defender view. Detect: log the key id (kid) of every accepted token and alert on retired or unexpected kids. Because the 2016 key was supposed to be inactive, Microsoft's systems should have signed nothing with it, so every token it signed marked attacker activity. Respond: invalidate the key, then hunt for every token it signed.

**Quiz:** Which single control would most directly have made the stolen 2016 key useless by 2023?
A. Automated rotation with enforced retirement, so the key stopped being trusted after its planned 2021 retirement
B. Longer RSA keys
C. Multi-factor authentication for users
D. Encrypting the mailboxes at rest

*Answer:* A. Automated rotation with enforced retirement, so the key stopped being trusted after its planned 2021 retirement. The key was valid only because retirement was delayed and rotation stopped. MFA protects user logins, but forged tokens bypass the login entirely; key length does not help against theft; at-rest encryption does not stop an authorised-looking reader.

**Quiz:** Microsoft's September 2023 blog said the key most probably leaked through a crash dump. What does the CSRB report say about that?
A. It confirmed the crash dump with logs
B. The key was brute-forced
C. An insider was identified
D. Microsoft found no crash dump containing the key, corrected the blog in March 2024, and still does not know how the key was obtained

*Answer:* D. Microsoft found no crash dump containing the key, corrected the blog in March 2024, and still does not know how the key was obtained. The Board found no evidence for the crash dump theory and criticised the delay in correcting it. The lesson for responders: say what you know, label hypotheses as hypotheses, and correct public statements quickly.

## Lesson 14: The end state: workload identity instead of stored secrets

Every vault has a first-secret problem. To read secrets, an app must log in to the vault. With what? If the answer is a token stored in the app's config, you have moved the secret, not removed it. The OWASP CI/CD Security Cheat Sheet's advice for pipelines is to "Avoid static bootstrap credentials" and use short-lived OIDC tokens with workload identity federation instead.

The way out is to let the **platform vouch for the workload**. The platform already knows which code it is running: the cloud knows which instance a request comes from, Kubernetes knows which pod and service account, the CI system knows which repository and branch. Cloud security and IAM showed the pattern for CI (OIDC to STS) and pods (IRSA). Vault accepts the same evidence: its [Kubernetes auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes) logs a pod in with its service account token, which Vault checks by asking Kubernetes' TokenReview API whether the token is genuine and current.

**SPIFFE** (the Secure Production Identity Framework for Everyone) is an open standard for doing this everywhere, not only in one cloud. Its [concepts page](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) defines:

- A **SPIFFE ID**: a URI (Uniform Resource Identifier) naming a workload, such as `spiffe://acme.com/billing/payments`: a **trust domain** (the trust root, such as an organisation) plus a path.
- An **SVID** (SPIFFE Verifiable Identity Document): the document proving that ID: an X.509 certificate (the certificate format TLS uses) or a JWT. X.509-SVIDs are preferred: JWTs "are susceptible to replay attacks".
- The **Workload API**: a local endpoint handing a workload its SVID and private key. It "does not require that a calling workload have any knowledge of its own identity, or possess any authentication token", so "your application need not co-deploy any authentication secrets". And "all private keys (and corresponding certificates) are short lived, rotated frequently and automatically".

SPIRE (SPIFFE Runtime Environment) attests workloads and issues SVIDs.

**Animation: Two services authenticate with no stored secret (SPIFFE)**
1. The agent on each node first proves to the server which machine it is (node attestation). No password is installed by hand.
2. The payments workload starts and calls the local Workload API. The agent identifies the calling process from what the platform reports about it (workload attestation), not from anything the process presents.
3. The agent returns a short-lived X.509-SVID for spiffe://acme.com/billing/payments, its private key and the trust bundle (the CA certificates used to check other SVIDs). Before it expires, a fresh one arrives automatically.
4. Payments calls the ledger over mTLS (mutual TLS: both sides present certificates). Each side checks the other's SVID against the trust bundle and authorizes by SPIFFE ID. Nothing in either service's config could be copied and reused for long.
5. The same identity can be exchanged for cloud credentials or Vault access through OIDC federation, so even third-party secrets are fetched by identity, not by a stored token.

**A ladder, not a switch.** Real systems climb in steps, and each step shrinks one factor from lesson 1:

1. Hard-coded in source (CWE-798): every copy of the code is a copy of the key.
2. Injected at runtime from config or environment: out of git, still long-lived.
3. Static secret in a vault: one copy, access-controlled, audited, rotatable.
4. Dynamic secret from a vault: unique per consumer, expires on its own.
5. Workload identity: no stored secret; short-lived credentials issued to proven identities.

Some secrets never reach step 5: an API key for a SaaS product that offers no federation, a root CA key, an HSM PIN. Keep those in a vault, rotate them, scan for them, and protect the very top with HSMs and ceremonies.

> **key:** The best secret is one that does not exist at rest. Where one must exist, make it short-lived, unique to one consumer, held in one audited place and rotated automatically with overlap.

> **tip:** Defender view. Detect: log every SVID or token issuance with the identity it was issued to; alert on a workload asking for an identity it never had, on attestation failures, and on identities used from unexpected nodes. Prevent: federation moves trust rather than removing it, so guard the issuer's signing key and make each cloud role check exactly which repository, branch or service account may assume it. Respond: revoke the registration entry, and because SVIDs are short-lived, a stolen one expires soon on its own.

**Quiz:** A team moves an app's database password from its Git repository into a Vault secret, but the app logs in to Vault with a long-lived Vault token stored in its config file. What has improved and what has not?
A. Nothing improved
B. Everything is solved because Vault encrypts its storage
C. The password is out of Git, audited and rotatable, but the bootstrap token is now the long-lived secret to protect; platform identity would remove it
D. It is worse because Vault is a single point of failure

*Answer:* C. The password is out of Git, audited and rotatable, but the bootstrap token is now the long-lived secret to protect; platform identity would remove it. Moving to a vault shrinks copies and adds audit and rotation, but the first secret just moved. Logging in with platform identity (Kubernetes, cloud or SPIFFE) removes the stored bootstrap token.

**Quiz:** Why does SPIFFE prefer X.509-SVIDs over JWT-SVIDs where possible?
A. JWTs cannot carry a SPIFFE ID
B. A JWT captured in transit can be replayed to impersonate the workload, while an X.509-SVID proves possession of a private key in a TLS handshake
C. X.509 certificates never expire
D. JWTs need a vault

*Answer:* B. A JWT captured in transit can be replayed to impersonate the workload, while an X.509-SVID proves possession of a private key in a TLS handshake. The SPIFFE concepts page says tokens are susceptible to replay; with X.509 the private key never travels. JWT-SVIDs still exist for cases such as an application-layer (L7) proxy sitting between workloads.

**Practise legally.** Only test systems you own or have written permission to test. Good places for this course:

- [OWASP WrongSecrets](https://github.com/OWASP/wrongsecrets): a deliberately vulnerable app "packed with real life examples of how to not store secrets", from Docker images to Kubernetes, Vault and cloud setups. Find the secrets, then fix how each is stored.
- [Vault tutorials](https://developer.hashicorp.com/vault/tutorials/get-started): run a dev server on your laptop and try policies, dynamic database credentials and transit.
- [flAWS](http://flaws.cloud/) and [flAWS 2](http://flaws2.cloud/): AWS levels about leaked keys and their consequences, with a defender path.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon's free practice platform, including cryptography challenges.

Run gitleaks or TruffleHog against your own repositories' full history, and only against repositories you own.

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
