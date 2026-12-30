# Entra ID Actor tokens: cross-tenant Global Admin impersonation

Undocumented backend Actor tokens from one Entra ID tenant were accepted by the legacy Azure AD Graph API for any other tenant, as it skipped the tenant check. Dirk-jan Mollema showed it allowed impersonating any user, Global Admins included, without logs.

## Affected

Microsoft Entra ID (formerly Azure AD) tenants, through the legacy Azure AD Graph API (graph.windows.net), until Microsoft's server-side fix on 17 July 2025. No customer action required.

## Story

Microsoft Entra ID is the identity service behind Microsoft 365 and Azure. Each customer organisation is a tenant, and the whole model rests on one tenant never being able to act inside another.

In July 2025, preparing talks for Black Hat and DEF CON on hybrid Exchange setups, the researcher Dirk-jan Mollema was experimenting with **Actor tokens**: undocumented tokens that Microsoft services such as Exchange Online use in the backend to act on behalf of users when talking to other services, which Microsoft calls service-to-service (S2S) communication. While testing which token fields the receiving services actually checked, they changed the tenant ID to a tenant where none of their accounts existed. Instead of access denied, the legacy Azure AD Graph API answered that the user could not be found. The token had been accepted.

Mollema called it "the most impactful Entra ID vulnerability that I will probably ever find": with a token requested in their own lab tenant, they could authenticate as any user, including Global Admins, in any other tenant, except probably national cloud deployments. They reported it to the Microsoft Security Response Center (MSRC) the same day, 14 July 2025. Microsoft pushed a global fix on 17 July, issued CVE-2025-55241 on 4 September, and told Wired it found "no evidence of abuse". Mollema published on 17 September 2025.

## How it worked

Two pieces combined, as Mollema describes them.

**Actor tokens.** Issued by a legacy component called the Access Control Service, an Actor token lets a Microsoft service act as other users of a tenant. The service embeds it inside an *unsigned* impersonation token naming the user to impersonate, and sends that to the target service. Because the outer token is unsigned and built by the service itself, one Actor token can impersonate anyone towards that target for its 24-hour lifetime; creating or using these tokens produces no Entra ID sign-in logs; and Conditional Access policies (the per-tenant rules that require MFA, compliant devices and so on) do not apply to them. Mollema could obtain such tokens in their own tenant, as hybrid Exchange setups legitimately do.

**A missing tenant check.** The legacy Azure AD Graph API accepted an impersonation token whose tenant ID differed from the tenant the Actor token was issued for. It looked up the named user, identified by an internal ID called the netId, in whatever tenant the outer token claimed. CVE-2025-55241 is classed by Microsoft as CWE-287, improper authentication.

Together: a token obtained in the researcher's own tenant could be presented as a user of any other tenant, and the API accepted it. Mollema notes that the identifiers needed to name a user were far easier to learn than they should have been, so this was not a meaningful barrier. Impersonating a Global Admin meant full control of the tenant, and through it Microsoft 365 and Azure.

## Timeline

- 2025-07-14: Dirk-jan Mollema finds the cross-tenant behaviour and reports it to MSRC the same day.
- 2025-07-15: Mollema reports further impact details; MSRC asks them to stop further testing.
- 2025-07-17: Microsoft pushes a fix globally into production.
- 2025-07-23: MSRC confirms the issue as resolved.
- 2025-08-06: Further mitigation: Actor tokens can no longer be issued for Azure AD Graph using service principal credentials.
- 2025-08-31: Azure AD Graph API reaches its announced retirement, according to The Hacker News.
- 2025-09-04: Microsoft issues CVE-2025-55241, an Azure Entra elevation of privilege rated CVSS 10.0.
- 2025-09-17: Mollema publishes One Token to rule them all.

## Impact

Potentially every Entra ID tenant in the public cloud. Mollema's assessment is that the flaw could have compromised any tenant, with national cloud deployments probably out of reach. Impersonating an ordinary user exposed the directory: users, groups, roles, tenant settings, applications and their permissions, with no trace, because reading over the Azure AD Graph API was not logged. Impersonating a Global Admin allowed any change in the tenant, and from there access to Exchange Online, SharePoint Online and Azure resources.

Microsoft rated CVE-2025-55241 CVSS 10.0, marked it not exploited, and told Wired (in the story Ars Technica carries) that it found no evidence of abuse. Michael Bargury of Zenity summed up the concern for Ars: "Microsoft built security controls around identity like conditional access and logs, but this internal impression token mechanism bypasses them all."

The wider lesson for cloud identity was that a legacy internal protocol, invisible to customers and outside their policies, could undercut every control a tenant configures.

## Fix

Microsoft fixed the validation server-side: it told Wired it implemented a code change in the vulnerable validation logic, tested it, and applied it across its cloud, so customers needed to do nothing. On 6 August 2025 it added a further mitigation that stops Actor tokens for Azure AD Graph being requested with credentials stored on service principals, which in Mollema's words essentially restricts them to Microsoft's internal services.

Microsoft also said it accelerated work to decommission this legacy protocol usage under its Secure Future Initiative. The Azure AD Graph API itself, deprecated since 2019, was retired in 2025 in favour of Microsoft Graph, which has API-level logging.

For tenant owners: migrate any remaining applications off Azure AD Graph, review credentials added to Microsoft-owned service principals, and treat Global Admin as a role to keep to as few accounts as possible.

## Detection

Detection was hard by design. Requesting Actor tokens creates no logs, and any that did exist would sit in the attacker's tenant. Reads over Azure AD Graph had no API-level logging in practice. So a read-only intrusion would have left nothing in the victim tenant.

Changes were different. Mollema notes that modifying objects usually generates Entra ID audit logs, and that changes made with Actor tokens look odd: the log shows the user principal name of the impersonated admin together with the display name of a Microsoft service such as Office 365 Exchange Online. With defenders Fabian Bader and Olaf Hartong, they published a hunting query for audit events initiated by a user whose display name is one of those services, excluding group operations that some products legitimately perform this way.

Also worth watching: new credentials added to Microsoft first-party service principals in your tenant.

## Lessons

- Every token check must include the tenant or audience, not just the signature and the user. A valid token for the wrong tenant is an invalid token.
- Unsigned, unlogged, policy-exempt internal tokens are a single point of failure. Internal service credentials need the same controls as user ones.
- Identifiers are not secrets. Sequential or widely shared IDs make any check that relies on them guessable.
- Legacy APIs keep old trust assumptions alive; retire them, and log everything they serve until you do.
- Customer-side controls such as MFA and Conditional Access cannot protect against provider-side authentication bugs; providers must design for that.

## Sources

- [Dirk-jan Mollema: One Token to rule them all, obtaining Global Admin in every Entra ID tenant via Actor tokens](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/)
- [Microsoft MSRC: CVE-2025-55241](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-55241)
- [NVD: CVE-2025-55241](https://nvd.nist.gov/vuln/detail/CVE-2025-55241)
- [Ars Technica: Microsoft's Entra ID vulnerabilities could have been catastrophic](https://arstechnica.com/security/2025/09/microsofts-entra-id-vulnerabilities-could-have-been-catastrophic/)
- [The Hacker News: Microsoft Patches Critical Entra ID Flaw Enabling Global Admin Impersonation Across Tenants](https://thehackernews.com/2025/09/microsoft-patches-critical-entra-id.html)
