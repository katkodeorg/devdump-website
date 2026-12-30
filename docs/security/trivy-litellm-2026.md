# Trivy compromise to LiteLLM backdoor

Attackers who kept access after an earlier breach of the Trivy security scanner shipped a malicious Trivy release and rewrote its GitHub Action tags. The scanner then stole LiteLLM's PyPI token in CI, and two backdoored LiteLLM releases followed.

## Affected

Trivy v0.69.4 (binaries and images) and Docker Hub images 0.69.5 and 0.69.6; trivy-action and setup-trivy referenced by tag; litellm 1.82.7 and 1.82.8 on PyPI (24 March 2026).

## Story

Trivy is Aqua Security's open source vulnerability scanner, and many projects run it in their CI pipelines through the `trivy-action` GitHub Action. LiteLLM is a popular Python library and proxy that puts many LLM providers behind one API; Snyk notes it is downloaded roughly 3.4 million times a day.

Aqua's advisory says the incident continued an attack that began in late February 2026. After the first disclosure on 1 March, Aqua rotated credentials, but not all at once, and the attacker could have used a still-valid token to capture the new secrets. On 19 March the attacker used compromised credentials to publish a malicious Trivy v0.69.4, force-push 76 of 77 version tags of `trivy-action` and all 7 tags of `setup-trivy` to credential-stealing code. The actor called itself TeamPCP.

LiteLLM's CI ran Trivy in its security scanning step. On 24 March two LiteLLM versions appeared on PyPI that had never gone through LiteLLM's own CI. LiteLLM believes the compromise came from the Trivy dependency in that workflow, which exposed its PyPI publishing credentials. Callum McMahon at FutureSearch found the second release when a transitive install of litellm made their machine run out of memory, and the report spread within the hour.

## How it worked

**Stage 1: a CI workflow that ran outsiders' code with secrets.** Snyk's timeline traces the original breach to a **Pwn Request** against Trivy's CI in late February: a `pull_request_target` workflow, which runs with the base repository's secrets even for pull requests from forks, was exploited to steal the credentials of the project's bot account.

**Stage 2: moving tags.** A Git tag such as `0.34.0` is just a pointer to a commit, and anyone with write access can move it. Workflows that reference `aquasecurity/trivy-action@0.34.0` run whatever commit the tag points to today. After the force-push, they ran a script that, according to Aqua, read the GitHub Actions runner's process memory to extract secrets, swept dozens of file paths for SSH, cloud and Kubernetes credentials, encrypted the haul and sent it out, before running the real scan. The poisoned Trivy binary ran a similar stealer alongside the real scanner, per Wiz.

**Stage 3: a stolen publishing token.** According to Snyk, LiteLLM's CI pulled Trivy from apt without pinning a version, so it received the poisoned one, and the job exposed the `PYPI_PUBLISH` token, which was then used to upload litellm 1.82.7 and 1.82.8 directly to PyPI.

**Stage 4: code that runs at Python startup.** 1.82.7 hid its payload in `proxy_server.py`, which runs when the proxy module is imported. 1.82.8 added `litellm_init.pth` to `site-packages`. Python processes `.pth` files at every interpreter start, so the stealer ran whenever any Python process started, with no import of litellm at all. Because the payload started a new Python process, which ran the `.pth` file again, it also acted as an accidental fork bomb, which is how it was noticed.

## Timeline

- 2026-02: Late February: a Pwn Request against Trivy's CI exploits a pull_request_target workflow to steal the project bot's credentials (Snyk's timeline).
- 2026-03-01: First disclosure of the Trivy incident; credential rotation follows but is not atomic, leaving the attacker a window to keep access (Aqua).
- 2026-03-19: Malicious Trivy v0.69.4 is released; 76 of 77 trivy-action tags and all 7 setup-trivy tags are force-pushed to credential-stealing code.
- 2026-03-22: Malicious Trivy images 0.69.5 and 0.69.6 are pushed directly to Docker Hub with separately compromised credentials.
- 2026-03-23: Checkmarx's KICS GitHub Action is compromised in a parallel attack, per Snyk and Wiz.
- 2026-03-24: litellm 1.82.7 (10:39 UTC) and 1.82.8 (10:52 UTC, with the .pth file) are uploaded to PyPI; PyPI quarantines the project.
- 2026-03-30: LiteLLM releases v1.83.0 from a rebuilt CI/CD pipeline with isolated environments and stronger release gates.

## Impact

On the Trivy side, any workflow that ran trivy-action or setup-trivy by tag during the exposure window, or ran Trivy v0.69.4, may have sent its CI secrets to the attacker. Aqua's advice was to treat every secret reachable from such a pipeline as exposed. Wiz reports the attacker also stole further Aqua credentials and published internal Aqua repositories.

On the LiteLLM side, LiteLLM says the packages were live from 10:39 UTC for about 40 minutes before PyPI quarantined them; Snyk gives about three hours, and LiteLLM's own exposure guidance covers installs up to 16:00 UTC. The stealer collected SSH keys, cloud credentials, Kubernetes secrets, `.env` files and wallet files, installed a persistent backdoor, and, where it found a Kubernetes service account, tried to spread to cluster nodes. Users of LiteLLM's official proxy Docker image were not affected, because it pins its dependencies.

## Fix

Aqua removed the malicious releases, images and commits, restored the safe Trivy v0.69.3 as `latest`, and republished the old action versions under new `v`-prefixed tags pointing at the original commits. Versions released after Aqua enabled GitHub's immutable releases, Trivy v0.69.3 and trivy-action 0.35.0, were not affected. Its guidance: rotate every secret an affected pipeline could reach, and pin actions to full commit SHAs instead of tags.

LiteLLM paused releases, rotated all maintainer accounts to new identities, and shipped v1.83.0 from a rebuilt pipeline. Users had to remove 1.82.7 and 1.82.8, check for the `.pth` file, and rotate credentials on any machine that installed them.

## Detection

The LiteLLM releases were caught by a side effect: the `.pth` loop exhausted memory on a developer's machine. A stronger signal was provenance: the releases had no matching CI run or tag in LiteLLM's repository, which LiteLLM and the community confirmed once they looked.

For the Trivy stage, Aqua and Wiz pointed defenders to workflow logs from 19 to 20 March, specifically the Trivy steps of the affected actions, and to repositories named `tpcp-docs` in their GitHub organisation, which the stealer created as a fallback when its upload failed. Network egress from CI runners to unfamiliar domains, and any CI job reading another process's memory, are worth alerting on in general.

## Lessons

- Security tools run with your CI secrets. Pin them like any other dependency and give their jobs as few secrets as possible.
- Never run pull_request_target workflows on untrusted code with secrets available.
- Rotate credentials atomically after a breach; a staggered rotation can hand the attacker the new keys.
- Publish packages through trusted publishing from CI, so a stolen long-lived token is worth nothing.
- Python .pth files run at every interpreter start. Check site-packages for unexpected ones after any suspicious install.

## Sources

- [Aqua Security: Trivy ecosystem supply chain temporarily compromised (GHSA-69fq-xp46-6x23)](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)
- [LiteLLM: Security update, suspected supply chain incident](https://docs.litellm.ai/blog/security-update-march-2026)
- [BerriAI/litellm issue 24518: compromised PyPI versions, timeline and status](https://github.com/BerriAI/litellm/issues/24518)
- [Snyk: How a poisoned security scanner became the key to backdooring LiteLLM](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)
- [Wiz: Trivy compromised by TeamPCP](https://www.wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack)
- [GitHub Docs: Secure use reference for GitHub Actions (pinning actions)](https://docs.github.com/en/actions/reference/security/secure-use)
