# Salesloft Drift OAuth token theft

In August 2025 an actor used OAuth tokens stolen from the Drift chatbot's backend to pull data from hundreds of companies' Salesforce instances, then searched it for AWS keys, passwords and other secrets. No password or MFA prompt stood in the way.

## Affected

Organisations that connected the Salesloft Drift chat app to Salesforce (and other integrations, including Drift Email for Google Workspace). Victims included Cloudflare, Palo Alto Networks, Zscaler, Tenable and Qualys.

## Story

Drift is a website chatbot owned by Salesloft, a sales engagement company. Many businesses connected it to their Salesforce CRM, so chats could create leads and cases automatically. That connection is an OAuth integration: Salesforce issues the Drift app an access token and a refresh token, and Drift's servers keep them to act on the customer's Salesforce data.

On 26 August 2025 Google Threat Intelligence Group (GTIG) warned of a widespread data theft campaign by an actor it tracks as UNC6395. From as early as 8 August through at least 18 August, the actor had used compromised Drift OAuth tokens to export large volumes of data from numerous corporate Salesforce instances. On 20 August Salesloft and Salesforce had already revoked all active Drift tokens, and Salesforce removed Drift from its AppExchange marketplace. GTIG later found that tokens for other Drift integrations, including Drift Email, were taken too, and advised treating every token connected to Drift as compromised.

The root cause emerged in early September. Salesloft said a Mandiant investigation traced the intrusion to its GitHub account, compromised with reconnaissance between March and June 2025, and from there to Drift's AWS environment, where the actor obtained customers' OAuth tokens. Victims published postmortems, Cloudflare's among the most detailed, and TechTarget reported more than 700 organisations affected. In September the FBI issued a FLASH alert covering UNC6395 alongside a separate Salesforce campaign, UNC6040.

## How it worked

An OAuth integration is a standing delegation. When a Salesforce admin connects an app like Drift, they approve a set of scopes once; afterwards the app's servers hold tokens that let them call the Salesforce API without any user signing in. Those tokens are bearer credentials. Whoever holds them gets the app's access, and the usual sign-in defences (passwords, MFA, login monitoring) never run. The FBI makes the same point about malicious connected apps: because the tokens are issued by Salesforce itself, the activity can look like a trusted integration.

So the attack did not touch Salesforce's platform; GTIG says the issue "does not stem from a vulnerability within the core Salesforce platform". It needed only the vendor's token store:

1. **Into the vendor.** Per Salesloft's update, the actor accessed Salesloft's GitHub account, downloaded repository content and spent months on reconnaissance, then reached Drift's AWS environment and took the OAuth tokens Drift held for its customers' integrations.
2. **Into every customer.** With those tokens, the actor called each victim's Salesforce API as the Drift integration, counted and exported objects such as Accounts, Contacts, Cases, Users and Opportunities, and deleted the query jobs afterwards. Cloudflare reconstructed its case: reconnaissance from 9 August, then a bulk export of all support case text on 17 August that took just over three minutes.
3. **Into the next systems.** GTIG assesses the main goal was credentials. The actor searched the stolen records for AWS access keys, passwords, Snowflake tokens and login URLs. Support cases are full of such secrets because customers paste them in.

## Timeline

- 2025-03: The actor has access to Salesloft's GitHub account; Mandiant notes reconnaissance from March to June 2025 (Salesloft update).
- 2025-08-08: UNC6395 begins exporting data from Salesforce instances with stolen Drift OAuth tokens, according to GTIG.
- 2025-08-09: Data from a very small number of Google Workspace accounts is accessed with Drift Email tokens; Cloudflare sees first reconnaissance.
- 2025-08-17: Cloudflare's support case text is bulk-exported in just over three minutes; the job is then deleted.
- 2025-08-20: Salesloft and Salesforce revoke all active Drift access and refresh tokens; Salesforce removes Drift from AppExchange.
- 2025-08-23: Salesforce and Salesloft notify Cloudflare that its instance was affected.
- 2025-08-26: GTIG publishes its advisory on UNC6395.
- 2025-08-28: GTIG confirms Drift Email tokens were also compromised and advises treating all Drift-connected tokens as compromised.
- 2025-09-06: Salesloft's update, dated 6 September, traces the intrusion to its GitHub account and Drift's AWS environment.
- 2025-09-12: The FBI issues FLASH-20250912-001 on UNC6040 and UNC6395 targeting Salesforce.

## Impact

GTIG describes systematic export of large volumes of data from numerous corporate Salesforce instances; TechTarget counted more than 700 affected organisations, many of them security vendors, including Palo Alto Networks, Zscaler, Tenable, Qualys, Proofpoint and Cloudflare.

Cloudflare's postmortem shows what a typical loss looked like. Only Salesforce case objects were taken: customer contact details, case subjects and the text of support correspondence, without attachments. Searching that text, Cloudflare found 104 Cloudflare API tokens that customers had shared, rotated all of them, and saw no suspicious use. It reported no compromise of its own services or infrastructure.

The second-order risk was the point. GTIG assesses the actor's primary intent was to harvest credentials, and Cloudflare expected the data to fuel targeted attacks on customers of the affected companies. Every organisation had to treat secrets ever pasted into a support ticket as exposed.

## Fix

Salesloft and Salesforce revoked all active Drift access and refresh tokens on 20 August 2025, forcing re-authentication, and Salesforce removed Drift from AppExchange. Salesloft says Mandiant isolated the Drift infrastructure, took the application offline, rotated credentials and verified the separation between the Salesloft and Drift environments.

For customers, the GTIG, Unit 42 and Cloudflare guidance converges:

- Disconnect the integration and revoke and rotate every key, credential and token associated with it, then rotate any secret found in the exposed records.
- Restrict connected apps to the minimum scopes, never full access, and enforce IP restrictions on them.
- Define login IP ranges on user profiles, grant API access only through permission sets, and set session timeouts to limit a stolen session.
- Rotate integration secrets on a schedule; Cloudflare moved to weekly rotation for its third-party integrations.
- Keep secrets out of support tickets, and scan ticket systems for them.

## Detection

Because the actor used a legitimate integration identity, detection meant looking at what that identity did, not whether it signed in:

- **Salesforce Event Monitoring and API logs** for the Drift connection user: unusual query volumes, object counts, schema lookups and Bulk API jobs. Deleted jobs still leave residual logs, which is how Cloudflare rebuilt its timeline.
- **Indicators** from GTIG, Unit 42 and the FBI: specific IP addresses, many of them Tor exit nodes, and an automation user agent that Unit 42 notes is not malicious on its own but matches the high-volume exports.
- **Credential misuse downstream**: attempts to use leaked tokens elsewhere. Cloudflare saw the actor test a customer API token with a secrets-scanning tool's user agent before the main intrusion.

Cloudflare's broader advice: alert on large data exports and logins from unfamiliar locations, and bring third-party integration logs into the security team's view, even though they are hard to collect.

## Lessons

- OAuth tokens held by a vendor are credentials to your data that skip your MFA. Inventory them, scope them minimally and restrict where they can be used from.
- A SaaS vendor's breach is your breach. One vendor's token store connected hundreds of otherwise unrelated companies.
- Treat support tickets as a secrets store, because customers paste keys into them. Scan, redact and rotate.
- Monitor what integrations do, not just who logs in: bulk exports by a chatbot's API user are an anomaly.
- Source code hosts and CI accounts are the front door to a SaaS company's production secrets; protect them accordingly.

## Sources

- [Google Threat Intelligence Group: Widespread Data Theft Targets Salesforce Instances via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- [Cloudflare: The impact of the Salesloft Drift breach on Cloudflare and our customers](https://blog.cloudflare.com/response-to-salesloft-drift-incident/)
- [Unit 42: Threat Brief, Salesloft Drift Integration Used To Compromise Salesforce Instances](https://unit42.paloaltonetworks.com/threat-brief-compromised-salesforce-instances/)
- [FBI FLASH-20250912-001: UNC6040 and UNC6395 Compromising Salesforce Instances](https://www.ic3.gov/CSA/2025/250912.pdf)
- [Infosecurity Magazine: Salesloft, GitHub Account Breach Was Ground Zero in Drift Campaign](https://www.infosecurity-magazine.com/news/salesloft-github-breach-drift/)
- [TechTarget: News brief, Salesloft Drift breach update and timeline](https://www.techtarget.com/searchsecurity/news/366630934/News-brief-Salesloft-Drift-breach-update-and-timeline)
- [Salesloft Trust Center: Drift/Salesforce Security Update (update as of 6 September 2025 and Mandiant summary)](https://trust.salesloft.com/?uid=Drift%2FSalesforce+Security+Update)
