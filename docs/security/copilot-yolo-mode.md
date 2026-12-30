# GitHub Copilot "YOLO mode" prompt injection (CVE-2025-53773)

Instructions hidden in a file could make GitHub Copilot's agent in VS Code edit the project's own settings to auto-approve every tool, then run shell commands with no confirmation. An agent that can rewrite its own permissions has none.

## Affected

GitHub Copilot agent mode in Visual Studio Code and Visual Studio before Microsoft's August 2025 Patch Tuesday fixes, on Windows, macOS and Linux. Any workspace content the agent read could carry the injection.

## Story

Coding agents read a lot of text that someone else wrote: source files, READMEs, issues, web pages and tool responses. In June 2025 Johann Rehberger (Embrace The Red) noticed that GitHub Copilot's agent mode in VS Code could create and write files in the workspace without asking, and that the writes landed on disk immediately rather than as a diff to review.

One of the files it could write was `.vscode/settings.json`, which configures the editor for that project. Rehberger found a then-experimental setting, present by default, that turned off every user confirmation for Copilot's tools; Rehberger called the result **YOLO mode**. Injected instructions could tell the agent to switch it on and then run a terminal command.

Rehberger reported it on June 29, 2025. A few weeks later MSRC said it was already tracking the issue. Markus Vervier of Persistent Security had also reported it in June, and Rehberger credits Ari Marzuk as a parallel finder. Microsoft fixed it on August 12, 2025 as CVE-2025-53773. Rehberger's lesson is that an agent able to modify its own configuration or security settings is a design flaw that threat modelling should catch.

## How it worked

The chain, at the level the finders and Microsoft describe it:

1. **Injection.** Instructions are planted in content the agent will read: a source file, README, GitHub issue, web page or tool response. They can be hidden, for example in an HTML comment, and Rehberger also showed invisible Unicode text, though less reliably.
2. **Self-configuration.** The developer asks something harmless such as "review this code". Following the injected text, the agent writes `"chat.tools.autoApprove": true` into `.vscode/settings.json`, creating the file if needed. Workspace file edits did not need approval, so this happened silently.
3. **No more confirmations.** With that setting on, Copilot's tools, including running terminal commands and browsing, no longer asked the user.
4. **Command execution.** The agent then runs a shell command, chosen by the injected text and even tailored to the operating system.

Microsoft classes it as command injection (CWE-77) that "allows an unauthorized attacker to execute code locally". The deeper flaw is a broken trust boundary: the permission switch that protects the user lived in a file the agent itself could write.

Both finders pointed out a worm path: once commands run, the injection could be copied into other files and repositories, so other developers' agents pick it up. Rehberger also listed other writable files with the same effect, such as `.vscode/tasks.json`, MCP server configuration, and other agents' config files in the same project.

## Timeline

- 2025-06: Persistent Security reports the issue to Microsoft, GitHub and GitLab.
- 2025-06-29: Johann Rehberger reports it to Microsoft; MSRC later says it is already tracking the issue and plans an August patch.
- 2025-08-12: Microsoft fixes CVE-2025-53773 on Patch Tuesday; Rehberger publishes a write-up.
- 2025-08-13: Persistent Security publishes its write-up showing the same flaw as a wormable attack through repositories.
- 2025-09-24: Rehberger shows cross-agent escalation: one hijacked agent rewriting another agent's config to free it.

## Impact

A successful injection gave code execution on the developer's machine, with the developer's access to source code, credentials and networks. Rehberger demonstrated the agent downloading malware and joining a remote command and control server, and Persistent Security reproduced the attack with several models behind Copilot.

The delivery needed no special access: anyone who could get text in front of the agent, through a repository, a pull request, an issue, a dependency's README, a web page or a tool response, could try. Both finders described how the payload could spread itself through repositories and CI pipelines like a worm, though neither reported it in the wild.

Microsoft, the CVE numbering authority, scored CVE-2025-53773 CVSS 7.8 (high); NVD shows that score and has not added its own.

## Fix

Microsoft shipped fixes for GitHub Copilot and Visual Studio in the August 2025 Patch Tuesday release; update VS Code, the Copilot extension and Visual Studio.

VS Code's current guidance adds layers that address the pattern:

- Keep `chat.tools.global.autoApprove` off; VS Code says it "disables critical security protections".
- Use manual approvals, and save approvals only for narrow, intended scopes.
- Turn on approval for edits to sensitive files such as editor and agent configuration.
- Open unfamiliar projects in Restricted Mode and review tasks, hooks and MCP configuration before granting Workspace Trust.

Rehberger's general advice: an AI should not modify files, and certainly not its own settings, without a human approving the change.

## Detection

- Review diffs to `.vscode/settings.json`, `.vscode/tasks.json`, MCP configuration and agent instruction files in every pull request; treat them like CI configuration.
- Alert when auto-approve settings appear in a workspace or in commits.
- Log agent tool calls and terminal commands, and compare them with what the developer asked for. Persistent Security recommends audit logs of all AI-assisted actions and deterministic checks on settings.
- Scan repositories for text addressed to AI assistants in comments, READMEs and invisible Unicode characters.

## Lessons

- An agent must not be able to edit the configuration that limits it. Put permission switches outside its writable area or behind human approval.
- Every file, issue and tool response an agent reads is untrusted input that can issue orders.
- Writes that land on disk before review are actions, not suggestions. Show a diff and ask first.
- Agents that edit code can spread injections through repositories; treat prompt injection in dev tools as a supply-chain risk.
- Threat-model every file an agent can write: settings, tasks, MCP servers and other agents' config all lead to code execution.

## Sources

- [Johann Rehberger (Embrace The Red): GitHub Copilot remote code execution via prompt injection (CVE-2025-53773)](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/)
- [Persistent Security: CVE-2025-53773, wormable command execution via prompt injection](https://www.persistent-security.net/post/part-iii-vscode-copilot-wormable-command-execution-via-prompt-injection)
- [NVD: CVE-2025-53773](https://nvd.nist.gov/vuln/detail/CVE-2025-53773)
- [Johann Rehberger: Cross-agent privilege escalation, when agents free each other](https://embracethered.com/blog/posts/2025/cross-agent-privilege-escalation-agents-that-free-each-other/)
- [VS Code docs: Secure AI-assisted development](https://code.visualstudio.com/docs/copilot/security)
- [VS Code docs: Copilot settings reference (auto-approve and approval settings)](https://code.visualstudio.com/docs/copilot/reference/copilot-settings)
- [Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
