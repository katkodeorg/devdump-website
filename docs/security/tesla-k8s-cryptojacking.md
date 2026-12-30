# Tesla Kubernetes console cryptojacking

An internet-facing Kubernetes console at Tesla had no password. Intruders used it to read AWS credentials stored in a pod and to run a cryptocurrency miner tuned to stay quiet, until RedLock researchers spotted it in 2018.

## Affected

One Tesla Kubernetes cluster and the AWS environment whose credentials sat in one of its pods, including an S3 bucket with telemetry data. No software vulnerability: a configuration and secrets failure.

## Story

In late 2017 the RedLock Cloud Security Intelligence team, a cloud monitoring company, reported finding hundreds of Kubernetes administration consoles reachable from the internet without any password protection. Kubernetes is the open-source system companies use to run and manage containers across many machines; its console lets an operator see and change everything running in the cluster. Consoles belonging to the insurer Aviva and the SIM card maker Gemalto exposed AWS and Microsoft Azure credentials, and intruders were already using those companies' cloud machines to mine cryptocurrency.

While scanning the internet for exposed servers, RedLock found one more. "We got alerted that this is an open server and when we investigated it further that's when we saw that it was actually running a Kubernetes, which was doing cryptomining," RedLock CTO Gaurav Kumar told Wired. "And then we found that, oh, it actually belongs to Tesla."

RedLock reported it through Tesla's bug bounty program, Wired reports, in January 2018, and published its write-up on 20 February 2018. Tesla told Ars Technica it addressed the issue within hours and that the impact "seems to be limited to internally-used engineering test cars only", with no indication that customer privacy or vehicle safety was compromised. Wired reports Tesla paid more than 3,000 US dollars in bounty, which RedLock donated to charity.

The case became a standard example of a newer kind of attack: stealing cloud compute rather than data, which the RedLock team called a shift driven by "the skyrocketing value of cryptocurrencies".

## How it worked

Nothing here needed an exploit. Three ordinary weaknesses lined up.

**An open admin console.** The cluster's Kubernetes console was reachable from the internet and, in RedLock's words, "was not password protected". Anyone who found it could see the workloads and start new ones.

**Cloud keys inside the cluster.** "Within one Kubernetes pod, access credentials were exposed to Tesla's AWS environment," RedLock wrote. A pod is the smallest unit Kubernetes runs, one or more containers sharing configuration. Long-lived AWS access keys stored in a pod's configuration are readable by anyone who can read that pod, so the console was also a door into the AWS account, which held an Amazon S3 storage bucket with telemetry.

**A miner built to hide.** The intruders ran mining software inside a pod. RedLock describes the evasion: no well-known public mining pool, but an unlisted endpoint that IP and domain threat feeds would not know; the pool server's real address hidden behind Cloudflare's free CDN; a non-standard port; and CPU use kept low. Wired adds that the traffic was encrypted with SSL. Each step defeats one cheap detection: blocklists, port rules, cost and CPU alarms.

The Kubernetes project's own hardening guide published that year lists the matching controls: role-based access control (RBAC) with least privilege, central authentication for the API server, secrets kept out of pod specifications and encrypted, and network policies that restrict traffic, including egress.

## Timeline

- 2017-10: RedLock's Cloud Security Trends report describes unprotected Kubernetes consoles at Aviva and Gemalto exposing cloud credentials and being used for cryptomining.
- 2018-01: RedLock discloses the Tesla intrusion to Tesla through its bug bounty program, according to Wired; Tesla says it fixed the issue within hours.
- 2018-02-20: RedLock publishes Lessons from the Cryptojacking Attack at Tesla, describing the open console, the exposed AWS credentials and the miner's evasion.
- 2018-07-18: The Kubernetes blog publishes 11 Ways (Not) to Get Hacked, a hardening guide covering RBAC, API server authentication, secrets and network policies.

## Impact

The direct cost was compute: someone else's mining ran on Tesla's cloud bill. The larger exposure was the AWS credentials. RedLock noted the AWS environment contained an S3 bucket with sensitive data such as telemetry, and warned that the leaked keys could have been used for other activity. Wired reports the researchers did not investigate what data could have been reached. Tesla said the impact seemed limited to internally used engineering test cars and found no indication that customer privacy or vehicle safety was compromised.

The case mattered beyond Tesla because it was one of several. RedLock had already found the same pattern at Aviva and Gemalto, and described hundreds of unprotected consoles online. It showed that attackers were scanning for exposed cloud admin interfaces at scale, and that a cluster console is effectively a key to everything the cluster can reach.

## Fix

Tesla locked down the console and cleaned the cluster within hours of RedLock's report, according to its statement and Wired's account.

The general fixes come from the Kubernetes project's hardening guidance:

- Never expose a cluster console or API server to the internet without authentication; centralise authentication (single sign-on, OIDC) for the API server.
- Enable RBAC with least privilege and disable the legacy ABAC mode, so a compromised dashboard or pod cannot do everything.
- Keep secrets out of pod specifications; store them encrypted (Vault, sealed secrets or a cloud KMS) and rotate keys.
- Apply network policies, including a default deny and egress restrictions, so a compromised pod cannot reach arbitrary hosts or the cloud metadata API.
- Prefer short-lived, narrowly scoped cloud credentials over static access keys.

## Detection

RedLock found this from the outside, by scanning the internet for misconfigured cloud servers, which is a reminder that attackers do the same. Its write-up lists three kinds of monitoring that would have caught it from the inside:

- **Configuration monitoring**: discover resources as they are created and flag risky settings, such as an unauthenticated console.
- **Network traffic monitoring** correlated with configuration data, which can reveal mining traffic from a pod even when it uses a CDN and an odd port.
- **User behaviour analytics** on cloud accounts: baseline what each credential normally does and alert on unusual API activity, in case the leaked AWS keys were used elsewhere.

The evasion described (low CPU, private pool, encrypted traffic) is why simple CPU or blocklist alerts are not enough on their own.

## Lessons

- An admin console reachable from the internet without authentication is a full compromise, whatever runs behind it.
- Cloud credentials stored in a pod or config are only as safe as the weakest thing that can read that config.
- Attackers want compute as well as data; cryptojacking is often the first sign that cloud credentials have leaked.
- Miners are tuned to avoid easy alarms, so pair resource monitoring with egress controls and network baselines.
- Scan your own external attack surface; RedLock found this console the same way attackers do.

## Sources

- [RedLock CSI team: Lessons from the Cryptojacking Attack at Tesla (February 2018, archived)](https://web.archive.org/web/2018/https://redlock.io/blog/cryptojacking-tesla)
- [Ars Technica: Tesla cloud resources are hacked to run cryptocurrency-mining malware](https://arstechnica.com/information-technology/2018/02/tesla-cloud-resources-are-hacked-to-run-cryptocurrency-mining-malware/)
- [Wired: Hackers Hijacked Tesla's Cloud to Mine Cryptocurrency](https://www.wired.com/story/cryptojacking-tesla-amazon-cloud/)
- [Kubernetes Blog: 11 Ways (Not) to Get Hacked (July 2018)](https://kubernetes.io/blog/2018/07/18/11-ways-not-to-get-hacked/)
