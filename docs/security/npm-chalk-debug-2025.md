# npm chalk and debug compromise

A phishing email posing as npm took over the account of a maintainer of chalk, debug and 16 other tiny but ubiquitous packages. For about two hours, new versions carried browser code that swapped cryptocurrency addresses.

## Affected

18 npm packages from one maintainer, including chalk 5.6.1 and debug 4.4.2 (over 2 billion weekly downloads together, per Aikido), plus later DuckDB packages; apps that bundled them for the browser were at risk.

## Story

Packages such as `chalk` (terminal colours) and `debug` (log output) are a few lines of code each, and they sit underneath a huge share of the JavaScript ecosystem. On 8 September 2025, at 13:16 UTC, Aikido Security's feed flagged new versions of 18 of them containing obfuscated code. Together, Aikido noted, the packages have more than 2 billion downloads per week.

The maintainer, Josh Junon (known as Qix), replied to Aikido at 15:15 UTC that they had been phished. As Krebs on Security reported, the email spoofed npm and told recipients they had to update their two-factor authentication. The link led to a lookalike login page on `npmjs[.]help`, which captured the password and the one-time 2FA code, and the attackers then changed the account's email address, locking the maintainer out. In the GitHub issue on `debug`, the maintainer described it as a 2FA reset email that looked shockingly authentic.

The malicious versions were removed within hours, and Wiz reports that theft was minimal. What made the incident notable was how close it came: an attacker held publish rights over code that, by Wiz's measure, was present in 99% of cloud environments, and chose to aim it at crypto wallets.

## How it worked

**Account takeover, not a code bug.** npm lets the owner of an account publish new versions of their packages. Nothing in npm or the packages was vulnerable; the attacker simply became the maintainer. The phishing page relayed the one-time 2FA code in real time, which is why **TOTP** codes (time-based one-time passwords) did not stop it. Seralys's Philippe Caturegli observed that the lookalike domain had been registered two days before the emails went out.

**The payload ran in browsers, not on servers.** The new versions added obfuscated code to files like `index.js`. It checked for a browser environment, such as a `window.ethereum` wallet object, so on a Node.js server it did little; Wiz rates server-only use as lower risk. In a web app that bundled the package, Wiz explains, it wrapped `fetch`, `XMLHttpRequest` and wallet interfaces such as `window.ethereum.request` and Solana signing methods. It then scanned responses and transactions for addresses on six blockchains and rewrote recipients, spenders and token approvals to attacker addresses, picking lookalike addresses so the page still looked right. The swap happened before the user signed.

**Why it spread so fast.** Most projects do not depend on chalk or debug directly; they arrive deep in the dependency tree. Any install or CI build that resolved a fresh version in that window pulled the bad code into its bundle with no human review.

## Timeline

- 2025-09-08: 13:16 UTC: Aikido's feed flags malicious new versions of 18 popular packages, including chalk 5.6.1 and debug 4.4.2.
- 2025-09-08: 15:15 UTC: the maintainer replies to Aikido on Bluesky that they were compromised and starts cleaning up; the bad versions are removed within hours.
- 2025-09-09: Wiz reports the code reached at least 10% of cloud environments during the short window; JFrog finds the campaign also hit DuckDB packages.
- 2025-09-22: GitHub publishes its plan for npm after this and the Shai-Hulud worm: FIDO-based 2FA instead of TOTP, shorter-lived tokens and trusted publishing.

## Impact

Measured in stolen money, the impact was small: Wiz reports that the campaign's success at stealing cryptocurrency was reportedly minimal. Measured in reach, it was large. Wiz found that 99% of cloud environments contained at least one of the targeted packages, and that the malicious code itself turned up in at least 10% of cloud environments during the roughly two hours it was available.

Wiz called the real cost a denial of service on the industry: countless hours spent establishing that builds were clean. The risk was concentrated in web apps with wallet or payment flows, and it persisted wherever a bundle was cached by a CDN or service worker after the packages were fixed.

## Fix

npm removed the malicious versions, the maintainer recovered the account and published fresh versions to help clear caches and mirrors, and the chalk packages had already been handled by another maintainer.

For consumers, Wiz's guidance was to find the exact bad versions in lockfiles and artifact registries, block them in private registries and pin known-good versions, rebuild from clean caches on developer machines and CI, and invalidate cached JavaScript on CDNs.

The structural fixes came from GitHub: deprecate TOTP in favour of phishing-resistant FIDO-based 2FA, shorten the life of publishing tokens, disallow token publishing by default and push **trusted publishing**, where a CI workflow proves its identity to the registry instead of holding a long-lived secret.

## Detection

Registry monitoring caught it. Aikido and other firms scan every new version of popular packages, and obfuscated code appearing in a tiny utility like `is-arrayish` stands out. The maintainer also received email notifications for the publishes, which is how they listed the affected packages.

After the fact, Wiz suggested searching lockfiles and registries for the exact versions, watching for signing failures and unfamiliar spender addresses in token approvals, and comparing intended recipients with on-chain results for users active since 9 a.m. EST that day. Aikido's Charlie Eriksen told Krebs on Security that the versions did not come from where they normally do: the GitHub repository was untouched, which is why Eriksen argued popular packages should require attestation of trusted provenance.

## Lessons

- TOTP codes can be phished in real time. Maintainers of widely used packages need phishing-resistant authentication such as FIDO keys.
- A tiny dependency has the same reach as a big one. Count transitive packages when you think about who can ship code into your app.
- Prefer lockfiles and reviewed upgrades over always taking the latest version in CI.
- Front-end bundles run in your users' browsers. A malicious dependency there attacks your customers, not your servers.
- Publishing provenance helps: a release that did not come from the project's CI should be treated as suspect.

## Sources

- [Aikido Security: npm debug and chalk packages compromised](https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised)
- [debug-js/debug issue 1005: version 4.4.2 published to npm is compromised](https://github.com/debug-js/debug/issues/1005)
- [Krebs on Security: 18 popular code packages hacked, rigged to steal crypto](https://krebsonsecurity.com/2025/09/18-popular-code-packages-hacked-rigged-to-steal-crypto/)
- [Wiz: Widespread npm supply chain attack, impact and scope across debug, chalk and beyond](https://www.wiz.io/blog/widespread-npm-supply-chain-attack-breaking-down-impact-scope-across-debug-chalk)
- [GitHub: Our plan for a more secure npm supply chain](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/)
