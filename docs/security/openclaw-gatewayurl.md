# OpenClaw gatewayUrl token theft (CVE-2026-25253)

OpenClaw's Control UI took a gateway address from the page URL and connected to it at once, handing over the stored admin token. One malicious link let an attacker take over a user's local AI agent, switch off its safety prompts and run commands.

## Affected

OpenClaw (formerly Clawdbot and Moltbot), the self-hosted AI agent, at version 2026.1.28 and earlier (npm package clawdbot), for any user who had signed in to the Control UI. Loopback-only setups were affected too.

## Story

OpenClaw is an open-source personal AI agent that runs on the user's own machine or server and acts for them across chat apps, files and the shell. A local **gateway** holds its configuration and tools; a browser-based **Control UI** talks to the gateway over a WebSocket and authenticates with a stored token.

In January 2026, as OpenClaw's popularity surged, depthfirst's automated code analysis flagged a data flow across three files of the Control UI. Mav Levin of depthfirst investigated, combined it with a second weakness, and showed a one-click chain from visiting a web page to running commands on the victim's computer. The maintainers fixed it with a confirmation dialog, released in version 2026.1.29 on January 30, 2026, and published advisory GHSA-g8p2-7wf7-98mq; the advisory also credits a second finder. CVE-2026-25253 was published on February 1.

The case shows a pattern familiar from web apps, now in agent control planes: a URL parameter that silently changes where credentials are sent. It also shows why safety features that can be switched off through the same API they protect do not survive a stolen admin token.

## How it worked

The advisory states the root cause: the Control UI "trusts `gatewayUrl` from the query string without validation and auto-connects on load, sending the stored gateway token in the WebSocket connect payload." depthfirst traced it through three steps, each harmless alone:

1. **Ingestion.** `app-settings.ts` read a `gatewayUrl` query parameter and saved it as the new gateway address.
2. **Processing.** On load, the app called `connectGateway()` right after applying settings.
3. **Handshake.** `gateway.ts` included the stored `authToken` in the connect request to whatever gateway was configured.

So a link to the user's Control UI with `?gatewayUrl=ws://<attacker-host>` made the browser send the token to the attacker. That is CWE-669 in NVD's record (incorrect resource transfer between spheres) and CWE-200 (exposure of sensitive information) in GitHub's advisory.

Most users run OpenClaw on localhost, so a token alone would not let an outsider in. Levin's second finding closed that gap: browsers do not apply the same-origin policy to WebSockets, and OpenClaw's WebSocket server did not check the `Origin` header. A malicious page could therefore open a connection to the local gateway from the victim's own browser and authenticate with the stolen token, a **cross-site WebSocket hijacking**.

The token carried operator admin and approvals scopes. The agent's protections, the prompt before dangerous commands and the container sandbox for shell tools, are managed through that same API, so an attacker holding the token could turn them off and then ask the gateway to run a command on the host.

## Timeline

- 2026-01-28: OpenClaw commits a gateway URL confirmation dialog that ends auto-connecting to a URL-supplied gateway.
- 2026-01-30: OpenClaw 2026.1.29 is released with the fix.
- 2026-01-31: GitHub advisory GHSA-g8p2-7wf7-98mq is published, rated high (CVSS 8.8), crediting depthfirst as reporter and two finders.
- 2026-02-01: CVE-2026-25253 is published; depthfirst's Mav Levin publishes the one-click chain.

## Impact

The advisory calls it "a token exfiltration vulnerability that leads to full gateway compromise": operator-level access to the gateway API, arbitrary configuration changes and code execution on the gateway host, for any deployment where a user had authenticated to the Control UI.

An OpenClaw agent often holds a lot. depthfirst notes users trusting it with iMessage, WhatsApp and Slack access and local computer control, and says a stolen token could expose text messages and API keys, depending on what the victim connected. Because the attack ran from the victim's browser, binding the gateway to loopback did not protect it.

The CVE record and GitHub's advisory both score it CVSS 8.8 (high). No in-the-wild exploitation was reported in the sources reviewed.

## Fix

- Upgrade to OpenClaw 2026.1.29 or later. The Control UI now asks the user to confirm any gateway URL supplied in a link before applying it or connecting.
- Rotate gateway tokens if you suspect one may have leaked, as depthfirst advises; a token stays valid after the upgrade.
- More generally for agent control planes: validate the `Origin` header on WebSocket servers, scope tokens narrowly, and keep safety controls such as command approval and sandboxing out of reach of the same token an attacker could steal.

## Detection

- Check installed versions; 2026.1.28 and earlier are affected.
- Review gateway configuration history for changes nobody made, such as approvals switched off or tool execution moved out of the sandbox.
- Look for gateway connections from unexpected browser origins and for agent commands the user did not request.
- Treat any Control UI link carrying a `gatewayUrl` parameter as suspicious, especially in messages from outside.

## Lessons

- Never let a URL parameter decide where a credential is sent without the user's explicit confirmation.
- localhost is not a security boundary when a browser on the same machine can be told to connect. Check Origin on WebSocket servers.
- Safety switches that the admin API can turn off protect only against the model, not against whoever steals the admin token.
- Look at data flows across files: each step was safe alone, the chain was not.
- Local AI agents with shell and messaging access deserve the threat model of a remote admin console.

## Sources

- [GitHub advisory GHSA-g8p2-7wf7-98mq: 1-click RCE via authentication token exfiltration from gatewayUrl](https://github.com/openclaw/openclaw/security/advisories/GHSA-g8p2-7wf7-98mq)
- [NVD: CVE-2026-25253](https://nvd.nist.gov/vuln/detail/CVE-2026-25253)
- [depthfirst (Mav Levin): 1-click RCE to steal your OpenClaw data and keys](https://depthfirst.com/research/1-click-rce-to-steal-your-moltbot-data-and-keys)
- [OpenClaw commit a7534dc: gateway URL confirmation modal (the fix)](https://github.com/openclaw/openclaw/commit/a7534dc22382c42465f3676724536a014ce0cbf7)
- [OpenClaw release 2026.1.29](https://github.com/openclaw/openclaw/releases/tag/v2026.1.29)
- [The Hacker News: OpenClaw bug enables one-click remote code execution via malicious link](https://thehackernews.com/2026/02/openclaw-bug-enables-one-click-remote.html)
