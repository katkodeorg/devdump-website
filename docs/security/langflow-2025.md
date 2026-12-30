# Langflow unauthenticated code execution (CVE-2025-3248)

Langflow, a visual builder for AI agents and workflows, had a code validation endpoint that needed no login and ran Python exec on what it was sent. Code hidden in a decorator or default argument ran; CISA confirmed exploitation.

## Affected

Langflow before 1.3.0, including instances configured with authentication, because the /api/v1/validate/code endpoint did not require it. Horizon3.ai found the vulnerable code in versions going back about two years.

## Story

Langflow is an open-source Python web application for building AI agents and workflows visually, backed by DataStax and IBM. By design, any logged-in user can edit and run the Python code behind its components, so earlier CVEs that assumed an attacker already had access were, in Horizon3.ai's words, questionable.

Horizon3.ai asked a different question: what can someone do with no credentials against an instance that has authentication turned on, as most internet-facing ones do? Within minutes of reading the source they found `/api/v1/validate/code`, an endpoint that needed no login and passed its input to Python's `exec`. They reported it on February 22, 2025, chased the maintainers through GitHub, HackerOne and email, and a fix was merged in March. Langflow 1.3.0 shipped on March 31 and CVE-2025-3248 was published on April 7.

A public exploit followed on April 9. CISA added the bug to its Known Exploited Vulnerabilities catalog on May 5, 2025, and in June Trend Micro described a campaign using it to install the Flodrix botnet. The case shows that AI tooling ships the same web bugs as everything else, and that a "validate" function can be an execute function in disguise.

## How it worked

The endpoint was meant to check code a user typed into a component. NVD describes it as code injection in `/api/v1/validate/code` reachable by a remote, unauthenticated attacker. Horizon3.ai's analysis of `validate_code`:

- It parses the submitted text with Python's `ast` module (an abstract syntax tree, the parsed structure of the program).
- For each `import` it calls `importlib.import_module`, which Horizon3.ai could not abuse.
- For each **function definition** it calls `compile` and then `exec` on just that definition.

Executing a definition does not call the function, which makes it look safe. But Python evaluates some parts of a definition at definition time. **Decorators** (the `@something` lines above a function) are arbitrary expressions evaluated when the function is defined, and so are **default argument values**. Code placed in either runs during the `exec`, on the server, as the Langflow process. Horizon3.ai showed this with decorators; another researcher then showed default arguments work too. Raising an exception from that code made the endpoint echo its output back, so an attacker could read environment variables, which can hold the superuser's credentials.

The bug class is code injection (CWE-94) made reachable by missing authentication on a critical function (CWE-306). The fix added authentication to the endpoint. Horizon3.ai notes that any logged-in user can still run code by design, so the endpoint stays powerful; it is just no longer open to everyone.

## Timeline

- 2025-02-22: Horizon3.ai reports the unauthenticated code execution to Langflow through a GitHub security issue.
- 2025-02-26: After follow-ups on GitHub and HackerOne, Horizon3.ai reaches DataStax by email, which acknowledges the report.
- 2025-03-04: A pull request is opened to put the validation endpoint behind authentication.
- 2025-03-31: Langflow 1.3.0 is released with the fix.
- 2025-04-07: CVE-2025-3248, assigned by VulnCheck, is published.
- 2025-04-09: A third party publishes an exploit; Horizon3.ai publishes its full analysis.
- 2025-05-05: CISA adds CVE-2025-3248 to the Known Exploited Vulnerabilities catalog based on evidence of active exploitation.
- 2025-06-17: Trend Micro reports an active campaign using the bug to install the Flodrix botnet.

## Impact

The bug gave unauthenticated remote code execution on the Langflow server, as the Langflow process. Horizon3.ai showed it could reveal the Langflow superuser's username and password from environment variables, and an AI workflow server typically also holds API keys for model providers and data sources.

Horizon3.ai counted 500+ exposed instances on Censys at disclosure. The Hacker News later cited Censys seeing 1,156 exposed Langflow servers, 360 of which appeared to run a vulnerable version. NVD scores it CVSS 9.8.

CISA's KEV listing confirmed exploitation and gave federal civilian agencies until May 26, 2025 to remediate. Trend Micro observed attackers gathering lists of exposed servers, running reconnaissance commands such as dumping environment variables and shell history, and installing Flodrix, a botnet that can launch distributed denial-of-service attacks.

## Fix

- Upgrade to Langflow 1.3.0 or later, which requires an authenticated user for `/api/v1/validate/code`.
- If you cannot upgrade, restrict network access to Langflow. Horizon3.ai advises an isolated VPC or SSO in front of any recently developed AI tool you must expose.
- Remember the residual risk: Langflow runs user code by design without a sandbox, so any account is effectively code execution on the host. Treat accounts as server access and keep the host's secrets minimal.
- Rotate credentials, API keys and tokens held by any instance that was reachable while vulnerable.

## Detection

- Inventory Langflow deployments, including experiments on cloud instances; Horizon3.ai warns that one shadow IT deployment is enough.
- Look in web or proxy logs for requests to `/api/v1/validate/code` without an authenticated session, and for unusual error responses from it.
- Watch the Langflow process for child processes it should not start, such as shells, downloaders or system reconnaissance commands.
- Use the indicators Trend Micro published for the Flodrix campaign, and watch for outbound connections to unknown command-and-control hosts.

## Lessons

- If a function calls exec or eval, it executes code, whatever its name says. Validating code by running it is running code.
- Python evaluates decorators and default arguments when a function is defined; "we only define it" is not a safety argument.
- Authentication must be on every route, ideally by default, so a forgotten dependency fails closed.
- Tools that run code by design need a sandbox or must be treated as shell access for every user.
- Do not expose new AI tooling to the internet by default; put it behind a VPN or SSO.

## Sources

- [Horizon3.ai: Unsafe at Any Speed, abusing Python exec for unauth RCE in Langflow (finders' analysis and timeline)](https://horizon3.ai/attack-research/disclosures/unsafe-at-any-speed-abusing-python-exec-for-unauth-rce-in-langflow-ai/)
- [Langflow PR #6911: auth current user on code validation (the fix)](https://github.com/langflow-ai/langflow/pull/6911)
- [NVD: CVE-2025-3248](https://nvd.nist.gov/vuln/detail/CVE-2025-3248)
- [CISA: Adds one Known Exploited Vulnerability to catalog (May 5, 2025)](https://www.cisa.gov/news-events/alerts/2025/05/05/cisa-adds-one-known-exploited-vulnerability-catalog)
- [Zscaler ThreatLabz: CVE-2025-3248, RCE vulnerability in Langflow](https://www.zscaler.com/blogs/security-research/cve-2025-3248-rce-vulnerability-langflow)
- [Trend Micro: Langflow vulnerability actively exploited to deliver Flodrix botnet](https://www.trendmicro.com/en_us/research/25/f/langflow-vulnerability-flodric-botnet.html)
- [The Hacker News: Critical Langflow flaw added to CISA KEV list](https://thehackernews.com/2025/05/critical-langflow-flaw-added-to-cisa.html)
