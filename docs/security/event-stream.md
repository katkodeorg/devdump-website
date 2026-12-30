# event-stream npm backdoor

The maintainer of a popular npm package handed publish rights to a stranger, who added a dependency whose encrypted payload only woke up inside the Copay bitcoin wallet's build and was built to steal keys from large wallets.

## Affected

event-stream 3.3.6 and flatmap-stream 0.1.1 on npm (2018); the payload only activated in builds of the Copay wallet, and Copay versions 5.0.2 through 5.1.0 shipped it.

## Story

event-stream is a small toolkit for working with Node.js streams, written by Dominic Tarr in 2011. By 2018 it had not had a real release in two years, but Snyk counted 3,931 other packages depending on it, and The Register reported about two million downloads a week.

In 2018 a GitHub user called `right9ctrl` offered to help maintain it. Tarr, who no longer used the module, gave them commit access and full npm publish rights. On 9 September the new maintainer published event-stream 3.3.6 with a new dependency, `flatmap-stream`, a package with no prior users. On 5 October a new version of that dependency, 0.1.1, appeared with an encrypted payload hidden in its minified file.

The code went unnoticed for weeks. On 20 November Ayrton Sparling (FallingSnow on GitHub) opened issue #116, "I don't know what to say", identifying the code as an injection attack. Other users, notably maths22, worked out what it was for: stealing bitcoin from users of one specific app, the Copay wallet. npm removed the packages on 26 November.

The case became the standard example of the social side of open source supply chains. In a public statement, Tarr wrote that "you can easily share the code, but no one wants to share the responsibility for maintaining that code", and that a module is "like a piece of digital property, a right that can be transferred".

## How it worked

Nothing in npm was broken. The attack used normal features in a careful order.

1. **Take over a trusted package.** Social engineering, not hacking: the attacker asked for maintainership and got it.
2. **Add a harmless dependency first.** event-stream 3.3.6 depended on `flatmap-stream`, which was clean at the time. Because npm installs the newest version that matches a range, every later install of event-stream would pick up a new `flatmap-stream` release automatically.
3. **Poison the dependency later.** `flatmap-stream@0.1.1` carried extra code only in its minified file, not in the readable source. npm's analysis says it read AES-encrypted data from a file disguised as a test fixture.
4. **Decrypt only for the target.** The decryption key was the `npm_package_description` environment variable, which npm sets to the description of the top-level project being built. Only Copay's description decrypted the payload, so on every other machine the code did nothing visible.
5. **Inject into the shipped app.** Inside a Copay release build, the decrypted stage wrote code into another dependency that the build bundled into the wallet app. That code ran on users' phones and desktops, checked balances, and sent account data and private keys of wallets holding more than 100 bitcoin or 1000 Bitcoin Cash to a collection server.

The design kept the blast radius tiny on purpose: millions of installs, one target, and nothing to see anywhere else.

## Timeline

- 2015-07-31: A user asks on the event-stream tracker whether flatmap functionality would be welcome; the author says a contribution would be accepted (Snyk).
- 2018-08-05: A user identifying as Antonio Macias publishes a non-malicious package called flatmap-stream (Snyk).
- 2018-09-05: After a series of innocuous commits, the new maintainer right9ctrl releases event-stream 3.3.5.
- 2018-09-09: event-stream 3.3.6 is published with flatmap-stream as a direct dependency (npm).
- 2018-09-16: flatmap-stream is removed from event-stream's code and a major version, 4.0.0, is released; 3.3.6 stays on npm (Snyk).
- 2018-10-05: flatmap-stream 0.1.1 is published with the injected code in its minified source.
- 2018-10-29: A developer reports an unexpected crypto deprecation warning against nodemon, the first visible symptom (Snyk).
- 2018-11-20: Ayrton Sparling (FallingSnow) opens event-stream issue #116 identifying an injection attack.
- 2018-11-26: npm removes flatmap-stream and event-stream 3.3.6 and takes ownership of event-stream; Dominic Tarr publishes a statement.
- 2018-11-27: npm publishes its analysis; Copay confirms the code shipped in versions 5.0.2 through 5.1.0.

## Impact

Exposure was huge and harm was narrow by design. Snyk counted 3,931 packages depending on event-stream, including popular tools such as `nodemon` and `@vue/cli-ui`, and The Register reported about two million downloads a week. npm stressed that running the payload anywhere other than Copay's build had no effect.

For Copay users the risk was real. npm received confirmation from Copay that "the malicious code was deployed on versions 5.0.2 through 5.1.0", and the stealer targeted wallets above 100 bitcoin or 1000 Bitcoin Cash. Copay told users of those versions to assume their private keys may have been compromised and to move funds to new wallets created on version 5.2.0. The public sources do not give a confirmed figure for stolen funds, so none is given here.

## Fix

npm removed `flatmap-stream` and `event-stream@3.3.6` from the registry and took ownership of `event-stream` so the attacker could not publish again. `npm audit` flagged the bad versions, and Snyk added the package to its vulnerability database the same day.

For projects: update to a later event-stream, delete the bad versions from lockfiles and caches, and rebuild. For Copay users the advice was not to restore affected wallets from their backup phrases, but to update to 5.2.0 and send all funds from affected wallets to brand new ones.

The structural fixes are about trust: know who can publish the packages you depend on, use lockfiles so new versions arrive through review rather than silently, and treat a change of maintainer as a security event.

## Detection

No scanner caught it. The trail started with a side effect: the payload used a Node.js crypto API that printed a deprecation warning, which a developer reported against `nodemon` on 29 October. Snyk notes that the attack might have stayed hidden much longer without that message.

From there, community analysis did the work. Sparling compared the minified and readable files of `flatmap-stream@0.1.1` and found code present only in the minified one, and maths22 found the decryption key by trying npm package descriptions until Copay's worked. Two signals stand out for defenders: a dependency whose published build does not match its source, and a brand new, unused package suddenly added to a popular one.

## Lessons

- A change of maintainer is a change of who can run code in your build. Watch for it on your critical dependencies.
- Lockfiles and reviewed updates turn a silent new transitive release into a diff someone can see.
- Published artefacts can differ from the repository. Minified or built files deserve the same scrutiny as source.
- Targeted payloads look harmless almost everywhere. Absence of symptoms on your machine is not evidence of safety.
- Unpaid single maintainers are a systemic risk. Fund, adopt or replace the packages you rely on.

## Sources

- [I don't know what to say (dominictarr/event-stream issue #116)](https://github.com/dominictarr/event-stream/issues/116)
- [npm blog: Details about the event-stream incident](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)
- [Dominic Tarr: statement on event-stream compromise](https://gist.github.com/dominictarr/9fd9c1024c94592bc7268d36b8d83b3a)
- [Snyk: A post-mortem of the malicious event-stream backdoor](https://snyk.io/blog/a-post-mortem-of-the-malicious-event-stream-backdoor/)
- [Ars Technica: Widely used open source software contained bitcoin-stealing backdoor](https://arstechnica.com/information-technology/2018/11/hacker-backdoors-widely-used-open-source-software-to-steal-bitcoin/)
- [The Register: Crypto-coin-stealing code sneaks into fairly popular NPM lib](https://www.theregister.com/2018/11/26/npm_repo_bitcoin_stealer/)
