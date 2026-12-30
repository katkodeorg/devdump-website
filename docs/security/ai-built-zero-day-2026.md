# First AI-developed zero-day caught in the wild (GTIG, 2026)

Google's threat intelligence group found criminals preparing a mass exploitation campaign with a zero-day 2FA bypass in a popular open-source admin tool, and judged with high confidence that an AI model helped find and weaponise it. Google had it fixed first.

## Affected

An unnamed, popular open-source web-based system administration tool. Google did not name the tool or the vendor; the bypass required valid user credentials.

## Story

In May 2026 the Google Threat Intelligence Group (GTIG) published an AI Threat Tracker report on how attackers use AI. Its headline finding: "For the first time, GTIG has identified a threat actor using a zero-day exploit that we believe was developed with AI."

GTIG saw prominent cybercrime actors partnering to plan a mass vulnerability exploitation operation. Among the exploits tied to the campaign was a Python script that bypassed two-factor authentication (2FA) on a popular open-source, web-based system administration tool, using a vulnerability nobody had disclosed: a zero-day. GTIG worked with the vendor to disclose and fix it, and says its "proactive counter discovery may have prevented its use".

GTIG does not believe its own Gemini model was used. It based the AI attribution on the script itself, which read like LLM output. GTIG chief analyst John Hultquist told The Register that the AI vulnerability race has "already begun" and that for every zero-day traced to AI there are probably many more.

The case belongs in the library less for the bug, which Google kept deliberately vague, than for what it signals: the kind of flaw AI models are good at finding, and how defenders recognised machine-made exploit code.

## How it worked

GTIG describes the bug only at a high level, and so does this case file.

**The flaw.** It is a 2FA bypass that "requires valid user credentials in the first place", so an attacker still needs a working username and password, for example from phishing or a credential leak. The root cause is not memory corruption or missing input sanitisation but "a high-level semantic logic flaw where the developer hardcoded a trust assumption": the 2FA enforcement logic had hardcoded exceptions that contradicted it. In general terms, the code that should always demand the second factor had a built-in case where it trusted the request and skipped the check.

**Why AI found it.** GTIG argues that fuzzers and static analysis are tuned to find dangerous sinks and crashes, while frontier LLMs are good at contextual reasoning: "reading the developer's intent" and spotting where a hardcoded exception contradicts it. Code like this looks correct to a scanner but is broken from a security perspective.

**Why GTIG thinks AI wrote the exploit.** The Python script had an abundance of "educational docstrings", a hallucinated CVSS score (a severity number for a vulnerability that had no published rating), detailed help menus, a tidy colour-output class, and a structured, textbook style characteristic of LLM training data. GTIG states high confidence that an AI model supported both discovery and weaponisation.

The defensive reading: logic flaws in authentication, such as special cases, trusted paths and bypass flags, are now cheap for attackers to find at scale, so they need review as deliberate as memory-safety bugs get.

## Timeline

- 2026: GTIG analyses exploits tied to a planned mass exploitation operation by partnering cybercrime actors and finds a 2FA bypass zero-day.
- 2026: GTIG works with the unnamed vendor to disclose and fix the vulnerability, which it says may have prevented the campaign.
- 2026-05-11: GTIG publishes its AI Threat Tracker report, calling this the first zero-day exploit it believes was developed with AI.

## Impact

The exploit would have let anyone holding valid credentials skip 2FA on a widely used administration tool, which typically controls servers. GTIG says the actors planned a mass exploitation event; its early discovery and the vendor's fix may have prevented it, and no successful campaign is described.

The larger impact is on assumptions. The same report says threat clusters that GTIG associates with China and North Korea show significant interest in AI for vulnerability discovery, and describes the group it tracks as APT45 sending thousands of repetitive prompts to analyse CVEs and validate proof-of-concept exploits. GTIG presents AI as a force multiplier that lowers the barrier to reverse-engineering applications and developing exploits.

## Fix

The vendor fixed the vulnerability after GTIG's disclosure; because the tool was not named, no version guidance is public.

Lessons for anyone running or writing admin tools:

- Keep internet-facing administration tools patched promptly, and keep them off the open internet where possible.
- Treat 2FA as one layer: credential theft is still step one, so phishing-resistant factors, unique passwords and login monitoring all matter.
- When writing authentication code, avoid hardcoded exceptions to 2FA or other checks. If a trusted path is truly needed, make it explicit, configurable, logged and reviewed.
- Use AI on defence too: GTIG points to Big Sleep, an agent from Google DeepMind and Project Zero that searches for unknown vulnerabilities, and CodeMender, an experiment in AI-generated patches.

## Detection

- Alert on administrator sessions that complete without a recorded second-factor event.
- Watch for successful password logins from unusual sources, especially in bursts across many accounts or many installations.
- Review authentication code for special cases that skip checks; GTIG's point is that these look correct to scanners, so human or AI-assisted review is needed.
- Hallmarks GTIG used to recognise AI-written exploit code, such as tutorial-style docstrings and invented CVSS scores, help analysts triage tooling but do not prove authorship on their own.

## Lessons

- Logic flaws such as a hardcoded trust exception are now cheap to find at scale; give auth special cases the scrutiny you give memory safety.
- Every exception to 2FA is a bypass waiting to be found. Make them explicit, logged and few.
- 2FA bypasses still need a password, so credential hygiene and phishing-resistant factors keep their value.
- Fuzzers and static analysers miss intent bugs; add reviews that ask what the code is supposed to guarantee.
- Assume attackers use AI for vulnerability research, and patch internet-facing admin tools quickly.

## Sources

- [Google Threat Intelligence Group: Adversaries leverage AI for vulnerability exploitation, augmented operations, and initial access](https://cloud.google.com/blog/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access)
- [The Register: Google says criminals used AI-built zero-day in planned mass hack spree](https://www.theregister.com/ai-ml/2026/05/11/google-says-criminals-used-ai-built-zero-day-in-planned-mass-hack-spree/5237982)
- [The Hacker News: Hackers used AI to develop first known zero-day 2FA bypass for mass exploitation](https://thehackernews.com/2026/05/hackers-used-ai-to-develop-first-known.html)
- [IT Pro: Google says AI is now being used to build zero-days](https://www.itpro.com/security/google-threat-intelligence-group-first-ai-zero-day-exploit-discovery)
