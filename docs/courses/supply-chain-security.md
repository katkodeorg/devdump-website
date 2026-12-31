# Software supply chain security

How code you did not write reaches production, and how attackers poison it: dependencies, install scripts, CI pipelines and builds. Then the defences: lockfiles, signing, provenance and SBOMs.

Security · Core · 18 lessons · about 205 minutes · https://devdump.katkode.com/courses/supply-chain-security

Why it matters: SolarWinds, xz and npm hijacks: dependency risk, build integrity, signing, SLSA and SBOMs.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md)

## What you will learn

- Map a software supply chain from source to deployment, and place real attacks on each stage
- Explain how ranges, install scripts and registry resolution let new or wrong code run on a plain install
- Find and fix pull_request_target, expression injection and mutable tags in a GitHub Actions workflow
- Explain what reproducible builds, Sigstore signatures and SLSA provenance each prove, and what they cannot prove
- Use lockfiles, SBOMs and OSV to work out the extent of your exposure, then run a response when a dependency is compromised
- Tell the story of the xz-utils backdoor: the social engineering, where the payload hid, and how someone found it

## Lesson 1: The software supply chain: a map with every attack point

Type `npm install` or `pip install`, and within seconds code from hundreds of strangers runs on your machine. Your team did not write most of what you ship. Library authors wrote it, machines you do not own built it, and servers that someone else runs delivered it.

A **software supply chain** is everything between a developer's keyboard and running software. It includes the people, code, tools and servers that change or carry the software. In the threat modelling course you learned that every arrow across a trust boundary is a place to attack.

A supply chain is a long line of such arrows. An attacker who controls one arrow reaches everyone downstream. The OWASP Top 10:2025 now ranks this risk third, as A03 Software Supply Chain Failures. (OWASP, the Open Worldwide Application Security Project, lists the most critical web application risks.)

The chain has six stages. Learn their names, because the rest of the course attacks and defends each one.

1. **Source**: the code in version control (git), plus the people who can change it.
2. **Dependencies**: libraries from a **registry**. A registry is a public server of packages, such as npm (for JavaScript) or PyPI (the Python Package Index).
3. **Build**: the process that turns source and dependencies into something runnable. It usually runs on a **CI** server (continuous integration: a server that builds and tests every change automatically).
4. **Artifacts**: the build outputs, such as packages, binaries and container images. A container image bundles an app with every file it needs to run. Docker is the best-known tool for them.
5. **Distribution**: how artifacts reach users, for example a registry, a download page or an update server.
6. **Deployment**: where the software finally runs, with whatever access that machine has.

**Animation: Six stages, and where each famous attack struck**
1. The normal path: a developer pushes source, the build pulls in dependencies, produces an artifact, publishes it, and users install it. Every arrow is trust.
2. Source: xz-utils (2024). A trusted maintainer slipped hidden payload files into the repository after two years of good work.
3. Dependencies: event-stream (2018), dependency confusion (2021), axios (2026). Poison a library and every app that installs it runs the code.
4. Build: SolarWinds (2020) and 3CX (2023). Malware on the build machine changed the output while the source stayed clean.
5. Build secrets: Codecov (2021) and tj-actions (2025) stole the keys and tokens that CI jobs hold, which unlock the next stage.
6. Distribution: xz's release archives differed from its git repository, and stolen publishing accounts pushed versions no CI ever built.
7. Deployment: a typo in a package name, or a server that installs whatever is newest, pulls the attacker's code onto production machines.

SLSA (Supply-chain Levels for Software Artifacts, pronounced "salsa") names nine threat points, with the letters A to I. SLSA is an industry specification that the Linux Foundation hosts. We study it properly in lesson 13.

- **A** producer (the maintainer is malicious), **B** modifying the source, **C** the source code management platform
- **D** external build parameters (building the wrong branch or fork), **E** the build process
- **F** artifact publication, **G** the distribution channel
- **H** package selection (picking the wrong package), **I** usage

Our six stages map onto these letters. The letters are useful because each defence covers only some of them. For example, a signature covers G but does nothing about A.

```
# Risky: run whatever the server returns today, sight unseen
curl -fsSL https://tool.example.com/install.sh | bash

# Better: download, check against a digest published somewhere else, then run
curl -fsSLO https://tool.example.com/install.sh
echo "<sha256 from the project's signed release notes>  install.sh" | sha256sum -c -
bash install.sh
```
*The smallest supply chain in the world: one script from one server. The hash check (from crypto-building-blocks) helps only if the expected digest comes from a place that the attacker does not also control.*

> **key:** Every stage is a trust boundary. Attackers pick the stage with the widest fan-out: one poisoned library, build server or CI action reaches thousands of victims at once. For each arrow, a defender asks one question: what proves that the thing arriving is the thing you expected?

**Quiz:** A project's git repository is clean. But the source archive in its release contains an extra build script that is not in git. Which stage did the attacker hit?
A. Artifact publication: the published files differ from the source
B. Usage: someone misconfigured the software
C. Package selection: users picked the wrong package
D. Source: someone pushed bad commits

*Answer:* A. Artifact publication: the published files differ from the source. The source is clean, so the attack sits between source and users: the published artifact does not match the repository. That is SLSA threat F. It is exactly what xz-utils did in 2024 (lessons 16 and 17).

**Quiz:** Why do attackers compromise a build server or a popular library, and not attack their real targets directly?
A. It is legal to modify open source code
B. One compromise fans out to every downstream user, through channels they already trust
C. Libraries are never scanned by antivirus
D. Build servers have weaker passwords than anything else

*Answer:* B. One compromise fans out to every downstream user, through channels they already trust. The reasons are fan-out and trust. The signed SolarWinds update reached the networks of its customers through the normal update channel. The attackers needed no exploit at each victim.

## Lesson 2: Dependencies and transitive trees: code you never chose

A **dependency** is a package that your code needs. A **direct** dependency is one that you list yourself. For npm you list it in `package.json`, and for Python in `requirements.txt` / `pyproject.toml`. A **transitive** dependency is a dependency of a dependency. You never named it, but the package manager installs it, and it runs with the same rights as your own code. ("Transitive" comes from logic: if A needs B and B needs C, then A needs C.)

Here is a tiny example. The project below lists exactly one dependency, `debug`. The install also pulled in a second package, `ms`, because `debug` depends on it.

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
*Real output from a fresh install. One name in package.json gives two packages on disk. `npm ls --all` prints the whole tree. `npm explain ms` answers the question 'why is this here?'.*

Real applications have trees hundreds of packages deep, and someone maintains every node. Two cases show why the deep nodes matter as much as the ones you picked.

**event-stream (2018).** event-stream was a popular npm package. Its author, Dominic Tarr, no longer used it. A stranger with the handle right9ctrl sent an email and asked to maintain it, and Tarr gave them publish rights ([Tarr's comment](https://github.com/dominictarr/event-stream/issues/116)).

In September 2018 the new maintainer added a new dependency, `flatmap-stream`, in event-stream 3.3.6. That one line made flatmap-stream a transitive dependency of every project that used event-stream. Version 0.1.1 of flatmap-stream carried an encrypted payload ([npm's analysis](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)). Lesson 6 follows what the payload did.

**Animation: How a package nobody chose reached Vue CLI users (2022)**
1. A developer installs @vue/cli, the command-line tool of the Vue.js framework. That is their only choice.
2. The resolver reads @vue/cli's own dependencies, then theirs. Two internal packages each ask for node-ipc with a range starting at 9.
3. On 15 March 2022 node-ipc 9.2.2 was published with a new dependency, peacenotwar. The ranges allow 9.2.2, so new installs picked it.
4. peacenotwar wrote a protest text file onto the user's desktop. Four levels deep, written by someone the developer never heard of. Lesson 7 covers this protestware.

The tree above comes from the write-up of the incident by Snyk, a developer security company ([Snyk](https://snyk.io/blog/peacenotwar-malicious-npm-node-ipc-package-vulnerability/)). The lesson is about structure. When you review a dependency, you review one node. But you trust its entire subtree, including subtrees that change after your review. This is because ranges (next lesson) let new versions in.

So defenders keep the tree small and visible:

- Prefer fewer, well-maintained dependencies.
- List the full tree in an inventory (an SBOM, software bill of materials, lesson 14).
- Look at any new transitive dependency that appears in a routine update. That is exactly how both event-stream and node-ipc delivered their code.

> **warn:** Misconception: "I only use five packages." You use five packages plus everything that they pull in. Count them with `npm ls --all | wc -l`, or with `pip list` inside a fresh virtual environment. You will usually find one to two orders of magnitude more.

**Predict:** event-stream's malicious change in 3.3.6 added one dependency and did not touch event-stream's own code. Suppose you had compared event-stream's source between 3.3.5 and 3.3.6. What would you have seen?

*Answer:* Almost nothing: a one-line change to `package.json` that adds `flatmap-stream`. The payload lived in the *new* package, in a file inside it that looked like a test fixture. Some reviews read only the code of the package that you update. Those reviews miss attacks that arrive as a new transitive dependency. The useful signal is the change in the tree itself: a brand-new, unknown package with almost no downloads appears under a popular one.

**Quiz:** Your project lists 12 direct dependencies. A security advisory names a package that you have never heard of. What should you do first?
A. Check the full tree (`npm ls <name>` or the lockfile) to see whether it arrived transitively
B. Remove all 12 direct dependencies
C. Delete node_modules and reinstall
D. Ignore it, because it is not in package.json

*Answer:* A. Check the full tree (`npm ls <name>` or the lockfile) to see whether it arrived transitively. npm installs and runs transitive packages like any other package. `npm ls <name>` or a search of the lockfile tells you whether the package reached you, and through which path.

## Lesson 3: Version ranges and lockfiles: why new code arrives unasked

**Semantic versioning** (semver) gives a version three numbers, MAJOR.MINOR.PATCH. The [semver specification](https://semver.org/) gives three rules:

- Increment MAJOR for incompatible API changes.
- Increment MINOR for backward-compatible features.
- Increment PATCH for backward-compatible bug fixes.

The name says "semantic" because the numbers carry meaning about compatibility.

Package managers trust that promise. They let you depend on a **range** of versions, not on one version. In npm:

- `^1.14.0` (caret) allows changes that do not modify the left-most non-zero number. That is anything from 1.14.0 up to, but not including, 2.0.0.
- `~1.14.0` (tilde) allows patch-level changes: 1.14.0 up to, but not including, 1.15.0.
- `1.14.0` with no symbol pins exactly that version.

`npm install axios` writes `^` by default (the `save-prefix` setting). So almost every project accepts any future minor or patch release automatically, on the next fresh install.

**Animation: Which axios version does each range pick? (31 March 2026)**
1. 27 March 2026: 1.14.0 is the newest release. A fresh install with ^1.14.0, ~1.14.0 or an exact pin all get 1.14.0.
2. 31 March, 00:21 UTC: a hijacked account publishes 1.14.1 with a malicious dependency. The caret range now matches it and picks the highest match.
3. Tilde does not save you: 1.14.1 is a patch release, which is exactly what ~1.14.0 allows. Only the exact pin, or a lockfile, keeps 1.14.0.
4. About three hours later npm removes 1.14.1, and on 8 April 1.15.0 ships. Ranges move on again; lockfiles stay where they were until someone updates them.

We computed the selections above with npm's own `semver` library (`maxSatisfying`). We used the real publish dates from `npm view axios time`. The same thing happened to `debug` on 8 September 2025. A range of `^4.3.4` resolved to the malicious 4.4.2 on a fresh install that afternoon.

A **lockfile** stops this problem. A lockfile records the exact version of every package in the tree, direct and transitive. Examples are `package-lock.json` (npm), and `poetry.lock` or a fully pinned `requirements.txt` (Python). npm's documentation says that the lockfile describes the exact tree that was generated. The aim is that subsequent installs are able to generate identical trees, regardless of intermediate dependency updates.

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

Two commands matter:

- `npm install` can update the lockfile when `package.json` allows something newer.
- `npm ci` is for automated environments. It requires a lockfile. If the lockfile and `package.json` disagree, it exits with an error and changes nothing.

Use `npm ci` in CI and in Docker builds.

Python has the same idea in pip's **hash-checking mode**. You pin every requirement with `==` and give it a `--hash`. Then `--require-hashes` makes any unhashed package an error. pip notes that hash checking is all or nothing. One unhashed requirement would give attackers a way to slip bad code in.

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

> **warn:** A lockfile protects only the installs that use it. Some installs resolve ranges fresh:
> 
> - a Dockerfile that copies only package.json
> - `npx some-tool`
> - a global install
> - a developer who runs `npm update`
> 
> The axios post-mortem told users that they were fine if they were "pinned to a clean version" and ran no fresh install in the window.

**Predict:** Your package.json has `"axios": "~1.14.0"`, and the repository has no committed lockfile. Your CI ran a fresh install at 01:30 UTC on 31 March 2026. Which version did it get?

*Answer:* It got 1.14.1, the malicious one. Tilde allows patch releases, and 1.14.1 is a patch release of 1.14.0. Only an exact pin, or a committed lockfile used with `npm ci`, would have kept 1.14.0. A range is a statement of trust in every future release by whoever controls the publishing account.

**Quiz:** Which statement about lockfiles is correct?
A. A lockfile only records direct dependencies
B. A lockfile makes ranges in package.json irrelevant for npm update
C. A lockfile freezes the whole tree and checks each tarball's hash, so new releases only enter when someone deliberately updates it
D. A lockfile stops a malicious version from ever being installed, even when you update

*Answer:* C. A lockfile freezes the whole tree and checks each tarball's hash, so new releases only enter when someone deliberately updates it. A lockfile pins every node, direct and transitive, and stores an integrity hash. It does not judge whether a version is safe. If you update during an attack, the lockfile faithfully records the bad version.

## Lesson 4: Install scripts: why installing a package runs its code

Installing a package sounds like copying files. Often it is not. npm runs **lifecycle scripts**: commands that a package declares in its `package.json`. For `npm install`, npm's documentation lists `preinstall`, `install` and `postinstall`, plus `prepare` for packages from git. A package can also have a `binding.gyp` file and no install script. Then npm runs `node-gyp rebuild` to compile the package. (node-gyp is the Node.js tool that compiles native C and C++ addons.)

The scripts have a legitimate reason. Packages with native code (C or C++ addons for image processing, databases, cryptography) need a compile step for your exact machine. But a script is a script. It runs as you, on your laptop or CI runner. Your SSH keys, cloud credentials and tokens are within its reach. And it runs before you have imported or reviewed anything.

```
{
  "name": "fast-image",
  "version": "2.0.0",
  "scripts": {
    "install": "node-gyp rebuild"
  }
}
```
*A legitimate install script: it compiles the native addon on the user's machine. npm runs this script automatically during `npm install` in older versions. Mechanically, nothing makes it different from a malicious one.*

Python has the same property. A **wheel** (a prebuilt package, `.whl`) installs without running package code: pip only unpacks it. A **source distribution** (sdist, `.tar.gz`) needs a build on your machine. The build runs the package's build code, classically `setup.py`. pip's secure-installs page says plainly that by default pip involves running arbitrary code from distributions. The page offers `--only-binary :all:` to refuse source distributions.

Python also has a quieter hook: a `.pth` file in `site-packages`. Python reads every such file on **every** interpreter start, and it executes any line that begins with `import`. LiteLLM is a popular Python library and gateway that calls many AI model APIs through one interface. Attackers backdoored LiteLLM in March 2026. Version 1.82.8 shipped `litellm_init.pth`. So its credential stealer ran whenever any Python started, including pip itself, with no import of litellm needed ([Snyk](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)).

**Animation: axios 1.14.1: how one install ran a dropper (March 2026)**
1. A developer or CI job runs a fresh npm install with a range that allows axios 1.14.1.
2. The registry returns 1.14.1. Its code is identical to 1.14.0; the only meaningful change is a new dependency, plain-crypto-js ^4.2.1, never imported by axios.
3. plain-crypto-js declares a postinstall script. npm runs it automatically: setup.js, an obfuscated dropper (a small program whose only job is to fetch and start the real malware).
4. The dropper fetches a second-stage remote access trojan (RAT: malware that gives the attacker remote control of the machine) for the operating system and starts it.
5. It then deletes itself and swaps in a clean package.json with no postinstall entry, so inspecting node_modules later shows nothing odd.
6. The fix in npm 12: dependency install scripts are blocked unless approved in package.json, so this postinstall would be skipped and listed for review.

The details above come from Google Threat Intelligence Group (GTIG, [report](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package)). They also come from Datadog Security Labs, the research team of the cloud monitoring company Datadog ([analysis](https://securitylabs.datadoghq.com/articles/axios-npm-supply-chain-compromise/)). GTIG attributed the attack to a North Korea-nexus group that it tracks as UNC1069.

The tools now have the defences built in:

- npm 11 added an `allowScripts` field in `package.json`. The field records which dependencies may run install scripts. At first it was advisory only.
- [npm 12 blocks unapproved dependency install scripts by default](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts). npm pins each approval to the version you reviewed.
- Older npm versions and other tools still need `--ignore-scripts`.
- In Python, prefer wheels and hash-pinned requirements.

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
*Defender settings. Approval by version matters: an approval for sharp 0.33.5 should not silently cover a 0.33.6 that a thief published.*

> **warn:** Blocking install scripts stops code that runs at install time. It does not stop malicious code that runs when your app imports the package. It also does not stop a `.pth` file that Python runs on start-up. It removes the easiest path, not every path.

**Quiz:** Which of these runs a third-party package's own code on your machine before your application ever imports the package?
A. Installing an npm package that has a postinstall script, with scripts enabled
B. Reading the package's README on the registry website
C. Running npm ls
D. Installing a pure-Python wheel with pip

*Answer:* A. Installing an npm package that has a postinstall script, with scripts enabled. Lifecycle scripts run during the install. pip unpacks a wheel without running package code. (But a .pth file that the wheel installs runs at the next Python start.)

**Quiz:** Your CI job runs `npm install` with publishing tokens in its environment. Which change most directly limits the axios-style attack?
A. Run the install in a separate job that has no secrets, using `npm ci --ignore-scripts`
B. Add more unit tests
C. Switch the range from ^ to ~
D. Run npm audit after the install

*Answer:* A. Run the install in a separate job that has no secrets, using `npm ci --ignore-scripts`. Install-time code can steal only what the install step can see. Use a secret-free install step, from the lockfile, without scripts. That step removes both the trigger and the prize. Tilde would still have accepted 1.14.1, and an audit after the install is too late.

## Lesson 5: Typosquatting and dependency confusion: winning by name

Public registries are **global namespaces**. Anyone can register an unused name: first come, first served. Two attacks exploit this rule.

**Typosquatting** registers a name one slip away from a popular name and waits for mistakes. (Squatting means to occupy a place that you have no claim to. Here the place is a misspelt name.)

In July 2017 an npm user called hacktask published about 40 packages with names close to popular ones. The most effective was `crossenv` (the real package is `cross-env`). It sent environment variables from every machine that installed it to a server that the attacker ran. The npm registry team removed the packages in August. The team estimated at most 50 real installations of crossenv, because most downloads came from mirrors ([npm](https://blog.npmjs.org/post/163723642530/crossenv-malware-on-the-npm-registry)).

Typosquatting needs a human error. The second attack does not.

**Dependency confusion** targets companies that use internal packages from a private registry together with public ones. The question is: what does a tool do when the same name exists in both? pip's documentation answers for `--extra-index-url`. There is no priority among the locations searched. The tool checks them all and selects the best match, meaning the highest version. pip now warns that using an extra index for private packages is unsafe.

In February 2021 Alex Birsan, a security researcher, showed the scale. Birsan found internal package names in public JavaScript files, in forums and in internal packages that companies published by accident. Birsan then published packages with those names and higher version numbers to npm, PyPI and RubyGems. Build systems at 35 companies, including Apple, Microsoft and Tesla, installed and ran them ([Birsan](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610), [Ars Technica](https://arstechnica.com/information-technology/2021/02/supply-chain-attack-that-fooled-apple-and-microsoft-is-attracting-copycats/)).

**Animation: Dependency confusion: the highest version wins**
1. The company's build asks for acme-utils, an internal package at version 1.4.0 on its private index.
2. Because the tool is configured with an extra public index, it asks there too. An attacker has registered the same name publicly with version 99.0.0.
3. No index has priority, so the resolver takes the best match: 99.0.0 from the public index. Its install code runs inside the company network.
4. Birsan's proof of concept only reported username, hostname and path, hex-encoded inside DNS lookups, because outbound DNS is rarely blocked.
5. The fix: a scope or name the private registry owns. Requests for @acme/utils go only to the private registry; the public one is never asked.

Birsan had permission to test every company, through public bug bounty programmes or private agreements. Birsan received more than USD 130,000 in bounties. Ars Technica reports that Apple and Shopify paid USD 30,000 each. Within two days, copycats had published about 150 similar packages.

The same flaw hit PyTorch in late 2022. Nightly builds depended on `torchtriton` from PyTorch's own index. Someone uploaded a `torchtriton` to PyPI. In PyTorch's words, since the PyPI index takes precedence, the malicious package was installed instead.

The impostor affected anyone who installed PyTorch-nightly on Linux through pip between 25 and 30 December 2022. They got a binary that uploaded system data and files from the home directory through encrypted DNS queries ([PyTorch](https://pytorch.org/blog/compromised-nightly-dependency/)). PyTorch renamed the dependency and registered a placeholder on PyPI.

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
*From npm's docs: a scope only ever points to one registry. Once you associate a scope with a registry, installs for that scope request packages from that registry. Also register your internal names on the public registry, as PyTorch did.*

**Defender view.**

- **Prevent**: use scopes or namespaces for every internal package. Use a single index URL that proxies the public registry. Register placeholders for your internal names.
- **Detect**: alert when a build installs a package from a public source and its name matches your internal naming pattern. Watch DNS logs for long, encoded subdomains. Birsan and the torchtriton binary both used that channel.
- **Respond**: treat any machine that ran the impostor as compromised (lesson 18).

**Quiz:** Why does moving internal packages under an npm scope such as @acme defeat dependency confusion?
A. npm refuses to publish scoped packages publicly
B. A scope maps to exactly one registry, so the resolver never asks the public registry for @acme packages
C. Scoped names are encrypted
D. Scoped packages cannot have install scripts

*Answer:* B. A scope maps to exactly one registry, so the resolver never asks the public registry for @acme packages. The npm documentation says that scopes have a many-to-one relationship with registries: a scope only ever points to one registry. The resolver does not ask the public registry about that name at all. (Also claim the @acme scope publicly, so that nobody else can.)

**Quiz:** A team uses `pip install --extra-index-url <private>`, and their internal package is version 3.2.0. An attacker publishes the same name on PyPI as 3.1.9. What does pip install?
A. Both versions side by side
B. Nothing; pip errors on duplicate names
C. 3.1.9, because PyPI is the main index
D. 3.2.0, because it is the best match across all indexes

*Answer:* D. 3.2.0, because it is the best match across all indexes. No index has priority, and the highest matching version wins. So here the private 3.2.0 wins. The attack works only when the attacker picks a higher number, which is why Birsan used high versions. The design flaw remains: whoever publishes the highest number decides.

## Lesson 6: Maintainer takeover: when the real publisher ships malware

Typosquatting needs a wrong name. A stronger attack uses the right name: the attacker becomes, or impersonates, the package's real publisher. Every version then arrives through the trusted channel, with the trusted name. It reaches everyone whose version ranges allow it. An attacker has three ways in.

1. **Be given access.** event-stream (2018): the maintainer handed publish rights to a helpful stranger.
2. **Steal the account.** ua-parser-js (2021), chalk and debug (2025), axios (2026).
3. **Steal publishing tokens and automate.** The Shai-Hulud worm (2025).

**event-stream, continued.** flatmap-stream 0.1.1 read AES-encrypted data from a file disguised as a test fixture. It used the *description* of the package that imported it as the decryption key. Only one project's description worked: Copay, a Bitcoin wallet. Inside Copay's release build, the decrypted code modified the app. Wallets that held more than 100 Bitcoin or 1,000 Bitcoin Cash then sent their keys to an attacker server. npm reported that Copay versions 5.0.2 to 5.1.0 shipped the code.

Everywhere else the code did nothing. For that reason, it stayed hidden from September to November 2018.

**ua-parser-js (October 2021).** The maintainer, Faisal Salman, first noticed that spam flooded their inbox (likely cover). Then they noticed that someone had published versions 0.7.29, 0.8.0 and 1.0.0 from their hijacked npm account ([issue #536](https://github.com/faisalman/ua-parser-js/issues/536)). Reports linked from that issue describe a cryptominer and a password stealer. GitHub's advisory told users to treat any computer with those versions as fully compromised.

**chalk and debug (September 2025).** The maintainer of chalk, debug and other very popular packages received a phishing email from `support@npmjs.help`. That address uses a lookalike of npm's real domain. With the stolen login, the attacker published malicious versions of 18 packages. The security company Aikido found that these versions hooked browser `fetch` and wallet APIs to swap cryptocurrency addresses ([Aikido](https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised)).

**Shai-Hulud (September 2025).** Shai-Hulud was a self-replicating worm (malware that copies itself to new targets on its own). Its name comes from the giant sandworms of Frank Herbert's novel Dune. The malware dumped stolen credentials into a public GitHub repository that it named Shai-Hulud, and it planted a workflow file called shai-hulud-workflow.yml. Once running on a developer's machine, the worm harvested GitHub tokens and cloud keys. Then it used the victim's own npm access to inject itself into that developer's other packages and publish them.

CISA (the US Cybersecurity and Infrastructure Security Agency) reported over 500 packages compromised ([CISA](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)).

**axios (March 2026).** An attacker infected the lead maintainer's computer through a targeted social engineering campaign. The campaign began about two weeks earlier. The infection gave the attacker the npm credentials ([post-mortem](https://github.com/axios/axios/issues/10636)).

**Animation: axios: about three hours in the open (hours from 30 March 00:00 UTC)**
1. 05:57 on 30 March: plain-crypto-js 4.2.0 appears on npm, likely a plain clone of crypto-js, so the name already exists when it is needed.
2. 00:21 on 31 March: axios 1.14.1 is published from the maintainer's account, adding plain-crypto-js 4.2.1. Around 01:00, 0.30.4 follows.
3. Around 01:00 outside researchers detect it and file issues; the attacker deletes them with the hijacked account. At 01:38 a co-maintainer opens a pull request to deprecate the versions and contacts npm.
4. 03:15: npm removes the malicious versions; 03:29 plain-crypto-js goes too. Exposure window: 2.9 hours. Anyone who installed fresh in that window must assume compromise.

A detection signal existed. Datadog noticed that axios 1.14.0 came through **trusted publishing**. With trusted publishing, the registry accepts a publish only from a named CI workflow, proven with a short-lived OIDC token. OIDC (OpenID Connect) is a standard way for one service to vouch for an identity. In contrast, 1.14.1 came from a personal session, with no provenance. Provenance is a signed record of which workflow built a package (lesson 13).

Yet npm accepted 1.14.1. npm's docs say that a trusted publisher is allowed in addition to traditional tokens and manual publishes. The docs recommend setting the package to "Require two-factor authentication and disallow tokens". The axios maintainers listed exactly that setting as their fix.

Consumers can add a **cooldown**: npm's `min-release-age` setting installs only versions older than a given number of days. Most hijacked versions in this lesson stayed online for only hours or days before removal.

```
# Who published each version? CI via trusted publishing, or a person?
npm view axios@1.14.0 _npmUser
npm view axios@1.14.1 _npmUser        # showed the takeover; 1.14.1 is now removed, so this errors

# Check registry signatures and provenance of everything installed
npm audit signatures

# Consumer cooldown: never install a version younger than 7 days
npm config set min-release-age 7
```
*Defender commands. A change in the publishing path is one of the few early signals of a takeover. Examples: CI to laptop, a new maintainer, or missing provenance.*

> **key:** For maintainers: use phishing-resistant MFA (multi-factor authentication), such as security keys or passkeys. These use WebAuthn, the W3C Web Authentication standard. WebAuthn ties each login to the real site's domain, so a lookalike page gets nothing usable. Also publish only from CI with trusted publishing, and disallow token publishes.
> 
> For consumers: lockfiles, a release-age cooldown, and alerts on publisher changes.

**Quiz:** axios 1.x was already set up for trusted publishing from GitHub Actions. Why could the attacker still publish 1.14.1 from a stolen account?
A. The package still accepted traditional token and manual publishes alongside the trusted publisher
B. The attacker compromised GitHub Actions itself
C. Trusted publishing only applies to scoped packages
D. npm does not check two-factor authentication

*Answer:* A. The package still accepted traditional token and manual publishes alongside the trusted publisher. A trusted publisher adds a path. It does not close the other paths unless the maintainer sets the package to disallow tokens. The axios post-mortem names publishing from a personal account as an avoidable risk.

**Quiz:** Why could Shai-Hulud spread from package to package without a human attacker choosing each target?
A. Each infected developer's own npm credentials let it publish infected versions of that developer's other packages
B. It relied on dependency confusion
C. It used typosquatted names
D. It exploited a bug in the npm registry

*Answer:* A. Each infected developer's own npm credentials let it publish infected versions of that developer's other packages. That ability makes it a worm: the stolen credentials of each victim become the delivery channel to the next set of packages. Short-lived, CI-only publishing credentials stop the cycle.

## Lesson 7: Protestware: when the legitimate maintainer is the threat

Every attack so far had an outsider who pretended to be the publisher. SLSA lists a threat that no tool fixes, threat A: a producer with an otherwise good reputation intentionally creates a malicious revision. The signature is genuine, the account is genuine, and the provenance is genuine. The reason is that the person truly is the maintainer.

**Protestware** (protest plus software) is the best-known form of threat A. A maintainer deliberately breaks or weaponises their own package to make a point. The users did nothing except depend on a version range.

**colors and faker (January 2022).** `colors` is a library for coloured terminal output, with over 20 million weekly downloads according to Snyk. Between 7 and 9 January, its own maintainer published versions 1.4.1, 1.4.2 and 1.4.44-liberty-2. The new versions contained an infinite loop that printed garbled text. The loop hung any program that loaded the package ([GitHub advisory](https://github.com/advisories/GHSA-5rqg-jm4f-cqx7)). Days earlier, the same maintainer had replaced `faker`, a test-data generator, with an empty 6.6.6 release.

Snyk's advice: go back to colors 1.4.0, and pin versions so installs cannot float to a new release ([Snyk](https://snyk.io/blog/open-source-npm-packages-colors-faker/)).

**node-ipc (March 2022).** The maintainer of node-ipc published 10.1.1 and 10.1.2 with code that overwrote files on some machines. The targets were machines whose IP address geolocated to Russia or Belarus ([GitHub advisory](https://github.com/advisories/GHSA-97m3-w2cp-4xx6), CVE-2022-23812). After they removed that code, the maintainer added `peacenotwar` to 9.2.2. The `peacenotwar` code wrote a protest file to the desktop. Version 9.2.2 reached Vue CLI users through a `^9` range (lesson 2).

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
*npm `overrides` force one version of a package everywhere in the tree, including transitive copies you do not control. Overrides are a quick containment move while you wait for upstream packages to update.*

> **warn:** Misconception: "Signed packages are safe packages." A signature answers one question: 'did this come from the expected publisher, unmodified?'. It cannot answer 'does the publisher mean well?'. Protestware passed every authenticity check. The xz backdoor also passed every authenticity check. Its author was a trusted maintainer by then.

**Quiz:** A CI pipeline runs `npm ci` with a lockfile committed in December 2021 containing colors 1.4.0. What happens on 9 January 2022?
A. npm ci fails because a newer version exists
B. It installs 1.4.0, as recorded in the lockfile
C. It installs colors 1.4.44-liberty-2 because it is newer
D. It installs 1.4.1 because ^ allows minor updates

*Answer:* B. It installs 1.4.0, as recorded in the lockfile. `npm ci` installs exactly what the lockfile lists. New releases enter only when someone updates the lockfile. The lockfile update is the window in which review and cooldowns help.

**Quiz:** Which control would NOT have flagged colors 1.4.1 as suspicious?
A. Verifying the package's registry signature
B. Waiting seven days before adopting new versions
C. Noticing a test process stuck at 100 percent CPU
D. Reading the diff between 1.4.0 and 1.4.1

*Answer:* A. Verifying the package's registry signature. The signature was valid, because the real maintainer published the version. Diff review, cooldowns and behaviour monitoring look at what the code does or how the community reacts. A producer attack becomes visible in those places.

## Lesson 8: Build system compromise: SolarWinds, CCleaner and 3CX

The build server is the most trusted machine that most companies own. It sees all the source and pulls every dependency. It often holds the code-signing key. Whatever it outputs ships as "ours". Yet teams rarely watch it like a production server. An attacker who compromises it can change the product without touching the source that anyone reviews.

You met SolarWinds in threat-modeling-principles. SUNSPOT was malware on the Orion build server. It watched for `MsBuild.exe` (the Visual Studio build engine). During the build, it swapped `InventoryManager.cs` for a backdoored copy, and afterwards it put the original back. Here we ask the build-security question: why did nothing notice, and what would have?

CrowdStrike's analysis ([SUNSPOT](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)) shows that the attacker designed SUNSPOT against the defences that existed:

- SUNSPOT checked running processes every second, so the swap happened before the compiler read the file.
- It verified an MD5 hash of the original file before it replaced the file. The reason: a failed build would prompt troubleshooting.
- It kept a backup with a `.bk` extension. When MsBuild exited, SUNSPOT restored the clean source. Afterwards, both the repository and the build directory looked clean.

SolarWinds' own timeline ([SolarWinds](https://orangematter.solarwinds.com/2021/01/11/new-findings-from-our-investigation-of-sunburst/)):

- September 2019: the earliest suspicious activity.
- The October 2019 release: a test modification.
- From 20 February 2020: malicious builds.
- June 2020: the attackers removed the SUNBURST code from their environment.

The build then signed the output with SolarWinds' real certificate, so every downstream check passed.

**CCleaner (2017)** came earlier. CCleaner is a Windows clean-up tool. Avast, the antivirus firm that had recently bought its maker Piriform, reported the attack. According to Avast, CCleaner was modified during the build process to include a backdoor. 2.27 million users got the signed 32-bit and cloud versions ([Avast](https://blog.avast.com/update-to-the-ccleaner-5.33.6162-security-incident)).

**3CX (2023)**, a business phone software maker, added a twist. Mandiant (a Google incident response firm) found that a 3CX employee had installed X_TRADER, trading software from Trading Technologies. X_TRADER had itself been trojanised (secretly changed to carry malware) in an earlier supply chain attack. The trojanised X_TRADER was signed with Trading Technologies' real certificate. From that one PC, the attacker harvested credentials and moved laterally (from machine to machine).

The attacker then compromised both the Windows and macOS build environments. After that, they shipped trojanised 3CX DesktopApp builds to customers. Mandiant called it the first time it had seen a software supply chain attack lead to another one ([Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise/)).

**Animation: 3CX: a supply chain attack launched from another supply chain attack**
1. First chain: X_TRADER's installer on Trading Technologies' own site is trojanised, still signed with the company's certificate.
2. A 3CX employee installs it on their computer. The backdoor gives the attacker a foothold inside 3CX.
3. The attacker harvests credentials and moves laterally until they control the Windows and macOS build environments.
4. Second chain: the builds produce 3CX DesktopApp 18.12.416 and earlier with malicious code, signed and offered on 3CX's own website.
5. Customers install a trusted update. Every hop used a legitimate channel; no customer did anything wrong.

**What would have caught a SUNSPOT-style swap?** Not source review, because the repository was clean. Not signing, because the build signed whatever it produced. The controls that work all compare or isolate:

- **Independent rebuilds.** Build the same commit on a second, separately administered system. Then compare the output hashes. A file swapped on one builder makes the hashes differ. This control needs reproducible builds (lesson 11).
- **Ephemeral (short-lived), isolated builders.** Use a fresh virtual machine or container for each build, and destroy it afterwards. A persistent implant then has no place to stay. SLSA Build L3 requires that runs cannot influence one another (lesson 13).

- **Keep signing keys off build hosts.** Store them in a hardware security module (HSM, a device that signs without ever releasing the key). Or use a separate signing service that only signs artifacts with valid provenance.
- **Monitor build servers like production.** Use endpoint detection and response (EDR) agents and process creation logs. Alert on unexpected scheduled tasks, because SUNSPOT persisted as one.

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
*Simplified sketch of a two-builder comparison. The comparison works only if the build is reproducible. Otherwise, timestamps alone make every pair of outputs differ.*

**Quiz:** SUNSPOT replaced a source file only while MsBuild was running, and restored it afterwards. Which check would most likely have exposed SUNSPOT?
A. Verifying the code-signing signature on the shipped DLL (dynamic-link library, a Windows code file)
B. Code review of the git repository
C. Running unit tests
D. Rebuilding the same commit on an independent builder and comparing hashes

*Answer:* D. Rebuilding the same commit on an independent builder and comparing hashes. The repository was clean and the signature was genuine. Only a comparison of the build output against an independent build of the same source shows the difference.

**Quiz:** What made 3CX 'a supply chain attack caused by another supply chain attack'?
A. Two different groups attacked 3CX at the same time
B. The initial access came from trojanised third-party software (X_TRADER) that an employee installed
C. 3CX's customers were attacked through their own vendors
D. 3CX used a vulnerable npm package

*Answer:* B. The initial access came from trojanised third-party software (X_TRADER) that an employee installed. Mandiant traced the initial compromise to the trojanised X_TRADER installer. That installer was itself the product of an earlier supply chain compromise at Trading Technologies.

## Lesson 9: CI secrets: Codecov and the keys inside every pipeline

**CI/CD** means continuous integration and continuous delivery (or deployment). The pipeline automatically builds, tests and, often, ships every change. To ship, a pipeline needs **secrets**: registry tokens to publish packages, cloud keys to deploy, and signing keys to sign releases. Pipelines usually hand secrets to jobs as environment variables. So any code that runs in that job can read them with one call. That code includes every tool and dependency that the job downloads.

So CI is the place where one stolen secret becomes the next attack. The tj-actions, Trivy and LiteLLM attacks (lesson 10) each depended on a token stolen from someone's CI.

**Codecov (2021).** Codecov is a code-coverage service. Many pipelines ran its Bash Uploader: they downloaded a script and executed it. Codecov's post-mortem ([Codecov](https://about.codecov.io/apr-2021-post-mortem/)) gives the chain:

1. Codecov's public self-hosted Docker image had a Google Cloud Storage service-account HMAC key in an **intermediate layer**. (An HMAC key is a secret that signs requests to the storage service.) A Docker image is a stack of layers. A file deleted in a later layer still exists in the earlier layer. Anyone can download every layer.
2. From 31 January 2021, the attacker periodically modified the uploader script in that storage bucket.

3. The modified script sent the output of `git remote -v` to a server that the attacker controlled. It also sent the entire environment (`env`) of each CI job.
4. On 1 April 2021, a customer noticed a mismatch. The SHA-256 of the script they downloaded did not match the one published on GitHub. The customer reported the mismatch.

HashiCorp, one victim, rotated the GPG key that it used to sign all its releases ([HashiCorp](https://discuss.hashicorp.com/t/hcsec-2021-12-codecov-security-event-and-hashicorp-gpg-key-exposure/23512)). GPG (GNU Privacy Guard) is a free OpenPGP signing tool. The reason for the rotation: a release-signing key had been sitting in a CI environment.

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
*Illustrative Dockerfiles (Codecov did not publish theirs). Each Dockerfile instruction makes a layer. A later `rm` hides the file, but the earlier layer still contains it. A BuildKit (Docker's build engine) secret mount exists only while that RUN executes.*

**Defender view for CI secrets.**

- **Fewer, shorter-lived secrets.** Use OIDC federation: the job proves its identity to the cloud or registry, and receives a token that expires in minutes. You then store no long-lived key. npm and PyPI trusted publishing work this way.
- **Scope.** Give secrets only to the job and step that need them. The test job that runs third-party code should have none.
- **Verify what you execute.** Pin and hash-check downloaded tools. Better, verify a signature (lesson 12). A hash check of exactly this kind caught the Codecov attack.

- **Restrict egress** (outbound network traffic). A build that can reach only your registry cannot post its environment to an arbitrary server.
- **Detect.** Use secret scanning on logs and images. Alert on unusual use of CI credentials, such as a deploy key used from an unknown IP address.

> **tip:** Codecov's advice to affected customers is a good first step after any CI compromise:
> 
> 1. Run `env` in the affected pipeline.
> 2. List every variable that `env` prints.
> 3. Rotate (replace with a new value) each variable that is sensitive.

**Quiz:** Codecov's attacker never touched Codecov's git repository. Why did that not protect anyone?
A. The attacker deleted the repository
B. Customers downloaded the script from a storage bucket at run time, so the bucket was the real source of truth
C. GitHub was also compromised
D. Git repositories cannot store shell scripts

*Answer:* B. Customers downloaded the script from a storage bucket at run time, so the bucket was the real source of truth. What runs is what the job downloads, not what is in git. The customer who compared the downloaded script with the published hash checked the right thing.

**Quiz:** A pipeline needs to publish a package. Which setup leaves the least for a Codecov-style script to steal?
A. The token hard-coded in the workflow file
B. The token only in the publish job, as an environment variable
C. OIDC trusted publishing in a dedicated publish job that runs no third-party tools
D. A long-lived registry token stored as a repository secret, available to all jobs

*Answer:* C. OIDC trusted publishing in a dedicated publish job that runs no third-party tools. With OIDC, there is no stored token at all. The job gets a short-lived credential made for that job only, and the credential expires. A separate publish job keeps third-party code away from the credential.

## Lesson 10: GitHub Actions attacks: pwn requests, injection and moving tags

GitHub Actions is GitHub's CI system. A **workflow** is a YAML file in `.github/workflows/`. (YAML Ain't Markup Language is a plain-text configuration format.) A workflow names **triggers** (`on: push`, `on: pull_request`) and **jobs** made of **steps**. A step either runs shell commands (`run:`) or calls a reusable **action** by reference: `uses: owner/repo@ref`. Here `ref` is a tag, branch or commit.

Jobs execute on a **runner**: a virtual machine that GitHub provides, or a self-hosted machine that you register. A **pull request** (PR) asks to merge changes. A PR often comes from a **fork**, someone's own copy of the repository. Each run gets a `GITHUB_TOKEN` for the repository and whatever secrets the workflow passes in.

Three mistakes cause most real compromises. GitHub Security Lab, GitHub's own vulnerability research team, documents each one.

**1. Untrusted code that runs with privileges.** For a pull request from a fork, the `pull_request` trigger gives a read-only token and no secrets. GitHub added `pull_request_target` for tasks such as labelling PRs. This trigger runs in the context of the target repository, with a write token and secrets.

Security Lab calls one combination a dangerous practice: pull_request_target plus an explicit checkout of the untrusted PR. Even `npm install` runs the PR author's code, Security Lab notes. They call the result a **pwn request** ([Security Lab](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)).

**2. Expression injection.** GitHub substitutes `${{ ... }}` expressions into a `run:` script *before* the shell runs it. Suppose a PR title or branch name contains a double quote and a semicolon. That text closes the string and starts a new command. The fix: pass untrusted values through an environment variable, so the shell treats them as data.

**3. Mutable references.** A tag like `@v45` is a movable pointer. GitHub's hardening guide says to pin to a full-length commit SHA. Changing the content behind a pinned SHA would need a SHA-1 collision for a valid Git object. In contrast, a tag can be moved or deleted if a bad actor gains access to the action's repository.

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
*Vulnerable. This workflow makes every numbered mistake at once. It uses a privileged trigger and checks out the PR head. It runs install scripts with secrets in reach. It uses a movable tag and pastes an expression into shell.*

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
*Fixed. The checkout SHA is the real one that GitHub Security Lab pins in its own example. If the job truly needs secrets for PR results, split it. An unprivileged pull_request job uploads results. A separate workflow_run job with write access only reads them.*

**tj-actions/changed-files (March 2025).** Over 23,000 repositories used this action, per Unit 42 (Palo Alto Networks' research team). An attacker had a stolen token for the project's bot. With that token, they moved the action's version tags, v1 up to v45.0.7, to a malicious commit. Every workflow that used a tag ran code that dumped the runner's memory, including secrets, into the job log. The dump was double base64-encoded, and in public repositories those logs are public ([CISA](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction), CVE-2025-30066).

Wiz, a cloud security company, noted that hash-pinned users were not impacted unless they updated to an impacted hash during the window.

Unit 42 traced the chain backwards ([Unit 42](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)):

1. In December 2024, a pull_request_target workflow in a SpotBugs repository leaked a maintainer's token. (SpotBugs is a Java static-analysis tool.)
2. That token reached reviewdog/action-setup.
3. tj-actions used reviewdog through tj-actions/eslint-changed-files.
4. From there, the attacker took the tj-actions bot token.

**Animation: Moving tags: what @v45 meant before and during the attack**
1. Normally each tag names one reviewed commit. A workflow with @v45.0.7 runs commit a1b2; one pinned to the SHA a1b2 runs the same thing.
2. The attacker pushes a malicious commit, 0e58, and force-moves every version tag to it. Nothing in the consumers' workflow files changes.
3. Result: tag users run the payload and leak secrets into logs. The SHA-pinned workflow still runs a1b2, because a commit hash names exact content and cannot be moved.

The pattern repeated in March 2026. Attackers force-pushed 76 of 77 version tags of aquasecurity/trivy-action, a popular security scanner, to credential-stealing code ([Trivy advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). They used compromised credentials, obtained through a pull_request_target workflow in Trivy's own repository.

LiteLLM's pipeline ran the unpinned scanner, and the scanner stole LiteLLM's PyPI publishing token. Five days later, backdoored litellm 1.82.7 and 1.82.8 appeared on PyPI. Trivy's advisory notes that the release protected by GitHub's immutable releases feature was not affected.

**Defender view.**

- **Prevent.** Choose pull_request over pull_request_target. Set `permissions:` to read by default. Pass untrusted values through `env:`. Pin actions to SHAs (GitHub now also documents workflow dependency lockfiles that pin transitive actions too). Use no self-hosted runners for public repositories.
- **Detect.** OpenSSF Scorecard checks for dangerous workflows, token permissions and pinning. (Scorecard is an automated repository checker from the Open Source Security Foundation, lesson 15.) Network monitoring on runners spotted tj-actions first.
- **Respond.** Follow CISA's steps, in lesson 18.

**Quiz:** A workflow uses `on: pull_request_target` and checks out the PR's head commit, but passes no secrets to any step. Is it safe?
A. No, but only for private repositories
B. Yes, because no secrets are referenced
C. Yes, if the job only runs npm install
D. No: the job still has a repository token with write access that the PR's code can read, and by default checkout also saves the token in .git/config

*Answer:* D. No: the job still has a repository token with write access that the PR's code can read, and by default checkout also saves the token in .git/config. Security Lab answers this exact question. The read/write GITHUB_TOKEN is in memory, and actions/checkout persists it on disk unless persist-credentials is false. Also, npm install alone runs the PR author's install scripts.

**Quiz:** Why did pinning tj-actions/changed-files to a full commit SHA protect users when pinning to v45.0.7 did not?
A. A commit SHA identifies exact content, and moving it would need a SHA-1 collision. A tag is a pointer that anyone with write access can move
B. Version tags are deleted after 30 days
C. SHAs are secret, so attackers cannot guess them
D. GitHub scans SHA-pinned actions for malware

*Answer:* A. A commit SHA identifies exact content, and moving it would need a SHA-1 collision. A tag is a pointer that anyone with write access can move. GitHub gives this same reason. Pinning swaps 'whatever this tag means today' for 'exactly this content'. A lockfile uses the same idea.

## Lesson 11: Reproducible builds: proving a binary came from its source

You can read source code, but you run binaries. How do you know that a binary is what its source produces? Lesson 8 gave one answer: build the binary again yourself and compare. That check works only if two honest builds produce identical bytes.

The Reproducible Builds project gives this definition. Start with the same source code, build environment and build instructions. A build is reproducible if any party can then recreate bit-by-bit identical copies of all specified artifacts. You compare the copies by cryptographic hash.

Most builds are not reproducible by default, for boring reasons:

- They stamp the current time into files.
- They list directory entries in whatever order the filesystem returns.
- They embed the path or username of the build machine.
- They depend on the locale.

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
*Runnable. Output from two runs: the naive digests differ every time (a083eaea... vs 86982621...). Both epoch builds print f71f67b1cd44d642, on every run and every machine.*

**Animation: Two builders, same source: do the hashes agree?**
1. Naive build: identical source and tools, but each builder records its own clock time in the archive, so the first 16 hex digits of the SHA-256 differ.
2. Both builders read SOURCE_DATE_EPOCH (here 1700000000) and use it for every timestamp. The digests now match exactly.
3. Now tamper on builder B (a SUNSPOT-style swap of one file during the build). The digest changes and the comparison stops the release.

`SOURCE_DATE_EPOCH` is the project's convention for the timestamp problem. It is an environment variable that holds the last modification time of the source, in seconds since 1 January 1970 UTC. Build tools use it instead of the current time. Other fixes:

- Sort file lists.
- Normalise file ownership and permissions, as the script does with uid, gid and names.
- Build in a fixed path.
- Pin the toolchain version.

Debian has worked for years to make its packages reproducible. Independent rebuilders can then check what the official servers produced.

Reproducibility turns trust in one build server into a check that anyone can run. Reproducibility makes the two-builder gate of lesson 8 practical. It is also why SLSA's Build L2 allows the signed provenance (a signed record of how the artifact was built, lesson 13) to come from a reproducible build done after the fact.

> **warn:** Reproducible builds prove that the binary matches *the source you built from*. They say nothing about which source that should be. The release tarball of xz 5.6.1 contained a malicious build script that was missing from git. A rebuild of that tarball reproduces the backdoor perfectly. So also compare release archives against the tagged git tree. Arch Linux switched xz to building from git when the backdoor became public.

**Predict:** Two builders compile the same commit with the same compiler version and get different hashes. Name two innocent causes before you assume tampering.

*Answer:* Common innocent causes are an embedded build timestamp (`__DATE__` in C, archive mtimes) and file ordering that follows the filesystem. Another cause is the absolute build path or username, embedded in debug info. Locale or timezone differences also change the bytes. So does a dependency that resolved to a different version because the build used no lockfile. Fix those first. Once the build is reproducible, a mismatch becomes a strong signal.

**Quiz:** What does a successful independent reproduction of a release binary prove?
A. That every dependency is free of vulnerabilities
B. That the source code contains no backdoor
C. That the published binary is exactly what the stated source and build instructions produce, so nobody tampered with the build step
D. That the maintainer is trustworthy

*Answer:* C. That the published binary is exactly what the stated source and build instructions produce, so nobody tampered with the build step. A reproduction moves trust from 'the build server was clean' to 'the source is what we think'. The source itself still needs review. Its provenance still matters too.

## Lesson 12: Signing artifacts: from long-lived keys to Sigstore

Recall from crypto-building-blocks: a private key makes a digital signature, and anyone with the matching public key can check it. The signature proves that nobody changed the signed bytes since signing. For software, signing answers one question: did this artifact come, unmodified, from the expected signer?

Traditional signing uses GPG keys or Windows code-signing certificates. The Sigstore documentation lists three practical problems with it:

- **identity**: how do you know whose key this is?
- **key management**: how do you protect a long-lived private key from theft?
- **revocation**: if someone steals the key, how do you tell everyone?

Codecov showed the second problem. HashiCorp had to rotate its release-signing key because the key was exposed in CI.

**Sigstore** is an open source project under the OpenSSF (Open Source Security Foundation). Sigstore replaces long-lived keys with identity:

- The client makes a fresh key pair for a single signature. One such client is **cosign**, Sigstore's command-line signer.
- The client asks **Fulcio**, Sigstore's certificate authority, for a certificate. The client proves its identity with an OIDC token: an email login, or the workflow identity of a CI job. Fulcio issues a short-lived certificate that binds that identity to the public key. The client discards the private key after one use.
- The client records the signature, certificate and artifact digest in **Rekor**, an append-only **transparency log**. A transparency log is a public ledger where you can add entries but never quietly change them. So anyone can audit what was signed under an identity.

This design is called **keyless** signing. There is still a key, but no long-lived key for anyone to steal.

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
*Commands from the Sigstore quickstart and verification cheat sheet. The verify output is illustrative, not a captured run: the check messages come from cosign's source. Real lines vary by cosign version and options. The repository and digest are placeholders.*

> **warn:** A check for 'signed by somebody' proves nothing. An attacker can get a valid Sigstore certificate for their own identity in seconds. The security comes from `--certificate-identity` and `--certificate-oidc-issuer`. You must set them to the one workflow or person that you actually expect.

**What signing does not prove.** Signing proves origin, and integrity after signing. It proves nothing about intent or content. Lasse Collin, the xz maintainer, noted that Jia Tan created and signed the backdoored 5.6.0 and 5.6.1 tarballs. Jia Tan was a real maintainer at the time. SolarWinds, CCleaner and 3CX shipped malware signed with the vendors' genuine certificates, because the malware went in before signing.

Signing protects the **distribution** stage (SLSA threat G). You must combine signing with provenance (next lesson), build integrity and source controls.

npm uses Sigstore for its provenance statements. Sigstore's public servers sign a package that you publish with provenance, and the transparency log records the signature. `npm audit signatures` checks these signatures.

**Quiz:** A team verifies container images with cosign but sets `--certificate-identity-regexp='.*'` and `--certificate-oidc-issuer-regexp='.*'`. What does a passing check now prove?
A. Only that someone, anyone, with any OIDC identity signed it and logged the signature
B. That the image has no vulnerabilities
C. Nothing, because cosign rejects wildcard flags
D. That the image was built by the team's release workflow

*Answer:* A. Only that someone, anyone, with any OIDC identity signed it and logged the signature. Wildcards accept every identity, including an attacker's. Sigstore's quickstart uses wildcards only in demos. Real policies name the exact signer.

**Quiz:** Why does keyless signing reduce the damage of a CI compromise compared with a GPG key stored as a CI secret?
A. Fulcio scans artifacts for malware before signing
B. No long-lived private key exists to steal; each key lives for one signature, and a public log records every signing event
C. Keyless signatures do not need verification
D. Sigstore signatures cannot be forged even by the signer

*Answer:* B. No long-lived private key exists to steal; each key lives for one signature, and a public log records every signing event. An attacker inside the job could still sign during that run. But they cannot leave with a key that works for months, and Rekor shows their signing. Compare HashiCorp's forced key rotation after Codecov.

## Lesson 13: Provenance and SLSA levels: a signed record of how it was built

A signature says who released an artifact. **Provenance** says how the artifact was made: which source commit, build platform, workflow and inputs. The idea is like an art dealer's provenance, the documented history of a painting's ownership. Provenance lets you check an artifact's history instead of trusting its seller. In practice, provenance is an **attestation**: a signed statement about an artifact, identified by the artifact's hash.

The usual envelope is an **in-toto Statement**. in-toto is a supply chain integrity framework. A Statement holds a `subject` (the artifact name and digest) plus a typed `predicate`. SLSA defines the provenance predicate.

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
*Simplified SLSA provenance v1 (placeholders in angle brackets). SLSA says externalParameters are untrusted and MUST be verified downstream. A verifier compares them against its expectations.*

**SLSA's Build track** grades how much you can trust that provenance:

- **Build L0**: nothing.
- **Build L1, provenance exists**: the build generates provenance automatically. It shows who built the artifact, how, and from what. L1 prevents mistakes, such as a build from a commit that is not in the upstream repository. But L1 provenance is trivial to forge.
- **Build L2, hosted build platform**: the platform, not the user, generates and signs the provenance. L2 prevents tampering after the build.
- **Build L3, hardened builds**: runs cannot influence one another. User-defined build steps cannot reach the secret that signs the provenance. L3 prevents tampering during the build, by insiders, stolen credentials or other tenants.

SLSA 1.2 added a **Source track**:

- L1: version control.
- L2: preserved history plus source provenance.
- L3: enforced technical controls on branches.
- L4: two-party review. Two trusted people review every change to protected branches.

**Animation: Which SLSA Build level stops which tampering? (1 = mitigated)**
1. L1 only records the build. Useful against mistakes, such as releasing a build from an unpushed local commit, but anyone can write false provenance.
2. L2: the hosted platform signs the provenance, so altering the artifact after the build, or uploading a laptop build, is caught by verification.
3. L3: isolation between runs and keys kept away from build steps stop a compromised step or tenant from forging provenance during the build. SUNSPOT targeted this gap; L3 still assumes the platform's own admins are trustworthy.
4. No Build level stops a malicious maintainer committing bad source or a hijacked account whose malware is in the source. That is the Source track, plus review.

**Verifying provenance** means checking more than the signature. SLSA's threats list shows why, under external build parameters. An attacker can run the *real* build platform on an unofficial fork, on a different branch, or with different parameters. The attacker then gets genuine provenance for a bad artifact. So the verifier must require that the source repository, ref, workflow and builder match what it expects.

GitHub's CLI does this check for artifacts with GitHub attestations. By default, the CLI requires the SLSA provenance predicate type.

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
*Flags from `gh attestation verify --help`. Each flag answers one SLSA 'external parameters' threat: wrong repository, wrong workflow or wrong ref.*

> **key:** Provenance changes the question. You stop asking 'do I trust this file?' and ask 'do I trust this repository, this workflow and this build platform?' A machine can check the second question. npm's documentation is explicit that provenance does not guarantee a package has no malicious code. Provenance makes origin verifiable.

**axios as a provenance lesson.** axios 1.14.0 had provenance from a GitHub Actions workflow. The hijacked 1.14.1 had no provenance and came from a personal session. A consumer policy could say: 'axios releases must carry provenance from axios/axios's release workflow'. That policy would have refused 1.14.1.

That is the practical value of provenance today. Provenance does not make every attack impossible. Provenance makes a change in how something was built visible and enforceable.

**Quiz:** An attacker forks a project and triggers the project's real, hardened CI on their fork's malicious branch. The resulting artifact has genuine, platform-signed L3 provenance. What stops it?
A. Nothing; L3 provenance means the artifact is trusted
B. Reproducible builds
C. The Rekor transparency log refuses forks
D. The verifier checking that the provenance's source repository and ref match the official repository and release tag

*Answer:* D. The verifier checking that the provenance's source repository and ref match the official repository and release tag. SLSA lists this attack under external build parameters. The mitigation is that the verifier requires the provenance's source location (and branch or tag) to match expectations.

**Quiz:** Which attack does SLSA Build L3 provenance NOT protect against?
A. A compromised build step forging the provenance
B. Modifying an artifact after the build
C. Uploading a locally built package by hand
D. A maintainer committing a backdoor to the main branch, which is then built normally

*Answer:* D. A maintainer committing a backdoor to the main branch, which is then built normally. The build was faithful to the source, but the source was bad. That case needs the Source track (enforced review) and human scrutiny. It is exactly the xz problem.

## Lesson 14: SBOMs: an ingredients list you can query when the alarm rings

When the axios advisory arrived, every security team asked one question. Do we ship axios 1.14.1 or 0.30.4 anywhere? Teams with an inventory answered in minutes. Teams without one grepped repositories by hand for days.

An **SBOM** (software bill of materials) is that inventory. CISA describes it as a nested inventory, a list of ingredients that make up software components. An SBOM records every component in a piece of software. It also records each component's exact version and identifiers, and which component includes which.

US Executive Order 14028 (May 2021) directed the NTIA (National Telecommunications and Information Administration) to publish minimum elements for an SBOM. The NTIA minimum elements have seven data fields: **supplier name, component name, version of the component, other unique identifiers, dependency relationship, author of SBOM data, and timestamp** ([NTIA](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom)). CISA published updated minimum elements in 2026.

Two formats dominate:

- **SPDX** (System Package Data Exchange, originally Software Package Data Exchange) is a Linux Foundation project that began in 2010. SPDX is recognised as the international standard ISO/IEC 5962:2021.
- **CycloneDX** is an OWASP project (the Open Worldwide Application Security Project). It covers components, dependencies, vulnerabilities and VEX (exploitability statements, explained below). Ecma International standardised CycloneDX as ECMA-424.

Both formats identify packages with a **purl** (Package URL), such as `pkg:npm/debug@4.4.3`. A purl puts the type, optional namespace, name and version in one string that every tool can match.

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
*Excerpt of the real CycloneDX SBOM that `npm sbom --sbom-format cyclonedx` produced for the demo app from lesson 2 (hash shortened). It shows components, purls, hashes and the dependency graph.*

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
*The query side. Run the same grep across every stored SBOM, and you get the blast radius of the incident: every product that the incident affects.*

> **warn:** An SBOM is a claim about contents. It is only as complete as the tool that wrote it. An SBOM lists what is present, not whether any of it is malicious. Also, an SBOM made from source can miss what the build added. Generate the SBOM from the built artifact, sign it, and keep it with the artifact.

**Quiz:** Which question can an SBOM answer on its own?
A. Is any component in this product malicious?
B. Which of our products contain ms version 2.1.3, and through which dependency path?
C. Is the vulnerable function actually called?
D. Was the build server compromised?

*Answer:* B. Which of our products contain ms version 2.1.3, and through which dependency path?. An SBOM records exactly these things: inventory and relationships. Maliciousness, build integrity and reachability need other data: advisories, provenance and code analysis.

**Quiz:** What is a VEX document for?
A. Encrypting an SBOM
B. Replacing the lockfile
C. Signing artifacts
D. Stating whether a product is actually affected by a known vulnerability, so users can skip non-issues

*Answer:* D. Stating whether a product is actually affected by a known vulnerability, so users can skip non-issues. CISA describes VEX as a form of security advisory that indicates whether a product is affected. VEX pairs with SBOMs. The SBOM says that the component is present, and VEX says whether that matters.

## Lesson 15: Scanning dependencies: OSV, advisories and Dependabot

Lockfiles and SBOMs tell you what you have. **Vulnerability scanning** compares that list against databases of known problems. Three sources matter most:

- **OSV** (Open Source Vulnerability) is a JSON format for advisories. OSV is also the OSV.dev database and API, which collect the advisories of many ecosystems under one query.
- The **GitHub Advisory Database** issues **GHSA** IDs (GitHub Security Advisory). GitHub checks its reviewed advisories for validity and maps them to packages. It imports unreviewed advisories automatically from the US National Vulnerability Database. It also publishes **malware advisories**, which it imports from the npm security team and the OpenSSF Malicious Packages repository. GitHub's copies carry GHSA IDs (the ua-parser-js result below is one). The OpenSSF originals appear in OSV with IDs that start with `MAL-`.
- Ecosystem tools: `npm audit`, `pip-audit`, and GitHub's **Dependabot**. Dependabot raises alerts for your dependency graph. It can also open pull requests that upgrade to a fixed version.

The OSV API takes a package and version and returns matching advisories. The script below reads a `package-lock.json` and checks every installed package, direct and transitive. Lockfile keys look like `node_modules/debug`. Keys for nested copies look like `node_modules/a/node_modules/b`. The text after the last `node_modules/` gives the name, including scoped names such as `@acme/utils`.

**Animation: Checking a lockfile against OSV (real run)**
1. Load the lockfile. Our test file lists three packages: ua-parser-js 0.7.29, event-stream 3.3.6 and ms 2.1.3.
2. Skip the empty key, which is the project itself.
3. First package: POST its name and version to api.osv.dev. One advisory comes back: GitHub's malware advisory for the hijacked release.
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
*Runnable with Python 3 and no extra packages: `python3 osv_lock.py package-lock.json`. The output above is from a real run in November 2026. Advisory lists only grow.*

**Two very different findings.** Most advisories describe **vulnerabilities**: honest bugs with a fixed version to upgrade to. **Malware** advisories are different. GitHub notes that malware advisories have no fixed version. The defining property is that there are no safe versions of the malicious release. So the response is removal plus incident response, not an upgrade.

**Noise is the real problem.** At the time of writing, OSV returns more than 30 advisories for axios 1.14.0. Almost all are bugs in specific features. They appear alongside the single `MAL-` entry for 1.14.1. Teams prioritise in this order:

1. Malware first.
2. Then whether the vulnerable code is reachable from your code.
3. Then known exploitation (CISA's KEV, Known Exploited Vulnerabilities, catalogue).

**Project health** is a separate signal. OpenSSF Scorecard grades repositories on checks such as Maintained, Pinned-Dependencies, Token-Permissions and Dangerous-Workflow. These checks flag risky practices before anything goes wrong.

> **tip:** Scan in two places:
> 
> - In CI on every change, to block new malware and serious vulnerabilities from entering.
> - Continuously against what is already deployed, because a package that was clean yesterday can get an advisory today.

**Quiz:** Dependabot opens no pull request for a malware alert on a package you use. Why?
A. The alert is a false positive
B. Dependabot ignores npm packages
C. Malware advisories have no fixed version to upgrade to; the safe action is to remove or replace the package and investigate
D. Malware alerts require a paid plan

*Answer:* C. Malware advisories have no fixed version to upgrade to; the safe action is to remove or replace the package and investigate. GitHub's docs say that malware alerts do not contain a fix version, because there are no safe versions of the malicious package. You remove the package and treat affected machines as compromised.

**Quiz:** The scanner prints 'ok' for every package. What can you conclude?
A. The project contains no malicious or vulnerable code
B. All dependencies are signed
C. The lockfile is up to date
D. No advisory currently matches those exact versions in the databases queried

*Answer:* D. No advisory currently matches those exact versions in the databases queried. Scanners know only what someone has reported. Every malicious package in this course was 'ok' for some time after publication. That gap is why cooldowns and the other layers exist.

## Lesson 16: xz-utils I: two years of patient social engineering

The xz backdoor (CVE-2024-3094, disclosed 29 March 2024) is the most studied open source supply chain attack. The next lesson shows how it reached the SSH server. These two lessons go deeper. First we look at the human campaign. Then we look at how the payload hid and how defenders caught it.

XZ Utils is a compression library and tool. Its library is liblzma.

Lasse Collin and Igor Pavlov (author of the LZMA compression algorithm) designed the .xz format with help from others. The first stable specification of the format came out in December 2008. Lasse Collin maintained the project. In their own words, it was an unpaid hobby project. XZ Utils ships in almost every Linux distribution.

Russ Cox, a software engineer who led Google's Go programming language project, reconstructed the timeline from mailing lists and git history ([Cox](https://research.swtch.com/xz-timeline)). The dates below come from that timeline.

**Animation: From first patch to disclosure (months since October 2021)**
1. 29 Oct 2021: a contributor using the name Jia Tan sends a first, harmless patch. More good patches follow; in Feb 2022 Lasse Collin merges their first commit.
2. Apr to Jun 2022: new accounts, 'Jigar Kumar' and 'Dennis Ens', complain that patches stall and urge a new maintainer. They never appear elsewhere on the internet.
3. Lasse Collin replies that Jia Tan is practically a co-maintainer already. By Dec 2022 Jia Tan merges commits directly; Lasse's last release is Jan 2023.
4. 2023: Jia Tan makes releases (from March) and redirects oss-fuzz reports to themselves. In June 'Hans Jansen' contributes an ifunc change that later gives the backdoor its hook.
5. Feb to Mar 2024: payload hidden in test files, backdoored releases 5.6.0 and 5.6.1, pressure on distributions to adopt them. Andres Freund discloses on 29 March.

The campaign attacked the weak point of open source: maintainers. In June 2022, Lasse Collin wrote to the mailing list that long-term mental health issues had limited their ability to care. They also wrote that the project was an unpaid hobby project. The pressure emails used that weakness.

Cox notes a finding by Brian Krebs, a security journalist. The complaining addresses never appeared elsewhere online, not even in data breaches. The finding suggests sock puppets (fake personas run by the same operator).

Look at what each step gave the attacker:

- Patches built reputation.
- Pressure turned reputation into commit access.
- Commit access gave releases, control of the project website (moved to GitHub Pages in January 2024) and control of the fuzzing configuration. Fuzzing feeds programs random, malformed inputs to find crashes.

In 2024 the same personas returned. They asked Debian and Ubuntu to upgrade quickly to 5.6.1. Dominic Tarr had said the same thing about event-stream in 2018. They gave access to someone who emailed and asked to maintain the package. They did so because maintaining event-stream brought them nothing.

```
# Signals you can actually check for a dependency's project health
gh api repos/OWNER/REPO/contributors --jq '.[].login' | head   # one person?
git log --since=2.years --format='%an' | sort | uniq -c | sort -rn | head
git log --format='%h %an %s' -- tests/files | head             # who adds opaque binaries?

# OpenSSF Scorecard: maintenance, branch protection, pinned deps, dangerous workflows
scorecard --repo=github.com/OWNER/REPO
```
*None of these checks would have named Jia Tan as malicious. The checks show three places where reviewers should look harder. These are bus factor (how many people the project depends on), new people gaining release rights, and opaque binary files entering the tree.*

> **key:** The xz attack was a trust attack. It was not a technical exploit of git, signing or builds. A legitimate maintainer with legitimate rights did every step. Defences are partly social:
> 
> - Fund and share maintenance of critical projects.
> - Add second reviewers for releases.
> - Treat sudden pressure to hand over control or to upgrade fast as a warning sign.

**Quiz:** Why did the 'Jigar Kumar' and 'Dennis Ens' emails matter to the attack?
A. They hacked Lasse Collin's account
B. They contained malicious patches
C. They pressured an overworked maintainer to hand more control to Jia Tan
D. They reported bugs that Jia Tan then fixed

*Answer:* C. They pressured an overworked maintainer to hand more control to Jia Tan. The emails complained about slow progress and urged a new maintainer. Shortly after, Lasse Collin described Jia Tan as practically a co-maintainer and gave Jia Tan commit access.

**Quiz:** Which control would most directly have stopped Jia Tan from shipping 5.6.0 alone?
A. Running unit tests in CI
B. Signing release tarballs
C. Requiring a second maintainer to review and approve every release and the release archive contents
D. Using SHA-256 instead of CRC in xz

*Answer:* C. Requiring a second maintainer to review and approve every release and the release archive contents. The releases were signed, and the tests passed. The control aimed at a single trusted insider is a second, independent person. That person checks that the release archive matches the reviewed git tree. SLSA's Source track formalises this control as required review.

## Lesson 17: xz-utils II: where the payload hid and how it was caught

The technical design was as careful as the social one. Andres Freund, a PostgreSQL developer and engineer at Microsoft, described the design in the disclosure on the oss-security mailing list:

1. **Payload in the repository, disguised as test data.** Two binary files were committed in February 2024: `tests/files/bad-3-corrupt_lzma2.xz` and `tests/files/good-large_compressed.lzma`. Compression libraries legitimately keep hand-made corrupt files for testing. Russ Cox's timeline notes that the directory's README already said many of the files were created by hand with a hex editor. Freund notes that no test in 5.6.0 even used the two files.
2. **The trigger only in the release tarballs.** The archives that Jia Tan built and signed contained a modified `build-to-host.m4`. This file is a macro file for the m4 text processor, which Autotools uses. Autotools is the set of GNU tools that generate the `configure` script that a source tarball ships. The modified line was not in git. Release tarballs routinely contain generated build files that git does not contain, so the line did not stand out.

3. **Narrow conditions.** The injected script ran only in one case. The build had to run on x86-64 Linux, with gcc and the GNU linker, inside a Debian or RPM package build. Freund thought the last condition was likely meant to make the issue harder for investigators to reproduce.

**Animation: From an innocent-looking test file to code inside sshd**
1. Git holds the source and two opaque test files. A reviewer of the repository sees nothing executable.
2. The release tarball adds a modified build-to-host.m4. A distribution's package build runs configure, which runs it.
3. If the conditions match, the script decodes a shell script out of one test file, which extracts a compiled object from the other and links it into liblzma.
4. On Debian, Fedora and others, sshd (the SSH server) is patched to notify systemd (the service manager), so it loads libsystemd, which loads liblzma. The hidden code now runs inside sshd as root.
5. At start-up, using a glibc audit hook and the ifunc feature, it redirects sshd's RSA_public_decrypt to its own code before that table becomes read-only.

The hook point came from the 2023 'Hans Jansen' patch. The hook point is **ifunc** (GNU indirect function). An ifunc picks an implementation while the program is being loaded, such as a fast CRC routine for the current CPU. The ifunc feature runs code early enough to modify sshd's function-pointer table before the table is remapped read-only.

Freund traced the redirect of `RSA_public_decrypt`, which sshd calls during public-key authentication. Freund concluded that the code ran before authentication. Cox summarises later analysis: the code watches for hidden commands from the attacker at the start of an SSH session. In this way the code gives the attacker unauthenticated, targeted remote code execution.

**How the backdoor was caught.** Freund noticed odd symptoms on Debian unstable (sid) systems. SSH logins used a lot of CPU, and valgrind (a memory-error checker) reported errors. Freund investigated a half-second slowdown, and that investigation exposed the backdoor.

**Animation: Andres Freund's measurement: a failed SSH login, before and after**
1. Before the update, a login attempt with a nonexistent user took 0.299 seconds of wall-clock time.
2. With the backdoored liblzma installed: 0.807 seconds. Freund traced the extra time to the code parsing symbol tables in memory, the step that first drew attention.

Timing mattered. Cox's timeline shows that defenders were already getting close by accident:

- 4 March: valgrind errors appeared in Red Hat distributions.
- 5 March: systemd merged a change to stop linking liblzma into libsystemd. That change would have broken the attack path.
- 9 March: Jia Tan released 5.6.1, which 'fixed' the valgrind errors by updating the test files.

Freund privately notified Debian and the distros list on 28 March. Debian rolled back with a package named 5.6.1+really5.4.5. Red Hat announced that Fedora Rawhide and the Fedora 40 beta had shipped the backdoor. Freund noted that 5.6.0 and 5.6.1 had not yet been widely integrated. They were mostly only in pre-release versions.

The lessons:

- Compare release archives with the tagged git tree.
- Build from git where you can.
- Treat opaque binary files as code.
- Investigate performance regressions in security-critical paths.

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
*Defender checks. The diff is noisy because tarballs legitimately contain generated Autotools files. That noise is exactly why the malicious m4 line did not stand out. Each extra file deserves a look.*

**Quiz:** Why did reviewing the xz git repository not reveal the backdoor's trigger?
A. The trigger line in build-to-host.m4 existed only in the release tarballs, not in git
B. Git history was rewritten to remove it
C. The repository was encrypted
D. Reviewers only read C files

*Answer:* A. The trigger line in build-to-host.m4 existed only in the release tarballs, not in git. Freund reported three facts. The line is not in the upstream source of build-to-host. xz in git does not use build-to-host. But the line is present in the release tarballs. The payload in git looked like test data.

**Quiz:** Suppose a distribution adopted version 5.6.1. Which practice would still have kept the backdoor out of its package?
A. Verifying the maintainer's signature on the tarball
B. Running the package's test suite
C. Building the package from the tagged git source instead of the release tarball
D. Using a newer compiler

*Answer:* C. Building the package from the tagged git source instead of the release tarball. The trigger existed only in the tarball. Arch Linux switched xz to build from git when the backdoor was disclosed. The signature was valid, because Jia Tan signed it. The tests also passed.

## Lesson 18: When a dependency is compromised: a response playbook

At some point, an advisory will name something you use. The first hours decide how bad the damage gets. We built the playbook below from the guidance published in this course's cases: CISA's tj-actions alert, the axios post-mortem, GitHub's ua-parser-js advisory and Codecov's notice.

The key mindset: a malicious package is not a bug to patch. The package ran code with the rights of whatever installed it. Treat the event as an intrusion. GitHub's ua-parser-js advisory says to consider any computer with the package installed or running as fully compromised. The advisory says to rotate all secrets and keys on that computer immediately, **from a different computer**.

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
*Real commands. CISA's tj-actions guidance for CI compromises has four steps. Identify repositories and runs in the window. Check logs for exposed secrets, possibly double base64-encoded. Rotate all of the secrets, and pin to a safe commit.*

**Things responders get wrong.**

- **Upgrading and stopping there.** Removing the package does not remove what the package installed. The axios dropper fetched a separate remote access trojan. GitHub's advisory noted there is no guarantee that removing the package removes all malicious software.
- **Rotating from the infected machine.** The attacker watches the new secret as you type it. Rotate from a clean device.
- **Forgetting CI and caches.** Runner caches, Docker layers and artifact proxies can keep serving the bad tarball after the registry removes it. CISA's Shai-Hulud guidance says to search cached versions in artifact repositories.
- **Missing the transitive path.** Search lockfiles, not package.json. plain-crypto-js never appeared in anyone's package.json.

Then close the gap that let the attack in:

- a lockfile plus `npm ci`
- install scripts blocked
- a release-age cooldown
- actions pinned to SHAs
- secrets moved to short-lived OIDC credentials
- an SBOM inventory, so the next scoping step takes minutes

> **key:** A malicious dependency equals an intrusion. Respond in this order:
> 
> 1. Scope by version and time window.
> 2. Contain.
> 3. Assume every machine that ran the package is compromised.
> 4. Rotate secrets from a clean machine.
> 5. Hunt.
> 6. Rebuild.
> 7. Fix the control that failed.

**Quiz:** A developer's laptop installed axios 1.14.1 at 01:10 UTC on 31 March 2026. The developer has since upgraded to 1.15.0. What is the correct next step?
A. Run npm audit and close the ticket if it is clean
B. Delete node_modules and reinstall
C. Treat the laptop as compromised: rotate every credential it held from another machine, investigate it, and rebuild it
D. Nothing: the upgrade removed the malicious code

*Answer:* C. Treat the laptop as compromised: rotate every credential it held from another machine, investigate it, and rebuild it. The postinstall dropper installed a separate remote access trojan and erased its traces. The axios post-mortem says to treat the machine as compromised. The post-mortem says to rotate every secret, token and credential on the machine.

**Quiz:** After the tj-actions compromise, a public repository finds that the action ran during the window. No data went to an attacker's server. Why is rotating secrets still urgent?
A. It is not urgent; encoding protects them
B. Because GitHub automatically shares secrets with forks
C. Because the malicious code also deleted the repository
D. Because the secrets were printed, encoded, into workflow logs that anyone can read in a public repository

*Answer:* D. Because the secrets were printed, encoded, into workflow logs that anyone can read in a public repository. The payload dumped runner memory into the job log, double base64-encoded. That encoding is trivially reversible. The logs of a public repository are public. So you must consider every secret in that run exposed.

**Practise legally.** OWASP Juice Shop is a deliberately insecure web shop that you run locally. Juice Shop has Vulnerable Components challenges, including two typosquatting challenges and a supply chain attack challenge ([companion guide](https://pwning.owasp-juice.shop/companion-guide/latest/part2/vulnerable-components.html)).

On your own repositories:

- Run [OpenSSF Scorecard](https://github.com/ossf/scorecard).
- Pin your GitHub Actions to SHAs.
- Generate an SBOM with `npm sbom`.
- Run the OSV script from lesson 15 on your lockfiles.

GitHub Security Lab's [resources](https://securitylab.github.com/) include the workflow-security series that lesson 10 used. Only test systems and accounts that you own or have written permission to test.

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
