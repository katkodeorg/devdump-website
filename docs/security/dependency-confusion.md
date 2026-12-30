# Dependency confusion

Alex Birsan published public packages under the names of companies' internal packages and got code running inside more than 35 organisations, because their build tools also asked public registries and took whichever version was higher.

## Affected

Builds with npm, pip or RubyGems that look up internal package names on a public registry as well as a private one; reported targets include Apple, Microsoft, PayPal, Shopify, Tesla and Yelp.

## Story

In 2020 the researcher Justin Gardner shared with Alex Birsan a `package.json` manifest from an npm package used internally by PayPal. It listed some dependencies that did not exist on the public npm registry. They were private packages, hosted inside the company. The question was simple: if someone published packages with those names publicly, which one would PayPal's machines install?

Birsan tested it at scale, with permission from every target through bug bounty programs or private agreements. Internal names turned out to be easy to find in public JavaScript code, accidentally published internal packages and internet forums. Birsan uploaded harmless packages under these names to npm, PyPI and RubyGems, each of which reported only the username, hostname and current path back to the researcher over DNS.

The callbacks came from inside developer laptops, build servers and pipelines at more than 35 organisations. Shopify's build system installed a gem a few hours after it went up. Birsan published on 9 February 2021 and named the class **dependency confusion**. Ars Technica reported USD 130,000 in bug bounties, and Sonatype counted more than 150 copycat packages on npm within two days.

## How it worked

Many companies run a private registry for internal libraries next to the public one. The bug is in how a client decides between them when a name could live in either.

The clearest example is pip's `--extra-index-url` option. pip's documentation says there is no priority between the indexes it searches, so it picks the best match by version number, and it warns that using this option for private packages is unsafe. With it, pip:

1. looks for the package on the internal index,
2. looks for it on public PyPI,
3. installs whichever version is higher if it exists on both.

So a public package with the internal name and a version like `9000.0.0` wins. Because package managers run install scripts automatically (npm's `preinstall`, for example), winning the resolution means **code execution** on whatever machine runs the install, often a build server with credentials and the power to change what ships.

Registry proxies that mix internal and public packages can have the same flaw. Bleeping Computer reports that Microsoft made improvements to Azure Artifacts after Birsan's report.

The attacker needs only the internal names, and those leak through public JavaScript bundles, accidentally published packages, GitHub and forum posts. Nothing has to be hacked first.

## Timeline

- 2020: Justin Gardner shares with Birsan the package.json of an npm package used internally by PayPal, listing names absent from public npm (Bleeping Computer).
- 2020: Birsan's test packages, uploaded under leaked internal names, run inside companies including Apple, where multiple machines execute one, and Shopify, whose build installs a gem within hours (Ars Technica).
- 2021-02-09: Birsan publishes Dependency Confusion, reporting the issue in more than 35 organisations across npm, PyPI and RubyGems.
- 2021-02-12: GitHub publishes npm guidance: use scopes for internal packages and bind them to the intended registry in .npmrc.
- 2021-02-16: Ars Technica reports that Sonatype found more than 150 copycat packages on npm within two days of the publication.
- 2022-12-25: A malicious torchtriton package on PyPI starts shadowing the PyTorch nightly dependency of the same name.
- 2022-12-31: PyTorch discloses the torchtriton compromise, renames the dependency and registers a placeholder on PyPI.

## Impact

Birsan reported dependency confusion in more than 35 organisations, through npm, PyPI and RubyGems. Ars Technica reports USD 30,000 bounties each from Shopify and Apple and USD 130,000 in total; Bleeping Computer reports USD 30,000 from PayPal and USD 40,000 from Microsoft, its highest bug bounty amount. At Apple, multiple machines inside its network ran the test code.

The technique was soon used for real. In December 2022 a malicious `torchtriton` on PyPI took precedence over the package of the same name on PyTorch's nightly index, and nightly Linux installs from 25 to 30 December pulled it in. PyTorch says its binary collected system information and files from the home directory, including small files in `.ssh`, and uploaded them over DNS.

## Fix

There is no single patch, because the behaviour was working as designed. The fixes are configuration:

- **npm:** give internal packages a scope (`@mycompany/foo`), bind the scope to the private registry in a project `.npmrc`, and create the matching organisation on the public registry so nobody else can publish under that scope. GitHub notes that a misconfigured build then fails with a 404 instead of silently fetching untrusted code.
- **pip:** use `--index-url` with a single internal index that mirrors what you need, not `--extra-index-url`.
- **Proxies:** configure registry proxies so internal names never resolve upstream.
- **Claim your names:** PyTorch replaced `torchtriton` and registered a placeholder package on PyPI so the name could not be abused again.

Lockfiles that record where each package came from, plus integrity hashes, make a silent switch of source visible.

## Detection

Look for the conditions before an attacker does. Inventory every internal package name and check whether the same name exists on the public registry; a public package you never published, especially with an implausibly high version, is the signature.

In builds, watch for packages resolved from the public registry that should only come from the private one, and for install scripts making unexpected network or DNS requests. Birsan's test packages called home over DNS precisely because it is rarely blocked from build networks, so DNS logging on build hosts matters. Also check what your public JavaScript bundles reveal: they were one of Birsan's main sources of internal names.

## Lessons

- A package name is not an identity. Bind internal names to a source with scopes or a single index.
- Never let a resolver choose between registries by version number alone.
- Install scripts mean that resolving a dependency is running code. Treat build hosts as targets.
- Internal names leak through bundles and repositories. Assume attackers know them.
- Register your internal names or scope on public registries so nobody else can.

## Sources

- [Alex Birsan: Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610)
- [GitHub Blog: Avoiding npm substitution attacks](https://github.blog/security/supply-chain-security/avoiding-npm-substitution-attacks/)
- [Ars Technica: Supply-chain attack that fooled Apple and Microsoft is attracting copycats](https://arstechnica.com/information-technology/2021/02/supply-chain-attack-that-fooled-apple-and-microsoft-is-attracting-copycats/)
- [PyTorch: Compromised PyTorch-nightly dependency chain, 25 to 30 December 2022](https://pytorch.org/blog/compromised-nightly-dependency/)
- [Snyk: Detect and prevent dependency confusion attacks on npm](https://snyk.io/blog/detect-prevent-dependency-confusion-attacks-npm-supply-chain-security/)
- [pip documentation: pip install, finding packages and the --extra-index-url warning](https://pip.pypa.io/en/stable/cli/pip_install/)
- [Bleeping Computer: Researcher hacks over 35 tech firms in novel supply chain attack](https://www.bleepingcomputer.com/news/security/researcher-hacks-over-35-tech-firms-in-novel-supply-chain-attack/)
