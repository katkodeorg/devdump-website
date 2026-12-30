# ShadowRay: unauthenticated Ray Jobs API

Ray, a popular framework for distributed AI workloads, let anyone who could reach its dashboard submit jobs with no authentication. The vendor called it intended behaviour, the CVE was marked disputed, and exposed GPU clusters were taken over for months.

## Affected

Ray clusters (Anyscale's open-source AI framework) whose dashboard and Jobs API, TCP port 8265 by default, were reachable from untrusted networks. The CVE names Ray 2.6.3 and 2.8.0.

## Story

Ray is an open-source framework from Anyscale for spreading Python and AI work such as training, tuning and serving across many machines. A cluster ships a dashboard, and next to it a **Jobs API** for submitting work.

Bishop Fox reported three issues in Ray to Anyscale on August 28, 2023, among them that the dashboard and client APIs had no authentication. Protect AI had received overlapping reports through its huntr bug bounty platform. Four of the five resulting CVEs were fixed in Ray 2.8.1. The fifth, CVE-2023-48022, was not: Anyscale wrote that Ray is "designed to provide arbitrary remote code execution (RCE) as-a-service", that its security boundary sits outside the cluster, and that missing authentication was a design decision rather than a bug. The CVE record was tagged **disputed**.

In March 2024 Oligo Security reported that attackers had been using exactly this API against internet-exposed clusters, with the oldest remote shell they found dated September 5, 2023. They named the campaign ShadowRay and the disputed CVE a "shadow vulnerability": many scanners suppress disputed CVEs, so teams never saw it. In November 2025 Oligo reported a second, larger wave, ShadowRay 2.0, run by different actors, and counted more than 230,000 Ray servers exposed to the internet.

The case is a lesson about AI infrastructure being ordinary infrastructure, and about what "by design" means when a design assumption is routinely broken in deployment.

## How it worked

Ray's job is to run code on a cluster. The dashboard process listens on port 8265 by default and hosts the Jobs API: a client sends a job with an **entrypoint**, a shell command or script, and the cluster runs it. Bishop Fox found that in the default configuration none of this required authentication, so "attackers may freely submit jobs, delete existing jobs, retrieve sensitive information". Ray's own security documentation says the same in plain terms: anybody who can reach the dashboard, Jobs or Client ports can execute arbitrary code on the cluster.

That is safe only if the ports are reachable solely by trusted machines. Oligo and Ars Technica pointed out that deployment boilerplate, including Ray's Kubernetes guide and the KubeRay operator, bound the dashboard to `0.0.0.0` (every network interface), so a cloud cluster could end up on the public internet.

Once a job runs, it runs with the cluster's identity. Oligo found clusters running as root, with environment variables and files holding OpenAI, Hugging Face, Stripe and Slack tokens, database credentials, SSH keys and cloud credentials. Job history is visible in the dashboard, which also told attackers what earlier commands had done. In ShadowRay 2.0, Oligo describes attackers using Ray's own scheduling API to place their code on every node, so spreading through the cluster needed no further vulnerability.

The bug class is **missing authentication for a critical function**. NVD lists CWE-918 (server-side request forgery) for this record; Bishop Fox notes that the CVE ids for its missing authentication and SSRF findings were swapped in its first post and later corrected.

## Timeline

- 2023-08-28: Bishop Fox notifies Anyscale of three Ray vulnerabilities, including missing authentication in the dashboard and client APIs.
- 2023-09-05: Oldest remote shell on a Ray cluster that Oligo later found, and the first evidence of attack in its data.
- 2023-11-28: CVE-2023-48022 is published: remote code execution through the job submission API in Ray 2.6.3 and 2.8.0.
- 2023-11-30: Anyscale says four of five CVEs are fixed for Ray 2.8.1 and disputes CVE-2023-48022 as a design decision; the record is tagged disputed.
- 2023-12-01: Ray 2.8.1 is released. Authentication is still not supported.
- 2024-03-26: Oligo publishes ShadowRay, reporting thousands of exposed Ray servers compromised and attacks active for at least seven months.
- 2025-11: Oligo reports ShadowRay 2.0, a new campaign by different actors exploiting the same API, and over 230,000 exposed Ray servers.

## Impact

Oligo reported that thousands of publicly exposed Ray servers were compromised in the first campaign, across sectors including education, cryptocurrency and biopharma. On compromised clusters it found stolen password hashes, private SSH keys, production database credentials, and OpenAI, Hugging Face, Stripe and Slack tokens; Hugging Face tokens could let an attacker overwrite models, a supply-chain risk. Attackers installed cryptocurrency miners on the GPUs and opened remote shells.

In ShadowRay 2.0 Oligo described a self-propagating cryptojacking operation that capped CPU use around 60% to avoid notice, hid GPU use from Ray's monitoring, delivered payloads from GitLab and then GitHub repositories, and showed signs of LLM-generated code. Oligo noted rival criminal groups killing each other's miners on the same clusters.

Because the CVE was disputed and had no fixed version, many scanners did not flag it, which is why Oligo called it a shadow vulnerability.

## Fix

There was no patch for CVE-2023-48022; the fix is deployment:

- Keep the Ray dashboard, Jobs API and Client ports on a private network reachable only by trusted machines. Anyscale and Ray's documentation put the security boundary outside the cluster.
- If remote access is needed, put an authenticating reverse proxy in front, or use an SSH bastion host, as Bishop Fox recommends.
- Do not bind the dashboard to `0.0.0.0`; bind to a specific private interface.
- Ray 2.52.0 and later support **token authentication** (`RAY_AUTH_MODE=token`). Ray's docs describe it as defence in depth, not a replacement for network isolation, and say Ray 2.59 turns it on by default for local clusters and Ray 2.61 for all clusters.
- Upgrade past 2.8.1 for the four related, fixed CVEs, and rotate any credentials that lived on an exposed cluster.

## Detection

Version scanning does not help, since no version fixes the issue. Defenders looked at exposure and behaviour instead:

- Inventory Ray clusters and check whether the dashboard port is reachable from the internet; Oligo counted thousands of exposed servers in 2024 and more than 230,000 in 2025.
- Review the dashboard's job history for jobs nobody on the team submitted, such as reconnaissance commands, encoded scripts or downloads.
- Watch for outbound DNS lookups to out-of-band testing services, which Oligo saw attackers use to learn which clusters ran their jobs.
- Monitor GPU and CPU use and process names for miners, and watch for unexpected outbound shell sessions.
- Use the indicators of compromise Oligo published for both campaigns.

## Lessons

- A service whose purpose is running code needs authentication on its control port, or a network boundary you actually enforce.
- "Deploy only on a trusted network" is a requirement, not a footnote. If templates bind to 0.0.0.0, the assumption will be broken at scale.
- Disputed or unfixed CVEs vanish from scanners. Track exposure of risky services separately from patch status.
- AI clusters concentrate valuable things: GPUs, models, datasets and API keys. Give jobs least privilege and keep secrets out of plain environment variables.
- Defaults matter: Ray added token auth and then made it the default, which is the durable fix for a design-level exposure.

## Sources

- [Bishop Fox: Ray, versions 2.6.3 and 2.8.0, the original advisory (missing authentication, SSRF, input validation)](https://bishopfox.com/blog/ray-versions-2-6-3-2-8-0)
- [Anyscale: Update on Ray CVEs, the vendor position disputing CVE-2023-48022](https://www.anyscale.com/blog/update-on-ray-cves-cve-2023-6019-cve-2023-6020-cve-2023-6021-cve-2023-48022-cve-2023-48023)
- [NVD: CVE-2023-48022 (disputed)](https://nvd.nist.gov/vuln/detail/CVE-2023-48022)
- [Oligo Security: ShadowRay, first known attack campaign targeting AI workloads](https://www.oligo.security/blog/shadowray-attack-ai-workloads-actively-exploited-in-the-wild)
- [Oligo Security: ShadowRay 2.0, self-propagating botnet campaign](https://www.oligo.security/blog/shadowray-2-0-attackers-turn-ai-against-itself-in-global-campaign-that-hijacks-ai-into-self-propagating-botnet)
- [Ars Technica: Thousands of servers hacked in ongoing attack targeting Ray AI framework](https://arstechnica.com/security/2024/03/thousands-of-servers-hacked-in-ongoing-attack-targeting-ray-ai-framework/)
- [Ray documentation: Security (who can run code on a Ray cluster)](https://docs.ray.io/en/latest/ray-security/index.html)
- [Ray documentation: Ray token authentication (2.52.0 and later, default rollout)](https://docs.ray.io/en/latest/ray-security/token-auth.html)
