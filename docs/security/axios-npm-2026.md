# axios npm compromise

After a social engineering campaign put malware on its lead maintainer's computer, axios shipped two releases that added a hidden dependency whose install script dropped a backdoor on Windows, macOS and Linux. They were live for about three hours.

## Affected

axios 1.14.1 and 0.30.4 on npm (31 March 2026, 00:21 to about 03:15 UTC) and the dependency plain-crypto-js 4.2.1; machines and CI runners that installed them in that window.

## Story

axios is a JavaScript HTTP client; Google Threat Intelligence Group (GTIG) notes that its two release lines typically see over 100 million and 83 million weekly downloads. On 31 March 2026, at 00:21 UTC, version 1.14.1 appeared on npm, followed by 0.30.4 around 01:00. Neither contained any malicious axios code. Each added one new dependency, `plain-crypto-js`, which axios never imports.

Community members noticed within the hour and opened issues, which the attacker deleted using the compromised account. An axios collaborator, DigitalBrainJS, flagged the deletions, opened a change to deprecate the versions and contacted npm directly, even though the compromised account had higher permissions than their own. npm removed both versions around 03:15 UTC.

The maintainers' postmortem explains how it started: about two weeks earlier, a targeted social engineering campaign against the lead maintainer installed remote access malware on their PC, which gave the attacker the npm credentials. GTIG attributes the operation to a financially motivated cluster it tracks as UNC1069, based on the backdoor and overlapping infrastructure.

## How it worked

**A clean package with a poisoned dependency.** The attacker did not touch axios's source. StepSecurity shows that the only difference between 1.14.0 and 1.14.1 was one line in `package.json` adding `plain-crypto-js`. That package was staged the day before: version 4.2.0 was a clean copy of the real `crypto-js` library, published only to give the name a history, and 4.2.1 added a `postinstall` hook.

**Install-time execution.** npm runs a package's `postinstall` script automatically. Here it ran an obfuscated dropper, `setup.js`, which checked the operating system, fetched a matching second stage from the attacker's server and launched it. GTIG reports the final payloads were variants of a backdoor it calls WAVESHAPER.V2, written in C++ for macOS and in PowerShell and Python for Windows and Linux, which beacon to the server every 60 seconds and can run commands and further payloads. The dropper then deleted itself and swapped in a clean `package.json` reporting version 4.2.0, so a later look at installed packages showed the wrong version.

**Publishing outside the normal path.** StepSecurity points out that legitimate axios 1.x releases are published from GitHub Actions through npm's **trusted publishing** (OIDC), which ties each release to a workflow. 1.14.1 had no such binding and no matching commit or tag in the repository: it was published with a long-lived npm token. GTIG also found the account's email had been changed to an attacker-controlled address. Trusted publishing was in use, but token publishing was still allowed.

## Timeline

- 2026-03: About two weeks before the attack, a social engineering campaign against the lead maintainer begins, per the axios postmortem.
- 2026-03-30: 05:57 UTC: the decoy plain-crypto-js 4.2.0 is published to npm.
- 2026-03-31: 00:21 UTC: axios 1.14.1 is published with plain-crypto-js 4.2.1 injected; 0.30.4 follows around 01:00 UTC.
- 2026-03-31: Around 01:00 UTC: first external detections; community issues are deleted by the attacker; at 01:38 a collaborator moves to deprecate the versions and contacts npm.
- 2026-03-31: 03:15 UTC: npm removes the malicious axios versions; plain-crypto-js follows at 03:29 UTC.
- 2026-03-31: GTIG attributes the operation to the cluster it tracks as UNC1069 and details the WAVESHAPER.V2 backdoor.
- 2026-04: The maintainers publish a postmortem: devices wiped, all credentials reset, and a move to OIDC-only publishing and immutable releases.

## Impact

The exposure window was short, about three hours, but axios is installed constantly, by developers and by CI pipelines that resolve fresh versions on every run. Every machine that installed an affected version in that window ran a remote access backdoor with the privileges of the install, and the maintainers' advice was to treat such a machine as compromised.

For CI runners, the risk was the secrets injected into the affected build: anything a build job can read, the backdoor could read. The maintainers noted that projects already pinned to a clean version, which did not run a fresh install between 00:21 and 03:15 UTC on 31 March, were not affected.

## Fix

The postmortem's guidance for users: check lockfiles for the two axios versions or `plain-crypto-js`, downgrade to 1.14.0 or 0.30.3, rotate every secret and credential on any affected machine or CI job, and check network logs for connections to the published attacker server.

The project's own fixes: wipe all of the lead maintainer's devices and reset every credential on every platform, adopt the OIDC trusted publishing flow properly, move to immutable releases, and update its GitHub Actions to current best practice. The maintainers wrote that publishing directly from a personal account was a risk that could have been avoided, and that there had been no automated way to detect an unauthorised publish.

## Detection

Detection depended on the community and on security firms that watch the registry; the maintainers noted that nothing in their own setup flagged an unauthorised publish. The strongest signal was in npm's metadata: StepSecurity showed that 1.14.1 lacked the trusted publishing binding and the git commit reference that every legitimate 1.x release has. A release with no matching tag or CI run is a high-confidence alarm.

A second signal was the phantom dependency: a new package in `package.json` that nothing in the code imports. On hosts, defenders looked for the published file paths and outbound connections to the attacker's server on port 8000, and kept in mind that the dropper had replaced its own `package.json` to report version 4.2.0, so checking installed versions alone could mislead.

## Lessons

- Turn trusted publishing into the only path: if long-lived tokens still work, an attacker will use one.
- Maintainers of widely used packages are targets for patient social engineering. Their laptops are part of your supply chain.
- Watch for releases with no matching commit, tag or CI run, and for new dependencies that the code never imports.
- Install scripts are code execution. Use lockfiles, avoid resolving fresh versions in CI, and consider disabling install scripts.
- Assume breach on any box that ran a malicious install: wipe or rebuild it and rotate everything it could reach.

## Sources

- [axios maintainers: Post mortem, axios npm supply chain compromise (issue 10636)](https://github.com/axios/axios/issues/10636)
- [Google Threat Intelligence Group: threat actor compromises widely used axios npm package](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package)
- [StepSecurity: axios compromised on npm, malicious versions drop remote access trojan](https://www.stepsecurity.io/blog/axios-compromised-on-npm-malicious-versions-drop-remote-access-trojan)
- [npm Docs: Trusted publishing for npm packages](https://docs.npmjs.com/trusted-publishers)
