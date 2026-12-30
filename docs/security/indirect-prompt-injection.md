# Indirect prompt injection

When an LLM application reads a web page, email or document, any instructions hidden in that content compete with the user's. Greshake and colleagues showed in 2023 that this lets a third party steer Bing Chat and other apps without ever talking to them.

## Affected

Any application that puts untrusted retrieved content into an LLM's context: search chatbots, browser sidebars, email and document assistants, coding assistants, plugins and agents with tools.

## Story

In September 2022 Riley Goodside showed GPT-3 abandoning a translation task when the text to translate told it to do something else. Simon Willison named the problem **prompt injection**, by analogy with SQL injection: the application builds its prompt by concatenating its own instructions with untrusted input, and the model cannot reliably tell the two apart.

That first framing assumed the attacker was the person typing. In February 2023 Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz and Mario Fritz asked: "what if it is not the user prompting?" Their paper, Not what you've signed up for, showed that once applications retrieve web pages, emails or files and feed them to the model, anyone who can put text in those sources can issue instructions. They called this **indirect prompt injection**, built a taxonomy of the threats, and demonstrated it against Bing's GPT-4 powered chat, code-completion engines and synthetic GPT-4 applications.

The idea reframed LLM security. OWASP ranks prompt injection first in its Top 10 for LLM applications, and the UK's National Cyber Security Centre warned in 2023 that there are no failsafe measures that remove the risk, so systems must be designed around it.

## How it worked

An LLM receives one stream of tokens. An application might assemble it from a system prompt ("you are a helpful assistant, summarise pages"), the user's request, and retrieved content such as the web page the user is looking at. All of it is text, and the model has no hard boundary between "instructions from my operator" and "data I was asked to read". As the paper puts it, LLM-integrated applications "blur the line between data and instructions."

Greshake and colleagues describe several ways the attacker's text gets in:

- **Passive**: placed in public content a search or retrieval step will fetch, such as a website or a social-media post. Microsoft Edge's Bing Chat sidebar could read the current page, and the authors found that instructions written on a page, even invisible to the user, affected the model.
- **Active**: sent to the target, for example an email that an assistant will later read.
- **Hidden or staged**: a small injection tells the model to fetch a larger one, or the text is encoded, or placed in an image for a multimodal model.

Once in context, the injected instructions can change what the model says (wrong summaries, persuasion, phishing links disguised as innocent Markdown links), make it leak data from the conversation by encoding it into a URL the user or app will request, or, where the model can call tools, make it call them. The paper's point is that processing retrieved content then behaves like executing untrusted code.

There is no parser bug to fix. The weakness is architectural, which is why OWASP says it is unclear whether fool-proof prevention exists.

## Timeline

- 2022-09-12: Simon Willison names prompt injection, after Riley Goodside shows GPT-3 following instructions hidden in text it was asked to translate.
- 2023-02-23: Greshake et al. post Not what you've signed up for (arXiv 2302.12173), defining indirect prompt injection.
- 2023-04-14: Willison's Prompt injection: what's the worst that can happen? explains the risk once assistants can read email and call tools.
- 2023-05-05: Version 2 of the paper is posted on arXiv.
- 2023-08-30: The UK NCSC writes that there are no failsafe measures against prompt injection and urges careful system architecture.
- 2025: OWASP's 2025 Top 10 for LLM applications lists prompt injection as LLM01, covering direct and indirect forms.

## Impact

The paper's taxonomy lists what an indirect injection can achieve: gathering personal data and credentials, leaking chat history, fraud and phishing, "intrusion" through the application's API calls, spreading injections to other users or systems like a worm, manipulated content such as wrong summaries and disinformation, and denial of service.

Willison's 2023 follow-up spelled out the stakes for assistants with access: an email assistant that can read and send mail could be told, by an email it reads, to forward the most interesting messages to an attacker and delete the evidence. OWASP's scenarios include a hidden instruction on a web page that makes the model insert an image URL and so exfiltrate the private conversation, a poisoned document in a retrieval (RAG) store changing answers, and an email assistant vulnerability tracked as CVE-2024-5184.

The NCSC noted that as LLMs pass data to third-party applications and services, the risk from prompt injection will grow.

## Fix

There is no single patch. OWASP and the NCSC both frame the defence as limiting impact, because detection of injected text is unreliable. OWASP's mitigations:

- Constrain the model's role and expected output, and validate output formats with ordinary code.
- Give the model **least privilege**: the application holds API tokens and calls functions in code, the model only proposes actions.
- Require **human approval** for privileged operations such as sending mail or changing data.
- **Separate and clearly mark untrusted content** so it carries less weight than user instructions.
- Filter inputs and outputs for sensitive data, and test regularly by treating the model as an untrusted user.

The NCSC adds a simple architectural pattern: put a rules-based system around the model to prevent damaging actions even when it is told to take them. A practical corollary of the exfiltration examples is to stop applications from fetching arbitrary URLs or rendering remote images that the model produced.

## Detection

Injected instructions are just text, so they can be phrased, encoded or hidden in endless ways; the paper notes that Bing Chat's filtering did not stop its demonstrations, and OWASP notes injections need not be human-readable at all. Detection therefore works best on behaviour rather than input:

- Log every tool call and outbound request an LLM application makes, with the context that led to it.
- Alert on actions that do not match the user's request, such as an email sent during a summary task or a request to an unfamiliar domain.
- Red-team with injected content in every source the application retrieves, not only in the chat box.

## Lessons

- Anything the model reads is part of its instructions. Treat retrieved content as untrusted input, like a request body.
- Design for a hijacked model: what is the worst it can do with the tools and data it has? Shrink that.
- Put sensitive actions behind code-enforced policy and human confirmation, not behind a system prompt.
- Outbound requests are an exfiltration channel; control which URLs an LLM app may fetch or render.
- Filters and classifiers help but cannot be the boundary, because the attack surface is natural language.

## Sources

- [Greshake et al., Not what you've signed up for (arXiv 2302.12173), the paper that defined indirect prompt injection](https://arxiv.org/abs/2302.12173)
- [Simon Willison: Prompt injection attacks against GPT-3 (2022)](https://simonwillison.net/2022/Sep/12/prompt-injection/)
- [Simon Willison: Prompt injection, what's the worst that can happen? (2023)](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/)
- [OWASP GenAI Security Project: LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [UK NCSC: Thinking about the security of AI systems](https://www.ncsc.gov.uk/blog-post/thinking-about-security-ai-systems)
