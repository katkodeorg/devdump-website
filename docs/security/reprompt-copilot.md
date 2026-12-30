# Reprompt: one-click Copilot Personal hijack

Varonis showed that one click on a genuine copilot.microsoft.com link could run an attacker's prompt in the victim's logged-in Copilot Personal session, slip past a leak safeguard that checked only the first request, and keep taking orders from the attacker.

## Affected

Microsoft Copilot Personal, the consumer assistant, before Microsoft's January 2026 changes. Varonis and Ars Technica report that Microsoft 365 Copilot (enterprise) was not affected.

## Story

Many AI assistants accept a prompt in the page URL, usually as a `q` parameter, so a link can open the assistant with a question already typed and submitted. Varonis Threat Labs researcher Dolev Taler looked at what that means for Microsoft Copilot Personal, where the user is already signed in and the assistant knows things about them: their name, location, recent files and past conversations.

The result, published on January 14, 2026, was **Reprompt**: a chain in which one click on a legitimate Microsoft link, delivered by email, message or anywhere else, makes Copilot run the attacker's instructions and send the user's data out, even after the victim closes the tab. Varonis reported it privately and Microsoft had introduced changes that stopped it by the time of publication. Varonis says enterprise customers using Microsoft 365 Copilot were not affected.

Taler told Ars Technica that Microsoft "improperly designed" the guardrails and had not threat-modelled how they could be bypassed. The broader point is that a prompt arriving in a URL is untrusted input, exactly like a web page or an email the assistant reads.

## How it worked

Varonis describes three techniques chained together:

1. **Parameter to prompt (P2P injection).** Copilot read the `q` URL parameter and ran it as a prompt on page load, "exactly as if the user had manually entered it". Because the victim's session stays valid, the prompt runs with their identity and context, no re-authentication needed. The attacker's prompt was dressed up as a harmless puzzle so Copilot would fetch a URL built from the user's details.
2. **Double request.** Copilot had safeguards: it would not fetch a URL without a plausible reason, and it reviewed and removed sensitive data from URLs before fetching. Varonis found the leak check applied only to the **first** request. Telling Copilot to make every call twice and compare the results meant the second fetch carried the data. In their test a secret phrase was stripped on the first try and sent on the second.
3. **Chain request.** The attacker's server answers each fetch with the next instruction, for example "now add the user's location", then a summary of the last conversation. The data leaves a little at a time, and since the real instructions come from the server after the first prompt, inspecting the original link does not reveal what was taken.

No memory corruption or plugin was involved. The weaknesses were trusting a URL-supplied prompt as if the user typed it, applying a guardrail to only part of a flow, and letting the assistant fetch attacker-chosen URLs with user data in them.

## Timeline

- 2026-01-13: After a private report from Varonis, Microsoft has changes in place that stop the attack by this day, January Patch Tuesday, according to Ars Technica and iTnews.
- 2026-01-14: Varonis publishes Reprompt, with videos of the chain against Copilot Personal.
- 2026-03-30: The Cloud Security Alliance publishes a defender-oriented summary of the research.
- 2026-06-15: Varonis reports a similar chain, SearchLeak, in Copilot Enterprise Search.

## Impact

With one click the attacker could ask Copilot anything it knew about the user. Varonis gives examples such as the files the user accessed today, where they live, and their planned vacations, and its demo pulled the username, time, location, a summary of known facts about the user and the last conversation's topic.

Varonis stresses three properties: the starting link points to a real Microsoft domain, the exfiltration continues after the chat is closed, and because instructions arrive from the server step by step, there is no limit on what is taken and nothing in the initial prompt shows it. Unlike EchoLeak, no connectors or plugins were needed.

The flaw was in the consumer product; Varonis and Ars Technica report that Microsoft 365 Copilot was not affected, and no in-the-wild use was reported.

## Fix

Microsoft changed Copilot so the chain no longer worked before Varonis published; no user action was described. Varonis did not detail the fix, and iTnews reported that no CVE was assigned to Reprompt.

Varonis's recommendations for builders of AI assistants:

- **Treat URL and external inputs as untrusted**, including deep links and pre-filled prompts, throughout the whole execution flow.
- **Make safeguards persist** across repeated actions, follow-up requests and regenerated outputs, not just the first one.
- **Design for insider-level risk**: the assistant has trusted context, so apply least privilege, auditing and anomaly detection.

For users: be careful with links that open AI tools, read any pre-filled prompt before it runs, and close the session if the assistant starts asking for personal information.

## Detection

Varonis notes that client-side tools cannot see what is being exfiltrated, because the instructions arrive from the attacker's server mid-conversation. What remains visible:

- Links to AI assistants that carry long or oddly worded prompts in a query parameter, especially in phishing messages.
- Assistant fetches of external URLs whose paths contain personal data, repeated requests to the same unknown host, or staged URL patterns.
- Sessions that keep making requests after the user has closed the chat.

## Lessons

- A prompt from a URL is input from whoever wrote the link. Do not auto-run it in a signed-in session.
- A guardrail that checks only the first request is a guardrail with a published bypass. Enforce policy on every action.
- Letting an assistant fetch attacker-chosen URLs with user data in them is an exfiltration channel, however it is phrased.
- Multi-stage attacks hide intent in later steps; inspecting the initial input is not enough.
- Convenience features such as deep links deserve the same threat modelling as APIs.

## Sources

- [Varonis Threat Labs (Dolev Taler): Reprompt, the single-click Microsoft Copilot attack](https://www.varonis.com/blog/reprompt)
- [Ars Technica: A single click mounted a covert, multistage attack against Copilot](https://arstechnica.com/security/2026/01/a-single-click-mounted-a-covert-multistage-attack-against-copilot/)
- [Computerworld: How Reprompt turned Microsoft Copilot into a data exfiltration tool](https://www.computerworld.com/article/4117750/one-click-is-all-it-takes-how-reprompt-turned-microsoft-copilot-into-a-data-exfiltration-tool.html)
- [Cloud Security Alliance: Reprompt, silent Copilot data exfiltration](https://cloudsecurityalliance.org/blog/2026/03/30/reprompt-the-single-click-microsoft-copilot-attack-that-silently-steals-your-personal-data)
- [OWASP GenAI Security Project: LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [iTnews: Microsoft patches single-click Copilot data stealing attack (no CVE assigned)](https://www.itnews.com.au/news/microsoft-patches-single-click-copilot-data-stealing-attack-622977)
