# Shai-Hulud npm worm

The first self-replicating worm in the npm registry. Installing an infected package stole the developer's tokens and cloud keys, published them on GitHub, and used their npm token to infect their other packages. CISA counted over 500 compromised packages.

## Affected

Over 500 npm packages in September 2025 (including @ctrl/tinycolor and packages from CrowdStrike's npm account), the developers and CI runners that installed them, and a larger second wave in November 2025.

## Story

In September 2025 the npm registry had a run of maintainer account takeovers. One of them was different: it spread by itself. Aikido's Charlie Eriksen told Krebs on Security that the first package appears to have been altered on 14 September around 17:58 UTC. StepSecurity and Socket reported on 15 September that `@ctrl/tinycolor`, with over 2 million weekly downloads, and more than 40 other packages were compromised, and the count kept climbing. Researchers named the malware after the sandworms of Frank Herbert's Dune, because it published stolen secrets to public GitHub repositories called Shai-Hulud.

GitHub removed more than 500 compromised packages and made npm block uploads containing the worm's indicators. On 23 September CISA issued an alert describing a self-replicating worm that had compromised over 500 packages. Wiz linked the start of the chain to the earlier s1ngularity attack on the Nx build tool, whose stolen GitHub tokens enabled the follow-on compromises.

In late November a second wave, which its repositories called Sha1-Hulud, reused the idea at a larger scale. Wiz counted over 25,000 affected repositories across about 350 users and warned that it may involve different actors.

## How it worked

**Install-time code.** npm packages can declare lifecycle scripts, such as `postinstall`, that run automatically when the package is installed. StepSecurity found that the infected versions ran a roughly 3.6 MB bundled script during install, on Linux and macOS machines.

**Harvest.** The script collected everything it could reach: the whole process environment, where CI jobs keep tokens such as `GITHUB_TOKEN`; npm tokens from `~/.npmrc`; and cloud secrets. It ran the open source secret scanner TruffleHog over the file system and queried AWS Secrets Manager and Google Cloud Secret Manager with any credentials it found. CISA lists GitHub personal access tokens and AWS, GCP and Azure keys as the targets.

**Exfiltrate in the open.** It created a public repository named `Shai-Hulud` in the victim's own GitHub account and uploaded the collected data there, the same trick used in the Nx attack. It also pushed a GitHub Actions workflow into repositories the token could reach, so that the repositories' own secrets were sent out the next time it ran, and Wiz saw private organisation repositories copied to public ones.

**Replicate.** If it found an npm token, it asked the registry which packages that maintainer owned, added itself to up to 20 of them, and published new versions. Every developer or CI runner that installed one of those became the next carrier. That loop is what made it a worm rather than a single compromise.

## Timeline

- 2025-08: The s1ngularity attack on the Nx build tool steals developer tokens and publishes them in public GitHub repositories; Wiz later links Shai-Hulud's first victims to it.
- 2025-09-08: In a separate incident, a phished maintainer's account is used to push wallet-stealing code into chalk, debug and other packages.
- 2025-09-14: The first package is altered around 17:58 UTC, per Aikido; GitHub says it was notified of the attack that day.
- 2025-09-15: StepSecurity, Socket and Wiz report @ctrl/tinycolor and 40+ packages compromised by a self-propagating payload; packages from CrowdStrike's npm account follow.
- 2025-09-22: GitHub reports removing 500+ compromised packages, blocking uploads with the worm's indicators, and announces FIDO 2FA, shorter-lived tokens and trusted publishing.
- 2025-09-23: CISA issues an alert on the worm, recommending dependency reviews, credential rotation and phishing-resistant MFA for developers.
- 2025-11-21: Second wave: trojanised versions, running at preinstall, are uploaded between 21 and 23 November, per Wiz and Aikido.
- 2025-11-26: GitHub begins removing the second wave's repositories and revoking leaked tokens, per Wiz, which had counted over 25,000 affected repositories across about 350 users two days earlier.

## Impact

The September wave compromised over 500 packages, by CISA's count. Each infection exposed whatever credentials sat on that machine, and because they were published in public repositories, anyone could use them, not only the original attacker. Wiz initially counted 36 GitHub users whose secrets were exposed in Shai-Hulud repositories and 8 users whose private repositories were forced public.

The November wave reached further. Wiz counted over 25,000 affected repositories across about 350 users and found that some of the trojanised packages occur in roughly 27% of the cloud and code environments it scans. It saw secrets from one victim published in another, unrelated victim's account, and observed leaked AWS keys and GitHub tokens being abused, in some cases to download private source code. CrowdStrike told Krebs on Security that its affected packages were not used in its Falcon sensor.

## Fix

The registry response mattered most. GitHub removed the infected versions and had npm block new uploads containing the worm's indicators, which cut the replication loop. It then announced structural changes: replace TOTP 2FA with FIDO-based 2FA, shorten the life of publishing tokens, disallow token publishing by default, remove the option to skip 2FA when publishing locally, and widen **trusted publishing**, where a CI workflow proves its identity to npm instead of holding a long-lived token.

For affected organisations, CISA advised reviewing dependencies through lockfiles, purging cached copies from artifact repositories, pinning to releases from before 16 September, rotating all developer credentials, requiring phishing-resistant MFA, and hardening GitHub with secret scanning, branch protection and removal of unneeded apps and tokens.

## Detection

The worm was loud by design, which helped. Defenders searched their GitHub organisations for repositories named `Shai-Hulud`, for repositories with the description `Shai-Hulud Migration`, and for a branch or workflow file with the worm's name. Wiz noted that the forced migration produced a repository creation event followed immediately by a visibility change to public, an easy pattern to alert on.

At runtime, StepSecurity's sandboxed install showed the giveaway: a package install making calls to the GitHub API, which normal installs never do. Watching network egress from CI runners, cloud API calls to secret stores from unusual places, and newly published versions of your own packages that did not come from your CI all catch this class of attack.

## Lessons

- Install scripts run code from every dependency with your credentials. Disable them where you can and isolate installs where you cannot.
- Long-lived tokens on laptops and CI runners are what let the worm spread. Prefer short-lived, narrowly scoped credentials and trusted publishing.
- Treat a leaked token as public the moment it leaks; rotate everything a compromised machine could read, not just the obvious secrets.
- Registries are critical infrastructure. Blocking uploads by indicator stopped replication faster than any single maintainer could.
- Monitor your own packages: a new version you did not build is an incident.

## Sources

- [CISA: Widespread supply chain compromise impacting npm ecosystem](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)
- [StepSecurity: Shai-Hulud, self-replicating worm compromises 500+ npm packages](https://www.stepsecurity.io/blog/ctrl-tinycolor-and-40-npm-packages-compromised)
- [Wiz: Shai-Hulud npm supply chain attack](https://www.wiz.io/blog/shai-hulud-npm-supply-chain-attack)
- [Krebs on Security: Self-replicating worm hits 180+ software packages](https://krebsonsecurity.com/2025/09/self-replicating-worm-hits-180-software-packages/)
- [GitHub: Our plan for a more secure npm supply chain](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/)
- [Wiz: Shai-Hulud 2.0, ongoing supply chain attack](https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack)
- [Unit 42: Shai-Hulud worm compromises npm ecosystem (updated for 2.0)](https://unit42.paloaltonetworks.com/npm-supply-chain-attack/)
