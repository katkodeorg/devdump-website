# Software supply chain security

How code you did not write reaches production, and how attackers poison it: dependencies, install scripts, CI pipelines and builds, then the defences: lockfiles, signing, provenance, SBOMs.

Security · Core · 18 lessons · about 205 minutes · https://devdump.katkode.com/courses/supply-chain-security

Why it matters: SolarWinds, xz and npm hijacks: dependency risk, build integrity, signing, SLSA and SBOMs.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md)

## What you will learn

- Map a software supply chain from source to deployment and place real attacks on each stage
- Explain how ranges, install scripts and registry resolution let new or wrong code run on a plain install
- Spot and fix pull_request_target, expression injection and mutable tags in a GitHub Actions workflow
- Explain what reproducible builds, Sigstore signatures and SLSA provenance each prove, and what they cannot
- Use lockfiles, SBOMs and OSV to scope exposure, then run a response when a dependency is compromised
- Retell the xz-utils backdoor: the social engineering, where the payload hid, and how it was found

## Lesson 1: The software supply chain: a map with every attack point

Type `npm install` or `pip install` and, within seconds, code written by hundreds of strangers is running on your machine. Most of what you ship was not written by your team: it was written by library authors, built by machines you do not own, and delivered by servers someone else runs.

A **software supply chain** is everything between a developer's keyboard and running software: the people, code, tools and servers that each change or carry it. In the threat modelling course you learned that every arrow crossing a trust boundary is a place to attack. A supply chain is a long line of such arrows, and an attacker who controls one of them reaches everyone downstream. The risk is now ranked third in the OWASP Top 10:2025 (the Open Worldwide Application Security Project's list of the most critical web application risks), as A03 Software Supply Chain Failures.

The chain has six stages. Learn their names; the rest of the course attacks and defends each one.

1. **Source**: the code in version control (git), plus whoever can change it.
2. **Dependencies**: libraries pulled from a **registry**, a public server of packages such as npm (for JavaScript) or PyPI (the Python Package Index).
3. **Build**: the process that turns source and dependencies into something runnable, usually on a **CI** server (continuous integration: every change is built and tested automatically).
4. **Artifacts**: the build outputs: packages, binaries, container images (a container image bundles an app with every file it needs to run; Docker is the best-known tool for them).
5. **Distribution**: how artifacts reach users: a registry, a download page, an update server.
6. **Deployment**: where the software finally runs, with whatever access that machine has.

**Animation: Six stages, and where each famous attack struck**
1. The normal path: a developer pushes source, the build pulls in dependencies, produces an artifact, publishes it, and users install it. Every arrow is trust.
2. Source: xz-utils (2024). A trusted maintainer slipped hidden payload files into the repository after two years of good work.
3. Dependencies: event-stream (2018), dependency confusion (2021), axios (2026). Poison a library and every app that installs it runs the code.
4. Build: SolarWinds (2020) and 3CX (2023). Malware on the build machine changed the output while the source stayed clean.
5. Build secrets: Codecov (2021) and tj-actions (2025) stole the keys and tokens that CI jobs hold, which unlock the next stage.
6. Distribution: xz's release archives differed from its git repository, and stolen publishing accounts pushed versions no CI ever built.
7. Deployment: a typo in a package name, or a server that installs whatever is newest, pulls the attacker's code onto production machines.

SLSA (Supply-chain Levels for Software Artifacts, pronounced "salsa"), an industry specification hosted by the Linux Foundation that we meet properly in lesson 13, names nine threat points, lettered A to I:

- **A** producer (the maintainer is malicious), **B** modifying the source, **C** the source code management platform
- **D** external build parameters (building the wrong branch or fork), **E** the build process
- **F** artifact publication, **G** the distribution channel
- **H** package selection (picking the wrong package), **I** usage

Our six stages map onto these letters, and the letters are useful because each defence covers only some of them. A signature, for example, covers G but does nothing about A.

```
# Risky: run whatever the server returns today, sight unseen
curl -fsSL https://tool.example.com/install.sh | bash

# Better: download, check against a digest published somewhere else, then run
curl -fsSLO https://tool.example.com/install.sh
echo "<sha256 from the project's signed release notes>  install.sh" | sha256sum -c -
bash install.sh
```
*The smallest supply chain in the world: one script from one server. The hash check (from crypto-building-blocks) only helps if the expected digest comes from a place the attacker does not also control.*

> **key:** Every stage is a trust boundary, and attackers pick the stage with the widest fan-out: one poisoned library, build server or CI action reaches thousands of victims at once. Defence means asking, for each arrow, what proves the thing arriving is the thing you expected.

**Quiz:** A project's git repository is clean, but the source archive attached to its release contains an extra build script that is not in git. Which stage was attacked?
A. Artifact publication: what was published differs from the source
B. Usage: the software was misconfigured
C. Package selection: users picked the wrong package
D. Source: someone pushed bad commits

*Answer:* A. Artifact publication: what was published differs from the source. The source is clean, so the attack sits between source and users: the published artifact does not match the repository. That is SLSA threat F; in xz-utils in 2024 it was done by a trusted maintainer, so threat A as well (lessons 16 and 17).

**Quiz:** Why do attackers bother compromising a build server or a popular library instead of attacking their real targets directly?
A. It is legal to modify open source code
B. One compromise fans out to every downstream user, through channels they already trust
C. Libraries are never scanned by antivirus
D. Build servers have weaker passwords than anything else

*Answer:* B. One compromise fans out to every downstream user, through channels they already trust. Fan-out and trust: SolarWinds' signed update reached its customers' networks through the normal update channel, with no exploit needed at each victim.

## Lesson 2: Dependencies and transitive trees: code you never chose

A **dependency** is a package your code needs. A **direct** dependency is one you list yourself, in `package.json` for npm or `requirements.txt` / `pyproject.toml` for Python. A **transitive** dependency is a dependency of a dependency: you never named it, but it is installed and runs with the same rights as your own code. ("Transitive" as in logic: if A needs B and B needs C, then A needs C.)

Tiny example. The project below lists exactly one dependency, `debug`. Installing it pulled in a second package, `ms`, because `debug` depends on it.

```
# package.json
{ "name": "demo-app", "private": true,
  "dependencies": { "debug": "^4.3.4" } }

# npm install  prints: added 2 packages
# npm ls --all prints:
demo-app@1.0.0
└─┬ debug@4.4.3
  └── ms@2.1.3
```
*Real output from a fresh install. One name in package.json, two packages on disk. `npm ls --all` prints the whole tree; `npm explain ms` answers 'why is this here?'.*

Real applications have trees hundreds of packages deep, and every node is maintained by someone. Two cases show why the deep nodes matter as much as the ones you picked.

**event-stream (2018).** event-stream was a popular npm package. Its author, Dominic Tarr, no longer used it; a stranger with the handle right9ctrl emailed asking to maintain it, and Tarr handed over publish rights ([Tarr's comment](https://github.com/dominictarr/event-stream/issues/116)). In September 2018 the new maintainer added a new dependency, `flatmap-stream`, in event-stream 3.3.6. That one line made flatmap-stream a transitive dependency of every project using event-stream, and version 0.1.1 of flatmap-stream carried an encrypted payload ([npm's analysis](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)). Lesson 6 follows what it did.

**Animation: How a package nobody chose reached Vue CLI users (2022)**
1. A developer installs @vue/cli, the command-line tool of the Vue.js framework. That is their only choice.
2. The resolver reads @vue/cli's own dependencies, then theirs. Two internal packages each ask for node-ipc with a range starting at 9.
3. On 15 March 2022 node-ipc 9.2.2 was published with a new dependency, peacenotwar. The ranges allow 9.2.2, so new installs picked it.
4. peacenotwar wrote a protest text file onto the user's desktop. Four levels deep, written by someone the developer never heard of. Lesson 7 covers this protestware.

The tree above comes from the write-up of the incident by Snyk, a developer security company, ([Snyk](https://snyk.io/blog/peacenotwar-malicious-npm-node-ipc-package-vulnerability/)). The lesson is structural: when you review a dependency you review one node, but you trust its entire subtree, including subtrees that change after your review, because ranges (next lesson) let new versions in.

Defenders therefore keep the tree small and visible: prefer fewer, well-maintained dependencies; list the full tree in an inventory (an SBOM, software bill of materials, lesson 14); and treat a new transitive dependency appearing in a routine update as worth a look, because that is exactly how both event-stream and node-ipc delivered their code.

> **warn:** Misconception: "I only use five packages." You use five packages plus everything they pull in. Count with `npm ls --all | wc -l` or `pip list` inside a fresh virtual environment, and you will usually find one to two orders of magnitude more.

**Predict:** event-stream's malicious change in 3.3.6 added one dependency and left event-stream's own code alone. If you had diffed event-stream's source between 3.3.5 and 3.3.6, what would you have seen?

*Answer:* Almost nothing: a one-line change to `package.json` adding `flatmap-stream`. The payload lived in the *new* package, and in a file disguised as a test fixture inside it. Reviews that only read the code of the package being updated miss attacks that arrive as a new transitive dependency. The useful signal is the change in the tree itself: a brand-new, unknown package with almost no downloads appearing under a popular one.

**Quiz:** Your project lists 12 direct dependencies. A security advisory names a package you have never heard of. What should you do first?
A. Check the full tree (`npm ls <name>` or the lockfile) to see whether it is installed transitively
B. Remove all 12 direct dependencies
C. Delete node_modules and reinstall
D. Ignore it, because it is not in package.json

*Answer:* A. Check the full tree (`npm ls <name>` or the lockfile) to see whether it is installed transitively. Transitive packages are installed and run like any other. `npm ls <name>` or a search of the lockfile tells you whether, and through which path, it reached you.

## Lesson 3: Version ranges and lockfiles: why new code arrives unasked

**Semantic versioning** (semver) gives a version three numbers, MAJOR.MINOR.PATCH. The [semver specification](https://semver.org/) says: increment MAJOR for incompatible API changes, MINOR for backward-compatible features, PATCH for backward-compatible bug fixes. It is "semantic" because the numbers carry meaning about compatibility.

Package managers let you depend on a **range** instead of one version, trusting that promise. In npm:

- `^1.14.0` (caret) allows changes that do not modify the left-most non-zero number: anything from 1.14.0 up to, but not including, 2.0.0.
- `~1.14.0` (tilde) allows patch-level changes: 1.14.0 up to, but not including, 1.15.0.
- `1.14.0` with no symbol pins exactly that version.

`npm install axios` writes `^` by default (the `save-prefix` setting). So almost every project accepts any future minor or patch release, automatically, on the next fresh install.

**Animation: Which axios version does each range pick? (31 March 2026)**
1. 27 March 2026: 1.14.0 is the newest release. A fresh install with ^1.14.0, ~1.14.0 or an exact pin all get 1.14.0.
2. 31 March, 00:21 UTC: a hijacked account publishes 1.14.1 with a malicious dependency. The caret range now matches it and picks the highest match.
3. Tilde does not save you: 1.14.1 is a patch release, which is exactly what ~1.14.0 allows. Only the exact pin, or a lockfile, keeps 1.14.0.
4. About three hours later npm removes 1.14.1, and on 8 April 1.15.0 ships. Ranges move on again; lockfiles stay where they were until someone updates them.

The selections above were computed with npm's own `semver` library (`maxSatisfying`) over the real publish dates from `npm view axios time`. The same thing happened to `debug` on 8 September 2025: a range of `^4.3.4` resolved to the malicious 4.4.2 on a fresh install that afternoon.

A **lockfile** breaks this. `package-lock.json` (npm), `poetry.lock` or a fully pinned `requirements.txt` (Python) records the exact version of every package in the tree, direct and transitive. npm's documentation says it describes the exact tree that was generated, such that subsequent installs are able to generate identical trees, regardless of intermediate dependency updates.

```
"node_modules/debug": {
  "version": "4.4.3",
  "resolved": "https://registry.npmjs.org/debug/-/debug-4.4.3.tgz",
  "integrity": "sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==",
  "dependencies": { "ms": "^2.1.3" }
},
"node_modules/ms": {
  "version": "2.1.3",
  "resolved": "https://registry.npmjs.org/ms/-/ms-2.1.3.tgz",
  "integrity": "sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA=="
}
```
*From the real demo lockfile. `integrity` is a Subresource Integrity string: the algorithm name plus the base64 SHA-512 digest of the tarball. If the registry later serves different bytes for 4.4.3, the install fails.*

Two commands matter. `npm install` may update the lockfile when `package.json` allows something newer. `npm ci` is meant for automated environments: it requires a lockfile, and if the lockfile and `package.json` disagree it exits with an error instead of changing anything. Use `npm ci` in CI and in Docker builds.

Python has the same idea in pip's **hash-checking mode**: every requirement pinned with `==` and given a `--hash`, and `--require-hashes` makes any unhashed package an error. pip notes that hash checking is all or nothing, because one unhashed requirement would be a way to slip bad code in.

```
# requirements.txt (generated by a lock tool, not typed by hand)
requests==2.32.3 \
    --hash=sha256:<digest of the wheel you reviewed>
certifi==2024.8.30 \
    --hash=sha256:<digest>

# install: fail on any package without a matching local hash
pip install --require-hashes -r requirements.txt
```
*pip's hash-checking mode. The hash comes from your repository, not from the index, so a tampered download fails.*

> **warn:** A lockfile only protects installs that use it, and only as well as its last reviewed change, so review lockfile diffs (a changed resolved address or a new package) like code. A Dockerfile that copies only package.json, `npx some-tool`, a global install, or a developer running `npm update` all resolve ranges fresh. The axios post-mortem told users who were "pinned to a clean version" and ran no fresh install in the window that they were fine.

**Predict:** Your package.json has `"axios": "~1.14.0"` and no lockfile is committed. Your CI ran a fresh install at 01:30 UTC on 31 March 2026. Which version did it get?

*Answer:* 1.14.1, the malicious one. Tilde allows patch releases, and 1.14.1 is a patch release of 1.14.0. Only an exact pin or a committed lockfile used with `npm ci` would have kept 1.14.0. Ranges are a statement of trust in every future release by whoever controls the publishing account.

**Quiz:** Which statement about lockfiles is correct?
A. A lockfile only records direct dependencies
B. A lockfile makes ranges in package.json irrelevant for npm update
C. A lockfile freezes the whole tree and checks each tarball's hash, so new releases only enter when someone deliberately updates it
D. A lockfile stops a malicious version from ever being installed, even when you update

*Answer:* C. A lockfile freezes the whole tree and checks each tarball's hash, so new releases only enter when someone deliberately updates it. It pins every node, direct and transitive, and stores an integrity hash. It does not judge whether a version is safe: if you update during an attack, the lockfile faithfully records the bad version.

## Lesson 4: Install scripts: why installing a package runs its code

Installing a package sounds like copying files. It often is not. npm runs **lifecycle scripts**, commands a package declares in its `package.json`. For `npm install`, npm's documentation lists `preinstall`, `install` and `postinstall` (plus `prepare` for packages from git), and if a package has a `binding.gyp` file and no install script, npm runs `node-gyp rebuild` (node-gyp is Node.js's tool for compiling native C and C++ addons) to compile it.

There is a legitimate reason: packages with native code (C or C++ addons for image processing, databases, cryptography) must be compiled for your exact machine. But a script is a script. It runs as you, on your laptop or CI runner, with your SSH keys, cloud credentials and tokens within reach, before you have imported or reviewed anything.

```
{
  "name": "fast-image",
  "version": "2.0.0",
  "scripts": {
    "install": "node-gyp rebuild"
  }
}
```
*A legitimate install script: compile the native addon on the user's machine. npm runs this automatically during `npm install` in older versions; nothing distinguishes it, mechanically, from a malicious one.*

Python has the same property. A **wheel** (a prebuilt package, `.whl`) is unpacked without running package code. A **source distribution** (sdist, `.tar.gz`) must be built on your machine, which runs the package's build code, classically `setup.py`. pip's secure-installs page says plainly that by default pip involves running arbitrary code from distributions, and offers `--only-binary :all:` to refuse source distributions.

Python also has a quieter hook: a `.pth` file in `site-packages` is read on **every** interpreter start, and a line beginning with `import` is executed. LiteLLM, a popular Python library and gateway for calling many AI model APIs through one interface, was backdoored in March 2026: version 1.82.8 shipped `litellm_init.pth`, so its credential stealer ran whenever any Python started, including pip itself, with no import of litellm needed ([Snyk](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)).

**Animation: axios 1.14.1: how one install ran a dropper (March 2026)**
1. A developer or CI job runs a fresh npm install with a range that allows axios 1.14.1.
2. The registry returns 1.14.1. Its code is identical to 1.14.0; the only meaningful change is a new dependency, plain-crypto-js ^4.2.1, never imported by axios.
3. plain-crypto-js declares a postinstall script. npm runs it automatically: setup.js, an obfuscated dropper (a small program whose only job is to fetch and start the real malware).
4. The dropper fetches a second-stage remote access trojan (RAT: malware that gives the attacker remote control of the machine) for the operating system and starts it.
5. It then deletes itself and swaps in a clean package.json with no postinstall entry, so inspecting node_modules later shows nothing odd.
6. The fix in npm 12: dependency install scripts are blocked unless approved in package.json, so this postinstall would be skipped and listed for review.

Details above are from Google Threat Intelligence Group (GTIG, [report](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package)) and Datadog Security Labs, the research team of the cloud monitoring company Datadog ([analysis](https://securitylabs.datadoghq.com/articles/axios-npm-supply-chain-compromise/)). GTIG attributed it to a North Korea-nexus group it tracks as UNC1069.

The defences are now built into the tools. npm 11 added an `allowScripts` field in `package.json` that records which dependencies may run install scripts, advisory at first; [npm 12 blocks unapproved dependency install scripts by default](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts), with approvals pinned to the version you reviewed. Older npm versions and other tools still need `--ignore-scripts`. In Python, prefer wheels and hash-pinned requirements.

```
# CI: exact lockfile, no dependency scripts at all
npm ci --ignore-scripts

# npm 12: list dependencies whose install scripts are waiting for review
npm approve-scripts --allow-scripts-pending
# approve one after reading what its script does (pins to the installed version)
npm approve-scripts sharp

# Python: no source builds, every package hash-pinned
pip install --only-binary :all: --require-hashes -r requirements.txt
```
*Defender settings. Approving by version matters: an approval for sharp 0.33.5 should not silently cover a 0.33.6 published by a thief.*

> **warn:** Blocking install scripts stops code that runs at install time. It does not stop malicious code that runs when your app imports the package, or a `.pth` file that Python runs on start-up. It removes the easiest path, not every path.

**Quiz:** Which of these runs a third-party package's own code on your machine before your application ever imports it?
A. Installing an npm package that has a postinstall script, with scripts enabled
B. Reading the package's README on the registry website
C. Running npm ls
D. Installing a pure-Python wheel with pip

*Answer:* A. Installing an npm package that has a postinstall script, with scripts enabled. Lifecycle scripts run during install. A wheel is unpacked without running package code (though a .pth file it installs runs at the next Python start).

**Quiz:** Your CI job runs `npm install` with publishing tokens in its environment. Which change most directly limits the axios-style attack?
A. Run the install in a separate job that has no secrets, using `npm ci --ignore-scripts`
B. Add more unit tests
C. Switch the range from ^ to ~
D. Run npm audit after the install

*Answer:* A. Run the install in a separate job that has no secrets, using `npm ci --ignore-scripts`. Install-time code can only steal what the install step can see. A secret-free install step, from the lockfile, without scripts, removes both the trigger and the prize. Tilde would still have accepted 1.14.1, and an audit after install is too late.

## Lesson 5: Typosquatting and dependency confusion: winning by name

Public registries are **global namespaces**: anyone can register an unused name, first come, first served. Two attacks exploit that.

**Typosquatting** registers a name one slip away from a popular one and waits for mistakes (squatting means occupying a place you have no claim to; here the place is a misspelt name). In July 2017 an npm user called hacktask published about 40 packages with names close to popular ones. The most effective, `crossenv` (the real package is `cross-env`), sent environment variables from wherever it was installed to a server the attacker ran. npm removed them in August and estimated at most 50 real installations of crossenv ([npm](https://blog.npmjs.org/post/163723642530/crossenv-malware-on-the-npm-registry)), because most downloads came from mirrors.

Typosquatting needs a human error. The second attack does not.

**Dependency confusion** targets companies that use internal packages from a private registry alongside public ones. The question is what a tool does when the same name exists in both. pip's documentation answers for `--extra-index-url`: there is no priority among the locations searched; they are all checked, and the best match, meaning the highest version, is selected. pip now warns that using an extra index for private packages is unsafe.

In February 2021 Alex Birsan, a security researcher, showed the scale. Birsan found internal package names in public JavaScript files, forums and accidentally published internal packages, published packages with those names and higher version numbers to npm, PyPI and RubyGems, and watched build systems at 35 companies, including Apple, Microsoft and Tesla, install and run them ([Birsan](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610), [Ars Technica](https://arstechnica.com/information-technology/2021/02/supply-chain-attack-that-fooled-apple-and-microsoft-is-attracting-copycats/)).

**Animation: Dependency confusion: the highest version wins**
1. The company's build asks for acme-utils, an internal package at version 1.4.0 on its private index.
2. Because the tool is configured with an extra public index, it asks there too. An attacker has registered the same name publicly with version 99.0.0.
3. No index has priority, so the resolver takes the best match: 99.0.0 from the public index. Its install code runs inside the company network.
4. Birsan's proof of concept only reported username, hostname and path, hex-encoded inside DNS lookups, because outbound DNS is rarely blocked.
5. The fix: a scope or name the private registry owns. Requests for @acme/utils go only to the private registry; the public one is never asked.

Birsan had permission to test every company, through public bug bounty programmes or private agreements, and received more than USD 130,000 in bounties; Ars Technica reports Apple and Shopify paid USD 30,000 each. Within two days copycats had published about 150 similar packages.

The same flaw hit PyTorch in late 2022. Nightly builds depended on `torchtriton` from PyTorch's own index. Someone uploaded a `torchtriton` to PyPI, and in PyTorch's words, since the PyPI index takes precedence, the malicious package was installed instead. Anyone who installed PyTorch-nightly on Linux via pip between 25 and 30 December 2022 got a binary that uploaded system data and files from the home directory through encrypted DNS queries ([PyTorch](https://pytorch.org/blog/compromised-nightly-dependency/)). PyTorch renamed the dependency and registered a placeholder on PyPI.

```
# .npmrc committed to the repository
# every @acme/* package comes from the internal registry, and only from there
@acme:registry=https://npm.acme.internal/
//npm.acme.internal/:_authToken=${NPM_TOKEN}

# Python, risky: two indexes, no priority, highest version wins
pip install --extra-index-url https://pypi.acme.internal/simple acme-utils

# Python, safer: one index you control, which proxies PyPI and reserves your names
pip install --index-url https://pypi.acme.internal/simple acme-utils
```
*npm's docs: a scope only ever points to one registry, and once associated, installs for that scope request packages from that registry instead. Also register your internal names on the public registry, as PyTorch did.*

**Defender view.** Prevent: scopes or namespaces for every internal package; a single index URL that proxies the public registry; placeholder registrations of internal names. Detect: alert when a build installs a package whose name matches your internal naming pattern from a public source; watch DNS logs for long, encoded subdomains, the channel Birsan and the torchtriton binary both used. Respond: treat any machine that ran the impostor as compromised (lesson 18).

**Quiz:** Why does moving internal packages under an npm scope such as @acme defeat dependency confusion?
A. npm refuses to publish scoped packages publicly
B. A scope maps to exactly one registry, so the resolver never asks the public registry for @acme packages
C. Scoped names are encrypted
D. Scoped packages cannot have install scripts

*Answer:* B. A scope maps to exactly one registry, so the resolver never asks the public registry for @acme packages. npm's documentation: scopes have a many-to-one relationship with registries; a scope only ever points to one registry. The public registry is simply not consulted for that name. (Also claim the @acme scope publicly so nobody else can.)

**Quiz:** A team uses `pip install --extra-index-url <private>` and their internal package is version 3.2.0. An attacker publishes the same name on PyPI as 3.1.9. What does pip install?
A. Both versions side by side
B. Nothing; pip errors on duplicate names
C. 3.1.9, because PyPI is the main index
D. 3.2.0, because it is the best match across all indexes

*Answer:* D. 3.2.0, because it is the best match across all indexes. No index has priority and the highest matching version wins, so here the private 3.2.0 wins. The attack only works when the attacker picks a higher number, which is why Birsan used high versions. The design flaw remains: whoever publishes the highest number decides.

## Lesson 6: Maintainer takeover: when the real publisher ships malware

Typosquatting needs a wrong name. A stronger attack uses the right name: become, or impersonate, the package's real publisher. Every version then arrives through the trusted channel, with the trusted name, to everyone whose ranges allow it. There are three ways in.

1. **Be given access.** event-stream (2018): the maintainer handed publish rights to a helpful stranger.
2. **Steal the account.** ua-parser-js (2021), chalk and debug (2025), axios (2026).
3. **Steal publishing tokens and automate.** The Shai-Hulud worm (2025).

**event-stream, continued.** flatmap-stream 0.1.1 read AES-encrypted data from a file disguised as a test fixture, and used the *description* of the package that imported it as the decryption key. Only one project's description worked: Copay, a Bitcoin wallet. Inside Copay's release build, the decrypted code modified the app so that wallets holding more than 100 Bitcoin or 1,000 Bitcoin Cash sent their keys to an attacker server. npm reported that Copay versions 5.0.2 to 5.1.0 shipped it. Everywhere else the code did nothing, which is why it stayed hidden from September to November 2018.

**ua-parser-js (October 2021).** The maintainer, Faisal Salman, noticed their inbox flooded with spam (likely cover), then that versions 0.7.29, 0.8.0 and 1.0.0 had been published from their hijacked npm account ([issue #536](https://github.com/faisalman/ua-parser-js/issues/536)). Reports linked from that issue describe a cryptominer and a password stealer. GitHub's advisory told users to treat any computer with those versions as fully compromised.

**chalk and debug (September 2025).** The maintainer of chalk, debug and other very popular packages received a phishing email from `support@npmjs.help`, a lookalike of npm's real domain. With the stolen login, the attacker published malicious versions of 18 packages that hooked browser `fetch` and wallet APIs to swap cryptocurrency addresses, as the security company Aikido found ([Aikido](https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised)).

**Shai-Hulud (September 2025).** Named after the giant sandworms of Frank Herbert's novel Dune (the malware dumped stolen credentials into a public GitHub repository it named Shai-Hulud, and planted a workflow file called shai-hulud-workflow.yml), it was a self-replicating worm: once running on a developer's machine it harvested GitHub tokens and cloud keys, then used the victim's own npm access to inject itself into that developer's other packages and publish them. CISA (the US Cybersecurity and Infrastructure Security Agency) reported over 500 packages compromised ([CISA](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)).

**axios (March 2026).** The lead maintainer's computer was infected through a targeted social engineering campaign that began about two weeks earlier, giving the attacker the npm credentials ([post-mortem](https://github.com/axios/axios/issues/10636)).

**Animation: axios: about three hours in the open (hours from 30 March 00:00 UTC)**
1. 05:57 on 30 March: plain-crypto-js 4.2.0 appears on npm, likely a plain clone of crypto-js, so the name already exists when it is needed.
2. 00:21 on 31 March: axios 1.14.1 is published from the maintainer's account, adding plain-crypto-js 4.2.1. Around 01:00, 0.30.4 follows.
3. Around 01:00 outside researchers detect it and file issues; the attacker deletes them with the hijacked account. At 01:38 a co-maintainer opens a pull request to deprecate the versions and contacts npm.
4. 03:15: npm removes the malicious versions; 03:29 plain-crypto-js goes too. Exposure window: 2.9 hours. Anyone who installed fresh in that window must assume compromise.

A detection signal existed. Datadog noticed that axios 1.14.0 had been published through **trusted publishing** (the registry accepts a publish only from a named CI workflow, proven with a short-lived OIDC token; OIDC is OpenID Connect, a standard way for one service to vouch for an identity). 1.14.1 came from a personal session instead, with no provenance (a signed record of which workflow built it, lesson 13). Yet npm accepted it: npm's docs say a trusted publisher is allowed in addition to traditional tokens and manual publishes, and recommend setting the package to "Require two-factor authentication and disallow tokens". The axios maintainers' fix was to publish only through the OIDC trusted-publishing flow, with immutable releases.

Consumers can add a **cooldown**: npm's `min-release-age` setting installs only versions older than a given number of days. Most hijacked versions in this lesson were pulled within hours or days.

```
# Who published each version? CI via trusted publishing, or a person?
npm view axios@1.14.0 _npmUser
npm view axios@1.14.1 _npmUser        # showed the takeover; 1.14.1 is now removed, so this errors

# Check registry signatures and provenance of everything installed
npm audit signatures

# Consumer cooldown: never install a version younger than 7 days
npm config set min-release-age 7
```
*Defender commands. A change in how a package is published (CI to laptop, new maintainer, missing provenance) is one of the few early signals of a takeover.*

> **key:** For maintainers: phishing-resistant MFA (security keys or passkeys using WebAuthn, the W3C Web Authentication standard, which ties each login to the real site's domain so a lookalike page gets nothing usable), publish only from CI with trusted publishing, and disallow token publishes. For consumers: lockfiles, a release-age cooldown, and alerts on publisher changes.

**Quiz:** axios 1.x was already set up for trusted publishing from GitHub Actions. Why could the attacker still publish 1.14.1 from a stolen account?
A. The package still accepted traditional token and manual publishes alongside the trusted publisher
B. The attacker compromised GitHub Actions itself
C. Trusted publishing only applies to scoped packages
D. npm does not check two-factor authentication

*Answer:* A. The package still accepted traditional token and manual publishes alongside the trusted publisher. Configuring a trusted publisher adds a path; it does not close the others unless the package is set to disallow tokens. The axios post-mortem names publishing from a personal account as an avoidable risk.

**Quiz:** Why could Shai-Hulud spread from package to package without a human attacker choosing each target?
A. Each infected developer's own npm credentials let it publish infected versions of that developer's other packages
B. It relied on dependency confusion
C. It used typosquatted names
D. It exploited a bug in the npm registry

*Answer:* A. Each infected developer's own npm credentials let it publish infected versions of that developer's other packages. That is what makes it a worm: the stolen credentials of each victim become the delivery channel to the next set of packages. Short-lived, CI-only publishing credentials break the loop.

## Lesson 7: Protestware: when the legitimate maintainer is the threat

Every attack so far had an outsider pretending to be the publisher. SLSA lists a threat no tool fixes, threat A: a producer with an otherwise good reputation intentionally creates a malicious revision. The signature is genuine, the account is genuine, the provenance is genuine, because the person really is the maintainer.

**Protestware** (protest plus software) is the best-known form: a maintainer deliberately breaks or weaponises their own package to make a point. The users did nothing except depend on a range.

**colors and faker (January 2022).** `colors`, a library for coloured terminal output with over 20 million weekly downloads according to Snyk, received versions 1.4.1, 1.4.2 and 1.4.44-liberty-2 between 8 and 9 January from its own maintainer. They contained an infinite loop that printed garbled text and hung any program that loaded the package ([GitHub advisory](https://github.com/advisories/GHSA-5rqg-jm4f-cqx7)). Days earlier the same maintainer had replaced `faker`, a test-data generator, with an empty 6.6.6 release. Snyk's advice: go back to colors 1.4.0, and pin versions so installs cannot float to a new release ([Snyk](https://snyk.io/blog/open-source-npm-packages-colors-faker/)).

**node-ipc (March 2022).** The maintainer of node-ipc published 10.1.1 and 10.1.2 with code that overwrote files on machines whose IP address geolocated to Russia or Belarus ([GitHub advisory](https://github.com/advisories/GHSA-97m3-w2cp-4xx6), CVE-2022-23812). After removing that, they added `peacenotwar` to 9.2.2, which wrote a protest file to the desktop and reached Vue CLI users through a `^9` range (lesson 2).

**Animation: Which defences see a producer attack?**
1. The maintainer publishes colors 1.4.1 from their own account, from their own repository. Every authenticity check will pass.
2. Signature and provenance checks: pass. They prove who published and how it was built, and both answers are 'the real maintainer'.
3. A committed lockfile used with npm ci: the build keeps 1.4.0 until someone updates. Builds pinned this way never saw the bad versions.
4. A release-age cooldown and a reviewed diff of each update: the infinite loop is obvious in the diff, and within days the advisory exists.
5. Behaviour monitoring in CI and production (a process spinning at full CPU, a write outside the project) catches what review misses.

```
{
  "dependencies": {
    "some-cli": "^3.2.0"
  },
  "overrides": {
    "colors": "1.4.0"
  }
}
```
*npm `overrides` force one version of a package everywhere in the tree, including transitive copies you do not control. A quick containment move while upstream packages catch up.*

> **warn:** Misconception: "Signed packages are safe packages." A signature answers 'did this come from the expected publisher, unmodified?'. It cannot answer 'does the publisher mean well?'. Protestware, and the xz backdoor (a trusted maintainer by then), passed every authenticity check.

**Quiz:** A CI pipeline runs `npm ci` with a lockfile committed in December 2021 containing colors 1.4.0. What happens on 9 January 2022?
A. npm ci fails because a newer version exists
B. It installs 1.4.0, as recorded in the lockfile
C. It installs colors 1.4.44-liberty-2 because it is newer
D. It installs 1.4.1 because ^ allows minor updates

*Answer:* B. It installs 1.4.0, as recorded in the lockfile. `npm ci` installs exactly the lockfile. New releases only enter when someone updates the lockfile, which is the window in which review and cooldowns help.

**Quiz:** Which control would NOT have flagged colors 1.4.1 as suspicious?
A. Verifying the package's registry signature
B. Waiting seven days before adopting new versions
C. Noticing a test process stuck at 100 percent CPU
D. Reading the diff between 1.4.0 and 1.4.1

*Answer:* A. Verifying the package's registry signature. The signature was valid: the real maintainer published it. Diff review, cooldowns and behaviour monitoring all look at what the code does or how the community reacts, which is where a producer attack shows.

## Lesson 8: Build system compromise: SolarWinds, CCleaner and 3CX

The build server is the most trusted machine most companies own. It sees all the source, pulls every dependency, often holds the code-signing key, and whatever it outputs is shipped as "ours". It is also rarely watched like a production server. Compromise it and you can change the product without touching the source anyone reviews.

You met SolarWinds in threat-modeling-principles: SUNSPOT, malware on the Orion build server, watched for `MsBuild.exe` (the Visual Studio build engine), swapped `InventoryManager.cs` for a backdoored copy during the build, and put the original back. Here we ask the build-security question: why did nothing notice, and what would have?

CrowdStrike's analysis ([SUNSPOT](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)) shows an attacker designing against the defences that existed:

- It checked running processes every second, so the swap happened before the compiler read the file.
- It verified an MD5 hash of the original file before replacing it, because a failed build would prompt troubleshooting.
- It kept a backup with a `.bk` extension and restored the clean source when MsBuild exited, so the repository and the build directory both looked clean afterwards.

SolarWinds' own timeline: earliest suspicious activity September 2019, a test modification in the October 2019 release, malicious builds from 20 February 2020, and the attackers removing the SUNBURST code from their environment in June 2020 ([SolarWinds](https://orangematter.solarwinds.com/2021/01/11/new-findings-from-our-investigation-of-sunburst/)). The output was then signed with SolarWinds' real certificate, so every downstream check passed.

**CCleaner (2017)**, a Windows clean-up tool, came earlier. Avast, the antivirus firm that had just bought its maker Piriform, reported it was modified during the build process to include a backdoor; 2.27 million users got the signed 32-bit and cloud versions ([Avast](https://blog.avast.com/update-to-the-ccleaner-5.33.6162-security-incident)).

**3CX (2023)**, a business phone software maker, added a twist. Mandiant (a Google incident response firm) found that a 3CX employee had installed X_TRADER, trading software from Trading Technologies that had itself been trojanised in an earlier supply chain attack; it was signed with Trading Technologies' real certificate. From that one PC the attacker harvested credentials, moved laterally (from machine to machine), and compromised both the Windows and macOS build environments, then shipped trojanised 3CX DesktopApp builds to customers. Mandiant called it the first time it had seen a software supply chain attack lead to another one ([Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise/)).

**Animation: 3CX: a supply chain attack launched from another supply chain attack**
1. First chain: X_TRADER's installer on Trading Technologies' own site is trojanised, still signed with the company's certificate.
2. A 3CX employee installs it on their computer. The backdoor gives the attacker a foothold inside 3CX.
3. The attacker harvests credentials and moves laterally until they control the Windows and macOS build environments.
4. Second chain: the builds produce 3CX DesktopApp builds up to 18.12.416 with malicious code, signed and offered on 3CX's own website.
5. Customers install a trusted update. Every hop used a legitimate channel; no customer did anything wrong.

**What would have caught a SUNSPOT-style swap?** Not source review: the repository was clean. Not signing: the build signed whatever it produced. The controls that work all compare or isolate:

- **Independent rebuilds.** Build the same commit on a second, separately administered system and compare output hashes. A file swapped on one builder makes the digests differ. This needs reproducible builds (lesson 11).
- **Ephemeral, isolated builders.** A fresh virtual machine or container per build, destroyed afterwards, leaves no place for a persistent implant, and SLSA Build L3 requires that runs cannot influence one another (lesson 13).
- **Keep signing keys off build hosts**, in a hardware security module (HSM, a device that signs without ever releasing the key) or a separate signing service that only signs artifacts with valid provenance.
- **Monitor build servers like production**: endpoint detection and response (EDR) agents, process creation logs, and alerts on unexpected scheduled tasks (SUNSPOT persisted as one).

```
# Release gate: two builders, separate admins and networks, same commit
COMMIT=4f2c9e1
A=$(ssh builder-a "cd /src && git checkout -q $COMMIT && make release >/dev/null && sha256sum dist/app.bin" | cut -d' ' -f1)
B=$(ssh builder-b "cd /src && git checkout -q $COMMIT && make release >/dev/null && sha256sum dist/app.bin" | cut -d' ' -f1)

if [ "$A" = "$B" ]; then
  echo "match $A: sign and publish"
else
  echo "MISMATCH: builder A $A, builder B $B; stop and investigate" >&2
  exit 1
fi
```
*Simplified sketch of a two-builder comparison. It only works if the build is reproducible; otherwise timestamps alone make every pair differ.*

**Quiz:** SUNSPOT replaced a source file only while MsBuild was running and restored it afterwards. Which check would most likely have exposed it?
A. Verifying the code-signing signature on the shipped DLL (dynamic-link library, a Windows code file)
B. Code review of the git repository
C. Running unit tests
D. Rebuilding the same commit on an independent builder and comparing hashes

*Answer:* D. Rebuilding the same commit on an independent builder and comparing hashes. The repository was clean and the signature was genuine. Only something that compares the build output against an independent build of the same source sees the difference.

**Quiz:** What made 3CX 'a supply chain attack caused by another supply chain attack'?
A. Two different groups attacked 3CX at the same time
B. The initial access came from trojanised third-party software (X_TRADER) that an employee installed
C. 3CX's customers were attacked through their own vendors
D. 3CX used a vulnerable npm package

*Answer:* B. The initial access came from trojanised third-party software (X_TRADER) that an employee installed. Mandiant traced the initial compromise to the trojanised X_TRADER installer, itself the product of an earlier supply chain compromise at Trading Technologies.

## Lesson 9: CI secrets: Codecov and the keys inside every pipeline

**CI/CD** means continuous integration and continuous delivery (or deployment): every change is automatically built, tested and, often, shipped. To ship, a pipeline needs **secrets**: registry tokens to publish packages, cloud keys to deploy, signing keys to sign releases. They are usually handed to jobs as environment variables, which means any code running in that job, including every tool and dependency it downloads, can read them with one call.

That makes CI the place where one stolen secret becomes the next attack. tj-actions, Trivy and LiteLLM (lesson 10) were each made possible by a token stolen from someone's CI.

**Codecov (2021).** Codecov is a code-coverage service; many pipelines ran its Bash Uploader by downloading and executing a script. Codecov's post-mortem ([Codecov](https://about.codecov.io/apr-2021-post-mortem/)) gives the chain:

1. Codecov's public self-hosted Docker image had a Google Cloud Storage service-account HMAC key in an **intermediate layer**. Docker images are stacks of layers; deleting a file in a later layer does not remove it from the earlier one, and anyone can download every layer.
2. From 31 January 2021 the attacker periodically modified the uploader script in that storage bucket.
3. The modified script sent the output of `git remote -v` and the entire environment (`env`) of each CI job to a server the attacker controlled.
4. On 1 April 2021 a customer noticed that the SHA-256 of the script they downloaded did not match the one published on GitHub, and reported it.

HashiCorp, one victim, rotated the GPG key (GNU Privacy Guard, a free OpenPGP signing tool) it used to sign all its releases ([HashiCorp](https://discuss.hashicorp.com/t/hcsec-2021-12-codecov-security-event-and-hashicorp-gpg-key-exposure/23512)): a release-signing key had been sitting in a CI environment.

**Animation: Codecov: one changed script, every customer's environment**
1. The attacker pulls Codecov's public Docker image and finds a storage credential in an intermediate layer.
2. They overwrite the Bash Uploader in Codecov's storage bucket. Codecov's own systems never change it, so nobody there sees a commit.
3. Thousands of CI jobs run the usual one-liner: download the script and execute it.
4. One added line posts the job's git remote and full environment, including every secret variable, to the attacker. Coverage still uploads normally.
5. 1 April 2021: a customer compares the script's SHA-256 with the value on GitHub, sees a mismatch, and reports it.

```
# Vulnerable image build: the key stays in the COPY layer forever
FROM python:3.12-slim
COPY gcs-key.json /tmp/key.json
RUN publish-assets --key /tmp/key.json && rm /tmp/key.json

# Fixed: BuildKit secret mount; the key is never written to any layer
# syntax=docker/dockerfile:1
FROM python:3.12-slim
RUN --mount=type=secret,id=gcs,target=/run/secrets/gcs \
    publish-assets --key /run/secrets/gcs
# build with: docker build --secret id=gcs,src=gcs-key.json .
```
*Illustrative Dockerfiles (Codecov did not publish theirs). Each Dockerfile instruction makes a layer; a later `rm` hides the file but the earlier layer still contains it. A BuildKit (Docker's build engine) secret mount exists only while that RUN executes.*

**Defender view for CI secrets.**

- **Fewer, shorter-lived secrets.** Use OIDC federation so the job proves its identity to the cloud or registry and receives a token that expires in minutes, instead of storing a long-lived key. npm and PyPI trusted publishing work this way.
- **Scope.** Give secrets only to the job and step that needs them. The test job that runs third-party code should have none.
- **Verify what you execute.** Pin and hash-check downloaded tools; better, verify a signature (lesson 12). Codecov was caught by exactly this check.
- **Restrict egress.** A build that can only reach your registry cannot post its environment to an arbitrary server.
- **Detect.** Secret scanning on logs and images, and alerts on unusual use of CI credentials (a deploy key used from an unknown IP address).

> **tip:** Codecov's advice to affected customers is a good first step after any CI compromise: run `env` in the affected pipeline, list every variable it prints, and rotate each one that is sensitive.

**Quiz:** Codecov's attacker never touched Codecov's git repository. Why didn't that protect anyone?
A. The attacker deleted the repository
B. Customers downloaded the script from a storage bucket at run time, so the bucket was the real source of truth
C. GitHub was also compromised
D. Git repositories cannot store shell scripts

*Answer:* B. Customers downloaded the script from a storage bucket at run time, so the bucket was the real source of truth. What runs is what is downloaded, not what is in git. The customer who compared the downloaded script with the published hash checked the right thing.

**Quiz:** A pipeline needs to publish a package. Which setup leaves the least for a Codecov-style script to steal?
A. The token hard-coded in the workflow file
B. The token only in the publish job, as an environment variable
C. OIDC trusted publishing in a dedicated publish job that runs no third-party tools
D. A long-lived registry token stored as a repository secret, available to all jobs

*Answer:* C. OIDC trusted publishing in a dedicated publish job that runs no third-party tools. With OIDC there is no stored token at all; the short-lived credential is minted for that job and expires. Isolating the publish job keeps third-party code away from it.

## Lesson 10: GitHub Actions attacks: pwn requests, injection and moving tags

GitHub Actions is GitHub's CI system. A **workflow** is a YAML file (YAML Ain't Markup Language, a plain-text configuration format) in `.github/workflows/`. It names **triggers** (`on: push`, `on: pull_request`), and **jobs** made of **steps**. A step either runs shell commands (`run:`) or calls a reusable **action** by reference: `uses: owner/repo@ref`, where `ref` is a tag, branch or commit. Jobs execute on a **runner**, a virtual machine GitHub provides or a self-hosted machine you register. A **pull request** (PR) asks to merge changes, often from a **fork**, someone's own copy of the repository. Each run gets a `GITHUB_TOKEN` for the repository and whatever secrets the workflow passes in.

Three mistakes account for most real compromises, each documented by GitHub Security Lab, GitHub's own vulnerability research team.

**1. Running untrusted code with privileges.** For a pull request from a fork, the `pull_request` trigger gives a read-only token and no secrets. `pull_request_target` was added for tasks such as labelling PRs; it runs in the context of the target repository, with a write token and secrets. Security Lab: combining pull_request_target with an explicit checkout of the untrusted PR is a dangerous practice, and even `npm install` runs the PR author's code. They call the result a **pwn request** ([Security Lab](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)).

**2. Expression injection.** `${{ ... }}` expressions are substituted into a `run:` script *before* the shell runs it. A PR title or branch name containing a double quote and a semicolon closes the string and starts a new command. The fix is to pass untrusted values through an environment variable, so the shell treats them as data.

**3. Mutable references.** A tag like `@v45` is a movable pointer. GitHub's hardening guide: pin to a full-length commit SHA, because changing what it points to would need a SHA-1 collision for a valid Git object; a tag can be moved or deleted if a bad actor gains access to the action's repository (pin a SHA that a tag on the real repository points to, and remember a pinned action can still fetch unpinned code when it runs).

```
name: pr-checks
on:
  pull_request_target:            # runs with repo secrets and a write token, even for forks
    types: [opened, synchronize]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}   # the PR author's code
      - run: npm install && npm test                        # runs it, secrets in reach
      - uses: some-org/changed-files@v45                    # a tag: can be moved
      - run: echo "Checking ${{ github.event.pull_request.title }}"   # title pasted into shell
        env:
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```
*Vulnerable. Every numbered mistake at once: privileged trigger, checkout of the PR head, install scripts with secrets in reach, a movable tag, and an expression pasted into shell.*

```
name: pr-checks
on: pull_request                  # fork PRs get a read-only token and no secrets
permissions:
  contents: read                  # least privilege for GITHUB_TOKEN
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@df4cb1c069e1874edd31b4311f1884172cec0e10  # v6.0.3
        with:
          persist-credentials: false
      - run: npm ci --ignore-scripts && npm test
      - uses: some-org/changed-files@<full 40-character commit SHA>  # pinned
      - run: echo "Checking $TITLE"            # passed as data, not as script text
        env:
          TITLE: ${{ github.event.pull_request.title }}
```
*Fixed. The checkout SHA is the real one GitHub Security Lab pins in its own example. If the job truly needs secrets for PR results, split it: an unprivileged pull_request job uploads results, and a separate workflow_run job with write access treats those results as untrusted data: it extracts them outside the workspace, never executes them, and never pastes their contents into a run: script or GITHUB_ENV.*

**tj-actions/changed-files (March 2025).** Used by over 23,000 repositories, per Unit 42 (Palo Alto Networks' research team). An attacker with a stolen token for the project's bot moved the action's version tags, v1 up to v45.0.7, to a malicious commit. Every workflow using a tag ran code that dumped the runner's memory, including secrets, into the job log, double base64-encoded; in public repositories those logs are public ([CISA](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction), CVE-2025-30066). Wiz, a cloud security company, noted that hash-pinned users were not impacted unless they updated to an impacted hash during the window.

Unit 42 traced the chain backwards: a pull_request_target workflow in a SpotBugs repository (a Java static-analysis tool) leaked a maintainer's token in December 2024; that token reached reviewdog/action-setup; tj-actions used reviewdog through tj-actions/eslint-changed-files; and from there the tj-actions bot token was taken ([Unit 42](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)).

**Animation: Moving tags: what @v45 meant before and during the attack**
1. Normally each tag names one reviewed commit. A workflow with @v45.0.7 runs commit a1b2; one pinned to the SHA a1b2 runs the same thing.
2. The attacker pushes a malicious commit, 0e58, and force-moves every version tag to it. Nothing in the consumers' workflow files changes.
3. Result: tag users run the payload and leak secrets into logs. The SHA-pinned workflow still runs a1b2, because a commit hash names exact content and cannot be moved.

The pattern repeated in March 2026. Attackers used compromised credentials, obtained through a pull_request_target workflow in Trivy's own repository ([Snyk](https://snyk.io/articles/trivy-github-actions-supply-chain-compromise)), to force-push 76 of 77 version tags of aquasecurity/trivy-action, a popular security scanner, to credential-stealing code ([Trivy advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). LiteLLM's pipeline ran the unpinned scanner; it stole LiteLLM's PyPI publishing token, and backdoored litellm 1.82.7 and 1.82.8 appeared on PyPI five days later. Trivy's advisory notes that the release protected by GitHub's immutable releases feature was not affected.

**Defender view.** Prevent: pull_request over pull_request_target, `permissions:` set to read by default, untrusted values via `env:`, actions pinned to SHAs (GitHub now also documents workflow dependency lockfiles that pin transitive actions too), and no self-hosted runners for public repositories. Detect: OpenSSF Scorecard (an automated repository checker from the Open Source Security Foundation, lesson 15) checks for dangerous workflows, token permissions and pinning; network monitoring on runners spotted tj-actions first. Respond: CISA's steps, in lesson 18.

**Quiz:** A workflow uses `on: pull_request_target` and checks out the PR's head commit, but passes no secrets to any step. Is it safe?
A. No, but only for private repositories
B. Yes, because no secrets are referenced
C. Yes, if the job only runs npm install
D. No: the job still has a repository token, with write access unless permissions are restricted, that the PR's code can read, by default also saved in .git/config by checkout

*Answer:* D. No: the job still has a repository token, with write access unless permissions are restricted, that the PR's code can read, by default also saved in .git/config by checkout. Security Lab answers this exact question: the read/write GITHUB_TOKEN is in memory, and actions/checkout persists it on disk unless persist-credentials is false. npm install alone runs the PR author's install scripts.

**Quiz:** Why did pinning tj-actions/changed-files to a full commit SHA protect users when pinning to v45.0.7 did not?
A. A commit SHA identifies exact content; moving it would need a SHA-1 collision, while a tag is a pointer anyone with write access can move
B. Version tags are deleted after 30 days
C. SHAs are secret, so attackers cannot guess them
D. GitHub scans SHA-pinned actions for malware

*Answer:* A. A commit SHA identifies exact content; moving it would need a SHA-1 collision, while a tag is a pointer anyone with write access can move. This is GitHub's own rationale. Pinning swaps 'whatever this tag means today' for 'exactly this content', which is the same idea as a lockfile.

## Lesson 11: Reproducible builds: proving a binary came from its source

You can read source code, but you run binaries. How do you know the binary is what that source produces? Lesson 8's answer was: build it again yourself and compare. That only works if two honest builds produce identical bytes.

The Reproducible Builds project defines it: a build is reproducible if, given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts. Comparison is by cryptographic hash. Most builds are not reproducible by default, for boring reasons: they stamp the current time into files, list directory entries in whatever order the filesystem returns, embed the build machine's path or username, or depend on the locale.

```
import hashlib, io, os, tarfile, time

def build(mtime):
    """Pack one source file into a tar archive and return its SHA-256."""
    src = b"print('hello')\n"
    buf = io.BytesIO()
    with tarfile.open(fileobj=buf, mode="w", format=tarfile.PAX_FORMAT) as tar:
        info = tarfile.TarInfo("app/main.py")
        info.size, info.mtime = len(src), mtime
        info.uid = info.gid = 0
        info.uname = info.gname = ""
        tar.addfile(info, io.BytesIO(src))
    return hashlib.sha256(buf.getvalue()).hexdigest()[:16]

# naive: the build stamps the current time into the archive
a = build(int(time.time())); time.sleep(1.1)
b = build(int(time.time()))
print("naive:     ", a, b, "same" if a == b else "DIFFERENT")

# reproducible: every builder uses the same SOURCE_DATE_EPOCH
epoch = int(os.environ.get("SOURCE_DATE_EPOCH", "1700000000"))
c, d = build(epoch), build(epoch)
print("with epoch:", c, d, "same" if c == d else "DIFFERENT")
```
*Runnable. Output from two runs: naive digests differ every time (a083eaea... vs 86982621...), while both epoch builds print f71f67b1cd44d642, on every run and every machine.*

**Animation: Two builders, same source: do the hashes agree?**
1. Naive build: identical source and tools, but each builder records its own clock time in the archive, so the first 16 hex digits of the SHA-256 differ.
2. Both builders read SOURCE_DATE_EPOCH (here 1700000000) and use it for every timestamp. The digests now match exactly.
3. Now tamper on builder B (a SUNSPOT-style swap of one file during the build). The digest changes and the comparison stops the release.

`SOURCE_DATE_EPOCH` is the project's convention for the timestamp problem: an environment variable holding the last modification time of the source, in seconds since 1 January 1970 UTC, which build tools use instead of the current time. Other fixes: sort file lists, normalise file ownership and permissions (as the script does with uid, gid and names), build in a fixed path, and pin the toolchain version. Debian has worked for years to make its packages reproducible, so independent rebuilders can check what the official servers produced.

Reproducibility turns trust in one build server into a check anyone can run. It is how lesson 8's two-builder gate becomes practical, and why SLSA's Build L2 allows the signed provenance to come from an after-the-fact reproducible build.

> **warn:** Reproducible builds prove the binary matches *the source you built from*. They say nothing about which source that should be. xz 5.6.1's release tarball contained a malicious build script missing from git; rebuilding the tarball reproduces the backdoor perfectly. Compare release archives against the tagged git tree too (Arch Linux switched xz to building from git when the backdoor was disclosed).

**Predict:** Two builders compile the same commit with the same compiler version and get different hashes. Name two innocent causes before you assume tampering.

*Answer:* Common innocent causes: an embedded build timestamp (`__DATE__` in C, archive mtimes), file ordering that follows the filesystem, the absolute build path or username embedded in debug info, locale or timezone differences, or a dependency resolved to a different version because no lockfile was used. Fix those first; once the build is reproducible, a mismatch becomes a strong signal.

**Quiz:** What does a successful independent reproduction of a release binary prove?
A. That every dependency is free of vulnerabilities
B. That the source code contains no backdoor
C. That the published binary is exactly what the stated source and build instructions produce, so the build step was not tampered with
D. That the maintainer is trustworthy

*Answer:* C. That the published binary is exactly what the stated source and build instructions produce, so the build step was not tampered with. It moves trust from 'the build server was clean' to 'the source is what we think'. The source itself still needs review, and its provenance still matters.

## Lesson 12: Signing artifacts: from long-lived keys to Sigstore

Recall from crypto-building-blocks: a digital signature made with a private key can be checked by anyone with the matching public key, and proves the signed bytes were not changed since signing. For software, signing answers one question: did this artifact come, unmodified, from the expected signer?

Traditional signing (GPG keys, Windows code-signing certificates) has three practical problems, which the Sigstore documentation lists: **identity** (how do you know whose key this is?), **key management** (how do you keep a long-lived private key from being stolen?), and **revocation** (if it is stolen, how do you tell everyone?). Codecov showed the second: HashiCorp's release-signing key had to be rotated because it was exposed in CI.

**Sigstore**, an open source project under the OpenSSF (Open Source Security Foundation), replaces long-lived keys with identity:

- The client, such as **cosign** (Sigstore's command-line signer), makes a fresh key pair for a single signature.
- It asks **Fulcio**, Sigstore's certificate authority, for a certificate, proving identity with an OIDC token: an email login, or a CI job's workflow identity. Fulcio issues a short-lived certificate binding that identity to the public key. The private key is discarded after one use.
- The signature, certificate and artifact digest are recorded in **Rekor**, an append-only **transparency log**: a public ledger where entries can be added but never quietly changed, so anyone can audit what was signed under an identity.

Hence **keyless** signing: there is still a key, but no long-lived one for anyone to steal.

**Animation: Keyless signing in a CI job, then verification**
1. The release job asks the CI platform for an OIDC token that says, in effect, 'I am workflow release.yml of repository acme/app on tag v2.1.0'.
2. cosign makes a one-time key pair and sends the public key plus the token to Fulcio, which checks the token and issues a short-lived certificate.
3. cosign signs the artifact, records the signing event in Rekor, and throws the private key away. The bundle holds signature, certificate and log proof.
4. A user verifies: signature valid, certificate chains to Sigstore's root, identity and issuer match what they expect, and the entry is in the log.

```
# Sign a release file in CI (keyless: identity comes from the job's OIDC token)
cosign sign-blob app-2.1.0.tar.gz --bundle app-2.1.0.sigstore.json

# Verify: say exactly WHO must have signed it, and which OIDC issuer vouched
cosign verify-blob app-2.1.0.tar.gz --bundle app-2.1.0.sigstore.json \
  --certificate-identity=https://github.com/acme/app/.github/workflows/release.yml@refs/tags/v2.1.0 \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com

# For a container image, `cosign verify <image>` with the same two flags prints:
Verification for registry.example.com/acme/app@sha256:<digest> --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - The claims were present in the transparency log
  - The signatures were integrated into the transparency log when the certificate was valid
  - The code-signing certificate was verified using trusted certificate authority certificates
```
*Commands from the Sigstore quickstart and verification cheat sheet. The verify output is illustrative: check messages taken from cosign's source, not a captured run; real lines vary by cosign version and options. Repository and digest are placeholders.*

> **warn:** Verifying 'signed by somebody' proves nothing: an attacker can get a valid Sigstore certificate for their own identity in seconds. The security comes from `--certificate-identity` and `--certificate-oidc-issuer`, which you must set to the one workflow or person you actually expect.

**What signing does not prove.** It proves origin and integrity after signing, nothing about intent or content. xz's maintainer Lasse Collin noted that the backdoored 5.6.0 and 5.6.1 tarballs were created and signed by Jia Tan, a real maintainer at the time. SolarWinds, CCleaner and 3CX shipped malware signed with the vendors' genuine certificates, because the malware was inserted before signing. Signing protects the **distribution** stage (SLSA threat G). It must be combined with provenance (next lesson), build integrity and source controls.

npm uses Sigstore for its provenance statements: a package published with provenance is signed by Sigstore's public servers and logged in the transparency log, and `npm audit signatures` checks them.

**Quiz:** A team verifies container images with cosign but sets `--certificate-identity-regexp='.*'` and `--certificate-oidc-issuer-regexp='.*'`. What does a passing check now prove?
A. Only that someone, anyone, with any OIDC identity signed it and logged the signature
B. That the image has no vulnerabilities
C. Nothing, because cosign rejects wildcard flags
D. That the image was built by the team's release workflow

*Answer:* A. Only that someone, anyone, with any OIDC identity signed it and logged the signature. Wildcards accept every identity, including an attacker's. Sigstore's quickstart uses them only to demonstrate; real policies name the exact signer.

**Quiz:** Why does keyless signing reduce the damage of a CI compromise compared with a GPG key stored as a CI secret?
A. Fulcio scans artifacts for malware before signing
B. There is no long-lived private key to steal; each key lives for one signature, and every signing event is publicly logged
C. Keyless signatures do not need verification
D. Sigstore signatures cannot be forged even by the signer

*Answer:* B. There is no long-lived private key to steal; each key lives for one signature, and every signing event is publicly logged. An attacker inside the job could still sign during that run, but they cannot walk away with a key that works for months, and their signing is visible in Rekor. Compare HashiCorp's forced key rotation after Codecov.

## Lesson 13: Provenance and SLSA levels: a signed record of how it was built

A signature says who released an artifact. **Provenance** says how it was made: which source commit, which build platform, which workflow, which inputs. Like an art dealer's provenance (the documented history of a painting's ownership), it lets you check an artifact's history instead of trusting its seller. In practice provenance is an **attestation**: a signed statement about an artifact, identified by the artifact's hash.

The usual envelope is an **in-toto Statement** (in-toto is a supply chain integrity framework): a `subject` (artifact name and digest) plus a typed `predicate`. SLSA defines the provenance predicate.

```
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    { "name": "app-2.1.0.tar.gz",
      "digest": { "sha256": "<digest of the artifact>" } }
  ],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "<URI naming the build template>",
      "externalParameters": {
        "workflow": { "repository": "https://github.com/acme/app",
                      "ref": "refs/tags/v2.1.0",
                      "path": ".github/workflows/release.yml" }
      },
      "resolvedDependencies": [
        { "uri": "git+https://github.com/acme/app@refs/tags/v2.1.0",
          "digest": { "gitCommit": "<commit SHA>" } }
      ]
    },
    "runDetails": {
      "builder": { "id": "<URI of the hosted build platform>" }
    }
  }
}
```
*Simplified SLSA provenance v1 (placeholders in angle brackets). SLSA says externalParameters are untrusted and MUST be verified downstream: they are what a verifier compares against expectations.*

**SLSA's Build track** grades how much you can trust that provenance:

- **Build L0**: nothing.
- **Build L1, provenance exists**: generated automatically, showing who built it, how, from what. It prevents mistakes such as building from a commit not in the upstream repository, but is trivial to forge.
- **Build L2, hosted build platform**: the platform, not the user, generates and signs the provenance. This prevents tampering after the build.
- **Build L3, hardened builds**: runs cannot influence one another, and the provenance-signing secret is not reachable by user-defined build steps. This prevents tampering during the build, by insiders, stolen credentials or other tenants.

SLSA 1.2 added a **Source track**: L1 version control, L2 preserved history plus source provenance, L3 enforced technical controls on branches, L4 two-party review (two trusted people review every change to protected branches).

**Animation: Which SLSA Build level stops which tampering? (1 = mitigated)**
1. L1 only records the build. Useful against mistakes, such as releasing a build from an unpushed local commit, but anyone can write false provenance.
2. L2: the hosted platform signs the provenance, so altering the artifact after the build, or uploading a laptop build, is caught by verification.
3. L3: isolation between runs and keys kept away from build steps stop a compromised step or tenant from forging provenance during the build. SUNSPOT targeted this gap; L3 still assumes the platform's own admins are trustworthy.
4. No Build level stops a malicious maintainer committing bad source or a hijacked account whose malware is in the source. That is the Source track, plus review.

**Verifying provenance** means checking more than the signature. SLSA's threats list, under external build parameters, shows why: an attacker can run the *real* build platform on an unofficial fork, a different branch, or with different parameters, and get genuine provenance for a bad artifact. The verifier must require that the source repository, ref, workflow and builder match what it expects.

GitHub's CLI does this for artifacts with GitHub attestations; by default it requires the SLSA provenance predicate type.

```
# Verify an artifact's provenance: right repo, right workflow, right tag,
# and not built on a self-hosted runner someone could tamper with
gh attestation verify app-2.1.0.tar.gz \
  --repo acme/app \
  --signer-workflow acme/app/.github/workflows/release.yml \
  --source-ref refs/tags/v2.1.0 \
  --deny-self-hosted-runners

# npm: verify registry signatures and provenance for the installed tree
npm audit signatures
```
*Flags from `gh attestation verify --help`. Each flag answers one SLSA 'external parameters' threat: wrong repository, wrong workflow, wrong ref.*

> **key:** Provenance moves the question from 'do I trust this file?' to 'do I trust this repository, this workflow and this build platform?', which you can check by machine. npm's documentation is explicit that provenance does not guarantee a package has no malicious code; it makes origin verifiable.

**axios as a provenance lesson.** 1.14.0 had provenance from a GitHub Actions workflow; the hijacked 1.14.1 had none and came from a personal session. A consumer policy of 'axios releases must carry provenance from axios/axios's release workflow' would have refused it. That is the practical value of provenance today: not that every attack is impossible, but that a change in how something was built becomes visible and enforceable.

**Quiz:** An attacker forks a project and triggers the project's real, hardened CI on their fork's malicious branch. The resulting artifact has genuine, platform-signed L3 provenance. What stops it?
A. Nothing; L3 provenance means the artifact is trusted
B. Reproducible builds
C. The Rekor transparency log refuses forks
D. The verifier checking that the provenance's source repository and ref match the official repository and release tag

*Answer:* D. The verifier checking that the provenance's source repository and ref match the official repository and release tag. SLSA lists this under external build parameters: the mitigation is that the verifier requires the provenance's source location (and branch or tag) to match expectations.

**Quiz:** Which attack does SLSA Build L3 provenance NOT protect against?
A. A compromised build step forging the provenance
B. Modifying an artifact after the build
C. Uploading a locally built package by hand
D. A maintainer committing a backdoor to the main branch, which is then built normally

*Answer:* D. A maintainer committing a backdoor to the main branch, which is then built normally. The build was faithful to the source; the source was bad. That needs the Source track (enforced review) and human scrutiny, which is exactly the xz problem.

## Lesson 14: SBOMs: an ingredients list you can query when the alarm rings

When the axios advisory landed, every security team asked one question: do we ship axios 1.14.1 or 0.30.4 anywhere? Teams with an inventory answered in minutes. Teams without one grepped repositories by hand for days.

An **SBOM** (software bill of materials) is that inventory. CISA describes it as a nested inventory, a list of ingredients that make up software components. It records every component in a piece of software, its exact version and identifiers, and which component includes which.

US Executive Order 14028 (May 2021) directed the NTIA (National Telecommunications and Information Administration) to publish minimum elements for an SBOM. Its seven data fields are: **supplier name, component name, version of the component, other unique identifiers, dependency relationship, author of SBOM data, and timestamp** ([NTIA](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom)). CISA published updated minimum elements in 2026.

Two formats dominate:

- **SPDX** (System Package Data Exchange, originally Software Package Data Exchange), a Linux Foundation project begun in 2010, recognised as the international standard ISO/IEC 5962:2021.
- **CycloneDX**, an OWASP project (the Open Worldwide Application Security Project) covering components, dependencies, vulnerabilities and VEX (exploitability statements, explained below), standardised by Ecma International as ECMA-424.

Both identify packages with a **purl** (Package URL), such as `pkg:npm/debug@4.4.3`: type, optional namespace, name, version and optional extras in one string that every tool can match.

```
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "metadata": {
    "timestamp": "2026-11-14T02:20:05.425Z",
    "tools": [ { "vendor": "npm", "name": "cli", "version": "10.9.8" } ],
    "component": { "name": "demo-app", "version": "1.0.0",
                   "purl": "pkg:npm/demo-app@1.0.0" }
  },
  "components": [
    { "bom-ref": "debug@4.4.3", "type": "library",
      "name": "debug", "version": "4.4.3",
      "purl": "pkg:npm/debug@4.4.3",
      "hashes": [ { "alg": "SHA-512",
                    "content": "446c305a7c10be455f6af295b76d8518..." } ] },
    { "bom-ref": "ms@2.1.3", "type": "library",
      "name": "ms", "version": "2.1.3", "purl": "pkg:npm/ms@2.1.3" }
  ],
  "dependencies": [
    { "ref": "demo-app@1.0.0", "dependsOn": [ "debug@4.4.3" ] },
    { "ref": "debug@4.4.3", "dependsOn": [ "ms@2.1.3" ] }
  ]
}
```
*Excerpt of the real CycloneDX SBOM that `npm sbom --sbom-format cyclonedx` produced for the demo app from lesson 2 (hash shortened). Components, purls, hashes, and the dependency graph.*

**Animation: From build to answer: an SBOM in use**
1. At build time, a tool generates the SBOM from the exact tree being shipped (the lockfile and installed packages), not from a hand-written list.
2. The SBOM is stored with the artifact, ideally as a signed attestation bound to the artifact's digest, and collected into a central inventory.
3. An advisory arrives: axios 1.14.1 and 0.30.4 are malicious. The advisory names packages by ecosystem and version, which map to purls.
4. Query the inventory for the purls. The answer is a list of products, versions and owners, in minutes instead of days.
5. For each product, publish a VEX statement (Vulnerability Exploitability eXchange): affected, not affected, or fixed, so customers can act without guessing.

```
# Generate at build time
npm sbom --sbom-format cyclonedx > sbom.cdx.json

# Is a bad version in this product?
jq -r '.components[] | .purl' sbom.cdx.json \
  | grep -E '^pkg:npm/(axios@(1\.14\.1|0\.30\.4)|plain-crypto-js@)'
```
*The query side. Run the same grep across every stored SBOM and you have the incident's blast radius.*

> **warn:** An SBOM is a claim about contents, only as complete as the tool that wrote it. It lists what is present, not whether any of it is malicious, and an SBOM made from source can miss what the build pulled in. Generate it from the built artifact, sign it, and keep it with the artifact.

**Quiz:** Which question can an SBOM answer on its own?
A. Is any component in this product malicious?
B. Which of our products contain ms version 2.1.3, and through which dependency path?
C. Is the vulnerable function actually called?
D. Was the build server compromised?

*Answer:* B. Which of our products contain ms version 2.1.3, and through which dependency path?. Inventory and relationships are exactly what an SBOM records. Maliciousness, build integrity and reachability need other data: advisories, provenance and code analysis.

**Quiz:** What is a VEX document for?
A. Encrypting an SBOM
B. Replacing the lockfile
C. Signing artifacts
D. Stating whether a product is actually affected by a known vulnerability, so users can skip non-issues

*Answer:* D. Stating whether a product is actually affected by a known vulnerability, so users can skip non-issues. CISA describes VEX as a form of security advisory that indicates whether a product is affected. It pairs with SBOMs: the SBOM says the component is present; VEX says whether that matters.

## Lesson 15: Scanning dependencies: OSV, advisories and Dependabot

Lockfiles and SBOMs tell you what you have. **Vulnerability scanning** compares that list against databases of known problems. Three sources matter most.

- **OSV** (Open Source Vulnerability) is both a JSON format for advisories and the OSV.dev database and API, which aggregates many ecosystems' advisories under one query.
- The **GitHub Advisory Database** issues **GHSA** IDs (GitHub Security Advisory). GitHub-reviewed advisories are checked for validity and mapped to packages; unreviewed ones are imported automatically from the US National Vulnerability Database. It also publishes **malware advisories**, imported from the npm security team and the OpenSSF Malicious Packages repository. GitHub's copies carry GHSA IDs; the OpenSSF originals appear in OSV with IDs starting `MAL-`.
- Ecosystem tools: `npm audit`, `pip-audit`, and GitHub's **Dependabot**, which raises alerts for your dependency graph and can open pull requests that upgrade to a fixed version.

The OSV API takes a package and version and returns matching advisories. The script below reads a `package-lock.json` and checks every installed package, direct and transitive. Lockfile keys look like `node_modules/debug` or, for nested copies, `node_modules/a/node_modules/b`; taking the text after the last `node_modules/` gives the name, including scoped names such as `@acme/utils`.

**Animation: Checking a lockfile against OSV (real run)**
1. Load the lockfile. Our test file lists three packages: ua-parser-js 0.7.29, event-stream 3.3.6 and ms 2.1.3.
2. Skip the empty key, which is the project itself.
3. First package: POST its name and version to api.osv.dev. One advisory comes back: GitHub's reviewed advisory for the hijacked release, which lists 0.7.30 as the fix.
4. event-stream 3.3.6 matches the advisory shared with flatmap-stream from 2018.
5. ms 2.1.3 has no known advisories. 'ok' means 'nothing known yet', never 'safe'.

```
import json, sys, urllib.request

OSV = "https://api.osv.dev/v1/query"

def query(name, version):
    body = json.dumps({"package": {"ecosystem": "npm", "name": name},
                       "version": version}).encode()
    req = urllib.request.Request(OSV, data=body,
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=20) as resp:
        return json.load(resp).get("vulns", [])

lock = json.load(open(sys.argv[1]))           # package-lock.json, v2 or v3
for path, meta in lock["packages"].items():
    if not path:                              # "" is the project itself
        continue
    name = path.split("node_modules/")[-1]    # handles nested and @scope/name
    found = query(name, meta["version"])
    flag = "!!" if found else "ok"
    print(f"{flag} {name}@{meta['version']}")
    for v in found:
        print("     ", v["id"], v.get("summary", "")[:55])
```
*Runnable with Python 3 and no extra packages: `python3 osv_lock.py package-lock.json`. Output above is from a real run in November 2026; advisory lists only grow.*

**Two very different findings.** Most advisories describe **vulnerabilities**: honest bugs with a fixed version to upgrade to. **Malware** advisories are different: GitHub notes they have no fixed version, because the defining property is that there are no safe versions of the malicious release, and the response is removal plus incident response, not an upgrade.

**Noise is the real problem.** At the time of writing, OSV returns more than 30 advisories for axios 1.14.0, almost all bugs in specific features, alongside the single `MAL-` entry for 1.14.1. Teams prioritise by: malware first; then whether the vulnerable code is reachable from yours; then known exploitation (CISA's KEV, Known Exploited Vulnerabilities, catalogue).

**Project health** is a separate signal. OpenSSF Scorecard grades repositories on checks such as Maintained, Pinned-Dependencies, Token-Permissions and Dangerous-Workflow, which flag risky practices before anything goes wrong.

> **tip:** Scan in two places: in CI on every change (block new malware and serious vulnerabilities from entering) and continuously against what is already deployed, because a package that was clean yesterday can get an advisory today.

**Quiz:** Dependabot opens no pull request for a malware alert on a package you use. Why?
A. The alert is a false positive
B. Dependabot ignores npm packages
C. Malware advisories have no fixed version to upgrade to; the safe action is to remove or replace the package and investigate
D. Malware alerts require a paid plan

*Answer:* C. Malware advisories have no fixed version to upgrade to; the safe action is to remove or replace the package and investigate. GitHub's docs: malware alerts do not contain a fix version, because there are no safe versions of the malicious package. You remove it and treat affected machines as compromised.

**Quiz:** The scanner prints 'ok' for every package. What can you conclude?
A. The project contains no malicious or vulnerable code
B. All dependencies are signed
C. The lockfile is up to date
D. No advisory currently matches those exact versions in the databases queried

*Answer:* D. No advisory currently matches those exact versions in the databases queried. Scanners know only what has been reported. Every malicious package in this course was 'ok' for some time after publication, which is why cooldowns and the other layers exist.

## Lesson 16: xz-utils I: two years of patient social engineering

The xz backdoor (CVE-2024-3094, disclosed 29 March 2024) is the most studied open source supply chain attack. These two lessons take it apart: this one follows the human campaign; the next shows where the payload hid, how it reached the SSH server, and how it was caught.

XZ Utils is a compression library and tool (liblzma is its library). Lasse Collin and Igor Pavlov (author of the LZMA compression algorithm) designed the .xz format with help from others; its first stable specification came out in January 2009. Lasse Collin maintained the project, in their own words an unpaid hobby project. It ships in almost every Linux distribution. Russ Cox, a software engineer who led Google's Go programming language project, reconstructed the timeline from mailing lists and git history ([Cox](https://research.swtch.com/xz-timeline)); the dates below come from it.

**Animation: From first patch to disclosure (months since October 2021)**
1. 29 Oct 2021: a contributor using the name Jia Tan sends a first, harmless patch. More good patches follow; in Feb 2022 Lasse Collin merges their first commit.
2. Apr to Jun 2022: new accounts, 'Jigar Kumar' and 'Dennis Ens', complain that patches stall and urge a new maintainer. They never appear elsewhere on the internet.
3. Lasse Collin replies that Jia Tan is practically a co-maintainer already. By Dec 2022 Jia Tan merges commits directly; Lasse's last release is Jan 2023.
4. 2023: Jia Tan makes releases (from March) and redirects oss-fuzz reports to themselves. In June 'Hans Jansen' contributes an ifunc change that later gives the backdoor its hook.
5. Feb to Mar 2024: payload hidden in test files, backdoored releases 5.6.0 and 5.6.1, pressure on distributions to adopt them. Andres Freund discloses on 29 March.

The campaign worked on the weak point of open source: maintainers. Lasse Collin wrote to the list in June 2022 that their ability to care had been limited by long-term mental health issues, and that this was an unpaid hobby project. The pressure emails used that. Cox notes that Brian Krebs, a security journalist, found the complaining addresses never appeared elsewhere online, not even in data breaches, which suggests sock puppets (fake personas run by the same operator).

Look at what each step bought: patches built reputation; pressure turned reputation into commit access; commit access gave releases, control of the project website (moved to GitHub Pages in January 2024) and of the fuzzing configuration (fuzzing feeds programs random, malformed inputs to find crashes). In 2024 Jia Tan and a new persona, Hans Jansen, asked Debian, Ubuntu and Fedora to upgrade quickly to the 5.6 releases. Dominic Tarr had said the same thing about event-stream in 2018: they gave access to someone who emailed asking to maintain it, because maintaining it brought them nothing.

```
# Signals you can actually check for a dependency's project health
gh api repos/OWNER/REPO/contributors --jq '.[].login' | head   # one person?
git log --since=2.years --format='%an' | sort | uniq -c | sort -rn | head
git log --format='%h %an %s' -- tests/files | head             # who adds opaque binaries?

# OpenSSF Scorecard: maintenance, branch protection, pinned deps, dangerous workflows
scorecard --repo=github.com/OWNER/REPO
```
*None of these would have named Jia Tan as malicious. They show bus factor (how many people the project depends on), new people gaining release rights, and opaque binary files entering the tree, which are where reviewers should look harder.*

> **key:** The xz attack was above all a trust attack: no exploit of git or signing was needed, and its one technical trick, a release tarball that differs from git, only worked because a trusted maintainer built the tarball. Every step was done by a legitimate maintainer with legitimate rights. Defences are partly social: fund and share maintenance of critical projects, add second reviewers for releases, and treat sudden pressure to hand over control or upgrade fast as a warning sign.

**Quiz:** Why did the 'Jigar Kumar' and 'Dennis Ens' emails matter to the attack?
A. They hacked Lasse Collin's account
B. They contained malicious patches
C. They pressured an overworked maintainer to hand more control to Jia Tan
D. They reported bugs that Jia Tan then fixed

*Answer:* C. They pressured an overworked maintainer to hand more control to Jia Tan. They wrote complaints about slow progress and urged a new maintainer. Shortly after, Lasse Collin described Jia Tan as practically a co-maintainer and gave commit access.

**Quiz:** Which control would most directly have stopped Jia Tan from shipping 5.6.0 alone?
A. Running unit tests in CI
B. Signing release tarballs
C. Requiring a second maintainer to review and approve every release and the release archive contents
D. Using SHA-256 instead of CRC in xz

*Answer:* C. Requiring a second maintainer to review and approve every release and the release archive contents. The releases were signed and tests passed. A second, independent person checking that the release archive matched the reviewed git tree is the control aimed at a single trusted insider, which SLSA's Source track formalises as required review.

## Lesson 17: xz-utils II: where the payload hid and how it was caught

The technical design was as careful as the social one. Andres Freund, a PostgreSQL developer and engineer at Microsoft, described it in the disclosure (on the oss-security mailing list):

1. **Payload in the repository, disguised as test data.** Two binary files, `tests/files/bad-3-corrupt_lzma2.xz` and `tests/files/good-large_compressed.lzma`, were committed in February 2024. Compression libraries legitimately keep hand-made corrupt files for testing, and, as Russ Cox's timeline notes, the directory's README already said many were created by hand with a hex editor. Freund notes they were not even used by any test in 5.6.0.
2. **The trigger only in the release tarballs.** The archives Jia Tan built and signed contained a modified `build-to-host.m4` (a macro file for the m4 text processor used by Autotools, the GNU tools that generate the `configure` script a source tarball ships). That line was not in git, and release tarballs routinely contain generated build files that git does not, so it did not stand out.
3. **Narrow conditions.** The injected script ran only when building on x86-64 Linux, with gcc and the GNU linker, inside a Debian or RPM package build. Freund thought the last condition was likely aimed at making the issue harder for investigators to reproduce.

**Animation: From an innocent-looking test file to code inside sshd**
1. Git holds the source and two opaque test files. A reviewer of the repository sees nothing executable.
2. The release tarball adds a modified build-to-host.m4. A distribution's package build runs configure, which runs it.
3. If the conditions match, the script decodes a shell script out of one test file, which extracts a compiled object from the other and links it into liblzma.
4. On Debian, Fedora and others, sshd (the SSH server) is patched to notify systemd (the service manager), so it loads libsystemd, which loads liblzma. The hidden code now runs inside sshd as root.
5. At start-up, using a glibc audit hook and the ifunc feature, it redirects sshd's RSA_public_decrypt to its own code before that table becomes read-only.

The hook point, **ifunc** (GNU indirect function: a way to pick an implementation, such as a fast CRC routine for the current CPU, while the program is being loaded), came from the 2023 'Hans Jansen' patch. It runs code early enough to modify sshd's function-pointer table before it is remapped read-only. Freund traced the redirect of `RSA_public_decrypt`, called during public-key authentication, and concluded the code ran before authentication. Cox's summary of later analysis: it watches for hidden commands from the attacker at the start of an SSH session, giving the attacker unauthenticated, targeted remote code execution.

**How it was caught.** Freund noticed odd symptoms on Debian unstable (sid) systems: SSH logins using a lot of CPU, and errors from valgrind (a memory-error checker). Investigating a half-second slowdown is what exposed it.

**Animation: Andres Freund's measurement: a failed SSH login, before and after**
1. Before the update, a login attempt with a nonexistent user took 0.299 seconds of wall-clock time.
2. With the backdoored liblzma installed: 0.807 seconds. Freund traced the extra time to the code parsing symbol tables in memory, the step that first drew attention.

Timing mattered. Cox's timeline shows defenders were already closing in by accident: valgrind errors in Red Hat distributions on 4 March; a systemd change, merged 5 March, to stop linking liblzma into libsystemd, which would have broken the attack path; and Jia Tan's 5.6.1 on 9 March, which 'fixed' the valgrind errors by updating the test files. Freund privately notified Debian and the distros list on 28 March; Debian rolled back with a package named 5.6.1+really5.4.5, and Red Hat announced that Fedora Rawhide and the Fedora 40 beta had shipped the backdoor. Freund noted that 5.6.0 and 5.6.1 had not yet been widely integrated, and mostly only in pre-release versions.

The lessons: compare release archives with the tagged git tree; build from git where you can; treat opaque binary files as code; and investigate performance regressions in security-critical paths.

```
# Am I running a backdoored version? (5.6.0 and 5.6.1)
xz --version

# Does sshd load liblzma on this host? (via libsystemd on patched distros)
ldd /usr/sbin/sshd | grep -E 'liblzma|libsystemd'

# Compare a release tarball with the tagged git tree
tar xf xz-5.6.1.tar.gz
git clone https://git.tukaani.org/xz.git xz-git && git -C xz-git checkout -q v5.6.1
diff -rq xz-5.6.1 xz-git | grep -v '\.git'   # expect generated files; read every one
```
*Defender checks. The diff is noisy because tarballs legitimately contain generated Autotools files, which is exactly why the malicious m4 line blended in. Each extra file deserves a look.*

**Quiz:** Why did reviewing the xz git repository not reveal the backdoor's trigger?
A. The trigger line in build-to-host.m4 existed only in the release tarballs, not in git
B. Git history was rewritten to remove it
C. The repository was encrypted
D. Reviewers only read C files

*Answer:* A. The trigger line in build-to-host.m4 existed only in the release tarballs, not in git. Freund: that line is not in the upstream source of build-to-host, nor is build-to-host used by xz in git, but it is present in the release tarballs. The payload in git looked like test data.

**Quiz:** Which distribution practice would have kept the backdoor out of a package even if the 5.6.1 version was adopted?
A. Verifying the maintainer's signature on the tarball
B. Running the package's test suite
C. Building the package from the tagged git source instead of the release tarball
D. Using a newer compiler

*Answer:* C. Building the package from the tagged git source instead of the release tarball. The trigger lived only in the tarball. Arch Linux switched xz to build from git when the backdoor was disclosed. The signature was valid (Jia Tan signed it), and the tests passed.

## Lesson 18: When a dependency is compromised: a response playbook

Sooner or later an advisory will name something you use. The first hours decide how bad it gets. The playbook below is assembled from the guidance published in this course's cases: CISA's tj-actions alert, the axios post-mortem, GitHub's ua-parser-js advisory and Codecov's notice.

The key mindset: a malicious package is not a bug to patch. It ran code with the rights of whatever installed it. Treat it as an intrusion. GitHub's ua-parser-js advisory: any computer with the package installed or running should be considered fully compromised, and all secrets and keys on it rotated immediately **from a different computer**.

**Animation: Response playbook for a compromised dependency**
1. 1. Scope: which versions, which time window? (axios: 1.14.1 and 0.30.4, 00:21 to 03:15 UTC on 31 March 2026.) Then search lockfiles, SBOMs, caches and CI logs.
2. 2. Contain: block the versions in your registry proxy, pin or override to a known-good version, and stop pipelines that would reinstall the bad one.
3. 3. Assume compromise of every machine that installed or ran it in the window: developer laptops, CI runners, build images, servers.
4. 4. Rotate every secret those machines could read, from a clean machine: cloud keys, registry and GitHub tokens, SSH keys, signing keys.
5. 5. Hunt: network logs for published indicators (domains, IPs), unexpected processes or persistence, and use of rotated credentials before rotation.
6. 6. Rebuild affected hosts and artifacts from clean sources, then report to the registry, the project and (if required) authorities, and fix the gap that let it in.

```
# Scope: the axios post-mortem's grep (suits pnpm-style lockfiles; the next line covers package-lock.json)
grep -E " axios@(1\.14\.1|0\.30\.4)|plain-crypto-js " package-lock.json yarn.lock 2>/dev/null
grep -rE '"(node_modules/)?plain-crypto-js"' --include=package-lock.json .

# Scope: which repositories in the org use a compromised action?
gh search code "tj-actions/changed-files" --owner my-org --extension yml

# Scope: which workflow runs happened inside the exposure window?
gh run list --workflow ci.yml --created "2025-03-12..2025-03-15" \
  --json databaseId,createdAt,headBranch

# Contain: force a known-good version everywhere in the tree
npm pkg set overrides.axios=1.14.0 && npm install
```
*Real commands. For CI compromises, CISA's tj-actions steps were: identify repositories and runs in the window, check logs for exposed secrets (possibly double base64-encoded), rotate them all, and pin to a safe commit.*

**Things responders get wrong.**

- **Upgrading and stopping there.** Removing the package does not remove what it installed. The axios dropper fetched a separate remote access trojan; GitHub's advisory noted there is no guarantee that removing the package removes all malicious software.
- **Rotating from the infected machine.** The attacker watches the new secret being typed. Rotate from a clean device.
- **Forgetting CI and caches.** Runner caches, Docker layers and artifact proxies can keep serving the bad tarball after the registry removes it; CISA's Shai-Hulud guidance says to search cached versions in artifact repositories.
- **Missing the transitive path.** Search lockfiles, not package.json: plain-crypto-js never appeared in anyone's package.json.

Then close the gap that let it in: lockfile plus `npm ci`, install scripts blocked, a release-age cooldown, actions pinned to SHAs, secrets moved to short-lived OIDC credentials, and an SBOM inventory so the next scoping step takes minutes.

> **key:** Malicious dependency equals intrusion. Scope by version and time window, contain, assume every machine that ran it is compromised, rotate secrets from a clean machine, hunt, rebuild, then fix the control that failed.

**Quiz:** A developer's laptop installed axios 1.14.1 at 01:10 UTC on 31 March 2026. They have since upgraded to 1.15.0. What is the correct next step?
A. Run npm audit and close the ticket if it is clean
B. Delete node_modules and reinstall
C. Treat the laptop as compromised: rotate every credential it held from another machine, investigate it, and rebuild it
D. Nothing: the upgrade removed the malicious code

*Answer:* C. Treat the laptop as compromised: rotate every credential it held from another machine, investigate it, and rebuild it. The postinstall dropper installed a separate remote access trojan and erased its traces. The axios post-mortem says to treat the machine as compromised and rotate every secret, token and credential on it.

**Quiz:** After the tj-actions compromise, a public repository finds the action ran during the window. Why is rotating secrets urgent even though no data went to an attacker's server?
A. It is not urgent; encoding protects them
B. Because GitHub automatically shares secrets with forks
C. Because the malicious code also deleted the repository
D. Because the secrets were printed, encoded, into workflow logs that anyone can read in a public repository

*Answer:* D. Because the secrets were printed, encoded, into workflow logs that anyone can read in a public repository. The payload dumped runner memory into the job log, double base64-encoded, which is trivially reversible. Public repository logs are public, so every secret in that run must be considered exposed.

**Practise legally.** OWASP Juice Shop, a deliberately insecure web shop you run locally, has Vulnerable Components challenges including two typosquatting challenges and a supply chain attack challenge ([companion guide](https://pwning.owasp-juice.shop/companion-guide/latest/part2/vulnerable-components.html)). On your own repositories: run [OpenSSF Scorecard](https://github.com/ossf/scorecard), pin your GitHub Actions to SHAs, generate an SBOM with `npm sbom`, and point the OSV script from lesson 15 at your lockfiles. GitHub Security Lab's [resources](https://securitylab.github.com/) include the workflow-security series used in lesson 10. Only test systems and accounts you own or have written permission to test.

## Sources

- [SLSA specification v1.2 (levels, tracks, threats)](https://slsa.dev/spec/v1.2/)
- [SLSA v1.2: Threats and mitigations](https://slsa.dev/spec/v1.2/threats)
- [npm Docs: package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json)
- [npm Docs: npm approve-scripts (npm 12)](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts)
- [npm Docs: trusted publishing](https://docs.npmjs.com/trusted-publishers)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [pip: Secure installs](https://pip.pypa.io/en/stable/topics/secure-installs/)
- [GitHub Security Lab: Preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Sigstore: Overview](https://docs.sigstore.dev/about/overview/)
- [Reproducible Builds: Definitions](https://reproducible-builds.org/docs/definition/)
- [NTIA: Minimum Elements for an SBOM](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom)
- [OSV API: POST /v1/query](https://google.github.io/osv.dev/post-v1-query/)
- [Russ Cox: Timeline of the xz open source attack](https://research.swtch.com/xz-timeline)
- [CISA: reported supply chain compromise affecting XZ Utils (CVE-2024-3094)](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094)
- [npm: Details about the event-stream incident](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)
- [Alex Birsan: Dependency Confusion](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610)
- [PyTorch: Compromised nightly dependency (Dec 2022)](https://pytorch.org/blog/compromised-nightly-dependency/)
- [Codecov: Post-mortem / root cause analysis](https://about.codecov.io/apr-2021-post-mortem/)
- [CrowdStrike: SUNSPOT malware technical analysis](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)
- [Mandiant: 3CX supply chain compromise initiated by a prior one](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise/)
- [Unit 42: GitHub Actions supply chain attack (tj-actions, reviewdog)](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)
- [axios post-mortem (GitHub issue 10636)](https://github.com/axios/axios/issues/10636)
- [Datadog Security Labs: Compromised axios npm package](https://securitylabs.datadoghq.com/articles/axios-npm-supply-chain-compromise/)
