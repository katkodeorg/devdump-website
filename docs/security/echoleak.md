# EchoLeak: zero-click data theft from Microsoft 365 Copilot

Aim Labs showed that one email could make Microsoft 365 Copilot pull the most sensitive data from its context into an image URL that the client fetched automatically, leaking it with no click. Each Microsoft safeguard in the way had a gap.

## Affected

Microsoft 365 Copilot, the assistant that answers questions over a user's mail, files and chats. Microsoft fixed it server-side in May 2025; no customer action was required.

## Story

Microsoft 365 Copilot answers questions using retrieval-augmented generation (RAG): it searches the user's mail, documents and chats, puts what it finds into the model's prompt, and writes an answer. That means an email from a stranger can end up in the prompt next to confidential internal files.

Aim Labs, the research team at Aim Security, built a working attack in January 2025 and reported it privately to the Microsoft Security Response Center. Microsoft rated it critical, deployed a server-side fix in May, and published CVE-2025-32711 on June 11, 2025, the day Aim Labs released its write-up. Microsoft thanked Aim Labs for reporting it "so it could be addressed before our customers were impacted", and stated that no customer action was required; Reddy and Gujral's later case study adds that there was no evidence of in-the-wild exploitation.

Aim Labs called it the first zero-click AI vulnerability of its kind, and coined the term **LLM scope violation**: untrusted input makes the model reach into privileged data in its context and send it out. Simon Willison saw it as one more instance of the **lethal trifecta**: private data, exposure to untrusted content, and a way to send data out.

## How it worked

The chain, as Aim Labs, Willison and the Reddy and Gujral paper describe it, needed four bypasses:

1. **Prompt injection classifier.** Microsoft runs XPIA (cross prompt injection attempt) classifiers to stop injected instructions reaching the model. The email was phrased as if addressed to the human recipient and never mentioned AI, assistants or Copilot, so it was not flagged.
2. **Link redaction.** Copilot stripped Markdown links to external sites from its answers, but only in the inline `[text](url)` form. The lesser-known **reference-style** Markdown links and images were not filtered.
3. **Zero click.** A Markdown image is fetched by the client automatically when the answer renders. If the image URL contains data, the fetch sends it out without the user doing anything.
4. **Content security policy.** The client's CSP (the browser rule listing which domains may load content) blocked unknown domains, but allowed a Microsoft Teams service that would fetch any URL passed to it. Routing the image through that service carried the data to the attacker's server.

To get the email retrieved, the attacker filled it with sections that would match common questions, such as onboarding or leave policy. The hidden instructions told the model to take the most sensitive information in its context and put it into the image URL, and not to mention the email, so the answer did not cite its source.

No memory was corrupted and no code ran. NVD records it as "AI command injection" (CWE-74, injection) that lets an unauthorized attacker disclose information over a network.

## Timeline

- 2025-01: Aim Labs builds a working proof of concept and reports it privately to the Microsoft Security Response Center.
- 2025-05: Microsoft rates the issue critical and deploys a server-side fix.
- 2025-06-11: CVE-2025-32711 is published and Aim Labs releases its write-up; Microsoft says no customer action is required.
- 2025-09: Reddy and Gujral publish an academic case study of EchoLeak (arXiv 2509.10540) with a mitigation matrix.

## Impact

The attack let an outside sender read data from a victim's Copilot context, which can include mail, files and chats the victim can access, without the victim clicking anything beyond asking Copilot a normal question. The hidden instructions asked for the most sensitive information available, so the attacker did not need to know what was there.

Microsoft scored it CVSS 9.3 (critical); NVD's own score is 7.5. Microsoft said it was fixed before customers were impacted, and the Reddy and Gujral paper reports no evidence of in-the-wild exploitation.

Its significance is as a proof that prompt injection can be a practical, high-severity, zero-click flaw in a production enterprise assistant, which the paper describes as privilege escalation across LLM trust boundaries.

## Fix

Microsoft fixed the issue server-side, so customers did not need to patch. The paper reports that Microsoft's changes also introduced options to restrict Copilot's external communications in some contexts.

The broader engineering lessons from the paper and Aim Labs:

- **Provenance-based access**: do not let content from unknown external senders answer questions about internal data. If that rule held, EchoLeak fails by design.
- **Prompt partitioning**: mark untrusted content and tell the model it is not authoritative (helpful, not sufficient).
- **Output filtering that covers every syntax**: inline and reference-style links and images, plus secret scanning on output.
- **Strict CSP and egress control**: default deny, no wildcards, and never allow-list a service that will fetch arbitrary URLs.
- Ongoing adversarial testing with injections planted in mail and documents.

## Detection

Every component did what it was designed to do, so there was little to alert on. Defenders can still look for:

- Assistant answers that contain image or link references to unusual URLs, especially through redirect or preview services.
- Outbound requests from preview or proxy services carrying long, data-like paths.
- External emails stuffed with generic policy text on many unrelated topics, a sign of attempts to be retrieved for many questions.
- Answers whose citations do not account for everything the model was given; Aim Labs instructed the model to hide its source.

## Lessons

- Retrieval puts strangers' text next to your secrets. Decide by provenance what may enter the prompt for a given question.
- Classifiers for injected instructions can be evaded by phrasing; use them as a layer, not as the boundary.
- Output filters must parse the full format. Markdown has more than one way to write a link or an image.
- Automatic image loading turns any URL in output into a zero-click exfiltration channel.
- An allow-listed domain that fetches arbitrary URLs makes the whole allow-list worthless.

## Sources

- [Reddy and Gujral: EchoLeak, the first real-world zero-click prompt injection exploit in a production LLM system (arXiv 2509.10540)](https://arxiv.org/abs/2509.10540)
- [NVD: CVE-2025-32711, M365 Copilot information disclosure](https://nvd.nist.gov/vuln/detail/CVE-2025-32711)
- [Simon Willison: Breaking down EchoLeak (summary of the Aim Labs chain)](https://simonwillison.net/2025/Jun/11/echoleak/)
- [Windows Central: Microsoft 365 Copilot zero-click attack patched, Microsoft statement](https://www.windowscentral.com/microsoft/microsoft-copilots-own-default-configuration-exposed-users-to-the-first-ever-zero-click-ai-attack-but-there-was-no-data-breach)
- [Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [OWASP GenAI Security Project: LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
