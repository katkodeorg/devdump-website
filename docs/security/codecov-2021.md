# Codecov Bash Uploader compromise

A credential left in a layer of Codecov's public Docker image let an attacker edit the Bash Uploader script that CI pipelines downloaded on every run, so for two months it quietly sent customers' CI environment variables, secrets included, to the attacker.

## Affected

CI pipelines that ran Codecov's Bash Uploader between 31 January and 1 April 2021, including through the Codecov GitHub Action, CircleCI Orb and Bitrise Step; self-hosted Codecov was very unlikely to be affected.

## Story

Codecov is a code coverage service. To send coverage reports, many projects added one step to their continuous integration (CI) pipeline: download Codecov's Bash Uploader script from `codecov.io/bash` and run it. The same script sat inside Codecov's GitHub Action, CircleCI Orb and Bitrise Step.

On 1 April 2021 a customer who checked the script's SHA256 checksum before running it noticed that it did not match the checksum Codecov published on GitHub, and reported it to Codecov's security address. Codecov found that from 31 January someone had been periodically altering the script, adding one line that sent the job's environment to a server outside Codecov.

Codecov disclosed on 15 April and emailed affected users. Because CI environments hold the keys to everything a pipeline touches (cloud accounts, package registries, signing keys, source code), the incident spread into a series of downstream notices. HashiCorp, for example, found that its GPG key for signing release checksums had been exposed and rotated it.

## How it worked

Two weaknesses lined up.

**How the attacker got write access.** Codecov's post-mortem says the attacker extracted an HMAC key for a Google Cloud Storage service account from an *intermediate layer* of Codecov's public self-hosted Docker image. A Docker image is a stack of layers, one per build step, and a public image ships those layers, so a secret present in any of them can be read by whoever pulls the image. That key could write to the storage bucket that served the Bash Uploader.

**Why that was enough.** The common usage was to fetch the script fresh on every CI run and execute it immediately, so a change on the server reached every pipeline on its next run without any release, review or version bump. The script also runs inside the job, with the same environment variables the build uses: tokens, keys and passwords.

The attacker's change, as Codecov published it, collected the output of `git remote -v` (the repository URL) and `env` (every environment variable) and posted them to a third-party server. Codecov counted 108 windows of time between 31 January and 1 April when the altered script was being served, and said that was the only change ever made to it.

A checksum had been available all along, but Codecov admits it had not properly documented how to use it.

## Timeline

- 2021-01-31: First unauthorised alteration of the Bash Uploader script; changes continue periodically until 1 April.
- 2021-04-01: A customer reports that the script's SHA256 does not match the checksum published on GitHub. Codecov removes the change and secures the script.
- 2021-04-15: Codecov publishes its security update and emails affected users, advising them to treat CI credentials as exposed.
- 2021-04-23: HashiCorp publishes HCSEC-2021-12: its release-signing GPG key was exposed through CI and has been rotated.
- 2021-04-29: Codecov adds in-app notices naming affected repositories and the names of potentially leaked environment variables.
- 2021-06-08: Codecov publishes its post-mortem naming the Docker image layer key as the root cause.

## Impact

Any secret passed into a CI job that ran the altered script during those windows should be treated as exposed, along with whatever those secrets unlock. Codecov said it obtained a redacted set of environment variables that had been compromised and evidence of how some were used, and showed affected customers the variable names in its app.

Public downstream notices followed. HashiCorp found that the GPG private key it used to sign the SHA256SUM files for its product downloads had been exposed. It found no evidence of misuse but revoked the key, published a new one, re-signed existing releases and shipped Terraform patch releases that trust the new key. GitGuardian counts Twilio, Rapid7 and Confluent among the other companies that published statements. Codecov did not publish a count of affected customers, so none is given here.

## Fix

Codecov's own fixes, per its post-mortem:

- revoked the stolen key and audited and rotated all production keys;
- rebuilt all public Docker images as squashed or multi-stage builds and removed the old images, so intermediate layers no longer carry secrets;
- added alerts on any change to the hosted uploader;
- documented checksum verification properly, and replaced the Bash Uploader with a signed binary that can be verified with GPG and SHASUM.

For customers the advice was to run `env` in the same CI step to see which variables the script could read, then revoke and reissue anything sensitive and audit its use. Longer term: give CI jobs short-lived, least-privilege credentials, and keep production secrets out of steps that run third-party code.

## Detection

The attack was caught by a customer doing exactly what the safe pattern requires: **verifying the checksum** before running the script. For two months nothing else noticed.

Defenders can apply the same idea more widely. Verify signatures or checksums of every tool a pipeline downloads, or vendor a pinned copy. Monitor outbound network traffic from CI runners, since an unexpected destination receiving a POST is a strong signal. Alert on changes to anything you distribute: Codecov added change alerts on the storage bucket afterwards. And scan published images layer by layer for secrets, not just the final file system.

## Lessons

- Never pipe a script from the network straight into a shell in CI. Pin it, verify it, or vendor it.
- Docker layers keep what earlier steps wrote. Build public images multi-stage or squashed, and never bake secrets in.
- CI jobs hold the keys to production and releases. Give each job the fewest, shortest-lived credentials it needs.
- Publishing a checksum only helps if users are shown how to check it.
- When a CI tool is compromised, rotate every secret it could read, including signing keys.

## Sources

- [Codecov: Bash Uploader Security Update](https://about.codecov.io/security-update/)
- [Codecov: Post-Mortem / Root Cause Analysis (April 2021)](https://about.codecov.io/apr-2021-post-mortem/)
- [Codecov docs: The Codecov CLI, integrity checking the uploader](https://docs.codecov.com/docs/codecov-uploader)
- [HashiCorp HCSEC-2021-12: Codecov security event and HashiCorp GPG key exposure](https://discuss.hashicorp.com/t/hcsec-2021-12-codecov-security-event-and-hashicorp-gpg-key-exposure/23512)
- [GitGuardian: Codecov supply chain attack breakdown](https://blog.gitguardian.com/codecov-supply-chain-breach/)
- [CNCF TAG Security: Catalog of supply chain compromises, Codecov](https://tag-security.cncf.io/community/catalog/compromises/2021/codecov/)
